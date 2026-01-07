# Database Design Documentation

## Overview

This document describes the database design implementation for our project, created using [dbdiagram.io](https://dbdiagram.io/home). The design follows database normalization principles to ensure data integrity and optimize storage.

![Database Diagram](database_design/diagram.png)
_Visual representation of our database structure_

## Access the Design

**Live Database**:
Hosted on [DB diagram](https://dbdiagram.io/d/school_location-680bfeae1ca52373f56945e4) with more details.

## Design Implementation

### Normalization Approach

The database structure follows the following normalization rules:

1. **First Normal Form (1NF)**:
   Each column stores single, atomic values. Each row must be unique (e.g. by being given a unique ID).
2. **Second Normal Form (2NF)**:
   Each data column must depend on the WHOLE primary key (not just part of it).
3. **Third Normal Form (3NF)**:
   Non-key columns cannot depend on other non-key columns (no transitive dependencies).
