# Credit Union Analytics Platform

## Overview

The Credit Union Analytics Platform is a Snowflake-based data warehouse
designed to support analytics, reporting, and AI/LLM use cases using
synthetic credit union data.

This repository contains all SQL, DDL, transformation logic, metadata,
and documentation required to build and maintain the platform.

The project follows enterprise data warehouse best practices including
layered architecture, dimensional modeling, metadata management, and
version control.

------------------------------------------------------------------------

## Architecture

The platform uses a layered Snowflake architecture:

Source → Stage → Core → Mart

Kaggle CSV Files\
(Members, Accounts, Transactions)\
↓\
Snowflake Internal Stage\
↓\
SRC Schema (Raw)\
↓\
STG Schema (Staging)\
↓\
CORE Schema (Dimensions and Facts)\
↓\
MART Schema (Aggregated Tables)\
↓\
Analytics / BI / LLM / Vector DB

------------------------------------------------------------------------

## Dataset

Source: Kaggle Synthetic Credit Union Dataset

Files:

-   members.csv
-   accounts.csv
-   transactions.csv

Transactions dataset was generated using a notebook.

------------------------------------------------------------------------

## Snowflake Environment

Database:

CU_DB

Schemas:

SRC\
STG\
CORE\
MART\
METADATA

Warehouse:

CU_WH

------------------------------------------------------------------------

## Data Model

### Dimension Tables

DIM_MEMBER -- Member information\
DIM_ACCOUNT -- Account information\
DIM_DATE -- Date dimension

### Fact Tables

FACT_TRANSACTION -- Transaction facts

### Mart Tables

MART_MEMBER_SUMMARY -- Member aggregated metrics\
MART_ACCOUNT_SUMMARY -- Account aggregated metrics

------------------------------------------------------------------------

## Repository Structure

credit-union-analytics-platform/

ddl/\
transformations/\
metadata/\
scripts/\
docs/\
lineage/\
architecture/\
README.md

------------------------------------------------------------------------

## Key Features

• Snowflake dimensional warehouse\
• Star schema design\
• Version-controlled SQL and DDL\
• Metadata-driven architecture\
• GitHub-based deployment\
• Confluence-based documentation\
• Vector DB ready for LLM integration

------------------------------------------------------------------------

## Data Loading Process

Step 1: Upload CSV files to Snowflake internal stage

Step 2: Load into SRC tables using COPY command

Step 3: Transform into STG layer

Step 4: Load CORE dimension and fact tables

Step 5: Build MART tables

------------------------------------------------------------------------

## Metadata Management

Metadata stored in metadata/ folder.

Supports:

• Data governance\
• LLM embedding\
• Data discovery

------------------------------------------------------------------------

## LLM and Vector DB Integration

This repository is designed to support embedding into a vector database.

Use cases:

• Query analysis\
• Metadata search\
• Data lineage explanation\
• Automated documentation

------------------------------------------------------------------------

## Setup Instructions

Prerequisites:

Snowflake Account\
SnowSQL\
Git

Deployment:

Clone repository

Create Snowflake database and schemas

Run DDL scripts

Upload source data

Run transformation scripts

Build mart tables

------------------------------------------------------------------------

## Best Practices

• Dimensional modeling\
• Separation of layers\
• Metadata driven design\
• Version control\
• Enterprise naming standards

------------------------------------------------------------------------

## Author

Credit Union Analytics Platform Project
