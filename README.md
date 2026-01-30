# GEOG5415M
Final assessment  of GEOG5414M

Introduction and Background：

Crime is a persistent challenge to urban safety and community well-being in the UK. The link between socio-economic hardship and criminal activity has been thoroughly researched in the field of urban geography. As a major urban area in the UK, Leeds has a highly diverse socio-economic landscape, with both wealthy suburban areas and regions of high deprivation.

Open crime data is accessible to the public, yet raw statistical figures often fail to reflect the actual spatial distribution of crime clusters. It is also vital to understand whether criminal activity is driven by underlying social factors such as income deprivation. This understanding is key to shifting urban crime management from reactive law enforcement to proactive social intervention.

This project uses open data to connect raw statistics with practical and applicable insights. By visualizing the relationship between the Index of Multiple Deprivation (IMD) and crime frequency, the analysis aims to deliver public benefits. It supports local policymakers and community partners in identifying key areas that need targeted resource allocation, providing a factual basis for decision-making.


Aim：

The core objective of this study is to explore the spatial and statistical correlations between socio-economic deprivation and criminal activity in Leeds. The specific research objectives are as follows:

1.Visualize the spatial distribution characteristics of criminal incidents across all Lower Layer Super Output Areas (LSOAs) in Leeds over the past 24 months, and identify key crime hotspots.

2.Examine the correlation between socio-economic deprivation and the frequency of reported criminal incidents.

3.Further explore the factors contributing to criminal activity by using spatial and non-spatial visualization outcomes.

Data resource

Crime Data：This study downloaded all crime records that occurred in West Yorkshire from December 2023 to November 2025 from the UK’s official police data open platform. The data is categorised by month and documents information including the time, location, postcode and type of each crime incident. We filtered the downloaded data to extract only the records marked with "Leeds" as the place of occurrence and removed all other entries, before merging the 24 monthly CSV tables into a single consolidated table for analysis and documentation.

https://data.police.uk/data/

IMD：The Index of Multiple Deprivation (IMD) is an official UK composite indicator for measuring the relative deprivation level of communities, encompassing seven domains:

Income: Proportion of low-income households. Employment: Proportion of the population involuntarily excluded from the labour market. Health: Risk of premature death and the degree of impaired quality of life. Education: Level of skill deficiency. Crime: Risk of personal victimisation. Barriers to Housing: Housing affordability. Living Environment: Quality of both indoor and outdoor environments. Application in this study: Served as independent variables. IMD Scores are used to conduct Ordinary Least Squares and Geographically Weighted Regression analyses, exploring how relevant factors exert an impact on crime.

https://www.gov.uk/government/statistics/english-indices-of-deprivation-2019

LSOA Boundaries (2011)：This forms the backbone for mapping and data linkage. Acting as a bridge, it connects the crime point data and IMD table data via the LSOA Code(e.g., E01011234).

https://geoportal.statistics.gov.uk/

Data Visualisation

These visualizations are designed for local policymakers and city councillors in Leeds, with the core goal of providing clear references through appropriate visual forms to support decision-making.

For spatial visualization, we use a graded heatmap to help policymakers quickly identify geographic crime hotspots—pinpointing these clustered crime areas is key to targeted resource allocation, such as deploying police patrols or providing community support. We chose red because it intuitively signals "danger" to decision-makers. Since crime data is highly unevenly distributed, with extremely high crime numbers in the city centre, a standard classification method would leave most other areas of the map almost blank; the quantile classification method, however, makes local crime hotspots in residential areas clearly visible.

For non-spatial visualization, we use a scatter plot with a trend line to provide statistical evidence for the relationship between deprivation and crime. This allows policymakers to determine whether poverty drives crime, thus justifying investment in social initiatives. We use the Overall Index of Multiple Deprivation (IMD) score for the analysis because it fully reflects regional deprivation. Deprivation is a complex issue involving health, housing, education and other aspects, not just income. The overall score helps leaders clearly understand the cumulative impact of these factors on community safety.
