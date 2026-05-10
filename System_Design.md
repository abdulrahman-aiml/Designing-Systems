# System Design Concepts - Complete Guide

## Table of Contents
1. [Fundamental Concepts](#fundamental-concepts)
2. [Architecture Patterns](#architecture-patterns)
3. [Scalability](#scalability)
4. [Reliability & Availability](#reliability--availability)
5. [Data Management](#data-management)
6. [Load Balancing](#load-balancing)
7. [Caching Strategies](#caching-strategies)
8. [Message Queues & Event Streaming](#message-queues--event-streaming)
9. [Microservices Architecture](#microservices-architecture)
10. [Database Systems](#database-systems)
11. [API Design](#api-design)
12. [Security](#security)
13. [Monitoring & Observability](#monitoring--observability)
14. [Performance Optimization](#performance-optimization)
15. [Infrastructure & Deployment](#infrastructure--deployment)

---

## Fundamental Concepts

### CAP Theorem
A distributed system can only provide **two** of the following three guarantees:
- **Consistency**: Every read receives the most recent write or an error
- **Availability**: Every request receives a response (success/failure), without guarantee of data consistency
- **Partition Tolerance**: System continues operating despite network partitions

**Trade-offs:**
- **CP Systems**: Prioritize consistency over availability (e.g., traditional databases)
- **AP Systems**: Prioritize availability over consistency (e.g., DNS, social media feeds)
- **CA Systems**: Not practical in distributed systems (network partitions are inevitable)

### ACID Properties
For transactional systems:
- **Atomicity**: All operations in a transaction succeed or fail together
- **Consistency**: Transaction brings database from valid state to valid state
- **Isolation**: Concurrent transactions don't interfere with each other
- **Durability**: Committed transactions persist even after system failure

### BASE Properties
For distributed systems (alternative to ACID):
- **Basically Available**: System guarantees availability
- **Soft State**: State may change over time without input
- **Eventual Consistency**: System becomes consistent over time

### Latency vs Throughput
- **Latency**: Time to process a single request (milliseconds)
- **Throughput**: Number of requests processed per time unit (requests/second)
- **Trade-off**: Often inversely related - optimizing for one may impact the other

---

## Architecture Patterns

### Monolithic Architecture
**Description**: Single application containing all functionality

**Advantages:**
- Simple to develop and deploy
- Easy to test
- No network latency between components
- Strong consistency

**Disadvantages:**
- Difficult to scale individual components
- Single point of failure
- Technology lock-in
- Slow deployment cycles

**Use Cases**: Small applications, MVPs, simple CRUD apps

### Microservices Architecture
**Description**: Collection of loosely coupled, independently deployable services

**Advantages:**
- Independent scaling and deployment
- Technology diversity
- Fault isolation
- Team autonomy

**Disadvantages:**
- Increased complexity
- Network overhead
- Distributed transactions
- Operational overhead

**Use Cases**: Large applications, multiple teams, complex business logic

### Event-Driven Architecture
**Description**: Services communicate through events/messages asynchronously

**Components:**
- **Event Producers**: Generate events
- **Event Consumers**: Process events
- **Event Bus/Router**: Routes events to consumers
- **Event Store**: Persists events

**Advantages:**
- Loose coupling
- Scalability
- Asynchronous processing
- Event sourcing capabilities

**Disadvantages:**
- Complexity in debugging
- Event ordering challenges
- Event schema evolution

### Service-Oriented Architecture (SOA)
**Description**: Services communicate via network protocols (typically SOAP/XML)

**Key Differences from Microservices:**
- Larger, more coarse-grained services
- Enterprise service bus (ESB) for communication
- Shared databases common
- Heavier protocols

### Serverless Architecture
**Description**: Cloud provider manages infrastructure, pay per execution

**Advantages:**
- No server management
- Automatic scaling
- Pay-per-use pricing
- Reduced operational complexity

**Disadvantages:**
- Cold starts
- Vendor lock-in
- Limited execution time
- Debugging complexity

---

## Scalability

### Vertical Scaling (Scale Up)
**Description**: Increase resources of a single server

**Advantages:**
- Simple implementation
- No code changes
- No distributed system complexity

**Disadvantages:**
- Hardware limits
- Single point of failure
- Expensive at high scale
- Downtime during upgrades

### Horizontal Scaling (Scale Out)
**Description**: Add more servers to handle load

**Advantages:**
- No hardware limits
- Better fault tolerance
- Cost-effective
- Flexible scaling

**Disadvantages:**
- Increased complexity
- Load balancing required
- Data consistency challenges
- Network overhead

### Scaling Strategies

#### Database Scaling
- **Read Replicas**: Multiple copies for read operations
- **Sharding**: Distribute data across multiple databases
- **Partitioning**: Split table data within same database
- **Caching**: Reduce database load

#### Application Scaling
- **Stateless Services**: Easier to scale horizontally
- **Connection Pooling**: Manage database connections efficiently
- **Async Processing**: Offload heavy tasks to background workers
- **CDN**: Distribute static content globally

#### Caching Layers
- **Application Cache**: In-memory cache (Redis, Memcached)
- **Database Cache**: Query result caching
- **CDN Cache**: Edge caching for static content
- **Browser Cache**: Client-side caching

---

## Reliability & Availability

### Reliability
**Definition**: Probability system functions correctly over time

**Key Metrics:**
- **Mean Time Between Failures (MTBF)**: Average time between failures
- **Mean Time To Recovery (MTTR)**: Average time to recover from failure

### Availability
**Definition**: Percentage of time system is operational

**Availability Levels:**
- **99%**: 3.65 days downtime/year
- **99.9%**: 8.76 hours downtime/year
- **99.99%**: 52.56 minutes downtime/year
- **99.999%**: 5.26 minutes downtime/year

### High Availability Patterns

#### Redundancy
- **Active-Active**: All nodes handle traffic
- **Active-Passive**: One node handles traffic, others on standby
- **Geographic Redundancy**: Multiple data centers

#### Failover
- **Automatic Failover**: System detects failure and switches automatically
- **Manual Failover**: Human intervention required
- **Graceful Degradation**: System reduces functionality instead of failing completely

#### Circuit Breaker Pattern
Prevent cascading failures by stopping calls to failing services

**States:**
- **Closed**: Requests pass through normally
- **Open**: Requests fail immediately
- **Half-Open**: Limited requests test if service recovered

### Disaster Recovery
- **Backup Strategy**: Regular backups, off-site storage
- **Recovery Point Objective (RPO)**: Maximum acceptable data loss
- **Recovery Time Objective (RTO)**: Maximum acceptable downtime
- **Multi-Region Deployment**: Deploy across multiple geographic regions

---

## Data Management

### Data Consistency Models

#### Strong Consistency
- All nodes see same data simultaneously
- Reads return most recent write
- Higher latency
- Example: Traditional RDBMS

#### Eventual Consistency
- System becomes consistent over time
- Reads may return stale data
- Lower latency
- Example: DNS, Cassandra

#### Causal Consistency
- Causally related operations seen in order
- Unrelated operations may be seen in different order
- Balance between strong and eventual consistency

### Data Partitioning

#### Horizontal Partitioning (Sharding)
- Split data across multiple servers
- Each shard contains subset of data
- Enables horizontal scaling
- Challenges: Rebalancing, cross-shard queries

#### Vertical Partitioning
- Split table by columns
- Different columns on different servers
- Useful for frequently vs rarely accessed data
- Challenges: Join operations

#### Directory-Based Partitioning
- Lookup service locates data
- Flexible data distribution
- Additional lookup overhead

### Replication Strategies

#### Master-Slave Replication
- One master handles writes
- Multiple slaves handle reads
- Simple implementation
- Master becomes bottleneck

#### Multi-Master Replication
- Multiple nodes accept writes
- Conflict resolution required
- Better write availability
- Complexity in consistency

#### Leaderless Replication
- No designated leader
- Quorum-based writes (W + R > N)
- High availability
- Complex conflict resolution

### Database Types

#### Relational Databases (SQL)
- Structured data with schemas
- ACID transactions
- Examples: PostgreSQL, MySQL
- Use Cases: Financial systems, e-commerce

#### NoSQL Databases
- **Document Stores**: MongoDB, CouchDB
- **Key-Value Stores**: Redis, DynamoDB
- **Column-Family Stores**: Cassandra, HBase
- **Graph Databases**: Neo4j, Amazon Neptune

#### Time-Series Databases
- Optimized for time-based data
- Examples: InfluxDB, TimescaleDB
- Use Cases: Monitoring, IoT

#### Search Engines
- Full-text search capabilities
- Examples: Elasticsearch, Solr
- Use Cases: Search functionality, log analysis

---

## Load Balancing

### Load Balancer Types

#### Hardware Load Balancers
- Dedicated physical devices
- High performance
- Expensive
- Examples: F5, Citrix ADC

#### Software Load Balancers
- Run on standard servers
- Cost-effective
- Flexible configuration
- Examples: HAProxy, Nginx

#### Cloud Load Balancers
- Managed by cloud providers
- Auto-scaling integration
- Pay-per-use pricing
- Examples: AWS ELB, Google Cloud Load Balancing

### Load Balancing Algorithms

#### Round Robin
- Sequential distribution
- Simple implementation
- Ignores server capacity
- Works well with similar servers

#### Least Connections
- Routes to server with fewest active connections
- Better for varying request durations
- Requires connection tracking

#### Least Response Time
- Routes to fastest responding server
- Considers both connections and response time
- More complex implementation

#### IP Hash
- Routes based on client IP
- Session persistence
- Can cause uneven distribution

#### Weighted Round Robin
- Considers server capacity
- More powerful servers get more requests
- Requires manual weight configuration

### Load Balancer Placement

#### Layer 4 Load Balancing (Transport Layer)
- Routes based on IP and port
- Fast and efficient
- No content inspection
- Examples: TCP/UDP load balancing

#### Layer 7 Load Balancing (Application Layer)
- Routes based on HTTP content
- Content-aware routing
- More flexible but slower
- Examples: URL-based routing, cookie-based routing

### Health Checks
- **Active Health Checks**: Send requests to check server health
- **Passive Health Checks**: Monitor failed requests
- **Health Check Protocols**: HTTP, TCP, SSL
- **Check Intervals**: Frequency of health checks
- **Unhealthy Threshold**: Number of failures before marking unhealthy

---

## Caching Strategies

### Cache Types

#### Client-Side Caching
- Browser cache
- Mobile app cache
- Reduces server load
- Limited control

#### CDN Caching
- Edge locations close to users
- Static content delivery
- Reduces latency
- Examples: Cloudflare, AWS CloudFront

#### Application Caching
- In-memory cache
- Fast access
- Shared across requests
- Examples: Redis, Memcached

#### Database Caching
- Query result caching
- Buffer pool caching
- Automatic in most databases

### Caching Patterns

#### Cache-Aside (Lazy Loading)
- Application checks cache first
- Cache miss: load from database, update cache
- Simple implementation
- Cache stampede risk

#### Write-Through
- Write to cache and database simultaneously
- Data always consistent
- Slower writes
- Cache always fresh

#### Write-Behind (Write-Back)
- Write to cache immediately
- Async write to database
- Fastest writes
- Risk of data loss

#### Refresh-Ahead
- Proactively refresh cache before expiration
- Reduces cache misses
- Complex implementation

### Cache Eviction Policies

#### LRU (Least Recently Used)
- Evict least recently accessed items
- Good temporal locality
- Requires tracking access time

#### LFU (Least Frequently Used)
- Evict least frequently accessed items
- Good for stable access patterns
- Requires tracking access frequency

#### FIFO (First In, First Out)
- Evict oldest items
- Simple implementation
- Doesn't consider access patterns

#### Random Eviction
- Randomly select items to evict
- Simple implementation
- Unpredictable performance

### Cache Invalidation Strategies

#### Time-Based Expiration
- TTL (Time To Live)
- Simple implementation
- May serve stale data briefly

#### Event-Based Invalidation
- Invalidate on data changes
- Always fresh data
- Complex implementation

#### Manual Invalidation
- Application triggers invalidation
- Full control
- Risk of missing invalidations

### Common Caching Challenges

#### Cache Stampede
- Many requests miss cache simultaneously
- Solutions: Locking, request coalescing, probabilistic early expiration

#### Cache Penetration
- Requests for non-existent data bypass cache
- Solutions: Cache null results, Bloom filters

#### Cache Poisoning
- Malicious data injected into cache
- Solutions: Input validation, cache encryption

---

## Message Queues & Event Streaming

### Message Queues

#### Purpose
- Asynchronous communication between services
- Decouple producers and consumers
- Handle temporary failures
- Smooth out traffic spikes

#### Key Concepts
- **Producer**: Sends messages to queue
- **Consumer**: Receives and processes messages
- **Queue**: Stores messages until consumed
- **Message**: Data unit being transmitted

#### Message Queue Types

**Point-to-Point**
- One consumer per message
- Messages consumed once
- Example: Amazon SQS, RabbitMQ

**Publish-Subscribe**
- Multiple consumers receive same message
- Topics/subscriptions model
- Example: Apache Kafka, Google Pub/Sub

#### Delivery Guarantees

**At Most Once**
- Messages may be lost
- No duplicates
- Fastest delivery

**At Least Once**
- No messages lost
- Possible duplicates
- Idempotent processing required

**Exactly Once**
- No messages lost
- No duplicates
- Complex implementation

#### Popular Message Queues

**Amazon SQS**
- Fully managed
- At least once delivery
- Unlimited throughput
- Good for decoupling

**RabbitMQ**
- Open source
- Flexible routing
- Multiple protocols
- Good for complex workflows

**Apache Kafka**
- Distributed streaming platform
- High throughput
- Message retention
- Good for event streaming

**Redis Pub/Sub**
- In-memory
- Very fast
- Simple implementation
- Good for real-time applications

### Event Streaming

#### Event Streaming vs Message Queuing

**Event Streaming:**
- Immutable log of events
- Consumers can replay events
- Retention policies
- State can be rebuilt

**Message Queuing:**
- Messages removed after consumption
- One-time delivery
- No replay capability
- Processing-focused

#### Event Sourcing
- Store all state changes as events
- Current state derived from events
- Complete audit trail
- Can rebuild state at any point

#### CQRS (Command Query Responsibility Segregation)
- Separate models for read and write
- Optimized for each operation
- Eventual consistency between models
- Complex implementation

---

## Microservices Architecture

### Core Principles

#### Single Responsibility
- Each service handles one business function
- Focused and cohesive
- Easier to understand and maintain

#### Bounded Context
- Clear boundaries between services
- Independent data models
- Minimal coupling

#### Decentralized Governance
- Teams choose their own technologies
- Independent decision making
- Faster innovation

#### Failure Isolation
- One service failure doesn't crash system
- Circuit breakers prevent cascading failures
- Graceful degradation

### Communication Patterns

#### Synchronous Communication
- REST APIs
- GraphQL
- gRPC
- Request-response pattern

#### Asynchronous Communication
- Message queues
- Event streaming
- Pub/sub
- Fire-and-forget pattern

### Data Management

#### Database per Service
- Each service owns its data
- No shared databases
- Independent scaling

#### Shared Database (Anti-pattern)
- Multiple services access same database
- Tight coupling
- Difficult to evolve independently

#### API Composition
- Service calls multiple services to gather data
- Simple to implement
- Performance overhead

#### CQRS
- Separate read and write models
- Optimized for each use case
- Increased complexity

### Service Discovery

#### Client-Side Discovery
- Client queries service registry
- Client selects service instance
- Examples: Netflix Eureka, Consul

#### Server-Side Discovery
- Client calls load balancer
- Load balancer routes to service
- Examples: AWS ALB, Kubernetes Service

### Deployment Strategies

#### Blue-Green Deployment
- Two identical production environments
- Switch traffic between them
- Zero downtime
- Double resource cost

#### Canary Deployment
- Gradually roll out to subset of users
- Monitor for issues
- Quick rollback if needed
- Reduced risk

#### Rolling Deployment
- Update instances gradually
- Always some instances available
- Potential version conflicts

---

## Database Systems

### Relational Databases

#### Normalization
- **First Normal Form (1NF)**: Atomic values
- **Second Normal Form (2NF)**: No partial dependencies
- **Third Normal Form (3NF)**: No transitive dependencies
- **Boyce-Codd Normal Form (BCNF)**: Stronger 3NF

#### Indexing
- **B-Tree Index**: Balanced tree structure
- **Hash Index**: Hash-based lookup
- **Bitmap Index**: Efficient for low-cardinality columns
- **Full-Text Index**: Text search capabilities

#### Transactions
- **BEGIN**: Start transaction
- **COMMIT**: Save changes
- **ROLLBACK**: Undo changes
- **ACID properties**

#### Concurrency Control
- **Optimistic Locking**: Detect conflicts at commit time
- **Pessimistic Locking**: Lock resources during transaction
- **MVCC (Multi-Version Concurrency Control)**: Snapshot isolation

### NoSQL Databases

#### Document Databases
- JSON/BSON documents
- Flexible schema
- Nested documents
- Examples: MongoDB, Couchbase

#### Key-Value Stores
- Simple key-value pairs
- High performance
- Limited query capabilities
- Examples: Redis, DynamoDB

#### Column-Family Stores
- Wide-column storage
- Efficient for time-series data
- Flexible schema
- Examples: Cassandra, HBase

#### Graph Databases
- Nodes and relationships
- Efficient for complex queries
- Social networks, recommendations
- Examples: Neo4j, Amazon Neptune

### Database Scaling

#### Read Replicas
- Primary handles writes
- Replicas handle reads
- Eventual consistency
- Improved read performance

#### Sharding
- Horizontal partitioning
- Distribute data across servers
- Increased complexity
- Linear scalability

#### Partitioning
- Split large tables
- Improve query performance
- Same server
- Vertical or horizontal

---

## API Design

### RESTful APIs

#### Principles
- **Resource-Based**: Everything is a resource
- **Stateless**: Each request contains all info
- **Uniform Interface**: Consistent design
- **Layered System**: Can have intermediaries

#### HTTP Methods
- **GET**: Retrieve resource
- **POST**: Create resource
- **PUT**: Update entire resource
- **PATCH**: Partial update
- **DELETE**: Remove resource

#### Status Codes
- **2xx**: Success
- **3xx**: Redirection
- **4xx**: Client error
- **5xx**: Server error

#### Best Practices
- Version your APIs
- Use nouns for resources
- Implement pagination
- Rate limiting
- Authentication & authorization

### GraphQL

#### Advantages
- Query exactly what you need
- Single endpoint
- Strongly typed schema
- Self-documenting

#### Concepts
- **Queries**: Read operations
- **Mutations**: Write operations
- **Subscriptions**: Real-time updates
- **Resolvers**: Data fetching functions

### gRPC

#### Features
- Protocol Buffers for serialization
- HTTP/2 for transport
- Bi-directional streaming
- High performance

#### Use Cases
- Microservices communication
- Real-time streaming
- High-performance APIs

### API Security

#### Authentication
- **API Keys**: Simple but limited
- **OAuth 2.0**: Industry standard
- **JWT**: Stateless tokens
- **mTLS**: Mutual TLS

#### Authorization
- **Role-Based Access Control (RBAC)**
- **Attribute-Based Access Control (ABAC)**
- **Scope-Based Authorization**

#### Rate Limiting
- Prevent abuse
- Fair resource allocation
- Token bucket algorithm
- Sliding window algorithm

---

## Security

### Authentication vs Authorization

#### Authentication
- Verify identity
- "Who are you?"
- Methods: Passwords, OAuth, SAML, JWT

#### Authorization
- Verify permissions
- "What can you do?"
- Methods: RBAC, ABAC, ACLs

### Common Security Threats

#### Injection Attacks
- SQL Injection
- NoSQL Injection
- Command Injection
- Prevention: Parameterized queries, input validation

#### Cross-Site Scripting (XSS)
- Inject malicious scripts
- Steal session cookies
- Prevention: Input sanitization, CSP headers

#### Cross-Site Request Forgery (CSRF)
- Trick user into unwanted actions
- Prevention: CSRF tokens, SameSite cookies

#### Denial of Service (DoS/DDoS)
- Overwhelm system with requests
- Prevention: Rate limiting, WAF, CDN

### Security Best Practices

#### Encryption
- **In Transit**: TLS/SSL
- **At Rest**: Database encryption, disk encryption
- **In Use**: Memory encryption

#### Secure Headers
- Content Security Policy (CSP)
- X-Frame-Options
- X-XSS-Protection
- Strict-Transport-Security

#### Input Validation
- Validate all inputs
- Use allowlists not blocklists
- Sanitize output
- Parameterized queries

#### Principle of Least Privilege
- Minimum required permissions
- Regular access reviews
- Separate accounts for different roles

---

## Monitoring & Observability

### The Three Pillars of Observability

#### Logs
- Discrete events
- Text-based
- Structured vs unstructured
- Examples: Application logs, access logs

#### Metrics
- Numerical measurements
- Time-series data
- Aggregatable
- Examples: CPU usage, request count, error rate

#### Traces
- Request journey through system
- Distributed tracing
- Spans and spans
- Examples: Jaeger, Zipkin, AWS X-Ray

### Key Metrics

#### RED Method
- **Rate**: Requests per second
- **Errors**: Failed requests
- **Duration**: Request latency

#### USE Method
- **Utilization**: Resource usage percentage
- **Saturation**: How much work is queued
- **Errors**: Error rates

#### Golden Signals
- **Latency**: Request duration
- **Traffic**: Request volume
- **Errors**: Failed requests
- **Saturation**: Resource utilization

### Alerting

#### Alert Types
- **Threshold Alerts**: Value crosses threshold
- **Anomaly Detection**: Unusual patterns
- **Composite Alerts**: Multiple conditions

#### Best Practices
- Alert on symptoms, not causes
- Include actionable information
- Avoid alert fatigue
- Test alerting procedures

### Monitoring Tools

#### APM (Application Performance Monitoring)
- New Relic
- Datadog
- AppDynamics
- Dynatrace

#### Infrastructure Monitoring
- Prometheus
- Grafana
- CloudWatch
- Azure Monitor

#### Log Management
- ELK Stack (Elasticsearch, Logstash, Kibana)
- Splunk
- Fluentd
- Loki

---

## Performance Optimization

### Optimization Strategies

#### Database Optimization
- **Indexing**: Create appropriate indexes
- **Query Optimization**: Optimize SQL queries
- **Connection Pooling**: Reuse database connections
- **Read Replicas**: Offload read queries

#### Application Optimization
- **Async Processing**: Non-blocking operations
- **Caching**: Reduce expensive operations
- **Compression**: Reduce data size
- **Lazy Loading**: Load data on demand

#### Network Optimization
- **CDN**: Distribute content globally
- **HTTP/2**: Multiplexing, header compression
- **Keep-Alive**: Reuse connections
- **Gzip/Brotli**: Compress responses

### Performance Testing

#### Load Testing
- Simulate expected load
- Identify bottlenecks
- Validate capacity

#### Stress Testing
- Test beyond expected load
- Find breaking point
- Test recovery

#### Spike Testing
- Sudden load increases
- Test handling of traffic spikes
- Validate auto-scaling

#### Tools
- JMeter
- Gatling
- Locust
- k6

### Performance Metrics

#### Response Time
- Time to process request
- P50, P95, P99 percentiles
- Target: < 200ms for interactive apps

#### Throughput
- Requests per second
- Transactions per second
- Target: Scale with user base

#### Resource Utilization
- CPU usage
- Memory usage
- Disk I/O
- Network I/O

---

## Infrastructure & Deployment

### Infrastructure as Code (IaC)

#### Benefits
- Version control
- Reproducibility
- Automation
- Documentation

#### Tools
- **Terraform**: Multi-cloud IaC
- **AWS CloudFormation**: AWS-specific
- **Ansible**: Configuration management
- **Kubernetes**: Container orchestration

### Containerization

#### Docker
- Package application with dependencies
- Consistent environments
- Easy deployment

#### Kubernetes
- Container orchestration
- Auto-scaling
- Self-healing
- Service discovery

### CI/CD (Continuous Integration/Continuous Deployment)

#### CI Pipeline
- Code commits
- Automated tests
- Code quality checks
- Build artifacts

#### CD Pipeline
- Deploy to staging
- Automated tests
- Deploy to production
- Rollback capability

#### Tools
- **Jenkins**: Flexible, plugin-based
- **GitLab CI**: Integrated with GitLab
- **GitHub Actions**: Integrated with GitHub
- **CircleCI**: Cloud-based, fast

### Deployment Strategies

#### Blue-Green Deployment
- Two production environments
- Switch traffic
- Zero downtime
- Quick rollback

#### Canary Deployment
- Gradual rollout
- Monitor metrics
- Quick rollback
- Reduced risk

#### Rolling Deployment
- Update instances gradually
- Always available
- Version conflicts possible

#### Feature Flags
- Enable/disable features without deployment
- A/B testing
- Gradual rollout
- Quick rollback

### Cloud Computing Models

#### IaaS (Infrastructure as a Service)
- Virtual machines
- Networking
- Storage
- Examples: AWS EC2, Google Compute Engine

#### PaaS (Platform as a Service)
- Managed platform
- Focus on code
- Examples: Heroku, Google App Engine

#### SaaS (Software as a Service)
- Complete software solution
- No infrastructure management
- Examples: Salesforce, Slack

#### Serverless
- Pay per execution
- Auto-scaling
- No server management
- Examples: AWS Lambda, Google Cloud Functions

---

## Additional Concepts

### Design Patterns

#### Circuit Breaker
- Prevent cascading failures
- Three states: Closed, Open, Half-Open
- Example: Hystrix, Resilience4j

#### Bulkhead Pattern
- Isolate resources
- Prevent resource exhaustion
- Limit concurrent operations

#### Retry Pattern
- Retry failed operations
- Exponential backoff
- Idempotency required

#### Throttling Pattern
- Limit request rate
- Prevent overload
- Fair resource allocation

### Data Consistency Patterns

#### Distributed Transactions
- Two-Phase Commit (2PC)
- Three-Phase Commit (3PC)
- Saga Pattern

#### Eventual Consistency
- Gossip Protocol
- Read Repair
- Write Repair

#### Conflict Resolution
- Last Write Wins
- Application-specific resolution
- Operational Transformation

### Network Design

#### DNS (Domain Name System)
- Domain to IP resolution
- Caching
- Load balancing
- DNS-based routing

#### CDN (Content Delivery Network)
- Edge locations
- Static content delivery
- Reduced latency
- DDoS protection

#### Load Balancing
- Distribute traffic
- Health checks
- SSL termination
- Session persistence

### Storage Systems

#### Object Storage
- Scalable file storage
- S3-compatible
- Examples: AWS S3, Google Cloud Storage

#### Block Storage
- Raw block devices
- High performance
- Examples: AWS EBS, Azure Disk Storage

#### File Storage
- Network file systems
- Shared access
- Examples: EFS, Azure Files

---

## Real-World Examples

### Netflix
- **Architecture**: Microservices
- **Message Queue**: Kafka for event streaming
- **Database**: Cassandra, DynamoDB
- **CDN**: Open Connect (custom CDN)
- **Chaos Engineering**: Simulates failures

### Uber
- **Architecture**: Microservices
- **Message Queue**: Kafka, SQS
- **Cache**: Redis for real-time tracking
- **Database**: PostgreSQL, MySQL, Schemaless
- **API**: GraphQL for mobile apps

### Airbnb
- **Architecture**: Microservices
- **Message Queue**: RabbitMQ, Kafka
- **Database**: PostgreSQL, Redis
- **Search**: Elasticsearch
- **Payment**: Stripe integration

### Amazon
- **Architecture**: Service-oriented
- **Message Queue**: SQS, SNS, Kinesis
- **Database**: DynamoDB, Aurora, RDS
- **CDN**: CloudFront
- **Compute**: EC2, Lambda

---

## System Design Interview Tips

### Framework for System Design Interviews

1. **Clarify Requirements**
   - Functional requirements
   - Non-functional requirements
   - Constraints and assumptions

2. **Estimate Scale**
   - Traffic volume
   - Data size
   - Growth projections

3. **High-Level Design**
   - Architecture diagram
   - Key components
   - Data flow

4. **Deep Dive**
   - Detailed component design
   - Data models
   - APIs

5. **Bottlenecks**
   - Identify potential issues
   - Propose solutions
   - Trade-offs

6. **Scalability**
   - Horizontal vs vertical scaling
   - Database scaling
   - Caching strategies

### Common System Design Interview Questions

- Design a URL shortener (like bit.ly)
- Design a unique ID generator (like Twitter Snowflake)
- Design a chat system (like WhatsApp)
- Design a streaming service (like Netflix)
- Design a file storage system (like Dropbox)
- Design a social media feed (like Twitter/Facebook)
- Design a web crawler (like Google)
- Design a key-value store (like Redis)
- Design a rate limiter
- Design a notification system

---

## Conclusion

System design is about making trade-offs between different requirements and constraints. There's no perfect solution - only solutions that best fit the specific use case.

**Key Takeaways:**
- Start with requirements and constraints
- Consider scalability, reliability, and performance
- Use appropriate patterns and technologies
- Plan for failure and monitoring
- Iterate and improve over time

**Remember:**
- Premature optimization is the root of all evil
- Simple solutions are often better
- Measure before optimizing
- Design for evolution and change
