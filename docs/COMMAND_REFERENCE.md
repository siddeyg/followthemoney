# Follow the Money - Complete Command Reference

**Version:** 3.8.4
**Last Updated:** November 16, 2025

This document provides a comprehensive reference for all Follow the Money CLI commands with practical usage examples.

## Table of Contents

- [Installation](#installation)
- [General Usage](#general-usage)
- [Core Commands](#core-commands)
- [Mapping Commands](#mapping-commands)
- [Export Commands](#export-commands)
- [Real-World Examples](#real-world-examples)
- [Pipeline Patterns](#pipeline-patterns)
- [Troubleshooting](#troubleshooting)

## Installation

```bash
# Install from PyPI
pip install followthemoney

# Install with development dependencies
pip install followthemoney[dev]

# Install from source
git clone https://github.com/alephdata/followthemoney.git
cd followthemoney
pip install -e .
```

After installation, the following commands are available:
- `ftm` - Main command-line tool
- `followthemoney` - Alias for `ftm`
- `ftmutil` - Utility functions (deprecated, use `ftm`)

## General Usage

### Basic Syntax

```bash
ftm <command> [options] [arguments]
```

### Common Options

All commands support these standard options:

```bash
-i, --infile PATH       Input file (default: stdin)
-o, --outfile PATH      Output file (default: stdout)
-h, --help              Show help message
```

### Data Format

FTM commands work with **JSON Lines** format (one JSON object per line):

```json
{"id": "person-1", "schema": "Person", "properties": {"name": ["John Doe"]}}
{"id": "company-1", "schema": "Company", "properties": {"name": ["Acme Corp"]}}
```

## Core Commands

### 1. dump-model

Export the complete FTM schema model as JSON.

**Syntax:**
```bash
ftm dump-model [options]
```

**Options:**
- `-o, --outfile PATH` - Output file (default: stdout)

**Example:**
```bash
# Export model to file
ftm dump-model -o ftm-model.json

# View model structure
ftm dump-model | jq '.schemata.Person'

# Count entity types
ftm dump-model | jq '.schemata | length'
```

**Output Structure:**
```json
{
  "schemata": {
    "Person": {
      "label": "Person",
      "plural": "People",
      "properties": {
        "name": {"type": "name", "label": "Name"},
        "birthDate": {"type": "date", "label": "Date of birth"}
      }
    }
  }
}
```

**Use Cases:**
- Generate documentation
- Create language bindings
- Schema introspection
- Tool development

---

### 2. validate

Validate entities and remove invalid data.

**Syntax:**
```bash
ftm validate [options]
```

**Options:**
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Validate entities
ftm validate -i raw_entities.json -o clean_entities.json

# Count validation errors
ftm validate -i entities.json 2>&1 | grep -c "Invalid"

# Pipeline validation
cat entities.json | ftm validate | ftm aggregate -o clean.json
```

**What it validates:**
- Property types (e.g., dates, emails, IBANs)
- Schema constraints
- Required properties
- Value formats
- Entity structure

**Invalid data is:**
- Logged to stderr
- Removed from output
- Not propagated downstream

---

### 3. aggregate

Merge entity fragments with the same ID.

**Syntax:**
```bash
ftm aggregate [options]
```

**Options:**
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Basic aggregation
ftm aggregate -i fragments.json -o merged.json

# Aggregate from multiple files
cat file1.json file2.json file3.json | ftm aggregate -o merged.json

# Count unique entities before/after
wc -l fragments.json
wc -l merged.json
```

**Input:**
```json
{"id": "person-1", "schema": "Person", "properties": {"name": ["John Doe"]}}
{"id": "person-1", "schema": "Person", "properties": {"birthDate": ["1980-05-15"]}}
{"id": "person-1", "schema": "Person", "properties": {"nationality": ["us"]}}
```

**Output:**
```json
{"id": "person-1", "schema": "Person", "properties": {"name": ["John Doe"], "birthDate": ["1980-05-15"], "nationality": ["us"]}}
```

**Performance:**
- Loads all entities into memory
- Use `sorted-aggregate` for large datasets

---

### 4. sorted-aggregate

Efficient aggregation for pre-sorted data.

**Syntax:**
```bash
ftm sorted-aggregate [options]
```

**Options:**
- `-i, --infile PATH` - Input file (must be sorted by ID)
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Sort then aggregate (for large files)
sort entities.json | ftm sorted-aggregate -o merged.json

# Multi-file sorted aggregation
sort -m file1.json file2.json file3.json | ftm sorted-aggregate -o merged.json
```

**Requirements:**
- Input MUST be sorted by entity ID
- Significantly faster for large datasets (GB+)
- Lower memory usage (streaming)

**Performance comparison:**
- `aggregate`: 100MB in ~10s, unlimited memory
- `sorted-aggregate`: 10GB in ~60s, constant memory

---

### 5. sieve

Filter out entities or properties.

**Syntax:**
```bash
ftm sieve [options]
```

**Options:**
- `--schema SCHEMA` - Remove entities of this schema type
- `--property PROP` - Remove specific property
- `--type TYPE` - Remove all properties of this type
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Remove all Person entities
ftm sieve -i entities.json -o filtered.json --schema Person

# Remove multiple schemas
ftm sieve -i entities.json --schema Person --schema Email --schema Call -o filtered.json

# Remove sensitive properties
ftm sieve -i entities.json -o public.json \
  --property passportNumber \
  --property taxNumber \
  --property birthDate

# Remove all properties of certain types
ftm sieve -i entities.json -o sanitized.json \
  --type email \
  --type phone \
  --type address

# Combine filters
ftm sieve -i entities.json -o filtered.json \
  --schema Email \
  --property description \
  --type phone
```

**Use Cases:**
- Data sanitization (remove PII)
- Reduce dataset size
- Focus analysis on specific entity types
- Remove low-quality properties

---

### 6. sign

Add HMAC signatures to entity IDs.

**Syntax:**
```bash
ftm sign [options]
```

**Options:**
- `-s, --signature TEXT` - Secret key for signing
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Sign entities with namespace
ftm sign -i entities.json -s "my-dataset-key" -o signed.json

# Different keys for different sources
ftm sign -i source1.json -s "source1-key" -o signed1.json
ftm sign -i source2.json -s "source2-key" -o signed2.json

# Combine signed datasets
cat signed1.json signed2.json | ftm aggregate -o combined.json
```

**Before:**
```json
{"id": "person-1", "schema": "Person", "properties": {"name": ["John Doe"]}}
```

**After:**
```json
{"id": "person-1.a3f5c92e1d8b", "schema": "Person", "properties": {"name": ["John Doe"]}}
```

**Use Cases:**
- Prevent ID collisions across datasets
- Dataset isolation
- Verify data provenance
- Client-side ID generation

---

### 7. pretty

Pretty-print JSON for human readability.

**Syntax:**
```bash
ftm pretty [options]
```

**Options:**
- `-i, --infile PATH` - Input file

**Example:**
```bash
# Pretty-print to terminal
ftm pretty -i entities.json

# Pretty-print specific entity
cat entities.json | grep "person-1" | ftm pretty

# Count properties per entity
ftm pretty -i entities.json | grep '"properties"' | wc -l
```

**Note:** Output is NOT valid JSON Lines. Use for debugging only, not in pipelines.

---

## Mapping Commands

### 8. map

Execute a mapping file to transform CSV/SQL to entities.

**Syntax:**
```bash
ftm map MAPPING_FILE [options]
```

**Arguments:**
- `MAPPING_FILE` - YAML mapping configuration

**Options:**
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Execute mapping
ftm map mapping.yml -o entities.json

# Multiple mappings
ftm map mapping1.yml -o - | \
ftm map mapping2.yml -o - | \
ftm aggregate -o combined.json
```

**Mapping File Structure:**
```yaml
dataset_name:
  queries:
    # CSV source
    - csv_url: "companies.csv"
      entities:
        company:
          schema: Company
          keys:
            - company_id
          properties:
            name:
              column: company_name
            jurisdiction:
              column: country_code
            registrationNumber:
              column: reg_number

    # SQL source
    - query: "SELECT * FROM directors WHERE active = true"
      database: "postgresql://user:pass@localhost/db"
      entities:
        person:
          schema: Person
          keys:
            - director_id
          properties:
            name:
              column: full_name
            nationality:
              column: country
```

---

### 9. map-csv

Stream CSV directly to entities without full mapping file.

**Syntax:**
```bash
ftm map-csv MAPPING_FILE [options]
```

**Options:**
- `-i, --infile PATH` - CSV input file
- `-o, --outfile PATH` - Output file

**Example:**
```bash
# Map CSV to entities
ftm map-csv mapping.yml -i data.csv -o entities.json

# Large CSV streaming
cat huge.csv | ftm map-csv mapping.yml | ftm aggregate -o merged.json
```

**Simplified Mapping:**
```yaml
entities:
  person:
    schema: Person
    keys:
      - id
    properties:
      name:
        column: name
      birthDate:
        column: dob
```

---

## Export Commands

### 10. export-csv

Export entities to CSV files (one per schema).

**Syntax:**
```bash
ftm export-csv [options] OUTPUT_DIR
```

**Arguments:**
- `OUTPUT_DIR` - Directory for CSV files

**Options:**
- `-i, --infile PATH` - Input file

**Example:**
```bash
# Export to directory
ftm export-csv -i entities.json -o csv_export/

# Check output
ls -lh csv_export/
# Person.csv
# Company.csv
# Ownership.csv

# Export specific schemas only
cat entities.json | ftm sieve --schema Person --schema Company | \
  ftm export-csv -o filtered_csv/
```

**Output Format:**
- One CSV file per entity schema
- Filename: `{SchemaName}.csv`
- Multiple values joined with semicolon (`;`)
- UTF-8 encoding

**Example CSV (Person.csv):**
```csv
id,name,birthDate,nationality
person-1,John Doe,1980-05-15,us;gb
person-2,Jane Smith,1975-03-20,ca
```

---

### 11. export-excel

Export entities to Excel workbook.

**Syntax:**
```bash
ftm export-excel [options]
```

**Options:**
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Excel file path

**Example:**
```bash
# Export to Excel
ftm export-excel -i entities.json -o investigation.xlsx

# Open in Excel
libreoffice investigation.xlsx
```

**Output Format:**
- One sheet per entity schema
- Sheet name: schema name
- First row: column headers
- Multiple values in separate rows (denormalized)

---

### 12. export-rdf

Export to RDF N-Triples format.

**Syntax:**
```bash
ftm export-rdf [options]
```

**Options:**
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Output file (.nt)
- `--unqualified` - Use simple predicates (not full URIs)

**Example:**
```bash
# Standard RDF export
ftm export-rdf -i entities.json -o entities.nt

# Simplified predicates
ftm export-rdf --unqualified -i entities.json -o simple.nt

# Load into triple store
rapper -i ntriples entities.nt -o turtle > entities.ttl
```

**Output Format (standard):**
```turtle
<https://w3id.org/ftm#person-1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <https://w3id.org/ftm#Person> .
<https://w3id.org/ftm#person-1> <https://w3id.org/ftm#name> "John Doe" .
```

**Output Format (unqualified):**
```turtle
<person-1> <rdf:type> <Person> .
<person-1> <name> "John Doe" .
```

---

### 13. export-gexf

Export to GEXF format for Gephi network visualization.

**Syntax:**
```bash
ftm export-gexf [options]
```

**Options:**
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - GEXF file
- `--edge-types TYPE` - Property types to create edges (repeatable)

**Example:**
```bash
# Create graph with shared names and emails
ftm export-gexf -i entities.json -o network.gexf \
  --edge-types name \
  --edge-types email

# Multiple edge types
ftm export-gexf -i entities.json -o network.gexf \
  --edge-types name \
  --edge-types email \
  --edge-types phone \
  --edge-types address

# Open in Gephi
gephi network.gexf
```

**Graph Structure:**
- **Nodes:** Entities
- **Edges:** Shared property values (e.g., same email)
- **Node attributes:** Entity properties
- **Edge attributes:** Shared value

**Use Cases:**
- Find entities sharing contact information
- Visualize hidden connections
- Cluster analysis
- Community detection

---

### 14. export-cypher

Generate Neo4J Cypher import script.

**Syntax:**
```bash
ftm export-cypher [options]
```

**Options:**
- `-i, --infile PATH` - Input file
- `-o, --outfile PATH` - Cypher script file

**Example:**
```bash
# Generate import script
ftm export-cypher -i entities.json -o import.cypher

# Import to Neo4J
cat import.cypher | cypher-shell -u neo4j -p password

# Or via Neo4J browser
# Copy-paste import.cypher content
```

**Output Format:**
```cypher
CREATE (n:Person {id: 'person-1', name: 'John Doe'});
CREATE (n:Company {id: 'company-1', name: 'Acme Corp'});
MATCH (a:Person {id: 'person-1'}), (b:Company {id: 'company-1'})
CREATE (a)-[:OWNERSHIP {percentage: '51'}]->(b);
```

**Limitations:**
- Loads all data in single transaction
- Slow for large datasets (use export-neo4j-bulk instead)

---

### 15. export-neo4j-bulk

Generate CSV files for Neo4J bulk import.

**Syntax:**
```bash
ftm export-neo4j-bulk [options] OUTPUT_DIR
```

**Arguments:**
- `OUTPUT_DIR` - Directory for Neo4J import files

**Options:**
- `-i, --infile PATH` - Input file

**Example:**
```bash
# Generate bulk import files
ftm export-neo4j-bulk -i entities.json -o neo4j_import/

# Check structure
tree neo4j_import/
# neo4j_import/
# ├── nodes/
# │   ├── Person.csv
# │   ├── Company.csv
# │   └── ...
# ├── relationships/
# │   ├── OWNERSHIP.csv
# │   ├── DIRECTORSHIP.csv
# │   └── ...
# └── import.sh

# Execute import
cd neo4j_import
./import.sh
```

**Import Script (import.sh):**
```bash
#!/bin/bash
neo4j-admin import \
  --nodes=Person=nodes/Person.csv \
  --nodes=Company=nodes/Company.csv \
  --relationships=OWNERSHIP=relationships/OWNERSHIP.csv \
  --database=neo4j
```

**Performance:**
- Fastest method for large datasets
- Can import millions of entities in minutes
- Requires Neo4J to be stopped during import

---

## Real-World Examples

### Example 1: Investigate Corporate Ownership

**Scenario:** You have a CSV of company ownership records and want to visualize the network.

```bash
# 1. Create mapping file (ownership_mapping.yml)
cat > ownership_mapping.yml << 'EOF'
ownership_data:
  queries:
    - csv_url: "ownership.csv"
      entities:
        owner:
          schema: Person
          keys:
            - owner_id
          properties:
            name:
              column: owner_name
            nationality:
              column: owner_country

        company:
          schema: Company
          keys:
            - company_id
          properties:
            name:
              column: company_name
            jurisdiction:
              column: company_country
            registrationNumber:
              column: reg_number

        ownership:
          schema: Ownership
          keys:
            - owner_id
            - company_id
          properties:
            owner:
              entity: owner
            asset:
              entity: company
            percentage:
              column: ownership_pct
            startDate:
              column: acquisition_date
EOF

# 2. Execute mapping
ftm map ownership_mapping.yml -o entities.json

# 3. Validate and aggregate
cat entities.json | ftm validate | ftm aggregate -o clean.json

# 4. Export to Neo4J
ftm export-neo4j-bulk -i clean.json -o neo4j_import/

# 5. Import to Neo4J
cd neo4j_import && ./import.sh

# 6. Query in Neo4J
# MATCH path = (p:Person)-[:OWNERSHIP*]->(c:Company)
# WHERE p.nationality = 'us' AND c.jurisdiction = 'ky'
# RETURN path
```

---

### Example 2: Sanctions Screening

**Scenario:** Check if your customer database overlaps with sanctions lists.

```bash
# 1. Convert sanctions list to FTM
ftm map sanctions_mapping.yml -o sanctions.json

# 2. Convert customer database to FTM
ftm map customers_mapping.yml -o customers.json

# 3. Sign with different namespaces
ftm sign -i sanctions.json -s "sanctions-list" -o sanctions_signed.json
ftm sign -i customers.json -s "customer-db" -o customers_signed.json

# 4. Combine and find matches
cat sanctions_signed.json customers_signed.json > combined.json

# 5. Export to graph for matching
ftm export-gexf -i combined.json -o screening.gexf \
  --edge-types name \
  --edge-types birthDate \
  --edge-types passport

# 6. Analyze in Gephi to find connected components
# Entities in same component are potential matches
```

---

### Example 3: Leak Analysis

**Scenario:** Analyze leaked documents (e.g., Pandora Papers style).

```bash
# 1. Extract entities from documents
# (using custom extraction script)
python extract_entities.py leak_documents/ -o raw_entities.json

# 2. Clean and deduplicate
cat raw_entities.json | \
  ftm validate | \
  ftm sorted-aggregate -o clean_entities.json

# 3. Remove sensitive test data
ftm sieve -i clean_entities.json -o filtered.json \
  --schema Test \
  --property internalNotes

# 4. Cross-reference with existing database
# (assuming existing data in aleph_export.json)
cat clean_entities.json aleph_export.json | \
  ftm aggregate -o combined.json

# 5. Export for various uses
# Excel for journalists
ftm export-excel -i combined.json -o leak_analysis.xlsx

# CSV for data analysis
ftm export-csv -i combined.json -o csv_data/

# Neo4J for network analysis
ftm export-neo4j-bulk -i combined.json -o neo4j_import/
```

---

### Example 4: Multi-Source Integration

**Scenario:** Integrate company data from business registries, news articles, and court records.

```bash
# 1. Map each source
ftm map business_registry.yml -o registry_entities.json
ftm map news_extraction.yml -o news_entities.json
ftm map court_records.yml -o court_entities.json

# 2. Sign each with source identifier
ftm sign -i registry_entities.json -s "business-registry" -o registry_signed.json
ftm sign -i news_entities.json -s "news-source" -o news_signed.json
ftm sign -i court_entities.json -s "court-records" -o court_signed.json

# 3. Combine all sources
cat registry_signed.json news_signed.json court_signed.json > all_sources.json

# 4. Aggregate duplicates
ftm aggregate -i all_sources.json -o integrated.json

# 5. Analyze coverage by source
cat integrated.json | jq -r '.id' | cut -d. -f2 | sort | uniq -c
#  1523 business-registry
#   847 news-source
#   412 court-records

# 6. Export comprehensive dataset
ftm export-excel -i integrated.json -o integrated_analysis.xlsx
```

---

## Pipeline Patterns

### Pattern 1: ETL Pipeline

```bash
#!/bin/bash
# Complete ETL pipeline

# Extract
ftm map sources/source1.yml -o /tmp/source1.json &
ftm map sources/source2.yml -o /tmp/source2.json &
ftm map sources/source3.yml -o /tmp/source3.json &
wait

# Transform
cat /tmp/source*.json | \
  ftm validate | \
  ftm aggregate | \
  ftm sieve --schema Test > /tmp/clean.json

# Load
ftm export-neo4j-bulk -i /tmp/clean.json -o /var/lib/neo4j/import/
neo4j-admin import --database=investigations
```

---

### Pattern 2: Incremental Updates

```bash
#!/bin/bash
# Add new data to existing dataset

# Load existing
cp production_entities.json baseline.json

# Add new data
ftm map new_data.yml -o new_entities.json

# Merge
cat baseline.json new_entities.json | \
  ftm aggregate -o updated.json

# Verify counts
wc -l baseline.json new_entities.json updated.json

# Deploy
mv updated.json production_entities.json
```

---

### Pattern 3: Quality Assurance

```bash
#!/bin/bash
# QA checks before deployment

INPUT="entities.json"

echo "=== Quality Assurance Report ==="

# 1. Count entities
echo "Total entities: $(wc -l < $INPUT)"

# 2. Count by schema
echo -e "\nEntities by type:"
cat $INPUT | jq -r '.schema' | sort | uniq -c | sort -rn

# 3. Validation errors
echo -e "\nValidation errors:"
ERROR_COUNT=$(ftm validate -i $INPUT 2>&1 >/dev/null | wc -l)
echo "Errors: $ERROR_COUNT"

if [ $ERROR_COUNT -gt 0 ]; then
  echo "Sample errors:"
  ftm validate -i $INPUT 2>&1 >/dev/null | head -10
fi

# 4. Property coverage
echo -e "\nProperty coverage for Person:"
cat $INPUT | jq -r 'select(.schema=="Person") | .properties | keys[]' | \
  sort | uniq -c | sort -rn | head -10

# 5. Duplicate check
echo -e "\nDuplicate ID check:"
cat $INPUT | jq -r '.id' | sort | uniq -d | wc -l

# 6. Size check
echo -e "\nFile size:"
ls -lh $INPUT
```

---

### Pattern 4: Privacy Sanitization

```bash
#!/bin/bash
# Remove PII before public release

ftm sieve -i internal_data.json -o public_data.json \
  --property passportNumber \
  --property taxNumber \
  --property nationalIdNumber \
  --property birthDate \
  --property birthPlace \
  --property deathDate \
  --property email \
  --property phone \
  --property address \
  --property bankAccount \
  --type iban

# Verify removal
echo "PII properties remaining:"
cat public_data.json | jq -r '.properties | keys[]' | \
  grep -E "passport|tax|email|phone|address|birth|death|iban" | \
  wc -l
# Should be 0
```

---

## Troubleshooting

### Issue 1: Out of Memory

**Problem:** `ftm aggregate` crashes with large datasets.

**Solution:** Use `sorted-aggregate` with sorting:

```bash
# Instead of:
ftm aggregate -i huge.json -o merged.json

# Do:
sort huge.json | ftm sorted-aggregate -o merged.json
```

---

### Issue 2: Validation Errors

**Problem:** Many entities fail validation.

**Solution:** Examine error patterns:

```bash
# Capture validation errors
ftm validate -i entities.json 2> errors.log > clean.json

# Analyze error types
cat errors.log | grep "Invalid" | sort | uniq -c | sort -rn

# Fix common issues in source data
```

---

### Issue 3: Slow Processing

**Problem:** Commands running slowly.

**Solution:**

```bash
# Filter early in pipeline
cat entities.json | \
  ftm sieve --schema Mention --schema Email | \  # Remove bulk
  ftm aggregate | \
  ftm export-csv -o output/

# Use sorted-aggregate for large data
sort entities.json | ftm sorted-aggregate -o merged.json

# Process in parallel
split -l 100000 entities.json chunk_
ls chunk_* | parallel 'ftm validate -i {} -o {}.clean'
cat chunk_*.clean > all_clean.json
```

---

### Issue 4: Encoding Issues

**Problem:** Non-ASCII characters garbled.

**Solution:**

```bash
# Ensure UTF-8 encoding
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8

# Convert input if needed
iconv -f ISO-8859-1 -t UTF-8 input.csv > input_utf8.csv

# Verify encoding
file -bi input.csv
```

---

### Issue 5: Date Parsing Failures

**Problem:** Dates not recognized.

**Solution:**

```bash
# FTM supports partial dates
# Valid: "2020", "2020-01", "2020-01-15"
# Invalid: "15/01/2020", "Jan 2020"

# Normalize dates before mapping
# Use date parsing library in preprocessing
```

---

## Advanced Tips

### Tip 1: Streaming Large Files

```bash
# Process 100GB file without loading into memory
cat huge_file.json | \
  ftm validate | \
  ftm sorted-aggregate > output.json
```

### Tip 2: Parallel Processing

```bash
# Process multiple mappings in parallel
ls mappings/*.yml | \
  parallel -j4 'ftm map {} -o {.}.json'

# Combine results
cat *.json | ftm aggregate -o combined.json
```

### Tip 3: Incremental Export

```bash
# Export only new entities (since last export)
comm -13 <(sort previous_export.json) <(sort current.json) | \
  ftm export-csv -o new_entities/
```

### Tip 4: Custom Property Extraction

```bash
# Extract all email addresses
cat entities.json | \
  jq -r '.properties.email[]?' | \
  sort -u > all_emails.txt

# Extract all countries mentioned
cat entities.json | \
  jq -r '.properties | to_entries[] | select(.value[].type=="country") | .value[]' | \
  sort -u > all_countries.txt
```

### Tip 5: Schema Statistics

```bash
# Count entities per schema
cat entities.json | \
  jq -r '.schema' | \
  sort | uniq -c | sort -rn

# Count properties per schema
cat entities.json | \
  jq -r '"\(.schema),\(.properties|keys|length)"' | \
  awk -F, '{sum[$1]+=$2; count[$1]++} END {for(s in sum) print s, sum[s]/count[s]}' | \
  sort -k2 -rn
```

---

## Command Quick Reference

| Command | Purpose | Key Options |
|---------|---------|-------------|
| `dump-model` | Export schema model | `-o` |
| `validate` | Validate entities | `-i`, `-o` |
| `aggregate` | Merge entity fragments | `-i`, `-o` |
| `sorted-aggregate` | Efficient merge (sorted) | `-i`, `-o` |
| `sieve` | Filter entities/properties | `--schema`, `--property`, `--type` |
| `sign` | Add ID signatures | `-s`, `-i`, `-o` |
| `pretty` | Pretty-print JSON | `-i` |
| `map` | Execute mapping | `mapping.yml`, `-o` |
| `map-csv` | Stream CSV mapping | `mapping.yml`, `-i`, `-o` |
| `export-csv` | Export to CSV | `-i`, `-o` |
| `export-excel` | Export to Excel | `-i`, `-o` |
| `export-rdf` | Export to RDF | `-i`, `-o`, `--unqualified` |
| `export-gexf` | Export to GEXF | `-i`, `-o`, `--edge-types` |
| `export-cypher` | Generate Cypher script | `-i`, `-o` |
| `export-neo4j-bulk` | Neo4J bulk import | `-i`, `-o` |

---

## Getting Help

```bash
# General help
ftm --help

# Command-specific help
ftm aggregate --help
ftm export-gexf --help

# List all commands
ftm --help | grep "^  "

# Check version
ftm --version
```

---

## Resources

- **Official Documentation:** https://followthemoney.tech/docs/cli/
- **Schema Explorer:** https://followthemoney.tech/explorer/
- **GitHub Issues:** https://github.com/alephdata/followthemoney/issues
- **Examples:** https://github.com/alephdata/followthemoney/tree/main/examples

---

*Last Updated: November 16, 2025*
*Follow the Money Version: 3.8.4*
