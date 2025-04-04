# OpenSearch Filters

## Overview
Filters in OpenSearch provide a powerful way to narrow down search results based on specific criteria. This guide covers the different types of filters available and how to use them effectively.

## Basic Filters
1. **Term Filters**
   - Exact match: `term:value`
   - Multiple terms: `terms:["value1", "value2"]`
   - Case sensitive: `term:Value`
   - Case insensitive: `term:value`
   - Field specific: `field.term:value`

2. **Range Filters**
   - Numeric range: `range:[1000 TO 5000]`
   - Date range: `date_range:[2023-01-01 TO 2023-12-31]`
   - Open-ended: `range:>1000`
   - Multiple ranges: `range:[1000 TO 5000] OR [10000 TO 20000]`
   - Field specific: `field.range:[value1 TO value2]`

3. **Exists Filters**
   - Field exists: `exists:field`
   - Multiple fields: `exists:["field1", "field2"]`
   - Nested fields: `exists:field.subfield`
   - Optional fields: `exists:field^optional`

## Advanced Filters
1. **Boolean Filters**
   - AND: `must: [filter1, filter2]`
   - OR: `should: [filter1, filter2]`
   - NOT: `must_not: [filter1, filter2]`
   - Complex: `bool: {must: [filter1], should: [filter2]}`

2. **Geo Filters**
   - Bounding box: `geo_bounding_box: {top_left: {lat: 40, lon: -74}, bottom_right: {lat: 38, lon: -72}}`
   - Distance: `geo_distance: {distance: "10km", location: {lat: 40, lon: -74}}`
   - Polygon: `geo_polygon: {points: [{lat: 40, lon: -74}, {lat: 41, lon: -73}]}`
   - Shape: `geo_shape: {relation: "intersects", shape: {...}}`

3. **Script Filters**
   - Inline script: `script: {inline: "doc['field'].value > 1000"}`
   - Stored script: `script: {id: "script_id", params: {...}}`
   - Painless script: `script: {lang: "painless", source: "..."}`
   - File script: `script: {file: "script_file", params: {...}}`

## Special Filters
1. **Prefix Filters**
   - Simple prefix: `prefix:value*`
   - Field specific: `field.prefix:value*`
   - Case sensitive: `prefix:Value*`
   - Multiple prefixes: `prefix:["value1*", "value2*"]`

2. **Wildcard Filters**
   - Single character: `wildcard:val?e`
   - Multiple characters: `wildcard:val*e`
   - Complex patterns: `wildcard:*val*e*`
   - Field specific: `field.wildcard:pattern`

3. **Regexp Filters**
   - Simple pattern: `regexp:pattern`
   - Field specific: `field.regexp:pattern`
   - Flags: `regexp: {value: "pattern", flags: "ALL"}`
   - Complex patterns: `regexp: {value: "pattern", flags: ["ALL", "CASE_INSENSITIVE"]}`

## Filter Combinations
1. **Nested Filters**
   - Nested objects: `nested: {path: "field", query: {...}}`
   - Multiple levels: `nested: {path: "field.subfield", query: {...}}`
   - Score mode: `nested: {path: "field", score_mode: "avg", query: {...}}`
   - Inner hits: `nested: {path: "field", inner_hits: {...}, query: {...}}`

2. **Filter Context**
   - Query context: `query: {bool: {filter: [...]}}`
   - Post filter: `post_filter: {...}`
   - Aggregation filter: `aggs: {filter: {...}}`
   - Script filter: `script_score: {filter: {...}}`

3. **Performance Optimization**
   - Filter caching: `filter: {_cache: true, ...}`
   - Filter order: `filter: [{fast_filter}, {slow_filter}]`
   - Filter reuse: `filter: {_name: "filter_name", ...}`
   - Filter validation: `filter: {_validate: true, ...}`

## Help Resources
- [OpenSearch Fields](fields.md) - Field reference
- [OpenSearch DQL](dql.md) - Query language reference
- [OpenSearch Aggregations](aggregations.md) - Aggregation functions
- [Technical Documentation](technical/architecture.md) - Platform architecture
- [FAQ Section](faq.md) - Common questions and answers

## Version Information
- Platform Version: 1.0
- Documentation Version: 1.0
- Last Updated: [Current Date] 