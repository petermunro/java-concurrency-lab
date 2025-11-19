# Java Concurrency Lab

__Objective__: To understand and implement concurrency mechanisms in Java using Lock interface, Atomic variables, and ExecutorService.

---

## Part 1: Lock Interface

### Exercise 1.1: Getting Started with ReentrantLock

In this exercise, you'll use a `ReentrantLock` to synchronise access to a shared counter.

Follow these steps:

1. **Create a Counter Class with Lock**
   
   Complete the following class by adding lock and unlock calls to protect the counter:

   ```java
   import java.util.concurrent.locks.Lock;
   import java.util.concurrent.locks.ReentrantLock;

   public class SafeCounter {
       private int count = 0;
       private Lock lock = new ReentrantLock();

       public void increment() {
           // TODO: Acquire the lock
           try {
               count++;
           } finally {
               // TODO: Release the lock
           }
       }

       public int getCount() {
           // TODO: Acquire the lock
           try {
               return count;
           } finally {
               // TODO: Release the lock
           }
       }
   }
   ```

2. **Test the Counter with Multiple Threads**
   
   Create a main method that:
   - Creates a `SafeCounter` instance
   - Creates 5 threads, each incrementing the counter 1000 times
   - Waits for all threads to complete
   - Prints the final count (should be 5000)

<details>
<summary>Reveal Solution</summary>

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class SafeCounter {
    private int count = 0;
    private Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }

    public int getCount() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        SafeCounter counter = new SafeCounter();
        Thread[] threads = new Thread[5];

        for (int i = 0; i < 5; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 1000; j++) {
                    counter.increment();
                }
            });
            threads[i].start();
        }

        for (Thread thread : threads) {
            thread.join();
        }

        System.out.println("Final count: " + counter.getCount()); // 5000
    }
}
```
</details>

---

### Exercise 1.2: Advanced - Using ReadWriteLock (Optional)

In this exercise, you'll use a `ReadWriteLock` to allow multiple readers but only one writer.

Follow these steps:

1. **Create a Shared Resource with ReadWriteLock**
   
   Complete the following class:

   ```java
   import java.util.concurrent.locks.ReadWriteLock;
   import java.util.concurrent.locks.ReentrantReadWriteLock;

   public class SharedData {
       private String data = "Initial Data";
       private ReadWriteLock rwLock = new ReentrantReadWriteLock();

       public String readData() {
           // TODO: Acquire the read lock
           try {
               System.out.println(Thread.currentThread().getName() + " reading: " + data);
               Thread.sleep(100); // Simulate reading time
               return data;
           } catch (InterruptedException e) {
               Thread.currentThread().interrupt();
               return null;
           } finally {
               // TODO: Release the read lock
           }
       }

       public void writeData(String newData) {
           // TODO: Acquire the write lock
           try {
               System.out.println(Thread.currentThread().getName() + " writing: " + newData);
               Thread.sleep(200); // Simulate writing time
               this.data = newData;
           } catch (InterruptedException e) {
               Thread.currentThread().interrupt();
           } finally {
               // TODO: Release the write lock
           }
       }
   }
   ```

2. **Test with Multiple Readers and Writers**
   
   Create a main method that:
   - Creates a `SharedData` instance
   - Creates 3 reader threads and 2 writer threads
   - Observe that multiple readers can read simultaneously, but writers have exclusive access

<details>
<summary>Reveal Solution</summary>

```java
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class SharedData {
    private String data = "Initial Data";
    private ReadWriteLock rwLock = new ReentrantReadWriteLock();

    public String readData() {
        rwLock.readLock().lock();
        try {
            System.out.println(Thread.currentThread().getName() + " reading: " + data);
            Thread.sleep(100);
            return data;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return null;
        } finally {
            rwLock.readLock().unlock();
        }
    }

    public void writeData(String newData) {
        rwLock.writeLock().lock();
        try {
            System.out.println(Thread.currentThread().getName() + " writing: " + newData);
            Thread.sleep(200);
            this.data = newData;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            rwLock.writeLock().unlock();
        }
    }

    public static void main(String[] args) {
        SharedData sharedData = new SharedData();

        // Create reader threads
        for (int i = 1; i <= 3; i++) {
            int readerId = i;
            new Thread(() -> {
                sharedData.readData();
            }, "Reader-" + readerId).start();
        }

        // Create writer threads
        for (int i = 1; i <= 2; i++) {
            int writerId = i;
            new Thread(() -> {
                sharedData.writeData("Data from Writer-" + writerId);
            }, "Writer-" + writerId).start();
        }
    }
}
```
</details>

---

## Part 2: Atomic Variables

### Exercise 2.1: Getting Started with AtomicInteger

In this exercise, you'll use an `AtomicInteger` to safely increment a counter without explicit locks.

Follow these steps:

1. **Create a Counter Using AtomicInteger**
   
   Complete the following class:

   ```java
   import java.util.concurrent.atomic.AtomicInteger;

   public class AtomicCounter {
       private AtomicInteger count = new AtomicInteger(0);

       public void increment() {
           // TODO: Use the atomic increment method
       }

       public int getCount() {
           // TODO: Return the current value
           return 0;
       }
   }
   ```

2. **Test with Multiple Threads**
   
   Create a main method that:
   - Creates an `AtomicCounter` instance
   - Creates 10 threads, each incrementing the counter 1000 times
   - Waits for all threads to complete
   - Prints the final count (should be 10000)

<details>
<summary>Reveal Solution</summary>

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicCounter {
    private AtomicInteger count = new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }

    public static void main(String[] args) throws InterruptedException {
        AtomicCounter counter = new AtomicCounter();
        Thread[] threads = new Thread[10];

        for (int i = 0; i < 10; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 1000; j++) {
                    counter.increment();
                }
            });
            threads[i].start();
        }

        for (Thread thread : threads) {
            thread.join();
        }

        System.out.println("Final count: " + counter.getCount()); // 10000
    }
}
```
</details>

