![](images/cover.jpg)

![Cover: Deep Learning and Scientific Computing with R torch, The R Series, written by Sigrid Keydana, published by CRC Press, Taylor and Francis Group, Boca Raton, London, New York, CRC Press is an imprint of the Taylor and Francis Group, an informa business, a Chapman and Hall book.](images/cover.jpg)

# Chapman & Hall/CRCThe R Series

**Series Editors**

**John M. Chambers**, Department of Statistics, Stanford University, California, USA

**Torsten Hothorn**, Division of Biostatistics, University of Zurich, Switzerland

**Duncan Temple Lang**, Department of Statistics, University of California, Davis, USA

**Hadley Wickham**, RStudio, Boston, Massachusetts, USA

**Recently Published Titles**

**R for Conservation and Development Projects: A Primer for Practitioners**

*Nathan Whitmore*

**Using R for Bayesian Spatial and Spatio-Temporal Health Modeling**

*Andrew B. Lawson*

**Engineering Production-Grade Shiny Apps**

*Colin Fay, Sébastien Rochette, Vincent Guyader, and Cervan Girard*

**Javascript for R**

*John Coene*

**Advanced R Solutions**

*Malte Grosser, Henning Bumann, and Hadley Wickham*

**Event History Analysis with R, Second Edition**

*Göran Broström*

**Behavior Analysis with Machine Learning Using R**

*Enrique Garcia Ceja*

**Rasch Measurement Theory Analysis in R: Illustrations and Practical Guidance for Researchers and Practitioners**

*Stefanie Wind and Cheng Hua*

**Spatial Sampling with R**

*Dick R. Brus*

**Crime by the Numbers: A Criminologist's Guide to R**

*Jacob Kaplan*

**Analyzing US Census Data: Methods, Maps, and Models in R**

*Kyle Walker*

**ANOVA and Mixed Models: A Short Introduction Using R**

*Lukas Meier*

**Tidy Finance with R**

*Stefan Voigt, Patrick Weiss and Christoph Scheuch*

**Deep Learning and Scientific Computing with R torch**

*Sigrid Keydana*

**Model-Based Clustering, Classification, and Density Estimation Using mclust in R**

*Lucca Scrucca, Chris Fraley, T. Brendan Murphy, and Adrian E. Raftery*

**Spatial Data Science: With Applications in R**

Edzer Pebesma and Roger Bivand

For more information about this series, please visit: [https://www.crcpress.com/Chapman--HallCRC-The-R-Series/book-series/CRCTHERSER](https://www.crcpress.com/Chapman--HallCRC-The-R-Series/book-series/CRCTHERSER)

Designed cover image: [https://www.shutterstock.com/image-photo/eurasian-red-squirrel-sciurus-vulgaris-looking-2070311126](https://www.shutterstock.com/image-photo/eurasian-red-squirrel-sciurus-vulgaris-looking-2070311126)

First edition published 2023

by CRC Press

6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

and by CRC Press

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press is an imprint of Taylor & Francis Group, LLC*

© 2023 Sigrid Keydana

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged, please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](http://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*Trademark notice*: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

ISBN: 978-1-032-23138-9 (hbk)

ISBN: 978-1-032-23139-6 (pbk)

ISBN: 978-1-003-27592-3 (ebk)

DOI: [10.1201/9781003275923](https://doi.org/10.1201/9781003275923)

Typeset in Latin Modern font

by KnowledgeWorks Global Ltd.

*Publisher's note:* This book has been prepared from camera-ready copy provided by the authors.

# List of Figures

1.  [3.1  A 4x3x2 tensor](#chapter3.xhtml_fig3_1).

2.  [4.1  Hypothetical loss function (a paraboloid)](#chapter4.xhtml_fig4_1).

3.  [4.2  Example of a computational graph](#chapter4.xhtml_fig4_2).

4.  [5.1  Rosenbrock function](#chapter5.xhtml_fig5_1).

5.  [8.1  Steepest descent on an isotropic paraboloid, using different learning rates](#chapter8.xhtml_fig8_1).

6.  [8.2  Steepest descent on a non-isotropic paraboloid, using (minimally!) different learning rates](#chapter8.xhtml_fig8_2).

7.  [8.3  SGD with momentum (white), compared with vanilla SGD (gray)](#chapter8.xhtml_fig8_3).

8.  [8.4  Adagrad (white), compared with vanilla SGD (gray)](#chapter8.xhtml_fig8_4).

9.  [8.5  RMSProp (white), compared with vanilla SGD (gray)](#chapter8.xhtml_fig8_5).

10.  [8.6  Adam (white), compared with vanilla SGD (gray)](#chapter8.xhtml_fig8_6).

11.  [15.1 White square on black background](#chapter15.xhtml_fig15_1).

12.  [15.2 Gimp convolution matrix that detects the left edge](#chapter15.xhtml_fig15_2).

13.  [15.3 Gimp convolution matrix that detects the right edge](#chapter15.xhtml_fig15_3).

14.  [15.4 Gimp convolution matrix that detects the top edge](#chapter15.xhtml_fig15_4).

15.  [15.5 Gimp convolution matrix that detects the bottom edge](#chapter15.xhtml_fig15_5).

16.  [15.6 Input image, filter, and result as pixel values. Negative pixel values being impossible, −255 will end up as 0](#chapter15.xhtml_fig15_6).

17.  [15.7 Convolution, and the effect of padding. Copyright Dumoulin and Visin (2016), reproduced under MIT license](#chapter15.xhtml_fig15_7).

18.  [15.8 Convolution, and the effect of strides. Copyright Dumoulin and Visin (2016), reproduced under MIT license](#chapter15.xhtml_fig15_8).

19.  [15.9 Convolution, and the effect of dilation. Copyright Dumoulin and Visin (2016), reproduced under MIT license](#chapter15.xhtml_fig15_9).

20.  [15.10 Feature visualization on a subset of layers of GoogleNet. Figure from Olah, Mordvintsev, and Schubert (2017), reproduced under without modification](#chapter15.xhtml_fig15_10).

21.  [16.1 MNIST: The first thirty-two images in the test set](#chapter16.xhtml_fig16_1).

22.  [16.2 MNIST, with random rotations, translations, and flips](#chapter16.xhtml_fig16_2).

23.  [16.3 Mixing up MNIST, with mixing weights of 0.9](#chapter16.xhtml_fig16_3).

24.  [16.4 Mixing up MNIST, with mixing weights of 0.7](#chapter16.xhtml_fig16_4).

25.  [16.5 Mixing up MNIST, with mixing weights of 0.5](#chapter16.xhtml_fig16_5).

26.  [17.1 Output of luz's learning rate finder, run on MNIST](#chapter17.xhtml_fig17_1).

27.  [18.1 Learning rate finder, run on Tiny Imagenet. Convnet with dropout layers](#chapter18.xhtml_fig18_1).

28.  [18.2 Learning rate finder, run on Tiny Imagenet. Convnet with batchnorm layers](#chapter18.xhtml_fig18_2).

29.  [18.3 Learning rate finder, run on Tiny Imagenet. Convnet with transfer learning (ResNet)](#chapter18.xhtml_fig18_3).

30.  [19.1 U-Net architecture from Ronneberger, Fischer, and Brox (2015), reproduced with the principal author's permission](#chapter19.xhtml_fig19_1).

31.  [19.2 Transposed convolution. Copyright Dumoulin and Visin (2016), reproduced under MIT license](#chapter19.xhtml_fig19_2).

32.  [19.3 Learning rate finder, run on the Oxford Pet Dataset](#chapter19.xhtml_fig19_3).

33.  [19.4 Cats and dogs: Sample images and predicted segmentation masks](#chapter19.xhtml_fig19_4).

34.  [20.1 Losses and accuracies (training and validation, resp.) for binary heart disease classification](#chapter20.xhtml_fig20_1).

35.  [20.2 heart_disease$slope: PCA of embedding weights, biplot visualizing factor loadings](#chapter20.xhtml_fig20_2).

36.  [20.3 heart_disease$slope: PCA of embedding weights, locating the original input values in two-dimensional space](#chapter20.xhtml_fig20_3).

37.  [21.1 One year of electricity demand, decomposed into trend, seasonal components, and remainder](#chapter21.xhtml_fig21_1).

38.  [21.2 A single month of electricity demand, decomposed into trend, seasonal components, and remainder](#chapter21.xhtml_fig21_2).

39.  [21.3 Learning rate finder output for the one-step-ahead-forecast model](#chapter21.xhtml_fig21_3).

40.  [21.4 Fitting a one-step forecast model on vic_elec](#chapter21.xhtml_fig21_4).

41.  [21.5 One-step ahead forecast on the last month of test set](#chapter21.xhtml_fig21_5).

42.  [21.6 Learning rate finder output for multiple-step prediction](#chapter21.xhtml_fig21_6).

43.  [21.7 Fitting a multiple-step forecast model on vic_elec](#chapter21.xhtml_fig21_7).

44.  [21.8 A sample of week-long forecasts on the last month of test set](#chapter21.xhtml_fig21_8).

45.  [22.1 The spoken word “bird”, in time-domain representation](#chapter22.xhtml_fig22_1).

46.  [22.2 The spoken word “bird”, in frequency-domain representation](#chapter22.xhtml_fig22_2).

47.  [22.3 The spoken word “bird”: Spectrogram](#chapter22.xhtml_fig22_3).

48.  [22.4 Learning rate finder, run on the baseline model](#chapter22.xhtml_fig22_4).

49.  [22.5 Fitting the baseline model](#chapter22.xhtml_fig22_5).

50.  [22.6 Alluvial plot, illustrating which categories were confused most often](#chapter22.xhtml_fig22_6).

51.  [22.7 Mel filter bank with sixteen filters, as applied to 257 Fourier coefficients](#chapter22.xhtml_fig22_7).

52.  [22.8 Fourier and Mel coefficients, compared on one window of the “bird” spectrogram](#chapter22.xhtml_fig22_8).

53.  [22.9 Learning rate finder, run on the Mel-transform-enriched model](#chapter22.xhtml_fig22_9).

54.  [22.10 Fitting the Mel-transform-enriched model](#chapter22.xhtml_fig22_10).

55.  [22.11 Alluvial plot for the Mel-transform-enriched setup](#chapter22.xhtml_fig22_11)

56.  [22.12 Learning rate finder, run on the complex-spectrogram model](#chapter22.xhtml_fig22_12).

57.  [22.13 Fitting the complex-spectrogram model](#chapter22.xhtml_fig22_13).

58.  [22.14 Alluvial plot for the complex-spectrogram setup](#chapter22.xhtml_fig22_14).

59.  [24.1 Timing least-squares algorithms, by example](#chapter24.xhtml_fig24_1).

60.  [26.1 Pure cosine that accomplishes one revolution over the complete sample period (64 samples)](#chapter26.xhtml_fig26_1).

61.  [26.2 Real parts, imaginary parts, magnitudes, and phases of the Fourier coefficients, obtained on a pure cosine that performs a single revolution over the sampling period. Imaginary parts as well as phases are all zero](#chapter26.xhtml_fig26_2).

62.  [26.3 A pure cosine that performs four revolutions over the sampling period, and its DFT. Imaginary parts and phases are still are zero](#chapter26.xhtml_fig26_3).

63.  [26.4 A pure cosine that performs thirty-two revolutions over the sampling period, and its DFT. This is the highest frequency where, given sixty-four sample points, no aliasing will occur. Imaginary parts and phases still zero](#chapter26.xhtml_fig26_4).

64.  [26.5 Pure cosine with four revolutions over the sampling period, and doubled amplitude. Imaginary parts and phases still zero](#chapter26.xhtml_fig26_5).

65.  [26.6 Delaying a pure cosine wave by \mitpi/2 yields a pure sine wave. Now the real parts of all coefficients are zero; instead, non-zero imaginary values are appearing. The phase shift at those positions is \mitpi/2](#chapter26.xhtml_fig26_6).

66.  [26.7 Superposition of pure sinusoids, and its DFT](#chapter26.xhtml_fig26_7).

67.  [26.8 Spectrogram, created by sox resources/dial.wav -n spectrogram -m -l -w kaiser -o dial-spectrogram. png](#chapter26.xhtml_fig26_8).

68.  [26.9 Three consecutive ringtones, time domain representation](#chapter26.xhtml_fig26_9).

69.  [26.10 DFT of the ringtone signal, computed by means of torch_fft_fft(). Displayed are the magnitudes of frequencies below the Nyquist rate](#chapter26.xhtml_fig26_10).

70.  [26.11 DFT of the ringtone signal, using our hand-written code. Displayed are the magnitudes of frequencies below the Nyquist rate](#chapter26.xhtml_fig26_11).

71.  [26.12 Reconstruction of the time domain signal from the output of dft()](#chapter26.xhtml_fig26_12).

72.  [27.1 Benchmarking various FFT and DFT implementations (see text). Also includes torch_fft_fft() for reference](#chapter27.xhtml_fig27_1).

73.  [27.2 Exploring the effect of Just-in-Time Compilation (JIT) on the performance of fft_vec(), fft_matrix(), and torch_fft_fft()](#chapter27.xhtml_fig27_2).

74.  [28.1 A Morlet wavelet](#chapter28.xhtml_fig28_1).

75.  [28.2 Morlet wavelet: Effects of varying scale and analysis frequency](#chapter28.xhtml_fig28_2).

76.  [28.3 An example signal, consisting of a low-frequency and a high-frequency half](#chapter28.xhtml_fig28_3).

77.  [28.4 Wavelet Transform of the above two-part signal. Analysis frequency is 100 Hertz](#chapter28.xhtml_fig28_4).

78.  [28.5 Wavelet Transform of the above two-part signal, with K set to twenty instead of two](#chapter28.xhtml_fig28_5).

79.  [28.6 A signal, consisting of alternating, different-amplitude low-frequency and high-frequency halves](#chapter28.xhtml_fig28_6).

80.  [28.7 Wavelet Transform of the above alternating-frequency signal. Analysis frequency is 100 Hertz](#chapter28.xhtml_fig28_7).

81.  [28.8 Wavelet Transform of the above alternating-frequency signal. Analysis frequency is 200 Hertz](#chapter28.xhtml_fig28_8).

82.  [28.9 Wavelet diagram of the above alternating-frequency signal for K = 12\. Displaying magnitude as per default](#chapter28.xhtml_fig28_9).

83.  [28.10 Wavelet diagram of the above alternating-frequency signal for K = 12\. Displaying magnitude squared](#chapter28.xhtml_fig28_10).

84.  [28.11 Wavelet diagram of the above alternating-frequency signal for K = 12\. Displaying the square root of the magnitude](#chapter28.xhtml_fig28_11).

85.  [28.12 Wavelet diagram of the above alternating-frequency signal for K = 6](#chapter28.xhtml_fig28_12).

86.  [28.13 Wavelet diagram of the above alternating-frequency signal for K = 24](#chapter28.xhtml_fig28_13).

87.  [28.14 Wavelet diagram of the above alternating-frequency signal for K = 48](#chapter28.xhtml_fig28_14).

88.  [28.15 Chaffinch's song](#chapter28.xhtml_fig28_15).

89.  [28.16 Chaffinch's song, Fourier spectrum (excerpt)](#chapter28.xhtml_fig28_16).

90.  [28.17 Chaffinch's song, spectrogram](#chapter28.xhtml_fig28_17).

91.  [28.18 Chaffinch's song, wavelet diagram](#chapter28.xhtml_fig28_18).

# Preface

This is a book about torch, the R interface to PyTorch. PyTorch, as of this writing, is one of the major deep-learning and scientific-computing frameworks, widely used across industries and areas of research. With torch, you get to access its rich functionality directly from R, with no need to install, let alone learn, Python. Though still “young” as a project, torch already has a vibrant community of users and developers; the latter not just extending the core framework, but also, building on it in their own packages.

In this text, I'm attempting to attain three goals, corresponding to the book's three major sections.

The first is a thorough introduction to core torch: the basic structures without whom nothing would work. Even though, in future work, you'll likely go with higher-level syntactic constructs when possible, it is important to know what it is they take care of, and to have understood the core concepts. What's more, from a practical point of view, you just need to be “fluent” in torch to some degree, so you don't have to resort to “trial-and-error-programming” too often.

In the second section, basics explained, we proceed to explore various applications of deep learning, ranging from image recognition over time series and tabular data to audio classification. Here, too, the focus is on conceptual explanation. In addition, each chapter presents an approach you can use as a “template” for your own applications. Whenever adequate, I also try to point out the importance of incorporating domain knowledge, as opposed to the not-uncommon “big data, big models, big compute” approach.

The third section is special in that it highlights some of the non-deep-learning things you can do with torch: matrix computations (e.g., various ways of solving linear-regression problems), calculating the Discrete Fourier Transform, and wavelet analysis. Here, more than anywhere else, the conceptual approach is very important to me. Let me explain.

For one, I expect that in terms of educational background, my readers will vary quite a bit. With R being increasingly taught, and used, in the natural sciences, as well as other areas close to applied mathematics, there will be those who feel they can't benefit much from a conceptual (though formula-guided!) explanation of how, say, the Discrete Fourier Transform works. To others, however, much of this may be uncharted territory, never to be entered if all goes its normal way. This may hold, for example, for people with a humanist, not-traditionally-empirically-oriented background, such as literature, cultural studies, or the philologies. Of course, chances are that if you're among the latter, you may find my explanations, though concept-focused, still highly (or: too) mathematical. In that case, please rest assured that, to the understanding of these things (like many others worthwhile of understanding), it is a long way; but we have a life's time.

Secondly, even though deep learning has been “the” paradigm of the last decade, recent developments seem to indicate that interest in mathematical/domain-based foundations is (*again* – this being a recurring phenomenon) on the rise. (Consider, for example, the Geometric Deep Learning approach, systematically explained in Bronstein et al. (2021), and conceptually introduced in *Beyond alchemy: A first look at geometric deep learning*[¹](#preface.xhtml_pref1).) In the future, I assume that we'll likely see more and more “hybrid” approaches that integrate deep-learning techniques and domain knowledge. The Fourier Transform is not going away.

Last but not least, on this topic, let me make clear that, of course, all chapters have torch code. In case of the Fourier Transform, for example, you'll see not just the official way of doing this, using dedicated functionality, but also, various ways of coding the algorithm yourself – in a surprisingly small number of lines, and with highly impressive performance.

This, in a nutshell, is what to expect from the book. Before I close, there is one thing I absolutely need to say, all the more since even though I'd have liked to, I did not find occasion to address it much in the book, given the technicality of the content. In our societies, as adoption of machine/deep learning (“AI”) is growing, so are opportunities for misuse, by governments as well as private organizations. Often, harm may not even be intended; but still, outcomes can be catastrophic, especially for people belonging to minorities, or groups already at a disadvantage. Like that, even the inevitable, in most of today's political systems, drive to make profits results in, at the very least, societies imbued with highly questionable features (think: surveillance, and the “quantification of everything”); and most likely, in discrimination, unfairness, and severe harm. Here, I cannot do more than draw attention to this problem, point you to an introductory blog post that perhaps you'll find useful: *Starting to think about AI Fairness*[²](#preface.xhtml_pref2), and just ask you to, please, be actively aware of this problem in public life as well as your own work and applications.

Finally, let me end with saying thank you. There are far too many people to thank that I could ever be sure I haven't left anyone out; so instead I'll keep this short. I'm extremely grateful to my publisher, CRC Press (first and foremost, David Grubbs and Curtis Hill) for the extraordinarily pleasant interactions during all of the writing and editing phases. And *very* special thanks, for their support related to this book as well as their respective roles in the process, go to Daniel Falbel, the creator and maintainer of torch, who in-depth reviewed this book and helped me with many technical issues; Tracy Teal, my manager, who supported and encouraged me in every possible way; and Posit (formerly, RStudio), my employer, who lets me do things like this for a living.

Sigrid Keydana

# Author Biography

**Sigrid Keydana** is an Applied Researcher at Posit (formerly RStudio, PBC). She has a background in the humanities, psychology, and information technology, and is passionate about explaining complex matters in a concepts-first, comprehensible way.

# Part IGetting Familiar with Torch

# 1Overview

DOI: [10.1201/9781003275923-1](https://doi.org/10.1201/9781003275923-1)

This book has three sections. The second and third sections will explore various deep learning applications and essential scientific computation techniques, respectively. Before though, in this first part, we are going to learn about torch's basic building blocks: tensors, automatic differentiation, optimizers, and modules. I'd call this part “torch basics”, or, following a common template, “Getting started with torch”, were it not for a certain false impression this could create. These are basics, true, but basics in the sense of *foundations*: Having worked through the next chapters, you'll have solid conceptions about how torch works, and you'll have seen enough code to feel comfortable experimenting with the more involved examples encountered in later sections. In other words, you'll be, to some degree, *fluent* in torch.

In addition, you'll have coded a neural network from scratch – twice, even: One version will involve just raw tensors and their in-built capabilities, while the other will make use of dedicated torch structures that encapsulate, in an object-oriented way, functionality essential to neural network training. As a consequence, you'll be excellently equipped for [part two](#part2.xhtml), where we'll see how to apply deep learning to different tasks and domains.

# 2On torch, and How to Get It

DOI: [10.1201/9781003275923-2](https://doi.org/10.1201/9781003275923-2)

## 2.1 In torch World

torch is an R port of PyTorch, one of the two (as of this writing) most-employed deep learning frameworks in industry and research. By its design, it is also an excellent tool to use in various types of scientific computation tasks (a subset of which you'll encounter in the book's final part). It is written entirely in R and C++ (including a bit of C). No Python installation is required to use it.

On the Python (PyTorch) side, the ecosystem appears as a set of concentric cycles. In the middle, there's PyTorch itself, the core library without which nothing could work. Surrounding it, we have the inner circle of what could be called framework libraries, dedicated to special types of data (images, sound, text …), or centered on workflow tasks, like deployment. Then, there is the broader ecosystem of add-ons, specializations, and libraries for whom PyTorch is a building block or a tool.

On the R side, we have the same “heart” – all depends on core torch – and we do have the same types of libraries; but the categories, the “circles”, appear less clearly set off from each other. There are no strict boundaries. There's just a vibrant community of developers, of diverse origin and with diverse goals, working to further develop and extend torch, so it can help more and more people accomplish their various tasks. The ecosystem growing so quickly, I'll refrain from naming individual packages – at any time, visit the torch website[¹](#chapter2.xhtml_fn2_1) to see a featured subset.

There are three packages, though, that I *will* name here, since they are used in the book: torchvision, torchaudio, and luz. The former two bundle domain-specific transformations, deep learning models, datasets, and utilities for images (incl. video) and audio data, respectively. The third is a high-level, intuitive, nice-to-use interface to torch, allowing to define, train, and evaluate a neural network in just a few lines of code. Like torch itself, all three packages can be installed from CRAN.

## 2.2 Installing and Running torch

torch is available for Windows, MacOS, and Linux. If you have a compatible GPU and the necessary NVidia software installed, you can benefit from significant speedup, a speedup that will depend on the type of model trained. All examples in this book, though, have been chosen so they can be run on the CPU, without posing taxing demands on your patience.

Due to their often-transient character, I won't elaborate on compatibility issues here in the book; analogously, I'll refrain from listing concrete installation instructions. At any time, you'll find up-to-date information in the vignette;[²](#chapter2.xhtml_fn2_2) and you're more than welcome, should you encounter problems or have questions, to open an issue in the torch GitHub repository.

# 3Tensors

DOI: [10.1201/9781003275923-3](https://doi.org/10.1201/9781003275923-3)

## 3.1 What's in a Tensor?

To do anything useful with torch, you need to know about tensors. Not tensors in the math/physics sense. In deep learning frameworks such as TensorFlow and (Py-)Torch, *tensors* are “just” multi-dimensional arrays optimized for fast computation – not on the CPU only but also on specialized devices such as GPUs and TPUs.

In fact, a torchtensor is like an R array, in that it can be of arbitrary dimensionality. But unlike array, it is designed for fast and scalable execution of mathematical calculations, and you can move it to the GPU. (It also has an extra capability of enormous practical impact – automatic differentiation – but we reserve that for the next chapter.)

Technically, a tensor feels a lot like an R6 object, in that you can access its fields and methods using $-syntax. Let's create one and print it:

![](images/comp03_1.jpg)![](images/comp03_2.jpg)

This is a tensor that holds just a single value, 1\. It “lives” on the CPU, and its type is Float. Now take a look at the 1 in braces, {1}. This is *not* yet another indication of the tensor's value. It indicates the tensor shape, or put differently: the space it lives in and the extent of its dimensions. Here, we have a one-dimensional tensor, that is, a vector. Just as in base R, vectors can consist of a single element only. (Remember that base R does not differentiate between 1 and c(1)).

We can use the aforementioned $-syntax to individually ascertain these properties, accessing the respective fields in the object one-by-one:

![](images/comp03_3.jpg)![](images/comp03_4.jpg)![](images/comp03_5.jpg)![](images/comp03_6.jpg)![](images/comp03_7.jpg)![](images/comp03_8.jpg)

We can also directly change some of these properties, making use of the tensor object's $to() method:

![](images/comp03_9.jpg)![](images/comp03_10.jpg)![](images/comp03_11.jpg)![](images/comp03_12.jpg)

How about changing the shape? This is a topic deserving of treatment of its own, but as a first warm-up, let's play around a bit. Without changing its value, we can turn this one-dimensional “vector tensor” into a two-dimensional “matrix tensor”:

![](images/comp03_13.jpg)![](images/comp03_14.jpg)

Conceptually, this is analogous to how in R, we can have a one-element vector as well as a one-element matrix:

![](images/comp03_15.jpg)![](images/comp03_16.jpg)

Now that we have an idea what a tensor is, let's think about ways to create some.

## 3.2 Creating Tensors

We've already seen one way to create a tensor: calling torch_tensor() and passing in an R value. This way generalizes to multi-dimensional objects; we'll see a few examples soon.

However, that procedure can get unwieldy when we have to pass in lots of different values. Luckily, there is an alternative approach that applies whenever values should be identical throughout or follow an apparent pattern. We'll illustrate this technique as well in this section.

### 3.2.1 Tensors from values

Above, we passed in a one-element vector to torch_tensor(); we can pass in longer vectors just the same way:

![](images/comp03_17.jpg)![](images/comp03_18.jpg)

When given an R value (or a sequence of values), torch determines a suitable data type itself. Here, the assumption is that an integer type is desired, and torch chooses the highest-precision type available (torch_long() is synonymous with torch_int64()).

If we want a floating-point tensor instead, we can use $to() on the newly created instance (as we saw above). Alternatively, we can just let torch_tensor() know right away:

![](images/comp03_19.jpg)![](images/comp03_20.jpg)

Analogously, the default device is the CPU, but we can also create a tensor that, right from the outset, is located on the GPU:

![](images/comp03_21.jpg)![](images/comp03_22.jpg)

Now, so far all we've been creating are vectors; what about matrices, that is, two-dimensional tensors?

We can pass in an R matrix just the same way:

![](images/comp03_23.jpg)![](images/comp03_24.jpg)

Look at the result. The numbers 1 to 9 appear column after column, just as in the R matrix we created it from. This may or may not be the intended outcome. If it's not, just pass byrow = TRUE to the call to matrix():

![](images/comp03_25.jpg)![](images/comp03_26.jpg)

What about higher-dimensional data? Following the same principle, we can pass in an array:

![](images/comp03_27.jpg)![](images/comp03_28.jpg)

Again, the result follows R's array population logic. If that's not what you want, it is probably easier to build up the tensor programmatically.

Before you start to panic, though, think about how rarely you'll need to do this. In practice, you'll mostly be creating tensors from an R dataset. We'll take a close look at that in the last subsection, “Tensors from datasets”. Before though, it is instructive to spend a little time inspecting that last output.

Here, pictorially, is the object we created ([Fig. 3.1](#chapter3.xhtml_fig3_1)). Let's call the axis that extends to the right x, the one that goes into the page, y, and the one that points up, z. Then the tensor extends 4, 3, and 2 units, respectively, in the x, y, and z directions.

![](images/fig3_1.jpg)

[Figure 3.1](#chapter3.xhtml_b3fig3_1) A 4x3x2 tensor.

The array we passed to torch_tensor() prints like this:

![](images/comp03_29.jpg)![](images/comp03_30.jpg)

Compare that with how the tensor prints, above. array and tensor slice the object in different ways. The tensor slices its values into 3x2 rectangles, extending up and to the back, one for each of the four x-values. The array, on the other hand, splits them up by z-value, resulting in two big 4x3 slices that go up and to the right.

Alternatively, we could say that the tensor starts thinking from the left/the “outside”; the array, from the right/the “inside.”

### 3.2.2 Tensors from specifications

There are two broad conditions when torch's bulk creation functions will come in handy: For one, when you don't care about individual tensor values but only about their distribution. Secondly, if they follow some conventional pattern.

When we use bulk creation functions, instead of individual *values* we specify the *shape* they should have. Here, for example, we instantiate a 3x3 tensor, populated with standard-normally distributed values:

![](images/comp03_31.jpg)![](images/comp03_32.jpg)

And here is the equivalent for values that are uniformly distributed between zero and one:

![](images/comp03_33.jpg)![](images/comp03_34.jpg)

Often, we require tensors of all ones, or all zeroes:

![](images/comp03_35.jpg)![](images/comp03_36.jpg)![](images/comp03_37.jpg)![](images/comp03_38.jpg)

Many more of these bulk creation functions exist. To wrap up, let's see how to create some matrix types that are common in linear algebra. Here's an identity matrix:

![](images/comp03_39.jpg)![](images/comp03_40.jpg)

And here, a diagonal matrix:

![](images/comp03_41.jpg)![](images/comp03_42.jpg)

### 3.2.3 Tensors from datasets

Now we look at how to create tensors from R datasets. Depending on the dataset itself, this process can feel “automatic” or require some thought and action.

First, let's try JohnsonJohnson that comes with base R. It is a time series of quarterly earnings per Johnson & Johnson share.

![](images/comp03_43.jpg)![](images/comp03_44.jpg)

Can we just pass this to torch_tensor() and magically get what we want?

![](images/comp03_45.jpg)![](images/comp03_46.jpg)

Looks like we can! The values are arranged exactly the way we want them, quarter after quarter.

Magic? Not really. torch can only work with what it is given; and here, what it is given is actually a vector of doubles arranged in quarterly order. The data just print the way they do because they are of class ts:

![](images/comp03_47.jpg)![](images/comp03_48.jpg)

So this went well. Let's try another one. Who is not kept up at night, pondering the trunk thickness of orange trees?

![](images/comp03_49.jpg)![](images/comp03_50.jpg)![](images/comp03_51.jpg)![](images/comp03_52.jpg)

Which type is *not handled* here? It seems obvious that the “culprit” must be Tree, an ordered-factor column. Let's first check if torch can handle factors:

![](images/comp03_53.jpg)![](images/comp03_54.jpg)

So this worked fine. Then what else could it be? The problem here is the containing structure, the data.frame. We need to call as.matrix() on it first. Due to the presence of the factor, though, this will result in a matrix of all strings, which is not what we want. Therefore, we first extract the underlying levels (integers) from the factor, and then convert the data.frame to a matrix:

![](images/comp03_55.jpg)![](images/comp03_56.jpg)

Let's try the same thing with another data.frame, okc from modeldata:

![](images/comp03_57.jpg)![](images/comp03_58.jpg)

We have two integer columns, which is fine, and one-factor column, which we know how to handle. But what about the character and date columns? Trying to create a tensor from the date column individually, we see:

![](images/comp03_59.jpg)![](images/comp03_60.jpg)

This didn't throw an error, but what does it mean? These are the actual values stored in an R Date, namely, the number of days since January 1, 1970\. Technically, thus, we have a working conversion – whether the result makes sense pragmatically is a question of how you're going to use it. Put differently, you'll probably want to further process these data before using them in a computation, and how you do this will depend on the context.

Next, let's see about location, one of the columns of type character. What happens if we just pass it to torch as-is?

![](images/comp03_61.jpg)![](images/comp03_62.jpg)

In fact, there are no tensors in torch that store strings. We have to apply some scheme that converts them to a numeric type first. In cases like the present one, where every observation contains a single entity (as opposed to, say, a sentence or a paragraph), the easiest way of doing this from R is to first convert to factor, then to numeric, and then, to tensor:

![](images/comp03_63.jpg)![](images/comp03_64.jpg)

True, this works well technically. It *does*, however, reduce information. For example, the first and third locations are “south san francisco” and “san francisco”, respectively. Once converted to factors, these are just as distant, semantically, as are “san francisco” and any other location. Again, whether this is of relevance depends on the specifics of the data, as well as your goal. If you think it does matter, you have a range of options, including, for example, grouping observations by some criterion, or converting to latitude/longitude. These considerations are by no means torch-specific; we just mention them here because they affect the “data ingestion workflow” in torch.

Finally, no excursion into the world of real-life data science is complete without a consideration of NAs. Let's see:

![](images/comp03_65.jpg)![](images/comp03_66.jpg)

R's NA gets converted to NaN. Can you work with that? Some torch function can. For example, torch_nanquantile() just ignores the NaNs:

![](images/comp03_67.jpg)![](images/comp03_68.jpg)

However, if you're going to train a neural network, for example, you'll need to think about how to meaningfully replace these missing values first. But that's a topic for a later time.

## 3.3 Operations on Tensors

We can perform all the usual mathematical operations on tensors: add, subtract, divide…. These operations are available as functions (starting with torch_) as well as as methods on objects (invoked with $-syntax). For example, the following are equivalent:

![](images/comp03_69.jpg)![](images/comp03_70.jpg)

In both cases, a new object is created; neither t1 nor t2 are modified. There exists an alternate method that modifies its object in-place:

![](images/comp03_71.jpg)![](images/comp03_72.jpg)![](images/comp03_73.jpg)![](images/comp03_74.jpg)

In fact, the same pattern applies for other operations: Whenever you see an underscore appended, the object is modified in-place.

Naturally, in a scientific-computing setting, matrix operations are of special interest. Let's start with the dot product of two one-dimensional structures, i.e., vectors.

![](images/comp03_75.jpg)![](images/comp03_76.jpg)

Were you thinking this shouldn't work? Should we have needed to transpose (torch_t()) one of the tensors? In fact, this also works:

![](images/comp03_77.jpg)![](images/comp03_78.jpg)

The reason the first call worked, too, is that torch does not distinguish between row vectors and column vectors. In consequence, if we multiply a vector with a matrix, using torch_matmul(), we don't need to worry about the vector's orientation either:

![](images/comp03_79.jpg)![](images/comp03_80.jpg)

The same function, torch_matmul(), would be used to multiply two matrices. Note how this is different from what torch_multiply() does, namely, scalar-multiply its arguments:

![](images/comp03_81.jpg)![](images/comp03_82.jpg)

Many more tensor operations exist, some of which you'll meet over the course of this journey. But there is one group that deserves special mention.

### 3.3.1 Summary operations

If you have an R matrix and are about to compute a sum, this could, normally, mean one of three things: the global sum, row sums, or column sums. Let's see all three of them at work (using apply() for a reason):

![](images/comp03_83.jpg)![](images/comp03_84.jpg)

And now, the torch equivalents. We start with the overall sum.

![](images/comp03_85.jpg)![](images/comp03_86.jpg)

It gets more interesting for the row and column sums. The dim argument tells torch which dimension(s) to sum over. Passing in dim = 1, we see:

![](images/comp03_87.jpg)![](images/comp03_88.jpg)

Unexpectedly, these are the column sums! Before drawing conclusions, let's check what happens with dim = 2:

![](images/comp03_89.jpg)![](images/comp03_90.jpg)

Now, we have sums over rows. Did we misunderstand something about how torch orders dimensions? No, it's not that. In torch, when we're in two dimensions, we think rows first, columns second. (And as you'll see in a minute, we start indexing with 1, just as in R in general.)

Instead, the conceptual difference is specific to aggregating, or “grouping”, operations. In R, *grouping*, in fact, nicely characterizes what we have in mind: We group by row (dimension 1) for row summaries, by column (dimension 2) for column summaries. In torch, the thinking is different: We *collapse* the columns (dimension 2) to compute row summaries, the rows (dimension 1) for column summaries.

The same thinking applies in higher dimensions. Assume, for example, that we been recording time series data for four individuals. There are two features, and both of them have been measured at three times. If we were planning to train a recurrent neural network (much more on that later), we would arrange the measurements like so:

*   Dimension 1: Runs over individuals.

*   Dimension 2: Runs over points in time.

*   Dimension 3: Runs over features.

The tensor then would look like this:

![](images/comp03_91.jpg)![](images/comp03_92.jpg)

To obtain feature averages, independently of subject and time, we would collapse dimensions 1 and 2:

![](images/comp03_93.jpg)![](images/comp03_94.jpg)

If, on the other hand, we wanted feature averages, but individually per person, we'd do:

![](images/comp03_95.jpg)![](images/comp03_96.jpg)

Here, the single feature “collapsed” is the time step.

## 3.4 Accessing Parts of a Tensor

Often, when working with tensors, some computational step is meant to operate on just part of its input tensor. When that part is a single entity (value, row, column …), we commonly refer to this as *indexing*; when it's a range of such entities, it is called *slicing*.

### 3.4.1 “Think R”

Both indexing and slicing work essentially as in R. There are a few syntactic extensions, and I'll present these in the subsequent section. But overall you should find the behavior intuitive.

This is because just as in R, indexing in torch is one-based. And just as in R, singleton dimensions are dropped.

In the below example, we ask for the first column of a two-dimensional tensor; the result is one-dimensional, i.e., a vector:

![](images/comp03_97.jpg)![](images/comp03_98.jpg)

If we specify drop = FALSE, though, dimensionality is preserved:

![](images/comp03_99.jpg)![](images/comp03_100.jpg)

When slicing, there are no singleton dimensions – and thus, no additional considerations to be taken into account:

![](images/comp03_101.jpg)![](images/comp03_102.jpg)

In sum, thus, indexing and slicing work very much like in R. Now, let's look at the aforementioned extensions that further enhance usability.

#### 3.4.1.1 Beyond R

One of these extensions concerns accessing the last element in a tensor. Conveniently, in torch, we can use -1 to accomplish that:

![](images/comp03_103.jpg)![](images/comp03_104.jpg)

Note how in R, negative indices have a quite different effect, causing elements at respective positions to be removed.

Another useful feature extends slicing syntax to allow for a step pattern, to be specified after a second colon. Here, we request values from every second column between columns one and eight:

![](images/comp03_105.jpg)![](images/comp03_106.jpg)

Finally, sometimes the same code should be able to work with tensors of different dimensionalities. In this case, we can use ‥ to collectively designate any existing dimensions not explicitly referenced.

For example, say we want to index into the first dimension of whatever tensor is passed, be it a matrix, an array, or some higher-dimensional structure. The following

![](images/comp03_107.jpg)

will work for all:

![](images/comp03_108.jpg)![](images/comp03_109.jpg)

If we wanted to index into the last dimension instead, we'd write t[‥, 1]. We can even combine both:

![](images/comp03_110.jpg)![](images/comp03_111.jpg)

Now, a topic just as important as indexing and slicing is reshaping of tensors.

## 3.5 Reshaping Tensors

Say you have a tensor with twenty-four elements. What is its shape? It could be any of the following:

*   a vector of length 24

*   a matrix of shape 24 × 1, or 12 × 2, or 6 × 4, or …

*   a three-dimensional array of size 24 × 1 × 1, or 12 × 2 × 1, or …

*   and so on (in fact, it could even have shape 24 × 1 × 1 × 1 × 1)

We can modify a tensor's shape, without juggling around its values, using the view() method. Here is the initial tensor, a vector of length 24:

![](images/comp03_112.jpg)![](images/comp03_113.jpg)

Here is that same vector, reshaped to a wide matrix:

![](images/comp03_114.jpg)![](images/comp03_115.jpg)

So we have a new tensor, t2, but interestingly (and importantly, performance-wise), torch did not have to allocate any new storage for its values. This we can verify for ourselves. Both tensors store their data in the same location:

![](images/comp03_116.jpg)![](images/comp03_117.jpg)

Let's talk a bit about how this is possible.

### 3.5.1 Zero-copy reshaping vs. reshaping with copy

Whenever we ask torch to perform an operation that changes the shape of a tensor, it tries to fulfill the request without allocating new storage for the tensor's contents. This is possible because the same data – the same bytes, ultimately – can be read in different ways. All that is needed is storage for the *metadata*.

How does torch do it? Let's see a concrete example. We start with a 3 × 5 matrix.

![](images/comp03_118.jpg)![](images/comp03_119.jpg)

Tensors have a stride() method that tracks, *for every dimension*, how many elements have to be traversed to arrive at its next element. For the above tensor t, to go to the next row, we have to skip over five elements, while to go to the next column, we need to skip just one:

![](images/comp03_120.jpg)![](images/comp03_121.jpg)

Now we reshape the tensor so it has five rows and three columns instead. Remember, the data themselves do not change.

![](images/comp03_122.jpg)![](images/comp03_123.jpg)

This time, to arrive at the next row, we just skip three elements instead of five. To get to the next column, we still just “jump over” a single element only:

![](images/comp03_124.jpg)![](images/comp03_125.jpg)

Now you may be thinking, what if the order of the elements also has to change? For example, in matrix transposition. Is that still doable with the metadata-only approach?

![](images/comp03_126.jpg)![](images/comp03_127.jpg)

In fact, it must be, as both the original tensor and its transpose point to the same place in memory:

![](images/comp03_128.jpg)![](images/comp03_129.jpg)

And it makes sense: This will work if we know that to arrive at the next row, we just skip a single element, while to arrive at the next column, that's five to skip over now. Let's verify:

![](images/comp03_130.jpg)![](images/comp03_131.jpg)

Exactly.

Whenever possible, torch will try to handle shape-changing operations in this way.

Another such *zero-copy* operation (and one we'll see a lot) is squeeze(), together with its antagonist, unsqueeze(). The latter adds a singleton dimension at the requested position, the former removes it. For example:

![](images/comp03_132.jpg)![](images/comp03_133.jpg)

Here we added a singleton dimension in front. Alternatively, we could have used t$unsqueeze(2) to add it at the end.

Now, will that zero-copy technique ever fail? Here is an example where it does:

![](images/comp03_134.jpg)![](images/comp03_135.jpg)

When two operations that change the stride are executed in sequence, the second is pretty likely to fail. There is a way to exactly determine whether it will fail or not; but the easiest way is to just use a different method instead of view(): reshape(). The latter will “automagically” work metadata-only if that is possible, but make a copy if not:

![](images/comp03_136.jpg)![](images/comp03_137.jpg)

As expected, both tensors are now stored in different locations.

Finally, we are going to end this long chapter with a feature that may seem overwhelming at first, but is of tremendous importance performance-wise. Like with so many things, it takes time to get accustomed to, but rest assured: You'll encounter it again and again, in this book and in many projects using torch. It is called *broadcasting*.

## 3.6 Broadcasting

We often have to perform operations on tensors with shapes that don't match exactly.

Of course, we wouldn't probably try to add, say, a length-two vector to a length-five vector. But there are things we *may* want to do: for example, multiply every element by a scalar. This works:

![](images/comp03_138.jpg)![](images/comp03_139.jpg)

That was probably a bit underwhelming. We're used to that; from R. But the following does not work in R. The intention here would be to add the same vector to every row in a matrix:

![](images/comp03_140.jpg)![](images/comp03_141.jpg)

Neither does it help if we make m2 a vector.

![](images/comp03_142.jpg)![](images/comp03_143.jpg)

Syntactically this worked, but semantics-wise this is not what we intended.

Now, we try both of the above with torch. First, again, the scenario where both tensors are two-dimensional (even though, conceptually, one of them is a row vector):

![](images/comp03_144.jpg)

[1] 3 5

[1] 1 5

![](images/comp03_145.jpg)

And now, with the thing to be added a one-dimensional tensor:

![](images/comp03_146.jpg)![](images/comp03_147.jpg)

In torch, both ways worked as intended. Let's see why.

Above, I've printed the tensor shapes for a reason. To a tensor of shape 3 × 5, we were able to add both a tensor of shape 3 and a tensor of shape 1 × 5\. Together, these illustrate how broadcasting works. In a nutshell, this is what happens:

1.  The 1 × 5 tensor, when used as an addend, is virtually expanded, that is, treated as if it contained the same row three times. This kind of expansion can only be performed if the non-matching dimension is a singleton, and if it is located on the left.

2.  The same thing happens to the shape-3 tensor, but there is one additional step that takes place first: A leading dimension of size 1 is – virtually – appended on the left. This puts us in exactly the same state we were in in (1), and we continue from there.

Importantly, no physical expansions take place.

Let's systematize these rules.

### 3.6.1 Broadcasting rules

The rules are the following. The first, unspectactular though it may look, is the basis for everything else.

1.  We align tensor shapes, *starting from the right*.

    Say we have two tensors, one of size 3 × 7 × 1, the other of size 1 × 5\. Here they are, right-aligned:

    ![](images/comp03_148.jpg)
2.  *Starting from the right*, the sizes along aligned axes either have to match exactly, or one of them has to be equal to 1\. In the latter case, the singleton-dimension tensor is *broadcast* to the non-singleton one.

    In the above example, broadcasting happens twice – once for each tensor. This (virtually) yields

    ![](images/comp03_149.jpg)
3.  If, on the left, one of the tensors has an additional axis (or more than one), the other is virtually expanded to have a dimension of size 1 in that place, in which case broadcasting will occur as stated in (2).

In our example, this happens to the second tensor. First, there is a virtual expansion

![](images/comp03_150.jpg)

and then, broadcasting takes place:

![](images/comp03_151.jpg)

In this example, we see that broadcasting can act on both tensors at the same time. The thing to keep in mind, though, is that we always start looking from the right. For example, no broadcasting in the world could make *this* work:

![](images/comp03_152.jpg)![](images/common.jpg)

Now, that was one of the longest, and least applied-seeming, perhaps, chapters in the book. But feeling comfortable with tensors is, I dare say, a precondition for being fluent in torch. The same goes for the topic covered in the next chapter, automatic differentiation. But the difference is, there torch does *all* the heavy lifting for us. We just need to understand what it's doing.

# 4Autograd

DOI: [10.1201/9781003275923-4](https://doi.org/10.1201/9781003275923-4)

In the last chapter, we have seen how to manipulate tensors, and encountered a sample of mathematical operations one can perform on them. If those operations, numerous though they may be, were all there was to core torch, you would not be reading this book. Frameworks like torch are so popular because of what you can do with them: deep learning, machine learning, optimization, large-scale scientific computation in general. Most of these application areas involve minimizing some *loss function*. This, in turn, entails computing function *derivatives*. Now imagine that as a user, you had to specify the functional form of each derivative yourself. Especially with neural networks, this could get cumbersome pretty fast!

In fact, torch does not work out, nor store, functional representations of derivatives either. Instead, it implements what is called *automatic differentiation*. In automatic differentiation, and more specifically, its often-used *reverse-mode* variant, derivatives are computed and combined on a *backward pass* through the graph of tensor operations. We'll look at an example for this in a minute. But first, let's quickly backtrack and talk about *why* we would want to compute derivatives.

## 4.1 Why Compute Derivatives?

In supervised machine learning, we have at our disposal a *training set*, where the variable we're hoping to predict is known. This is the target, or *ground truth*. We now develop and train a prediction algorithm, based on a set of input variables, the *predictors*. This training, or learning, process, is based on comparing the algorithm's predictions with the ground truth, a comparison that leads to a number capturing how good or bad the current predictions are. To provide this number is the job of the *loss function*.

Once it is aware of the current loss, an algorithm can adjust its parameters – the *weights*, in a neural network – in order to deliver better predictions. It just has to know in which direction to adjust them. This information is made available by the *gradient*, the vector of derivatives.

As an example, we imagine a loss function that looks like this ([Fig. 4.1](#chapter4.xhtml_fig4_1)):

![](images/fig4_1.jpg)

[Figure 4.1](#chapter4.xhtml_b4fig4_1) Hypothetical loss function (a paraboloid).

This is a quadratic function of two variables: *f*(*x*[1], *x*[2]) = 0.2*x*[1]² + 0.2*x*[2]² − 5. It has its minimum at (0,0), and this is the point we'd like to be at. As humans, standing at the location designated by the white dot, and looking at the landscape, we have a pretty clear idea how to go downhill fast (assuming we're not scared by the slope). To find the best direction computationally, however, we compute the gradient.

Take the *x*[1] direction. The derivative of the function with respect to *x*[1] indicates how its value varies as *x*[1] varies. As we know the function in closed form, we can compute that: $\frac{\partial f}{\partial x_{1}} = 0.4x_{1}$. This tells us that as *x*[1] increases, loss increases, and how fast. But we want loss to *decrease*, so we have to go in the opposite direction.

The same holds for the *x*[2]-axis. We compute the derivative ($\frac{\partial f}{\partial x_{2}} = 0.4x_{2}$). Again, we want to take the direction opposite to where the derivative points. Overall, this yields a descent direction of $\begin{bmatrix} {- 0.4x_{1}} \\ {- 0.4x_{2}} \end{bmatrix}$.

Descriptively, this strategy is called *steepest descent*. Commonly referred to as *gradient descent*, it is the most basic optimization algorithm in deep learning. Perhaps unintuitively, it is not always the most efficient way. And there's another question: Can we assume that this direction, computed at the starting point, will remain optimal as we continue descending? Maybe we'd better regularly recompute directions instead? Questions like this will be addressed in later chapters.

## 4.2 Automatic Differentiation Example

Now that we know why we need derivatives, let's see how automatic differentiation (AD) would compute them.

This ([Fig. 4.2](#chapter4.xhtml_fig4_2)) is how our above function could be represented in a computational graph. x1 and x2 are input nodes, corresponding to function parameters *x*[1] and *x*[2]. x7 is the function's output; all other nodes are intermediate ones, necessary to ensure this (see [Fig. 4.2](#chapter4.xhtml_fig4_2)) correct order of execution. (We could have given the constants, -5, 0.2, and 2, their own nodes as well; but as they're remaining, well, constant anyway, we're not too interested in them and prefer having a simpler graph.)

![](images/fig4_2.jpg)

[Figure 4.2](#chapter4.xhtml_b4fig4_2) Example of a computational graph.

In reverse-mode AD, the flavor of automatic differentiation implemented by torch, the first thing that happens is to calculate the function's output value. This corresponds to a forward pass through the graph. Then, a backward pass is performed to calculate the gradient of the output with respect to both inputs, x1 and x2. In this process, information becomes available, and is built up, from the right:

*   At x7, we calculate partial derivatives with respect to x5 and x6. Basically, the equation to differentiate looks like this: *f*(*x*[5], *x*[6]) = *x*[5] + *x*[6] − 5. Thus, both partial derivatives are 1.

*   From x5, we move to the left to see how it depends on x3. We find that $\frac{\partial x_{5}}{\partial x_{3}} = 0.2$. At this point, applying the chain rule of calculus, we already know how the output depends on x3: $\frac{\partial f}{\partial x_{3}} = 0.2*1 = 0.2$.

*   From x3, we take the final step to x. We learn that $\frac{\partial x_{3}}{\partial x_{1}} = 2x_{1}$. Now, we again apply the chain rule, and are able to formulate how the function depends on its first input: $\frac{\partial f}{\partial x_{1}} = 2x_{1}*0.2*1 = 0.4x_{1}$.

*   Analogously, we determine the second partial derivative, and thus, already have the gradient available: $\nabla f = \frac{\partial f}{\partial x_{1}} + \frac{\partial f}{\partial x_{2}} = 0.4x_{1} + 0.4x_{2}$.

That is the principle. In practice, different frameworks implement reverse-mode automatic differentiation differently. We'll catch a glimpse of how torch does it in the next section.

## 4.3 Automatic Differentiation with torch *autograd*

First, a quick note on terminology. In torch, the AD engine is usually referred to as *autograd*, and that is the way you'll see it denoted in most of the rest of this book. Now, back to the task.

To construct the above computational graph with torch, we create “source” tensors x1 and x2. These will mimic the parameters whose impact we're interested in. However, if we just proceed “as usual”, creating the tensors the way we've been doing so far, torch will not prepare for AD. Instead, we need to pass in requires_grad = TRUE when instantiating those tensors:

![](images/comp04_1.jpg)

(By the way, the value 2 for both tensors was chosen completely arbitrarily.)

Now, to create “invisible” nodes x3 to x6, we square and multiply accordingly. Then x7 stores the final result.

![](images/comp04_2.jpg)![](images/comp04_3.jpg)

Note that we have to add requires_grad = TRUE when creating the “source” tensors only. All dependent nodes in the graph inherit this property. For example:

![](images/comp04_4.jpg)![](images/comp04_5.jpg)

Now, all prerequisites are fulfilled to see automatic differentiation at work. All we need to do to determine how x7 depends on x1 and x2 is call backward():

![](images/comp04_6.jpg)

Due to this call, the $grad fields have been populated in x1 and x2:

![](images/comp04_7.jpg)![](images/comp04_8.jpg)

These are the partial derivatives of x7 with respect to x1 and x2, respectively. Conforming to our manual calculations above, both amount to 0.8, that is, 0.4 times the tensor values 2 and 2.

How about the accumulation process we said was needed to build up those end-to-end derivatives? Can we “follow” the end-to-end derivative as it's being built up? For example, can we see how the final output depends on x3?

![](images/comp04_9.jpg)![](images/comp04_10.jpg)

The field does not seem to be populated. In fact, while it *has* to compute them, torch throws away the intermediate aggregates once they are no longer needed, to save memory. We can, however, ask it to keep them, using retain_grad = TRUE:

![](images/comp04_11.jpg)

Now, we find that x3's grad field *is* populated:

![](images/comp04_12.jpg)![](images/comp04_13.jpg)

The same goes for x4, x5, and x6:

![](images/comp04_14.jpg)![](images/comp04_15.jpg)

There is one remaining thing we might be curious about. We've managed to catch a glimpse of the gradient-accumulation process from the “running gradient” point of view, in a sense; but how about the individual derivatives that need to be taken in order to proceed with accumulation? For example, what x3$grad tells us is how the output depends on the intermediate state at x3; how do we get from there to x1, the actual input node?

It turns out that of that aspect, too, we can get an idea. During the forward pass, torch already takes a note on what it will have to do, later, to calculate the individual derivatives. This “recipe” is stored in a tensor's grad_fn field. For x3, this adds the “missing link” to x1:

![](images/comp04_16.jpg)![](images/comp04_17.jpg)

The same works for x4, x5, and x6:

![](images/comp04_18.jpg)![](images/comp04_19.jpg)

And there we are! We've seen how torch computes derivatives for us, and we've even caught a glimpse of how it does it. Now, we are ready to play around with our first two applied tasks.

# 5Function Minimization with autograd

DOI: [10.1201/9781003275923-5](https://doi.org/10.1201/9781003275923-5)

In the last two chapters, we've learned about tensors and automatic differentiation. In the upcoming two, we take a break from studying torch mechanics and, instead, find out what we're able to do with what we already have. Using nothing but tensors, and supported by nothing but *autograd*, we can already do two things:

*   minimize a function (i.e., perform numerical optimization), and

*   build and train a neural network.

In this chapter, we start with minimization and leave the network to the next one.

## 5.1 An Optimization Classic

In optimization research, the *Rosenbrock function* is a classic. It is a function of two variables; its minimum is at (1,1). If you take a look at its contours, you see that the minimum lies inside a stretched-out, narrow valley ([Fig. 5.1](#chapter5.xhtml_fig5_1)):

![](images/fig5_1.jpg)

[Figure 5.1](#chapter5.xhtml_b5fig5_1) Rosenbrock function.

Here is the function definition. a and b are parameters that can be freely chosen; the values we use here are a frequent choice.

![](images/comp05_1.jpg)

## 5.2 Minimization from Scratch

The scenario is the following. We start at some given point (x1,x2), and set out to find the location where the Rosenbrock function has its minimum.

We follow the strategy outlined in the previous chapter: compute the function's gradient at our current position, and use it to go the opposite way. We don't know how far to go; if we take too big a big step we may easily overshoot. (If you look back at the contour plot, you see that if you were standing at one of the steep cliffs east or west of the minimum, this could happen very fast.)

Thus, it is best to proceed iteratively, taking moderate steps and re-evaluating the gradient every time.

In a nutshell, the optimization procedure then looks somewhat like this:

![](images/comp05_2.jpg)

As written, this code snippet demonstrates our intentions, but it's not quite correct (yet). It is also missing a few prerequisites: Neither the tensor x nor the variables lr and num_iterations have been defined. Let's make sure we have those ready first. lr, for learning rate, is the fraction of the gradient to subtract on every step, and num_iterations is the number of steps to take. Both are a matter of experimentation.

![](images/comp05_3.jpg)

x is the parameter to optimize, that is, it is the function input that hopefully, at the end of the process, will yield the minimum possible function value. This makes it the tensor *with respect to which* we want to compute the function value's derivative. And that, in turn, means we need to create it with requires_grad = TRUE:

![](images/comp05_4.jpg)

The starting point, (-1,1), here has been chosen arbitrarily.

Now, all that remains to be done is apply a small fix to the optimization loop. With *autograd* enabled on x, torch will record all operations performed on that tensor, meaning that whenever we call backward(), it will compute all required derivatives. However, when we subtract a fraction of the gradient, this is not something we want a derivative to be calculated for! We need to tell torch not to record this action, and that we can do by wrapping it in with_no_grad().

There's one other thing we have to tell it. By default, torch accumulates the gradients stored in grad fields. We need to zero them out for every new calculation, using grad$zero_().

Taking into account these considerations, the parameter update should look like this:

![](images/comp05_5.jpg)

Here is the complete code, enhanced with logging statements that make it easier to see what is going on.

![](images/comp05_6.jpg)![](images/comp05_7.jpg)

After thousand iterations, we have reached a function value lower than 0.0001\. What is the corresponding (x1,x2)-position?

![](images/comp05_8.jpg)![](images/comp05_9.jpg)

This is rather close to the true minimum of (1,1). If you feel like, play around a little, and try to find out what kind of difference the learning rate makes. For example, try 0.001 and 0.1, respectively.

In the next chapter, we will build a neural network from scratch. There, the function we minimize will be a *loss function*, namely, the mean squared error arising from a regression problem.

# 6A Neural Network from Scratch

DOI: [10.1201/9781003275923-6](https://doi.org/10.1201/9781003275923-6)

In this chapter, we are going to solve a regression task. But wait – not the lm way. We'll be building a real neural network, making use of tensors only (autograd-enabled ones, it goes without saying). Of course, this is not how you'll be using torch, later; but this does not make it a useless endeavor. On the contrary. Having seen the raw mechanics, you'll be able to appreciate even more the hard work that torch saves you. What's more, understanding the basics will be an efficient antidote against the surprisingly common temptation to think of deep learning as some kind of “magic”. It's all just matrix computations; one has to learn how to orchestrate them though.

Let's start with what we need for a network that can perform regression.

## 6.1 Idea

In a nutshell, a network is a *function* from inputs to outputs. A suitable function, thus, is what we're looking for.

To find it, let's first think of regression as *linear* regression. What linear regression does is multiply and add. For each independent variable, there is a *coefficient* that multiplies it. On top of that, there is a so-called *bias* term that gets added at the end. (In two dimensions, regression coefficient and bias correspond to slope and x-intercept of the regression line.)

Thinking about it, multiplication and addition are things we can do with tensors – one could even say they are made for exactly that. Let's take an example where the input data consist of a hundred observations, with three features each. For example:

![](images/comp06_1.jpg)![](images/comp06_2.jpg)

To store the per-feature coefficients that should multiply x, we need a column vector of length 3, the number of features. Alternatively, preparing for a modification we're going to make very soon, this can be a matrix whose columns are of length three, that is, a matrix with three rows. How many columns should it have? Let's say we want to predict a single output feature. In that case, the matrix should be of size 3 × 1.

Here comes a suitable candidate, initialized randomly. Note how the tensor is created with requires_grad = TRUE, as it represents a parameter we'll want the network to *learn*.

![](images/comp06_3.jpg)

The bias tensor then has to be of size 1 × 1:

![](images/comp06_4.jpg)

Now, we can get a “prediction” by multiplying the data with the weight matrix w and adding the bias b:

![](images/comp06_5.jpg)![](images/comp06_6.jpg)

In math notation, what we've done here is implement the function:

$$\begin{array}{r} {f(\mathbf{X}) = \mathbf{XW} + \mathbf{b}} \end{array}$$

How does this relate to neural networks?

## 6.2 Layers

Circling back to neural-network terminology, what we've done here is prototype the action of a network that has a *singlelayer*: the output layer. However, a single-layer network is hardly the type you'd be interested in building – why would you, when you could simply do linear regression instead? In fact, one of the defining features of neural networks is their ability to chain an unlimited (in theory) number of layers. Of these, all but the output layer may be referred to as “hidden” layers, although from the point of view of someone who uses a deep learning framework such as torch, they are not that *hidden* after all.

Let's say we want our network to have one hidden layer. Its size, meaning, the number of *units* it has, will be an important factor in determining the network's power. This number is reflected in the weight matrix we create: A layer with eight units will need a weight matrix with eight columns.

![](images/comp06_7.jpg)

Each unit has its own value for bias, too.

![](images/comp06_8.jpg)

Just like we saw before, the hidden layer will multiply the input it receives by the weights and add the bias. That is, it applies the function *f* displayed above. Then, another function is applied. This function receives its input from the hidden layer and produces the final output. In a nutshell, what is happening here is function composition: Calling the second function *g*, the overall transformation is *g*(*f*(**X**), or *g*^∘*f*.

For *g* to yield an output analogous to the single-layer architecture above, its weight matrix has to take the eight-column hidden layer to a single column. That is, w2 looks like this:

![](images/comp06_9.jpg)

The bias, b2, is a single value, like b1:

![](images/comp06_10.jpg)

Of course, there is no reason to stop at *one* hidden layer, and once we've built up the complete apparatus, please feel invited to experiment with the code. But first, we need to add in a few other types of components. For one, with our most recent architecture, what we're doing is chain, or compose, functions – which is good. But all these functions are doing is add and multiply, implying that they are linear. The power of neural networks, however, is usually associated with *nonlinearity*. Why?

## 6.3 Activation Functions

Imagine, for a moment, that we had a network with three layers, and all each layer did was multiply its input by its weight matrix. (Having a bias term doesn't really change anything. But it makes the example more complex, so we're “abstracting it out”.)

This gives us a chain of matrix multiplications: *f*(**X**) = ((**X****W**[1])**W**[2])**W**[3]. Now, this can be rearranged so that all the weight matrices are multiplied together before application to **X**: *f*(**X**) = **X**(**W**[1]**W**[2]**W**[3]). Thus, this three-layer network can be simplified to a single-layer one, where *f*(**X**) = **X****W**[4]. And now, we have lost all advantages associated with deep neural networks.

This is where activation functions, sometimes called “nonlinearities”, come in. They introduce non-linear operations that cannot be modeled by matrix multiplication. Historically, the prototypical activation function has been the *sigmoid*, and it's still extremely important today. Its constitutive action is to squish its input between zero and one, yielding a value that can be interpreted as a probability. But in regression, this is not usually what we want, and neither would it be for most hidden layers.

Instead, the most-used activation function inside a network is the so-called *ReLU*, or Rectified Linear Unit. This is a long name for something rather straightforward: All negative values are set to zero. In torch, this can be accomplished using the relu() function:

![](images/comp06_11.jpg)![](images/comp06_12.jpg)

Why would this be nonlinear? One criterion for a linear function is that when you have two inputs, it doesn't matter if you first add them and then, apply the transformation, or if you start by applying the transformation independently to both inputs and then, go ahead and add them. But with ReLU, this does not work:

![](images/comp06_13.jpg)![](images/comp06_14.jpg)![](images/comp06_15.jpg)![](images/comp06_16.jpg)

The results are not the same.

Wrapping up so far, we've talked about how to code layers and activation functions. There is just one further concept to discuss before we can build the complete network. This is the loss function.

## 6.4 Loss Functions

Put abstractly, the loss is a measure of how far away we are from our goal. When minimizing a function, like we did in the previous chapter, this is the difference between the current function value and the smallest value it can take. With neural networks, we are free to choose a suitable loss function as we like, provided it matches our task. For regression-type tasks, this often will be mean squared error (MSE), although it doesn't have to be. For example, there could be reasons to use mean absolute error instead.

In torch, computation of mean squared error is a one-liner:

![](images/comp06_17.jpg)![](images/comp06_18.jpg)

As soon as we have the loss, we'll be able to update the weights, subtracting a fraction of its gradient. We've already seen how to do this in the last chapter, and will see it again shortly.

We now take the pieces discussed and put them together.

## 6.5 Implementation

We split this into three parts. This way, when later we refactor individual components to make use of higher-level torch functionality, it will be easier to see the areas where encapsulation and modularization are occurring.

### 6.5.1 Generate random data

Our example data consist of one hundred observations. The input, x, has three features; the target, y, just one. y is generated from x, but with some noise added.

![](images/comp06_19.jpg)

Next, the network.

### 6.5.2 Build the network

The network has two layers: a hidden layer and the output layer. This means that we need two weight matrices and two bias tensors. For no special reason, the hidden layer here has thirty-two units:

![](images/comp06_20.jpg)

With their current values – results of random initialization – those weights and biases won't be of much use. Time to train the network.

### 6.5.3 Train the network

Training the network means passing the input through its layers, calculating the loss, and adjusting the parameters (weights and biases) in a way that predictions improve. These activities we keep repeating until performance seems sufficient (which, in real-life applications, would have to be defined very carefully). Technically, each repeated application of these steps is called an *epoch*.

Just like with function minimization, deciding on a suitable learning rate (the fraction of the gradient to subtract) needs some experimentation.

Looking at the below training loop, you see that, logically, it consists of four parts:

*   do a forward pass, yielding the network's predictions (if you dislike the one-liner, feel free to split it up);

*   compute the loss (this, too, being a one-liner – we merely added some logging);

*   have *autograd* calculate the gradient of the loss with respect to the parameters; and

*   update the parameters accordingly (again, taking care to wrap the whole action in with_no_grad(), and zeroing the grad fields on every iteration).

![](images/comp06_21.jpg)![](images/comp06_22.jpg)

The loss decreases quickly at first, and then, not so rapidly anymore. But this example was not created to exhibit magnificent performance; the idea was to show how few lines of code are needed to build a “real” neural network.

Now, the layers, the loss, the parameter updates – all that is still pretty “raw”: It's (literally) *just tensors*. For such a small network this works fine, but it would get cumbersome pretty fast for more complex designs. The following two chapters, thus, will show how to abstract away weights and biases into neural network *modules*, swap self-made loss functions with built-in ones, and get rid of the verbose parameter update routine.

# 7Modules

DOI: [10.1201/9781003275923-7](https://doi.org/10.1201/9781003275923-7)

In the last chapter, we built a neural network for a regression task. There were two distinct types of operations: linear and non-linear.

In the non-linear category, we had ReLU activation, expressed as a straightforward function call: nnf_relu(). Activation functions are *functions*: Given input **x**, they return output **y** every time. In other words, they are deterministic. It's different with the linear part, though.

The linear part in the regression network was implemented as multiplication by a matrix – the weight matrix – and addition of a vector (the bias vector). With operations like that, results inevitably depend on the actual values stored in the respective tensors. Put differently, the operation is *stateful*.

Whenever there is state involved, it helps to encapsulate it in an object, freeing the user from manual management. This is what torch's *modules* do.

Note that term, *modules*. In torch, a module can be of any complexity, ranging from basic *layers* – like the nn_linear() we are going to introduce in a minute – to complete *models* consisting of many such layers. Code-wise, there is no difference between “layers” and “models”. This is why in some texts, you'll see “module” used throughout. In this book, I'll mostly stay with the common terminology of layers and models, as it maps more closely to how things appear conceptually.

Back to the *why* of modules. In addition to encapsulation, there is another reason for providing layer objects: Not all often-used layers are as light-weight as nn_linear() is. We'll quickly mention a few others at the end of the next section, reserving a complete introduction to later chapters of this book.

## 7.1 Built-in nn_module()s

In torch, a linear layer is created using nn_linear(). nn_linear() expects (at least) two arguments: in_features and out_features. Let's say your input data has fifty observations with five features each; that is, it is of size 50 × 5\. You want to build a hidden layer with sixteen units. Then in_features is 5, and out_features is 16\. (The same 5 and 16 would constitute the number of rows/columns in the weight matrix if you built one yourself.)

![](images/comp07_1.jpg)

Once created, the module readily informs you about its parameters:

![](images/comp07_2.jpg)![](images/comp07_3.jpg)

Encapsulation doesn't keep us from inspecting the weight and bias tensors:

![](images/comp07_4.jpg)![](images/comp07_5.jpg)![](images/comp07_6.jpg)![](images/comp07_7.jpg)

At this point, I need to ask for your indulgence. You've probably noticed that torch reports the weight matrix as being of size 16 × 5, not 5 × 16, like we said you'd create it when coding from scratch. This is due to an implementation detail inherited from the underlying C++ implementation, libtorch. For performance reasons, libtorch's linear module stores the weight and bias tensors in *transposed* form. On the R side, all we can do is explicitly point you to it and thereby, hopefully, alleviate the confusion.

Let's go on. To apply this module to input data, just “call” it like a function:

![](images/comp07_8.jpg)![](images/comp07_9.jpg)

So that's the forward pass. How about gradient computation? Previously, when creating a tensor that we wanted to figure as a “source” in gradient computation, we had to let torch know explicitly, passing requires_grad = TRUE. No such thing is required for built-in nn_module()s. We can immediately check that output knows what to do on backward():

![](images/comp07_10.jpg)![](images/comp07_11.jpg)

To be sure though, let's calculate some “dummy” loss based on output, and call backward(). We see that now, the linear module's weight tensor has its grad field populated:

![](images/comp07_12.jpg)![](images/comp07_13.jpg)

Thus, once you work with nn_modules, torch automatically assumes that you'll want gradients computed.

nn_linear(), straightforward though it may be, is an essential building block encountered in most every model architecture. Others include:

*   nn_conv1d(), nn_conv2d(), and nn_conv3d(), the so-called *convolutional* layers that apply filters to input data of varying dimensionality,

*   nn_lstm() and nn_gru(), the *recurrent* layers that carry through a state,

*   nn_embedding() that is used to embed categorical data in high-dimensional space,

*   and more.

## 7.2 Building up a Model

The built-in nn_module()s give us *layers*, in usual speak. How do we combine those into *models*? Using the “factory function” nn_module(), we can define models of arbitrary complexity. But we may not always need to go that way.

### 7.2.1 Models as sequences of layers: nn_sequential()index{nn_sequential()}

If all our model should do is propagate straight through the layers, we can use nn_sequential() to build it. Models consisting of all linear layers are known as *Multi-Layer Perceptrons*index{Multi-Layer Perceptron (MLP)} (MLPs). Here is one:

![](images/comp07_14.jpg)

Take a close look at the layers involved. We've already seen nnf_relu(), the *function* that implements ReLU activation. (The f in nnf_ stands for functional.) Below, nn_relu, like nn_linear(), is a module, that is, an object. This is because nn_sequential() expects all its arguments to be modules.

Just like the built-in modules, you can apply this model to data by just *calling* it:

![](images/comp07_15.jpg)![](images/comp07_16.jpg)

The single call triggered a complete forward pass through the network. Analogously, calling backward() will back-propagate through all the layers.

What if you need the model to chain execution steps in a non-sequential way?

### 7.2.2 Models with custom logic

As already hinted at, this is where you use nn_module().

nn_module() creates constructors for custom-made R6 objects. Below, my_linear() is such a constructor. When called, it will return a linear module similar to the built-in nn_linear().

Two methods should be implemented in defining a constructor: initialize() and forward(). initialize() creates the module object's fields, that is, the objects or values it “owns” and can access from inside any of its methods. forward() defines what should happen when the module is called on the input:

![](images/comp07_17.jpg)

Note the use of nn_parameter(). nn_parameter() makes sure that the passed-in tensor is registered as a module *parameter*, and thus, is subject to backpropagation by default.

To instantiate the newly-defined module, call its constructor:

![](images/comp07_18.jpg)![](images/comp07_19.jpg)

Granted, in this example, there really is no *custom logic* we needed to define our own module for. But here, you have a template applicable to any use case. Later, we'll see definitions of initialize() and forward() that are more complex, and we'll encounter additional methods defined on modules. But the basic mechanism will remain the same.

At this point, you may feel like you'd like to rewrite last chapter's neural network using modules. Feel free to do so! Or maybe wait until, in the next chapter, we'll have learned about *optimizer*s, and built-in loss functions. Once we're done, we'll return to our two examples, function minimization and the regression network. Then, we'll be removing all do-it-yourself pieces rendered superfluous by torch.

# 8Optimizers

DOI: [10.1201/9781003275923-8](https://doi.org/10.1201/9781003275923-8)

By now, we've gone into quite some detail on tensors, automatic differentiation, and modules. In this chapter, we look into the final major concept present in core torch: *optimizers*. Where modules encapsulate layer and model logic, optimizers do the same for optimization strategies.

Let's start by pondering why having optimizer objects is so useful.

## 8.1 Why Optimizers?

To this question, there are two main types of answer. First, the technical one.

If you look back at how we coded our first neural network, you'll see that we proceeded like this:

*   compute predictions (forward pass),

*   calculate the loss,

*   have *autograd* compute partial derivatives (calling loss$backward()), and

*   update the parameters, subtracting from each some fraction of the gradient.

Here is how that last part looked:

![](images/comp08_1.jpg)

Now this was a small network – imagine having to code such logic for architectures with tens or hundreds of layers! Surely this can't be what developers of a deep learning framework want their users to do. Accordingly, weight updates are taken care of by specialized objects – the optimizers in question.

Thus, the technical type of answer concerns usability and convenience. But more is involved. With the above approach, there's hardly a way to find a good learning rate other than by trial and error. And most probably, there is not even an optimal learning rate that would be constant over the whole training process. Fortunately, a rich tradition of research has turned up at set of proven update strategies. These strategies commonly involve a *state* kept between operations. This is another reason why, just like modules, optimizers are objects in torch.

Before we look deeper at these strategies, let's see how we'd replace the above manual weight-updating process with a version that uses an optimizer.

## 8.2 Using built-in torch Optimizers

An optimizer needs to know what it's supposed to optimize. In the context of a neural network model, this will be the network's parameters. With no real difference between “model modules” and “layer modules”, however, we can demonstrate how it works using a single built-in module such as nn_linear().

Here we instantiate a gradient descent optimizer designed to work on some linear module's parameters:

![](images/comp08_2.jpg)

In addition to the always-required reference to what tensors should be optimized, optim_sgd() has just a single non-optional parameter: lr, the learning rate.

Once we have an optimizer object, parameter updates are triggered by calling its step() method. One thing remains unchanged, though. We still need to make sure gradients are not accumulated over training iterations. This means we still call zero_grad() – but this time, on the optimizer object.

This is the complete code replacing the above manual procedure:

![](images/comp08_3.jpg)

I'm sure you'll agree that usability-wise, this is an enormous improvement. Now, let's get back to our original question – why optimizers? – and talk more about the second, strategic part of the answer.

## 8.3 Parameter Update Strategies

Searching for a good learning rate by trial and error is costly. And the learning rate isn't even the only thing we're uncertain about. All it does is specify how big of a step to take. However, that's not the only unresolved question.

So far, we've always assumed that the direction of steepest descent, as given by the gradient, is the best way to go. This is not always the case, though. So we are left with uncertainties regarding both magnitude and direction of parameter updates.

Fortunately, over the last decade, there has been significant progress in research related to weight updating in neural networks. Here, we take a look at major considerations involved, and situate in context some of the most popular optimizers provided by torch.

The baseline to compare against is *gradient descent*, or *steepest descent*, the algorithm we've been using in our manual implementations of function minimization and neural-network training. Let's quickly recall the guiding principle behind it.

### 8.3.1 Gradient descent (a.k.a. steepest descent, a.k.a. stochastic gradient descent (SGD))

The gradient – the vector of partial derivatives, one for each input feature – indicates the direction in which a function increases most. Going in the opposite direction means we descend the fastest way possible. Or does it?

Unfortunately, it is not that simple. It depends on the landscape that surrounds us, or put more technically, the contours of the function we want to minimize. To illustrate, compare two situations.

The first is the one we encountered when first learning about automatic differentiation. The example there was a quadratic function in two dimensions. We didn't make a great deal out of it at the time, but an important point about this specific function was that the slope was the same in both dimensions. Under such conditions, steepest descent is optimal.

Let's verify that. The function was: *f*(*x*[1], *x*[2]) = 0.2*x*[1]² + 0.2*x*[2]² − 5, and its gradient, $\begin{bmatrix} 0.4 \\ 0.4 \end{bmatrix}$. Now say we're at point (*x*1, *x*2) = (6, 6). For each coordinate, we subtract 0.4 times its current value. Or rather, that would be if we had to use a learning rate of 1\. But we don't have to. If we pick a learning rate of 2.5, we can arrive at the minimum in a single step: (*x*[1], *x*[2]) = (6 − 2.5 * 0.4 * 6, 6 − 2.5 * 0.4 * 6) = (0, 0). See below for an illustration of what happens in each case ([Fig. 8.1](#chapter8.xhtml_fig8_1)).

![](images/fig8_1.jpg)

[Figure 8.1](#chapter8.xhtml_b8fig8_1) Steepest descent on an isotropic paraboloid, using different learning rates.

In a nutshell, thus, with a isotropic function like this – the variance being the same in both directions – it is “just” a matter of getting the learning rate right.

Now compare this to what happens if slopes in both directions are decidedly distinct.

This time, the coefficient for *x*[2] is ten times as big as that for *x*[1]: We have *f*(*x*[1], *x*[2]) = 0.2*x*[1]² + 2*x*[2]² − 5. This means that as we progress in the *x*[2] direction, the function value increases sharply, while in the *x*[1] direction, it rises much more slowly. Thus, during gradient descent, we make far greater progress in one direction than the other.

Again, we investigate what happens for different learning rates. Below, we contrast three different settings. With the lowest learning rate, the process eventually reaches the minimum, but a lot more slowly than in the symmetric case. With a learning rate just slightly higher, descent gets lost in endless zig-zagging, oscillating between positive and negative values of the more influential variable, *x*[2]. Finally, a learning rate that, again, is just minimally higher, has a catastrophic effect: The function value explodes, zig-zagging up right to infinity ([Fig. 8.2](#chapter8.xhtml_fig8_2)).

![](images/fig8_2.jpg)

[Figure 8.2](#chapter8.xhtml_b8fig8_2) Steepest descent on a non-isotropic paraboloid, using (minimally!) different learning rates.

This should be pretty convincing – even with a pretty conventional function of just two variables, steepest descent is far from being a panacea! And in deep learning, loss functions will be a *lot* less well-behaved. This is where the need for more sophisticated algorithms arises: Enter – again – optimizers.

### 8.3.2 Things that matter

Viewed conceptually, major modifications to steepest descent can be categorized by the considerations that drive them, or equivalently, by the problems they're trying to solve. Here, we focus on three such considerations.

First, instead of starting in a completely new direction every time we re-compute the gradient, we might want to keep a bit of the old direction – keep momentum, to use the technical term. This should help avoiding the inefficient zig-zagging seen in the example above.

Second, looking back at just that example of minimizing a non-symmetric function … Why, really, should we be constrained to using the same learning rate for all variables? When it's evident that all variables don't vary to the same degree, why don't we update them in individually appropriate ways?

Third – and this is a fix for problems that only arise once you've taken actions to reduce the learning rate for overly-impactful features – you also want to make sure that learning still progresses, that parameters still get updated.

These considerations are nicely illustrated by a few classics among the optimization algorithms.

### 8.3.3 Staying on track: Gradient descent with momentum

In gradient descent with momentum, we don't *directly* use the gradient to update the weights. Instead, you can picture weight updates as particles moving on a trajectory: They want to keep going in whatever direction they're going – keep their *momentum*, in physics speak – but get continually deflected by collisions. These “collisions” are friendly nudges to, please, keep into account the gradient at the *now current* position. These dynamics result in a two-step update logic.

In the below formulas, the choice of symbols reflects the physical analogy. **x** is the position, “where we're at” in parameter space – or more simply, the current values of the parameters. Time evolution is captured by superscripts, with **y**^((*k*)) representing the state of variable **y** at the current time, *k*. The instantaneous velocity at time *k* is just what is measured by the gradient, **g**^((*k*)). But in updating position, we won't directly make use of it. Instead, at each iteration, the update velocity is a combination of old velocity – weighted by *momentum* parameter *m* – and the freshly-computed gradient (weighted by the learning rate). Step one of the two-step logic captures this strategy:

$$\begin{array}{r} {\mathbf{v}^{(k + 1)} = m\,\mathbf{v}^{(k)} + lr\,\mathbf{g}^{(k)}} \end{array}$$(8.1)

The second step then is the update of **x** due to this “compromise” velocity **v**.

$$\begin{array}{r} {\mathbf{x}^{(k + 1)} = \mathbf{x}^{(k)} - \mathbf{v}^{(k + 1)}} \end{array}$$(8.2)

Besides the physics analogy, there is another one you may find useful, one that makes use of a concept prominent in time series analysis. If we choose *m* and *lr* such that they add up to 1, the result is an *exponentially weighted moving average*. (While this conceptualization, I think, helps understanding, in practice there is no necessity to have *m* and *lr* summing to 1, though).

Now, let's return to the non-isotropic paraboloid, and compare SGD with and without momentum. For the latter (bright curve), I'm using a combination of *l**r* = 0.5 and *m**u* = 0.1. For SGD – dark curve – the learning rate is the “good one” from the figure above. Definitely, SGD with momentum requires far fewer steps to reach the minimum ([Fig. 8.3](#chapter8.xhtml_fig8_3)).

![](images/fig8_3.jpg)

[Figure 8.3](#chapter8.xhtml_b8fig8_3) SGD with momentum (white), compared with vanilla SGD (gray).

### 8.3.4 Adagrad

Can we do better yet? Now, we know that in our running example, it is really the fact that one feature changes much faster than the other that slows down optimization. Having separate learning rates per parameter thus clearly seems like a thing we want. In fact, most of the optimizers popular in deep learning have per-parameter learning rates. But how would you actually determine those?

This is where different algorithms differ. Adagrad, for example, divides each parameter update by the cumulative sum of its partial derivatives (squared, to be precise), where “cumulative” means we're keeping track of them since the very first iteration. If we call that “accumulator variable” *s*, refer to the parameter in question by *i*, and count iterations using *k*, this gives us the following formula for keeping *s* updated:

$$\begin{array}{r} {s_{i}^{(k)} = {\sum\limits_{j = 1}^{k}{(g_{i}^{(j)})}^{2}}} \end{array}$$(8.3)

(By the way, feel free to skip over the formulas if you don't like them. I'm doing my best to communicate what they do in words, so you shouldn't miss out on essential information.)

Now, the update rule for each parameter subtracts a portion of the gradient, as did vanilla steepest descent – but this time, that portion is determined not just by the (global) learning rate, but also, by the aforementioned cumulative sum of squared partials. The bigger that sum – that is, the bigger the gradients have been during training – the smaller the adjustment:[¹](#chapter8.xhtml_fn8_1)

$$\begin{array}{r} {x_{i}^{(k + 1)} = x_{i}^{(k)} - \frac{lr}{\epsilon + \sqrt{s_{i}^{(k)}}}\, g_{i}^{(k)}} \end{array}$$(8.4)

The net effect of this strategy is that, if a parameter has consistently high gradients, its influence is played down. Parameters with, habitually, tiny gradients, on the other hand, can be sure to receive a lot of attention once that changes.

With this algorithm, the global learning rate, *lr*, is of lesser importance. In our running example, it turns out that for best results, we can (and should) use a very high learning rate: 3.7! Here ([Fig. 8.4](#chapter8.xhtml_fig8_4)) is the result, again comparing with vanilla gradient descent (gray curve):

![](images/fig8_4.jpg)

[Figure 8.4](#chapter8.xhtml_b8fig8_4) Adagrad (white), compared with vanilla SGD (gray).

In our example, thus, Adagrad performs excellently. But in training a neural network, we tend to run *a lot* of iterations. Then, with the way gradients are accumulated, the effective learning rate decreases more and more, and a dead end is reached.

Are there other ways to have individual, per-parameter learning rates?

### 8.3.5 RMSProp

RMSProp replaces the cumulative-gradient strategy found in Adagrad with a weighted-average one. At each point, the “bookkeeping”, per-parameter variable *s*[*i*] is a weighted average of its previous value and the previous (squared) gradient:

$$\begin{array}{r} {s_{i}^{(k + 1)} = \gamma\, s_{i}^{(k)} + (1 - \gamma)\,{(g_{i}^{(k)})}^{2}} \end{array}$$(8.5)

The update then looks as with Adagrad:

$$\begin{array}{r} {x_{i}^{(k + 1)} = x_{i}^{(k)} - \frac{lr}{\epsilon + \sqrt{s_{i}^{(k)}}}\, g_{i}^{(k)}} \end{array}$$(8.6)

In this way, each parameter update gets weighted appropriately, without learning slowing down overall.

Here is the result, again compared against the SGD baseline ([Fig. 8.5](#chapter8.xhtml_fig8_5)):

![](images/fig8_5.jpg)

[Figure 8.5](#chapter8.xhtml_b8fig8_5) RMSProp (white), compared with vanilla SGD (gray).

As of today, RMSProp is one of the most-often used optimizers in deep learning, with probably just Adam – to be introduced next – being more popular.

### 8.3.6 Adam

Adam combines two concepts we've already seen: momentum – to keep “on track” – and parameter-dependent updates, to avoid excessive dependence on fast-changing parameters. The logic is like this.[²](#chapter8.xhtml_fn8_2)

For one, just like in SGD with momentum, we keep an exponentially weighted average of gradients. Here the weighting coefficient, *γ*[*v*], is usually set to 0.9.

$$\begin{array}{r} {v_{i}^{(k + 1)} = \gamma_{v}\, v_{i}^{(k)} + (1 - \gamma_{v})\, g_{i}^{(k)}} \end{array}$$(8.7)

Also, like in RMSProp, there is an exponentially weighted average of squared gradients, with weighting coefficient *γ*[*s*] usually set to 0.999.

$$\begin{array}{r} {s_{i}^{(k + 1)} = \gamma_{s}\, s_{i}^{(k)} + (1 - \gamma_{s})\,{(g_{i}^{(k)})}^{2}} \end{array}$$(8.8)

The parameter updates now make use of that information in the following way. The velocity determines the direction of the update, while both velocity and magnitude of gradients (together with the learning rate, *lr*) determine its size:

$$\begin{array}{r} {x_{i}^{(k + 1)} = x_{i}^{(k)} - \frac{lr\, v_{i}^{(k + 1)}}{\epsilon + \sqrt{s_{i}^{(k + 1)}}}\,} \end{array}$$(8.9)

Let's conclude this chapter by testing Adam on our running example ([Fig. 8.6](#chapter8.xhtml_fig8_6)).

![](images/fig8_6.jpg)

[Figure 8.6](#chapter8.xhtml_b8fig8_6) Adam (white), compared with vanilla SGD (gray).

Next, we head on to loss functions, the last building block to look at before we re-factor the regression network and function minimization examples to benefit from torch modules and optimizers.

# 9Loss Functions

DOI: [10.1201/9781003275923-9](https://doi.org/10.1201/9781003275923-9)

The concept of a loss function is essential to machine learning. At any iteration, the current loss value indicates how far the estimate is from the target. It is then used to update the parameters in a direction that will decrease the loss.

In our applied example, we already have made use of a loss function: mean squared error, computed manually as

![](images/comp09_1.jpg)

As you might expect, here is another area where this kind of manual effort is not needed.

In this final conceptual chapter before we re-factor our running examples, we want to talk about two things: First, how to make use of torch's built-in loss functions. And second, what function to choose.

## 9.1 torch Loss Functions

In torch, loss functions start with nn_ or nnf_.

Using nnf_, you directly *call a function*. Correspondingly, its arguments (estimate and target) both are tensors. For example, here is nnf_mse_loss(), the built-in analog to what we coded manually:

![](images/comp09_2.jpg)![](images/comp09_3.jpg)

With nn_, in contrast, you create an object:

![](images/comp09_4.jpg)

This object can then be called on tensors to yield the desired loss:

![](images/comp09_5.jpg)![](images/comp09_6.jpg)

Whether to choose object or function is mainly a matter of preference and context. In larger models, you may end up combining several loss functions, and then, creating loss objects can result in more modular, and more maintainable code. In this book, I'll mainly use the first way, unless there are compelling reasons to do otherwise.

On to the second question.

## 9.2 What Loss Function Should I Choose?

In deep learning, or machine learning overall, most applications aim to do one (or both) of two things: predict a numerical value, or estimate a probability. The regression task of our running example does the former; real-world applications might forecast temperatures, infer employee churn, or predict sales. In the second group, the prototypical task is *classification*. To categorize, say, an image according to its most salient content, we really compute the respective probabilities. Then, when the probability for “dog” is 0.7, while that for “cat” is 0.3, we say it's a dog.

### 9.2.1 Maximum likelihood

In both classification and regression, the most used loss functions are built on the *maximum likelihood* principle. Maximum likelihood means: We want to choose model parameters in a way that the *data*, the things we have observed or could have observed, are maximally likely. This principle is not “just” fundamental, it is also intuitively appealing. Imagine a simple example.

Say we have the values 7.1, 22.14, and 11.3, and we know that the underlying process follows a normal distribution. Then it is much more likely that these data have been generated by a distribution with mean 14 and standard deviation 7 than by one with mean 20 and standard deviation 1.

### 9.2.2 Regression

In regression (that implicitly assumes the target distribution to be normal[¹](#chapter9.xhtml_fn9_1)), to maximize likelihood, we just keep using mean squared error – the loss we've been computing all along. Maximum likelihood estimators have all kinds of desirable statistical properties. However, in concrete applications, there may be reasons to use different ones.

For example, say a dataset has outliers where, for some reason, prediction and target are found to be deviating substantially. Mean squared error will allocate high importance to these outliers. In such cases, possible alternatives are mean absolute error (nnf_l1_loss()) and smooth L1 loss (nn_smooth_l1_loss()). The latter is a mixture type that, by default, computes the absolute (L1) error, but switches to squared (L2) error whenever the absolute errors get very small.

### 9.2.3 Classification

In classification, we are comparing two *distributions*. The estimate is a probability by design, and the target can be viewed as one, too. In that light, maximum likelihood estimation is equivalent to minimizing the Kullback-Leibler divergence (KL divergence).

KL divergence is a measure of how two distributions differ. It depends on two things: the likelihood of the data, as determined by some data-generating process, and the likelihood of the data under the model. In the machine learning scenario, however, we are concerned only with the latter. In that case, the criterion to be minimized reduces to the *cross-entropy* between the two distributions. And cross-entropy loss is exactly what is commonly used in classification tasks.

In torch, there are several variants of loss functions that calculate cross-entropy. With this topic, it's nice to have a quick reference around; so here is a quick lookup table ([Table 9.1](#chapter9.xhtml_tbl9_1) abbreviates the – rather long-ish – function names; see [Table 9.2](#chapter9.xhtml_tbl9_2) for the mapping):

[Table 9.1](#chapter9.xhtml_b9tbl9_1) Loss functions, by type of data they work on (binary vs. multi-class) and expected input (raw scores, probabilities, or log probabilities).

|  | Data |  | Input |  |  |
| --- | --- | --- | --- | --- | --- |
|  | binary | multi-class | raw scores | probabilities | log probs |
| --- | --- | --- | --- | --- | --- |
| *BCeL* | Y |  | Y |  |  |
| *Ce* |  | Y | Y |  |  |
| *BCe* | Y |  |  | Y |  |
| *Nll* |  | Y |  |  | Y |

[Table 9.2](#chapter9.xhtml_b9tbl9_2) Abbreviations used to refer to torch loss functions.

| *BCeL* | nnf_binary_cross_entropy_with_logits() |
| --- | --- |
| *Ce* | nnf_cross_entropy() |
| *BCe* | nnf_binary_cross_entropy() |
| *Nll* | nnf_nll_loss() |

To pick the function applicable to your use case, there are two things to consider.

First, are there just two possible classes (“dog vs. cat”, “person present/person absent”, etc.), or are there several?

And second, what is the type of the estimated values? Are they raw scores (in theory, any value between plus and minus infinity)? Are they probabilities (values between 0 and 1)? Or (finally) are they log probabilities, that is, probabilities to which a logarithm has been applied? (In the final case, all values should be either negative or equal to zero.)

#### 9.2.3.1 Binary data

Starting with binary data, our example classification vector is a sequence of zeros and ones. When thinking in terms of probabilities, it is most intuitive to imagine the ones standing for presence, the zeros for absence of one of the classes in question – cat or no cat, say.

![](images/comp09_7.jpg)

The raw scores could be anything. For example:

![](images/comp09_8.jpg)

To turn these into probabilities, all we need to do is pass them to nnf_sigmoid(). nnf_sigmoid() squishes its argument to values between zero and one:

![](images/comp09_9.jpg)![](images/comp09_10.jpg)

From the above table, we see that given unnormalized_estimate and probability_estimate, we can use both as inputs to a loss function – but we have to choose the appropriate one. Provided we do that, the output has to be the same in both cases.

Let's see (raw scores first):

![](images/comp09_11.jpg)![](images/comp09_12.jpg)

And now, probabilities:

![](images/comp09_13.jpg)![](images/comp09_14.jpg)

That worked as expected. What does this mean in practice? It means that when we build a model for binary classification, and the final layer computes an un-normalized score, we don't need to attach a sigmoid layer to obtain probabilities. We can just call nnf_binary_cross_entropy_with_logits() when training the network. In fact, doing so is the preferred way, also due to reasons of numerical stability.

#### 9.2.3.2 Multi-class data

Moving on to multi-class data, the most intuitive framing now really is in terms of (several) *classes*, not presence or absence of a single class. Think of classes as class indices (maybe indexing into some look-up table). Being indices, technically, classes start at 1:

![](images/comp09_15.jpg)

In the multi-class scenario, raw scores are a two-dimensional tensor. Each row contains the scores for one observation, and each column corresponds to one of the classes. Here's how the raw estimates could look:

![](images/comp09_16.jpg)

As per the above table, given this estimate, we should be calling nnf_cross_entropy() (and we will, when below we compare results).

So that's the first option, and it works exactly as with binary data. For the second, there is an additional step.

First, we again turn raw scores into probabilities, using nnf_softmax(). For most practical purposes, nnf_softmax() can be seen as the multi-class equivalent of nnf_sigmoid(). Strictly though, their effects are not the same. In a nutshell, nnf_sigmoid() treats low-score and high-score values equivalently, while nnf_softmax() exacerbates the distances between the top score and the remaining ones (“winner takes all”).

![](images/comp09_17.jpg)![](images/comp09_18.jpg)

The second step, the one that was not required in the binary case, consists in transforming the probabilities to log probabilities. In our example, this could be accomplished by calling torch_log() on the probability_estimate we just computed. Alternatively, both steps together are taken care of by nnf_log_softmax():

![](images/comp09_19.jpg)![](images/comp09_20.jpg)

Now that we have estimates in both possible forms, we can again compare results from applicable loss functions. First, nnf_cross_entropy() on the raw scores:

![](images/comp09_21.jpg)![](images/comp09_22.jpg)

And second, nnf_nll_loss() on the log probabilities:

![](images/comp09_23.jpg)![](images/comp09_24.jpg)

Application-wise, what was said for the binary case applies here as well: In a multi-class classification network, there is no need to have a softmax layer at the end.

Before we end this chapter, let's address a question that might have come to mind. Is not binary classification a sub-type of the multi-class setup? Should we not, in that case, arrive at the same result, whatever the method chosen?

#### 9.2.3.3 Check: Binary data, multi-class method

Let's see. We re-use the binary-classification scenario employed above. Here it is again:

![](images/comp09_25.jpg)![](images/comp09_26.jpg)

We hope to get the same value doing things the multi-class way. We already have the probabilities (namely, probability_estimate); we just need to put them into the “observation by class” format expected by nnf_nll_loss():

![](images/comp09_27.jpg)

Now, we still want to apply the logarithm. And there is one other thing to be taken care of: In the binary setup, classes were coded as probabilities (either 0 or 1); now, we're dealing with indices. This means we add 1 to the target tensor:

![](images/comp09_28.jpg)

Finally, we can call nnf_nll_loss():

![](images/comp09_29.jpg)![](images/comp09_30.jpg)

There we go. The results are indeed the same.

# 10Function Minimization with L-BFGS

DOI: [10.1201/9781003275923-10](https://doi.org/10.1201/9781003275923-10)

Now that we've become acquainted with torch modules and optimizers, we can go back to the two tasks we have already approached without either: function minimization, and training a neural network. Again, we start with minimization, and leave the network to the next chapter.

Thinking back to what we did when minimizing the Rosenbrock function, in essence it was this:

1.  Define a tensor to hold the parameter to be optimized, namely, the **x**-position where the function attains its minimum.

2.  Iteratively update the parameter, subtracting a fraction of the current gradient.

While as a strategy, this was straightforward, a problem remained: How big a fraction of the gradient should we subtract? It's exactly here that optimizers come in useful.

## 10.1 Meet L-BFGS

So far, we've only talked about the kinds of optimizers often used in deep learning – stochastic gradient descent (SGD), SGD with momentum, and a few classics from the *adaptivelearning rate* family: RMSProp, Adadelta, Adagrad, Adam. All these have in common one thing: They only make use of the *gradient*, that is, the vector of first derivatives. Accordingly, they are all *first-order* algorithms. This means, however, that they are missing out on helpful information provided by the *Hessian*, the matrix of second derivatives.

### 10.1.1 Changing slopes

First derivatives tell us about the *slope* of the landscape: Does it go up? Does it go down? How much so? Going a step further, second derivatives encode how much that slope *changes*.

Why should that be important?

Assume we're at point **x**[*n*], and have just decided on a suitable descent direction. We take a step, of length determined by some pre-chosen learning rate, all set to arrive at point **x**[*n* + 1]. What we don't know is how the slope will have changed by the time we'll have gotten there. Maybe it's become much flatter in the meantime: In this case, we'll have gone way too far, overshooting and winding up in a far-off area where anything could have happened in-between (including the slope going *up* again!).

We can illustrate this on a function of a single variable. Take a parabola, such as

$$\begin{array}{r} {y = 10x^{2}} \end{array}$$

Its derivative is $\frac{dy}{dx} = 20x$. If our current *x* is, say, 3, and we work with a learning rate of 0.1, we'll subtract 20 * 3 * 0.1 = 6, winding up at −3.

But say we had slowed down at 2 and inspected the current slope. We'd have seen that there, the slope was less steep; in fact, when at that point, we should just have subtracted 20 * 2 * 0.1 = 4.

By sheer luck, this “close-your-eyes-and-jump” strategy can still work out – *if* we happen to be using just the right learning rate for the function in question. (At the chosen learning rate, this would have been the case for a different parabola, *y* = 5*x*², for example.) But wouldn't it make sense to include second derivatives in the decision from the outset?

Algorithms that do this form the family of Newton methods. First, we look at their “purest” specimen, which best illustrates the principle but seldom is feasible in practice.

### 10.1.2 Exact Newton method

In higher dimensions, the exact Newton method multiplies the gradient by the inverse of the Hessian, thus scaling the descent direction coordinate-by-coordinate. Our current example has just a single independent variable; so this means for us: take the first derivative, and divide by the second.

We now have a scaled gradient – but what portion of it should we subtract? In its original version, the exact Newton method does not make use of a learning rate, thus freeing us of the familiar trial-and-error game. Let's see, then: In our example, the second derivative is 20, meaning that at *x* = 3 we have to subtract (20 * 3)/20 = 3. Voilà, we end up at 0, the location of the minimum, in a single step.

Seeing how that turned out just great, why don't we do it all the time? For one, it will work perfectly only with quadratic functions, like the one we chose for the demonstration. In other cases, it, too, will normally need some “tuning”, for example, by using a learning rate here as well.

But the main reason is another one. In more realistic applications, and certainly in the areas of machine learning and deep learning, computing the inverse of the Hessian at every step is way too costly. (It may, in fact, not even be possible.) This is where *approximate*, a.k.a. *Quasi-Newton*, methods come in.

### 10.1.3 Approximate Newton: BFGS and L-BFGS

Among approximate Newton methods, probably the most-used is the *Broyden-Goldfarb-Fletcher-Shanno* algorithm, or *BFGS*. Instead of continually computing the exact inverse of the Hessian, it keeps an iteratively-updated approximation of that inverse. BFGS is often implemented in a more memory-friendly version, referred to as *Limited-Memory BFGS* (*L-BFGS*). This is the one provided as part of the core torch optimizers.

Before we get there, though, there is one last conceptual thing to discuss.

### 10.1.4 Line search

Like their exact counterpart, approximate Newton methods can work without a learning rate. In that case, they compute a descent direction and follow the scaled gradient as-is. We already talked about how, depending on the function in question, this can work more or less well. When it does not, there are two things one could do: Firstly, take small steps, or put differently, introduce a learning rate. And secondly, do a *line search*.

With line search, we spend some time evaluating how far to follow the descent direction. There are two principal ways of doing this.

The first, *exact* line search, involves yet another optimization problem: Take the current point, compute the descent direction, and hard-code them as givens in a *second* function that depends only on the learning rate. Then, differentiate this function to find *its* minimum. The solution will be the learning rate that optimizes the step length taken.

The alternative strategy is to do an approximate search. By now, you're probably not surprised: Just as approximate Newton is more realistically feasible than exact Newton, approximate line search is more practicable than exact line search.

For line search, approximating the best solution means following a set of proven heuristics. Essentially, we look for something that is *justgood enough*. Among the most established heuristics are the *Strong Wolfe conditions*, and this is the strategy implemented in torch's optim_lbfgs(). In the next section, we'll see how to use optim_lbfgs() to minimize the Rosenbrock function, both with and without line search.

## 10.2 Minimizing the Rosenbrock Function with optim_lbfgs()

Here is the Rosenbrock function again:

![](images/comp10_1.jpg)

In our manual minimization efforts, the procedure was the following. A one-time action, we first defined the parameter tensor destined to hold the current **x**:

![](images/comp10_2.jpg)

Then, we iteratively executed the following operations:

1.  Calculate the function value at the current **x**.

2.  Compute the gradient of that value at the position in question.

3.  Subtract a fraction of the gradient from the current **x**.

How, if so, does that blueprint change?

The first step remains unchanged. We still have

![](images/comp10_3.jpg)

The second step stays the same, as well. We still call backward() directly on the output tensor:

![](images/comp10_4.jpg)

This is because an optimizer does not *compute* gradients; it *decides what to do with the gradient* once it's been computed.

What changes, thus, is the third step, the one that also was the most cumbersome. Now, it is the optimizer that applies the update. To be able to do that, there is a prerequisite: Prior to starting the loop, the optimizer will need to be told which parameter it is supposed to work on. In fact, this is so important that you can't even create an optimizer without passing it that parameter:

![](images/comp10_5.jpg)

In the loop, we now call the step() method on the optimizer object to update the parameter. There is just one part from our manual procedure that needs to get carried over to the new way: We still need to zero out the gradient on each iteration. Just this time, not on the parameter tensor, x, but the optimizer object itself. *In principle*, this then yields the following actions to be performed on each iteration:

![](images/comp10_6.jpg)

Why “in principle”? In fact, this is what we'd write for every optimizer *but* optim_lbfgs().

For optim_lbfgs(), step() needs to be called passing in an anonymous function, a closure. Zeroing of previous gradients, function call, and gradient calculation, all these happen inside the closure:

![](images/comp10_7.jpg)

Having executed those actions, the closure returns the function value. Here is how it is called by step():

![](images/comp10_8.jpg)

Now we put it all together, add some logging output, and compare what happens with and without line search.

### 10.2.1 optim_lbfgs() default behavior

As a baseline, we first run without line search. Two iterations are enough. In the below output, you can see that in each iteration, the closure is evaluated several times. This is the technical reason we had to create it in the first place.

![](images/comp10_9.jpg)![](images/comp10_10.jpg)

To make sure we really have found the minimum, we check x:

![](images/comp10_11.jpg)![](images/comp10_12.jpg)

Can this still be improved upon?

### 10.2.2 optim_lbfgs() with line search

Let's see. Below, the only line that's changed is the one where we construct the optimizer.

![](images/comp10_13.jpg)![](images/comp10_14.jpg)

With line search, a single iteration is sufficient to reach the minimum. Inspecting the individual losses, we also see that the algorithm reduces the loss nearly every time it probes the function, which without line search, had not been the case.

# 11Modularizing the Neural Network

DOI: [10.1201/9781003275923-11](https://doi.org/10.1201/9781003275923-11)

Let's recall the network we built a few chapters ago. Its purpose was regression, but its method was not *linear*. Instead, an activation function (ReLU, for “rectified linear unit”) introduced a nonlinearity, located between the single hidden layer and the output layer. The “layers”, in this original implementation, were just tensors: weights and biases. You won't be surprised to hear that these will be replaced by *modules*.

How will the training process change? Conceptually, we can distinguish four phases: the forward pass, loss computation, backpropagation of gradients, and weight updating. Let's think about where our new tools will fit in:

*   The forward pass, instead of calling functions on tensors, will call the model.

*   In computing the loss, we now make use of torch's nnf_mse_loss().

*   Backpropagation of gradients is, in fact, the only operation that remains unchanged.

*   Weight updating is taken care of by the optimizer.

Once we've made those changes, the code will be more modular, and a lot more readable.

## 11.1 Data

As a prerequisite, we generate the data, same as last time.

![](images/comp11_1.jpg)

## 11.2 Network

With two linear layers connected via ReLU activation, the easiest choice is a sequential module, very similar to the one we saw in the introduction to modules:

![](images/comp11_2.jpg)

## 11.3 Training

Here is the updated training process. We use the Adam optimizer, a popular choice.

![](images/comp11_3.jpg)![](images/comp11_4.jpg)

In addition to shortening and streamlining the code, our changes have made a big difference performance-wise.

## 11.4 What's to Come

You now know a lot about how torch works, and how to use it to minimize a cost function in various settings: for example, to train a neural network. But for real-world applications, there is a lot more torch has to offer. The next – and most voluminous – part of the book focuses on deep learning.

# Part IIDeep Learning with torch

# 12Overview

DOI: [10.1201/9781003275923-12](https://doi.org/10.1201/9781003275923-12)

This part of the book is completely dedicated to applications of deep learning. There will be two categories of things to dive into: topics workflow-related, and topics related to domain adaptation.

Regarding workflow, we'll see how to:

*   prepare the input data in a form the model can work with;

*   effectively and efficiently train a model, monitoring progress and adjusting hyper-parameters on the fly;

*   save and load models;

*   making models generalize beyond the training data;

*   speed up training;

*   and more.

Secondly – beyond an efficient workflow – the task in question matters. Compositions of linear layers, of the type we used to learn torch in the first part, will not suffice when our goal is to model images or time series. Successful use of deep learning means tailoring model architecture to the domain in question. To that end, we start from concrete tasks, and present applicable architectures directly by example.

Concretely, the plan is the following. The upcoming two chapters will introduce you to workflow-related techniques that are indispensable in practice. You'll encounter another package, luz, that endows torch with an important layer of abstraction, and significantly streamlines the workflow. Once you know how to use it, we're all set to look at a first application: image classification. To improve on our initial results, we then back up and explore two more advanced workflow-related topics: how to improve generalization, and how to speed up training. Equipped with that knowledge, we first return to images, before extending our domain-related skills to tabular data, time series, and audio.

# 13Loading Data

DOI: [10.1201/9781003275923-13](https://doi.org/10.1201/9781003275923-13)

Our toy example, which we'll see a third (and last) version of in the next chapter, had the model train on a tiny set of data – small enough to pass all observations to the model in one go. What if that wasn't the case? Say we had 10,000 items instead, and every item was an RGB image of size 256 × 256 pixels. Even on very powerful hardware, we could not possibly train a model on the complete data all at once.

For that reason, deep-learning frameworks like torch include an input pipeline that lets you pass data to the model in *batches* – that is, subsets of observations. Involved in this process are two classes: dataset() and dataloader(). Before we look at how to construct instances of these, let's characterize them by what they're *for*.

## 13.1 Data vs. dataset() vs. dataloader() – What's the Difference?

In this book, “dataset” (variable-width font, no parentheses), or just “the data”, usually refers to things like R matrices, data.frames, and what's contained therein. A dataset() (fixed-width font, parentheses), however, is a torch object that knows how to do one thing: *deliver to the caller asingle item.* That item, usually, will be a list, consisting of one input and one target tensor. (It could be anything, though – whatever makes sense for the task. For example, it could be a single tensor, if input and target are the same. Or more than two tensors, in case different inputs should be passed to different modules.)

As long as it fulfills the above-stated contract, a dataset() is free to do whatever needs to be done. It could, for example, download data from the internet, store them in some temporary location, do some pre-processing, and when asked, return bite-sized chunks of data in just the shape expected by a certain class of models. No matter what it does in the background, all its caller cares about is that it return a single item. Its caller, that's the dataloader().

A dataloader()'s role is to feed input to the model in *batches*. One immediate reason is computer memory: Most dataset()s will be far too large to pass them to the model in one go. But there are additional benefits to batching. Since gradients are computed (and model weights updated) once per *batch*, there is an inherent stochasticity to the process, a stochasticity that helps with model training. We'll talk more about that in an upcoming chapter.

## 13.2 Using dataset()s

dataset()s come in all flavors, from ready-to-use – and brought to you by some package, torchvision or torchdatasets, say, or any package that chooses to provide access to data in torch-ready form – to fully customized (made by you, that is). Creating dataset()s is straightforward, since they are R6 objects, and there's just three methods to be implemented. These methods are:

1.  initialize(…). Parameters to initialize() are passed when a dataset() is instantiated. Possibilities include, but are not limited to, references to R data.frames, filesystem paths, download URLs, and any configurations and parameterizations expected by the dataset().

2.  .getitem(i). This is the method responsible for fulfilling the contract. Whatever it returns counts as a single item. The parameter, i, is an index that, in many cases, will be used to determine the starting position in the underlying data structure (a data.frame of file system paths, for example). However, the dataset() is not *obliged* to actually make use of that parameter. With extremely huge dataset()s, for example, or given serious class imbalance, it could instead decide to return items based on *sampling*.

3.  .length(). This, usually, is a one-liner, its only purpose being to inform about the number of available items in a dataset().

Here is a blueprint for creating a dataset():

![](images/comp13_1.jpg)

That said, let's compare three ways of obtaining a dataset() to work with, from tailor-made to maximally effortless.

### 13.2.1 A self-built dataset()

Let's say we wanted to build a classifier based on the popular iris alternative, palmerpenguins.

![](images/comp13_2.jpg)![](images/comp13_3.jpg)

In predicting species, we want to make use of just a subset of columns: bill_length_mm, bill_depth_mm, flipper_length_mm, and body_mass_g. We build a dataset() that returns exactly what is needed:

![](images/comp13_4.jpg)

Once we've instantiated a penguins_dataset(), we should immediately perform some checks. First, does it have the expected length?

![](images/comp13_5.jpg)![](images/comp13_6.jpg)

And second, do individual elements have the expected shape and data type? Conveniently, we can access dataset() items like tensor values, through indexing:

![](images/comp13_7.jpg)![](images/comp13_8.jpg)

This also works for items “further down” in the dataset() – it has to: When indexing into a dataset(), what happens in the background is a call to .getitem(i), passing along the desired position i.

Truth be told, in this case we didn't really have to build our own dataset(). With so little pre-processing to be done, there is an alternative: tensor_dataset().

### 13.2.2 tensor_dataset()

When you already have a tensor around, or something that's readily converted to one, you can make use of a built-in dataset() generator: tensor_dataset(). This function can be passed any number of tensors; each batch item is then a list of tensor values:

![](images/comp13_9.jpg)![](images/comp13_10.jpg)

In our penguins scenario, we end up with two lines of code:

![](images/comp13_11.jpg)

Admittedly though, we have not made use of all the dataset's columns. The more pre-processing you need a dataset() to do, the more likely you are to want to code your own.

Thirdly and finally, here is the most effortless possible way.

### 13.2.3 torchvision::mnist_dataset()

When you're working with packages in the torch ecosystem, chances are that they already include some dataset()s, be it for demonstration purposes or for the sake of the data themselves. torchvision, for example, packages a number of classic image datasets – among those, that archetype of archetypes, MNIST.

Since we're going to talk about image processing in a later chapter, I won't comment on the arguments to mnist_dataset() here; we do, however, include a quick check that the data delivered conform to what we'd expect:

![](images/comp13_12.jpg)![](images/comp13_13.jpg)

At this point, that is all we need to know about dataset()s – we'll encounter plenty of them in the course of this book. Now, we move on from the one to the many.

## 13.3 Using dataloader()s

Continuing to work with the newly created MNIST dataset(), we instantiate a dataloader() for it. The dataloader() will deliver pairs of images and labels in batches: thirty-two at a time. In every epoch, it will return them in different order (shuffle = TRUE):

![](images/comp13_14.jpg)

Just like dataset()s, dataloader()s can be queried about their length:

![](images/comp13_15.jpg)![](images/comp13_16.jpg)

This time, though, the returned value is not the number of items; it is the number of batches.

To loop over batches, we first obtain an iterator, an object that knows how to traverse the elements in this dataloader(). Calling dataloader_next(), we can then access successive batches, one by one:

![](images/comp13_17.jpg)![](images/comp13_18.jpg)

If you compare the batch shape of x – the image part – with the shape of an individual image (as inspected above), you see that now, there is an additional dimension in front, reflecting the number of images in a batch.

The next step is passing the batches to a model. This – in fact, this as well as the complete, end-to-end deep-learning workflow – is what the next chapter is about.

# 14Training with luz

DOI: [10.1201/9781003275923-14](https://doi.org/10.1201/9781003275923-14)

At this point in the book, you know how to train a neural network. Truth be told, though, there's some cognitive effort involved in having to remember the right execution order of steps like optimizer$zero_grad(), loss$backward(), and optimizer$step(). Also, in more complex scenarios than our running example, the list of things to actively remember gets longer.

One thing we haven't talked about yet, for example, is how to handle the usual three stages of machine learning: training, validation, and testing. Another is the question of data flow between *devices* (CPU and GPU, if you have one). Both topics necessitate additional code to be introduced to the training loop. Writing this code can be tedious, and creates a potential for mistakes.

You can see exactly what I'm referring to in the appendix at the end of this chapter. But now, I want to focus on the remedy: a high-level, easy-to-use, concise way of organizing and instrumenting the training process, contributed by a package built on top of torch: luz.

## 14.1 Que haya luz – Que haja luz – Let there be Light

A *torch* already brings some light, but sometimes in life, there is no *too bright*. luz was designed to make deep learning with torch as effortless as possible, while at the same time allowing for easy customization. In this chapter, we focus on the overall process; examples of customization will appear in later chapters.

For ease of comparison, we take our running example, and add a third version, now using luz. First, we “just” directly port the example; then, we adapt it to a more realistic scenario. In that scenario, we

*   make use of separate training, validation, and test sets;

*   have luz compute *metrics* during training/validation;

*   illustrate the use of *callbacks* to perform custom actions or dynamically change hyper-parameters during training; and

*   explain what is going on with the aforementioned *devices*.

## 14.2 Porting the Toy Example

### 14.2.1 Data

luz does not just substantially transform the code required to train a neural network; it also adds flexibility on the data side of things. In addition to a reference to a dataloader(), its fit() method accepts dataset()s, tensors, and even R objects, as we'll be able to verify soon.

We start by generating an R matrix and a vector, as before. This time though, we also wrap them in a tensor_dataset(), and instantiate a dataloader(). Instead of just 100, we now generate 1000 observations.

![](images/comp14_1.jpg)

### 14.2.2 Model

To use luz, no changes are needed to the model definition. Note, though, that we just *define* the model architecture; we never actually *instantiate* a model object ourselves.

![](images/comp14_2.jpg)

### 14.2.3 Training

To train the model, we don't write loops anymore. luz replaces the familiar *iterative* style with a *declarative* one: You tell luz what you want to happen, and like a docile sorcerer's apprentice, it sets in motion the machinery.

Concretely, instruction happens in two – required – calls.

1.  In setup(), you specify the loss function and the optimizer to use.

2.  In fit(), you pass reference(s) to the training (and optionally, validation) data, as well as the number of epochs to train for.

If the model is configurable – meaning, it accepts arguments to initialize() – a third method comes into play: set_hparams(), to be called in-between the other two. (That's hparams for hyper-parameters.) Using this mechanism, you can easily experiment with, for example, different layer sizes, or other factors suspected to affect performance.

![](images/comp14_3.jpg)

Running this code, you should see output approximately like this:

![](images/comp14_4.jpg)

Above, what we passed to fit() was the dataloader(). Let's check that referencing the dataset() would have been just as fine:

![](images/comp14_5.jpg)

Or even, torch tensors:

![](images/comp14_6.jpg)

And finally, R objects, which can be convenient when we aren't already working with tensors.

![](images/comp14_7.jpg)

In the following sections, we'll always be working with dataloader()s; but in some cases those “shortcuts” may come in handy.

Next, we extend the toy example, illustrating how to address more complex requirements.

## 14.3 A More Realistic Scenario

### 14.3.1 Integrating training, validation, and test

In deep learning, training and validation phases are interleaved. Every epoch of training is followed by an epoch of validation. Importantly, the data used in both phases have to be strictly disjoint.

In each training phase, gradients are computed and weights are changed; during validation, none of that happens. Why have a validation set, then? If, for each epoch, we compute task-relevant metrics for both partitions, we can see if we are *overfitting* to the training data: that is, drawing conclusions based on training sample specifics not descriptive of the overall population we want to model. All we have to do is two things: instruct luz to compute a suitable metric, and pass it an additional dataloader pointing to the validation data.

The former is done in setup(), and for a regression task, common choices are mean squared or mean absolute error (MSE or MAE, resp.). As we're already using MSE as our loss, let's choose MAE for a metric:

![](images/comp14_8.jpg)

The validation dataloader is passed in fit() – but to be able to reference it, we need to construct it first! So now (anticipating we'll want to have a test set, too), we split up the original 1000 observations into three partitions, creating a dataset and a dataloader for each of them.

![](images/comp14_9.jpg)![](images/comp14_9_1.jpg)

Now, we are ready to start the enhanced workflow:

![](images/comp14_10.jpg)![](images/comp14_11.jpg)

Even though both training and validation sets come from the exact same distribution, we do see a bit of overfitting. This is a topic we'll talk about more in the next chapter.

Once training has finished, the fitted object above holds a history of epoch-wise metrics, as well as references to a number of important objects involved in the training process. Among the latter is the fitted model itself – which enables an easy way to obtain predictions on the test set:

![](images/comp14_12.jpg)![](images/comp14_13.jpg)

We also want to evaluate performance on the test set:

![](images/comp14_14.jpg)![](images/comp14_15.jpg)

This workflow of training and validation in lock-step, then checking and extracting predictions on the test set is something we'll encounter times and again in this book.

### 14.3.2 Using callbacks to “hook” into the training process

At this point, you may feel that what we've gained in code efficiency, we may have lost in flexibility. Coding the training loop yourself, you can arrange for all kinds of things to happen: save model weights, adjust the learning rate … whatever you need.

In reality, no flexibility is lost. Instead, luz offers a standardized way to achieve the same goals: callbacks. Callbacks are objects that can execute arbitrary R code, at any of the following points in time:

*   when the overall training process starts or ends (on_fit_begin()/ on_fit_end());

*   when an epoch (comprising training and validation) starts or ends (on_epoch_begin()/on_epoch_end());

*   when during an epoch, the training (validation, resp.) phase starts or ends (on_train_begin()/on_train_end(); on_valid_begin()/ on_valid_end());

*   when during training (validation, resp.), a new batch is either about to be or has been processed (on_train_batch_begin()/on_train_batch_end(); on_valid_batch_begin()/on_valid_batch_end());

*   and even at specific landmarks inside the “innermost” training/validation logic, such as “after loss computation”, “after backward()” or “after step()”.

While you can implement any logic you wish using callbacks (and we'll see how to do this in a later chapter), luz already comes equipped with a very useful set. For example:

*   luz_callback_model_checkpoint() saves model weights after every epoch (or just in case of improvements, if so instructed).

*   luz_callback_lr_scheduler() activates one of torch's *learning rate schedulers*. Different scheduler objects exist, each following their own logic in dynamically updating the learning rate.

*   luz_callback_early_stopping() terminates training once model performance stops to improve. What exactly “stops to improve” should mean is configurable by the user.

Callbacks are passed to the fit() method in a list. For example, augmenting our most recent workflow:

![](images/comp14_16.jpg)

With this configuration, weights will be saved, but only if validation loss decreases. Training will halt if there is no improvement (again, in validation loss) for ten epochs. With both callbacks, you can pick any other metric to base the decision on, and the metric in question may also refer to the training set.

Here, we see early stopping happening after 111 epochs:

![](images/comp14_17.jpg)

### 14.3.3 How luz helps with devices

Finally, let's quickly mention how luz helps with device placement. Devices, in a usual environment, are the CPU and perhaps, if available, a GPU. For training, data and model weights need to be located on the same device. This can introduce complexities, and – at the very least – necessitates additional code to keep all pieces in sync.

With luz, related actions happen transparently to the user. Let's take the prediction step from above:

![](images/comp14_18.jpg)

In case this code was executed on a machine that has a GPU, luz will have detected that, and the model's weight tensors will already have been moved there. Now, for the above call to predict(), what happened “under the hood” was the following:

*   luz put the model in evaluation mode, making sure that weights are not updated.

*   luz moved the test data to the GPU, batch by batch, and obtained model predictions.

*   These predictions were then moved back to the CPU, in anticipation of the caller wanting to process them further with R. (Conversion functions like as.numeric(), as.matrix() etc. can only act on CPU-resident tensors.)

In the below appendix, you find a complete walk-through of how to implement the train-validate-test workflow by hand. You'll likely find this a lot more complex than what we did above – and it does not even bring into play metrics, or any of the functionality afforded by luz callbacks.

In the next chapter, we discuss essential ingredients of modern deep learning we haven't yet touched upon; and following that, we look at specific architectures destined to specifically handle different tasks and domains.

## 14.4 Appendix: A Train-Validate-Test Workflow Implemented by Hand

For clarity, we repeat here the two things that do *not* depend on whether you're using luz or not: dataloader() preparation and model definition.

![](images/comp14_19.jpg)

Recall that with luz, now all that separates you from watching how training and validation losses evolve is a snippet like this:

![](images/comp14_20.jpg)

Without luz, however, things to be taken care of fall into three distinct categories.

First, instantiate the network, and, if CUDA is installed, move its weights to the GPU.

![](images/comp14_21.jpg)

Second, create an optimizer.

![](images/comp14_22.jpg)

And third, the biggest chunk: In each epoch, iterate over training batches as well as validation batches, performing backpropagation when working on the former, while just passively reporting losses when processing the latter.

For clarity, we pack training logic and validation logic each into their own functions. train_batch() and valid_batch() will be called from inside loops over the respective batches. Those loops, in turn, will be executed for every epoch.

While train_batch() and valid_batch(), per se, trigger the usual actions in the usual order, note the device placement calls: For the model to be able to take in the data, they have to live on the same device. Then, for mean-squared-error computation to be possible, the target tensors need to live there as well.

![](images/comp14_23.jpg)

The loop over epochs contains two lines that deserve special attention: model$train() and model$eval(). The former instructs torch to put the model in training mode; the latter does the opposite. With the simple model we're using here, it wouldn't be a problem if you forgot those calls; however, when later we'll be using regularization layers like nn_dropout() and nn_batch_norm2d(), calling these methods in the correct places is essential. This is because these layers behave differently during evaluation and training.

![](images/comp14_24.jpg)

This completes our walk-through of manual training, and should have made more concrete my assertion that using luz significantly reduces the potential for casual (e.g., copy-paste) errors.

# 15A First Go at Image Classification

DOI: [10.1201/9781003275923-15](https://doi.org/10.1201/9781003275923-15)

## 15.1 What does It Take to Classify an Image?

Think about how we, as human beings, can say “that's a cat”, or: “this is a dog”. No conscious processing is required. (Usually, that is.)

Why? The neuroscience, and cognitive psychology, involved are definitely out of scope for this book; but on a high level, we can assume that there are at least two prerequisites: First, that our visual system be able to build up complex representations out of lower-level ones, and second, that we have a set of concepts available we can map those high-level representations to. Presumably, then, an algorithm expected to do the same thing needs to be endowed with these same capabilities.

In the context of this chapter, dedicated to image classification, the second prerequisite is satisfied gratuitously. Classification being a variant of supervised machine learning, the concepts are given by means of the targets. The first, however, is all-important. We can again distinguish two components: the capability to detect low-level features, and that to successively compose them into higher-level ones.

Take a simple example. What would be required to identify a rectangle? A rectangle consists of edges: straight-ish borders of sort where something in the visual impression (color, for example) changes. To start with, then, the algorithm would have to be able to identify a single edge. That “edge extractor”, as we might call it, is going to mark all four edges in the image. In this case, no further composition of features is needed; we can directly infer the concept.

On the other hand, assume the image were showing a house built of bricks. Then, there would be many rectangles, together forming a wall of the house; another rectangle, the door; and a few further ones, the windows. Maybe there'd be a different arrangement of edges, triangle-shaped, the roof. Meaning, an edge detector is not enough: We also need a “rectangle detector”, a “triangle detector”, a “wall detector”, a “roof detector” … and so on. Evidently, these detectors can't all be programmed up front. They'll have to be emergent properties of the algorithm: the neural network, in our case.

## 15.2 Neural Networks for Feature Detection and Feature Emergence

The way we've spelled out the requirements, a neural network for image classification needs to (1) be able to detect features, and (2) build up a hierarchy of such. Networks being networks, we can safely assume that (1) will be taken care of by a specialized layer (module), while (2) will be made possible by chaining several layers.

### 15.2.1 Detecting low-level features with cross-correlation

This chapter is about “convolutional” neural networks; the specialized module in question is the “convolutional” one. Why, then, am I talking about cross-correlation? It's because what neural-network people refer to as *convolution*, technically is *cross-correlation*. (Don't worry – I'll be making the distinction just here, in the conceptual introduction; afterwards I'll be saying “convolution”, just like everyone else.)

So why am I insisting? It is for two reasons. First, this book actually *has* a chapter on convolution – the “real one”; it figures in [part three](#part3.xhtml) right between matrix operations and the Discrete Fourier Transform. Second, while in a formal sense the difference may be small, semantically as well as in terms of mathematical status, convolution and cross-correlation are decidedly distinct. In broad strokes:

Convolution may well be the most fundamental operation in all of signal processing, fundamental in the way addition and multiplication are. It can act as a *filter*, a signal-space transformation intended to achieve a desired result. For example, a moving average filter can be programmed as a convolution. So can, however, something quite the opposite: a filter that emphasizes differences. (An edge enhancer would be an example of the latter.)

Cross-correlation, in contrast, is more specialized. It *finds* things, or put differently: It spots similarities. This is what is needed in image recognition. To demonstrate how it works, we start in a single dimension.

#### 15.2.1.1 Cross-correlation in one dimension

Assume we have a signal – a univariate time series – that looks like this: 0,1,1,1,-1,0,-1,-1,1,1,1,-1. We want to find locations where a *one* occurs three times in a row. To that end, we make use of a filter that, too, has three ones in a row: 1,1,1.

That filter, also called a *kernel*, is going to slide over the input sequence, producing an output value at every location. To be precise: The output value in question will be mapped to the *input value co-located with the kernel's central value*. How, then, can we obtain an output for the very first input value, which has no way of being mapped to the center of the kernel? In order for this to work, the input sequence is padded with zeroes: one in front, and one at the end. The new signal looks like this: 0,0,1,1,1,-1,0,-1,-1,1,1,1,-1,0.

Now, we have the kernel sliding over the signal. Like so:

![](images/comp15_1.jpg)

And so on.

At every position, products are computed between the mapped input and kernel values, and then, those products are added up, to yield the output value at the central position. For example, this is what gets computed at the very first matching: 0*1 + 0*1 + 1*1 = 1. Appending the outputs, we get a new sequence: 1,2,3,1,0,-2,-2,-1,1,3,1,0.

How does this help in finding three consecutive ones? Well, a three can only result when the kernel has found such a location. Thus, with that choice of kernel, we take every occurrence of 3 in the output as the center of the target sequence we're looking for.

#### 15.2.1.2 Cross-correlation in two dimensions

This chapter is about images; how does that logic carry over to two dimensions?

Everything works just the same; it's just that now, the input signal extends over two dimensions, and the kernel is two-dimensional, as well. Again, the input is padded; with a kernel of size 3 × 3, for example, one row is added on top and bottom each, and one column, on the left and the right. Again, the kernel slides over the image, row by row and column by column. At each point it computes an aggregate that is the sum of point-wise products. Mathematically, that's a *dot product*.

To get a feel for how this works, we look at a bare-bones example: a white square on black background ([Fig. 15.1](#chapter15.xhtml_fig15_1)).

![](images/fig15_1.jpg)

[Figure 15.1](#chapter15.xhtml_b15fig15_1) White square on black background.

Nicely, the open-source graphics program Gimp has a feature that allows one to experiment with custom filters (“Filters” - > “Custom” - > “Convolution matrix”). We can construct kernels and directly examine their effects.

Say we want to find the left edge of the square. We are looking for locations where the color changes, horizontally, from black to white. This can be achieved with a 3x3 kernel that looks like this ([Fig. 15.2](#chapter15.xhtml_fig15_2)):

![](images/comp15_2.jpg)![](images/fig15_2.jpg)

[Figure 15.2](#chapter15.xhtml_b15fig15_2) Gimp convolution matrix that detects the left edge.

This kernel is *similar* to the edge type we're interested in in that it has, in the second row, a horizontal transition from −1 to 1.

Analogously, kernels can be constructed that extract the right ([Fig. 15.3](#chapter15.xhtml_fig15_3)), top ([Fig. 15.4](#chapter15.xhtml_fig15_4)), and bottom ([Fig. 15.5](#chapter15.xhtml_fig15_5)) edges.

![](images/fig15_3.jpg)

[Figure 15.3](#chapter15.xhtml_b15fig15_3) Gimp convolution matrix that detects the right edge.

![](images/fig15_4.jpg)

[Figure 15.4](#chapter15.xhtml_b15fig15_4) Gimp convolution matrix that detects the top edge.

![](images/fig15_5.jpg)

[Figure 15.5](#chapter15.xhtml_b15fig15_5) Gimp convolution matrix that detects the bottom edge.

To understand this numerically, we can simulate a tiny image ([Fig. 15.6](#chapter15.xhtml_fig15_6), left). The numbers represent a grayscale image with values ranging from 0 to 255\. To its right, we have the kernel; this is the one we used to detect the left edge. As a result of having that kernel slide over the image, we obtain the “image” on the right. 0 being the lowest possible value, negative pixels end up black, and we obtain a white edge on black background, just like we saw with Gimp.

![](images/fig15_6.jpg)

[Figure 15.6](#chapter15.xhtml_b15fig15_6) Input image, filter, and result as pixel values. Negative pixel values being impossible, −255 will end up as 0.

Now, we've talked a lot about constructing kernels. Neural networks are all about *learning* feature detectors, not having them programmed up-front. Naturally, then, learning a filter means having a layer type whose weights embody this logic.

#### 15.2.1.3 Convolutional layers in torch

So far, the only layer type we've seen that learns weights is nn_linear(). nn_linear() performs an affine operation: It takes an input tensor, matrix-multiplies it by its weight matrix **W**, and adds the bias vector **b**. While there is just a single bias per layer, independently of the number of neurons it has, this is not the case for the weights: There is a unique connection between each feature in the input tensor and each of the layer's neurons.

This is not true for nn_conv2d(), torch's (two-dimensional) convolution[¹](#chapter15.xhtml_fn15_1) layer.

Back to how convolutional layers differ from linear ones. We've already seen what the layer's effect is supposed to be: A *kernel* should slide over its input, generating an output value at each location. Now the kernel, for a convolutional layer, is exactly its weight matrix. The kernel sliding over an input image means that weights are re-used every time it shifts its position. Thus, the number of weights is determined by the size of the kernel, not the size of the input. As a consequence, a convolutional layer is way more economical than a linear one.

Another way to express this is the following.

Conceptually, we are looking for the same thing, wherever it appears in the image. Take the most standard of standard image classification benchmarks, MNIST. It is about classifying images of the Arabic numerals 0–9\. Say we want to learn the shape for a 2\. The 2 could be right in the middle of the image, or it could be shifted to the left (say). An algorithm should be able to recognize it no matter where. Additional requirements depend on the task. If all we need to be able to do is say “that's a 2”, we're good to use an algorithm that is *translation-invariant*: It outputs the same thing independently of any shifts that may have occurred. For classification, that's just fine: A 2 is a 2 is a 2.

Another important task, though, is image segmentation (something we'll look at in an upcoming chapter). In segmentation, we want to mark all pixels in an image according to whether they are part of some object or not. Think tumor cells, for example. The 2 is still a 2, but we do need the information where in the image it is located. The algorithm to use now has to be *translation-equivariant*: If a shift has occurred, the target is still detected, but at a new location. And thinking about the convolution algorithm, translation-equivariant is exactly what it is.

So now, we have an idea how torch lets us detect individual features in an image. This gives us the first in our list of desiderates. The second is about combining feature detectors, that is, building up a hierarchy, in order to discern more and more specialized types of objects. This means that from a single layer, we move on to a network of layers.

### 15.2.2 Build up feature hierarchies

A prototypical convolutional neural network for image classification will chain blocks composed of three types of layers: convolutional ones (nn_conv1d(), nn_conv2d(), or nn_conv3d(), depending on the dimension we're in), activation layers (e.g., nn_relu()), and pooling layers (e.g., nn_maxpool1d(), nn_maxpool2d(), nn_maxpool3d()).

The only type we haven't talked about yet are the pooling layers. Just like activation layers, these don't have any parameters; what they do is aggregate neighboring tensor values. The size of the region to summarize is specified in the layer constructor's parameters. Various types of aggregation are available: nn_maxpool < n > d() picks the highest value, while nn_avg_pool < n > d() computes the average.

Why would one want to perform these kinds of aggregation? Practically speaking, one *has to* if one wants to arrive at a per-image (as opposed to per-pixel) output. But we can't just choose *any* way of aggregating spatially-arranged values. Picture, for example, an average where the interior pixels of an image patch were weighted higher than the exterior ones. Then, it would make a difference where in the patch some object was located. But for classification, this should not be the case. For classification, as opposed to segmentation, we want translation *invariance* – not just *equivariance*, the property we just said convolution has. And translation-invariant is just what layers like nn_maxpool2d(), nn_avgpool2d(), etc. are.

#### 15.2.2.1 A prototypical convnet

A template for a convolutional network, called “convnet” from now on, could thus look as below. To preempt any possible confusion: Even though, above, I was talking about three types of *layers*, there really is just one type in the code: the convolutional one. For brevity, both ReLU activation and max pooling are realized as functions instead.

Here is a possible template. It is not intended as a recommendation (as to number of filters, kernel size, or other hyperparameters, for example) – just to illustrate the mechanics. More detailed comments follow.

![](images/comp15_3.jpg)

To understand what is going on, we need to know how images are represented in torch. By itself, an image is represented as a three-dimensional tensor, with one dimension indexing into available channels (package luz)} (one for gray-scale images, three for RGB, possibly more for different kinds of imaging outputs), and the other two, corresponding to the two spatial axes, height (rows) and width (columns). In deep learning, we work with batches; thus, there is an additional dimension – the very first one – that refers to batch number.

Let's look at an example image that may be used with the above template:

![](images/comp15_4.jpg)

What we have here is an image, or more precisely, a batch containing a single image, that has a single channel, and is of size 64 × 64.

That said, the above template assumes the following:

1.  The input image has one channel. That's why the first argument to nn_conv2d() is 1 when we construct the first of the conv layers. (No assumptions are made, on the other hand, about the size of the input image.)

2.  We want to distinguish between three different target classes. This means that the output layer, a linear module, needs to have three output channels.

To test the code, we can call the un-trained model on our example image:

![](images/comp15_5.jpg)![](images/comp15_6.jpg)

One final note about that template. When you were reading the code above, one line that might have stood out is the following:

![](images/comp15_7.jpg)

How did that 2304, the number of input connections to nn_linear(), come about? It is the result of (1) a number of operations that each reduce spatial resolution, plus (2) a flattening operation that removes all dimensional information besides the batch dimension. This will make more sense once we've discussed the arguments to the layers in question. But one thing needs to be said upfront: *If this sounds like magic, there is a simple means to make the magic go away.* Namely, a simple way to find out about tensor shapes at any stage in a network is to comment all subsequent actions in forward(), and call the modified model. Naturally, this should not replace understanding, but it's a great way not to lose one's nerves when encountering shape errors.

Now, about layer arguments.

#### 15.2.2.2 Arguments to nn_conv2d()

Above, we passed three arguments to nn_conv2d(): in_channels, out_channels, and kernel_size. This is not an exhaustive list of parameters, though. The remaining ones all have default values, but it is important to know about their existence. We're going to elaborate on three of them, all of whom you're likely to play with applying the template to some concrete task. All of them affect output size. So do two of the three mandatory arguments, out_channels and kernel_size:

*   out_channels refers to the number of kernels (often called *filters*, in this context) learned. Its value affects the second of the four dimensions of the output tensor; it does not affect spatial resolution, though. Learning more filters adds capacity to the network, as it increases the number of weights.

*   kernel_size, on the other hand, *does* alter spatial resolution – unless its value is 1, in which case the kernel never exceeds image boundaries. Like out_channels, it is a candidate for experimentation. In general, though, it is advisable to keep kernel size rather small, and chain a larger number of convolutional layers, instead of enlarging kernel size in a “shallow” network.

Now for the three non-mandatory arguments to explore.

1.  padding is something we've encountered before. Any kernel that extends over more than a single pixel will move outside the valid region when sliding over an image; the more, the bigger the kernel. General options are to (1) either pad the image (with zeroes, for example), or (2) compute the dot product only where possible. In the latter case, spatial resolution will decrease. That need not in itself be a problem; like so many things, it's a matter of experimentation. By default, torch does not pad images; however, by passing a value greater than 0 for padding, you can ensure that spatial resolution is preserved, whatever the kernel size. Compare [Fig. 15.7](#chapter15.xhtml_fig15_7), reproduced from a nice compilation by [Dumoulin and Visin (2016)](#refbib.xhtml_refbib4), to see the effect of padding.

2.  stride refers to the way a kernel moves over the image. With a stride greater than 1, it takes “leaps” of sorts – see [Fig. 15.8](#chapter15.xhtml_fig15_8). This results in fewer “snapshots” being taken. As a result, spatial resolution decreases.

3.  A setting of dilation greater than 1, too, results in fewer snapshots, but for a different reason. Now, it's not that the kernel moves faster. Instead, the pixels it is applied to are not adjacent anymore. They're spread out – how much, depends on the argument's value. See [Fig. 15.9](#chapter15.xhtml_fig15_9).

[Table 15.1](#chapter15.xhtml_b15tbl15_1) Arguments to nn_conv_2d() you may want to experiment with – default values and non-default actions.

| Argument | Default | Action (if non-default) |
| --- | --- | --- |
| padding | 0 | virtual rows/columns added around the image |
| stride | 1 | kernel moves across image at bigger step size (“jumps” over pixels) |
| dilation | 1 | kernel is applied to spread-out image pixels (“holes” in kernel) |

![](images/fig15_7.jpg)

[Figure 15.7](#chapter15.xhtml_b15fig15_7) Convolution, and the effect of padding. Copyright [Dumoulin and Visin (2016)](#refbib.xhtml_refbib4), reproduced under MIT license[²](#chapter15.xhtml_fn15_2).

![](images/fig15_8.jpg)

[Figure 15.8](#chapter15.xhtml_b15fig15_8) Convolution, and the effect of strides. Copyright [Dumoulin and Visin (2016)](#refbib.xhtml_refbib4), reproduced under MIT license[³](#chapter15.xhtml_fn15_3).

![](images/fig15_9.jpg)

[Figure 15.9](#chapter15.xhtml_b15fig15_9) Convolution, and the effect of dilation. Copyright [Dumoulin and Visin (2016)](#refbib.xhtml_refbib4), reproduced under MIT license[⁴](#chapter15.xhtml_fn15_4).

For non-mandatory arguments padding, stride, and dilation, tbl. [15.1](#chapter15.xhtml_tbl15_1) has a summary of defaults and effects.

#### 15.2.2.3 Arguments to pooling layers

Pooling layers compute aggregates over neighboring pixels. The number of pixels of aggregate over in every dimension is specified in the layer constructor's first argument (alternatively, the corresponding function's second argument). Slightly misleadingly, that argument is called kernel_size, although there are no weights involved: For example, in the above template, we were unconditionally taking the maximum pixel value over regions of size 2 × 2.

In analogy to convolution layers, pooling layers also accept arguments padding and stride. However, they are seldom used.

#### 15.2.2.4 Zooming out

We've talked a lot about layers and their arguments. Let's zoom out and think back about the general template, and what it is supposed to achieve.

We are chaining blocks that, each, perform a convolution, apply a non-linearity, and spatially aggregate the result. Each block's weights act as feature detectors, and every block but the first receives as input something that already is the result of applying one or more feature detectors. The magical thing that happens, and the reason behind the success of convnets, is that by chaining layers, a *hierarchy* of features is built. Early layers detect edges and textures, later ones, patterns of various complexity, and the final ones, objects and parts of objects (see [Fig. 15.10](#chapter15.xhtml_fig15_10), a beautiful visualization reproduced from [Olah, Mordvintsev, and Schubert (2017)](#refbib.xhtml_refbib9)).

![](images/fig15_10.jpg)

[Figure 15.10](#chapter15.xhtml_b15fig15_10) Feature visualization on a subset of layers of GoogleNet. Figure from [Olah, Mordvintsev, and Schubert (2017)](#refbib.xhtml_refbib9), reproduced under Creative Commons Attribution CC-BY 4.0[⁵](#chapter15.xhtml_fn15_5) without modification.

We now know enough about coding convnets and how they work to explore a real example.

## 15.3 Classification on Tiny Imagenet

Before we start coding, let me anchor your expectations. In this chapter, we design and train a basic convnet from scratch. As to data pre-processing, we do what is needed, not more. In the next two chapters, we'll learn about common techniques used to improve model training, in terms of quality as well as speed. Once we've covered those, we'll pick up right where this chapter ended, and apply a few of those techniques to the present task. Therefore, what we're doing here is build a baseline, to be used in comparison with more sophisticated approaches. This is “just” a beginning.

### 15.3.1 Data pre-processing

In addition to torch and luz, we load a third package from the torch ecosystem: torchvision. torchvision provides operations on images, as well as a set of pre-trained models and common benchmark datasets.

![](images/comp15_8.jpg)

The dataset we use is “Tiny Imagenet”. Tiny Imagenet is a subset of ImageNet[⁶](#chapter15.xhtml_fn15_6), a gigantic collection of more than fourteen million images, initially made popular through the “ImageNet Large Scale Visual Recognition Challenge” that was run between 2012 and 2017\. In the challenge, the most popular task was multi-class classification, with one thousand different classes to choose from.

One thousand classes is a lot; and with images typically being processed at a resolution of 256 × 256, training a model takes a lot of time, even on luxurious hardware. For that reason, a more manageable version was created as part of a popular Stanford class on deep learning for images, Convolutional Neural Networks for Visual Recognition (CS231n)[⁷](#chapter15.xhtml_fn15_7). The condensed dataset has two hundred classes, with five hundred training images per class. Two hundred classes, that's still a lot! (Most introductory examples will do “cats vs. dogs”, or some other binary problem.) Thus, it's not an easy task.

We start by downloading the data.

![](images/comp15_9.jpg)

Notice how tiny_imagenet_dataset() takes an argument called transform. This is used to specify operations to be performed as part of the input pipeline. Here, not much is happening: We just convert images to something we can work with, tensors. However, very soon we'll see this argument used to specify sequences of transformations such as resizing, cropping, rotation, and more.

What remains to be done is create the data loaders.

![](images/comp15_10.jpg)

Images are RGB, and of size 64 × 64:

![](images/comp15_11.jpg)![](images/comp15_12.jpg)

Classes are integers between 1 to 200:

![](images/comp15_13.jpg)![](images/comp15_14.jpg)

Now we define a convnet, and train it with luz.

### 15.3.2 Image classification from scratch

Here is a prototypical convnet, modeled after our template, but more powerful.

In addition to what we've seen already, the code illustrates a way of modularizing the code, arranging layers into three groups:

*   a (large) feature detector that, as a whole, is shift-equivariant;

*   a shift-invariant pooling layer (nn_adaptive_avg_pool2d()) that allows us to specify a desired output resolution; and

*   a feed-forward neural network that takes the computed features and uses them to produce final scores: two hundred values, corresponding to two hundred classes, for each item in the batch.

![](images/comp15_15.jpg)

Now, we train the network. The classifier outputs raw logits, not probabilities; this means we need to make use of nn_cross_entropy_loss(). We train for fifty epochs:

![](images/comp15_16.jpg)

After fifty epochs, this resulted in accuracy values of 0.92 and 0.22, on the training and test sets, respectively. This is quite a difference! On the training set, this model is near-perfect; on the test set, it only gets up to every fourth image correct.

![](images/comp15_17.jpg)

With two hundred options to choose from, “every fourth” does not even seem so bad; however, looking at the enormous difference between both metrics, something is not quite right. The model has severely *overfitted* to the training set – memorized the training samples, in other words. Overfitting is not specific to deep learning; it is the nemesis of all of machine learning. We'll consecrate the whole next chapter to this topic.

Before we end, though, let's see how we would use luz to obtain predictions:

![](images/comp15_18.jpg)

predict() directly returns what is output by the model: two hundred non-normalized scores for each item. That's because the model's last layer is a linear module, with no activation applied. (Remember how the loss function, nn_cross_entropy_loss(), applies a *softmax* operation before calculating cross-entropy.)

Now, we could certainly call nnf_softmax() ourselves, converting outputs from predict() to probabilities:

![](images/comp15_19.jpg)

However, if we're just interested in determining the most likely class, we can as well skip the normalization step, and directly pick the highest value for each batch item:

![](images/comp15_20.jpg)![](images/comp15_21.jpg)

We could now go on to compare predictions with actual classes, looking for inspiration on what could be done better. But at this stage, there is still a *lot* that can be done better! We will return to this application in due time, but first, we need to learn about overfitting, and ways to speed up model training.

# 16Making Models Generalize

DOI: [10.1201/9781003275923-16](https://doi.org/10.1201/9781003275923-16)

In deep learning, as in machine learning in general, we face a problem of generalization. The training set is limited, after all. There is no guarantee that what a model has learned generalizes to the “outside world”.

How big of a problem is this? It depends. When we construct a toy problem ourselves, we can actively make sure that training and test set come from the very same distribution. On the other end of the spectrum are configurations where significant structural disparities are known to exist from the outset. In the latter case, the measures described in this chapter will be useful, but not sufficient to resolve the problem. Instead, expert domain knowledge and appropriate workflow (re-)design will be required.

Between both extremes, there is a wide range of possibilities. For example:

*   An image dataset has had all pictures taken using excellent photographic equipment, and as viewed from a 180 degree angle; but prediction will take place “in the wild”, using cell phones.

*   An application designed to diagnose skin cancer has been trained on white males mostly, but is supposed to be used by people of any gender and/or skin color.

The second example should make clear that lack of generalization (a.k.a. *overfitting*[¹](#chapter16.xhtml_fn16_1)) – is anything but an exclusively technical problem. Insufficient representation, or even *lack* of representation, is one of the major manifestations of *dataset bias*. Among the measures intended to prevent overfitting we discuss below, just one – the most important of all – applies to the second scenario. (This book is dedicated to technical topics; but as emphasized in the preface, we all live in a “real world” that is not just extremely complex, but also, fraught with inequality, inequity, and injustice. However strong our technical focus, this is something we should never lose awareness of.)

The counter-measures I'll be presenting can be ordered by stage in the machine learning workflow they apply to: data collection, data pre-processing, model definition, and model training. As you'll be expecting by now, the most important measure, as hinted at above, is to collect more representative data.

## 16.1 The Royal Road: more – and More Representative! – Data

Depending on your situation, you may be forced to work with pre-existing datasets. In that case, you may still have the option of supplementing external sources with data you've collected yourself, albeit of lesser quantity.

In the next chapter, we'll encounter the technique of *transfer learning*. Transfer learning means making use of *pre-trained* models, employing them as feature extractors for your “downstream” task. Often, these models have been trained on huge datasets. In consequence, they are not just “very good at what they do”, but they also generalize to unseen data – *provided* the new data are similar to those they have been trained on. What if they're not? For many tasks, it will still be possible to make use of a pre-trained model: Take it the way it comes, and go on training it – but now, adding in the kinds of data you want it to generalize to.

Of course, being able to add in *any* data of your own may still be a dream. In that case, all you can do is think hard about how your results will be biased, and be honest about it.

Now, let's say you've thought it through, and are confident that there are no systematic deficiencies in your training data preventing generalization to use cases in the wild. Or maybe you've restricted the application domain of your model as required. Then, if you have a small training set and want it to generalize as much as possible, what can you do?

## 16.2 Pre-processing Stage: Data Augmentation

Data augmentation means taking the data you have and modifying them, so as to force the algorithm to abstract over some things. What things? It depends on the domain operated upon. This should become clear by means of a concrete example.

In this chapter, I'll introduce two popular variants of data augmentation: one I'll refer to as “classic”, the other one going by the name of “mixup”.

### 16.2.1 Classic data augmentation

Classically, when people talk about (image) data augmentation, it is the following they're having in mind. You take an image, and apply some random transformation to it. That transformation could be geometric, such as when rotating, translating, or scaling the image. Alternatively, instead of moving things around, the operation could affect the colors, as when changing brightness or saturation. Other options include blurring the image, or, quite the contrary, sharpening it. Technically, you are free to implement whatever algorithm you desire – you don't have to use any of the (numerous!) transformations provided by torchvision. In practice, though, you'll likely find much of what you need among the transformations already available.

In our running example, we'll work with MNIST, the *Hello World* of image-classification datasets we've already made quick use of before. It contains 70,000 images of the digits 0 to 9, split into training and test sets in a ratio of six to one. Like before, we get the data from torchvision.

To see how the digits appear without any data augmentation, take a look at the first thirty-two images in the test set ([Fig. 16.1](#chapter16.xhtml_fig16_1)):

![](images/comp16_1.jpg)![](images/fig16_1.jpg)

[Figure 16.1](#chapter16.xhtml_b16fig16_1) MNIST: The first thirty-two images in the test set.

Now, we use the training set to experiment with data augmentation. Like the dogs_vs_cats_dataset() we made use of in the last chapter – in fact, like all torchvision datasets – mnist_dataset() takes a transform argument, allowing you to pass in arbitrary transformations to be performed on the input images. Of the four transformations that appear in the code snippet below, one we have already seen: transform_to_tensor(), used to convert from R doubles to torch tensors. The other three, that all share the infix _ random_, each trigger non-deterministic data augmentation: be it by flipping the image horizontally (transform_random_horizontal_flip()) or vertically (transform_random_vertical_flip()), or through rotations and translations(transform_random_affine()). In all cases, the amount of distortion is configurable.

![](images/comp16_2.jpg)

Again, let's look at a sample result ([Fig. 16.2](#chapter16.xhtml_fig16_2)).

![](images/comp16_3.jpg)![](images/fig16_2.jpg)

[Figure 16.2](#chapter16.xhtml_b16fig16_2) MNIST, with random rotations, translations, and flips.

The effects are clearly visible, and the ranges chosen for rotations and translations seem sensible. But let's think about the flips. Does it actually make *sense* to include them?

In general, this would depend on the dataset, and more even, on the task. Think of a cat, comfortably residing on a fluffy sofa. If the cat were looking to the right instead of to the left, it would still be a cat; if it was positioned upside-down, we'd probably assume the image had been loaded incorrectly. Neither transformation would affect its “catness”. It's different with digits, though. A flipped 1 is not the same as a 1, at least not in a default context. Thus, for MNIST, I'd rather go with rotations and translations only:

![](images/comp16_4.jpg)

Now, to compare what happens with and without augmentation, you'd separately train a model for both an augmented and a non-augmented version of the training set. Here is an example setup:

![](images/comp16_5.jpg)

With MNIST, we have at our disposition a huge training set, and at the same time, we're dealing with a very homogeneous domain. Those are exactly the conditions where we don't expect to see much overfitting[²](#chapter16.xhtml_fn16_2).

However, even with MNIST, you'll notice that with augmentation, as well as the other “overfitting antidotes” to be introduced, it takes a lot longer to achieve better performance on the training than on the test set (if ever there *is* better performance on the training set!). For example, in the setup described above, with no data augmentation applied, training-set accuracy surpassed that on the test set from the third epoch onwards; whereas with augmentation, there was no sign of overfitting during all five epochs I trained for.

Next – still in the realm of data augmentation – we look at a technique that is domain-independent; that is, it can be applied to all kinds of data, not just images.

### 16.2.2 Mixup

Classic data augmentation, whatever it may be doing to the entities involved – move them, distort them, blur them – it leaves them *intact*. A rotated cat is still a cat. *Mixup* ([Zhang et al. 2017](#refbib.xhtml_refbib19)), on the other hand, takes two entities and “mixes them together”. With mixup, we may have something that's half-cat and half-squirrel. Or rather, in practice, with strongly unequal *mixing weights* used, ninety percent squirrel and ten percent cat.

As an idea, mixup generalizes to any domain. We could mix time series, say, or categorical data of any kind. We could also mix numerical data, although it's not clear why we would do it. After all, mixup is nothing else but linear combination: take two values *x*1 and *x*2, and construct *x*3 = *w*1*x*1 + *w*2*x*2, where *w*1 and *w*2 are weights summing to one. In neural networks, linear combination of numerical values (“automatic mixup”) happens all the time, so that normally, we wouldn't expect “manual mixup” to add much value.

For visual demonstration, however, images are still best. Starting from MNIST's test set, we can apply mixup with different weight patterns – equal, very unequal, and somewhere in-between – and see what happens. luz has a function, called nnf_mixup(), that lets you play around with this.

(By the way, I'm introducing this function just so you can picture (literally!) what is going on. To actually *use* mixup, all that is required is to pass the appropriate callback to fit(), and let setup() know which loss function you want to use.)

Besides the input and target batches, nnf_mixup() expects to be passed the *mixing weights*, one value per batch item. We start with the most “tame” variant: with weights that are very unequal between classes. Every resultant image will be composed, to ninety percent, of the original item at that position, and to ten percent, of a randomly-chosen different one ([Fig. 16.3](#chapter16.xhtml_fig16_3)):

![](images/comp16_6.jpg)![](images/fig16_3.jpg)

[Figure 16.3](#chapter16.xhtml_b16fig16_3) Mixing up MNIST, with mixing weights of 0.9.

Do you agree that the mixed-in digits are just barely visible, if at all? Still, the callback's default configuration results in mixing ratios pretty close to this one. For MNIST, this probably is too cautious a choice. But think of datasets where the objects are less shape-like, less sharp-edged. Mixing two landscapes, at an equal-ish ratio, would result in total gibberish. And here, too, the task plays a role; not just the dataset per se. Mixing apples and oranges one-to-one can make sense if we're looking for a higher-level concept – a superset, of sorts. But if all we're looking for is to correctly discern oranges that look a bit like an apple, or apples that have something “orange-y” in them, then a ratio such as 9:1 might be just fine.

To develop an idea of what would happen for other proportions, let's successively make the mixing ratio more equal.

First, here ([Fig. 16.4](#chapter16.xhtml_fig16_4)) is 0.7:

![](images/comp16_7.jpg)![](images/fig16_4.jpg)

[Figure 16.4](#chapter16.xhtml_b16fig16_4) Mixing up MNIST, with mixing weights of 0.7.

And here ([Fig. 16.5](#chapter16.xhtml_fig16_5)), 0.5:

![](images/comp16_8.jpg)![](images/fig16_5.jpg)

[Figure 16.5](#chapter16.xhtml_b16fig16_5) Mixing up MNIST, with mixing weights of 0.5.

To use mixup while training, all you need to do is:

1.  Add luz_callback_mixup() to the list of callbacks passed to luz::fit(). The callback takes an optional parameter, alpha, used in determining the mixing ratios. I'd recommend starting with the default, though, and start tweaking from there.

2.  Wrap the loss you're using for the task (here, cross entropy) in nn_mixup_loss().

3.  Use the loss, not the accuracy metric, for monitoring training progress, since accuracy in this case is not well defined.

Here is an example:

![](images/comp16_9.jpg)

Mixup is an appealing technique that makes a lot of intuitive sense. If you feel like, go ahead and experiment with it on different tasks and different types of data.

Next, we move on to the next stage in the workflow: model definition.

## 16.3 Modeling Stage: Dropout and Regularization

Inside a neural network, there are two kinds of “data”: *activations* – tensors propagated from one layer to the next – and *weights*, tensors associated with individual layers. From the two techniques we'll look at in this section, one (*dropout*) affects the former; the other (*regularization*), the latter.

### 16.3.1 Dropout

Dropout ([Srivastava et al. 2014](#refbib.xhtml_refbib15)) happens during training only. At each forward pass, individual activations – single values in the tensors being passed on – are *dropped* (meaning: set to zero), with configurable probability. Due to randomness, actual positions of zeroed-out values in a tensor vary from pass to pass.

Put differently: Dynamically and reversibly, individual inter-neuron connections are “cut off”. Why would this help to avoid overfitting?

If different connections between neurons could be dropped out at unforeseeable times, the network as a whole had better not get too dependent on cooperation between individual units. But it is just this kind of inter-individual cooperation that results in strong memorization of examples presented during training. If that is made impossible, the network as a whole has to focus on more general features, ones that emerge from more distributed, more random cooperation. Put differently, we're introducing *randomness*, or *noise*, and no hyper-specialized model will be able to deal with that.

Application of this technique in torch is very straightforward. A dedicated layer takes care of it: nn_dropout(). By “takes care” I mean:

*   In its forward() method, the layer checks whether we're in training or test mode. If the latter, nothing happens.

*   If we're training, it uses the dropout probability *p* it's been initialized with to zero out parts of the input tensor.

*   The partly-zeroed tensor is scaled up by the inverse of 1 − *p*, to keep the overall magnitude of the tensor unchanged. The result is then passed on to the next layer.

Here is our convnet from above, with a few dropout layers interspersed:

![](images/comp16_10.jpg)

As always, experimentation will help in determining a good dropout rate, as well as the number of dropout layers introduced. You may be wondering, though – how does this technique go together with the data-related ones we presented before?

In practice (in the “real world”), you would basically always use data augmentation. As to dropout, it probably is *the* go-to technique in this area. A priori, there is no reason to *not* use them together – all the more since both are configurable. One way to see it is like this: You have a fixed budget of randomness; every technique you use that adds randomness will take up some of that budget. How do you know if you've exceeded it? By seeing no (or insufficient) progress on the training set. There is a clear ranking of priorities here: It's no use worrying about generalization to the test set as long as the model is not learning at all. The number one requirement always is to get the model to learn in the first place.

### 16.3.2 Regularization

Both dropout and regularization affect how the model's inner workings, but they are very different in spirit.

Dropout introduces randomness. Looking for analogies in machine learning overall, it has something in common with ensemble modeling. (By the way, the idea of ensembling is as applicable, in theory, to neural networks, as to other algorithms. It's just not that popular because training a neural network takes a long time.)

Regularization, on the other hand, is similar to – regularization. If you know what is meant by this term in machine learning in general, you know what is meant in deep learning. In deep learning, though, it is often referred to by a different name: “weight decay”. Personally, I find this a little misleading. “Decay” seems to hint at some sort of *temporal* development; in fact, this is exactly its meaning in “learning rate decay”, a training strategy that makes use of decreasing learning rates over time.

In weight decay, or regularization, however, there's no dynamics involved at all. Instead, we follow a fixed rule. That rule is: When computing the loss, add to it a quantity proportional to the aggregate size of the weights. The idea is to keep the weights small and homogeneous, to prevent sharp cliffs and canyons in the loss function.

In deep learning, regularization as a strategy is nowhere as central as data augmentation or dropout, which is why I'm not going to go into great detail. If you want to learn more, check out one of the many great introductions to statistical learning around.

Among data scientists, regularization probably is most often associated with different variants of linear regression. Variants differ in what they understand by a penalty “proportional” to the weights. In *ridge regression*, this quantity will be a fraction of the sum of the *squared* weights; in the *Lasso*, their absolute values. It is only the former algorithm that is implemented in torch.

Although semantically, regularization forms part of the “business logic” – which is why I'm listing it in the “model” section – it is technically implemented as part of an optimizer object. All of the classic optimizers – SGD, RMSProp, Adam, and relatives – take a weight_decay argument used to indicate what fraction of the sum of squared weights you'd like to have added to the loss.

In our example, you'd pass this argument to luz::set_opt_hparams(), like so:

![](images/comp16_11.jpg)

As already hinted at above, regularization is not seen that often in the context of neural networks. Nevertheless, given the wide range of problems deep learning is applied to, it's good to be aware of its availability.

## 16.4 Training Stage: Early Stopping

We conclude this chapter with an example of an anything-but-sophisticated, but very effective training technique: early stopping. So far, in our running example, we've always let the model learn for a pre-determined number of epochs. Thanks to the existence of callbacks – those “hooks” into the training process that let you modify “almost everything” dynamically – however, training duration does not have to be fixed from the outset.

One of several callbacks related to the learning rate – besides, e.g., luz_callback_lr_scheduler(), that allows you to dynamically adjust learning rate while training – luz_callback_early_stopping() will trigger an early exit once some configurable condition is satisfied.

Called without parameters, it will monitor loss on the validation set, and once validation loss stops decreasing, it will immediately cause training to stop. However, less strict policies are possible. For example, luz_callback_early_stopping(patience = 2) will allow for two consecutive epochs without improvement before triggering an exit.

To make use of luz_callback_early_stopping(), you add it to the callbacks list in fit():

![](images/comp16_12.jpg)

In deep learning, early stopping is ubiquitous; it's hard to imagine why one would *not* want to use it.

Having discussed overfitting, we now go on to a complementary aspect of model training: True, we want our models to generalize; but we also want them to learn fast. That's what the next chapter is dedicated to.

# 17Speeding up Training

DOI: [10.1201/9781003275923-17](https://doi.org/10.1201/9781003275923-17)

You could say that the topics discussed in this and the preceding chapter relate like the non-negotiable and the desirable. Generalization, the ability to abstract over individual instances, is a *sine qua non* of a good model; however, we need to arrive at such a model in reasonable time (where reasonable means very different things in different contexts).

This time, in presenting techniques I'll follow a different strategy, ordering them not by stages in the workflow, but by increasing generality. We'll be looking at three very different, very successful (each in its own way) ideas:

1.  Batch normalization. *Batchnorm* – to introduce a popular abbreviation – layers are added to a model to stabilize and, in consequence, speed up training.

2.  Determining a good learning rate upfront, and dynamically varying it during training. As you might remember from our experiments with optimization, the learning rate has an enormous impact on training speed and stability.

3.  Transfer learning. Applied to neural networks, the term commonly refers to using pre-trained models for feature detection, and making use of those features in a downstream task.

## 17.1 Batch Normalization

The idea behind batch normalization ([Ioffe and Szegedy (2015)](#refbib.xhtml_refbib7)) directly follows from the basic mechanism of backpropagation.

In backpropagation, each layer's weights are adapted, from the very last to the very first. Now, let's focus on layer 17\. When the time comes for the next forward pass, it will have updated its weights in a way that made sense, given the previous batch. However, the layer right before it will also have updated its weights. As will the one preceding its predecessor, the one before that … you get the picture. And so, due to *all prior layers now handling their inputs differently*, layer 17 will not quite get what it expects. In consequence, the strategy that seemed optimal before might not be.

While the problem per se is algorithm-inherent, it is more likely to surface the deeper the model. Due to the resulting instability, you need to train with lower learning rates. And this, in turn, means that training will take more time.

The solution Ioffe and Szegedy proposed was the following. At each pass, and for every layer, normalize the activations. If that were all, however, some sort of levelling would occur. That's because each layer now has to adjust its activations so they have a mean of zero and a standard deviation of one. In fact, such a requirement would not just act as an equalizer *between* layers, but also, *within*: meaning, it would make it harder, for each individual layer, to create sharp internal distinctions.

For that reason, mean and standard deviation are not simply computed, but *learned*. In other words, they become *model parameters*.

So far, we've been talking about this conceptually, suggesting an implementation where each layer took care of this itself. This is not how it's implemented, however. Rather, we have dedicated layers, *batchnorm* layers, that normalize and re-scale their inputs. It is them who have mean and standard deviation as learnable parameters.

To use batch normalization in our MNIST example, we intersperse batchnorm layers throughout the network, one after each convolution block. There are three types of them, one for each of one-, two-, and three-dimensional inputs (time series, images, and video, say). All of them compute statistics individually per channel, and the number of input channels is the only required argument to their constructors.

![](images/comp17_1.jpg)

One thing you may be wondering though: What happens during testing? The whole notion of testing would be carried to absurdity, were we to apply the same logic there as well. Instead, during evaluation we use the mean and standard deviation determined on the training set. So, batch normalization shares with dropout the fact that they behave differently across phases.

Batch normalization can be stunningly successful, especially in image processing. It's a technique you should always consider. What's more, it has often been found to help with generalization, as well.

## 17.2 Dynamic Learning Rates

You won't be surprised to hear that the learning rate is central to training performance. In backpropagation, layer weights are modified in a direction given by the current loss; the learning rate affects the size of the update.

With very small updates, the network might move in the right direction, to eventually arrive at a satisfying local minimum of the loss function. But the journey will be long. The bigger the updates, on the other hand, the likelier it gets that it'll “jump over” that minimum. Imagine moving down one leg of a parabola. Maybe the update is so big that we don't just end up on the other leg (with equivalent loss), but at a “higher” place (loss) even. Then the next update will send us back to the other leg, to a yet higher location. It won't take long until loss becomes infinite – the dreaded NaN, in R.

The goal is easily stated: We'd like to train with the highest-viable learning rate, while avoiding to ever “overshoot”. There are two aspects to this.

First, we should know what would constitute too high a rate. To that purpose, we use something called a *learning rate finder*. This technique owes a lot of its popularity to the fast.ai[¹](#chapter17.xhtml_fn17_1) library, and the deep learning classes taught by its creators. The learning rate finder gets called once, before training proper.

Second, we want to organize training in a way that, at each time, the optimal learning rate is used. Views differ on what *is* an optimal, stage-dependent rate. torch offers a set of so-called *learning rate schedulers* implementing various widely-established techniques. Schedulers differ not just in strategy, but also, in how often the learning rate is adapted.

### 17.2.1 Learning rate finder

The idea of the learning rate finder is the following. You train the network for a single epoch, starting with a very low rate. Looping through the batches, you keep increasing it, until you arrive at a very high value. During the loop, you keep track of rates as well as corresponding losses. Experiment finished, you plot rates and losses against each other. You then pick a rate lower, but not very much lower, than the one at which loss was minimal. The recommendation usually is to choose a value one order of magnitude smaller than the one at minimum. For example, if the minimum occurred at 0.01, you would go with 0.001.

Nicely, we don't need to code this ourselves: luz::lr_finder() will run the experiment for us. All we need to do is inspect the resulting graph – and make the decision!

To demonstrate, let's first copy some prerequisites from the last chapter. We use MNIST, with data augmentation. Model-wise, we build on the default version of the CNN, and add in batch normalization. lr_finder() then expects the model to have been setup() with a loss function and an optimizer:

![](images/comp17_2.jpg)![](images/comp17_2_1.jpg)

When called with default parameters, lr_finder() will start with a learning rate of 1e-7, and increase that, over one hundred steps, until it arrives at 0.1. All of these values – minimum learning rate, number of steps, and maximum learning rate – can be modified. For MNIST, I knew that higher learning rates should be feasible; so I shifted that range a bit to the right:

![](images/comp17_3.jpg)

Plotting the recorded losses against their rates, we get both the exact values (one for each of the steps), and an exponentially-smoothed version ([Fig. 17.1](#chapter17.xhtml_fig17_1)).

![](images/comp17_4.jpg)![](images/fig17_1.jpg)

[Figure 17.1](#chapter17.xhtml_b17fig17_1) Output of luz's learning rate finder, run on MNIST.

Here, we see that when rates exceed a value of about 0.01, losses become noisy, and increase. The definitive explosion, though, seems to be triggered only when the rate surpasses 0.1\. In consequence, you might decide to not exactly follow the “one order of magnitude” recommendation, and try a learning rate of 0.01 – at least in case you do what I'll be doing in the next section, namely, use the so-determined rate not as a fixed-in-time value, but as a maximal one.

### 17.2.2 Learning rate schedulers

Once we have an idea where to upper-bound the learning rate, we can make use of one of torch's learning rate schedulers to orchestrate rates over training. We will decide on a scheduler object, and pass that to a dedicated luz callback: callback_lr_scheduler().

Classically, a popular, intuitively appealing scheme used to be the following. In early stages of training, try a reasonably high learning rate, in order to make quick progress; once that has happened, though, slow down, making sure you don't zig-zag around (and away from) a presumably-found local minimum.

In the meantime, more sophisticated schemes have been developed.

One family of ideas keeps periodically turning up and down the learning rate. Members of this family are known as, for example, “cyclical learning rates” ([Smith (2015)](#refbib.xhtml_refbib13)), or (some form of) “annealing with restarts” (e.g., [Loshchilov and Hutter (2016)](#refbib.xhtml_refbib8)). What differs between members of the family is the shape of the resulting learning rate curve, and the frequency of restarts (meaning, how often you turn up the rate again, to begin a new period of descent). In torch, popular representatives of this family are, for example, lr_cyclic() and lr_cosine_annealing_warm_restarts().

A very different approach is represented by the *one-cycle* learning rate strategy ([Smith and Topin (2017)](#refbib.xhtml_refbib14)). In this scheme, we start from some initial – low-ish – learning rate, increase that up to some user-specified maximum, and from there, decrease again, until we've arrived at a rate significantly lower than the one we started with. In torch, this is available as lr_one_cycle(), and this is the strategy I was referring to above.

lr_one_cycle() allows for user-side tweaking in a number of ways, and in real-life projects, you may want to play around a bit with its many parameters. Here, we use the defaults. All we need to do, then, is pass in the maximum rate we determined, and decide on how often we want the learning rate to be updated. The logical way seems to be to do it once per batch, something that will happen if we pass in number of epochs and number of steps per epoch.

In the code snippet below, note that the arguments max_lr, epochs, and steps_per_epoch really “belong to” lr_one_cycle(). We have to pass them to the callback, though, because it is the callback that will instantiate the scheduler.

call_on, however, genuinely forms part of the callback logic. This is a harmless-looking argument that, nevertheless, we need to pay attention to. Schedulers differ in whether their period is defined in epochs, or in batches. lr_one_cycle() “wakes up” once per batch; but there are others – lr_step(), for example - that check whether an update is due once per epoch only. The default value of call_on is on_epoch_end; so for lr_one_cycle(), we have to override the default.

![](images/comp17_5.jpg)

At this point, we wrap up the topic of learning rate optimization. As with so many things in deep learning, research progresses at a rapid rate, and most likely, new scheduling strategies will continue to be added. Now though, for a total change in scope.

## 17.3 Transfer Learning

Transfer, as a general concept, is what happens when we have learned to do one thing, and benefit from those skills in learning something else. For example, we may have learned how to make some move with our left leg; it will then be easier to learn how to do the same with our right leg. Or, we may have studied Latin and then, found that it helped us a lot in learning French. These, of course, are straightforward examples; analogies between domains and skills can be a lot more subtle.

In comparison, the typical usage of “transfer learning” in deep learning seems rather narrow, at first glance. Concretely, it refers to making use of huge, highly effective models (often provided as part of some library), that have already been trained, for a long time, on a huge dataset. Typically, you would load the model, remove its output layer, and add on a small-ish sequential module that takes the model's now-last layer to the kind of output you require. Often, in example tasks, this will go from the broad to the narrow – as in the below example, where we use a model trained on one thousand categories of images to distinguish between ten types of digits.

But it doesn't have to be like that. In deep learning, too, models trained on one task can be built upon in tasks that have *different*, but not necessarily more *domain-constrained*, requirements. As of today, popular examples for this are found mostly in natural language processing (NLP), a topic we don't cover in this book. There, you find models trained to predict how a sentence continues – resulting in general “knowledge” about a language – used in logically dependent tasks like translation, question answering, or text summarization. Transfer learning, in that general sense, is something we'll certainly see more and more of in the near future.

There is another very important aspect to the popularity of transfer learning, though. When you build on a pre-trained model, you'll incorporate all of what it has learned - including its biases and preconceptions. How much that matters, in your context, will depend on what exactly you're doing. For us, who are classifying digits, it will not matter whether the pre-trained model performs a lot better on cats and dogs than on e-scooters, smart fridges, or garbage cans. But think about this whenever models concern *people*. Typically, these high-performing models have been trained either on benchmark datasets, or data massively scraped from the web. The former have, historically, been very little concerned with questions of stereotypes and representation. (Hopefully, that will change in the future.) The latter are, by definition, subject to availability bias, as well as idiosyncratic decisions made by the dataset creators. (Hopefully, these circumstances and decisions will have been carefully documented. That is something you'll need to check out.)

With our running example, we'll be in the former category: We'll be downstream users of a benchmark dataset. The benchmark dataset in question is ImageNet[²](#chapter17.xhtml_fn17_2), the well-known collection of images we already encountered in our first experience with Tiny Imagenet, two chapters ago.

In torchvision, we find a number of ready-to-use models that have been trained on ImageNet. Among them is ResNet-18 ([He et al. (2015)](#refbib.xhtml_refbib5)). The “Res” in ResNet stands for “residual”, or “residual connection”. Here *residual* is used, as is common in statistics, to designate an error term. The idea is to have some layers predict, not something entirely new, but the difference between a target and the previous layer's prediction – the error, so to say. If this sounds confusing, don't worry. For us, what matters is that due to their architecture, ResNets can afford to be very deep, without becoming excessively hard to train. And that in turn means they're very performant, and often used as pre-trained feature detectors.

The first time you use a pre-trained model, its weights are downloaded, and cached in an operating-system-specific location.

![](images/comp17_6.jpg)![](images/comp17_7.jpg)

Have a look at the last module, a linear layer:

![](images/comp17_8.jpg)

From the weights, we can see that this layer maps tensors with 512 features to ones with 1000 – the thousand different image categories used in the ImageNet challenge. To adapt this model to our purposes, we simply replace the very last layer with one that outputs feature vectors of length ten:

![](images/comp17_9.jpg)![](images/comp17_10.jpg)

What will happen if we now train the modified model on MNIST? Training will progress with the speed of a Zenonian tortoise, since gradients need to be propagated across a huge network. Not only is that a waste of time; it is useless, as well. It could, if we were very patient, even be harmful: We could destroy the intricate feature hierarchy learned by the pre-trained model. Of course, in classifying digits we will make use of just a tiny subset of learned higher-order features, but that is not a problem. In any case, with the resources available to mere mortals, we are unlikely to improve on ResNet's digit-discerning capabilities.

What we do, thus, is set all layer weights to non-trainable, apart from just that last layer we replaced.

Putting it all together, we arrive at the following, concise definition of a model:

![](images/comp17_11.jpg)

This we can now train with luz, like before. There's just one further step required, and that's just because I'm using MNIST to illustrate. Since ResNet has been trained on RGB images, its first layer expects three channels, not one. We can work around this by multiplexing the single grayscale channel into three identical ones, using torch_expand(). For important real-life tasks, this may not be an optimal solution; but it will do well enough for MNIST.

A convenient place to perform the expansion is as part of the data pre-processing pipeline, repeated here in modified form.

![](images/comp17_12.jpg)

The code for training then looks as usual.

![](images/comp17_13.jpg)

Before we wrap up both section and chapter, one additional comment. The way we proceeded, above – replacing the very last layer with a single module outputting the final scores – is just the easiest, most straightforward thing to do.

For MNIST, this is good enough. Maybe, on inspection, we'd find that single digits already form part of ResNet's feature hierarchy; but even if not, a linear layer with  ~5000 parameters should suffice to learn them. However, the more there is “still to be learned” – equivalently, the more either dataset or task differ from what was used (done, resp.) in model pre-training – the more powerful a sub-module we will want to chain on. We'll see an example of this in the next chapter.

# 18Image Classification, Take Two: Improving Performance

DOI: [10.1201/9781003275923-18](https://doi.org/10.1201/9781003275923-18)

In the last two chapters, we saw how changes to data input, network architecture, and training modalities can result in improved results, “improvement” having two principal denotations: better generalization to the test set, and faster training progress.

Now, we'll apply a few of those techniques to the image classification task we started our journey into real-world deep learning with: Tiny Imagenet. In terms of counteracting overfitting, we'll introduce data augmentation, dropout layers, and early stopping. To speed up training, we make use of the learning rate finder, add batchnorm layers, and integrate a pre-trained network. We won't add-and-remove these techniques one at a time, that is, we won't assess their effects in isolation. While this is something you might want to do yourself, here we want to avoid the impression that there is some fixed ranking – this is best, that is second … –, *independently of dataset and task*.

Instead, what we do is:

*   Always use data augmentation. There is hardly ever a case where you'd *not* want to use it – unless, of course, you are already using a different data augmentation technique.

*   Always run with early stopping enabled. This will not just prevent overfitting, but also, save time.

*   Always make use of the learning rate finder, together with a one-cycle learning rate schedule.

*   For our first setup, we take the convnet from three chapters ago, and add dropout layers.

*   In scenario number two, we replace dropout by batch normalization. (Everything else stays the same.)

*   Third, we replace the model completely, by one chaining a pre-trained feature classifier (ResNet) and a small sequential model.

## 18.1 Data Input (Common for all)

All three runs use the same data input pipeline. Compared with our first go at telling apart the two hundred classes in Tiny Imagenet, two things are new.

First, we now apply data augmentation to the training set: rotations and translations, to be precise.

Second, input tensors are normalized, channel-wise, to a set of given means and standard deviations. This really is required for the third run (using ResNet) only; we just do to our images what was done in training ResNet. (The same goes for most of the pre-trained models trained on ImageNet.) There really is no problem, though, in doing the same for runs one and two; so normalization is part of the common pre-processing pipeline.

![](images/comp18_1.jpg)

Next, we compare three different configurations.

## 18.2 Run 1: Dropout

In run one, we take the convnet we were using, and add dropout layers.

![](images/comp18_2.jpg)

Next, we run the learning rate finder ([Fig. 18.1](#chapter18.xhtml_fig18_1)).

![](images/comp18_3.jpg)![](images/fig18_1.jpg)

[Figure 18.1](#chapter18.xhtml_b18fig18_1) Learning rate finder, run on Tiny Imagenet. Convnet with dropout layers.

We already know that discerning between two hundred classes is a task that takes time; it's thus not surprising to see a flat-ish loss curve during most of learning rate increase. We can conclude, though, that we had better not exceed a learning rate of 0.01.

As in all further configurations, we now train with the one-cycle learning rate scheduler, and early stopping enabled.

![](images/comp18_4.jpg)

For me, training stopped after thirty-five epochs, at a validation accuracy of 0.4, and a training accuracy that was just slightly higher: 0.44.

![](images/comp18_5.jpg)

Comparing with the initial approach, where after fifty epochs, we were left with accuracies of 0.22 for validation, and 0.92 for training, we see an impressive reduction in overfitting. Of course, we cannot really say anything about the respective merits of dropout and data augmentation here. If you're curious, please go ahead and find out!

## 18.3 Run 2: Batch Normalization

In configuration number two, dropout is replaced by batch normalization.

![](images/comp18_6.jpg)

Again, we run the learning rate finder ([Fig. 18.2](#chapter18.xhtml_fig18_2)):

![](images/comp18_7.jpg)![](images/fig18_2.jpg)

[Figure 18.2](#chapter18.xhtml_b18fig18_2) Learning rate finder, run on Tiny Imagenet. Convnet with batchnorm layers.

This looks surprisingly different! Of course, this is in part due to the scale on the loss axis; the loss does not explode as much, and thus, we get better resolution in the early and middle stages. The loss not exploding is an interesting finding in itself; the conclusion for us to draw from this plot is to be a bit more careful with the learning rate. This time, we'll choose 0.001 for the maximum.

![](images/comp18_8.jpg)

Compared with scenario one, I saw slightly more overfitting with batchnorm.

![](images/comp18_9.jpg)

## 18.4 Run 3: Transfer Learning

Finally, the setup including transfer learning. A pre-trained ResNet is used for feature extraction, and a small sequential model takes care of classification. During training, all of ResNets weights are left untouched.

![](images/comp18_10.jpg)

As always, we run the learning rate finder ([Fig. 18.3](#chapter18.xhtml_fig18_3)).

![](images/comp18_11.jpg)![](images/fig18_3.jpg)

[Figure 18.3](#chapter18.xhtml_b18fig18_3) Learning rate finder, run on Tiny Imagenet. Convnet with transfer learning (ResNet).

A maximal rate of 0.01 looks like it could be on the edge, but I decided to give it a try.

![](images/comp18_12.jpg)

For me, this configuration resulted in early stopping after nine epochs already, and yielded the best results by far: Final accuracy on the validation set was 0.48\. Interestingly, in this setup, accuracy ended up *worse* for training than for validation.

![](images/comp18_13.jpg)

In the next chapter, we stay with the domain – images – but vary the task: We move on from classification to segmentation.

# 19Image Segmentation

DOI: [10.1201/9781003275923-19](https://doi.org/10.1201/9781003275923-19)

## 19.1 Segmentation vs. Classification

Both classification and segmentation are about labeling – but both don't label the same thing. In classification, it's complete images that are categorized; in segmentation, it's individual pixels. For each and every pixel, we ask: Which object, or what kind of object, is this pixel part of? No longer are we just interested in saying “this is a cat”; this time, we need to know where exactly that cat is.

Note the qualifier: exactly. That's what constitutes the difference to *object detection*, where the class instances found are surrounded by a so-called bounding box. The type of localization hint provided by such boxes (rectangles, basically) is not sufficient for many tasks in, say, health care, biology, or the earth sciences. For example, in segmenting cell tissue, we need to see the actual boundaries between clusters of cell types, not their straightened versions.

Object detection is not something we discuss in this book; but we've built up quite some experience with classification. Compared to classification, then, what changes?

Remember how, in the initial chapter on image classification, we talked about translation invariance and translation equivariance. If an operator is translation-invariant, it will return the same measurement when applied to location *x* and to *x* = *x* + *n*. If, on the other hand, it is translation-equivariant, it will return a measurement adapted to the new location. In classification, the difference did not really matter. Now though, in segmentation, we want to avoid transformations that are not shift-equivariant. We can't afford to lose location-related information anymore.

Technically, this means that no layer type should be used that abstracts over location. However, we just saw how successful the typical convolutional architecture is at learning about images. We certainly want to to re-use as much of that architecture as we can.

We will avoid pooling layers, since those destroy information about location. But how, then, are we going to build up a hierarchy of features? For that hierarchy to emerge, it would seem like *some form* of spatial downsizing *has to* occur – no matter how we make it happen. And for sure, that representational hierarchy is something we can't sacrifice: Whatever the downstream task, the features are required for the model to develop an “understanding” of sorts about what is displayed in the image. But: If we need to label every single pixel, the network must output an image exactly equal, in resolution, to the input! These are conflicting goals – can they be combined?

## 19.2 U-Net, a “classic” in image segmentation

The general U-Net architecture, first described in [Ronneberger, Fischer, and Brox (2015)](#refbib.xhtml_refbib11), has been used for countless tasks involving image segmentation, as a sub-module of numerous composite models as well as in various standalone forms. To explain the name “U-Net”, there is no better way than to reproduce a figure from the paper ([Fig. 19.1](#chapter19.xhtml_fig19_1)):

![](images/fig19_1.jpg)

[Figure 19.1](#chapter19.xhtml_b19fig19_1) U-Net architecture from [Ronneberger, Fischer, and Brox (2015)](#refbib.xhtml_refbib11), reproduced with the principal author's permission.

The left “leg” of the U shows a sequence of steps implementing a successive decrease in spatial resolution, accompanied by an increase in number of filters. The right leg illustrates the opposite mechanism: While number of filters goes down, spatial size increases right until we reach the original resolution of the input. (This is achieved via *upsampling*, a technique we'll talk about below.)

In consequence, we do in fact build up a feature hierarchy, and at the same time, we are able to classify individual pixels. But the upsampling process should result in significant loss of spatial information – are we really to expect sensible results?

Well, probably not, were it not for the mechanism, also displayed in the above schematic, of channeling lower-level feature maps through the system. This is the constitutive U-Net idea: In the “down” sequence, when creating higher-level feature maps, we don't throw away the lower-level ones; instead we keep them, to be eventually fed back into the “up” sequence. In the “up” sequence, once some small-resolution input has been upsampled, the matching-in-size features from the “down” process are appended. This means that each “up” step works on an ensemble of feature maps: ones kept while downsizing, *and* ones incorporating higher-level information.

The fact that U-Net-based architectures are so pervasively used speaks to the power of this idea.

## 19.3 U-Net – a torch implementation

Our torch implementation follows the general U-Net idea. As always in this book, kernel sizes, number of filters, as well as hyper-parameters should be seen as subject to experimentation.

The implementation is modular, emphasizing the fact that we can distinguish two phases, an encoding and a decoding phase. Unlike in many other encoder-decoder architectures, these are coupled: Since the decoder needs to incorporate “messages” from the encoder, namely, the conserved feature maps, it will have to know about their sizes.

### 19.3.1 Encoder

In the last chapter, we've seen how using a pre-trained feature extractor speeds up training. Now that we need to keep feature maps on our way “down”, can we still apply this technique? We can, and we'll see how to do it shortly. First, let's talk about the pre-trained model we'll be using.

MobileNet v2 ([Sandler et al. (2018)](#refbib.xhtml_refbib12)) features a convolutional architecture optimized for mobile use. We won't go into details here, but there is one thing we'd like to check: Does it lose translation equivariance; for example, by using local pooling? Let's poke around a bit to find out.

![](images/comp19_1.jpg)![](images/comp19_2.jpg)

Immediately, we see that model_mobilenet_v2() is a wrapping a sequence of two modules: a container called features (the feature detector, evidently), and another called classifier (again, with a telling name). It's the former we're interested in.

![](images/comp19_3.jpg)![](images/comp19_4.jpg)

Thus MobileNet is mostly made up of a bunch of “inverted residual” blocks. What do these consist of? Some further poking around tells us:

![](images/comp19_5.jpg)![](images/comp19_6.jpg)

If we want to be paranoid, we still need to check the first of these modules:

![](images/comp19_7.jpg)![](images/comp19_8.jpg)

It seems like there really is no pooling applied. The question then is, how would one obtain – and keep around – feature maps from different stages? Here is how the encoder does it:

![](images/comp19_9.jpg)

The encoder splits up MobileNet v2's feature extraction blocks into several stages, and applies one stage after the other. Respective results are saved in a list.

We can construct an example, and inspect the sizes of the feature maps obtained. For three-channel input of resolution 224 × 224 pixels, we see:

![](images/comp19_10.jpg)![](images/comp19_11.jpg)

Next, we look at the decoder, which is a bit more complex.

### 19.3.2 Decoder

The decoder is made up of configurable blocks. A block receives two input tensors: one that is the result of applying the previous decoder block, and one that holds the feature map produced in the matching encoder stage. In the forward pass, first the former is upsampled, and passed through a nonlinearity. The intermediate result is then prepended to the second argument, the channeled-through feature map. On the resultant tensor, a convolution is applied, followed by another nonlinearity.

![](images/comp19_12.jpg)

We now look closer at how upsampling is achieved. Technically, what is applied is a so-called transposed convolution – hence the name of the layer, nn_conv_transpose2d().(If you're wondering about the transpose: Quite literally, the kernel *is* the transpose of a corresponding one that performs downsampling.) However, it's more intuitive to picture the operation like this: First zeroes are inserted between individual tensor values, and then, a convolution with strides greater than 1 is applied. See [Fig. 19.2](#chapter19.xhtml_fig19_2) for a visualization.

![](images/fig19_2.jpg)

[Figure 19.2](#chapter19.xhtml_b19fig19_2) Transposed convolution. Copyright [Dumoulin and Visin (2016)](#refbib.xhtml_refbib4), reproduced under MIT license[¹](#chapter19.xhtml_fn19_1).

Even though we won't go into technical details, we can do a quick check that really, convolution and transposed convolution affect resolution in opposite ways.

We start from a 1 × 1 “image”, and apply a 3 × 3 filter with a stride of 2\. Together with padding, this results in an output tensor of size 3 × 3.

![](images/comp19_13.jpg)![](images/comp19_14.jpg)

If we take that output, and now apply a transposed convolution, with the same kernel size, strides, and padding as the above convolution, we are back to the original resolution of 5 × 5:

![](images/comp19_15.jpg)![](images/comp19_16.jpg)

After that quick check, back to the decoder block. What is the outcome of its very first application?

Above, we saw that at the “bottom of the U”, we will have a tensor of size 7 × 7, with 320 channels. This tensor will be upsampled, and concatenated with feature maps from the previous “down” stage. At that stage, there had been 96 channels. That makes two thirds of the information needed to instantiate a decoder block (in_channels and skip_channels). The missing third, out_channels, really is up to us. Here we choose 256.

We can thus instantiate a decoder block:

![](images/comp19_17.jpg)

To do a forward pass, the block needs to be passed two tensors: the maximally-processed features, and their immediate precursors. Let's check that our understanding is correct:

![](images/comp19_18.jpg)![](images/comp19_19.jpg)

Let me remark in passing that the purpose of exercises like this is not just to explain some concrete architecture. They're also supposed to illustrate how with torch, instead of having to rely on some overall idea of what a piece of code will probably do, you can usually find a way to *know*.

Now that we've talked at length about the decoder blocks, we can quickly characterize their “manager” of sorts, the decoder module. It “merely” instantiates and runs through the blocks.

![](images/comp19_20.jpg)

### 19.3.3 The “U”

Before we take the last step and look at the top-level module, let's see how the U-shape comes about in our case. Here ([Table 19.1](#chapter19.xhtml_tbl19_1)) is a table, displaying “image” sizes at every step of the “down” and “up” passes, as well as the actors responsible for shape manipulations:

[Table 19.1](#chapter19.xhtml_b19tbl19_1) Tensor sizes at various stages of the encoding and decoding chains.

| Encoder steps |  | **Decoder steps** |
| --- | --- | --- |
| ***Input***: 224 × 224 (channels: 3) |  | ***Output***: 224 × 224 (channels: 16) |
| ⇓ *convolve (MobileNet)* |  | *upsample* ⇑ |
| 112 × 112 (channels: 16) | *append* ⇒ | 112 × 112 (channels: 32) |
| ⇓ *convolve (MobileNet)* |  | *upsample* ⇑ |
| 56 × 56 (channels: 24) | *append* ⇒ | 56 × 56 (channels: 64) |
| ⇓ *convolve (MobileNet)* |  | *upsample* ⇑ |
| 28 × 28 (channels: 32) | *append* ⇒ | 28 × 28 (channels: 128) |
| ⇓ *convolve (MobileNet)* |  | *upsample* ⇑ |
| 14 × 14 (channels: 96) | *append* ⇒ | 14 × 14 (channels: 256) |
| ⇓ *convolve (MobileNet)* |  | *upsample* ⇑ |
| 7 × 7 (channels: 320) | *use as input* ⇒ | 7 × 7 (channels: 320) |

Did you notice that the final output has sixteen channels? In the end, we want to use the *channels* dimension for class scores; so really, we'll need to have as many channels as there are different “pixel classes”. This, of course, is task-dependent, so it makes sense to have a dedicated module take care of it. The top-level module will then be a composition of the “U” part and a final, score-generating layer.

### 19.3.4 Top-level module

In our task, there will be three pixel classes. The score-producing submodule can then just be a final convolution, producing three channels:

![](images/comp19_21.jpg)

Now that I've already mentioned that there'll be three pixel classes to tell apart, it's time for full disclosure: What, then, is the task we'll use this model on?

## 19.4 Dogs and Cats

This time, we need an image dataset that has each individual pixel tagged. One of those, the Oxford Pet Dataset[²](#chapter19.xhtml_fn19_2), is an ensemble of cats and dogs. As provided by torchdatasets, it comes with three types of target data to choose from: the overall class (cat or dog), the individual breed (there are thirty-seven of them), and a pixel-level segmentation with three categories: foreground, boundary, and background. The default is exactly the type of target we need: the segmentation map.

![](images/comp19_22.jpg)

Images come in different sizes. As in the previous chapter, we want all of them to share the same resolution; one that also fulfills the requirements of MobileNet v2\. The masks will need to be resized in the same way. So far, then, this looks like a case for the transform = and target_transform = arguments we encountered in the last chapter. But if we also want to apply data augmentation, things get more complex.

Imagine we make use of random flipping. An input image will be flipped – or not – according to some probability. But if the image is flipped, the mask better had be, as well! Input and target transformations are not independent, in this case.

A solution is to create a wrapper around oxford_pet_dataset() that lets us “hook into” the .getitem() method, like so:

![](images/comp19_23.jpg)

With this wrapper, all we have to do is create a custom function that decides what augmentation to apply once per input-target *pair*, and manually calls the respective transformation functions.

Here, we flip every second image (on average). And if we do, we flip the mask as well.

![](images/comp19_24.jpg)

Since we're at it, let me mention types of augmentation that should be helpful with slightly different formulations of the task. Why don't we try (small-ish) random rotations, or translations, or both?

Like this:

![](images/comp19_25.jpg)

As-is, that piece of code does not work. This is because a rotation will introduce black pixels, or – technically speaking – zeroes in the tensor. Before, possible target classes went from 1 to 3. Now there's an additional class, 0. As a consequence, loss computation will expect the model output to have four, not three, slots in the second dimension – and fail.

There are several possible workarounds. First, we could take the risk and assume that in nearly all cases, this will affect only background pixels. Under that assumption, we can just set all values that have turned to 0 to 2, the background class.

Another thing we can do is upsize the image, trigger the rotation, and downsize again:

![](images/comp19_26.jpg)

In this specific case, there still is a problem, though. In my experiments, training performance got a lot worse. This could be because we have “boundary” class. The whole *râison d'être* of a boundary is to be sharp; the downside of sharp boundaries is their not dealing well with resizings.

However, in the real world, segmentation requirements will vary widely. Maybe you have just two classes, foreground and background. Maybe there are many. Experimenting with rotations (and translations, that also will introduce black pixels) cannot hurt.

Back on the main track, we can now make use of the dataset wrapper, pet_dataset(), to instantiate the training and validation sets:

![](images/comp19_27.jpg)

We create the data loaders, and run the learning rate finder ([Fig. 19.3](#chapter19.xhtml_fig19_3)):

![](images/comp19_28.jpg)![](images/fig19_3.jpg)

[Figure 19.3](#chapter19.xhtml_b19fig19_3) Learning rate finder, run on the Oxford Pet Dataset.

From this plot, we conclude that a maximum learning rate of 0.01, at least when run with a one-cycle strategy, should work fine.

![](images/comp19_29.jpg)![](images/comp19_30.jpg)

This looks like decent improvement; but – as always – we want to see what the model actually says. To that end, we generate segmentation masks for the first eight observations in the validation set, and plot them overlayed on the images. (We probably don't need to also display the ground truth, humans being rather familiar with cats and dogs.)

A convenient way to plot an image and superimpose a mask is provided by the raster package.

![](images/comp19_31.jpg)

Pixel intensities have to be between zero and one, which is why in the dataset wrapper, we have made it so normalization can be switched off. To plot the actual images, we just instantiate a clone of valid_ds that leaves the pixel values unchanged. (The predictions, on the other hand, will still have to be obtained from the original validation set.)

![](images/comp19_32.jpg)

Finally, the predictions are generated, and overlaid over the images one-by-one ([Fig. 19.4](#chapter19.xhtml_fig19_4)):

![](images/comp19_33.jpg)![](images/fig19_4.jpg)

[Figure 19.4](#chapter19.xhtml_b19fig19_4) Cats and dogs: Sample images and predicted segmentation masks.

This looks pretty reasonable!

Now, it's time we let images be, and look at different application domains. In the next chapter, we explore deep learning on tabular data.

# 20Tabular Data

DOI: [10.1201/9781003275923-20](https://doi.org/10.1201/9781003275923-20)

So far, we've been working with images exclusively. With images, pixel values are arranged in a grid; or several grids, actually, in case there are several channels. However many there may be, all values are of the same type: integers between 0 and 255, for example, or (when normalized) floats in the interval from 0 to 1. With tabular (a.k.a.: spreadsheet) data, however, you could have a mix of numbers, (single) characters, and (single- or multi-token) text.

As we discussed, way back when talking about tensor creation, torch cannot work with non-numerical data. In consequence, characters and text will have to be pre-processed and encoded numerically. For single characters or individual strings, this poses few difficulties: just convert the R character vectors to factors, and then, the factors to integers. Pre-processing for regular text, however, is a much more involved topic, one we can't go into here.

Now, assume that we're presented with an all-numeric data frame. (Maybe it's been all-numeric from the outset; maybe we've followed the above-mentioned “integerization-via-factors” recipe to make it so.) Still, what these numbers mean may differ between features.

## 20.1 Types of Numerical Data, by Example

A classic distinction is that between interval, ordinal, and categorical data. Assume that for three individuals, we're told that, for some feature, their respective scores are 2, 1, and 3. What are we to make of this?

First, the numbers could just be encoding “artifacts”. That would be the case if, say, 1 stood for *apple*, 2 for *orange*, and 3, for *pineapple*. Then, we'd have categorical data.

Second, the numbers could represent grades, 1 denoting the best, 2 the second-best, 3 the one thereafter … and so on. In this case, there is a ranking, or an ordering, between values. We have no reason to assume, though, that the distance between 1 and 2 is the same as that between 2 and 3. These are ordinal data.

Finally, maybe those distances *are* the same. Now, we're dealing with interval data.

Put in this way, the distinction may seem trivial. However, with real-world datasets, it is not always easy to know what type of data you're dealing with.

To illustrate, we now inspect the popular *heart disease* dataset, available on the UCI Machine Learning Repository[¹](#chapter20.xhtml_fn20_1). It is this dataset we are going to build a classifier for, in this chapter.

In what follows, the aspiration is not to be completely sure we're “getting it right”; instead, it's about showing how to approach the task in a conscientious (if I may say so) way.

We start by loading the dataset. Here heart_disease is the target, and missing values are indicated by a question mark.

![](images/comp20_1.jpg)![](images/comp20_1_1.jpg)

As you see, I've annotated the features with information given by the dataset creators.

Based on this information, as well as the actual values in the dataset, the following look like interval data to me:

*   age,

*   resting_blood_pressure,

*   chol,

*   max_heart_rate, and

*   old_peak.

At the other end of the dimension, some features are clearly conceived as binary here: namely, the predictors sex, fasting_blood_sugar, and ex_induced_angina, as well as the target, heart_disease. Predictors that are binary, with values either zero or one, are usually treated as numerical. No information is lost that way. An alternative would be to represent them by length-two vectors: either [0, 1] (when the given value is 0) or [1, 0] (when the given value is 1). This is called *one-hot encoding*, “one-hot” referring to just a single position in the vector being non-zero (namely, the one corresponding to the category in question). Normally, this is only done when there are more than two categories, and we'll get back to this technique when we implement the dataset() for this problem.

We now have just pain_type, rest_ecg, slope, ca, and thal remaining. Of those, pain_type, rest_ecg, and thal look categorical, or maybe ordinal, to some degree. Normally in machine learning, ordinal data are treated as categorical, and unless the number of different categories is high, this should not result in significant loss of information.

What about slope? To a machine learning person, the naming alone seems to suggest a continuous feature; and values as nicely ordered as 1, 2, 3 might make you think that the variable must be at least ordinal. However, a quick web search already turns up a different, and much more complicated, reality[²](#chapter20.xhtml_fn20_2). We'll thus definitely want to treat this variable as categorical. (If this were a real-world task, we should try consulting a domain expert, to find out whether there's a better solution.)

Finally, for ca, we – or me, actually – don't know the implication of how many major blood vessels (zero to four) got *colored by fluoroscopy*. (Again, if you have access to a domain expert, make use of the opportunity and ask them.) The safest way is to not assume an equal distance between measurements, but treat this feature as merely ordinal, and thus, categorical.

Now that we've discussed what to do, we can implement our data provider: heart_dataset().

## 20.2 A torchdataset for Tabular Data

Beyond adequate feature representation, there is one additional thing to take care of. The dataset contains unknown values, which we coded as NA:

![](images/comp20_2.jpg)![](images/comp20_3.jpg)

Fortunately, these occur in two columns only: thal and ca.

![](images/comp20_4.jpg)![](images/comp20_5.jpg)![](images/comp20_6.jpg)![](images/comp20_7.jpg)

Seeing how we're totally clueless as to what caused these missing values, and considering that – conveniently – both features in question are categorical and of low cardinality, it seems easiest to just have those NAs represented by an additional factor value.

That decided, we can implement heart_dataset(). Numerical features will be scaled, a measure that should always be taken when they're of different orders of magnitude. This will significantly speed up training.

As to the categorical features, one thing we *could* do is one-hot encode them. For example:

![](images/comp20_8.jpg)![](images/comp20_9.jpg)

With one-hot encoding, we guarantee that each feature value differs from all others exactly to the same degree. However, we can do better. We can use a technique called *embedding* to represent these feature values in a space where they are *not* all equally distinct from one another.

We'll see how that works when we build the model, but now, we need to make sure the prerequisites are satisfied. Namely, torch's embedding modules expect their input to be integers, not one-hot encoded vectors (or anything else). So what we'll do is convert the categorical features to factors, and from there, to integers.

Putting it all together, we arrive at the following dataset() definition:

![](images/comp20_10.jpg)

Let's see if the output it produces matches our expectations.

![](images/comp20_11.jpg)![](images/comp20_12.jpg)

It does.

This is a small dataset, so we'll forego creation of separate test and validation sets.

![](images/comp20_13.jpg)

We're ready to move on to the model. But first, let's talk about *embeddings*.

## 20.3 Embeddings in Deep Learning: The Idea

The main idea behind embeddings, the way this term is used in deep learning, is to go beyond the default “all are equally distinct from each other” representation of categorical values.

As in one-hot encoding, scalars get mapped to vectors. But this time, there's no restriction as to how many slots may be non-empty, or as to the values they may take. For example, integers 1, 2, and 3 could get mapped to the following tensors:

![](images/comp20_14.jpg)

Now, we can use nnf_cosine_similarity() to find out how close to each other these vectors are. Working, for convenience, in two dimensions, say we have two parallel vectors, pointing in the same direction. The angle between them is zero, and its cosine is one:

![](images/comp20_15.jpg)![](images/comp20_16.jpg)

Thus, a value of one indicates maximal similarity. In contrast, now take them to still be parallel, but pointing in opposite directions. The angle is one-hundred-eighty degrees, and the cosine is minus one:

![](images/comp20_17.jpg)![](images/comp20_18.jpg)

These vectors are maximally dissimilar. In-between, we have angles around ninety degrees, with vectors being (approximately) orthogonal; or “independent”, in common parlance. With an angle of exactly ninety degrees, the cosine is zero:

![](images/comp20_19.jpg)![](images/comp20_20.jpg)

Things work analogously in higher dimensions. So, we can determine which of the above vectors one, two, and three are closest to each other:

![](images/comp20_21.jpg)![](images/comp20_22.jpg)

Looking at how those were defined, these values make sense.

## 20.4 Embeddings in deep learning: Implementation

By now you probably agree that embeddings are useful. But how do we get them?

Conveniently, these vectors are learned as part of model training. *Embedding modules* are modules that take integer inputs and learn to map them to vectors.

When creating such a module, you specify how many different integers there are (num_embeddings) and how long you want the learned vectors to be (embedding_dim). Together, these parameters tell the module how its weight matrix should look. The weight matrix is nothing but a look-up table (a mutable one, though!) that maps integers to corresponding vectors:

![](images/comp20_23.jpg)![](images/comp20_24.jpg)

At module creation, these mappings are initialized randomly. Still, we can test that the code does what we want by calling the module on some feature – slope, say:

![](images/comp20_25.jpg)![](images/comp20_26.jpg)

Now, you could say that we glossed over, with a certain nonchalance, the question of how these mappings are optimized. Technically, this works like for any module: by means of backpropagation. *But there is an implication:* It follows that the overall model, and even more importantly, the given *task*, will determine how “good” those learned mappings are.

And yet, there is something even more important: the *data*.

Sure, that goes without saying, you may think. But when embeddings are used, the learned mappings are sometimes presented as an additional outcome, a surplus benefit, of sorts. For example, the model itself might be a classifier, predicting whether people are going to default on a loan or not. Now assume that there is an input feature – ethnicity, say – that is processed using embeddings. Once the model's been trained, the acquired representation is extracted. In turn, that representation will reflect all problems – biases, injustices, distortions – that are present in the training dataset.

Below, I will show how to obtain and plot such a representation. To a domain expert, this representation may or may not seem adequate; in any case, no harm is likely to be caused *in this example*. However, when working on real-world tasks, we always have to be aware of possible harms, and rigorously analyse any biases and assumptions inherent in the training workflow.

Getting back to the implementation, here is the embedding module we use for our task. Actually, there is no *single* embedding module; there is one for each categorical feature. The wrapper, embedding_module(), keeps them all in an nn_module_list(), and when called, iterates over them and concatenates their outputs:

![](images/comp20_27.jpg)

This wrapper – let's call it “embedder” – will be one of the modules that make up the top-level model.

## 20.5 Model and Model Training

The top-level module's logic is straightforward. For the categorical part of its input, it delegates to the embedder, and to the embeddings obtained it appends the numerical part. The resulting tensor is then passed through a sequence of linear modules:

![](images/comp20_28.jpg)

Looking at the final output, you see that these are raw scores, not probabilities. With a binary target, this means we'll make use of nn_bce_with_logits_loss() to train the model.

Now, we still need some housekeeping and configuration:

![](images/comp20_29.jpg)

Note here the requested embedding dimension(s), embedding_dim.

Usual best practice would choose lower values, corresponding, roughly, to half a feature's cardinality. For example, if there were thirty different values for some category, we might go with a vector length of about fifteen. And definitely, this is what I'd do if I *had* thirty values. But in this example, cardinalities are much lower: two, three, four, or five. (And that's already with NA taken as an additional factor value.) Halving those numbers would hardly leave any representational capacity. So here, I went the opposite way: give the model a significantly bigger space to play with. (Beyond seven, the chosen value, I didn't see further training improvements.)

All preparatory work done, we can train the model. Normally, at this point we'd run the learning rate finder. Here, the dataset really is too small for that to make sense, at least without substantially tweaking the learning rate finder's default settings. Also, with a dataset as tiny as this, experimentation takes very little time; and a few quick experiments are what the learning rate chosen is based on.

![](images/comp20_30.jpg)![](images/comp20_31.jpg)![](images/comp20_32.jpg)

As you see ([Fig. 20.1](#chapter20.xhtml_fig20_1)), model training went smoothly, and yielded good accuracy.

![](images/fig20_1.jpg)

[Figure 20.1](#chapter20.xhtml_b20fig20_1) Losses and accuracies (training and validation, resp.) for binary heart disease classification.

Before we leave the topic of tabular data, here's how to extract, post-process, and visualize the learned representations.

## 20.6 Embedding-generated Representations by Example

Here, example-wise, is the weight matrix for slope.

![](images/comp20_33.jpg)![](images/comp20_34.jpg)

For visualization, we'd like to reduce the number of dimensions from seven to two. We can accomplish that by running PCA – Principal Components Analysis – using R's native prcomp():

![](images/comp20_35.jpg)![](images/comp20_36.jpg)

This printout reflects two pieces of information: the standard deviations of the principal components (also available as pca$sdev), and the matrix of variable loadings (also available as pca$rotation).

The former reflect how important the resulting components are; we use them to decide if reduction to two components seems permissible. Here's how much variance is explained by the three components each:

![](images/comp20_37.jpg)![](images/comp20_38.jpg)

From that output, leaving out the third component is more than permissible.

The matrix of variable loadings, on the other hand, tells us how big a role each variable (here: each slot in the learned embeddings) plays in determining the “meaning” of a component. Here, a visualization is more helpful than the raw numbers ([Fig. 20.2](#chapter20.xhtml_fig20_2)):

![](images/comp20_39.jpg)![](images/fig20_2.jpg)

[Figure 20.2](#chapter20.xhtml_b20fig20_2) heart_disease$slope: PCA of embedding weights, biplot visualizing factor loadings.

This plot could be taken as indicating that – from a purely representational standpoint, i.e., not taking into account training performance – an embedding dimensionality of four would have been sufficient.

Finally, how about the main thing we're after: a representation of slope categories in two-dimensional space?

This information is provided by pca$x. It tells us how the original input categories relate to the principal components.

![](images/comp20_40.jpg)![](images/comp20_41.jpg)

Leaving out the third component, the distribution of categories in (two-dimensional) space is easily visualized ([Fig. 20.3](#chapter20.xhtml_fig20_3)):

![](images/comp20_42.jpg)![](images/fig20_3.jpg)

[Figure 20.3](#chapter20.xhtml_b20fig20_3) heart_disease$slope: PCA of embedding weights, locating the original input values in two-dimensional space.

Whether this representation makes sense, I'll leave to the experts to judge. My goal here was to demonstrate the technique, so you can employ it when it *does* yield some insight. Even when not, embedding modules do contribute substantially to training success for categorical-feature or mixed-feature data.

# 21Time Series

DOI: [10.1201/9781003275923-21](https://doi.org/10.1201/9781003275923-21)

In this chapter, we'll again look at a new type of data: time series. Previously, moving on from images to tabular data, we found a substantial difference in that image data are homogeneous, while tabular data aren't. With images, individual values correspond to pixels, or positions on a grid. With tabular data, values can – in principle – be “anything”; but most often, we deal with a mix of categorical, ordinal, and numerical data. However, both types of application have one thing in common: All values relate to the same point in time.

With time series, we're facing a new situation. Assume the series is one-dimensional, that is, it has a single feature. Thus, the data type is homogeneous. But now, the input is a sequence. What follows?

Before, when a mix of data types were present, we found we had to do some pre-processing up-front. We also saw that, by adding in a new type of module – the embedding module – we could refine and enhance the overall (linear) model. Now though, a bigger change is needed. We again will have to do some pre-processing; but this time, we'll also need a different type of top-level *model*, a type as different from the standard feed-forward architecture as is the convolutional one we already studied.

## 21.1 Deep Learning for Sequences: The Idea

Say we have a sequence of daily average temperatures, measured in degrees Celsius: -1.1, 2.0, -0.2, -0.9, 4.5, -3.6, -9.1. Clearly, these values are not independent; we'd hardly guess that the very next measurement would result in, say, 21. In fact, if these seven averages were all you're given, your best guess for the next day would probably just be -9.1. But when people say “time series”, they have longer sequences in mind. With longer sequences, you can try to detect patterns, such as trends or periodicities. And that's what the established techniques in time series analysis do.

For a deep learning model to do the same, it first of all has to “perceive” individual values as sequential. We make that happen by increasing tensor dimensionality by one, and using the additional dimension for sequential ordering. Now, the model has to do something useful with that. Think back of what it is a linear model is doing: It takes input **X**, multiplies by its weight matrix **W**, and adds bias vector **b**:

$$\begin{array}{r} {f(\mathbf{X}) = \mathbf{XW} + \mathbf{b}} \end{array}$$

In sequence models, this type of operation is still present; it's just that now, it is executed for every time step – i.e., every position in the sequence – in isolation. But this means that now, the relationship *between time steps* has to be taken care of. To that end, the module takes what was obtained at the previous time step, applies a different weight matrix, and adds a different bias vector. This, in itself, is again an affine transformation, – just not of the input, but of what is called the previous *state*. The outputs from both affine computations are added, and the result then serves as the prior state to the computation due at the next time step.

In other words, *at each time step*, two types of information are combined: the (weight-transformed) input for the current time step, and the (weight-transformed) state that resulted from processing the previous one. In math:

$$\begin{array}{r} {state_{(t)} = f(\mathbf{W}_{\mathbf{input}}\mathbf{X}_{(\mathbf{t})} + \mathbf{b}_{\mathbf{input}} + \mathbf{W}_{\mathbf{state}}\mathbf{X}_{(\mathbf{t} - \mathbf{1})} + \mathbf{b}_{\mathbf{state}})} \end{array}$$

This logic specifies a *recurrence relation*, and modules implementing it are called *recurrent neural networks* (RNNs). In the next section, we'll implement such a module ourselves; you'll see how, in code, that recurrence maps to straightforward iteration. Before, two remarks.

First, in the above formula, the function applied to the sum of the two transformations represents an activation; typically for RNNs, the default is the hyperbolic tangent, torch_tanh().

Second, in the official torch documentation, you'll see the formula written this way:

$$\begin{array}{r} {h_{(t)} = f(\mathbf{W}_{\mathbf{i}\_\mathbf{h}}\mathbf{X}_{(\mathbf{t})} + \mathbf{b}_{\mathbf{i}\_\mathbf{h}} + \mathbf{W}_{\mathbf{h}\_\mathbf{h}}\mathbf{X}_{(\mathbf{t} - \mathbf{1})} + \mathbf{b}_{h\_ h})} \end{array}$$

Here *h* stands for “hidden”, as in “hidden state”, and subscripts *i*_*h* and *h*_*h* stand for “input-to-hidden” and “hidden-to-hidden”, respectively. The reason I'd like to de-emphasize the “hidden” in “hidden state” is because in the torch implementation, the state is not necessarily hidden from the user. You'll see what I mean below. (Pretty soon, I'll give up resistance against the term, though, since it is ubiquitous in descriptive prose as well as code (for example, as regards variable naming). But I wanted to state this clearly at least once, so you won't be confused when mapping your mental model of the algorithm to the behavior of torch RNNs.

## 21.2 A Basic Recurrent Neural Network

In the above discussion, we identified two basic things a recurrent neural network has to do: (1) iterate over the input sequence; and (2) execute the “business logic” of a sequence, that is, combine information from the previous as well as the current time step.

Commonly, these duties are divided between two different objects. One, referred to as the “cell”, implements the logic. The other takes care of the iteration. The reason for this modularization is that both “inner” and “outer” logic should be modifiable independently. For example, you might want to keep the way you iterate over time steps, but modify what happens at each point in the iteration. This will get more concrete later, when we talk about the most-used sub-types of RNNs.

In our basic implementation of a basic RNN, both cell and iteration handler are nn_module()s. First, we have the *cell*.

### 21.2.1 Basic rnn_cell()

The logic combines two affine operations; and affine operations are just what linear modules are for. We therefore just have our cell delegate to two linear modules, append the respective outputs, and apply a *tanh* activation.

As already alluded to above, in naming the modules and parameters, I'm following the torch conventions, so things will sound familiar when we move on to actual torch modules. Most notably, this includes referring to the state as “hidden state”, and thus, to its dimensionality as hidden_size, even though state is hidden from the user only under certain circumstances (which we'll come to).

![](images/comp21_1.jpg)

From the way the cell has been defined, we see that to instantiate it, we need to pass hidden_size and input_size – the latter referring to the number of features in the dataset. Let's make those 3 and 1, respectively:

![](images/comp21_2.jpg)

As a quick test, we call the module on a (tiny) batch of data, passing in the previous (or: initial) state. As in the actual torch implementation, the state is initialized to an all-zeros tensor:

![](images/comp21_3.jpg)![](images/comp21_4.jpg)

Note the dimensionality of the output. For each batch item, we get the new state, of size hidden_size.

Now, a cell is not normally supposed to be called by the user; instead, we should call the to-be-defined rnn_module(). That module will take care of the iteration, delegating to an instance of rnn_cell() at each step. Let's implement this one next.

### 21.2.2 Basic rnn_module()

Conceptually, this module is easily characterized – it iterates over points in time. But there are a few things to note in the implementation that follows.

First, note that it expects a single argument to forward(), not two – there is no need to pass in an initial state. (In actual torch implementations, the user can pass an initial state to start from, if they want. But if they don't, the state will start out as all zeros, just like in this prototype.)

Second, and most importantly, let's talk about the dimensionality of x, the single input argument. Where the cell operates on tensors of size batch_size times num_features, the iteration module expects its input to have an additional dimension, inserted at position two – right “in the middle”. You can see this in the line

![](images/comp21_5.jpg)

This additional dimension is used to capture evolution over time. rnn_module() will iterate over its values, call rnn_cell() for each step in the sequence, and keep track of the outputs:

![](images/comp21_6.jpg)

As you see, in every call to self$cell, the previous state is passed as well, fulfilling the contract on rnn_cell$forward().

The complete code for rnn_module() is just slightly longer than that for the cell:

![](images/comp21_7.jpg)

Note how dimension two, the one that, in the input, held the time dimension, now is used to pack the states obtained for each time step. I'll say more about that in a second, but first, let's test that module. I'll stay with a state size (hidden_size) of three, and make our sample input have four consecutive measurements:

![](images/comp21_8.jpg)![](images/comp21_9.jpg)

So, rnn_module() returns a list of length two. First in the list is a tensor containing the states at all time steps – for each batch item, and for each unit in the state. At the risk of being redundant, here are its dimensions:

![](images/comp21_10.jpg)![](images/comp21_11.jpg)

The reason I'm stressing this is that you'll see the same convention reappear in the actual torch implementation, and the conventions associated with processing time series data can take some time to get accustomed to.

Now, what about the second tensor? It really is a slice of the first – one reflecting the final state only. Correspondingly, its number of dimensions is reduced by one:

![](images/comp21_12.jpg)![](images/comp21_13.jpg)

Now, as users, why would we need that second tensor?

We don't. We can just do the slicing ourselves. Remember how, above, I first tried to avoid the term “hidden states”, and said I'd rather just talk about “states” instead? This is why: Whether the states *really* are hidden is up to implementation, that is, *developer choice*. A framework could decide to return the very last state only, unless the caller explicitly asks for the preceding ones. In that case, it would make sense to talk about “the” output on the one hand, and the sequence of “hidden states”, on the other. We *could* have coded our sample implementation like that. Instead, we were following torch's nn_rnn(), which you'll encounter in a second.

Thus, what I'm saying is: It all is a matter of conventions. But this doesn't explain *why* the torch developers chose to return an additional, sliced-to-the-last-time-step, tensor: This clearly seems redundant. Is it?

Well, it often is. *Whether* it is or not depends, for one, on the type of RNN. If you use torch's nn_rnn() (a “simple” RNN implementation not much employed in practice) or nn_gru() – creating a default *Gated Recurrent Network*, one of two “classical”, tried-and-true architectures – it will be. If, on the other hand, you ask torch for a setup where a single RNN module really is a composite of layers, and/or you use an *LSTM* (*Long Short-Term Memory* Network, the second “classic”), then one tensor will not be a subset of the other.

At this point, it definitely is time to look at those torch modules.

## 21.3 Recurrent Neural Networks in torch

Here, first, is nn_rnn(), a more feature-rich, but similar-in-spirit to our prototype recurrent module. In practice, you'll basically always use either nn_gru() or nn_lstm(), which is why we won't spend much time on it. Especially, we don't talk about optional arguments (yet), with two exceptions.

![](images/comp21_14.jpg)

Both batch_first and num_layers arguments are optional. The latter, num_layers, allows for creating a stack of RNN modules instead of a single one; this is convenient because the user does not have to worry about how to correctly wire them together. The default, though, is 1: exactly what we're passing in, above. The reason I'm specifying it explicitly is just so you know it exists, and aren't confused by the module's output. Namely, you'll see that the second in the list of tensors returned by rnn$forward() has an additional dimension that indicates the layer.

In contrast, batch_first is not set to its default; and it's essential to be aware of this. By default, the convention for RNNs differs from those for other modules; if we didn't pass the argument, torch would expect the first dimension to be representing time steps, not batch items. In this book, we'll always pass batch_first = TRUE.

Now, calling that RNN on the same test tensor we used in our manual implementation above, and checking the dimensions of the output, we see:

![](images/comp21_15.jpg)![](images/comp21_16.jpg)

The first tensor in the list has a shape that exactly matches what would be returned by our manual implementation.

Semantically, the respective second tensors in the output lists match up as well, in that both of them zoom in on the final state. But torch, allowing for the chaining of several RNNs in a single module, returns the final state *per layer*. In the torch implementation, is that second tensor redundant? It is, in our example. But were we to create a multi-layer RNN, it would give us information not contained in the first tensor: namely, the last hidden state for each non-final layer.

## 21.4 RNNs in Practice: GRU and LSTM

Basic recurrent networks, as created by nn_rnn(), are nice for explanatory purposes, but hardly ever used in practice. The reason is that when you back-propagate through a long recurrence structure, gradients are likely to either “die” or get out of bounds. These are the so-called “vanishing gradient” and “exploding gradient” problems, respectively.

Already three decades before the compute- and big-data accelerated “era of deep learning”, an algorithmic solution had been found. *Long Short-Term Memory Networks*, described in [Hochreiter and Schmidhuber (1997)](#refbib.xhtml_refbib6), enabled training on reasonably long sequences by introducing so-called *gates* that act as filters in various places of the state-threading calculation. *Gated Recurrent Units*, put forward (much more recently) in [K. Cho et al. (2014)](#refbib.xhtml_refbib3), are similar in spirit, but a bit simpler. Together, both architectures dominate the space.

With these models introducing additional logic, we see how the division-of-labor strategy introduced above is useful: Iteration and state threading are taken care of by different modules. This means that, in principle, we could design our own LSTM or GRU *cell*, and then, iterate over it in the same fashion as before. Of course, there is no need to re-implement existing functionality. But following the same modularization approach, we can nicely experiment with variations to the processing logic if we want.

Now, let's see what is returned by nn_gru() and nn_lstm(), the constructors corresponding to the aforementioned architectures. At this point, I should quickly comment on optional arguments I haven't mentioned before.

In general, the argument list is the same for nn_rnn(), nn_gru(), and nn_lstm().

We have to indicate the number of features (input_size) and the size of the state (hidden_size); we deliberately pass in batch_first = TRUE; we can have torch chain several RNNs together using num_layers. In case we *do* want to stack layers, we can drop out a fraction of interconnections using, well, dropout. Finally, there is bidirectional. By default, this argument is set to FALSE, meaning we're passing through the sequence chronologically. With bidirectional = TRUE, there is an additional pass in reverse order, and weights from both passes are combined. Essentially, what we're doing is predicting present from past as well as past from present. This may sound like “cheating”, but really, is not; it's just making optimal use of dependencies in past data.

To keep our examples in sync, I'll now instantiate the GRU and LSTM modules in the same way as nn_rnn() above, making use of single layer and a single direction.

First, a GRU:

![](images/comp21_17.jpg)![](images/comp21_18.jpg)

As you see, dimension-wise, the output returned from a GRU is analogous to that of a simple RNN.

With LSTM, however, we see a difference:

![](images/comp21_19.jpg)![](images/comp21_20.jpg)

Instead of two, we now have three tensors. The first and second are no different from what we've seen so far; meaning, the second is as redundant as for a GRU or a simple RNN. (At least when there's just a single layer). What about the third? Shape-wise, it looks like the second, the one we know returns the “hidden state”. In fact, it reflects an *additional* state, one not present in a GRU. And this one – often called *cell* state – *really* is available to the user only for the last time step, even for single-layer LSTMs.

You could say that with LSTMs, some hidden states are more hidden than others.

Now that we've gained some familiarity with torch's RNN-related conventions, we look at an actual time series application.

## 21.5 Forecasting Electricity Demand

Our example time series, called vic_elec, is available from package tsibbledata. It reflects aggregated electricity demand for Victoria, Australia, measured in half-hour intervals. Additional features (which we won't use here) include temperature and a holiday indicator. The dataset spans three years, ranging from January, 2012 to December, 2014.

Before we start, we need to define our task. In fact, there'll be two of them. In both, we'll attempt to predict future temperature based on past measurements. First, we'll see how to predict the very next measurement; in terms of measurement intervals, that's a single time step ahead. Then, we'll modify the code to allow for forecasting several time steps in advance.

### 21.5.1 Data inspection

The dataset being part of an ecosystem of packages dedicated to time series analysis, there is not much to be done in terms of pre-processing. However, as always or even more so, it is worth our while to take time for data exploration.

![](images/comp21_21.jpg)![](images/comp21_22.jpg)

Concretely, we'll want to know what kinds of periodicities there are in the data. Conveniently, we can obtain a decomposition into trend, various seasonal components, and a remainder using feasts::STL(). Here's what we see for a single year ([Fig. 21.1](#chapter21.xhtml_fig21_1)):

![](images/comp21_23.jpg)![](images/fig21_1.jpg)

[Figure 21.1](#chapter21.xhtml_b21fig21_1) One year of electricity demand, decomposed into trend, seasonal components, and remainder.

In this plot, the scale bar on the left immediately signals a component's importance: the smaller the bar, the more dominant the effect. Not surprisingly, day of week matters; so does time of day.

For greater granularity, we zoom in on a single month ([Fig. 21.2](#chapter21.xhtml_fig21_2)).

![](images/comp21_24.jpg)![](images/fig21_2.jpg)

[Figure 21.2](#chapter21.xhtml_b21fig21_2) A single month of electricity demand, decomposed into trend, seasonal components, and remainder.

Here, I've picked January, right in the hot Australian summer. Demand for electricity, then, arises as a need for cooling, not heating. We clearly see how it's highest around noon, and lowest during the night. Every week, it peaks on Mondays and Tuesdays, declines on Wednesdays, and is more or less stable in the second half of the week.

Now, while those two periodicities are important, the half-hourly rhythm clearly isn't. For training the network, I'll thus aggregate pairs of adjacent values, reducing the number of measurements to a half. Since now, changes between consecutive values are bigger, this also makes the task harder.

### 21.5.2 Forecasting the very next value

We start with the more modest goal: predicting the very next data point. First of all, we need a custom torch::dataset().

#### 21.5.2.1 A dataset() for single-step prediction

In our demonstration of how torch RNNs work, we made use of a toy data tensor that looked like this: torch_randn(2, 4, 1).

Here, the first dimension corresponded to batch items; the second, to time steps; and the third, to features. The batch dimension will be taken care of by the dataloader(). Thus, for the dataset(), the task to return a single predictor reduces to picking just as many consecutive measurements as desired, and stacking them in the first dimension. The corresponding target, in this first setup, should be the single measurement right after the last step in the predictor sequence.

So in principle, .getitem(), when asked for the item at position i, should return the following:

![](images/comp21_25.jpg)

The code you'll find below is a variation on this theme. Depending on the time series in question, stacking consecutive measurements like this may result in individual batches looking hardly any different from each other. To avoid redundancy, we could do the following: Instead of iterating over the series in order, we take samples. At construction time, the torch::dataset() is told what fraction of the data we'd like to be served in each epoch, and prepares a set of indices. Then at runtime, it iterates over those indices. In the present case, sampling is not really needed, since anyway we've decided on hourly aggregation, and the time series itself isn't excessively long to start with. The reason I'm showing this technique is that you might find it useful in other applications.

Now, take a look at how we initialize the dataset(). If it is supposed to stack consecutive measurements, it has to be told the desired number of time steps. For easy experimentation, we make that parameter (called n_timesteps) a constructor argument.

Here is the complete dataset() code:

![](images/comp21_26.jpg)

Given that vic_elec holds three years of data, a by-year split into training, validation, and test sets seems to suggest itself. Here, we perform the split, right after aggregating by full hour:

![](images/comp21_27.jpg)

In the dataset() definition, you may have noticed the use of train_mean and train_sd to standardize the data. Time to compute them:

![](images/comp21_28.jpg)

Now, we're all set to construct the dataset() objects – but for one decision: What is a good value for n_timesteps? As with every hyper-parameter, in the end, nothing can beat experimentation. But based on data exploration, we can establish a lower bound: We definitely want to capture variation over day *and* week. With the hourly-aggregated data, this gives us a minimum length of 168:

![](images/comp21_29.jpg)

Now, we instantiate the dataset() objects, and immediately check tensor shapes:

![](images/comp21_30.jpg)![](images/comp21_31.jpg)

Next, the respective dataloader()s:

![](images/comp21_32.jpg)![](images/comp21_33.jpg)

Once we're dealing with batches we *do* see the required three-dimensional structure of the input tensor.

#### 21.5.2.2 Model

In the model, the main workhorse is the LSTM. The number of LSTM-internal layers is configurable, the default being set to one. Its final output (or: “hidden state”; more on that below) is passed on to a linear module that outputs a single prediction.

![](images/comp21_34.jpg)

Note two things about the top-level module's definition. First, its constructor accepts two dropout-related arguments. The first, dropout, specifies the fraction of elements to be zeroed out on the path between LSTM and linear module; the second, rec_dropout, gets passed on to the LSTM, to be made use of between individual layers. (If there is just a single layer, this parameter has to equal zero, its default.)

Secondly, in forward(), I'm showing two equivalent ways to pass output from the LSTM to the linear module. We can either ask torch for “the output”, and then, take the subset of values corresponding to the last time step only; alternatively, we can extract the “hidden state” tensor and zoom in on the final layer. Of course, since whatever choice we make is fine, there is no need to complicate the decision; I merely wanted to take the occasion to, one final time, illustrate how to “talk RNN” with torch.

#### 21.5.2.3 Training

Like so often, we start the training process by running the learning rate finder. The model we're training is modest in size (12,928 parameters overall!), but powerful – not in the least due to the stacking of LSTM layers.

![](images/comp21_35.jpg)

From the plot ([Fig. 21.3](#chapter21.xhtml_fig21_3)), a maximal learning rate of 0.1 seems like a sensible choice, at least when combined with the one-cycle learning rate scheduler. Indeed, we see fast progress ([Fig. 21.4](#chapter21.xhtml_fig21_4)):

![](images/comp21_36.jpg)![](images/comp21_37.jpg)![](images/fig21_3.jpg)

[Figure 21.3](#chapter21.xhtml_b21fig21_3) Learning rate finder output for the one-step-ahead-forecast model.

![](images/fig21_4.jpg)

[Figure 21.4](#chapter21.xhtml_b21fig21_4) Fitting a one-step forecast model on vic_elec.

#### 21.5.2.4 Inspecting predictions

Using luz::evaluate(), we can check whether performance on the test set approximately matches that on the validation set. Here is mean squared error, as obtained from test-set predictions:

![](images/comp21_38.jpg)![](images/comp21_39.jpg)

But really, what does this value tell us? We need to actually *look* at forecasts to decide whether predictions are any good.

For visualization, let's choose a subset of the test data – the final month, say. We obtain predictions, and display them together with the actual measurements ([Fig. 21.5](#chapter21.xhtml_fig21_5)):

![](images/comp21_40.jpg)![](images/fig21_5.jpg)

[Figure 21.5](#chapter21.xhtml_b21fig21_5) One-step ahead forecast on the last month of test set.

Predictions look good! However, we know this was the simpler task of the two.

### 21.5.3 Forecasting multiple time steps ahead

In reality, being able to predict a single measurement may not necessarily be of great use. Fortunately, not much adaptation is required to obtain multiple predictions from this type of model. In principle, we just have to modify the output size of the final linear layer. For performance reasons, we'll go a bit further, but it'll still be a moderate change.

Since the target now is a sequence, we also have to adapt the dataset().

#### 21.5.3.1 Dataset() adaptation

Just like the number of consecutive measurements in an input tensor, that of the target tensors should be configurable. We therefore introduce a new parameter, n_forecast, that indicates the desired length:

![](images/comp21_41.jpg)

We'll attempt to forecast demand for the subsequent seven days. Thus, n_timesteps and n_forecast are equal; but that's a coincidence, not a requirement.

![](images/comp21_42.jpg)

#### 21.5.3.2 Model adaptation

In the model, we replace the final linear layer by a tiny multi-layer perceptron. It will return n_forecast predictions for each time step.

![](images/comp21_43.jpg)

#### 21.5.3.3 Training

Not surprisingly, the training process is unaltered. It again starts with running the learning rate finder ([Fig. 21.6](#chapter21.xhtml_fig21_6)):

![](images/comp21_44.jpg)![](images/fig21_6.jpg)

[Figure 21.6](#chapter21.xhtml_b21fig21_6) Learning rate finder output for multiple-step prediction.

Based on that result, I'll go with a lower maximal rate this time.

![](images/comp21_45.jpg)![](images/comp21_46.jpg)

The loss curves ([Fig. 21.7](#chapter21.xhtml_fig21_7)) look decent; how about actual forecasts?

![](images/fig21_7.jpg)

[Figure 21.7](#chapter21.xhtml_b21fig21_7) Fitting a multiple-step forecast model on vic_elec.

#### 21.5.3.4 Inspecting predictions

As before, let's first formally check that performance on the test set does not differ too much from that on the validation set.

![](images/comp21_47.jpg)![](images/comp21_48.jpg)

For visualization, we again look at the very last month only.

![](images/comp21_49.jpg)

With each forecast now covering a week of measurements, we can't display them all in the same plot. What we *can* do is pick a few sample indices, nicely spread out over the month, and plot those ([Fig. 21.8](#chapter21.xhtml_fig21_8)):

![](images/comp21_50.jpg)![](images/fig21_8.jpg)

[Figure 21.8](#chapter21.xhtml_b21fig21_8) A sample of week-long forecasts on the last month of test set.

It is instructive to take a closer look. The daily and weekly rhythms are present; very much so in fact. What's harder to devine, from the model's point of view, are the mini-trends we see developing over the month. Without any external “cues”, how should it know that next week, demand for electricity will raise over (or fall below) the current level? To significantly improve predictions, we would have to incorporate additional data – for example, temperature forecasts. Since no book can cover everything, we won't pursue that topic here; instead, we'll move on to our last deep learning application: classifying speech utterances.

# 22Audio Classification

DOI: [10.1201/9781003275923-22](https://doi.org/10.1201/9781003275923-22)

In our final chapter on deep learning, we look at the fascinating topic of audio signals. And here, part of my goal is to convince you (if you aren't convinced yet) of the utmost importance of *domain knowledge*. Let me explain.

Far too often, machine learning is seen as a magical device that, when employed in a technically correct way, will yield great results, however, little the model developer (or user) may know about the domain in question. In previous chapters, we've already seen that this is not true, not even in the case of seemingly “simple” datasets. Essentially, we saw that pre-processing matters – *always* – and that to adequately pre-process data, we need to know what they're supposed to represent. However, techniques of incorporating domain knowledge into the machine learning workflow can go a *lot* further. This is a topic that, definitely, deserves a book of its own. But this chapter hopes to offer something like a glimpse ahead: With audio signals, we will encounter a technique that, beyond being of great appeal in itself, has the strength of generalizing to a wide range of applications that deal with comparable data.

Let's start by characterizing the task.

## 22.1 Classifying Speech Data

The speech command dataset ([Warden (2018)](#refbib.xhtml_refbib18)) comes with torchaudio, a package that does for auditory data what torchvision does for images and video. As of this writing, there are two versions; the one provided by torchaudio is number one. In that version, the dataset holds recordings of thirty different, one- or two-syllable words, uttered by different speakers; there are about 65,000 audio files overall. The task is to predict, from the audio recording, which word was spoken.

To see what is involved, we download and inspect the data.

![](images/comp22_1.jpg)![](images/comp22_2.jpg)

Picking a sample at random, we see that the information we'll need is contained in four properties: waveform, sample_rate, label_index, and label.

The first, waveform, will be our predictor.

![](images/comp22_3.jpg)![](images/comp22_4.jpg)

Individual tensor values are centered at zero, and range between −1 and 1\. There are 16,000 of them, reflecting the fact that the recording lasted for one second, and was registered at (or has been converted to, by the dataset creators) a rate of 16,000 samples per second. The latter information is stored in sample$sample_rate:

![](images/comp22_5.jpg)![](images/comp22_6.jpg)

All recordings have been sampled at the same rate. Their length almost always equals one second; the – very – few ones that are minimally longer we can safely truncate.

Finally, the target is stored, in integer form, in sample$label_index, with the corresponding word available from sample$label:

![](images/comp22_7.jpg)![](images/comp22_8.jpg)

How does this audio signal “look” ([Fig. 22.1](#chapter22.xhtml_fig22_1))?

![](images/comp22_9.jpg)![](images/fig22_1.jpg)

[Figure 22.1](#chapter22.xhtml_b22fig22_1) The spoken word “bird”, in time-domain representation.

What we see is a sequence of amplitudes, reflecting the sound wave produced by someone saying “bird”. Put differently, we have here a time series of “loudness values”. Even for experts, guessing *which* word resulted in those amplitudes is an impossible task. This is where domain knowledge is relevant. The expert may not be able to make much of the signal *in this representation*; but they may know a way to more meaningfully represent it.

At this point, you may be thinking: Right; but just because the task is impossible for human beings it need not be impossible for a machine! After all, a neural network and a person process information very differently. Maybe an RNN, trained on these waves, can learn to correctly map them to a set of words!

That could indeed be – you may want to try – but it turns out there is a better way, one that both appeals to our, human, desire for understanding *and* uses deep learning in a most beneficient way.

This better way is owed to a mathematical fact that – for me, at least – never ceases to inspire awe and wonder.

## 22.2 Two Equivalent Representations

Imagine that instead of as a sequence of amplitudes over time, the above wave were represented in a way that had no information about time at all. Next, imagine we took that representation and tried to recover the original signal. For that to be possible, the new representation would somehow have to contain “just as much” information as the wave we started from. That “just as much” is obtained by the *Fourier Transform*, and it consists of the magnitudes and phase shifts of the different *frequencies* that make up the signal. In [part three](#part3.xhtml), we'll play around quite a bit with the Fourier Transform, so here I'll keep the introduction brief. Instead, I'll focus on the elegant symbiosis that will result, once we've arrived at the final pre-processing step. But we're not quite there yet.

To start, how does the Fourier-transformed version of the “bird” sound wave look? We obtain it by calling torch_fft_fft() (where fft stands for Fast Fourier Transform):

![](images/comp22_10.jpg)![](images/comp22_11.jpg)

The length of this tensor is the same; however, its values are not in chronological order. Instead, they represent the *Fourier coefficients*, corresponding to the frequencies contained in the signal. The higher their magnitude, the more they contribute to the signal ([Fig. 22.2](#chapter22.xhtml_fig22_2)):

![](images/comp22_12.jpg)![](images/fig22_2.jpg)

[Figure 22.2](#chapter22.xhtml_b22fig22_2) The spoken word “bird”, in frequency-domain representation.

From this, alternate, representation, we could go back to the original sound wave by taking the frequencies present in the signal, weighting them according to their coefficients, and adding them up. (That opposite direction is called the *Inverse Fourier Transform*, and available in torch as torch_fft_ifft().)

This, in itself, is incredibly fascinating; but how does it help us with our task of classifying audio signals? Were we to work with the sound waves themselves, we'd feed them into an RNN. With frequencies, there is no recurrence relation; so RNNs are not an option. We could use a feed-forward neural network, then. But there is reason to expect this to work particularly well.

## 22.3 Combining Representations: The Spectrogram

In fact, what really would help us is a synthesis of both representations; some sort of “have your cake and eat it, too”. What if we could divide the signal into small chunks, and run the Fourier Transform on each of them? As you may have guessed from this leadup, this indeed is something we can do; and the representation it creates is called the *spectrogram*.

With a spectrogram, we still keep some time-domain information – some, since there is an unavoidable loss in granularity. On the other hand, for each of the time segments, we learn about their spectral composition. There's an important point to be made, though. The resolutions we get in *time* versus in *frequency*, respectively, are inversely related. If we split up the signals into many chunks (called “windows”), the frequency representation per window will not be very fine-grained. Conversely, if we want to get better resolution in the frequency domain, we have to choose longer windows, thus losing information about how spectral composition varies over time. It seems, then, that all we can do is eat *half* a cake, and take pleasure in the sight of the other half.

Well, all said so far is correct; but as you'll see, this is far less of a problem than it may seem now.

Before we unveil the mystery, though, let's create and inspect such a spectrogram for our example signal. In the following code snippet, the size of the – overlapping – windows is chosen so as to allow for reasonable granularity in both the time and the frequency domain. We're left with sixty-three windows, and, for each window, obtain two hundred fifty-seven coefficients:

![](images/comp22_13.jpg)![](images/comp22_14.jpg)

We can display the spectrogram visually ([Fig. 22.3](#chapter22.xhtml_fig22_3)):

![](images/comp22_15.jpg)![](images/fig22_3.jpg)

[Figure 22.3](#chapter22.xhtml_b22fig22_3) The spoken word “bird”: Spectrogram.

We know that we've lost some resolution, in both time and frequency. By displaying the square root of the coefficients' magnitudes, though – and thus, enhancing sensitivity – we were still able to obtain a reasonable result. (With the Light grays color scheme, brighter shades indicate higher-valued coefficients; darker ones, the opposite.)

Finally, let's get back to the crucial question. If this representation is, by necessity, a compromise – why, then, would we want to employ it? This is where we take the deep learning perspective. The spectrogram is a two-dimensional representation: an image. With images, we have access to a rich reservoir of techniques and architectures – among all areas deep learning has been successful in, image recognition still stands out. Soon, you'll see that for this task, fancy architectures are not even needed; a straightforward convnet will do a very good job.

## 22.4 Training a Model for Audio Classification

The plan is as follows. We'll end-to-end train a baseline model, which already will be performing very well. Nevertheless, we'll try out two ideas, to see if we can improve on that baseline. Should it turn out not to be the case, we'll still have learned about some important techniques.

### 22.4.1 Baseline setup: Training a convnet on spectrograms

We start by creating a torch::dataset() that, starting from the original speechcommand_dataset(), computes a spectrogram for every sample.

![](images/comp22_16.jpg)![](images/comp22_16_1.jpg)

As always, we immediately check if all is well:

![](images/comp22_17.jpg)![](images/comp22_18.jpg)

Next, we split up the data, and instantiate the dataset() and dataloader() objects.

![](images/comp22_19.jpg)![](images/comp22_20.jpg)

Like I said, the model is a straightforward convnet, with dropout and batch normalization.

![](images/comp22_21.jpg)

What is a good learning rate to train this model ([Fig. 22.4](#chapter22.xhtml_fig22_4))?

![](images/comp22_22.jpg)![](images/fig22_4.jpg)

[Figure 22.4](#chapter22.xhtml_b22fig22_4) Learning rate finder, run on the baseline model.

Based on the plot, I decided to use 0.01 as a maximal learning rate.

![](images/comp22_23.jpg)

Model training stopped after thirty-two epochs ([Fig. 22.5](#chapter22.xhtml_fig22_5)). Here is an excerpt from the logs:

![](images/comp22_24.jpg)![](images/fig22_5.jpg)

[Figure 22.5](#chapter22.xhtml_b22fig22_5) Fitting the baseline model.

With thirty classes, an accuracy of about eighty-nine percent seems decent. We double-check on the test set:

![](images/comp22_25.jpg)![](images/comp22_26.jpg)

An interesting question is which words get confused most often. (Of course, even more interesting is how error probabilities are related to features of the spectrograms – but this we have to leave to the *true* domain experts.)

A nice way of displaying the confusion matrix is to create an alluvial plot ([Fig. 22.6](#chapter22.xhtml_fig22_6)). We see the predictions, on the left, “flow into” the target slots. (Target-prediction pairs less frequent than a thousandth of test set cardinality are hidden.)

![](images/comp22_27.jpg)![](images/fig22_6.jpg)

[Figure 22.6](#chapter22.xhtml_b22fig22_6) Alluvial plot, illustrating which categories were confused most often.

That's it for the baseline approach. Let's see if we can do still better.

### 22.4.2 Variation one: Use a Mel-scale spectrogram instead

In classical speech recognition, people did not necessarily limit pre-processing to the Fourier Transform and spectrograms. Various other steps used to – or could – follow, some of which seem obsolete once neural networks are being used. There is at least one technique, though, where it's hard to devine a priori whether it will help or not.

Due to the way our hearing system is built, we human beings don't perceive differences equally accurately across the frequency range. For example, while the distances between 440 Hz and 480 Hz on the one hand, and 8000 Hz and 8040 Hz on the other, are the same mathematically, the latter will be much harder to perceive. (This is no different with other modes of perception – to tell the difference between one kilogram and two kilograms is easy, while doing the same for fourteen versus fifteen kilograms is less so).

To accommodate this physiological precondition, one sometimes converts the Fourier coefficients to the so-called *Mel scale*. Various formulae exist that do this; in one or the other way, they always include taking the logarithm. But in practice, what usually is done is to create overlapping filters that aggregate sets of Fourier coefficients into a new representation, the Mel coefficients. In the low-frequency range, the filters are narrow, and subsume only very few Fourier coefficients. Then, they successively become wider, until, in the very-high frequency range, a wide range of Fourier coefficients get to contribute to a single Mel value.

We can make this more concrete using a torch helper function, functional_create_fb_matrix(). What this function does is create a conversion matrix from Fourier- to Mel space:

c

![](images/comp22_28.jpg)![](images/comp22_29.jpg)

In our application, we'll use Mel spectrograms with one hundred twenty-eight coefficients; given that we're training a convnet, we wouldn't want to shrink spatial resolution too much. But visualization is more helpful when done with fewer filters – which is why, above, I've told torch to generate sixteen filters only. Here they are ([Fig. 22.7](#chapter22.xhtml_fig22_7)):

![](images/comp22_30.jpg)![](images/fig22_7.jpg)

[Figure 22.7](#chapter22.xhtml_b22fig22_7) Mel filter bank with sixteen filters, as applied to 257 Fourier coefficients.

From this plot, it should make sense how Mel-scale transformation is designed to compensate for lower perceptual resolution in higher-frequency ranges.

Of course, in order to work with Mel spectrograms, you won't need to generate filter banks yourself. For training, we'll just replace transform_spectrogram() by transform_mel_spectrogram(). But sometimes, playing around with helper functions can significantly aid understanding. For example, using another low-levellish utility – functional_mel_scale() – we can take a set of Fourier coefficients, convert them to Mel scale, and compare.

Here, I'm taking the spectrogram for sample 2000 – our “bird” – and pick a time window of interest. I then use functional_mel_scale() to obtain the respective Mel-scale representation, and plot ([Fig. 22.8](#chapter22.xhtml_fig22_8)) the magnitudes of both sets of coefficients against each other (showing just the first half of the Fourier coefficients):

![](images/comp22_31.jpg)![](images/fig22_8.jpg)

[Figure 22.8](#chapter22.xhtml_b22fig22_8) Fourier and Mel coefficients, compared on one window of the “bird” spectrogram.

Finally, before getting back to the task, let's quickly verify that calling functional_mel_scale() is equivalent to constructing a filter bank manually and multiplying the resulting matrix with the Fourier coefficients. To do so, we now create a 257 × 128 matrix, and apply it to the spectrogram window we extracted above. The results should be equal (apart from small numerical errors):

![](images/comp22_32.jpg)![](images/comp22_33.jpg)

Now that we have an idea of how Mel-scale transformation works, and possibly a gut feeling as to whether this will help training or not: Let's actually find out. Necessary modifications are minimal; only the argument list to spectrogram_dataset() is concerned:

![](images/comp22_34.jpg)

Model as well as training code stay the same. Learning rate finder output also looked rather similar ([Fig. 22.9](#chapter22.xhtml_fig22_9)):

![](images/fig22_9.jpg)

[Figure 22.9](#chapter22.xhtml_b22fig22_9) Learning rate finder, run on the Mel-transform-enriched model.

Using the same learning rate as previously, I saw training end after nineteen epochs ([Fig. 22.10](#chapter22.xhtml_fig22_10)).

![](images/fig22_10.jpg)

[Figure 22.10](#chapter22.xhtml_b22fig22_10) Fitting the Mel-transform-enriched model.

Final validation accuracy was at about 0.86, minimally lower than for the baseline model.

![](images/comp22_35.jpg)

So in this task, no improvement was seen through Mel transformation. But what matters is for us to be aware of this option, such that in other projects, we may give this technique a try.

For completeness, here's double-checking against the test set.

![](images/comp22_36.jpg)![](images/comp22_37.jpg)

No surprise here, either. Interestingly though, this time the confusion matrix looks rather different, thus hinting at a change in inner workings ([Fig. 22.11](#chapter22.xhtml_fig22_11)). (To be sure, though, we'd have to run each version several times.)

![](images/fig22_11.jpg)

[Figure 22.11](#chapter22.xhtml_b22fig22_11) Alluvial plot for the Mel-transform-enriched setup

Leaving further exploration to the experts, we proceed to the final alternative.

### 22.4.3 Variation two: Complex-valued spectograms

When introducing spectrograms, I focused on their two-dimensional structure: The Fourier Transform is performed independently for a set of (overlapping) windows, leaving us with a grid where time slices and Fourier coefficients are arranged in rows and columns. This grid, we found, can be treated as an image of sorts. What I didn't expand on were the actual values contained in that grid. Fourier coefficients are complex-valued, and thus, if left alone would need to be plotted in two-dimensional space – and then, the spectrogram, in turn, would have to be three-dimensional. In practice, for display (and other) purposes, one often works with the magnitudes of the coefficients instead, or the squares of those magnitudes.

Maybe you've noticed that transform_spectrogram() takes an argument, power, which I haven't commented on yet. This argument lets you specify whether you'd like squared magnitudes (power = 2, the default), absolute values (power = 1), any other positive value (such as 0.5, the one we used when displaying a concrete example) – or both real and imaginary parts of the coefficients (power = NULL). So far, we've always gone with the default. But we might well wonder whether a neural network could profit from the additional information contained in the “whole” complex number. After all, when reducing to magnitudes we lose the phase shifts for the individual coefficients, which could well contain usable information. In any case, it's worth a try!

On the technical side, necessary modifications (again) are minimal. The call to spectrogram_dataset() now makes use of the power argument. Specifying power = NULL, we explicitly request both real and imaginary parts of the Fourier coefficients. The idea is to pass them to the model's initial nn_conv2d() as two separate *channels*.

![](images/comp22_38.jpg)![](images/comp22_39.jpg)

Correspondingly, the first convolutional module now is set up to work on two-channel inputs.

![](images/comp22_40.jpg)

Here is what I saw when running the learning rate finder ([Fig. 22.12](#chapter22.xhtml_fig22_12)):

![](images/fig22_12.jpg)

[Figure 22.12](#chapter22.xhtml_b22fig22_12) Learning rate finder, run on the complex-spectrogram model.

This time, training went on for forty epochs.

Visually, the loss and accuracy curves for the validation set look smoother than in both other cases ([Fig. 22.13](#chapter22.xhtml_fig22_13)). Checking accuracies, we see:

![](images/comp22_41.jpg)![](images/fig22_13.jpg)

[Figure 22.13](#chapter22.xhtml_b22fig22_13) Fitting the complex-spectrogram model.

With an accuracy of  ~0.94, we now have a clear improvement.

We can confirm this on the test set:

![](images/comp22_42.jpg)![](images/comp22_43.jpg)

Finally, the confusion matrix now looks like a cleaned-up version of the baseline run ([Fig. 22.14](#chapter22.xhtml_fig22_14)).

![](images/fig22_14.jpg)

[Figure 22.14](#chapter22.xhtml_b22fig22_14) Alluvial plot for the complex-spectrogram setup.

We can safely say that taking into account phase information has significantly improved performance.

With this, we're ending our tour of deep learning applications. But as regards the magnificent Fourier Transform, we'll be going into a lot more detail soon!

# Part IIIOther Things to do with torch: Matrices, Fourier Transform, and Wavelets

# 23Overview

DOI: [10.1201/9781003275923-23](https://doi.org/10.1201/9781003275923-23)

By now, we've talked a lot about deep learning. But torch is fruitfully employed in other kinds of tasks, as well – scientific applications, for example, that rely on mathematical methods to discover patterns, relations, and structure.

In this section, we concentrate on three topics. The first is matrix computations – a subject whose importance is hard to call into question, seeing how *all* computations in scientific computation and machine learning are matrix computations (tensors just being higher-order matrices). Concretely, we'll solve a least-squares problem by means of matrix factorization, making use of functions like linalg_cholesky(), linalg_qr(), and linalg_svd(). In addition, we'll take a short look at how convolution (in its original, signal-processing sense) can be implemented efficiently.

Next, we move on to a famous mathematical method we've already made (indirect, but highly beneficial) use of: the Discrete Fourier Transform (DFT). This time, though, we don't just *use* it; instead, we aim to understand *why* and *how* it works. Once we have that understanding, a straightforward implementation is a matter of just a few lines of code. A second chapter is then dedicated to implementing the DFT efficiently, by means of the Fast Fourier Transform (FFT). Again, we start by analyzing its workings, and go on to code it from scratch. You'll see one of the hand-coded methods coming surprisingly close, in performance, to torch's own torch_fft_fft().

Finally, we explore an idea that is far more recent than Fourier methods; namely, the Wavelet Transform. This transform is widely used in data analysis, and we'll understand clearly why that's the case. In torch, there is no dedicated method to compute the Wavelet Transform; but we'll see how repeated use of torch_fft_fft() results in an efficient implementation.

# 24Matrix Computations: Least-squares Problems

DOI: [10.1201/9781003275923-24](https://doi.org/10.1201/9781003275923-24)

In this chapter and the next, we'll explore what torch lets us do with matrices. Here, we take a look at various ways to solve least-squares problems. The intention is two-fold.

Firstly, this subject often gets pretty technical, or rather, *computational*, very fast. Depending on your background (and goals), this may just be what you want; you either know well, or do not care about so much, the underlying concepts. But for some people, a purely technical presentation, one that does not also dwell on the *concepts*, the abstract ideas underlying the subject, may well fail to convey the fascination, the intellectual attraction it can exert. That's why, in this chapter, I'll try to present things in a way that the main ideas don't get obscured by “computer-sciencey” details (details that are easily found in a number of excellent books, anyway).

## 24.1 Five Ways to do Least Squares

How do you compute linear least-squares regression? In R, using lm(); in torch, there is linalg_lstsq(). Where R, sometimes, hides complexity from the user, high-performance computation frameworks like torch tend to ask a bit more up-front effort, be it careful reading of documentation, or playing around some, or both. For example, here is the central piece of documentation for linalg_lstsq(), elaborating on the driver parameter to the function:

> driver chooses the LAPACK/MAGMA function that will be used.
> 
> For CPU inputs the valid values are ‘gels', ‘gelsy', ‘gelsd, 'gelss'.
> 
> For CUDA input, the only valid driver is ‘gels', which assumes that A is full-rank.
> 
> To choose the best driver on CPU consider:
> 
> *   If A is well-conditioned (its condition number is not too large), or you do not mind some precision loss:
>     
>     
>     *   For a general matrix: ‘gelsy' (QR with pivoting) (default)
>         
>         
>     *   If A is full-rank: ‘gels' (QR)
>         
>         
> *   If A is not well-conditioned:
>     
>     
>     *   ‘gelsd' (tridiagonal reduction and SVD)
>         
>         
>     *   But if you run into memory issues: ‘gelss' (full SVD).

Whether you'll need to know this will depend on the problem you're solving. But if you do, it certainly will help to have an idea of what is being talked about there, if only in a high-level way.

In our example problem below, we're going to be lucky. All drivers will return the same result – but only once we'll have applied a “trick”, of sorts. Still, we'll go on and dig deeper into the various methods used by linalg_lstsq(), as well as a few others of common use. Concretely, we'll solve least squares:

1.  By means of the so-called *normal equations*, the most direct way, in the sense that it immediately results from a mathematical statement of the problem.

2.  Again, starting from the normal equations, but making use of *Cholesky factorization* in solving them.

3.  Yet again, taking the normal equations for a point of departure, but proceeding by means of *LU* decomposition.

4.  Fourth, employing another type of factorization – *QR* – that, together with the final one, accounts for the vast majority of decompositions applied “in the real world”. With QR decomposition, the solution algorithm does not start from the normal equations.

5.  And fifth and finally, making use of *Singular Value Decomposition* (SVD). Here, too, the normal equations are not needed.

All methods will first be applied to a real-world dataset, and then, be tested on a benchmark problem well known for its lack of stability.

## 24.2 Regression for Weather Prediction

The dataset we'll use is available from the UCI Machine Learning Repository[¹](#chapter24.xhtml_fn24_1). The way we'll use it does not quite match the original purpose of collection; instead of forecasting temperature with machine learning, the original study ([D. Cho et al. (2020)](#refbib.xhtml_refbib2)) really was about bias correction of forecasts obtained from a numerical weather prediction model. But never mind – our focus here is on matrix methods, and the dataset lends itself very well to the kinds of explorations we're going to do.

![](images/comp24_1.jpg)![](images/comp24_2.jpg)

The way we're framing the task, basically everything in the dataset serves (or would serve, if we kept it – more on that below) as a predictor. As a target, we'll use Next_Tmax, the maximal temperature reached on the subsequent day. This means we need to remove Next_Tmin from the set of predictors, as it would make for too powerful of a clue. We'll do the same for station, the weather station id, and Date. This leaves us with twenty-one predictors, including measurements of actual temperature (Present_Tmax, Present_Tmin), model forecasts of various variables (LDAPS_*), and auxiliary information (lat, lon, and ‘Solar radiation‘, among others).

![](images/comp24_3.jpg)

Note how, above, I've added a line to *standardize* the predictors. This is the “trick” I was alluding to above. We'll talk about why we're doing this soon.

For torch, we split up the data into two tensors: a matrix A, containing all predictors, and a vector b that holds the target.

![](images/comp24_4.jpg)![](images/comp24_5.jpg)

Now, first let's determine the expected output.

### 24.2.1 Least squares (I): Setting expectations with lm()

If there's a least squares implementation we “believe in”, it surely must be lm().

![](images/comp24_6.jpg)![](images/comp24_7.jpg)

With an explained variance of 78%, the forecast is working pretty well. This is the baseline we want to check all other methods against. To that purpose, we'll store respective predictions and prediction errors (the latter being operationalized as root mean squared error, RMSE). For now, we just have entries for lm():

![](images/comp24_8.jpg)![](images/comp24_9.jpg)

### 24.2.2 Least squares (II): Using linalg_lstsq()

Now, for a moment let's assume this was not about exploring different approaches, but getting a quick result. In torch, we have linalg_lstsq(), a function dedicated specifically to solving least-squares problems. (This is the function whose documentation I was citing, above.) Just like we did with lm(), we'd probably just go ahead and call it, making use of the default settings:

![](images/comp24_10.jpg)![](images/comp24_11.jpg)

Predictions resemble those of lm() very closely – so closely, in fact, that we may guess those tiny differences are just due to numerical errors surfacing from deep down the respective call stacks. RMSE, thus, should be equal as well:

![](images/comp24_12.jpg)![](images/comp24_13.jpg)

It is, and this is a satisfying outcome. However, it only really came about due to that “trick”: normalization. Of course, when I say “trick”, I don't really mean it. Standardizing the data is a common operation, and especially with neural networks, it tends to get used routinely, to speed up training. The point I'd like to make is this: Frameworks for high-performance computation, like torch, will often presuppose more domain knowledge, or more up-front analysis, on the part of the user.

I'll explain.

### 24.2.3 Interlude: What if we hadn't standardized the data?

For quick comparison, let's create an alternate matrix of predictors: *not* normalizing the data, this time.

![](images/comp24_14.jpg)

To set our expectations, we again call lm():

![](images/comp24_15.jpg)![](images/comp24_16.jpg)

Now, we call linalg_lstsq(), using the default arguments just like we did before.

![](images/comp24_17.jpg)![](images/comp24_18.jpg)

Wow – what happened here? Thinking back of that piece of documentation I've cited, maybe the default arguments aren't working out that well, this time. Let's find out why.

#### 24.2.3.1 Investigating “the issue”

To efficiently solve a linear least-squares problem, torch calls into LAPACK, a set of Fortran routines designed to efficiently and scaleably address the tasks most frequently found in linear algebra: solving linear systems of equations, computing eigenvectors and eigenvalues, and determining singular values.

The allowed drivers in linalg_lstsq() correspond to different LAPACK procedures[²](#chapter24.xhtml_fn24_2), and these procedures all apply different algorithms in order to solve the problem – analogously to what'll we do ourselves, below.

Thus, in investigating what is going on, step one is to determine which method gets used and why; analyze (if possible) why the result is unsatisfying; determine the LAPACK routine we'd like to be using instead, and check what happens if indeed we do. (Of course, given the little effort involved, we'd probably give all methods a try.)

The main concept involved here is the *rank* of a matrix.

#### 24.2.3.2 Concepts (I): Rank of a matrix

*“But wait!”* you may be thinking – from the above-cited piece of documentation, it seems like the first thing we should check is not rank, but *condition number*: whether the matrix is “well-conditioned”. Yes, the condition number certainly is important, and we'll get back to it very soon. However, there is something even more fundamental at work here, something that does not really “jump to the eye”.

The central piece of information is found in that LAPACK piece of documentation we're being referred to by linalg_lstsq(). Between the four routines GELS, GELSY, GELSD, and GELSS, differences are not restricted to implementation. The *goal* of optimization differs, as well. The rationale is the following. Throughout, let's assume we're working with a matrix that has more rows than columns (more observations than features, in the most-frequent case):

*   If the matrix is full-rank – meaning, its columns are linearly independent – there is no “perfect” solution. The problem is over-determined. All we can do is find the best possible approximation. This is done by minimizing the prediction error – we'll come back to that when discussing the normal equations. Minimize prediction error is what the GELS routine does, and it is GELS we should use when we have a full-rank matrix of predictors.

*   If the matrix is not full-rank, the problem is under-determined; there is an infinite number of solutions. All the remaining routines – GELSY, GELSD, and GELSS – are suited to this situation. While they do proceed differently, they all pursue the same strategy, different from the one followed by GELS: In addition to the prediction error, they *also* minimize the vector of coefficients. This is called finding a minimum-norm least-squares solution.

In sum, GELS (for full-rank matrices) and the three of GELSY, GELSD, and GELSS (for when the matrix is rank-deficient) intentionally follow different optimization criteria.

Now, as per the documentation for linalg_lstsq(), when no driver is passed explicitly, it is GELSY that gets called. That should be fine if our matrix is rank-deficient – but is it?

![](images/comp24_19.jpg)![](images/comp24_20.jpg)

The matrix has twenty-one columns; so if its rank is twenty-one, then it is full-rank for sure. We definitely want to be calling the GELS routine.

#### 24.2.3.3 Calling linalg_lstsq() the right way

Now that we know what to pass for driver, here is the modified call:

![](images/comp24_21.jpg)![](images/comp24_22.jpg)

Now, the respective RMSE values are very close. You'll be wondering, though: Why didn't we have to specify the Fortran routine when working with the *standardized* matrix?

#### 24.2.3.4 Why did standardization help?

For our matrix, what standardization did was reduce significantly the range spanned by the singular values. With A, the standardized matrix, the largest singular value is about ten times as large as the smallest one:

![](images/comp24_23.jpg)![](images/comp24_24.jpg)

While with A_alt, it is a million times as large:

![](images/comp24_25.jpg)![](images/comp24_26.jpg)

Why is this important? It's here that we finally get back to the *condition number*.

#### 24.2.3.5 Concepts (II): Condition number

The higher the so-called *condition number* of a matrix, the more likely we are to run into problems of numerical stability when computing with it. In torch, linalg_cond() is used to obtain the condition number. Let's compare the condition numbers for A and A_alt, respectively.

![](images/comp24_27.jpg)![](images/comp24_28.jpg)

That is quite a difference! How does it arise?

The condition number is defined as the matrix norm of A, divided by the norm of its inverse. Different kinds of norms may be used; the default is the 2-norm. In this case, the condition number can be computed from the matrix's singular values: Namely, the 2-norm of A equals the largest singular value, while that of its inverse is given by the smallest one.

We can verify this ourselves, using linalg_svdvals() as before:

![](images/comp24_29.jpg)![](images/comp24_30.jpg)

To reiterate, this is a substantial difference. Incidentally, do you remember that in the case of A_alt, RMSE was a tiny bit worse for linalg_lstsq() than for lm(), even when using the appropriate routine, GELS? Given that both essentially use the same algorithm (QR factorization, to be introduced very soon) this may very well have been due to numerical errors, arising from the high condition number of A_alt.

By now, I may have convinced you that with torch's linalg component, it helps to know a bit about how the most-in-use least-squares algorithms work. Let's get acquainted.

### 24.2.4 Least squares (III): The normal equations

We start by stating the goal. Given a matrix, **A**, that holds features in its columns and observations in its rows, and a vector of observed outcomes, **b**, we want to find regression coefficients, one for each feature, that allow to approximate **b** as well as possible. Call the vector of regression coefficients **x**. To obtain it, we need to solve a simultaneous system of equations, that in matrix notation appears as

$$\begin{array}{r} {\mathbf{Ax} = \mathbf{b}} \end{array}$$

If **A** were a square, invertible matrix, the solution could directly be computed as **x** = **A**^(−1)**b**. This will hardly ever be possible, though; we'll (hopefully) always have more observations than predictors. Another approach is needed. It directly starts from the problem statement.

When we use the columns of **A** for **A****x** to approximate **b**, that approximation necessarily is in the column space of **A**. **b**, on the other hand, normally won't be. We want those two to be as close as possible; in other words, we want to minimize the distance between them. Choosing the 2-norm for the distance, this yields the objective

$$\begin{array}{r} \left. minimize\, \middle| \middle| \mathbf{Ax} - \mathbf{b} \middle| \right|^{2} \end{array}$$

This distance is the (squared) length of the vector of prediction errors. That vector necessarily is orthogonal to **A** itself. That is, when we multiply it with **A**, we get the zero vector:

$$\begin{array}{r} {\mathbf{A}^{T}(\mathbf{Ax} - \mathbf{b}) = \mathbf{0}} \end{array}$$

A rearrangement of this equation yields the so-called *normal equations*:

$$\begin{array}{r} {\mathbf{A}^{T}\mathbf{Ax} = \mathbf{A}^{T}\mathbf{b}} \end{array}$$

These may be solved for **x**, computing the inverse of **A**^(*T*)**A**:

$$\begin{array}{r} {\mathbf{x} = {(\mathbf{A}^{T}\mathbf{A})}^{- 1}\mathbf{A}^{T}\mathbf{b}} \end{array}$$

**A**^(*T*)**A** is a square matrix. It still might not be invertible, in which case the so-called pseudoinverse would be computed instead. In our case, this will not be needed; we already know **A** has full rank, and so does **A**^(*T*)**A**.

Thus, from the normal equations we have derived a recipe for computing **b**. Let's put it to use, and compare with what we got from lm() and linalg_lstsq().

![](images/comp24_31.jpg)![](images/comp24_32.jpg)

Having confirmed that the direct way works, we may allow ourselves some sophistication. Four different matrix factorizations will make their appearance: Cholesky, LU, QR, and Singular Value Decomposition. The goal, in every case, is to avoid the expensive computation of the (pseudo-) inverse. That's what all methods have in common. However, they do not differ “just” in the way the matrix is factorized, but also, in *which* matrix is. This has to do with the constraints the various methods impose. Roughly speaking, the order they're listed in above reflects a falling slope of preconditions, or put differently, a rising slope of generality. Due to the constraints involved, the first two (Cholesky, as well as LU decomposition) will be performed on **A**^(*T*)**A**, while the latter two (QR and SVD) operate on **A** directly. With them, there never is a need to compute **A**^(*T*)**A**.

### 24.2.5 Least squares (IV): Cholesky decomposition

In Cholesky decomposition, a matrix is factored into two triangular matrices of the same size, with one being the transpose of the other. This commonly is written either

$$\begin{array}{r} {\mathbf{A} = \mathbf{L}\mathbf{L}^{T}} \end{array}$$

or

$$\begin{array}{r} {\mathbf{A} = \mathbf{R}^{T}\mathbf{R}} \end{array}$$

Here symbols **L** and **R** denote lower-triangular and upper-triangular matrices, respectively.

For Cholesky decomposition to be possible, a matrix has to be both symmetric and positive definite. These are pretty strong conditions, ones that will not often be fulfilled in practice. In our case, **A** is not symmetric; this immediately implies we have to operate on **A**^(*T*)**A** instead. And since **A** already is positive definite, we know that **A**^(*T*)**A** is, as well.

In torch, we obtain the Cholesky decomposition of a matrix using linalg_cholesky(). By default, this call will return **L**, a lower-triangular matrix.

![](images/comp24_33.jpg)

Let's check that we can reconstruct **A** from **L**:

![](images/comp24_34.jpg)![](images/comp24_35.jpg)

Here, I've computed the Frobenius norm of the difference between the original matrix and its reconstruction. The Frobenius norm individually sums up all matrix entries, and returns the square root. In theory, we'd like to see zero here; but in the presence of numerical errors, the result is sufficient to indicate that the factorization worked fine.

Now that we have **L****L**^(*T*) instead of **A**^(*T*)**A**, how does that help us? It's here that the magic happens, and you'll find the same type of magic at work in the remaining three methods. The idea is that due to some decomposition, a more performant way arises of solving the system of equations that constitute a given task.

With **L****L**^(*T*), the point is that **L** is triangular, and when that's the case the linear system can be solved by simple substitution. That is best visible with a tiny example:

$$\begin{array}{l} {\left\lbrack \begin{array}{lll} 1 & 0 & 0 \\ 2 & 3 & 0 \\ 3 & 4 & 1 \end{array} \right\rbrack\left\lbrack \begin{array}{l} {x1} \\ {x2} \\ {x3} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ 11 \\ 15 \end{array} \right\rbrack} \end{array}$$

Starting in the top row, we immediately see that *x*1 equals 1; and once we know *that* it is straightforward to calculate, from row two, that *x*2 must be 3\. The last row then tells us that *x*3 must be 0.

In code, torch_triangular_solve() is used to efficiently compute the solution to a linear system of equations where the matrix of predictors is lower- or upper-triangular. An additional requirement is for the matrix to be symmetric – but that condition we already had to satisfy in order to be able to use Cholesky factorization.

By default, torch_triangular_solve() expects the matrix to be upper- (not lower-)triangular; but there is a function parameter, upper, that lets us correct that expectation. The return value is a list, and its first item contains the desired solution. To illustrate, here is torch_triangular_solve(), applied to the toy example we manually solved above:

![](images/comp24_36.jpg)![](images/comp24_37.jpg)

Returning to our running example, the normal equations now look like this:

$$\begin{array}{r} {\mathbf{L}\mathbf{L}^{T}\mathbf{x} = \mathbf{A}^{T}\mathbf{b}} \end{array}$$

We introduce a new variable, **y**, to stand for **L**^(*T*)**x**,

$$\begin{array}{r} {\mathbf{Ly} = \mathbf{A}^{T}\mathbf{b}} \end{array}$$

and compute the solution to *this* system:

![](images/comp24_38.jpg)

Now that we have *y*, we look back at how it was defined:

$$\begin{array}{r} {\mathbf{y} = \mathbf{L}^{T}\mathbf{x}} \end{array}$$

To determine **x**, we can thus again use torch_triangular_solve():

![](images/comp24_39.jpg)

And there we are.

As usual, we compute the prediction error:

![](images/comp24_40.jpg)![](images/comp24_41.jpg)

Now that you've seen the rationale behind Cholesky factorization – and, as already suggested, the idea carries over to all other decompositions – you might like to save yourself some work by making use of a dedicated convenience function, torch_cholesky_solve(). This will render obsolete the two calls to torch_triangular_solve().

The following lines yield the same output as the code above – but, of course, they *do* hide the underlying magic.

![](images/comp24_42.jpg)![](images/comp24_43.jpg)

Let's move on to the next method – equivalently, to the next factorization.

### 24.2.6 Least squares (V): LU factorization

LU factorization is named after the two factors it introduces: a lower-triangular matrix, **L**, as well as an upper-triangular one, **U**. In theory, there are no restrictions on LU decomposition: Provided we allow for row exchanges, effectively turning **A** = **L****U** into **A** = **P****L****U** (where **P** is a permutation matrix), we can factorize any matrix.

In practice, though, if we want to make use of torch_triangular_solve(), the input matrix has to be symmetric. Therefore, here too we have to work with **A**^(*T*)**A**, not **A** directly. (And that's why I'm showing LU decomposition right after Cholesky – they're similar in what they make us do, though not at all similar in spirit.)

Working with **A**^(*T*)**A** means we're again starting from the normal equations. We factorize **A**^(*T*)**A**, then solve two triangular systems to arrive at the final solution. Here are the steps, including the not-always-needed permutation matrix **P**:

$$\begin{aligned} {\mathbf{A}^{T}\mathbf{Ax}} & {= \mathbf{A}^{T}\mathbf{b}} \\ \mathbf{PLUx} & {= \mathbf{A}^{T}\mathbf{b}} \\ \mathbf{Ly} & {= \mathbf{P}^{T}\mathbf{A}^{T}\mathbf{b}} \\ \mathbf{y} & {= \mathbf{Ux}} \end{aligned}$$

We see that when **P** *is* needed, there is an additional computation: Following the same strategy as we did with Cholesky, we want to move **P** from the left to the right. Luckily, what may look expensive – computing the inverse – is not: For a permutation matrix, its transpose reverses the operation.

Code-wise, we're already familiar with most of what we need to do. The only missing piece is torch_lu(). torch_lu() returns a list of two tensors, the first a compressed representation of the three matrices **P**, **L**, and **U**. We can uncompress it using torch_lu_unpack():

![](images/comp24_44.jpg)

We move **P** to the other side:

![](images/comp24_45.jpg)

All that remains to be done is solve two triangular systems, and we are done:

![](images/comp24_46.jpg)![](images/comp24_47.jpg)

As with Cholesky decomposition, we can save ourselves the trouble of calling torch_triangular_solve() twice. torch_lu_solve() takes the decomposition, and directly returns the final solution:

![](images/comp24_48.jpg)![](images/comp24_49.jpg)

Now, we look at the two methods that don't require computation of **A**^(*T*)**A**.

### 24.2.7 Least squares (VI): QR factorization

Any matrix can be decomposed into an orthogonal matrix, **Q**, and an upper-triangular matrix, **R**. QR factorization is probably the most popular approach to solving least-squares problems; it is, in fact, the method used by R's lm(). In what ways, then, does it simplify the task?

As to **R**, we already know how it is useful: By virtue of being triangular, it defines a system of equations that can be solved step-by-step, by means of mere substitution. **Q** is even better. An orthogonal matrix is one whose columns are orthogonal – meaning, mutual dot products are all zero – and have unit norm; and the nice thing about such a matrix is that its inverse equals its transpose. In general, the inverse is hard to compute; the transpose, however, is easy. Seeing how computation of an inverse – solving **x** = **A**^(−1)**b** – is just the central task in least squares, it's immediately clear how significant this is.

Compared to our usual scheme, this leads to a slightly shortened recipe. There is no “dummy” variable **y** anymore. Instead, we directly move **Q** to the other side, computing the transpose (which *is* the inverse). All that remains, then, is back-substitution. Also, since every matrix has a QR decomposition, we now directly start from **A** instead of **A**^(*T*)**A**:

$$\begin{aligned} \mathbf{Ax} & {= \mathbf{b}} \\ \mathbf{QRx} & {= \mathbf{b}} \\ \mathbf{Rx} & {= \mathbf{Q}^{T}\mathbf{b}} \end{aligned}$$

In torch, linalg_qr() gives us the matrices **Q** and **R**.

![](images/comp24_50.jpg)

On the right side, we used to have a “convenience variable” holding **A**^(*T*)**b**; here, we skip that step, and instead, do something “immediately useful”: move **Q** to the other side.

![](images/comp24_51.jpg)

The only remaining step now is to solve the remaining triangular system.

![](images/comp24_52.jpg)![](images/comp24_53.jpg)

By now, you'll be expecting for me to end this section saying “there is also a dedicated solver in torch/torch_linalg, namely …”). Well, not literally, no; but effectively, yes. If you call linalg_lstsq() passing driver = "gels", it is QR factorization that will be used.

### 24.2.8 Least squares (VII): Singular Value Decomposition (SVD)

In true climactic order, the last factorization method we discuss is the most versatile, most diversely applicable, most semantically meaningful one: *Singular Value Decomposition (SVD)*. The third aspect, fascinating though it is, does not relate to our current task, so I won't go into it here. Here, it is universal applicability that matters: Every matrix can be composed into components SVD-style.

Singular Value Decomposition factors an input **A** into two orthogonal matrices, called **U** and **V**^(*T*), and a diagonal one, named **Σ**, such that **A** = **U****Σ****V**^(*T*). Here **U** and **V**^(*T*) are the *left* and *right singular vectors*, and **Σ** holds the *singular values*.

$$\begin{aligned} \mathbf{Ax} & {= \mathbf{b}} \\ {\mathbf{U\Sigma}\mathbf{V}^{T}\mathbf{x}} & {= \mathbf{b}} \\ {\mathbf{\Sigma}\mathbf{V}^{T}\mathbf{x}} & {= \mathbf{U}^{T}\mathbf{b}} \\ {\mathbf{V}^{T}\mathbf{x}} & {= \mathbf{y}} \end{aligned}$$

We start by obtaining the factorization, using linalg_svd(). The argument full_matrices = FALSE tells torch that we want a **U** of dimensionality same as **A**, not expanded to 7588 × 7588.

![](images/comp24_54.jpg)![](images/comp24_55.jpg)

We move **U** to the other side – a cheap operation, thanks to **U** being orthogonal.

![](images/comp24_56.jpg)

With both **U**^(*T*)**b** and **Σ** being same-length vectors, we can use element-wise multiplication to do the same for **Σ**. We introduce a temporary variable, y, to hold the result.

![](images/comp24_57.jpg)

Now left with the final system to solve, **V**^(**T**)**x** = **y**, we again profit from orthogonality – this time, of the matrix **V**^(*T*).

![](images/comp24_58.jpg)

Wrapping up, let's calculate predictions and prediction error:

![](images/comp24_59.jpg)![](images/comp24_60.jpg)

That concludes our tour of important least-squares algorithms. Wrapping up the example, we take a quick look at performance.

### 24.2.9 Checking execution times

Like I said, the focus in this chapter is on concepts, not performance. But once you work with bigger datasets, you inevitably will care about speed. Also, it's just interesting to see how fast those methods are! So, let's do a quick performance benchmark. Just, please, don't extrapolate from these results – instead, run analogous code on the data you care about.

To time them, we need all algorithms encapsulated in their respective functions. Here they are:

![](images/comp24_61.jpg)![](images/comp24_61_1.jpg)![](images/comp24_61-2.jpg)

We use the bench package to profile those methods. The mark() function does a lot more than just track time; however, here we just take a glance at the distributions of execution times ([Fig. 24.1](#chapter24.xhtml_fig24_1)):

![](images/comp24_62.jpg)![](images/fig24_1.jpg)

[Figure 24.1](#chapter24.xhtml_b24fig24_1) Timing least-squares algorithms, by example.

In conclusion, we saw how different ways of factorizing a matrix can help in solving least squares problems. We also quickly showed a way to time those strategies; however, speed is not all that counts. We want the solution to be reliable, as well. The technical term here is *stability*.

## 24.3 A Quick Look at Stability

We've already talked about condition numbers. The concept of stability is similar in spirit but refers to an *algorithm* instead of a *matrix*. In both cases, the idea is that small changes in the input to a calculation should lead to small changes in the output. Whole books have been dedicated to this topic, so I'll refrain from going into details[⁴](#chapter24.xhtml_fn24_4).

Instead, I'll use an example of an ill-conditioned least-squares problem – meaning, the matrix is ill-conditioned – for us to form an idea about the stability of the algorithms we've discussed[⁵](#chapter24.xhtml_fn24_5).

The matrix of predictors is a 100 × 15 Vandermonde matrix, created like so:

![](images/comp24_63.jpg)

Condition number is very high:

![](images/comp24_64.jpg)![](images/comp24_65.jpg)

Even higher is the condition number obtained when we multiply it with its transpose – remember that some algorithms actually need to work with *this* matrix:

![](images/comp24_66.jpg)![](images/comp24_67.jpg)

Next, we have the prediction target:

![](images/comp24_68.jpg)

In our example above, we ended up with the same RMSE for all methods. It will be interesting to see what happens here. I'll restrict myself to the “DIY” ones among the methods shown before. Here they are, listed again for convenience:

![](images/comp24_69.jpg)![](images/comp24_69_1.jpg)

Let's see, then!

![](images/comp24_70.jpg)![](images/comp24_71.jpg)

This is pretty impressive! We clearly see how the normal equations, straightforward though they are, may not be the best option once problems cease to be well-conditioned. Cholesky as well as LU decomposition fare better; however, the clear “winners” are QR factorization and the SVD. No wonder those two (with two variants each) are the ones made use of by linalg_lstsq().

# 25Matrix Computations: Convolution

DOI: [10.1201/9781003275923-25](https://doi.org/10.1201/9781003275923-25)

In deep learning, we talk about convolutions, convolutional layers, and convolutional neural networks. However, as explained in the chapter on image processing, the thing we're referring to when doing so really is something different: cross-correlation.

Formally, the difference is minor: A sign is flipped. Semantically, these are not the same at all. As we saw, cross-correlation lets us spot similarities: It serves as a *feature detector*. Convolution is harder to characterize in an abstract way. Whole books could be written on the eminent role it plays in signal processing, as well as on its mathematical significance. Here, we have to leave aside the deeper underpinnings. Instead, we hope to gain some insight into its operation – firstly, by thinking through and picturing the steps involved, and secondly, by implementing it in code. As in the previous chapter, the focus is on understanding, and creating a basis for further explorations, should you be so inclined.

## 25.1 Why Convolution?

In signal processing, *filters* are used to modify a signal in some desired way – for example, to cut off the high frequencies. Imagine you have the Fourier-transformed representation of a time series; meaning, a set of frequencies with associated magnitudes and phases. You'd like to set all frequencies higher than some threshold to zero. The easiest way is to multiply the set of frequencies by a sequence of ones and zeroes. If you do that, filtering is happening in the frequency domain, and often, that's by far the most convenient way.

What, though, if the same result should be achieved in the time domain – that is, working with the raw time series? In that case, you'd have to find the time-domain representation of the filter (achieved by the *Inverse Fourier Transform*). This representation would then have to be *convolved* with the time series. Put differently, convolution in the time domain corresponds to multiplication in the frequency domain. This basic fact gets made use of all the time.

Now, let's try to understand better what convolution does, and how it is implemented. We begin with a single dimension, and then, explore a bit of what happens in the two-dimensional case.

## 25.2 Convolution in One Dimension

We start by creating a simple signal, x, and a simple filter, h. That choice of variable names is not a whim; in signal processing, *h* is the usual symbol denoting the *impulse response*, a term we'll get to very soon.

![](images/comp25_1.jpg)

Now – given that we *do* have torch_conv1d() available – why don't we call it and see what happens? The way convolution is defined, output length equals input length plus filter length, minus one. Using torch_conv1d(), to obtain length-six output, given a filter of length three, we need to pad it by two on both sides.

In the following code, don't let the calls to view() distract you – they're present only due to torch expecting three-dimensional input, with dimensions one and two relating to batch item and channel, as usual.

![](images/comp25_2.jpg)![](images/comp25_3.jpg)

But wait, you'll be thinking – didn't we say that what torch_conv1d() computes is cross-correlation, not convolution? Well, R has convolve() – let's double-check:[¹](#chapter25.xhtml_fn25_1)

![](images/comp25_4.jpg)![](images/comp25_5.jpg)

The result is the same. However, looking into the documentation for convolve(), we see:

> Note that the usual definition of convolution of two sequences x and y is given by convolve(x, rev(y), type = "o").

Evidently, we need to reverse the order of items in the filter:

![](images/comp25_6.jpg)![](images/comp25_7.jpg)

Indeed, the result is different now. Let's do the same with torch_conv1d():

![](images/comp25_8.jpg)![](images/comp25_9.jpg)

Again, the outcome is the same between torch and R. So: That laconic phrase, found in the “Details” section of convolve()'s documentation, captures the complete difference between cross-correlation and convolution: In convolution, the second argument is reversed. Or *flipped*, in signal-processing speak. (“Flipped”, indeed, happens to be a far better term, since it generalizes to higher dimensions.)

Technically, the difference is tiny – just a change in sign. But mathematically, it is essential – in the sense that it directly derives from what a filter *is*, and what it *does*. We'll be able to get some insight into this soon.

The operation underlying convolution can be pictured in two ways.

### 25.2.1 Two ways to think about convolution

For one, we can look at a single output value and determine how it comes about. That is, we ask which input elements contribute to its value, and how those are being combined. This may be called the “output view”, and it's one we're already familiar with from cross-correlation.

As to cross-correlation, we described it like this. A filter “slides” over an image, and at each image location (pixel), we sum up the products of surrounding input pixels with the corresponding “overlayed” filter values. Put differently, each output pixel results from computing the *dot product* between matched input and filter values.

The second way of looking at things is from the point of view of the input (named, accordingly, the “input view”). It asks: In what way does each input value contribute to the output? This view takes some more getting-used-to than the first, but maybe that's just a matter of socialization – the manner in which the topic is usually presented in a neural-networks context. In any case, the input view is highly instructive, in that it allows us to learn about the mathematical *meaning* of convolution.

We're going to look at both, starting with more familiar one, the output view.

#### 25.2.1.1 Output view

In the output view, we start by padding the input signal on both sides, just like we did when calling torch_conv2d() with padding = 2. As required, we flip the impulse response, turning it into 1, 0, -1. Then, we picture the “sliding”.

Below, you find this visualized in tabular form ([Table 25.1](#chapter25.xhtml_tbl25_1)). The bottom row holds the result, obtained from summing up the individual products at each position.

[Table 25.1](#chapter25.xhtml_b25tbl25_1) Convolution: Output view.

| Signal | Flipped IR |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 |  |  |  |  |  |
| 0 | 0 | 1 |  |  |  |  |
| 1 | -1  | 0 | 1 |  |  |  |
| 2 |  | -1  | 0 | 1 |  |  |
| 3 |  |  | -1  | 0 | 1 |  |
| 4 |  |  |  | -1  | 0 | 1 |
| 0 |  |  |  |  | -1  | 0 |
| 0 |  |  |  |  |  | -1  |
| **Result** | -1  | -2  | -2  | -2  | 3 | 4 |

After all we've said on the topic, this depiction should offer few surprises. On to the input view.

#### 25.2.1.2 Input view

The essential thing about the input view is the way we conceptualize the input signal: Each individual element is seen as a – *scaled* and *shifted – impulse*.

The *impulse* is given by the *unit sample* (or: impulse) function, delta (*δ*). This function is zero everywhere, except at zero, where its value is one:

$$\begin{array}{l} {\delta\lbrack n\rbrack = \left\{ \begin{array}{l} {1\,\,\, if\, n = 0} \\ {0\,\,\, if\, n \neq 0} \end{array}~ \right.} \end{array}$$

This is like a Kronecker delta, *δ*[*i**j*] [²](#chapter25.xhtml_fn25_2), with one of the indices being fixed at 0:

$$\begin{array}{r} {\delta\lbrack n\rbrack = \delta_{n0} = \delta_{0n}} \end{array}$$

Thus, equipped with only that function, *δ*[*n*] – with *n* representing discrete time, say – we can represent exactly one signal value, the one at time *n* = 0 [³](#chapter25.xhtml_fn25_3), and its only possible value is 1. Now we add to this the operations *scale* and *shift*.

*   By scaling, we can produce any value at *n* = 0; for example: *x*[0] = 0 * *δ*[*n*].

*   By shifting, we can affect values at other points in time. For example, time *n* = 3 can be addressed as *δ*[*n* − 3] = *δ*[*n*3], since *n* − 3 = 0.

*   Combining both, we can represent any value at any point in time. For example: *x*[5] = 1.11 * *δ*[*n* − 5].

So far, we've talked just about the signal. What about the filter? Just like the impulse is essential in characterizing a signal, a filter is completely described by its *impulse response[⁴](#chapter25.xhtml_fn25_4)*. The impulse response, by definition, is what comes out when the input is an impulse (that is, happens at time *n* = 0). In notation analogous to that used for the signal, with *h* denoting the impulse response, we have:

$$\begin{array}{r} {h\lbrack n\rbrack = h\lbrack n - 0\rbrack \equiv h(\delta\lbrack n - 0\rbrack)} \end{array}$$

In our example, that would be the sequence -1, 0, 1. But just like the signal needs to be represented at additional times, not just at 0, the filter has to be applicable to other positions, as well. For that purpose, again, a shift operation is employed, and it is formalized in an analogous way: For instance, *h*[*n* − 1] means the filter is applied to time 1, the time when *n* − 1 equals zero. These shifts correspond to what we informally refer to as “sliding”.

Now, all that remains to be done is combine the pieces. At time *n* = 0, we take the un-shifted impulse response, and *scale* it by the amplitude of the signal. In our example, that value was 1\. Thus: 1 * *h*[*n* − 0] = 1 * [−1, 0, 1] = [−1, 0, 1]. For the other times, we shift the impulse response to the input position in question, and multiply. Finally, once we've obtained all contributions from all input positions, we add them up, thus obtaining the convolved output.

The following table aims to illustrate that ([Table 25.2](#chapter25.xhtml_tbl25_2)):

[Table 25.2](#chapter25.xhtml_b25tbl25_2) Convolution: Input view.

| **Signal** | **Impulse response** | **Product** |
| --- | --- | --- |
| 1 | h[n - 0] | -1  0  1  0 0 0 |
| 2 | h[n - 1] | 0 -2  0  2 0 0 |
| 3 | h[n - 2] | 0  0 -3  0 3 0 |
| 4 | h[n - 3] | 0  0  0 -4 0 4 |
| **Sum** |  | -1 -2 -2 -2 3 4 |

Personally, while I do find the output view easier to grasp, I feel I can derive more insight from the input view. In particular, it answers the – unavoidable – question: So *why* do we flip the impulse response?

It turns out that, far from being due to whatever mysterious forces, the minus sign is merely a mechanical outcome of the *way signals are represented*: The signal measured at time *n* = 2 is denoted by *δ*[*n* − 2] (two minus two yielding zero); and the filter applied to that signal, accordingly, as *h*[*n* − 2].

### 25.2.2 Implementation

From the way I've described the output view, you may well think there's not much to say about how to code this. It looks straightforward: Loop over the input vector, and compute the dot product at every prospective output position. But that would mean calculating many vector products, the more, the longer the input sequence.

Fortunately, there is a better way. Single-dimension (linear) convolution is computed by means of Toeplitz matrices, matrices that have some number of constant diagonals, and values of zero everywhere else. Once the filter has been formulated as a Toeplitz matrix, there is just a single multiplication to be carried out: that of the Toeplitz matrix and the input. And even though the matrix will need to have as many columns as the input has values (otherwise we couldn't do the multiplication), computational cost is small due to the matrix's being “nearly empty”.

Here is such a Toeplitz matrix, constructed for our running example:

![](images/comp25_10.jpg)![](images/comp25_11.jpg)

Let's check that multiplication with our example input yields the expected result:

![](images/comp25_12.jpg)![](images/comp25_13.jpg)

It does. Now, let's move on to two dimensions. Conceptually, there is no difference, but actual computation (both “by hand” and using matrices) gets a lot more involved. Thus, we'll content ourselves with presenting a (generalizable) part of the manual calculation, and, in the computational part, don't aim at elucidating every single detail.

## 25.3 Convolution in Two Dimensions

To show how, conceptually, one-dimensional and two-dimensional convolution are analogous, we assume the output view.

### 25.3.1 How it works (output view)

This time, the example input is two-dimensional. It could look like this:

$$\begin{array}{l} \left\lbrack \begin{array}{lll} 1 & 4 & 1 \\ 2 & 5 & 3 \end{array} \right\rbrack \end{array}$$

The same goes for the filter. Here is a possible one:

$$\begin{array}{l} \left\lbrack \begin{array}{ll} 1 & 1 \\ 1 & {- 1} \end{array} \right\rbrack \end{array}$$

We take the output view, the one where the filter “slides” over the input. But, to keep things readable, let me just pick a single output value (“pixel”) for demonstration. If the input is of size m1 × n1, and the filter, m2 × n2, the output will have size (m1 + m2 - 1) × (n1 + n2 - 1); thus, it will be 3 × 4 in our case. I'll pick the value at position (0, 1) – counting rows from the bottom, as is usual in image processing:

$$\begin{array}{l} \left\lbrack \begin{array}{llll} . & . & . & . \\ . & . & . & . \\ . & y_{01} & . & . \end{array} \right\rbrack \end{array}$$

Here is the input, displayed in a table that will allow us to picture elements at non-existing (negative) positions.

| Position (x/y) | -1 | 0 | 1 | 2 |
| --- | --- | --- | --- | --- |
| **1** |  | 1 | 4 | 1 |
| **0** |  | 2 | 5 | 3 |
| **-1** |  |  |  |  |

And here, the filter, with values arranged correspondingly:

| Position (x/y) | -1 | 0 | 1 | 2 |
| --- | --- | --- | --- | --- |
| **1** |  | 1 | 1 |  |
| **0** |  | 1 | -1 |  |
| **-1** |  |  |  |  |

As in the one-dimensional case, the first thing to be done is flip the filter. Flipping here means rotation by hundred-eighty degrees.

| Position (x/y) | -1 | 0 | 1 | 2 |
| --- | --- | --- | --- | --- |
| **1** |  |  |  |  |
| **0** | -1 | 1 |  |  |
| **-1** | 1 | 1 |  |  |

Next, the filter is shifted to the desired output position. What we want to do is shift to the right by one, leaving unaffected vertical position.

| Position (x/y) | -1 | 0 | 1 | 2 |
| --- | --- | --- | --- | --- |
| **1** |  |  |  |  |
| **0** |  | -1 | 1 |  |
| **-1** |  | 1 | 1 |  |

Now we are all set to compute the output value at position (0, 1). It's the dot product of all overlapping image and filter values:

| Position (x/y) | -1 | 0 | 1 | 2 |
| --- | --- | --- | --- | --- |
|   **1** |  |  |  |  |
|   **0** |  | -1*2=-2 | 1*5=5 |  |
|   **-1** |  |  |  |  |

The final result, then, is -2 + 5 = 3.

$$\begin{array}{l} \left\lbrack \begin{array}{llll} . & . & . & . \\ . & . & . & . \\ . & 3 & . & . \end{array} \right\rbrack \end{array}$$

All values still missing can be computed in an analogous way. But we'll skip that exercise, and take a look at how an actual computation would proceed.

### 25.3.2 Implementation

The way two-dimensional convolution is actually implemented in code again involves Toeplitz matrices. Like I already said, we won't go into why exactly every step takes the *exact form* it takes – the intent here is to show a working example, an example you could build on, if you wanted, for your own explorations.

#### 25.3.2.1 Step one: Prepare filter matrix

We start by padding the filter to the output size, 3 × 4.

![](images/comp25_14.jpg)

We then create a Toeplitz matrix for every row in the filter, starting at the bottom.

![](images/comp25_15.jpg)

In code, we have:

![](images/comp25_16.jpg)

Next, these three matrices are assembled so as to form a *doubly-blocked Toeplitzmatrix*. Like so:

![](images/comp25_17.jpg)

One way of coding this is to (twice) use torch_block_diag() to build up the two non-zero blocks, and concatenate them:

![](images/comp25_18.jpg)![](images/comp25_19.jpg)

The final matrix has two non-zero “bands”, separated by two all-zero diagonals. This is the final form of the filter needed for matrix multiplication.

#### 25.3.2.2 Step two: Prepare input

To be multiplicable with this 12 × 6 matrix, the input needs to be flattened into a vector. Again, we proceed row-by-row, starting from the bottom here as well.

![](images/comp25_20.jpg)![](images/comp25_21.jpg)

#### 25.3.2.3 Step three: Multiply

By now, convolution has morphed into straightforward matrix multiplication:

![](images/comp25_22.jpg)![](images/comp25_23.jpg)

All that remains to be done is reshape the output into the correct two-dimensional structure. Building up the rows in order (again, bottom-first) we obtain:

$$\begin{array}{l} \left\lbrack \begin{array}{llll} 1 & 5 & 5 & 1 \\ 3 & 10 & 5 & 2 \\ 2 & 3 & {- 2} & {- 3} \end{array} \right\rbrack \end{array}$$

Looking at element (0, 1), we see that the computation confirms our manual calculation.

Herewith, we conclude the topic of matrix computations with torch. But, as we move on to our next topic, the Fourier transform, we won't actually stray that far away. Remember how, above, we said that time-domain convolution corresponds to frequency-domain multiplication?

This correspondence is often used to speed up computation: The input data are Fourier-transformed, the result is multiplied by the filter, and the filtered frequency-domain representation is transformed back again. Just have a look at the documentation for R's convolve(). It directly starts out stating:

> Use the Fast Fourier Transform to compute the several kinds of convolutions of two sequences.

On to the Fourier Transform, then!

# 26Exploring the Discrete Fourier Transform (DFT)

DOI: [10.1201/9781003275923-26](https://doi.org/10.1201/9781003275923-26)

This is the first chapter dedicated to the Fourier Transform, but it's not the first time we're encountering it. In the convolution chapter, I mentioned, in passing, that the desired outcome is often more economically achieved in the Fourier domain, with convolution turning into multiplication. What's more, we actually *madeuse* of the DFT in the chapter on audio classification. There, a call to torchaudio's transform_spectrogram() triggered the computation of a whole bunch of Fourier Transforms, on a set of overlapping time windows constructed from the original input sequence.

In this chapter, we won't content ourselves with purely calling the torch-provided functions. Instead, we'd like to get a feeling for what's actually going on. To that purpose, we explore the ideas underlying Fourier analysis, and – in a straightforward, literal way – translate them into torch. In the subsequent chapter, building on the understanding we'll have gained, we will then improve on performance by implementing one of the algorithms subsumed under the family of *Fast Fourier Transforms* (FFTs).

## 26.1 Understanding the Output of torch_fft_fft()

Our explorations take off hands-on: We call the main function associated with the (forward) Fourier Transform, torch_fft_fft()[¹](#chapter26.xhtml_fn26_1), and see if we can make sense of its output.

As we care about actual *understanding*, we start from the simplest possible example signal, a pure cosine that performs one revolution over the complete sampling period.

### 26.1.1 Starting point: A cosine of frequency 1

The way we set things up, there will be sixty-four samples; the sampling period thus equals N = 64. The content of frequency(), the below helper function used to construct the signal, reflects how we represent the cosine. Namely:

$$\begin{array}{r} {f(x) = cos(\frac{2\pi}{N}\, k\, x)} \end{array}$$

Here *x* values progress over time (or space), and *k* is the *frequency index.* A cosine is periodic with period 2*π*; so if we want it to first return to its starting state after sixty-four samples, and *x* runs between zero and sixty-three, we'll want *k* to be equal to 1. Like that, we'll reach the initial state again at position $x = \frac{2\pi}{64}*1*64$.

![](images/comp26_1.jpg)

Let's quickly confirm this did what it was supposed to ([Fig. 26.1](#chapter26.xhtml_fig26_1)):

![](images/comp26_2.jpg)![](images/fig26_1.jpg)

[Figure 26.1](#chapter26.xhtml_b26fig26_1) Pure cosine that accomplishes one revolution over the complete sample period (64 samples).

Now that we have the input signal, torch_fft_fft() computes for us the Fourier coefficients, that is, the importance of the various frequencies present in the signal. The number of frequencies considered will equal the number of sampling points: So *X* will be of length sixty-four as well.

(In our example, you'll notice that the second half of coefficients will equal the first in magnitude.[²](#chapter26.xhtml_fn26_2) This is the case for every real-valued signal. In such cases, you could call torch_fft_rfft() instead, which yields “nicer” (in the sense of shorter) vectors to work with. Here though, I want to explain the general case, since that's what you'll find done in most expositions on the topic.)

![](images/comp26_3.jpg)

Even with the signal being real, the Fourier coefficients are complex numbers. There are four ways to inspect them. The first is to extract the real part:

![](images/comp26_4.jpg)![](images/comp26_5.jpg)

Only a single coefficient is non-zero, the one at position 1\. (We start counting from zero, and may discard the second half, as explained above.)

Now looking at the imaginary part, we find it is zero throughout:

![](images/comp26_6.jpg)![](images/comp26_7.jpg)

At this point we know that there is just a single frequency present in the signal, namely, that at *k* = 1. This matches (and it better had to) the way we constructed the signal: namely, as accomplishing a single revolution over the complete sampling period.

Since, in theory, every coefficient could have non-zero real and imaginary parts, often what you'd report is the magnitude (the square root of the sum of squared real and imaginary parts):

![](images/comp26_8.jpg)![](images/comp26_9.jpg)

Unsurprisingly, these values exactly reflect the respective real parts.

Finally, there's the phase, indicating a possible shift of the signal (a pure cosine is unshifted). In torch, we have torch_angle() complementing torch_abs(), but we need to take into account roundoff error here. We know that in each but a single case, the real and imaginary parts are both exactly zero; but due to finite precision in how numbers are presented in a computer, the actual values will often not be zero. Instead, they'll be very small. If we take one of these “fake non-zeroes” and divide it by another, as happens in the angle calculation, big values can result. To prevent this from happening, our custom implementation rounds both inputs before triggering the division.

![](images/comp26_10.jpg)![](images/comp26_11.jpg)

As expected, there is no phase shift in the signal.

Let's visualize what we found ([Fig. 26.2](#chapter26.xhtml_fig26_2)).

![](images/comp26_12.jpg)![](images/fig26_2.jpg)

[Figure 26.2](#chapter26.xhtml_b26fig26_2) Real parts, imaginary parts, magnitudes, and phases of the Fourier coefficients, obtained on a pure cosine that performs a single revolution over the sampling period. Imaginary parts as well as phases are all zero.

It's fair to say that we have no reason to doubt what torch_fft_fft() has done. But with a pure sinusoid like this, we can understand exactly what's going on by computing the DFT ourselves, by hand. Doing this now will significantly help us later, when we're writing the code.

### 26.1.2 Reconstructing the magic

One caveat about this section. With a topic as rich as the Fourier Transform, and an audience who I imagine to vary widely on a dimension of math and sciences education, my chances to meet *your* expectations, dear reader, must be very close to zero. Still, I want to take the risk. If you're an expert on these things, you'll anyway be just scanning the text, looking out for pieces of torch code. If you're moderately familiar with the DFT, you may still like being reminded of its inner workings. And – most importantly – if you're rather new, or even completely new, to this topic, you'll hopefully take away (at least) one thing: that what seems like one of the greatest wonders of the universe (assuming there is a reality somehow corresponding to what goes on in our minds) may well be a *wonder*, but neither “magic” nor a thing reserved to the initiated.

In a nutshell, the Fourier Transform is a *basis transformation*. In the case of the DFT – the Discrete Fourier Transform, where time and frequency representations both are finite vectors, not functions – the new basis looks like this:

$$\begin{aligned} & {\mathbf{w}_{N}^{0n} = e^{i\frac{2\pi}{N}*0*n} = 1} \\ & {\mathbf{w}_{N}^{1n} = e^{i\frac{2\pi}{N}*1*n} = e^{i\frac{2\pi}{N}n}} \\ & {\mathbf{w}_{N}^{2n} = e^{i\frac{2\pi}{N}*2*n} = e^{i\frac{2\pi}{N}2n}} \\ & \ldots \\ & {\mathbf{w}_{N}^{(N - 1)n} = e^{i\frac{2\pi}{N}*(N - 1)*n} = e^{i\frac{2\pi}{N}(N - 1)n}} \end{aligned}$$

Here *N*, as before, is the number of samples (64, in our case); thus, there are *N* basis vectors. With *k* running through the basis vectors, they can be written:

$$\begin{array}{r} {\mathbf{w}_{N}^{kn} = e^{i\frac{2\pi}{N}kn}} \end{array}$$(26.1)

Like *k*, *n* runs from 0 to *N* − 1. To understand what these basis vectors are doing, it is helpful to temporarily switch to a shorter sampling period, *N* = 4, say. If we do so, we have four basis vectors: **w**[*N*]^(0*n*), **w**[*N*]^(1*n*), **w**[*N*]^(2*n*), and **w**[*N*]^(3*n*). The first one looks like this:

$$\begin{array}{l} {\mathbf{w}_{N}^{0n} = \left\lbrack \begin{array}{l} e^{i\frac{2\pi}{4}*0*0} \\ e^{i\frac{2\pi}{4}*0*1} \\ e^{i\frac{2\pi}{4}*0*2} \\ e^{i\frac{2\pi}{4}*0*3} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ 1 \\ 1 \\ 1 \end{array} \right\rbrack} \end{array}$$

The second, like so:

$$\begin{array}{l} {\mathbf{w}_{N}^{1n} = \left\lbrack \begin{array}{l} e^{i\frac{2\pi}{4}*1*0} \\ e^{i\frac{2\pi}{4}*1*1} \\ e^{i\frac{2\pi}{4}*1*2} \\ e^{i\frac{2\pi}{4}*1*3} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ e^{i\frac{\pi}{2}} \\ e^{i\pi} \\ e^{i\frac{3\pi}{4}} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ i \\ {- 1} \\ {- i} \end{array} \right\rbrack} \end{array}$$

This is the third:

$$\begin{array}{l} {\mathbf{w}_{N}^{2n} = \left\lbrack \begin{array}{l} e^{i\frac{2\pi}{4}*2*0} \\ e^{i\frac{2\pi}{4}*2*1} \\ e^{i\frac{2\pi}{4}*2*2} \\ e^{i\frac{2\pi}{4}*2*3} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ e^{i\pi} \\ e^{i2\pi} \\ e^{i\frac{3\pi}{2}} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ {- 1} \\ 1 \\ {- 1} \end{array} \right\rbrack} \end{array}$$

And finally, the fourth:

$$\begin{array}{l} {\mathbf{w}_{N}^{3n} = \left\lbrack \begin{array}{l} e^{i\frac{2\pi}{4}*3*0} \\ e^{i\frac{2\pi}{4}*3*1} \\ e^{i\frac{2\pi}{4}*3*2} \\ e^{i\frac{2\pi}{4}*3*3} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ e^{i\frac{3\pi}{2}} \\ e^{i3\pi} \\ e^{i\frac{9\pi}{2}} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} 1 \\ {- i} \\ {- 1} \\ i \end{array} \right\rbrack} \end{array}$$

We can characterize these four basis vectors in terms of their “speed”: how fast they move around the unit circle. To do this, we simply look at the rightmost column vectors, where the final calculation results appear. The values in that column correspond to positions pointed to by the revolving basis vector at different points in time. This means that looking at a single “update of position”, we can see how fast the vector is moving in a single time step.

Looking first at **w**[*N*]^(0*n*), we see that it does not move at all. **w**[*N*]^(1*n*) goes from 1 to *i* to −1 to −*i*; one more step, and it would be back where it started. That's one revolution in four steps, or a step size of $\frac{\pi}{2}$. Then **w**[*N*]^(2*n*) goes at double that pace, moving a distance of *π* along the circle. That way, it ends up completing two revolutions overall. Finally, **w**[*N*]^(3*n*) achieves three complete loops, for a step size of $\frac{3\pi}{2}$.

The thing that makes these basis vectors so useful is that they are mutually orthogonal. That is, their dot product is zero:

$$\begin{array}{r} {\left\langle \mathbf{w}_{N}^{kn},\mathbf{w}_{N}^{ln} \right\rangle\, = \,{\sum\limits_{n = 0}^{N - 1}{(e^{i\frac{2\pi}{N}kn})}^{*}}e^{i\frac{2\pi}{N}ln} = \,{\sum\limits_{n = 0}^{N - 1}{(e^{- i\frac{2\pi}{N}kn})}}e^{i\frac{2\pi}{N}ln} = 0} \end{array}$$(26.2)

Let's take, for example, **w**[*N*]^(2*n*) and **w**[*N*]^(3*n*). Indeed, their dot product evaluates to zero.

$$\begin{array}{l} {\left\lbrack \begin{array}{llll} 1 & {- 1} & 1 & {- 1} \end{array} \right\rbrack\left\lbrack \begin{array}{l} 1 \\ {- i} \\ {- 1} \\ i \end{array} \right\rbrack = 1 + i + ( - 1) + ( - i) = 0} \end{array}$$

Now, we're about to see how the orthogonality of the Fourier basis substantially simplifies the calculation of the DFT. Did you notice the similarity between these basis vectors and the way we wrote the example signal? Here it is again:

$$\begin{array}{r} {f(x) = cos(\frac{2\pi}{N}kx)} \end{array}$$

If we manage to represent this function in terms of the basis vectors $\mathbf{w}_{N}^{kn} = e^{i\frac{2\pi}{N}kn}$, the inner product between the function and each basis vector will be either zero (the “default”) or a multiple of one (in case the function has a component matching the basis vector in question). Luckily, sines and cosines can easily be converted into complex exponentials. In our example, this is how that goes:[³](#chapter26.xhtml_fn26_3)

$$\begin{aligned} \mathbf{x}_{n} & {= cos(\frac{2\pi}{64}n)} \\ & {= \frac{1}{2}(e^{i\frac{2\pi}{64}n} + e^{- i\frac{2\pi}{64}n})} \\ & {= \frac{1}{2}(e^{i\frac{2\pi}{64}n} + e^{i\frac{2\pi}{64}63n})} \\ & {= \frac{1}{2}(\mathbf{w}_{N}^{1n} + \mathbf{w}_{N}^{63n})} \end{aligned}$$

Here the first step directly results from Euler's formula[⁴](#chapter26.xhtml_fn26_4), and the second reflects the fact that the Fourier coefficients are periodic, with frequency −1 being the same as 63, −2 equaling 62, and so on.

Now, the *k*th Fourier coefficient is obtained by projecting the signal onto basis vector *k*.

Due to the orthogonality of the basis vectors, only two coefficients will not be zero: those for **w**[*N*]^(1*n*) and **w**[*N*]^(63*n*). They are obtained by computing the inner product between the function and the basis vector in question, that is, by summing over *n*. For each *n* ranging between 0 and *N* − 1, we have a contribution of $\frac{1}{2}$, leaving us with a final sum of 32 for both coefficients. For example, for **w**[*N*]^(1*n*):

$$\begin{aligned} X_{1} & {= \left\langle \mathbf{w}_{N}^{1n},\mathbf{x}_{n} \right\rangle} \\ & {= \left\langle \mathbf{w}_{N}^{1n},\frac{1}{2}(\mathbf{w}_{N}^{1n} + \mathbf{w}_{N}^{63n}) \right\rangle} \\ & {= \frac{1}{2}*64} \\ & {= 32} \end{aligned}$$

And analogously for *X*[63].

Now, looking back at what torch_fft_fft() gave us, we see we were able to arrive at the same result. And we've learned something along the way.

As long as we stay with signals composed of one or more basis vectors, we can compute the DFT in this way. At the end of the chapter, we'll develop code that will work for all signals, but first, let's see if we can dive even deeper into the workings of the DFT. Three things we'll want to explore:

*   What would happen if frequencies changed – say, a melody were sung at a higher pitch?

*   What about amplitude changes – say, the music were played twice as loud?

*   What about phase – e.g., there were an offset before the piece started?

In all cases, we'll call torch_fft_fft() only once we've determined the result ourselves.

And finally, we'll see how complex sinusoids, made up of different components, can still be analyzed in this way, provided they can be expressed in terms of the frequencies that make up the basis.

### 26.1.3 Varying frequency

Assume we quadrupled the frequency, giving us a signal that looked like this:

$$\begin{array}{r} {\mathbf{x}_{n} = cos(\frac{2\pi}{N}*4*n)} \end{array}$$

Following the same logic as above, we can express it like so:

$$\begin{array}{r} {\mathbf{x}_{n} = \frac{1}{2}(\mathbf{w}_{N}^{4n} + \mathbf{w}_{N}^{60n})} \end{array}$$

We already see that non-zero coefficients will be obtained only for frequency indices 4 and 60\. Picking the former, we obtain

$$\begin{aligned} X_{4} & {= \left\langle \mathbf{w}_{N}^{4n},\mathbf{x}_{n} \right\rangle} \\ & {= \left\langle \mathbf{w}_{N}^{4n},\frac{1}{2}(\mathbf{w}_{N}^{4n} + \mathbf{w}_{N}^{60n}) \right\rangle} \\ & {= 32} \end{aligned}$$

For the latter, we'd arrive at the same result.

Now, let's make sure our analysis is correct. The following code snippet contains nothing new; it generates the signal, calculates the DFT, and plots them both ([Fig. 26.3](#chapter26.xhtml_fig26_3)).

![](images/comp26_13.jpg)![](images/fig26_3.jpg)

[Figure 26.3](#chapter26.xhtml_b26fig26_3) A pure cosine that performs four revolutions over the sampling period, and its DFT. Imaginary parts and phases are still are zero.

This does indeed confirm our calculations.

A special case arises when signal frequency rises to the highest one “allowed”, in the sense of being detectable without aliasing. That will be the case at one half of the number of sampling points. Then, the signal will look like so:

$$\begin{array}{r} {\mathbf{x}_{n} = \frac{1}{2}(\mathbf{w}_{N}^{32n} + \mathbf{w}_{N}^{32n})} \end{array}$$

Consequently, we end up with a single coefficient, corresponding to a frequency of 32 revolutions per sample period, of double the magnitude (64, thus). Here are the signal and its DFT ([Fig. 26.4](#chapter26.xhtml_fig26_4)):

![](images/comp26_14.jpg)![](images/fig26_4.jpg)

[Figure 26.4](#chapter26.xhtml_b26fig26_4) A pure cosine that performs thirty-two revolutions over the sampling period, and its DFT. This is the highest frequency where, given sixty-four sample points, no aliasing will occur. Imaginary parts and phases still zero.

### 26.1.4 Varying amplitude

Now, let's think about what happens when we vary amplitude. For example, say the signal gets twice as loud. Now, there will be a multiplier of 2 that can be taken outside the inner product. In consequence, the only thing that changes is the magnitude of the coefficients.

Let's verify this. The modification is based on the example we had before the very last one, with four revolutions over the sampling period ([Fig. 26.5](#chapter26.xhtml_fig26_5)):

![](images/comp26_15.jpg)![](images/fig26_5.jpg)

[Figure 26.5](#chapter26.xhtml_b26fig26_5) Pure cosine with four revolutions over the sampling period, and doubled amplitude. Imaginary parts and phases still zero.

So far, we have not once seen a coefficient with non-zero imaginary part. To change this, we add in *phase*.

### 26.1.5 Adding phase

Changing the phase of a signal means shifting it in time. Our example signal is a cosine, a function whose value is 1 at *t* = 0. (That also was the – arbitrarily chosen – starting point of the signal.)

Now assume we shift the signal forward by $\frac{\pi}{2}$. Then the peak we were seeing at zero moves over to $\frac{\pi}{2}$; and if we still start “recording” at zero, we must find a value of zero there. An equation describing this is the following. For convenience, we assume a sampling period of 2*π* and *k* = 1, so that the example is a simple cosine:

$$\begin{array}{r} {f(x) = cos(x - \phi)} \end{array}$$

The minus sign may look unintuitive at first. But it does make sense: We now want to obtain a value of 1 at $x = \frac{\pi}{2}$, so *x* − *ϕ* should evaluate to zero. (Or to any multiple of *π*.) Summing up, a *delay* in time will appear as a *negative phase shift*.

Now, we're going to calculate the DFT for a shifted version of our example signal. But if you like, take a peek at the phase-shifted version of the time-domain picture now already. You'll see that a cosine, delayed by $\frac{\pi}{2}$, is nothing else than a sine starting at 0.

To compute the DFT, we follow our familiar-by-now strategy. The signal now looks like this:

$$\begin{array}{r} {\mathbf{x}_{n} = cos(\frac{2\pi}{N}*4*x - \frac{\pi}{2})} \end{array}$$

First, we express it in terms of basis vectors:

$$\begin{aligned} \mathbf{x}_{n} & {= cos(\frac{2\pi}{64}4n - \frac{\pi}{2})} \\ & {= \frac{1}{2}(e^{i\frac{2\pi}{64}4n - \frac{pi}{2}} + e^{i\frac{2\pi}{64}60n - \frac{pi}{2}})} \\ & {= \frac{1}{2}(e^{i\frac{2\pi}{64}4n}e^{- i\frac{\pi}{2}} + e^{i\frac{2\pi}{64}60n}e^{i\frac{pi}{2}})} \\ & {= \frac{1}{2}(e^{- i\frac{\pi}{2}}\mathbf{w}_{N}^{4n} + e^{i\frac{\pi}{2}}\mathbf{w}_{N}^{60n})} \end{aligned}$$

Again, we have non-zero coefficients only for frequencies 4 and 60\. But they are complex now, and both coefficients are no longer identical. Instead, one is the complex conjugate of the other. First, *X*[4]:

$$\begin{aligned} X_{4} & {= \left\langle \mathbf{w}_{N}^{4n},\mathbf{x}_{n} \right\rangle} \\ & {= \left\langle \mathbf{w}_{N}^{4n},\frac{1}{2}(e^{- i\frac{\pi}{2}}\mathbf{w}_{N}^{4n} + e^{i\frac{\pi}{2}}\mathbf{w}_{N}^{60n}) \right\rangle} \\ & {= 32*e^{- i\frac{\pi}{2}}} \\ & {= - 32i} \end{aligned}$$

And here, *X*[60]:

$$\begin{aligned} X_{60} & {= \left\langle \mathbf{w}_{N}^{60n},\mathbf{x}_{N} \right\rangle} \\ & {= 32*e^{i\frac{\pi}{2}}} \\ & {= 32i} \end{aligned}$$

As usual, we check our calculation using torch_fft_fft() ([Fig. 26.6](#chapter26.xhtml_fig26_6)).

![](images/comp26_16.jpg)![](images/fig26_6.jpg)

[Figure 26.6](#chapter26.xhtml_b26fig26_6) Delaying a pure cosine wave by *π*/2 yields a pure sine wave. Now the real parts of all coefficients are zero; instead, non-zero imaginary values are appearing. The phase shift at those positions is *π*/2.

For a pure sine wave, the non-zero Fourier coefficients are imaginary. The phase shift in the coefficients, reported as $\frac{\pi}{2}$, reflects the time delay we applied to the signal.

Finally – before we write some code – let's put it all together, and look at a wave that has more than a single sinusoidal component.

### 26.1.6 Superposition of sinusoids

The signal we construct may still be expressed in terms of the basis vectors, but it is no longer a pure sinusoid. Instead, it is a linear combination of such:

$$\begin{array}{r} {\mathbf{x}_{n} = 3sin(\frac{2\pi}{64}4n) + 6cos(\frac{2\pi}{64}2n) + 2cos(\frac{2\pi}{64}8n)} \end{array}$$

I won't go through the calculation in detail, but it is no different from the previous ones. You compute the DFT for each of the three components and assemble the results. Without any calculation, however, there's quite a few things we can say:

*   Since the signal consists of two pure cosines and one pure sine, there will be four coefficients with non-zero real parts, and two with non-zero imaginary parts. The latter will be complex conjugates of each other.

*   From the way the signal is written, it is easy to locate the respective frequencies, as well: The all-real coefficients will correspond to frequency indices 2, 8, 56, and 62; the all-imaginary ones to indices 4 and 60.

*   Finally, amplitudes will result from multiplying with $\frac{64}{2}$ the scaling factors obtained for the individual sinusoids.

Let's check ([Fig. 26.7](#chapter26.xhtml_fig26_7)):

![](images/comp26_17.jpg)![](images/fig26_7.jpg)

[Figure 26.7](#chapter26.xhtml_b26fig26_7) Superposition of pure sinusoids, and its DFT.

Now, how do we calculate the DFT for less convenient signals?

## 26.2 Coding the DFT

Fortunately, we already know what has to be done. We want to project the signal onto each of the basis vectors. In other words, we'll be computing a bunch of inner products. Logic-wise, nothing changes: The only difference is that in general, it will not be possible to represent the signal in terms of just a few basis vectors, like we did before. Thus, all projections will actually have to be calculated. But isn't automation of tedious tasks one thing we have computers for?

Let's start by stating input, output, and central logic of the algorithm to be implemented. As throughout this chapter, we stay in a single dimension. The input, thus, is a one-dimensional tensor, encoding a signal. The output is a one-dimensional vector of Fourier coefficients, of the same length as the input, each holding information about a frequency. The central idea is: To obtain a coefficient, project the signal onto the corresponding basis vector.

To implement that idea, we need to create the basis vectors, and for each one, compute its inner product with the signal. This can be done in a loop. Surprisingly little code is required to accomplish the goal:

![](images/comp26_18.jpg)

To test the implementation, we can take the last signal we analysed, and compare with the output of torch_fft_fft().

![](images/comp26_19.jpg)![](images/comp26_20.jpg)

Reassuringly – if you look back – the results are the same.

Above, did I say “little code”? In fact, a loop is not even needed. Instead of working with the basis vectors one-by-one, we can stack them in a matrix. Then each row will hold the conjugate of a basis vector, and there will be *N* of them. The columns correspond to positions 0 to *N* − 1; there will be *N* of them as well. For example, this is how the matrix would look for *N* = 4:

$$\begin{array}{l} {\mathbf{W}_{4} = \left\lbrack \begin{array}{llll} e^{- i\frac{2\pi}{4}*0*0} & e^{- i\frac{2\pi}{4}*0*1} & e^{- i\frac{2\pi}{4}*0*2} & e^{- i\frac{2\pi}{4}*0*3} \\ e^{- i\frac{2\pi}{4}*1*0} & e^{- i\frac{2\pi}{4}*1*1} & e^{- i\frac{2\pi}{4}*1*2} & e^{- i\frac{2\pi}{4}*1*3} \\ e^{- i\frac{2\pi}{4}*2*0} & e^{- i\frac{2\pi}{4}*2*1} & e^{- i\frac{2\pi}{4}*2*2} & e^{- i\frac{2\pi}{4}*2*3} \\ e^{- i\frac{2\pi}{4}*3*0} & e^{- i\frac{2\pi}{4}*3*1} & e^{- i\frac{2\pi}{4}*3*2} & e^{- i\frac{2\pi}{4}*3*3} \end{array} \right\rbrack} \end{array}$$(26.3)

Or, evaluating the expressions:

$$\begin{array}{l} {\mathbf{W}_{4} = \left\lbrack \begin{array}{llll} 1 & 1 & 1 & 1 \\ 1 & {- i} & {- 1} & i \\ 1 & {- 1} & 1 & {- 1} \\ 1 & i & {- 1} & {- i} \end{array} \right\rbrack} \end{array}$$

With that modification, the code looks a lot more elegant:

![](images/comp26_21.jpg)

As you can easily verify, the result is the same.

Before we move on to the next chapter – and the Fast Fourier Transform – we should test our implementation on something more complex.

## 26.3 Fun with sox

sox[⁵](#chapter26.xhtml_fn26_5) is a command line tool for processing audio, most often (I guess) used to quickly play some sound file, for resampling, or to convert between different file formats. However, it can *generate* sound, as well! (Admittedly, the syntax is not the most intuitive.) Here is the command I used in generating the test sound analysed below:

![](images/comp26_22.jpg)

The result is a concatenation of three distinct sound events, of duration 0.2 seconds, separated by slightly shorter periods of silence (pad 0.15 0.15). Each sound event is a superposition of three components: two sine waves of different frequencies, and pink noise. The frequency combinations used are not accidental: They represent the encoding of the numbers 0, 8, and 9 in the Dual-tone multi-frequency signaling (DTMF)[⁶](#chapter26.xhtml_fn26_6) system, respectively.

For this signal, what would we expect to see in a spectrogram? We expect to see three distinct phases, clearly separated by “nothing”, that each show two dominant frequencies. The first and the second should have one frequency in common; the same holds for phases two and three. In addition, for all three phases, we should see contributions from all other frequencies, with lower frequencies having a stronger impact than higher ones. (That's what defines pink noise.)

At this point, allow me to call sox one last time. If you've been using that program before, did you know that it can create spectrograms? This one-liner uses all the default settings; yet the result has all the information we want ([Fig. 26.8](#chapter26.xhtml_fig26_8)):

![](images/comp26_23.jpg)![](images/fig26_8.jpg)

[Figure 26.8](#chapter26.xhtml_b26fig26_8) Spectrogram, created by sox resources/dial.wav -n spectrogram -m -l -w kaiser -o dial-spectrogram.png.

Now, let's load this file into R, making use of torchaudio, a package we already know from the audio classification chapter.

![](images/comp26_24.jpg)![](images/comp26_25.jpg)

From all the information stored in tuneR's WaveMC object, we need just the sampling rate and the data itself.

![](images/comp26_26.jpg)![](images/comp26_27.jpg)

As expected, a plot of amplitude over time does not reveal too much ([Fig. 26.9](#chapter26.xhtml_fig26_9)):

![](images/comp26_28.jpg)![](images/fig26_9.jpg)

[Figure 26.9](#chapter26.xhtml_b26fig26_9) Three consecutive ringtones, time domain representation.

Now, we will compute the Fourier Transform – twice. First, with torch_fft_fft(), so we know the “truth”. Then, using our own dft(). For both, we will display the magnitudes of the lower half of the spectrum, that is, all frequencies up to the Nyquist rate. Finally, with help of torch_fft_ifft(), we will make sure we can regenerate the time domain representation from what dft() gave us.

In order to create a meaningful plot, there's one additional step to be taken. So far, the magnitudes displayed in the frequency-domain plots have simply been ordered by *k*, the index of the basis vector in question. In fact, there was no concept of a *real-world frequency*. But now, we want to see frequencies treated the way we conceptualize them: as number of cycles per second, measured in Hertz.

To be able to do the conversion, we need the sampling rate, which we already saw is 4000 Hertz. We then map the lower-half sample indices (bins_below_nyquist) to real-world frequencies, multiplying by the ratio of sampling rate to overall number of samples:

![](images/comp26_29.jpg)

Here, then, is the magnitude plot for torch_fft_fft() ([Fig. 26.10](#chapter26.xhtml_fig26_10)):

![](images/comp26_30.jpg)![](images/fig26_10.jpg)

[Figure 26.10](#chapter26.xhtml_b26fig26_10) DFT of the ringtone signal, computed by means of torch_fft_fft(). Displayed are the magnitudes of frequencies below the Nyquist rate.

The spectrum reflects the noise component in the signal, but the four peaks (which we know to be located at 852, 941, 1336, and 1477 Hertz) are clearly visible.

Now, does our hand-written code yield the same result ([Fig. 26.11](#chapter26.xhtml_fig26_11))?

![](images/comp26_31.jpg)![](images/fig26_11.jpg)

[Figure 26.11](#chapter26.xhtml_b26fig26_11) DFT of the ringtone signal, using our hand-written code. Displayed are the magnitudes of frequencies below the Nyquist rate.

It does. Finally, let's use the Inverse DFT to recreate the signal ([Fig. 26.12](#chapter26.xhtml_fig26_12)).

![](images/comp26_32.jpg)![](images/fig26_12.jpg)

[Figure 26.12](#chapter26.xhtml_b26fig26_12) Reconstruction of the time domain signal from the output of dft().

And there we are. We've implemented the DFT ourselves, and learned quite a bit on our way. For the Fast Fourier Transform, the topic of the next chapter, the plan is exactly the same.

# 27The Fast Fourier Transform (FFT)

DOI: [10.1201/9781003275923-27](https://doi.org/10.1201/9781003275923-27)

In the last chapter, we saw that to code the Discrete Fourier Transform (DFT), we need just a few lines of code – notwithstanding the depth and richness of the theory. Surprisingly, it's not that different for the FFT, the famous *Fast Fourier Transform*.

In this chapter, we'll first look at what the FFT (more precisely: its “most classic” version) actually does, building on the understanding we gained in the previous chapter.

Then, we'll code up a few different implementations, and time their performance. None of the hand-coded implementations will, of course, be able to outperform torch_fft_fft(), torch delegating to highly optimized C++ code. But our results will be interesting in many ways: We'll see that in practice, it is not just the algorithm per se that matters. The programming language, too, plays an essential role, in the sense that its properties substantially affect feasibility of improvements. Put differently, there is an *interaction* between algorithmic and language-inherent properties that will decide on the final outcome.

First though, in this book's spirit of aiming to shed a light on the ideas and concepts involved, we would like to understand what is involved in the Fast Fourier Transform.

## 27.1 Some Terminology

Let me make clear right at the outset that, as compared to the DFT, the FFT is *not another transform*. Its output is just the same as that of the DFT. With the FFT, it's all about the “fast”. Also, there is no “one” FFT. Instead, there are different families; and in each family, there are various sub-types.

Here, I'm focusing on the “classic among the classics”: the one that goes by *radix-2 decimation-in-time (DIT)*. Here “radix-2” refers to an implementation detail; it indicates that the algorithm will require input size to equal a power of two. “Decimation in time”, on the other hand, relates to the overall strategy being employed: divide-and-conquer. The input is recursively split into halves, and partial results are combined in a clever way. (Just as an aside, there is a very similar algorithm called “decimation in frequency”. There, it is the frequency domain where recursive splitting occurs.)

Now, we discuss how this works. You'll see that once we've worked out clearly what we want to do, a (naive) implementation does not require more code than the straightforward DFT from the last chapter. And please be assured that although this section has many equations, each and every manipulation will be explained in words.

## 27.2 Radix-2 decimation-in-time(DIT) walkthrough

The simplifications resulting from *decimation in time* can be presented as a two-step logic. Reflecting that view, and re-using (with different semantics) terminology employed in the convolution chapter, I could call them “input-view phase” and “output-view phase”. However, these are not phases in a temporal sense, and more importantly – in a software-focused book – we'll see that as ported to code, their respective impacts differ a lot. Therefore, I'll name the upcoming two sections in ways reflecting importance instead. (I'll still make clear what I mean by input and output views here, though.)

### 27.2.1 The main idea: Recursive split

As we would expect for a divide-and-conquer algorithm, the main and most impactful observation is that if the input is split up recursively, the problem can be divided into sub-problems that get increasingly easier to solve – provided we know how to combine the partial results into a final solution.

Before we start, let me recall some notation, and make a slight modification that will turn out convenient. In the previous chapter, with *N* the size of the input (equivalently, the number of resulting frequency coefficients), and *k* (ranging from zero to *N* − 1) referencing the vector in question, the DFT basis vectors were defined like so:

$$\begin{array}{r} {\mathbf{w}_{N}^{kn} = e^{i\frac{2\pi}{N}kn}} \end{array}$$

Then, the *k*th frequency coefficient was obtained by computing the inner product between **w**[*N*]^(*k**n*) and the input, **x**[*n*]:

$$\begin{aligned} X_{k} & {= \left\langle \mathbf{w}_{N}^{kn},\mathbf{x}_{n} \right\rangle} \\ & {= {\sum\limits_{n = 0}^{N - 1}x}\lbrack n\rbrack\, w_{N}^{- nk}} \end{aligned}$$

In this chapter, we will be working with the complex conjugates of the basis vectors throughout, since it's those that actually get (element-wise) multiplied with the input vector. For convenience, we thus slightly change notation, and let *w*[*N*]^(*k**n*) refer to the conjugated complex exponential[¹](#chapter27.xhtml_fn27_1):

$$\begin{array}{r} {w_{N}^{kn} = e^{- i\frac{2\pi}{N}kn}} \end{array}$$(27.1)

Then, abstracting over *n*, we also have

$$\begin{array}{r} {w_{N}^{k} = e^{- i\frac{2\pi}{N}k}} \end{array}$$(27.2)

That said, we state again what we want to compute: the frequency coefficients *X*[*k*].

$$\begin{array}{r} {X_{k} = {\sum\limits_{n = 0}^{N - 1}x}\lbrack n\rbrack\, w_{N}^{nk}} \end{array}$$

Now comes what I was thinking to refer to as the “input view”. We take the input sequence, and divide up the computation into two parts. One will deal with the even, the other, with the odd indices of the signal. So expressed, the sums only go up to *N*/2 − 1.

$$\begin{array}{r} {X_{k} = {\sum\limits_{n = 0}^{(N/2 - 1)}x}\lbrack 2n\rbrack\, w_{N}^{2nk} + {\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N}^{(2n + 1)k}} \end{array}$$(27.3)

Now, that second sum can be rewritten, splitting up the *w*[*N*]^(2*n**k* + *k*) into two factors:

$$\begin{array}{r} {{\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N}^{2nk + k} = {\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N}^{2nk}w_{N}^{k}} \end{array}$$

The second factor is exactly the *w*[*N*]^(*k*) we were introducing above. Since it does not depend on *n*, we can move it out of the sum. This yields

$$\begin{array}{r} {X_{k} = {\sum\limits_{n = 0}^{(N/2 - 1)}x}\lbrack 2n\rbrack\, w_{N}^{2nk} + w_{N}^{k}{\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N}^{2nk}} \end{array}$$

Now the exponential factor is the same in both sums. Let's inspect it a bit more closely. It is the multiplication factor of a DFT of size *N*, at (frequency-by-time) position 2*nk*. If we write this out, we see that we can move the factor 2 from the numerator to the denominator of the fraction:

$$\begin{array}{r} {w_{N}^{2nk} = e^{- i\frac{2\pi}{N}2nk} = e^{- i\frac{2\pi}{N/2}nk} = w_{N/2}^{nk}} \end{array}$$

Why does this matter? The result is actually the corresponding basis vector of a DFT of size *N*/2, at position *nk*. Which means that now, we are actually computing a DFT of *half the size* – or rather, two such DFTs:

$$\begin{array}{r} {X_{k} = {\sum\limits_{n = 0}^{(N/2 - 1)}x}\lbrack 2n\rbrack\, w_{N/2}^{nk} + w_{N}^{k}\,{\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N/2}^{nk}} \end{array}$$(27.4)

Let's write this in more readable form:

$$\begin{array}{r} {X_{k} = X_{k}^{even} + w_{N}^{k}\, X_{k}^{odd}} \end{array}$$(27.5)

Now, you probably see where this is going. What we've done once – halve the size of the computation – we can do again … and again. It is this recursive halving that allows the FFT to obtain its famous reduction in computational cost.

This is the main ingredient of the magic, but it is not quite everything yet.

### 27.2.2 One further simplification

There is one additional simplification we can make. Compared to the first, it is of lesser significance, at least as far as computational performance is concerned. However, it definitely matters from an aesthetics point of view.

Did you notice something strange in our final formula? We are computing DFTs of size *N*/2, but still, the factor *w*[*N*]^(*k*) appears! This isn't a problem, but it is not “nice”, either. Fortunately, for those who mind, the “inconsequence” can be eliminated.

What follows is what I was tempted to name the “output-side view”. That's because now, we roll up things from the end, starting from the computation's output. We take the set of Fourier coefficients *X*[*k*], and independently consider the first and the second half. Note how here, like in the input-centric view, we apply a split-in-two strategy; just this time, the halving is done in a different way.

Looking at both halves, we notice that both have their dedicated subsets of multiplication factors *w*[*N*]^(*k*), one with *k* ranging from 0 to *N*/2 − 1, the other, from *N*/2 to *N* − 1. For the first, this means we can change the upper limit in the sum, yielding

$$\begin{array}{r} {X_{k}^{upper} = X_{k}^{even} + w_{N}^{k}\, X_{k}^{odd}\,\,\, k = 0\ldots N/2 - 1} \end{array}$$

For the second, we can achieve the desired result by summing over the same range, but adding *N*/2 to *k* everywhere.

$$\begin{array}{r} {X_{k + N/2}^{lower} = {\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n\rbrack\, w_{N/2}^{n(k + N/2)} + w_{N}^{k + N/2}\,{\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N/2}^{n(k + N/2)}} \end{array}$$

Now, in the first of the sums that make up *X*^(*l**o**w**e**r*), the exponential can be factored, and we see that the factor containing the *N*/2 evaluates to 1 (and thus, disappears):

$$\begin{aligned} w_{N/2}^{n(k + N/2)} & {= e^{- i\frac{2\pi}{N/2}n(k + N/2)}} \\ & {= e^{- i\frac{2\pi}{N/2}nk}*e^{- i\frac{2\pi}{N/2}n(N/2)}} \\ & {= e^{- i\frac{2\pi}{N/2}nk}*e^{- i\frac{2\pi}{N/2}(N/2)}} \\ & {= e^{- i\frac{2\pi}{N/2}nk}*1} \end{aligned}$$

As a result, the first of the sums now looks like this:

$$\begin{array}{r} {X_{k + N/2}^{lower} = {\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n\rbrack\, w_{N/2}^{nk} + \lbrack\ldots\rbrack} \end{array}$$

The same thing can be done in the second sum:

$$\begin{array}{r} {X_{k + N/2}^{lower} = \lbrack\ldots\rbrack + w_{N}^{k + N/2}\,{\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N/2}^{nk}} \end{array}$$

Now there's just one last inconvenient index of *k* + *N*/2 remaining. A calculation similar to that above shows we can replace it by a minus sign:

$$\begin{aligned} w_{N}^{k + N/2} & {= e^{- i\frac{2\pi}{N}(k + N/2)}} \\ & {= e^{- i\frac{2\pi}{N}k}*e^{- i\frac{2\pi}{N}N/2}} \\ & {= e^{- i\frac{2\pi}{N}k}*e^{- i\pi}} \\ & {= e^{- i\frac{2\pi}{N}k}*( - 1)} \end{aligned}$$

In consequence, the complete second part can be written like this:

$$\begin{array}{r} {X_{k + N/2}^{lower} = {\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n\rbrack\, w_{N/2}^{nk} - w_{N}^{k}\,{\sum\limits_{n = 0}^{N/2 - 1}x}\lbrack 2n + 1\rbrack\, w_{N/2}^{nk}} \end{array}$$

And now, the second half looks nearly like the first one, just with a change in sign. Here, then, is the final algorithm:

$$\begin{array}{r} {X_{k}^{upper} = X_{k}^{even} + w_{N}^{k}\, X_{k}^{odd}\,\,\, k = 0\ldots N/2 - 1} \\ {X_{k + N/2}^{lower} = X_{k}^{even} - w_{N}^{k}\, X_{k}^{odd}\,\,\, k = 0\ldots N/2 - 1} \end{array}$$(27.6)

Owed to a popular form of visualization, this representation is often referred to as the “butterfly”. If you're curious, you won't have problems finding related diagrams on the net. Personally, I don't find them very helpful, which is why I'm not reproducing them here.

In conclusion, we've now arrived at a rule that tells us how to simplify an FFT of size *N* by replacing it with an FFT of size *N*/2. The complete algorithm then consists in recursive application of that rule.

We're ready to start thinking about how to implement this.

## 27.3 FFT as Matrix Factorization

Below, we'll explore different ways of coding the FFT. In two of them, you'll directly recognize the rule Equation 27.6\. The third is different, though. It makes direct use of the fact that the DFT matrix **W**[*N*] can be factored into three sparse matrices, each materializing one of the three stages inherent in the rule: split up the input into even and odd indices; compute the two half-sized FFTs; recombine the results.

For example, take **W**[4], the matrix we analyzed in the previous chapter:

$$\begin{array}{l} {\mathbf{W}_{4} = \left\lbrack \begin{array}{llll} 1 & 1 & 1 & 1 \\ 1 & {- i} & {- 1} & i \\ 1 & {- 1} & 1 & {- 1} \\ 1 & i & {- 1} & {- i} \end{array} \right\rbrack} \end{array}$$

This can be factorized into three matrices like so:

$$\begin{array}{ll} \mathbf{W}_{4} & {= \left\lbrack \begin{array}{llll} 1 & 1 & 1 & 1 \\ 1 & {- i} & {- 1} & i \\ 1 & {- 1} & 1 & {- 1} \\ 1 & i & {- 1} & {- i} \end{array} \right\rbrack} \\ & {= \left\lbrack \begin{array}{llll} 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & {- i} \\ 1 & 0 & {- 1} & 0 \\ 0 & 1 & 0 & i \end{array} \right\rbrack\left\lbrack \begin{array}{llll} 1 & 1 & 0 & 0 \\ 1 & {- 1} & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 1 & {- 1} \end{array} \right\rbrack\left\lbrack \begin{array}{llll} 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right\rbrack} \end{array}$$

The rightmost matrix (call it *P*, for permutation) reorders the input. Here's how it acts on a suitably-sized input vector.

$$\begin{array}{l} {\mathbf{P}_{4}\mathbf{x} = \left\lbrack \begin{array}{llll} 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right\rbrack\left\lbrack \begin{array}{l} {x1} \\ {x2} \\ {x3} \\ {x4} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} {x1} \\ {x3} \\ {x2} \\ {x4} \end{array} \right\rbrack} \end{array}$$

Now that even- and odd-indexed values are nicely separated, we can construct a block matrix that applies a DFT to each of those groups in isolation. In this case, the DFT in question is of size two. If you look at the central matrix above, you'll see that it contains two instances of **W**[2], with **W**[2] being

$$\begin{array}{l} {\mathbf{W}_{2} = \left\lbrack \begin{array}{ll} 1 & 1 \\ 1 & {- 1} \end{array} \right\rbrack} \end{array}$$

Taking as input the permuted signal, **P**[4]**x**, the block matrix produces the following output:

$$\begin{array}{l} {\mathbf{W}_{2*2}\mathbf{P}_{4}\mathbf{x} = \left\lbrack \begin{array}{llll} 1 & 1 & 0 & 0 \\ 1 & {- 1} & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 1 & {- 1} \end{array} \right\rbrack\left\lbrack \begin{array}{l} {x1} \\ {x3} \\ {x2} \\ {x4} \end{array} \right\rbrack = \left\lbrack \begin{array}{l} {x1 + x3} \\ {x1 - x3} \\ {x2 + x4} \\ {x2 - x4} \end{array} \right\rbrack} \end{array}$$

Next, the two sets of coefficients need to be recombined in the correct way. Personally, I find it hard to mentally picture how the leftmost matrix in the factorization does it; so let's try if we can build up the matrix ourselves.

The FFT rule Equation 27.6 tells us what has to happen. Here it is again:

$$\begin{array}{r} {X_{k}^{upper} = X_{k}^{even} + w_{N}^{k}\, X_{k}^{odd}\,\,\, k = 0\ldots N/2 - 1} \end{array}$$

$$\begin{array}{r} {X_{k + N/2}^{lower} = X_{k}^{even} - w_{N}^{k}\, X_{k}^{odd}\,\,\, k = 0\ldots N/2 - 1} \end{array}$$

In this example, *N*/2 is 2; we thus need *w*[4]⁰ and *w*[4]¹. Their values are

$$\begin{aligned} & {w_{4}^{0} = e^{- i\frac{2\pi}{4}0} = 1} \\ & {w_{4}^{1} = e^{- i\frac{2\pi}{4}1} = - i} \end{aligned}$$

As an aside, we could also have read them off the transformation matrix, *W*[4]: These are the first two basis vectors, computed at *n* = 1, and thus are found right on top of the second column.

Now, we just mechanically apply the rule.

$$\begin{aligned} & {X_{0} = X_{0}^{upper} = X_{0}^{even} + w_{4}^{0}\, X_{0}^{odd} = (x_{1} + x_{3}) + 1*(x_{2} + x_{4})} \\ & {X_{1} = X_{1}^{upper} = X_{1}^{even} + w_{4}^{1}\, X_{1}^{odd} = (x_{1} - x_{3}) - i*(x_{2} - x_{4})} \\ & {X_{2} = X_{2}^{lower} = X_{0}^{even} - w_{4}^{0}\, X_{0}^{odd} = (x_{1} + x_{3}) - 1*(x_{2} + x_{4})} \\ & {X_{3} = X_{3}^{lower} = X_{1}^{even} - w_{4}^{1}\, X_{1}^{odd} = (x_{1} - x_{3}) + i*(x_{2} - x_{4})} \end{aligned}$$

This gives us the multiplication factors to be applied to the vector input. All that remains to be done is put them into a matrix. Directly reading off the above equations, and filling in zeroes whenever an input is not used, this is what we obtain for the “butterfly” matrix **B**:

$$\begin{array}{l} {\mathbf{B}_{4} = \left\lbrack \begin{array}{llll} 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & {- i} \\ 1 & 0 & {- 1} & 0 \\ 0 & 1 & 0 & i \end{array} \right\rbrack} \end{array}$$

Comparing with the leftmost matrix in the factorization, we see we've arrived at the correct result.

One thing that's not immediately clear, however, is how to implement this recursively. It certainly seems like a lot of overhead to compute the complete matrix factorization at every recursive step. Fortunately, this is not needed. For one, the sorting can be done just once, right in the beginning. And secondly, it turns out that the matrices I've been referring to as **W**[2 * 2] and **B**[4] are intimately related: **B**[4] is what would go into a block matrix **W**[4 * 4].

The recursive procedure can then be laid out very clearly. Here, for example, is how the complete procedure would look for an input size of 8:

$$\begin{array}{l} {\mathbf{W}_{8} = \mathbf{B}_{8}\left\lbrack \begin{array}{ll} \mathbf{B}_{4} & \mathbf{0} \\ \mathbf{0} & \mathbf{B}_{4} \end{array} \right\rbrack\left\lbrack \begin{array}{llll} \mathbf{B}_{2} & \mathbf{0} & \mathbf{0} & \mathbf{0} \\ \mathbf{0} & \mathbf{B}_{2} & \mathbf{0} & \mathbf{0} \\ \mathbf{0} & \mathbf{0} & \mathbf{B}_{2} & \mathbf{0} \\ \mathbf{0} & \mathbf{0} & \mathbf{0} & \mathbf{B}_{2} \end{array} \right\rbrack\mathbf{R}} \end{array}$$

**R** is the matrix that, once and for all, sorts the input in the required way. I've written **R** for “bit reversal”, since that is the actual algorithm used. We won't go into its workings here, but explanations are readily found on the web.

Having discussed DFT matrix factorization, we're ready to look at some code.

## 27.4 Implementing the FFT

We discuss and compare for performance three different implementations of the FFT, plus our two DFT versions from the last chapter. Let me start by listing, again, what we did there.

### 27.4.1 DFT, the “loopy” way

This was the way we first coded the DFT, computing the dot products between input and each basis vector in a loop.

![](images/comp27_1.jpg)

### 27.4.2 DFT, vectorized

Next, we went on to replace the loop by arranging the basis vectors in a matrix.

![](images/comp27_2.jpg)

### 27.4.3 Radix-2 decimation in time FFT, recursive

Just like we did for the DFT algorithm per se, we can straightforwardly, by-specification implement the FFT. This time, the logically-imposed design is recursive, not iterative. In each call to fft(), the input is split into even and odd indices, respective half-size FFTs are computed, and the two sets of outputs are combined as required.

![](images/comp27_3.jpg)

This function expects input size to equal a power of two.

### 27.4.4 Radix-2 decimation in time FFT by matrix factorization

Next, we implement the matrix-factorization strategy described above. fft_vec() is a generalization of the logic spelt out in Brad Osgood's wonderful book on the Fourier Transform ([Osgood (2019)](#refbib.xhtml_refbib10)).

We sort the input tensor (a single time), apply successive block matrices of doubled-in-size “butterflies”, and multiply the result with a single butterfly matrix of size matching the number of inputs.

The sorting may conveniently be done using bitrevorder(), a function provided by the R package gsignal.

In the loop, you can see how the butterfly matrices are built: They consist of a combination of identity matrices with diagonal matrices holding the *w*[*N*]^(*k*).

![](images/comp27_4.jpg)![](images/comp27_4_1.jpg)

### 27.4.5 Radix-2 decimation in time FFT, optimized for vectorization

Finally, let me present one more implementation. It is a literal translation of the Python code published by Jake van der Plas[²](#chapter27.xhtml_fn27_2) on his blog. Although it looks more involved than the recursive .fft() above, it really implements the same algorithm, all while making use of vectorization as much as possible. In other words, it is to fft() what dft_vec() is to dft().

![](images/comp27_5.jpg)

### 27.4.6 Checking against torch_fft_fft()

Now, before we compare those five functions performance-wise, let's check whether they yield the same results as torch_fft_fft(). We don't expect identity over a large number of decimal places; but it will be good to know about eventual differences in accuracy between the different implementations.

![](images/comp27_6.jpg)![](images/comp27_7.jpg)

Reassuringly, the FFT implementations all seem sufficiently accurate.

### 27.4.7 Comparing performance

To assess relative performance, we again use bench::mark(), with twenty iterations per function ([Fig. 27.1](#chapter27.xhtml_fig27_1)).

![](images/comp27_8.jpg)![](images/fig27_1.jpg)

[Figure 27.1](#chapter27.xhtml_b27fig27_1) Benchmarking various FFT and DFT implementations (see text). Also includes torch_fft_fft() for reference.

Unsurprisingly, none of the implementations comes close to torch_fft_fft(). Intriguingly, though, we see enormous differences in execution time between our manual implementations. There is an important insight to be had. Algorithmic properties are like Platonic ideas: pure and noble in theory, but often, hard to enliven in the lowlands of everyday life. Here, the hard facts of reality concern the defining features of the software stack one is using, and in particular, the characteristics of the programming language involved. Let me elaborate.

In torch as well as in R, the language, vectorized operations are much more efficient than iteration (let alone recursion). In that light, we can make sense of the results like so:

*   dft() and fft(), the straightforward realizations, are slowest, since they don't use vectorized operations. Among those two, fft(), which – in theory – should be superior, is severely punished for relying on recursion, whose use is strongly discouraged in R.

*   Both vectorized implementations, dft_vec() and fft_vec(), perform decidedly better than their un-vectorized counterparts. Among these, fft_vec() is a lot faster than dft_vec(), which is exactly what we'd like to see.

*   Given its conceptual and aesthetic appeal, the outcome for fft_matrix() is a bit disappointing.

Inspired by wishful thinking, is there anything we could do?

### 27.4.8 Making use of Just-in-Time (JIT) compilation

We can try. In torch, a functionality named Just-in-Time (JIT) compilation allows us to *trace* a function, or a model, to obtain a highly optimized graph representation. This capability is useful in a number of ways: to reduce execution time, evidently; but also if, for example, you'd like to deploy a model (trained in R) in an environment that does not have R installed. If you're interested, please see the vignette[³](#chapter27.xhtml_fn27_3), as well as a dedicated blog post[⁴](#chapter27.xhtml_fn27_4). Here, we'll just directly put JIT compilation to practical use.

All we have to do is call a function, jit_trace(), with a dummy tensor, whose shape has to match the shape of future intended inputs. We want to do this for the two most promising FFT implementations, fft_vec() and fft_matrix(), as well as torch's own torch_fft_fft(). The one thing to be aware of is that, should we think the improvement is worth it, we will need to trace the function for all input shapes we're interested in. (Considering that our implementations expect input size to be a power of two, that wouldn't be too much of a problem.)

Above, the input size we used for benchmarking amounted to 21̂3, so this is what we'll use for tracing, too. Here, first, we run jit_trace() for fft_vec() and torch_fft_fft():

![](images/comp27_9.jpg)

The case of fft_matrix(), however, is a bit special: Inside, we're calling bitrevorder(), a function that should not be part of the torch graph. A workaround, however, is quickly found: Just move that part of the logic outside the function – it scarcely contributes to execution time, anyway. The redefined function now looks like this:

![](images/comp27_10.jpg)![](images/comp27_10_1.jpg)

We trace it with pre-sorted input:

![](images/comp27_11.jpg)

In benchmarking, we call fft_matrix_jit() with a pre-sorted tensor, as well. Here, then, is a comparison of fft_vec(),fft_matrix(), torch_fft_fft(), and their respective optimized versions ([Fig. 27.2](#chapter27.xhtml_fig27_2)):

![](images/comp27_12.jpg)![](images/fig27_2.jpg)

[Figure 27.2](#chapter27.xhtml_b27fig27_2) Exploring the effect of Just-in-Time Compilation (JIT) on the performance of fft_vec(),fft_matrix(), and torch_fft_fft().

Two things, I'd say, are remarkable about this result. First, each of the three implementations benefits from getting JIT-compiled, even torch_fft_fft().

Second, there is one that profits *a lot*: namely, fft_vec(). In its compiled version, it is nearly as fast as torch_fft_fft() – a function that, remember, has all calculations done in highly optimized C++ code. This again underlines the enormous impact “linguistic fit” has on final performance outcomes.

By now, we've learned a lot about the Discrete Fourier Transform, including how to implement it in an efficient way. With all that knowledge, we should feel comfortable enough making direct use of torch_fft_ftt(). This is exactly what we'll do in the next – and final – chapter: We'll complement classic Fourier Analysis with its younger counterpart, *wavelets*.

# 28Wavelets

DOI: [10.1201/9781003275923-28](https://doi.org/10.1201/9781003275923-28)

We conclude the book with a practical application of *wavelet analysis* using torch.

With the Fourier Transform, it was all about understanding the concepts, so we can use torch_fft_ftt() with confidence. This time, there is no ready-to-use function around; but we'll see that computing the Wavelet Transform ourselves is not that hard. (And yes, torch_fft_ftt() will figure prominently, here, too.)

What are wavelets? Like the Fourier basis, they're functions; but they don't extend infinitely. Instead, they are localized in time: Away from the center, they quickly decay to zero. In addition to a *location* parameter, they also have a *scale*: At different scales, they appear squished or stretched. Squished, they will do better at detecting high frequencies; the converse applies when they're stretched out in time.

The basic operation involved in the Wavelet Transform is convolution – have the (flipped) wavelet slide over the data, computing a sequence of dot products. This way, the wavelet is basically looking for *similarity*.

As to the wavelet functions themselves, there are many of them. In a practical application, we'd want to experiment and pick the one that works best for the given data. Compared to the DFT and spectrograms, more experimentation tends to be involved in wavelet analysis.

The topic of wavelets is very different from that of Fourier transforms in other respects, as well. Notably, there is a lot less standardization in terminology, use of symbols, and actual practices. For these reasons, I will refrain from giving a systematic, general introduction, the way I did in the DFT chapter. Instead, I'm going to heavily lean on one specific exposition, the one in Arnt Vistnes' very nice book on waves ([Vistnes 2018](#refbib.xhtml_refbib17)). In other words, both terminology and examples will reflect the choices made in that book.

One choice Vistnes made was to favor depth over breadth, and to focus on a single wavelet.

## 28.1 Introducing the Morlet Wavelet

The Morlet, also known as Gabor[¹](#chapter28.xhtml_fn28_1), wavelet is defined like so:

$$\begin{array}{r} {\Psi_{\omega_{a},K,t_{k}}(t_{n}) = (e^{- i\omega_{a}(t_{n} - t_{k})} - e^{- K^{2}})\, e^{- \omega_{a}^{2}{(t_{n} - t_{k})}^{2}/{(2K)}^{2}}} \end{array}$$(28.1)

This formulation pertains to discretized data, the kinds of data we work with in practice. Thus, *t*[*k*] and *t*[*n*] designate points in time, or equivalently, individual time-series samples.

This equation looks daunting at first, but we can “tame” it a bit by analyzing its structure, and pointing to the main actors. For concreteness, though, we first look at an example wavelet.

We start by implementing Equation 28.1:

![](images/comp28_1.jpg)

Comparing code and mathematical formulation, we notice a difference. The function itself takes one argument, *t*[*n*]; its realization, four (omega, K, t_k, and t). This is because the torch code is vectorized: On the one hand, omega, K, and t_k, which, in Equation 28.1, correspond to *ω*[*a*], *K*, and *t*[*k*], are scalars. (In the equation, they're assumed to be fixed.) t, on the other hand, is a vector; it will hold the measurement times of the series to be analyzed.

We pick example values for omega, K, and t_k, as well as a range of times to evaluate the wavelet on, and plot its values ([Fig. 28.1](#chapter28.xhtml_fig28_1)):

![](images/comp28_2.jpg)![](images/fig28_1.jpg)

[Figure 28.1](#chapter28.xhtml_b28fig28_1) A Morlet wavelet.

What we see here is a complex sine curve – note the real and imaginary parts, separated by a phase shift of *π*/2 – that decays on both sides of the center. Looking back at Equation 28.1, we can identify the factors responsible for both features. The first term in the equation, *e*^(−*i**ω*[*a*](*t*[*n*] − *t*[*k*])), generates the oscillation; the third, *e*^(−*ω*[*a*]²(*t*[*n*] − *t*[*k*])²/(2*K*)²), causes the exponential decay away from the center. (In case you're wondering about the second term, *e*^(−*K*²): For given *K*, it is just a constant.)

The third term actually is a Gaussian, with location parameter *t*[*k*] and scale *K*. We'll talk about *K* in great detail soon, but what's with *t*[*k*]? *t*[*k*] is the center of the wavelet; for the Morlet wavelet, this is also the location of maximum amplitude. As distance from the center increases, values quickly approach zero. This is what is meant by wavelets being localized: They are “active” only on a short range of time.

## 28.2 The roles of *K* and *ω*[*a*]

Now, we already said that *K* is the scale of the Gaussian; it thus determines how far the curve spreads out in time. But there is also *ω*[*a*]. Looking back at the Gaussian term, it, too, will impact the spread.

First though, what is *ω*[*a*]? The subscript *a* stands for “analysis”; thus, *ω*[*a*] denotes a single frequency being probed. At this point, a quick aside on workflow – this will become much clearer later, when we actually run the Wavelet Transform):

![](images/common.jpg)![](images/common.jpg)

Now, let's first inspect visually the respective impacts of *ω*[*a*] and *K* ([Fig. 28.2](#chapter28.xhtml_fig28_2)).

![](images/comp28_3.jpg)![](images/fig28_2.jpg)

[Figure 28.2](#chapter28.xhtml_b28fig28_2) Morlet wavelet: Effects of varying scale and analysis frequency.

In the left column, we keep *ω*[*a*] constant, and vary *K*. On the right, *ω*[*a*] changes, and *K* stays the same.

Firstly, we observe that the higher *K*, the more the curve gets spread out. In a wavelet analysis, this means that more points in time will contribute to the transform's output, resulting in high precision as to frequency content, but loss of resolution in time. (We'll return to this – central – trade-off soon.)

As to *ω*[*a*], its impact is twofold. On the one hand, in the Gaussian term, it counteracts – *exactly*, even – the scale parameter, *K*. On the other, it determines the frequency, or equivalently, the period, of the wave. To see this, take a look at the right column. Corresponding to the different frequencies, we have, in the interval between 4 and 6, four, six, or eight peaks, respectively.

This double role of *ω*[*a*] is the reason why, all-in-all, it *does* make a difference whether we shrink *K*, keeping *ω*[*a*] constant, or increase *ω*[*a*], holding *K* fixed.

This state of things sounds complicated, but is less problematic than it might seem. In practice, understanding the role of *K* is important, since we need to pick sensible *K* values to try. As to the *ω*[*a*], on the other hand, there will be a multitude of them, corresponding to the range of frequencies we analyze.

So we can understand the impact of *K* in more detail, we need to take a first look at the Wavelet Transform.

## 28.3 Wavelet Transform: A Straightforward Implementation

While overall, the topic of wavelets is more multifaceted, and thus, may seem more enigmatic than Fourier analysis, the transform itself is easier to grasp. It is a sequence of local convolutions between wavelet and signal. Here is the formula for specific scale parameter *K*, analysis frequency *ω*[*a*], and wavelet location *t*[*k*]:

$$\begin{array}{r} {W_{K,\omega_{a},t_{k}} = {\sum\limits_{n}x_{n}}\Psi_{\omega_{a},K,t_{k}}^{*}(t_{n})} \end{array}$$

This is just a dot product, computed between signal and complex-conjugated wavelet. (Here complex conjugation flips the wavelet in time, making this *convolution*, not correlation – a fact that matters a lot, as you'll see soon.)

Correspondingly, straightforward implementation results in a sequence of dot products, each corresponding to a different alignment of wavelet and signal. Below, in wavelet_transform(), arguments omega and K are scalars, while x, the signal, is a vector. The result is the wavelet-transformed signal, for some specific K and omega of interest.

![](images/comp28_4.jpg)

To test this, we generate a simple sine wave that has a frequency of 100 Hertz in its first part, and double that in the second ([Fig. 28.3](#chapter28.xhtml_fig28_3)).

![](images/comp28_5.jpg)![](images/fig28_3.jpg)

[Figure 28.3](#chapter28.xhtml_b28fig28_3) An example signal, consisting of a low-frequency and a high-frequency half.

Now, we run the Wavelet Transform on this signal, for an analysis frequency of 100 Hertz, and with a K parameter of 2, found through quick experimentation ([Fig. 28.4](#chapter28.xhtml_fig28_4)):

![](images/comp28_6.jpg)![](images/fig28_4.jpg)

[Figure 28.4](#chapter28.xhtml_b28fig28_4) Wavelet Transform of the above two-part signal. Analysis frequency is 100 Hertz.

The transform correctly picks out the part of the signal that matches the analysis frequency. If you feel like, you might want to double-check what happens for an analysis frequency of 200 Hertz.

Now, in reality, we will want to run this analysis, not for a single frequency, but a range of frequencies we're interested in. And we will want to try different scales K. Now, if you executed the code above, you might be worried that this could take a *lot* of time.

Well, it by necessity takes longer to compute than its Fourier analog, the spectrogram. For one, that's because with spectrograms, the analysis is “just” two-dimensional, the axes being time and frequency. With wavelets there are, in addition, different scales to be explored. And secondly, spectrograms operate on whole windows (with configurable overlap); a wavelet, on the other hand, slides over the signal in unit steps.

Still, the situation is not as grave as it sounds. The Wavelet Transform being a *convolution*, we can implement it in the Fourier domain instead. We'll do that very soon, but first, as promised, let's revisit the topic of varying K.

## 28.4 Resolution in Time versus in Frequency

We already saw that the higher K, the more spread-out the wavelet. We can use our first, maximally straightforward, example, to investigate one immediate consequence. What, for example, happens for K set to twenty ([Fig. 28.5](#chapter28.xhtml_fig28_5))?

![](images/comp28_7.jpg)![](images/fig28_5.jpg)

[Figure 28.5](#chapter28.xhtml_b28fig28_5) Wavelet Transform of the above two-part signal, with K set to twenty instead of two.

The Wavelet Transform still picks out the correct region of the signal – but now, instead of a rectangle-like result, we get a significantly smoothed version that does not sharply separate the two regions.

Notably, the first 0.05 seconds, too, show considerable smoothing. The larger a wavelet, the more element-wise products will be lost at the end and the beginning. This is because transforms are computed by aligning the wavelet at all signal positions, from the very first to the last. Concretely, when we compute the dot product at location t_k = 1, just a single sample of the signal is considered.

Apart from possibly introducing unreliability at the boundaries, how does wavelet scale affect the analysis? Well, since we're *correlating* (*convolving*, technically; but in this case, the effect, in the end, is the same) the wavelet with the signal, point-wise similarity is what matters. Concretely, assume the signal is a pure sine wave, the wavelet we're using is a windowed sinusoid like the Morlet, and that we've found an optimal K that nicely captures the signal's frequency. Then any other K, be it larger or smaller, will result in less point-wise overlap.

This leads to a question we can't get around.

## 28.5 How is this Different from a Spectrogram?

Chances are you have been mentally comparing what we're doing here not with the Fourier Transform per se, but with its windowed progeny, the spectrogram. Both methods tell us how frequency composition varies over time. Both involve trade-offs between resolution in frequency and in time. How, then, are they different?

Let's start with the way spectrograms are normally computed. Usually, the choice of window size is the same for all frequency ranges. Then, resolution of high frequencies will be better than that of lower ones, since more periods fit into one analysis window.

To counteract this, it would be possible to choose different window sizes for different ranges of frequencies. But then, how do you make those choices? It is a lot more convenient to, in wavelet analysis, experiment with different K, all the more since with growing experience, those explorations will resemble to trial-and-error endeavors less and less.

## 28.6 Performing the Wavelet Transform in the Fourier Domain

Soon, we will run the Wavelet Transform on a longer signal. Thus, it is time to speed up computation. We already said that here, we benefit from time-domain convolution being equivalent to multiplication in the Fourier domain. The overall process then is this: First, compute the DFT of both signal and wavelet; second, multiply the results; third, inverse-transform back to the time domain.

With the Morlet wavelet, we don't even have to run the FFT: Its Fourier-domain representation can be stated in closed form. We'll just make use of that formulation from the outset.

To see how this works, we first manually step through the process. In the following section, we'll package things up for quick execution.

Here, first, is the signal. It again is composed of two different frequencies, 100 Hertz and 200 Hertz. But this time, we repeat the alternation several times, and map those frequencies to different amplitudes. The latter may seem like an innocent change, but there is an important consequence: We have to adapt our cosine-generating code to keep track of the phase. If we don't do this, the signal will be distorted at the transition points.

![](images/comp28_8.jpg)

Here is the signal ([Fig. 28.6](#chapter28.xhtml_fig28_6)):

![](images/comp28_9.jpg)![](images/fig28_6.jpg)

[Figure 28.6](#chapter28.xhtml_b28fig28_6) A signal, consisting of alternating, different-amplitude low-frequency and high-frequency halves.

The DFT of the signal is quickly computed:

![](images/comp28_10.jpg)

The Fourier-domain representation of the wavelet, on the other hand, is given by:

![](images/comp28_11.jpg)

Comparing this statement of the wavelet to the time-domain one, we see that – as expected – instead of parameters t and t_k it now takes omega and omega_a. The latter, omega_a, is the analysis frequency, the one we're probing for, a scalar; the former, omega, the range of frequencies that appear in the DFT of the signal.

In instantiating the wavelet, there is one thing we need to pay special attention to. In FFT-think, the frequencies are bins; their number is determined by the length of the signal (a length that, for its part, directly depends on sampling frequency). Our wavelet, on the other hand, works with frequencies in Hertz (nicely, from a user's perspective; since this unit is meaningful to us). What this means is that to morlet_fourier, as omega_a we need to pass not the value in Hertz, but the corresponding FFT bin. Conversion is done relating the number of bins, dim(x)[1], to the sampling frequency of the signal, fs:

![](images/comp28_12.jpg)

We instantiate the wavelet, perform the Fourier-domain multiplication, and inverse-transform the result:

![](images/comp28_13.jpg)

And this is the result ([Fig. 28.7](#chapter28.xhtml_fig28_7)):

![](images/comp28_14.jpg)![](images/fig28_7.jpg)

[Figure 28.7](#chapter28.xhtml_b28fig28_7) Wavelet Transform of the above alternating-frequency signal. Analysis frequency is 100 Hertz.

All 100-Hertz-regions are identified flawlessly. Also, looking at the y-axis, we see that the amplitude is correct.

Putting together wavelet instantiation and the steps involved in the analysis, we have the following. (Note how to wavelet_transform_fourier, we now, conveniently, pass in the frequency value in Hertz.)

![](images/comp28_15.jpg)

Let's use this to probe for the second frequency used, 200 Hertz ([Fig. 28.8](#chapter28.xhtml_fig28_8)).

![](images/comp28_16.jpg)![](images/fig28_8.jpg)

[Figure 28.8](#chapter28.xhtml_b28fig28_8) Wavelet Transform of the above alternating-frequency signal. Analysis frequency is 200 Hertz.

Again, we find that matching regions, as well as the amplitude, are correctly identified.

We've already made significant progress. We're ready for the final step: automating analysis over a range of frequencies of interest. This will result in a three-dimensional representation, the wavelet diagram.

## 28.7 Creating the Wavelet Diagram

In the Fourier Transform, the number of coefficients we obtain depends on signal length, and effectively reduces to half the sampling frequency. With its wavelet analog, since anyway we're doing a loop over frequencies, we might as well decide which frequencies to analyze.

Firstly, the range of frequencies of interest can be determined by running the DFT. The next question, then, is about granularity. Here, I'll be following the recommendation given in Vistnes' book, which is based on the relation between current frequency value and wavelet scale, K.

Iteration over frequencies is then implemented as a loop:

![](images/comp28_17.jpg)

Calling wavelet_grid() will give us the analysis frequencies used, together with the respective outputs from the Wavelet Transform.

Next, we create a utility function that visualizes the result. By default, plot_wavelet_diagram() displays the magnitude of the wavelet-transformed series; it can, however, plot the squared magnitudes, too, as well as their square root, a method much recommended by Vistnes whose effectiveness we will soon have opportunity to witness.

The function deserves a few further comments.

Firstly, same as we did with the analysis frequencies, we down-sample the signal itself, avoiding to suggest a resolution that is not actually present. The formula, again, is taken from Vistnes' book.

Then, we use interpolation to obtain a new time-frequency grid. This step may even be necessary if we keep the original grid, since when distances between grid points are very small, R's image() may refuse to accept axes as evenly spaced.

Finally, note how frequencies are arranged on a log scale. This leads to much more useful visualizations.

![](images/comp28_18.jpg)![](images/comp28_18_1.jpg)

Now, let's see a few wavelet diagrams. We are going to compare choices in two categories. The first concerns *what* is displayed: magnitude, magnitude squared, or the square root. Since options are finite, in practice you could always try them all. The second, however, is essential: It is about K, the scale of the Morlet wavelet.

Though, in theory, the range of possible Ks is infinite, as soon as we start to enlarge or shrink K we see the respective effects very quickly. And in a publication you can, of course, provide diagrams for a few different K. (Maybe you even *should*; the information conveyed might be complementary.)

We start with a fixed K of 12, and stay with the default display (which is magnitude; see [Fig. 28.9](#chapter28.xhtml_fig28_9)). As to the range of frequencies to be analysed, it directly follows from our having generated the data ourselves.

![](images/comp28_19.jpg)![](images/fig28_9.jpg)

[Figure 28.9](#chapter28.xhtml_b28fig28_9) Wavelet diagram of the above alternating-frequency signal for K = 12\. Displaying magnitude as per default.

Now compare this with how it looks for squared magnitudes ([Fig. 28.10](#chapter28.xhtml_fig28_10)).

![](images/comp28_20.jpg)![](images/fig28_10.jpg)

[Figure 28.10](#chapter28.xhtml_b28fig28_10) Wavelet diagram of the above alternating-frequency signal for K = 12\. Displaying magnitude squared.

As well as square roots ([Fig. 28.11](#chapter28.xhtml_fig28_11)):

![](images/comp28_21.jpg)![](images/fig28_11.jpg)

[Figure 28.11](#chapter28.xhtml_b28fig28_11) Wavelet diagram of the above alternating-frequency signal for K = 12\. Displaying the square root of the magnitude.

In this case it is clear which display mode works best. But that's just because we've created a *very* regular signal.

Now, let's see what happens for smaller K: 6, say. We only plot magnitude squared ([Fig. 28.12](#chapter28.xhtml_fig28_12)).

![](images/comp28_22.jpg)![](images/fig28_12.jpg)

[Figure 28.12](#chapter28.xhtml_b28fig28_12) Wavelet diagram of the above alternating-frequency signal for K = 6.

While frequency resolution clearly got worse, there is no complementary improvement in how time is handled. Again, this is no surprise, the signal being what it is.

What about the other direction? For K = 24 we have ([Fig. 28.13](#chapter28.xhtml_fig28_13)):

![](images/comp28_23.jpg)![](images/fig28_13.jpg)

[Figure 28.13](#chapter28.xhtml_b28fig28_13) Wavelet diagram of the above alternating-frequency signal for K = 24.

At this scale, we do see a decline in time resolution. Evidently, our initial choice of 12 was better. Just for curiosity's sake, though, let's see what would happen for yet bigger K ([Fig. 28.14](#chapter28.xhtml_fig28_14)).

![](images/comp28_24.jpg)![](images/fig28_14.jpg)

[Figure 28.14](#chapter28.xhtml_b28fig28_14) Wavelet diagram of the above alternating-frequency signal for K = 48.

The result speaks for itself.

Finally – now that we have available re-usable pieces of code, and acquired some first intuition on how time-frequency trade-off works for wavelets – we conclude with a real-world example.

## 28.8 A Real-world Example: Chaffinch's Song

For the case study, I've chosen what, to me, was the most impressive wavelet analysis shown in Vistnes' book. It's a sample of a chaffinch's singing, and it's available on Vistnes' website.

![](images/comp28_25.jpg)

We use torchaudio to load the file, and convert from stereo to mono using tuneR's appropriately named mono(). (For the kind of analysis we're doing, there is no point in keeping two channels around.)

![](images/comp28_26.jpg)![](images/comp28_27.jpg)

For analysis, we don't need the complete sequence. Helpfully, Vistnes also published a recommendation as to which range of samples to analyze.

![](images/comp28_28.jpg)![](images/comp28_29.jpg)

See [Fig. 28.15](#chapter28.xhtml_fig28_15) for a time-domain view. (Don't miss out on the occasion to actually *listen* to it, on your laptop.)

![](images/comp28_30.jpg)![](images/fig28_15.jpg)

[Figure 28.15](#chapter28.xhtml_b28fig28_15) Chaffinch's song.

Now, we need to determine a reasonable range of analysis frequencies. To that end, we run the FFT:

![](images/comp28_31.jpg)

On the x-axis, we plot frequencies, not sample numbers, and for better visibility, we zoom in a bit ([Fig. 28.16](#chapter28.xhtml_fig28_16)).

![](images/comp28_32.jpg)![](images/fig28_16.jpg)

[Figure 28.16](#chapter28.xhtml_b28fig28_16) Chaffinch's song, Fourier spectrum (excerpt).

Based on this distribution, we can safely restrict the range of analysis frequencies to between, approximately, 1800 and 8500 Hertz. (This is also the range recommended by Vistnes.)

First, though, let's anchor expectations by creating a spectrogram for this signal. Suitable values for FFT size and window size were found experimentally. And though, in spectrograms, you don't see this done often, I found that displaying square roots of coefficient magnitudes yielded the most informative output.

![](images/comp28_33.jpg)![](images/comp28_34.jpg)

Like we do with wavelet diagrams, we plot frequencies on a log scale ([Fig. 28.17](#chapter28.xhtml_fig28_17)).

![](images/comp28_35.jpg)![](images/fig28_17.jpg)

[Figure 28.17](#chapter28.xhtml_b28fig28_17) Chaffinch's song, spectrogram.

The spectrogram already shows a distinctive pattern. Let's see what can be done with wavelet analysis. Having experimented with a few different K, I agree with Vistnes that K = 48 makes for an excellent choice ([Fig. 28.18](#chapter28.xhtml_fig28_18)):

![](images/comp28_36.jpg)![](images/fig28_18.jpg)

[Figure 28.18](#chapter28.xhtml_b28fig28_18) Chaffinch's song, wavelet diagram.

The gain in resolution, on both the time and the frequency axis, is utterly impressive.

With this example, that hopefully has been an inspiring one, I conclude this chapter, and the book. I wish you all the best in your future endeavours with torch!

# References

*   Bronstein, Michael M., Joan Bruna, Taco Cohen, and Petar Velickovic. 2021\. “Geometric Deep Learning: Grids, Groups, Graphs, Geodesics, and Gauges.” *CoRR* abs/2104.13478\. [https://arxiv.org/abs/2104.13478](https://arxiv.org).
*   [Cho, Dongjin](#chapter24.xhtml_b24refbib2), Cheolhee Yoo, Jungho Im, and Dong-Hyun Cha. 2020\. “Comparative Assessment of Various Machine Learning-Based Bias Correction Methods for Numerical Weather Prediction Model Forecasts of Extreme Air Temperatures in Urban Areas.” Earth and Space Science 7 (4): e2019EA000740\. [https://doi.org/10.1029/2019EA000740](https://doi.org/10.1029/2019EA000740).
*   [Cho, Kyunghyun](#chapter21.xhtml_b21refbib3), Bart van Merrienboer, Çaglar Gülçehre, Fethi Bougares, Holger Schwenk, and Yoshua Bengio. 2014. “Learning Phrase Representations Using RNN Encoder-Decoder for Statistical Machine Translation.” *CoRR* abs/1406.1078\. [http://arxiv.org/abs/1406.1078](http://arxiv.org).
*   [Dumoulin, Vincent](#chapter15.xhtml_b15refbib4), and Francesco Visin. 2016\. “A guide to convolution arithmetic for deep learning.” *arXiv e-Prints*, March, arXiv:1603.07285\. [https://arxiv.org/abs/1603.07285](https://arxiv.org).
*   [He, Kaiming](#chapter17.xhtml_b17refbib5), Xiangyu Zhang, Shaoqing Ren, and Jian Sun. 2015\. “Deep Residual Learning for Image Recognition.” *CoRR* abs/1512.03385\. [http://arxiv.org/abs/1512.03385](http://arxiv.org).
*   [Hochreiter, Sepp](#chapter21.xhtml_b21refbib6), and Jürgen Schmidhuber. 1997. “Long Short-Term Memory.” Neural Computation 9 (8): 1735–80.
*   [Ioffe, Sergey](#chapter17.xhtml_b17refbib7), and Christian Szegedy. 2015. “Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift.” [https://arxiv.org/abs/1502.03167](https://arxiv.org).
*   [Loshchilov, Ilya](#chapter17.xhtml_b17refbib8), and Frank Hutter. 2016\. “SGDR: Stochastic Gradient Descent with Restarts.” *CoRR* abs/1608.03983\. [http://arxiv.org/abs/1608.03983](http://arxiv.org).
*   [Olah, Chris](#chapter15.xhtml_b15refbib9), Alexander Mordvintsev, and Ludwig Schubert. 2017\. “Feature Visualization.” *Distill*. [https://doi.org/10.23915/distill.00007](https://doi.org/10.23915/distill.00007).
*   [Osgood, Brad](#chapter27.xhtml_b27refbib10). 2019\. Lectures on the Fourier Transform and Its Applications. American Mathematical Society.
*   [Ronneberger, Olaf](#chapter19.xhtml_b19refbib11), Philipp Fischer, and Thomas Brox. 2015\. “U-Net: Convolutional Networks for Biomedical Image Segmentation.” *CoRR* abs/1505.04597\. [http://arxiv.org/abs/1505.04597](http://arxiv.org).
*   [Sandler, Mark](#chapter19.xhtml_b19refbib12), Andrew G. Howard, Menglong Zhu, Andrey Zhmoginov, and Liang-Chieh Chen. 2018\. “Inverted Residuals and Linear Bottlenecks: Mobile Networks for Classification, Detection and Segmentation.” *CoRR* abs/1801.04381\. [http://arxiv.org/abs/1801.04381](http://arxiv.org).
*   [Smith, Leslie N](#chapter17.xhtml_b17refbib13). 2015\. “No More Pesky Learning Rate Guessing Games.” *CoRR* abs/1506.01186\. [http://arxiv.org/abs/1506.01186](http://arxiv.org).
*   [Smith, Leslie N](#chapter17.xhtml_b17refbib14)., and Nicholay Topin. 2017. “Super-Convergence: Very Fast Training of Residual Networks Using Large Learning Rates.” *CoRR* abs/1708.07120\. [http://arxiv.org/abs/1708.07120](http://arxiv.org).
*   [Srivastava, Nitish](#chapter16.xhtml_b16refbib15), Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdinov. 2014\. “Dropout: A Simple Way to Prevent Neural Networks from Overfitting.” J. Mach. Learn. Res. 15 (1): 1929–58.
*   [Trefethen, Lloyd N](#chapter24.xhtml_b24refbib16)., and David Bau. 1997. Numerical Linear Algebra. SIAM.
*   [Vistnes, Arnt Inge](#chapter28.xhtml_b28refbib17). 2018\. Physics of Oscillations and Waves. With Use of Matlab and Python. Springer.
*   [Warden, Pete](#chapter22.xhtml_b22refbib18). 2018\. “Speech Commands: A Dataset for Limited-Vocabulary Speech Recognition.” *CoRR* abs/1804.03209\. [http://arxiv.org/abs/1804.03209](http://arxiv.org).
*   [Zhang, Hongyi](#chapter16.xhtml_b16refbib19), Moustapha Cisse, Yann N. Dauphin, and David Lopez-Paz. 2017\. “mixup: Beyond Empirical Risk Minimization.” *arXiv e-Prints*, October, arXiv:1710.09412\. [https://arxiv.org/abs/1710.09412](https://arxiv.org).

# Index

*   dataloader(), [99](#chapter13.xhtml_p99)
*   dataset(), [99](#chapter13.xhtml_p99)
*   torch_fft_fft(), [319](#chapter26.xhtml_p319)
*   torch_fft_ifft(), [319](#chapter26.xhtml_p319)
*   callback_lr_scheduler() (luz), [163](#chapter17.xhtml_p163)
*   evaluate() (luz), [113](#chapter14.xhtml_p113)
*   fit() (luz), [109](#chapter14.xhtml_p109)
*   linalg_cholesky(), [291](#chapter24.xhtml_p291)
*   linalg_lstsq(), [277](#chapter24.xhtml_p277)
*   linalg_qr(), [294](#chapter24.xhtml_p294)
*   linalg_svd(), [295](#chapter24.xhtml_p295)
*   lr_finder() (luz), [160](#chapter17.xhtml_p160)
*   luz_callback_mixup() (luz), [149](#chapter16.xhtml_p149)
*   nnf_binary_cross_entropy(), [79](#chapter9.xhtml_p79)
*   nnf_cross_entropy(), [80](#chapter9.xhtml_p80)
*   nnf_mixup() (luz), [148](#chapter16.xhtml_p148)
*   nnf_nll_loss(), [81](#chapter9.xhtml_p81)
*   nn_mixup_loss() (luz), [150](#chapter16.xhtml_p150)
*   predict() (luz), [113](#chapter14.xhtml_p113)
*   setup() (luz), [109](#chapter14.xhtml_p109)
*   set_hparams() (luz), [109](#chapter14.xhtml_p109)
*   torch_lu(), [292](#chapter24.xhtml_p292)
*   transform_spectrogram() (torchaudio), [267](#chapter22.xhtml_p267)
*   transform (torchvision), [136](#chapter15.xhtml_p136)

*   activation
    *   hyperbolic tangent, [220](#chapter21.xhtml_p220)
    *   ReLU, [50](#chapter6.xhtml_p50)
    *   sigmoid, [50](#chapter6.xhtml_p50)
*   activation function, [49](#chapter6.xhtml_p49)
*   Adagrad (optimizer), [69](#chapter8.xhtml_p69)
*   Adam (optimizer), [72](#chapter8.xhtml_p72)
*   automatic differentiation, [33](#chapter4.xhtml_p33)

*   backpropagation, [61](#chapter7.xhtml_p61)
*   batch dimension, [130](#chapter15.xhtml_p130)
*   batch normalization, [157](#chapter17.xhtml_p157)
*   bias, [48](#chapter6.xhtml_p48)

*   callbacks (luz), [114](#chapter14.xhtml_p114)
*   categorical data, [201](#chapter20.xhtml_p201)
*   channels (image), [129](#chapter15.xhtml_p129)
*   convolution, [122](#chapter15.xhtml_p122)
    *   Toeplitz matrix, [310](#chapter25.xhtml_p310)
    *   two ways to think about, [307](#chapter25.xhtml_p307)
*   convolution (signal processing), [305](#chapter25.xhtml_p305)
*   cross entropy, [77](#chapter9.xhtml_p77)
    *   binary, [78](#chapter9.xhtml_p78)
    *   multi-class, [79](#chapter9.xhtml_p79)
*   cross-correlation, [122](#chapter15.xhtml_p122)

*   data augmentation, [142](#chapter16.xhtml_p142)
    *   mixup (luz), [147](#chapter16.xhtml_p147)
    *   transforms (torchvision), [143](#chapter16.xhtml_p143)
*   derivative(s), [33](#chapter4.xhtml_p33)
*   descent
    *   gradient, [35](#chapter4.xhtml_p35)
    *   steepest, [35](#chapter4.xhtml_p35)
*   device handling (luz), [116](#chapter14.xhtml_p116)
*   dilation, [131](#chapter15.xhtml_p131)
*   Discrete Fourier Transform (DFT), [333](#chapter26.xhtml_p333)
*   dropout, [151](#chapter16.xhtml_p151)

*   early stopping, [154](#chapter16.xhtml_p154)
*   embeddings, [208](#chapter20.xhtml_p208)
*   epoch, [53](#chapter6.xhtml_p53)
*   equivariance (translational), [128](#chapter15.xhtml_p128), [181](#chapter19.xhtml_p181)

*   Fast Fourier Transform (FFT), [343](#chapter27.xhtml_p343)
    *   as a matrix factorization, [348](#chapter27.xhtml_p348)
    *   comparing performance, [350](#chapter27.xhtml_p350)
    *   decimation in time, [344](#chapter27.xhtml_p344)
*   feature detection, [122](#chapter15.xhtml_p122)
*   feature hierarchies, [128](#chapter15.xhtml_p128)
*   filter, [131](#chapter15.xhtml_p131)
*   forward pass, [53](#chapter6.xhtml_p53)
*   Fourier Transform
    *   as a basis transformation, [324](#chapter26.xhtml_p324)
    *   basis vector actions, [325](#chapter26.xhtml_p325)
    *   orthogonality of basis vectors, [326](#chapter26.xhtml_p326)
    *   superposition, [333](#chapter26.xhtml_p333)
    *   varying amplitude, [330](#chapter26.xhtml_p330)
    *   varying frequency, [327](#chapter26.xhtml_p327)
    *   varying phase, [330](#chapter26.xhtml_p330)

*   gradient, [33](#chapter4.xhtml_p33)
*   gradient descent (optimizer), [64](#chapter8.xhtml_p64)

*   installation, [6](#chapter2.xhtml_p6)
*   interval data, [202](#chapter20.xhtml_p202)
*   invariance (translational), [127](#chapter15.xhtml_p127), [181](#chapter19.xhtml_p181)

*   Just-in-Time compilation (JIT), [357](#chapter27.xhtml_p357)

*   kernel, [131](#chapter15.xhtml_p131)

*   L-BFGS (optimizer), [83](#chapter10.xhtml_p83)
*   LAPACK, [284](#chapter24.xhtml_p284)
*   layer, [48](#chapter6.xhtml_p48)
    *   hidden, [49](#chapter6.xhtml_p49)
    *   output, [49](#chapter6.xhtml_p49)
*   layer (terminology), [57](#chapter7.xhtml_p57)
*   learning rate, [66](#chapter8.xhtml_p66)
*   learning rate finder, [160](#chapter17.xhtml_p160)
*   learning rate scheduler, [163](#chapter17.xhtml_p163)
*   loss function, [33](#chapter4.xhtml_p33)
*   loss functions (built into torch), [75](#chapter9.xhtml_p75)

*   matrix
    *   Cholesky decomposition, [289](#chapter24.xhtml_p289)
    *   condition number, [286](#chapter24.xhtml_p286)
    *   conditioning and stability, [299](#chapter24.xhtml_p299)
    *   LU factorization, [292](#chapter24.xhtml_p292)
    *   norm, [287](#chapter24.xhtml_p287)
    *   QR factorization, [293](#chapter24.xhtml_p293)
    *   rank, [284](#chapter24.xhtml_p284)
    *   singular value decomposition, [294](#chapter24.xhtml_p294)
    *   singular values, [287](#chapter24.xhtml_p287)
*   model (terminology), [57](#chapter7.xhtml_p57)
*   module (terminology), [57](#chapter7.xhtml_p57)
*   momentum (optimizer), [68](#chapter8.xhtml_p68)

*   network, [52](#chapter6.xhtml_p52)
*   nonlinearity, [49](#chapter6.xhtml_p49)
*   normal equations, [287](#chapter24.xhtml_p287)

*   one-hot-encoding, [204](#chapter20.xhtml_p204)
*   optimization, [41](#chapter5.xhtml_p41)
*   optimizers, [63](#chapter8.xhtml_p63)
*   ordinal data, [201](#chapter20.xhtml_p201)

*   padding, [131](#chapter15.xhtml_p131)
*   parameters, [53](#chapter6.xhtml_p53)
*   pooling, [128](#chapter15.xhtml_p128)
*   PyTorch, [5](#chapter2.xhtml_p5)

*   recurrence, [220](#chapter21.xhtml_p220)
*   regression, [47](#chapter6.xhtml_p47)
*   RMSProp (optimizer), [71](#chapter8.xhtml_p71)
*   RNN cell, [221](#chapter21.xhtml_p221)

*   spectrogram, [252](#chapter22.xhtml_p252)
    *   complex, [267](#chapter22.xhtml_p267)
    *   Mel scale, [261](#chapter22.xhtml_p261)
*   statefulness (RNN), [220](#chapter21.xhtml_p220)
*   stochastic gradient descent (optimizer), [66](#chapter8.xhtml_p66)

*   stride, [131](#chapter15.xhtml_p131)

*   tensors
    *   broadcasting, [29](#chapter3.xhtml_p29)
    *   create from datasets, [14](#chapter3.xhtml_p14)
    *   create from specifications, [12](#chapter3.xhtml_p12)
    *   create from values, [9](#chapter3.xhtml_p9)
    *   index into, [23](#chapter3.xhtml_p23)
    *   operations on, [19](#chapter3.xhtml_p19)
    *   reshape, [26](#chapter3.xhtml_p26)
    *   slice, [23](#chapter3.xhtml_p23)
*   transfer learning, [164](#chapter17.xhtml_p164)
*   transposed convolution, [187](#chapter19.xhtml_p187)

*   Wavelet Transform
    *   analysis frequency, [364](#chapter28.xhtml_p364)
    *   in the Fourier domain, [371](#chapter28.xhtml_p371)
    *   in the time domain, [366](#chapter28.xhtml_p366)
    *   Morlet wavelet, [362](#chapter28.xhtml_p362)
    *   scale, [364](#chapter28.xhtml_p364)
    *   scaleogram, [375](#chapter28.xhtml_p375)
*   weight, [48](#chapter6.xhtml_p48)
*   weight decay, [153](#chapter16.xhtml_p153)