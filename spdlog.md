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
### 代码使用示例，方便后续直接复制用
``c++
void init_spdlog(char** argv)
{
    //pythonTest();
    try
    {
        QString exePath = QString(argv[0]);
        QString exeDir = QFileInfo(exePath).absolutePath();
        QString exeName = QFileInfo(exePath).fileName();
        QString log_filename = QString("/logs/%1-log.txt").arg(exeName);
        auto log_path = QString(exeDir + log_filename).toStdString();

        auto file_logger = spdlog::basic_logger_mt("file_log", log_path);

        spdlog::flush_on(spdlog::level::err);
        spdlog::set_default_logger(file_logger);
        spdlog::set_pattern("[%Y-%m-%d %H:%M:%S.%e] [#%t] [%l] %v");

        qDebug() << "log file path:" << log_path.c_str();

        spdlog::info(" global infoHell222{}!", "World");
    }
    catch (const spdlog::spdlog_ex &ex)
    {
        std::cout << "Log initialization failed: " << ex.what() << std::endl;
    }
}
``