---

### Exercise 2.2: Advanced - Using AtomicReference (Optional)

In this exercise, you'll use an `AtomicReference` to safely update an object reference.

Follow these steps:

1. **Create a User Class**
   
   ```java
   public class User {
       private String name;
       private int loginCount;

       public User(String name, int loginCount) {
           this.name = name;
           this.loginCount = loginCount;
       }

       public String getName() { return name; }
       public int getLoginCount() { return loginCount; }

       @Override
       public String toString() {
           return "User{name='" + name + "', loginCount=" + loginCount + "}";
       }
   }
   ```

2. **Create a UserManager with AtomicReference**
   
   Complete the following class:

   ```java
   import java.util.concurrent.atomic.AtomicReference;

   public class UserManager {
       private AtomicReference<User> currentUser = new AtomicReference<>(new User("Guest", 0));

       public void updateUser(String name) {
           // TODO: Use compareAndSet or updateAndGet to atomically update the user
           // Increment the login count each time
       }

       public User getCurrentUser() {
           return currentUser.get();
       }
   }
   ```

3. **Test with Multiple Threads**
   
   Create multiple threads that attempt to update the user simultaneously and observe the atomic behaviour.

<details>
<summary>Reveal Solution</summary>

```java
import java.util.concurrent.atomic.AtomicReference;

public class User {
    private String name;
    private int loginCount;

    public User(String name, int loginCount) {
        this.name = name;
        this.loginCount = loginCount;
    }

    public String getName() { return name; }
    public int getLoginCount() { return loginCount; }

    @Override
    public String toString() {
        return "User{name='" + name + "', loginCount=" + loginCount + "}";
    }
}

class UserManager {
    private AtomicReference<User> currentUser = new AtomicReference<>(new User("Guest", 0));

    public void updateUser(String name) {
        currentUser.updateAndGet(oldUser -> 
            new User(name, oldUser.getLoginCount() + 1)
        );
    }

    public User getCurrentUser() {
        return currentUser.get();
    }

    public static void main(String[] args) throws InterruptedException {
        UserManager manager = new UserManager();
        Thread[] threads = new Thread[5];

        String[] names = {"Alice", "Bob", "Charlie", "Diana", "Eve"};

        for (int i = 0; i < 5; i++) {
            final String name = names[i];
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 100; j++) {
                    manager.updateUser(name);
                }
            });
            threads[i].start();
        }

        for (Thread thread : threads) {
            thread.join();
        }

        System.out.println("Final user: " + manager.getCurrentUser());
        System.out.println("Total login count: " + manager.getCurrentUser().getLoginCount()); // 500
    }
}
```
</details>

