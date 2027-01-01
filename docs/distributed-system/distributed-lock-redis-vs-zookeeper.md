# Redis vs Zookeeper 实现分布式锁

## 面试题

一般实现分布式锁都有哪些方式？使用 Redis 如何设计分布式锁？使用 zk 来设计分布式锁可以吗？这两种分布式锁的实现方式哪种效率比较高？

## 面试官心理分析

其实一般问问题，都是这么问的，先问问你 zk，然后其实是要过渡到 zk 相关的一些问题里去，比如分布式锁。因为在分布式系统开发中，分布式锁的使用场景还是很常见的。

## 面试题剖析

### Redis 分布式锁

官方叫做 `RedLock` 算法，是 Redis 官方支持的分布式锁算法。

这个分布式锁有 3 个重要的考量点：

-   互斥（只能有一个客户端获取锁）
-   不能死锁
-   容错（只要大部分 Redis 节点创建了这把锁就可以）

#### Redis 最普通的分布式锁

第一个最普通的实现方式，就是在 Redis 里使用 `SET key value [EX seconds] [PX milliseconds] NX` 创建一个 key，这样就算加锁。其中：

-   `NX`：表示只有 `key` 不存在的时候才会设置成功，如果此时 redis 中存在这个 `key`，那么设置失败，返回 `nil`。
-   `EX seconds`：设置 `key` 的过期时间，精确到秒级。意思是 `seconds` 秒后锁自动释放，别人创建的时候如果发现已经有了就不能加锁了。
-   `PX milliseconds`：同样是设置 `key` 的过期时间，精确到毫秒级。

比如执行以下命令：

```r
SET resource_name my_random_value PX 30000 NX
```

释放锁就是删除 key ，但是一般可以用 `lua` 脚本删除，判断 value 一样才删除：

```lua
-- 删除锁的时候，找到 key 对应的 value，跟自己传过去的 value 做比较，如果是一样的才删除。
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

为啥要用 `random_value` 随机值呢？因为如果某个客户端获取到了锁，但是阻塞了很长时间才执行完，比如说超过了 30s，此时可能已经自动释放锁了，此时可能别的客户端已经获取到了这个锁，要是你这个时候直接删除 key 的话会有问题，所以得用随机值加上面的 `lua` 脚本来释放锁。

但是这样是肯定不行的。因为如果是普通的 Redis 单实例，那就是单点故障。或者是 Redis 普通主从，那 Redis 主从异步复制，如果主节点挂了（key 就没有了），key 还没同步到从节点，此时从节点切换为主节点，别人就可以 set key，从而拿到锁。

#### RedLock 算法

这个场景是假设有一个 Redis cluster，有 5 个 Redis master 实例。然后执行如下步骤获取一把锁：

1. 获取当前时间戳，单位是毫秒；
2. 跟上面类似，轮流尝试在每个 master 节点上创建锁，超时时间较短，一般就几十毫秒（客户端为了获取锁而使用的超时时间比自动释放锁的总时间要小。例如，如果自动释放时间是 10 秒，那么超时时间可能在 `5~50` 毫秒范围内）；
3. 尝试在**大多数节点**上建立一个锁，比如 5 个节点就要求是 3 个节点 `n / 2 + 1` ；
4. 客户端计算建立好锁的时间，如果建立锁的时间小于超时时间，就算建立成功了；
5. 要是锁建立失败了，那么就依次之前建立过的锁删除；
6. 只要别人建立了一把分布式锁，你就得**不断轮询去尝试获取锁**。

![redis-redlock](./images/redis-redlock.png)

[Redis 官方](https://redis.io/)给出了以上两种基于 Redis 实现分布式锁的方法，详细说明可以查看：https://redis.io/topics/distlock 。

### zk 分布式锁

假设两个请求都要更新商品 1。最简单的做法是让它们竞争同一个临时节点 `/product-lock-1`，谁创建成功，谁就能执行任务。其他请求监听这个节点，收到通知后再尝试创建。即使多个请求同时被唤醒，也只有一个能创建成功。

下面两个 Java 示例都为一次加锁单独创建 ZooKeeper 会话。任务结束、抛出异常或等待被中断时，`try-with-resources` 会关闭会话，ZooKeeper 随之清理这个会话创建的临时节点。示例中的 30 秒是请求的会话超时时间，等待 30 秒并不表示拿到了锁。

```java
import java.io.IOException;
import java.util.concurrent.CountDownLatch;
import org.apache.zookeeper.CreateMode;
import org.apache.zookeeper.KeeperException;
import org.apache.zookeeper.ZooDefs;
import org.apache.zookeeper.ZooKeeper;

