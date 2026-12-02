# System Design: From One Server to a Distributed System

> **Purpose:** Learn how to identify a system limit, select a solution, and understand the cost of that solution.
>
> **Based on:** [Think System Design & Architecture Like The Top 1% of Engineers](https://www.youtube.com/watch?v=EaXHfuHRWwg) by Adrian (JavaScript Mastery). This guide rewrites the content in Simplified Technical English and adds original diagrams, a decision matrix, engineering qualifications, and a glossary.
>
> **Writing method:** Simplified Technical English, based on the principles of ASD-STE100. This document uses short sentences, active verbs, and consistent technical terms. It is not a formally certified ASD-STE100 document. Technical terms necessary for software engineering are retained.
>
> **Scope:** The guide includes the technical concepts, examples, numerical estimates, and trade-offs of each step. Numerical estimates are illustrative, not benchmarks. Additional engineering qualifications are identified separately. Diagrams use static PNG images. They show logical components, not measured performance or a mandatory deployment design.

## Contents

1. [The purpose of system design](#1-the-purpose-of-system-design)
2. [Start with one server and one database](#2-start-with-one-server-and-one-database)
3. [Scale the application servers](#3-scale-the-application-servers)
4. [Add a load balancer](#4-add-a-load-balancer)
5. [Make the application servers stateless](#5-make-the-application-servers-stateless)
6. [Control database connections](#6-control-database-connections)
7. [Scale database reads](#7-scale-database-reads)
8. [Cache expensive results](#8-cache-expensive-results)
9. [Use a queue and background workers](#9-use-a-queue-and-background-workers)
10. [Split the data with sharding](#10-split-the-data-with-sharding)
11. [Review the complete architecture](#11-review-the-complete-architecture)
12. [Select the correct solution](#12-select-the-correct-solution)
13. [Use AI with engineering judgment](#13-use-ai-with-engineering-judgment)
14. [Engineering qualifications](#14-engineering-qualifications)
15. [Glossary](#15-glossary)

---

## 1. The purpose of system design

AI can help you build and deploy a complete application. This includes the frontend, the backend, and the database. AI can also reduce the time necessary to write the code.

But a working application is not the same as a system that operates correctly under load.

When more users access the application, these problems can occur:

- One server cannot process all the requests.
- The database cannot process all the operations.
- The response time increases.
- Requests fail, but the cause is not immediately clear.

System design is the process of making decisions about these problems. You must know why you need each component. You must also know what you lose when you add that component.

Do not start a system with load balancers, replicas, caches, and shards only because these technologies are available. An application with 50 users does not usually need a complex distributed architecture.

The method in this guide is simple: start with a small system, make one limit visible, and add one solution. Repeat this process only when necessary.

![Figure 01: System design decision loop](assets/01-system-design-decision-loop.png)

**Main rule:** Do not add a component if you cannot identify the problem that it must solve.

---

## 2. Start with one server and one database

### 2.1 Initial architecture

A basic application needs one server to run the application code and one database to store the data.

![Figure 02: One server and one database](assets/02-one-server-and-one-database.png)

This architecture can often support thousands of users. Many applications never need a more complex architecture. This is not a failure of the design.

The number of users is not the same as the number of simultaneous requests. The capacity depends on the work that each request causes.

### 2.2 Example: A concert ticket application

Consider a website that sells concert tickets. It is similar in purpose to Ticketmaster, StubHub, or SeatGeek.

You deploy the website. You test it. All functions operate correctly. Then, tickets for a popular concert become available.

Thousands, tens of thousands, or possibly hundreds of thousands of users open the website at approximately the same time. The server receives more requests than it can process.

The application becomes slow. Some requests wait. Some requests do not complete before their timeout.

![Figure 03: Request overload and timeouts](assets/03-request-overload-and-timeouts.png)

This problem can occur even if the application has no bugs or inefficient database queries. The server has a limit on the amount of work that it can do at one time.

A large increase in traffic can cause the queue of waiting requests to grow. If a request waits too long, the request can time out before the server starts to process it.

**Problem:** One application server cannot process the incoming load.

**Next decision:** Increase the capacity of one server or distribute the load across more servers.

---

## 3. Scale the application servers

There are two primary methods to increase application capacity: vertical scaling and horizontal scaling.

### 3.1 Vertical scaling

Vertical scaling means that you increase the resources of one server. For example, you increase the CPU capacity or the available memory.

![Figure 04: Vertical scaling](assets/04-vertical-scaling.png)

The application can usually continue to use the same code. You pay for a larger machine instead of adding new components.

Vertical scaling is a good first solution in most cases. If a larger server solves the problem at an acceptable cost, you can continue development without adding distributed-system complexity.

**Numerical example:** A server that costs approximately USD 20 per month can process hundreds of requests per second for a typical application. This can correspond to millions of requests per day.

These figures are examples, not capacity guarantees. The actual capacity depends on the hardware, the workload, and the application.

### 3.2 The limit of vertical scaling

You cannot increase the size of one server without limit. At some point, the largest available server is not sufficient. Large machines can also become expensive before you reach this limit.

Vertical scaling can give you more capacity and more time. But it does not remove the limit of one machine.

### 3.3 Horizontal scaling

Horizontal scaling means that you increase the number of application server instances. Each instance runs the same application code. Each instance can process any request that the other instances can process.

![Figure 05: Horizontal scaling](assets/05-horizontal-scaling.png)

These instances are not separate application functions. For example, instance 1 is not a payment service and instance 2 is not a messaging service. They are copies of the same application.

You do not need three independent application deployments. You deploy the application and configure the hosting platform to run multiple instances. A hosting platform such as Vercel can manage multiple instances for you, depending on the deployment model.

When the traffic increases again, you can add more instances. The application is no longer limited to the resources of one server. Other shared components can still limit the total capacity.

### 3.4 Compare the two methods

| Property | Vertical scaling | Horizontal scaling |
| --- | --- | --- |
| Method | Increase the resources of one server. | Increase the number of server instances. |
| Application code | Usually no change is necessary. | The instances must be interchangeable. |
| Initial complexity | Low. | Higher. |
| Cost | A larger machine can become expensive. | More instances and coordination are necessary. |
| Limit | The maximum capacity of one machine. | The capacity of shared resources and the distributed architecture. |
| New requirement | No new routing component is necessary. | Requests must go to the correct available instance. |

**Problem solved:** Increase the application processing capacity.

**New problem:** You must select an application instance for each incoming request.

---

## 4. Add a load balancer

A load balancer receives incoming requests. It selects an application server and sends each request to that server.

### 4.1 Request distribution

![Figure 06: Load balancing](assets/06-load-balancing.png)

The load balancer prevents an unnecessary concentration of requests on one instance while other instances are idle.

When you add an application instance, the load balancer can also send requests to that new instance. Users do not need to know how many instances operate or which instance processes a request.

NGINX is a common load balancer. Platforms such as Vercel and Railway provide request routing or load-balancing functions as part of their infrastructure. The exact function depends on the platform and deployment configuration.

### 4.2 Cost: A new point of failure

All incoming requests pass through the load balancer. If the load balancer fails, users can lose access to the application even if all application instances operate correctly.

![Figure 07: Load balancer failure](assets/07-load-balancer-failure.png)

A system can use redundant load-balancing infrastructure to reduce this risk. This requires more infrastructure or a hosting platform that manages redundancy.

### 4.3 Cost: Interchangeable servers

A load balancer can send two consecutive requests from the same user to different application instances. Thus, every instance must have access to the information necessary to process each request.

If an instance stores user-specific information only in its local memory, the other instances cannot access that information.

**Problem solved:** Distribute incoming requests across application instances.

**New problem:** User sessions can fail when a request goes to a different instance.

---

## 5. Make the application servers stateless

### 5.1 How a session works

When a user logs in, the server verifies the credentials. The server must then identify the user on subsequent requests without asking for the password again.

In a typical session model, the server creates a session record. It also gives the browser a session ID. This ID identifies the session record.

The browser sends the session ID with subsequent requests. The server uses this ID to retrieve the session information.

### 5.2 The problem with local sessions

With one server, the session record can exist in the memory of that server. But a session record in the memory of instance 1 is not available in the memory of instance 2.

Example: Bob logs in on instance 1. He selects a concert ticket and selects the buy operation. The load balancer sends this request to instance 2.

Instance 2 cannot find Bob's session record. It asks Bob to log in again. Bob appears to lose his session even though the session still exists on instance 1.

![Figure 08: Local sessions across instances](assets/08-local-sessions-across-instances.png)

If there are three application instances and only one has Bob's session, approximately two out of three requests can go to an instance without the session. This example assumes that routing gives each instance the same probability and is independent of the previous request.

![Figure 09: Session routing probability](assets/09-session-routing-probability.png)

| Routing outcome | Fraction | Approximate probability |
| --- | ---: | ---: |
| Request goes to the instance with the session. | 1/3 | 33.3% |
| Request goes to an instance without the session. | 2/3 | 66.7% |

### 5.3 Solution: A shared session store

Move the session records to a shared store. All application instances must have access to this store.

A stateless application instance does not keep the user session information necessary for subsequent requests only in its own local memory.

![Figure 10: Stateless application architecture](assets/10-stateless-application-architecture.png)

![Figure 11: Shared session lookup](assets/11-shared-session-lookup.png)

Redis is a common choice for a shared session store. It stores data in memory and can retrieve session information quickly.

Every application instance can now access the same session information. The instances are interchangeable for session handling.

### 5.4 Cost

Each request that needs session information must perform an additional operation against the shared store. This operation adds latency.

The shared store is also a new dependency. If the store is unavailable, the application can lose the ability to validate sessions that depend on the store.

**Problem solved:** User sessions remain accessible when requests go to different application instances.

**Cost:** An additional lookup and an additional infrastructure dependency.

---

## 6. Control database connections

After horizontal scaling, all the application instances can operate correctly. But they can still use the same database. The database can become the next system limit.

There are two different database problems:

1. The number of open connections is too high.
2. The database does not have enough resources to process the workload.

These problems need different solutions.

### 6.1 Problem: Too many connections

A database can accept only a limited number of open connections at one time. Each connection uses database resources, such as memory and processing capacity.

Smaller hosted database plans can have limits of a few hundred connections or even a few dozen connections. These limits depend on the database and hosting configuration.

Each application instance can open several connections. If the number of instances increases, the number of connections can increase quickly.

Serverless deployments can make this problem more visible. When a platform creates new function instances to process a traffic increase, those instances can open new database connections. Hundreds of instances can appear in a short time and use all the available connection slots.

![Figure 12: Database connection limit](assets/12-database-connection-limit.png)

An important symptom is the appearance of database connection errors during a traffic increase. This is different from a general increase in response time caused by slow queries.

### 6.2 Solution: Connection pooling

A connection pool maintains a controlled set of reusable database connections.

When an operation needs a connection, it gets an available connection from the pool. When the operation completes, it returns the connection. Another operation can then use that connection.

![Figure 13: Connection pooling architecture](assets/13-connection-pooling-architecture.png)

![Figure 14: Connection borrowing and return](assets/14-connection-borrowing-and-return.png)

PgBouncer is a common connection pooler for PostgreSQL. Many managed database services also provide a connection pooler.

When a correctly configured shared pooler controls the connections, the database does not need a separate open connection for every incoming request or application instance.

### 6.3 What a connection pool does not solve

A connection pool does not increase the database CPU capacity. It does not make an inefficient query efficient. It does not increase the number of operations that the database can execute without limit.

If all pooled connections are in use, an operation can wait. If the database is at its processing limit, requests can still be slow or fail.

**Problem solved:** Too many open database connections.

**Remaining problem:** The database can still have insufficient capacity for the workload.

---

## 7. Scale database reads

### 7.1 Check indexes first

Do not assume that a slow database needs more servers. First, check if frequent queries can use suitable indexes.

Example: The login operation searches for a user by email address.

If there is no suitable index on the email column, the database can scan the rows to find the user. Repeated scans can cause a high database load. This can look like a capacity problem, but the cause is an inefficient query operation.

![Figure 15: Indexed lookup versus table scan](assets/15-indexed-lookup-versus-table-scan.png)

Create a suitable index when necessary. Then check the query and the database load again before you add more infrastructure.

### 7.2 Identify a read-heavy workload

Some applications execute many more read operations than write operations.

Example: A user opens a social media application and reads many posts or watches videos. Sometimes the user creates a post, adds a comment, or likes a post.

In some workloads, hundreds of reads occur for one write. This is an example of a read-heavy workload, not a ratio that applies to all applications.

If reads use most of the database capacity, you can reduce the load on the primary database by moving some reads to other database instances.

### 7.3 Solution: Read replicas

Keep one database as the primary database. Send write operations to the primary database.

Create copies of the primary database. These copies are read replicas. The primary sends data changes to its replicas so that the replicas can update their data.

![Figure 16: Primary database and read replicas](assets/16-primary-database-and-read-replicas.png)

The replicas process read operations. The primary continues to process writes and can also process reads that require the latest committed data.

This method distributes the read workload across more machines.

### 7.4 Cost: Replication lag

A write operation on the primary database does not always become visible on a replica immediately. The delay between the write and the availability of the change on the replica is replication lag.

Example: A user creates a new post. The write goes to the primary database. The application immediately loads the feed from a replica. The replica has not received the change. The new post is not visible.

The user refreshes the feed a moment later. The new post is visible because the replica now has the change.

![Figure 17: Replication lag](assets/17-replication-lag.png)

Approximately half a second is an example of a possible delay. Replication lag is not constant or guaranteed to be this small.

### 7.5 Select the correct database for each read

Some reads can use data that is slightly out of date. Other reads must show the result of a recent write.

| Example | Can the operation tolerate stale data? | Routing decision in the example |
| --- | --- | --- |
| Read a general social feed. | Usually for a short time. | Read replica. |
| Show the user's own new post immediately after creation. | Usually not. | Primary database or another method that guarantees the required freshness. |
| Create or change a record. | Not applicable. | Primary database. |

![Figure 18: Database read and write routing](assets/18-database-read-and-write-routing.png)

The engineering decision is to select which operations can tolerate a delay and which operations cannot.

**Problem solved:** Too much read workload on one database.

**Cost:** More database instances and possible differences between the data on the primary and the data on the replicas.

**Remaining problem:** The system can still execute the same expensive read operations many times.

---

## 8. Cache expensive results

### 8.1 Problem: Repeated calculations

Some requests execute the same expensive calculation many times. The result changes slowly or does not change between requests.

Example: A profile has two million followers. The application calculates the follower count by counting follower records. Every user who opens the profile causes the database to calculate the same count again.

In the example, the database can process two million records to calculate one number. Thousands of profile visits can repeat this work in one hour, even if the follower count changes only slightly.

### 8.2 Solution: A cache

Calculate the result once. Save the result in a storage system that can return it quickly. This storage system is a cache.

The following pattern is commonly called cache-aside:

1. The application receives a request for the follower count.
2. The application checks the cache.
3. If the result exists, the application returns that result. This is a cache hit.
4. If the result does not exist, the application queries the database. This is a cache miss.
5. The application saves the database result in the cache.
6. The application returns the result to the user.

![Figure 19: Cache-aside request flow](assets/19-cache-aside-request-flow.png)

Redis is a common cache. It stores data in memory. An operation that retrieves an existing cached result can be much faster than an operation that calculates the result again in a database.

The system can use Redis technology for two different functions: session storage and caching. It does not necessarily need a second type of storage technology.

### 8.3 Illustrative reduction in repeated database work

Assume that 1,000 requests ask for the same follower count. Assume that the cache is initially empty, the first request fills it, and the result does not expire or change during the example.

These are hypothetical inputs. They are not measured results.

![Figure 20: Database calculations with and without a cache](assets/20-database-calculations-with-and-without-a-cache.png)

| Scenario | Requests | Database calculations | Cached responses |
| --- | ---: | ---: | ---: |
| No cache | 1,000 | 1,000 | 0 |
| Cache after first request | 1,000 | 1 | 999 |

The table and the chart show the same idealized example. They do not predict the response time or the actual reduction in database CPU use.

### 8.4 Cost: Stale data and cache invalidation

A cached result is a copy of the database result at a specified time. If the database value changes, the cache can contain an old result.

Example: A profile receives one new follower. The database contains 2,000,001 followers. The cached result still contains 2,000,000 followers.

![Figure 21: Cache invalidation](assets/21-cache-invalidation.png)

The application must decide when to update or remove the cached value. This is the cache invalidation problem.

There is a well-known engineering joke that naming things and cache invalidation are difficult problems.

### 8.5 Decide which data can be out of date

Caching can exchange data freshness for speed. The acceptable amount of delay depends on the product and the requirements of the user.

| Data | Freshness requirement | Decision |
| --- | --- | --- |
| Follower count | A delay of 30 seconds can be acceptable. | Use a cache with an appropriate freshness policy. |
| Bank account balance | An incorrect or stale balance is not acceptable. | Do not use a stale cached value as the authoritative balance. |

These examples show that engineering judgment is not only a coding task. AI can write the caching code, but the engineer must decide which result is safe to cache and which operation needs current data.

**Problem solved:** Repeated expensive database calculations.

**Cost:** Possible stale results, cache invalidation, and a dependency on the cache infrastructure.

---

## 9. Use a queue and background workers

### 9.1 Problem: Slow operations in a user request

Consider a registration operation. A user completes the sign-up form and submits it.

The application can need to do more than create the account:

- Create the user account.
- Send a verification email.
- Record the sign-up event in an analytics system.
- Create initial data for the account.

If the application performs all these operations before it returns a response, the user must wait for all the operations to complete.

The email operation can also depend on an external email service. If that service is slow, the sign-up operation is slow. If the external service is unavailable, the sign-up operation can fail even if the account database is available.

![Figure 22: Synchronous sign-up](assets/22-synchronous-sign-up.png)

This creates unnecessary coupling between the user request and operations that do not need to complete before the response.

### 9.2 Solution: Separate immediate work from deferred work

Identify which operations must complete before the application can return a successful response.

In the sign-up example, account creation must complete. Sending the verification email can occur after account creation. The verification itself can still be necessary before the user receives access to protected functions.

The application creates the account and records a job to send the email. It adds this job to a queue. When the necessary immediate operations and reliable job submission are complete, the application returns a response.

A separate process retrieves jobs from the queue and executes them. This process is a worker.

A queue contains jobs that wait for execution. A basic queue can process jobs in the order of submission. Actual execution and completion order can vary with concurrency, priorities, and retries.

![Figure 23: Asynchronous sign-up architecture](assets/23-asynchronous-sign-up-architecture.png)

![Figure 24: Deferred email delivery](assets/24-deferred-email-delivery.png)

Examples of operations that can use background workers include verification emails, password-reset emails, notifications, receipts, and other slow operations. Analytics and some initial-data operations can also be deferred if the application does not need their results immediately.

A video upload is another example. The application can show a processing status while a background process prepares the video. The user can continue to use other functions.

### 9.3 Tools

BullMQ is a job queue library for Node.js. It uses Redis.

At this point in the example, Redis technology has three functions:

![Figure 25: Three uses of Redis](assets/25-three-uses-of-redis.png)

You can use the same technology for these functions. This does not mean that all three functions must use the same Redis instance.

### 9.4 Cost: Delayed completion and job failures

When the application accepts a job, the job is not necessarily complete. A successful sign-up response can mean that the system created the account and accepted the work necessary to send the email. It does not mean that the email has already arrived.

The application must keep the queue and the workers available. These are additional parts of the system that need operation and monitoring.

A worker can fail to complete a job. For example, an email service can be unavailable. The job must not disappear without a record of the failure.

Retry a failed job later. For example, use a retry delay of one minute. If the job continues to fail, move it to a location where a person can examine the failure.

![Figure 26: Job retry and failure handling](assets/26-job-retry-and-failure-handling.png)

If the email service is temporarily unavailable, the account can remain created and the email job can wait or retry. This reduces the dependency between sign-up availability and email-service availability. It does not remove all dependencies from the sign-up operation.

**Problem solved:** Users do not need to wait for deferred operations and transient external-service delays.

**Cost:** More infrastructure, delayed completion, retry logic, and the need to monitor failed jobs.

---

## 10. Split the data with sharding

### 10.1 Problem: The data does not fit on one machine

The previous solutions increase the capacity to process requests, connections, reads, and background operations. But they do not necessarily reduce the amount of data that one database must store.

A read replica contains a copy of the database data. If the complete data set is too large for one database machine, creating another complete copy does not solve the storage problem.

![Figure 27: Full database replication](assets/27-full-database-replication.png)

When the data grows beyond the practical capacity of one machine, you can divide the data across multiple databases.

### 10.2 Solution: Sharding

A shard is a database that contains a subset of the complete data set. Sharding is the process of dividing data across shards according to a rule.

![Figure 28: Sharding the data set](assets/28-sharding-the-data-set.png)

Sharding creates a new problem: the application must know which shard contains a specified record.

If the application selects a random database for each new user, it can need to search all databases to find that user again. This can make operations slower than in the original single-database system.

Use a deterministic rule to select the shard. The rule must give the same result for a record when the application writes the record and when the application retrieves it.

### 10.3 Select a shard key

A shard key is a value that the system uses to select a shard. For a user data set, the user ID is a possible shard key.

For three shards and numerical user IDs, this example uses the modulo operation.

```text
remainder = user_id % number_of_shards
shard_number = remainder + 1
```

The modulo operation gives the remainder of an integer division.

| Remainder | Destination |
| ---: | --- |
| 0 | Shard 1 |
| 1 | Shard 2 |
| 2 | Shard 3 |

For user ID 5:

```text
5 = (1 × 3) + 2
5 % 3 = 2
shard_number = 2 + 1 = 3
```

The application stores user 5 on shard 3. When a later request needs user 5, the application uses the same calculation and goes directly to shard 3. It does not need to search shards 1 and 2.

![Figure 29: Route a user to one shard](assets/29-route-a-user-to-one-shard.png)

The dashed paths show the other possible destinations. The solid path shows the destination for user ID 5.

### 10.4 Example distribution

The following example uses nine sequential numerical user IDs. This is an illustration of the modulo rule, not production data.

| User ID | `user_id % 3` | Shard |
| ---: | ---: | ---: |
| 1 | 1 | 2 |
| 2 | 2 | 3 |
| 3 | 0 | 1 |
| 4 | 1 | 2 |
| 5 | 2 | 3 |
| 6 | 0 | 1 |
| 7 | 1 | 2 |
| 8 | 2 | 3 |
| 9 | 0 | 1 |

![Figure 30: Modulo-based data distribution](assets/30-modulo-based-data-distribution.png)

![Figure 31: Illustrative shard distribution](assets/31-illustrative-shard-distribution.png)

Each shard contains three records in this example. In a sufficiently uniform distribution, each of three shards can contain approximately one third of the data. The actual distribution depends on the shard key and the routing rule.

### 10.5 Use non-numerical identifiers

An identifier can contain letters. A UUID is an example of such an identifier in its usual string representation.

You can use a stable hash function to convert the identifier to a numerical value. Then apply the modulo operation.

```text
hash_value = stable_hash(user_id)
remainder = hash_value % number_of_shards
shard_number = remainder + 1
```

The same identifier must produce the same hash value for this routing method to work correctly.

![Figure 32: Hash-based shard routing](assets/32-hash-based-shard-routing.png)

### 10.6 Cost: Cross-shard queries

A query that needs data from one user can go directly to one shard. But some queries need data from the complete data set.

Example: Count all users in the application. No individual shard contains all users. The application must request the count from each shard and add the results.

![Figure 33: Cross-shard count](assets/33-cross-shard-count.png)

With three shards, the example needs three database queries and an aggregation operation. With ten shards, it can need ten database queries and an aggregation operation.

![Figure 34: Queries required for a global count](assets/34-queries-required-for-a-global-count.png)

| Number of shards | Queries for one directly routed user | Queries for a simple global count |
| ---: | ---: | ---: |
| 1 | 1 | 1 |
| 3 | 1 | 3 |
| 10 | 1 | 10 |

The table and the chart assume that there is no separate summary table or other index for the global count. They show query counts, not query durations.

Other cross-shard operations can include sorting all records by date and searching across the complete data set.

The shard key is an important architectural decision. A suitable shard key lets frequent operations use one shard. An unsuitable shard key can make frequent operations use all shards. The resulting system can be slower than the original system.

### 10.7 Cost: Migration and changes to the routing rule

After the application and its data use a sharded architecture, changing the architecture can require a difficult migration. Returning to one database can also require a difficult migration.

Moving existing data to shards while users continue to access the application is a complex operation. The application must continue to locate the correct records during the migration.

Notion is a well-known real-world example. It has publicly described its migration to a sharded database architecture while the product remained available.

Use sharding as a last solution. Do not select sharding only because the application has many users. In the example, the reason for sharding is that the data set no longer fits on one practical database machine.

**Problem solved:** Distribute a data set that is too large for one database machine.

**Cost:** Shard-key selection, cross-shard operations, routing, migration, and more difficult changes to the data architecture.

---

## 11. Review the complete architecture

### 11.1 Architecture before sharding

The system in this guide starts with one application server and one database. It grows when a specific limit becomes visible.

The resulting architecture can contain the following components:

![Figure 35: Complete system architecture](assets/35-complete-system-architecture.png)

**Diagram notes:**

- The session store, cache, and queue can use Redis technology. They are separate logical functions in this diagram.
- The database routing and pooling component represents logical functions. They do not necessarily run in one process.
- The diagram does not show redundant load balancers, monitoring, failover, backup systems, or all network connections. It is not a production deployment specification.
- Many applications do not need all these components. Sharding is not part of this diagram because it solves a different limit.

### 11.2 Order of the changes

![Figure 36: System evolution](assets/36-system-evolution.png)

This is the teaching order of this guide. It is not a requirement to use the components in this order in every real system. You can stop at any step that satisfies the system requirements.

### 11.3 Replication and sharding are different

![Figure 37: Replication versus sharding](assets/37-replication-versus-sharding.png)

| Property | Read replication | Sharding |
| --- | --- | --- |
| Data placement | Each replica has a copy of the primary data. | Each shard has a subset of the data. |
| Main purpose | Distribute read operations. | Distribute the data set across machines. |
| Routing | Select a primary or a read replica. | Calculate or find the destination shard. |
| Main cost | Replication lag. | Cross-shard operations and difficult migrations. |

The two techniques can coexist in a production architecture. For example, each shard can have its own replicas.

---

## 12. Select the correct solution

### 12.1 Problem, solution, and trade-off matrix

| Problem or symptom | Cause to examine | Solution | Cost or new requirement |
| --- | --- | --- | --- |
| The application becomes slow during a traffic increase. | One application server is at capacity. | Vertical scaling. | Higher machine cost and a finite resource limit. |
| A larger server is no longer sufficient or economical. | Too much load for one machine. | Horizontal scaling. | More instances and coordination. |
| Incoming requests need a destination. | Multiple application instances are available. | Load balancer. | A routing dependency and the need for redundancy. |
| Users appear to lose their sessions. | Session data exists only on one server. | Shared session store and stateless application instances. | Additional lookups and store availability requirements. |
| Connection errors occur during a traffic increase. | The database has no available connection slots. | Connection pooling. | Pool configuration and possible waiting for connections. |
| Frequent database lookups cause high load. | A suitable index is absent or not used. | Check and improve indexes. | Index maintenance and storage requirements. |
| The database is at capacity because of reads. | Read operations use most database resources. | Read replicas. | More infrastructure and replication lag. |
| The database repeatedly calculates the same result. | Expensive, repeated reads. | Cache. | Stale data and cache invalidation. |
| Users wait for work that can occur later. | A request contains slow or external operations. | Queue and workers. | Delayed completion, job failures, retries, and monitoring. |
| The complete data set cannot fit on one practical machine. | A single-database storage limit. | Sharding. | Data routing, cross-shard queries, and complex migration. |

### 12.2 Decision diagram

![Figure 38: System design decision tree](assets/38-system-design-decision-tree.png)

The decision diagram is a summary of this guide. The branches identify possible solutions, not automatic decisions. A system can have more than one limit at the same time.

### 12.3 Correctness and time

Read replicas, caches, and queues have different effects on when information becomes available.

| Technique | What can be delayed? | Example |
| --- | --- | --- |
| Read replica | Visibility of a committed database change. | A new post is not yet visible on a replica. |
| Cache | Availability of the latest calculated result. | The follower count is temporarily one follower too low. |
| Queue | Execution or completion of a job. | The verification email arrives after sign-up. |

For each operation, identify the acceptable delay. If the delay is not acceptable, use a design that supplies the necessary consistency or completion guarantee.

---

## 13. Use AI with engineering judgment

The main message of this guide is not a list of infrastructure components. It is the selection of the correct component for a specified problem.

AI can generate code for a load balancer, a session store, a connection pool, a cache, a queue, or a sharded database. But the product requirements determine whether that solution is necessary and whether its trade-offs are acceptable.

For example, AI can generate the same cache pattern for a follower count and a bank account balance. The engineer must identify that the two values have different freshness and correctness requirements.

The engineer must understand:

- The application and its users.
- The cause of the current system limit.
- The available solutions and their operational cost.
- The requirements for data freshness and correctness.
- The effects of a new dependency or failure.
- The complexity of future changes.

In a technical interview, naming a technology is not sufficient. Explain why you select one solution instead of another. Explain what the solution improves and what it makes more difficult.

Use AI through the complete process, from scope definition to architecture and review. But keep the architectural decisions under your own engineering judgment.

**Final principle:** System design is the order of decisions and the trade-offs of those decisions. It is not the number of components in a diagram.

---

## 14. Engineering qualifications

This section contains additional engineering context. It distinguishes simplifications in this guide from guarantees that you can use in a production system. It is not an external fact-check or a benchmark.

| Topic | Qualification |
| --- | --- |
| Capacity of one server | The USD 20 example and the claim about thousands of users depend on the workload, CPU, memory, network, concurrency, and database operations. Measure your own application. |
| Horizontal scaling | Adding three instances does not guarantee three times the throughput. Shared resources, synchronization, and routing can limit throughput. |
| Load balancing | Routing depends on the configured algorithm and health checks. A managed platform can provide redundancy. Do not assume that it has a single physical load balancer. |
| Statelessness | An instance can use local memory for temporary work or disposable cache data. The important rule is that the correctness of later requests must not depend on state that exists only on one interchangeable instance. |
| Connection pooling | A pool local to each instance is not a global connection limit. Multiple local pools can still exhaust database connections. A shared pooler can control the total number of database connections when it is configured correctly. |
| Indexes | Creating an index is not free. An index uses storage and can increase the cost of writes. Check the actual query plan and the workload. |
| Read replicas | Replicas can have different consistency guarantees. They also need resources to apply data changes. They do not necessarily increase write capacity. Replication lag can increase during a failure or a high workload. |
| Cache performance | Databases can also keep data in memory. A cache can improve performance by avoiding a repeated operation, not only by avoiding disk access. Measure the complete request path. |
| Cache correctness | Caching does not always cause stale results. A suitable consistency or invalidation policy can meet a specified freshness requirement. For financial operations, use an authoritative value and the necessary consistency guarantees. |
| Shared Redis infrastructure | Sessions, cached values, and queued jobs can have different persistence, eviction, isolation, and availability requirements. Sharing one instance can increase the effect of a failure. |
| Queue reliability | A successful enqueue operation is not a successful job execution. The system must prevent the loss of required jobs between the database commit and queue submission. One possible solution is a transactional outbox. Retries can repeat work, so use idempotent operations where necessary. |
| Queue ordering | Concurrent workers, retries, and priorities can change completion order. Select explicit ordering guarantees if an operation requires them. |
| Sharding performance | Splitting data into three shards does not guarantee that each lookup, read, or write becomes three times faster. Actual performance depends on distribution, indexes, load, coordination, and the query. |
| Shard distribution | Equal record counts do not guarantee equal data sizes or equal traffic. Some shards can receive much more work than others. |
| Modulo routing | Changing the number of shards can change the destination of many existing records. Plan for data movement and routing changes before you increase the shard count. |
| Reasons to shard | Storage capacity is the reason emphasized in this guide. A production system can also need sharding for write capacity, isolation, or other requirements. These reasons are outside the main example. |
| Production readiness | The diagrams explain system-design concepts. They do not specify security, backups, observability, recovery objectives, deployment strategy, or failure testing. These requirements need separate analysis. |

---

## 15. Glossary

| Term | Definition |
| --- | --- |
| Application instance | One running copy of the application. |
| Vertical scaling | Increase the resources of one machine. |
| Horizontal scaling | Increase the number of instances that share a workload. |
| Load balancer | A component that selects a destination for an incoming request. |
| Single point of failure | A component whose failure can make a system or function unavailable. |
| Session | Information that the system uses to identify a user's authenticated interaction with an application. |
| Session ID | An identifier that refers to a session record. |
| Stateless instance | An instance that does not depend on private, persistent local session state to process later requests. |
| Redis | A data store that primarily operates with data in memory. It can support sessions, caching, and job queues. |
| Database connection | A communication channel between a client and a database. |
| Connection pool | A controlled set of reusable database connections. |
| PgBouncer | A connection pooler for PostgreSQL. |
| Index | A database structure that can make specified data operations more efficient. |
| Primary database | The database that accepts authoritative writes in the replication model in this document. |
| Read replica | A copy of database data that can serve read operations. |
| Replication lag | The delay before a data change is available on a replica. |
| Cache | Storage for results or data that the application can retrieve again quickly. |
| Cache hit | A cache lookup that finds the requested result. |
| Cache miss | A cache lookup that does not find the requested result. |
| Cache invalidation | Remove or invalidate a cached value when the system must not continue to use it. |
| Stale data | Data that does not contain the latest relevant change. |
| Queue | A structure or system that holds jobs until a worker can process them. |
| Worker | A process that executes jobs separately from the user request. |
| BullMQ | A Node.js job queue library that uses Redis. |
| Retry | Another attempt to execute a failed operation. |
| Failed-job storage | A location that retains information about jobs that did not complete successfully. |
| Idempotent operation | An operation for which repeated execution has the intended same effect as one execution. |
| Shard | A database or logical partition that contains part of a larger data set. |
| Sharding | Divide a data set across multiple shards. |
| Shard key | A value that the system uses to select the destination shard. |
| Hash function | A function that calculates a value from an input. For shard routing, the result must be stable for the same input. |
| Modulo operation | An operation that gives the remainder of an integer division. |
| Cross-shard query | A query that needs data from more than one shard. |
| Trade-off | An exchange in which an improvement in one property can introduce a cost or a reduction in another property. |

---

## Diagram notes

The diagrams are original illustrations of the concepts. The two numerical bar charts and the data-distribution example use explicit illustrative assumptions. No chart represents a measured performance benchmark.

The diagrams are static PNG images in the `assets/` directory. Keep this directory beside the Markdown file. The images do not require a Mermaid-compatible viewer. The numerical tables give the same information as the numerical charts.
