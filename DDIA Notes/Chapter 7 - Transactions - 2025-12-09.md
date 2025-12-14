## Transactions — Summary Notes (Concise but Detailed)

Transactions exist to simplify the messy reality of system failures, concurrency, and partial updates. Without them, applications must manually handle many error scenarios—crashes, network faults, race conditions, inconsistent writes—which is extremely complex and error-prone. Transactions provide a safer programming model by letting the database handle many of these issues.

## Why Transactions Exist  
Real systems can fail at any time: software crashes mid-write, clients disconnect, networks cut out, and multiple clients write concurrently. Without a protective mechanism, these faults cause partial writes, overwritten updates, and inconsistent data.  
Transactions group multiple reads/writes into a single logical unit so that either **all** changes happen (commit) or **none** happen (abort). This prevents partial failure problems and lets applications retry safely.

## Historical Context  
Relational databases (MySQL, PostgreSQL, Oracle, SQL Server) inherited the transaction model from System R (1975).  
Later, many NoSQL systems dropped or weakened transactions to gain scalability, leading to the misconception that “transactions don’t scale.”  
In reality, transactions are a trade-off: they simplify correctness but may reduce performance. The right choice depends on the application.

## ACID — What Each Part Really Means  
Although widely used, ACID often becomes a vague marketing label. Different databases implement it differently, especially the “I”.

### Atomicity  
Ensures *all-or-nothing* behavior.  
If a fault occurs mid-transaction, all partial writes are undone.  
This prevents confusing states and allows safe retries.  
(“Abortability” is a clearer description.)

### Consistency (ACID meaning)  
Refers to **application-defined invariants** being preserved—e.g., balances, constraints, valid states.  
The database *cannot* enforce all invariants; it only provides atomicity and isolation so the application can maintain them.  
Thus C is not really a database property but an application one.

### Isolation  
Prevents race conditions between concurrent transactions.  
Transactions should not see each other’s partial updates.  
Textbook isolation is **serializability**—behaving as if all transactions run one after another—but many systems weaken this for performance.  
Snapshot isolation is common but weaker than true serializability.

### Durability  
Committed data should survive crashes and hardware faults.  
Usually achieved by writing to nonvolatile storage or replication.  
Real durability is imperfect—disks break, SSDs corrupt, power failures cause issues, bugs cause data loss—so systems combine disks, replication, and backups.

## Replication and Durability Together  
Neither disk durability nor replication is perfect alone.  
Replication can keep systems available when machines fail, but asynchronous replication may lose recent writes.  
Disks can corrupt, firmware can misbehave, SSDs lose data without power.  
Durability is always a risk-reduction game, not a perfect guarantee.

## Single-Object vs Multi-Object Operations  

### Multi-object  
Atomicity + isolation mainly matter when multiple pieces of data must be updated together.  
Example: storing an email **and** updating the unread-count field must be atomic and isolated; otherwise users see inconsistent states.

### Single-object  
Even updating one object requires atomicity and isolation:
- The DB shouldn’t store half a JSON document.
- Read operations shouldn’t see partially-written data.
Storage engines use logs and locks to guarantee atomic single-object writes.

Many databases offer stronger single-key operations like:
- **increment**
- **compare-and-set (CAS)**  
These prevent lost updates but **are not full transactions** despite marketing claims.

### Why Multi-Object Transactions Matter  
Many real applications need multiple values to remain in sync: counters, indexes, secondary tables, denormalized fields, inventory entries, financial updates, etc.  
NoSQL systems often dropped multi-object transactions due to implementation difficulty, but this shifts complexity to application developers—who must then reinvent fragile, bug-prone correctness logic.

## Weak Isolation Levels — Summary Notes (Detailed but Study-Friendly)

Weak isolation levels exist because fully serializable isolation is expensive. Databases often relax guarantees to improve performance, but this exposes applications to concurrency bugs. Understanding these weak levels is essential for building correct systems.

## Why Isolation Is Needed  
Concurrency introduces race conditions when one transaction reads or writes data being modified by another transaction. These bugs:
- Are extremely hard to reproduce.
- Depend on unlucky timing.
- Grow worse as applications scale.

Isolation attempts to hide concurrency from developers by making transactions behave *as if* they run one at a time. In theory, serializable isolation achieves this. In practice, many databases weaken isolation to avoid performance penalties, leading to subtle and real-world failures.

## Consequences of Weak Isolation  
Weak isolation has caused:
- Financial loss.
- Auditor investigations.
- Customer data corruption.

Even many “ACID” relational databases do **not** default to serializability. Developers must understand what each level actually protects.

## Read Committed — The Most Basic Isolation Level  
Read committed provides two guarantees:

1. **No dirty reads**  
You never read uncommitted data written by another transaction.  
Writes become visible only after commit.  
This prevents users or transactions from observing a partially-updated state or data that will later be rolled back.

2. **No dirty writes**  
A transaction never overwrites uncommitted data from another transaction.  
If two transactions try to write the same object, the second waits until the first commits or aborts.  
This avoids situations where two related updates across different tables get mixed up.

Read committed is widely used (default in Oracle, PostgreSQL, SQL Server, MemSQL) because it offers reasonable safety with high performance.

## Why Dirty Reads Are Dangerous  
Dirty reads allow a transaction to see:
- Writes that may later be rolled back.
- Partially-applied state from another transaction.
This leads to inconsistent application logic and incorrect decisions.

Databases avoid dirty reads by keeping both:
- The last committed version of an object.
- The new (uncommitted) version written by a transaction holding the write lock.  
Other transactions continue reading the old committed value until commit.

## Why Dirty Writes Are Dangerous  
Dirty writes occur when one transaction overwrites another transaction’s uncommitted value.  
This can lead to severe logical inconsistencies across related updates—for example:
- A purchase assigned to one user while the invoice is sent to another.

Read committed avoids this by requiring **row-level write locks**:
- The first transaction to modify an object acquires the lock.
- Others must wait until it finishes.

## What Read Committed *Does Not* Prevent  
Despite preventing dirty reads and dirty writes, it does **not** prevent many important races.  
Example: two transactions incrementing a counter can still lose updates because each reads an outdated value.  
This is not a dirty write, so read committed allows it.

Lost updates, write skew, phantom reads, and other anomalies require stronger isolation levels.

Read committed is a widely used isolation level (default in many major databases).

Dirty writes are prevented using **row-level locks**:
  - A transaction must lock a row before modifying it.
  - The lock is held until the transaction commits or aborts.
  - Only one transaction can hold the lock, so others must wait.

A naive way to prevent dirty reads is to require **read locks**, but this is inefficient:
  - A long-running write would force many read-only transactions to wait.
  - This causes slowdowns and poor operability.

Instead, most databases avoid dirty reads using **versioned values**:
  - For each write, the database keeps both:
    - The **old committed value**.
    - The **new uncommitted value** (held by the writing transaction).
  - Other transactions always read the **old committed value** until the write commits.
  - After commit, readers switch to the new value.
