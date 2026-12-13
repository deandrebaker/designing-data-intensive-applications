# DDIA 2nd edition — notes

All the notes on the book, one `##` per chapter. Every heading below a chapter
is copied exactly from the book; everything under a heading is the learner's
own notes, in any shape.

How a chapter gets in here (plan §4):

1. **Read & recall.** Read one section, shut the book, copy its heading in and
   write its notes from memory. Then the next section.
2. **Reread.** At the end of the chapter, read it all again with the book open
   and fix the notes as you go.

Claude cites only headings that appear here (`CLAUDE.md` rule 4), and `/quiz`
draws its questions from the notes. The headings have to come from the book,
not from Claude: Claude's knowledge of DDIA is mostly the 1st edition, whose
chapter numbers and content differ.

Closed during `/quiz`.

## 1 — Trade-Offs in Data Systems Architecture

- Applications allow users to read stored data and generate more data
- Data-intensive application: A system where data management is one of the primary challenges during development
- Compute-intensive application: A system where parallel computing is one of the primary challenges during development

- Data management challenges with developing data-intensive applications:
  - Storing and processing large data volumes
  - Managing changes to data
  - Ensuring consistency during both failures and concurrency
  - Ensuring high service availability

- Standard building blocks of data-intensive applications:
  - Database: Stores data for itself or another application to find later
  - Cache: Remembers the result of expensive operations to speed up reads
  - Search index: Allows users to search data by keyword or filter it in various ways
  - Stream processing: Handles events and data changes as soon as they occur
  - Batch processing: Periodically crunches a large amount of accumulated data

- Goal of the book is to help the reader make decisions about which technologies to use and how to combine them when designing data-intensive applications
- No approach is fundamentally better than others, but there may be an approach that best serves the needs of an application

- Code execution boundaries:
  - Frontend: The systems of a web application that runs in the web browser, which send requests on behalf of the user to the backend and get back responses
  - Mobile: Similar to frontend, but involves mobile apps instead of web browsers
  - Backend: The systems of a web application that runs on web servers, which receive requests from many users and send responses back to them

### Operational Versus Analytical Systems

- Types of people who work with data:
  - Backend engineer: Builds services that handle requests for reading and updating data
  - Business analyst: Generates reports about organizational activities to help management with decision making
  - Data scientists: Looks for novel insights in data or create products that enable data analysis and machine learning

- Types of systems by primary workload intent:
  - Operational system: The backend services and data infrastructure where data is created, allowing data to be read from and modified in its databases, based on actions performed by users
  - Analytical system: The backend services that contain a read-only copy of data from operational systems, and is optimized for types of analytical data processing needed by business analysts and data scientists

- Data engineer: Responsible for the data infrastructure used to integrate operational and analytical systems
- Analytical engineer: Responsible for modeling and transforming data to make it more useful for business analysts and data scientists

#### Characterizing Transaction Processing and Analytics

- Data access patterns:
  - Online Transactional Processing (OLTP): The data access pattern used by operational systems. Involves retrieving, inserting, updating, and deleting a small number of records by key
  - Online Analytical Processing (OLAP): The data access pattern used by analytical processing systems. Involves scanning over large number of records and calculating aggregate statistics

| Property            | OLTP                                            | OLAP                                       |
| ------------------- | ----------------------------------------------- | ------------------------------------------ |
| Main read pattern   | Point queries (fetch individual records by key) | Aggregate over large number of records     |
| Main write pattern  | Create, update, and delete individual records   | Bulk import (ETL) or event stream          |
| Human user example  | End user of a web/mobile application            | Internal analyst, for decision support     |
| Machine use example | Checking if an action is authorized             | Detecting fraud/abuse patterns             |
| Type of queries     | Fixed, predefined by application                | Arbitrary, ad-hoc, exploration by analysts |
| Query volume        | Lots of small queries                           | Few queries, each is complex               |
| Data represents     | Latest state of data (current point in time)    | History of events that happened over time  |
| Dataset size        | Gigabytes to terabytes                          | Terabytes to petabytes                     |

