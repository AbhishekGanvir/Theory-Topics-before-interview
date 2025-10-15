# CS Fundamentals – Interview Cheat Sheet

---

## 1️⃣ Operating System (OS)

### Process
- Program in execution; has its own memory and CPU time.
- **Example:** Chrome tab = process
- **Tip:** Program vs Process → Program = file, Process = active execution

### Thread
- Smallest execution unit within a process; shares memory.
- **Example:** Chrome loads page (one thread), handles input (another)
- **Tip:** Thread vs Process → Thread shares memory, Process has separate memory

### CPU Scheduling
- Decides which process runs next.
- **Algorithms:** FCFS, SJF, Round Robin, Priority
- **Tip:** Know starvation & aging

### Memory Management
- **Paging:** Fixed-size pages; avoids external fragmentation
- **Segmentation:** Logical division; may have external fragmentation
- **Virtual Memory:** Use disk as extra memory; page replacement (FIFO, LRU)
- **Tip:** Understand page fault

### Synchronization
- Critical section, mutex, semaphores, monitors
- **Tip:** Semaphore vs Mutex → Counter vs Binary

### Deadlock
- Processes waiting indefinitely
- **Prevention:** Break one Coffman condition
- **Tip:** Circular wait → resource ordering

### File System
- Organize data storage
- **Allocation:** Contiguous, Linked, Indexed
- **Tip:** FAT32 vs NTFS → NTFS supports security & journaling

---

## 2️⃣ Database Management System (DBMS)

### SQL Joins
- Combine tables: INNER, LEFT, RIGHT, FULL OUTER, CROSS
- **Tip:** INNER → matched rows; LEFT → all left rows + matches

### Normalization
- Reduce redundancy: 1NF → 3NF → BCNF
- **Tip:** 1NF = atomic, 2NF = full dependency, 3NF = no transitive

### Indexing
- Speeds up queries; Clustered vs Non-clustered
- **Tip:** Clustered → table sorted, 1 per table; Non-clustered → multiple allowed

### Transactions & ACID
- Atomicity, Consistency, Isolation, Durability
- **Tip:** Rollback if failure

### Locks & Concurrency
- Shared (read), Exclusive (write)
- **Tip:** Optimistic vs Pessimistic

### Views
- Virtual tables; simplify queries, secure data
- **Tip:** Simple views can be updated

### Stored Procedures
- Predefined SQL code; reusable & faster
- **Tip:** Function returns value, Procedure may not

---

## 3️⃣ Computer Networks (CN)

### OSI Model
- 7 layers: Application → Physical
- **Tip:** Know protocol examples per layer

### TCP
- Reliable, connection-oriented
- **Tip:** 3-way handshake, ordered delivery

### UDP
- Connectionless, faster
- **Tip:** For streaming & gaming, no guarantee of delivery

### Routing
- Static vs Dynamic (RIP, OSPF, BGP)
- **Tip:** Dynamic adapts to network changes

### IP Addressing
- IPv4/IPv6; public vs private
- **Tip:** CIDR & subnetting basics

### DNS
- Domain → IP mapping; caching improves speed

### Subnetting
- Divide networks; subnet mask & CIDR
- **Tip:** Reduces congestion & improves security

---

## 4️⃣ Object-Oriented Programming (OOPs)

### Abstraction
- Hide complexity; show essential features
- **Example:** `Car.start()`
- **Tip:** Abstraction ≠ Encapsulation

### Inheritance
- Reuse code; “is-a” relationship
- **Example:** `Car` inherits `Vehicle`

### Encapsulation
- Protect data; private variables
- **Example:** Bank balance private, use getter

### Polymorphism
- Multiple forms; overloading & overriding
- **Example:** `add(a,b)` vs `add(a,b,c)`

---

## 5️⃣ Software Engineering (SE)

### System Architecture
- Component & interaction design
- **Types:** Client-Server, Layered, Microservices
- **Tip:** Microservices = independent services

### Software Design
- Plan & structure software
- High-level → modules; Low-level → logic

### SDLC
- Requirement → Design → Coding → Testing → Deployment → Maintenance
- **Models:** Waterfall, Agile, Spiral, Incremental
- **Tip:** Agile = iterative, flexible; Waterfall = sequential