public class ZooKeeperSession {
    public static void withLock(String address, long productId, Runnable task)
            throws IOException, KeeperException, InterruptedException {
        String path = "/product-lock-" + productId;
        try (ZooKeeper zk = new ZooKeeper(address, 30000, event -> {})) {
            while (true) {
                try {
                    zk.create(path, new byte[0], ZooDefs.Ids.OPEN_ACL_UNSAFE, CreateMode.EPHEMERAL);
                    break;
                } catch (KeeperException.NodeExistsException busy) {
                    CountDownLatch changed = new CountDownLatch(1);
                    // 注册监听时节点可能已经被删除，此时直接重试。
                    if (zk.exists(path, event -> changed.countDown()) != null) {
                        changed.await();
                    }
                }
            }
            task.run();
        }
    }
}
```

竞争者多了，每次释放锁都会唤醒一批请求。可以改用**临时顺序节点**，让每个请求只监听自己的前一个节点。

假设已为商品 1 创建好持久节点 `/locks/1`，下面只存放这把锁的排队节点。A、B、C 依次创建了 `lock-0000000000`、`lock-0000000001`、`lock-0000000002`。如果 B 在等待时退出，C 会收到通知，但 A 仍然持有锁。因此，按 [ZooKeeper 的加锁流程](https://zookeeper.apache.org/doc/current/developer/recipes/#locks)，C 要重新读取队列，发现前面还有 A，就继续监听 A。只有自己的节点排在第一位时，才可以执行任务。

```java
import java.io.IOException;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.CountDownLatch;
import org.apache.zookeeper.CreateMode;
import org.apache.zookeeper.KeeperException;
import org.apache.zookeeper.ZooDefs;
import org.apache.zookeeper.ZooKeeper;

public class ZooKeeperDistributedLock {
    public static void withLock(String address, long productId, Runnable task)
            throws IOException, KeeperException, InterruptedException {
        String root = "/locks/" + productId;
        try (ZooKeeper zk = new ZooKeeper(address, 30000, event -> {})) {
            String path = zk.create(root + "/lock-", new byte[0], ZooDefs.Ids.OPEN_ACL_UNSAFE,
                    CreateMode.EPHEMERAL_SEQUENTIAL);
            String mine = path.substring(root.length() + 1);
            while (true) {
                List<String> nodes = zk.getChildren(root, false);
                Collections.sort(nodes);
                int index = nodes.indexOf(mine);
                if (index < 0) {
                    throw new KeeperException.NoNodeException(path);
                }
                if (index == 0) {
                    task.run();
                    return;
                }

                String previous = root + "/" + nodes.get(index - 1);
                CountDownLatch changed = new CountDownLatch(1);
                if (zk.exists(previous, event -> changed.countDown()) != null) {
                    changed.await();
                }
            }
        }
    }
}
```

两个例子只演示竞争和排队过程，使用了开放的 ACL。连接丢失等异常直接交给调用方处理。实际使用时还需要考虑访问控制、会话失效和创建结果不确定等问题。

例如，客户端因长时间 GC 暂停，ZooKeeper 可能已判定其会话过期并删除临时节点。另一个客户端此时可以拿到锁，但原客户端从 GC 恢复后仍可能继续执行任务。JVM 调优可以降低长时间停顿的概率，无法保证旧任务一定停止。[#209](https://github.com/doocs/advanced-java/issues/209)

### redis 分布式锁和 zk 分布式锁的对比

-   redis 分布式锁，其实**需要自己不断去尝试获取锁**，比较消耗性能。
-   zk 分布式锁，获取不到锁，注册个监听器即可，不需要不断主动尝试获取锁，性能开销较小。

如果持锁的客户端崩溃，设置了过期时间的 Redis 锁可以等到键过期后释放。ZooKeeper 则在[会话过期](https://zookeeper.apache.org/doc/current/developer/programmers-guide/sessions/)时删除该会话创建的临时节点。短暂断开连接时，会话可能仍然有效。

Redis 分布式锁大家没发现好麻烦吗？遍历上锁，计算时间等等......zk 的分布式锁语义清晰实现简单。

所以先不分析太多的东西，就说这两点，我个人实践认为 zk 的分布式锁比 Redis 的分布式锁牢靠、而且模型简单易用。
