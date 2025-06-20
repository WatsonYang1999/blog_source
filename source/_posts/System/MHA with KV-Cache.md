手写一个自带kv-cache的attention,然后和pytorch的build-in attention进行性能和精度对比


几个关键的问题：


1. 怎么计算有KV-Cache后，计算复杂度/FLOPS等方面优化了多少？

对于prefill时

2. 给定一个模型的超参数，怎么确定KVCache需要多少Blocks?

#### Objectives
0. 手搓mha: 精度和pytorch build-in的multi-head-attention一致

```python 
import torch
import torch.nn as nn
import torch.nn.functional as F

class MultiHeadAttentionWithKVCache(nn.Module):
    def __init__(self, d_model=512, num_heads=8):
        """
        初始化多头注意力层
        
        参数:
            d_model: 模型维度 (默认: 512)
            num_heads: 注意力头数 (默认: 8)
        """
        super().__init__()
        assert d_model % num_heads == 0, "d_model必须能被num_heads整除"
        
        self.d_model = d_model
        self.num_heads = num_heads
        self.d_head = d_model // num_heads
        
        # 线性变换矩阵
        self.W_q = nn.Linear(d_model, d_model)  # 查询变换
        self.W_k = nn.Linear(d_model, d_model)  # 键变换
        self.W_v = nn.Linear(d_model, d_model)  # 值变换
        self.W_o = nn.Linear(d_model, d_model)  # 输出变换
        
    def forward(self, x, k_cache=None, v_cache=None, mask=None):
        """
        前向传播
        
        参数:
            x: 输入张量 (当前步骤的输入)
                形状: (batch_size, seq_len, d_model) 或 (batch_size, 1, d_model) 对于自回归解码
                
            k_cache: 键的缓存 (之前所有步骤的键)
                形状: (batch_size, num_heads, cache_len, d_head) 或 None (第一次调用时)
                
            v_cache: 值的缓存 (之前所有步骤的值)
                形状: (batch_size, num_heads, cache_len, d_head) 或 None (第一次调用时)
                
            mask: 注意力掩码 (可选)
                形状: (batch_size, 1, target_len, source_len)
        
        返回:
            output: 注意力输出
                形状: (batch_size, seq_len, d_model)
                
            new_k_cache: 更新后的键缓存
                形状: (batch_size, num_heads, cache_len + seq_len, d_head)
                
            new_v_cache: 更新后的值缓存
                形状: (batch_size, num_heads, cache_len + seq_len, d_head)
        """
        batch_size, seq_len, _ = x.shape
        
        # 1. 线性变换
        # q: (batch_size, seq_len, d_model)
        # k: (batch_size, seq_len, d_model)
        # v: (batch_size, seq_len, d_model)
        q = self.W_q(x)
        k = self.W_k(x)
        v = self.W_v(x)
        
        # 2. 分割多头
        # q: (batch_size, seq_len, num_heads, d_head) -> (batch_size, num_heads, seq_len, d_head)
        # k: (batch_size, seq_len, num_heads, d_head) -> (batch_size, num_heads, seq_len, d_head)
        # v: (batch_size, seq_len, num_heads, d_head) -> (batch_size, num_heads, seq_len, d_head)
        q = q.view(batch_size, seq_len, self.num_heads, self.d_head).transpose(1, 2)
        k = k.view(batch_size, seq_len, self.num_heads, self.d_head).transpose(1, 2)
        v = v.view(batch_size, seq_len, self.num_heads, self.d_head).transpose(1, 2)
        
        # 3. 处理KV缓存
        if k_cache is not None and v_cache is not None:
            # 拼接当前k,v和缓存
            # k_cache: (batch_size, num_heads, cache_len, d_head)
            # v_cache: (batch_size, num_heads, cache_len, d_head)
            k = torch.cat([k_cache, k], dim=2)
            v = torch.cat([v_cache, v], dim=2)
        
        # 更新缓存 (用于下一个时间步)
        new_k_cache = k  # (batch_size, num_heads, cache_len + seq_len, d_head)
        new_v_cache = v  # (batch_size, num_heads, cache_len + seq_len, d_head)
        
        # print("Q:" ,q)
        # print("K:" ,k)
        # 4. 计算注意力分数
        # q: (batch_size, num_heads, seq_len, d_head)
        # k: (batch_size, num_heads, cache_len + seq_len, d_head)
        # attn_scores: (batch_size, num_heads, seq_len, cache_len + seq_len)
        attn_scores = torch.matmul(q, k.transpose(-2, -1)) / (self.d_head ** 0.5)
        
        # 5. 应用掩码 (如果有)
        if mask is not None:
            attn_scores = attn_scores.masked_fill(mask == 0, float('-inf'))
        
        # 6. 计算注意力权重
        # print("attn_scores: ", attn_scores)
        attn_weights = F.softmax(attn_scores, dim=-1)
        
        # 7. 应用注意力权重到值上
        # attn_weights: (batch_size, num_heads, seq_len, cache_len + seq_len)
        # v: (batch_size, num_heads, cache_len + seq_len, d_head)
        # output: (batch_size, num_heads, seq_len, d_head)
        output = torch.matmul(attn_weights, v)
        
        # 8. 合并多头
        # output: (batch_size, seq_len, num_heads, d_head)
        output = output.transpose(1, 2).contiguous()
        # output: (batch_size, seq_len, d_model)
        output = output.view(batch_size, seq_len, self.d_model)
        
        # 9. 最终线性变换
        output = self.W_o(output)
        # print("output shape", output.shape)
        # print("\n\n")
        return output, new_k_cache, new_v_cache


if __name__ == "__main__":
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
    print(f"Using device: {device}")
    import time
    embed_dim = 3
    num_heads = 1
    input_seq_len = 5
    max_iter_times = 1
    batch_size = 1
    model = MultiHeadAttentionWithKVCache(embed_dim, num_heads).to(device)
    model.eval()
    # create input of shape [bs, intput_seq_len, emebed_dim] , then iterate max_iter_times（do decode）
    # do this operation with and without KVCache
    prefill_seqs = torch.randn(batch_size, input_seq_len, embed_dim).to(device)
    decode_input = []
    for i in range(max_iter_times):
        decode_input.append(torch.randn(batch_size, 1, embed_dim).to(device))
    output_no_cache = []
    output_with_cache =[]
    X = prefill_seqs.clone()
    no_cache_start = time.perf_counter()
    pre_timestamp = time.perf_counter()
    no_cache_time = []
    for i in range(max_iter_times):
        
        output, _, _ = model(X)
        no_cache_time.append(time.perf_counter() - pre_timestamp); pre_timestamp = time.perf_counter()
        output_no_cache.append(output[:,-1,:].view(batch_size, 1, embed_dim))
        # output_no_cache.append(output[:,-1,:].view(batch_size, 1, embed_dim))
        X = torch.cat([X, decode_input[i]], dim = 1)
        no_cache_time.append(time.perf_counter() - pre_timestamp); pre_timestamp = time.perf_counter()
    print(f"Total time without KV cache: {no_cache_time} seconds")

    X = prefill_seqs.clone()
    with_cache_start = time.perf_counter()
    k_cache = None
    v_cache = None
    
    for i in range(max_iter_times):
        if i == 0:
            output, k_cache, v_cache = model(X, k_cache, v_cache)
            output_with_cache.append(output[:,-1,:].view(batch_size, 1, embed_dim))
        else:
            output, k_cache, v_cache = model(decode_input[i-1], k_cache, v_cache)
            output_with_cache.append(output)
    with_cache_time = time.perf_counter() - with_cache_start
    print(f"Total time with KV cache: {with_cache_time:.4f} seconds")


    for i in range(max_iter_times):
        print(output_no_cache[i])
        print(output_with_cache[i])
```
```
```



