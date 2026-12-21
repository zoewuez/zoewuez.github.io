FLUX.1-dev, lambda_1 = 0.90, prompt "Teddy bear and ornamental duck sitting on a wooden deck" (COCO_val2014_000000453009).
steer/seedS.png and tsr/seedS.png share seed S, so STEER's target replica and TSR start from the same initial noise
(initial_noise in steer_sampling.py); STEER: M = 4 x 29 steps, TSR: 116 steps, matched NFE; SDE sampler.
Chosen for colour diversity: STEER's bows are brown, blue plaid, blue and red (and a yellow duck); TSR's are all red.
Source: images_sde_secant/flux_lam0p90/{steer,tsr}_seed{0,50,100,200}/ on netscratch.
