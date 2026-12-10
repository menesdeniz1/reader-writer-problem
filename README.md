# Reader–writer synchronization

Java concurrency coursework exploring a semaphore-based reader–writer lock.

## Implementation

`Test.java` contains the implemented demonstration: an `ExecutorService` starts reader and writer tasks, a reader counter tracks concurrent readers, and semaphores coordinate access with writers. Console messages show the interleaving of the worker threads.

`Test2.java` is an earlier unfinished exercise scaffold. Its lock methods are empty and its public class name is `Test`; it is not an alternative working implementation. Do not compile both files together.

## Run the implemented example

With a Java JDK available:

```sh
javac Test.java
java Test
```

The workers loop indefinitely. Stop the demonstration with Ctrl+C; the executor shutdown call does not cancel the running tasks.

## Limitations

This is an educational demonstration, not a replacement for Java's production concurrency utilities. Fairness, starvation freedom and interruption-safe cleanup are not guaranteed. Lock release is not consistently protected by `finally` blocks, so interruption is a known area for improvement.

The lock gives readers preference: while readers keep arriving, a writer can wait indefinitely.

`Test.java` compiles and runs with OpenJDK 21 (checked in December 2026). No concurrency stress test exists.
