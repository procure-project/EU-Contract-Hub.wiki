# OpenSearch DQL (Domain Query Language)

## Overview
DQL (Domain Query Language) is a powerful query language used in the EU Contract Hub for searching and analyzing procurement data. This guide covers the syntax, operators, and best practices for using DQL effectively.

## Basic Syntax
1. **Simple Queries**
   - Field search: `field:value`
   - Phrase search: `"exact phrase"`
   - Wildcard search: `field:value*`
   - Range search: `field:[value1 TO value2]`
   - Boolean search: `field1:value1 AND field2:value2`

2. **Operators**
   - AND: `field1:value1 AND field2:value2`
   - OR: `field1:value1 OR field2:value2`
   - NOT: `field1:value1 NOT field2:value2`
   - + (required): `+field:value`
   - - (exclude): `-field:value`

3. **Grouping**
   - Parentheses: `(field1:value1 OR field2:value2) AND field3:value3`
   - Nested queries: `field1:(value1 OR value2)`
   - Complex conditions: `(field1:value1 AND field2:value2) OR (field3:value3 AND field4:value4)`

## Advanced Features
1. **Fuzzy Search**
   - Fuzzy matching: `field:value~`
   - Edit distance: `field:value~2`
   - Prefix matching: `field:value*`
   - Suffix matching: `field:*value`

2. **Proximity Search**
   - Word proximity: `"word1 word2"~5`
   - Phrase proximity: `"phrase1 phrase2"~10`
   - Ordered proximity: `"word1 word2"~5^`
   - Unordered proximity: `"word1 word2"~5`

3. **Boosting**
   - Field boosting: `field1:value1^2 field2:value2`
   - Term boosting: `field:(value1^2 value2)`
   - Query boosting: `(field1:value1 OR field2:value2)^2`

## Special Queries
1. **Date Queries**
   - Date range: `date_field:[2023-01-01 TO 2023-12-31]`
   - Relative dates: `date_field:[now-1y TO now]`
   - Date math: `date_field:>now-1M`
   - Time zones: `date_field:[2023-01-01T00:00:00Z TO 2023-12-31T23:59:59Z]`

2. **Numeric Queries**
   - Range: `value_field:[1000 TO 5000]`
   - Comparison: `value_field:>1000`
   - Multiple ranges: `value_field:[1000 TO 5000] OR value_field:[10000 TO 20000]`
   - Decimal values: `value_field:1234.56`

3. **Text Analysis**
   - Stemming: `field:running` (matches run, runs, ran)
   - Synonyms: `field:car` (matches automobile, vehicle)
   - Stop words: `field:"the quick brown fox"`
   - Case sensitivity: `field:Value` (case sensitive)

## Best Practices
1. **Query Optimization**
   - Use specific fields
   - Limit wildcard usage
   - Optimize boolean operators
   - Use appropriate analyzers
   - Cache frequent queries

2. **Performance Tips**
   - Index frequently used fields
   - Use appropriate data types
   - Optimize field mappings
   - Monitor query performance
   - Use query caching

3. **Common Patterns**
   - Contract search: `type:contract AND status:active`
   - Value range: `total_value:[100000 TO 500000]`
   - Date range: `publication_date:[now-1M TO now]`
   - Multiple criteria: `(type:contract OR type:tender) AND status:active`

## Help Resources
- [OpenSearch Fields](fields.md) - Field reference
- [OpenSearch Filters](filters.md) - Filtering options
- [OpenSearch Aggregations](aggregations.md) - Aggregation functions
- [Technical Documentation](technical/architecture.md) - Platform architecture
- [FAQ Section](faq.md) - Common questions and answers

## Version Information
- Platform Version: 1.0
- Documentation Version: 1.0
- Last Updated: [Current Date] 