- Types of OLAP systems by data freshness and ingestion latency:
  - Traditional: Ingests data in batches and is optimized for high-throughput query processing
  - Real-time: Ingests data in real time and is optimized for low-latency query responses

#### Data Warehousing

- Types of databases by data access pattern:
  - Transactional database: A database used primarily by operational systems for transactional processing
  - Data warehouse: A database used exclusively by an analytical system for analytical processing. Contains a read-only copy of the data from operational systems

- Data warehousing: Creating dedicated OLAP systems, which operate independently from OLTP systems
- Benefits of data warehousing:
  - Solves data silos by centralizing data from multiple operational systems, making it easy to combine datasets from those systems in a single query
  - Uses schemas and data layouts optimal for OLAP instead of ones optimal for OLTP
  - Prevents impacting performance of OLTP systems when running expensive analytical queries
  - Allows users that don't have direct access to the OLTP network to access the analytical data

- Extract-Transform-Load: The process of getting data into an OLAP system (usually data warehouse) from multiple data sources (usually transactional databases)

- Hybrid transactional/analytical processing (HTAP): A data access pattern combining OLTP and OLAP in a single system. Consists of separate OLTP and OLAP systems hidden behind a single interface
- Benefits of HTAP:
  - Useful for performing analytical queries on operational data with low latency
  - Does not require ETL between systems

- Data lake: Similar to a data warehouse, but can store any type of files, not just relational data
- Uses of data lakes:
  - Storing transformed data suitable for training ML models
  - Storing textual data for natural language processing

- Data pipeline: A generalization of ETL, where the data can be either structure or unstructured, and the destination can be any storage location

- Stream processing: Allows OLAP systems to respond to events in seconds, ideal for time-sensitive applications

- Reverse ETL: The opposite of ETL, where the outputs of analytical system are made available to operational systems

#### Systems of Record and Derived Data

- Types of systems by data lineage:
  - System of record: Holds the canonical version of data. New data is written to it first. Each fact is represented exactly once (normalization)
  - Derived data system: Holds data that was taken from other systems and was processed in some way. Is not the original source of data. Derived data is redundant (denormalized), but can improve performance of read queries

- Operational systems are systems of record, and are composed of systems of records, but may also be composed of derived data systems
- Analytical systems are derived data systems and are composed of derived data systems

- Data integration: The process of updating derived data in derived data systems when the original data in systems of record changes

### Cloud Versus Self-Hosting

- Things that are a core competency or a competitive advantage of an organization should be done in-house, whereas things that are non-core, routine, or commonplace should be left to a vendor

- Spectrum of decisions on outsourcing software and its operations:
  - In-house software + in-house operations
    - More control + greater investment
  - Off-the-shelf software + in-house operations
    - Standard control + standard investment
  - Off-the-shelf software + outsourced operations
    - Less control + lower investment

#### Pros and Cons of Cloud Services

- Cloud service: A service, offered by a cloud service provider (CSP), that allows users to outsource the operation of their software to it to save time and money

- All of the following must be true for self-hosting to be cheaper:
  - If the organization already has someone with experience in setting up and operating the required systems
  - If the load on the system is predictable
    - Self-hosted systems can be configured and tune to perform well on particular workloads, while cloud-hosted systems cannot

- Any of the following must be true for cloud-hosting is cheaper:
  - If the organization doesn't have anyone who knows how to deploy and operate the system
    - Hiring and training staff may be more expensive and slower than adopting cloud services
    - Cloud-hosting may provide better services than self-hosting due to better operational expertise
  - If the load on the system varies a lot over time
    - Self-hosted machines provisioned to handle peak load become less cost-effective when they're idle, while cloud service can scale computing resources according to demand

- Drawbacks of cloud-hosting:
  - Cloud services may lack features needed by system, but those features can't be implemented by user
  - Cloud services may become unavailable, but there's no fallback for the system to maintain availability
  - Cloud services may not provide enough performance metrics and debugging information, which may make diagnosing issues more difficult
  - Cloud services may change service behavior or pricing, making them no longer viable and forcing a migration to an alternative service
  - Users may get locked out of cloud services during political conflicts between the CSP's country and the user's country
  - Cloud services may not comply with privacy and security regulations needed for the system, preventing the system from legally being used in a country

