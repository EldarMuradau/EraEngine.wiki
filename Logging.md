## Debug
To debug a message you can use `class Debug`. Which provides this methods:

    void Log(string message, LogLevel level = LogLevel.Normal)
    void LogError(string message)

To set log level you can use this enum:

    enum LogLevel
    {
        Normal,
        Warning,
        Error
    }