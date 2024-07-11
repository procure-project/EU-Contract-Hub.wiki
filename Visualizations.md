# Visualizations

Visualizations help you interpret the data more effectively by converting raw data into graphical formats that are easier to understand and analyze.

## Interactive Visualizations

Interactive visualizations allow you to engage with the data more dynamically. These visualizations enable you to explore data in greater depth through features like zooming, filtering, and drill-downs.

### Using Interactive Features

1. **Zoom:** Use the zoom controls to focus on specific data ranges. This is especially useful for time series data where you need to zoom into a particular period.
2. **Filter:** Click on data points to apply filters dynamically. This will adjust the visualizations to reflect only the filtered data.
3. **Drill-Down:** Drill down into data points to see more detailed information. This is useful for hierarchical data or when you want to explore the details behind summary statistics.

### Examples

- **Geographical Data:** Maps showing data distribution across regions. These maps can be interactive, allowing users to click on regions to filter and explore data specific to those areas.

## Available Visualization Types in OpenSearch

OpenSearch provides a variety of visualization types to help you analyze and interpret your data effectively. Here are some common visualization types:

### 1. Bar Chart

- **Description:** A bar chart displays categorical data with rectangular bars. Each bar's length is proportional to the value it represents.
- **Usage:** Ideal for comparing different categories or groups.

### 2. Line Chart

- **Description:** A line chart connects data points with a continuous line. It's useful for showing trends over time.
- **Usage:** Best for time series data to visualize changes over periods.

### 3. Pie Chart

- **Description:** A pie chart is a circular graph divided into slices, where each slice represents a proportion of the whole.
- **Usage:** Suitable for showing percentage or proportional data.

### 4. Histogram

- **Description:** A histogram displays the distribution of numerical data by showing the number of data points that fall within a range of values (bins).
- **Usage:** Great for understanding the distribution and frequency of data.

### 5. Area Chart

- **Description:** An area chart is similar to a line chart but with the area below the line filled in.
- **Usage:** Useful for showing cumulative data over time.

### 6. Scatter Plot

- **Description:** A scatter plot displays individual data points plotted on two axes to show the relationship between two variables.
- **Usage:** Ideal for identifying correlations and outliers.

### 7. Map

- **Description:** A map visualization displays data geographically, using maps to show data distribution across different regions.
- **Usage:** Perfect for geospatial analysis and location-based data.

## Tutorial: Creating a Basic Histogram

Here is a step-by-step tutorial on how to create a basic histogram in OpenSearch:

### Step 1: Access the Visualization Editor

1. **Navigate to the Visualize Tab:** Click on the 'Visualize' tab in the main menu.
2. **Create New Visualization:** Click on 'Create new visualization' and select 'Histogram' from the list of available visualization types.

### Step 2: Configure the Histogram

1. **Select Index Pattern:** Choose the index pattern that contains the data you want to visualize.
2. **Set X-Axis:** 
   - **Aggregation Type:** Select 'Date Histogram' or 'Terms' depending on your data type.
   - **Field:** Choose the appropriate field (e.g., 'Date' for time series data).
3. **Set Y-Axis:** 
   - **Aggregation Type:** Typically, you'll use 'Count' to show the number of documents in each bin.
   - **Field:** The field is usually set to the document count for a histogram.

### Step 3: Apply Filters and Save Visualization

1. **Apply Filters:** Use the filter options in the editor to refine the data displayed in the histogram. Filters can be saved and applied to other visualizations.
2. **Save Visualization:** Click the 'Save' button, provide a name for your histogram, and save it.

### Step 4: Add Visualization to Dashboard

1. **Navigate to Dashboard:** Go to the 'Dashboard' tab.
2. **Create or Edit Dashboard:** Create a new dashboard or edit an existing one.
3. **Add Visualization:** Click on 'Add' and select your saved histogram to add it to the dashboard.

## Tutorial: Creating a Line Graph

Creating a line graph follows similar steps to creating a histogram. Here’s a brief overview:

1. **Create New Visualization:** Click on 'Create new visualization' and select 'Line' from the list of available visualization types.
2. **Configure Line Graph:** 
   - **X-Axis:** Choose 'Date Histogram' and select the 'Date' field.
   - **Y-Axis:** Choose 'Average,' 'Sum,' or 'Count' and select the relevant field.
3. **Apply Filters and Save:** Apply any necessary filters, then save your line graph.
4. **Add to Dashboard:** Add the saved line graph to your dashboard following the steps mentioned above.

## How Filters Work Inside the Editor

Filters allow you to narrow down the data displayed in your visualizations. Within the editor, you can:

1. **Add Filters:** Click on 'Add Filter' to specify the criteria for filtering data.
2. **Edit Filters:** Modify existing filters by clicking on them and changing the criteria.
3. **Save Filters:** Filters applied in the editor can be saved along with the visualization, ensuring consistency when the visualization is added to a dashboard.

## Summary

Visualizations in OpenSearch are powerful tools for data analysis. By understanding the various types of visualizations available, how to create them, and how to apply filters, you can effectively explore and interpret your data.

[Back to Home](Home)
