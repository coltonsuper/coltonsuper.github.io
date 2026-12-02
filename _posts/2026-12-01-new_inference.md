---
format: post
title: found the issue
date: 2026-12-01
---

i found the error that caused the inference to only be the small band, but the velocities are still not physical. not quite sure whats going on. 

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/sMTJrGJSTCk"
    title="daytime mask inference 1"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allowfullscreen>
  </iframe>
</div> 

## pipeline
1. request interactive cpu node
```bash
srun -p uri-cpu -t 08:00:00 -c 8 --mem=32G --pty /bin/bash
```

2. prep goes data for inference
```bash
python3 -u prepare_goflow_input.py \
  --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes \
  --mask-dir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask \
  --output /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_input_20241003_20241012_fixed.nc \
  --start 20241003_0000 \
  --end 20241012_2350
  ```
  once done, exit the interactive node

3. hop on interactive gpu node
```bash
srun -p gpu -w gypsum-gpu171 -t 02:00:00 --gpus=1 -c 8 --mem=48G --pty /bin/bash
```

4. run inference
```bash
python3 -u infer_goes_whole_domain.py \
  --input /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_input_20241003_20241012_fixed.nc \
  --model-file ./lgt_unet16_1_3_0.2cs.pth \
  --output /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_predictions_20241003_20241012_fixed.nc \
  --frame-stride 72 \
  --output-step 1
  ```

  5. make video
```bash
python3 -u make_goes_prediction_video.py \
  /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_predictions_20241003_20241012_fixed.nc \
  --source /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_input_20241003_20241012_fixed.nc \
  --output /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_predictions_20241003_20241012_fixed.mp4 \
  --encoder auto \
  --fps 4
  ```