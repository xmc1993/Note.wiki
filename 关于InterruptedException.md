## 关于InterrupedException的一些问题
* 当一个被中断方法抛出InterruptedException的时候中断表示位会被自动清楚所以catch InterruptedException需要调用Thread.currentThread().interrupt();来回复中断状态。

* 如果try在while循环里时，因该在catch块里重新设置一下中断标示，因为抛出InterruptedException异常后，中断标示位会自动清除，此时应该这样：
```
public void run() {  
    while (!Thread.currentThread().isInterrupted()&& more work to do) {  
        try {  
            ...  
            sleep(delay);  
        } catch (InterruptedException e) {  
            Thread.currentThread().interrupt();//重新设置中断标示  
        }  
    }  
}  
```
http://jiangzhengjun.iteye.com/blog/652269