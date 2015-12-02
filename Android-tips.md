* 判断是否是UI线程

    ```
    Looper.getMainLooper().getThread() == Thread.currentThread()
    ```