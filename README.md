# Reader–writer synchronization

Java concurrency coursework: a reader–writer lock built from two semaphores, with a console demo. Readers can hold the lock together; a writer gets exclusive access.

## How it works

`ReadWriteLock` in `Test.java` uses:

- `readerLock`, which protects the count of active readers.
- `writerLock`, held either by one writer or by the group of active readers. The first reader acquires it and the last reader releases it.

The demo submits 4 writer and 5 reader tasks to an `ExecutorService`. Each task repeatedly takes the lock, prints a start message, holds the lock for two seconds, prints a finish message, releases it and pauses for one second. The messages show which threads are reading or writing.

## Run

With a Java JDK available:

```sh
javac Test.java
java Test
```

The workers loop indefinitely. Stop the demo with Ctrl+C; the executor `shutdown()` call does not cancel running tasks.

`Test.java` compiles and runs with OpenJDK 21 (checked in December 2026).

## Files

| File | Content |
|---|---|
| `Test.java` | The working lock and demo |
| `Test2.java` | An unfinished scaffold with empty lock methods, not an alternative implementation. It declares `public class Test`, so `javac` rejects it under its current file name; compile only `Test.java` |
| `The Reader Writer Problem.docx` | Short written report on the semaphore-based solution |

## Limitations

This is an educational demonstration; for production code use Java's concurrency utilities such as `ReentrantReadWriteLock`.

- Readers have preference: while readers keep overlapping, a writer can wait indefinitely. The semaphores are not fair, so no waiting bound is guaranteed.
- Releases are not protected by `finally` blocks, so an interrupted thread can leave the lock held. The demo itself does not interrupt its workers.
