* 判断是否是UI线程

    ```java
    Looper.getMainLooper().getThread() == Thread.currentThread()
    ```