#### Cloud Native System Architecture

- Cloud native architecture: An architecture that is designed to take advantage of cloud services
- Benefits of cloud native architecture:
  - Better performance on the same hardware
  - Faster recovery from failures
  - Faster scaling of computing resources to match the load
  - Supports larger datasets

- Computing resources that data systems depend on:
  - Compute (CPUs)
  - Memory (RAM)
  - Storage (file system)
  - Network bandwidth (IP network)

- Infrastructure-as-a-Service (IaaS): Cloud services that provide virtualized computing resources through virtual machines (VMs)
- Benefits of VMs over physical machines:
  - Can be provisioned faster
  - Come in greater variety of sizes
- Drawbacks of VMs:
  - VMs require the same maintenance at the software level (OS, applications) as on-premise machines, but don't allow for customization at the hardware level (computing resources)

- Platform-as-a-Service: Higher-level abstractions of cloud services that serve common system use cases
- When to use higher-level cloud services:
  - If there's an existing higher-level cloud service that already solves the needs of the system with less hassle than building it with lower-level cloud services

- Physical disks: Block storage devices stored locally in machines. Used by on-premise machines for long-term storage, and VMs usually as ephemeral caches
- Benefits of physical disks:
  - Can tolerate disk failures by creating a redundant array of independent disks (RAID)
  - Allow for simpler and faster storage access
- Drawbacks of physical disks:
  - Cannot easily move to another machine with different compute, memory, or network bandwidth

- Virtual disks: Virtualized block storage devices that can attach to and detach from VMs for long-term storage
- Benefits of virtual disks:
  - Can easily move to another machine with different compute, memory, or network bandwidth
- Drawbacks of virtual disks:
  - Sensitive to network glitches
  - Performance is bottlenecked by network bandwidth

- Cloud native systems use cloud storage services optimized for common workloads instead of virtual disks to avoid their drawbacks

- Cloud native systems use separate services for compute and storage, and use the network to transfer data between services

- Multitenancy: Allowing multiple customers to use the same cloud resources in cloud native systems
- Benefits of multitenancy:
  - Better hardware utilization
  - Easier scalability
  - Easier management by cloud provider
- Drawbacks of multitenancy
  - Riskier dependency between the activity of one customer affecting performance or security of the system for another customer

#### Operations in the Cloud Era

- Responsibilities of operations:
  - Ensuring that services are reliably delivered to users
    - Includes configuring infrastructure and deploying applications
  - Ensuring a stable production environment
    - Includes monitoring and diagnosing any problems that affect reliability

- System administration for self-hosted systems involve a lot of work at the level of individual machines
- Responsibilities of system administration:
  - Capacity planning and performance optimization
  - Provisioning new machines
  - Moving services from one machine to another
  - Installing operating system patches

- DevOps for cloud-hosted systems involve using cloud service APIs to manage cloud resources
- Cloud resources can scale to meet demand, so capacity planning and performance optimization aren't needed
- Cloud resources are billed for based on usage, so financial planning and cost optimization are needed
- Responsibilities of DevOps:
  - Setting up automations (over manual one-off jobs)
  - Using ephemeral VMs and services (over long-running servers)
  - Enabling frequent application updates
  - Learning from incidents
  - Preserving the organization's knowledge about the system (even as individuals join and leave)

- Benefits of cloud services:
  - Can be easier and quicker than provisioning and running self-hosted infrastructure
- Drawbacks of cloud services:
  - Can be challenging to integrate many services together

- Operational aspects that can't be outsourced to cloud services
  - Software-level security
  - Managing service interactions
  - Monitoring load on services
  - Diagnosing performance degradations or outages

### Distributed Versus Single-Node Systems

- Distributed system: A system that involves several machines (called nodes) communicating via a network
- When to use a distributed system:
  - The application is inherently distributed
  - The system depends on more than one cloud services that need to communicate with each other
  - The application requires high availability and fault tolerance
  - The system needs to be scalable to handle growing data volume or computing requirements
  - The system needs to be spread out geographically to meet latency requirements
  - The system needs to be elastic to scale up or down according to demand
  - The system requires different machines with specialized hardware for different workloads
  - The application must follow data residency laws for legal compliance
  - The system must be sustainable on the ecosystem

