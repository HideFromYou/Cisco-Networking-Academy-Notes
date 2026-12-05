# Module 18 – Network Design

<badge>In progress</badge>

## 18.0 Introduction

**Module focus:** Reliable networks and hierarchical network design.

The introduction uses an example of a furniture store that wants to expand its existing network. The current network supports in-store transactions and inventory. The business plans to add security cameras, VoIP phones, e-commerce, and shipping operations.

As the network grows, its design must support reliability, expansion, traffic requirements, and security.

## 18.0.1 Why Network Design Matters

A network that works for a small business may not be suitable when the number of users, devices, and services increases.

The example highlights four requirements that should be considered when designing a reliable network:

### 1. Fault Tolerance

**Fault tolerance** is the ability of a network to continue providing service when a component or connection fails.

A design with appropriate redundancy can reduce the impact of individual failures. Redundant links or devices can help avoid a single point of failure.

### 2. Scalability

**Scalability** is the ability of a network to grow without requiring a complete redesign.

A scalable design can accommodate additional users, devices, locations, and applications as business requirements change.

### 3. Quality of Service (QoS)

**Quality of Service (QoS)** refers to mechanisms that manage network traffic and prioritize selected types of traffic when needed.

For example, real-time voice traffic from VoIP phones is sensitive to delay and jitter. QoS can help prioritize this traffic over less time-sensitive traffic.

### 4. Security

Network design must account for protecting devices, services, and data. Security should be considered as part of the design rather than added only after the network is built.

## Flat Network vs. Hierarchical Network

The introduction describes the furniture store's existing network as a **flat network** and identifies a **hierarchical network** as a better approach for accommodating growth.

- **Flat network:** A network without a clearly structured hierarchy. As it grows, management, troubleshooting, and expansion can become more difficult.
- **Hierarchical network:** A network organized into layers, providing a structured approach to scaling and managing the infrastructure.

The module introduces a three-layer hierarchical network design model. The detailed roles of the layers will be documented after studying the relevant course section.

## Business Scenario – Requirements

The growing furniture store wants its network to support:

- Existing in-store transactions.
- Inventory management.
- Security cameras.
- VoIP phones.
- E-commerce.
- Shipping operations.

The network design must consider fault tolerance, scalability, QoS, and security to support these requirements.

## Pentesting Connection

Network architecture affects security assessment:

- Poor segmentation can make lateral movement easier if an attacker compromises a host.
- Weak access controls can expose internal services to unauthorized users.
- Lack of redundancy can create availability risks and single points of failure.
- A clear network hierarchy and security boundaries can make monitoring and incident investigation easier.

These are practical security implications; the detailed penetration-testing techniques are outside the scope of this introductory section.

## Key Takeaways

- Network design should account for fault tolerance, scalability, QoS, and security.
- A growing business needs a network that can support additional devices and services.
- Hierarchical network design provides structure and supports growth better than an unmanaged flat design.
- Module 18 introduces a three-layer hierarchical network design model.

## Progress

**Completed:** Section 18.0 Introduction.

**Next:** 18.1 Reliable Networks.

The detailed reliable-network concepts and the three-layer hierarchical model have not yet been studied in this module.
