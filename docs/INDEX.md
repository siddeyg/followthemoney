# Follow the Money - Documentation Index

**Version:** 3.8.4
**Last Updated:** November 16, 2025

Welcome to the comprehensive documentation for Follow the Money (FTM), a pragmatic data model and toolkit for investigative journalism and anti-corruption research.

## Quick Start

**New to FTM?** Start here:
1. [Project Overview](#project-overview) - Understand what FTM is and why it exists
2. [Installation Guide](#installation) - Get FTM running on your system
3. [Quick Start Tutorial](#quick-start-tutorial) - Your first FTM commands
4. [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Complete CLI reference with examples

## Documentation Structure

### Core Documentation

#### 1. Project Analysis
**📄 [claude.md](../claude.md)** - Comprehensive Technical Analysis
- Executive summary
- Architecture deep dive
- Data model structure (69 entity schemas)
- Property type system (20+ types)
- Python API documentation
- Integration patterns
- Performance considerations
- Best practices

**Audience:** Developers, data engineers, technical users
**Length:** ~30,000 words
**Use when:** You need to understand the internals of FTM

---

#### 2. Command Reference
**📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)** - Complete CLI Guide
- All 15+ CLI commands
- Detailed syntax and options
- Real-world examples
- Pipeline patterns
- Troubleshooting guide
- Quick reference table

**Audience:** Analysts, journalists, data processors
**Length:** ~10,000 words
**Use when:** You need to process data with FTM tools

---

#### 3. German Article
**📄 [ARTIKEL_DE.md](ARTIKEL_DE.md)** - Follow the Money: Technische Analyse (German)
- Project overview in German
- Architecture description
- Use cases for investigative journalism
- Technical capabilities
- Practical applications

**Audience:** German-speaking researchers and journalists
**Length:** 2,000+ words
**Use when:** You need German-language documentation

---

### Official Documentation

#### External Resources

**🌐 [Official Website](https://followthemoney.tech)**
- High-level introduction
- Conceptual overview
- Use cases

**🌐 [CLI Tutorial](https://followthemoney.tech/docs/cli/)**
- Step-by-step guide
- Basic commands
- Common workflows

**🌐 [Schema Explorer](https://followthemoney.tech/explorer/)**
- Interactive schema browser
- Entity type definitions
- Property specifications

**🌐 [GitHub Repository](https://github.com/alephdata/followthemoney)**
- Source code
- Issue tracker
- Contribution guidelines

---

## Project Overview

### What is Follow the Money?

Follow the Money (FTM) is a **data modeling framework** specifically designed for investigative journalism. It provides:

1. **Structured entity model** - 69 entity types covering people, companies, assets, relationships
2. **Type system** - 20+ validated property types (names, dates, emails, IBANs, etc.)
3. **CLI tools** - 15+ commands for data transformation and export
4. **Python library** - Full-featured API for entity manipulation
5. **Multi-language support** - JavaScript and Java implementations
6. **Export capabilities** - CSV, Excel, RDF, Neo4J, GEXF formats

### Why Use FTM?

**FTM is ideal for:**
- Tracking corporate ownership structures
- Following financial flows and payments
- Documenting relationships between people and organizations
- Cross-referencing data from multiple sources
- Network analysis and visualization
- Sanctions screening
- Data integration from leaks and investigations

**FTM is NOT designed for:**
- Simple relational databases (use SQL)
- Pure document management (use DMS)
- Academic ontology research (use OWL/Protégé)
- General-purpose graphs (use Neo4J directly)

---

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Install from PyPI

```bash
# Standard installation
pip install followthemoney

# With development dependencies
pip install followthemoney[dev]
```

### Install from Source

```bash
git clone https://github.com/alephdata/followthemoney.git
cd followthemoney
pip install -e .
```

### Verify Installation

```bash
ftm --version
# followthemoney 3.8.4

ftm --help
# Shows available commands
```

---

## Quick Start Tutorial

### Step 1: Explore the Model

```bash
# Export the schema model
ftm dump-model -o model.json

# Count entity types
cat model.json | jq '.schemata | length'
# 69

# View Person schema
cat model.json | jq '.schemata.Person'
```

### Step 2: Create Your First Entity

Create a file `entities.json`:

```json
{"id": "person-1", "schema": "Person", "properties": {"name": ["John Doe"], "nationality": ["us"], "birthDate": ["1980-05-15"]}}
{"id": "company-1", "schema": "Company", "properties": {"name": ["Acme Corp"], "jurisdiction": ["us"]}}
{"id": "ownership-1", "schema": "Ownership", "properties": {"owner": ["person-1"], "asset": ["company-1"], "percentage": ["51"]}}
```

### Step 3: Validate the Data

```bash
ftm validate -i entities.json -o clean.json
```

### Step 4: Export to Different Formats

```bash
# Export to CSV
ftm export-csv -i clean.json -o csv_output/

# Export to Excel
ftm export-excel -i clean.json -o investigation.xlsx

# Export to graph visualization
ftm export-gexf -i clean.json -o network.gexf --edge-types name
```

### Step 5: Map CSV Data

Create a mapping file `mapping.yml`:

```yaml
my_dataset:
  queries:
    - csv_url: "data.csv"
      entities:
        person:
          schema: Person
          keys:
            - id
          properties:
            name:
              column: full_name
            nationality:
              column: country
```

Execute the mapping:

```bash
ftm map mapping.yml -o entities.json
```

---

## Documentation by Topic

### For Developers

1. **Architecture Understanding**
   - 📄 [claude.md](../claude.md) - Sections: "Project Architecture", "Data Model Deep Dive"
   - Start here to understand the codebase structure

2. **Python API**
   - 📄 [claude.md](../claude.md) - Section: "Python API - Comprehensive Examples"
   - Learn how to use FTM in your Python code

3. **Schema Design**
   - 📄 [claude.md](../claude.md) - Section: "Data Model Deep Dive"
   - 🌐 [Schema Explorer](https://followthemoney.tech/explorer/)

4. **Type System**
   - 📄 [claude.md](../claude.md) - Section: "Property Type System"
   - Understand validation and normalization

---

### For Data Analysts

1. **CLI Quick Reference**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Section: "Command Quick Reference"
   - One-page cheat sheet

2. **Data Processing Pipelines**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Section: "Pipeline Patterns"
   - Copy-paste solutions for common tasks

3. **Real-World Examples**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Section: "Real-World Examples"
   - Corporate ownership, sanctions screening, leak analysis

4. **Troubleshooting**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Section: "Troubleshooting"
   - Common issues and solutions

---

### For Journalists

1. **Use Cases**
   - 📄 [claude.md](../claude.md) - Section: "Core Purpose and Use Cases"
   - How FTM helps investigations

2. **Getting Started**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Start from the beginning
   - 🌐 [CLI Tutorial](https://followthemoney.tech/docs/cli/)

3. **Leak Analysis Example**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "Example 3: Leak Analysis"

4. **Data Export**
   - 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - Section: "Export Commands"
   - Get data into Excel, CSV for analysis

---

### For German Speakers

1. **Projektübersicht**
   - 📄 [ARTIKEL_DE.md](ARTIKEL_DE.md) - Comprehensive German article

---

## Documentation by Task

### I want to...

#### ...understand what FTM is
→ 📄 [claude.md](../claude.md) - "Executive Summary"
→ 🌐 [Official Website](https://followthemoney.tech)

#### ...install FTM
→ This page - [Installation](#installation)
→ 📄 [README.md](../README.md)

#### ...convert CSV to FTM entities
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "map" and "map-csv" commands
→ 📄 [claude.md](../claude.md) - "Mapping System"

#### ...export FTM to Excel/CSV
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "export-csv" and "export-excel" commands

#### ...create a network visualization
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "export-gexf" and "export-neo4j-bulk" commands

#### ...understand the entity schemas
→ 🌐 [Schema Explorer](https://followthemoney.tech/explorer/)
→ 📄 [claude.md](../claude.md) - "Schema Hierarchy"

#### ...use FTM in Python code
→ 📄 [claude.md](../claude.md) - "Python API - Comprehensive Examples"

#### ...validate my data
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "validate" command

#### ...merge duplicate entities
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "aggregate" command
→ 📄 [claude.md](../claude.md) - "Entity Comparison & Matching"

#### ...remove sensitive data
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "sieve" command and "Pattern 4: Privacy Sanitization"

#### ...troubleshoot errors
→ 📄 [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) - "Troubleshooting" section

---

## Key Concepts

### Entities
Entities are the core unit of data in FTM. Each entity has:
- **ID** - Unique identifier
- **Schema** - Entity type (Person, Company, Ownership, etc.)
- **Properties** - Key-value pairs with typed values

Example:
```json
{
  "id": "person-1",
  "schema": "Person",
  "properties": {
    "name": ["John Doe"],
    "birthDate": ["1980-05-15"],
    "nationality": ["us", "gb"]
  }
}
```

### Schemas
Templates defining what properties an entity can have. FTM includes 69 schemas organized in an inheritance hierarchy.

**Key schemas:**
- **Person** - Natural persons
- **Company** - For-profit corporations
- **Organization** - Non-profits, foundations
- **Ownership** - Owner owns Asset relationship
- **Payment** - Financial transactions
- **Document** - Files and documents

### Property Types
Every property has a type that validates and normalizes values:
- `name` - Person/company names with fuzzy matching
- `country` - ISO country codes
- `date` - Dates (including partial: "2020", "2020-01")
- `email` - Validated email addresses
- `phone` - E.164 phone numbers
- `iban` - Bank account numbers

### Mapping
The process of transforming tabular data (CSV, SQL) into FTM entities using YAML configuration files.

### Aggregation
Merging multiple entity fragments with the same ID into a complete entity.

### Namespaces
HMAC-signed entity IDs that prevent collisions across datasets.

---

## Common Workflows

### Workflow 1: CSV to Network Visualization

```bash
# 1. Map CSV to entities
ftm map mapping.yml -o entities.json

# 2. Validate and clean
cat entities.json | ftm validate | ftm aggregate -o clean.json

# 3. Export to Gephi
ftm export-gexf -i clean.json -o network.gexf --edge-types email --edge-types phone

# 4. Open in Gephi
gephi network.gexf
```

### Workflow 2: Multi-Source Integration

```bash
# 1. Map each source
ftm map source1.yml -o s1.json
ftm map source2.yml -o s2.json

# 2. Sign with different namespaces
ftm sign -i s1.json -s "source1" -o s1_signed.json
ftm sign -i s2.json -s "source2" -o s2_signed.json

# 3. Combine and aggregate
cat s1_signed.json s2_signed.json | ftm aggregate -o integrated.json

# 4. Export
ftm export-neo4j-bulk -i integrated.json -o neo4j_import/
```

### Workflow 3: Data Quality Check

```bash
# Count entities by type
cat entities.json | jq -r '.schema' | sort | uniq -c

# Validate and capture errors
ftm validate -i entities.json 2> errors.log > clean.json

# Check error patterns
cat errors.log | grep "Invalid" | sort | uniq -c

# Property coverage
cat entities.json | jq -r 'select(.schema=="Person") | .properties | keys[]' | sort | uniq -c
```

---

## File Format Reference

### JSON Lines (.json)

FTM uses **JSON Lines** format - one complete JSON object per line:

```json
{"id": "person-1", "schema": "Person", "properties": {"name": ["John"]}}
{"id": "person-2", "schema": "Person", "properties": {"name": ["Jane"]}}
```

**Benefits:**
- Streamable (process line-by-line)
- Appendable (add entities to end)
- Parsable even if corrupted (only lose affected lines)

### Mapping Files (.yml)

YAML files defining how to transform tabular data to entities:

```yaml
dataset_name:
  queries:
    - csv_url: "file.csv"
      entities:
        entity_name:
          schema: SchemaType
          keys: [key1, key2]
          properties:
            propertyName:
              column: csv_column
```

---

## Version Information

**Current Version:** 3.8.4

**Python Support:** 3.8+

**Latest Changes:**
- Improved type handling
- Performance optimizations
- Bug fixes

**Upgrade Guide:**
```bash
pip install --upgrade followthemoney
```

---

## Getting Help

### Documentation Issues
If you find errors or gaps in this documentation:
1. Open an issue: https://github.com/alephdata/followthemoney/issues
2. Check existing documentation: https://followthemoney.tech

### Technical Support
1. **GitHub Issues** - Bug reports and feature requests
2. **Documentation** - https://followthemoney.tech/docs/
3. **Examples** - https://github.com/alephdata/followthemoney/tree/main/examples

### Community
- **OCCRP** - https://www.occrp.org/
- **OpenSanctions** - https://www.opensanctions.org/
- **Aleph** - https://docs.aleph.occrp.org/

---

## Contributing

Contributions are welcome! See:
- 📄 [README.md](../README.md) - Development setup
- 🌐 [GitHub Repository](https://github.com/alephdata/followthemoney)

---

## License

Follow the Money is released under the **MIT License**.

Copyright (c) 2018-2025 OCCRP and contributors

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-16 | Initial comprehensive documentation index created |

---

## Related Projects

- **Aleph** - Investigation platform using FTM: https://docs.aleph.occrp.org/
- **OpenSanctions** - Sanctions and PEP data in FTM format: https://www.opensanctions.org/
- **FollowTheMoney.js** - JavaScript implementation: https://github.com/alephdata/followthemoney/tree/main/js
- **FollowTheMoney Java** - Java bindings: https://github.com/alephdata/followthemoney/tree/main/java

---

*This documentation index was generated on November 16, 2025.*
*For the most up-to-date information, visit https://followthemoney.tech*
