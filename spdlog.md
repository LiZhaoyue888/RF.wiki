spdlog  
- harder-only纯头文件  
- 线程安全，支持多线程/单线程输出
- 支持控制台/文件多种输出位置
## 使用注意
spdlog输出是默认异步的，大部分日志都是这样。如果输出error立即刷新调用 

``
 spdlog::flush_on(spdlog::level::err); //当出现err级别立即刷新
``

#### 其他特点
- 不建议使用DLL
- 没有异常处理，不抛出异常

## Qt Steam redirection issue.