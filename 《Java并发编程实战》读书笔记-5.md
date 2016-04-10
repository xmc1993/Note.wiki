# 基础构建模块
## 同步容器类
* 同步容器类包括Vector和HashTable，二者是早期JDK的一部分，此外还包括在JDK1.2中添加的一些功能相似的类，这些同步的封装类是由Collections.synchroniziedXxx等工厂方法创建的。这些类实现线程安全的方式是：将它们的状态封装起来，并对每个共有方法都进行同步。
* 重点：迭代器与ConcurrentModificationException “及时失败”设计 但这种设计师在没有同步的情况下进行的，因此可能会看到失效的计数值，从而降低并发修改操作的检测代码对程序性能带来的影响？？？（在单线程代码中国也可能会抛出ConcurrentModificationException异常。当对象直接从容器中删除而不是通过Iterator.remove来删除时，就会抛出这个异常。
* hashCode、equals、containsAll、removeAll、retainAll、以及容器作为参数的构造函数等，都会对容器进行迭代，因此可能会抛出ConcurrentModificationException

## 并发容器
* Java5.0提供了多种并发容器类来改进同步容器的性能。
* 并发容器是针对多个线程并发访问设计的。 ConcurrentHashMap替代同步且基于散列的Map 以及CopyOnWriteArrayList用于在遍历操作为主要操作的情况下替代同步List。 And so on...
* 同步容器执行每个操作都持有一个锁。但是ConcurrentHashMap采用了一种完全不同的加锁策略来提供更高的并发性和伸缩性，采用了粒度更加细的加锁机制来实现更大程度上的共享。这种机制成为分段锁（Lock Striping）。在这种机制中，任意数量的读取线程可以并发地访问Map，执行读取操作的线程和执行写入操作的线程可以并发地访问Map，一定数量的写入线程可以并发地修改Map。不会抛出ConcurrentModificationException，因此迭代不用加锁。
* 但是！！ ConcurrentHashMap有弱一致性，而非“及时失败”。弱一致性的迭代器可以容忍并发的修改，当创建迭代器时会遍历已有的元素，但可以（并不保证）在迭代器被构造够将修改反映给容器。
* CopyOnWriteArrayList:CopyOnWrite容器即写时复制的容器。通俗的理解是当我们往一个容器添加元素的时候，不直接往当前容器添加，而是先将当前容器进行Copy，复制出一个新的容器，然后新的容器里添加元素，添加完元素之后，再将原容器的引用指向新的容器。这样做的好处是我们可以对CopyOnWrite容器进行并发的读，而不需要加锁，因为当前容器不会添加任何元素。所以CopyOnWrite容器也是一种读写分离的思想，读和写不同的容器。
* 当迭代操作远远多于修改操作时，才应该使用“写入时复制容器”。

## 阻塞队列和生产者消费者模式
* 完美解决生产者消费者问题——BlockingQueue  
* BlockingQueue有三种实现ArrayBlockingQueue、LinkedBlockingQueue、SynchronousQueue
* SynchronousQueue与其他的队列不同，它维护一组线程，这些线程在等待把元素加入或者移出队列。直接将生产者的产物交给消费者处理，而不存在中间的存取状态。put和take会一直阻塞，仅当有足够多的消费者，并且总是有一个消费者准备好获取交付的工作时，才适合使用同步队列。
```
public class FileCrawler implements Runnable(){
    private final BlockingQueue<File> fileQueue;
    private final FileFilter fileFilter;
    private final File root;
    ...
    public void run(){
        try{crawl(root);
        }catch(InterruptedException e){
                 
            }
    }
```