#### Problems with Distributed Systems

- Drawbacks of distributed systems:
  - All network requests have the potential to fail. When this occurs, nodes can no longer communicate with each other
  - Communication over a network is much slower than communication within a node. It may be faster to keep all of the workload on a single node
  - Troubleshooting is difficult when a node is slow to respond over a network
  - Ensuring consistency across multiple databases in different nodes requires application-level consistency mechanisms, as most databases only ensure data consistency in a single node

- Benefits of single-node systems:
  - Avoids all the problems of distributed systems
  - Simpler and cheaper to implement and maintain

#### Microservices and Serverless

- Service-oriented architecture (SOA): A design pattern pattern where clients send requests to servers, and servers send responses back to the clients. Commonly used in distributed systems

- Microservice architecture: A refinement of the SOA design pattern, where a complex application is broken up into multiple interacting services, and each service has one well-defined purpose and exposes an API for clients to reach via the network
- Benefits of microservice architecture:
  - Assigning ownership of different microservices to separate teams in large organizations, allowing for clear boundaries of ownership
  - Updating each microservice independently
  - Assigning each microservice the computing resources it needs
  - Hiding implementation details behind an API, allowing for changes to the implementation without affecting clients
  - Assigning separate teams in a large organization to be responsible for each microservice
- Drawbacks of microservice architecture:
  - Complicated testing during deployment, since all service dependencies must also be running
  - Managing separate infrastructure required for deployment, scaling, logging, monitoring, and alerting
  - Challenges with maintaining backwards compatibility while evolving the API
  - Unnecessary overhead for small organizations with fewer teams

- Serverless architecture: Also known as function-as-a-service (FaaS), allows the CSP to manage the infrastructure needed to execute code based on incoming requests
- Benefits of serverless architecture:
  - Automatically allocating and freeing hardware resources as needed
  - Pay only for code execution time using metered billing
- Drawbacks of serverless architecture:
  - Time limit on function execution
  - Limit runtime environments
  - Services may have slow start times on first invocation

#### Cloud Computing Versus Supercomputing

- Differences between supercomputers (AKA high-performance computing systems) and cloud computing systems:
  - Use case: Supercomputers are used by compute-intensive applications to solve complex problems quickly, while cloud computing systems are used by data-intensive applications to provide high availability to serve user requests
  - State management: Supercomputers run large batch jobs that save their state to disk from time to time, while cloud computing systems save their state to disk in real-time
  - Recovering: When a node fails, entire supercomputer is stopped so the faulty node can be repaired, while cloud computing systems are designed to continue serving requests while the faulty node is repaired
  - Communication: Supercomputers typically communicate with shared memory and remote direct memory access (RDMA) for high bandwidth low latency memory, but requires a high level of trust among users of the system. Cloud computing systems share networks that are untrusting, so security mechanisms are required
  - Network topology: Supercomputers use specialized network topologies, such as multidimensional meshes and toruses, for better performance with high performance computing communication patterns. Cloud datacenter networks are based on IP and Ethernet, and are arranged in Clos topologies for high bisection bandwidth
  - Geographic distribution: Supercomputing nodes are usually close together, while cloud computing nodes can be distributed across the globe

- Analytical systems may share characteristics of supercomputing

### Data Systems, Law, and Society

- Data engineers have the responsibility to serve society at large, and consider the ethical impact of their decisions and comply with relevant laws

- Some governments give residents greater control and legal rights over their personal data, which must be accounted for in data systems

- Computer systems have a large effect on people and society, and can make decisions that have profound consequences for individuals

- Legal guidelines don't state specific technologies or system architectures, since technology changes over time, but instead sets high-level principles subject to interpretation

- Storing user data poses a risk of liability and reputational damage if data is leaked or compromised, which may result in legal costs and fines if not found compliant with the law

- Governments or policy force may force companies to hand over user data, which can cause severe consequences for users

- Data minimization is the principle of deciding what data is not worth storing, which runs counter to the "big data" philosophy of storing lots of speculative data that may be useful

