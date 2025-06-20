PD混布存在的问题：抉择组不同的batch(prefill/decode) -> 请求平均时延和P99时延出现波动

## 业界

#### MoonCake: 

KV-Cache为中心

Prefill/Decode Pool

KVCache Pool

vllm


##### 数据传输
TCP：涉及到KVCache从显存拷贝到主机内存，肯定不行
RDMA：路径相比TCP更短，不存在拷贝开销，不存在内核态协议栈的处理开销

#### 控制信息传输
GRPC over TCP

### Reference

https://mp.weixin.qq.com/s/Zs61CDerMwI7JKbFyD001Q

https://zhuanlan.zhihu.com/p/27836625742