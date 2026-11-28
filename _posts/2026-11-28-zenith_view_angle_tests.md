---
layout: post
title: zenith view angle tests
date: 2026-11-28
---

i am trying to figure out the best zenith view angle to eliminate the big ambiguous orange blob in the figure below (zenith = 80)

![Four-panel cloud mask test]({{ '/assets/images/cloudmask_4panel_test.png' | relative_url }})


## zenith = 70
```bash
python3 scripts/plot_mask_goes.py --satellite goes18 --frame /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goes18_20241003_2000.nc --extent -170 -110 -5 15 --max-view-zenith 70 --out /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/plots/goes18_20241003_2000_z70.png
```
![Four-panel cloud mask test]({{ '/assets/images/zenith=70.png' | relative_url }})

## zenith = 60
```bash
python3 scripts/plot_mask_goes.py --satellite goes18 --frame /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goes18_20241003_2000.nc --extent -170 -110 -5 15 --max-view-zenith 60 --out /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/plots/goes18_20241003_2000_z60.png
```
![Four-panel cloud mask test]({{ '/assets/images/zenith=60.png' | relative_url }})

## zenith = 50
```bash
python3 scripts/plot_mask_goes.py --satellite goes18 --frame /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goes18_20241003_2000.nc --extent -170 -110 -5 15 --max-view-zenith 50 --out /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/plots/goes18_20241003_2000_z50.png
```
![Four-panel cloud mask test]({{ '/assets/images/zenith=50.png' | relative_url }})

## zenith = 40
```bash
python3 scripts/plot_mask_goes.py --satellite goes18 --frame /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goes18_20241003_2000.nc --extent -170 -110 -5 15 --max-view-zenith 40 --out /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/plots/goes18_20241003_2000_z40.png
```
![Four-panel cloud mask test]({{ '/assets/images/zenith=40.png' | relative_url }})

## conclusion
based on these tests, adjusting the zenith viewing angle does not have any impact on the ambiguous region on the test plot. however, if the angle goes below ~50, then the not tested region increases.