- Business may have to comply with laws and regulations within their industry that relate to privacy and safety concerns

## 2 — Defining Nonfunctional Requirements

- Functional requirements: The operations an application must do to fulfill its purpose
- Nonfunctional requirements: How the application should operate
- Nonfunctional requirements related to data-intensive applications:
  - Performance
  - Reliability
  - Scalability
  - Maintainability

### Case Study: Social Network Home Timelines

Tables

- Users
  - id: PrimaryKey
  - screen_name: String
  - profile_image: String

- Follows
  - follower_id: ForeignKey(Users.id)
  - followee_id: ForeignKey(Users.id)

- Posts
  - id: PrimaryKey
  - sender_id: ForeignKey(Users.id)
  - text: String
  - timestamp: DateTime

Get home timeline by user query

```sql
select p.*, u.* from posts p
join follows f on p.sender_id = f.followee_id
join users u on p.sender_id = u.id
where f.follower_id = current_user
order by p.timestamp desc
limit 1000
```

Assumptions

```txt
posts_per_day = 5 * 10^8
avg_posts_per_second = 5.8 * 10^3
max_posts_per_second = 1.5 * 10^5
followers_per_user = 2 * 10^2
followings_per_user = 2 * 10^2
concurrent_users = 1 * 10^7
```

Lookups per second with polling

```txt
polling_period_seconds = 5
queries_per_user_per_second = 2 * 10^-1
queries_per_second = queries_per_user_per_second * concurrent_users
= 1 * 10^7 * 2 * 10^-1
= 2 * 10^6

lookups_per_query = 2 * 10^2
lookups_per_second = lookups_per_query * queries_per_second
= 2 * 10^2 * 2 * 10^6
= 4 * 10^8
```

Timeline writes per second with materialized views

```txt
timeline_writes_per_second = avg_posts_per_second * followers_per_user
= 5.8 * 10^3 * 2 * 10^2
= 1.16 * 10^6
```

- Fan-out: The factor by which the number of requests increases
- Materialization: The process of precomputing and updating the results of a query to speed up reads. Comes at the cost of more writes.

### Describing Performance

- Response time: The elapsed time from when a request is sent until a response is received
- Throughput: The number of requests being processed per unit of time

- Systems have a capacity (maximum throughput) they can handle. If the load exceeds the capacity, some requests must be either queued or dropped
- Queueing requests increases the average response time dramatically
- Retry storm: A positive feedback loop of increasing rate of requests due to dropped requests being retried, increasing load on the system, causing more dropped requests that get retried
- Ways to prevent retry storms:
  - Exponential backoff: Retrying requests with a greater delay between successive retries
  - Circuit breakers: Stopping requests from reaching the service
  - Token bucket algorithm rate limiting: Limit the number of requests per bucket
  - Load shedding: Proactively reject requests as the system approaches being overloaded
  - Backpressure: Send back responses to clients asking to slow down the rate of requests

- Response time is what the users care about, while throughput determines the required computing resources of the system

#### Latency and Response Time

- Response time is the sum of all delays in a system
- Delays in a system:
  - Service time: The duration of time a service is actively processing a request
  - Queueing delay: The duration of time a request is queued for processing
  - Network latency: The duration of time a request or response spends traveling through the network

- Head-of-line blocking: When a small number of slow requests block processing of subsequent requests

#### Average, Median, and Percentiles

- Jitter: Variation in network delay

- Average response time: The arithmetic mean of a response time distribution. Useful for estimating throughput limits
- Median response time: The response time that is at the halfway point of a distribution when sorted from fastest to slowest. Reflects the typical response time. Also known as the 50th percentile or p50 response time
- Tail latencies: The response time of high percentiles of a distribution, such as p95, p99, and p999. Reflect how slow the outliers are, which are typically the users with the most data or most valuable

- It is difficult to determine the effect of latency on user behavior, since there are many factors that affect it

#### Use of Response Time Metrics

- Tail latency amplification: An end-user request that requires multiple backend calls increases the chances of any of those calls being slow, resulting in a higher proportion of end-user requests being slow when compared to the tail latency of just 1 call

