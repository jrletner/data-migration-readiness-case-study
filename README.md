# Data Migration Readiness Framework

![Data Migration Readiness Framework: discovery, profiling, mapping, validation and CLI-mediated AI access](assets/banner.svg)

> **Understand the data. Define the mapping. Prepare for migration.** A structured approach to source discovery, data quality analysis, data dictionaries, field mapping, requirements gathering, and privacy-conscious AI-assisted data work.

![Data Engineering](https://img.shields.io/badge/Data_Engineering-15803D) ![SQL](https://img.shields.io/badge/SQL-2563EB) ![Data Mapping](https://img.shields.io/badge/Data_Mapping-0D9488) ![CLI Engineering](https://img.shields.io/badge/CLI_Engineering-475569) ![Agentic Engineering](https://img.shields.io/badge/Agentic_Engineering-6D28D9)

> [!NOTE]
> This is a written case study of migration readiness work and complementary engineering experience, not a deployable migration platform. The examples, field names, diagrams, and illustrations are generalized and synthetic. No original source data, schemas, credentials, private implementation code, or organization-specific rules are distributed. The migration itself is not presented as completed, and no measured performance or independently verified security guarantees are claimed.

## The problem

Migration is not simply a transfer of records from one platform to another. Source and destination systems may have different schemas, identifiers, field definitions, validation requirements, and expectations about historical data. Even when a field is available, its values may be incomplete, ambiguous, or incompatible with the target.

Building migration logic before understanding these differences creates unnecessary uncertainty. A second challenge arises when AI-assisted development and analysis are used in sensitive data environments: access to analytical capabilities should not mean unrestricted access to records containing personally identifiable information (PII).

My approach focuses on preparing an evidence-based understanding of the data and the migration requirements, while designing tooling boundaries that keep AI assistance separate from direct access to sensitive source records.

## The readiness framework

| Stage | Engineering objective |
| --- | --- |
| Source discovery | Inventory available entities, fields, relationships, and representative data shapes |
| Profiling | Investigate how data is structured and identify quality or completeness issues |
| Data dictionaries | Establish a shared, field-level vocabulary |
| Requirements discovery | Clarify what the destination requires and what the migration must preserve |
| Source-to-target mapping | Document relationships, transformations, and unresolved decisions |
| Gap analysis | Identify issues and clarify requirements before implementation |
| Readiness review | Determine which decisions and prerequisites remain before migration planning |

```mermaid
flowchart TD
    A[Source exports] --> B[Data inventory]
    B --> C[Data profiling]
    C --> D[Source data dictionary]
    E[Destination requirements] --> F[Requirements discovery]
    F --> G[Source-to-target mapping]
    D --> G
    G --> H[Gap analysis]
    H --> I{Open decisions?}
    I -->|Yes| J[Clarification with stakeholders]
    J --> F
    I -->|No| K[Readiness review]
    K --> L[Migration implementation planning]
```

This is a generalized readiness process. It is not an assertion that all mappings, decisions, or migration stages have been completed.

## 1. Privacy-conscious CLI-mediated data access

One important dimension of my agentic harness engineering is designing how an AI assistant interacts with data in a sensitive environment. I developed reusable prompts that scaffold agentic harnesses, including a custom command-line interface (CLI) for the LLM to communicate with data. The CLI's purpose is to keep PII from being passed directly into the LLM while still enabling useful data-related work.

Rather than treating a prompt instruction as the sole protection, the architectural idea is to place a distinct data-access interface between the agent and the source records. The agent can request analytical operations using the interface; the data operation is mediated by the CLI instead of supplying raw files directly to the model.

```mermaid
flowchart LR
    subgraph A[Agent environment]
        L[LLM agent]
    end
    subgraph B[Mediated access boundary]
        C[Custom CLI]
    end
    subgraph D[Data environment]
        E[Data processing]
        F[(Source data)]
        F --> E
    end
    L -->|Data operation request| C
    C -->|Mediated operation| E
    E -->|Operation output| C
    C -->|Intended non-sensitive response| L
```

*Conceptual architecture of the CLI-mediated interaction described in my work. It illustrates the intended boundary, not verified implementation details or an independently audited security guarantee.*

### Separation of responsibilities

| Layer | Responsibility |
| --- | --- |
| LLM agent | Reason about the task and request analytical operations through the harness |
| Custom CLI | Provide a defined interface between agent requests and data operations |
| Data environment | Retain and process source records outside the intended direct model interaction |
| Human reviewer | Review requirements, analytical findings, and decisions where appropriate |

The distinction matters: the model is useful for reasoning, but the surrounding tooling determines what data it can obtain. The CLI is a practical architectural component of that boundary, not proof by itself that all paths to sensitive data are blocked.

### Illustrative analytical interaction

For example, an analyst may need to understand whether a field is populated or whether a schema contains an expected identifier. In a privacy-conscious design, the appropriate result could be a field definition, a completeness summary, or an approved aggregate instead of individual records. These are examples of desirable responses, not a claim that the original CLI implements these exact commands or output formats.

```mermaid
sequenceDiagram
    participant A as LLM agent
    participant C as CLI interface
    participant D as Data environment
    A->>C: Request an analytical operation
    C->>D: Execute mediated operation
    D-->>C: Return operation result
    C-->>A: Intended privacy-conscious response
    Note over A,D: Conceptual interaction, not a verified command or protocol
```

### Security considerations and verification

The CLI and its purpose are part of my actual harness engineering work. The specific implementation language, allowed commands, output filtering mechanisms, filesystem isolation, logging behavior, and results of security tests are not documented here. They should not be inferred from the diagram.

For a reusable public demonstration, I would document and validate the following separately:

- Restricted command and data-access policies, including whether direct file access is independently prevented.
- Safe output schemas and review of responses, errors, logs, and other indirect disclosure paths.
- Handling of sensitive fields and derived results that may still permit identification.
- Synthetic tests covering allowed requests, attempted raw-record access, malformed requests, and unintended disclosure.
- Explicit limitations, threat model, and evidence of verification.

These are proposed verification and documentation items, not claims about already implemented mechanisms. The engineering achievement described here is the custom CLI-mediated interaction and the reusable prompt scaffolding around it. Its purpose is PII protection, not a claim of guaranteed anonymity, regulatory compliance, or completed security certification.

## 2. Source data discovery

I prepared structured discovery documentation to support a table-by-table and column-by-column examination of available data. The documentation includes representative sample shapes so technical and business stakeholders can discuss what a field means, whether it is needed, and how it might map to the destination.

| Illustrative source entity | Example fields | Discovery focus |
| --- | --- | --- |
| Accounts | account_id, status, created_date | Identifier and lifecycle rules |
| Products | product_id, category, description | Reference definitions |
| Entitlements | entitlement_id, account_id, start_date | Relationships and historical scope |
| Addresses | address_id, country_code, postal_code | Optionality and accepted formats |
| Activities | activity_id, event_date, account_id | Scope, relationships, and temporal meaning |

*This inventory is entirely synthetic and does not reproduce an actual source schema.*

## 3. Data profiling

Profiling investigates the values actually available, not just the names assigned to columns. Typical questions include whether identifiers are populated and unique, whether types are consistent, how dates are represented, and which values require clarification.

Examples of relevant profiling dimensions:

- Missing or null values.
- Duplicate identifiers and cardinality.
- Type and format consistency.
- Categories and unexpected values.
- Date ranges and relationship integrity.

These are examples of profiling checks that may be useful; the case study does not claim that every check was automated or that a specific quality metric was achieved.

### Illustrative SQL analysis

This example is written against a synthetic CSV to show how an analyst could summarize identifier quality without returning individual source records. It is separate from the CLI implementation and does not establish that the CLI allows SQL or emits this result.

```sql
SELECT
    COUNT(*) AS total_records,
    COUNT(account_id) AS populated_ids,
    COUNT(*) - COUNT(account_id) AS missing_ids,
    COUNT(DISTINCT account_id) AS unique_ids,
    COUNT(account_id) - COUNT(DISTINCT account_id) AS duplicate_occurrences
FROM read_csv_auto('synthetic_accounts.csv');
```

A summary alone may still carry disclosure risk depending on its granularity and context; the public example uses synthetic data only. No real records or measured data-quality outcomes are included.

## 4. Data dictionary development

Data dictionaries make field-level definitions, types, relationships, and uncertainties visible. They support discussions between analysts, engineers, and system stakeholders rather than expecting a field name alone to communicate business intent.

| Field | Example type | Required? | Definition | Synthetic value |
| --- | --- | --- | --- | --- |
| account_id | String | Yes | Account-level identifier | ACC-001 |
| account_status | String | Yes | Current status | Active |
| created_date | Date | Yes | Date the record was created | 2026-01-15 |
| country_code | String | No | Country identifier | US |
| product_id | String | Unknown | Associated product reference | PRD-012 |

*Illustrative dictionary entries. Required flags in this table are synthetic, not actual destination requirements.*

During discovery, data dictionary entries can record unknown definitions and type questions rather than treating assumptions as confirmed requirements.

## 5. Source-to-target mapping

Mapping specifies how available source information should be represented in the destination. I approach this as a structured activity that connects source metadata, destination requirements, necessary transformations, and unresolved questions.

![Illustrative source-to-target mapping with direct mappings, transformations and unresolved decisions](assets/source-target-mapping.svg)

| Source field | Illustrative target | Mapping type | Decision status |
| --- | --- | --- | --- |
| account_id | external_id | Direct | Defined |
| full_name | display_name | Direct | Defined |
| status | state | Value translation | Review |
| created_date | created_at | Format conversion | Review |
| legacy_flag | Undetermined | Not yet mapped | Open |

The example is synthetic. A real mapping specification must be based on confirmed target requirements and must not silently introduce transformation rules for unsupported values.

```mermaid
flowchart TD
    A[Source field and meaning] --> C[Mapping evaluation]
    B[Target field and requirements] --> C
    C --> D{Compatible?}
    D -->|Direct| E[Document direct mapping]
    D -->|Transformation needed| F[Define and confirm transformation]
    D -->|Unknown or unsupported| G[Record open question]
    E --> H[Mapping specification]
    F --> H
    G --> I[Requirements clarification]
    I --> C
```

## 6. Requirements discovery and gap analysis

My discovery work includes gathering destination requirements and preparing targeted questions that help technical teams resolve field-level ambiguities. Specific questions are more actionable than attempting to infer the destination model from the source alone.

| Discovery question | Why it matters |
| --- | --- |
| Is this field required in the target? | Determines completeness requirements |
| Which types, formats, and values are accepted? | Defines transformation constraints |
| Must original identifiers be retained? | Supports traceability and relationships |
| How should historical records be handled? | Establishes migration scope |
| What should happen when required values are absent? | Identifies exception decisions |
| How should unsupported source categories translate? | Clarifies target vocabulary |

Documenting open issues and decisions helps prevent migration logic from hardcoding unconfirmed assumptions. A generalized issue resolution process is shown below.

```mermaid
flowchart TD
    A[Identify gap or ambiguity] --> B[Document evidence and impact]
    B --> C[Prepare targeted clarification]
    C --> D[Stakeholder or technical review]
    D --> E{Decision reached?}
    E -->|No| C
    E -->|Yes| F[Update dictionary and mapping]
    F --> G[Review migration readiness]
```

## 7. Related Python and DuckDB analytics engineering

In a separate analytics initiative, I developed an approach using Python and DuckDB for rapid analysis of CSV exports and generation of HTML visualizations. This experience complements the migration discovery work by demonstrating programmatic exploration and rapid analytical proof-of-concept development.

```mermaid
flowchart LR
    A[CSV exports] --> B[DuckDB]
    B --> C[SQL analysis]
    C --> D[Python processing]
    D --> E[HTML visualizations]
    E --> F[Analytical review]
```

The analytics accelerator is related work, not a claim that the migration readiness activities or the privacy-focused CLI used that same implementation stack. Public examples are synthetic.

## Notable engineering decisions

| Decision | Rationale |
| --- | --- |
| Discovery before implementation | Reduce uncertainty before writing transformation logic |
| Table-by-table, field-by-field review | Establish systematic coverage of available data |
| Representative data shapes | Investigate meaning and format rather than relying on labels alone |
| Data dictionaries | Establish shared definitions and surface ambiguity |
| Explicit source-to-target mapping | Capture direct relationships, transformations, and open questions |
| Structured clarification | Ground stakeholder conversations in specific data decisions |
| CLI-mediated model interaction | Separate model assistance from intended direct exposure to sensitive records |
| Distinguish readiness from execution | Avoid confusing analysis and planning with a completed migration |

## Challenges and lessons learned

### Field names are not field definitions

Similar labels across systems can represent different concepts. **Lesson:** review definitions, representative shapes, and destination requirements together.

### Available data is not necessarily usable data

A field may be present but incomplete, inconsistently formatted, or insufficient for the target. **Lesson:** profile actual data and capture findings in the readiness process.

### Mapping requires clarification, not guesswork

Not every transformation can be inferred from a dataset. **Lesson:** record unknowns, prepare specific questions, and obtain decisions before implementing rules.

### Data tooling requires explicit boundaries

Useful AI assistance does not require providing the model with every source record. **Lesson:** engineer the data-access interface as part of the agentic harness, and verify the actual enforcement boundaries separately from instructional intent.

### Readiness is not migration completion

Documented requirements and mappings are prerequisites to implementation, testing, execution, and reconciliation. **Lesson:** communicate the actual status of each stage without implying a successful migration before it has occurred.

## Work status

| Capability | Status |
| --- | --- |
| Source inventory and structured discovery documentation | Performed |
| Data profiling | Performed / ongoing readiness work |
| Data dictionary development | Performed / ongoing readiness work |
| Source-to-target mapping activities | Ongoing readiness work |
| Destination requirements and clarification questions | Performed / ongoing readiness work |
| Gap identification and clarification | Performed / ongoing readiness work |
| Reusable prompts to scaffold agentic harnesses | Developed in complementary harness work |
| Custom CLI for LLM-to-data interaction intended to prevent direct PII exposure | Developed as described by the author; enforcement details not verified here |
| Python and DuckDB CSV analytics and HTML reporting | Related initiative |
| Automated schema comparison and reusable profiling toolkit | Proposed extension |
| Automated transformation generation | Proposed extension |
| Formal CLI security verification and synthetic disclosure tests | Proposed documentation and verification |
| Post-migration reconciliation framework | Proposed extension |
| Completed execution of this migration | Not claimed |

## Skills demonstrated

- **Data engineering:** source discovery, profiling, quality analysis, schema interpretation and mapping.
- **Data architecture:** record relationships, dictionary development, transformation planning and readiness assessment.
- **Software and agentic engineering:** prompt scaffolding, custom CLI design, tool-mediated model interaction and separation of responsibilities.
- **Privacy-conscious engineering:** designing data access boundaries and identifying the need for independently verified controls.
- **Complementary analytics development:** SQL, Python, DuckDB, CSV analysis and HTML visualization.
- **Technical consulting:** requirements discovery, stakeholder collaboration, gap analysis, structured documentation and implementation planning.

## Future enhancements

A public reusable migration-readiness toolkit could include automated schema discovery, data dictionaries, data-quality reports, assisted field mapping, validation rules, exception registers, and pre/post-migration reconciliation. A synthetic demonstration of the CLI would also provide a way to document actual command policies, output restrictions, independent data access controls, and verified limitations without distributing sensitive data. These are future development directions.

## Related work

- [Agentic Harness Engineering](https://github.com/jrletner/agentic-harness-engineering-case-study): reusable agent instructions, context boundaries, orchestration and verification.
- [Intelligent Data Classification Engine](https://github.com/jrletner/intelligent-data-classification-case-study): hybrid classification, data dictionaries, semantic retrieval and human validation.

## The takeaway

A successful migration begins long before the first record is transferred. It begins with understanding the source data, establishing destination requirements, documenting relationships, resolving gaps, and making informed transformation decisions. When AI is involved, the surrounding data-access architecture deserves the same engineering attention as the analysis itself.

## About the author

**Joe Letner** | Software Developer · AI Solutions Engineer · Technology Consultant · Educator

[GitHub](https://github.com/jrletner) · [LinkedIn](https://www.linkedin.com/in/joe-letner-4a37ba99/)
