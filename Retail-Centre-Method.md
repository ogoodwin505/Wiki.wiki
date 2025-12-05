# Retail Centre Boundary Creation: Process Summary

## Overview

This document explains how we create retail centre boundaries from individual business location data. The process takes Foursquare point-of-interest (POI) data and OSM land use data and creates retail centre boundaries.

## The Process

### Stage 1: Quality POI Filter

**Purpose:** Remove erroneous and low-quality data

**What we remove:**

- Defunct retailers that no longer exist (McColl's, Somerfield etc)
- Duplicate entries for the same business located near each other
- Stale POIs where a business has been replaced by a new business in the same location
- Mismatched postcodes and coordinates

### Stage 2: Retail Filter

**Purpose:** Define what counts as "retail" using the Foursquare categories (and where necessary, business names)

**What we include:**

- Retail shops, restaurants, cafes
- Personal services (hairdressers, dry cleaners)
- Entertainment venues and gyms

**What we exclude:**

- Warehouses and distribution centres
- Shopping centre administrative offices
- Stadiums and large event venues
- Infrastructure like post boxes

### Stage 3: Split into Two Methods

The process branches to handle traditional retail centres and retail parks separately:

#### Branch A: Traditional Retail Centre Definition

**Steps:**

- Divide the UK into a hexagonal grid (each hexagon ~200m across)
- Count retail businesses within each hexagon
- Keep cells with >2 businesses
- Connect adjacent hexagons to form networks
- Apply minimum business count threshold of 10 to remove small centres
- Detect sub-centres within very large networks

#### Branch B: Retail Park Definition

**Steps:**

- Identify areas tagged as "retail" in OpenStreetMap
- Calculate proportion of retail park brands (B&Q, Pets at Home, B&M, etc.)
- Classify areas with high big-box concentration as retail parks

**Characteristics:**

- Large-format chain stores
- Car-oriented with large parking areas

### Stage 4: Land Use Filter

**Purpose:** Remove centres overlapping significantly with commercial/industrial areas

**How it works:**

- Fetch commercial and industrial boundaries from OpenStreetMap
- Calculate overlap percentage for each retail centre
- Remove centres that are predominantly in commercial/industrial zones
- Exempt large centres (likely genuine mixed-use areas)

**Examples removed:**

- Industrial estates with a few trade counters
- Office parks with minimal retail

### Stage 5: Merge Adjacent Centres

**Purpose:** Combine retail centres separated by small gaps
The algorithm sometimes creates artificial divisions in continuous shopping areas (e.g., a pedestrian crossing splitting one high street into two centres).

### Stage 6: Integrate Retail Parks

**Purpose:** Bring retail parks and traditional centres together into a unified set of boundaries. Handle overlaps and edge cases where retail parks sit near or within traditional centres.

### Stage 7: Finalisation

**Steps:**

- Convert hexagonal cells into polygon boundaries
- Fill interior holes (car parks, small parks)
- Calculate statistics (business counts, category breakdowns, area)

**Final outputs:**

- Traditional retail centres
- Retail parks
- Integrated boundaries

## Complete Workflow
```
Individual POI Data
        ↓
  Quality Filter
        ↓
   Retail Filter
        ↓
    ┌───┴───┐
    ↓       ↓
Traditional    Retail Park
(Hexagonal     (OSM polygons
aggregation    + brand analysis)
+ networking)
    ↓           ↓
Land Use Filter
    ↓           ↓
Merge Adjacent
    ↓           ↓
    └─────┬─────┘
          ↓
  Integrate Parks
          ↓
    Finalisation
          ↓
   Final Boundaries
```