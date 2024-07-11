# Filters

Filters allow you to narrow down the data to only what is relevant to your analysis. You can apply filters based on various criteria such as date range, contract value, country, and more.

- **Applying Filters:** Learn how to apply filters to your search results.
- **Managing Filters:** Understand how to add, edit, and remove filters.

## Applying Filters

1. **Navigate to the Filters Panel:** On the left side of the screen, locate the Filters panel.
2. **Select a Filter Type:** Choose the type of filter you want to apply (e.g., date range, contract value).
3. **Set Filter Criteria:** Enter the criteria for the filter (e.g., select a date range).
4. **Apply Filter:** Click the 'Apply' button to filter the data.

## Interactive Filters

Filters are automatically added when selecting a zone in a visualization. These filters are shown on top of the dashboard and can be removed if needed. This interaction helps in dynamically updating the displayed data in dashboards or the Discover table.

### Examples of Boolean Operators

Filters use boolean operators to refine the data:
- **AND:** Both conditions must be true.
- **OR:** At least one condition must be true.
- **NOT:** Excludes data that meets the condition.

### Boolean Operators Examples

- **High-Value Contracts in Germany:** `contract_value:>1000000 AND country:"Germany"`
- **Contracts in Germany or France:** `country:"Germany" OR country:"France"`
- **Contracts Excluding Small Values:** `NOT contract_value:<1000`

## Managing Filters

- **Add a New Filter:** Click the 'Add Filter' button and set the criteria.
- **Edit an Existing Filter:** Click on the filter you wish to edit and update the criteria.
- **Remove a Filter:** Click the 'Remove' button next to the filter you want to delete.

### How Filters Affect Data

Filters change the contents of the dashboards or the Discover table by narrowing down the data set to only what matches the specified criteria. This allows for more focused analysis and insights.

## Using Filters in Dashboards and Discover Tab

Both dashboards and the Discover tab leverage filters to refine data analysis. You can learn more about using these features on the [Dashboards](Dashboards) and [Discover Tab](Discover-Tab) pages.

[Back to Home](Home)
