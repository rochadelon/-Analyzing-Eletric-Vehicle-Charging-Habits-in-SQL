# EV Charging Stations Analysis
<img width="1024" height="1024" alt="generated-image (4)" src="https://github.com/user-attachments/assets/bc9c3e18-7a4c-46ff-911f-cc060a095c41" />

## Project Overview

This project analyzes residential electric vehicle (EV) charging behavior in apartment buildings to help building managers better understand their tenants' charging habits. As EV adoption increases, understanding usage patterns of shared charging stations becomes crucial for optimizing resource allocation and tenant satisfaction.

## Dataset

The analysis uses a PostgreSQL database containing residential EV charging session data with the following key information:

### charging_sessions Table

| Column | Description | Data Type |
|--------|-------------|-----------|
| `garage_id` | Identifier for the garage/building | VARCHAR |
| `user_id` | Identifier for the individual user | VARCHAR |
| `user_type` | Indicates whether the station is 'Shared' or 'Private' | VARCHAR |
| `start_plugin` | Date and time the session started | DATETIME |
| `start_plugin_hour` | Hour (in military time) that the session started | NUMERIC |
| `end_plugout` | Date and time the session ended | DATETIME |
| `end_plugout_hour` | Hour (in military time) that the session ended | NUMERIC |
| `duration_hours` | Length of the session, in hours | NUMERIC |
| `el_kwh` | Amount of electricity used (in Kilowatt hours) | NUMERIC |
| `month_plugin` | Month that the session started | VARCHAR |
| `weekdays_plugin` | Day of the week that the session started | VARCHAR |

## Analysis Focus

The project includes SQL queries to examine:

1. **Unique Users Per Garage**: Analysis of shared charging station usage across different buildings
2. **Popular Charging Times**: Identification of peak hours and days for shared station usage
3. **Long Duration Users**: Analysis of users with extended charging sessions (>10 hours average)

## Key Insights

The analysis aims to provide apartment building managers with actionable insights about:
- Peak usage times for better resource planning
- User behavior patterns for shared vs private stations
- Building-specific usage trends
- Extended charging session patterns

## Technical Implementation

- **Database**: PostgreSQL
- **Language**: SQL
- **Environment**: Jupyter Notebook with DataCamp workspace integration
- **Analysis Type**: Descriptive analytics focused on usage patterns

## Data Source

Data is sourced from Kaggle under CC BY 4.0 license: [Residential EV Charging from Apartment Buildings](https://www.kaggle.com/datasets/anshtanwar/residential-ev-chargingfrom-apartment-buildings)

## Usage

This notebook demonstrates SQL query techniques for:
- Aggregating user data across multiple dimensions
- Filtering and grouping charging session data
- Creating analytical views for business insights
- Time-based pattern analysis

The queries focus specifically on shared charging stations to address the core business need of understanding competition for limited charging resources in apartment buildings.
