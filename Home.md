# Initial Research

## Understand the problem
- Types of face fake videos:
  - Face replacement (face swap, put another face on original face, but act like the original person)
  - Face reenactment (make the original face act like another face, but preserve the original person's identify) 
  
- Quality of fake videos:
  - Single, fine-tuned and high-impact fake video (low quantity, high quality, require special forensic analysis case by case, can't scale).
  - Mass-produced fake videos from popular softwares (high quantity, low quality, has common artifacts that may be detected with an automated solution, the solution needs to scale).
  
- Region of fake:
  - Mouth
  - Face
  - Head
  - Entire person

- Fake video requires multi-perspective analysis:
  - Video
  - Audio
  - Environment
  - Subject
  - Motion

- Measure effectiveness of detector
  - Benchmark it against [Facebook's DeepFake Dataset](https://www.kaggle.com/c/deepfake-detection-challenge)
  - In the long term, need to update model to accomodate new data & new technologies (need to make the solution easily extensible, probably do it like a security patch)
  - What performance measurement metrics to use? (May use the same metric used for Facebook's DeepFakes detection contest stated in this [paper](https://arxiv.org/pdf/2006.07397.pdf))

- Qunatify level of fakeness
  - How good is the fake quality? How to objectively quantify quality? May need an industry consensus.
  - How well does the detector perform against each fake quality?

## Existing Fake Technologies and Algorithms
- DeepFake algorithms:
  - Deepfake Autoencoder (DFAE, most common method, also the best quality. Used by DeepFaceLab and majority of fake vedios in Facebook's dataset)
  - [MM/NN face swap](https://link.springer.com/content/pdf/10.1007%2F978-3-642-33709-3_11.pdf) (Used in Facebook's public dataset. Works well with single image but is not smooth for video)
  - [The Neural Talking Heads](https://arxiv.org/pdf/1905.08233.pdf) (NTH, only used in Facebook's PRIVATE test data set not available to public, require good lighting. Faked eyes are similar looking)
  - [FSGAN](https://arxiv.org/pdf/1908.05932.pdf) (only used in Facebook's PRIVATE test data set not available to public, requires good lighting and face is a bit flat, works well for extreme head position)
  - [Modified StyleGAN](https://arxiv.org/pdf/1812.04948.pdf) (only used in Facebook's PRIVATE test data set not available to public. Worst performance, eyes looking in different directions, illumination problem)

- Preprocessing
  - Face tracking (to crop face from videos, we also need to know this to localize face in videos when detecting fake)
  - Face aligning (to align face angles, a normalization, produce better quality fake videos)
  
- Post processing
  - Image sharpening (used to make blury fake video sharper and hence more realistic)
  - Distractor: overlays various kinds of objects (including images, shapes, and text) onto a video
  - Augmenter: applies geometric and color transforms, frame rate changes, etc. onto a video

- Audio fake algorithms:
  - [TTS Skins voice conversion](https://arxiv.org/pdf/1904.08983.pdf)

## Rough Research Plan
1. Use Facebook's public dataset and train model to differentiate prestine & fake video
  - Most like we will focus on fake video generated using DFAE method (current Facebook's public dataset only contains videos generated with this method)
  - Need to reserve some actor for testing so that training never use them
  - Need to consider class imbalance in training (the dataset contains mostly fake video, so the model may tend to report fake more often)
2. Visualize the visual cues used to detect fake, and see whether it is plausible (know how your model makes decision rather than use it blindly)
3. Explore other possible fake-detection methods.
4. Combine multiple methods into a detection pipeline which can be extended in future.
5. Validate model with wild data, record its performance. Understand why it failed or succeeded. Improve. Iterate.

## Potential Chanllenges
- Model generalization (For the facebook deepfake challenge, top team in public test dataset achieved 82.56% precision, but top team in private test dataset achieved only 65.18 precision)
- Multi-face issues (more than 1 face in the video, 1 face is faked, the other is not, etc.)
- Augmentation & Distraction methods used for training worth experimentation
- It might be hard to detect fake audio, because the public dataset from Facebook contains very little fake audio. We may just focus on visual fake
- If auto generated fake video is further post processed with careful photoshopping to obvious defects, our detection method may not be able to spot fake. This challenge is related to the level of fakeness we discussed earlier. In our research we might need to constraint the level of fakeness we can robustly detect.

## Some Wild (Not proven) Ideas
- Some image filter (gray scale, contrast, etc.) may make it easier to spot defects. However, good neural net should automatically explore such features.
- Apart from single frame analysis, consistency analysis across all video frames might be another way to spot fake
- We may also treat the video fake problem as a single image fake problem. If any frame in the video is fake, the whole video is considered fake.
- Detect blending boundaries of face swap (where the fake face blends with the original face, the pixel at the border may contain artifacts)
- Motion divergence as suggeted in this [paper](https://arxiv.org/pdf/1912.02340.pdf)

## Useful Links
### [CVPR workshop website](https://sites.google.com/view/wmediaforensics2020)
- Outlined the major research topics in media forensics in 2020.

### Existing Benchmarking Datasets 
- [Facebook's DeepFake Dataset](https://www.kaggle.com/c/deepfake-detection-challenge): The largest dataset available so far and more data is being added to the dataset (currently 960/3500 actors are included in the dataset). The [paper](https://arxiv.org/pdf/2006.07397.pdf).
  - [QH team's techniques](https://www.kaggle.com/c/deepfake-detection-challenge/discussion/158506)
  
- [Google's DeepFake Dataset](https://ai.googleblog.com/2019/09/contributing-data-to-deepfake-detection.html): Smaller than Facebook's. The [paper](https://arxiv.org/pdf/1901.08971.pdf)
- There are some other datasets mentioned in page 2 of Facebook's [paper](https://arxiv.org/pdf/2006.07397.pdf).
- When using a dataset pay attention to:
  - How many different actors
  - Percentage of fake videos vs unmanipulated videos
  - How many models used and what models are used to produce fake videos 

- [FaceForenisc Dataset](http://www.niessnerlab.org/projects/roessler2019faceforensicspp.html)
  - [git](https://github.com/ondyari/FaceForensics/)
  - [paper](https://arxiv.org/pdf/1901.08971.pdf)
  - [benchmarks](http://kaldir.vc.in.tum.de/faceforensics_benchmark/)

- [Cross-ethnicity Face anti-spoofing Recognition](https://competitions.codalab.org/competitions/22151)
  - [paper](https://arxiv.org/pdf/1912.02340.pdf)
  - Utilizes motion divergence to detect fake
  - The dataset contains multi-modal information (2D + 3D)
  - The dataset also raises cross-ethnithity fake concerns

### [DeepFaceLab](https://github.com/iperov/DeepFaceLab)
- A popular software to create DeepFake videos.

### [Error Level Analysis](https://fotoforensics.com/tutorial-ela.php)
- A technique used to detect modification associated with inconsistent JPEG compression levels (not sure if it is useful for video analysis)

