# Distributed Microservices

Study notes on building and running distributed microservices with **Spring Boot**, **Spring Cloud** and **Resilience4j**. They cover how services talk to each other, find each other, survive failures, share configuration, and stay observable, then end with running scheduled jobs safely across many instances.

Each note is a Markdown file in [`Notes/`](Notes/) with diagrams in [`Notes/diagrams/`](Notes/diagrams/). Every note has previous / index / next links at the top, so you can read the series in order.

**Start here:** [Notes index](Notes/00_Distributed_Microservices_Index.md)

## Topics

### Service-to-service communication
| # | Topic |
|---|---|
| 01 | [RestTemplate](Notes/01_RestTemplate_Notes.md) |
| 02 | [RestClient](Notes/02_RestClient_Notes.md) |
| 03 | [FeignClient (Spring Cloud OpenFeign)](Notes/03_FeignClient_Notes.md) |

### Discovery and load balancing
| # | Topic |
|---|---|
| 04 | [Service Discovery (Eureka)](Notes/04_Service_Discovery_Notes.md) |
| 05 | [Client Side Load Balancer](Notes/05_Client_Side_Load_Balancer_Notes.md) |

### Fault tolerance (Resilience4j)
| # | Topic |
|---|---|
| 06 | [Rate Limiter](Notes/06_Rate_Limiter_Notes.md) |
| 07 | [Bulkhead](Notes/07_Bulkhead_Notes.md) |
| 08 | [Retry](Notes/08_Retry_Notes.md) |
| 09 | [Circuit Breaker](Notes/09_Circuit_Breaker_Notes.md) |

### API Gateway
| # | Topic |
|---|---|
| 10 | [API Gateway – Part 1](Notes/10_API_Gateway_Part1_Notes.md) |
| 11 | [API Gateway – Part 2: Filters](Notes/11_API_Gateway_Part2_Notes.md) |

### Configuration management
| # | Topic |
|---|---|
| 12 | [Centralized Configuration (Spring Cloud Config)](Notes/12_Centralized_Configuration_Notes.md) |
| 13 | [@RefreshScope](Notes/13_Refresh_Scope_Notes.md) |
| 14 | [Spring Cloud Bus](Notes/14_Cloud_Bus_Notes.md) |

### Observability
| # | Topic |
|---|---|
| 15 | [Distributed Tracing (Micrometer + OpenTelemetry)](Notes/15_Distributed_Tracing_Notes.md) |
| 16 | [Distributed Logging – Part 1: Logging in One Application](Notes/16_Distributed_Logging_Part1_Notes.md) |
| 17 | [Distributed Logging – Part 2: Appenders and logback-spring.xml](Notes/17_Distributed_Logging_Part2_Notes.md) |
| 18 | [Distributed Logging – Part 3: Async Logging, Filters, Patterns, JSON and PII](Notes/18_Distributed_Logging_Part3_Notes.md) |
| 19 | [Distributed Logging – Part 4: MDC, Correlation ID and Distributed Logging](Notes/19_Distributed_Logging_Part4_Notes.md) |

### Distributed scheduling
| # | Topic |
|---|---|
| 20 | [Distributed Scheduler – Part 1: Scheduler Fundamentals (Leader-Follower)](Notes/20_Distributed_Scheduler_Part1_Notes.md) |
| 21 | [Distributed Scheduler – Part 2: @Scheduled and Cron](Notes/21_Distributed_Scheduler_Part2_Notes.md) |
| 22 | [Distributed Scheduler – Part 3: Common Pitfalls of Background Jobs](Notes/22_Distributed_Scheduler_Part3_Notes.md) |
| 23 | [Distributed Scheduler – Part 4: Multiple Instances and ShedLock](Notes/23_Distributed_Scheduler_Part4_Notes.md) |

## Suggested reading order

The notes build on each other, so reading them in number order works best. The running example is an **Order Service** calling a **Product Service**. It starts with hardcoded URLs and adds discovery, load balancing, resilience, a gateway, central config and observability one step at a time.

If you only need one area:

- **Resilience:** read 04–05 for context, then 06–09.
- **Config:** 12 → 13 → 14.
- **Logging and tracing:** 15, then 16–19 (19 depends on 15).
- **Scheduling:** 20 → 23.

## Repository layout

```
.
├── README.md
└── Notes/
    ├── 00_Distributed_Microservices_Index.md   # table of contents
    ├── 01_RestTemplate_Notes.md … 23_Distributed_Scheduler_Part4_Notes.md
    └── diagrams/                               # PNG diagrams referenced by the notes
```
