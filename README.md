Spatiotemporal Linear Trend Analysis in Google Earth Engine

This repository contains a fully automated Google Earth Engine (GEE) workflow for detecting long-term temporal trends (2016–2021) across multiple environmental and socioeconomic indicators. All datasets are consistently masked using a custom ROI (e.g., Oil Palm Plantation Mask) and analyzed through pixel-wise linear regression.

Datasets Used
Indicator	Product Name	Collection ID	Resolution	Variable
Population Density	WorldPop Global Project	WorldPop/GP/100m/pop	100 m	population
Nighttime Light	VIIRS Stray Light Corrected Radiance	NOAA/VIIRS/DNB/MONTHLY_V1/VCMSLCFG	~500 m	avg_rad
Aerosol Optical Depth	MODIS AOD (MCD19A2)	MODIS/061/MCD19A2_GRANULES	1 km	Optical_Depth_047
Land Surface Temperature	MODIS LST Daytime	MODIS/061/MOD11A1	1 km	LST_Day_1km
Methodology Overview

Each dataset follows the same processing pipeline:

Apply ROI Mask → Retain only pixels within the Palm area.

Derive Main Index (PI) → Convert raw band to analysis-ready variable.

Attach Time Metadata → Add system:time_start as a band.

Temporal Regression → Use ee.Reducer.linearFit() to compute slope.

Output Interpretation

The script visualizes trend slopes (scale band) for each indicator:

Layer Name	Description
TC WP	Population growth/decline trend
TC NL	Nighttime luminosity intensity change
TC AOD	Aerosol loading trend
TC LST	Surface temperature warming/cooling

Color Scale (Diverging Palette):

["0409f1","02e3f1","3cf104","f1f1f1","ebf100","f13a00","b60505"]

Color Group	Meaning
Blue	Strong negative trend
White	Stable / No significant change
Yellow → Red	Strong positive trend
How to Run

Open https://code.earthengine.google.com/

Create a new script and paste the contents of main.js.

Define your Palm mask (as geometry or raster).

Click Run and toggle layers in the Layers Panel.

Suggested Citation

"This work utilizes Google Earth Engine and data sourced from WorldPop, NOAA VIIRS, and NASA MODIS products."
