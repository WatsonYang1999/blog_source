
C++ linux开发

## linux vitual memery layout

4GB的那个图：

kernel space: 1gb，用户代码不能写否则段错误

stack (向下增长)

Memory Mapping Segment 映射*.so 

Heap"

BSS segment: 未初始化的变量(static char* userName);

Data segment: 初始化的static variables: example： static char* str = "ABC";

Text Segment: 二进制image

![Process Memory Layout](/images/process-memory-layout.png)

## dynamic memory management:

### malloc

在 Linux 中，内存分配涉及以下系统调用：

- **brk/sbrk**：
  - 调整数据段（heap）的顶部地址。
  - 用于小块内存分配的扩展堆。
- **mmap/munmap**：
  - 用于分配大块内存。
  - 分配的内存独立于堆，不受 `brk/sbrk` 控制。

##### 内存分配的结构

- 当你调用 `malloc` 时，比如：

  ```
  c
  
  
  CopyEdit
  int* arr = (int*)malloc(10 * sizeof(int));
  ```

  内存管理器实际上分配的内存比请求的要多：

  - 用户请求的大小：`10 * sizeof(int)`。
  - 额外的元数据空间，用于存储分配信息，如分配块的大小。

  一个典型的内存布局如下：

  ```
  css
  
  
  CopyEdit
  [元数据][用户数据区域]
  ```

  - **元数据**：记录内存块的大小、状态（已分配/空闲）等。
  - **用户数据区域**：返回给用户的指针地址。

  `malloc` 返回的指针是指向用户数据区域的起始位置，而元数据存储在这块内存的前面，用户无法直接访问。



### free

##### free 传入参数是一个地址是怎么做到free一整个内存块的

- **free** 通过内存块前的元数据知道需要释放的整个内存块大小。
- **连续性保证**：`malloc` 保证了分配内存块的连续性，`free` 只需释放记录的整块内存。
- 对于复杂数据结构（如多维数组），需要按块分别释放，因为每次分配的内存块都有独立的元数据记录。

#### 多维数组的free

如果数组是动态分配的多维数组，或者使用的是指针数组，例如：

```
int** arr = (int**)malloc(10 * sizeof(int*));
for (int i = 0; i < 10; i++) {
    arr[i] = (int*)malloc(5 * sizeof(int));
}
```

在这种情况下，释放内存需要用户手动释放每个子数组：

```
for (int i = 0; i < 10; i++) {
    free(arr[i]); // 释放每个子数组
}
free(arr); // 释放指针数组
```

这是因为每个子数组是单独分配的，元数据仅记录单块内存的大小。

#### 管理策略：

- **分割（Splitting）**：大块内存可能被分割为更小的块以满足分配需求。
- **合并（Coalescing）**：相邻的空闲块可能会被合并为更大的块。
- **碎片化**：频繁分配和释放可能导致内存碎片化，降低内存利用率。

**内存池（Memory Pool）**：减少频繁的 `malloc`/`free` 开销，这一点可以细致的了解一下.