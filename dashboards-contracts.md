# Contract Dashboard

## Overview

The Contract Dashboard provides insights into how European public procurement is managed, focusing on the regulations, procedures, and techniques used. This dashboard helps you understand the different ways contracts are classified and awarded across the EU.

Key areas covered include:
*   **Contract Nature**: Distinguishing between Works, Supplies, and Services contracts.
*   **Procurement Routes**: Analyzing how procurement activities are organized (e.g., direct, centralized, joint).
*   **Procurement Procedures**: Examining the legal methods used for awarding contracts (e.g., open, restricted, negotiated).
*   **Procurement Techniques**: Exploring specific tools and methods used in procurement (e.g., framework agreements, electronic auctions).

### Use Case: Analyzing High-Value Service Contracts

> **Scenario**: As a procurement analyst, you want to understand the common routes, procedures, and techniques used specifically for high-value service contracts across the EU.
>
> **Step-by-step guide**:
>
> 1.  **Filter for Service Contracts**
>     *   Use the filter panel to select 'Services' under the 'Contract Nature' category.
>     *   Apply the filter.
>     *   *Tip*: Check the 'Contract Nature Distribution' donut chart – it should now only show the 'Services' segment, confirming your filter.
> 2.  **Filter by Value & Analyze Routes**
>     *   Add a second filter using the filter panel: Select the contract 'Value' field, choose 'is between', and set a lower bound (e.g., 1,000,000 EUR) leaving the upper bound empty.
>     *   Apply this filter.
> 3.  **Analyze Procedures**
>     *   Look at the 'Procurement Procedure Distribution' plots.
>     *   Identify the dominant procedures (e.g., Open, Restricted, Negotiated) used for contracts matching your filters (high-value services).
> 4.  **Analyze Techniques**
>     *   View the 'Procurement Technique Analysis' plots.
>     *   Note which techniques (e.g., Framework Agreements, E-auctions) are frequently employed for these specific contracts.
> 5.  **Compare with Overall Trends**
>     *   *Tip*: To compare these findings against all contracts, consider opening a second browser window with the dashboard without applying filters for a side-by-side view.
>
> **Outcome**: You can profile the typical methods (routes, procedures, techniques) used for high-value service contracts, comparing them against broader procurement patterns if desired.

## Visualization Components

### 1. Contract Nature Distribution

This section shows the breakdown of contracts based on their nature, as defined by Directive 2014/24/EU:
*   **Works**: Contracts for construction or civil engineering projects.
*   **Supplies**: Contracts for the purchase, lease, or rental of products.
*   **Services**: Contracts for various services, excluding Works and Supplies.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Donut chart showing the distribution of contracts by nature (Works, Supplies, Services)</small> | <small>`Segment Size`: Contract volume/value<br>`Color`: Contract nature</small> | <small>`Hover`: Shows details<br>`Center Click`: Toggles volume/value</small> | |

### 2. Procurement Route Analysis

This section analyzes the different methods used to organize procurement activities:
*   **Direct Procurement**: Authorities purchase directly.
*   **Centralized Procurement**: Managed centrally (national, regional, or unspecified level).
*   **Joint Procurement**: Collaboration within a member state.
*   **Cross-Country Procurement**: Collaboration across multiple EU countries.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Stacked bar plots showing procurement route distribution by volume and value</small> | `X`: Contract volume/value<br>`Color`: Route type</small> | <small>`Hover`: Shows details<br>`Click`: Filters dashboard<br>| <small>Separate plots provided for volume and value analysis</small> |

### 3. Procurement Procedure Distribution

This section examines the legal methods used to award public contracts:
*   **Open Procedure**: Allows any interested party to submit a tender.
*   **Restricted Procedure**: Only pre-selected candidates are invited to tender.
*   **Negotiated Procedures**: Involve negotiation with candidates (with or without prior publication).
*   **Competitive Dialogue**: Used for complex contracts involving dialogue with participants.
*   **Innovation Partnership**: For developing and purchasing innovative solutions.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Comparative bar plots showing procurement procedure distribution by volume and value</small> | `X`: Contract volume/value<br>`Color`: Procedure category</small> | <small>`Hover`: Shows details<br>`Click`: Filters dashboard<br>| <small>Separate plots provided for volume and value analysis</small> |

### 4. Procurement Technique Analysis

This section explores specific tools and techniques used in procurement processes:
*   **Framework Agreement**: Pre-agreed terms for future contracts.
*   **Dynamic Purchasing Systems (DPS)**: Allows suppliers to join an ongoing procurement system.
*   **Electronic Auction**: Real-time electronic bidding for awarding contracts.
*   **Electronic Catalogue**: Using electronic listings for procurement.
*   **Centralized/Joint/Cross-Border Activities**: Various collaborative purchasing methods.

| Description | Encoding | Interactivity | Notes |
|-------------|----------|----------------|-------|
| <small>Comparative charts showing procurement technique distribution by volume and value</small> | `Y`: Contract volume/value<br>`Color`: Technique category</small> |  | <small>Separate plots provided for volume and value analysis</small> |

## Related Resources

*   [Procurement Procedures Guide](procurement-procedures)
*   [Procurement Techniques Guide](procurement-techniques)
*   [Data Fields Reference](technical-fields)