- Service Level Objective (SLO): A target performance or availability threshold of a service
- Service Level Agreement (SLA): A contract specifying the outcome of a missed SLO

- Percentiles can be calculated on an ongoing basis using a rolling window of response times
- Histograms can be used to aggregate response time data

### Reliability and Fault Tolerance

- Reliability: Continuing to work correctly, even when things go wrong
- Expectations of software that is working correctly:
  - The application performs the function that the user expected
  - The application can tolerate the user making mistakes or using the software in unexpected ways
  - Its performance is good enough for the required use case, under the expected load and data volume
  - The system prevents any unauthorized actions and abuse

- Fault: Occurs when a particular part of a system stops working correctly
- Failure: Occurs when the whole system stops working correctly

#### Fault Tolerance

- Fault-tolerant: A system that continues working properly (does not fail) in spite of certain faults occurring
- Single point of failure (SPOF): A particular part of a system which causes a system failure whenever a fault in that part occurs

- Fault tolerance is defined by a certain number of certain types of faults
- Fault injection: Increasing the rate of faults by triggering them deliberately to ensure the fault-tolerance mechanisms are continuously exercised and tested
- Chaos engineering: The discipline of using fault injection to improve confidence in fault-tolerance mechanisms

#### Hardware and Software Faults

- Hardware faults are rare enough to not be considered when working on a small system, but frequent enough to be considered when working on large systems
- Redundancy of hardware components can improve fault-tolerance by reducing the system failure rate. Most effective when component faults are independent

- Cloud systems improve fault-tolerance by adding redundancy of system nodes. When one node fails, another node takes over
- Cloud providers use availability zones to group physically co-located resources together since resources at the same place are more likely to fail at the same time than resources geographically separated

- Rolling upgrade: Updating and restarting individual parts of a multi-node fault-tolerant system while the system continues working correctly

- Hardware faults are usually independent, while software faults are usually dependent since multiple nodes can share the same software that contains bugs. Software faults are more common than hardware faults
- Software faults are usually triggered by unusual set of circumstances which causes an assumption to stop being true. There is usually no quick solution for software faults
- Ways to help prevent software faults:
  - Think carefully about assumptions and interactions in the system
  - Thorough testing
  - Ensuring process isolation
  - Allowing processes to crash and restart
  - Avoiding feedback loops
  - Measuring, monitoring, and analyzing system behavior in production

#### Humans and Reliability

- Humans can cause incidents when they make changes to a system. Changes can cause emergent behavior, which can cause unexpected interactions between components to occur, which can cause failures
- Ways to minimize the impact of human mistakes:
  - Testing
  - Rollback mechanisms
  - Gradual rollouts
  - Monitoring
  - Observability tools
  - Well-designed interfaces

- Blameless postmortem: After an incident, the people involved are encouraged to share all details about what happened, without feat or punishment, to help the organization learn how to prevent similar incidents

- Applications are usually expected by the public to be reliable, but software failures can occur and can cause serious consequences

### Scalability

- Scalability: A system's ability to maintain performance while the load increases
- Questions to ask when discussing scalability:
  - If the system grows in a particular way, what are our options for coping with the growth?
  - How can we add computing resources to handle the additional load?
  - Based on current growth projects, when will we hit the limits of our current architecture?

#### Understanding Load

- How to investigate what happens to performance when load increases:
  - While system resources are kept constant, how does increasing the load in a certain way affect performance?
  - In order to keep performance constant, how does increasing the load in a certain way affect how much system resources need to increase?

- Linear scalability: When doubling system resources allows the performance to be kept constant while increasing the load in a certain way

#### Shared-Memory, Shared-Disk, and Shared-Nothing Architectures

- Vertical scaling: Increasing the CPU count, RAM, or disk storage in a machine
- Horizontal scaling: Increasing the number of nodes in a distributed system

- Shared-memory architecture: Running multiple processes or threads on a single machine that share the same RAM
- Benefits of shared-memory architecture:
  - Provides parallelism
- Drawbacks of shared-memory architecture:
  - Cost grows faster than linearly
  - Maximum load grows slower than linearly

