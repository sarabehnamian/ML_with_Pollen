# Neotoma Pollen Data Analysis - Scandinavia Focus

## Overview
This repository contains the roadmap and tools for analyzing Neotoma pollen data with a focus on Scandinavian records for machine learning applications in paleoclimatology.



## Phase 1: Data Preparation and Scandinavian Filtering

### Step 1.1: Define Scandinavian Geographic Boundaries
```python
# Scandinavian bounding box (approximate)
SCANDINAVIA_BOUNDS = {
    'lat_min': 55.0,    # Southern Denmark
    'lat_max': 71.5,    # Northern Norway
    'lon_min': 4.0,     # Western Norway
    'lon_max': 31.0     # Eastern Finland
}

# Alternative: Use country-specific filtering
SCANDINAVIAN_COUNTRIES = ['Norway', 'Sweden', 'Denmark', 'Finland', 'Iceland']
```

### Step 1.2: Load and Examine Data Structure
- Check data quality and completeness
- Document any data anomalies

### Step 1.3: Geographic Filtering
- Filter records within Scandinavian coordinates
- Create visualization of site locations
- Export filtered dataset: `scandinavian_pollen.xlsx`

---

## Phase 2: Data Quality Control and Filtering

### Step 2.1: Remove Records with Missing Critical Data
```python
# Filter criteria:
# 1. Must have latitude and longitude
# 2. Must have age_BP (dating information)
# 3. Must have valid taxon names
# 4. Must have count values

required_columns = ['latitude', 'longitude', 'age_BP', 'taxon', 'count']
```

### Step 2.2: Age Range Filtering
- Decide on temporal scope (e.g., last 15,000 years for Holocene + Late Glacial)
- Filter records within chosen age range (intervals)
- Document age distribution

### Step 2.3: Taxonomic Cleaning
- Standardize taxon names (handle synonyms, spelling variations)
- Remove non-pollen taxa if focusing only on pollen
- Group related taxa if appropriate (e.g., Pinus species → Pinus (Pinus subg. Strobus, Pinus subg. Pinus, Pinus undiff., or Pinus whatever → Pinus, I mean we only consider them at genus level (In the biological classification hierarchy, Genus is a taxonomic rank that groups closely related species, and it is itself grouped within a Family, which is a higher rank. So, the order from broad to specific is Family > Genus > Species. For example, the domestic cat, Felis catus, belongs to the genus Felis, which is part of the Felidae family.)))

### Step 2.4: Site Quality Assessment
- Identify sites with sufficient temporal coverage
- Remove sites with too few samples or poor chronological control
- Export clean dataset: `scandinavian_pollen_clean.txt`

---

## Phase 3: Exploratory Data Analysis

### Step 3.1: Site Distribution Analysis
```python
# Generate:
# - Map of all Scandinavian sites
# - Site density by region
# - Temporal coverage by site
# - Number of samples per site
```

### Step 3.2: Taxonomic Diversity Analysis
```python
# Analyze:
# - Total number of unique taxa
# - Most common taxa across all sites
# - Taxa frequency distribution
# - Geographic distribution of key taxa
# - Temporal ranges of taxa
```

### Step 3.3: Temporal Coverage Analysis
```python
# Examine:
# - Age distribution of all samples
# - Temporal resolution (sample spacing)
# - Time periods with best coverage
# - Gaps in temporal record
```

### Step 3.4: Data Completeness Assessment
```python
# Calculate:
# - Samples per site statistics
# - Taxa per sample statistics
# - Missing data patterns
# - Site-level completeness scores
```

---

## Phase 4: Statistical Analysis

### Step 4.1: Basic Descriptive Statistics
- Summary statistics for pollen counts
- Pollen accumulation rates if available
- Regional vs. local pollen signals

### Step 4.2: Temporal Trend Analysis
```python
# Analyze trends over time:
# - Major taxa abundance through time
# - Vegetation composition changes
# - Regional differences in timing of changes
# - Correlation with known climate events
```
```


## Phase 5: Machine Learning Applications

### Step 5.1: Data Preparation for ML
```python
# Prepare datasets:
# 1. Feature matrix (taxa abundances)
# 2. Target variables (age, climate proxies, vegetation zones)
# 3. Handle class imbalance
# 4. Split into train/validation/test sets
```

### Step 5.2: Potential ML Applications

#### A. Age Prediction Models
- **Objective**: Predict sample age from pollen composition
- **Models**: Random Forest, Gradient Boosting, Neural Networks
- **Evaluation**: MAE, RMSE for age predictions

#### B. Vegetation Classification
- **Objective**: Classify samples into vegetation types/biomes
- **Models**: SVM, Random Forest, Deep Learning
- **Evaluation**: Accuracy, F1-score, confusion matrices

#### C. Climate Reconstruction
- **Objective**: Predict paleoclimate variables from pollen
- **Models**: Multiple Linear Regression, Random Forest, Neural Networks
- **Note**: Requires modern climate calibration data

#### D. Anomaly Detection
- **Objective**: Identify unusual pollen assemblages
- **Models**: Isolation Forest, One-Class SVM, Autoencoders
- **Applications**: Detect human impact, climate extremes

### Step 5.3: Feature Engineering
```python
# Create relevant features:
# - Pollen ratios (e.g., AP/NAP - Arboreal/Non-Arboreal Pollen)
# - Diversity indices
# - Temporal derivatives (rate of change)
# - Spatial features (distance to coast, elevation)
# - Lagged features (previous time steps) I picked these from some papers, maybe you dont need them. I put them here just in case.
```

### Step 5.4: Model Development and Validation
- Cross-validation strategies for temporal/spatial data
- Hyperparameter tuning
- Model interpretation (feature importance, SHAP values)
- Ensemble methods

---

## Phase 6: Results and Validation

### Step 6.1: Model Evaluation
- Performance metrics appropriate for each task
- Comparison with existing paleoclimate reconstructions
- Uncertainty quantification
- Sensitivity analysis

### Step 6.2: Visualization and Interpretation
- Time series plots of predictions
- Maps of predicted climate/vegetation
- Feature importance plots
- Model uncertainty maps

### Step 6.3: Validation Against Independent Data
- Compare with other paleoclimate proxies
- Validate against known climate events
- Cross-reference with archaeological/historical records

---

## Key Code Templates

### Geographic Filtering
```python
def filter_scandinavia(df, bounds=SCANDINAVIA_BOUNDS):
    """Filter pollen data to Scandinavian region"""
    mask = (
        (df['latitude'].between(bounds['lat_min'], bounds['lat_max'])) &
        (df['longitude'].between(bounds['lon_min'], bounds['lon_max']))
    )
    return df[mask].copy()
