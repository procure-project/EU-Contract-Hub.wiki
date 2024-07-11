# Query Language and Common Queries

The Query Language allows you to perform more advanced searches. Here, you'll find a guide to the query language syntax and some common queries you might use.

- **Basic Syntax:** Understanding the basic structure of a query.
- **Common Queries:** Examples of frequently used queries.

## Basic Syntax

1. **Field Names:** Specify the field you want to search in.
2. **Operators:** Use operators like `AND`, `OR`, `NOT` to combine search terms.
3. **Values:** Enter the value you are looking for.

## Common Queries

- **High-Value Contracts:** `contract_value:>1000000`
- **Contracts by Country:** `country:"Germany"`
- **Date Range:** `contract_date:[2023-01-01 TO 2023-12-31]`

### Boolean Operators

DQL uses boolean operators to refine the data:
- **AND:** Both conditions must be true.
- **OR:** At least one condition must be true.
- **NOT:** Excludes data that meets the condition.

### Boolean Operators Examples

- **High-Value Contracts in Germany:** `contract_value:>1000000 AND country:"Germany"`
- **Contracts in Germany or France:** `country:"Germany" OR country:"France"`
- **Contracts Excluding Small Values:** `NOT contract_value:<1000`

### Wildcards and Quotation Marks

#### Wildcards

Wildcards allow you to search for data that matches a pattern rather than a specific term.

- **Asterisk (*):** Represents zero or more characters.
- **Question Mark (?):** Represents a single character.

##### Examples

- **Any Contract Value:** `contract_value:*`
- **Country Names Starting with 'G':** `country:G*`
- **Specific Character Length:** `country:Ge?many` (matches "Germany" and "Gemany")

#### Quotation Marks

Quotation marks are used to search for exact phrases or terms.

- **Exact Match:** Use double quotes (`"`) to specify an exact phrase.

##### Examples

- **Exact Country Name:** `country:"Germany"`
- **Exact Contract Description:** `description:"healthcare services"`


[Back to Home](Home)
