# Uber Dataset - Databricks Data Pipeline

## Project Overview

End-to-End Data Engineering project on Databricks using Apache Spark and Python to process Uber operational data through a 3-layer architecture: Bronze (Raw) → Silver (Cleaned) → Gold (Analytics).

**Current Phase:** Silver Layer Transformations  
**Status:** In Progress

---

## Architecture

```
CSV Files → Bronze Layer (Raw) → Silver Layer (Cleaned) → Gold Layer (Analytics)
```

### Layer 1: Bronze (Raw Data)
- Source: CSV files ingested to Delta tables
- 6 entities: customers, payments, trips, drivers, vehicles, locations
- Checkpoint-based streaming for recovery
- Retention: 30-90 days

### Layer 2: Silver (Cleaned Data) - Active
- Data quality checks and deduplication
- Type standardization and validation
- Business rule enforcement
- Output: silver_[entity] tables
- Retention: 1 year

### Layer 3: Gold (Analytics) - Planned
- Star schema (facts + dimensions)
- Analytics marts and reports
- Retention: 3+ years

---

## Data Entities

| Entity | Records | Key Columns |
|--------|---------|------------|
| customers |  | customer_id, email, status, signup_date |
| payments |  | payment_id, amount, status, timestamp |
| trips |  | trip_id, customer_id, driver_id, fare |
| drivers |  | driver_id, license, rating, status |
| vehicles |  | vehicle_id, type, registration, status |
| locations |  | location_id, city, latitude, longitude |

---

## Storage Structure

```
Databricks Catalogue: pyspark-uber-dbt

/Volumes/pyspark-uber-dbt/
├── source/source_data/    ← CSV input files
├── bronze/checkpoint/     ← Streaming checkpoints
├── bronze/                ← Raw tables
└── silver/                ← Cleaned tables
```

---

## Bronze Layer

### Status: Complete

6 tables created from CSV streaming:
- bronze_customers (X rows)
- bronze_payments (X rows)
- bronze_trips (X rows)
- bronze_drivers (X rows)
- bronze_vehicles (X rows)
- bronze_locations (X rows)

**Process:**
1. Schema inferred from batch read
2. CSV files streamed using schema
3. Data written to Delta tables
4. Checkpoint saved for recovery
5. Exactly-once processing enabled

---

## Silver Layer Transformations

### Status: In Progress

The Silver layer applies quality checks and cleaning to Bronze data.

### Transformation Process

For each entity:

1. Read from Bronze table
2. Data quality validation
   - Check primary key NOT NULL
   - Remove duplicates by primary key
   - Validate data types
   - Verify business rule constraints
3. Data cleansing
   - Handle NULL values
   - Standardize formats
   - Apply transformations
4. Add quality metadata
   - Quality score
   - Transformation timestamp
5. Write to Silver table

### Silver Transformations by Entity

#### silver_customers
- Remove duplicate customer_id records
- Validate email format
- Standardize phone numbers
- Deduplicate on customer_id (keep latest)

#### silver_trips
- Validate trip_id uniqueness
- Validate trip status transitions
- Validate distance > 0 and fare >= 0
- Validate timestamp consistency
- Remove incomplete trips

#### silver_payments
- Validate payment_id uniqueness
- Validate amount > 0
- Validate payment status values
- Check referential integrity with trips
- Handle failed/refunded transactions

#### silver_drivers
- Remove duplicate driver_id records
- Validate license not expired
- Validate rating between 1.0-5.0
- Validate acceptance/cancellation rates (0-100%)
- Deduplicate on driver_id (keep latest)

#### silver_vehicles
- Remove duplicate vehicle_id records
- Validate registration not expired
- Validate insurance not expired
- Validate seats_count > 0
- Check vehicle_type is valid

#### silver_locations
- Validate location_id uniqueness
- Validate latitude (-90 to 90)
- Validate longitude (-180 to 180)
- Validate area_square_miles > 0
- Check for overlapping zones

---

## Custom Utilities Module

### File Structure

```
silver_transformation/
├── silver_transformation.py     ← Main orchestrator
├── custom_utils.py              ← Reusable functions
```

### custom_utils.py

Provides reusable transformation functions for all entities:

- handle_nulls() - NULL value standardization
- remove_duplicates() - Deduplication by primary keys
- validate_email() - Email format validation
- validate_phone() - Phone number standardization
- validate_date_range() - Date boundary checks
- standardize_types() - Type casting
- add_quality_metrics() - Quality score calculation
- apply_business_rules() - Domain transformations
- log_transformation() - Metadata tracking

### Why Custom Utils

- Reusable logic across multiple entities
- Consistent business rule application
- Centralized maintenance
- Easier testing and validation
- Simple module import pattern

---

## Checkpoints

### Bronze Checkpoints

Location: `/Volumes/pyspark_uber_dbt/bronze/checkpoint/`

Each entity has its own checkpoint directory for streaming recovery:
- checkpoint/customers/ - Customer data sync
- checkpoint/payments/ - Payment transactions
- checkpoint/trips/ - Trip events
- checkpoint/drivers/ - Driver data
- checkpoint/vehicles/ - Vehicle data
- checkpoint/locations/ - Location data

**Benefits:**
- Exactly-once processing (no duplicates)
- Automatic recovery on failure
- Offset tracking for resume
- State management between runs

---

## Project Progress

| Phase | Component | Status |
|-------|-----------|--------|
| Bronze | CSV ingestion to Delta | Complete |
| Bronze | Schema inference | Complete |
| Bronze | Streaming checkpoint | Complete |
| Silver | Transformation framework | In Progress |
| Silver | Custom utilities | In Progress |
| Silver | Data quality tests | Planned |
| Gold | Dimensional modeling | Planned |
| Gold | Star schema design | Planned |
| Gold | Analytics marts | Planned |
| dbt | SQL transformations | Planned |
| dbt | Data quality tests | Planned |

---

## Technologies

- Databricks - Cloud warehouse
- Apache Spark - Distributed processing
- Delta Lake - ACID transactions
- Python/PySpark - ETL logic
- Custom Utils - Reusable functions
- Unity Catalog - Governance

---

## Security

- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- Unity Catalog RBAC
- Audit logging
- PCI-DSS, GDPR, CCPA compliant
- Data retention policies

---

## Next Steps

1. Implement silver_transformation.py
2. Complete custom_utils.py functions
3. Test transformations on all entities
4. Design Gold layer dimensional model
5. Create fact and dimension tables
6. Implement dbt models
7. Build analytics dashboards

---

Master's in Data Engineering | November 2025