#### Questions
0. 还得是通过手搓公式的方法来进行理解：

假设我们有一个长度为3的seq,做完prefill后要预测next token 
通过embedding后，$ Q = [q0, q1, q2]^T  $ , $ K = [k0,k1,k2] $ 
$$ S = QK = [qi^Tkj] $$
通过attention计算和掩码处理后，假设我们得到的attentore score =  
$$
\begin{bmatrix}
1 & 0 & 0 \\
0.2 & 0.8 &  0 \\
0.1 & 0.2 &  0.7 \\
\end{bmatrix}
$$
那么atten和V矩阵相乘，得到 
$$
\begin{bmatrix}
v0  \\
0.2v0 + 0.8v1 \\
0.1v0 + 0.2v1 +  0.7v2\\
\end{bmatrix}
$$
且对于next token的预测，使用的输入是最后一行的0.1v0 + 0.2v1 +  0.7v2这个结果作为线性变换层的输入

#### 2. KV Cache开启前后的FLOPs差异

假设序列长度为`L`，模型维度`d`，头数`h`，头维度`d_h = d/h`，batch size为`B`：

- **无KV Cache**：
    
    - 每次计算都需要处理整个序列：`O(B*L^2*d)`
        
    - 自回归生成`N`个token的总FLOPs：`O(B*N*L^2*d)`（随着`L`增长）
        
- **有KV Cache**：
    
    - Prefill阶段：`O(B*L^2*d)`（与无Cache相同）
        
    - 解码阶段：每次只计算新token的Q与所有K的点积：`O(B*L*d)`（每个token）
        
    - 自回归生成`N`个token的总FLOPs：`O(B*L^2*d + B*N*L*d)`

1. 对于一个batch 是不是做完prefill之后，P节点的kv-cache就用不到了？-> 分析一下当前LLM是怎么管理KVCache的释放操作的
#### 3. KV Cache的内存管理

##### 内存计算：

- 每个token的KV Cache大小：`2 * B * h * L * d_h = 2 * B * L * d`（因为`h * d_h = d`）
    
- 对于`N`个token，Cache大小：`2 * B * N * d`（假设`L = N`）
    

##### 管理策略：

1. **静态分配**：
    
    - 预分配固定大小的Cache（如最大长度限制）。
        
    - 简单但可能浪费内存或限制生成长度。
        
2. **动态分配**：
    
    - 按需扩展Cache内存（如使用`torch.cat`）。
        
    - 更灵活但可能引入内存碎片。
        
3. **Block管理**（如PagedAttention）：
    
    - 将Cache划分为固定大小的Block（如每Block存储16个token的KV）。
        
    - 维护一个逻辑到物理Block的映射表。
        
    - 支持不连续的物理内存，便于共享和释放。
        

##### 释放策略：

- **Prefill阶段**：通常不需要释放，因为所有token都用于生成第一个输出。
    
- **解码阶段**：
    
    - 若支持可变输入长度（如多个并行序列），可以按序列释放。
        
    - 使用引用计数或标记-清除策略管理Block。
#### 4. Swap-in/Swap-out策略

当GPU内存不足时：

1. **最近最少使用（LRU）**：
    
    - 将最久未访问的Cache Block交换到CPU内存。
        
    - 需要时再交换回GPU。
        
2. **按重要性交换**：
    
    - 根据注意力权重或梯度信息决定保留哪些Block。
        
    - 高权重的Block保留在GPU。
        
3. **预取（Prefetch）**：
    
    - 预测下一步需要的Block提前加载。
        
    - 例如，基于当前生成的token预测下一个可能访问的Block。