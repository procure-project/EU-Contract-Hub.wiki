# Dashboard Query Language (DQL) Guide

## Overview
The Dashboard Query Language (DQL) is OpenSearch's powerful query interface that enables precise searching and filtering of procurement data. This guide covers both the query language itself and its practical application in searching contract data.

## Query Language Fundamentals

### Basic Query Structure
```json
{
  "query": {
    "query_type": {
      "field": "value"
    }
  }
}
```

### Common Query Types
1. **Match Query**
   ```json
   {
     "query": {
       "match": {
         "Title": "medical supplies"
       }
     }
   }
   ```

2. **Term Query**
   ```json
   {
     "query": {
       "term": {
         "CPV": "33000000"
       }
     }
   }
   ```

3. **Range Query**
   ```json
   {
     "query": {
       "range": {
         "Value": {
           "gte": 100000,
           "lte": 500000
         }
       }
     }
   }
   ```

## Search Features

### Text Search
- Full-text search across all fields
- Field-specific text search
- Phrase matching
- Fuzzy matching for typos
- Wildcard searches

### Numeric and Date Operations
- Range queries
- Greater than/less than
- Date formatting
- Date ranges
- Mathematical comparisons

### Boolean Logic
- AND/OR operations
- NOT operations
- Complex combinations
- Nested boolean queries

## Advanced Query Techniques

### Compound Queries
```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "Title": "hospital equipment" } }
      ],
      "filter": [
        { "term": { "Country": "FR" } },
        { "range": { "Dispatch Date": { "gte": "2023-01-01" } } }
      ]
    }
  }
}
```

### Nested Queries
For searching within nested objects (e.g., lots, contractors):
```json
{
  "query": {
    "nested": {
      "path": "Lots",
      "query": {
        "bool": {
          "must": [
            { "match": { "Lots.Title": "medical devices" } }
          ]
        }
      }
    }
  }
}
```

### Aggregations
```json
{
  "aggs": {
    "contract_values": {
      "stats": {
        "field": "Value"
      }
    }
  }
}
```

## EU Contract Hub-Specific Features

### Procurement-Specific Fields
- CPV code queries
- NUTS code filtering
- Contract nature filtering
- Procurement procedure types
- Value ranges

### Multi-language Support
- Original language search
- Translated content search
- Cross-language matching
- Language-specific analyzers

### Geographic Queries
- Country-based filtering
- NUTS region queries
- Geographic distance calculations
- Regional aggregations

## Query Best Practices

### Performance Optimization
1. Use filter context when exact matching
2. Limit field selection
3. Use appropriate query types
4. Implement pagination
5. Optimize aggregations

### Common Patterns
1. Contract search by criteria
2. Lot analysis
3. Value-based filtering
4. Date range analysis
5. Geographic distribution

## Examples by Use Case

### 1. Basic Contract Search
```json
{
  "query": {
    "multi_match": {
      "query": "medical equipment",
      "fields": ["Title", "Description"]
    }
  }
}
```

### 2. Complex Procurement Analysis
```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "Contract Nature": "Supplies" } }
      ],
      "filter": [
        { "term": { "Country": "DE" } },
        { "range": { "Value": { "gte": 1000000 } } }
      ]
    }
  },
  "aggs": {
    "by_cpv": {
      "terms": {
        "field": "CPV"
      }
    }
  }
}
```

### 3. Lot-Based Analysis
```json
{
  "query": {
    "nested": {
      "path": "Lots",
      "query": {
        "bool": {
          "must": [
            { "range": { "Lots.Value": { "gte": 50000 } } }
          ]
        }
      }
    }
  }
}
```

## Troubleshooting

### Common Issues
- Query syntax errors
- Field type mismatches
- Missing field errors
- Performance issues
- Timeout errors

### Solutions
- Validate JSON syntax
- Check field mappings
- Verify field existence
- Optimize query structure
- Use appropriate timeout settings

## Dev-Tools Usage

### Query Testing
1. Access Dev-Tools console
2. Write and validate query
3. Execute and check results
4. Analyze performance
5. Refine as needed

### Debugging Tools
- Response analysis
- Error messages
- Performance metrics
- Query explanation
- Index statistics
