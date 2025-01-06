spdlog  
- harder-only纯头文件  
- 线程安全，支持多线程/单线程输出
- 支持控制台/文件多种输出位置
## 使用注意
spdlog输出是默认异步的，如果想要输出error级别日志立即刷新调  

``
 spdlog::flush_on(spdlog::level::err); //当出现err级别立即刷新  
``  
spdlog::info("123");使用全局日志记录器，默认输出到控制台
#### 其他特点
- 不建议使用DLL
- 没有异常处理，不抛出异常
- 默认等到缓冲区满了才刷新到文件

## Qt Steam redirection issue.