---
layout: post
title: working through cloudmask
date: 2026-11-25
---

in the cloudmask repo, following the goes-16 south greenland ex.

## 1. ingest (cpu)
no need to run ingest_goes.py, as the clouds.py downloader already prosseces the data to run the mask.

## 2. daytime mask (cpu)
running the V6 daytime mask on every frame and producing a 4 panel test figure.
run the mask with:
```bash
python scripts/run_mask.py --satellite goes18 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask --start 20241003_0000 --end 20241012_2350 --night-mask operational --workers 16
```

to verify the mask, run plot_mask_goes.py:
```bash
python3 scripts/plot_mask_goes.py --satellite goes18 --frame /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goes18_20241003_2000.nc --extent -170 -110 -5 15 --max-view-zenith 80 --out /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/plots/goes18_20241003_2000.png
```

this will produce a four panel figure to check one hour.

![Four-panel cloud mask test]({{ '/assets/images/cloudmask_4panel_test.png' | relative_url }})


## 3. stage night-model training patches (cpu) 
stages the required frames to train the night mask u-net
```bash
python3 scripts/stage_night_patches.py --satellite goes18 --month 202410 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/patches_v7 --patch-size 256 --max-view-zenith 80 --limit 8 8 
```

## 4. train the night u-net (gpu)
script not yet uploaded. need to continue from here. data is staged and preped for training though.