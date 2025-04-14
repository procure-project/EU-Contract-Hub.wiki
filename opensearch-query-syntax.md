# OpenSearch Query Syntax Reference

## Basic Syntax Rules

### Field References
- Simple field: `field_name`
- Nested field: `parent.child`
- Array element: `array_field.N`
- Wildcard: `field*`

### Value Types
- Text: `"quoted string"`
- Numbers: `42`, `3.14`
- Dates: `2024-01-01`, `now-1d`
- Boolean: `true`, `false`
- Null: `null`

### Operators
#### Comparison
- Equals: `:`
- Greater than: `>`
- Less than: `<`
- Greater or equal: `>=`
- Less or equal: `<=`
- Not equal: `!:`

#### Logical
- AND: `AND`, `&&`
- OR: `OR`, `||`
- NOT: `NOT`, `!`

#### Range
- Inclusive: `[min TO max]`
- Exclusive: `{min TO max}`
- Mixed: `[min TO max}`

### Special Characters
- Wildcards: `?` (single), `*` (multiple)
- Fuzzy: `~N` (where N is edit distance)
- Proximity: `~N` (for phrases)
- Boost: `^N`
- Escape: `\`

## Query Patterns

### Text Matching
```
# Exact phrase
"exact phrase"

# Fuzzy match
word~2

# Proximity match
"word1 word2"~5

# Wildcard
te?t
test*
```

### Field-Specific Queries
```
# Single field
field:value

# Multiple values
field:(value1 OR value2)

# Nested field
parent.child:value

# Range
numeric_field:[100 TO 200]
date_field:[2024-01-01 TO 2024-12-31]
```

### Boolean Combinations
```
# AND combination
field1:value1 AND field2:value2

# OR combination
field1:value1 OR field2:value2

# NOT condition
NOT field:value
field1:value1 AND NOT field2:value2
```

### Grouping
```
# Simple grouping
(field1:value1 OR field2:value2) AND field3:value3

# Nested grouping
((field1:value1 AND field2:value2) OR field3:value3)
```

## Special Query Types

### Regular Expressions
```
field:/[0-9]{4}/
field:/joh?n(ath[oa]n)/
```

### Exists Queries
```
_exists_:field_name
NOT _exists_:field_name
```

### Null Checks
```
field:null
field:*
```

## EU Contract Hub Field Syntax

### Common Fields
```
# Contract identifiers
reference_number:"2024-123456"
title:"medical supplies"

# Numeric values
value:[1000000 TO 5000000]
lots_count:>1

# Dates
dispatch_date:[2024-01-01 TO now]
```

### Nested Fields
```
# Lot information
lots.title:"medical equipment"
lots.value.amount:>50000

# Contractor details
contractors.name:"Company Ltd"
contractors.address.country:"FR"
```

### Special Fields
```
# CPV codes
cpv_code:/^331/
cpv_division:33

# Geographic
nuts_code:"FR101"
country:"FR"
```

## Syntax Limitations

### Field Restrictions
- Case sensitivity rules
- Maximum field length
- Reserved characters
- Field name patterns

### Value Constraints
- Numeric ranges
- Date formats
- String length limits
- Array size limits

### Query Restrictions
- Maximum query length
- Nesting depth limits
- Boolean complexity
- Wildcard limitations

## Error Prevention

### Common Mistakes
- Missing quotes
- Invalid operators
- Unescaped special characters
- Incorrect field names

### Best Practices
- Validate field names
- Check value formats
- Escape special characters
- Use appropriate operators

## Related Topics
- [Query Language Guide](opensearch-dql.md)
- [Field Types Reference](opensearch-field-types.md)