```

### Data Quality Filtering
```python
def quality_filter(df):
    """Remove records with missing critical data"""
    # Remove missing coordinates and age
    mask = (
        df['latitude'].notna() & 
        df['longitude'].notna() & 
        df['age_BP'].notna() &
        df['taxon'].notna() &
        df['count'].notna() &
        (df['count'] >= 0)  # Non-negative counts
    )
    return df[mask].copy()
```

### Site Statistics
```python
def site_statistics(df):
    """Calculate statistics by site"""
    return df.groupby(['site_name', 'latitude', 'longitude']).agg({
        'sample_id': 'nunique',
        'age_BP': ['min', 'max', 'count'],
        'taxon': 'nunique',
        'count': 'sum'
    }).round(2)
```

### H3 Hexagon Visualization Template
```python
import h3
import folium
import pandas as pd
import numpy as np
from folium.plugins import HeatMap

def create_h3_hexagon_map(df, value_column='count', resolution=4):
    """
    Create hexagon visualization using H3 for spatial gradients
    
    Parameters:
    df: DataFrame with 'latitude', 'longitude', and value columns
    value_column: Column to aggregate and visualize
    resolution: H3 resolution (3-7 recommended for regional analysis)
    """
    
    # Convert lat/lon to H3 hexagons
    df['h3'] = df.apply(lambda row: h3.geo_to_h3(row['latitude'], row['longitude'], resolution), axis=1)
    
    # Aggregate values by hexagon
    hex_data = df.groupby('h3').agg({
        value_column: ['sum', 'mean', 'count'],
        'latitude': 'mean',
        'longitude': 'mean'
    }).round(2)
    hex_data.columns = ['total_value', 'mean_value', 'sample_count', 'center_lat', 'center_lon']
    hex_data = hex_data.reset_index()
    
    # Create base map
    center_lat = df['latitude'].mean()
    center_lon = df['longitude'].mean()
    m = folium.Map(location=[center_lat, center_lon], zoom_start=5)
    
    # Add hexagons to map
    for _, row in hex_data.iterrows():
        # Get hexagon boundary
        hex_boundary = h3.h3_to_geo_boundary(row['h3'], geo_json=True)
        
        # Color based on value (you can customize this)
        color_intensity = min(row['mean_value'] / hex_data['mean_value'].max(), 1.0)
        color = f'rgba(255, {int(255 * (1 - color_intensity))}, 0, 0.7)'
        
        # Add hexagon
        folium.GeoJson(
            {
                "type": "Polygon",
                "coordinates": [hex_boundary]
            },
            style_function=lambda x, color=color: {
                'fillColor': color,
                'color': 'black',
                'weight': 1,
                'fillOpacity': 0.7,
            },
            popup=f"Samples: {row['sample_count']}<br>Mean {value_column}: {row['mean_value']}"
        ).add_to(m)
    
    return m, hex_data

# Usage example:
# map_viz, hex_summary = create_h3_hexagon_map(scandinavian_data, 'count', resolution=4)
# map_viz.save('scandinavian_pollen_hexmap.html')
```

### Alternative: Simple Hexbin Visualization
```python
import matplotlib.pyplot as plt
import matplotlib.patches as patches
from matplotlib.collections import PatchCollection

def create_hexbin_gradient_map(df, value_column='count', gridsize=20):
    """
    Create hexbin plot with gradient colors for spatial visualization
    """
    fig, ax = plt.subplots(1, 1, figsize=(12, 10))
    
    # Create hexbin plot
    hb = ax.hexbin(df['longitude'], df['latitude'], C=df[value_column], 
                   gridsize=gridsize, cmap='YlOrRd', mincnt=1)
    
    # Add colorbar
    cb = plt.colorbar(hb, ax=ax)
    cb.set_label(f'Mean {value_column}')
    
    # Customize map
    ax.set_xlabel('Longitude')
    ax.set_ylabel('Latitude')
    ax.set_title(f'Scandinavian Pollen Sites - {value_column} Distribution')
    
    # Add country boundaries (optional, requires cartopy or similar)
    # ax.coastlines()
    
    plt.tight_layout()
    return fig, ax

# Usage:
# fig, ax = create_hexbin_gradient_map(scandinavian_data, 'count')
# plt.savefig('pollen_hexbin_map.png', dpi=300, bbox_inches='tight')
```

---

## Expected Outcomes

1. **Clean Scandinavian pollen dataset** ready for analysis
2. **Comprehensive statistical analysis** of Scandinavian vegetation history
3. **Machine learning models** for:
   - Age prediction from pollen assemblages
   - Vegetation type classification
   - Climate reconstruction (if calibration data available)
4. **Visualizations and maps** showing spatiotemporal patterns
5. **Technical report** with methodology and results