---

## Part 3: ExecutorService

### Exercise 3.1: Getting Started with ExecutorService

In this exercise, you'll use an `ExecutorService` to manage a pool of threads.

Follow these steps:

1. **Create Tasks to Execute**
   
   Complete the following code to create and execute tasks:

   ```java
   import java.util.concurrent.ExecutorService;
   import java.util.concurrent.Executors;
   import java.util.concurrent.TimeUnit;

   public class TaskExecutor {
       public static void main(String[] args) {
           // TODO: Create a fixed thread pool with 3 threads
           ExecutorService executor = null;

           // Submit 10 tasks
           for (int i = 1; i <= 10; i++) {
               final int taskId = i;
               // TODO: Submit a task that prints "Task [taskId] executed by [thread name]"
           }

           // TODO: Shut down the executor
           
           try {
               // TODO: Wait for tasks to complete (use awaitTermination)
           } catch (InterruptedException e) {
               e.printStackTrace();
           }

           System.out.println("All tasks completed");
       }
   }
   ```

<details>
<summary>Reveal Solution</summary>

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class TaskExecutor {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 10; i++) {
            final int taskId = i;
            executor.submit(() -> {
                System.out.println("Task " + taskId + " executed by " + 
                                   Thread.currentThread().getName());
                try {
                    Thread.sleep(1000); // Simulate work
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }

        executor.shutdown();
        
        try {
            if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            e.printStackTrace();
        }

        System.out.println("All tasks completed");
    }
}
```
</details>

---

### Exercise 3.2: Advanced - Using Callable and Future (Optional)

In this exercise, you'll use `Callable` to return results from tasks and `Future` to retrieve them.

Follow these steps:

1. **Create a Calculation Task**
   
   Complete the following code:

   ```java
   import java.util.concurrent.*;
   import java.util.ArrayList;
   import java.util.List;

   public class CalculationService {
       public static void main(String[] args) {
           // TODO: Create a fixed thread pool with 4 threads
           ExecutorService executor = null;
           List<Future<Integer>> futures = new ArrayList<>();

           // Submit 5 calculation tasks
           for (int i = 1; i <= 5; i++) {
               final int number = i;
               // TODO: Submit a Callable that calculates the square of the number
               // Callable<Integer> task = ...
               // Future<Integer> future = executor.submit(task);
               // futures.add(future);
           }

           // Retrieve and print results
           for (int i = 0; i < futures.size(); i++) {
               try {
                   // TODO: Get the result from the future
                   // int result = ...
                   // System.out.println("Result " + (i + 1) + ": " + result);
               } catch (InterruptedException | ExecutionException e) {
                   e.printStackTrace();
               }
           }

           executor.shutdown();
       }
   }
   ```

2. **Observe the Results**
   
   Run the programme and observe that all calculations complete and return their results.

<details>
<summary>Reveal Solution</summary>

```java
import java.util.concurrent.*;
import java.util.ArrayList;
import java.util.List;

public class CalculationService {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(4);
        List<Future<Integer>> futures = new ArrayList<>();

        for (int i = 1; i <= 5; i++) {
            final int number = i;
            Callable<Integer> task = () -> {
                System.out.println("Calculating square of " + number + 
                                   " on " + Thread.currentThread().getName());
                Thread.sleep(1000); // Simulate computation time
                return number * number;
            };
            
            Future<Integer> future = executor.submit(task);
            futures.add(future);
        }

        for (int i = 0; i < futures.size(); i++) {
            try {
                int result = futures.get(i).get();
                System.out.println("Result " + (i + 1) + ": " + result);
            } catch (InterruptedException | ExecutionException e) {
                e.printStackTrace();
            }
        }

        executor.shutdown();
        System.out.println("All calculations completed");
    }
}
```
</details>

---

## Summary

You've now learnt the fundamentals of Java concurrency:

- **Lock Interface**: Explicit locking mechanisms for fine-grained control over synchronisation
- **Atomic Variables**: Lock-free thread-safe operations on single variables
- **ExecutorService**: Managing thread pools and executing tasks asynchronously

These tools form the foundation of writing concurrent programmes in Java. The optional advanced exercises demonstrate more sophisticated patterns you'll encounter in real-world applications.
