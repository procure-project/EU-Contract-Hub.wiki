# OpenSearch Pagination

## Overview
Pagination in OpenSearch allows you to navigate through large result sets efficiently. This guide covers the different pagination methods and best practices for handling large datasets.

## Basic Pagination
1. **From/Size Pagination**
   - Basic: `from: 0, size: 10`
   - Multiple pages: `from: 20, size: 10`
   - Large size: `from: 0, size: 100`
   - Small size: `from: 0, size: 5`
   - Custom size: `from: 0, size: custom_value`

2. **Scroll API**
   - Initial scroll: `scroll: "1m"`
   - Scroll ID: `scroll_id: "scroll_id"`
   - Scroll size: `size: 100`
   - Scroll timeout: `scroll: "5m"`
   - Clear scroll: `clear_scroll: {scroll_id: ["scroll_id"]}`

3. **Search After**
   - Basic: `search_after: [last_value]`
   - Multiple fields: `search_after: [value1, value2]`
   - With sort: `sort: [{field: "asc"}], search_after: [last_value]`
   - With filter: `search_after: [last_value], filter: {...}`
   - With query: `search_after: [last_value], query: {...}`

## Advanced Pagination
1. **Point in Time**
   - Create: `pit: {id: "pit_id", keep_alive: "1m"}`
   - Use: `pit: {id: "pit_id"}, search_after: [last_value]`
   - Update: `pit: {id: "pit_id", keep_alive: "5m"}`
   - Delete: `delete_pit: {id: "pit_id"}`
   - List: `list_pits: {}`

2. **Composite Aggregation**
   - Basic: `composite: {size: 100, sources: [{field: {terms: {field: "category"}}}]}`
   - Multiple sources: `composite: {size: 100, sources: [{field1: {...}}, {field2: {...}}]}`
   - After key: `composite: {size: 100, after: {field: "last_value"}}`
   - With sort: `composite: {size: 100, sort: [{field: "asc"}]}`
   - With filter: `composite: {size: 100, filter: {...}}`

3. **Slice API**
   - Basic slice: `slice: {id: 0, max: 2}`
   - Multiple slices: `slice: {id: 1, max: 2}`
   - With scroll: `scroll: "1m", slice: {id: 0, max: 2}`
   - With search: `slice: {id: 0, max: 2}, query: {...}`
   - With sort: `slice: {id: 0, max: 2}, sort: [{field: "asc"}]`

## Performance Optimization
1. **Result Window**
   - Max window: `index.max_result_window: 10000`
   - Window size: `from + size <= max_result_window`
   - Error handling: `error_trace: true`
   - Timeout: `timeout: "30s"`
   - Track total hits: `track_total_hits: true`

2. **Memory Usage**
   - Field data: `fielddata: true`
   - Doc values: `doc_values: true`
   - Cache size: `cache_size: 1000`
   - Cache expire: `cache_expire: "1h"`
   - Cache refresh: `cache_refresh: true`

3. **Query Optimization**
   - Source filtering: `_source: ["field1", "field2"]`
   - Stored fields: `stored_fields: ["field1", "field2"]`
   - Doc value fields: `docvalue_fields: ["field1", "field2"]`
   - Script fields: `script_fields: {field1: {script: {...}}}`
   - Fetch fields: `fetch_fields: ["field1", "field2"]`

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