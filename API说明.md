## Redis命令执行接口

- URL：`/cmd`
- 请求方式：POST
- 请求参数：
  - cmd：Redis命令名称
  - params：命令参数，多个参数以空格分隔
- 响应数据：JSON字符串

## Redis服务器指标统计数据

- URL：`/stat`
- 请求方式：GET
- 请求参数：
  - name：指标名称 - connected_client（当前客户端连接数）、used_memory（当前占用的内存）
  - begin_time：开始时间（时间戳）
  - end_time：结束时间（时间戳）
- 响应数据：JSON字符串（对象数据），每个对象包含两个字段：`value`和`created_time`