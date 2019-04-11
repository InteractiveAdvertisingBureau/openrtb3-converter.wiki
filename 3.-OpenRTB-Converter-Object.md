Driver class interfacing the library. Instantiated with config.

```java
Config config = …; //explained above
OpenRtbConverter openRtbConverter = new OpenRtbConverter(config);
```

This class is thread-safe, a single object can be used for the entire application across multiple threads.