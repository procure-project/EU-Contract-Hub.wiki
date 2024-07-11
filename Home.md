# EU Contract Hub Wiki

Welcome to the EU Contract Hub Wiki! This tool is based on OpenSearch and is designed to help healthcare experts analyze data on public procurement contracts. This wiki will guide you through the graphical interface and key features of the tool.

## Table of Contents


1. [Dashboards Tab](Dashboards)
2. [Discover Tab](Discover-Tab)
3. [Filters](Filters)
4. [Query Language and Common Queries](Query-Language-and-Common-Queries)
5. [Tenants](Tenants)
6. [Visualizations](Visualizations)

# EU Contract Hub Quickstart Guide

## 1. Access EU Contract Hub
Visit [EU Contract Hub](https://procure.linkeddata.es/). It will ask for your authentication credentials. Afterwards, a prompt is displayed to select tenants.
![Tenant Selection Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/raw/main/img/wiki/tenant_selection.png)
## 2. Tenants
Tenants are user sessions. The global tenant is the one containing already created dashboards and visualizations - select the global tenant. If you need to change tenants after this point, access the user options on the top right and select "switch tenants".

## 3. Homepage
You will be brought to the homepage. On the top right, a menu on user options can be opened. Here you can change tenants in case you did not select the global one and reset your password. Please change the given password first.
![User Menu Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/blob/main/img/wiki/user_selection.png)

## 4. Main Menu
After doing so we can access the main menu on the top left:
![Main Menu Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/blob/main/img/wiki/main_menu.png)

## 5. Main Tabs
In this menu we can select two main tabs:

### 5.1. Dashboards
This tab will allow you to select one of the two available dashboards. If no dashboards are displayed you are likely in the private tenant (see section 2).
![Dashboard Menu Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/blob/main/img/wiki/dashboards_menu.png)

- **ProCure Spot Dashboard**: Provides data referring to procurement contracts.
- **Statistics Dashboard**: Contains statistics regarding demographics, economy, and healthcare within member states.

After selecting any of the two, the dashboard will be displayed. The matrix questions are displayed with an index, and visualizations are ordered according to it.
![Dashboard Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/blob/main/img/wiki/dashboard.png)

#### Advanced Options
Filters on the data displayed appear on the top bar, they will update dynamically all visualizations. They can be added explicitly or when interacting with visualizations. For example, an area can be selected on a graph, the equivalent range will be added as a new filter on the top.

A search bar is also available. This enables a wide array of queries (the language is DQL). For example:
- **Country: AT** – This will only display contracts from Austria.
- **Title: health** – This will only display contracts with “health” on their title.
- **“COVID-19”** – This will search on all fields (no field has been specified) for exactly the sentence within quotes.

### 5.2. Discover
This tab will allow you to inspect the individual contracts. The filter and search bars are also available with the same functionality. On the left, the available fields of the data are displayed. On the right, the query results. Each contract can be enlarged on the magnifying glass icon.
![Discover Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/blob/main/img/wiki/discover.png)

By selecting the plus icon on a subset of fields, the displayed contracts will adopt the form of a table, and only the displayed attributes will appear. This will allow us to select the columns and arrange them or sort them.
![Discover Table Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/blob/main/img/wiki/discover_table.png)

## 6. Advanced Options (Custom Dashboard Creation)
Finally, there is a possibility to create custom visualizations, though the process is more involved. For this, you may switch to the private tenant, where edit permissions are enabled. There, the previous dashboards are not available. To start editing visualizations, an index pattern must be created first. We will detail this process more in the future but in essence:

1. An index pattern must be created (Dashboards Management -> Index Patterns). The index names to select are “procure” (for contracts) or “oecd-eurostat” (for statistics). After creating one, you may proceed to create visualizations (In the Visualize tab) and dashboards. A selection of visualizations is natively available, they involve selecting the index pattern created and then the x-field and y-fields in a user interface. Remember to save it before exiting (both the visualization and the dashboard).


![Index Pattern Creation Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/raw/main/img/wiki/index_pattern.png)

*Index Pattern Creation*

---

![Visualizations Menu Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/raw/main/img/wiki/visualizations.png)

*Visualizations Menu*

---

![Graph Types Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/raw/main/img/wiki/graph_types.png)

*Graph Types*

---

![Visualization Creation Screenshot](https://github.com/alvarodelser/EU-Contract-Hub/raw/main/img/wiki/visualization_creation.png)

*Visualization Creation*