- Shared-disk architecture: Running multiple machines in a system with independent CPUs and RAM that share the same array of disks
- Machines in a shared-disk architecture can be connected to the array of disks either physically or over a fast network
- Benefits of shared-disk architecture:
  - Primarily used for on-premise data warehousing workloads
- Drawbacks of shared-disk architecture:
  - Contention and the overhead of locking shared storage limits scalability

- Shared-nothing architecture: Running multiple machines in a system with independent CPUs, RAM, and disks
- Machines in a shared-nothing architecture coordinate over a conventional network
- Benefits of shared-nothing architecture:
  - Potential to scale linearly
  - Easier at adjusting hardware resources to handle load changes
  - Greater fault tolerance
- Drawbacks of shared-nothing architecture:
  - Requires explicit sharding
  - More complex

- Network-attached storage (NAS): Provides filesystem abstractions to machines over a fast network
- Storage area network (SAN): Provides block device abstractions to machines over a fast network
- Cloud native database system: A distributed system that contains multiple compute nodes that share the same cloud storage service

#### Principles for Scalability

- Principles for scalability:
  - Rethink the system architecture whenever the load increases by an order of magnitude
  - Break the system into smaller components that can operate mostly independently
  - Keep the system architecture simple when possible

### Maintainability

- Tasks that are part of maintenance:
  - Fixing bugs
  - Keeping systems operational
  - Investigating failures
  - Adapting it to new platforms
  - Modifying it for new use cases
  - Repaying technical dept
  - Adding new features

- Principles for maintainability:
  - Operability
  - Simplicity
  - Evolvability

#### Operability: Making Life Easy for Operations

- Operability: Make it easy for the organization to keep the system running smoothly
- Benefits of automation:
  - Lowers cost by avoiding manual maintenance
- Drawbacks of automation:
  - Complex edge cases may require manual intervention by a more skilled operations team
  - Harder to troubleshoot issues

- Ways data systems can help with operations:
  - Allowing monitoring and observability tools to check system metrics and runtime behavior respectively
  - Avoiding dependency on individual machines for better fault tolerance
  - Providing good documentation and understandable operational model
  - Providing good default behavior and flexibility for overriding defaults
  - Self-healing where appropriate and flexibility to manually control system state
  - Exhibiting predictable behavior and minimizing surprises

#### Simplicity: Managing Complexity

- Simplicity: Make it easy for new engineers to understand the system, by implementing it using well-understood, consistent patterns and structures and avoiding unnecessary complexity

- Big ball of mud: A software project mired in complexity
- Drawbacks of complexity:
  - Makes maintenance hard
  - Overruns budges and schedules
  - Increases risk of bugs when making changes
  - Increases risk of hiddgen assumptions, unintended consequences, and unexpected interactions to be overlooked

- Types of complexity:
  - Essential complexity: Inherent in the problem domain of the application
  - Accidental complexity: Arises only because of the limitation of tooling

- Good abstractions hide implementation details behind a clean, simple-to-understand facade, which improves reusability and software quality

#### Evolvability: Making Change Easy

- Evolvability: Make it easy for engineers to make changes to the system in the future, adapting it and extending it for unanticipated use cases as requirements change

- Irreversibility: Making a change that cannot be undone
- Ways to improve evolvability:
  - Reducing coupling between system componetns
  - Simplifying the system architecture
  - Minimizing irreversibility to improve flexibility

## 3 — Data Models and Query Languages

<!-- not yet read -->

## 4 — Storage and Retrieval

<!-- not yet read -->

## 5 — Encoding and Evolution

<!-- not yet read -->

## 6 — Replication

<!-- not yet read -->

## 7 — Sharding

<!-- not yet read -->

## 8 — Transactions

<!-- not yet read -->

## 9 — The Trouble with Distributed Systems

<!-- not yet read -->

## 10 — Consistency and Consensus

<!-- not yet read -->

## 11 — Batch Processing

<!-- not yet read -->

## 12 — Stream Processing

<!-- not yet read -->

## 13 — A Philosophy of Streaming Systems

<!-- not yet read -->

## 14 — Doing the Right Thing

<!-- not yet read -->
