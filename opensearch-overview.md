# OpenSearch Overview

## What is OpenSearch?
OpenSearch is the powerful search and analytics engine that powers the EU Contract Hub. This open-source technology enables you to search through millions of procurement documents quickly and efficiently.

At its core, OpenSearch excels at indexing large volumes of structured and unstructured data, making it ideal for handling the complex procurement information from across the EU. It combines full-text search capabilities with advanced analytics tools to help you discover valuable insights from procurement data.

The platform's distributed architecture ensures reliable performance even when dealing with the entire EU procurement dataset, allowing for real-time search and analysis.

> **In Practice**: When you search for "medical equipment" in the EU Contract Hub, OpenSearch rapidly scans through millions of procurement documents, returning relevant results in milliseconds while maintaining the context of your search.

## Role in EU Contract Hub
OpenSearch serves as the technological foundation of the EU Contract Hub, providing the search, analytics, and visualization capabilities that make procurement data accessible and actionable.

### Data Management
OpenSearch manages the EU Contract Hub's procurement data through four key functions:

* **Indexing**: Processes and organizes all procurement notices for efficient retrieval
* **Storage**: Maintains a distributed, resilient repository of all procurement documents
* **Real-time Updates**: Continuously incorporates new procurement notices as they're published

> **Example**: When new healthcare contracts are published across the EU, they are automatically indexed in OpenSearch and become searchable within minutes, with full support for text in any EU language.

### Key Features

1. **Search and Discovery**
   * Full-text search across all procurement documents
   * Field-specific queries (e.g., search only in contract titles or CPV codes)
   * Faceted search to refine results by country, value, or procedure type
   * Semantic matching to find relevant documents even with different terminology

   For detailed information on search capabilities, see the [Dashboard Query Language Guide](opensearch-dql).

2. **Data Visualization**
   * Interactive dashboards showing procurement trends
   * Custom charts and graphs for data analysis
   * Geospatial visualizations of procurement activity
   * Time-series analysis of contracting patterns

   Learn more about visualization options in the [Visualization Guide](opensearch-visualizations).

3. **Query and Analysis**
   * Powerful query language for precise data retrieval
   * Advanced filtering options to narrow search results
   * Aggregation capabilities for statistical analysis
   * Complex boolean logic for sophisticated queries

   Explore the query capabilities in the [Dashboard Query Language Guide](opensearch-dql).

4. **Data Structure**
   * Flexible document schema adapted to procurement data
   * Optimized field types for different data categories
   * Nested structures for handling complex procurement relationships
   * Comprehensive mapping of procurement field types

   For details on how data is structured, see the [Field Types Guide](opensearch-field-types).

## Architecture Overview

### Deployment Model
The EU Contract Hub operates on a streamlined architecture optimized for procurement data analysis:

* **Single-Node Deployment**: The system uses a single OpenSearch node for data processing and storage
* **Dedicated Dashboard Node**: A separate node hosts OpenSearch Dashboards for visualization and user interface
* **Optimized Configuration**: Both nodes are configured specifically for procurement data analysis
* **Resource Allocation**: Computing resources are balanced between search performance and visualization needs

> **Technical Note**: This focused deployment model provides sufficient performance for the current user base while allowing for resource optimization. While not as robust as a multi-node cluster, it delivers excellent response times for typical procurement analysis workloads.

### Security Features
The EU Contract Hub implements a specific security model to balance accessibility with system protection:

* **Anonymous Access**: The platform is accessible without login credentials
* **Read-Only Permissions**: Anonymous users have read access to all procurement data
* **Visualization Interaction**: Users can interact with and modify existing visualizations
* **URL-Based Saving**: Custom views and filters can be saved and shared via URLs
* **Restriction on Dashboard Saving**: Users cannot permanently save custom dashboards to the server

> **URL Sharing**: When you create a custom view with specific filters and visualizations, share the URL with colleagues to give them access to the exact same view. The URL contains all configuration parameters.

## Performance and Reliability

### Optimization
The EU Contract Hub is optimized for procurement-specific search and analysis:

* **Query Performance**: Fast response times even for complex procurement searches
* **Resource Efficiency**: Optimal use of computing resources for data processing
* **Index Optimization**: Specialized configurations for procurement terminology

### Access Limitations
To ensure system stability and performance, certain restrictions are in place:

* **No Direct API Access**: The REST API is not publicly accessible for security reasons. However all our source data is available publicly at TED.
* **Limited Bulk Downloads**: Bulk data download capabilities are restricted due to the size of the dataset to prevent system overload.
* **Focused Use Cases**: The system is optimized for interactive analysis rather than data extraction

> **Note on Data Access**: The EU Contract Hub is designed primarily as an analysis and visualization tool. For programmatic access to bulk procurement data, please refer to the official TED data sources.

## Integration


## Additional Resources

For more detailed information on using OpenSearch features in the EU Contract Hub, please refer to these specialized guides:

* [Interactive Dashboard Guide](opensearch-interactive)
* [Visualization Guide](opensearch-visualizations)
* [Filter System Documentation](opensearch-filters)
* [Dashboard Query Language Reference](opensearch-dql)
* [Field Types Guide](opensearch-field-types)

You can also learn more about the underlying OpenSearch technology in the [official OpenSearch documentation](https://opensearch.org/docs/latest/).
