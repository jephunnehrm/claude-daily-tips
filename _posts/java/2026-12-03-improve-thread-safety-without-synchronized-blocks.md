---
layout: post
title: "Improve Thread Safety Without Synchronized Blocks"
date: 2026-12-03
type: how-to
summary: "Learn to replace `synchronized` blocks with `ConcurrentHashMap` and `AtomicReference` for better concurrency in Java."
image: "/claude-daily-tips/assets/images/java-2026-12-03-improve-thread-safety-without-synchronized-blocks.jpg"
tags:
  - java
  - spring
  - devtools
  - claude-code
---



![Improve Thread Safety Without Synchronized Blocks](/claude-daily-tips/assets/images/java-2026-12-03-improve-thread-safety-without-synchronized-blocks.jpg)



You're working on a multithreaded Java application, perhaps a Spring Boot microservice, and you've identified performance bottlenecks around `synchronized` blocks. While `synchronized` ensures thread safety, its coarse-grained locking can lead to significant contention, blocking threads and hindering scalability in high-throughput scenarios, especially when managing shared, mutable state. Manually managing locks can also introduce complexity and potential for errors like deadlocks or race conditions if not implemented with utmost care.

Modern Java provides powerful concurrency utilities that can often replace `synchronized` blocks with superior throughput. For managing concurrent collections, `java.util.concurrent.ConcurrentHashMap` is a prime example. It offers thread-safe operations like `putIfAbsent`, `compute`, and `merge` designed for concurrent access. These methods allow multiple threads to modify different parts of the map simultaneously without blocking each other, as the internal structure is segmented and uses fine-grained locking. For individual variables requiring atomic updates, `java.util.concurrent.atomic.AtomicReference` and its primitive counterparts provide similar benefits, enabling operations like `compareAndSet` for thread-safe, non-blocking modifications.

Let's refactor a common pattern: incrementing a counter stored in a `HashMap` protected by a `synchronized` block. Instead, we can leverage `ConcurrentHashMap` with its atomic `computeIfAbsent` method, which is more idiomatic for this use case than `compute` when initially creating entries.

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

public class CounterService {

    // Old, synchronized way (commented out for illustration)
    /*
    private final Map<String, Integer> synchronizedCounter = new HashMap<>();
    public void incrementSynchronized(String key) {
        synchronized (synchronizedCounter) {
            synchronizedCounter.merge(key, 1, Integer::sum);
        }
    }
    */

    // New, concurrent way
    private final ConcurrentHashMap<String, AtomicInteger> concurrentCounter = new ConcurrentHashMap<>();

    public void incrementConcurrent(String key) {
        // computeIfAbsent atomically gets or creates the AtomicInteger for the key.
        // Then, incrementAndGet atomically increments the value within the AtomicInteger.
        concurrentCounter.computeIfAbsent(key, k -> new AtomicInteger(0)).incrementAndGet();
    }

    public int getCount(String key) {
        AtomicInteger count = concurrentCounter.get(key);
        return count == null ? 0 : count.get();
    }
}
```

The "why" behind this improvement lies in the underlying implementation. `ConcurrentHashMap` segments its internal table, allowing concurrent operations on different segments. When `computeIfAbsent` is called, it acquires locks only on the specific segment containing the key (or where the key will be inserted). The `AtomicInteger` then provides hardware-level atomic operations for its own value, avoiding the need for explicit Java-level locks around the increment itself. This fine-grained concurrency dramatically reduces contention compared to a single `synchronized` block on the entire `HashMap`.

While `ConcurrentHashMap` and `AtomicInteger` are powerful, remember their limitations. `ConcurrentHashMap`'s atomic operations guarantee atomicity for operations on a *single entry*. If your logic requires atomicity across *multiple entries* or involves complex multi-step updates that must succeed or fail as a single unit, you may still need explicit locking, perhaps with `ReentrantLock` for more control, or consider external synchronization mechanisms. This approach is best suited for scenarios where independent updates to distinct map entries are the norm.
