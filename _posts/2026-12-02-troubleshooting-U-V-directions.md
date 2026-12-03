---
format: post
title: troubleshooting nonphysical directions of u + v
date: 2026-12-02
---

the current goflow outputs show unphysical directions of u and v, i have gone through multiple troubleshooting steps to find the issue, and none have completly fixed the issue.

## large-halo test
the initial goflow inference script used a 64-pixel halo, so it was increased to a 160-pixel halo - no improvement.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/RpjIWgtHW8A"
    title="enlarged halo region test"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allowfullscreen>
  </iframe>
</div> 

## updated temporal frequency
originally using a frame every 12 hours, this test upped the frequency to once an hour. this reduced the northward bias, but made it eastward - some improvement?

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/kmc1194RrV8"
    title="increased temporal frequency test"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allowfullscreen>
  </iframe>
</div> 

## cloudmask
originally, the mask was being applied to the post inference. this update masks the band 14 pixels pre inference with the new temporal frequency

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/59WEwdbsjS0"
    title="cloudmask preinference test"
    style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"
    allowfullscreen>
  </iframe>
</div>

## conclusions
i am not sure what the next steps to test are. i belive that the model may need to be retrained to a more goes specific grid and maybe that will help? also the magnitude of the velocities is ~physical showing typical results of:

- goflow median speed: `0.20–0.22 m s⁻¹`
- roms median eastward velocity: `-0.375 m s⁻¹`
- goflow median eastward velocity: `+0.107 m s⁻¹`
- roms velocities directed westward: `83.3%`
- goflow velocities directed westward: `11.2%`