## NSQD启动主要做了哪些事情
  * 启动TCP服务端
  * 启动HTTP服务端
  * 启动HTTPS服务端
  * 启保证消息至少传递一次协程
    - 协程池
    - 随机队列
      ```go
        // 这个函数的主要作用是返回maxval内长度为quantity的一个整数队列。
        func UniqRands(quantity int, maxval int) []int {
        if maxval < quantity {
	      quantity = maxval
        }
        intSlice := make([]int, maxval)
        for i := 0; i < maxval; i++ {
              intSlice[i] = i
        }
        for i := 0; i < quantity; i++ {
              j := rand.Int()%maxval + i
              // swap
              intSlice[i], intSlice[j] = intSlice[j], intSlice[i]
              maxval--
        }
        return intSlice[0:quantity]
        }

    - 消息处理函数
