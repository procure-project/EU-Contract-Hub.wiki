# Query Language and Common Queries

The Query Language allows you to perform more advanced searches. Here, you'll find a guide to the query language syntax and some common queries you might use.

- **Basic Syntax:** Understanding the basic structure of a query.
- **Common Queries:** Examples of frequently used queries.

## Basic Syntax

1. **Field Names:** Specify the field you want to search in.
2. **Operators:** Use operators like `AND`, `OR`, `NOT` to combine search terms.
3. **Values:** Enter the value you are looking for.

Example:

## Common Queries

- **High-Value Contracts:** `contract_value:>1000000`
- **Contracts by Country:** `country:"Germany"`
- **Date Range:** `contract_date:[2023-01-01 TO 2023-12-31]`


### Examples of Boolean Operators

DQL uses boolean operators to refine the data:
- **AND:** Both conditions must be true.
- **OR:** At least one condition must be true.
- **NOT:** Excludes data that meets the condition.

### Boolean Operators Examples

- **High-Value Contracts in Germany:** `contract_value:>1000000 AND country:"Germany"`
- **Contracts in Germany or France:** `country:"Germany" OR country:"France"`
- **Contracts Excluding Small Values:** `NOT contract_value:<1000`


[Back to Home](Home)
