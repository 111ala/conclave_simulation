# Conclave Simulation

A multithreaded Java simulation modeling the Papal Conclave election process, where 135 autonomous Cardinal threads interact over multiple rounds until they reach a 2/3 supermajority consensus (90 votes).

## Key Features & Concepts
* Concurrency & Synchronization: Manages 135 concurrent `Cardinal` threads interacting dynamically while coordinating global discussion and voting phases using `volatile` flags and synchronized methods.
* Custom Thread-Safe Queue: Implements a generic FIFO queue (`SynchroQueue<E>`) from scratch using a linked list, `synchronized`, `wait()`, and `notifyAll()` to handle waiting lines without deadlocks.
* Opinion Dynamics: Models persuasion using weighted attributes (`influence`, `surity`, and `effect`) so cardinals reinforce their current choice or switch votes during peer discussions.

## How to Run
Make sure you have Java (JDK 8+) installed, then compile and run from the project directory:

```bash
javac *.java
java Conclave
