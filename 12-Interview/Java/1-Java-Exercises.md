# Java Core Exercises — Practice Problems

This file contains practical exercises for interview preparation. Each exercise includes difficulty, goal, hints, and what interviewers typically check.

1) Array / Strings — First Unique Character
- Difficulty: Easy
- Task: Given a string, return the index of the first non-repeating character. If none, return -1.
- Hints: Use frequency map (int[256] or HashMap), single pass + index tracking.
- Interview checks: time/space complexity, correctness on edge cases, clean code.

2) LRU Cache
- Difficulty: Medium
- Task: Implement LRU cache with `get(key)` and `put(key, value)` in O(1).
- Hints: Use `LinkedHashMap` or combination of `HashMap` + doubly-linked list.
- Interview checks: concurrency considerations (thread-safety), eviction policy correctness.

3) Producer-Consumer (BlockingQueue)
- Difficulty: Medium
- Task: Implement a producer-consumer using `BlockingQueue` with multiple producers and consumers, support graceful shutdown.
- Hints: Use `ArrayBlockingQueue` or `LinkedBlockingQueue`, use poison-pill pattern for shutdown.
- Interview checks: thread-safety, resource cleanup, deadlock avoidance.

4) Thread-safe Singleton / Double-checked locking
- Difficulty: Easy
- Task: Implement singleton ensuring safe publication under Java Memory Model.
- Hints: Use `enum`-based singleton or `volatile` + double-checked locking.
- Interview checks: understanding of `volatile`, JMM, and safe initialization.

5) Concurrent Counter with High Contention
- Difficulty: Medium
- Task: Implement high-throughput counter for many threads incrementing; compare `synchronized`, `AtomicLong`, and `LongAdder`.
- Hints: Measure contention; prefer `LongAdder` for high contention.
- Interview checks: performance trade-offs and measurement methodology.

6) Memory Leak Detective (Practical)
- Difficulty: Hard
- Task: Given a small server app that gradually OOMs, demonstrate how you'd gather evidence and identify leak suspects.
- Hints: Capture heap dump (MAT), look for large retained sets, check static collections and caches, examine thread locals.
- Interview checks: debugging approach, tools knowledge (jmap, jcmd, JFR, MAT), reasoning, remediation plan.

7) Design: Scalable Cache (System Design mini)
- Difficulty: Medium-Hard
- Task: Design a cache for session data with eviction, persistence to a backing store, and multi-region availability.
- Hints: Discuss caching tiers (L1 local + L2 Redis), consistency trade-offs, TTLs, invalidation strategies.
- Interview checks: trade-off awareness, availability vs consistency, scaling approaches.

8) Serialization / Deserialization Challenge
- Difficulty: Medium
- Task: Design a compact and extensible serialization format for events; implement serializer/deserializer for a few types.
- Hints: Consider Protobuf/Avro vs JSON; versioning strategy.
- Interview checks: backward compatibility and schema evolution thinking.

9) Algorithm: Merge K Sorted Lists
- Difficulty: Medium
- Task: Merge `k` sorted linked lists into one sorted list. Optimize for time and memory.
- Hints: Use min-heap (PriorityQueue) of size k.
- Interview checks: complexity analysis and clean implementation.

10) Bonus: Debugging in Production Scenario (Write-Up)
- Difficulty: Hard
- Task: Write a short plan describing steps to debug a production service that shows increased latency and periodic spikes in CPU.
- Hints: Include metrics to inspect, sampling (JFR), thread dumps, flamegraphs, and rollbacks/traffic shaping.
- Interview checks: systematic approach, risk mitigation, and rollback planning.

---

Practice tips:
- Implement tests (JUnit) for each exercise.
- Time-box practice sessions (45–90 minutes).
- Explain trade-offs and complexity verbally as you code.

**Last Updated: February 8, 2026**
