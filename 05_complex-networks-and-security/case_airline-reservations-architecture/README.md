# Case Study – Airline Reservation Architecture (BlueSkies)

## Scenario

BlueSkies is expanding from a regional airline to nationwide service. The organization:

- Will open reservation counters in major U.S. cities.
- Exposes a public web site for self-service booking.
- Expects well over 200,000 reservation transactions per day.

The core question: **Should the reservation platform be built around terminal-services or a mainframe-style transactional system?**

## Recommendation

I recommend a **mainframe-based reservation core** with thin reservation terminals and web front-ends that convert user actions into centralized transactions.

### Why this direction

1. **Optimized for heavy transactions**  
   Mainframe platforms are designed for high-volume, write-heavy workloads with strict consistency and durability requirements.

2. **Single source of truth**  
   All counters and web traffic hit a central reservation database. That simplifies concurrency control, inventory accuracy, and auditing.

3. **Operational resilience**  
   These platforms come with mature tooling for capacity planning, workload management, and failover—critical when downtime means lost revenue and reputation.

4. **Network efficiency**  
   Front-ends send compact transaction requests over the WAN instead of full GUI sessions. Links can be sized around transactional load, not remote-desktop traffic.

## Why terminal-services is not the core

Terminal-services works well for publishing Windows apps or managing legacy desktops, but it’s less suitable as the heart of a large reservation system:

- Each user session streams full GUI traffic and state.
- Scaling to hundreds of thousands of transactions per day would require many terminal servers and complex load balancing.
- The model is not purpose-built for large, centralized transactional databases.

For BlueSkies, terminal-services is a **presentation option**, not the transactional platform.

## High-level design

- **Core:** Mainframe reservation application and central reservations database.
- **Airport counters:** Thin terminals or lightweight PCs that speak to the mainframe application.
- **Web tier:** Load-balanced web/app servers translating HTTP requests into mainframe transactions.
- **Downstream systems:** Integration from the mainframe into billing, loyalty, and partner-airline interfaces via APIs or messaging.

## Risks and mitigations

- **Specialized skills / vendor lock-in**  
  → Mitigate with strong documentation, cross-training, and modern integration layers (APIs, message buses).

- **Concentration of critical systems**  
  → Use replicated data centers, clear RPO/RTO targets, and tested backup/restore procedures.

- **Up-front capital cost**  
  → Justified by transaction volume, service life, and the cost of downtime.

## Visuals

**Architecture decision – mainframe vs terminal-services**

![Architecture decision — mainframe vs terminal services](../diagrams/cs09_architecture-decision_mainframe-vs-terminal-services.png)

**Logical mainframe reservation system architecture**

![Logical mainframe reservation system architecture](../diagrams/cs09_logical-architecture_mainframe-reservation-system.png)
