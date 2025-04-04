# OpenSearch Sorting

## Overview
Sorting in OpenSearch allows you to control the order of search results based on one or more fields. This guide covers the different sorting options and how to use them effectively.

## Basic Sorting
1. **Field Sorting**
   - Single field: `sort: {field: "asc"}`
   - Multiple fields: `sort: [{field1: "asc"}, {field2: "desc"}]`
   - Default order: `sort: "field"`
   - Explicit order: `sort: {field: {order: "asc"}}`
   - Field specific: `sort: {field: {order: "asc", missing: "_last"}}`

2. **Score Sorting**
   - Default score: `sort: "_score"`
   - Score with order: `sort: {_score: {order: "desc"}}`
   - Score with boost: `sort: {_score: {order: "desc", boost: 2.0}}`
   - Score with function: `sort: {_score: {order: "desc", function: "log1p"}}`
   - Score with script: `sort: {_score: {order: "desc", script: {...}}}`

3. **Special Fields**
   - Document ID: `sort: "_id"`
   - Document version: `sort: "_version"`
   - Document index: `sort: "_index"`
   - Document type: `sort: "_type"`
   - Document source: `sort: "_source"`

## Advanced Sorting
1. **Script Sorting**
   - Inline script: `sort: {_script: {type: "number", script: {inline: "doc['field'].value * 2"}}}`
   - Stored script: `sort: {_script: {type: "number", script: {id: "script_id"}}}`
   - Script with params: `sort: {_script: {type: "number", script: {inline: "doc['field'].value * params.factor", params: {factor: 2}}}}`
   - Script with lang: `sort: {_script: {type: "number", script: {lang: "painless", inline: "..."}}}`

2. **Geo Sorting**
   - Distance: `sort: {_geo_distance: {field: "location", points: [{lat: 40, lon: -74}], order: "asc"}}`
   - Multiple points: `sort: {_geo_distance: {field: "location", points: [{lat: 40, lon: -74}, {lat: 41, lon: -73}], order: "asc"}}`
   - Distance unit: `sort: {_geo_distance: {field: "location", points: [{lat: 40, lon: -74}], order: "asc", unit: "km"}}`
   - Distance mode: `sort: {_geo_distance: {field: "location", points: [{lat: 40, lon: -74}], order: "asc", mode: "min"}}`

3. **Nested Sorting**
   - Nested field: `sort: {nested_field: {path: "nested", order: "asc"}}`
   - Nested filter: `sort: {nested_field: {path: "nested", filter: {term: {field: "value"}}, order: "asc"}}`
   - Nested mode: `sort: {nested_field: {path: "nested", mode: "min", order: "asc"}}`
   - Nested score: `sort: {nested_field: {path: "nested", score: "max", order: "asc"}}`

## Sorting Options
1. **Missing Values**
   - Last: `sort: {field: {order: "asc", missing: "_last"}}`
   - First: `sort: {field: {order: "asc", missing: "_first"}}`
   - Custom: `sort: {field: {order: "asc", missing: "custom_value"}}`
   - Null: `sort: {field: {order: "asc", missing: null}}`

2. **Unmapped Fields**
   - Last: `sort: {field: {order: "asc", unmapped_type: "long"}}`
   - First: `sort: {field: {order: "asc", unmapped_type: "string"}}`
   - Custom: `sort: {field: {order: "asc", unmapped_type: "date"}}`
   - Ignore: `sort: {field: {order: "asc", ignore_unmapped: true}}`

3. **Performance Optimization**
   - Track scores: `sort: {field: {order: "asc", track_scores: true}}`
   - Track total hits: `sort: {field: {order: "asc", track_total_hits: true}}`
   - Min score: `sort: {field: {order: "asc", min_score: 1.0}}`
   - Explain: `sort: {field: {order: "asc", explain: true}}`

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