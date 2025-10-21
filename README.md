# Common-Publishing-Orchestration-and-Stream-Transformation
A **centralized, multitenant middleware service** designed to consume JSON events from multiple event streaming platforms (e.g., NATS.io, Kafka) for multiple tenants, transform these events into XML-based payloads, and deliver them to tenant-specific downstream systems

## Features

- Centralized multitenant architecture supporting multiple tenants simultaneously  
- Supports multiple event streaming platforms:  
  - NATS.io  
  - Apache Kafka  
  - Amazon Kinesis  
  - Google Pub/Sub  
  - RabbitMQ  
  - Redis Streams  
- Configurable per tenant:  
  - Inbound event source and connection details  
  - Subscription topics or queues  
  - Payload format (JSON, Avro, etc.)  
  - Downstream endpoint type (SOAP, EAI HTTP) and URL  
  - Authentication method (Basic Auth, Session Token, SSO, etc.)  
  - Field name mappings  
  - Payload size limits  
- Integration with **Tenant Management Service (TMS)** for dynamic tenant configuration and secrets management  
- Tenant isolation via scoped event routing, configuration, and monitoring  
- Supports retries, dead-letter queues, and error handling per tenant  
- Extensible modular design for adding new event sources, payload formats, and auth mechanisms  

---

## Architecture Overview

```mermaid
graph TD
  A[Event Streaming Platforms] -->|Event Streams - JSON, Avro, etc.| EventSources

  subgraph EventSources[Event Sources]
    A1[NATS.io]
    A2[Apache Kafka]
    A3[Amazon Kinesis]
    A4[Google Pub/Sub]
    A5[RabbitMQ]
    A6[Redis Streams]
  end

  EventSources -->|Inbound Events per tenant| B[Common Stream Transformation And Routing]
  C[Tenant Management Service - TMS]

  B -->|Tenant Config & Secrets Request| C
  C -->|Tenant Config & Secrets Response| B

  B -->|Transformed XML Payloads per tenant| DownstreamSystems

  subgraph DownstreamSystems[Downstream XML-based Systems]
    D1[Siebel CRM]
    D2[Oracle SOA Suite]
    D3[IBM Integration Bus]
    D4[Microsoft BizTalk Server]
    D5[MuleSoft Anypoint Platform]
  end

```

## How It Works
- **Tenant Configuration**: Tenant Management Service (TMS) stores tenant-specific configs, including event source connections, topics, field mappings, downstream endpoint info, and auth credentials.  
- **Dynamic Subscription**: Middleware queries TMS to discover tenants and their event stream subscriptions, then connects to those event sources concurrently.  
- **Event Consumption**: Middleware receives JSON (or configured format) events per tenant from event streams.  
- **Transformation**: Applies tenant-specific field mappings to transform inbound JSON into XML payloads suitable for the tenant's downstream system (e.g., Siebel SOAP API).  
- **Delivery**: Sends transformed XML payloads to tenant-specific endpoints, using configured authentication and enforcing payload size limits.  
- **Reliability**: Implements per-tenant retries, dead-letter queues, and logs errors.  
- **Monitoring & Isolation**: Collects metrics and logs segmented by tenant for operational visibility and support.  

## Configuration
All tenant-specific configurations are managed centrally in the Tenant Management Service (TMS). The middleware dynamically loads these configurations at startup and periodically refreshes them.

## Getting Started
Please refer to the Tenant Management Service documentation for onboarding tenants and managing their configurations. The middleware service itself requires deployment in an environment with connectivity to your event streaming platforms and downstream systems.

## Roadmap
1. Admin UI integration with TMS for tenant lifecycle management  
2. Enhanced monitoring dashboards with tenant-specific metrics  
3. Support for additional event sources and authentication schemes  
4. Outbound multitenant event streaming support (e.g., Siebel → Event Streams)  

## Contributing
Contributions welcome! Please open issues or PRs.
