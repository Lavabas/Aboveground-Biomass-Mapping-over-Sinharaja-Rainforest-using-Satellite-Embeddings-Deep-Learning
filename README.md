# Aboveground Biomass Mapping over Sinharaja Rainforest using Satellite Embeddings & Deep Learning
## Overview
Tropical rainforests play a critical role in the global carbon cycle, biodiversity conservation, and climate regulation. Aboveground biomass (AGB) is a key indicator of forest carbon storage, ecosystem health, and structural complexity. However, accurate and spatially continuous biomass estimation remains challenging in dense tropical forests due to limited field measurements, difficult terrain, and persistent cloud cover.

This project presents a remote sensing–based deep learning framework to estimate and map aboveground biomass over the Sinharaja Rainforest, Sri Lanka, a UNESCO World Heritage Site and one of the country’s most ecologically significant forest ecosystems. By integrating spaceborne LiDAR-derived biomass estimates from GEDI with high-dimensional Satellite Embedding features, the analysis demonstrates how modern Earth Observation (EO) data and machine learning can be combined to overcome data scarcity and scaling limitations.

The GEDI Level-4B biomass product provides physically grounded, LiDAR-based biomass estimates sampled along the International Space Station’s orbit. While highly accurate, GEDI observations are spatially sparse. To overcome this limitation, this study leverages Google Satellite Embeddings, which encode rich spectral, spatial, and temporal information learned from multi-sensor satellite imagery. These embeddings act as powerful proxy variables capturing vegetation structure, canopy density, and landscape patterns relevant to biomass distribution.

A deep neural network regression model is trained to learn the relationship between satellite embeddings (predictors) and GEDI biomass (target). Once trained, the model is applied across the entire region of interest, producing a wall-to-wall biomass map for the Sinharaja Rainforest. This approach enables spatial generalization beyond the sparse GEDI footprints while retaining a strong physical basis through LiDAR supervision.

Such analyses are particularly important for tropical regions like Sri Lanka, where ground-based forest inventories are limited, and timely biomass information is essential for:
 - carbon accounting and climate reporting,
 - REDD+ and nature-based solutions,
 - forest conservation and management,
 - biodiversity and ecosystem monitoring.

## Study Area
- Region: Sinharaja Rainforest, Sri Lanka
- ROI: User-defined custom polygon drawn interactively using geemap
- Ecosystem: Tropical evergreen rainforest (UNESCO World Heritage Site)

### Figure 1: Vegetation Index Map - Vegetation index map illustrating the spatial variation in vegetation density across the study area, used as an indicator for identifying forested regions.
<img width="591" height="432" alt="image" src="https://github.com/user-attachments/assets/b4a7c94c-d8b4-418d-b4f8-670c21391987" />

### Figure 2: Forest Cover Classification Map - Forest cover classification map distinguishing forested and non-forested areas based on remotely sensed data.
<img width="575" height="432" alt="image" src="https://github.com/user-attachments/assets/4d9783b1-e9ae-4a9c-97cd-14f4d928597a" />

### Figure 3: Forest Masked Map - Forest-masked map showing only areas classified as forest, extracted for focused spatial and statistical analysis.
<img width="575" height="432" alt="image" src="https://github.com/user-attachments/assets/c2341225-6bb9-43e1-b359-ba3562f9770e" />

### Figure 4: Forest Area Distribution Map - Spatial distribution of forest cover within the study area, highlighting the extent and pattern of forested land.
<img width="576" height="432" alt="image" src="https://github.com/user-attachments/assets/74a87c02-7612-4d00-9100-0c16c3d16f69" />


## Datasets Used
| Dataset              | Source                                 | Description                                          |
| -------------------- | -------------------------------------- | ---------------------------------------------------- |
| GEDI L4B Biomass     | `LARSE/GEDI/GEDI04_B_002`              | Mean Aboveground Biomass Density (Mg/ha)             |
| Satellite Embeddings | `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL` | Learned EO representations from multi-sensor imagery |

## Tools & Libraries
1. Google Earth Engine
2. geemap
3. xee
4. xarray
5. NumPy
6. scikit-learn
7.TensorFlow / Keras
8. Python

## Notes & Important Considerations
1. Reference Data Limitations: GEDI biomass estimates, while accurate, are spatially discontinuous. Model predictions represent learned relationships rather than direct LiDAR measurements.
2. No Field Calibration: This analysis does not incorporate in-situ field plot data. Results should be interpreted as regional-scale biomass patterns, not plot-level truth.
3. Embedding-based Learning: Satellite Embeddings are abstract, learned representations and do not correspond directly to physical spectral bands. Their strength lies in capturing complex, non-linear landscape information.
4. Prediction Artefacts: Negative biomass predictions produced by the neural network were corrected by clipping values to zero to ensure physical realism.
5. Spatial Resolution: The final biomass maps are constrained by the resolution of the satellite embeddings and GEDI data, making them suitable for landscape-level and policy-oriented analyses.
6. Reproducibility: Results may vary depending on ROI definition, time period selection, and random initialization of the neural network.
