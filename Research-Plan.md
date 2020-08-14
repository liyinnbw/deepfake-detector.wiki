## Scope our problem

Which subproblem to focus on?
```
Digital Forensic / Media Forensic
|__ Audio Fake
|__ Visual Fake
    |__ Video Fake
        |__ Deep Fake
            |__ By fake region:
                |__ head
                |__ face
                |__ mouth
                |__ ...
            |__ By fake methods:
                |__ DFAE
                |__ StyleGAN
                |__ FSGAN
                |__ ...
            |__ By fake quality:
                |__ low effort low quality
                |__ high effort high quality
```

## Possible approaches
- Single-frame Analysis
  - Facial Landmarks Analysis (might be most invariant to technology change)
  - Signal Analysis (vulnerable to video compression but worth trying)
  - Direct Deep Learning (vulnerable to perturbation attack)
- Cross-frame Analysis
  - Usually means using recurrent neural net
- Behaviour Analysis (highly customised to individual) 
- Statistical
- Origin Tracing (not interesting)
- Multi method

## Potential Chanllenges
- How to measure detector performance?
- Model generalization (For the facebook deepfake challenge, top team in public test dataset achieved 82.56% precision, but top team in private test dataset achieved only 65.18 precision)
- Multi-face issues (more than 1 face in the video, 1 face is faked, the other is not, etc.)
- Augmentation & Distraction methods used for training worth experimentation
- We might have to ignore fake audio, because the public datasets contain very little fake audio
- If auto generated fake video is further post processed with careful photoshopping to obvious defects, our detection method may not be able to spot fake. This challenge is related to the level of fakeness we discussed earlier. In our research we might need to constraint the level of fakeness we can robustly detect.
- Explainable AI 

## Timeline

## Deliverable

