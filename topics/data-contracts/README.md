# Data Contracts: Building Trustworthy Data Pipelines

## 1. What is a data contract?

A **data contract** is an explicit, versioned agreement between data producers and data consumers. It describes the expectations that a dataset or data product must meet so that downstream users and systems can rely on it.

Depending on the organization and implementation, a contract can cover:

- **Schema:** field names, data types, structure, and constraints.
- **Semantics:** business meaning, definitions, units, and valid values.
- **Quality rules:** nullability, uniqueness, accepted ranges, and other expectations.
- **Ownership:** responsible producer, support contacts, and escalation paths.
- **Service expectations:** freshness, availability, delivery cadence, and change notifications.
- **Compatibility:** how changes are versioned and communicated.

A data contract is more than a schema file: it can combine technical, semantic, operational, and organizational expectations.

## 2. Why do data pipelines break?

Downstream consumers can be affected when producers change data without communicating the impact. Common examples include:

- Renaming or removing a field used by a downstream job.
- Changing a field's type or meaning.
- Introducing unexpected nulls or values outside an agreed range.
- Delivering data later or less frequently than consumers expect.
- Changing a dataset without documenting or versioning the change.

Schema validation helps detect structural issues, but it does not by itself define every expectation between producer and consumer.

## 3. Core components

| Component | What it defines | Example |
|---|---|---|
| Schema | Fields, types, and structure | customer_id: string |
| Semantics | Business meaning and units | amount is expressed in MAD |
| Quality | Data constraints and checks | customer_id must not be null |
| Ownership | Producer and responsible team | Customer domain team |
| Service expectations | Freshness and availability targets | Daily delivery by an agreed time |
| Compatibility | Rules for changing the contract | Additive changes are permitted under stated rules |
| Documentation | Definitions and consumer guidance | Field descriptions and usage notes |

The exact contents depend on the data product, consumers, and organizational needs.

## 4. How data contracts work

A typical lifecycle can look like this:

1. **Define:** the producer and relevant consumers agree on the data expectations.
2. **Review:** the contract is reviewed for business meaning, quality, compatibility, and operational feasibility.
3. **Validate:** automated checks verify that the schema and applicable rules are respected.
4. **Publish:** the producer publishes data together with the contract and its version.
5. **Monitor:** pipeline checks and operational monitoring detect violations or service-level issues.
6. **Evolve:** proposed changes are communicated, reviewed, versioned, and rolled out with an appropriate migration plan.

~~~mermaid
flowchart LR
    A[Data Producer] --> B[Define Contract]
    B --> C[Review and Validate]
    C --> D[Publish Data Product]
    D --> E[Data Consumers]
    C --> F[Contract Checks]
    D --> G[Pipeline Monitoring]
    G --> H[Change and Feedback]
    H --> B
~~~

## 5. Example: an orders data product

Imagine an e-commerce domain publishing an orders dataset for analytics and reporting.

An illustrative contract might specify:

- order_id: string, required, unique for each order.
- customer_id: string, required.
- order_total: decimal, required, non-negative, expressed in MAD.
- order_status: one of the documented business statuses.
- **Freshness expectation:** new order data is available within an agreed delivery window.
- **Ownership:** the Orders domain team is responsible for the product and communicating changes.

These are example expectations, not universal rules. Real values and service targets should be agreed with the consumers.

## 6. Data contracts vs. schema validation

| Schema validation | Data contracts |
|---|---|
| Checks whether data conforms to a defined structure or set of rules | Defines an agreement between producers and consumers |
| Often focuses on fields, types, and constraints | Can include schema, semantics, quality, ownership, service expectations, and change policy |
| Can be used as one validation step | Can govern the lifecycle and evolution of a data product |
| Does not inherently establish ownership or communication processes | Makes responsibilities and change expectations explicit when included in the contract |

Schema validation is often one mechanism used to enforce a data contract; the two are complementary, not competing alternatives.

## 7. Benefits and challenges

### Potential benefits

- Makes expectations explicit between teams.
- Helps detect incompatible changes earlier.
- Improves documentation and accountability.
- Supports more predictable data product consumption.
- Provides a basis for automated validation and monitoring.

### Challenges

- Requires collaboration between producers and consumers.
- Contracts need ownership and ongoing maintenance.
- Excessively strict rules can slow legitimate evolution.
- Tooling and enforcement must fit the existing data platform.
- Service expectations must be realistic and measurable.

## 8. Practical adoption checklist

- [ ] Identify the producer and its consumers.
- [ ] Document schema and business definitions.
- [ ] Agree on quality rules and constraints.
- [ ] Assign ownership and support responsibilities.
- [ ] Define freshness and availability expectations where relevant.
- [ ] Establish versioning and compatibility rules.
- [ ] Automate contract checks in the delivery pipeline.
- [ ] Monitor violations and communicate changes.

## 9. Key takeaway

**Reliable data pipelines start with clear, shared expectations.**

Data contracts help data producers and consumers agree on what a data product means, how it should behave, and how it can evolve. They are an important practice for dependable data products, especially in environments with multiple teams and distributed ownership.

## 10. Relationship to other concepts

- **Data Mesh:** data contracts can help domains communicate and publish dependable data products.
- **Data Governance:** contracts can operationalize selected ownership, quality, and policy expectations.
- **Data Observability:** monitoring can help detect when a published data product no longer meets its expectations.
- **Schema Evolution:** compatibility and versioning practices help manage changes over time.

## References

- [Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard)
- [Data Contract Specification](https://datacontract.com/)
- [Apache Avro — Schema Resolution](https://avro.apache.org/docs/current/specification/)

---

*This guide is an educational overview. Contract fields, validation rules, and service expectations should be adapted to each organization's data products and operating context.*
