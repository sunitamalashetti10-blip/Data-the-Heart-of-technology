# Data: The Heart of Technology

> **A quick interview pocket guide to the 26 connected areas that create, move, protect, and turn data into value.**

Technology is more than devices and software: it is the lifecycle of data. A phone sensor, a bank transaction, a video stream, and a map route all depend on data being captured, transmitted, transformed, stored, secured, and used responsibly.

**How to use this guide:** choose a topic from the contents, review the ten short interview questions, then connect the idea to the examples and architecture diagrams. The answers are concise starting points; expand them with a design decision, trade-off, or real example in an interview.

## Contents

1. [Device and hardware](#1-device-and-hardware)
2. [Operating systems](#2-operating-systems)
3. [Application ecosystem](#3-application-ecosystem)
4. [Frontend engineering](#4-frontend-engineering)
5. [Backend engineering](#5-backend-engineering)
6. [Database and storage](#6-database-and-storage)
7. [Infrastructure](#7-infrastructure)
8. [Cloud computing](#8-cloud-computing)
9. [AI and machine learning](#9-ai-and-machine-learning)
10. [Quantum computing](#10-quantum-computing)
11. [DevOps and platform engineering](#11-devops-and-platform-engineering)
12. [Cybersecurity and privacy](#12-cybersecurity-and-privacy)
13. [Networking and communication](#13-networking-and-communication)
14. [Data engineering](#14-data-engineering)
15. [Analytics and business intelligence](#15-analytics-and-business-intelligence)
16. [Multimedia and digital content](#16-multimedia-and-digital-content)
17. [Software testing and quality](#17-software-testing-and-quality)
18. [Observability and monitoring](#18-observability-and-monitoring)
19. [Distributed systems](#19-distributed-systems)
20. [Software architecture](#20-software-architecture)
21. [Automation and robotics](#21-automation-and-robotics)
22. [Blockchain and Web3](#22-blockchain-and-web3)
23. [Digital business and e-commerce](#23-digital-business-and-e-commerce)
24. [Research and emerging technology](#24-research-and-emerging-technology)
25. [Healthcare](#25-healthcare)
26. [Banking and transactions](#26-banking-and-transactions)
27. [Connected-application case studies](#connected-application-case-studies)
28. [End-to-end data architecture](#end-to-end-data-architecture)
29. [Quick coding patterns](#quick-coding-patterns)
30. [References](#references)

---

## 1. Device and hardware

1. **Q: What is hardware in a data system?** **A:** Physical components that sense, compute, store, or transmit data, such as processors, memory, disks, and radios.
2. **Q: How do sensors produce data?** **A:** They convert a physical measurement—such as temperature, motion, or light—into a digital signal.
3. **Q: What is the difference between RAM and storage?** **A:** RAM is fast, temporary working memory; storage retains data when power is off.
4. **Q: What is an embedded device?** **A:** A purpose-built computer inside another product, usually with constrained power, memory, and compute.
5. **Q: What makes an IoT device different from a general-purpose computer?** **A:** It commonly captures telemetry and communicates over a network with limited user interaction and resources.
6. **Q: What is edge computing?** **A:** Processing data near the device or source to reduce latency, bandwidth use, or dependence on a remote service.
7. **Q: Why do wearables need efficient hardware?** **A:** Battery, size, and heat limits require low-power sensors and processors that collect only useful data.
8. **Q: How should a device handle intermittent connectivity?** **A:** Buffer events locally, attach timestamps and sequence identifiers, and synchronize safely when a connection returns.
9. **Q: What is firmware?** **A:** Low-level software that controls a device’s hardware and provides its basic operating behavior.
10. **Q: What hardware trade-off would you explain in an interview?** **A:** Compare cost, performance, energy use, reliability, and upgradeability against the workload.

## 2. Operating systems

1. **Q: What does an operating system do?** **A:** It manages hardware resources and provides services and interfaces for applications.
2. **Q: What is a process?** **A:** An executing program with its own address space and operating-system-managed resources.
3. **Q: What is a thread?** **A:** A unit of execution within a process; threads share process memory but have separate execution state.
4. **Q: What is virtual memory?** **A:** An abstraction that gives processes isolated address spaces and lets the OS manage physical memory.
5. **Q: What is a system call?** **A:** A controlled request from an application to the operating system for a service such as file or network access.
6. **Q: How do permissions help protect data?** **A:** They restrict which users or processes can read, change, or execute resources.
7. **Q: What is the difference between a kernel and a user-space application?** **A:** The kernel manages privileged system operations; applications run with restricted access through OS interfaces.
8. **Q: Why do mobile operating systems sandbox apps?** **A:** To isolate app data and limit access to sensitive resources unless permission is granted.
9. **Q: What is a container compared with an operating system?** **A:** A container isolates an application while sharing the host kernel; it is not a full separate kernel.
10. **Q: What OS concerns matter for wearable devices?** **A:** Power management, sensor access, secure updates, background limits, and reliable synchronization.

## 3. Application ecosystem

1. **Q: What is an application ecosystem?** **A:** The applications, services, users, devices, and integrations that work together to deliver a capability.
2. **Q: What is SaaS?** **A:** Software delivered as a managed service, typically accessed through a browser or API.
3. **Q: What is an API integration?** **A:** A defined interface that lets one application request data or actions from another.
4. **Q: Why do applications use identity providers?** **A:** To centralize authentication and make access easier to manage across services.
5. **Q: What is a multi-tenant application?** **A:** One service instance serves multiple customers while logically isolating each customer’s data.
6. **Q: What does interoperability mean?** **A:** Different systems can exchange and correctly interpret information using agreed formats and interfaces.
7. **Q: Why do applications need data governance?** **A:** To establish ownership, quality, access, retention, and acceptable use of data.
8. **Q: How can an application ecosystem fail?** **A:** Poorly managed dependencies, incompatible interfaces, weak access controls, or unclear data ownership can disrupt it.
9. **Q: What is an event-driven integration?** **A:** A producer publishes an event and interested consumers react without a direct request-response dependency.
10. **Q: Give an example of an application ecosystem.** **A:** An online order connects a storefront, payment provider, inventory, fulfillment, notifications, and analytics.

## 4. Frontend engineering

1. **Q: What is frontend engineering?** **A:** Building the user-facing interface and client-side behavior of a digital application.
2. **Q: What roles do HTML, CSS, and JavaScript play?** **A:** HTML structures content, CSS styles it, and JavaScript adds behavior.
3. **Q: What is a component-based UI?** **A:** An interface assembled from reusable units with defined inputs, state, and behavior.
4. **Q: What is responsive design?** **A:** Designing layouts that adapt to different screen sizes, orientations, and input methods.
5. **Q: What is accessibility in web development?** **A:** Designing so people with different abilities can perceive, operate, and understand the interface.
6. **Q: Why validate data in the browser and on the server?** **A:** Client validation improves feedback; server validation is essential because clients cannot be trusted.
7. **Q: What is state in a frontend application?** **A:** Data that determines the current UI, such as a selected route, cart, or loading status.
8. **Q: How can a frontend improve perceived performance?** **A:** Load critical content first, minimize unnecessary work, and provide clear loading and error states.
9. **Q: What is cross-site scripting (XSS)?** **A:** An injection flaw where untrusted content executes as script in another user’s browser.
10. **Q: What frontend detail matters in a map or video app?** **A:** Keep controls accessible and responsive while handling large, changing datasets efficiently.

## 5. Backend engineering

1. **Q: What does a backend do?** **A:** It implements application rules, exposes APIs, coordinates data access, and integrates with other services.
2. **Q: What is a REST API?** **A:** A resource-oriented HTTP interface that uses standard methods and representations.
3. **Q: What is authentication versus authorization?** **A:** Authentication verifies identity; authorization decides what that identity may do.
4. **Q: Why use input validation?** **A:** It rejects malformed or unsafe data before it reaches business logic or storage.
5. **Q: What is idempotency?** **A:** Repeating the same operation has the same effect as performing it once, often enabled by an idempotency key.
6. **Q: What is a background job?** **A:** Work performed asynchronously outside the immediate user request, such as sending a receipt.
7. **Q: When might you choose a monolith over microservices?** **A:** When the product and team are small enough that one deployable system is simpler to build and operate.
8. **Q: What is rate limiting?** **A:** Restricting request volume over time to protect service capacity and provide fair usage.
9. **Q: How should a backend manage secrets?** **A:** Load them from an approved secrets manager or protected runtime configuration, never from source code.
10. **Q: What backend services might a video application need?** **A:** Authentication, catalog, playback authorization, metadata, recommendations, and telemetry services.

## 6. Database and storage

1. **Q: When is a relational database a good fit?** **A:** When structured records and transactions benefit from a schema, constraints, and relational queries.
2. **Q: When might NoSQL be appropriate?** **A:** When access patterns, scale, or flexible data shape favor a non-relational model.
3. **Q: What is a primary key?** **A:** A unique identifier for a row or record.
4. **Q: What is an index?** **A:** An auxiliary data structure that speeds selected queries at the cost of storage and write overhead.
5. **Q: What does ACID stand for?** **A:** Atomicity, consistency, isolation, and durability—the key properties of reliable database transactions.
6. **Q: What is normalization?** **A:** Organizing relational data to reduce duplication and update anomalies.
7. **Q: What is a data lake?** **A:** A repository for data in varied formats, often retained for later processing and analysis.
8. **Q: What is a data warehouse?** **A:** A system optimized for curated, analytical queries across integrated datasets.
9. **Q: How should backups be designed?** **A:** Define recovery objectives, keep protected copies, and regularly test restoration.
10. **Q: How would you store wearable measurements?** **A:** Use timestamped, user-linked records with units, provenance, access controls, and a defined retention policy.

## 7. Infrastructure

1. **Q: What is infrastructure in software delivery?** **A:** The compute, storage, network, and supporting systems that run applications.
2. **Q: What is a server?** **A:** A physical or virtual system that provides compute or another service to clients.
3. **Q: What is virtualization?** **A:** Abstracting physical resources so multiple isolated virtual machines can share a host.
4. **Q: What is a container image?** **A:** A packaged filesystem and metadata used to create consistent container instances.
5. **Q: What is a load balancer?** **A:** A component that distributes requests across eligible service instances.
6. **Q: What is a content delivery network (CDN)?** **A:** A geographically distributed system that caches and delivers content closer to users.
7. **Q: What is infrastructure capacity planning?** **A:** Estimating resource needs from demand, performance goals, growth, and failure scenarios.
8. **Q: Why are redundant components useful?** **A:** They reduce the chance that one component failure causes a full service outage.
9. **Q: What is infrastructure as code?** **A:** Managing infrastructure configuration through version-controlled, repeatable definitions.
10. **Q: What infrastructure helps stream video globally?** **A:** Origin storage, encoding workers, CDNs, network capacity, and monitoring across regions.

## 8. Cloud computing

1. **Q: What is cloud computing?** **A:** On-demand access to configurable computing resources delivered over a network.
2. **Q: What is IaaS?** **A:** Cloud infrastructure—such as virtual machines and networks—where customers manage much of the software stack.
3. **Q: What is PaaS?** **A:** A managed platform that reduces the need to operate underlying infrastructure.
4. **Q: What is serverless computing?** **A:** A model where the provider manages server capacity and execution scales with workload, often billed per use.
5. **Q: What is a cloud region?** **A:** A geographic area containing cloud infrastructure; regions may contain multiple isolated availability zones.
6. **Q: What is a hybrid cloud?** **A:** An architecture that connects on-premises environments with public cloud services.
7. **Q: How can cloud costs be controlled?** **A:** Tag resources, monitor usage, set budgets, right-size capacity, and remove unused resources.
8. **Q: What is the shared responsibility model?** **A:** The provider secures the cloud infrastructure while the customer remains responsible for configured workloads and data.
9. **Q: What is object storage suited for?** **A:** Durable storage of large unstructured objects such as images, backups, and media files.
10. **Q: Why might a maps service use cloud infrastructure?** **A:** It can scale geospatial processing and APIs while serving users across regions.

## 9. AI and machine learning

1. **Q: What is machine learning?** **A:** A set of methods that learn patterns from data to make predictions or decisions.
2. **Q: What is supervised learning?** **A:** Learning from examples paired with known labels or outcomes.
3. **Q: What is unsupervised learning?** **A:** Finding structure in data without supplied target labels.
4. **Q: What is a feature?** **A:** An input variable used by a model to make a prediction.
5. **Q: What is overfitting?** **A:** When a model learns training-specific details and performs poorly on unseen data.
6. **Q: Why separate training and test data?** **A:** To evaluate how well a model generalizes beyond the data used to fit it.
7. **Q: What is a large language model (LLM)?** **A:** A model trained on large text corpora to predict and generate language tokens.
8. **Q: What is model drift?** **A:** A decline in model performance as input data or the relationship being modeled changes.
9. **Q: How can recommendations be evaluated?** **A:** Use offline metrics and controlled online experiments, while monitoring relevance, fairness, and user impact.
10. **Q: What is responsible AI?** **A:** Developing and operating AI with attention to safety, privacy, fairness, transparency, and accountability.

## 10. Quantum computing

1. **Q: What is a qubit?** **A:** A quantum information unit that can be represented as a combination of basis states.
2. **Q: What is superposition?** **A:** A quantum state represented as a combination of possible basis states before measurement.
3. **Q: What is entanglement?** **A:** A quantum correlation between systems that cannot be described as independent states.
4. **Q: What is a quantum gate?** **A:** An operation that transforms the state of one or more qubits.
5. **Q: How does quantum computing differ from classical computing?** **A:** It uses quantum states and operations; it is not a faster replacement for every classical workload.
6. **Q: What is quantum measurement?** **A:** An operation that produces a classical outcome from a quantum state, with probabilities determined by that state.
7. **Q: What is quantum decoherence?** **A:** Loss of quantum-state behavior through interaction with the environment.
8. **Q: Why is error correction important?** **A:** Quantum states are fragile, so reliable computation requires detecting and correcting errors.
9. **Q: What is a current practical limitation?** **A:** Noise, limited qubit quality and scale, and demanding hardware make useful applications challenging.
10. **Q: How should a team evaluate a quantum use case?** **A:** Compare it with the best classical approach and measure whether a real, relevant advantage exists.

## 11. DevOps and platform engineering

1. **Q: What is DevOps?** **A:** A set of practices that brings development and operations together to deliver software reliably.
2. **Q: What is CI/CD?** **A:** Continuous integration validates changes frequently; continuous delivery or deployment automates release readiness or production release.
3. **Q: What is a build pipeline?** **A:** Automated steps that compile, test, scan, package, and prepare software for release.
4. **Q: What is infrastructure as code used for?** **A:** Creating, reviewing, and reproducing infrastructure changes through versioned definitions.
5. **Q: What is a deployment rollback?** **A:** Returning to a known-good version when a release causes unacceptable behavior.
6. **Q: What is a platform team?** **A:** A team that provides reusable tools and workflows so product teams can deliver safely with less operational friction.
7. **Q: What is a service-level objective (SLO)?** **A:** A target reliability level for a service, measured by a defined indicator over a period.
8. **Q: Why use small, frequent releases?** **A:** They reduce change size, make failures easier to isolate, and enable faster feedback.
9. **Q: What is a software supply-chain risk?** **A:** A risk introduced through dependencies, build tools, artifacts, or release processes.
10. **Q: How would you deploy a data pipeline safely?** **A:** Test transformations, version schemas, deploy incrementally, monitor outputs, and maintain a rollback or replay plan.

## 12. Cybersecurity and privacy

1. **Q: What is the CIA triad?** **A:** Confidentiality, integrity, and availability—the foundational goals of information security.
2. **Q: What is encryption at rest and in transit?** **A:** At-rest encryption protects stored data; in-transit encryption protects data moving between systems.
3. **Q: What is the principle of least privilege?** **A:** Give each identity only the access needed for its task, for only as long as needed.
4. **Q: What is multi-factor authentication (MFA)?** **A:** Authentication using two or more independent factor types.
5. **Q: What is the difference between hashing and encryption?** **A:** Hashing is generally one-way; encryption is reversible by an authorized holder of the key.
6. **Q: What is a threat model?** **A:** A structured way to identify assets, attackers, trust boundaries, threats, and mitigations.
7. **Q: What is data minimization?** **A:** Collect and retain only the data necessary for a defined purpose.
8. **Q: What should an incident response plan include?** **A:** Preparation, detection, containment, eradication, recovery, communication, and lessons learned.
9. **Q: Why is privacy not the same as security?** **A:** Security protects systems and data; privacy governs appropriate collection, use, sharing, and retention.
10. **Q: What protections matter for wearable health data?** **A:** Explicit permissions, encryption, strict access, limited retention, and clear user control over sharing.

## 13. Networking and communication

1. **Q: What is an IP address?** **A:** A network-layer address used to identify an interface for routing traffic.
2. **Q: What does DNS do?** **A:** It maps domain names to records such as IP addresses.
3. **Q: What is the difference between TCP and UDP?** **A:** TCP provides an ordered reliable byte stream; UDP offers datagrams without that built-in delivery guarantee.
4. **Q: What is HTTP?** **A:** An application protocol for exchanging requests and responses, commonly used by web APIs.
5. **Q: What does HTTPS add?** **A:** TLS protection for HTTP traffic, including encryption and server authentication.
6. **Q: What is Bluetooth used for?** **A:** Short-range wireless communication, including low-energy links between phones, accessories, and wearables.
7. **Q: What is latency?** **A:** The time taken for data to travel or for a system to respond.
8. **Q: What is bandwidth?** **A:** The capacity of a connection to transfer data over time.
9. **Q: Why can a mobile connection fail even when signal is present?** **A:** Congestion, DNS, routing, server health, or application-level problems may still prevent a successful request.
10. **Q: How can a wearable communicate efficiently?** **A:** Send compact, batched updates over a low-power link and retry safely when connectivity is interrupted.

## 14. Data engineering

1. **Q: What does a data engineer do?** **A:** Builds systems that collect, transform, validate, and deliver reliable data for applications and analysis.
2. **Q: What is ETL?** **A:** Extract data, transform it, then load it into a target system.
3. **Q: What is ELT?** **A:** Extract and load raw data first, then transform it in the target platform.
4. **Q: What is a data pipeline?** **A:** A sequence of steps that moves and transforms data from producers to consumers.
5. **Q: What is batch processing?** **A:** Processing accumulated data on a schedule or in bounded jobs.
6. **Q: What is stream processing?** **A:** Processing events continuously or with low latency as they arrive.
7. **Q: What is schema evolution?** **A:** Managing changes to data structure while maintaining compatibility between producers and consumers.
8. **Q: How do you improve data quality?** **A:** Define expectations, validate at ingestion and transformation stages, track failures, and assign ownership.
9. **Q: What is data lineage?** **A:** The trace of where data came from and how it was transformed and used.
10. **Q: How should a pipeline handle duplicate events?** **A:** Use stable event identifiers and idempotent writes or deduplication rules.

```python
def normalize_event(event):
    required = ("event_id", "user_id", "event_type", "occurred_at")
    missing = [key for key in required if not event.get(key)]
    if missing:
        raise ValueError(f"Missing required fields: {', '.join(missing)}")
    return {**event, "event_type": event["event_type"].strip().lower()}
```

## 15. Analytics and business intelligence

1. **Q: What is business intelligence (BI)?** **A:** The processes and tools that turn business data into reports, dashboards, and decisions.
2. **Q: What is a KPI?** **A:** A measurable indicator tied to an important business or operational objective.
3. **Q: What is a dashboard?** **A:** A visual summary of selected measures, usually designed to support recurring decisions.
4. **Q: What is a dimension versus a measure?** **A:** A dimension describes how to group data; a measure is a value to aggregate.
5. **Q: Why define metrics consistently?** **A:** Shared definitions prevent teams from making decisions based on conflicting calculations.
6. **Q: What is cohort analysis?** **A:** Comparing groups that share a starting event or time period to understand behavior over time.
7. **Q: What is an A/B test?** **A:** A controlled experiment comparing variants to estimate the effect of a change.
8. **Q: What can make a dashboard misleading?** **A:** Biased samples, unclear definitions, stale data, poor scales, or correlation presented as causation.
9. **Q: What is a data warehouse star schema?** **A:** A model with a central fact table connected to descriptive dimension tables.
10. **Q: How could a streaming service use BI?** **A:** Analyze playback quality, engagement, search behavior, and subscription outcomes with privacy-aware aggregation.

## 16. Multimedia and digital content

1. **Q: What is a codec?** **A:** Software or a standard that encodes and decodes media, often balancing quality, size, and compute.
2. **Q: What is a container format for media?** **A:** A file format that packages streams such as video, audio, and metadata.
3. **Q: What is adaptive bitrate streaming?** **A:** Selecting among encoded quality levels as network conditions and device capability change.
4. **Q: What is transcoding?** **A:** Converting media into another codec, resolution, bitrate, or format.
5. **Q: Why use a CDN for video?** **A:** It caches content closer to viewers, reducing origin load and often improving delivery latency.
6. **Q: What is a media manifest?** **A:** A description of available segments or renditions that a player uses to request playback.
7. **Q: What is metadata in a media library?** **A:** Descriptive data such as title, duration, language, rights, and accessibility tracks.
8. **Q: How do captions improve a video product?** **A:** They support deaf and hard-of-hearing users, language learning, and viewing without audio.
9. **Q: What is image compression?** **A:** Reducing image data size, either losslessly or with some quality loss.
10. **Q: What should a media pipeline monitor?** **A:** Encode failures, startup time, buffering, playback errors, quality changes, and delivery cost.

## 17. Software testing and quality

1. **Q: What is unit testing?** **A:** Testing a small unit of behavior in isolation, usually quickly and deterministically.
2. **Q: What is integration testing?** **A:** Testing whether multiple components work together through their interfaces.
3. **Q: What is end-to-end testing?** **A:** Exercising a user workflow across the integrated application stack.
4. **Q: What is regression testing?** **A:** Rechecking existing behavior after a change to detect unintended breakage.
5. **Q: What is test coverage?** **A:** A measure of which code or behavior was exercised; high coverage alone does not prove correctness.
6. **Q: What is a flaky test?** **A:** A test whose outcome changes unpredictably without a relevant code change.
7. **Q: What is performance testing?** **A:** Measuring behavior under defined workloads, including latency, throughput, and resource use.
8. **Q: What is security testing?** **A:** Evaluating whether controls resist misuse and whether vulnerabilities or misconfigurations exist.
9. **Q: What is a test pyramid?** **A:** A strategy favoring many fast unit tests, fewer integration tests, and a smaller number of end-to-end tests.
10. **Q: What should be tested in a route-planning feature?** **A:** Valid inputs, route correctness, edge cases, API failures, latency, and accessible user feedback.

## 18. Observability and monitoring

1. **Q: What is observability?** **A:** The ability to infer a system’s internal state from its outputs, especially logs, metrics, and traces.
2. **Q: What is a metric?** **A:** A numeric measurement recorded over time, such as request rate or error percentage.
3. **Q: What is a log?** **A:** A timestamped record of an event or application message.
4. **Q: What is a distributed trace?** **A:** A record of a request’s path and timing across multiple services.
5. **Q: What is an alert?** **A:** A notification triggered when a defined condition requires investigation or action.
6. **Q: What is a useful latency metric?** **A:** Percentiles such as p95 or p99 show slow user experiences that an average can hide.
7. **Q: What is cardinality in metrics?** **A:** The number of distinct label combinations; excessive cardinality can increase storage and query cost.
8. **Q: Why correlate logs and traces?** **A:** Shared request identifiers help connect a user-visible issue to events across services.
9. **Q: What makes an alert actionable?** **A:** It signals user or business impact, has a clear owner, and suggests a response.
10. **Q: What should be monitored in a wearable sync flow?** **A:** Sync success, delay, data freshness, battery-related interruptions, and privacy-safe error rates.

## 19. Distributed systems

1. **Q: What is a distributed system?** **A:** Multiple networked components cooperate to provide a service or process data.
2. **Q: Why is distributed computing difficult?** **A:** Networks can be slow or fail, clocks differ, and components can fail independently.
3. **Q: What is replication?** **A:** Keeping copies of data or services on multiple nodes for availability, scale, or resilience.
4. **Q: What is partitioning (sharding)?** **A:** Splitting data across nodes so each node handles only part of the total.
5. **Q: What is eventual consistency?** **A:** Replicas may temporarily differ but are expected to converge if updates stop and communication recovers.
6. **Q: What is a message queue?** **A:** A buffer that lets producers and consumers exchange work asynchronously.
7. **Q: What is at-least-once delivery?** **A:** A message is retried until acknowledged, so consumers must tolerate duplicates.
8. **Q: Why are distributed locks risky?** **A:** Network delays and failures can make ownership ambiguous; leases and fencing tokens can reduce stale-owner problems.
9. **Q: What is a circuit breaker?** **A:** A resilience pattern that temporarily stops calls to a failing dependency.
10. **Q: How can a map service remain responsive during a dependency outage?** **A:** Use timeouts, cached data where appropriate, graceful degradation, and clear status feedback.

## 20. Software architecture

1. **Q: What is software architecture?** **A:** The high-level structure of a system, including components, relationships, and important design decisions.
2. **Q: What is a design pattern?** **A:** A reusable approach to a recurring design problem, not a universal implementation recipe.
3. **Q: What is domain-driven design?** **A:** An approach that aligns software models and language with the business domain.
4. **Q: What is a bounded context?** **A:** A boundary within which a domain model and its terms have a consistent meaning.
5. **Q: What is a non-functional requirement?** **A:** A quality constraint such as security, availability, maintainability, or response time.
6. **Q: What is coupling?** **A:** The degree to which one component depends on another component’s details.
7. **Q: What is cohesion?** **A:** How closely related the responsibilities within a component are.
8. **Q: What is an architecture decision record (ADR)?** **A:** A short, versioned record of a significant design decision and its context.
9. **Q: What is a trade-off analysis?** **A:** Comparing design choices against requirements, constraints, costs, and operational consequences.
10. **Q: How would you design a location-aware application?** **A:** Separate location capture, consent, geospatial queries, routing, caching, and presentation behind clear interfaces.

## 21. Automation and robotics

1. **Q: What is automation?** **A:** Using software or machines to perform repeatable tasks with reduced manual intervention.
2. **Q: What is a robot?** **A:** A programmable system that senses its environment and performs physical actions.
3. **Q: What is a control loop?** **A:** A repeated process that measures system state, compares it with a target, and adjusts actions.
4. **Q: Why are sensors important in robotics?** **A:** They provide observations needed to estimate the environment and guide actions.
5. **Q: What is robotic process automation (RPA)?** **A:** Software automation that operates user interfaces or structured business workflows.
6. **Q: What is predictive maintenance?** **A:** Using equipment data to estimate failure risk and plan maintenance before breakdown.
7. **Q: What is a digital twin?** **A:** A digital representation of a physical asset or process that is updated using relevant data.
8. **Q: What is a safety interlock?** **A:** A control that prevents hazardous operation unless required safe conditions are met.
9. **Q: What is the role of simulation?** **A:** It enables testing scenarios and control logic before deploying to real equipment.
10. **Q: What data might an industrial robot produce?** **A:** Position, speed, force, cycle time, faults, environmental conditions, and maintenance events.

## 22. Blockchain and Web3

1. **Q: What is a blockchain?** **A:** A replicated ledger where participants validate and record transactions according to a shared protocol.
2. **Q: What is a distributed ledger?** **A:** A record maintained across multiple participants rather than by one central database owner.
3. **Q: What is a smart contract?** **A:** Code executed by a blockchain platform under its protocol rules.
4. **Q: What is a consensus mechanism?** **A:** A protocol that helps participants agree on the ledger’s valid state.
5. **Q: What is a public key used for?** **A:** It can identify an address or verify a digital signature; the private key must remain secret.
6. **Q: What is a non-fungible token (NFT)?** **A:** A unique token record; it does not by itself guarantee ownership of associated media or legal rights.
7. **Q: What is a blockchain oracle?** **A:** A mechanism that supplies external data to a smart contract, introducing a trust dependency.
8. **Q: What is a blockchain’s immutability trade-off?** **A:** Tamper resistance can complicate correction, privacy, and recovery from mistakes.
9. **Q: When might a conventional database be a better fit?** **A:** When participants trust a central operator and need efficient updates, privacy, and simpler operations.
10. **Q: What should be reviewed before using a smart contract?** **A:** Threats, access controls, upgrade strategy, auditability, and the consequences of irreversible execution.

## 23. Digital business and e-commerce

1. **Q: What is e-commerce?** **A:** Buying and selling products or services through digital systems.
2. **Q: What is an order lifecycle?** **A:** The progression from cart and payment through fulfillment, delivery, returns, and settlement.
3. **Q: What is a payment gateway?** **A:** A service that securely routes payment information and requests to payment processors.
4. **Q: What is inventory synchronization?** **A:** Keeping stock availability consistent across sales channels and fulfillment systems.
5. **Q: What is customer relationship management (CRM)?** **A:** Processes and software for managing customer interactions and related information.
6. **Q: What is enterprise resource planning (ERP)?** **A:** Integrated systems that support business functions such as finance, procurement, and operations.
7. **Q: How can an online store reduce duplicate orders?** **A:** Use idempotent checkout operations, unique order identifiers, and clear payment status transitions.
8. **Q: What is a recommendation system in retail?** **A:** A system that ranks products using signals such as user preferences, context, and item attributes.
9. **Q: What data helps optimize logistics?** **A:** Orders, inventory, locations, delivery events, capacity, and estimated travel times.
10. **Q: How does Amazon illustrate a data-driven business?** **A:** Product discovery, orders, inventory, delivery, and customer feedback form connected data workflows.

## 24. Research and emerging technology

1. **Q: What is edge computing useful for?** **A:** Workloads needing low latency, local autonomy, or reduced transfer of raw data.
2. **Q: What is a digital twin used for?** **A:** Monitoring or simulating an asset or process using a digital model and observed data.
3. **Q: What is bioinformatics?** **A:** Applying computational methods to biological data, such as sequences or clinical research datasets.
4. **Q: What is spatial computing?** **A:** Computing that understands or presents digital content in relation to physical space.
5. **Q: What is federated learning?** **A:** Training across data held in multiple locations while sharing model updates instead of centralizing all raw data.
6. **Q: What is synthetic data?** **A:** Artificially generated data designed to resemble selected properties of real data.
7. **Q: What is an important limitation of synthetic data?** **A:** It can preserve bias or fail to represent rare real-world cases.
8. **Q: How should an emerging technology be evaluated?** **A:** Start from a measurable need, compare mature alternatives, test risks, and define success criteria.
9. **Q: What is a proof of concept?** **A:** A small experiment that tests whether a technical idea is feasible under defined assumptions.
10. **Q: Why document research assumptions?** **A:** They make results reproducible and clarify where conclusions may not generalize.

## 25. Healthcare

1. **Q: Why is healthcare data especially sensitive?** **A:** It can reveal identity, diagnoses, treatment, and other intimate personal information.
2. **Q: What is an electronic health record (EHR)?** **A:** A digital record of a patient’s clinical information and care.
3. **Q: What is healthcare interoperability?** **A:** The ability of systems to exchange and use health information safely and consistently.
4. **Q: Why are standardized units important in clinical data?** **A:** They prevent ambiguity and unsafe comparisons or calculations.
5. **Q: What is clinical decision support?** **A:** Information or recommendations that help clinicians make care decisions while keeping professional judgment central.
6. **Q: How can medical images be protected?** **A:** Apply access controls, encryption, audit logging, secure transfer, and retention rules.
7. **Q: What is de-identification?** **A:** Reducing or removing identifying information, while recognizing re-identification may still be possible.
8. **Q: Why must healthcare software be validated?** **A:** Errors can affect patient safety, clinical workflows, and regulatory obligations.
9. **Q: What role can wearable data play in care?** **A:** It may provide measurements over time, subject to accuracy limits, consent, and clinical context.
10. **Q: What should happen when a health-data integration fails?** **A:** Preserve data integrity, surface the failure, avoid unsafe assumptions, and provide a recovery path.

## 26. Banking and transactions

1. **Q: What is a financial transaction?** **A:** A recorded movement or change in financial value between accounts or parties.
2. **Q: What is a ledger?** **A:** An ordered record of financial events used to determine balances and support audit.
3. **Q: Why is transaction atomicity important?** **A:** It prevents a partial operation from leaving related financial records inconsistent.
4. **Q: What is reconciliation?** **A:** Comparing independent records to detect and resolve differences.
5. **Q: What is fraud detection?** **A:** Identifying suspicious patterns or activity for review or protective action.
6. **Q: What is a credit score?** **A:** A score derived from defined financial factors to estimate credit risk; its use must be governed and explainable as required.
7. **Q: What is tokenization in payments?** **A:** Replacing sensitive payment data with a limited-use token to reduce exposure.
8. **Q: Why use an audit trail?** **A:** It records who did what and when, supporting accountability and investigation.
9. **Q: How should a payment API handle retries?** **A:** Use idempotency keys and explicit transaction states to avoid duplicate charges.
10. **Q: What is the difference between authentication and transaction authorization?** **A:** Authentication verifies the customer; transaction authorization approves or declines a particular payment.

---

## Connected-application case studies

These examples show how the same data lifecycle appears in familiar products. They are **conceptual architectures**, not claims about any company’s private implementation.

### Amazon-style e-commerce

Product views, inventory, cart actions, payments, fulfillment, and delivery updates create connected events. Reliable order identifiers, access controls, and reconciliation help preserve order and payment integrity.

### Bluetooth wearable synchronization

A wearable measures activity, buffers observations, and synchronizes them to a phone over Bluetooth Low Energy. The phone can validate and securely upload selected data after the user grants permission; intermittent links require safe retries and duplicate handling.

### YouTube-style video delivery

Creators upload media; processing produces metadata and playback renditions; storage and content delivery networks serve the appropriate media to viewers. Playback telemetry can help identify buffering or quality issues.

### Google Maps-style mapping and routing

Map applications combine geospatial data, user context, and routing computations to return a useful result. Location permissions, freshness, latency, and graceful behavior during connectivity issues are key design concerns.

### Netflix-style streaming

A streaming service needs catalog and playback metadata, media processing, adaptive delivery, and measurement of playback quality. Personalization should be balanced with privacy and user controls.

### Wearable technology

Wearables connect sensors, low-power operating systems, phone apps, cloud services, and dashboards. Measurements need timestamps, units, provenance, consent, retention limits, and clear communication of accuracy.

## End-to-end data architecture

The diagram traces a typical data path from a device or application to operational and analytical consumers. Security, quality, and governance apply throughout—not only at storage time.

```mermaid
flowchart LR
    A[Devices and apps] --> B[Capture and consent]
    B --> C[Network and API]
    C --> D[Validate and ingest]
    D --> E[Stream or batch processing]
    E --> F[(Operational database)]
    E --> G[(Lake or warehouse)]
    F --> H[Product features and services]
    G --> I[Analytics and ML]
    H --> J[People and decisions]
    I --> J
    K[Identity, encryption, privacy] -. controls .-> B
    K -. controls .-> C
    K -. controls .-> D
    K -. controls .-> E
    K -. controls .-> F
    K -. controls .-> G
    L[Logs, metrics, traces, quality checks] -. observe .-> C
    L -. observe .-> D
    L -. observe .-> E
    L -. observe .-> H
```

### Example: wearable-to-insight flow

```mermaid
sequenceDiagram
    participant W as Wearable sensor
    participant P as Phone app
    participant A as Secure API
    participant D as Data service
    participant U as User
    W->>W: Measure and timestamp
    W->>P: Sync over Bluetooth LE
    P->>U: Show permission and sync status
    U->>P: Approve selected data sharing
    P->>A: Upload validated, identified batch
    A->>D: Authenticate, validate, deduplicate
    D-->>P: Acknowledge accepted records
    D-->>U: Make permitted insights available
```

## Quick coding patterns

### SQL: aggregate daily events

```sql
SELECT
    CAST(occurred_at AS DATE) AS event_day,
    event_type,
    COUNT(*) AS event_count
FROM application_events
WHERE occurred_at >= :start_time
  AND occurred_at < :end_time
GROUP BY CAST(occurred_at AS DATE), event_type
ORDER BY event_day, event_type;
```

Use parameters for time bounds rather than concatenating user input into SQL. Confirm that the event timestamp column and timezone conventions match the application.

### API: make a write retry-safe

```http
POST /api/orders
Idempotency-Key: 8f4e3b2a-...
Content-Type: application/json

{"items":[{"sku":"A123","quantity":1}]}
```

The server should associate the key with the authenticated caller and request outcome, reject unsafe key reuse with a different payload, and return the prior result for a legitimate retry.

## References

These links point to primary documentation and standards for further reading. Product examples above are conceptual; consult current official documentation for implementation specifics.

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Bluetooth SIG: Bluetooth LE Primer](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/)
- [Google Maps Platform documentation](https://developers.google.com/maps/documentation)
- [YouTube Data API documentation](https://developers.google.com/youtube/v3)
- [Netflix Technology Blog](https://netflixtechblog.com/)
- [Android Health Connect documentation](https://developer.android.com/health-and-fitness/guides/health-connect)
- [MDN Web Docs: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [HL7 FHIR specification](https://hl7.org/fhir/)
- [NIST: Quantum Information Science](https://www.nist.gov/quantum-information-science)

---

**Core takeaway:** data creates value when it is accurate, timely, secure, understandable, and used for a clear purpose. Every device, application, network, database, and decision is part of that lifecycle.
