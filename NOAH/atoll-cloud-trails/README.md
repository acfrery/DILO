# Atoll cloud trails

Setup:

-`make_sites.py`: Builds site list with location, satellite, time period, and size group.

-`04_neighbor_flags.py`: For each atoll and each of 36 wind directions, flag whether other land falls in its boxes, also works out fetch per direcition and generates ghost atolls from fixed random seed. 

-`site_prep.py`: Preps each site, wind alighned boxes for all 36 wind directions, the 25km circles, landmasks, and drop flags. Builds the scene table instructing which satellite images to use and when.

-`cloudtrail_boxes.py`: Defines the box shapes and positions relative to the wind. 

Inputs:

-`05_era5_timeseries.py`: Downloads hourly ERA5 weather at each site from the copernicus data store (10m wind, temperature, dewpoint, sea temperature, pressure.)

-`goes_export.py`: Reaches GOES-17/18 images in Google Earth Engine (collections, time filters, satellite positions)

-`ee_slots.py`: Exports per-scene box cloud counts from Earth Engine, one task per batch of sites per month. It can list the tasks it should have made and resume an interrupted submission. 

Inputs:

-`05_era5_timeseries.py`: downloads hourly ERA5 weather at each site from the Copernicus data store (10 m wind, temperature, dewpoint, sea temperature, pressure).

-`goes_export.py`: reaches GOES-17/18 imagery in Google Earth Engine (collections, time filters, satellite positions).

-`ee_slots.py`: exports per-scene box cloud counts from Earth Engine, one task per batch of sites per month. It can list the tasks it should have made and resume an interrupted submission.

-`ee_boxes.py`: shared Earth Engine helpers: the common pixel grid and checking or waiting on export tasks.

-`parse_slots.py`: turns the Earth Engine export files into one clean table of scenes per site.

Core maths:

-`cloudtrail_index.py`: Main file that defines lots of values going foward, reads pixel values, handles sun and glint geometry, holds the cloud mask and the Johnston Bermuda classifier, computes box cloud fractions, and calculates the trail index with bootstrap intervals.

-`numpy_boxes.py`: the reference box counts on a pixel grid (pixels, valid pixels, cloudy pixels per region) and the naming of cloud-mask settings.

Validation:

-`07_bermuda_reproduction.py`: reproduces the published Bermuda cloud-trail climatology as the first check that the method works (Figure S1).

-`07b_bermuda_diagnostics.py`: Bermuda checks: reversed and rotated winds, and year-to-year variation.

-`ee_calibration.py`: exports matched GOES and Sentinel-2 pixels for calibrating the cloud mask.

-`09_calibrate.py`: picks the cloud-mask thresholds against Sentinel-2 and writes `calibration.json`.

Analysis:

-`08_trail_index.py`: loads the scene tables, applies the keep rules, and computes each site's trail index and its rank against the ghosts.

-`10_phaseD.py`: pilot analysis: the pilot check, the noise model, the fast logistic regression used for the fetch test, and the power simulation.

-`11_phaseE.py`: the main analysis: trail-maker count and test, the size-threshold fit, both fetch-versus-area models, robustness checks, the downwind profile, detection ranges, and Figures 1–5. With it also runs the replication tests on the other five years.

-`fig6_by_year.py`: Figure 6, the share of atolls above each year's ghost threshold.


