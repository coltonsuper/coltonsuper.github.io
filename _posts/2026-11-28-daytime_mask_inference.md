---
format: post
title: first daytime mask inference
date: 2026-11-28
---
first inference on goes 18 data utilizing the v6 daytime cloudmask. this is bad. not sure whats going on, maybe i am applying the mask wrong? the big ambiguous orange blob is showing up in the output video and i am not sure why. i think the problem is either a result of the training or user error. also there is an error that is causing an inference only in a small region on the domain. 

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/wdF7MgGHRZY"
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
python3 ~/goflow_pacific/prepare_goflow_input.py \
  --indir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes \
  --mask-dir /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/cloudmask \
  --output /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_input_20241003_20241012.nc \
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
  --input /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_input_20241003_20241012.nc \
  --model-file ./lgt_unet16_1_3_0.2cs.pth \
  --output /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_predictions_20241003_20241012.nc \
  --frame-stride 72 \
  --output-step 1
```

5. make video
```bash
python3 -u make_videos/make_goes_prediction_video.py \
  /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_predictions_20241003_20241012.nc \
  --source /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_input_20241003_20241012.nc \
  --output /project/pi_nicholas_pizzo_uri_edu/colton_goflow/goes/goflow_predictions_20241003_20241012.mp4 \
  --encoder auto \
  --fps 4 \
  --plot-stride 4 \
  --quiver-stride 48
```
