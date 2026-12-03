---
format: post
title: cloudmask min_glint_angle tests
date: 2026-12-03
---

python3 scripts/plot_mask_goes.py --satellite goes18 --frame /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goes18_20241003_2000.nc --extent -170 -110 -5 15 --max-view-zenith 80 --out /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/plots/

from previous tests, the zenith angle does not influnce the big orange ambigious blob, so i am now trying the min_glint_angle, but i am keeping the zenith to the default 80º

## 40º (default)
i dont know why i didnt make this sooner, but this is a video of the masked band 14 bt. you can see the blob travel across the domain at the same time each day so it is 100% glint from the sun

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/PeeJm6YALrw"
    title="increased temporal frequency test"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allowfullscreen>
  </iframe>
</div> 

## 45º test
![Four-panel cloud mask test]({{ '/assets/images/4-5-test.png' | relative_url }})
```bash
python scripts/run_mask.py --satellite goes18 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask --start 20241003_0000 --end 20241003_2350 --night-mask operational --workers 16 --min-glint-angle 45 --overwrite
```

## 50º test
![Four-panel cloud mask test]({{ '/assets/images/50-test.png' | relative_url }})
```bash
python scripts/run_mask.py --satellite goes18 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask --start 20241003_0000 --end 20241003_2350 --night-mask operational --workers 16 --min-glint-angle 50 --overwrite
```


## 55º test
![Four-panel cloud mask test]({{ '/assets/images/55-test.png' | relative_url }})
```bash
python scripts/run_mask.py --satellite goes18 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask --start 20241003_0000 --end 20241003_2350 --night-mask operational --workers 16 --min-glint-angle 55 --overwrite
```

## 60º test
![Four-panel cloud mask test]({{ '/assets/images/sixty_test.png' | relative_url }})
```bash
python scripts/run_mask.py --satellite goes18 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask --start 20241003_0000 --end 20241003_2350 --night-mask operational --workers 16 --min-glint-angle 60 --overwrite
```

## 20º test
![Four-panel cloud mask test]({{ '/assets/images/20-test.png' | relative_url }})
```bash
python scripts/run_mask.py --satellite goes18 --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes --outdir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask --start 20241003_0000 --end 20241003_2350 --night-mask operational --workers 16 --min-glint-angle 20 --overwrite
```

## conclusion
adjusting the min-glint 