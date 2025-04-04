# OpenSearch Aggregations

## Overview
Aggregations in OpenSearch provide powerful data analysis capabilities, allowing you to extract insights from your search results. This guide covers the different types of aggregations and how to use them effectively.

## Basic Aggregations
1. **Metrics Aggregations**
   - Average: `avg: {field: "value"}`
   - Sum: `sum: {field: "value"}`
   - Min/Max: `min: {field: "value"}` / `max: {field: "value"}`
   - Stats: `stats: {field: "value"}`
   - Extended Stats: `extended_stats: {field: "value"}`

2. **Bucket Aggregations**
   - Terms: `terms: {field: "category"}`
   - Range: `range: {field: "value", ranges: [{from: 0, to: 1000}]}`
   - Date Range: `date_range: {field: "date", ranges: [{from: "now-1M", to: "now"}]}`
   - Histogram: `histogram: {field: "value", interval: 1000}`
   - Date Histogram: `date_histogram: {field: "date", interval: "1d"}`

3. **Pipeline Aggregations**
   - Moving Average: `moving_avg: {buckets_path: "the_sum"}`
   - Cumulative Sum: `cumulative_sum: {buckets_path: "the_sum"}`
   - Derivative: `derivative: {buckets_path: "the_sum"}`
   - Bucket Script: `bucket_script: {buckets_path: {"var1": "the_sum"}, script: "params.var1 * 2"}`

## Advanced Aggregations
1. **Matrix Aggregations**
   - Matrix Stats: `matrix_stats: {fields: ["field1", "field2"]}`
   - Cardinality: `cardinality: {field: "field_name"}`
   - Percentiles: `percentiles: {field: "value", percents: [25, 50, 75]}`
   - Percentile Ranks: `percentile_ranks: {field: "value", values: [1000, 5000]}`

2. **Nested Aggregations**
   - Nested: `nested: {path: "nested_field"}`
   - Reverse Nested: `reverse_nested: {}`
   - Parent: `parent: {type: "parent_type"}`
   - Children: `children: {type: "child_type"}`

3. **Special Aggregations**
   - Geo Distance: `geo_distance: {field: "location", origin: {lat: 40, lon: -74}, ranges: [{from: 0, to: 100}]}`
   - Geo Hash Grid: `geohash_grid: {field: "location", precision: 5}`
   - Significant Terms: `significant_terms: {field: "text"}`
   - Sampler: `sampler: {shard_size: 100}`

## Aggregation Combinations
1. **Sub-Aggregations**
   - Nested metrics: `aggs: {avg_price: {avg: {field: "price"}}}`
   - Nested buckets: `aggs: {categories: {terms: {field: "category"}, aggs: {avg_price: {avg: {field: "price"}}}}}`
   - Multiple levels: `aggs: {categories: {terms: {field: "category"}, aggs: {subcategories: {terms: {field: "subcategory"}}}}}`
   - Mixed types: `aggs: {price_ranges: {range: {field: "price", ranges: [...]}, aggs: {avg_rating: {avg: {field: "rating"}}}}}`

2. **Filtered Aggregations**
   - Filter: `filter: {term: {field: "value"}}`
   - Filters: `filters: {filters: {active: {term: {status: "active"}}}}`
   - Global: `global: {}`
   - Missing: `missing: {field: "field_name"}`

3. **Performance Optimization**
   - Size limits: `terms: {field: "category", size: 10}`
   - Execution hints: `terms: {field: "category", execution_hint: "map"}`
   - Shard size: `terms: {field: "category", shard_size: 100}`
   - Collect mode: `terms: {field: "category", collect_mode: "breadth_first"}`

## Help Resources
- [OpenSearch Fields](fields.md) - Field reference
- [OpenSearch DQL](dql.md) - Query language reference
- [OpenSearch Filters](filters.md) - Filtering options
- [Technical Documentation](technical/architecture.md) - Platform architecture
- [FAQ Section](faq.md) - Common questions and answers

## Version Information
- Platform Version: 1.0
- Documentation Version: 1.0
- Last Updated: [Current Date] 