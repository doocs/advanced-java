# 如何限流？在工作中是怎么做的？说一下具体的实现？

## 什么是限流

> 限流可以认为服务降级的一种，限流就是限制系统的输入和输出流量已达到保护系统的目的。一般来说系统的吞吐量是可以被测算的，为了保证系统的稳定运行，一旦达到的需要限制的阈值，就需要限制流量并采取一些措施以完成限制流量的目的。比如：延迟处理，拒绝处理，或者部分拒绝处理等等。

## 限流方法

### 计数器

#### 实现方式

固定窗口计数器把时间划分为长度相同的窗口，每个窗口最多放行指定数量的请求。下面的示例从创建计数器时开始计时，每秒最多放行 10 次。判断是否需要重置窗口、检查额度和计数要在同一把锁内完成。

```java
import java.util.concurrent.TimeUnit;

public class Counter {
    private final int limit = 10;
    private final long window = TimeUnit.SECONDS.toNanos(1);
    private long start = System.nanoTime();
    private int count;

    public synchronized boolean limit() {
        long elapsed = System.nanoTime() - start;
        if (elapsed >= window) {
            // 跳过已经结束的完整窗口，保留当前窗口的起点
            start += elapsed / window * window;
            count = 0;
        }
        if (count >= limit) {
            return false;
        }
        count++;
        return true;
    }
}
```

劣势：

假设计数器在整秒时重置。第一个窗口的最后 10 毫秒放行了 10 次请求，第二个窗口的前 10 毫秒又放行了 10 次。两个窗口都没有超限，但在这 20 毫秒内一共放行了 20 次请求。

### 滑动窗口

#### 实现方式

滑动窗口限制的是最近一段时间内的请求数。例如，要求最近 1 秒最多放行 10 次请求，可以把每次放行的时间存入队列。新请求到来时，先移除距今至少 1 秒的记录，再判断是否还有额度。被拒绝的请求不入队。

下面用 `new TimeWindow(10, 1)` 表示这个限制，调用 `take()` 返回 `true` 表示放行。队列最多保留 `max` 条记录，无需后台线程清理。如果请求量很大，也可以把窗口分成若干个时间段，每段只保存一个计数器，用较低的时间精度换取更小的存储开销。

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.concurrent.TimeUnit;

public class TimeWindow {
    private final Deque<Long> queue = new ArrayDeque<>();
    private final long window;
    private final int max;

    public TimeWindow(int max, int seconds) {
        if (max <= 0 || seconds <= 0) {
            throw new IllegalArgumentException("max and seconds must be positive");
        }
        this.max = max;
        this.window = TimeUnit.SECONDS.toNanos(seconds);
    }

    public synchronized boolean take() {
        long now = System.nanoTime();
        while (!queue.isEmpty() && now - queue.peekFirst() >= window) {
            queue.removeFirst();
        }
        if (queue.size() >= max) {
            return false;
        }
        queue.addLast(now);
        return true;
    }
}
```

### Leaky Bucket 漏桶

#### 实现方式

下面用漏桶判断请求能否入桶。桶初始为空，容量为 10，每过 100 毫秒漏出一个单位，桶满时拒绝新请求。这里的 `limit()` 只判断能否接收请求，实际按固定速率处理请求还需要消费者。

```java
import java.util.concurrent.TimeUnit;

public class LeakBucket {
    private final int capacity = 10;
    private final long interval = TimeUnit.MILLISECONDS.toNanos(100);
    private long last = System.nanoTime();
    private int size;

    public synchronized boolean limit() {
        long leaked = (System.nanoTime() - last) / interval;
        size = (int) Math.max(0, size - leaked);
        last += leaked * interval;
        if (size >= capacity) {
            return false;
        }
        size++;
        return true;
    }
}
```

### Token Bucket 令牌桶

#### 实现方式

令牌桶以固定速率补充令牌，达到容量后不再累积。每次放行请求消耗一个令牌。下面的桶初始有 10 个令牌，每过 100 毫秒补充一个。和上面的漏桶一样，只推进完整的时间间隔，剩余时间留到下次计算。

```java
import java.util.concurrent.TimeUnit;

public class TokenBucket {
    private final int capacity = 10;
    private final long interval = TimeUnit.MILLISECONDS.toNanos(100);
    private long last = System.nanoTime();
    private int tokens = capacity;

    public synchronized boolean limit() {
        long added = (System.nanoTime() - last) / interval;
        tokens = (int) Math.min(capacity, tokens + added);
        last += added * interval;
        if (tokens == 0) {
            return false;
        }
        tokens--;
        return true;
    }
}
```

## 工作中的使用

### spring cloud gateway

-   spring cloud gateway 默认使用 redis 进行限流，笔者一般只是修改修改参数属于拿来即用，并没有去从头实现上述那些算法。

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis-reactive</artifactId>
</dependency>
```

```yaml
spring:
    cloud:
        gateway:
            routes:
                - id: requestratelimiter_route

                  uri: lb://pigx-upms
                  order: 10000
                  predicates:
                      - Path=/admin/**

                  filters:
                      - name: RequestRateLimiter

                        args:
                            redis-rate-limiter.replenishRate: 1 # 令牌桶的容积
                            redis-rate-limiter.burstCapacity: 3 # 流速 每秒
                            key-resolver: '#{@remoteAddrKeyResolver}' #SPEL表达式去的对应的bean

                      - StripPrefix=1
```

```java
@Bean
KeyResolver remoteAddrKeyResolver() {
    return exchange -> Mono.just(exchange.getRequest().getRemoteAddress().getHostName());
}
```

### sentinel

-   通过配置来控制每个 url 的流量

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

```yaml
spring:
    cloud:
        nacos:
            discovery:
                server-addr: localhost:8848
        sentinel:
            transport:
                dashboard: localhost:8080
                port: 8720
            datasource:
                ds:
                    nacos:
                        server-addr: localhost:8848
                        dataId: spring-cloud-sentinel-nacos
                        groupId: DEFAULT_GROUP
                        rule-type: flow
                        namespace: xxxxxxxx
```

-   配置内容在 nacos 上进行编辑

```json
[
    {
        "resource": "/hello",
        "limitApp": "default",
        "grade": 1,
        "count": 1,
        "strategy": 0,
        "controlBehavior": 0,
        "clusterMode": false
    }
]
```

-   resource：资源名，即限流规则的作用对象。
-   limitApp：流控针对的调用来源，若为 default 则不区分调用来源。
-   grade：限流阈值类型，QPS 或线程数模式，0 代表根据并发数量来限流，1 代表根据 QPS 来进行流量控制。
-   count：限流阈值
-   strategy：判断的根据是资源自身，还是根据其它关联资源 (refResource)，还是根据链路入口
-   controlBehavior：流控效果（直接拒绝 / 排队等待 / 慢启动模式）
-   clusterMode：是否为集群模式

### 总结

> sentinel 和 spring cloud gateway 两个框架都是很好的限流框架， 但是在我使用中还没有将[spring-cloud-alibaba](https://github.com/alibaba/spring-cloud-alibaba)接入到项目中进行使用， 所以我会选择**spring cloud gateway**， 当接入完整的或者接入 Nacos 项目使用 setinel 会有更加好的体验.
