## Overviews
- 2019 [The State of Deepfakes 2019](https://github.com/liyinnbw/deepfake-detector/blob/master/literature/Deeptrace-the-State-of-Deepfakes-2019.pdf)
- 2019 [Deep Learning for Deepfakes Creation and Detection: A Survey](https://arxiv.org/pdf/1909.11573.pdf) great survey on current deepfake techniques and detection methods
- 2020 [Media Forensics and DeepFakes: an overview](https://arxiv.org/pdf/2001.06564.pdf) survey on media forensics with a focus on deepfake
- 2020 [DeepFake Detection: Current Challenges and Next Steps](https://arxiv.org/pdf/2003.09234.pdf)

## Faking
- 2014 [GAN](https://papers.nips.cc/paper/5423-generative-adversarial-nets.pdf) NOTE: GAN will improve fake quality but is not must-have. The key architecture for generating deepfake is the Deepfake Autoencoder (DFAE) structure.
- 2016 [Face2Face: Real-Time Face Capture and Reenactment of RGB Videos](https://ieeexplore.ieee.org/document/7780631) real-time face reenactment
- 2017 [Synthesizing obama: learning lip sync from audio](https://grail.cs.washington.edu/projects/AudioToObama/siggraph17_obama.pdf) generate obama speaking video from audio (needs to generate 3D face of the subject, a lot of manual work in masking)
- 2017 [Deepfakes/faceswap](https://github.com/deepfakes/faceswap) face swap, source mimic target expression, superceeded by DeepFaceLab
- 2017 [On Face Segmentation, Face Swapping, and Face Perception](https://arxiv.org/pdf/1704.06729.pdf) face swap, poor result
- 2018 [StyleGAN](https://arxiv.org/pdf/1812.04948.pdf) image generation as a style transfer (not limited to face)
- 2019 [StyleGAN2](https://arxiv.org/pdf/1912.04958.pdf) improved image quality
- 2019 [FSGAN](https://arxiv.org/pdf/1908.05932.pdf) face swap and face reenactment
- 2019 [FaceShifter](https://arxiv.org/pdf/1912.13457.pdf) face swap that handles occlusion
- 2019 [First Order Motion Model for Image Animation](https://aliaksandrsiarohin.github.io/first-order-model-website/) Another type of deepfake which animates a single image using a video
- 2020 [DeepFaceLab](https://arxiv.org/pdf/2005.05535.pdf) similar to Deepfakes/faceswap, better quality, handles occlusion and bad lighting. claimed to be hard to detect even with frequency domain analysis (Fig.7 in the paper).

## Detecting
### Single-frame Facial Landmarks Analysis
- 2018 [In ictu oculi: exposing AI created fake videos by detecting eye blinking](https://www.cs.albany.edu/~lsw/papers/wifs18.pdf) No longer useful, deepfakes can now blink.
- 2018 [Exposing Deep Fakes Using Inconsistent Head Poses](https://arxiv.org/pdf/1811.00661.pdf) Inconsistent fake face landmark location when head pose changes
- 2018 [Detecting GAN-generated Imagery using Color Cues](https://arxiv.org/pdf/1812.08247.pdf) Fake image has limited frequency of saturated pixels (due to GAN normalization) and different RGB weights than produced by camera.
- 2019 [Exposing DeepFake Videos By Detecting Face Warping Artifacts](https://openaccess.thecvf.com/content_CVPRW_2019/papers/Media%20Forensics/Li_Exposing_DeepFake_Videos_By_Detecting_Face_Warping_Artifacts_CVPRW_2019_paper.pdf)
- 2019 [Exploiting Visual Artifacts to Expose Deepfakes and Face Manipulations](https://ieeexplore.ieee.org/document/8638330) missing reflections and missing details in the eye and teeth
- 2020 [Forensics and Analysis of Deepfake Videos](https://ieeexplore.ieee.org/document/9078989) detect fake at the mouth region

### Single-frame Signal Analysis
> WARNING: May not work for video frame because video frame is highly compressed
- 2018 [Learning to Detect Fake Face Images in the Wild](https://arxiv.org/pdf/1809.08754.pdf) Contrastive loss, fake region visualization
- 2018 [Detection of deep network generated images using disparities in color components](https://arxiv.org/pdf/1808.07276.pdf) artifacts in non-RGB color space
- 2018 [Detection of deepfake video manipulation](https://www.researchgate.net/publication/329814168_Detection_of_Deepfake_Video_Manipulation) photo response non uniformity (PRNU) analysis
- 2020 [Effective and fast deepfake detection method based on Haar wavelet transform](https://ieeexplore.ieee.org/abstract/document/9142077) blur inconsistencies
- 2020 [Preliminary Forensics Analysis of DeepFake Images](https://arxiv.org/pdf/2004.12626.pdf) detection using fourier transformation
- [Error Level Analysis](https://fotoforensics.com/tutorial-ela.php) A technique used to detect modification associated with inconsistent JPEG compression levels

### Single-frame Direct Deep Learning
> WARNING: Detector neural net can be fooled, see these [paper1](https://arxiv.org/pdf/2003.10596.pdf) [paper2](https://arxiv.org/pdf/2002.12749.pdf)
- 2020 [HcDFDNet - A lightweight real-time AI based Facial Forgery Detector for Compressed Videos](https://www.researchgate.net/profile/Parag_Dutta5/publication/342260269_HcDFDNet_-A_lightweight_real-time_AI_based_Facial_Forgery_Detector_for_Compressed_Videos/links/5eeb0b7b458515814a675d02/HcDFDNet-A-lightweight-real-time-AI-based-Facial-Forgery-Detector-for-Compressed-Videos.pdf)
- 2018 [MesoNet: a Compact Facial Video Forgery Detection Network](https://ieeexplore.ieee.org/abstract/document/8630761)
- 2015 [Deep learning for steganalysis via convolutional neural networks](https://www.semanticscholar.org/paper/Deep-learning-for-steganalysis-via-convolutional-Qian-Dong/f7100e9fd9b87c7d8cff9fea986254afadb392ea)
- 2016 [A deep learning approach to universal image manipulation detection using a new convolutional layer](https://misl.ece.drexel.edu/wp-content/uploads/2017/07/Bayar_IHMMSec_2016.pdf)
- 2017 [Automated face swapping and its detection](https://ieeexplore.ieee.org/document/8124497) use old machine learning models like MLP, SVM
- 2017 [Recapture Image Forensics Based on Laplacian Convolutional Neural Networks](https://www.researchgate.net/publication/313787341_Recapture_Image_Forensics_Based_on_Laplacian_Convolutional_Neural_Networks) used Laplacian Convolutional Neural Network
- 2018 [Mesonet: a compact facial video forgery detection network](https://arxiv.org/pdf/1809.00888.pdf) use a standard image neural net 
- 2018 [Capsuleforensics: Using capsule networks to detect forged images and videos](https://arxiv.org/pdf/1810.11215.pdf) used capsule network

### Cross-frame Analysis
- 2018 [Deepfake video detection using recurrent neural networks](https://ieeexplore.ieee.org/document/8639163) uses CNN+LSTM
- 2019 [Recurrent convolutional strategies for face manipulation detection in videos](https://arxiv.org/pdf/1905.00582.pdf) uses recurrent convolutional network (RCN)
- 2020 [Interpretable Deepfake Detection via Dynamic Prototypes](https://arxiv.org/pdf/2006.15473.pdf)
- 2020 [Deepfake detection using spatiotemporal convolutional networks](https://arxiv.org/pdf/2006.14749.pdf)
- 2020 [Exploiting prediction error inconsistencies through LSTM-based classifiers to detect deepfake videos](https://dl.acm.org/doi/abs/10.1145/3369412.3395070)

### Behaviour Analysis
- 2019 [Protecting World Leaders Against Deep Fakes](https://openaccess.thecvf.com/content_CVPRW_2019/papers/Media%20Forensics/Agarwal_Protecting_World_Leaders_Against_Deep_Fakes_CVPRW_2019_paper.pdf) facial expression, speaking pattern analysis, but only for that person

### Statistical
> WARNING: May not work for video frame because video frame is highly compressed
- 2019 [Limits of Deepfake Detection: A Robust Estimation Viewpoint](https://arxiv.org/pdf/1905.03493.pdf) hypothesis testing, also points out the high resolution image is harder to fake.

### Origin Tracing
- 2019 [Combating deepfake videos using blockchain and smart contracts](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8668407) use block chain to trace video origin

### Others
- [Deepface Online Detector](https://sensity.ai/about/) A cloud solution with API (formerly Deeptrace)

## Datasets
- 2019 [FaceForensics++](https://arxiv.org/pdf/1901.08971.pdf) Google's dataset
- 2020 [Deep Fake Detection Challenge (DFDC)](https://arxiv.org/pdf/2006.07397.pdf) Facebook's dataset, the largest so far
- 2020 [DeeperForensics-1.0](https://liming-jiang.com/projects/DrF1/DrF1.html) Another recent larget dataset