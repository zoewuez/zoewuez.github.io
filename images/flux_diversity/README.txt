FLUX.1-dev, lam=0.95, 116 NFE. Same 5 seeds (0,50,100,150,200) per method. STEER = lowest-temperature replica of M=4.
Colour diversity: mean pairwise JS divergence of CIELAB a*b* histograms across the 5 seeds (JS), and mean pairwise distance of mean a*b* colour (ab).
Search: diffusers/scripts/find_flux_color_diversity.py over prompts 0-1999 (those with cached per-image CLIP in all runs).

0532_family_green_sofa: "A father, daughter and infant sitting on a green sofa." (COCO_val2014_000000364745.png)
  CLIP  TSR 29.32  STEER 30.30  (+0.98, STEER ahead on 4/5 seeds)
  JS    TSR 0.054  STEER 0.306
  ab    TSR 1.6  STEER 11.7

1069_chili_cheese_dog: "A chili cheese dog sitting next to chili cheese fries." (COCO_val2014_000000214853.png)
  CLIP  TSR 30.26  STEER 30.66  (+0.41, STEER ahead on 4/5 seeds)
  JS    TSR 0.078  STEER 0.288
  ab    TSR 5.9  STEER 22.0

0345_spaghetti_broccoli_pop: "A plate with spaghetti and broccoli and can of pop" (COCO_val2014_000000465552.png)
  CLIP  TSR 34.54  STEER 35.88  (+1.34, STEER ahead on 5/5 seeds)
  JS    TSR 0.073  STEER 0.226
  ab    TSR 2.8  STEER 18.9
