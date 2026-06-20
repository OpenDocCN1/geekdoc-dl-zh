![](images/cover.jpg)

![image](images/cover.jpg)

# Pythonic AI

*A beginner's guide to building AI applications in Python*

**Arindam Banerjee**

![](images/logo.jpg)

[www.bpbonline.com](https://www.bpbonline.com)

Copyright © 2024 BPB Online

*All rights reserved*. No part of this book may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, without the prior written permission of the publisher, except in the case of brief quotations embedded in critical articles or reviews.

Every effort has been made in the preparation of this book to ensure the accuracy of the information presented. However, the information contained in this book is sold without warranty, either express or implied. Neither the author, nor BPB Online or its dealers and distributors, will be held liable for any damages caused or alleged to have been caused directly or indirectly by this book.

BPB Online has endeavored to provide trademark information about all of the companies and products mentioned in this book by the appropriate use of capitals. However, BPB Online cannot guarantee the accuracy of this information.

First published: 2024

Published by BPB Online

WeWork

119 Marylebone Road

London NW1 5PU

**UK | UAE | INDIA | SINGAPORE**

ISBN 978-93-5551-591-9

[www.bpbonline.com](https://www.bpbonline.com)

# Dedicated to

My pillars, my parents:

Ashim

&

Sipra Banerjee

# About the Author

Arindam Banerjee has been working in software development for more than 13 years, playing central roles as a technical leader and software engineer. He has architected and deployed numerous data-driven AI solutions to cater to both the data and AI requirements of the business and to help organizations succeed in their data endeavors without getting caught up in the hype. Currently, he is a Senior AI consultant at Ernst & Young GDS. He holds a master’s degree in Computer Science and Engineering from Vellore Institute of Technology, Vellore. He successfully got many certifications in AI technologies. Furthermore, the author participates as a speaker at international conferences and writes research papers on AI-related topics. He has filed nine patents till now.

# About the Reviewer

Shreyas Kulkarni, originally from Maharashtra, India, is a passionate tech enthusiast with a wealth of experience in the dynamic field of Data Science. His journey spans a substantial duration, empowering him with extensive knowledge and expertise in addressing intricate data and technology challenges.

His forte is crafting ingenious solutions, drawing from a diverse skill set encompassing exploratory data analysis, model development, innovative experimentation with cutting-edge AI solutions, and managing the entire data lifecycle. Shreyas excels at simplifying intricate tasks, resulting in the efficient automation of complex processes. His expertise in code delivery ensures a seamless project implementation.

In addition to his professional endeavors, Shreyas maintains an engaging personal blog where he shares his insights, knowledge, and progress in data science through reflective writing and tutorials. This platform offers readers a unique perspective on learning data science effectively, making it a valuable resource for those navigating the ever-evolving tech landscape.

Shreyas actively engages with the tech community, generously sharing his knowledge and insights. He is driven by a deep commitment to responsible AI regulation and ethical technology practices, establishing him as a dedicated advocate for impactful and ethical innovation. His unique blend of skills and an unwavering passion for technology positions him as a valuable asset in any endeavor.

# Acknowledgement

Writing a book is a journey that traverses both the realms of creativity and perseverance. This endeavor could not have been accomplished without the support, encouragement, and contributions of many individuals and entities, who have each played a significant role in bringing this work to realization.

First and foremost, I extend my heartfelt gratitude to my family for their unwavering support and encouragement throughout this book's writing. My wife Arismita’s presence motivated and enabled me to thrive and grow more. My son Mimo’s love sustained me throughout the writing process.

I am also grateful to BPB Publications for their guidance and expertise in bringing this book to fruition. I extend my appreciation to the dedicated reviewers, technical experts, and editors who contributed their time and expertise to reviewing and revising the manuscript. Your meticulous attention to detail and thoughtful suggestions have played a crucial role in refining the content and ensuring its quality.

I would also like to acknowledge the valuable contributions of my colleagues and co-workers during many years working in the tech industry, who have taught me so much and provided valuable feedback on my work.

Finally, I want to express my profound appreciation to the readers of this book. Your curiosity and engagement drive the pursuit of knowledge and the sharing of ideas, and it is for you that this work was undertaken.

# Preface

In an era defined by data-driven innovation and transformative technologies, Artificial Intelligence (AI) holds unprecedented promise. This book is your key to unlocking that promise, catering specifically to those who are new to both Python and the realm of AI.

Imagine being able to harness the potential of AI right from the foundational level without prior experience. Whether you are a student eager to explore the cutting-edge field of AI, a professional venturing into new territories, or an enthusiast with a curiosity for what lies beyond the horizon – this book is crafted for you.

Our journey together will be dynamic and enriching. From the basics of Python programming to crafting intricate AI solutions for computer visions and natural language processing, this hands-on guide will accompany you every step. We understand that venturing into Python and AI simultaneously can be daunting, so we have meticulously structured the content to ease your transition into this exciting realm.

As we delve into the chapters, you will witness how Python, a language known for its simplicity and versatility, blends seamlessly with AI, a technology that is shaping industries and redefining possibilities. Throughout the book, you will learn about the key features of convolutional neural networks, sequence models, attention-based models, transformers, generative adversarial networks, and so on, and how to use them to build enterprise applications that are efficient, robust, and easy to maintain. You will also learn about best practices and will be provided with numerous practical examples to help you understand the concepts. The book does not assume any prior knowledge; instead, it empowers you with a clear understanding of foundational concepts, building your confidence to create AI applications with Python.

We are excited to introduce you to the captivating world of AI, from understanding the fundamental concepts to embarking on hands-on projects that illustrate real-world applications. Along the way, you will develop the technical skills to architect and deploy AI solutions and cultivate a mindset that thrives on problem-solving and innovation.

This book is a transformative journey that equips you with the tools to shape the future. So, brace yourself to embark on this adventure, where curiosity meets capability and Python meets AI.

Get ready to witness the fusion of two powerful forces – Python and AI – and to emerge as a creator, an innovator, and a trailblazer in the realm of technology. Let us dive in and unleash the potential of Pythonic AI together!

[Chapter 1: Python Kickstart: Concepts, Libraries, and Coding](#chap01.xhtml_c01) – It covers the basics of Python, its data structures, and object-oriented design. The chapter explains popular Python libraries, such as NumPy, Pandas, Matplotlib, etc., through examples so that the reader can grasp the following chapters easily. These libraries are widely used in AI and Machine Learning applications and profoundly applied in the subsequent chapters along with TensorFlow 2\.

[Chapter 2: Setting up AI Lab](#chap02.xhtml_c02) – This chapter starts by introducing Google Colab, a valuable platform for Python coding that allows users to harness the cloud's capabilities and leverage GPUs without the need for dedicated infrastructure. Simultaneously, this chapter provides step-by-step guidance on establishing a local Anaconda environment, ensuring flexibility in your coding environment. It also explains the potential of Google Colab by teaching you how to seamlessly integrate it with your Google Drive and GitHub repositories, streamlining your workflow.

[Chapter 3: Design My First Neural Network Model](#chap03.xhtml_c03) – focuses on harnessing the power of TensorFlow 2 APIs to craft deep learning models from the ground up, demonstrating the art of saving and loading TensorFlow models, and harnessing the visualization prowess of TensorBoard. This chapter unravels the fundamental concepts of Artificial Neural Networks (ANNs) and explores creating ANN models in TensorFlow 2 and Keras API, training, fine-tuning the architecture for optimal performance, and evaluating the models.

[Chapter 4: Explore Designing CNN with TensorFlow](#chap04.xhtml_c04) – allows the reader to learn the captivating world of image classification, a prominent application of AI. This chapter covers the intricate workings of Convolutional Neural Networks (CNNs) with hands-on experience in constructing CNN models using TensorFlow 2\. It explores implementing diverse CNN architectures and harnessing the power of pre-trained CNN models.

[Chapter 5: Develop CNN-based Image Classifier Apps](#chap05.xhtml_c05) – It covers a hands-on journey to construct end-to-end Convolutional Neural Network (CNN) applications. This chapter focuses on crafting an artificial intelligence application capable of accurately identifying images using the CIFAR-10 dataset for training purposes. It explores both building a CNN model from scratch and leveraging pre-trained models for image classification.

[Chapter 6: Train and Deploy Object Detection Models](#chap06.xhtml_c06) – It shows the pivotal realm of object detection, a fundamental task in the field of artificial intelligence. The chapter establishes a solid foundation in the basics of object detection, providing the intuitive understanding necessary to grasp its intricacies. It also explores the inner workings and differences between popular object detection algorithms such as SSD, RCNN, and YOLO. The chapter guides you through the implementation of object detection using pre-trained models within the TensorFlow API.

[Chapter 7: Create a Text and Image Reader](#chap07.xhtml_c07) – It explains AI-powered text recognition or image-to-text applications. The chapter starts with a hands-on guide to utilizing Tesseract for Optical Character Recognition (OCR) applications and equips you with the knowledge and skills to build your own text-reading application. Moving forward, it ventures into the realm of deep learning, harnessing the power of TensorFlow 2 to create cutting-edge image-to-text applications.

[Chapter 8: Explore NLP for Advanced Text Analysis](#chap08.xhtml_c08) – It begins the journey into the fascinating world of Natural Language Processing (NLP), a vital application of AI. This chapter navigates through the practical use of widely used Python libraries like Spacy and NLTK, empowering you to process raw, unstructured text with ease. Furthermore, it unlocks the power of word embeddings, demystifying the concept using GloVe to represent words as vectors. It introduces Word2Vec and guides you through the implementation in TensorFlow.

[Chapter 9: Up and Running with Sequence Models](#chap09.xhtml_c09) – It embarks on a journey through the intricacies of Recurrent Neural Networks (RNNs), Bi-directional RNNs, Long Short-Term Memory (LSTM) models, and Gated Recurrent Units (GRUs) using the TensorFlow 2 framework. This chapter also introduces language modeling and guides you through the implementation.

[Chapter 10: Using Sequence Models for Automated Text Classification](#chap10.xhtml_c10) – It explores how sequence models, specifically LSTM (Long Short-Term Memory) networks, can be harnessed to create a powerful AI application for automatic text classification. This chapter covers understanding the data, performing essential data cleaning and preprocessing, and crafting it into a format suitable for classification. Through hands-on experience, it explains building and training an LSTM model using TensorFlow 2, and alongside, also explores the implementation of a 1-dimensional CNN (Convolutional Neural Network) model.

[Chapter 11: Create Attention and Transformer Models](#chap11.xhtml_c11) – It introduces Attention models, a pivotal concept in the realm of natural language processing (NLP). This chapter navigates through various facets of Attention techniques, including self-attention, bi-directional, and multi-head attention, illuminating their unique roles and building a custom Attention layer in TensorFlow 2. It then unravels the transformative potential of the Transformer network, which leverages Attention to turbocharge the training speed of models. It demystifies the deployment of pre-trained Transformer models in TensorFlow 2 for NLP tasks, offering practical insights into their implementation.

[Chapter 12: Generating Captions for Images](#chap12.xhtml_c12) – It explores the image-to-text AI system to automatically generate descriptive and contextually relevant captions for given input images. This chapter builds the image captioning model consisting of the encoder, sequence decoder, attention, and caption generator components.

[Chapter 13: Learn to Build GAN Models](#chap13.xhtml_c13) – It covers the fascinating world of generative modeling, providing a concise overview of both Discriminative and Generative models. This chapter introduces the Variational Encoder, a key concept in the realm of generative models. It also explains the construction of a powerful Generative Adversarial Network (GAN) model using Tensorflow 2.

[Chapter 14: Generate Artificial Faces Using GAN](#chap14.xhtml_c14) – It covers the conditional Generative Adversarial Networks (cGANs) and their extraordinary ability to generate synthetic face images belonging to specific age categories. This chapter unveils the architecture of the conditional GAN and develops the model using TensorFlow 2 API.

Code Bundle and Coloured Images

Please follow the link to download the

Code Bundle and the Coloured Images of the book:

[https://rebrand.ly/a3iau6c](https://rebrand.ly/a3iau6c)

The code bundle for the book is also hosted on GitHub at [https://github.com/bpbpublications/Pythonic-AI](https://github.com/bpbpublications/Pythonic-AI). In case there’s an update to the code, it will be updated on the existing GitHub repository.

We have code bundles from our rich catalogue of books and videos available at [https://github.com/bpbpublications](https://github.com/bpbpublications). Check them out!

Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

[errata@bpbonline.com](mailto:errata@bpbonline.com)

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

Did you know that BPB offers eBook versions of every book published, with PDF and ePub files available? You can upgrade to the eBook version at [www.bpbonline.com](https://www.bpbonline.com) and as a print book customer, you are entitled to a discount on the eBook copy. Get in touch with us at :

[business@bpbonline.com](mailto:business@bpbonline.com) for more details.

At [www.bpbonline.com](https://www.bpbonline.com), you can also read a collection of free technical articles, sign up for a range of free newsletters, and receive exclusive discounts and offers on BPB books and eBooks.

Piracy

If you come across any illegal copies of our works in any form on the internet, we would be grateful if you would provide us with the location address or website name. Please contact us at [business@bpbonline.com](mailto:business@bpbonline.com)  with a link to the material.

If you are interested in becoming an author

If there is a topic that you have expertise in, and you are interested in either writing or contributing to a book, please visit [www.bpbonline.com](https://www.bpbonline.com). We have worked with thousands of developers and tech professionals, just like you, to help them share their insights with the global tech community. You can make a general application, apply for a specific hot topic that we are recruiting an author for, or submit your own idea.

Reviews

Please leave a review. Once you have read and used this book, why not leave a review on the site that you purchased it from? Potential readers can then see and use your unbiased opinion to make purchase decisions. We at BPB can understand what you think about our products, and our authors can see your feedback on their book. Thank you!

For more information about BPB, please visit [www.bpbonline.com](https://www.bpbonline.com).

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# Table of Contents

[1\. Python Kickstart: Concepts, Libraries, and Coding](#chap01.xhtml_c01)

[Introduction](#chap01.xhtml_h01)

[Structure](#chap01.xhtml_h02)

[Objectives](#chap01.xhtml_h03)

[Introduction to Python](#chap01.xhtml_h04)

[Using Colab](#chap01.xhtml_s01)

[Python variables](#chap01.xhtml_s02)

[Indentation](#chap01.xhtml_s03)

[Python operators](#chap01.xhtml_s04)

[Arithmetic operators](#chap01.xhtml_a01)

[Comparison operators](#chap01.xhtml_a02)

[Logical operators](#chap01.xhtml_a03)

[Identity operators](#chap01.xhtml_a04)

[Membership operators](#chap01.xhtml_a05)

[Python conditional statements](#chap01.xhtml_s05)

[Python loops](#chap01.xhtml_s06)

[Basic Python data structures](#chap01.xhtml_h05)

[List](#chap01.xhtml_s07)

[Tuple](#chap01.xhtml_s08)

[Dictionary](#chap01.xhtml_s09)

[Set](#chap01.xhtml_s10)

[Revisiting string](#chap01.xhtml_s11)

[Python functions](#chap01.xhtml_s12)

[Object-oriented design in Python](#chap01.xhtml_h06)

[Class inheritance](#chap01.xhtml_s13)

[NumPy](#chap01.xhtml_h07)

[Reshaping arrays](#chap01.xhtml_s14)

[Transposing arrays](#chap01.xhtml_s15)

[Vectorization](#chap01.xhtml_s16)

[Matrix multiplications](#chap01.xhtml_s17)

[Number generations](#chap01.xhtml_s18)

[Matplotlib](#chap01.xhtml_h08)

[Conclusion](#chap01.xhtml_h09)

[Points to remember](#chap01.xhtml_h10)

[References](#chap01.xhtml_h11)

[2\. Setting up AI Lab](#chap02.xhtml_c02)

[Introduction](#chap02.xhtml_h12)

[Structure](#chap02.xhtml_h13)

[Objectives](#chap02.xhtml_h14)

[Local environment or Cloud](#chap02.xhtml_h15)

[Setting up a local lab environment](#chap02.xhtml_h16)

[Google Colab](#chap02.xhtml_h17)

[Utilizing the power of GPU](#chap02.xhtml_h18)

[Mounting Google Drive](#chap02.xhtml_h19)

[Using Google Colab with GitHub](#chap02.xhtml_h20)

[Conclusion](#chap02.xhtml_h21)

[Points to remember](#chap02.xhtml_h22)

[References](#chap02.xhtml_h23)

[3\. Design My First Neural Network Model](#chap03.xhtml_c03)

[Introduction](#chap03.xhtml_h24)

[Structure](#chap03.xhtml_h25)

[Objectives](#chap03.xhtml_h26)

[Basics of ANN](#chap03.xhtml_h27)

[The intuition behind the ANN](#chap03.xhtml_s19)

[Activation function](#chap03.xhtml_s20)

[Deep neural network](#chap03.xhtml_s21)

[Backpropagation](#chap03.xhtml_s22)

[Loss function](#chap03.xhtml_s23)

[Optimizer](#chap03.xhtml_s24)

[TensorFlow and Keras](#chap03.xhtml_h28)

[Build our first ANN model](#chap03.xhtml_h29)

[Image pre-processing](#chap03.xhtml_s25)

[Building the model](#chap03.xhtml_s26)

[First approach: Using sequential API](#chap03.xhtml_a06)

[Second approach: Using functional API](#chap03.xhtml_a07)

[Third approach: Using model subclassing](#chap03.xhtml_a08)

[Train and evaluate the ANN model](#chap03.xhtml_h30)

[Compile the model](#chap03.xhtml_s27)

[Fit the model](#chap03.xhtml_s28)

[Evaluate the model](#chap03.xhtml_s29)

[Plotting the loss and metrics values](#chap03.xhtml_s30)

[TensorBoard: TensorFlow’s visualization toolkit](#chap03.xhtml_h31)

[Hyperparameter tuning](#chap03.xhtml_h32)

[Saving and loading TensorFlow models](#chap03.xhtml_h33)

[Saving and loading a model during training](#chap03.xhtml_s31)

[Saving and loading a model after training](#chap03.xhtml_s32)

[Conclusion](#chap03.xhtml_h34)

[Points to remember](#chap03.xhtml_h35)

[References](#chap03.xhtml_h36)

[4\. Explore Designing CNN with TensorFlow](#chap04.xhtml_c04)

[Introduction](#chap04.xhtml_h37)

[Structure](#chap04.xhtml_h38)

[Objectives](#chap04.xhtml_h39)

[Introduction to convolutional neural network](#chap04.xhtml_h40)

[The intuition behind the CNN](#chap04.xhtml_s33)

[CNN architecture](#chap04.xhtml_h41)

[The convolution layer](#chap04.xhtml_s34)

[Filter or kernel](#chap04.xhtml_a09)

[Padding](#chap04.xhtml_a10)

[Striding](#chap04.xhtml_a11)

[The ReLu layer](#chap04.xhtml_s35)

[The pooling layer](#chap04.xhtml_s36)

[The fully connected layer](#chap04.xhtml_s37)

[Generalization techniques](#chap04.xhtml_h42)

[Handling overfitting](#chap04.xhtml_s38)

[Redefining the model’s architecture](#chap04.xhtml_a12)

[Regularizations](#chap04.xhtml_a13)

[Dropout](#chap04.xhtml_a14)

[Data augmentation](#chap04.xhtml_a15)

[Batch normalization](#chap04.xhtml_a16)

[Handling underfitting](#chap04.xhtml_s39)

[Building with TensorFlow](#chap04.xhtml_h43)

[TensorFlow dataset](#chap04.xhtml_s40)

[Utilizing the GPU](#chap04.xhtml_s41)

[Utilizing the TPU](#chap04.xhtml_s42)

[Standard CNN architectures](#chap04.xhtml_h44)

[LeNet](#chap04.xhtml_s43)

[AlexNet](#chap04.xhtml_s44)

[VGGNet](#chap04.xhtml_s45)

[ResNet](#chap04.xhtml_s46)

[Inception network](#chap04.xhtml_s47)

[Conclusion](#chap04.xhtml_h45)

[Points to remember](#chap04.xhtml_h46)

[References](#chap04.xhtml_h47)

[5\. Develop CNN-based Image Classifier Apps](#chap05.xhtml_c05)

[Introduction](#chap05.xhtml_h48)

[Structure](#chap05.xhtml_h49)

[Objectives](#chap05.xhtml_h50)

[Introduction to image classification](#chap05.xhtml_h51)

[Understanding the data](#chap05.xhtml_h52)

[Data loading and pre-processing](#chap05.xhtml_h53)

[Creating, training, and evaluating the CNN models](#chap05.xhtml_h54)

[Reducing overfitting](#chap05.xhtml_s48)

[Dropout](#chap05.xhtml_a17)

[Regularization](#chap05.xhtml_a18)

[Image classification using pre-trained models](#chap05.xhtml_h55)

[VGG16 pre-trained model](#chap05.xhtml_s49)

[ResNet50 pre-trained model](#chap05.xhtml_s50)

[Use your custom image to classify](#chap05.xhtml_h56)

[Conclusion](#chap05.xhtml_h57)

[Points to remember](#chap05.xhtml_h58)

[References](#chap05.xhtml_h59)

[6\. Train and Deploy Object Detection Models](#chap06.xhtml_c06)

[Introduction](#chap06.xhtml_h60)

[Structure](#chap06.xhtml_h61)

[Objectives](#chap06.xhtml_h62)

[Object detection - intuition](#chap06.xhtml_h63)

[Basics of object detection](#chap06.xhtml_h64)

[Loss functions in object detection tasks](#chap06.xhtml_s51)

[Evaluation metrics](#chap06.xhtml_s52)

[Average precision](#chap06.xhtml_a19)

[Mean average precision](#chap06.xhtml_a20)

[Precision and recall](#chap06.xhtml_a21)

[F1 score](#chap06.xhtml_a22)

[Precision-recall curve](#chap06.xhtml_a23)

[Receiver operating characteristic curve](#chap06.xhtml_a24)

[Non-maximum suppression](#chap06.xhtml_s53)

[Anchor boxes](#chap06.xhtml_s54)

[Feature pyramid network](#chap06.xhtml_s55)

[Understanding object detection models](#chap06.xhtml_h65)

[Single-shot multibox detector](#chap06.xhtml_s56)

[Using SSD models](#chap06.xhtml_s57)

[Region-based convolutional neural networks](#chap06.xhtml_h66)

[Using R-CNN models](#chap06.xhtml_s58)

[You only look once](#chap06.xhtml_s59)

[Using YOLO models](#chap06.xhtml_s60)

[Conclusion](#chap06.xhtml_h67)

[Points to remember](#chap06.xhtml_h68)

[References](#chap06.xhtml_h69)

[7\. Create a Text and Image Reader](#chap07.xhtml_c07)

[Introduction](#chap07.xhtml_h70)

[Structure](#chap07.xhtml_h71)

[Objectives](#chap07.xhtml_h72)

[Image-to-text intuition](#chap07.xhtml_h73)

[Understanding OCR](#chap07.xhtml_h74)

[Applications](#chap07.xhtml_h75)

[Building OCR application using Tesseract](#chap07.xhtml_h76)

[Building image-to-text applications using TensorFlow 2](#chap07.xhtml_h77)

[Conclusion](#chap07.xhtml_h78)

[Points to remember](#chap07.xhtml_h79)

[References](#chap07.xhtml_h80)

[8\. Explore NLP for Advanced Text Analysis](#chap08.xhtml_c08)

[Introduction](#chap08.xhtml_h81)

[Structure](#chap08.xhtml_h82)

[Objectives](#chap08.xhtml_h83)

[Introduction to natural language processing](#chap08.xhtml_h84)

[Using NLTK for NLP](#chap08.xhtml_h85)

[Tokenization](#chap08.xhtml_s61)

[Stopwords removal](#chap08.xhtml_s62)

[Stemming](#chap08.xhtml_s63)

[Lemmatization](#chap08.xhtml_s64)

[Part-of-Speech tagging](#chap08.xhtml_s65)

[Using spaCy for NLP](#chap08.xhtml_h86)

[Tokenization](#chap08.xhtml_s66)

[Part-of-speech tagging](#chap08.xhtml_s67)

[Named entity recognition](#chap08.xhtml_s68)

[Dependency parsing](#chap08.xhtml_s69)

[Lemmatization](#chap08.xhtml_s70)

[Similarity](#chap08.xhtml_s71)

[Word embeddings](#chap08.xhtml_h87)

[Embeddings in TensorFlow](#chap08.xhtml_h88)

[Embeddings using GloVe](#chap08.xhtml_h89)

[Conclusion](#chap08.xhtml_h90)

[Points to remember](#chap08.xhtml_h91)

[References](#chap08.xhtml_h92)

[9\. Up and Running with Sequence Models](#chap09.xhtml_c09)

[Introduction](#chap09.xhtml_h93)

[Structure](#chap09.xhtml_h94)

[Objectives](#chap09.xhtml_h95)

[Introduction to sequence models](#chap09.xhtml_h96)

[Build a recurrent neural network model](#chap09.xhtml_h97)

[Basics of RNN models](#chap09.xhtml_s72)

[Different RNN architectures](#chap09.xhtml_s73)

[Building RNN with TensorFlow](#chap09.xhtml_s74)

[Build a long short-term memory model](#chap09.xhtml_h98)

[Basics of LSTM models](#chap09.xhtml_s75)

[Building LSTM with TensorFlow](#chap09.xhtml_s76)

[Build a gated recurrent unit model](#chap09.xhtml_h99)

[Bidirectional RNN](#chap09.xhtml_h100)

[Language model and sequence generation](#chap09.xhtml_h101)

[Conclusion](#chap09.xhtml_h102)

[Points to remember](#chap09.xhtml_h103)

[References](#chap09.xhtml_h104)

[10\. Using Sequence Models for Automated Text Classification](#chap10.xhtml_c10)

[Introduction](#chap10.xhtml_h105)

[Structure](#chap10.xhtml_h106)

[Objectives](#chap10.xhtml_h107)

[Introduction to text classification](#chap10.xhtml_h108)

[Understanding data](#chap10.xhtml_h109)

[Downloading the dataset](#chap10.xhtml_s77)

[Data manipulation with Python Pandas](#chap10.xhtml_s78)

[Data cleaning and preprocessing](#chap10.xhtml_h110)

[Build and train sequence models](#chap10.xhtml_h111)

[LSTM model](#chap10.xhtml_s79)

[Bidirectional GRU model](#chap10.xhtml_s80)

[Using pre-trained word embeddings](#chap10.xhtml_s81)

[Using GloVe word embeddings](#chap10.xhtml_s82)

[Build and train a 1-dimensional CNN model](#chap10.xhtml_h112)

[Conclusion](#chap10.xhtml_h113)

[Points to remember](#chap10.xhtml_h114)

[References](#chap10.xhtml_h115)

[11\. Create Attention and Transformer Models](#chap11.xhtml_c11)

[Introduction](#chap11.xhtml_h116)

[Structure](#chap11.xhtml_h117)

[Objectives](#chap11.xhtml_h118)

[Attention in RNN](#chap11.xhtml_h119)

[The transformer architecture](#chap11.xhtml_h120)

[The query, key, and value vectors](#chap11.xhtml_s83)

[Self-attention mechanism](#chap11.xhtml_s84)

[Encoder and decoder](#chap11.xhtml_s85)

[Multi-headed attention](#chap11.xhtml_s86)

[Bidirectional encoder representations from transformers](#chap11.xhtml_h121)

[Implementing an attention layer](#chap11.xhtml_h122)

[Using TensorFlow’s attention layer](#chap11.xhtml_s87)

[Using a custom attention layer](#chap11.xhtml_s88)

[Implementing a transformer block](#chap11.xhtml_h123)

[Using layers from TensorFlow official models](#chap11.xhtml_s89)

[Creating a custom transformer layer](#chap11.xhtml_s90)

[Using pre-trained transformers](#chap11.xhtml_s91)

[Generative pre-trained transformers](#chap11.xhtml_h124)

[Using GPT models from Hugging Face](#chap11.xhtml_s92)

[Using GPT models from OpenAI](#chap11.xhtml_s93)

[Conclusion](#chap11.xhtml_h125)

[Points to remember](#chap11.xhtml_h126)

[References](#chap11.xhtml_h127)

[12\. Generating Captions for Images](#chap12.xhtml_c12)

[Introduction](#chap12.xhtml_h128)

[Structure](#chap12.xhtml_h129)

[Objectives](#chap12.xhtml_h130)

[Methodology and approach](#chap12.xhtml_h131)

[Understanding the data](#chap12.xhtml_h132)

[Preparing the data](#chap12.xhtml_h133)

[Building the model for image processing](#chap12.xhtml_s94)

[Building the model for captioning](#chap12.xhtml_s95)

[Train and evaluate the caption-generating model](#chap12.xhtml_h134)

[Creating an LSTM-based model](#chap12.xhtml_s96)

[Creating an attention-based model](#chap12.xhtml_s97)

[Creating a transformer-based model](#chap12.xhtml_s98)

[Using pre-trained captioning models from Hugging Face](#chap12.xhtml_h135)

[Conclusion](#chap12.xhtml_h136)

[Points to remember](#chap12.xhtml_h137)

[References](#chap12.xhtml_h138)

[13\. Learn to Build GAN Models](#chap13.xhtml_c13)

[Introduction](#chap13.xhtml_h139)

[Structure](#chap13.xhtml_h140)

[Objectives](#chap13.xhtml_h141)

[Generative models](#chap13.xhtml_h142)

[Understanding GANs: An overview](#chap13.xhtml_h143)

[The GAN architecture: Generator and discriminator](#chap13.xhtml_s99)

[Generator](#chap13.xhtml_a25)

[Discriminator](#chap13.xhtml_a26)

[Training GANs: Adversarial learning](#chap13.xhtml_s100)

[Building a GAN model](#chap13.xhtml_h144)

[Variational autoencoder](#chap13.xhtml_h145)

[Architecture](#chap13.xhtml_s101)

[Training a variational autoencoder](#chap13.xhtml_s102)

[Building a variational autoencoder model](#chap13.xhtml_h146)

[Conclusion](#chap13.xhtml_h147)

[Points to remember](#chap13.xhtml_h148)

[References](#chap13.xhtml_h149)

[14\. Generate Artificial Faces Using GAN](#chap14.xhtml_c14)

[Introduction](#chap14.xhtml_h150)

[Structure](#chap14.xhtml_h151)

[Objectives](#chap14.xhtml_h152)

[Conditional generative adversarial networks](#chap14.xhtml_h153)

[Architecture and training of cGANs](#chap14.xhtml_h154)

[Applications of cGANs](#chap14.xhtml_h155)

[Understanding the data](#chap14.xhtml_h156)

[Preprocessing metadata](#chap14.xhtml_s103)

[Building the model](#chap14.xhtml_h157)

[Discriminator](#chap14.xhtml_s104)

[Generator](#chap14.xhtml_s105)

[The final cGAN model](#chap14.xhtml_s106)

[Loading dataset](#chap14.xhtml_s107)

[Creating latent points and fake data](#chap14.xhtml_s108)

[Training the cGAN model](#chap14.xhtml_h158)

[Generate and plot the output](#chap14.xhtml_h159)

[Conclusion](#chap14.xhtml_h160)

[Points to remember](#chap14.xhtml_h161)

[References](#chap14.xhtml_h162)

[Index](#index.xhtml_c15)

# [Chapter 1
Python Kickstart: Concepts, Libraries, and Coding](#toc.xhtml_zc01)

## [Introduction](#toc.xhtml_zh01)

Python is crucial for developing AI applications due to its extensive libraries and frameworks. We need to have some basic knowledge of Python to get the best out of this book. This chapter will cover the basics of Python and popular libraries widely used in AI applications through examples. Throughout this chapter, we will use Google Colab notebook for Python coding so that examples can be run on the cloud without having our infrastructure. We will also cover popular Python libraries like NumPy and Matplotlib that will be heavily used in the subsequent chapters, along with TensorFlow.

## [Structure](#toc.xhtml_zh02)

In this chapter, we will cover the following topics:

*   Introduction to Python
*   Basic Python data structures
*   Object-oriented design in Python
*   NumPy
*   Matplotlib

## [Objectives](#toc.xhtml_zh03)

By the end of this chapter, we will be able to understand how to write code in Python programming language. We will have a good idea of Python data structures and object-oriented programming in Python. This chapter also covers the hands-on implementation of important Python libraries such as NumPy and Matplotlib.

## [Introduction to Python](#toc.xhtml_zh04)

We will have a crash course on Python programming through this chapter. Artificial Intelligence (AI) technology enables computers to have the intelligence to perform human-level jobs efficiently. We know that computers can perform jobs faster than humans, and we need a language to communicate instructions about these jobs to computers. Programming language serves the purpose of communication language. We write the logic of the intended task to be performed in a human-readable code, and the programming language converts it into binary (0s and 1s) that computers understand. Some commonly used programming languages are Python, Java, C, C++, Javascript, R, Ruby, PHP, and so on.

Python is a general-purpose programming language, and it is used for a variety of applications such as machine learning, web development, game development, general software development, and so on. Python is a free, open-source programming language, and its open-source code is available online. It is a high-level programming language that provides strong abstraction from low-level computing details.

Python is an independent platform and is accepted and executable in all major operating systems. Python’s core philosophy is to increase the readability of the code by using proper whitespaces called indentation. It is widely popular in developing AI applications because of the presence of its powerful libraries that support data manipulation and numerical computing in a scalable manner. Let us start learning Python before we jump into developing real-life AI applications.

### [Using Colab](#toc.xhtml_zs01)

We will use Google Colab for writing and executing Python code in this chapter. In Chapter 2, Setting up AI Lab, we will learn about Google Colab in detail. Hence, if you need help understanding Colab right now, there is no need to worry. We will get it covered in the upcoming chapters.

Colaboratory, or Colab, was developed by the Google research team that enables anyone to write and execute Python code from the browser without any local setup. The Colab setup is hosted in the cloud and is available as a free service. As of now, we need to open our computer’s browser and go to https://colab.research.google.com/. We will see the following page:

![](images/Figure_1.1.png)

Figure 1.1: Colab welcome page

Once the Google Colab page is opened, we will go to the File option towards the top-left corner and click New Notebook from the dropdown (as shown with the red arrow). Google Colab needs to be logged in using a Google account. If we are already logged in to our Google account in the browser, clicking on New notebook will open a new Colab Notebook. We need to sign in to our Google account, and a new notebook will open like the following figure:

![](images/Figure_1.2.png)

Figure 1.2: Create a new notebook

As shown in the following figure, we will see the cursor blinking on the panel in the opened notebook. This is called a code cell, where we will write the code. On executing the code, if there is any output, it will appear following the code cell. Now, let us start coding Python in the Colab Notebook, as shown in Figure 1.3:

![](images/Figure_1.3.png)

Figure 1.3: Code cell in Colab notebook

### [Python variables](#toc.xhtml_zs02)

In a programming language, we need variables to store values. These values can be changed depending on the logic or instructions passed to the program. Unlike Java, C/C++, etc., we do not need to mention the variable type (such as integer, float, string, etc.) in Python. The variable type is automatically created when we assign the value to the variable. First, we create variables and print their values using Python’s print() function. Refer to the following figure:

![](images/Figure_1.4.png)

Figure 1.4: Variables

The variable a is an integer, pi is a float, and st is a string. We write the code in the notebook’s code cell and press Shift+Enter on the keyboard. That will execute the cell, and the output will appear. Once the output appears, another new code cell is created, and the cursor starts blinking inside it to accept the next set of codes. Executing the cell may take some time. The number [1] written at the top left corner in Figure 1.4 is the execution number and may not match yours.

While coding with any language, commenting is very important. Commenting increases readability and helps in testing the code. In Python, a single-line comment is created by adding a # sign before any line in the code. We can add triple double quotes (""") and keep multi-line comments inside it. The commented part of the code stays in the code but is not executed by the Python interpreter, as shown in Figure 1.5:

![](images/Figure_1.5.png)

Figure 1.5: Comments in Python

| Note: Python does not allow starting any variable name with a number, and the name can contain only alpha-numeric characters and underscores. |

| Tip: The best practice in writing code is to create self-descriptive names for the variables. For example, if we want to create a variable to store temperature data, try to avoid creating it as “t” and instead use “temperature” as the variable name. |

Python provides built-in data types for storing numerical values: int, float, and complex.

The int-type variables store integer numbers, the float-type variables store floating-point numbers, and complex-type variables store complex numbers. We can check the variable type using the type() function of Python. A string variable in Python is used to store text data. It can be created by assigning the value to the variable using single or double quotes, as shown in Figure 1.6:

![](images/Figure_1.6.png)

Figure 1.6: The type() function

Python supports working with Boolean-type variables. The Boolean variables can store only two possible values that are True and False, as shown in Figure 1.7:

![](images/Figure_1.7.png)

Figure 1.7: The Boolean variables

We can also exclusively define the variable type by using the related function. This process is called casting, as shown in Figure 1.8:

![](images/Figure_1.8.png)

Figure 1.8: Casting

| Note: Python variables are case-sensitive. Once a variable is created, we cannot change the case in any part of the name of that variable. |

### [Indentation](#toc.xhtml_zs03)

Indentation (the white space at the beginning of a line) is crucial in writing Python code. Coding readability by indentation is the core Python philosophy. The indentation is used to define the scope of a block of code in Python, and if not properly given, the code will either run the wrong logic or will not run at all.

### [Python operators](#toc.xhtml_zs04)

Python operators are different symbols and keywords used to perform some operation on the given variables or values. An operator either changes the value of the given variable or produces a new result. Let us see some of the operators used in Python.

#### [Arithmetic operators](#toc.xhtml_za01)

Arithmetic operators are the symbols that can perform different arithmetic operations on the given variables or values. The symbols are self-explanatory. Following, we will perform some common arithmetic operations with the Python arithmetic operators, as shown in the following figure:

![](images/Figure_1.9.png)

Figure 1.9: Arithmetic operators

#### [Comparison operators](#toc.xhtml_za02)

We use the comparison operators to compare two values. These are the mathematical symbols used for comparison, as shown in the following figure:

![](images/Figure_1.10.png)

Figure 1.10: Comparison operators

#### [Logical operators](#toc.xhtml_za03)

There are three logical operators in Python such as and, or, and not. They combine two conditional statements. Logical and is true if both the statements are true; otherwise, it is false. Logical or is true if either of the statements is true; otherwise, false. Logical not is true if the given statement is false, otherwise true, as shown in the following figure:

![](images/Figure_1.11.png)

Figure 1.11: Logical operators

#### [Identity operators](#toc.xhtml_za04)

There are two identity operators in Python such as is and is not. These are used to check if two objects are the same (with the same memory locations) or not, as shown in the following figure:

![](images/Figure_1.12.png)

Figure 1.12: Identity operators

#### [Membership operators](#toc.xhtml_za05)

These are used to verify if the given value or variable belongs to a given sequence. In Python, the sequence is represented as a list, tuple, dictionary, set, and so on. We will know more about these in the next section. A string can also be considered as a sequence of characters, and membership operators can be applied to it, as shown in the following figure:

![](images/Figure_1.13.png)

Figure 1.13: Membership operators

### [Python conditional statements](#toc.xhtml_zs05)

When we try to write logic in Python, we often need to handle decisions by evaluating the given conditions. The conditional statements in Python are used to evaluate the conditions and to route the program’s flow accordingly to the correct direction. Keywords used for conditional statements are if, elif, and else.

The if statement in Python is used with an expression that evaluates the given condition. Inside the if block, other statements are written to be executed.

The elif statement is the short form of else if. An elif statement is always preceded by an if statement. If the condition written after the if keyword is not met, then the program’s flow goes inside the elif block and evaluates the condition given. Remember, an elif block always comes with an expression to evaluate a given condition.

The else keyword does not come with any condition to evaluate. If any of the preceding conditions are not met, the program’s flow goes inside the else block. In this example, we can see that b is greater than a. Hence, only the print statement inside the elif block is executed.

These conditional blocks can be nested too. That means there can be one conditional block inside another, and so on.

Refer to Figure 1.14:

![](images/Figure_1.14.png)

Figure 1.14: Conditional block

### [Python loops](#toc.xhtml_zs06)

The loops are used to perform repetitive operations or iterations. Python provides two loop commands: while and for.

The while loop evaluates a condition and keeps on iterating the statements written inside the while block as long as the condition is true. Here, in this example, we initiated the variable i with the value 0. The while loop evaluates if i is less than 5 or not. Inside the loop, we are printing the current value of i and incrementing its value by one. After running 5 times, the value of i becomes 5\. So, the while condition (the value of i is less than 5) fails, and the loop stops iterating further, as shown in the following figure:

![](images/Figure_1.15.png)

Figure 1.15: While loop

The for loop is mostly used in iterating through a sequence. In Python, the sequence is expressed as a list, tuple, dictionary, string (sequence of characters), and so on. In the given example, we are iterating through a list called nums using a for loop. We will know more about the sequence in the next section. Like conditional blocks, loops can be nested too, as shown in the following Figure 1.16:

![](images/Figure_1.16.png)

Figure 1.16: For loop

The break statement in Python is used inside a loop to come out of the loop if a given condition is met. The loop does not iterate through all the items if the break condition is met early. The continue statement in Python is used to skip the following statements written inside the loop block and continue from the next iteration. Refer to the following figure:

![](images/Figure_1.17.png)

Figure 1.17: break and continue

In the first example of Figure 1.17, we are iterating through a string variable called msg and prints every character. The break statement is used when the character o is reached. Hence, only h, e, l, and l are printed, and the loop stops from iterating further. So, the character o is not printed.

In the second example of Figure 1.17, we are iterating the same way, but the continue statement is used when the character e is reached. Hence, when the match happens, the print statement is not executed, and the loop again starts from the beginning. So, only h, l, l, and o are printed, and e is not printed.

The range() function in Python is often used with loops. This function creates a sequence through which the loop can iterate through. The basic syntax of the range() function is:

range(start, stop, step):

*   start: the value where the sequence starts; by default, it is 0.
*   stop: the value till the point sequence runs (this value is excluded)
*   step: every nth value to select for iteration within the start and stop; by default, 1.

Refer to the following figure:

![](images/Figure_1.18.png)

Figure 1.18: The range() function

In the first example of Figure 1.18, we are using the range with a single value. Hence, by default, the range starts from 0 and goes up to 5 with step 1. In the second example of Figure 1.18 above, we have mentioned the start, stop, and step values as 1, 10, and 2\. Hence, every second value from 1 to 10 is selected.

## [Basic Python data structures](#toc.xhtml_zh05)

Data structures help us in organizing data so that they can be stored and retrieved efficiently. A single data structure cannot be used in every situation. Based on the logic to be implemented, we need to think of the best data structure for storing the data inside the program. The basic data structures that are available in Python are list, tuple, dictionary, and set. These are also called Python collection data types.

### [List](#toc.xhtml_zs07)

Python lists are used to store a collection of values in a single variable. Python lists are defined, keeping the values inside square brackets. We can also use the list() keyword (list constructor) to create a list. Let us create a list called city:

1. city = ["Paris", "Mumbai", "New York", "London", "Tokyo"]

We can store a mix of data types in a Python list. For example, there can be an int, a float, and a string together in a list. There can also be another list as a member element of a list. Refer to the following:

1. items = ["Paris", 2, 5.98765, [3, 7, 9]]

List items can be accessed by their index. Python list’s index starts with 0\.

Refer to the following figure:

![](images/Figure_1.19.png)

Figure 1.19: List’s index

As shown in Figure 1.19, if we try to access the first element of the list city, we will use the index value 0 within a square bracket as city[0]. Similarly, the second element can be accessed by city[1] and so on. Python also allows us to retrieve the elements from the end using the negative index. So, city[-1] will return the last element of the list. city[-2] will return the second last element of the list and so on.

Quite often, we may need to slice a small portion of a list. We can get a range of elements by index. Remember that slicing does not need any Python function or keyword to perform. We need to use the indices of the slice range within a square bracket after the list variable’s name. The basic syntax of the slice is:

list_name[start : stop : step]:

*   start: the value of the index where slicing starts.
*   stop: the value of the index where slicing stops.
*   step: every nth value to select within the start and stop (default value is 1)

The examples in the figure below are shown with different slicing:

![](images/Figure_1.20.png)

Figure 1.20: Slicing

Python lists are ordered. We can change, add, and remove values from lists once they are created. Python lists come with some built-in functions.

One important function is len(), which returns the length of the list. To add an element at the end of the list, we need to use the append() function. To count the number of occurrences of a value in a list, we need to use the count() function. Here, the intended value to search should be given as the input to the function. The examples are shown in Figure 1.21:

![](images/Figure_1.21.png)

Figure 1.21: Useful functions

If we want to insert some value to a specific location of the list, we need to use the insert() function. The index of the location in the list and the value needs to be given as the input to the function. The pop() function removes an element from the list. By default, the last element of the list is removed. If we specify any index value inside the pop() function, the element from that location will be removed. The examples are shown in Figure 1.22:

![](images/Figure_1.22.png)

Figure 1.22: Useful functions

The reverse() function reverses a list. The sort() function is very widely used in the list data structure. We often need to sort the list in ascending or descending order. The sort function takes a binary input called reverse. If the value of reverse is true, the sorting is done in ascending way. By default, this value is set to false, and the sorting is done in a descending way. The examples are shown in Figure 1.23:

![](images/Figure_1.23.png)

Figure 1.23: Useful functions

### [Tuple](#toc.xhtml_zs08)

Python tuples are also used to store a collection of values in a single variable. Tuples are defined, keeping the values inside parentheses. We can also use the tuple() keyword (tuple constructor) to create a tuple. The main difference between a tuple and a list is that a list is mutable, but a tuple is immutable. That means once a list is created, we can change the list. We can add new items to it, remove an existing item, reverse and sort the list, and so on. However, tuples cannot be changed once they are created. Tuples are used to keep the collection of the values that are not going to change during the execution of the program. For example, the coordinates (latitude and longitude) of a city, the seven days of a week, the twelve months of a year, and so on. For this reason, functions like append(), pop(), reverse(), sort(), insert(), remove(), etc. are used in the list that is not available for the tuple.

As shown in Figure 1.24, let us create a tuple called weekdays. The len() and count() functions in tuples work the same as they do in lists. Like lists, tuples also allow duplicate values and a mix of data types. We can retrieve or access the values from the tuples using the index. The index value starts from 0, and slicing is also possible. Refer to the following figure:

![](images/Figure_1.24.png)

Figure 1.24: Tuple

### [Dictionary](#toc.xhtml_zs09)

A dictionary is an important data structure of Python. We have seen that the values stored in lists and tuples can be accessed by index. The index starts from zero and increments automatically. Unlike storing data in this way, we often may require storing data in a key and value pair format where values can be accessed from the data structure by using the correct key. So, the key is more like an index but fully customizable by the user. Storing data in the key: value pair makes the dictionary quite optimized for many applications.

A Python dictionary is defined using curly braces inside which comma-separated key:value pairs are written. All the keys in a dictionary must be unique. However, there can be duplicated values in a dictionary. Values can be of any data type, but keys must be of immutable data type. Since Python lists are mutable, they cannot be used as the keys of any dictionary. However, tuples can be used as the keys in a dictionary. Just like the list and tuple, we can also use the dict() keyword (dictionary constructor) to create a dictionary.

As we used an index to retrieve data from lists and tuples, we can use the key in a dictionary to get the corresponding value. As shown in Figure 1.25, the key is used within the square bracket. We can also insert and update a value by giving the appropriate key. We can use the keys() function to get the list of all the keys in a dictionary. Similarly, the values() function returns the list of all the values, as shown in the following figure:

![](images/Figure_1.25.png)

Figure 1.25: Dictionary

While iterating through a dictionary, we need to use a for loop. By default, the keys() of the dictionary are returned for the iteration. However, we can explicitly use the keys() and values() functions to return the keys and values to be iterated with. We can even use the items() function to return both the keys and values together, as shown in the following figure:

![](images/Figure_1.26.png)

Figure 1.26: Iterating a dictionary

### [Set](#toc.xhtml_zs10)

Set is another type of Python data structure that stores a collection of values. A set is defined by writing the comma-separated values inside a curly brace and are unordered. The items inside a set are not positioned and ordered by index. Hence, we cannot retrieve data from a set using an index. Once a set is created, we cannot change any of the items present in that set. However, we can add or remove items from a set. There cannot be any duplicate element present in a set.

If we need to add an item to the set, we need to use the add() function. An item can be removed from the set using the remove() method, as shown in the following figure:

![](images/Figure_1.27.png)

Figure 1.27: Set

Operations from set theory (for example, union, intersection, difference, and so on) can be performed on Python set data structure as shown in Figure 1.28:

![](images/Figure_1.28.png)

Figure 1.28: Set operations

### [Revisiting string](#toc.xhtml_zs11)

String-type variables hold raw text data. Handling raw text is crucial in AI, especially for developing Natural Language Processing (NLP) related tasks. Let us learn different ways of manipulating strings in Python.

Strings can be considered as a list of characters, and they are iterable like lists. Unlike C/C++ or Java, Python has no separate data type called character. A single character in Python is considered a string with length 1\.

Like a Python list, the characters in a string can be accessed by index. The len() function works on the string too. It returns the length of the string. Like Python list, slicing can be used on strings, too. To check if a substring belongs to a string, we can use the in keyword (membership operator), as shown in the following figure:

![](images/Figure_1.29.png)

Figure 1.29: Strings

We can change the case of a string using basic functions. The upper() function converts the entire string into upper-case. The lower() function does just the opposite. Sometimes, we need to remove the preceding and trailing whitespaces from a string. Functions used for this task are rstrip(), lstrip(), and strip(), as shown in the following figure:

![](images/Figure_1.30.png)

Figure 1.30: String functions

The split() function is quite widely used in manipulating strings. This function splits a string based on the given separator and returns a list of split strings. By default, the whitespace is considered the separator. Otherwise, it should be explicitly mentioned. Another widely used function is join(). It joins all the items of an iterable sequence (list, tuple, dictionary, and so on) into a single string using the given separator, as shown in the following figure:

![](images/Figure_1.31.png)

Figure 1.31: String functions

As shown in Figure 1.32, concatenating two strings is possible using the + sign. However, we cannot concatenate or combine any other datatype with string. If we try to do so, Python will throw a type error. String formatting is a way to insert other datatypes into a string dynamically. For string formatting, we need to put curly braces at the places where we need to insert data dynamically. We can use index numbers inside the curly braces to explicitly maintain the order. We will use the format() function to hold the data to be inserted. We can put any data type inside the format() function without any casting. Refer to the following figure:

![](images/Figure_1.32.png)

Figure 1.32: String concatenation and formatting

### [Python functions](#toc.xhtml_zs12)

When we write a program to perform a big task, there can be some small tasks that are repetitively used. Instead of writing the logic for these small tasks repetitively, we can keep the logic inside a block of code and reuse that block multiple times. That can save our time from redundant coding and, at the same time, reduce the length of the program file. Python provides the flexibility of reusing code by functions. A Python function is just a block of code that can be used in a program when called by its name. Remember, indentation is very important in Python. Hence, giving white spaces to show the scope of the function is very important.

To create a Python function, we need to use the def keyword. The Python function may optionally take some input arguments. These input arguments are nothing but the variables with their values that are used in that function’s block of code. A function may also optionally return some value. So, the syntax of the function is:

1. def function_name (input arguments):

2. #logic of the function

3. #return statement

More elaborately, we can also define the data types of the input and return argument:

1. def function_name (argument: data type)->return type:

2. #logic of the function

3. #return statement

As shown in Figure 1.33, we can set a default value for an input argument of a function. If no value for the argument is given while calling the function, the default value will be used. Otherwise, the given value will replace the default value. Refer to the following figure:

![](images/Figure_1.33.png)

Figure 1.33: Arguments of functions

If we do not know the number of arguments to be passed to the function, we can use a * character before the argument’s name. In general, the argument here is written as *args. The function then expects a tuple of arguments as input, and inside the function’s code, individual arguments are retrieved by index. Similarly, we can pass input arguments to the function in a key = value manner. In this case, even if the order of the arguments is not maintained, the function still gets the correct values. In general, the argument here is written as **kwargs.

Refer to the following figure:

![](images/Figure_1.34.png)

Figure 1.34: Python *args and **kwargs

## [Object-oriented design in Python](#toc.xhtml_zh06)

Object-oriented programming is a model that aims to implement real-world entities. These entities are defined as objects with unique attributes and behavior. This model is quite efficient in handling, scaling, and organizing large and complex programs. It also provides easy maintainability and readability of the code.

Python is an object-oriented programming Language. Any real-world entity can be written as an object. Such as a ball, a tree, a house, a bulb, a car, and so on can be considered as an object. Every object can have some unique attributes (such as shape, color, and so on) and functionalities. Some important entities that are included in object-oriented programming are:

*   Class: A collection of objects sharing similar attributes and functionalities is called a class. Class is a user-defined data type and can be considered as the blueprint for the objects.
*   Object: An object is an instance of a class. As soon as an object is created, it can access the variables and the functions defined inside the class. For example, if we create a class named Animal, we can create objects like cow, duck, owl, dog, and so on, which are objects or instances of the class Animal.
*   Method: These are the functions written inside a class that define the behaviors of the objects instantiated from that class. For example, the Animal class may have functions like make_sound().

As shown in Figure 1.35, we can define a class in Python using the class keyword. The same class name can be used to create objects. The first input parameter of a class method is used to access the class variables or attributes. Generally, self is used as the first input parameter. Every class in Python has a function called __init__. This is the same as a constructor in other object-oriented languages (such as Java, C++, and so on). This function is always executed as soon as the class is instantiated by an object. Hence, we use this __init__ function to assign some values to the object’s attributes or functionalities, which are required to define when the object is created. For example, we can define the number of legs, color, and so on of an animal whenever the animal class is instantiated and objects such as cow, dog, owl, etc., are created. Refer to the following figure:

![](images/Figure_1.35.png)

Figure 1.35: Python class

### [Class inheritance](#toc.xhtml_zs13)

We can use the inheritance principle in a Python class to derive the properties from another class. This way, we can replicate the real-world parent-child relationship with better code reusability.

As shown in the code below, we can create a child class called birds, which is derived from the parent class Animal. The child class inherits all methods and attributes of the parent class, including the parent’s __init__ function. However, if we define the child’s __init__ function, it will override the parent’s __init__ function. Sometimes, we may need to keep the parent’s __init__ function and, at the same time, add some extra functionalities to the child’s __init__ function. At that time, we can inherit the methods from its parent and then add the extra functionalities. Please refer to the following code:

1. # parent class

2. class Animal:

3.    def __init__(self, num_of_legs, color):

4. self.num_of_legs = num_of_legs

5. self.color = color

6.  

7.    def make_sound(self, sound):

8. print("This is a {0} animal and it {1}.".format(self.color, sound))

9.  

10. # child class "Bird" inheriting parent class "Animal"

11. class Bird(Animal):

12.    def __init__(self, num_of_legs, color, can_fly=True):

13. self.can_fly = can_fly

14.  

15. # calling the __init__ of the parent class

16. Animal.__init__(self, num_of_legs, color)

17.  

18.    # overriding the parent class method

19.    def make_sound(self, sound):

20. if self.can_fly == True:

21.   print("This {0} bird can fly and it {1}.".format(self.color, sound))

22. else:

23.   print("This {0} bird can not fly and it {1}.".format(self.color, sound))

Creating an object in class inheritance is shown in Figure 1.36:

![](images/Figure_1.36.png)

Figure 1.36: Creating object duck

As shown in Figure 1.36, we created an object called duck. The make_sound()  function is inherited from the parent class Animal  and overridden. Here, in the overridden function, we used an additional variable called can_fly. We can put the value of can_fly as False and create another object called ostrich, as shown in the following figure:

![](images/Figure_1.37.png)

Figure 1.37: Creating object ostrich

If there are multiple child classes inheriting from a parent class, each child shares some common properties of the parent but can still be different from each other by implementing custom overrides. This feature is also called polymorphism.

## [NumPy](#toc.xhtml_zh07)

Over the last decade, the popularity of Python in developing AI systems has increased rapidly. The presence of high-level Python libraries for numerical computing and data handling contributed a lot to this rising popularity. Numpy is a Python library widely used for handling large, multi-dimensional arrays and matrices. It includes a large collection of high-level mathematical functions to work on these arrays. We need to import numpy first in our Python code like the following:

1. import numpy as np

We have mentioned np as the shortened name of the imported NumPy library. np can now be used in the Python code to call any NumPy function.

The main data structure that NumPy provides is the homogeneous multidimensional array. The Python list allows us to store multiple datatypes in it, but, NumPy allows us to store only a single datatype in it.

As shown in Figure 1.38, let us create an ndarray or n-dimensional array nums of float-type numbers in NumPy. This ndarray in NumPy is represented as an array. So, we will put an array inside the np.array() function to create a NumPy ndarray. We can check the type of nums now. We can also check the shape, size, and number of dimensions of a ndarray. The size function returns the total number of elements present in a ndarray. The NumPy ndim function returns the number of dimensions of the ndarray. Here, in our example, ndim returns 1, meaning the ndarray a is a one-dimensional list. The same thing is shown in the output of the shape function, too. A one-element tuple, (3,), is returned by the shape function. We have no value after the comma means that the ndarray is 1-dimensional and there are 3 elements in it. This is also called a rank 1 array. Refer to the following figure:

![](images/Figure_1.38.png)

Figure 1.38: NumPy

Instead of an array of float values, if we create the ndarray with only one value, that is considered a scalar. In mathematics, a scalar is a physical quantity having only magnitude. In NumPy ndarray, scalars are considered zero-dimensional; for them, the shape function returns an empty tuple, as shown in the following figure:

![](images/Figure_1.39.png)

Figure 1.39: Scalar

If we create a ndarray by a list of lists, it will be considered as a 2-dimensional ndarray or matrix. As shown in Figure 1.40, we have given a list of lists (or array of arrays) as input to the np.array() function. Our computer’s browser The shape function also returns a tuple (2, 3), and it shows that the ndarray has 2 rows (2 elements or arrays) and 3 columns (each element/array contains three elements/values). We can call a two-dimensional array a Matrix. A three-dimensional array is called a Tensor. While developing AI applications, we will try to avoid using rank 1 arrays, and instead, we will convert them into a proper column vector (n no. of rows and 1 column) or row vector (1 row and n no. of columns). Refer to the following figure:

![](images/Figure_1.40.png)

Figure 1.40: ndarray from list of lists

### [Reshaping arrays](#toc.xhtml_zs14)

The reshape() function of NumPy is quite useful in reshaping the array’s dimension before applying any mathematical operation to it. The new shape value needs to be given as the input to the reshape function. This value must be an integer or a tuple of integers. The new shape should be compatible with the original shape. If the value is an integer, then the result will be a one-dimensional array of that length, as shown in the following figure:

![](images/Figure_1.41.png)

Figure 1.41: reshaping array

As shown in Figure 1.42, we can also put -1 as one of the shape dimensions. In this case, the dimension value will be automatically inferred from the length of the array and the remaining dimensions. Refer to the following figure:

![](images/Figure_1.42.png)

Figure 1.42: reshaping dimension inferred

### [Transposing arrays](#toc.xhtml_zs15)

Transpose is an important mathematical operation, and it is widely used in many AI algorithms. In a vector, transpose changes the orientation of the elements. A row vector becomes a column vector and vice versa. In a matrix, it changes the position of the elements over its diagonal, and hence, the rows become columns, and the columns become rows, as shown in the following figure:

![](images/Figure_1.43.png)

Figure 1.43: Transposing array

### [Vectorization](#toc.xhtml_zs16)

Vectorization is a powerful property of NumPy. It allows the application to apply a function on the entire array instead of looping through its elements. These functions are highly optimized and can significantly reduce the computation time. In developing AI applications, we need to leverage NumPy’s vectorization ability wherever possible. An example of vectorization is shown in
Figure 1.44:

![](images/Figure_1.44.png)

Figure 1.44: Vectorization

### [Matrix multiplications](#toc.xhtml_zs17)

NumPy allows matrix multiplication if two matrices are compatible to be multiplied. The compatibility means the number of columns in the first matrix should be the same as the number of rows in the second matrix. The dot() function in NumPy performs the matrix multiplication. Python 3.5 introduced the @ symbol to be used for matrix multiplication. We can do the same here with NumPy arrays, too, as shown in the following figure:

![](images/Figure_1.45.png)

Figure 1.45: Matrix multiplication

### [Number generations](#toc.xhtml_zs18)

For some mathematical operations, if we need to generate an array of numbers, we can do that easily in NumPy:

*   arange(start, stop, step): This function creates a range of evenly-spaced values within the range of start and stop given as input (interval includes the start value but not the stop value). The space between the numbers is defined by the step value.
*   linspace(start, stop, num): This function creates num number of equally-spaced numbers within the range specified by start and stop values.

Refer to the following figure:

![](images/Figure_1.46.png)

Figure 1.46: Arange and linespace in NumPy

*   random.rand(shape): This function populates an array of the given shape with random samples from a uniform distribution over the interval of 0 to 1\.
*   random.randn(shape): This function populates an array of the given shape with random samples from a standard normal distribution.
*   zeros(shape): This function creates an array of zeros having the given shape. The shape is either an integer or a tuple. The desired data type can be mentioned too.
*   ones(shape): This function creates an array of ones having the given shape. The shape is either an integer or a tuple. The desired data type can be mentioned too.

Refer to the following figure:

![](images/Figure_1.47.png)

Figure 1.47: random, zeros, and ones in NumPy

## [Matplotlib](#toc.xhtml_zh08)

Matplotlib is a Python library used for creating 2-dimensional visualization from data. It is a useful utility for Python programmers as it can convert data into comprehensible visuals. These visuals are crucial for a better understanding of the data and debugging the AI models, measuring the model’s performance, presenting the prediction result, and so on. Other visualization libraries in Python can create aesthetically more appealing visuals than Matplotlib, but Matplotlib is fast, easy to customize, and can be exported to many file formats. Hence, Matplotlib remains the first choice for most AI developers, and we will use it in the upcoming chapters, too.

Like NumPy, we need to import Matplotlib in our Python code. Most of the visualization utilities provided by the Matplotlib library are put inside the pyplot submodule. Hence, we will import the pyplot submodule for creating visuals from data:

1. import matplotlib.pyplot as plt

The plot() function and important utility of the pyplot submodule are widely used. It can plot lines and markers when the x and y coordinates of the points are given in the array form. Let us plot the line connecting the points having x and y coordinates as (0, 0), (4, 86), (6, 77), and (8, 100). We need to first create a NumPy array containing only the x-coordinate values and another one containing the y-coordinate values. Then, we can give these arrays as input to the plot() function to plot the line, as shown in the following figure:

![](images/Figure_1.48.png)

Figure 1.48: Matplotlib plot() function

We can add a format string inside the plot() function to quickly set basic formats such as color, marker, and line style. For example, if we want to plot only the points with circle markers, we can use the format string as o (small case “o” character). The color of the line and markers can be defined by the first character of the color’s name. A blue line with a circle marker will have the format string as bo-. As shown in Figure 1.49, a green dotted line with a plus-sign marker will have the format string as g+--. We can define the line width and size of the marker using linewidth and marker size properties. Refer to the following figure:

![](images/Figure_1.49.png)

Figure 1.49: formatting plots

We can plot multiple sets of data together, too. The easiest way is to use the plot() function multiple times, as shown in Figure 1.50. We can put labels on X-axis and Y-axis using the xlabel() and the ylabel() functions. We can also define the title of the plot by the title() function and legends using the legend() function. We can use the grid() function and add the gridlines to the plot for a better understanding of the plotted values. Refer to the following figure:

![](images/Figure_1.50.png)

Figure 1.50: Plotting multiple sets of data

If we want to plot multiple graphs horizontally or vertically in a single figure, we can use the subplot() function. This function is quite useful in comparing two graphs by plotting them side by side. The syntax of the subplot() function is subplot(number of rows, number of columns, and image index). If we want to draw two plots vertically side by side, there will be two rows and 1 column. For plotting them horizontally, there will be 1 row and two columns, as shown in the following figure:

![](images/Figure_1.51.png)

Figure 1.51: Subplot

## [Conclusion](#toc.xhtml_zh09)

In this chapter, we started our journey into the world of Python, exploring fundamental concepts, essential libraries, and practical coding techniques. These foundational concepts are the building blocks of any Python program, and we now have a solid understanding of how to manipulate data and control program flow. In the chapters ahead, we will explore some more libraries and techniques useful for developing AI applications.

In the next chapter, we will learn to develop our AI lab on Google Colab.

## [Points to remember](#toc.xhtml_zh10)

*   Python supports various data types (such as integers, floating-point numbers, strings, Boolean, etc.) and operators of conditional statements and loops. Python also supports a wide range of operators, including arithmetic, comparison, logical, identity, and membership operators.
*   Python provides basic data structures such as list, tuple, set, dictionary, etc. to organize and manage data effectively.
*   Python is an object-oriented language. We can define classes to create objects, encapsulating data and behaviors within them. Inheritance allows the creation of new classes based on existing ones and promotes code reuse.
*   NumPy is a powerful library that enhances our ability to work with arrays and perform numerical computations efficiently. Matplotlib empowers us to create stunning visualizations, making data analysis and presentation a breeze.
*   Google Colab is a convenient online environment for writing and executing Python code.

## [References](#toc.xhtml_zh11)

*   Official Python documentation: https://www.python.org/doc/
*   Official NumPy documentation: https://numpy.org/doc/stable/
*   Official Matplotlib documentation: https://matplotlib.org/stable/tutorials/index

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 2
Setting up AI Lab](#toc.xhtml_zc02)

## [Introduction](#toc.xhtml_zh12)

Every scientific experiment needs a lab where the experiment can be carried on. We need to have a lab environment, too, where we can experiment and develop real-world AI applications. This chapter will first cover the basics of Google Colab, which we will use as the lab environment. This lab will help us to run the AI applications on the Cloud with accelerator hardware, and we do not need to go through the hassles of setting up any expensive infrastructure.

## [Structure](#toc.xhtml_zh13)

In this chapter, we will cover the following topics:

*   Local environment or Cloud
*   Setting up a local lab environment
*   Google Colab
*   Utilizing the power of GPU
*   Mounting Google Drive
*   Using Google Colab with GitHub

## [Objectives](#toc.xhtml_zh14)

The objective of this chapter is to provide a comprehensive guide to establishing a functional and efficient AI development environment. This chapter aims to equip readers with the essential knowledge and practical steps required to create an AI lab, both on a local machine using Anaconda and in the cloud through platforms like Google Colab. By the end of this chapter, we will be able to understand how to write code on Google Colab. We will have a good idea of the lab setup required for developing AI applications and using Google Colab effectively. This chapter serves as a foundational resource for individuals and teams embarking on AI development journeys, ensuring they have the necessary tools and knowledge to succeed in their endeavors.

## [Local environment or Cloud](#toc.xhtml_zh15)

In Chapter 1, Python KickStart: Concepts, Libraries and Coding, we learned coding in Python and used the Google Colab environment to write our code. Although Colab provides a Cloud-based environment to write and execute Python programs from the browser, there are other ways to write the code. We can also set up an environment in our local system or personal computer to write and execute Python code. Though we strongly recommend writing code on Colab for developing the AI applications explained in this book, we will briefly discuss setting up a local environment and comparing local and Cloud environments.

The most important benefit of using a Cloud-based environment like Colab for coding in Python is that we do not need to take the hassles of installing everything from scratch. We do not need to install the Python environment and its libraries alone. Colab provides preinstalled many important Python libraries (such as NumPy, Matplotlib, Tensorflow, Keras, PyTorch, and so on). Colab is also a Cloud-based environment. Hence, the notebooks used for writing the code are accessible anywhere from the browser on any device, and there is almost no risk of losing the notebooks due to hardware crashes. These notebook files are also sharable for collaboration, just like Google Docs. Colab also provides limited, free accelerator hardware such as Graphics Processing Unit (GPU) and Tensor Processing Unit (TPU) to the users. These are important while working with large neural network models or large datasets. Setting up this kind of hardware in a local system is quite expensive.

Google Colab can seamlessly be integrated with Google Drive, which meets the storage requirement for AI projects.

On the other hand, if someone is ready to take the hassles of installing everything from scratch, an AI lab on a local system can be developed, too. Using the Anaconda distribution of Python is highly recommended for setting up a local lab. This is free and open-source software. Anaconda simplifies the Python package management and deployment processes. It also comes up with many important Python libraries preinstalled.

## [Setting up a local lab environment](#toc.xhtml_zh16)

To install the Anaconda distribution locally, go to https://www.anaconda.com/products/distribution and download the software. This site can detect the operating system and show the relevant executables to download. However, we need to check once if we are downloading the correct executable for our operating system and processor type (64-bit). Refer to the following figure:

![](images/Figure_2.1.png)

Figure 2.1: Anaconda distribution web page

Once the executable file is downloaded, we need to double-click on it and install it as per the instructions on the screen.

After the installation, we need to open software called Anaconda Navigator. In a Windows-based system, we can go to the start button and search for it to open. Anaconda Navigator opens a window something like this:

![](images/Figure_2.2.png)

Figure 2.2: Anaconda navigator

We can see a list of software that comes with Anaconda. We need to launch the Jupyter Notebook (shown with a red arrow in the preceding image) from this list. The Jupyter Notebook Homepage will open in the browser. We need to go to the dropdown of the New button (shown with a red arrow in the following image) and click on Python 3 to open a Python notebook, as shown in Figure 2.3:

![](images/Figure_2.3.png)

Figure 2.3: Jupyter Notebook

A new Python notebook will open in another tab of the browser. We can now write Python code in this notebook, just like the Colab notebook. Refer to the following figure:

![](images/Figure_2.4.png)

Figure 2.4: Coding on Jupyter Notebook

Notebook is a web-based, interactive command shell for Python. A notebook file will have a .ipynb extension. We cannot directly execute a .ipynb file as a Python script or code to perform a task. For that purpose, we can write the code in the notebook cell like a script, go to the File menu, select Download, and download it as a file with a .py extension. Refer to the following figure:

![](images/Figure_2.5.png)

Figure 2.5: Downloading a Jupyter Notebook

Once this .py file is downloaded, this is nothing but a Python script. We can now open the Anaconda Prompt in our machine to execute this script. In a Windows-based system, we can search “Anaconda Prompt” in the start menu and open it. Anaconda Prompt is just like a command prompt or shell where we can run a Python script without exclusively setting any PATH variable. To run a Python script from this prompt, we need to write a command with the following syntax:

python path_to_the_python_script

For example:

1. python /Downloads/my_script.py

This is how we can set up a local lab environment for writing and executing Python code and developing AI applications.

| Note: The user interface of the website www.anaconda.com may change from time to time and may not be the same as shown in the above figures. Even if it is not the same, the usage will remain similar and straightforward. |

## [Google Colab](#toc.xhtml_zh17)

In Chapter 1, Python KickStart: Concepts, Libraries, and Coding,  we have already used Google Colab for writing and executing Python code. In this chapter, we will learn about Google Colab and how to set up our lab. It is a Cloud-based application from Google. That means the Colab application runs on Google’s backend hardware that we can access from our browser. We have seen how to open a notebook in Colab.

We need a Google account (Gmail ID) for the Google Colab application. When we create a new Colab notebook, it is created in the Google Drive associated with the Google account. We can check the same from the notebook. We need to go to the File menu and click the Locate in Drive option. Refer to the following figure:

![](images/Figure_2.6.png)

Figure 2.6: Locate notebook in Google Drive

The file location of the notebook will open in a separate browser tab. By default, a directory called Colab Notebooks is created in Google Drive. Inside the Colab notebooks are created. We can see the notebooks stored in Google Drive in this newly opened browser tab.

Refer to the following figure:

![](images/Figure_2.7.png)

Figure 2.7: Colab notebooks in Google Drive

There is a folder icon on the leftmost panel of the notebook (shown with an arrow in Figure 2.8). Clicking on this panel will open the file explorer. We can see the available files, such as uploaded files, files from the mounted Google Drive, etc. Refer to the following figure:

![](images/Figure_2.8.png)

Figure 2.8: File explorer in Google Colab

When a new notebook is created, its name appears as Untitled, followed by some number. If we want to rename a notebook, we need to double-click on its name and edit the text, as shown in Figure 2.9:

![](images/Figure_2.9.png)

Figure 2.9: Renaming notebook

Google Colab allows two types of cells to be created: A Code Cell and A Text Cell. As shown in Figure 2.10, there are two options (+ Code and + Text) towards the top-left corner of the notebook to add either type of cell. We have already used code cell. We will now see how a text cell can make the notebook more readable. Refer to the following figure:

![](images/Figure_2.10.png)

Figure 2.10: Inserting code or text cell

The text-type cell adds rich texts, images, hyperlinks, and so on in the Colab notebook for better explanation and readability of the code, theory, and findings. It also helps the developers to perform better storytelling from the data and the model’s prediction. The texts added in this kind of cell are not executable. We can write rich texts in the text cell using Markdown. Markdown is a simple and easy-to-use markup language used to format documents on the web.

The text cell comes with formatting options such as toggle heading, bold, italicize, formatting as code, inserting a hyperlink, inserting an image, indent, adding a numbered list, adding a bulleted list, etc. Apart from using these options, we can also write texts in markdown syntax to format them. In the text cell, there is a vertical separator. The panel on the left of the separator is for writing the markdown text; on the right, we can see the formatted preview. Like the code cell, we need to press the keyboard’s Shift+Enter keys on the text cell to exit the edit mode.

We will start with writing the headings in Markdown. We need to put # characters at the beginning to make the text a heading, as shown in Figure 2.11. As we keep increasing the number (up to six) of # characters, the size of the heading decreases:

![](images/Figure_2.11.png)

Figure 2.11: Headings in markdown

Once we press the Shift+Enter keys and come out of the edit mode, the final output will look like the following figure:

![](images/Figure_2.12.png)

Figure 2.12: Output of the text cell

The following figure contains different formatting options in markdown syntax to get the rich text:

![](images/Figure_2.13.png)

Figure 2.13:  Formatting options in markdown

We used the Shift+Enter keys to run a single cell of the notebook. We can also run multiple cells in different ways with a single command. The options are available under the Runtime menu, as shown in Figure 2.14. We can run multiple cells in several ways, such as running all the cells of the notebook, running all the cells before the currently selected cell, running all the cells after the currently selected cell, and so on. If something is stuck, we can interrupt the execution or restart the runtime by restarting the computing kernel. Once we are done working on the notebook, we can disconnect and delete the runtime. Refer to the following figure:

![](images/Figure_2.14.png)

Figure 2.14: Runtime options

| Note: Google Colab provides an interactive environment. Colab’s runtimes will time out if we remain idle. In the free version of Colab, a notebook can run for at most 12 hours, depending on availability and usage patterns. |

## [Utilizing the power of GPU](#toc.xhtml_zh18)

The Central Processing Unit (CPU) is the computer’s brain. We send our instructions to the CPU, which performs various computing jobs. The CPU can have multiple computing cores to perform the assigned jobs in a parallel and faster manner. However, the CPU alone is not enough to handle many AI-related jobs. In the upcoming chapters, we will see that developing AI applications needs to train complex, multi-layered, deep neural networks with large unstructured data. Graphics Processing Units (GPU) are more suitable for training AI models. GPUs are made up of specialized cores. They can deliver a massive performance boost for computation tasks that can be divided and run across many cores. Google-developed Tensor Processing Unit (TPU) hardware is a processor specialized for developing AI applications using Google’s TensorFlow software. These GPUs and TPUs are called hardware accelerators since a combination of CPUs, and these processors offer a significant performance boost in training deep learning or AI models.

Google Colab offers to use Nvidia GPU and Google TPU accelerators for free while training the models in the Colab notebook. For running the notebook on a GPU or TPU, we need to go to the Runtime menu and click on the Change runtime type option, as shown in Figure 2.15:

![](images/Figure_2.15.png)

Figure 2.15: Change runtime type

Figure 2.16 shows a new pop-up window will come where the hardware accelerator’s value is None by default. We can select the GPU or TPU option by clicking the dropdown and saving the settings. Refer to the following figure:

![](images/Figure_2.16.png)

Figure 2.16:  Selecting GPU or TPU option

| Tip: We can also enable a hardware accelerator by going to Edit &#124; Notebook Settings option in the notebook. |

In Google Colab, the RAM and Disk usage toolbar is located at the top right corner of the notebook, as shown in Figure 2.17. If we click on it, the detailed view of the System RAM, GPU RAM (if GPU is added), and Disk appears in a window. This window disappears if the toolbar is clicked again. Refer to the following figure:

![](images/Figure_2.17.png)

Figure 2.17: RAM and disk details

## [Mounting Google Drive](#toc.xhtml_zh19)

While using Google Colab for developing AI applications, we often need a storage solution. Data such as input datasets, trained models, output results, and so on are required to be kept in storage that can be easily accessed from the Colab notebook. Since Colab is a Google product, we need a Google account (Gmail ID) to work with it. Google provides a cloud-based file storage solution called Google Drive, which is free to use up to some limit. This solution can seamlessly be integrated with Google Colab to meet the storage requirement. The steps for the integration are as follows:

1. We must first mount the drive to use the Google Drive service. We will open a Google Colab notebook and execute the following code given in a code cell:

1. from google.colab import drive

2. drive.mount('/content/drive')

2. Once this code is executed, the following pop-up window will appear. It asks for permission to access the Google Drive file. We will select the option Connect to Google Drive. Refer to the following figure:

![](images/Figure_2.18.png)

Figure 2.18: Connect to Google Drive

3. Upon selecting the option, another pop-up window shows the Google account with the Gmail ID. We need to click on the account. Refer to the following figure:

![](images/Figure_2.19.png)

Figure 2.19: Providing access from a Google account

4. After clicking the Google account, another window appears stating that the Google Drive for desktop wants to access our Google account. We need to scroll down and click on Allow. Refer to the following figure:

![](images/Figure_2.20.png)

Figure 2.20: Allowing access

5. After allowing access, the Google Colab notebook comes in the front, and we can see that the code cell has been executed. This means that Google Drive has been mounted to be accessed from the Colab notebook. Refer to the following figure:

![](images/Figure_2.21.png)

Figure 2.21:  Google Drive mounted

6. We can now run the below code in a code cell of the Colab notebook and see the available files and directories of our Google Drive:

1. !ls /drive/MyDrive/

Putting an exclamation mark (!) before the ls command is compulsory. It says we are executing a Unix command and not some Python code from the Colab notebook. The Unix command ls lists all the files and directories in the given path.

Now, we can access any file located at /drive/MyDrive/ or any sub-directory of /drive/MyDrive/ from our Python code in the Google Colab notebook.

| Note: The user interface of the Google Colab website and some of its functionalities may change from time to time and may not be the same as shown in the figures given here. Even if it is not the same, the usage will remain similar and straightforward. |

## [Using Google Colab with GitHub](#toc.xhtml_zh20)

GitHub (www.github.com) is a code repository service widely used for software development and version control. We can import any publicly available notebook file from GitHub to Google Colab. We can also push our notebook file to a GitHub repository from Google Colab.

To open a notebook file (.ipynb format) in Colab from GitHub, we need to first go to the File menu and, from the dropdown, click on Open notebook. Refer to the following figure:

![](images/Figure_2.22.png)

Figure 2.22:  Open notebook

A window containing multiple tabs such as Examples, Recent, Google Drive, GitHub, and Upload will open. We need to click on the GitHub tab, as shown in Figure 2.23. Results will only be shown if we open this window for the first time. There is a search option where we can put the GitHub URL, the user’s name, or the organization name to search. If we also want to include the private repositories, we need to check the Include private repos checkbox.

Refer to the following figure:

![](images/Figure_2.23.png)

Figure 2.23: GitHub tab

Let us search for a notebook called beginner.ipynb notebook from Tensorflow’s official GitHub repository. The URL of this notebook file is:

https://github.com/tensorflow/docs/blob/master/site/en/tutorials/quickstart/beginner.ipynb

We need to put this URL in the search bar and press Enter to search. The results will appear in the window, as shown in Figure 2.24:

![](images/Figure_2.24.png)

Figure 2.24: GitHub URL search

We will click on the first result and the beginner.ipynb notebook will open in Colab.

If we want to save a notebook file to the GitHub repository, we need to go to the File menu again and select the Save a copy in GitHub option. Refer to the following figure:

![](images/Figure_2.25.png)

Figure 2.25: Saving to GitHub

If we are doing this for the first time, a window opens stating, Colaboratory is waiting for authorization from GitHub, and after that, another window opens with the sign-in option to GitHub, as shown in Figure 2.26:

![](images/Figure_2.26.png)

Figure 2.26: Sign in to GitHub

Once we sign into our GitHub account, a window called Copy to GitHub opens, as shown in Figure 2.27. It contains the list of the repositories available in the signed-in GitHub account. We must select the intended Repository and the intended Branch from the dropdown lists. If required, we can edit the commit message and press OK to push this Colab notebook to our GitHub repository. Refer to the following figure:

![](images/Figure_2.27.png)

Figure 2.27:  Copy to GitHub

We can now go to the GitHub repository and check that the Colab notebook has been saved.

| Tip: Running code for complex tasks (for example, training a deep neural network with a large dataset) may take a long time. While running a long-running code, we can switch to another tab, window, or application and get a desktop notification from Colab once the execution is finished. All we need to do is go to Tools &#124; Settings &#124; Site and then check the checkbox option called “Show desktop notifications for completed executions”. |

## [Conclusion](#toc.xhtml_zh21)

In this chapter, we performed a comprehensive exploration of the various aspects of creating a lab to develop AI applications. We have seen that we can make a local setup using the Anaconda distribution of Python. Otherwise, we can use Google Colab, where we do not need to install Python and the most common libraries. Also, we can leverage the free hardware accelerators (GPU and TPU) in Google Colab. With Anaconda, Google Colab, GPU acceleration, Google Drive integration, and GitHub collaboration in our arsenal, we are well-prepared to embark on our AI journey with confidence. The foundation has been laid, and the possibilities are limitless. In the chapters ahead, we will dive deeper into AI and machine learning, putting our newly established lab environment to good use as we explore the fascinating world of artificial intelligence.

In the next chapter, we will learn about Artificial Neural Networks (ANN) and do hands-on to develop our first ANN.

## [Points to remember](#toc.xhtml_zh22)

*   Anaconda is a powerful tool that allows us to effortlessly manage our Python environments and dependencies, ensuring that we have the right packages installed and can easily switch between different project requirements. This step not only streamlines our workflow but also helps us maintain a clean and organized development environment locally on our personal computers.
*   Google Colab provides us with the remarkable advantage of accessing high-performance computing resources without the need for specialized hardware.
*   Google Colab can be easily set up to harness the power of hardware accelerators (such as GPUs) for significantly accelerating our model training and experimentation.
*   By seamlessly mounting Google Drive in Google Colab, we can easily store and access datasets, code, and project files, eliminating the need for cumbersome data transfers and ensuring that our work is always accessible from anywhere.
*   We can access GitHub from Google Colab notebooks to import existing notebook files and save a notebook file. It helps in faster collaboration and version control.

## [References](#toc.xhtml_zh23)

*   Anaconda platform: https://www.anaconda.com/
*   Google Colab: https://colab.research.google.com/
*   GitHub: https://github.com/

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 3
Design My First Neural Network Model](#toc.xhtml_zc03)

## [Introduction](#toc.xhtml_zh24)

With the rapid progress of artificial intelligence in today’s world, we frequently hear buzzwords like deep learning, neural networks, etc. Almost every organization, industry, and sector tries to add AI’s power to its products and services. This is because AI mimics how humans interact with the world. Hence, AI is becoming indispensable in automating repetitive tasks so that we humans can concentrate on more complex jobs. The area of AI is based on applications of different kinds of Artificial Neural Networks (ANN). If you have not worked with ANN before, then do not worry. We will learn about ANN and build our first fully functioning model of ANN that can make decisions on its own, just like humans do.

## [Structure](#toc.xhtml_zh25)

In this chapter, we will cover the following topics:

*   Basics of ANN
*   TensorFlow and Keras
*   Build our first ANN model
*   Train and evaluate the ANN model
*   TensorBoard: TensorFlow’s visualization toolkit
*   Hyperparameter tuning
*   Saving and loading TensorFlow models

## [Objectives](#toc.xhtml_zh26)

The chapter aims to equip us with the essential knowledge and practical skills needed to harness the power of artificial neural networks for various tasks. By the end of this chapter, we will be able to understand how to develop a working ANN using TensorFlow 2 API in Python. We will have a good idea of the different components of a neural network, such as layers, neurons or units, loss functions, optimizers, metrics, and so on. We will learn different ways of writing a neural network model in TensorFlow 2, training the model, tuning the hyperparameters, and evaluating the model. And lastly, we will also learn how to save and load the model object.

## [Basics of ANN](#toc.xhtml_zh27)

We know that in machine learning, we teach machines to learn from the data. We develop a model or mathematical function that tunes itself to make correct decisions if we pass correctly labeled data through it. The decision-making can be of regression type (predicting a numerical value), such as forecasting the price of a house if its features (the number of bedrooms, the number of bathrooms, total floor area, age of the building, and so on) are given. The decision-making can also be of classification type (predicting a discrete class), such as predicting if a cat exists in the given image or not from the image features (pixels). ANN is also a machine learning model that can be used for regression and classification-type problems.

### [The intuition behind the ANN](#toc.xhtml_zs19)

An ANN tries to mimic how the human brain learns from the environment. Hence, it is named after the neural system. The basic learning unit of an ANN is called a neuron. A neuron is a mathematical function that takes some inputs, applies some logic, and gives some output. We can consider a neuron a linear classifier that can classify some linearly separable portion of its input space. As shown in Figure 3.1, a neuron can learn the function of the straight line that can linearly separate the circles and triangles from each other. Learning this function (equation of the green line) happens during the training process when we pass the training data points through the neural network model. Refer to the following figure:

![](images/Figure_3.1.png)

Figure 3.1: Linear classifier

Let us imagine two features in the dataset called x1 and x2. As a linear classifier, a single neuron can learn the linear function f(x) = w0 + w1.x1 + w2x2, which can separate the data points linearly. We can draw the inputs and the output of the neuron, which can be considered a single layer, shallow ANN. Refer to the following figure:

![](images/Figure_3.2.png)

Figure 3.2: A single neuron

The network-like architecture of ANN allows us to add more than one neuron and layer to it. We often have complex, non-linear relationships in real-life datasets, and learning that relationships using a single neuron is impossible. We add multiple neurons in a layer so that they learn to classify different portions of the data distribution. We can also add multiple layers (of neurons) to learn more complex relationships. As shown in Figure 3.3, an ANN with 1 hidden layer can learn to classify the data points using the curved non-linear classifier. We can see that all the points need to be properly classified. There are 2 circles on the triangle-side, 1 triangle on the circle-side, and 1 circle and 1 triangle on the classifier curve itself. Refer to the following figure:

![](images/Figure_3.3.png)

Figure 3.3: Classification using an ANN having 1 hidden layer

Neurons in a larger ANN collaborate and learn complex functions to better classify the underlying data points. As shown in Figure 3.4, an ANN with 3 hidden layers learns to classify the complex distribution (relationships) of the points with a more sophisticated curve. Refer to the following figure:

![](images/Figure_3.4.png)

Figure 3.4: Classification using an ANN having 3 hidden layers

### [Activation function](#toc.xhtml_zs20)

The only output produced by stacking neurons and layers with linear classifiers inside each neuron is the weighted sum of the inputs. Hence it will not bring any non-linearity to capture the complex relationships. To bring the non-linearity in the ANN, we need to pass each neuron’s linear output (weighted sum) through a non-linear function. This function is called the activation function. Some widely used activation functions are sigmoid, tanh, ReLu (Rectified Linear unit), etc. Now, if a neuron learns the linear function f(x) = w0 + w1.x1 + w2x2, we also need to pass the function f(x) through an activation function g(x). The final output will be y = g(f(x)).

The following are some of the widely used activation functions:

Sigmoid function: It is an S-shaped, differential function that brings non-linearity in learning neural networks. We will implement this function in Python and plot it. We learned to use NumPy and its linspace function in Chapter 1, Python KickStart: Concepts, Libraries, and Coding. First, we will create an array of evenly spaced 50 numbers throughout -10 to 10 by the linspace function. We will define the sigmoid function and apply it to that array of 50 numbers, as shown in Figure 3.5:

![](images/Figure_3.5.png)

Figure 3.5: The Sigmoid function

We can see that the variable f is an array containing values from -10 to 10\. Let us imagine that this array f is the output of linear functions or f(x), as mentioned earlier. The sigmoid function is defined using NumPy’s exp function. The output of the sigmoid function is captured in the variable g, which becomes an array. We have used NumPy’s round function values up to 3 decimal points for readability. By printing the array g, we can see that the sigmoid function squeezes values from 0 to 1, as shown in Figure 3.5.

If we plot the arrays g and f we can visualize the sigmoid curve (S-curve) as shown in Figure 3.6:

![](images/Figure_3.6.png)

Figure 3.6: Plot of the Sigmoid function

Tanh function: It is a hyperbolic, exponential function used as an activation function in neural networks. NumPy provides a built-in tanh function. We will use it and plot the graph. Refer to the following figure:

![](images/Figure_3.7.png)

Figure 3.7: The Tanh function

We can see that the plot is similar to sigmoid, but the tanh function squeezes the values in the range of -1 to 1.

ReLu function: The Rectified Linear (ReLu) function is an activation function that returns the input directly if it is positive; otherwise, it returns to zero. ReLu is widely used in neural networks. We will implement this function using NumPy’s maximum function. The maximum function returns the element-wise maximum from an array. Here, we will compare each element of the array f with 0, and the maximum of that element or 0 will be returned. Refer to the following figure:

![](images/Figure_3.8.png)

Figure 3.8: The ReLu function

Apart from these three activation functions, many other ones are available. However, these three are the most widely used in training neural networks. Later, we will see that all these activation functions are available in TensorFlow to be readily used in the code.

### [Deep neural network](#toc.xhtml_zs21)

A fully connected ANN with multiple hidden layers and neurons can be visually represented, as shown in Figure 3.9. There are 3 hidden layers. The first two hidden layers contain 5 neurons each, and the third hidden layer contains 3 neutrons. Each arrow shown in the figure contains some weights (similar to Figure 3.2) multiplied by their respective input values. This type of ANN is also called a feed-forward neural network. As visually represented, in this type of neural network, the data flows only in one direction – left (inputs) to right (output). Refer to the following figure:

![](images/Figure_3.9.png)

Figure 3.9: A fully-connected, feed-forward neural network

An ANN with many hidden layers is called a deep neural network. Deep neural networks are quite efficient in learning complex relationships from unstructured data such as images, natural text, etc. Hence, they are widely used in developing AI applications.

### [Backpropagation](#toc.xhtml_zs22)

The neural networks are mostly trained using an algorithm called the backpropagation algorithm. It enables the training of multi-layer neural networks using gradient methods efficiently. The prediction task aims to reduce the loss or difference between the actual and predicted values. The backpropagation algorithm employs the chain rule to compute the gradient of the loss function concerning each neural network weight. Layer by layer, the gradient propagates back from the last layer to the input layer. The backpropagation process is iterated multiple times till the loss is minimized and does not change further. During the backpropagation process, optimization algorithms find the ideal values of the weights to get the minimum loss at the output. Instead of looking into the mathematical calculations behind the backpropagation algorithm, we will explore its behavior through code implementation.

### [Loss function](#toc.xhtml_zs23)

Since the backpropagation algorithm aims to minimize the loss at the neural network’s output, the loss functions measure the actual loss values. The loss functions calculate the difference between the actual output and the predicted output, and this difference needs to be minimized. For regression tasks, the most widely used loss functions are Mean Squared Error (MSE), Mean Absolute Error (MAE), Mean Absolute Percentage Error (MAPE), and so on. For classification tasks, the most used loss functions are cross-entropy loss, hinge loss, and so on.

### [Optimizer](#toc.xhtml_zs24)

The optimization algorithms or optimizers minimize the prediction loss in neural networks by tuning the weights. Optimizers are used along with the backpropagation method to train a neural network. They change the weights stepwise to reach a point where the prediction loss is minimal. This step value is called the learning rate of the optimizer. Some widely used optimizers in training neural networks are Stochastic Gradient Descent (SGD), RMSProp, Adadelta, Adagrad, Adam, etc.

## [TensorFlow and Keras](#toc.xhtml_zh28)

TensorFlow is a free open-source software library primarily focused on developing AI applications for various tasks. TensorFlow is not the only library to develop AI applications. There are other libraries, such as PyTorch, Theano, Caffe, and so on, which AI developers also use. However, we will use TensorFlow’s Python API for developing our AI applications in this chapter.

We will learn to develop AI applications with TensorFlow 2\. There are some fundamental differences between TensorFlow 1 and TensorFlow 2, but we will skip learning that since TensorFlow 2 is the latest version. Our AI lab on Google Colab comes with the TensorFlow library preinstalled, and we do not need to install anything from scratch. We can check the current version of the tensorflow installed by running the following code in the Colab notebook:

1. import tensorflow as tf

2. print(tf.__version__)

Keras is also a free open-source Python library for developing AI applications. Keras was created by Francois Chollet, a Google engineer, in 2015. Back then, developing AI models using TensorFlow 1 was quite cumbersome. Developers had to write many lines of code to perform some simple tasks. Keras was developed to provide high-level abstraction with a clean and easy-to-use interface so developers can quickly develop and test AI models with fewer lines of code. Due to its popularity and ease of use, TensorFlow integrated Keras as one of its interfaces in version 2\. We can now access Keras in TensorFlow 2 using the tf.keras interface.

TensorFlow provides the layers, activation functions, loss functions, optimizers, metrics, and so on required for developing AI applications. TensorFlow also allows us to write custom models, layers, loss functions, etc.

## [Build our first ANN model](#toc.xhtml_zh29)

We have gained some basic understanding of the ANN, and our AI lab is also ready. We can now dive into building our first ANN model. In this experiment, we will code using the TensorFlow 2 library to build an ANN model that recognizes handwritten digits. Since only ten digits (0 to 9) will be recognized by our ANN model, we will call this task a multi-class classification task.

Before we start building the model, we will first understand the data. TensorFlow’s Keras API comes up with some ready-to-use datasets that we can use to build our model. We will use the Modified National Institute of Standards and Technology (MNIST) database for building our first dataset model. It is a collection of grayscale images of handwritten digits widely used for training computer vision models. There are 60000 training images and 10,000 test images.

Each image in the MNIST dataset has a height and width of 28 pixels. Each image is represented as a 2D grid or a 28x28 matrix. The 28x28 matrix holds pixel values ranging from 0 to 255\. The load_data() function loads the training and test data tuples as NumPy arrays. We will first import the necessary libraries and use the load_data() function, as shown in Figure 3.10:

![](images/Figure_3.10.png)

Figure 3.10: Loading MNIST data

The NumPy array x_train and x_test contain the input image data. The y_train and y_test are the target variables, and they contain the actual values of the digits written in the corresponding images. For this task, the target variable contains only ten values (0 to 9). We can visualize the loaded images in two ways. We can use matplotlib’s imshow() function that displays the array-like image data as an image. Since MNIST contains only grayscale images, we need to set the cmap (color map) option as gray. The default cmap will render the grayscale image as a pseudo-color image by mapping each pixel value to a color. We will display the first image (index 0) from x_train and will print the actual value of the digit from the target variable y_train, as shown in Figure 3.11:

![](images/Figure_3.11.png)

Figure 3.11: Plotting data

We can see that the digit displayed in the preceding figure is 5\. Before knowing the second way of displaying the image, let us see the size of these NumPy arrays we have loaded. We will use NumPy’s shape function as shown in Figure 3.12:

![](images/Figure_3.12.png)

Figure 3.12: Shape of the data

We can see that x_train is a three-dimensional array of size (60000, 28, 28). That means there are 60000 image data points, and each image is an array of 28x28 size. Similarly, x_test is a three-dimensional array of size (10000, 28, 28). The y_train array is a one-dimensional array of size (60000,) and contains only the target values of the 60000 training data points. Similarly, y_test is an array of size (10000,). TensorFlow’s Keras API provides a utility function called array_to_img() that converts a 3D NumPy array to an image to display. Each image data in our datasets is 2-dimensional since each image is an array of 28x28 size. We will use NumPy’s reshape() function to convert it into a 3-dimensional array of 28x28x1 size. We will then pass this 3-dimensional array to the array_to_img() function, as shown in Figure 3.13. The display size is smaller, though:

![](images/Figure_3.13.png)

Figure 3.13: Plotting data using Keras utility

| Note: As we convert the image into a 3-dimensional array of 28x28x1 size, the last dimension of value 1 is called the channel dimension. In a grayscale image, only a single channel exists. We will later see that a color image contains three channels – R, G, and B. |

### [Image pre-processing](#toc.xhtml_zs25)

Before we build the model and feed data to it, we need to pre-process our data so that the model learns from the data and predicts in the best way possible. Since we are trying to develop a fully connected, feed-forward neural network, all the pixel values of the image will be the input features of the ANN model. We must consider the image matrix as a flattened vector to be fed to the neural network. The first layer of the neural network will have the same number of neurons as the number of elements of the vector. As the example shown in Figure 3.14, a 3x3 matrix contains the pixel values. It has been flattened to make a vector of 9 elements. Similarly, we will flatten the 28x28 image and get a vector of 784 elements. Refer to the following figure:

![](images/Figure_3.14.png)

Figure 3.14: Flattening the data

We can flatten the image matrix in two ways:

*   using the NumPy’s reshape() function
*   using the Flatten layer of Keras.

We will learn about both options.

We have seen the shape of the training and test datasets as given in the preceding figure. We will use the reshape() function and transform the second and third dimensions of the NumPy array into a single dimension by multiplying them. The new shape values of the training and test datasets are (60000, 784) and (10000, 784), as shown in Figure 3.15:

![](images/Figure_3.15.png)

Figure 3.15: Reshaping the data

The second way of flattening the matrix is using the Flatten layer in the model. We will learn about it in a later section.

We will now perform a Min-Max normalization on the image data. The pixel values range from 0 to 255\. As per the Min-Max normalization formula, we need to subtract the minimum value from each pixel value and divide it by the range (difference between maximum and minimum values). Since the minimum value is 0 here, dividing the pixel values by 255 is sufficient. Refer to the following code:

1. x_train=x_train/255.0

2. x_test=x_test/255.0

### [Building the model](#toc.xhtml_zs26)

We will now build a fully connected, feed-forward ANN to recognize the handwritten digits. In TensorFlow, there are three approaches to building a model: sequential API, functional API, and model subclassing. We will learn about all of them.

#### [First approach: Using sequential API](#toc.xhtml_za06)

Keras in Tensorflow 2 provides an API called sequential to develop AI models. This is the widely used option for developing TensorFlow-based models because of its simplicity and ease of use. The sequential API groups a stack of layers into a tf.keras  model. We can add the layers as per our intended model architecture without complex coding. We will create our first model, a three-layer neural network using the Sequential API as shown in the following code:

1. model = tf.keras.models.Sequential()

2. model.add(tf.keras.layers.Dense(128, input_shape=((784, )), activation='relu'))

3. model.add(tf.keras.layers.Dense(128, activation='relu'))

4. model.add(tf.keras.layers.Dense(10))

First, we created the variable model  as the instance of the sequential  class. After that, we can use the add()  function to add the layers of our choice to the model. We added the first layer as a dense  layer having 128 neurons, and a ReLu activation function was applied to each of these neurons. The first layer also mentioned the input shape. The input shape is the shape of the data we will feed to the neural network. As we flattened the 28x28 image matrix into a vector of 784 elements before, the input shape of the first layer would be mentioned as the tuple (784,) inside another tuple.

The second layer we added was another dense  layer with 128 neurons and the ReLu activation function. The third layer had 10 units or neurons, and this is the output layer. Since we have 10 classes to classify in the MNIST dataset, we kept 10 neurons in the output layer.

Once the model is defined, we can see the details of the model using the summary()  function, as shown in the following figure:

![](images/Figure_3.16.png)

Figure 3.16: Model summary

We can see in the preceding figure that the number of total parameters for the first dense layer is 100480\. Since we have 128 units in this layer, each unit or neuron has (100480/128) = 785 parameters. The image vector size is 784, and there is one bias unit – a total of 785 parameters. We must learn the optimal values of these 785 parameters for each neuron. The output of the first layer is 128 (from 128 neurons), and these 128 outputs are given as input to the 128 neurons of the second layer. Since the second layer has 16512 parameters to learn, there are (16512/128) = 129 parameters to learn in each neuron. 128 outputs from the previous layer and one bias unit – a total of 129 parameters. The third layer has 1290 parameters and 10 neurons. Each neuron has (1290/10) = 129 parameters, 128 outputs from the previous layer, and one bias unit. There is a total of 118,282 parameters to learn using this model.

If we want to visualize the model, there is a utility function called plot_model  provided by the Keras API. It also allows saving the model’s visualization as an image file. We need to assign the image file name to the to_file parameter. The image file will be created at the same location in Google Drive where the Colab notebook is located. If the Google Drive is mounted in the notebook, we can also put a different directory path to save the image file. We can set the dpi of the image. The show_shapes  and show_dtype are the two binary parameters used to display the shape information and datatypes on the image. Refer to the following figure:

![](images/Figure_3.17.png)

Figure 3.17: Plotting the model

One interesting thing to observe in the preceding figure is an input  layer added to the model architecture. When the input_shape parameter is passed, Keras creates an input layer before the current layer. We can define an InputLayer  as an entry point of the neural network by adding it to the model architecture. The following code defines the model with the InputLayer:

1. model = tf.keras.models.Sequential()

2. model.add(tf.keras.layers.InputLayer((784,)))

3. model.add(tf.keras.layers.Dense(128, activation='relu'))

4. model.add( tf.keras.layers.Dense(128, activation='relu'))

5. model.add(tf.keras.layers.Dense(10))

Recall that earlier in the Image Pre-processing section, we learned that there are two ways to flatten the image matrix into a vector. We already learned the first method of flattening using NumPy’s reshape() function. We will now learn to do the same thing using the Flatten layer of Keras.

If we use the Flatten layer, we will not perform the flattening action in the image pre-processing step. We will only perform the normalization part and start building the model. The shape of the input is 28x28 and not 784\. We will use a Flatten layer as the first neural network layer with 28x28 as the input shape. The rest of the architecture will remain the same. There will still be two hidden layers with 128 neurons in each and one output layer with 10 neurons. However, we will not mention the input_shape parameter to the first hidden layer this time. Refer to the following code:

1. model = tf.keras.models.Sequential([

2.    tf.keras.layers.Flatten(input_shape=(28, 28)),

3.    tf.keras.layers.Dense(128, activation='relu'),

4.    tf.keras.layers.Dense(128, activation='relu'),

5.    tf.keras.layers.Dense(10, activation='softmax')

6. ])

In the preceding code, we have not used the model.add()  function to add the layers to the sequential stack. Instead, we defined all the layers inside a list and passed the list as the input to the sequential function. Please remember this is another way to define the model using the Sequential API. We can use the model.add()  function or define all the layers together in a list.

The summary function of the model shows the flatten layer. Notice that the flatten layer has no parameters that can be trained. A 2-D array of size 28x28 is simply flattened into a 1-D array of size 784 by this layer. Refer to Figure 3.18:

![](images/Figure_3.18.png)

Figure 3.18: The model summary

#### [Second approach: Using functional API](#toc.xhtml_za07)

We will now learn about the second approach of building models using TensorFlow’s functional API. Functional API is more flexible than sequential API. Sequential API is sufficient with a simple, linear model architecture with one input and output. However, we can use functional API to build complex model architectures having non-linear topology, branches, shared layers, multiple inputs, and multiple outputs.

In sequential API, we have seen that defining an input layer is not compulsory. We can define the input shape to the first layer, and the sequential API creates an input layer implicitly. In functional API, defining the input is important. Remember, TensorFlow recommends using the functional model via the Input function without directly using the InputLayer function. The difference between the Input function and InputLayer function is input creates a tensor object of the given shape. InputLayer is a type of layer that can be used in the sequential stack. We will now define our model using the functional API as shown in  the following code:

1. inputs = tf.keras.Input((784,))

2. hidden_1 = tf.keras.layers.Dense(128, activation='relu')(inputs)

3. hidden_2 = tf.keras.layers.Dense(128, activation='relu')(hidden_1)

4. outputs = tf.keras.layers.Dense(10)(hidden_2)

5. model = tf.keras.Model(inputs=inputs, outputs=outputs)

As shown in the preceding code, first, we defined the Input tensor (not InputLayer) of size (784,). Remember that the input size is (784,) only if input images are flattened using the reshape() function in the pre-processing step. Otherwise, the shape will be (28, 28). Next, we create the first hidden layer hidden_1, as a dense layer of 128 neurons and pass the inputs object to this layer. Similarly, we create the second hidden layer hidden_2, and pass the hidden_1 to it. Then, we create an output layer, a dense layer with 10 neurons, and pass the hidden_2  to it. Please understand here, we are creating each layer as an object of the dense class and passing the previous layer (another object) as the input parameter. Finally, we must define the model object with the inputs and outputs we have already created.

Like the sequential model, we can get the model summary or plot of the model. Refer to Figure 3.19:

![](images/Figure_3.19.png)

Figure 3.19: The summary of the model

#### [Third approach: Using model subclassing](#toc.xhtml_za08)

The third approach to building TensorFlow models is intended for advanced users. The model subclassing approach provides even more flexibility to the developers since it allows a customizable forward pass of the model. Here, we create a custom model class that inherits the tf.keras.Model class. As the subclass of the Keras model, the custom model must override its call() function. As shown in the following code, we need to define the layers required for our target model architecture inside the __init__()  function of the custom class. Then, we implement the model’s forward pass in the call() function. Refer to the following code:

1. class MyModel(tf.keras.Model):

2.   def __init__(self, input_shape, target_classes):

3. # call the parent constructor

4. super(MyModel, self).__init__()

5.  

6. # layer set

7. self.inputs = tf.keras.layers.InputLayer(input_shape)

8.     self.hidden_1 = tf.keras.layers.Dense(128, activation='relu')

9.     self.hidden_2 = tf.keras.layers.Dense(128, activation='relu')

10.     self.outputs = tf.keras.layers.Dense(target_classes)

11.  

12.     def call(self, x):

13.     x = self.inputs(x)

14.     x = self.hidden_1(x)

15.     x = self.hidden_2(x)

16.     x = self.outputs(x)

17.     return x

18.  

19. model = MyModel((784,),10)

As shown in the preceding code, we defined a class called MyModel  that inherits the tf.keras.Model class. The __init__() constructor takes input_shape  and target_classes as input. Inside __init__, calling the super() function makes the child class  MyModel inherit all the functions and properties from its parent class. Next, we defined the set of layers required to build our model. We then implemented the forward pass of the model inside the call()  function. The model was finally instantiated as an object passing the input shape and the number of target classes as parameters.

## [Train and evaluate the ANN model](#toc.xhtml_zh30)

Till now, we have learned different ways of defining the architecture of the ANN model. To train an ANN model, we must compile it, fit the training data, and evaluate it with the test data.

### [Compile the model](#toc.xhtml_zs27)

Once the model architecture is defined, we need to compile it. In this step, we define the optimizer, loss function, metrics, and so on to be used to train the model. The tf.keras.Model class has a method called compile(). We need to call this method, mentioning the parameters of our choice, as shown in the following code:

1. model.compile(

2.     optimizer=tf.keras.optimizers.Adam(0.001),

3.     loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),

4.     metrics=[tf.keras.metrics.SparseCategoricalAccuracy()],

5. )

As shown in the preceding code, we used the Adam optimizer available in tf.keras.optimizers to train the model. We defined the learning rate of the Adam optimizer as 0.001\. As the loss function, we used the SparseCategoricalCrossentropy loss available in tf.keras.losses. We made the from_logits  parameter of this loss function true. It means the predicted value will be a logit tensor and not a probabilistic distribution. We will know more about the significance of the from_logits parameter later in this chapter.

| Note: Detecting handwritten digits is a multiclass classification problem. Hence, we need to use a Categorical Cross-entropy type loss. Since the target variables (y_train and y_test) in this dataset are provided as integers, we must use the SparseCategoricalCrossentropy loss function. If the target variables are provided in one-hot encoded representation, we need to use the CategoricalCrossentropy loss function from tf.keras.losses. For binary classification problems, we use the BinaryCrossentropy loss. |

We also defined the metrics inside the compile() function. The metrics functions are used to evaluate the model’s performance during the training process. The performance indicates the prediction power of the model. Here, we used the SparseCategoricalAccuracy  function available in  tf.keras.metrics. It measures the accuracy of the prediction, that is, the frequency matching with the target value. We are using the sparse categorical one since the target value is given in integer form. The metrics parameter takes a list of the metrics to be considered. Hence, we may put more than one relevant metric if required.

### [Fit the model](#toc.xhtml_zs28)

Once we are done with configuring the model for training using the compile()  function, we need to fit the training data to the model using the fit()  function to start the actual training. The fit()  function takes the input data for training, the target data, the batch size value, the number of epochs to train, validation data, validation steps, steps per epoch, and so on.

Earlier, we learned that optimizers are used in the backpropagation method to train a neural network. They change the weights stepwise to achieve the minimum loss. If an optimizer considers all the input training data to calculate the loss and then updates the weights, it will be quite time-consuming for large datasets. Hence, instead of using all the input data points, the optimizer can use a batch of input data or a sample to update the weights each time. This sample size is given as the batch_size  parameter of the fit() function.

The value of the epochs parameter sets the number of training iterations to be done over the entire training dataset. The performance of the model is expected to be improved after iterating the training dataset multiple times.

As mentioned earlier, there are 60000 training images in the MNIST dataset we are using. If we set the batch_size  value at 60, it will take (60000/60) = 1000 steps to complete one epoch, which is iterating the entire training dataset. We can further reduce the number of steps to complete one epoch by setting the value of the steps_per_epoch  parameter. If the value of steps_per_epoch  is not set, one epoch will complete 1000 steps and iterate the entire training dataset.

The validation dataset is provided to evaluate the loss and model’s performance at the end of each epoch, but this data is never used in training. The validation_split parameter is set to define the percentage of the training data to be used for validation. The validation_steps parameter is set to define the number of samples to draw from the validation data. If the value of the validation_steps  is not set, the entire validation dataset is used to validate the model’s performance after each epoch.

We can set the verbose parameter to print the progress in the training process. We can set the callbacks  parameter with a list of tf.keras.callbacks instances. The callbacks functions allow us to define some actions to be performed during different stages of the training process. We can also define our custom callbacks.

The fit() function returns a record of loss values and metrics values for both the training and the validation sets.

Refer to the following figure, where we used the fit()  function to train the model. We set the verbose  value to 2. As soon as the cell is executed, the epoch-wise progress information is printed:

![](images/Figure_3.20.png)

Figure 3.20: Training the model

As shown in the preceding figure, we set epochs to 50, batch_size to 32, steps_per_epoch to 200, and validation_steps to 50\. We may also experiment with setting some other values to these parameters. We captured the output of the fit()  function to the variable history. Later, we will use this variable to plot the loss values and metrics values.

### [Evaluate the model](#toc.xhtml_zs29)

Since the model is fully trained, we will evaluate it on the test dataset. We need to use the evaluate()  function of the model. This function returns the loss and metrics values for the given input. Refer to the following figure:

![](images/Figure_3.21.png)

Figure 3.21: Evaluating the model

As shown in the preceding figure, we provided the test dataset (x_test and y_test) to the evaluate()  function, and it returned the values of the loss and the metrics (accuracy). Our model can predict handwritten digits with almost 97% accuracy.

We can use the model’s predict()  function to get only the predicted values, as shown in Figure 3.22:

![](images/Figure_3.22.png)

Figure 3.22: Predicting using the model

The predicted values are assigned to the variable y_pred. We can print the first instance of the y_test and y_pred arrays to check if they match or not, as shown in Figure 3.23:

![](images/Figure_3.23.png)

Figure 3.23: Comparing the actual and the predicted values

The first instance of y_test  contains the value 7\. In y_pred, the first instance is another array where the 7^(th) element (array starts at 0^(th) element) has the maximum value of 17.269983\. Hence, this first instance of the y_pred is predicted as 7, and both the predicted and actual values match.

Now, let us dig a bit deeper to understand why the value of y_pred comes in this way. Recall the model architecture that we used for this task. The last layer of the model was a dense  layer having 10 neurons. Though we used the ReLu activation function in the first two layers, we did not use any activation function in the last layer. Now, recall the section on the activation function. We learned if a neuron learns the linear function f(x) = w0 + w1.x1 + w2x2, and applies an activation function g(x), the final output will be y = g(f(x)). Since, in our model architecture, the final layer does not contain any activation function, the output from this layer is just the weighted sum f(x), and the function g(x) was not applied to it. Hence, the output is an array of raw predictions where the value may range from negative infinity to infinity. We need to retrieve the index of the maximum element from this array to get the predicted class. These raw predictions are called logit. Since the last layer returns logits, we had to set the from_logits  parameter of the SparseCategoricalCrossentropy loss to true while defining the model’s compile()  function.

| Note: We may apply a softmax activation function to the last layer. The softmax function converts an array of logits to a probability distribution. If we apply this function to the last layer, we must set the from_logits parameter of the SparseCategoricalCrossentropy loss to False. Then, if we print y_pred, the predictions will be a probability distribution having values ranging from 0 to 1\. The index of the array having the highest probability is to be considered as the predicted class. Also, remember, if we need to solve a regression problem, that is, predicting a single continuous value for every input datapoint, we need to add a single unit at the output layer without any activation function. |

### [Plotting the loss and metrics values](#toc.xhtml_zs30)

We captured the output of the fit() function to a variable called history. This object contains a dictionary, also named history. The keys available in this dictionary are loss, sparse_categorical_accuracy, val_loss, and val_sparse_categorical_accuracy. We can use their values to plot the losses and metrics (accuracy) concerning epochs. Refer to the following code:

1. # Model Accuracy Plot

2. plt.plot(history.history["sparse_categorical_accuracy"])

3. plt.plot(history.history["val_sparse_categorical_accuracy"])

4. plt.title("Model Accuracy Plot")

5. plt.xlabel("Epoch")

6. plt.ylabel("Accuracy")

7. plt.legend(["Train", "Test"], loc="upper left")

8. plt.show()

9.  

10. # Model Loss Plot

11. plt.plot(history.history["loss"])

12. plt.plot(history.history["val_loss"])

13. plt.title("Model Loss Plot")

14. plt.xlabel("Epoch")

15. plt.ylabel("Loss")

16. plt.legend(["Train", "Test"], loc="upper left")

17. plt.show()

The first plot is the plot of accuracy, and we can see how the accuracy values of both the training set and validation set changed concerning epochs during the training process. Refer to the following figure:

![](images/Figure_3.24.png)

Figure 3.24: Accuracy over the epochs

We can see that the accuracy for both the training and validation data improved as the epoch value increased. Towards the end, variations in the values become small.

In the second plot, we can see the change in loss values for both the training and validation datasets. The loss values first decreased drastically and then became stable as the epoch value increased. Refer to the following figure:

![](images/Figure_3.25.png)

Figure 3.25: Loss values over the epochs

These types of visualization are important to understand if the model is overfitting. If the metrics keep on improving in the training dataset but do not improve significantly in the validation dataset, then we may conclude that the model is overfitting on the training dataset.

## [TensorBoard: TensorFlow’s visualization toolkit](#toc.xhtml_zh31)

Instead of plotting the loss and accuracy values using matplotlib, we can also use TensorBoard for the same. TensorBoard is a toolkit provided by TensorFlow that is used for visualization and other measurements necessary for developing AI applications. TensorBoard helps to visualize the loss and accuracy metrics, change of weights, and biases of the neural networks over the epochs, the model graph, the dataset, and so on.

To use the tensorboard, we need to first load the tensorboard notebook extension as shown below:

1. %load_ext tensorboard

TensorBoard creates logs to store the results for visualization and measurements. We need to first remove any logs created from previous runs, as shown below:

1. !rm -rf ./logs/

We need to create a TensorBoard callback function named tf.keras.callbacks.TensorBoard to create and store the logs for further measurements and visualization. We will define the log directory and pass that to the callback. We will also define the histogram frequency at which the weights of models will be computed for histogram visualization. The callback function needs to be passed as a list to the callbacks parameter of the model’s fit() function. Refer to the following figure:

![](images/Figure_3.26.png)

Figure 3.26: Training the model using the TensorBoard callback

Now we can start the TensorBoard from the notebook using the %tensorboard command mentioned below:

1. %tensorboard --logdir logs

In the TensorBoard dashboard, there are different tabs for different visualizations:

The TIME SERIES tab visualizes how the loss, metrics (accuracy), weights, and biases of the layers of the neural network change over the epochs and iterations. Refer to the following figure:

![](images/Figure_3.27.png)

Figure 3.27: The TIME SERIES tab

The SCALARS tab visualizes the loss and any metric (sparse categorical accuracy in this case) values over the epochs and iterations. These plots are similar to what we created earlier using matplotlib and observed in the Time Series tab. Refer to the following figure:

![](images/Figure_3.28.png)

Figure 3.28: The SCALAR tab

The GRAPHS tab visualizes the graph of the neural network model. Apart from the base model structure, the visualization also reveals how different metrics and optimizers are used in the model. Refer to the following figure:

![](images/Figure_3.29.png)

Figure 3.29: The GRAPHS tab

| Note: Please observe in Figure 3.26 that we set the verbose value of the model’s fit() function at 1\. If verbose is not set at 1, the GRAPHS tab of the TensorBoard dashboard will not be able to render the graph details. As of now, this is a known issue of TensorFlow and is yet to be fixed. So, please use verbose = 1 till the time this issue is fixed. |

The DISTRIBUTIONS and HISTOGRAMS tabs show quite similar content but with different kinds of visualizations. They show the distribution of the weights and biases of the layers of the neural network over the epochs. We can verify that the weights and biases are changing expectedly. Refer to Figure 3.30:

![](images/Figure_3.30.png)

Figure 3.30: The DISTRIBUTIONS tab

Refer to the following figure:

![](images/Figure_3.31.png)

Figure 3.31: The HISTOGRAMS tab

## [Hyperparameter tuning](#toc.xhtml_zh32)

We have built a fully functional AI model that can recognize handwritten digits with satisfactory accuracy. The model architecture that we used had two hidden layers and one output layer. The hidden layers contain 128 neurons or units each. For optimization, we used an Adam optimizer with a learning rate of 0.001. However, this model architecture and the optimizer may not be the best choice. We could add more layers, more neurons, and a different optimizer to receive better performance. We can try different options before we finalize the model architecture, and this process is called hyperparameter tuning. The hyperparameters are of two types: the model level hyperparameters (such as the number of layers, number of neurons, and so on) and the algorithm level hyperparameters (such as learning rate, optimizer algorithm, and so on). In TensorFlow, we can use a library called Keras Tuner for hyperparameter tuning. This library does not come default with Google Colab. Hence, we need to install it first by running the following mentioned pip command in a notebook cell:

1. !pip install keras-tuner

Once this library is installed, we can import the library using the following command:

1. import keras_tuner as kt

For tuning the model, we need to define the search space for the hyperparameter search. We will create a function to build the model architecture by searching the defined hyperparameter space as shown below:

1. def build_model(hp):

2.    model = tf.keras.models.Sequential()

3.    model.add(tf.keras.layers.InputLayer((784,)))

4.  

5.    hp_layers = hp.Int('layers', min_value=2, max_value=4, step=1)

6.    hp_units = hp.Int('units', min_value=128, max_value=512, step=128)

7.    hp_activations = hp.Choice('activation', ['relu', 'tanh'])

8.  

9.    for i in range(hp_layers):

10. model.add(tf.keras.layers.Dense(units=hp_units, activation=hp_activations))

11.  

12.    model.add(tf.keras.layers.Dense(10))

13.  

14.    hp_learning_rate = hp.Choice('learning_rate', values=[0.01,0.001, 0.0001])

15.  

16.    model.compile(optimizer=tf.keras.optimizers.Adam(learning_rate=hp_learning_rate),

17.    loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),

18.    metrics=['accuracy'])

19.  

20.    return model

As shown in the preceding code, we defined a sequential model and added the input layer as before. We created the hyperparameter search space for the number of layers, number of units, and activation functions. The Int()  method samples the hyperparameter values from the given min_value to max_value increased by step. The Choice()  method samples the values from the given list. We added the layers to the sequential model sampled from the defined hyperparameter space. The number of units, the activation function in each layer, and learning rate values are also taken from the defined space.

We started the Keras tuner to perform the hyperparameter tuning with the hyperband tuner, as shown below code. Besides the Hyperband, the Keras Tuner also provides RandomSearch, BayesianOptimization, and Sklearn tuners. Refer to the following code:

1. tuner = kt.Hyperband(build_model,

2.    objective='val_accuracy',

3.    max_epochs=10,

4.    directory='proj_dir',

5.    project_name='mnist')

We set the value of the maximum number of epochs to train one model in the max_epochs parameter. Details of the hyperparameter tuning trials are stored in the directory name given.

We can start the training process with the hyperparameter search, as shown below code. Once the process is completed, we will capture the values of the best hyperparameters using the get_best_hyperparameters() function:

1. tuner.search(x_train, y_train, epochs=50, batch_size=32, steps_per_epoch=200,

2.    validation_split=0.2)

3.  

4. best_hps = tuner.get_best_hyperparameters(num_trials=1)[0]

We can retrieve the best value of each hyperparameter as shown in Figure 3.32:

![](images/Figure_3.32.png)

Figure 3.32: Best values of the hyperparameters

Once the best values are known, we can create our model again with these optimum values to get the best result.

## [Saving and loading TensorFlow models](#toc.xhtml_zh33)

Training a deep learning model with lots of data is a time-consuming affair. Hence, we may need to save the model during or after the training to resume working with it later, whenever required.

### [Saving and loading a model during training](#toc.xhtml_zs31)

If we want to save and load a model during the training process, we can use a callback function called ModelCheckpoint, available in tf.keras.callbacks. In this callback function, we need to provide the path where the model will be saved using the filepath parameter. We can save the entire model or only the model weights by setting the value of the parameter save_weights_only to false or true. When we save the entire model, the architecture of the model, the weights, the training configuration, the loss function, the state of the optimizer, and so on, everything will be stored. We will save only the checkpoints of the best model.

Once the model architecture is defined and the model is compiled, we can create the ModelCheckpoint callback and use it inside the model’s fit()  function to train. Refer to the following figure:

![](images/Figure_3.33.png)

Figure 3.33: ModelCheckpoint callback

As shown in Figure 3.33, once the training process is completed, we can click on the Files button present on the left-hand side of the notebook (shown with the red arrow) to see that checkpoint files are created.

Once the model object is saved, we can load it again in the memory. As shown in Figure 3.33, we saved only the weights of the model by setting the value of the save_weights_only parameter to true in the ModelCheckpoint  callback function. If we save only the weights, we need to define the architecture and compile the model before loading the weights from the checkpoint. Thus, we skip the training process. But, if we save the entire model inside the checkpoint directory (by setting the save_weights_only to False), we do not need to define the architecture and compile the model. We can load it directly. Both ways are shown in the following figure:

![](images/Figure_3.34.png)

Figure 3.34: Loading weights and the entire model

### [Saving and loading a model after training](#toc.xhtml_zs32)

We can save the model any time after the training process using the save()  function, as shown in the following command:

1. model.save("mnist_model")

After running the above line of code, if we click the file button of the notebook (as shown in Figure 3.33), we can see that a directory called mnist_model has been created to store the model.

We can load the model using the load_model() function, as shown in Figure 3.34.

| Tip: To save the model checkpoints permanently, we must save them to Google Drive. We need to mount the Google Drive to Colab, as learned in Chapter 2, and give the checkpoint file path of Google Drive to the callback function. Otherwise, checkpoint files will be deleted once the notebook runtime is terminated. |

## [Conclusion](#toc.xhtml_zh34)

This chapter has taken us through the exciting journey of designing our very first neural network model. We learned to build an artificial neural network from scratch using TensorFlow 2\. We learned different ways to define the model architecture, train a model, and save the model for use in the future. As we move forward in our journey into the world of artificial neural networks, the knowledge and skills acquired in this chapter will serve as a strong foundation. The journey continues, and with each step, we inch closer to mastering the art of artificial intelligence and deep learning.

In the next chapter, we will learn about Convolutional Neural Networks (CNN) and do hands-on to develop our first CNN.

## [Points to remember](#toc.xhtml_zh35)

*   ANN can be constructed by defining the model’s layers, activation functions, and loss functions. Activation functions play a crucial role in introducing non-linearity to the model. Selecting an appropriate loss function and optimizer is essential for training a neural network effectively.
*   With the model in place, we can tackle the critical aspects of training and evaluation, understanding how to optimize our model’s performance through techniques such as backpropagation and gradient descent.
*   TensorFlow and Keras are powerful tools for building and training neural networks. There are three distinct approaches to designing neural network models in TensorFlow: the Sequential API, the Functional API, and Model Subclassing. Each method allows us to tailor our models to specific requirements and complexities.
*   We can train, compile, and evaluate our neural network models, taking into account various metrics and loss functions to gauge their performance accurately.
*   The hyperparameter tuning technique can find the combination of the best hyperparameters for the model. Through systematic experimentation and parameter adjustments, different hyperparameters impact the model’s accuracy and efficiency.
*   TensorBoard, TensorFlow’s visualization toolkit, helps us visualize and analyze the training process, making it easier to identify and rectify any issues that might arise.
*   A trained model object can be saved into a file for future usage and can be loaded from that file.

## [References](#toc.xhtml_zh36)

*   TensorFlow official documentation: https://www.tensorflow.org/
*   TensorFlow loss functions: https://www.tensorflow.org/api_docs/python/tf/keras/losses
*   TensorFlow activation functions: https://www.tensorflow.org/api_docs/python/tf/keras/activations
*   TensorFlow optimizers: https://www.tensorflow.org/api_docs/python/tf/keras/optimizers
*   TensorFlow metrics: https://www.tensorflow.org/api_docs/python/tf/keras/metrics
*   TensorFlow callbacks: https://www.tensorflow.org/api_docs/python/tf/keras/callbacks
*   TensorBoard official documentation: https://www.tensorflow.org/tensorboard
*   TensorFlow Keras tuner: https://www.tensorflow.org/tutorials/keras/keras_tuner
*   Homepage of MNIST dataset: http://yann.lecun.com/exdb/mnist/

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 4
Explore Designing CNN with TensorFlow](#toc.xhtml_zc04)

## [Introduction](#toc.xhtml_zh37)

Computer vision enables computers to derive meaningful information from digitalized visual inputs (images, videos, and so on) and make decisions accordingly. Computer vision has become ubiquitous in our day-to-day life. Be it suggestions of tagging friends on social media, face unlock in mobile phones, barcode scanners, self-driving cars, analyzing MRI and X-ray images in healthcare, or aerial surveillance using a drone’s computer vision is everywhere. CNNs are useful in various image analysis tasks such as image classification, image segmentation, object detection, and so on. CNNs can detect patterns in complex image data and learn from them. CNN models are very customizable, making them well-suited for various image-processing applications. CNNs have completely changed the computer vision landscape and are still advancing image processing and analysis. Working in the fascinating and rapidly developing field of computer vision requires understanding CNN principles, regardless of your background as a student, researcher, developer, or data scientist.

## [Structure](#toc.xhtml_zh38)

In this chapter, we will cover the following topics:

*   Introduction to convolution neural network
*   CNN architecture
*   Generalization techniques
*   Building with TensorFlow
*   Standard CNN architectures

## [Objectives](#toc.xhtml_zh39)

In this chapter, we will start our journey for an important application of AI called image classification. We will learn about Convolutional Neural Networks (CNN), which are prevalently used for image classification tasks. We will learn about the architecture of a CNN model, different techniques for generalizing CNN models, and building CNNs using the TensorFlow 2 library. We will learn about some standard CNN architectures and implement them using readymade, pre-trained CNN models available in TensorFlow.

## [Introduction to convolutional neural network](#toc.xhtml_zh40)

We built a fully connected artificial neural network in Chapter 3, Design My First Neural Network Model. Convolutional neural network, or CNN, is another type of artificial neural network particularly well suited for computer vision applications.

The organization of the visual cortex in the human brain inspires the architecture of CNN. The research in computer vision can be traced back to the 1950s when the research got traction in the 1980s. Yann LeCun, the VP and chief AI scientist at Meta (as of 2023), is considered one of the godfathers of deep learning. He invented a convolutional neural network for handwriting recognition. Since then, CNN has come a long way, and researchers have proposed several advanced architectures that dramatically improved computer vision.

### [The intuition behind the CNN](#toc.xhtml_zs33)

In Chapter 3, Design My First Neural Network Model, we learned to build a fully connected, feed-forward ANN to classify handwritten digits. We must notice one fundamental problem in using a fully connected ANN for image classification. We flattened our input image to convert its matrix-like structure to a vector, and the vector was the input to the fully connected ANN. Since each grayscale image was a matrix of 28x28, the flattened vector had (28 x 28 =) a total of 784 elements. In real life, images may not have such small sizes always. If the size of a grayscale image is 128x128, the input size will be 16,384. The size of a color image (RGB image) will be 128x128x3 = 49,152\. If we keep 1000 neurons in the first hidden layer, there will be 49 million weights to be trained. That high dimension of the input makes the model bulky, and it takes longer to train such a model, making it unsuitable for scaling.

On the other hand, a CNN does not need the matrix to be converted into a vector, and CNN works best on a matrix or grid-like input structure. It scans through the input image and identifies and extracts its best features without manual intervention. Extracting significant features from the spatial type data (such as images) is the biggest strength of CNNs.

## [CNN architecture](#toc.xhtml_zh41)

A typical CNN architecture consists of four important layers:

*   The convolution layer,
*   The ReLu layer,
*   The pooling layer, and
*   The fully connected layer.

### [The convolution layer](#toc.xhtml_zs34)

A convolution layer accepts the image input in matrix form. The values present in the matrix are the pixel values of the image. We can consider it a grid and represent it as a NumPy 2-dimensional array. Please refer to the following figure:

![](images/Figure_4.1.png)

Figure 4.1: Input image as a matrix

As shown in Figure 4.1, the input image contains digit 4\. We can consider the image as a matrix having a size of 5x5\. Based on the color used in the image, the pixel values appear in the matrix or grid. The value 0 stands for black, and 255 stands for white.

The convolution layer uses filters or kernels on the matrix to extract elementary visual features (such as vertical edges, horizontal edges, corners, endpoints, textures, and so on) from the image.

#### [Filter or kernel](#toc.xhtml_za09)

A filter is a matrix or grid having a size much smaller than the actual size of the input image matrix. This filter matrix scans through the image matrix from left to right, top to bottom, and extracts the important features by detecting the changes in the intensity of the pixel values. During the scanning, where the filter gets overlapped on a portion of the image, the values in the filter matrix are multiplied elementwise by the values present in that portion of the image matrix. The products are then summed and stored in an output matrix. The complete process of making the elementwise matrix multiplication and sum during scanning is called convolution, denoted by the symbol (*). Refer to the following figure:

![](images/Figure_4.2.png)

Figure 4.2: The convolution operation

As shown in Figure 4.2, we are convolving a filter having a size of 3x3 on the input image having a size of 5x5. The first convolution starts at the image’s top-left corner, and the filter overlaps the image at that part and performs elementwise product and sum. The result is calculated as 255, updated as the first element in the output matrix. The filter moves towards the right by one-pixel space, overlaps the image, and performs elementwise product and sum. The resultant value is zero and is updated as the output matrix’s second element. This way, the filter slides from left to right, top to bottom, and performs the convolution operation or elementwise product and sum. The final output matrix having a size of 3x3 appears as shown in the following figure:

![](images/Figure_4.3.png)

Figure 4.3: The final output matrix

However, what happens if the image is a color image? Unlike a grayscale image, a color image has three channels: red, green, and blue or RGB. That means there will be three matrices of pixels for each image. A color image is represented using a 3D tensor, and these three dimensions are height, width, and number of channels of the image.

When we convolve a filter on a color image, the filter is also a 3D tensor. That means if we define a filter having a size of 5x5 in the convolution layer, the filter gets the size of 5x5x3 for the three channels of the color image. During the convolution, each channel of the filter performs elementwise product and sum with each channel of the input image. These summation results from all the channels are further summed together.

Since we sum up the elementwise product and the results from all three channels, we get a 2D tensor. If there are multiple filters to convolve, the output 2D tensors received from each filter are stacked together to form a 3D output. Please remember the last dimension of the 3D output generated after each convolution layer is the number of filters in that layer.

| Note: Whenever we run a code sample in this chapter, the necessary libraries are assumed to be imported initially. For example:1. import tensorflow as tf2. import numpy as np3. import matplotlib.pyplot as plt |

In TensorFlow 2, we can create our CNN model using the convolution layer Conv2D available in tf.keras.layers. We can define the number of filters and the kernel size while creating a Conv2D layer, as shown in the following code:

1. inputs = tf.keras.Input((28,28,3))

2. conv_1 = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3))(inputs)

We must observe that the output size is always reduced after the convolution operation. If we have multiple convolution layers in a deep network, the image size will shrink after every convolution stage and may even be reduced to a 1x1 matrix. A very small image does not contain valuable features for further analysis. To control this reduction of the input matrix size, a technique called padding is used in CNN.

#### [Padding](#toc.xhtml_za10)

Padding means surrounding a matrix with a dummy value. Padding is required in CNNs for preserving spatial dimensions. CNNs perform convolutions by sliding a filter/kernel over the input image. Without padding, as the filter moves across the image, the spatial dimensions of the feature map decrease. In deeper layers, the reduction in spatial dimensions can result in very small feature maps, making it difficult to capture and preserve meaningful patterns. Padding helps preserve the spatial dimensions of the input, especially at the edges, by adding extra pixels around the image. Also, without padding, the convolutional filter convolves or scans through the border pixels a lesser number of times than the non-border pixels, resulting in a loss of information.

In most cases, the value for the padding is set to zero, called zero-padding. During the convolution process, these zero values will be elementwise multiplied by the filter matrix and will not affect the final sum. We can add zero padding to the image matrix shown in Figure 4.1. Refer to the following figure:

![](images/Figure_4.4.png)

Figure 4.4: Convolution with zero-padding

As shown in Figure 4.4, we have added zero padding surrounding the input image. The original image with a size of 5x5 now produces an input of 7x7\. If we convolve the same filter across this input matrix, the final output appears as a matrix having a size of 5x5\. We can see the size of the output matrix, and the size of the original image matrix are the same (5x5). Thus, by padding, we can control the output size.

In TensorFlow 2, we can define the padding option while adding a Conv2D  layer to the model. There are two options to be set for the parameter padding. If the padding  value is valid, then no padding will be used, and if the value is set as the same, zero padding will be used. Refer to the following code:

1. inputs = tf.keras.Input((28,28,3))

2. conv_1 = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(inputs)

#### [Striding](#toc.xhtml_za11)

The striding refers to the filter’s movement across the input image. We know the filter scans through the image from left to right and top to bottom. By default, the filter moves one pixel of distance horizontally and vertically. However, the striding can be changed too. We can define the number of pixels to move by the filter. If the stride value is set to 2, the filter will move by 2 pixels in horizontal and vertical directions every time. Higher striding helps to reduce the input image size quickly. Refer to the following figure:

![](images/Figure_4.5.png)

Figure 4.5: Striding

The sliding of the filter across the image matrix with different striding values is shown in Figure 4.5. Striding 2 reduces the output size more than striding 1.

In TensorFlow 2, we can define the stride value to the Conv2D  layer. The stride value needs to be set as a tuple of two integers specifying the strides of the convolution toward vertical and horizontal directions. Refer to the following code:

1. inputs = tf.keras.Input((28,28,3))

2. conv_1 = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same', strides=(1, 1))(inputs)

The number of filters present in a convolution layer, the stride, and padding values can be determined using hyperparameter optimization as learned in Chapter 3, Design My First Neural Network Model.

### [The ReLu layer](#toc.xhtml_zs35)

In a CNN, the convolution layer is followed by a Rectified Linear Unit (ReLu) activation layer to introduce non-linearity. Once we get the convolution output, the ReLu activation function must also be applied elementwise. The ReLu layer does not change the size of the image.

In TensorFlow 2, we can add an activation layer while defining the function. Refer to the following code:

1. inputs = tf.keras.Input((28,28,3))

2. conv_1 = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(inputs)

3. act_1 = tf.keras.layers.Activation("relu")(conv_1)

As shown above, we added an activation layer having a ReLu activation function.

### [The pooling layer](#toc.xhtml_zs36)

The pooling layer scans the input image like the convolution filters from left to right and top to bottom. However, unlike any elementwise product, it takes the summarized value of the underlying pixels at every position. The summary is calculated in one of the two ways mentioned:

*   Max-pooling: It takes the maximum of the underlying pixel values.
*   Average-pooling: It takes the average of the underlying pixel values.

Thus, the pooling layer reduces the size of the input matrix while keeping the most important features for further processing. Like the convolution layer, we can also define the padding and stride for the pooling layer. Refer to the following figure:

![](images/Figure_4.6.png)

Figure 4.6: Max pooling operation

We can see a 2x2 max pooling operation on a resultant matrix in Figure 4.6. The pooling kernel scans the image and takes the maximum from the overlapped values. The figure shows that the first pooling happens by taking the maximum value as 255 from the four values (255, 0, 255, and 255).

Pooling makes the feature representation location invariant by subsampling or downsampling the features. That means even if the same object on different images changes the location, pooling still captures the most important features to classify that object.

In TensorFlow 2, we can add the pooling operation to the model as layers. In tf.keras.layers, we have the MaxPooling2D layer to be used for max pooling. For average pooling, we can use the AveragePooling2D layer. We need to add the pooling layer after the Conv2D  layer in the model, as shown in the following code:

1. inputs = tf.keras.Input((28,28,1))

2. conv_1 = tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same')(inputs)

3. act_1 = tf.keras.layers.Activation("relu")(conv_1)

4. pool_1 = tf.keras.layers.MaxPooling2D(pool_size=(2, 2), strides=(1, 1), padding='valid',)(act_1)

As shown above, we have set the pool_size, stride, and padding values for the max pooling layer. If stride is explicitly not defined, it takes the value of the pool_size.

With  the  multiple numbers of convolution layers followed by activation function and pooling layers, we can extract low to higher levels of features from an image sequentially.

### [The fully connected layer](#toc.xhtml_zs37)

This layer is the same as the fully connected ANN we learned in Chapter 3, Design My First Neural Network Model. Once the convolution and pooling layers reduce the size of the input dimensions and extract a matrix of valuable features from the image, the fully connected layers are used to perform the final analysis. We must perform a flatten operation before feeding the data to the first fully connected layer.

## [Generalization techniques](#toc.xhtml_zh42)

Once we train a deep neural network with the training dataset, the model should also perform satisfactory predictions on unseen test datasets. The training and test datasets are assumed to be drawn from the same distribution. Generalization is a model’s ability to predict well on new, unseen data. Whenever we build a neural network model, our aim should be to make the learning as generalized as possible.

Two things that cause poor generalization of the learning process are overfitting and underfitting. In the case of overfitting, the model learns so minutely from the training data that its performance score in training data remains high. Still, it needs to predict from the unseen test data satisfactorily. We call that model having high variance and low bias. If the model is underfitting, it fails to learn properly from the data, and its performance could be better with training and test data. We call that model having high bias and low variance. A good fit model is always desired that can balance bias and variance. We will see how to handle this bias-variance trade-off in our deep neural networks.

### [Handling overfitting](#toc.xhtml_zs38)

Overfitting is a common phenomenon in neural network models, and deep neural networks are quite susceptible to overfitting due to the complexity of the model architecture. Different techniques to handle overfitting in a deep neural network include redefining the model’s architecture, regularizations, dropout, data augmentation, early stopping, and so on.

#### [Redefining the model’s architecture](#toc.xhtml_za12)

If a model overfits, we need to revisit the model’s architecture. A model with very deep architecture can easily overfit. To handle overfitting in neural networks, one common approach is to simplify the model architecture by reducing the number of layers or the number of neurons in each layer. A simpler model is less likely to overfit, as it has fewer parameters to learn and is less prone to capturing noise in the training data. We can also apply hyperparameter optimization to choose the optimal number of layers and neurons.

Instead of using a single train-test split, we should perform cross-validation to evaluate the model’s performance on multiple data splits. This provides a more reliable estimate of the model’s generalization ability and helps identify overfitting.

It is important to strike a balance between model complexity and the amount of available data. While making the model simpler can help reduce overfitting, an excessively simple model may result in underfitting. We need to experiment with different architectural changes, monitor the model’s performance, and select the configuration that achieves the best trade-off between bias and variance.

#### [Regularizations](#toc.xhtml_za13)

Regularization techniques control the model’s complexity by penalizing the highly complex models. In Chapter 3, Design My First Neural Network Model, we learned that each neuron in an ANN tries to fit a linear classifier to the data, and it learns the weighted sum of the input features. The regularization techniques shrink or penalize the weights having a high magnitude of the linear model. There are two types of regularizations: L1 regularizations and L2 regularizations, as discussed below:

*   L1 regularization or Lasso regression: This technique shrinks the absolute value of the weights. It can even completely remove unimportant features by zeroing their weights or coefficients. We need to set the value of a parameter called the regularization factor, and this value decides the amount of penalty to be computed.
*   L2 regularization or Ridge regression: This technique shrinks the squared value of the weights. Here, we also need to set the regularization factor.

We can also combine both L1 and L2 regularizations in a single model. While building neural network models, if we need to define regularization, we can do that at every layer. The TensorFlow layers provide options for setting the regularizations using the kernel_regularizer  and bias_regularizer options. Refer to the following code:

1. inputs = tf.keras.Input((28,28,1))

2. conv_1 = tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same', kernel_regularizer="L1L2")(inputs)

As shown above, we added an L1L2 regularizer (a combination of L1 and L2 regularizers) as kernel_regularizer to the Conv2D layer. In the same way, we can add regularizers to the fully connected dense  layers, too.

As shown in the following code, we can add the regularizers with the exact regularization factor to be used from tf.keras.regularizers:

1. inputs = tf.keras.Input((28,28,1))

2. conv_1 = tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same', kernel_regularizer=tf.keras.regularizers.L1L2(0.01, 0.01))(inputs)

In the above code, we added the L1L2 regularizer with an L1 regularization factor of 0.01 and an L2 regularization factor of 0.01.

#### [Dropout](#toc.xhtml_za14)

Dropout is also a regularization technique that prevents overfitting by randomly shutting down some neurons during training. Dropouts create a simpler model architecture by making fewer neurons active in each forward pass.

In TensorFlow, dropout can be considered as a layer. We can add a dropout layer after the target layer where we want to apply dropout. For example, if we wish to add a dropout to a convolution layer, we will simply add a dropout layer after the convolution layer. We need to set the value of a parameter called the rate of the layer. The dropout rate is the probability of neurons or units being dropped out during training time in every iteration. Neurons are not dropped out during inference time. Refer to the following code:

1. inputs = tf.keras.Input((28,28,1))

2. conv_1 = tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same', kernel_regularizer="L1L2")(inputs)

3. act_1 = tf.keras.layers.Activation("relu")(conv_1)

4. pool_1 = tf.keras.layers.MaxPooling2D(pool_size=(2, 2), strides=(1, 1), padding='valid',)(act_1)

5. do_1 = tf.keras.layers.Dropout(0.6)(pool_1)

As shown above, we added a dropout layer with a 0.6 rate. In the same way, we can add dropout after the dense  layers, too.

#### [Data augmentation](#toc.xhtml_za15)

We can reduce model overfitting by adding additional training data. Data augmentation is a technique to add new data points artificially. New data points are created by adding different transformations to the existing data points, such as flipping, scaling, rotating, shearing, and so on.

TensorFlow provides several augmentation and data pre-processing methods as layers. Some of the layers available in tf.keras.layers  and used in data augmentation are RandomCrop, RandomFlip, RandomTranslation, RandomRotation, RandomZoom, CenterCrop, RandomHeight, RandomWidth, RandomContrast, and so on. We can use these layers in two ways: Augmentation during training the model and augmentation before training the model.

A simple example of using the RandomFlip  layer to flip the image is shown in the following figure. This image is taken from the CIFAR-10 dataset:

![](images/Figure_4.7.png)

Figure 4.7: Example of using the RandomFlip layer

As shown in Figure 4.7, we created a sequential  object or model and added the RandomFlip  layer. We then fed a single image as input to the model. We reshaped the image to add the channel information as the third dimension. We plotted the original and flipped images side by side for visualization.

Augmentation during training of the model

Similar to building an ANN model, we can develop a sequential stack of different augmentation layers as part of the actual model. In this way, augmentation layers synchronously work along with the model training. When the model is saved, augmentation layers are also saved, just like the layers of the main model. Refer to the following code:

1. model = tf.keras.Sequential()

2. model.add(augmentation)

3. model.add(tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same'))

4. model.add(tf.keras.layers.Activation("relu"))

5. model.add(tf.keras.layers.MaxPooling2D(pool_size=(2, 2), strides=(1, 1), padding='valid',))

6.  

7. model.add(tf.keras.layers.Conv2D(16, (3, 3), padding='same'))

8. model.add(tf.keras.layers.Activation("relu"))

9. model.add(tf.keras.layers.MaxPooling2D(pool_size=(2, 2)))

10.  

11. model.add(tf.keras.layers.Flatten())

12. model.add(tf.keras.layers.Dense(512, activation='relu'))

13. model.add(tf.keras.layers.Dense(512, activation='relu'))

14. model.add(tf.keras.layers.Dense(10, activation='softmax'))

We added augmentation  at the beginning as part of the main model.

Augmentation before training the model

We can add the augmentation separately to the dataset during the image pre-processing time. Thus, the augmentation can run on the CPU while the training of the main model runs on the GPU asynchronously.

To apply this data augmentation method, we need to understand the concept of the TensorFlow dataset, and we will discuss it in detail in the next section. Currently, we need to create TensorFlow datasets from the training and test data, as shown in the following code:

1. train_ds = tf.data.Dataset.from_tensor_slices((x_train, y_train))

2. test_ds = tf.data.Dataset.from_tensor_slices((x_test, y_test))

3.  

4. train_ds = train_ds.batch(32).map(lambda x,y:(augmentation(x), y),

5. num_parallel_calls=tf.data.AUTOTUNE)

6.  

7. test_ds = test_ds.batch(32)

As shown above, we used from_tensor_slices function of the TensorFlow dataset to create the Dataset from NumPy arrays of features and labels. We created a batch of 32 data points to run the training and test in batch and mapped augmentation to the feature matrix. The value of the num_parallel_calls is set to tf.data.AUTOTUNE indicates that batches will be computed asynchronously in parallel, and the number of parallel calls is set dynamically per the available computation resource. We can observe that we applied augmentation only on the training dataset, not the test dataset. We do not need to add any augmentation layer to the model.

#### [Batch normalization](#toc.xhtml_za16)

Batch normalization^([1](#chap04.xhtml_footnote-059)) is not exclusively used for handling overfitting but weakly helps regularization. While training a neural network, we generally prefer to feed the input data to the model in batch. We also perform normalization as a pre-processing step before giving the input to the model. Batch Normalization normalizes a batch of data inside a neural network, and it is most useful in deep neural network models to make learning faster.

We perform several operations on the input data in a neural network model. We optimize the weights to calculate the weighted sum of the input features. Then, for non-linearity, activation functions are applied to the data. Due to all these mathematical operations, in a very deep neural network architecture, the input data distribution gets changed in later layers of the models. Hence, the initial and later layers get data from different distributions in a deep neural network model. This problem is called internal covariant shift. The batch normalization process mitigates this problem of internal covariate shift. It applies a transformation to the minibatch data that maintains the mean close to zero and the standard deviation close to 1 and accelerates the learning.

In TensorFlow, the batch normalization process is available as a layer. We must add BatchNormalization from tf.keras.layers to a neural network model. In general, we apply a BatchNormalization layer before applying the activation layer. Refer to the following code:

1. inputs = tf.keras.Input((28,28,1))

2. conv_1 = tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same', kernel_regularizer='L1L2')(inputs)

3. bn_1 = tf.keras.layers.BatchNormalization()(conv_1)

4. act_1 = tf.keras.layers.Activation("relu")(bn_1)

5. pool_1 = tf.keras.layers.MaxPooling2D(pool_size=(2, 2), strides=(1, 1), padding='valid',)(act_1)

6. do_1 = tf.keras.layers.Dropout(0.6)(pool_1)

As shown above, we added the BatchNormalization layer after the Conv2D layer and before applying the activation.

### [Handling underfitting](#toc.xhtml_zs39)

A neural network model may underfit when it fails to capture the underlying patterns and complexities in the training data. Underfitting occurs when the model is too simple or cannot learn from the data effectively. Like an overfitted model, an underfitted model is also not desirable. Underfitting can happen for several reasons:

*   Insufficient model complexity: If the neural network model is not capable enough to represent the underlying relationships in the data, it may struggle to learn and generalize well. For example, using a shallow network with a small number of layers or a low number of neurons per layer can limit the model’s capacity, leading to underfitting.
*   Insufficient training: Underfitting can occur if the model is not trained for a sufficient number of iterations or epochs. Neural networks require an adequate amount of training to adjust their weights and biases to the data. If the model stops training too early, it may not converge to an optimal solution.
*   Limited training data: When the training dataset is small or lacks diversity, the model may not encounter enough variations and patterns to learn from. In such cases, the model may not generalize well to unseen data, resulting in underfitting.

To identify underfitting issues, we can consider the following indicators:

*   Training performance: If the model’s training performance fails to improve significantly, it suggests that the model is struggling to fit the training data properly. This may indicate underfitting.
*   Validation performance: If the model performs poorly on the validation set or a separate test set, it indicates a lack of generalization ability. Underfitting models often exhibit low performance or high error rates on unseen data.

To handle an underfitting condition, some basic approaches we may try are:

*   Making the model architecture more complex by adding more layers and neurons. One of the main reasons for a model to be underfitted is that the model with a simpler architecture probably cannot capture the complex relationships in data. We may also increase the number of filters in the convolution layers in CNN.
*   We may try to train the model longer by increasing the number of epochs.
*   We may try to add more data points for training and adjust regularization.

## [Building with TensorFlow](#toc.xhtml_zh43)

We have learned about using different CNN layers, generalization techniques, and so on from the TensorFlow library. Apart from the model architecture, there are some additional things that we need to learn to build the models efficiently with TensorFlow. We will discuss those in the upcoming topics.

### [TensorFlow dataset](#toc.xhtml_zs40)

A machine learning model learns from data. The more data, the better the learning. While working with neural networks, we often may face very large datasets. Due to the large size, the entire datasets may not be loaded to the memory (RAM) to train the model. TensorFlow provides an API called dataset to handle large sets of input data. It helps to read the data in a streaming fashion and train the model accordingly, so loading the entire dataset to memory is never required. We can also perform data transformations while creating the datasets.

If we have a set of data files, we can create a TensorFlow dataset from them while matching a pattern. Refer to the following code, where we will build a dataset from all the CSV files stored at some path:

1. ds = tf.data.Dataset.list_files("/path/to/csv/files/*.csv")

We have already seen creating datasets from NumPy arrays using the from_tensor_slices  function.

We can create datasets from the image directory using a utility function called image_dataset_from_directory. Using this function, we can create the training and test/validation datasets from the directory. Refer to the following code:

1. from tensorflow.keras.utils import image_dataset_from_directory

2.  

3. image_directory = "./input_data/images/"

4.  

5. train_dataset = image_dataset_from_directory(

6. directory = image_directory,

7. label_mode = "int",

8. validation_split = 0.3,

9. subset = "training",

10. image_size = (28, 28),

11. batch_size = 64)

12.  

13. validation_dataset = image_dataset_from_directory(

14. directory = image_directory,

15. label_mode = "int",

16. validation_split = 0.3,

17. subset = "validation",

18. image_size = (28, 28),

19. batch_size = 64)

As shown above, the image_dataset_from_directory  function takes the image directory path as input. The images are all stored in this directory. We also need to mention label_mode. When the label_mode  is int, it means labels are given as integers. We need to use SparseCategoricalCrossentropy loss in that case. If label_mode  is categorical, the label is given as one hot-encoded categorical vector. We need to use CategoricalCrossentropy loss for that. If label_mode  is binary, there are only two possible values in the label, and we need to use the BinaryCrossentropy loss.

### [Utilizing the GPU](#toc.xhtml_zs41)

In Chapter 2, Setting Up AI Lab, we learned that Google Colab offers to use the Nvidia GPU accelerator for free while training the models in the Colab notebook. For running the notebook on a GPU, we need to go to the runtime menu, click the Change runtime type option, and select the Hardware Accelerator’s value as GPU. We can directly run the notebook once the runtime is selected as GPU. No explicit code change is required to utilize the GPU in a Colab notebook.

Before running a deep neural network, we can use the GPU runtime to make the training process faster. To know more about Colab’s GPU resource, availability, usage limitation, GPU types, etc., please visit:

https://research.google.com/colaboratory/faq.html

### [Utilizing the TPU](#toc.xhtml_zs42)

Colab offers Google TPU accelerators to train the model. We can select a TPU runtime from Runtime| Change runtime type| Hardware accelerator like GPU.

Once the TPU is activated, we can check the Colab TPU IP address using the os library. We will use it to create the TPU worker with the gRPC address. Refer to the following figure:

![](images/Figure_4.8.png)

Figure 4.8: Getting the TPU address

Once the TPU worker is available, we will create a cluster resolver for the Google Cloud TPU service. When the TPU is connected, we can print the list of available devices. Refer to the following code:

1. resolver = tf.distribute.cluster_resolver.TPUClusterResolver(TPU_WORKER)

2. tf.config.experimental_connect_to_cluster(resolver)

3. tf.tpu.experimental.initialize_tpu_system(resolver)

4. print(tf.config.list_logical_devices('TPU'))

We need to create a TPU strategy for synchronous training on TPUs. The TPU strategy in Google Colab refers to utilizing TPUs to accelerate the training and inference of machine learning models. Refer to the following code:

1. strategy = tf.distribute.TPUStrategy(resolver)

Once the strategy is created, we can create the model and compile it under the strategy’s scope, as shown below:

1. with strategy.scope():

2. inputs = tf.keras.Input((28,28,1))

3. conv_1 = tf.keras.layers.Conv2D(filters=16, kernel_size=(3, 3), padding='same')(inputs)

4. act_1 = tf.keras.layers.Activation("relu")(conv_1)

5. pool_1 = tf.keras.layers.MaxPooling2D(pool_size=(2, 2), strides=(1, 1), padding='valid',)(act_1)

6. do_1 = tf.keras.layers.Dropout(0.6)(pool_1)

7.  

8. conv_2 = tf.keras.layers.Conv2D(16, (3, 3), padding='same')(do_1)

9. act_2 = tf.keras.layers.Activation("relu")(conv_2)

10. pool_2 = tf.keras.layers.MaxPooling2D(pool_size=(2, 2))(act_2)

11. do_2 = tf.keras.layers.Dropout(0.6)(pool_2)

12.  

13. conv_3 = tf.keras.layers.Conv2D(32, (3, 3), padding='same')(do_2)

14. act_3 = tf.keras.layers.Activation("relu")(conv_3)

15. pool_3 = tf.keras.layers.MaxPooling2D(pool_size=(2, 2))(act_3)

16. do_3 = tf.keras.layers.Dropout(0.6)(pool_3)

17.  

18. flatten = tf.keras.layers.Flatten()(do_3)

19. dense_1 = tf.keras.layers.Dense(512, activation='relu', kernel_regularizer="L1L2")(flatten)

20. dense_2 = tf.keras.layers.Dense(512, activation='relu', kernel_regularizer="L1L2")(dense_1)

21. outputs = tf.keras.layers.Dense(10, activation='softmax')(dense_2)

22. model = tf.keras.Model(inputs=inputs, outputs=outputs)

23.  

24. model.compile(

25. optimizer=tf.keras.optimizers.Adam(0.001),

26. loss=tf.keras.losses.SparseCategoricalCrossentropy(),

27. metrics=[tf.keras.metrics.SparseCategoricalAccuracy()],

28. )

Thus, the training will start using the TPU accelerator once we call the model.fit() function.

| Note: In the free subscription of Google Colab, TPU availability is not consistent. Especially during pick hours, TPU accelerators may not be available. It is better to use the free GPU at that time. Of course, we do not need to write any TPU strategy and all in that case. It is worth noting that TPUs are most effective for large-scale models and datasets. For smaller models or datasets, the performance gain might not be significant compared to using other hardware accelerators like GPUs. |

## [Standard CNN architectures](#toc.xhtml_zh44)

Earlier, we learned that the CNN architecture was first built in the 1980s. Since then, CNN has traveled a long journey, and the research community has proposed many efficient and complex architectures. When we develop a CNN model for an image analysis task, we may become confused at first to think of the model architecture to start with. Hence, we need to know some standard CNN architectures that have been widely used and well-tested in academia and industry for quite some time. We can choose an architecture from these and start our image analysis task.

### [LeNet](#toc.xhtml_zs43)

LeNet is one of the early architectures of CNN, named after its inventor, Yann LeCun. Its architecture is quite simple and was first used to detect handwritten digits. LeNet refers to the LeNet-5 architecture consisting of seven layers: two convolution layers, a pooling layer, and three dense or fully connected layers. In the original paper^([2](#chap04.xhtml_footnote-058)) by Yann LeCun et al., they applied the LeNet-5 architecture to the grayscale images of 32x32 pixels. The first convolution layer has six filters/kernels of 5x5 size. This convolution layer is followed by a pooling layer having filters of 2x2 size to perform average pooling with stride 2\. The second convolution layer has 16 filters of 5x5 size, followed by a pooling layer (average pooling) having filters of 2x2 size. They added a fully connected layer having 120 units, 84 units, followed by the final layer (a fully connected layer) of 10 units. This architecture applies the sigmoid activation function to the neurons. Refer to the following figure taken from the original paper by Yann LeCun et al.:

![](images/Figure_4.9.png)

Figure 4.9: The LeNet architecture

The original LeNet architecture is quite simple. We can use this architecture as a baseline for simple image analysis tasks. We can improve the performance by modifying the architecture by adding more filters, dropout layers, batch normalization, ReLu activation, max-pooling, and so on.

### [AlexNet](#toc.xhtml_zs44)

AlexNet is another classic CNN architecture named after its inventor, Alex Krizhevsky. This architecture was first used in a competition called LSVRC-2010, and a variant of this model was used in ILSVRC-2012\. The architecture consists of 5 convolution layers, max-pooling layers, and three fully connected layers. As explained in the original paper^([3](#chap04.xhtml_footnote-057)), some unique features of this architecture are:

*   They used the ReLu activation function in the model.
*   They trained it on multiple GPUs for faster training.
*   They used a local response normalization layer to normalize the data locally at convolution. An alternative to this technique, called batch normalization, is widely used nowadays.
*   They also use data augmentation and the dropout technique for handling overfitting.

The experiment was done on the ImageNet dataset that contains color images of 1000 different classes to classify. The input image size was made to 224x224x3\. The first convolution layer contains 96 filters of 11x11 size having a stride of 4 pixels. The second convolution layer contains 256 filters of 5x5 size. The local response normalization layers follow the first and second convolution layers. These two normalization layers and the fifth convolution layer are followed by the max-pooling layers having 3x3 filters. There is no pooling layer after the third and fourth convolution layers. The third convolutional layer has 384 filters of 3x3 size, the fourth convolutional layer has 384 filters of 3x3 size, and the fifth convolutional layer has 256 filters of 3x3 size. The fully connected layers have 4096 neurons each, and the final fully connected layer is a 1000-way SoftMax layer. The architecture is shown in the following figure. This figure is taken from the original paper:

![](images/Figure_4.10.png)

Figure 4.10: The AlexNet architecture

### [VGGNet](#toc.xhtml_zs45)

VGGNet is a deep CNN architecture proposed by Karen Simonyan and Andrew Zisserman at the University of Oxford. It is named after the research group of the inventors called the visual geometry group. The most widely used variants of VGGNet are VGG-16 and VGG19\. The first contains a total of 16 layers, and the second contains 19 layers.

The basic architecture of VGGNet is a stack of convolution layers having filters of 3x3 size with stride 1\. A 1x1 convolution filter is used in the architecture, like a linear transformation. Max-pooling layers follow some convolution layers with filters of 2x2 size with stride 2\. The fully connected layers are the same as AlexNet. Like AlexNet architecture, VGGNet uses the ReLu non-linearity and local response normalization layer. Please refer to the following figure of the VGGNet architecture taken as it is from the original paper^([4](#chap04.xhtml_footnote-056)):

![](images/Figure_4.11.png)

Figure 4.11:  The VGGNet architecture

As shown in Figure 4.11, different configurations or variants of the VGGNet architecture are given from columns A to E. The configurations shown in columns C and D are VGG16 variants, and the one in column E is the VGG19 variant.

We may skip writing the model from scratch if we want to use VGGNet for any image analysis task. TensorFlow provides some of the widely used architectures with pre-trained weights in the module called tf.keras.applications. We can create a VGG architecture quickly, as shown in the following figure:

![](images/Figure_4.12.png)

Figure 4.12:  VGGNet in TensorFlow

As shown in Figure 4.12, we created readymade VGG16 and VGG19 architectures from TensorFlow applications. By making include_top True, we keep the three fully connected layers in the model. The input_shape  is given as per the input image size. There are 1000 classes to classify, and the classifier_activation function  softmax is used in the output layer. As we performed earlier, we can now compile and fit the data to this model.

### [ResNet](#toc.xhtml_zs46)

Residual Network (ResNet) is a deep CNN architecture proposed by Kaiming He et al. at Microsoft. A deep architecture like VGGNet is difficult to train. In ResNet, a new architectural improvement was made by introducing shortcut connections. The following figure shows that the shortcut connections skip one or more layers in a CNN architecture. This figure is taken from the original ResNet paper^([5](#chap04.xhtml_footnote-055)):

![](images/Figure_4.13.png)

Figure 4.13: The shortcut connection

A shortcut connection performs identity mapping without any extra parameters. As shown in Figure 4.13, the F(x) + x is an elementwise addition. Training and test errors can be very high in a deep neural network. Due to regularization, many weights and filters become almost zero, and even the gradients become extremely small, causing the vanishing gradient a problem. These incidents affect the performance of a deep CNN. The shortcut connections in ResNet can skip the layers affecting the performance of the model and thus make the training process easy. ResNet contains one single fully connected layer as the output layer.

In TensorFlow, several readymade variants of ResNet architecture are available. We can instantiate the ResNet101 architecture of TensorFlow as shown in the following figure:

![](images/Figure_4.14.png)

Figure 4.14: ResNet in TensorFlow

### [Inception network](#toc.xhtml_zs47)

Deep neural networks need huge computation resources to be trained. The Inception architecture was proposed by Christian Szegedy et al. at Google to train deep neural networks on limited computing resources. The inception model uses three types of convolutions having filters with sizes of 5x5, 3x3, and 1x1. The 1x1 convolution layer is used for dimension reduction and, thus, to eliminate computational bottlenecks. The inception module is shown in the following figure taken from the original paper^([6](#chap04.xhtml_footnote-054)):

![](images/Figure_4.15.png)

Figure 4.15: The Inception module

In TensorFlow, different versions of readymade Inception architectures are available. We can create one as shown in the following code:

1. inception_model = tf.keras.applications.inception_v3.InceptionV3(

2. include_top=True,

3. input_shape=(299, 299, 3),

4. classes=1000,

5. classifier_activation='softmax'

6. )

Other notable state-of-the-art convolution neural networks are EfficientNet, DenseNet, Xception, and so on.

EfficientNet^([7](#chap04.xhtml_footnote-053)) was proposed by Mingxing Tan et al. It stands for a family of models ranging from EfficientNet B0 through B7\. It uses a technique called compound coefficient to optimize the model components (number of layers, width, depth of the network, and so on.) with limited computational resources. Unlike traditional architectures using the ReLu activation function, it uses the Swish activation function (SiLU).

DenseNet^([8](#chap04.xhtml_footnote-052)) was proposed by Gao Huang et al. Each layer in a DenseNet architecture consumes the concatenation of the outputs of all previous layers. It learns complex features without increasing the number of learnable parameters and efficiently addresses the vanishing gradient problem in deep architectures.

Francois Chollet, the creator of the Keras deep learning library, proposed the Xception^([9](#chap04.xhtml_footnote-051)) model. Xception is a variant of the inception architecture that we learned earlier. It uses a linear stack of depth-wise separable convolutions with residual connections for reducing the number of parameters and, thus, the computational overhead. Xception architecture has proven more effective and accurate on various image recognition benchmark datasets than previous CNN architectures. It is widely utilized in research and industry and has become a preferred option for many computer vision applications.

All these state-of-the-art architectures are available as pre-trained models in TensorFlow architecture. In Chapter 5, Develop CNN-based Image Classifier Apps, we will learn in detail how to implement transfer learning using these readymade, pre-trained models available as TensorFlow applications.

## [Conclusion](#toc.xhtml_zh45)

This chapter teaches us to use convolution neural networks effectively for image analysis tasks. We have seen that Convolutional Neural Networks (CNNs) have emerged as a popular and effective method for computer vision applications. CNNs can efficiently process and analyze images by utilizing the power of convolutional filters, making them useful for various use cases. Over the years, CNN architectures have been proposed and evaluated, each with strengths and weaknesses. We have also learned about classic architectures such as LeNet, AlexNet, and VGGNet, as well as state-of-the-art architectures such as ResNet, Inception, EfficientNet, DenseNet, Xception, etc., to achieve impressive results on various image recognition benchmarks. As the field of computer vision develops, it is anticipated that CNN architectures will continue to advance and new handling methods will be developed. Future developments in hardware, software, and data will further increase the effectiveness of CNNs as a computer vision tool. In the next chapter, we will learn about image recognition tasks and develop CNN models to perform them.

## [Points to remember](#toc.xhtml_zh46)

*   CNNs can detect patterns in complex image data and learn from them. The convolutional layer is the heart of CNNs. Convolutional operations involve filters that slide over input data to extract features.
*   Padding and striding are two techniques used to control the spatial dimensions of the output feature maps. They play a role in the CNN model’s ability to capture fine-grained details. Activation layers (such as ReLu) help introduce non-linearity into the model, and pooling layers enhance the model’s ability to recognize important patterns by down-sampling feature maps.
*   Fully connected layers are common in the final stages of CNN architectures and are responsible for making predictions based on the high-level features extracted by the preceding layers.
*   Generalization techniques, including regularizations, dropout, batch normalization, data augmentation, etc., help prevent overfitting and make models more robust.
*   The chapter highlighted several well-known CNN architectures, including LeNet, AlexNet, VGGNet, ResNet, InceptionNet, etc. Familiarity with these architectures provides a solid starting point for building and customizing CNN models for specific tasks.

## [References](#toc.xhtml_zh47)

*   TensorFlow Convolution layer:

https://www.tensorflow.org/api_docs/python/tf/keras/layers/Conv2D

*   TensorFlow Activation layer:

https://www.tensorflow.org/api_docs/python/tf/keras/layers/Activation

*   TensorFlow Max-pooling layer:

https://www.tensorflow.org/api_docs/python/tf/keras/layers/MaxPool2D

*   TensorFlow Regularizers:

https://www.tensorflow.org/api_docs/python/tf/keras/regularizers

*   TensorFlow Dropout layer:

https://www.tensorflow.org/api_docs/python/tf/keras/layers/Dropout

*   TensorFlow Batch Normalization layer:

https://www.tensorflow.org/api_docs/python/tf/keras/layers/BatchNormalization

*   TensorFlow Dataset: https://www.tensorflow.org/api_docs/python/tf/data/Dataset
*   TensorFlow applications:

https://www.tensorflow.org/api_docs/python/tf/keras/applications

* * *

[1](#chap04.xhtml_footnote-059-backlink) Sergey Ioffe, and Christian Szegedy. “Batch normalization: Accelerating deep network training by reducing internal covariate shift.” In International conference on machine learning, pp. 448-456. 2015

[2](#chap04.xhtml_footnote-058-backlink) Yann LeCun, Léon Bottou, Yoshua Bengio, and Patrick Haffner. “Gradient-based learning applied to document recognition.” Proceedings of the IEEE 86, no. 11 (1998), pp. 2278-2324.

[3](#chap04.xhtml_footnote-057-backlink) Alex Krizhevsky, Ilya Sutskever, and Geoffrey E. Hinton. “Imagenet classification with deep convolutional neural networks.” Communications of the ACM 60, no. 6 (2017), pp. 84-90.

[4](#chap04.xhtml_footnote-056-backlink) Karen Simonyan, and Andrew Zisserman. “Very deep convolutional networks for large-scale image recognition.” arXiv preprint arXiv:1409.1556 (2014).

[5](#chap04.xhtml_footnote-055-backlink) Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. “Deep residual learning for image recognition.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 770-778. 2016.

[6](#chap04.xhtml_footnote-054-backlink) Christian Szegedy, Wei Liu, Yangqing Jia, Pierre Sermanet, Scott Reed, Dragomir Anguelov, Dumitru Erhan, Vincent Vanhoucke, and Andrew Rabinovich. “Going deeper with convolutions.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 1-9. 2015.

[7](#chap04.xhtml_footnote-053-backlink) Mingxing Tan, and Quoc Le. “Efficientnet: Rethinking model scaling for convolutional neural networks.” In International conference on machine learning, pp. 6105-6114. 2019.

[8](#chap04.xhtml_footnote-052-backlink) Gao Huang, Zhuang Liu, Laurens Van Der Maaten, and Kilian Q. Weinberger. “Densely connected convolutional networks.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 4700-4708. 2017.

[9](#chap04.xhtml_footnote-051-backlink) François Chollet. “Xception: Deep learning with depthwise separable convolutions.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 1251-1258\. 2017

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 5
Develop CNN-based Image Classifier Apps](#toc.xhtml_zc05)

## [Introduction](#toc.xhtml_zh48)

In the vast realm of computer vision, image classification stands as a fundamental and captivating challenge. The practice of classifying images into predefined classes or categories based on their content is known as image classification. It entails analyzing and extracting information from images using AI algorithms and producing a prediction about the class to which the image belongs. It is a vital task in computer vision, which attempts to make it possible for machines to comprehend and interpret the visual world similarly to humans. Image recognition and classification have grown in importance and potency for various industrial sectors as massive datasets have been more widely available and machine learning techniques have advanced.

## [Structure](#toc.xhtml_zh49)

In this chapter, we will cover the following topics:

*   Introduction to image classification
*   Understanding the data
*   Data loading and pre-processing
*   Creating, training, and evaluating the CNN models
*   Image classification using pre-trained models
*   Use your custom image to classify

## [Objectives](#toc.xhtml_zh50)

By the end of this chapter, we will be able to understand how to develop a working Convolutional Neural Network (CNN) using TensorFlow 2 in Python. We will have a fairly good idea of implementing different components of a CNN architecture. We will learn about downloading, pre-processing, and loading input images to CNN models. We will learn about implementing different pre-trained models available in TensorFlow 2, training the models, and evaluating them. Lastly, We will learn how to use a trained CNN model to classify custom image input.

## [Introduction to image classification](#toc.xhtml_zh51)

Chapter 4, Explore Designing CNN with TensorFlow, taught us about different convolutional neural networks or CNN components. We need to understand how to build a working CNN model from scratch by stitching the components learned in the last chapter. We cannot directly put any image dataset to train a CNN model. We need to learn one of the different ways of collecting the dataset, understanding it, loading, and pre-processing the data before we apply them to a CNN Model. There are also many pre-trained CNN models available in TensorFlow. We must understand how to leverage their learned features into our dataset using transfer learning.

## [Understanding the data](#toc.xhtml_zh52)

We will use the CIFAR-10 dataset at https://www.cs.toronto.edu/~kriz/cifar.html  and build a CNN to recognize objects from the images. The CIFAR-10^([1](#chap05.xhtml_footnote-050)) dataset contains 60,000 images, each having a size of 32x32 pixels. There are 10 target classes with 6,000 images per class. Of these 60,000 images, 50,000 are training data, and 10,000 are test data.

The official website of the CIFAR-10 dataset is https://www.cs.toronto.edu/~kriz/cifar.html. If we visit this website, we can get the link to download the dataset: https://www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz. The CIFAR dataset was collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton.

The 10 target classes of the CIFAR-10 dataset are:

*   Airplane
*   Automobile
*   Bird
*   Cat
*   Deer
*   Dog
*   Frog
*   Horse
*   Ship
*   Truck

First, we will import some necessary libraries and use the wget command to download the CIFAR-10 data from the preceding URL. The wget is a Linux command. Hence, we need to add an exclamation mark (!) at the beginning to run it in the notebook cell. This command downloads files from the network. Refer to the following figure:

![](images/Figure_5.1.png)

Figure 5.1: Downloading the dataset

| Note: Apart from the official repository, CIFAR-10 is also available as a TensorFlow dataset. We can get this dataset using the following code:1. cifar = tf.keras.datasets.cifar102. (x_train, y_train), (x_test, y_test) = cifar.load_data() |

Once the download is complete, we will click on the Files option (shown with the red arrow in the following figure) on the left-hand side pane of the Colab notebook. We can see that a file named cifar-10-python.tar.gz has been downloaded, as shown in the following figure:

![](images/Figure_5.2.png)

Figure 5.2: Downloaded data

Remember, the tar.gz file is currently stored in the session storage. We have not mounted Google Drive to store the files permanently. Any file or directory stored in the session storage will be removed once the Colab runtime session is terminated. Since the downloaded file is a tar.gz archive file, we need to untar it to extract the files from the archive. We will use the tar command with an exclamation mark since tar is a Linux command. Refer to the following figure:

![](images/Figure_5.3.png)

Figure 5.3: tar command

Once the untar is completed, we can see in the files that a new directory named cifar-10-batches-py has been created. This directory contains multiple files that hold the training and test data. The data_batch_1, data_batch_2, data_batch_3, data_batch_4, and  data_batch_5 files contain the training data and the test_batch files the test data. Each of these files contains 10,000 images. Each file is a serialized Python object we can read and load using the Python pickle library. The function to unpickle the files is given on the CIFAR-10 homepage, which is  https://www.cs.toronto.edu/~kriz/cifar.html. We will use that function to read or deserialize the objects from the pickled files. Refer to the following code:

1. def unpickle(file):

2.   import pickle

3.   with open(file, 'rb') as fo:

4. dict = pickle.load(fo, encoding='bytes')

5.   return dict

## [Data loading and pre-processing](#toc.xhtml_zh53)

We will now write a load_data() function to load the training and test data from the pickled files. Refer to the following code:

1. def load_data(file_location):

2.   x_train = None

3. y_train = None

4.  

5.   # Train data

6.   for i in [1, 2, 3, 4, 5]:

7. db_dict = unpickle(file_location+"data_batch_"+str(i))

8. data_points = len(db_dict[b'data'])

9. data = db_dict[b'data']\

10. .reshape((data_points, 3, 32, 32))\

11. .transpose((0, 2, 3, 1))

12. if x_train is None:

13. x_train = data

14. y_train = db_dict[b'labels']

15. else:

16. x_train = np.concatenate((x_train, data))

17. y_train = np.concatenate((y_train, db_dict[b'labels']))

18.   

19.   # Test data

20.   db_dict = unpickle(file_location+"test_batch")

21.   data_points = len(db_dict[b'data'])

22.   x_test = db_dict[b'data']\

23. .reshape((data_points, 3, 32, 32))\

24. .transpose((0, 2, 3, 1))

25.   y_test = np.array(db_dict[b'labels'])

26.   

27.   return (x_train, y_train), (x_test, y_test)

As shown above, the load_data() function runs a for loop to read the training data. The data_batch files prefixed from 1 to 5 are deserialized and loaded using the unpickle function. This deserialized object is a Python dictionary where the key data contains the actual image data (NumPy array), and the key labels contain the image data’s target labels. As mentioned on the CIFAR-10 homepage, each row of the NumPy array stores a 32x32 color image (RGB image). The image data is given as a vector of size 3072 where the first 1024 entries contain the pixel values of the red channel. The next 1024 entries contain the pixel values of the green channel, and the last 1024 entries are for the blue channel. To reshape the vector of 3072 elements, we pick each of the 1024 elements successively and make the 32x32 matrix. So, we have to take three 32x32 matrices. Post that, we use NumPy’s transpose() function to rearrange the dimensions by mentioning the order so that the channel data goes to the last, and we get each image as a NumPy matrix (ndarray) with a shape of 28x28x3\. We extract the test data similarly from the pickle file called test_batch. There is another pickle file called batches.meta. We will deserialize the content into a variable named meta_dict to get a dictionary. This dictionary’s key, called label_names contains the names of all 10 classes for the CIFAR-10 dataset. Refer to the following figure:

![](images/Figure_5.4.png)

Figure 5.4: label_names from meta file

Next, we will load the training and test data by calling the load_data() function. The loaded data will be normalized by dividing the pixel values by 255\. Refer to the following figure:

![](images/Figure_5.5.png)

Figure 5.5: Load the data and normalize

We can visualize any image using Keras utility function array_to_image(). We printed the label value from y_train and the label name from the meta dictionary. Refer to the following figure:

![](images/Figure_5.6.png)

Figure 5.6: Visualize the data

The official website of CIFAR-10 is https://www.cs.toronto.edu/~kriz/cifar.html. It contains a sample visualization of 10 randomly chosen images from 10 different target classes, as shown in the following figure:

![](images/Figure_5.7.png)

Figure 5.7: Sample visualization of data from ten classes

We will now create a convolutional neural network model using TensorFlow 2.

## [Creating, training, and evaluating the CNN models](#toc.xhtml_zh54)

We will now define a CNN model architecture and train the model with the CIFAR-10 data. We will use a hardware accelerator to make the training faster. Let us use Tensor Processing Unit (TPU) to train the model.

As learned in Chapter 4, Explore Designing CNN with TensorFlow, we need to set the runtime type to TPU. Remember, if the runtime type changes at this step, we must execute the data loading and pre-processing step again. Once the runtime is set as TPU, we must create the TPU cluster resolver and define the TPU strategy. Refer to the following figure:

![](images/Figure_5.8.png)

Figure 5.8: TPU strategy

| Note: TPU backend may not always be available in a free subscription of Colab, especially during pick hours. |

Once the TPU strategy is defined, we will create the actual CNN model. We will define a create_model() function to create the model architecture. The create_model() function is given in the following code:

1. def create_model():

2.   inputs = tf.keras.layers.Input(shape=(32,32,3))

3.   x = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(inputs)

4.   x = tf.keras.layers.Activation("relu")(x)

5.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

6.   

7. x = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(x)

8.   x = tf.keras.layers.Activation("relu")(x)

9.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

10.  

11. x = tf.keras.layers.Conv2D(filters=64, kernel_size=(3, 3), padding='same')(x)

12.   x = tf.keras.layers.Activation("relu")(x)

13.   x = tf.keras.layers.Conv2D(filters=64, kernel_size=(3, 3), padding='same')(x)

14.   x = tf.keras.layers.Activation("relu")(x)

15.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

16.  

17.   x = tf.keras.layers.Conv2D(filters=128, kernel_size=(3, 3), padding='same')(x)

18.   x = tf.keras.layers.Activation("relu")(x)

19.   x = tf.keras.layers.Conv2D(filters=128, kernel_size=(3, 3), padding='same')(x)

20.   x = tf.keras.layers.Activation("relu")(x)

21.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

22.  

23.   x = tf.keras.layers.Flatten()(x)

24.   x = tf.keras.layers.Dense(128, activation='relu')(x)

25.   x = tf.keras.layers.Dense(128, activation='relu')(x)

26.   predictions = tf.keras.layers.Dense(10, activation='softmax')(x)

27.  

28.   model = tf.keras.models.Model(inputs=inputs, outputs=predictions)

29.   return model

As shown in the preceding code block, we created an architecture having 6 convolution layers. The first two convolution layers have 32 filters each, followed by the max-pooling layers. The third and fourth convolution layers have 64 filters each, and the max-pooling layer follows the fourth one. It is the same for the fifth and sixth convolution layers, but each has 128 filters. All convolution layers have the same  padding, the kernel of 3x3 size, and the ReLu activation function.

The architecture is finally flattened, and there are two fully connected Dense layers, each having 128 filters and a ReLu activation function. The final output layer has 10 units since there are 10 classes to classify in the CIFAR-10 dataset. This layer has a softmax activation function to get the probabilistic scores of the 10 classes.

We can now create the model by calling the create_model() function and compile it within the TPU strategy’s scope, as shown in the following code:

1. with strategy.scope():

2.   model = create_model()

3.   model.compile(

4. optimizer=tf.keras.optimizers.Adam(0.001),

5. loss=tf.keras.losses.SparseCategoricalCrossentropy(),

6. metrics=[tf.keras.metrics.SparseCategoricalAccuracy()],

7.   )

As shown above, we used an Adam optimizer with a 0.001 learning rate and sparse categorical cross-entropy loss.

We can now start the training process by calling the model.fit()  function, as shown in the following figure:

![](images/Figure_5.9.png)

Figure 5.9: Train the CNN model

Once the model’s training process is finished, we can evaluate the model on the test dataset. Refer to the following figure:

![](images/Figure_5.10.png)

Figure 5.10: Evaluate the CNN model

As shown in Figure 5.10, we get a training accuracy of 79.78% and a test accuracy of 69.17%.

We can now plot training and validation sets’ loss and accuracy graphs. Refer to the following code for plotting the graph:

1. # Model Accuracy Plot

2. plt.plot(history.history["sparse_categorical_accuracy"])

3. plt.plot(history.history["val_sparse_categorical_accuracy"])

4. plt.title("Model Accuracy Plot")

5. plt.xlabel("Epoch")

6. plt.ylabel("Accuracy")

7. plt.legend(["Train", "Validation"], loc="upper left")

8. plt.show()

9.  

10. # Model Loss Plot

11. plt.plot(history.history["loss"])

12. plt.plot(history.history["val_loss"])

13. plt.title("Model Loss Plot")

14. plt.xlabel("Epoch")

15. plt.ylabel("Loss")

16. plt.legend(["Train", "Validation"], loc="upper left")

17. plt.show()

The accuracy and loss graphs are shown in the following figure:

![](images/Figure_5.11.png)

Figure 5.11: Loss and accuracy plots of the CNN model

As shown in Figure 5.11, there is a huge gap between the accuracy and loss values of the training and the test/validation set. The training accuracy reached 90%, but the test accuracy was around 60%. It clearly shows that the model is overfitted. The model performs quite well on the training dataset but cannot generalize and perform similarly on the test dataset.

### [Reducing overfitting](#toc.xhtml_zs48)

We will now apply some of our known methods to reduce the overfitting in the model. Let us start with the dropout method.

#### [Dropout](#toc.xhtml_za17)

Let us reduce overfitting in the model by implementing the dropout technique. We will add dropout as a layer to our model architecture. These dropout layers will be added after max-pooling layers and a dense layer. Refer to the following code:

1. def create_model():

2.   inputs = tf.keras.layers.Input(shape=(32,32,3))

3.   x = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(inputs)

4.   x = tf.keras.layers.Activation("relu")(x)

5. x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

6.   x = tf.keras.layers.Dropout(0.2)(x)

7.   

8.   x = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(x)

9.   x = tf.keras.layers.Activation("relu")(x)

10.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

11.   x = tf.keras.layers.Dropout(0.2)(x)

12.  

13.   x = tf.keras.layers.Conv2D(filters=64, kernel_size=(3, 3), padding='same')(x)

14. x = tf.keras.layers.Activation("relu")(x)

15.   x = tf.keras.layers.Conv2D(filters=64, kernel_size=(3, 3), padding='same')(x)

16.   x = tf.keras.layers.Activation("relu")(x)

17. x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

18.   x = tf.keras.layers.Dropout(0.2)(x)

19.  

20.   x = tf.keras.layers.Conv2D(filters=128, kernel_size=(3, 3), padding='same')(x)

21.   x = tf.keras.layers.Activation("relu")(x)

22.   x = tf.keras.layers.Conv2D(filters=128, kernel_size=(3, 3), padding='same')(x)

23.   x = tf.keras.layers.Activation("relu")(x)

24.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

25. x = tf.keras.layers.Dropout(0.2)(x)

26.  

27.   x = tf.keras.layers.Flatten()(x)

28.   x = tf.keras.layers.Dense(128, activation='relu')(x)

29.   x = tf.keras.layers.Dropout(0.2)(x)

30.   x = tf.keras.layers.Dense(128, activation='relu')(x)

31.   x = tf.keras.layers.Dropout(0.2)(x)

32.   predictions = tf.keras.layers.Dense(10, activation='softmax')(x)

33.  

34.   model = tf.keras.models.Model(inputs=inputs, outputs=predictions)

35.   return model

As shown above, we added dropout layers having a dropout rate of 0.2\. After defining this model architecture, we will compile and train the model as we did earlier. We will evaluate the model once the model’s training process is finished. Refer to the following figure:

![](images/Figure_5.12.png)

Figure 5.12: Evaluate the CNN model with dropout

As shown in Figure 5.12, we evaluated the model on both the training and test datasets. We can see that the accuracy values on both datasets do not differ much; the training accuracy appears as 67.99%, and the test accuracy comes as 65.5%.

We will now plot the loss and accuracy graphs with the same code we used earlier. Refer to the following figure for the plots:

![](images/Figure_5.13.png)

Figure 5.13: Loss and accuracy plots of the model with dropout

The loss and accuracy plots in Figure 5.13 clearly show that the gaps between training and validation sets are not very prominent. This is quite an improvement from the earlier architecture in terms of overfitting. We can conclude that the model is no longer overfitting after using the dropout technique.

#### [Regularization](#toc.xhtml_za18)

We can also reduce model overfitting using the regularization technique learned in Chapter 4, Explore Designing CNN with TensorFlow. We know about L1 and L2 regularization methods, and in TensorFlow layers, these regularizers can be mentioned with their regularization factor.

We will add regularizers to the dense  layers. Refer to the create_model() function in the following code:

1. def create_model():

2.   inputs = tf.keras.layers.Input(shape=(32,32,3))

3.   x = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(inputs)

4.   x = tf.keras.layers.Activation("relu")(x)

5.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

6.   

7.   x = tf.keras.layers.Conv2D(filters=32, kernel_size=(3, 3), padding='same')(x)

8.   x = tf.keras.layers.Activation("relu")(x)

9.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

10.  

11.   x = tf.keras.layers.Conv2D(filters=64, kernel_size=(3, 3), padding='same')(x)

12.   x = tf.keras.layers.Activation("relu")(x)

13.   x = tf.keras.layers.Conv2D(filters=64, kernel_size=(3, 3), padding='same')(x)

14.   x = tf.keras.layers.Activation("relu")(x)

15.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

16.  

17.   x = tf.keras.layers.Conv2D(filters=128, kernel_size=(3, 3), padding='same')(x)

18.   x = tf.keras.layers.Activation("relu")(x)

19.   x = tf.keras.layers.Conv2D(filters=128, kernel_size=(3, 3), padding='same')(x)

20.   x = tf.keras.layers.Activation("relu")(x)

21.   x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

22.  

23.   x = tf.keras.layers.Flatten()(x)

24.   x = tf.keras.layers.Dense(128, activation='relu', kernel_regularizer=tf.keras.regularizers.l2(0.1))(x)

25.   x = tf.keras.layers.BatchNormalization()(x)

26.   x = tf.keras.layers.Dense(128, activation='relu', kernel_regularizer=tf.keras.regularizers.l2(0.1))(x)

27.   x = tf.keras.layers.BatchNormalization()(x)

28.   predictions = tf.keras.layers.Dense(10, activation='softmax')(x)

29.  

30.   model = tf.keras.models.Model(inputs=inputs, outputs=predictions)

31.   return model

As shown in the create_model() function above, we applied L2 regularization as kernel_regularizer at the Dense layers. The value of the regularization factor was set as 0.1.

We also added a BatchNormalization layer after each Dense layer in the model. The batch normalization will make the training faster and weakly contribute to regularization.

After creating the model, we can compile and train the model on TPU as earlier. The evaluation results in training and test data are shown in the following figure:

![](images/Figure_5.14.png)

Figure 5.14: Evaluate the model with regularization

As shown in Figure 5.14, the training accuracy appears to be 71.53%, and the test accuracy is 66.68%. The model’s performance on training and test data does not differ much.

Let us plot the loss and accuracy graphs with the same code we used earlier. Refer to the following figure for the plots:

![](images/Figure_5.15.png)

Figure 5.15: Loss and accuracy plots of the model with regularization

The loss and accuracy plots in Figure 5.15 clearly show that the gaps between training and validation sets are not very prominent. Hence, the model is no longer overfitting after using the regularization technique.

## [Image classification using pre-trained models](#toc.xhtml_zh55)

In Chapter 4, Explore Designing CNN with TensorFlow, we learned TensorFlow provides some readymade CNN model architectures called pre-trained models. Pre-trained models are machine learning algorithms that can be used as a starting point for various AI-related tasks, including image classification. These models are already trained on large datasets from where they have already learned the features.

There are several widely used image classification models available in TensorFlow as pre-trained models, such as VGGNet, ResNet, Inception, and so on. Since these models are already trained on large image datasets, such as ImageNet, we can leverage their learned features to classify new images.

Using pre-trained models for a different but related task is known as transfer learning. The advantage of using transfer learning is that it significantly reduces the data and time required to train a model from scratch. This is vital in circumstances with limited data or computational resources. By leveraging the features learned from a large pre-trained model, we can fine-tune it with a smaller dataset and achieve satisfactory performance for some specific tasks.

We will use some of the pre-trained models available in TensorFlow 2\. These pre-trained models are available in tf.keras.applications module. Let us start using a VGG16 pre-trained model for our CIFAR-10 dataset.

### [VGG16 pre-trained model](#toc.xhtml_zs49)

The VGG16 pre-trained model in TensorFlow 2 is available in tf.keras.applications.vgg16 module. This pre-trained model accepts a default input size of 224x224\. But in CIFAR-10, the input image size is 32x32\. So, we will perform a task called upsampling.

Upsampling can be considered as the reverse action of the max pooling. This process scales up the image to a predefined size by repeating the image’s rows and columns. In TensorFlow 2, the upsampling technique can be used as a layer. We will use the tf.keras.layers.UpSampling2D layer for our dataset. Different interpolation techniques are available in UpSampling2D for scaling up the input image, and the default one is nearest-neighbor-based. We can use this layer and convert a small input into a large image output.

We will also use VGG16 as the base model. This includes all the layers of the VGG16 model except the top three fully connected layers. Since this VGG16 model is pre-trained on the ImageNet dataset, the top 3 fully connected layers will finally give the output of the ImageNet classes. However, we do not want the output of ImageNet classes. So, we will reuse the learned features of the VGG16 architecture but finetune the fully connected layers as per our task, that is, classifying images from the CIFAR-10 dataset. We also need to define the weights parameter of the VGG16 model, which is a list of the weights of all layers learned from the pre-training of the model on the ImageNet dataset. Refer to the following code:

1. def create_model():

2.   inputs = tf.keras.layers.Input(shape=(32,32,3))

3.   resize = tf.keras.layers.UpSampling2D(size=(7,7))(inputs)

4.  

5.   base_model_output = tf.keras.applications.vgg16.VGG16(

6. include_top=False,

7. input_shape=(224, 224, 3),

8. weights='imagenet'

9.   )(resize)

10.   

11.   x = tf.keras.layers.GlobalAveragePooling2D()(base_model_output)

12.   x = tf.keras.layers.Dense(1024, activation="relu")(x)

13. x = tf.keras.layers.Dense(512, activation="relu")(x)

14.   pred = tf.keras.layers.Dense(10, activation='softmax')(x)

15.  

16.   model = tf.keras.models.Model(inputs=inputs, outputs=pred)

17.   return model

As shown in the create_model() function above, we first defined the input layer to accept 32x32x3 image inputs. The images are colored in the CIFAR-10 dataset; hence, there are 3 channels. Next, we upsampled the images with a factor of 7\. The VGG16 model accepts images with a dimension of 224x224, and our input dataset (CIFAR-10) has images with dimensions 32x32\. This UpSampling2D layer, with an upsampling factor of 7x7, scales up the input images from 32x32 to (32x7)x(32x7) to make them 224x224.

We then fed the resized input to the VGG16 base model. We fed the output of the base model to a GlobalAveragePooling2D layer.

In Chapter 4, Explore Designing CNN with TensorFlow, we learned that the output of any convolution layer is three-dimensional. The first two dimensions are the height and width of each filter’s output, and the third is the number of filters. A GlobalAveragePooling2D layer performs the average pooling on each output from each filter, and the average pooling gets a single value (the average value) from each filter output. The output of a GlobalAveragePooling2D layer is the number of filters in the last convolution layer, or more precisely, the output shape is 1x1xf, where f is the number of filters.

For a better understanding, please check the model’s summary in the following figure:

![](images/Figure_5.16.png)

Figure 5.16: Summary of the VGG16 model

As shown in Figure 5.16, the output shape of the VGG16 base model is 7x7x512, and the output shape of the GlobalAveragePooling2D layer is 512 (“The batch size will replace none” in the output dimension during training). The VGG16 output shows that in the final VGG layer, there are 512 filters, and each filter gives an output of shape 7x7\. The GlobalAveragePooling2D layer takes the average from the 7x7 output channel maps from those 512 filters. Hence, the output from the GlobalAveragePooling2D layer is a tensor of size 512\. Here, the GlobalAveragePooling2D layer drastically reduces the number of input features from 7 x 7 x 512 = 25,088 to 512\. Thus, the total number of trainable parameters is also reduced.

Can we use a flatten  layer instead of the GlobalAveragePooling2D layer? Yes, we can, but as shown in the preceding example, a flatten  layer does not perform any downsampling and just converts the three-dimensional output from the previous layer to a one-dimensional vector. If we use the flatten  layer in our model, the input dimension to the first dense  layer remains 25,088.

What difference does it make apart from reducing the dimension? Global average pooling deduces the value from the spatial information; thus, it is more robust to spatial transformations of the input. Also, a reduced number of trainable parameters reduces the chance of overfitting.

We can now create the model by calling the create_model()  function and compile it within the TPU strategy’s scope, as shown in the following figure:

![](images/Figure_5.17.png)

Figure 5.17: Compile and train the VGG16 model

Once the model is trained, we can evaluate the model’s performance on training and test data as shown in the following figure:

![](images/Figure_5.18.png)

Figure 5.18: Evaluate the VGG16 model

We can see in Figure 5.18 that the model accuracy on training data is 98.67% and on test data is 93.16%. This is quite a bit of improvement from the last model, where test accuracy was 66.68%.

Let us plot the accuracy and loss values captured during the model training process. The plots are shown in the following figure:

![](images/Figure_5.19.png)

Figure 5.19: Accuracy and loss plots of the VGG16 model

As shown in Figure 5.19, the model is not much overfitted. The difference between training and test accuracy is not quite large.

### [ResNet50 pre-trained model](#toc.xhtml_zs50)

In Chapter 4, Explore Designing CNN with TensorFlow, we learned about the ResNet model and how it uses residual layers with skip connections to tackle issues such as vanishing gradient, overfitting, and so on in deep neural networks. Similar to the VGG16 model, we will use a pre-trained ResNet50 model from TensorFlow applications to classify the images. The following is the code for the create_model()  function. This function creates a deep neural network using the pre-trained ResNet50 model as the base model. Refer to the following code:

1. def create_model():

2.   inputs = tf.keras.layers.Input(shape=(32,32,3))

3.   resize = tf.keras.layers.UpSampling2D(size=(7,7))(inputs)

4.  

5.   base_model_output = tf.keras.applications.resnet.ResNet50(

6. include_top=False,

7. input_shape=(224, 224, 3),

8. weights='imagenet'

9.   )(resize)

10.   

11.   x = tf.keras.layers.GlobalAveragePooling2D()(base_model_output)

12.   x = tf.keras.layers.Dense(1024, activation="relu")(x)

13.   x = tf.keras.layers.Dense(512, activation="relu")(x)

14.   predictions = tf.keras.layers.Dense(10, activation='softmax')(x)

15.  

16.   model = tf.keras.models.Model(inputs=inputs, outputs=predictions)

17.   return model

As shown in the create_model()  function, we used the UpSampling2D layer to scale up the CIFAR-10 images of 32x32 dimension to 224x224\. We used GlobalAveragePooling2D and Dense layers like the VGG16-based model discussed earlier.

Once the model architecture is defined, we can call the create_model() function to create the model and check the model summary. We can observe that the total and trainable parameters in the ResNet50-based model are more than in the VGG16-based model. We should also check the input to the global average pooling layer in ResNet50\. The depth of the input to the GlobalAveragePooling2D layer was 512 in VGG16, but in ResNet50, the depth value is 2048\. The GlobalAveragePooling2D layer will take one value by taking the average from the output of each of the 2048 filters. Refer to the following figure for the model summary:

![](images/Figure_5.20.png)

Figure 5.20: Summary of the ResNet50 model

We can now compile and train the model as we did in the case of the VGG16-based model earlier. We are repeating the details here. Once the model is trained, we can check its performance on test data, as shown in the following figure:

![](images/Figure_5.21.png)

Figure 5.21: Evaluate the ResNet50 model

The model achieves 95.35% accuracy on test data, which is better than the former VGG16-based model.

| Note: We can also experiment with other pre-trained models available in tf.keras.applications module and find the best-performing model for our use case (CIFAR-10 data). |

## [Use your custom image to classify](#toc.xhtml_zh56)

We now have a model with satisfactory performance. We trained this model with the CIFAR-10 dataset; hence, it can classify the ten target classes available in that dataset. We can test the model not only using the CIFAR-10 data but with our data or image, too. We will download an image from the internet and feed it to the trained model to check if it can properly classify the image.

Our model can classify the ten target classes: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. So, we will download an image related to these topics only. Let us download a free stock photo of the airplane from pexels.com, as shown in the following figure:

![](images/Figure_5.22.png)

Figure 5.22: Airplane images on pexel.com

We are taking the image from pexels.com. However, you can use any image of the ten target classes. We chose a photo by Pixabay from pexels.com located at https://www.pexels.com/photo/air-air-travel-airbus-aircraft-358319/.

Pexels.com allows you to download images in a custom size. Since our model only accepts images of 32x32, we will put that value as a custom size while downloading the image. Refer to the following figure:

![](images/Figure_5.23.png)

Figure 5.23: Downloading the image

Once we download the image, let us rename it to test.jpg. We must upload it to our AI lab, Google Colab environment. We will click on the Files option on the left-hand side pane and click on the Upload to session storage button as highlighted in the following image:

![](images/Figure_5.24.png)

Figure 5.24: Uploading the image to Colab

We now have uploaded the test.jpg file to the session storage. Remember, the files in the session storage remain there if the session is up. Session files are deleted/removed once the session is over.

We will now read this image in our notebook using Python Image Library or PIL. This is a Python library used for manipulating image files. Refer to the following figure:

![](images/Figure_5.25.png)

Figure 5.25: Read the image and preprocess

As shown in Figure 5.25, we first read the image file test.jpg using PIL and converted it into a NumPy array. We performed the basic normalization by dividing the array elements by 255, as we performed for the CIFAR-10 images. The shape of the image is 32x32x3\. We can visualize the image, too, by plotting it using the imshow() function.

We will reshape the image so that the model accepts it as one of the many inputs, even though there is only one input to predict. The model accepts inputs in this way only. Let us take a model we defined earlier, for example, the second model with the dropout layers. Then, we will use the model's predict () function to predict the image’s class. Refer to the following code:

1. im = im.reshape(1,32,32,3)

2. pred = model.predict(im)

The prediction result is captured in a variable called pred. We can check the values of this variable as shown in the following figure:

![](images/Figure_5.26.png)

Figure 5.26: The predicted values

As shown in Figure 5.26, there are ten values in a NumPy array. These ten values are the probabilities of ten possible classes predicted by the model for the given input image. We need to get the highest value index from this list of probabilities since that would be considered the predicted class for this image. We will use NumPy’s argmax() function to get that value and put that value into the meta_dict dictionary to get the class name. Refer to the following figure:

![](images/Figure_5.27.png)

Figure 5.27: Getting the predicted class

As shown in Figure 5.27, the predicted class is 0, and the actual label name of value 0 is airplane. We can see that the model correctly classified our custom image.

| Note: Since we are now familiar with applying CNN models on the CIFAR-10 dataset, we can also try these models on the CIFAR-100 dataset. The CIFAR-100 dataset is just like the CIFAR-10, except it has 100 classes containing 600 images each. Please refer to the same official website of the CIFAR-10 dataset to get the CIFAR-100 dataset and its details. |

## [Conclusion](#toc.xhtml_zh57)

This chapter equips us with the knowledge and skills needed to develop CNN-based image classification apps effectively. Image classification has many practical use cases for which developing an image classifier model is crucial. We explored the architecture of CNNs, building our own models from scratch, and also learned to use pre-trained models from TensorFlow. The image recognition field is evolving fast, and we must stay updated about the latest architectures from AI research.

In the next chapter, we will learn about another important area of vision AI called object detection.

## [Points to remember](#toc.xhtml_zh58)

*   Image classification is a crucial task in computer vision that involves categorizing images into predefined classes or labels, and it forms the basis for various applications.
*   We can collect, load, and pre-process data for CNN models using TensorFlow in our Google Colab notebook. The data needs to be divided into train and test sets and normalized.
*   We can create custom CNN models using TensorFlow, train them using the processed data, and evaluate them. Training the models using TPU provided by Google Colab accelerates the training process.
*   Leveraging pre-trained models like VGG16 and ResNet50 can significantly simplify the image classification process. We can use these pre-trained models available in TensorFlow as feature extractors and build image classification models.
*   Beyond working with established datasets, we can adapt our trained image classifier for custom images.

## [References](#toc.xhtml_zh59)

*   CIFAR-10 data: https://www.cs.toronto.edu/~kriz/cifar.html
*   TensorFlow pre-trained models: https://www.tensorflow.org/api_docs/python/tf/keras/applications/
*   Global Average Pooling: Lin, Min, Qiang Chen, and Shuicheng Yan. “Network in network. arXiv 2013.” arXiv preprint arXiv:1312.4400 (2013).

* * *

[1](#chap05.xhtml_footnote-050-backlink) The tech report (Chapter 3) describing the CIFAR-10 dataset and the methodology followed when collecting it: Alex Krizhevsky, and Geoffrey Hinton. “Learning multiple layers of features from tiny images.” (2009): 7.

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 6
Train and Deploy Object Detection Models](#toc.xhtml_zc06)

## [Introduction](#toc.xhtml_zh60)

Artificial Intelligence (AI) has revolutionized various fields, and one of its most impactful applications is object detection.

The fundamental goal of AI object detection is to identify objects in an image or video and provide information about their locations. This involves both classification, where the system assigns class labels to different objects, and localization, which determines the precise bounding box coordinates for each object within the image.

The impact of AI object detection is evident in numerous fields. In autonomous vehicles, it enables the detection of pedestrians, vehicles, and traffic signs, enhancing safety and navigation. Surveillance systems leverage object detection to identify suspicious activities or persons in real time. Medical imaging benefits from detecting and segmenting anomalies in X-rays, MRIs, and CT scans, aiding in diagnosis and treatment.

As AI object detection continues to advance, its potential for innovation and transformation across industries is boundless. Let us embark on this exciting journey and unravel the secrets of building powerful object detection systems.

## [Structure](#toc.xhtml_zh61)

In this chapter, we will cover the following topics:

*   Object detection – intuition
*   Basics of object detection
*   Understanding object detection models

## [Objectives](#toc.xhtml_zh62)

In this chapter, we delve into the fascinating world of object detection to identify and locate objects within images or videos. This chapter will explore the fundamental concepts, techniques, and tools involved in training object detection models. We will learn the process of collecting and preparing the necessary training data for object detection models, their annotations, and popular deep learning architectures used for object detection, such as R-CNN, SSD, and YOLO, and how they work under the hood. We will gain insights into loss functions, optimization, and evaluation techniques. We will also perform inferences using the trained models.

## [Object detection - intuition](#toc.xhtml_zh63)

Object detection is a fundamental task in AI that involves identifying and localizing objects within an image or a video. The intuition behind object detection lies in the desire to replicate the human ability to recognize and understand the visual world. By enabling machines to perceive and interpret objects, AI systems can perform a wide range of applications in the areas of autonomous vehicles, surveillance and security, healthcare, manufacturing, agriculture, robotics, traffic management, disaster management, and so on.

The process of object detection involves two main components: localization and classification. Localization refers to determining the precise location and extent of an object within an image, typically by drawing a bounding box around it. Localization is a type of regression task that detects the real values of the coordinates of the bounding box in an image. Classification involves assigning a label or category to an object, such as a car, person, or cat. An example of bounding boxes drawn around the detected objects with their class names is shown in the following figure:

![](images/Figure_6.1.png)

Figure 6.1: Bounding boxes

The intuition behind object detection stems from the notion that objects possess unique visual features that distinguish them from the background and other objects. These features can include shapes, colors, textures, and contextual information. Human beings effortlessly utilize these features to identify objects, even in complex and cluttered scenes. Object detection in AI aims to replicate this innate ability by developing algorithms that can learn and extract discriminative features from images.

In CNN-based object detection models, lower layers of the network learn low-level features, such as edges and corners, while higher layers learn more high-level semantic features, such as object shapes and parts. By feeding an image through a CNN, the network can produce a set of feature maps that encode different levels of information. These feature maps are then used to generate object proposals, which are potential regions in the image that might contain objects. By leveraging deep learning models, object detection algorithms aim to extract and utilize discriminative features to accurately localize and classify objects in complex visual scenes.

## [Basics of object detection](#toc.xhtml_zh64)

In AI, an object detection task requires object localization in the given image and classification of the localized object. Unlike basic regression and classification tasks, in object detection, the model returns an array of values, which typically includes the coordinates of the bounding box along with corresponding class labels and confidence scores.

For each detected object, the model provides the coordinates of a bounding box that surrounds the object. There are different conventions to represent the bounding boxes. Each convention ensures that the returned values are sufficient to draw the bounding boxes on the given image. In one convention, the bounding box is usually represented as (x, y, w, h), where (x, y) denotes the coordinates of the box’s top-left corner, and (w, h) represents the width and height of the box, respectively. In another way of representation, (x, y) denotes the coordinates of the middle point of the box. The coordinates can also be represented by a set of four values: (x_min, y_min, x_max, y_max). The (x_min, y_min) coordinates represent the top-left corner of the bounding box. These values specify the pixel location of the box’s upper left corner, usually starting from the top-left corner of the image or frame. The (x_max, y_max) coordinates represent the bottom-right corner of the bounding box. If required, the width of the bounding box can be calculated as (x_max - x_min) and the height as (y_max - y_min). These coordinates allow for the precise localization of objects within an image, enabling subsequent analysis, tracking, or further processing based on the detected objects. The example of coordinates is shown in the following figure:

![](images/Figure_6.2.png)

Figure 6.2:  Coordinates of bounding boxes

Along with the bounding box coordinates, the model assigns a class label to each detected object. These labels represent the category or type of object present in the bounding box, such as car, person, cat, etc.

Each bounding box prediction is accompanied by a confidence score, also known as the detection score or probability. The confidence score indicates the model’s confidence or certainty that the detected object belongs to the assigned class label. Higher confidence scores generally indicate more reliable and accurate predictions. All this information allows for precise localization, classification, and subsequent analysis of objects within the scene.

### [Loss functions in object detection tasks](#toc.xhtml_zs51)

In object detection, the loss function used is typically a combination of several components, considering both the localization accuracy and the classification performance. The localization loss measures the discrepancy between the predicted bounding box coordinates and the ground truth bounding box coordinates. It quantifies the accuracy of the predicted bounding box’s position and size.

Regression losses, such as the Mean Square Error (MSE) loss, can be used here to compute the difference between the predicted and ground truth bounding box coordinates.

The classification loss evaluates the accuracy of predicted class labels for each bounding box. It measures the dissimilarity between the predicted class probabilities and the true class labels. The commonly used classification loss is the cross-entropy loss or the softmax loss, which calculates the negative log-likelihood of the predicted class probabilities.

The overall loss used in object detection is often a linear combination or a weighted sum of these individual loss components. The relative weights assigned to each component can be adjusted based on the specific requirements of the task or the dataset being used.

### [Evaluation metrics](#toc.xhtml_zs52)

Evaluating the performance of object detection models requires a set of metrics that measure how accurately the model identifies and localizes objects within images or videos. Some commonly used evaluation metrics for object detection include:

Intersection over Union (IoU): IoU is a crucial evaluation metric used in object detection tasks to measure the accuracy and overlap between predicted bounding boxes and ground truth annotations. IoU provides a quantitative measure of how well an object detection model localizes objects within an image.

IoU, often referred to as the Jaccard index or Jaccard similarity coefficient, quantifies the degree of overlap between two bounding boxes: the predicted bounding box by an object detection model and the ground truth bounding box provided by human annotations. IoU is a value between 0 and 1, where a higher value indicates better alignment and accuracy.

Refer to the following figure showing the predicted bounding box and the ground truth bounding box. We need to calculate the degree of overlap between them:

![](images/Figure_6.3.png)

Figure 6.3: Overlapping of bounding boxes

The calculation of IoU involves comparing the spatial intersection and union between two bounding boxes. Let us break down the steps:

1. Intersection area: To compute the intersection area, the bounding boxes’ overlapping region is determined by finding the coordinates of the top-left and bottom-right corners where the boxes intersect. The width and height of the intersection region are computed accordingly.

Refer to the following figure showing the intersection area (the shaded region) of the two bounding boxes from the original figure above:

![](images/Figure_6.4.png)

Figure 6.4: Intersection of bounding boxes

2. Union area: The union area encompasses the total region covered by the predicted bounding box and the ground truth bounding box. It is calculated by summing the areas of the individual boxes and subtracting the intersection area to avoid double counting.

Refer to the following figure showing the union area (the shaded region) of the two bounding boxes from the original figure above:

![](images/Figure_6.5.png)

Figure 6.5: Union of bounding boxes

3. IoU calculation: The IoU value is obtained by dividing the intersection area by the union area, as expressed by the formula:

IoU = Intersection Area / Union Area

The IoU value serves as a performance measure for object detection models. It provides insights into the accuracy of the localization and overlap between predicted and ground truth bounding boxes. Key points to consider include:

a. Threshold for detection: A common practice is to define a threshold IoU value to determine whether a predicted bounding box is considered a true positive or a false positive. This threshold may vary depending on the specific application and requirements.

b. Evaluation and performance: IoU is used as an evaluation metric to assess the performance of object detection models. Higher IoU values indicate better detection accuracy, while lower values signify poor localization.

c. Setting IoU thresholds: Choosing an appropriate IoU threshold depends on the application’s requirements. A higher threshold will lead to stricter detection criteria, potentially reducing false positives but increasing the chance of missing objects. Conversely, a lower threshold may result in higher recall but more false positives.

IoU serves as a valuable tool in enhancing the accuracy and reliability of object detection systems, paving the way for advancements in computer vision and applications.

#### [Average precision](#toc.xhtml_za19)

Average Precision (AP) measures the precision of object detection at various IoU thresholds and averages them. The area under the precision-recall curve is calculated, and then AP is computed. This metric provides a comprehensive assessment of the model’s performance across different IoU levels.

#### [Mean average precision](#toc.xhtml_za20)

Mean Average Precision (mAP) is the average of AP values calculated for different object categories. It is a widely used metric for summarizing the overall performance of an object detection model on multiple classes.

#### [Precision and recall](#toc.xhtml_za21)

Precision is the ratio of true positive detections to the total number of predicted positive detections. Recall (sensitivity) is the ratio of true positive detections to the total number of ground truth positive instances. Precision and recall can be plotted against each other to visualize the trade-off between them.

#### [F1 score](#toc.xhtml_za22)

The F1 score is the harmonic mean of precision and recall. It provides a single value that considers both false positives and false negatives, making it useful for comparing models.

#### [Precision-recall curve](#toc.xhtml_za23)

The precision-recall curve is a graphical representation of the precision and recall values at different confidence thresholds. It helps in selecting an appropriate threshold that balances precision and recall based on the application’s requirements.

#### [Receiver operating characteristic curve](#toc.xhtml_za24)

While more common in binary classification tasks, the Receiver Operating Characteristic (ROC) curve plots the true positive rate against the false positive rate at different confidence thresholds. The area under the ROC curve (AUC-ROC) can provide insights into the overall performance.

| Note: It is important to choose evaluation metrics that align with the specific goals of the underlying object detection application. |

### [Non-maximum suppression](#toc.xhtml_zs53)

Object detection algorithms often generate multiple bounding box predictions for the same object, leading to redundancy and decreased accuracy. Non-maximum suppression (NMS) is a post-processing technique used in object detection algorithms to eliminate redundant bounding box predictions and retain only the most accurate and confident detections. It aims to ensure that each object in the scene is represented by a single bounding box with the highest confidence score. IoU plays a crucial role in the NMS step. Bounding boxes with high IoU values are pruned to retain only the most confident and accurate predictions.

Let us dive into the step-by-step workflow of non-maximum suppression:

1. Input: NMS takes the set of bounding boxes generated by an object detection algorithm as input. Each bounding box consists of coordinates (x, y) for the top-left corner and (x’, y’) for the bottom-right corner, along with a confidence score indicating the likelihood of containing an object.

2. Sorting by confidence scores: The bounding boxes are sorted in descending order based on their confidence scores. This ensures that the box with the highest confidence is considered first.

3. Selecting the highest-scoring box: The box with the highest confidence score is selected as detection and added to the final list of predictions. This box represents the most probable location of an object.

4. IoU: The IoU metric is used to measure the overlap between the selected box and the remaining bounding boxes.

5. Thresholding and suppression: A predefined threshold is set to determine the level of overlap required for suppression. Boxes with IoU values above this threshold are considered redundant and suppressed, as they likely correspond to the same object. Only the box with the highest confidence score among the overlapping boxes is retained.

6. Iterative process: The process is repeated iteratively for the remaining unprocessed boxes. Each time a box is selected and added to the final predictions, overlapping boxes above the threshold are suppressed.

7. Final predictions: Once all the boxes have been processed, the remaining non-suppressed boxes are considered the final predictions. These bounding boxes represent the accurate and non-redundant detections of objects in the scene. Refer to the following figure:

![](images/Figure_6.6.png)

Figure 6.6: Before and after non-maximum suppression

Non-maximum suppression offers several benefits in object detection:

*   By eliminating redundant bounding box predictions, NMS ensures that each object is represented by a single detection with the highest confidence score. This results in more accurate localization and classification of objects.
*   NMS helps reduce the number of false positive detections by removing spurious bounding boxes that may have been generated due to noise or overlapping regions.
*   The elimination of redundant boxes reduces the computational overhead for subsequent processing steps. NMS helps optimize the detection pipeline by eliminating unnecessary calculations and streamlining further analysis.
*   Non-Maximum Suppression can handle object detection scenarios involving multiple classes. It performs suppression independently for each class, ensuring accurate and non-overlapping predictions across different object categories.

### [Anchor boxes](#toc.xhtml_zs54)

One key concept that has significantly contributed to the success of modern object detection models is the use of anchor boxes. Anchor boxes, also known as prior boxes, are pre-defined bounding boxes of different sizes, aspect ratios, and positions. They act as reference templates that help object detection models localize and classify objects within an image. These anchor boxes serve as starting points for the model to predict the accurate bounding boxes and object classes.

Objects can appear in different sizes and shapes within an image, and anchor boxes provide a mechanism to address this variability. They enable object detection models to learn and generalize the concept of object shape and size, making them capable of detecting objects at different scales.

Anchor boxes are generated by defining a set of boxes with different scales and aspect ratios. These boxes are typically placed at predefined positions within a grid over the image or at various locations on feature maps obtained from a convolutional neural network. During training, the anchor boxes are matched with ground truth objects based on their overlap or IoU. Each anchor box is assigned a positive label if it has the highest IoU with a ground truth object and a negative label if its IoU is below a certain threshold. This process helps establish the association between anchor boxes and actual objects.

The anchor boxes act as reference points for predicting the accurate bounding box coordinates. The model learns to estimate the offset values (the difference between the anchor box and the ground truth box) during training. These offset values are then used to adjust the anchor box and refine it to better fit the object’s true boundaries.

By using anchor boxes with different sizes and aspect ratios, object detection models can handle the diversity of object appearances in an image. Multiple sets of anchor boxes, often associated with different feature maps, enable the model to detect objects at different scales and aspect ratios simultaneously.

Refer to the following figure, where two different anchor boxes have been used to detect two different objects at different scales and aspect ratios:

![](images/Figure_6.7.png)

Figure 6.7: Anchor boxes

The use of anchor boxes enables the detection of multiple objects within an image. The model can predict multiple bounding boxes associated with different anchor boxes, capturing the presence of multiple objects simultaneously.

### [Feature pyramid network](#toc.xhtml_zs55)

The Feature Pyramid Network (FPN) was initially proposed in the context of the faster Region Convolutional Neural Network (RCNN) object detection framework. It has since been adopted and adapted by various other models. The main purpose of the FPN is to address the challenge of detecting objects at different scales in an image. In object detection, it is essential to detect both small and large objects accurately. FPN addresses this issue by constructing a feature pyramid, which is a multi-scale representation of the input image. It combines features from different levels of a CNN by introducing lateral connections and upsampling operations. The feature pyramid allows the model to capture both high-level semantic information and low-level spatial details, enabling effective object detection across different scales to achieve better localization and recognition of objects across the image.

## [Understanding object detection models](#toc.xhtml_zh65)

Object detection models are computer vision models designed to identify and locate objects within images or video frames. These models are trained to recognize and classify multiple objects of interest in an image, and they provide information about the object’s position through bounding boxes. Object detection models enable automation by automatically analyzing large amounts of visual data and identifying specific objects of interest. In this section, we will learn about the working principles of different object detection models.

### [Single-shot multibox detector](#toc.xhtml_zs56)

Among the various object detection models, Single Shot Multibox Detector (SSD) has gained popularity due to its efficiency and accuracy. In this section, we will delve into the workings of SSD and understand how it revolutionizes object detection.

SSD is a real-time object detection model introduced by Wei Liu^([1](#chap06.xhtml_footnote-049)) et al. in 2016\. It is designed to overcome the limitations of traditional object detection models by offering faster and more accurate detection of objects. SSD represents the bounding boxes into a set of default boxes over different aspect ratios and scales. During prediction, the model generates scores for the presence of each object category in each default box. It then adjusts the box to better match the objects’ shape. The model also combines predictions from multiple feature maps with different resolutions to naturally handle objects of various sizes. Feature maps are the image features produced by the convolutional layers.

The SSD model operates through a series of convolutional layers that analyze an input image at multiple scales and extract features. Refer to the architecture of the SSD model in the following figure. It has been taken as it is from the original paper:

![](images/Figure_6.8.png)

Figure 6.8:  SSD architecture

Let us break down the key steps of the workflow:

1. Baseconvolutional network: The first part of SSD is a base convolutional network. In the original paper, researchers used a VGG-16 network, but other networks, such as ResNet, also work. This network processes the input image and gradually reduces its spatial dimensions while capturing features at different scales.

2. Multiscale feature maps: SSD adds convolutional feature layers to the end of the base network to detect objects of various sizes. For each feature map, a set of default bounding boxes, called default boxes, is defined. These feature maps are obtained from multiple layers with different resolutions. These boxes act as reference templates of different aspect ratios and scales. As the image passes through the network, each added feature layer produces a fixed set of detection predictions using a set of convolutional filters.

3. Predicting class scores and offsets: The next step involves predicting the class scores and offsets for each default box. For each box, the model computes class probabilities, indicating the presence or absence of different object categories. Additionally, it predicts offsets (adjustments) for refining the default box to fit the ground truth bounding box more accurately.

4. Non-maximum suppression (NMS): The model performs non-maximum suppression to remove redundant or overlapping bounding boxes.

5. Final predictions: Finally, the remaining bounding boxes with their corresponding class probabilities and offsets are considered the final predictions. These predictions provide information about the detected objects and their positions within the input image.

SSD offers several advantages that make it a popular choice for object detection:

• SSD achieves real-time object detection due to its single-shot nature, avoiding the need for complex region proposal networks.

• By incorporating feature maps at multiple scales, SSD can detect objects of different sizes, improving accuracy and handling scale variations.

• SSD’s architecture allows for efficient inference, making it suitable for deployment on resource-constrained devices such as embedded systems and mobile devices.

By understanding the inner workings of SSD, we can leverage its capabilities to build innovative solutions in the field of computer vision.

### [Using SSD models](#toc.xhtml_zs57)

Unlike convolutional neural networks, TensorFlow does not provide Keras layers for any object detection model. Instead, TensorFlow Hub provides a collection of TensorFlow 2 Object Detection models trained on the COCO 2017 dataset. TensorFlow Hub is a library and platform developed by Google that provides a repository of pre-trained machine learning models or modules, including pre-trained object detection models, which can be reused for various tasks. We can easily integrate these models into our object-detection applications to leverage the power of pre-trained models without the need to train them from scratch.

We will use the pre-trained models from TensorFlow Hub to build our object detection applications. The list of object detection models can be found at:

https://tfhub.dev/tensorflow/collections/object_detection/

The object detection models available at TensorFlow Hub were developed using the TensorFlow Object Detection API^([2](#chap06.xhtml_footnote-048)). The TensorFlow Object Detection API is an open-source framework built on top of TensorFlow that makes it easy to construct, train, and deploy object detection models. However, the TensorFlow object detection API is no longer being maintained to be compatible with new versions of external libraries. Hence, we will not use this API to build our model but use the standard TensorFlow API to build inferences from the pre-trained models.

The pre-trained models in TensorFlow Hub are given in SavedModels format. In TensorFlow 2, the SavedModel format is a standard way to save and load machine learning models. It provides a language-agnostic and platform-independent format that allows us to easily share and deploy models across different environments. It can contain both the model’s architecture (graph) and its trained weights, as well as any additional assets or metadata that are associated with the model.

When we save a TensorFlow 2 model using the SavedModel format, it creates a directory that contains multiple files and subdirectories. A file named saved_model.pb is created that contains the serialized TensorFlow computation graph (model architecture) in a binary format. We can use the tf.saved_model.save() function to save a TensorFlow model into SavedModel format. Conversely, we can load a SavedModel using the tf.saved_model.load() function.

We will use a free-to-use photo from pexels.com, available at:

https://www.pexels.com/photo/man-on-white-horse-next-to-dog-on-grassy-field-162520/

As learned in Chapter 5, Develop CNN-based Image Classifier Apps, pexels.com allows downloading images in a custom size. Since the model to be used was trained with images scaled to 640x640 size, we will put that value as a custom size while downloading the image.

Refer to the original figure below:

![](images/Figure_6.9.jpg)

Figure 6.9:  Input image

To get the pre-trained object detection models from TensorFlow Hub, we need to use a library called tensorflow_hub. We do not need to install it explicitly, as Google Colab comes with this library preinstalled. Let us first import the necessary libraries as shown in the following code:

1. import numpy as np

2. import cv2

3. from google.colab.patches import cv2_imshow

4. import tensorflow as tf

5. import tensorflow_hub as hub

The image downloaded from pexels.com needs to be uploaded to the Google Colab session storage using the Files icon given on the leftmost panel of the Colab notebook. Let us rename the image as horse.jpg. We will use the Python OpenCV library to read and pre-process the image for inference.

OpenCV, or Open-Source Computer Vision, is an open-source computer vision and machine learning library originally developed by Intel in 1999\. The OpenCV community now maintains the library. It is written in C++ and can be used with Python. OpenCV comes up with different functions and algorithms to perform image and video processing, object detection and recognition, and machine learning. For image and video processing, OpenCV supports reading and writing images, cropping and resizing images, applying filters and transformations, and so on.

As shown in the above code, we imported the OpenCV library as cv2. It comes by default in Colab, and we do not need to explicitly install it. To display an image, cv2 provides a function called imshow(). However, this function is disabled in Colab because it causes Jupyter sessions to crash. As a substitution, Colab provides the cv2_imshow() function available in google.colab.patches.

Let us use Python’s OpenCV library to read the image, as shown in the code below:

1. img = cv2.imread("horse.jpg")

2. img= cv2.resize(img, dsize=(640, 640))

3. cv2_imshow(img)

The imread()  function reads an image and returns a NumPy array. In line #2, we resized the image to (640, 640). Though we downloaded the image from pexels.com with the custom size of (640, 640), here is just a second check to make sure we pass the image with the right size to the model. Line #3 displays the image in the Colab notebook.

Since the variable img  is a NumPy array, we can check the shape of this array with the code given below. It should return a tuple (640, 640, 3):

1. img.shape

We will first use the pre-trained SSD model called SSD Mobilenet V1 Object detection model with FPN feature extractor. This model is trained on Microsoft’s COCO 2017^([3](#chap06.xhtml_footnote-047)) dataset with training images scaled to 640x640\. This model accepts the input tensor with shape (1, height, width, 3). Hence, we need to change the image shape of (640, 640, 3) by adding an extra dimension at the beginning. Refer to the code below:

1. img = np.expand_dims(img, 0)

2. img.shape

The shape  attribute should return (1, 640, 640, 3).

We now need to define the model for object detection. We can wrap a pre-trained, saved module from TensorFlow Hub as a Keras Layer using the hub API. We know that the list of object detection models can be found at:

https://tfhub.dev/tensorflow/collections/object_detection/

Refer to the following figure:

![](images/Figure_6.10.png)

Figure 6.10: List of models in TensorFlow Hub

As highlighted in the figure above, clicking on the SSD MobileNet V1 FPN 640x640 option redirects to the page of this model at:

https://tfhub.dev/tensorflow/ssd_mobilenet_v1/fpn_640x640/1

We can either copy the URL from the browser’s address bar or by clicking the Copy URL option shown on the page. Refer to the figure below:

![](images/Figure_6.11.png)

Figure 6.11: Model in TensorFlow Hub

We need this URL to load the SavedModel  using TensorFlow Hub. Refer to the code below:

1. hub_url = "https://tfhub.dev/tensorflow/ssd_mobilenet_v2/fpnlite_640x640/1"

2. object_detector = hub.KerasLayer(hub_url)

As shown in the code above, we loaded the  SavedModel  format as a Keras layer. We can now use this Keras layer in our model:

We will write a create_model() function to create the model using TensorFlow functional API. Refer to the code below:

1. def create_model():

2. img_input = tf.keras.Input(shape=(None, None, 3), dtype=tf.uint8)

3. outputs = object_detector(img_input)

4. model = tf.keras.Model(inputs=img_input, outputs=outputs)

5. return model

6.  

7. model = create_model()

As given in the code above, we used an Input and the SSD-based object_detector  layer to create the final model. In line #7, we called the create_model()  function and created a model.

We can pass the processed image as input to the model for predicting the objects. Refer to the code below:

1. detector_output = model.predict(img)

The output of the model, detector_output, is a dictionary. Let us see the keys of this dictionary. Refer to the figure below:

![](images/Figure_6.12.png)

Figure 6.12: Keys present in the output

As shown in the figure above, the model’s predicted output contains eight keys. These keys are explained below:

*   detection_multiclass_scores:  It contains class score distribution for detection boxes in the image. There are 91 classes in the Microsoft COCO 2017 dataset.
*   raw_detection_scores:  It contains class score logits for raw detection boxes.
*   detection_classes: It contains the detection class index from the label file. We will download this label file and extract the names of 91 classes.
*   detection_scores: It contains the detection scores for all bounding boxes detected.
*   detection_boxes: It contains the bounding box coordinates in the following order: [ymin, xmin, ymax, xmax].
*   raw_detection_boxes: It contains decoded detection boxes without non-maximum suppression.
*   detection_anchor_indices: It contains the anchor indices of the detections after NMS.
*   num_detections: It contains the number of detections.

We will need detection_boxes, detection_scores, and detection_classes to get the final bounding boxes detected.

We need the file containing the details of the labels of the COCO 2017 dataset. The file is available in the GitHub repository of TensorFlow’s Object Detection API. The URL is: https://github.com/tensorflow/models/blob/master/research/object_detection/data/mscoco_complete_label_map.pbtxt

We will download this file using the wget command. Refer to the code below:

1. !wget -qq https://raw.githubusercontent.com/tensorflow/models/master/research/object_detection/data/mscoco_complete_label_map.pbtxt

We used the Linux command wget to download the file. Notice that the URL used with the wget command is for the raw version of the file. This URL can be found in GitHub by clicking on the “raw” option. Also, notice there is an exclamation mark before the wget command since it is a Linux command and not Python code.

Once the label map file is downloaded to the Colab environment, we can see the content of the file by double-clicking on it. Refer to the figure below:

![](images/Figure_6.13.png)

Figure 6.13:  Label map file

As shown in the figure above, this label map is a type of text-mapping file containing the class names of the COCO 2017 dataset. We do not need the item ID or name. We are interested only in extracting the display_name  values. Let us create a function called get_labels() that will read this file and extract the values associated with display_name. Refer to the code below:

1. def get_labels(file):

2.   labels = list()

3.   with open(file, "r") as file:

4. for line in file:

5.   if "display_name" in line:

6. labels.append(line.split("\"")[1])

7.   return labels

8.  

9. LABELS = get_labels("mscoco_complete_label_map.pbtxt")

As shown in the code above, we are reading the file line by line. For each line, we are checking if the string display_name is present in it. If this string is found in the line, we split the line using the quotation mark (“) as the separator. As shown in the figure above, the line containing the display_name  string also contains two quotation marks. If we split the line using the quotation mark as the separator, we get a total of three items and the 1^(st) item contains the actual class name. Hence, in line #6 of the above code, we extract the 1^(st) item from the split result and append it to the list called labels. Once all the lines are finished reading, we return the list labels. At line #9, we call this get_labels()  function, giving the label file name as an argument and storing the returned result in a variable called LABELS. This LABELS is now a list of 91 classes of the COCO 2017 dataset.

We will eventually draw the detected bounding boxes on the given input image. For good visualization, instead of keeping the color of the bounding boxes the same for all the detected classes, it is better to have different colors for different classes. We will make a list of colors for the 91 classes. The color value is nothing but a list of three integers for RGB having a value between 0 and 255\. Refer to the code below:

1. BB_COLORS = np.random.randint(0, 255, size=(len(LABELS), 3))

As shown in the code above, len(LABELS)  returns the number of classes, that is, 91\. We generated a list of 91 values where each row corresponds to a label, and each column represents the RGB values for that label’s color. The RGB values are randomly generated within the limit of 0 and 255\. These randomly generated colors can be used to visually distinguish and annotate the bounding boxes associated with different objects during the object detection process.

We can now write a function called draw_bounding_boxes() that reads the predicted output of the model and draws the bounding boxes on the input image. Refer to the code below:

1. def draw_bounding_boxes(img, output, colors, labels):

2.   bounding_boxes = output["detection_boxes"][0].shape[0]

3.   (H, W) = img.shape[1], img.shape[2]

4.   for i in range(bounding_boxes):

5. confidence = output["detection_scores"][0][i]

6. if confidence > 0.5:

7.   ymin,xmin,ymax,xmax = output["detection_boxes"][0][i]

8.   class_id = int(output["detection_classes"][0][i])

9.  

10.   color = [int(c) for c in colors[class_id]]

11.   cv2.rectangle(img[0], (round(xmin*W), round(ymin*H)), (round(xmax*W), round(ymax*H)), color, 2)

12.  

13.   text = "{0}: {1:.4f}".format(labels[class_id], confidence)

14.   cv2.putText(img[0], text, (round(xmin*W), round(ymin*H) - 5), cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 2)

15.   return img

As shown in the above code, the defined function draw_bounding_boxes()  takes four inputs - the input image, the output of the object detection model, the list of RGB color values that correspond to different object classes, and the list of labels corresponding to the object classes. Line #2 determines the number of bounding boxes in the output from the first dimension’s shape of detection_boxes values. Line #3 extracts the height (H) and width (W) of the image. The code then iterates over each bounding box and retrieves the confidence score of the bounding box from detection_scores values. If confidence is above a threshold (0.5 in this case), that bounding box will be considered. Line #7 extracts the coordinates of the bounding box from detection_boxes values. Line #8 retrieves the class ID of the detected object from detection_classes values. The corresponding color from the colors list is extracted based on the class ID. Line #11 draws a rectangle on the image using OpenCV’s rectangle() function. The rectangle’s coordinates are scaled according to the image dimensions (H and W), and its color is determined by the color variable. The thickness of the rectangle’s lines is specified as 2.

Line #13 creates a text string that consists of the object label and the confidence score, formatted to display up to four decimal places. Line #14 adds the text label to the image using OpenCV’s putTex() function. It is positioned just above the top-left corner of the bounding box.

We can now call this function and display the result. Refer to the code below:

1. output_img = draw_bounding_boxes(img, detector_output, BB_COLORS, LABELS)

2. cv2_imshow(output_img[0])

Refer to the following figure to see the displayed result:

![](images/Figure_6.14.png)

Figure 6.14: Output generated by the SSD model

As shown in the figure above, the model correctly detected the person and the horse with 64.39% and 69.51% confidence, respectively. The dog was, however, not detected by this model.

| Note: Though the SSD model was trained with the images scaled to 640x640, passing the input image of the same shape is not compulsory. The model can handle images of variable length. We may skip the cv2.resize() function applied earlier and keep the image shape as it is. |

Since we got the output from the model, we may try to see the amount of time this model takes to predict from the given image. We can add times before and after calling the model’s predict() function. Refer to the figure below:

![](images/Figure_6.15.png)

Figure 6.15: Inference time of the MobileNets-based SSD model

As shown above, the model took 0.68 seconds to make the inference. This SSD model uses MobileNets for convolution. MobileNets are lightweight convolutional neural networks specially designed for mobile and embedded vision applications. Hence, the inference time was quite small. Let us try now with a more complex SSD model with 152-layer ResNet available at:

https://tfhub.dev/tensorflow/retinanet/resnet152_v1_fpn_640x640/1

Refer to the following code:

1. hub_url = "https://tfhub.dev/tensorflow/retinanet/resnet152_v1_fpn_640x640/1"

2. object_detector = hub.KerasLayer(hub_url)

3.  

4. model = create_model()

We created the model with the URL given. We can read the image, resize, and expand the dimension as performed earlier. Let us now see the inference time in the following figure:

![](images/Figure_6.16.png)

Figure 6.16: Inference time of the ResNet-based SSD model

As shown in the figure above, the inference time is quite more than that of the SSD MobileNets model.

| Note: We used only the CPU for inference, and there was no hardware accelerator selected for this Colab notebook. If we use GPU runtime, the inference time reduces significantly, but the inference time of MobileNets-based SSD remains lesser than its ResNet-based counterpart. |

## [Region-based convolutional neural networks](#toc.xhtml_zh66)

Region-based Convolutional Neural Network (R-CNN^([4](#chap06.xhtml_footnote-046))) is a two-stage object detection framework that combines the power of CNNs with region proposal algorithms to achieve accurate object localization and classification. The key idea behind R-CNN is to first propose potential regions of interest in an image and then apply a CNN to each proposed region for object classification. Let us break down the R-CNN pipeline step-by-step:

1. Region proposal: The first stage of R-CNN involves generating region proposals within the image. This is typically done using selective search, a region proposal algorithm that identifies potential object regions based on low-level image features such as color, texture, and intensity.

2. Feature extraction: Next, a 4096-dimensional feature vector from each proposed region is extracted. The CNN takes the feature maps obtained from regions and processes them through a series of convolutional, pooling, and fully connected layers.

3. Bounding box regression: R-CNN also performs bounding box regression to refine the localization of the proposed regions.

R-CNN introduced several advancements in object detection, including improved localization accuracy and the ability to handle multiple object classes. However, it also comes with certain limitations. R-CNN is computationally expensive due to its two-stage pipeline and the need to process each proposed region individually. This makes it slower compared to other object detection models, limiting its real-time applicability in certain scenarios.

R-CNN has paved the way for subsequent advancements in object detection. Its limitations prompted the development of faster and more efficient models such as Fast R-CNN, Faster R-CNN, and Mask R-CNN. These models introduced shared feature extraction, region proposal networks, and pixel-level segmentation capabilities, addressing the shortcomings of R-CNN.

### [Using R-CNN models](#toc.xhtml_zs58)

Let us implement an R-CNN model from the pre-trained models available at TensorFlow Hub. We will use Faster-RCNN with 101 layers of ResNet available at:

https://tfhub.dev/tensorflow/faster_rcnn/resnet101_v1_640x640/1

Refer to the following code:

1. hub_url = "https://tfhub.dev/tensorflow/faster_rcnn/resnet101_v1_640x640/1"

2. object_detector = hub.KerasLayer(hub_url)

3.  

4. model = create_model()

Let us perform inference and see the inference time in the following figure:

![](images/Figure_6.17.png)

Figure 6.17: Inference time of the RCNN model

We will draw the bounding boxes from the inferred output using the following code:

1. output_img = draw_bounding_boxes(img, detector_output, BB_COLORS, LABELS)

2. cv2_imshow(output_img[0])

Refer to the following figure to see the displayed result:

![](images/Figure_6.18.png)

Figure 6.18: Output generated by the RCNN model

One interesting thing to notice in the above figure is the dog has also been identified by this model. Also, the predicted confidence scores are quite higher.

Object detection models are often deployed at remote locations on mobile devices. Internet connectivity may be totally absent or sporadically available in many scenarios. In that case, creating the object detector model from TensorFlow Hub using the URL may not be feasible. We can pre-download the model as a tar.gz file to the device before commissioning it and then create the object detector from the downloaded model. Hence, every time the device or the AI application is restarted, we do not need the URL to use. We can load the object detector to memory using the downloaded model stored in the device’s disk storage.

The tar.gz files of the models are available at TensorFlow 2 Detection Model Zoo: https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md.

Refer to the following figure:

![](images/Figure_6.19.png)

Figure 6.19: SavedModel archives

We need to right-click on the link of the intended model and copy the link. The copied link or URL is ended with the tar.gz extension. We will use this URL to download the tar.gz file using the wget  command. Refer to the following code:

1. !wget -qq http://download.tensorflow.org/models/object_detection/tf2/20200711/faster_rcnn_resnet101_v1_640x640_coco17_tpu-8.tar.gz

Next, we will untar the downloaded archive file to extract the required directories and files. Refer to the following code:

1. !tar -zxvf faster_rcnn_resnet101_v1_640x640_coco17_tpu-8.tar.gz

We can now see that a directory having the name of the model has been created in Colab’s session storage. Refer to the following figure:

![](images/Figure_6.20.png)

Figure 6.20: SavedModel directory

Inside the created directory, there is another directory called saved_model. This directory contains a file called saved_model.pb. This is a Protocol Buffers (protobuf) file used to define the configuration and specifications of TensorFlow models in a standardized way.

If we can see the saved_model.pb  file present, we can load the TensorFlow model. We need to use the saved_model.load()  function and give the path of the saved_model  directory. Refer to the following code:

1. saved_model = tf.saved_model.load("/content/faster_rcnn_resnet101_v1_640x640_coco17_tpu-8/saved_model")

2. object_detector = hub.KerasLayer(saved_model)

3. model = create_model()

As shown above, we loaded the saved model and created a Keras layer. Then, we called the create_model()  function as we did earlier. We also can now use this model to predict and then call the draw_bounding_boxes() function as we did earlier.

### [You only look once](#toc.xhtml_zs59)

Among the various object detection models, You Only Look Once (YOLO) has gained immense popularity. YOLO^([5](#chap06.xhtml_footnote-045)) takes a fundamentally unique approach by formulating object detection as a single regression problem. The characteristics of YOLO are mentioned below:

*   At its core, YOLO implements a convolutional neural network. YOLO divides the input image into a grid of cells. Each cell is responsible for predicting the presence and characteristics of objects located within its boundaries. For instance, if an object spans multiple cells, the cell containing its center would be primarily responsible for detecting and localizing it.
*   To accommodate objects of various shapes and sizes, YOLO utilizes anchor boxes. During training, the model learns to adjust and refine these anchor boxes to better fit the ground truth bounding boxes of objects present in the training data.
*   For each grid cell, YOLO predicts multiple bounding boxes (typically 2 or 3) along with corresponding class probabilities. Each bounding box contains coordinates of the box’s center relative to the cell, the width and height of the box, and a confidence score reflecting the likelihood of containing an object. Additionally, the model assigns class probabilities for each bounding box, indicating the probability of belonging to a particular class.
*   To filter out duplicate detections and improve precision, YOLO employs non-maximum suppression.

Refer to the following figure showing the architecture of YOLO. It has been taken as it is from the original YOLO paper:

![](images/Figure_6.21.png)

Figure 6.21: YOLO architecture

YOLO’s single-pass approach makes it incredibly fast, allowing real-time object detection applications. YOLO captures contextual information by considering the entire image as a whole, ensuring a better understanding of relationships between objects. Over the years, several versions of YOLO have been developed, each bringing advancements and improvements to the field of computer vision. YOLOv1, the original version, pioneered the concept of single-stage object detection. Despite its real-time performance, YOLOv1 faced challenges in accurately detecting small objects and localizing with precision.

To overcome the limitations of its predecessor, YOLOv2^([6](#chap06.xhtml_footnote-044)), also known as YOLO9000, introduced anchor boxes. YOLO9000 utilized the Darknet-19 architecture, a deep neural network having 19 convolutional layers and 5 max-pooling layers trained with a large-scale dataset. YOLOv3^([7](#chap06.xhtml_footnote-043)) applied the Darknet-53 backbone network, a deep neural network having 53 convolutional layers and residual connections. YOLOv3 introduced multi-scale detection and achieved state-of-the-art accuracy while maintaining real-time performance. We will not discuss all the YOLO versions. As of now, YOLOv8 has been released by the company named Ultralytics. YOLOv8 supports multiple vision tasks such as object detection, segmentation, pose estimation, tracking, and classification. Details of all the versions can be found in the comprehensive review^([8](#chap06.xhtml_footnote-042)) of YOLO.

The journey of YOLO is a testament to the power of innovation and continuous improvement, propelling the field of computer vision forward and enabling remarkable applications across various domains.

### [Using YOLO models](#toc.xhtml_zs60)

Unlike SSD and R-CNN, TensorFlow Hub does not contain any pre-trained YOLO model. We will use OpenCV’s Deep Neural Networks (DNN) module, which is a part of the OpenCV library. The DNN module in OpenCV allows us to use pre-trained deep learning models, making it easier to integrate them into computer vision applications.

YOLO’s inventor, Joseph Redmon maintains the Darknet Neural Network Framework with YOLO’s implementations. Darknet is an open-source neural network framework written in C and CUDA available at:

https://github.com/pjreddie/darknet

We will use the configuration and weights files of the pre-trained YOLO3 model from the Darknet framework and load them to OpenCV’s DNN module to make the model.

Let us first download the configuration and weights files using the wget  command. Refer to the code below:

1. !wget -qq https://raw.githubusercontent.com/pjreddie/darknet/master/cfg/yolov3.cfg

2. !wget -qq https://pjreddie.com/media/files/yolov3.weights

The COCO dataset defines 91 classes, but the data has only 80 classes. While the TensorFlow Hub models we used earlier were trained considering the complete 91 class names as labels, the Darknet models are trained considering only 80 actual classes as target labels. We will download the file containing the 80 class names from Darknet’s GitHub repository. Refer to the following code:

1. !wget -qq https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names

We can see that the file called coco.names  is now available in the session storage of the Colab notebook. We can double-click on the file and see its content, as shown in the following figure:

![](images/Figure_6.22.png)

Figure 6.22: coco.names file

As shown in the figure above, in coco.names  files, the class names are stored in each line.

We will first read the image using the OpenCV library as we did earlier. Refer to the following code:

1. img = cv2.imread("horse.jpg")

2. img= cv2.resize(img, dsize=(640, 640))

3. cv2_imshow(img)

We will now read the coco.names file and create the LABELS list:

1. LABELS = list()

2. with open("/content/coco.names", "r") as file:

3.   for line in file:

4. LABELS.append(line.strip())

As shown in the above code, we read the file line by line and append the line’s content to the list called LABELS. Once done, if we check the length of LABELS, it should come as 80\.

We can now read the network model stored in Darknet model files using the readNetFromDarknet() function, as shown in the following code:

1. model = cv2.dnn.readNetFromDarknet('yolov3.cfg', 'yolov3.weights')

The model accepts a 4D NumPy array having dimensions as (images, channels, width, and height). To pass the input image to the model, we need to preprocess the image required for the Darknet model. Refer to the following code:

1. prep_img = img/255.0

2. prep_img = prep_img.transpose(2, 0, 1)

3. prep_img = np.expand_dims(prep_img, 0)

As shown in the code above, line #1 performs normalization of the image by dividing the pixel values by 255\. We store the result in a new variable called prep_img  so that the original image (img) is not altered. We will need the original image later to draw the bounding boxes. Line #2 uses NumPy’s transpose() function to change the orientation of the axes in the image. The image shape by default is (height, width, and the number of channels). We need the channel information at the beginning so that the shape becomes (the number of channels, height, width). In the transpose() function, we pass the new orientation where the 2^(nd) axis comes first, followed by the 0^(th) and 1^(st) axes. Line #3 adds an extra dimension at the beginning, as we did earlier. Shapes of the original image and the preprocessed image are shown in the following figure:

![](images/Figure_6.23.png)

Figure 6.23: Shapes of the images

We will now pass the input image to the OpenCV’s DNN model using the setInput() function. We will use the forward()  function of OpenCV’s DNN model to run the forward pass to compute output. We need to pass the names of the output layers to the forward()  function for which we will get the output. Names of the output layers can be received using the getUnconnectedOutLayersNames()  function. Refer to the following code:

1. output_layers = model.getUnconnectedOutLayersNames()

2. model.setInput(prep_img)

3. detector_output = model.forward(output_layers)

We can print the variable output_layers and see the names as shown in the following figure:

![](images/Figure_6.24.png)

Figure 6.24: Output layers

The YOLO model has 3 outputs: one for large objects, one for medium objects, and one for small objects. Hence, the model output (detector_outputs) is a tuple of three sets of outputs. Each set further contains a set of vectors of length 85 each. Out of these 85 values, the first 4 values are related to the bounding box (X-coordinate of center, Y-coordinate of center, box width, box height), 1 value of confidence, and 80 values of class confidence for the target classes mentioned in coco.names file. One thing to notice is that, unlike the TensorFlow Hub model, Darknet YOLO returns the center coordinates (X, Y) of the bounding boxes followed by the boxes’ width and height. Refer to the following figure to understand the output shapes:

![](images/Figure_6.25.png)

Figure 6.25: Output shapes

We will extract the bounding boxes and confidence scores (probabilities) by iterating through these three sets of outputs. Refer to the following code:

1. def get_bounding_boxes(detector_outputs):

2. bounding_boxes = []

3. confidences = []

4. class_ids = []

5. (H, W) = img.shape[:2]

6.  

7. for output in detector_outputs:

8.   for detection in output:

9.    detection_scores = detection[5:]

10.    class_id = np.argmax(detection_scores)

11.    confidence = detection_scores[class_id]

12.  

13.    if confidence > 0.5:

14. centerX, centerY, width, height = \

15.   np.array([detection[0]*W,

16. detection[1]*H,

17. detection[2]*W,

18. detection[3]*H])

19.   

20. x = round(centerX - (width / 2))

21. y = round(centerY - (height / 2))

22. bounding_boxes.append([x, y, round(width), round(height)])

23. confidences.append(confidence)

24. class_ids.append(class_id)

25.  

26. return bounding_boxes, confidences, class_ids

27.  

28. bounding_boxes, confidences, class_ids = get_bounding_boxes(detector_outputs)

As shown in the code above, line #7 loops over each layer’s output, and line #8 iterates through each of the detections. Line #9 extracts the detection scores, which start from the 5^(th) element, as discussed earlier. We then detect the index or position of the maximum score in the array and the maximum value. While the maximum value gives us the confidence probability, the index or position helps us to detect the predicted class. Line #13 checks if the confidence score or probability is greater than a minimum threshold. If the score is more than the threshold, we get the coordinates of the center coordinates of the bounding boxes and the boxes’ width and height from the first four values of the array. Lines #20 and #21 calculate the coordinates (x, y) of the top-left corner of the bounding box from the center point. All these derived values of coordinates, confidence scores, and class IDs are returned from the function. We can call this function with the detector_outputs to get the derived values.

Unlike the TensorFlow Hub model, the YOLO model does not apply non-maximum suppression (NMS) implicitly on the derived bounding boxes. We will apply OpenCV’s built-in DNN module implementation of NMS as shown in the following code:

1. indices = cv2.dnn.NMSBoxes(bounding_boxes, confidences, 0.5, 0.3)

As shown in the code above, we passed the derived bounding boxes, confidence scores, score threshold, and nms threshold values to the  NMSBoxes() function. This function returned the kept indices of bounding boxes after NMS.

We will write a new function called draw_bounding_boxes_yolo()  that takes 7 inputs – the original image, indices from NMSBoxes(), outputs of the get_bounding_boxes() function derived earlier, colors, and labels. Refer to the following code:

1. def draw_bounding_boxes_yolo(img, indices, bounding_boxes, confidences, class_ids, colors, labels):

2.  

3. if len(indices) > 0:

4.   for i in indices.flatten():

5.    (x, y) = (bounding_boxes[i][0], bounding_boxes[i][1])

6.    (w, h) = (bounding_boxes[i][2], bounding_boxes[i][3])

7.  

8.    color = [int(c) for c in colors[class_ids[i]]]

9.  

10.    cv2.rectangle(img, (x, y), (x + w, y + h), color, 2)

11.    text = "{0}: {1:.4f}".format(labels[class_ids[i]], confidences[i])

12.    cv2.putText(img, text, (x, y-5), cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 2)

13. return img

As shown above, we consider only the bounding boxes from the given indices. These are the dominant ones after performing the NMS operation. We extracted the top-left coordinates, width, and height and calculated the bottom-right coordinates to draw the rectangles. We will call this function and plot the image as well as shown in the following code:

1. output_img = draw_bounding_boxes_yolo(img, indices, bounding_boxes, confidences, class_ids, BB_COLORS, LABELS)

2. cv2_imshow(output_img)

The plotted image is shown in the following figure:

![](images/Figure_6.26.png)

Figure 6.26: Output generated by the YOLO model

## [Conclusion](#toc.xhtml_zh67)

This chapter delved into the fascinating world of object detection models. We began by establishing a strong intuition for object detection and understanding the importance of its applications. To lay a solid foundation, we explored the basics of object detection, including essential concepts such as IoU, NMS, anchor boxes, and FPN. These concepts form the backbone of many state-of-the-art object detection algorithms and provide a deeper understanding of their inner workings.

We then ventured into specific object detection models, focusing on SSD, RCNN, and YOLO. By unraveling their architectures, we gained insights into their strengths, weaknesses, and unique characteristics. From the efficient single-shot predictions of SSD to the region-based refinement of RCNN and the real-time efficiency of YOLO, we explored different approaches to tackle the object detection problem.

Furthermore, we learned how to build object detector models by leveraging pre-trained deep learning models using TensorFlow and OpenCV. By equipping ourselves with knowledge about object detection, its underlying principles, and the practical aspects of model building and deployment, we have laid a strong foundation for creating cutting-edge computer vision applications. Object detection continues to be an active area of research and development, with constant advancements pushing the boundaries of what is possible. With the skills and understanding gained from this chapter, we are well-prepared to tackle the challenges and contribute to the exciting field of object detection.

In the next chapter, we will learn about Image-to-text, also known as Optical Character Recognition (OCR), which has revolutionized the way we interact with printed documents and images.

## [Points to remember](#toc.xhtml_zh68)

*   Object detection is a computer vision task that involves identifying and localizing objects within an image or video.
*   IoU is a crucial evaluation metric used in object detection tasks to measure the accuracy and overlap between predicted bounding boxes and ground truth annotations.
*   NMS is a post-processing technique used to eliminate redundant bounding box predictions.
*   Anchor Boxes are predefined anchor shapes and sizes used to predict object bounding boxes with different aspect ratios and scales, enhancing detection versatility.
*   SSD is a popular object detection model that predicts object locations and classes at multiple scales within a single forward pass.
*   R-CNN introduced the concept of region proposals and region-based CNNs for more accurate object detection.
*   YOLO is a real-time object detection model that divides an image into a grid and predicts bounding boxes and class probabilities directly.

## [References](#toc.xhtml_zh69)

*   TensorFlow Hub for object detection models: https://tfhub.dev/tensorflow/collections/object_detection/.
*   OpenCV’s official website: https://opencv.org/
*   Darknet YOLO’s official website: https://pjreddie.com/darknet/yolo/
*   Darknet YOLO’s GitHub repository:  https://github.com/pjreddie/darknet

* * *

[1](#chap06.xhtml_footnote-049-backlink) Wei Liu, Dragomir Anguelov, Dumitru Erhan, Christian Szegedy, Scott Reed, Cheng-Yang Fu, and Alexander C. Berg. “SSD: Single Shot Multibox Detector.” In Computer Vision–ECCV 2016: 14th European Conference, Amsterdam, The Netherlands, October 11–14, 2016, Proceedings, Part I 14, pp. 21-37\. Springer International Publishing, 2016.

[2](#chap06.xhtml_footnote-048-backlink) “Speed/accuracy trade-offs for modern convolutional object detectors.” Huang J, Rathod V, Sun C, Zhu M, Korattikara A, Fathi A, Fischer I, Wojna Z, Song Y, Guadarrama S, Murphy K, CVPR 2017.

[3](#chap06.xhtml_footnote-047-backlink) Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Dollár, and C. Lawrence Zitnick. “Microsoft coco: Common objects in context.” In Computer Vision–ECCV 2014: 13th European Conference, Zurich, Switzerland, September 6-12, 2014, Proceedings, Part V 13, pp. 740-755\. Springer International Publishing, 2014.

[4](#chap06.xhtml_footnote-046-backlink) Ross Girshick, Jeff Donahue, Trevor Darrell, and Jitendra Malik. “Rich feature hierarchies for accurate object detection and semantic segmentation.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 580-587\. 2014.

[5](#chap06.xhtml_footnote-045-backlink) Joseph Redmon, Santosh Divvala, Ross Girshick, and Ali Farhadi. “You only look once: Unified, real-time object detection.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 779-788. 2016.

[6](#chap06.xhtml_footnote-044-backlink) Joseph Redmon, and Ali Farhadi. “YOLO9000: better, faster, stronger.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 7263-7271\. 2017.

[7](#chap06.xhtml_footnote-043-backlink) Joseph Redmon, “YOLOv3: An Incremental Improvement/Joseph Redmon, Ali Farhadi-University of Washington.” (2018).

[8](#chap06.xhtml_footnote-042-backlink) Juan Terven, and Diana Cordova-Esparza. “A comprehensive review of YOLO: From YOLOv1 to YOLOv8 and beyond.” arXiv preprint arXiv:2304.00501 (2023).

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 7
Create a Text and Image Reader](#toc.xhtml_zc07)

## [Introduction](#toc.xhtml_zh70)

Image-to-text is a fascinating area of AI where AI applications output text from a given image input. Image-to-text applications can generate text captions from a given image or read text embedded in an image. We will learn about the first application in chapter 12\. In this chapter, we will learn about the second application, Optical Character Recognition (OCR). OCR is a modern technology that has revolutionized how we interact with printed documents and images. In today’s digital age, images are increasingly important in education, communication, and entertainment. In earlier days, converting text within an image to machine-readable text was a time-consuming and error-prone task that required manual transcription. This is where image-to-text technology comes into play. By converting the text within an image into machine-readable text, image-to-text technology enables us to edit, search, and analyze the content of an image easily. Whether digitizing old documents, extracting text from images on social media, or recognizing license plates, image-to-text technology has a wide range of applications that can significantly improve how we interact with images in our day-to-day lives. The applications of image-to-text technology continue to evolve with the advancements in the field of AI and computer vision.

## [Structure](#toc.xhtml_zh71)

In the chapter, we will discuss the following topics:

*   Image-to-text intuition
*   Understanding OCR
*   Applications
*   Building OCR application using Tesseract
*   Building image-to-text applications using Tensorflow 2

## [Objectives](#toc.xhtml_zh72)

In this chapter, we will learn about an important application of AI called optical character recognition. We will learn about using Python’s Tesseract library to recognize text from images. Then, we will learn about developing an OCR application from scratch using a convolutional neural network model in TensorFlow. This model will be trained using datasets containing handwritten digits and English alphabets.

## [Image-to-text intuition](#toc.xhtml_zh73)

In Chapter 3, Design My First Neural Network Model, we built a fully connected Artificial Neural Network (ANN) to recognize handwritten digits from the MNIST dataset. It was one of the applications of image-to-text technology on a small scale. The image-to-text process, also known as OCR, involves the application of algorithms and software to recognize patterns within the image that correspond to letters, numbers, and other characters and then translate those patterns into digital text. This technology lets us easily extract text from images, making it searchable and editable. The intuition behind image-to-text is to make the process of extracting text from images more efficient, accurate, and automated, which can save time and resources compared to manual transcription.

The image-to-text process can further be extended for videos since the video is a stream of images. While Automated Speech Recognition (ASR) technology is used to convert the audio used in a video to text, image-to-text technology can extract text from video frames, enabling users to search for specific words or phrases within a video. In real-life applications, this technology can be used for indexing and searching video content based on its textual representation, transcribing videos for content analysis, sentiment analysis, extracting valuable insights, etc.

## [Understanding OCR](#toc.xhtml_zh74)

OCR technology has revolutionized the way we interact with printed documents and images. OCR enables us to convert text within an image into machine-readable, digital text that can be further edited, searched, and analyzed.

OCR implements several algorithms and methods to recognize patterns within the image that correspond to text: letters, numbers, and characters. The OCR software can translate those patterns into digital text to be manipulated in various ways. This technology has made it easier to digitize and search through documents, translate text from one language to another, and even extract information from social media images.

Any OCR process involves some basic steps:

1. Preprocessing: Once the images are acquired, preprocessing techniques are applied to enhance the image quality and prepare it for further analysis.

2. Text localization: In this step, the OCR system identifies the regions within the image that contain text. Various techniques such as edge detection, connected component analysis, or deep learning algorithms are employed to detect and segment text areas from the rest of the image.

3. Character segmentation: After localizing the text regions, the OCR system further processes each character within the text.

The OCR system identifies the characters by finding the best match for each character based on the extracted features.

## [Applications](#toc.xhtml_zh75)

OCR has a wide range of applications across various sectors:

*   Document digitization: OCR is widely used to digitize paper-based documents such as contracts, invoices, prescriptions, receipts, and so on. This enables businesses to significantly reduce manual data entry and automate document processing, resulting in greater efficiency and accuracy.
*   Banking and finance: OCR technology extracts information from checks and invoices and digitalizes these documents. This process helps in speeding up the payment process and reducing manual errors. It can also be used for credit card processing, loan applications, and other financial transactions.
*   Healthcare: OCR digitizes patient records, lab reports, and other medical documents. This enables healthcare providers to easily store, search, and analyze patient data, improving patient care and outcomes.
*   Education: OCR technology digitizes textbooks, course materials, notes, and other educational content. This makes it easier for students to access information and for teachers to create customized learning materials.
*   Government: OCR is used for processing passport applications, voter registration, and other government documents. This helps to reduce processing times and improve accuracy.
*   Legal: OCR is used for digitizing and processing legal documents, such as contracts and court records. This helps to reduce manual data entry and improve efficiency, making legal processes more efficient.
*   Retail and e-commerce: OCRs are used for product recognition, helping retailers improve inventory management and reduce errors in product tracking.

OCR technology continuously evolves, with advancements in computer vision and artificial intelligence leading to improved accuracy and efficiency. However, some challenges are still associated with OCR, such as difficulties in recognizing handwriting and certain fonts and the need for high-quality images to achieve accurate results.

Despite these challenges, OCR is a valuable technology that is transforming how we interact with printed materials. With its ability to quickly and accurately extract text from images, OCR is a powerful tool for increasing efficiency and productivity across various industries. In the subsequent sections, we will develop OCR applications to convert image-to-text using different technologies.

## [Building OCR application using Tesseract](#toc.xhtml_zh76)

Tesseract is a widely used OCR engine. Its versatility, accuracy, and multi-language support make it an obvious choice for many OCR applications. With the latest updates, the Tesseract is even more accurate and reliable, making it a valuable addition to any text recognition workflow.

Tesseract is a free, open-source OCR engine that Google maintains. Hewlett-Packard originally developed it in the 1980s, and was later released as an open-source project in 2005\. Tesseract uses deep learning algorithms to recognize text in images and can be trained to recognize text in various languages. It is available as a command-line tool and library in various programming languages, including Python, Java, and C++. Tesseract has evolved over the years and has undergone several updates to improve its accuracy and performance. The current major and stable version is five, which includes several improvements, such as support for new languages and improved accuracy. Version 5.0.0 was first released on November 30, 2021\. Since then, newer minor versions (5.x) and bugfix versions have been released and are now available in its GitHub repository.

Tesseract works by analyzing an image and identifying patterns that resemble text. The engine then uses a set of AI algorithms to recognize the patterns and convert them into text. One of the most significant advantages of Tesseract is its ability to recognize text in various fonts and sizes. It can even recognize slightly skewed or distorted text, making it a versatile OCR engine. Tesseract can also recognize text in different languages, making it useful for applications that require multi-language support.

The backend model of Tesseract involves a combination of computer vision, natural language processing, and machine learning techniques. Tesseract uses Convolutional Neural Networks (CNNs) and Recurrent Neural Networks (RNNs) to recognize and classify characters within an image. These models are trained on large datasets of labeled images for character recognition. Tesseract also employs various pre-processing techniques, such as binarization, noise reduction, and skew correction, to improve the input image’s quality and enhance character recognition’s accuracy. Tesseract works by analyzing the image pixel by pixel, identifying and isolating characters within the image, and then using statistical models to recognize the characters and convert them into machine-readable text. The process involves several stages, including image pre-processing, character segmentation, feature extraction, and classification. First, the image is pre-processed to enhance its quality and remove any noise or distortion that may interfere with character recognition. Then, Tesseract uses algorithms to segment the image into individual characters based on features such as color, texture, and shape. Next, the software extracts a set of features from each character, including characteristics such as stroke width, edge orientation, and curvature. Finally, Tesseract applies machine learning models, such as artificial neural networks, to classify each character based on the extracted features and convert them into machine-readable text.

Using Tesseract is relatively straightforward. The engine is available as a command-line tool, which means you can recognize text in images by executing commands from the terminal. To use Tesseract, you need to provide it with an input image and specify the language of the text. Tesseract will then analyze the image and output the recognized text. Tesseract is also available as a library or API in Python that can interface with Tesseract and make it easy to integrate the engine into your application.

We will use python-tesseract or py-tesseract for optical character recognition using Python. It is a wrapper for Google’s Tesseract-OCR Engine. It can read all image types supported by the Python Pillow and Leptonica imaging libraries, such as PNG, jpeg, bmp, gif, tiff, and so on.

Google Colab does not come with the Pytesseract library pre-installed. To use py-tesseract in Google Colab, we must first install it using the pip command:

1. !pip install pytesseract

As part of the Tesseract, the Google Tesseract OCR engine must also be installed. Once this engine is installed, py-tesseract can invoke the tesseract  command and read the text embedded in the image. The package with the Tesseract engine available for Ubuntu or Debian-based Linux systems is Tesseract-ocr. In Google Colab, we can check the OS version by running the code as shown in the following figure:

![](images/Figure_7.1.png)

Figure 7.1: Check the OS version

We need to add an exclamation mark (“!”) before running the code since this is a Linux command, not Python.

To install the tesseract-ocr  engine in Google Colab, we need to run the following code:

1. !sudo apt install tesseract-ocr

We will use the Python Imaging Library (PIL) to read the image and then pytesseract to read the text embedded in the image. We will try to read the text from the following image:

![](images/Figure_7.2.jpg)

Figure 7.2: Input image for the PIL library

The image shown in the preceding figure is available at:

https://commons.wikimedia.org/wiki/File:Premil_Ratnayake%27s_Business_Card.jpg

This is a business card, and we need to read the content. We can download and upload the image to the Google Colab using the Files option on the left-hand pane.

We will first open the image and convert it into grayscale to make it less complex for processing. The pytesseract library provides a function called image_to_string() that can read the text embedded in the image and return the unmodified string. Then, we can print the text read, and see the result. Refer to the following figure:

![](images/Figure_7.3.png)

Figure 7.3: Reading text by pytesseract

Optical character recognition with pytesseract is very straightforward, as we can read the text from an image with a single function call. Though the result was satisfactory, as shown in the preceding figure, this is not always the case. The pytesseract library works best with sharp and bright images, and the preceding image we used has a white background, and the text is very clear. Let us use a different image or another business card to check how it works. This time, we will use the OpenCV library to read and process the image instead of PIL.

We learned about OpenCV in Chapter 6, Train and Deploy Object Detection Models. For object detection and recognition, OpenCV provides functions such as Haar cascades, Histogram of Oriented Gradients (HOG), and deep learning-based algorithms such as You Only Look Once (YOLO) and Single Shot Detector (SSD). OpenCV has become an essential tool across sectors with the increasing popularity of computer vision applications.

We will now use Python’s OpenCV library to read the image. We will try to read the text from the following image:

![](images/Figure_7.4.jpg)

Figure 7.4: Input image for the OpenCV library

The preceding figure is available at:

https://commons.wikimedia.org/wiki/File:Lars_Jacob_business_card_1974.jpg

We need to download the image and upload it to Google Colab. We will use the OpenCV library to read the image.

Google Colab comes with OpenCV pre-installed. We need to import the library as cv2. Refer to the following figure:

![](images/Figure_7.5.png)

Figure 7.5: OpenCV and pytesseract

As shown in the preceding figure, we can read an image in OpenCV using the imread()  function. Then, we converted it into grayscale using the cvtColor() function and put the COLOR_BGR2GRAY flag in it. By default, OpenCV reads a color image in BGR format (channel sequence), not RGB format. We do not need to change the sequence if we only process the image using the OpenCV library. But we may need to use some other library (such as pytesseract) that expects the image to be in RGB format. In that case, we must preprocess the image. Hence, we reformed the image using the cvtColor() function and the COLOR_BGR2RGB flag to get the RGB format. Then, we put the data into pytesseract's image_to_string()  function to read the text from the image.

This time, the text output from the image_to_string()  function is not fully correct. We can see that pytesseract had difficulty understanding some letters, especially “3”. The ambiguity was raised due to the thickness of the font, and pytesseract could not resolve it. If the letters are fading or tilted, then pytesseract may return partially or completely nonsense texts and not a proper output.

We can get the text in the image with the recognized characters and their box boundaries using the image_to_boxes()  function. Refer to the following figure:

![](images/Figure_7.6.png)

Figure 7.6: image_to_boxes() in pytesseract

As shown in the preceding figure, we passed the same image object “im” to the image_to_boxes()  function. It returns the string containing the recognized characters with their bounding boxes. The coordinates of the boxes for each character are extracted by splitting the returned strings. OpenCV’s rectangle()  function draws rectangles on a given image if starting coordinates, ending coordinates, the color of the rectangle, and thickness values are given. We provided the coordinates and mentioned the color to be green and the thickness to be 2 pixels. The value (0, 255, 0) is the BGR color code for Green. The image with rectangles is shown using the PIL’s  Image() function.

We can also get the details of the bounding box boundaries, the confidence of prediction, page number, line number, and other information from the recognized text by using the image_to_data()  function. It returns a string of tab-separated values with all the details.

Please refer to the following figure. In the tab-separated output shown in Figure 7.7, the second last column contains the confidence of the prediction, and the last column contains the detected or predicted text from the image. Refer to the following figure:

![](images/Figure_7.7.png)

Figure 7.7: image_to_data() in pytesseract

Some of the limitations of the Tesseract OCR are:

*   Optical character recognition is not of high quality if there is noise in the image, blurriness, complex background, partial occlusion, and so on.
*   If the text is not understood, Tesseract can return nonsense characters.
*   Tesseract does not perform well in recognizing handwritten texts.
*   Tesseract does not always understand the natural reading order of the document. If there are multiple columns or a mix of single and multiple columns of text in an image, Tesseract may fail to understand the reading order and try to join texts from across the columns.

## [Building image-to-text applications using TensorFlow 2](#toc.xhtml_zh77)

Using TensorFlow, we can build an AI application to read text from images from scratch. We did this partially in Chapter 3, Design my first neural network model. In that chapter, we developed a fully connected neural network model and trained the model using the MNIST data set. The MNIST dataset contains only handwritten digits. However, if we need to read something from an image, there can also be alphabets present in it. So, apart from handwritten digits, we also need the model to be trained to recognize handwritten alphabets.

A data set in Kaggle contains A-Z handwritten alphabets in grayscale images. The images in this dataset are taken from NIST (https://www.nist.gov/srd/nist-special-database-19), NMIST large dataset, and a few other sources. The images gathered are 28x28 in size, that is, 28 pixels in length and 28 pixels in width. The pixel values from each image have been then flattened and put as a row in a Comma-separated value (CSV) file. Please remember this dataset contains English handwritten alphabets (all 26 alphabets) written only in uppercase format.

Please refer to the URL https://www.kaggle.com/datasets/sachinpatel21/az-handwritten-alphabets-in-csv-format  to collect the dataset. We need to download the CSV file containing the pixel values of the images in each row, and this data set will be downloaded in a zip format. To use this file in our Colab Notebook, we will upload it to our Google Drive. Let us keep this file in a directory created in our Google Drive called “data”.

In Chapter 2, Setting up AI Lab, we learned to mount Google Drive to Colab Notebook to use any file stored in Google Drive. Similarly, here, we will first mount the Google Drive executing the following code:

1. from Google.colab import drive

2. drive.mount('/content/gdrive')

We kept the zipped CSV file in a directory called data. So, we will change the working directory to access this CSV file directly. Please refer to the following code to change the directory:

1. %cd /content/gdrive/MyDrive/data/

Once we change the directory, we need to unzip the zipped CSV file stored in the data directory. We need to use the unzip command of Linux. Since this is a Linux command, we need to run it in Notebook using an exclamation mark as the following code:

1. !unzip «A_Z Handwritten Data.csv.zip"

We already used the MNIST dataset earlier. Now, we will read Kaggle’s A-Z alphabet data set and combine it with MNIST to train our model to recognize handwritten digits and handwritten English alphabets in uppercase form. We will not use a fully connected neural network this time, but we will train a convolution neural network to learn from this merged data set.

We need to import some libraries to do the development as the following:

1. import tensorflow as tf

2. from tensorflow.keras.datasets import mnist

3. import numpy as np

4. from sklearn.model_selection import train_test_split

5. from sklearn.preprocessing import LabelBinarizer

6. import matplotlib.pyplot as plt

We first imported TensorFlow. We know the MNIST dataset is available as a Keras dataset in TensorFlow. Please observe we have imported two more important functions called train_test_split and labelBinarizer from the sklearn or scikit-learn library. Scikit-learn is a free and open-source Python library containing different functionalities for data preprocessing, cleaning, machine learning model building, model evaluation, and so on. We will get to know about these two imported functions in a while. Refer to the following code to read the CSV file line by line:

1. with open("A_Z Handwritten Data.csv") as f:

2.    file = f.readlines()

3.  

4. az_images = list() # to store A-Z image data (pixel values)

5. az_labels = list() # to store A-Z image labels

6.  

7. for line in file:

8.    values = line.split(",")

9.    az_labels.append(values[0])

10.    image_data = np.array([int(i) for i in values[1:]]).reshape((28, 28))

11.    az_images.append(image_data)

We need to first open the CSV file to read it line by line. We used Python’s  open()  function to open the file for reading. We then defined two lists, az_images, and az_labels, to store the A-Z image data and labels, respectively. We iterated reading the file line by line using a for loop. Since in a CSV file, each line or row contains comma-separated values, we need to split the line using Python’s split()  function to get the values as a list. The first value of the list located at index 0 is the label, and we put the label value into the list called az_labels. The rest of the values are the pixel values of the image. Since the pixel values are just a flat row, we converted them into a NumPy array and resized them into a 28x28 matrix before we put them into the list called az_images.

We now have the A-Z alphabet data read and available for use. Next, we need to read the handwritten digits from the MNIST data set. We already used the load_data() function in Chapter 3, Design My First Neural Network Model. We will use this again and read the training and test data as shown in the following code:

1. (digit_train_images, digit_train_labels), (digit_test_images, digit_test_labels) = mnist.load_data()

2. digit_train_labels = digit_train_labels.astype(«str»)

3. digit_test_labels = digit_test_labels.astype("str")

Please remember, in our A-Z handwritten alphabet dataset, and the labels are given in numerical values. There could be only 26 possible values for uppercase English alphabets. In the dataset, these 26 characters are represented as numerical values from 0 to 25, where 0 corresponds to “A” and 25 corresponds to “Z”. But we need to train our model with both the A-Z data and MNIST data. The MNIST dataset contains handwritten digits, and the target class only has possible values from 0 to 9\. When training the model, we need to merge these two datasets; these 0 to 9 labels will be confusing and wrongly interpreted as they are present in both datasets for two purposes. Hence, we will convert the labels of the A-Z dataset from numerical values to actual characters (alphabets) before we merge the two datasets. Refer to the following code:

1. actual_labels = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"

2. az_labels_actual = np.array([actual_labels[int(i)] for i in az_labels])

As shown in the preceding code, we first defined a string actual_labels as the 26 English alphabets in uppercase. Then, we changed the labels from numerical values to actual characters by picking up each alphabet based on the numerical index of the defined string.

We also need to transform the list az_images  into a NumPy array as the following:

1. az_images = np.array(az_images)

The shape of the NumPy array  az_images is supposed to be (372451, 28, 28).

We can visualize some random image data points from az_images. We will create six random numbers and pick up corresponding image data from az_images and labels from az_labels_actual. Refer to the following code:

1. i = 1

2. for num in np.random.randint(0, 372450, [6,]):

3.    ax = plt.subplot(2, 3, i)

4.    ax.set_title("Alphabet: {0}".format(az_labels_actual[num]))

5.    ax.imshow(az_images[num], cmap='gray')

6.    i+=1

As shown in the preceding code, we are iterating using a for loop to plot six random images using Matplotlib’s subplot() function. We used NumPy’s randint()  function to create six random numbers within the range of 0 to 372450 since there are 372451 images in the dataset. We plotted the images as a subplot having two rows and three columns. We set the related labels as titles. Refer to the following figure for the output of the preceding code:

![](images/Figure_7.8.png)

Figure 7.8: Visualization of A-Z handwritten alphabets data

As shown in the preceding figure, each image is grayscale and has a shape of 28x28 pixels.

| Note: Please note that we generated six random numbers to fetch six random images from the A-Z dataset for visualization. Hence, this output may vary if you execute the same code at your end. |

We now need to divide the A-Z dataset into train and test sets using scikit-learn’s or sklearn’s train_test_split()  function. This function randomly splits arrays into train and test subsets. The test_size  argument of the train_test_split()  function represents the fraction of the dataset to be included as the test set. The random_state value confirms the need to fix the randomness of splitting the dataset. We get the same train and test subsets every time we execute the train_test_split()  function with a fixed random_state  value. We will also perform shuffling of the data before splitting. Refer to the following code:

1. az_train_images, az_test_images, az_train_labels, az_test_labels = train_test_split(az_images,

2.    az_labels_actual,

3.    random_state=123,

4.    test_size=0.25,

5.    shuffle=True)

Once we get the split datasets, we can delete the az_images and az_actual_labels variables as they are no longer required. Thus, we can save some space in memory (RAM) as the az_images variable holds a lot of image data. Refer to the following code:

1. del az_images

2. del az_labels_actual

We need to merge the A-Z and MNIST datasets to train the AI model with the combined data. We will merge the train data and labels and test data and labels separately.

We can use NumPy’s vstack() function to merge the image data. This function is used to stack arrays vertically (row-wise). It takes a sequence of arrays and stacks them vertically to create a new array. The sequence of arrays to be stacked must have the same shape along all but the second axis. The resulting array has a shape that is the concatenation of the input array shapes along the first axis (vertical axis).

The labels in our dataset are one-dimensional arrays. We can use NumPy’s hstack() function to merge the labels. This function is used to stack arrays horizontally (column-wise). It takes a sequence of arrays and stacks them horizontally to create a new array. The arrays must have the same shape along all but the second axis. The resulting array has a shape that is the concatenation of the input array shapes along the second axis (horizontal axis). Please refer to the following code:

1. training_data = np.vstack([az_train_images, digit_train_images])

2. training_labels = np.hstack([az_train_labels, digit_train_labels])

3.  

4. test_data = np.vstack([az_test_images, digit_test_images])

5. test_labels = np.hstack([az_test_labels, digit_test_labels])

Once we merge the datasets, we can delete the variables that are no longer required to get some space in the RAM:

1. del az_train_images

2. del az_train_labels

3. del digit_train_images

4. del digit_train_labels

5.  

6. del az_test_images

7. del az_test_labels

8. del digit_test_images

9. del digit_test_labels

We can perform the Min-Max normalization by dividing the arrays by 255.

1. training_data = training_data/255

2. test_data = test_data/255

We can use scikit-learn’s or sklearn’s LabelBinarizer() function for one-hot encoding of the target class or labels. There are 36 possible classes in the labels – 26 uppercase alphabets and ten digits. All these are available in string format, and we need to convert them into numerical values to calculate loss during training. Hence, we need to binarize them in a one-vs-all fashion using the LabelBinarizer() function. Refer to the following code:

1. le = LabelBinarizer()

2. training_labels = le.fit_transform(training_labels)

3. test_labels = le.transform(test_labels)

We used the fit_transform()  function for training data and the transform() function for test data. The LabelBinarizer instance must only learn the possible multi-classes to binarize from training data. The train and test data are expected to belong to the same distribution, and no new class should be learned from test data. Hence, we used only the transform() function for test data.

| Note: TensorFlow provides a function called to_categorical() available at tf.keras.utils that can convert class vectors to a binary class matrix by one-hot encoding. However, we cannot use it here as to_categorical() works only with integers and not other variables. Here, our target class is of string type, and hence, we need to use LabelBinarizer() from sklearn and not to_categorical(). |

We can now define our model to be trained from this merged dataset. We will define a simple CNN architecture to classify these handwritten images. There will be two convolution blocks having 32 and 64 filters, respectively. Each convolution layer has kernels of 5x5 in size, a ReLu activation function, followed by max-pooling with a 2x2 shape, and a dropout layer with a 0.3 dropout rate. After the convolution, the data will be flattened. Then, we added two dense layers having 128 filters and ReLu activation functions. The final layer, or the output layer, will have a softmax activation function to calculate the probability of the given number of target classes. The fitted instance of LabelBinarizer contains an attribute called classes_, an array holding the label for each class. Hence, the length of this array corresponds to the total number of output classes or output units. Refer to the following create_model() function:

1. def create_model():

2.    inputs = tf.keras.layers.Input(shape=(28,28,1))

3.    x = tf.keras.layers.Conv2D(filters=32, kernel_size=(5, 5))(inputs)

4.    x = tf.keras.layers.Activation("relu")(x)

5.    x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

6.    x = tf.keras.layers.Dropout(0.3)(x)

7.  

8.    x = tf.keras.layers.Conv2D(filters=64, kernel_size=(5, 5))(inputs)

9.    x = tf.keras.layers.Activation("relu")(x)

10.  x = tf.keras.layers.MaxPool2D(pool_size=(2, 2))(x)

11.    x = tf.keras.layers.Dropout(0.3)(x)

12.  

13.    x = tf.keras.layers.Flatten()(x)

14.    x = tf.keras.layers.Dense(128, activation='relu')(x)

15.    x = tf.keras.layers.Dense(128, activation='relu')(x)

16.    predictions = tf.keras.layers.Dense(len(le.classes_), activation='softmax')(x)

17.  

18.    model = tf.keras.models.Model(inputs=inputs, outputs=predictions)

19.    return model

We can create the model by calling the create_model() function and get the model’s architecture by calling the summary() function. Refer to the following figure:

![](images/Figure_7.9.png)

Figure 7.9: Model summary

There is a total of 1,202,596 parameters to train in this model architecture.

| Note: Please play with other combinations of layers, develop different architectures, and compare the performance. We can also use the image augmentation technique here. |

We can compile the model using an Adam optimizer and categorical cross-entropy loss. Then, we can fit the model with the training dataset and train it for 20 epochs with a batch size of 128\. Refer to the following figure:

![](images/Figure_7.10.png)

Figure 7.10: Compiling and training the model

Once the model is trained, we can plot the epoch-wise change in accuracy and loss using the following code:

1. # plot accuracy

2. plt.plot(history.history['categorical_accuracy'])

3. plt.plot(history.history['val_categorical_accuracy'])

4. plt.title('model accuracy')

5. plt.ylabel('accuracy')

6. plt.xlabel('epoch')

7. plt.legend(['train', 'validation'], loc='upper left')

8. plt.show()

9. # plot loss

10. plt.plot(history.history['loss'])

11. plt.plot(history.history['val_loss'])

12. plt.title('model loss')

13. plt.ylabel('loss')

14. plt.xlabel('epoch')

15. plt.legend(['train', 'validation'], loc='upper left')

16. plt.show()

Refer to the following figure for the outputs of the accuracy and loss changes:

![](images/Figure_7.11.png)

Figure 7.11: Plotting accuracy and loss

The model’s performance in the test dataset can be viewed using the evaluate()  function:

![](images/Figure_7.12.png)

Figure 7.12: Evaluate the model

The model can now detect handwritten digits and alphabets from images with 98.89% accuracy.

Lastly, there is another way of performing image-to-text recognition using pre-trained transformer models provided by Hugging Face for building image-to-text applications. Hugging Face is an American company dedicated to creating open-source software in the field of Natural Language Processing (NLP). Their mission is to democratize and accelerate AI by providing state-of-the-art machine learning algorithms in an easy-to-use format for researchers, developers, and businesses. Hugging Face has developed several tools and frameworks for NLP, including Transformers, Tokenizers, Datasets, and more. The Transformers library has become very popular in the NLP community for its implementation of state-of-the-art deep learning models that achieved significant breakthroughs in several NLP tasks, such as text classification, question answering, language generation, etc.

To use the transformers library, we need to install it using the following code:

1. !pip install transformers

We can use the TrOCR pre-trained model available in transformers for optical character recognition. It leverages a pre-trained image transformer and text transformer models for image understanding and generation. Once the transformers library is installed, we can use the pre-trained model as shown in https://huggingface.co/microsoft/trocr-base-printed.

## [Conclusion](#toc.xhtml_zh78)

In this chapter, we first learned to develop image-to-text applications using Python’s Tesseract library. Then, we developed an optical character recognizer from scratch by training a model with a dataset of handwritten digits and alphabets. We also briefly learned using pre-trained models from hugging face transformers.

Image-to-text or OCR technology has reformed how we interact with images, making them more accessible and meaningful. By using advanced computer vision techniques and machine learning algorithms, it is now possible to accurately extract text from images and convert them into editable digital text. As this technology continues to evolve, we expect to see even more innovative applications of image-to-text technology, further transforming how we interact with images and text. Overall, image-to-text technology significantly advances computer vision and NLP, potentially revolutionizing how we work and communicate with digital media.

In the next chapter, we will start our journey in the field of NLP. We will learn to develop AI applications that mimic human understanding of natural languages.

## [Points to remember](#toc.xhtml_zh79)

*   Image-to-text conversion is the process of extracting text content from images or scanned documents. OCR technology is pivotal in making this conversion possible by recognizing characters and words within images.
*   OCR has a wide range of applications across the sectors in digitizing printed documents for archiving and searching.
*   Tesseract is a popular open-source OCR engine that can be integrated into Python applications. Tesseract offers extensive language support and can handle various text recognition tasks.
*   Image-to-text applications can be developed by training CNN models in TensorFlow 2 using MNIST and handwritten A-Z alphabet datasets. Pre-trained models provided by Hugging Face in the Transformers library can be used, too.

## [References](#toc.xhtml_zh80)

*   Tesseract GitHub repository: https://github.com/tesseract-ocr/tesseract
*   Python Tesseract or pytesseract: https://github.com/madmaze/pytesseract
*   OpenCV: https://opencv.org/
*   NIST special database: https://www.nist.gov/srd/nist-special-database-19
*   Scikit-Learn library: https://scikit-learn.org/stable/index.html
*   Hugging Face TrOCR: https://huggingface.co/docs/transformers/model_doc/trocr

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 8
Explore NLP for Advanced Text Analysis](#toc.xhtml_zc08)

## [Introduction](#toc.xhtml_zh81)

Natural Language Processing (NLP) is a field of study that combines artificial intelligence, computer science, and linguistics to enable computers to interact with humans using natural language. It involves analyzing, understanding, and generating human language through computer programs and algorithms.

NLP has become increasingly important in recent years as the volume of data generated in natural language has exploded. From social media posts to emails and news articles, the amount of unstructured data that requires processing is staggering. NLP algorithms can help businesses and organizations analyze this data for insights, automate customer service interactions, and develop intelligent virtual assistants.

NLP is a highly interdisciplinary field that draws upon techniques and theories from computer science, linguistics, psychology, and other fields. As a result, it is a rapidly evolving field with new techniques and applications always emerging. Despite the challenges involved, NLP has made significant progress in recent years and is poised to have a major impact on how we interact with computers in the future.

Recently, especially after the release of ChatGPT by OpenAI, the Large Language Model (LLM) has become a buzzword. A large language model can process and generate human-like text, answer questions, perform language translation, and many other natural language-related tasks. LLMs have made significant contributions to the field of NLP, and their impact is expected to grow as more applications and use cases are discovered. In this chapter, we will start our journey in the field of NLP.

## [Structure](#toc.xhtml_zh82)

In this chapter, we will cover the following topics:

*   Introduction to natural language processing
*   Using NLTK for NLP
*   Using Spacy for NLP
*   Word embeddings
*   Embeddings in TensorFlow
*   Embeddings using GloVe

## [Objectives](#toc.xhtml_zh83)

In this chapter, we will learn about basic NLP techniques. We will see how to use common Python libraries such as Spacy and NLTK for processing raw, natural text. We will learn the concept of word embedding using Gensim and TensorFlow libraries to represent words as vectors. Using the GloVe unsupervised learning algorithm, we will also learn to get words’ vector representations.

## [Introduction to natural language processing](#toc.xhtml_zh84)

Human languages have evolved for thousands of years. What humans can convey and understand naturally and effortlessly can be ambiguous and difficult to infer for machines. However, if we can make machines understand a language the way we perceive it, machines can then process the data generated from natural language easily and efficiently. Machines are good at doing repetitive tasks flawlessly, and making machines understand our language is not easy. If we can gather enough data and train a model properly, then machines can find the pattern hidden in the natural language and can understand different components of the language, such as words, syntax, parts of speech, entities, morphology, and so on.

NLP is used more like an umbrella term that broadly encompasses different applications of NLP, such as text analytics, text generation, machine translation, speech-to-text, dialog systems, information retrieval, and so on. The text data belongs to the unstructured data category, meaning it lacks any predefined structure or schema to organize. There can be noise present in the unstructured data. Any part of the text irrelevant to the data context can be considered noise. Machines cannot understand natural text directly, and they can only process data that is well-defined, fixed-length, and of numeric type. Hence, we must first clean the messy text data and then encode it from string type to some numeric type to preserve the text’s contextual information and linguistic properties. We will first learn some basic pre-processing techniques common to most NLP tasks.

Using basic Python, any string-related operation learned in Chapter 1, Python Kickstart: Concepts, Libraries, and Coding, can be useful in cleaning and pre-processing text data. Apart from that, two Python libraries, Natural Language Toolkit (NLTK) and SpaCy, are widely used for developing natural language processing applications.

## [Using NLTK for NLP](#toc.xhtml_zh85)

The NLTK^([1](#chap08.xhtml_footnote-041)) is a popular open-source Python library for natural language processing. It provides a collection of tools and resources that can be used for various NLP tasks such as tokenization, stemming, tagging, parsing, semantic reasoning, and so on.

NLTK includes a variety of corpora, lexical resources, and algorithms that make it easier to work with human language data in Python. Some of the most used functionalities of NLTK include text preprocessing and cleaning, part-of-speech tagging, named entity recognition, sentiment analysis, and language modeling. NLTK is widely used in academia, industry, and research for numerous AI applications such as text classification, sentiment analysis, machine translation, information retrieval, and so on.

NLTK library comes pre-installed in Google Colab notebook. Hence, we do not need to install it again. We can use it directly after importing:

1. import nltk

### [Tokenization](#toc.xhtml_zs61)

A sentence written in a natural language (such as English) may have an arbitrary length. Hence, in many applications, handling a long sentence may be difficult. It is a common practice to split the sentence into smaller chunks called tokens. This process is called tokenization in NLP.

Any word, phrase, group of words, digits, abbreviations, and so on, which are the building blocks of a sentence, can be considered tokens. Once we get the tokens from all the sentences in our data corpus, we can build a vocabulary to uniquely identify and represent the tokens in the dataset.

NLTK provides a module called tokenize()  that comes up with a collection of submodules for different types of tokenization. The word_tokenizer() module can break sentences into words and punctuations as tokens. We can do it easily using the sample code shown below:

1. from nltk.tokenize import word_tokenize

2. text = "She said, 'good afternoon Mr. Ray...may I bring something for you?'"

3. word_tokenize(text)

If we run this code in a Google Colab Notebook for the first time, we will encounter a Lookup error stating that the resource punkt is not found. Refer to the following figure:

![](images/Figure_8.1.jpg)

Figure 8.1: punkt not found error

NLTK contains several built-in text corpora and trained models. We can find a complete list at:

https://www.nltk.org/nltk_data/

These data do not come directly with NLTK. We need to install the data as required using a downloader function, and we can download individual data packages or the entire collection. Here, we need to download the punkt tokenizer model to work with punctuation in text. We can download it as shown in the code below:

1. nltk.download('punkt')

Once the punkt resource is downloaded, we can re-use the word_tokenize() function. Refer to the following figure:

![](images/Figure_8.2.png)

Figure 8.2: word tokenizer

We can observe in the figure above that the input sentence contains both words and punctuation. The word_tokenize()  function returns a list of these words and punctuation as tokens.

| Note: Please recall the Python string’s split() function that can split a string into substrings based on the given separator (by default: white space). The functionality of the word_tokenize() function is quite similar to that of split(). The split(), though, cannot tokenize unless all tokens are separated by whitespaces (or some common separator). We may also use split() if it serves the purpose as per the underlying application. |

Similar to tokenizing the words and punctuations, we can also tokenize a text into sentences using the sentence_tokenize() function. Refer to the following figure:

![](images/Figure_8.3.png)

Figure 8.3: sentence tokenizer

### [Stopwords removal](#toc.xhtml_zs62)

In NLP, stopwords are common words usually removed from the text data. Stopwords are required to construct sentences in natural language, but they are deemed to carry little or no meaning to comprehend the content of the text. Examples of stopwords in the English language include the, and”, a, an, in, of, to, is, and so on. Stopwords are removed before any further processing is done because they can slow down processing and analysis and may not provide much value for understanding the meaning of the text. Removing stopwords can improve the efficiency and accuracy of NLP algorithms and help identify more meaningful patterns in text data.

The NLTK library contains lists of stopwords from different languages. We can use these lists to remove the stopwords from the text data. Similar to the punkt data, we need to download the stopwords data before we use NLTK to remove the stopwords from the text. Refer to the following code:

1. import nltk

2. nltk.download('stopwords')

Once the stopwords data is downloaded, we can import the stopwords and print the ones present in the English language, as shown in the following figure:

![](images/Figure_8.4.png)

Figure 8.4: English stop words

Please observe in the preceding figure that all the stopwords are stored in the lowercase form in the NLTK library. We can also see in the preceding figure that there are 179 English stopwords present in this library. We will use this list to remove the stopwords from the text data.

We will first take a text and tokenize it at the word level. For each word, we will check whether that word is present in the list of stopwords. We will make a final list of the words containing only the words which are not English stopwords. Refer to the following figure:

![](images/Figure_8.5.png)

Figure 8.5: Stop words removal

As shown in the preceding figure, we first created a variable called words, an empty list. This variable will contain all the words not in the list of English stopwords. Next, we tokenized the text at the word level using the word_tokenize() function. Please observe that before tokenizing, we transformed the given text into lowercase. Since the words in NLTK’s list of stopwords are in lowercase, we can compare our text with that list only if the text is also in lowercase format. The first word in the text, “The,” will be ignored as a stopword because this word has a capital letter at the beginning. We then iterated through the tokenized words and checked whether that word was present in the list of English stopwords. And if the word is not a stopword, we appended that to the list.

| Tip: The for loop used in the code shown in the figure above to remove stopwords can be done in a single line. Please refer to the code below:1. words = [word for word in word_tokenize(text.lower()) if word not in stopwords.words("english")]This process is called List Comprehension in Python. It helps write a shorter syntax for generating a new list from another. |

Sometimes, we may need to clean the stopwords and keep the sentences. To do that, we need to tokenize the text into sentences and each sentence into words. After clearing stopwords, we can stitch the rest of the words together. Refer to the following figure:

![](images/Figure_8.6.png)

Figure 8.6: Cleaning sentences

### [Stemming](#toc.xhtml_zs63)

Stemming is a technique used in NLP to reduce words to their root or stem form. This process can improve the quality of text analysis. A word can be present in many forms in text data based on grammar rules. For example, consider the sentence – “Running is a good exercise, but I hardly run.” In this sentence, the base word “run” is present in two forms – “run” and “running”. Tokenizing the text and keeping the different forms of the same word in the vocabulary may not be helpful. All these tokens carry the same meaning, and keeping them in their original form mostly does not improve the understanding of the text. Hence, the stemming process removes prefixes, suffixes, and other affixes from a word, leaving only the core or stem part. For example, the word “reading” would be stemmed to “read,” and the word “playing” would be stemmed to “play”. Stemming can be useful where grouping words with the same basic meaning is important, even if they have different forms. However, stemming can also lead to inaccuracies, as it does not always consider a word’s context and meaning.

To perform stemming in NLTK, we can use one of the available stemmers, such as the Porter Stemmer, the Snowball Stemmer, or the Lancaster Stemmer.

The Porter Stemmer was introduced in 1980 by Martin Porter. It is one of the most widely used stemming algorithms, and it is based on a series of heuristic rules to remove common English suffixes. The Porter Stemmer is simple and fast, but it can be too aggressive sometimes and may not handle all irregular word forms properly.

The Snowball Stemmer is a successor to the Porter Stemmer, and it was designed to be more efficient and customizable. It is based on the same rules as the Porter Stemmer but includes additional rules for handling languages besides English.

The Lancaster Stemmer was introduced in 1990 by Chris D. Paice, and it is based on a different set of rules than the Porter and Snowball Stemmers. The Lancaster Stemmer is more aggressive and can handle various irregular word forms. However, it may produce less readable or recognizable stems than those produced by Porter or Snowball Stemmers.

Refer to the following figure on how to use the Porter Stemmer in NLTK:

![](images/Figure_8.7.png)

Figure 8.7: Stemming

We first imported the PorterStemmer modules in this example and created a PorterStemmer object. We then used  word_tokenize()  on the text to get individual words and applied the stem() method of the stemmer object to stem each word. In the output, we can see that all forms of the verb “play” used in the sentence, that is, played, playing, and play, have been converted into the stem word “play.” Also, observe that the word “tennis” has been converted into “tenni,” which is incorrect and unnecessary.

We can use a different stemming algorithm to replace the Porter Stemmer with the Snowball Stemmer or the Lancaster Stemmer.

### [Lemmatization](#toc.xhtml_zs64)

Lemmatization is a technique used in NLP to reduce words to their base or dictionary form, known as the lemma. Unlike stemming, which simply removes the suffixes from words, lemmatization considers the context and part of speech of the word and transforms it into its base form. This ensures that the resulting lemma is a valid word with a similar meaning to the original word.

For example, the word “ran” would be lemmatized to “run,” and the word “went” would be lemmatized to “go”. Lemmatization can be useful in many applications where it is important to accurately represent the underlying meaning of words.

Lemmatization typically involves using a dictionary or a morphological analysis to determine the lemma of a word based on its part of speech. The process is more complex than stemming but can produce more accurate results. However, lemmatization can also be slower and more resource-intensive than stemming.

To use lemmatization in NLTK, we can use the WordNet lemmatizer, which is a part of the NLTK’s stemmer module. WordNet is a large lexical database for the English language and a powerful tool for NLP and computational linguistics. NLTK’s WordNet provides access to over 147,000 words and phrases, organized into synonyms called “synsets.” It also provides tools for working with the WordNet database, including searching for synsets and related words, finding hypernyms and hyponyms, and navigating the WordNet graph. We can use WordNet lemmatizer as shown in the following figure:

![](images/Figure_8.8.png)

Figure 8.8: Lemmatization in NLTK

We first imported the necessary modules in this example and created a WordNetLemmatizer()  object. We then used the lemmatize() method of the lemmatizer object to lemmatize the words. In the first example, the lemma of the word “trees” has been identified as “tree.” In the second example, the word “matrices” has been lemmatized as “matrix.”

Note that the lemmatize() method takes another argument: the part of speech of the word. The valid options of this argument are “n” for nouns, “v” for verbs, “a” for adjectives, “r” for adverbs, and “s” for satellite adjectives. If the part of speech is not specified, the lemmatizer assumes it is a noun by default, which may not always produce the desired results. Therefore, it is important to specify the part of speech whenever possible, especially for verbs. Refer to the following figure:

![](images/Figure_8.9.png)

Figure 8.9: Lemmatizer with pos

In the above example, if we try to lemmatize the word “walking” without mentioning the part of speech, it is lemmatized as “walking,” the noun form of the word. However, if we mention the pos value as “v” (verb), it is lemmatized as “walk”.

### [Part-of-Speech tagging](#toc.xhtml_zs65)

In NLP, Part-of-Speech (POS) tagging marks each word in a text with its corresponding parts of speech, such as nouns, verbs, adjectives, adverbs, pronouns, prepositions, conjunctions, and interjections.

The NLTK library can be used for POS tagging. NLTK’s POS tagger uses a supervised machine learning approach, specifically a perceptron-based technique, to predict the correct POS tags for words in a sentence.

To use the POS tagger in NLTK, we need to first download two packages called tagsets and averaged_perceptron_tagger:

1. nltk.download('tagsets')

2. nltk.download('averaged_perceptron_tagger')

The  pos_tag() function is available under nltk.tag module. We need to first tokenize a given text at the word level to get the list of words. Then, we can pass the list of words to the POS tagger for the individual word to be tagged to its appropriate part of speech. The NLTK POS tagger returns a list of tuples, where each tuple contains a word and its corresponding POS tag. Refer to the figure below:

![](images/Figure_8.10.png)

Figure 8.10: POS tagging

As shown in the preceding figure, the words are tagged to the derived part of speech. The tag “DT” means a determiner. “JJ” stands for an adjective. “NN” is a noun. “VBZ” means verb present tense. And “IN” is a preposition. We can find the complete list of the tags and their thorough meanings by running the code as shown in the following figure:

![](images/Figure_8.11.png)

Figure 8.11: POS tagset

NLTK POS tagger has multi-language support. We can mention the underlying language of the text as an input to the pos_tag() function. This function takes an input called “lang” that accepts the ISO 639 code of the language, such as ‘eng’ for English, ‘rus’ for Russian, and so on.

## [Using spaCy for NLP](#toc.xhtml_zh86)

spaCy is a popular open-source Python library for advanced NLP tasks, including tokenization, Named Entity Recognition (NER), dependency parsing, text classification, and so on. It was developed to focus on efficiency, ease of use, and scalability and provides pre-trained models for several languages.

spaCy is widely used in various NLP applications, such as information extraction, sentiment analysis, text summarization, machine translation, and so on. It is built on top of Cython, a statically typed programming language, which allows it to be extremely fast and memory efficient. One of the key benefits of using spaCy is its ability to handle large volumes of text data quickly and accurately. It also provides a user-friendly interface for developers and researchers to experiment with different NLP tasks and techniques. Additionally, spaCy integrates well with other popular Python libraries, such as NLTK, TensorFlow, and so on, allowing users to build end-to-end NLP pipelines.

The architecture of the spaCy library is designed to be efficient, fast, and scalable. It is based on the following components:

*   Language class: The Language class is the core component of spaCy. It provides an entry point for processing text in a specific language. The language class loads the appropriate models and data required for NLP tasks, such as tokenization, parsing, and named entity recognition.
*   Vocabulary: The vocabulary component of spaCy stores all the unique words and their attributes encountered during processing. It maps words to their corresponding integer IDs and efficiently manipulates word vectors.
*   StringStore: The StringStore is a lookup table that maps strings to integer IDs. It is used to reduce the memory footprint of spaCy by storing string values only once.
*   Doc: The Doc object is the central data structure used in spaCy for representing a processed text document. It contains a sequence of token objects, which represent individual words or tokens in the document, and various annotations such as POS tags, dependencies, and named entities. The Language class processes a text input into a Doc object. It is typically stored as a variable called nlp.
*   Token: The token object represents a word or token in a document. It contains various annotations such as POS tags, lemmas, and named entity labels.
*   Pipeline: The spaCy processing pipeline consists of a series of components that are applied to a text document in sequence. Each component performs a specific NLP task, such as tokenization, POS tagging, or named entity recognition.
*   Models: spaCy provides pre-trained models for several languages that can be used for various NLP tasks. These models are trained on large corpora of text data and can be fine-tuned for specific use cases. Overall, the architecture of spaCy is modular and extensible, allowing developers to customize and extend its functionality as per their requirements.

We will now cover the basic features of spaCy and demonstrate how to use them in Python code.

Google Colab comes with spaCy preinstalled. Hence, to work with Google Colab, we do not need to install it. However, if we use some other environment, we need to install spacy. You can install it via pip by running the following command in the terminal or command prompt:

1. pip install spacy

Next, we need to download one or more language models or pipelines. These models provide the necessary data and processing logic to enable spacy to perform various tasks. We can download a model by running the following command:

1. !python -m spacy download en_core_web_sm

This will download the English language model. En_core_web_sm is a pipeline for the English language. This pipeline is trained on written web text corpus (blogs, news, comments, etc.), including vocabulary, syntax, and entities. For more details, please check:

https://spacy.io/models/en

### [Tokenization](#toc.xhtml_zs66)

Once a language model is downloaded, we can use it to process text. The code in the following figure demonstrates how to load a language model and use it to tokenize texts at word and sentence levels:

![](images/Figure_8.12.png)

Figure 8.12: Tokenization

As shown in the preceding figure, we first imported the spaCy library and loaded the English language pipeline en_core_web_sm. We then created a Doc object by passing a text string to the language object nlp. A doc object is a sequence of lexical token objects. Each token contains the information of a piece or word. Finally, we loop over the tokens in the Doc object and print out their text by calling the .text attribute. This is how word tokenization can be performed in spaCy. For sentence tokenization, we need to capture the tokens from the sents attribute of the doc  object. Sentence tokenization may not fetch correct results always and needs to be used carefully.

| Note: Instead of giving the text directly as the input to the language object, we can read the text from a file, too. We need to give the file’s path and use the read_text() function as shown in the code below:1. import pathlib2. input_file = "file.txt"3. doc = nlp(pathlib.Path(input_file).read_text(encoding="utf-8")) |

For each token extracted, we can get some more details, too, for example, if the token is a digit, if it consists of alphabets only, if it is a punctuation mark, and so on. Refer to the following figure:

![](images/Figure_8.13.png)

Figure 8.13: spaCy tokens

As shown in the preceding figure, the token “3” is marked as a digit. The tokens “,” and “.” are marked as punctuation marks. We can remove stop words from the given text using the is_stop attribute, as shown in the following code:

1. for token in doc:

2.   if not token.is_stop:

3. print(token.text)

This code checks if the extracted token is a stop word or not. If not, then the token will be printed.

### [Part-of-speech tagging](#toc.xhtml_zs67)

Earlier, we performed POS tagging using NLTK. This is the process of assigning grammatical categories (such as nouns, verbs, adjectives, and so on) to each word in a text. SpaCy’s POS tagger is based on a statistical model that has been trained on a large corpus of text. To access POS tags for each word, we can iterate over the tokens in a Doc object and access the token’s pos_ attribute. Refer to the following figure:

![](images/Figure_8.14.png)

Figure 8.14: spaCy POS tagging

As shown in the preceding figure, we used the pos_ attribute to print the POS tag for each token in the sentence.

### [Named entity recognition](#toc.xhtml_zs68)

NER is the process of identifying and classifying named entities (such as persons, organizations, locations, and so on) in a text. SpaCy’s NER model is based on a statistical model that has been trained on a large corpus of text. To access named entities in a Doc object, we can iterate over the ents property of the Doc object, as shown in the following figure:

![](images/Figure_8.15.png)

Figure 8.15: spaCy NER

Here, we captured the ents and iterated over it to print the text and the label of each named entity in the sentence. In the output, the label NORP stands for Nationalities or religious or political groups, and GPE stands for Geo-Political Entity. We can get the list of named entities available in the current language pipeline using the code shown in the following figure:

![](images/Figure_8.16.png)

Figure 8.16: spaCy list of named entities

### [Dependency parsing](#toc.xhtml_zs69)

Dependency parsing is the process of analyzing the grammatical structure of a sentence and assigning a syntactic structure to the words in a sentence. SpaCy’s dependency parser uses a statistical model to analyze the syntactic relationships between words in a sentence and represents these relationships as a dependency tree. To access the dependency parse of a sentence, we can iterate over the tokens in the sentence and access the token’s children attribute, as shown in the following figure:

![](images/Figure_8.17.png)

Figure 8.17: spaCy dependency parsing

Here, we use the dep_ and head attributes to print the dependency label and the predicted head of each token in the sentence, as well as the list of its syntactic children.

SpaCy provides a visualization tool called Displacy that allows us to visualize the dependency parse and named entities of a sentence or a document. Displacy is built on top of spaCy’s parsing and entity recognition capabilities, and it makes it easy to explore the relationships between words in a sentence and the entities that are present. We can use the displacy.render()  function to visualize the dependencies of a sentence, as shown in the following figure:

![](images/Figure_8.18.png)

Figure 8.18: Visualizing dependency parsing

In this visualization, each word is represented as a node, and the arrows between the nodes show the syntactic relationships between them. The texts with the arrows represent the type of dependency between the words.

To visualize named entities, we can use the “ent” style in the displacy.render()  function as shown in the following figure:

![](images/Figure_8.19.png)

Figure 8.19: Visualizing NER

The preceding code generates a visualization of the named entities in the sentence. In this visualization, the named entities are highlighted in different colors depending on their entity type.

Displacy is a powerful tool for exploring the structure of sentences and documents, and it makes it easy to visualize the relationships between words and the entities that are present. It is especially useful for understanding the output of spaCy’s parsing and entity recognition capabilities.

### [Lemmatization](#toc.xhtml_zs70)

Extracting the base form or lemma of a word using SpaCy is quite straightforward. SpaCy provides built-in support for lemmatization, making it easy to perform this process on a text document. Here is how to perform lemmatization using spaCy shown in the following figure:

![](images/Figure_8.20.png)

Figure 8.20: spaCy lemmatization

In this code, we created a spaCy  doc object from the given text and iterated through each token in the doc, printing out the text of each token and its lemma. Note that spaCy’s lemmatization process considers the POS of each token. This means that the lemma of a token may differ depending on its POS. For example, the lemma of the verb “went” is “go” which changes the past form of the verb to the present form, while the lemma of the noun “tourists” is “tourist,” which changes the plural form to the singular form.

With the lemma and other attributes of the tokens, we can calculate the frequency of the tokens in a text, as shown in the following figure:

![](images/Figure_8.21.png)

Figure 8.21: Word counter

As shown in the preceding figure, we first imported Counter from Python’s collections library. There is a long text as input, which is taken from the first two paragraphs of the Wikipedia page^([2](#chap08.xhtml_footnote-040)) on “Computer”. Then, we defined the doc  object and created a list comprehension. In the list comprehension, for each token in the doc  object, we checked whether the token is a stop word or a punctuation mark. We also checked if the token consists of the alphabet only or not. If the conditions matched, we extracted the lemma of the token. Finally, we used the Counter() function to count the frequency of these lemma words, and the top 5 most common words were printed.

### [Similarity](#toc.xhtml_zs71)

In spaCy, we can compute the similarity between two documents, spans, or tokens using the similarity() method. The method returns a similarity score between 0 and 1, where 1 means the two objects are the same, and 0 means they are completely dissimilar.

Here is an example of how to compute the similarity between two documents in spaCy:

![](images/Figure_8.22.png)

Figure 8.22: Similarity

In this first cell, we loaded the en_core_web_sm model into the nlp object and created two doc objects from two texts. We then used the similarity() method to compare the similarities between these two doc objects. Please observe that the first cell provides the similarity score with a warning that the model we used has no word vectors loaded, so the result of the similarity method will be based on the tagger, parser, and NER, which may not give useful similarity judgments. So, in the second cell, we used a larger model, en_core_web_md, and used the same similarity()  function. We get a better and expected similarity score in this case. Remember to download any new language model before loading it for the first time using the following code:

1. !python -m spacy download en_core_web_md

The output of this code will be a similarity score between 0 and 1, indicating the similarity between the two documents. We can also compute the similarity between two spans or tokens in a similar way. Note that the similarity() method is based on word vectors, which are learned during training. Therefore, it may not always be accurate and should be used with caution.

## [Word embeddings](#toc.xhtml_zh87)

We know that AI algorithms and models do not understand string or text value. Hence, if we need to work with natural language, the text input must be converted into some kind of numeric representation. There are many ways we can convert text into a numeric representation. The simplest one is the one-hot encoding.

In one-hot encoding, each word is converted into a vector containing only 1 and 0 values. First, we need to have an already existing vocabulary (list of words) or develop one by taking all the unique words from the input text corpus. The size of the vector is the size of the vocabulary of the corpus. The value 1 in the vector means that the positional word exists, and 0 is everywhere else. Please refer to the following figure, where we used the Scikit-Learn library’s OneHotEncoder function to encode the words of a given sentence:

![](images/Figure_8.23.png)

Figure 8.23: One-hot encoder

As shown in the preceding figure, we first split the text to get the word tokens, converted the list into a NumPy array of words, and reshaped it to make an array of array objects. The input is fitted and transformed to the OneHotEncoder object. There are 12 unique words in the sentence, and that means the vector length is 12\. The output array shows each word in the sentence, and there is a vector of length 12\. In each vector, the value is 1 when the given word matches the positional word in the vocabulary. The categories_  attribute shows the vocabulary and the positions of the words in it.

The main disadvantage of the one-hot encoding technique is it does not contain the contextual information of the text. Also, as the number of words increases, the size of the vector representing each word increases.

A better encoding can be performed by count vectorizer. It works similarly to the one-hot encoder, but instead of just the binary values (1 or 0) in a vector, the count vectorizer represents the total occurrence (frequency) of the word in the sentence. Thus, it holds more contextual information than the one-hot encoder technique. Refer to the following figure:

![](images/Figure_8.24.png)

Figure 8.24: Count vectorizer

We took a sample text from the Wikipedia page on Moon present at https://en.wikipedia.org/wiki/Moon. As shown in the preceding figure, the CountVectorizer function from Scikit-Learn gets the unique words from the given text and generates the vocabulary first. Then, it converts the target sentence (“The Earth and the Moon form a satellite system”) into a vector. The length of the vector is the length of the vocabulary. The elements of the vector are the frequency (count) of the words in the target sentence. The count vectorizer technique also suffers from the same drawbacks as the one-hot encoder technique.

Term Frequency-Inverse Document Frequency (TF-IDF) is a statistical measure widely used to evaluate the importance of a word in a document or corpus of documents. It is commonly used in NLP and information retrieval to determine the relevance of a document to a search query.

TF-IDF is calculated by multiplying a word’s Term Frequency (TF) by its inverse document frequency. The term frequency measures how often (count) a word appears in a document, while the inverse document frequency measures how rare a word is across all the documents in a corpus. The product of these two values gives a score reflecting the word’s importance in the document or corpus.

In the count vectorizer, we counted the frequency of a word in a document. However, a high frequency does not confirm the high importance of that word in the corpus. Hence, we need the IDF value too. The formula for IDF is: IDF = log (N/df); where N is the total number of documents in the corpus, and df (document frequency) is the number of documents that contain the term. If a term appears in many documents, its IDF value will be low, indicating it is less significant. Conversely, if a term appears in a small number of documents, its IDF value will be high, indicating its significance. Refer to the following figure, where we used the Scikit-Learn library’s TfidfVectorizer  function to encode the words of a given sentence:

![](images/Figure_8.25.png)

Figure 8.25: Tf-IDF Vectorizer

Word embeddings are a fundamental concept in NLP that has revolutionized the way we represent and analyze text data. In simple terms, word embeddings are a numerical representation of words or phrases in a high-dimensional space, where each dimension corresponds to a feature or attribute of the word or phrase. These embeddings capture the context and semantic and syntactic relationships between words, making them useful for a wide range of NLP tasks, such as text classification, machine translation, and information retrieval.

There are several techniques for generating word embeddings, but one of the most widely used is the word2vec^([3](#chap08.xhtml_footnote-039)) model, developed by researchers at Google. The word2vec model is a neural network-based approach that learns distributed representations of words by training on large collections of text data. Word2Vec uses a shallow neural network with one hidden layer to learn word embeddings from a large corpus of text. It trains the network on the task of predicting the context in which each word appears in the text. There are two main variations of Word2Vec:

• Continuous Bag of Words (CBOW): The CBOW model predicts the center word of a context given the surrounding words as input. This means that the context words are used to predict the target word in the center. For example, if the given text is “the fat cat sat on the mat,” the CBOW model will use the words “the”, “fat”, “sat”, and “on” to predict the center word “cat.” Please refer to the example in Table 8.1:

| the | fat | ? | sat | on | the | Mat |

Table 8.1: CBOW prediction of the context word

• Skip-gram: The skip-gram model predicts the surrounding words given a center word as input. This means that the target word in the center is used to predict the context words around it. Please refer to the example in Table 8.2:

| ? | ? | cat | ? | ? |

Table 8.2: Skip-gram prediction

The resulting embeddings are vectors of real-valued numbers that capture the semantic and syntactic relationships between words based on their co-occurrence patterns in the training data.

Another popular unsupervised algorithm for word embeddings is Global Vectors (GloVe)^([4](#chap08.xhtml_footnote-038)), which is based on matrix factorization techniques. GloVe aims to find the global co-occurrence statistics of words in a corpus and uses them to create a weighted least-squares problem that is solved to obtain the word embeddings.

Here are some of the key properties of word embeddings:

• High-dimensional: Word embeddings typically have hundreds or thousands of dimensions, depending on the size of the training data and the complexity of the model. The high dimensionality allows the embeddings to capture a wide range of features and attributes of the words, making them more expressive.

• Dense: Unlike sparse representations like one-hot encoding, word embeddings are dense, meaning that most of the elements in the vector are non-zero. This makes them more efficient in machine learning models, as they can be easily processed using matrix operations.

• Distributed: Each element in the embedding vector represents a different feature or attribute of the word, such as its meaning, part of speech, or syntactic role. These features are not explicitly labeled or defined but instead emerge from the training process based on the co-occurrence patterns of the words in the training data.

• Transferable: Word embeddings learned from one task or domain can often be transferred to another task or domain as long as they capture relevant features and attributes of the words. For example, word embeddings learned from a large corpus of news articles may be useful for sentiment analysis on social media data if the words and their meanings are similar in both domains.

It is important to note that word embeddings are not a panacea for all NLP problems, and they have their limitations and drawbacks, such as their sensitivity to data bias and their inability to capture complex linguistic phenomena.

One way to implement word embedding in Python is using the gensim library. This is an open-source library used to perform several NLP tasks. Google Colab comes with the gensim library preinstalled, and hence, we do not need to install it.

To use the CBOW and Skip-gram models from gensim, we need to define the training dataset. We will build this dataset from a text file of a digital book. We will use the plaintext version of the book called Gulliver’s Travels by Jonathan Swift.

First, we need to download the plaintext file of the book from Project Gutenberg’s website, available at https://www.gutenberg.org/files/65473/65473-0.txt. Then, we can upload this file as a session file to the Google Colab notebook using the File icon available on the left-hand side pane. We will read this .txt file through spaCy and will tokenize at sentence and word level to build the training data as shown in the following figure:

![](images/Figure_8.26.png)

Figure 8.26: Building training data

As shown in the preceding figure, for each word token, we accepted only alphabet tokens and transformed their text into lowercase.

The Word2Vec function of gensim models implements CBOW and Skip-gram models. The min_count parameter contains the value to ignore all words in the input text having a frequency lower than this value. The vector_size parameter defines the size of the word vectors. The window parameter contains the value of the maximum distance between the current and predicted words within a sentence. The parameter sg takes only binary values (1 or 0) to indicate if the Skip-gram model is to be used or the CBOW model. Refer to the following figure:

![](images/Figure_8.27.png)

Figure 8.27: Gensim CBOW model

As shown in the preceding figure, once the model is trained, we can get the embedding of any word using the get_vector()  function.

We can also get the top n most similar words of a given word using the most_similar()  function, as shown in the following figure:

![](images/Figure_8.28.png)

Figure 8.28: Most similar to the CBOW model

As shown in the preceding figure, if we ignore the stop words, the word “emperor” appears in the top 10 most similar words to “king”. This similarity has been identified by the model correctly from the given text.

Since from the word embedding, we get vectors, and we can find the similarity between any two vectors using cosine similarity. Cosine similarity between two non-zero vectors of an inner product space measures the cosine of the angle between them. Mathematically, the cosine similarity between two vectors X and Y is given by the formula:

cosine_similarity(X, Y) = (X dot Y) / (||X|| * ||Y||)

where X dot Y is the dot product of X and Y, and ||X|| and ||Y|| are the magnitudes of X and Y, respectively. Gensim’s model provides a similarity()  function to measure the cosine similarity between two given vectors. We can also implement the above-mentioned formula of the cosine distance in NumPy. Refer to the following figure:

![](images/Figure_8.29.png)

Figure 8.29: Cosine similarity

We can train and develop a Skip-gram model in a similar way as shown in the following figure:

![](images/Figure_8.30.png)

Figure 8.30: Gensim Skip-gram model

Please observe in the preceding figure the most similar words to “king” identified by the Skip-gram model are contextually more relevant.

We can serialize and save a trained word2vec model for later use and load it back whenever required. There are save()  and load()  methods for the Gensim models. Refer to the following figure:

![](images/Figure_8.31.png)

Figure 8.31: Gensim saving and loading model

When we save a model, we may not need to save the entire model state if no future training is required. We can just save the words and their generated embedding vectors. For that reason, we will save only the word-vector embeddings available in the wv attribute of the model. For loading these vectors, we need to use KeyedVectors, as shown in the following figure:

![](images/Figure_8.32.png)

Figure 8.32: Gensim loading keyed vector

The load()  with KeyedVectors  is memory-mapped for read-only values of the vectors.

Gensim provides models for vectorizing a sentence, paragraph, or document, too. Gensim’s Doc2Vec model creates embedding for sentences that can be passed to a classification model as input for machine learning tasks. The input documents for the Doc2Vec model need to be in TaggedDocument format that represents a document along with its tag. We will create an iterator to create tagged documents from our existing dataset. For documents having a large size, the entire document cannot be loaded to the memory. By creating an iterator, we can also stream the data from the disk. We will train the model for 30 epochs with the created tagged document data. Refer to the following figure:

![](images/Figure_8.33.png)

Figure 8.33: Gensim document to vector

As shown in the preceding figure, we can use the trained model to infer the embedding vector of a given sentence.

## [Embeddings in TensorFlow](#toc.xhtml_zh88)

We can create word embeddings in TensorFlow, too. To get the embedding, we need to first create a vocabulary. We will create a vocabulary using spacy tokens. We will use the same text file of the book called Gulliver’s Travels as earlier, as shown in the following code:

1. import pathlib

2. import spacy

3.  

4. nlp = spacy.load('en_core_web_sm')

5. input_file = "book.txt"

6. doc = nlp(pathlib.Path(input_file).read_text(encoding="utf-8"))

7.  

8. vocab = []

9. for token in doc:

10.   if token.is_alpha:

11. vocab.append(token.text.lower())

12. vocab = list(set(vocab))

We extracted the tokens from the given text file. We selected the tokens made of alphabets only and converted their text into lowercase. We got the unique set of tokens and created the vocabulary list.

We need to create a TensorFlow dataset from the vocabulary list. Then, we will create a vectorizer from the Keras TextVectorization layer. The TextVectorization layer can convert the words (strings) into their respective vocabulary indices. Refer to the following code:

1. import tensorflow as tf

2.  

3. dataset = tf.data.Dataset.from_tensor_slices(vocab)

4.  

5. vectorizer = tf.keras.layers.TextVectorization(

6.   max_tokens=len(vocab),

7.   output_mode='int',

8.   output_sequence_length=10)

We provided the maximum number of tokens to use by the vectorizer, and that is the vocabulary length. The output sequence will have a fixed length of 10\. If 10 words are not there in the input, the output will be zero-padded to make the length 10\.

The vocabulary is learned by the vectorizer by using the adapt function. The batch value is required for handling large datasets, as shown in the following code:

1. vectorizer.adapt(dataset.batch(64))

Next, we will create a model using the vectorizer. The input layer of the model should have the length of (1,) to confirm that exactly one string is passed as input at a time. Let us create the model using TensorFlow’s Sequential API as shown below:

1. model = tf.keras.models.Sequential()

2. model.add(tf.keras.Input(shape=(1,), dtype=tf.string))

3. model.add(vectorizer)

The model just maps input words (strings) to integers, that is, vocabulary indices. We do not need to explicitly train the model. We can now use this vectorizer model to predict the vectorized form of any input string, as shown in the following figure:

![](images/Figure_8.34.png)

Figure 8.34: Prediction using vectorizer

The given input sentence has six words in it. The model predicted the vector of this sentence by getting the vocabulary indices of each word. Since there are 6 words and the output sequence length defined for the model is 10, are 4 zeroes padded to the output. If we run a for loop to get the values present at these indices of the vocabulary list, we will find the same words.

We can use an embedding layer to map these integers to a learned embedding. TensorFlow provides a layer called Embedding to perform the same. This layer takes the input argument input_dim, which is nothing but the size of the vocabulary to use. The argument output_dim takes the value of the dimension of the dense embedding output. The argument input_length is the length of the input sequences, which is 10 in our case. Refer to the following figure:

![](images/Figure_8.35.png)

Figure 8.35: Embedding layer

The Embedding layer takes the output of the vectorizer model defined earlier. We used the same input sentence. We already saw that the output of the vectorizer model is a vector of size 10. The output shape of the Embedding layer is (1x10x16), where 1 is the batch size for the single sentence, 10 is the number of words (indices) present in the input, and 16 is the size of the vectors generated for each word. This way, we can convert text data into vector embeddings and use it further for NLP-related tasks.

## [Embeddings using GloVe](#toc.xhtml_zh89)

We already knew about Global Vectors (GloVe) for word embedding earlier. It is an unsupervised technique to convert words into vectors. GloVe was created by Stanford University, and one of the GloVe models has pre-defined dense vectors for around every 6 billion words of the English language. Other pre-trained models have 42 billion and 840 billion tokens, too.

We need to first download the pre-trained GloVe model from its homepage^([5](#chap08.xhtml_footnote-037)) and unzip it. Refer to the following code:

1. !wget "http://nlp.stanford.edu/data/glove.6B.zip"

2. !unzip "glove.6B.zip"

After unzipping, we will get four text files. Each file contains word embedding of different vector sizes (50-dimensional, 100-dimensional, 200-dimensional, and 300-dimensional).

Using a pre-defined GloVe model with Gensim is quite straightforward. We just need to read the text file as KeyedVectors. We will use the load_word2vec_format() function of KeyedVectors  models. This function reads a file and loads KeydVectors  from it. We can then use the model as other Gensim models, as shown in the following figure:

![](images/Figure_8.36.png)

Figure 8.36: GloVe using Gensim

## [Conclusion](#toc.xhtml_zh90)

This chapter teaches us to use different core NLP techniques effectively for analyzing text. We learned using a popular Python library called NLTK to perform tokenization, stop-words removal, lemmatization, stemming, parts-of-speech tagging, etc. Another library called spaCy is efficient, fast, and scalable to perform NLP tasks. NLTK is a versatile library with extensive functionality, community support, and learning resources. SpaCy emphasizes performance, provides pre-trained models, and has a more user-friendly API. The choice between the two largely depends on our specific NLP requirements and the trade-off between ease of use, performance, and available resources. There are different techniques for encoding text data since machine learning models can only understand numerical input, not string input. Word embedding is an important and efficient technique to encode words into numerical vectors that store contextual information. The word2vec model is a neural network-based word embedding approach that learns distributed representations of words by training on text data. We learned to create the word2vec models, CBOW, and Skip-gram using the Gensim library. TensorFlow can also be used for getting word embeddings. The text vectorizer layer in TensorFlow vectorizes words as per their presence in a vocabulary. This can further be passed into an Embedding layer to get the dense vector of the embedded word. Pre-trained GloVe models can also be used with the Gensim library for generating the word embeddings.

In the next chapter, we will learn and build different sequence models to perform NLP tasks.

## [Points to remember](#toc.xhtml_zh91)

*   NLTK is a powerful Python library for NLP tasks. Through NLTK, we can perform essential text processing tasks such as tokenization, stopword removal, stemming, lemmatization, and POS tagging. These techniques are fundamental for preparing text data for analysis and modeling.
*   Spacy, another popular Python library for NLP, offers advanced capabilities for text analysis. Apart from the basic NLP tasks, it offers NER, dependency parsing, similarity measurement, etc.
*   Word embeddings play a pivotal role in NLP by representing words as dense numerical vectors. They capture semantic relationships between words to enhance the performance of various NLP applications. The embedding vectors from the text can be created using the Gensim library and TensorFlow’s Text Vectorizer and Embedding layers.
*   GloVe, short for Global Vectors for Word Representation, is an external source of pre-trained word embeddings. Pre-trained embeddings like GloVe save significant time and resources by providing high-quality representations of words that can be fine-tuned for specific applications.

## [References](#toc.xhtml_zh92)

*   NLTK official site: https://www.nltk.org/
*   spaCy official site: https://spacy.io/
*   Gensim library: https://radimrehurek.com/gensim/
*   Text vectorization in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/TextVectorization
*   Text Embedding in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/Embedding
*   GloVe: https://nlp.stanford.edu/projects/glove/
*   An illustrated explanation of Word2vec:  https://jalammar.github.io/illustrated-word2vec/

* * *

[1](#chap08.xhtml_footnote-041-backlink) NLTK book: Bird, Steven, Edward Loper and Ewan Klein (2009), Natural Language Processing with Python. O’Reilly Media Inc.

[2](#chap08.xhtml_footnote-040-backlink) https://en.wikipedia.org/wiki/Computer

[3](#chap08.xhtml_footnote-039-backlink) Mikolov, Tomas, Kai Chen, Greg Corrado, and Jeffrey Dean. “Efficient estimation of word representations in vector space.” arXiv preprint arXiv:1301.3781 (2013).

[4](#chap08.xhtml_footnote-038-backlink) Pennington, Jeffrey, Richard Socher, and Christopher D. Manning. “Glove: Global vectors for word representation.” In Proceedings of the 2014 conference on empirical methods in natural language processing (EMNLP), pp. 1532-1543\. 2014.

[5](#chap08.xhtml_footnote-037-backlink) https://nlp.stanford.edu/projects/glove/

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 9
Up and Running with Sequence Models](#toc.xhtml_zc09)

## [Introduction](#toc.xhtml_zh93)

The hindrance to applying fully connected neural network models to sequence data (such as time series data, natural language, etc.) is the variable length of input data and the size of the encoded vectors. We need a specially designed architecture called sequence models capable of handling sequential data. Learning sequence models allows us to capture the temporal dependencies and patterns in the sequence data. We get the flexibility to work on various problems and apply our knowledge in different domains.

Current transformer models used in large language models (such as BERT, GPT, etc.) are based on sequence models. Learning sequence models is, therefore, essential for understanding and building these cutting-edge models. In this chapter, we will start our journey in sequence models.

## [Structure](#toc.xhtml_zh94)

In this chapter, we will cover the following topics:

*   Introduction to sequence models
*   Build a recurrent neural network model
*   Build a long short-term memory model
*   Build a gated recurrent unit model
*   Bidirectional RNN
*   Language model and sequence generation

## [Objectives](#toc.xhtml_zh95)

In this chapter, we will learn about the significance of sequence models in performing natural language modeling-related tasks. We will learn about different sequence model architectures such as the Recurrent Neural Network (RNN), Bi-directional RNN, Long Short-Term Memory (LSTM), Gated Recurrent Unit (GRU), etc., and build these models in TensorFlow 2\. We will know why LSTM and GRU models perform better than vanilla RNN models. We will also learn about language modeling and how it can be used for sequence generation. We will build a sequence model and train it to predict the next characters if a sequence of characters is given as input.

## [Introduction to sequence models](#toc.xhtml_zh96)

Artificial intelligence has made significant strides in recent years, with deep learning models at the forefront of many of these advances. One area of deep learning that has seen significant growth is sequence modeling. In Chapter 8, Explore NLP for Advanced Text Analysis;  we learned how text data (sequence of words or strings) could be converted into embedding forms or vectors. The input size will be massive if we feed these vectors into a fully connected neural network for predicting from text data. Imagine what if we have a vector of length 300 for each word and there are 15 or more words in a sentence. We need a different model architecture to handle these limitations of a fully connected neural network in handling sequence data. In this chapter, we will be introduced to sequence models, learn how they work with hands-on practices, and explore some of their applications.

Sequence models are a type of machine learning model designed to work with data having a sequential or temporal structure. This includes time-series data, natural language text, audio, DNA sequences, etc. The goal of sequence models is to capture the complex dependencies that can exist between the elements of a sequence. One of the main challenges in developing sequence models is that the input sequence length can vary. For example, in natural language processing, the length of a sentence can range from a few words to hundreds of words. To handle this variability, sequence models need to be able to work with input sequences of different lengths.

Sequence models are typically based on neural networks. The basic building block of many sequence models is the recurrent neural network. RNNs are designed to handle sequential data by processing one sequence element at a time and maintaining an internal state that captures information about the elements processed so far. This internal state is then used to help predict the next element in the sequence. While RNNs have proven effective for many sequence modeling tasks, they can suffer from a problem known as vanishing gradients. The gradients that update the model’s parameters become very small as they propagate backward through time. Researchers have developed alternative sequence models, such as long short-term memory networks and transformer models, to address this problem.

Sequence models have been applied to various tasks, including speech recognition, machine translation, sentiment analysis, music generation, etc., as discussed below:

*   Speech recognition: Sequence models are used to transcribe spoken language into text, with applications in virtual assistants, call centers, and other areas.
*   Machine translation: Sequence models are used to translate text from one language to another, with applications in international business and diplomacy.
*   Sentiment analysis: Sequence models analyze social media posts and other text data to determine the writer’s sentiment with marketing and customer service applications.
*   Music generation: Sequence models can be trained on a dataset of music to generate new compositions with applications in music production and entertainment.
*   Image captioning: Sequence models can generate a sequence of text as captions from a given image, with applications in social media and search engines.

Sequence models are a powerful tool for working with sequential data and have been used to solve a wide range of problems in artificial intelligence. Even modern-day Large Language Models (LLMs) or large language models (such as ChatGPT) depend highly on sequence models. LLMs are designed to predict the probability distribution of the next word from the given previous words of a sequence. To accomplish this, LLMs use sequence models (such as transformer models) to capture long-range dependencies between words in the sentence, which is critical for accurate language modeling. Whether you are interested in speech recognition, natural language processing, or music generation, understanding sequence models is an important part of mastering AI.

## [Build a recurrent neural network model](#toc.xhtml_zh97)

RNNs are a type of neural network specifically designed to handle sequential data. The basic building block of an RNN is a single neuron or cell that inputs the current element of the sequence and the internal state of the previous cell in the sequence. The output of the cell is then used to update the internal state, which is passed on to the next cell in the sequence.

Unlike traditional neural networks, which process input data in a fixed-size window, RNNs can handle input sequences of variable length, making them well-suited for tasks such as natural language processing and speech recognition. The internal state of the RNN is updated at each time step based on the current input element and the previous internal state, and this updated state is then used to predict the next element in the sequence.

The internal state of an RNN is often referred to as the hidden state, and it can be thought of as a summary of the information that the RNN has learned from the previous elements of the sequence. The output of the RNN at each time step is a function of both the current input element and the hidden state, and it is used to make predictions about the next element in the sequence.

### [Basics of RNN models](#toc.xhtml_zs72)

The basic architecture of a traditional RNN has been shown in the following figure:

![](images/Figure_9.1.png)

Figure 9.1: Basic architecture of an RNN model

RNN accepts sequence data that can be considered in timesteps, as shown above, with arrows. For example, if there is a sentence or sequence of words as input, the first word is the input at timestep 1, the second is the input at timestep 2, and so on. The input data is associated with the input weight matrix. RNN takes another input at each timestep, the hidden state vector of the previous timestep, as shown with golden arrows. There are weights associated with the hidden state vectors, too. At the very first timestep, this hidden state vector can be initialized with all zeroes since there is no previous timestep.

At each timestep, RNN generates two outputs:

*   The hidden state vector of the current timestep is calculated from the weighted sums of the hidden state vector of the last timestep and current input data. Like other neural network architectures, this output is passed through an activation function, and generally, tanh or ReLu activations are used here.
*   Current output vectors are generated from the weighted sums of the output weights and the currently hidden state vectors. This output is also passed through an activation function, and Sigmoid or softmax activations are commonly used here.

Remember that there are three types of weights or coefficients associated with RNN, weights with input data, weights with the hidden state vectors, and weights with the output vectors. All the hidden layers’ weights and bias terms are kept the same.

From Figure 9.1, we should not misunderstand that an RNN model consists of multiple layers to be used in every timestep. The timestep information comes from the input data and is not embedded in the model architecture. The RNN model is more like a single layer with a for loop iterating through the timesteps. And the hidden vector from the previous timestep is fed back to the layer at the current timestep. A concise view of the RNN architecture is shown in the following figure:

![](images/Figure_9.2.png)

Figure 9.2: Concise view of the RNN architecture

The loss function in RNN also needs to be backpropagated through the timesteps. Hence, the losses are calculated at each timestep and aggregated over all the timesteps, and the backpropagation is done at each timestep, too.

Some of the advantages of the RNN model are:

*   RNN can process the input of any length, making it suitable for sequence data.
*   The model size does not increase with the size of the input.
*   RNN keeps the historical information from previous timesteps in memory.

A deep RNN is an architecture with many timesteps. Performing backpropagation on a deep RNN needs the loss function to backpropagate from the last timestep to the initial timestep. It involves many multiplications of the derivatives to recurrently update the weights. If the values of these derivatives are less than 1, then multiplications of these small values will result in zero. Thus, updating the weights stops, and this problem is called a vanishing gradient problem. Again, if the derivatives have values greater than 1, then multiplications will result in an exploding gradient problem. These two are the main problems with the traditional RNN models.

### [Different RNN architectures](#toc.xhtml_zs73)

We must choose the architecture of the RNN based on the type of AI problem to be solved. There are different types of RNN architectures used in practice, as shown below:

*   One-to-many RNN: In this type of RNN architecture, there will be one input vector and many output vectors. Hence, the output is only the sequence in this case. This architecture can be used in sentiment classification of the text where the input is a text or sequence of words, and the output is a binary value containing the sentiment (positive or negative) of the input text. A simplified architecture of a One-to-many scenario is shown in the following figure:

![](images/Figure_9.3.png)

Figure 9.3: One-to-many RNN architecture

*   Many-to-one RNN: In this type of RNN, the input is a sequence, but only one output is generated from the RNN. This architecture can be used in music generation where the input is a single note, and the output is a generated music or sequence of notes. A simplified architecture is shown in the following figure:

![](images/Figure_9.4.png)

Figure 9.4: Many-to-one RNN architecture

*   Many-to-many RNN: In this type of RNN, both the input and output are sequences. The many-to-many architecture can be of two types. We can start getting the output from the first timestep in one type. We already discussed this type of architecture earlier, as shown in Figure 9.1. This architecture can be used for tasks such as named entity recognition, POS tagging, etc., from the input sequence. In the other type, we get the output once the input timesteps are finished, as shown in the following figure. This is used for machine translations where the input and output are sequences of words from two different languages. Refer to the following figure:

![](images/Figure_9.5.png)

Figure 9.5: Many-to-many RNN architecture

As shown in the figure above, the length of the input and output sequences can be different. There are m timesteps for the input sequence. Once the input is completely fed to the RNN, we start getting the output sequences of n timesteps. This model type is also known as the sequence-to-sequence and encoder-decoder models. The input part of the model is the encoder, and the output part is the decoder.

In the example of machine translation using the many-to-many architecture above, machines do not translate a sentence one by one. The semantics of the entire sentence need to be captured. For that, the first generated output word may depend more on the words present towards the beginning of the input than the words towards the end. This long-range dependency between input and output sequences is difficult to handle in RNN. The primary limitations of the RNNs are vanishing gradient and exploding gradient problems. These limitations can be overcome in other sequence models such as LSTM, GRU, etc.

### [Building RNN with TensorFlow](#toc.xhtml_zs74)

In TensorFlow, SimpleRNN is a layer available at tensorflow.keras.layers that implement a simple recurrent neural network architecture. It takes a sequence of inputs and applies a set of recurrent transformations to each sequence element to capture temporal dependencies in the data. The SimpleRNN layer consists of a set of recurrent units, each taking two inputs: the current input element and the previous state of the recurrent unit. This output is passed as an input to the next recurrent unit in the sequence.

The SimpleRNN class accepts the number of recurrent units as an argument. This value determines the dimensionality of the output vectors. For example, if the SimpleRNN layer has 64 recurrent units, the layer’s output will be a sequence of 64-dimensional vectors, one for each element of the input sequence. Also, we can set the activation function to be used in the RNN model. Please remember, similar to the Convolutional Neural Network (CNN) and fully connected neural network, we can also use dropout regularization with the RNN  model. We can add separate dropout layers to the model architecture or set the dropout rate at the dropout and recurrent_dropout  arguments of the layer. For adding the regularization to the layer, we can set the arguments, namely the kernel_regularizer, recurrent_regularizer, bias_regularizer, and  activity_regularizer, with a regularization function as learned for CNN models. A binary (Boolean) argument called return_sequences  is set to false by default. It defines if the model needs to return only the last output in the output sequence (For example, many-to-one architecture) or the full sequence (for example, many-to-many architecture). Another binary argument go_backwards  (default set to false), defines if the input sequence needs to be processed backward to return the reversed sequence.

During training, the weights of the SimpleRNN layer are updated using Backpropagation Through Time (BPTT). We know that one of the main limitations of the SimpleRNN layer is that it can suffer from the vanishing gradient problem, making it difficult to learn long-range dependencies in the input sequence.

The SimpleRNN layer expects a 3D tensor as input. The elements of this 3D tensor are batch size, timesteps, and input dimension of the feature. The batch size is the number of samples in each batch of the input data. The timesteps are the number of timesteps in each input data sequence. The input dimension is the dimensionality of each element of the input sequence. The layer processes each sequence one timestep at a time. It produces a sequence of output vectors with the same number of timesteps and the user-defined number of units (or dimensions).

To develop an RNN model, let us first create some dummy data, as shown in the following code:

1. import numpy as np

2. import tensorflow as tf

3.  

4. batch_size = 32

5. timesteps = 10

6. input_dim = 20

7.  

8. x = np.random.random((batch_size, timesteps, input_dim))

9. print("Shape of the data: ", x.shape)

This code will create an array called x having dimensions (32, 10, 20). Next, we must define the input shape according to the dataset for creating the input tensor. The code is shown below:

1. input_shape = (timesteps, input_dim)

2. inputs = tf.keras.Input(shape=input_shape, batch_size=batch_size)

Since we will create a TensorFlow Keras functional model, we used tf.keras.Input here instead of a  tf.keras.layers.InputLayer. The Input class instantiates a tensor that an RNN model expects. We can now create an RNN model using the functional API as shown below:

1. rnn_layer = tf.keras.layers.SimpleRNN(units=64)(inputs)

2. dense_layer = tf.keras.layers.Dense(units=32)(rnn_layer)

3. model = tf.keras.models.Model(inputs=inputs, outputs=dense_layer)

We defined that there will be 64 units in the SimpleRNN layer. We can add other layers (such as Dense) to the SimpleRNN  layer. Finally, we created the model using the inputs and outputs. The model summary is shown in the following figure:

![](images/Figure_9.6.png)

Figure 9.6: Simple RNN model summary

In Chapter 8, Explore NLP for Advanced Text Analysis, we learned that we need to create embeddings of the input sequence if we want to apply an AI algorithm to text data. Once the Embedding layer is added, we can feed its output to an RNN layer. We can also stack one SimpleRNN layer to another layer. However, the output dimension of a SimpleRNN layer is a 2D tensor of shape (batch size, number of units), and the second SimpleRNN layer expects a 3D tensor as input. In this case, we need to set return_sequence as True so that a 3D tensor is generated as the output of the first RNN model. The code is shown below. This time, we used the Sequential API:

1. model= tf.keras.models.Sequential([

2.   tf.keras.layers.Embedding(100,64),

3.   tf.keras.layers.SimpleRNN(64, return_sequences=True),

4.   tf.keras.layers.SimpleRNN(64),

5.   tf.keras.layers.Dense(1, activation='sigmoid')])

We can then compile the model with the desired loss function, optimizer, and metrics and train it. For training the model, the fit function accepts 3-dimensional training data. These three dimensions are batch size, timesteps, and the dimension of the input vector.

Apart from the built-in SimpleRNN  layer, TensorFlow also provides cell-level APIs such as SimpleRNNCell to develop an RNN model. It is the cell class for simple RNN available at tf.keras.layers. The SimpleRNN layer is a high-level layer that implements the fully connected RNN architecture. This layer is useful when the entire sequence of inputs is available at once as batches. On the other hand, the SimpleRNNCell layer is a low-level layer that implements the basic RNN cell. It takes a single input at a time and updates its internal state based on the current and previous input. The SimpleRNNCell layer is useful when we need more control over the RNN architecture, for example, when building a custom RNN architecture.

So, the SimpleRNN layer is a higher-level abstraction that implements the fully connected RNN architecture. In contrast, the SimpleRNNCell layer is a lower-level building block that implements the basic RNN cell.

TensorFlow provides another layer called RNN available at tf.keras.layers. This is the base class for the recurrent layers. The main difference between the tf.keras.layers.SimpleRNN layer and the tf.keras.layers.The RNN layer in TensorFlow, the SimpleRNN, is a specific type of RNN layer that only implements the basic recurrent neural network architecture. At the same time, RNN is a more generic layer that can implement several other types of recurrent neural network architectures besides the basic RNN architecture.

Specifically, the SimpleRNN layer is a basic RNN layer with only one set of weights shared across all timesteps of the input sequence. It has a fixed memory capacity and can suffer from the vanishing gradient problem. On the other hand, the RNN layer in TensorFlow is a more general layer that allows us to specify the type of RNN architecture we want to use, such as LSTM or GRU. These architectures have multiple weights that allow them to better handle vanishing gradients.

We will now see how to code an RNN model using the SimpleRNNCell API. This cell is kept inside of a for loop of an RNN layer. We will wrap the SimpleRNNCell inside an RNN layer to process batches of sequences. Mathematically, RNN(SimpleRNNCell(64)) can produce the same result as SimpleRNNCell(64). However, using the built-in layers may enable better performance with GPU than cells. Refer to the following code:

1. import numpy as np

2. import tensorflow as tf

3.  

4. batch_size = 32

5. timesteps = 10

6. input_dim = 20

7.  

8. x = np.random.random((batch_size, timesteps, input_dim))

9.  

10. input_shape = (timesteps, input_dim)

11. inputs = tf.keras.Input(shape=input_shape, batch_size=batch_size)

12. rnn_layer = tf.keras.layers.RNN(tf.keras.layers.SimpleRNNCell(units=64))(inputs)

13. dense_layer = tf.keras.layers.Dense(units=32)(rnn_layer)

14. model = tf.keras.models.Model(inputs=inputs, outputs=dense_layer)

Please check the  rnn_layer created in the code above. We instantiated the SimpleRNNCell  class with 64 units and wrapped it inside the RNN layer. Please remember a cell-level API expects a 2D tensor as input, but since it is wrapped in an RNN layer, we can feed the 3D tensor input.

## [Build a long short-term memory model](#toc.xhtml_zh98)

The long Short-Term Memory^([1](#chap09.xhtml_footnote-036)) model proposed by Hochreiter and Schmidhuber is a type of RNN widely used in sequential data analysis. LSTM models are designed to address the vanishing gradient problem in traditional RNNs, a common issue that arises during the training of deep neural networks.

One of the key advantages of the LSTM model is its ability to handle long-range^([2](#chap09.xhtml_footnote-035)) dependencies in sequential data. Traditional RNNs struggle with this task as the gradients propagated during the backpropagation process tend to become smaller as they move back in time. This vanishing gradient problem leads to a degradation of the model’s performance as the model fails to capture the long-range dependencies in the data.

LSTM models address the vanishing gradient problem by introducing a gating mechanism that selectively filters out the irrelevant information and retains only the important information in the memory cell. This gating mechanism enables the LSTM model to maintain long-range dependencies without being affected by the vanishing gradient problem.

LSTM models have been successfully used in various applications, including language modeling, speech recognition, sentiment analysis, stock price prediction, etc. They have also been combined with other neural network architectures, such as CNNs and attention mechanisms, to further improve their performance. In addition to their applications in sequential data analysis, LSTM models have been applied in image captioning to generate textual descriptions of images and generative modeling to generate new data sequences, such as text or music.

LSTM models are a powerful type of RNNs that have enabled significant advances in sequential data analysis. Their ability to handle long-range dependencies has made them an essential tool in many applications, and their variants continue to be developed to further improve their performance. As deep learning evolves, LSTM models will likely play an increasingly important role in advancing our understanding of sequential data and other domains.

### [Basics of LSTM models](#toc.xhtml_zs75)

The basic structure of an LSTM model consists of a memory cell and three gates, namely the input gate, forget gate, and output gate. Each component has a specific function and interacts with the others to process sequential data.

A basic LSTM memory cell is shown in the following figure. Do not worry if it looks complicated; we will discuss the components in detail:

![](images/Figure_9.7.png)

Figure 9.7: LSTM architecture

The memory cell is the key component of the LSTM architecture. It is responsible for maintaining a record of past information and its relevance to the current state and passing information through time steps. It works by selectively updating its content and allowing it to propagate through the network.

The input gate controls the flow of new information into the memory cell. A sigmoid layer determines how much new information should be added to the memory cell. No new information is added to the memory cell if the input gate is closed. As shown in the figure above, the input of the current timestep and output from the last timestep are concatenated. The input gate calculates the sigmoid-activated weighted sum of this concatenated input. Due to the presence of a sigmoid function, the output of this gate is always between 0 and 1.

The forget gate controls the flow of old information from the memory cell, determining which parts of the memory cell content should be discarded and which parts should be retained. The memory cell retains all its information if the forget gate is closed. As shown in the figure above, the forget gate calculates the sigmoid-activated weighted sum of this concatenated input. Again, due to the presence of a sigmoid function, the output of this gate is always between 0 and 1.

The output gate controls the LSTM network’s output, determining how much memory cell content should be output as the final result. The output gate is a sigmoid layer that takes the concatenated input, and the generated value is again between 0 and 1.

A tanh-activated weighted sum of the concatenated input is elementwise multiplied by the output of the input gate. Also, the memory information from the last timestep is elementwise multiplied by the output of the forget gate. These two results are added elementwise to generate the current timestep’s memory information.

The tanh-activated memory information of the current timestep is elementwise multiplied by the output of the output gate. The result is the output to be sent to the next time step. The same result is considered as the output from the current timestep after passing through a sigmoid activation.

During the forward pass of the LSTM model, the input and the previous output are passed through the input and forget gates, respectively. These gates determine the importance of the input and the past information for the current state. The memory cell then updates its state based on the input, the past information, and the decisions of the gates. Finally, the output gate produces the output of the LSTM model.

The LSTM network is updated during training using Backpropagation through time (BPTT). This involves propagating the error back through the network and updating the weights of each component based on the error.

There is also a modified version of LSTM where a “peephole connection”^([3](#chap09.xhtml_footnote-034)) is used in the memory cell. In the “peephole connection”, memory information from the last timestep is added to the concatenated input given to the gates.

### [Building LSTM with TensorFlow](#toc.xhtml_zs76)

In TensorFlow, LSTM is a layer available at tensorflow.keras.layers that implements an LSTM architecture. The LSTM layer maintains two state vectors: the cell state memory information and the hidden state output from the last timestep. The cell state is the long-range memory of the LSTM, while the hidden state is the short-term memory.

The LSTM class, too, accepts the number of recurrent units as an argument that determines the dimensionality of the output vectors. This layer has two activation-related arguments: activation and recurrent_activation. The activation argument’s value (default set to “tanh”) specifies the activation function for the cell output. This activation function is applied to the cell output before sending it to the next layer in the network. The recurrent_activation argument’s value (default set to “sigmoid”) specifies the activation function for the LSTM cell’s recurrent step. The recurrent connection in LSTM allows the cell to retain information from previous time steps. The recurrent_activation function controls how much of the previous cell state should be retained and how much new information should be added to the cell state. As learned earlier, the recurrent_activation function is used in defining the activations for input, forget, and output gates of LSTM.

Similar to the SimpleRNN layer, we can use the arguments for the dropouts, regularizers, etc., in LSTM. LSTM layer also expects the input to be a 3D tensor having dimensions batch size, timesteps, and input dimension of the feature. In the code given below, we defined a many-to-one LSTM architecture with two LSTM layers stacked together followed by a dense layer:

1. model = tf.keras.models.Sequential()

2. model.add(tf.keras.layers.Embedding(100,64))

3. model.add(tf.keras.layers.LSTM(64, return_sequences=True))

4. model.add(tf.keras.layers.LSTM(64))

5. model.add(tf.keras.layers.Dense(units=1))

The model summary is shown in the following figure:

![](images/Figure_9.8.png)

Figure 9.8: LSTM model summary

Similar to the SimpleRNNCell layer, TensorFlow provides a cell-level API for LSTM, too. The LSTMCell layer is a lower-level building block that implements the basic RNN cell. We can wrap the LSTMCell inside an [RNN](https://www.tensorflow.org/api_docs/python/tf/keras/layers/RNN) layer to process batches of sequences, as shown in the code below:

1. input_shape = (timesteps, input_dim)

2. inputs = tf.keras.Input(shape=input_shape, batch_size=batch_size)

3. lstm_layer = tf.keras.layers.RNN(tf.keras.layers.LSTMCell(units=64))(inputs)

4. dense_layer = tf.keras.layers.Dense(units=32)(lstm_layer)

5. model = tf.keras.models.Model(inputs=inputs, outputs=dense_layer)

## [Build a gated recurrent unit model](#toc.xhtml_zh99)

GRU is a type of sequence model architecture introduced in 2014 by Cho et al^([4](#chap09.xhtml_footnote-033)). It is a simplified version of the LSTM model that is computationally less expensive and faster to train. Despite its simplicity, the GRU model has shown promising results^([5](#chap09.xhtml_footnote-032)) in various tasks, such as speech recognition, machine translation, and image captioning.

The architecture of the GRU model is similar to that of the LSTM model, with the main difference being that it combines the input and forget gates into a single update gate. The update gate determines how much of the past information should be passed on to the next time step and how much of the new information should be incorporated. Another gate, called the reset gate, determines how much of the past hidden state should be forgotten and how much of the current input should be incorporated. The output of the GRU model is determined by a new hidden state computed using the previous hidden state and the current input. The GRU architecture is shown in the following figure:

![](images/Figure_9.9.png)

Figure 9.9: GRU architecture

As shown in the above figure, the GRU model’s update gate and reset gate calculate the sigmoid-activated weighted sum of the past output (hidden state from the last timestep) and current input. However, both gates have their own set of weight matrices and bias terms. Both gates use the sigmoid function to squash the output to a value between 0 and 1.

The candidate hidden state is computed using the reset gate, taking the previous hidden state and the current input. The tanh function is used to squash the output of the candidate hidden state to a value between -1 and 1.

The output of the update gate is branched into two. One branch is subtracted from 1 and multiplied elementwise with the past hidden state, and the other branch is multiplied elementwise with the candidate hidden state. The final hidden state is calculated by combining the previous and the new candidate hidden states, weighted by the update gate.

The GRU model has several advantages over the LSTM model. It has fewer parameters, which makes it computationally less expensive and faster to train. It also has a simpler architecture, which makes it easier to understand and implement. Moreover, the GRU model has achieved comparable performance to the LSTM model in many applications.

Similar to the RNN and LSTM models, TensorFlow provides both tf.keras.layers.GRU and tf.keras.layers.GRUCell to develop GRU models. Defining a GRU model architecture using these APIs is quite straightforward. Refer to the following code:

1. model = tf.keras.models.Sequential()

2. model.add(tf.keras.layers.Embedding(100,64))

3. model.add(tf.keras.layers.GRU(64, return_sequences=True))

4. model.add(tf.keras.layers.GRU(64))

5. model.add(tf.keras.layers.Dense(units=1))

In the above code, we defined a GRU model using tf.keras.layers.GRU. The model summary is shown in the following figure:

![](images/Figure_9.10.png)

Figure 9.10: GRU model summary

We can also develop a GRU model by wrapping tf.keras.layers.GRUCell  within tf.keras.layers.RNN. Please refer to the following code:

1. input_shape = (timesteps, input_dim)

2. inputs = tf.keras.Input(shape=input_shape, batch_size=batch_size)

3. gru_layer = tf.keras.layers.RNN(tf.keras.layers.GRUCell(units=64))(inputs)

4. dense_layer = tf.keras.layers.Dense(units=32)(gru_layer)

5. model = tf.keras.models.Model(inputs=inputs, outputs=dense_layer)

## [Bidirectional RNN](#toc.xhtml_zh100)

A standard RNN processes the sequence from left to right (or right to left), which means that it only considers the past (or future) context of each element in the sequence. However, in many cases, both the past and future contexts can be informative for making predictions. This is where bidirectional RNNs come in.

A bidirectional RNN^([6](#chap09.xhtml_footnote-031)) is a type of RNN that processes the input sequence in both directions, from beginning to end and from end to beginning. In other words, it has two hidden layers, one for processing the sequence in the forward direction and the other for processing it backward. The two hidden layers are typically connected to a shared output layer, which combines the information from both directions.

Bidirectional RNNs are useful in situations where the future context of a sequence element is important for predicting the current element. For example, in speech recognition, the current sound may depend on the preceding and following sounds. Similarly, in natural language processing, the meaning of a word may depend on the surrounding words.

The architecture of a bidirectional RNN is similar to that of a standard RNN, with the addition of a second hidden layer that processes the sequence in the opposite direction. The input is fed into the forward and backward hidden layers at each step, producing two outputs. The two sets of outputs are then concatenated or combined in some way to produce the final output.

The following figure shows a bidirectional RNN architecture:

![](images/Figure_9.11.png)

Figure 9.11: Bidirectional RNN

As we can see, the input sequence is fed into both the forward and backward hidden layers. The outputs of the forward and backward hidden layers (green arrows) are concatenated and fed into the sigmoid activation to generate the output at each timestep.

Bidirectional RNNs have been successfully used in various applications, such as speech recognition, natural language processing, and image captioning. Here are some examples:

*   Speech recognition: In speech recognition, bidirectional RNNs can capture the context from both the past and future frames of the speech signal, which can help improve the accuracy of the recognition.
*   Natural language processing (NLP): In NLP,  bidirectional RNNs can capture the context from both the preceding and following words in a sentence, which can help improve the accuracy of NLP tasks such as language modeling, machine translation, and sentiment analysis.
*   Image captioning: In image captioning, bidirectional RNNs can generate captions considering the preceding and following parts of the image.

For implementing a bidirectional RNN model, TensorFlow provides a layer called tf.keras.layers.Bidirectional. Similar to tf.keras.layers.RNN, the Bidirectional API, also works as a wrapper for other sequence layer instances. We need to set the layer argument of the Bidirectional wrapper class to one of the RNN layer instances, such as SimpleRNN, LSTM, and GRU. In a bidirectional RNN, two outputs from the forward and backward hidden layers are combined to produce the final output. In TensorFlow’s Bidirectional class, we can define how to combine these two outputs by setting the merge_mode argument. This value should be sum, mul, concat, ave, and None. If None is set, the two outputs are not combined and are returned as a list. In the Bidirectional class, we can also define a backward layer different from the forward layer. We must set the backward_layer  argument with one of the sequence layer instances. If this argument is not set, the layer instance provided as the forward layer will be considered by default as the backward layer. If the backward_layer argument is set, backward_layer and layer instances should have different values for the go_backwards argument. Please refer to the code below:

1. input_shape = (timesteps, input_dim)

2. inputs = tf.keras.Input(shape=input_shape, batch_size=batch_size)

3.  

4. bidirectional_layer = tf.keras.layers.Bidirectional(

5.   layer=tf.keras.layers.GRU(units=64, return_sequences=True),

6.   backward_layer=tf.keras.layers.LSTM(units=64, return_sequences=True, go_backwards=True))(inputs)

7.  

8. dense_layer = tf.keras.layers.Dense(units=1)(bidirectional_layer)

9. model = tf.keras.models.Model(inputs=inputs, outputs=dense_layer)

As shown in the code above, we defined a bidirectional layer. The forward layer is a GRU layer, and the backward layer is an LSTM layer. Please observe that the backward layer has the go_backwards argument set to True. The model summary is shown in the following figure:

![](images/Figure_9.12.png)

Figure 9.12: Bidirectional model summary

Bidirectional RNNs are a powerful extension of standard RNNs that can capture a sequence’s past and future context. If you are working with sequential data and want to take advantage of both the past and future context, bidirectional RNNs are worth exploring.

## [Language model and sequence generation](#toc.xhtml_zh101)

In NLP, language modeling predicts the probability distribution of the next word or characters given the previous words or characters in the sequence. By learning these probabilities, the model can generate coherent and contextually appropriate text. In essence, it learns the underlying grammar, semantics, and syntax of a language, enabling it to make intelligent predictions about the words that are likely to follow in a given context. Language models are widely used in various NLP tasks, such as autocomplete or predictive typing, search engine suggestion, speech recognition, machine translation, text summarization, dialog generation, etc.

The language models can be developed at the word level or character level. Depending upon the application area, the word or character is considered as the unit of text or tokens that the model reads and processes during its training and inference phases. The language model learns the probability distribution of all the available tokens, where each token is assigned a probability of occurrence given the previous tokens in the sequence. This probability distribution can be used to predict the next token in a sequence or generate new text sequences.

Sequence generation is the task of generating new sequences of text based on a language model. Given a starting sequence of words or characters (tokens), once a language model predicts the probability distribution of the next word or character, a word or character is sampled from that distribution and added to the sequence. This process can be repeated to generate a sequence of words or characters. The quality of sequence generation is measured by its ability to generate coherent, grammatically correct, and semantically meaningful text.

Language models can be developed using different types of neural network-based models, such as RNNs and transformers. These models can be trained on large text corpora to learn the probability distribution of words or characters.

In TensorFlow, we will build a language model to predict the next characters if a sequence of characters is provided. The generated characters will look like the original training text. First, we will import some important libraries required to build this application, as shown below:

1. import pathlib

2. import spacy

3. import numpy as np

4. import tensorflow as tf

5. from sklearn.model_selection import train_test_split

As learned in Chapter 8, Explore NLP for Advanced Text Analysis, we will use the same plaintext version of the book called Gulliver’s Travels, downloadable from Project Gutenberg’s website available at  https://www.gutenberg.org/files/65473/65473-0.txt. We will upload this file as a session file to the Google Colab notebook using the File icon on the left-hand pane. We will read this .txt file through spaCy and will tokenize it at the word level to get the unique words as shown in the following code:

1. nlp = spacy.load('en_core_web_sm')

2. input_file = "book.txt"

3. doc = nlp(pathlib.Path(input_file).read_text(encoding="utf-8"))

4.  

5. words = []

6. for token in doc:

7.   if token.is_alpha:

8. words.append(token.text.lower())

9.  

10. clean_text = " ".join(words)

As shown in the code above, we created a list called words  by extracting only the alphabetic words from the text and transforming them into lowercase. We joined the list of words to get the cleaned version of the input text in the variable clean_text.

We will keep a sequence length of 30 characters to generate the training data as input to predict the next character. You may change this value of 30 and experiment with other values, too. Refer to the following code:

1. SEQ_LENGTH = 30

2. char_sequences = list()

3.  

4. for j in range(len(clean_text) - SEQ_LENGTH):

5.   char_sequences.append(clean_text[j:j + SEQ_LENGTH + 1])

As shown in the code above, we applied a for  loop to extract all the sequences of 31 characters from the clean_text. Later, from each of these sequences, we will use the first 30 characters to predict the 31^(st) character. Starting from the 0^(th) character, we sliced the subsequent 30 characters at a time and appended that to the list, namely char_sequences. Some sample values of the list char_sequence are shown below:

![](images/Figure_9.13.png)

Figure 9.13: Character sequences

We then created a list of unique characters present in the text. We converted the clean_text  into a set and then to a list to get the list of unique characters. Then, we created two dictionaries to encode each character to its respective index in the list of unique characters. Another dictionary to decode a given index to its corresponding character value. The code is given below:

1. unique_chars = sorted(list(set(clean_text)))

2. char_to_idx = dict((c, i) for i, c in enumerate(unique_chars))

3. idx_to_char = dict((i, c) for i, c in enumerate(unique_chars))

4.  

5. encoded_sequence = list()

6. for seq in char_sequences:

7.   encoded_sequence.append([char_to_idx[char] for char in seq])

We understand that AI models can read only numerical values and not strings. Hence, we need to encode the characters. As shown in the code above, the first dictionary char_to_idx contains the unique characters as keys and their index in the list as values. The second dictionary,  idx_to_chars, contains data in the exact opposite way. We executed a for loop for getting each sequence of 31 characters present in the list called char_sequences. We then encoded each character to its corresponding index in the dictionary  char_to_idx. This list of indices is appended to another list called encoded_sequence.

We stored the value of the length of the char_to_idx dictionary in a variable called vocab_len. To generate the training data, we converted the encoded_sequence  into a NumPy array and split it into features and labels. The first 30 characters are considered features X, and the 31^(st) character is the target label to predict. Scikit-learn’s train_test_split()  function splits the data into training and test sets. Refer to the following code:

1. vocab_len = len(char_to_idx)

2. encoded_sequence = np.array(encoded_sequence)

3.  

4. X, y = encoded_sequence[:,:-1], encoded_sequence[:,-1]

5. X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.15)

We will now create the model. We will use an Embedding layer to map the character indices (integers) to a learned embedding. The first argument input_dim is the size of the vocabulary to use. The second argument, output_dim, is the dimension value of the dense embedding output, which is set to 50\. The third argument, input_length, is the length of the input sequences, which is 30 in our case. Refer to the following code:

1. model = tf.keras.models.Sequential()

2. model.add(tf.keras.layers.Embedding(vocab_len, 50, input_length=30, trainable=True))

3. model.add(tf.keras.layers.GRU(100, dropout=0.6))

4. model.add(tf.keras.layers.Dense(vocab, activation='softmax'))

The summary of the model is shown in the following figure:

![](images/Figure_9.14.png)

Figure 9.14: Model summary

We will then compile the model and fit the training data. We will use the sparse_categorical_crossentropy  loss and metric since, in our dataset, the labels are presented as it is and not in a one-hot coded format. Please refer to the following code:

1. model.compile(loss='sparse_categorical_crossentropy', metrics=['sparse_categorical_accuracy'], optimizer='adam')

2. model.fit(X_train, y_train, epochs=20, verbose=2, validation_data=(X_test, y_test))

| Tip: We should use GPU as Colab Runtime to train the model faster. Also, we can try to increase the number of epochs to get a better model. We can play with a different sequence model architecture, too. |

Once the model is trained, we will use it to predict a sequence of characters. We will provide a sequence of characters, and the model will predict a sequence of the next n characters. We will define a function called generate_sequence()  that will use the trained model to predict the next sequence of characters from a given text. As arguments, this function will accept the trained model, the char_to_idx and idx_to_char  dictionaries, input text or the input sequence of characters, and the number of next characters to predict. Refer to the following code:

1. def generate_sequence(model, char_to_idx, idx_to_char, input_seq, num_chars):

2.   for i in range(num_chars):

3. encoded = [char_to_idx[char] for char in input_seq]

4. encoded = tf.keras.utils.pad_sequences([encoded], maxlen=30)

5. pred = model.predict(encoded, verbose=0)

6. gen_char = idx_to_char[np.argmax(pred[0])]

7. input_seq = input_seq + gen_char

8.

9.   return input_seq

In the generate_sequence()  function, we executed a for  loop for the given num_chars  times to generate the next sequence of characters. For each character presented in the given input text input_seq, we used the char_to_idx  dictionary to encode the given input text. We then fed the encoded input to TensorFlow’s pad_sequences  function to make every input sequence a fixed 30 characters long. Next, we fed this length-adjusted input to the trained model. The predicted output pred  is an array of arrays where the 0^(th) element contains the prediction. Hence, we picked pred[0]  to get the result. We retrieved the index of the prediction array containing the maximum score using NumPy’s argmax function and used the idx_to_char  dictionary to decode the predicted character. We added the generated character gen_char to the given input text input_seq.

| Note: The pad_sequences function is available at tf.keras.util. It converts a given sequence to a fixed timestep sequence. This fixed timestep value can be set to the maxlen argument. Here, we defined the maxlen value as 30\. Hence, any input sequence with less than 30 characters will be zero-padded to make the length 30. Sequences with greater than 30 characters will be truncated at 30\. |

We can now call this generate_sequence()  function with the arguments as the trained model, decoding and encoding dictionaries, an input text, and the number of characters to generate. The output from the function is shown below in the following figure:

![](images/Figure_9.15.png)

Figure 9.15: Predicted output

As shown in the figure above, our input text has 29 characters. First, we tried to generate the next 8 characters by the model if this input text is given. Observe that the model generated “was” after “it” in the character sequence. Getting the past form of the verb is grammatically correct since the given input text is in the past tense. Next, we tried to generate the next 12 and 18 characters, respectively, and the generated sequence is meaningful and syntactically correct.

| Note: The final prediction of the model generated by the generate_sequence() function may differ in your case. |

Thus, we can develop a language model using the sequence models to generate text automatically.

## [Conclusion](#toc.xhtml_zh102)

This chapter teaches us the importance of different sequence models in handling sequence-type data. We learned the architecture and working principles of the RNN model, Bi-directional RNN model, long short-term memory model, and gated recurrent unit. The vanishing and exploding gradient are the vanilla RNN models’ limitations, which is why they are not good at remembering long sequences. These limitations can be overcome by LSTM and GRU models since they can decide how much to remember and forget from the long sequences. We also developed these model architectures using TensorFlow 2 and learned how to format the input data for these models.

We learned about language modeling, where a sequence model is trained with text data to capture the structure and patterns in natural language. This trained model is then used to predict the next possible sequences of words or characters if a text is given as input to the model.

The sequence models traveled a long path from the invention of LSTM in 1997 to the powerful LLMs such as ChatGPT in 2022\. Numerous research and technical developments have been made for building better-performing models. Today, LLMs such as Google’s Bard or OpenAI’s GPT-4 have billions of trainable parameters to mimic human-level text generation. These enormous models can now write computer programs, compose music, and even answer test questions.

In the next chapter, we will learn and build sequence models to perform text classification.

## [Points to remember](#toc.xhtml_zh103)

*   Sequence models are crucial in handling sequence data such as time series data, natural language text, audio, etc.
*   RNNs are a class of neural networks designed to process sequences of data by maintaining a hidden state that captures information from previous time steps. Vanilla RNNs are simple but suffer from vanishing gradient problems, and hence, we need more advanced models like LSTMs and GRUs.
*   The LSTM Model is a specialized RNN architecture designed to overcome the vanishing gradient problem and capture long-range dependencies in sequences. The GRU Model is an alternative to LSTMs, offering a simpler architecture while still addressing the vanishing gradient issue. Bidirectional RNNs, capable of processing sequences in both forward and backward directions, are useful for tasks that require context from past and future data points.
*   TensorFlow 2 provides a powerful platform for creating and training sequence models efficiently.
*   Language modeling performs automatic sequence generation, which is coherent and contextually relevant in different NLP applications.
*   Language modeling can be performed using the sequence model and used to predict the next sequence of characters.

## [References](#toc.xhtml_zh104)

*   Simple RNN in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/SimpleRNN
*   Simple RNN cell in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/SimpleRNNCell
*   LSTM in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/LSTM
*   LSTM cell in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/LSTMCell
*   GRU in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/GRU
*   GRU cell in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/GRUCell
*   RNN wrapper in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/RNN
*   Bidirectional wrapper in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/layers/Bidirectional
*   Pad sequences in TensorFlow: https://www.tensorflow.org/api_docs/python/tf/keras/utils/pad_sequences
*   The Unreasonable Effectiveness of Recurrent Neural Networks: http://karpathy.github.io/2015/05/21/rnn-effectiveness/
*   Understanding LSTM Networks:  http://colah.github.io/posts/2015-08-Understanding-LSTMs/

* * *

[1](#chap09.xhtml_footnote-036-backlink) Hochreiter, Sepp, and Jürgen Schmidhuber. “Long short-term memory.” Neural computation 9, no. 8 (1997): 1735-1780.

[2](#chap09.xhtml_footnote-035-backlink) Karpathy, Andrej, Justin Johnson, and Li Fei-Fei. “Visualizing and understanding recurrent networks.” arXiv preprint arXiv:1506.02078 (2015).

[3](#chap09.xhtml_footnote-034-backlink) Gers, Felix A., Nicol N. Schraudolph, and Jürgen Schmidhuber. “Learning precise timing with LSTM recurrent networks.” Journal of machine learning research 3, no. Aug (2002): 115-143.

[4](#chap09.xhtml_footnote-033-backlink) Cho, Kyunghyun, Bart Van Merriënboer, Dzmitry Bahdanau, and Yoshua Bengio. “On the properties of neural machine translation: Encoder-decoder approaches.” arXiv preprint arXiv:1409.1259 (2014).

[5](#chap09.xhtml_footnote-032-backlink) Chung, Junyoung, Caglar Gulcehre, KyungHyun Cho, and Yoshua Bengio. “Empirical evaluation of gated recurrent neural networks on sequence modeling.” arXiv preprint arXiv:1412.3555 (2014).

[6](#chap09.xhtml_footnote-031-backlink) Schuster, Mike, and Kuldip K. Paliwal. “Bidirectional recurrent neural networks.” IEEE transactions on Signal Processing 45, no. 11 (1997): 2673-2681.

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 10
Using Sequence Models for Automated Text Classification](#toc.xhtml_zc10)

## [Introduction](#toc.xhtml_zh105)

In today’s age of abundant data and an overwhelming amount of information, it has become essential for businesses and researchers to derive valuable insights from unstructured text data. This task is particularly challenging due to the sheer volume and complexity of textual information available. However, automated text classification, under the umbrella of Natural Language Processing (NLP), has emerged as a crucial technique for organizing, categorizing, and making sense of vast quantities of text. Significant advancements have been made in automating text classification by leveraging advanced sequence models like Recurrent Neural Networks (RNNs) and transformers. These models are designed to process text data sequentially, considering the context and relationships between words and phrases. RNNs capture sequential information by maintaining an internal memory of previously processed inputs. They can analyze the context of words and consider the order in which they appear, making them effective for tasks like sentiment analysis, document classification, etc.

On the other hand, transformers have gained significant attention in recent years due to their exceptional performance in various NLP tasks. Businesses and researchers can achieve remarkable results in automating text classification by employing these powerful sequence models. These models can learn patterns and extract meaningful features from unstructured text data, enabling them to categorize and organize vast amounts of textual information accurately. This automation saves time and effort and enables decision-makers to derive valuable insights from text data at scale, leading to improved decision-making, personalized experiences, and enhanced efficiency in various domains.

## [Structure](#toc.xhtml_zh106)

In this chapter, we will cover the following topics:

*   Introduction to text classification
*   Understanding data
*   Data cleaning and preprocessing
*   Build and train sequence models
*   Build and train a 1-dimensional CNN model

## [Objectives](#toc.xhtml_zh107)

In this chapter, we will learn about the text classification application in natural language processing. We will learn about the consumer complaint dataset and use that to classify the complaint texts to the target products. We will use the Python Pandas library for data manipulation, cleaning, and preprocessing. We will build different sequence model architectures, such as the Bi-directional RNN model, long short-term memory model, gated recurrent unit, etc., in TensorFlow 2 and apply them to classify texts. We will know about using pre-trained word embeddings from TensorFlow Hub in our models. We will also learn about the 1-dimensional Convolutional Neural Network (1D CNN) and its capability to handle sequence data. We will build a 1D CNN model for text classification, too.

## [Introduction to text classification](#toc.xhtml_zh108)

Text classification, or text categorization, involves assigning predefined categories or labels to a given piece of text based on its content and context. It enables us to analyze, sort, and process textual data in various applications, including sentiment analysis, spam filtering, topic modeling, and customer support routing.

NLP techniques provide the tools and methodologies to extract valuable information from textual data. These techniques enable computers to understand and interpret human language, making text classification feasible. By combining AI algorithms with NLP, we can build robust models that learn patterns and relationships within text data, allowing them to make accurate predictions.

Sequence models are a class of deep learning models that can capture the sequential nature of the text data, effectively modeling the dependencies between words or characters in a sentence. They excel at handling variable-length input and are particularly well-suited for tasks that involve language understanding and generation. RNNs are a class of neural networks specifically designed to process sequential data. They have a recurrent connection that allows information to be passed from one step to the next, enabling the model to retain contextual information. RNNs, such as Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU), have been widely adopted for text classification tasks. They can capture the temporal dependencies between words and make predictions based on the sequence.

To build an automated text classification pipeline using NLP and sequence models, we need to follow some essential steps:

1. Data preparation: Collect and preprocess the textual data, including tasks such as cleaning, tokenization, and normalization. Split the data into training and testing sets.

2. Feature extraction: Represent the text data in a numerical format that machine learning models can understand. Common techniques include count vectorization, Term Frequency-Inverse Document Frequency (TF-IDF), word embeddings (Word2Vec or GloVe), etc.

3. Model development: Design and train the sequence model for text classification. Choose an appropriate architecture (RNN and its variants) and fine-tune it on the training data. Optimize the model hyperparameters to achieve the best performance.

4. Evaluation: Assess the model’s performance using appropriate evaluation metrics such as accuracy, precision, recall, and F1-score. Use the test dataset to measure the model’s effectiveness.

In the next chapter, we will know how the Transformer-based sequence architectures have achieved state-of-the-art results in various NLP tasks, including text classification.

## [Understanding data](#toc.xhtml_zh109)

The Consumer Financial Protection Bureau (CFPB) complaint database is an online platform created by the U.S. government to collect and track consumer complaints about financial products and services. It serves as a central repository of consumer grievances, providing transparency and helping consumers make informed decisions.

Consumers can submit complaints through the CFPB website or by phone. They provide details about their issue, such as the financial product or service involved (Credit card, mortgage, student loan, etc.), the company name, and a problem description. Once a complaint is submitted, the CFPB forwards it to the appropriate company for a response. The company is given a deadline to respond, typically within 15 days. The company reviews the complaint and responds to the CFPB, indicating whether it will address the issue, offer a resolution, or dispute the complaint. The company’s response is shared with the consumer. Consumers can review and dispute the company’s response within a specific timeframe. They can provide additional information or clarify their concerns. The CFPB analyzes the complaint and any supporting evidence provided by both parties. If patterns of misconduct or potential violations of consumer financial laws are identified, the CFPB may initiate an investigation or take legal action. However, the CFPB’s primary role is to facilitate communication and resolution between consumers and companies.

All consumer complaints and their responses are anonymized and added to the publicly accessible CFPB complaint database. The database contains a wide range of information, including the type of complaint, company name, product name, date, and a summary of the issue. Personal identifying information is removed to protect consumer privacy.

The CFPB complaint database allows consumers to search and browse complaints to gain insights into companies’ track records and potential issues with specific financial products or services. Consumers can make more informed decisions based on others’ experiences. The CFPB utilizes the complaint database as a crucial tool for monitoring the financial industry, identifying trends, and prioritizing regulatory actions. It helps them understand consumer pain points and take appropriate measures to protect consumers’ interests. The CFPB complaint database is a public resource to promote transparency, accountability, and fair practices in the financial marketplace. It empowers consumers by providing a platform to voice their concerns and contributes to the CFPB’s mission of protecting consumers in the financial sector.

### [Downloading the dataset](#toc.xhtml_zs77)

We will use a subset of this CFPB consumer complaint database for developing a text classification application. We first need to download the dataset from the CFPB website hosted at  https://www.consumerfinance.gov/data-research/consumer-complaints/.

If we open the URL above, a Get data option is available on the webpage. We need to click on the Download complaint data link on the page as shown with the red box in the following figure:

![](images/Figure_10.1.png)

Figure 10.1:  CFPB website

The web page will show options to get the data. For downloading the data, there will be options to get the entire complaint dataset as a CSV or JSON file or to filter the dataset first. The entire complaint dataset is quite large, and we will work with a subset of the data. Hence, we will click on the Filter the full data set before you download option, as highlighted in the following figure:

![](images/Figure_10.2.png)

Figure 10.2: Getting data from  the CFPB website

Next, the filter options to get the subset of the data will appear. As of May 2023, more than 3.5 million complaints are available in the entire dataset. To get the subset of this data, we will first select data for the last six months from the Date range option on the left-hand panel, as highlighted in the following figure. There are 9 financial products in the dataset, and we will select only three of them: Debt collection, checking or savings accounts, and credit or prepaid cards. We need to check the checkboxes of the mentioned products and click on the Export data option. Refer to the following figure:

![](images/Figure_10.3.png)

Figure 10.3: Filtering data in  the  CFPB website

The export data tool gives the option to download the dataset either in CSV or in JSON format. Also, we need to select if we need the entire or filtered dataset. As shown in the figure, we must select the CSV format, filter dataset options, and click the Start export button. The dataset gets downloaded in a while. Refer to the following figure:

![](images/Figure_10.4.png)

Figure 10.4: Exporting the data

Once the filtered dataset is downloaded as a CSV  file, we can use it for building the text classification model. However, first, we will upload this CSV file to our Google Drive. Let us say the file is stored in a directory called data in our Google Drive. In our Google Colab notebook, we will mount our Google Drive, change the directory, and access this file as learned earlier in Chapter 2, Setting up AI Lab. Refer to the following code:

1. from google.colab import drive

2. drive.mount('/content/gdrive')

3.  

4. %cd /content/gdrive/MyDrive/data/

We will use a Python library called Pandas to read and manipulate the CSV file. We will briefly discuss the Pandas library and then return to using it with our dataset.

### [Data manipulation with Python Pandas](#toc.xhtml_zs78)

In the data analysis and manipulation world, Python Pandas is a powerful library that has become the go-to tool for data scientists, analysts, and researchers. Pandas provides an efficient and intuitive way to handle, clean, transform, and analyze structured data, making it an indispensable asset in the Python ecosystem.

Pandas introduce two primary data structures, Series and DataFrame, which form the backbone of data manipulation in the library. A Series is a one-dimensional labeled array capable of holding various data types, while a DataFrame is a two-dimensional tabular data structure with labeled axes (rows and columns). These flexible data structures allow for efficient data storage and manipulation, making complex data operations straightforward.

Pandas offers numerous functions to read data from various sources such as CSV, Excel, SQL databases, etc. We can load the data into a DataFrame and explore it with just a single line of code. Pandas provides extensive methods to summarize, filter, sort, and slice data, enabling us to gain valuable insights and a deeper understanding of the dataset.

Real-world datasets are often messy, containing missing values, inconsistent formats, and outliers. Pandas provides many tools to clean and pre-process data, including functions for handling missing values, removing duplicates, handling outliers, and transforming data types. With Pandas, we can efficiently clean the data and ensure its quality before analysis.

Pandas offer capabilities for transforming data. We can apply mathematical and statistical operations, compute new columns based on existing ones, reshape data, merge and join multiple datasets, and perform group-by operations for aggregating and summarizing data. These transformations empower us to reshape and restructure the data to meet application-specific analysis needs.

Pandas is built on top of the NumPy library, which provides efficient numerical operations in Python. This integration allows for seamless interoperability between Pandas and other scientific computing libraries. Moreover, Pandas integrates well with Scikit-learn, a popular machine-learning library, enabling us to pre-process and prepare data for machine-learning models.

Python Pandas has revolutionized the way we handle and analyze data. Its intuitive syntax, powerful data structures, and rich functions make it an essential tool. By leveraging the capabilities of Pandas, we can unlock valuable insights and make data-driven decisions.

In this project, we will use Pandas to read the CSV data and clean and manipulate the dataset for further analysis with the sequence models. We do not need to install Pandas as Google Colab comes with Pandas pre-installed explicitly.

## [Data cleaning and preprocessing](#toc.xhtml_zh110)

We already have the CSV file containing the CFPB complaints on our Google Drive. We also mounted the Google Drive to the Colab Notebook. Let us say the name of the CSV file is complaints.csv. Reading a CSV file in Pandas is quite straightforward. We need to import the Pandas library and use its read_csv()  function. This function takes the CSV file’s path as input and creates a Pandas DataFrame object from this file. Refer to the following code:

1. import pandas as pd

2. df = pd.read_csv("complaints.csv")

We know that a DataFrame object holds two-dimensional tabular data in it. In the above code, we created the DataFrame object called df. We can see a snippet of the data by using the head()  function of the DataFrame object as shown below:

![](images/Figure_10.5.png)

Figure 10.5: Pandas head() function

A DataFrame’s shape property returns a tuple of the number of rows and the number of columns, as shown in the following figure:

![](images/Figure_10.6.png)

Figure 10.6: DataFrame’s shape

We can see 76696 rows and 18 columns in the dataset. We do not need to work with all these 18 columns. We will choose only four columns called ‘Product’, ‘Issue’, ‘Sub-issue’, and ‘Consumer complaint narrative’ from the dataset. The column ‘Product’ contains the name of the financial product for which the complaint has been raised. The columns ‘Issue’ and ‘Sub-issue’ contain the type of issue and sub-issue the consumer identified while filing the complaint. ‘Consumer complaint narrative’ is the consumer-submitted description of the complaint. This text classification application aims to predict the target product from the given issue, sub-issue, and consumer complaint narrative.

In Pandas, we can get a subset of columns by passing the list of columns to keep. Refer to the following code:

1. df = df[['Product', 'Issue', 'Sub-issue', 'Consumer complaint narrative']]

Our DataFrame df contains only four columns but the same number of rows as before. As shown in the following figure, we can see a sample complaint text by selecting only the “Consumer complaint narrative” column from the DataFrame df. Refer to the following figure:

![](images/Figure_10.7.png)

Figure 10.7: Sample complaint text

In the figure above, the value 0 inside the square bracket means the “Consumer complaint narrative” value at the row having a 0^(th) index. Personal identifying information has been masked in the complaint text using the letter “x”.

We can check if the missing values are present in each column of the DataFrame by using the isna()  function. We will add the sum()  function after isna()  to get the column-wise total number of missing values, as shown in the following figure:

![](images/Figure_10.8.png)

Figure 10.8: Missing values in DataFrame

We can see that there are 43233 missing values present in the column called ‘Consumer complaint narrative’. We cannot perform any text analysis if the consumer complaint narrative is absent. Hence, we will remove these missing values from the data frame. We can use Pandas dropna() function for this purpose, as shown in the following code:

1. df = df.dropna()

We will combine the Issue, Sub-issue, and Consumer complaint narrative columns to create a new column called "Complaints", as shown in the following code:

1. df["Complaints"] = df["Issue"].map(str) + ". " + df["Sub-issue"].map(str) + ". " + df["Consumer complaint narrative"].map(str)

We can see that we concatenated the three columns like Python strings. Hence, we had to map each column’s values to the string type and then concatenate them, keeping a period and space between them. We can now drop these three columns, as shown in the following code:

1. df = df.drop(["Issue", "Sub-issue", "Consumer complaint narrative"], axis=1)

In the drop() function, the parameter axis decides whether to drop the given labels row-wise or column-wise. The value 1 signifies dropping the labels column-wise.

We can now start some basic cleaning of the complaint text. First, we will make the text lowercase using the  lower() function, as shown in the following figure:

![](images/Figure_10.9.png)

Figure 10.9: Making text lowercase

We need to keep only the alphabet and spaces in the complaint text for further analysis. Any other characters, such as punctuation, digits, numbers, etc., will be removed. There are also instances of personal information in the complaint text masked using the character “x”. Since these instances do not contain meaningful information, we will replace the consecutive “x” instances with empty strings. In Pandas, we can convert the column values to a string and use the replace() function. We can use regex for finding and replacing the characters from strings. Python regex, short for regular expressions, is a powerful tool for pattern matching and text manipulation. It allows us to search, match, and manipulate strings based on specific patterns. Refer to the code below:

1. df["Complaints"] = df["Complaints"].str.replace("[^a-z ]", " ", regex=True)

2. df["Complaints"] = df["Complaints"].str.replace("[x+]", " ", regex=True)

As shown in the code above, we converted the "Complaints" column to a string and used the replace() function. We provided 3 parameters to the replace() function. The first parameter is the string or the regex pattern to replace, and the second is the whitespace replacement string. The third parameter, regex,  is a Boolean variable determining if the first is a regular expression.

The first regex pattern in line 1 of the above code is "[^a-z ]". The square bracket specifies the set of characters to match. We listed the characters to be matched as a range inside the square bracket. Here, we specified to match text having only the lowercase characters from “a” to “z” and the whitespace. The caret character (“^”) complements the set. The presence of the caret character at the beginning of the set means we want to match and select all the characters except the lowercase a to z alphabets and whitespaces. Once selected, these characters are replaced with whitespace, mentioned as the second parameter. Thus, we keep only the lowercase alphabets and whitespaces in the complaint text. Recall we already converted all the characters to lowercase earlier.

The first regex pattern in line 1 of the above code is "[x+]". The plus “+” sign specifies the presence of the preceding character once or more times. Here, we want to replace the presence of the character “x” once or more in the text with the empty string.

We will also consider only the stemmed version of the words in the text. We will use NLTK’s Porter Stemmer for the same. Let us first import NLTK and download the necessary corpora as shown in the code below:

1. import nltk

2. nltk.download('stopwords')

3. nltk.download('punkt')

4.  

5. from nltk.stem import PorterStemmer

6. ps = PorterStemmer()

We need to define a function to get the stemmed version of each word. We will also keep a list of all the unique words available in our dataset. Refer to the following code:

1. all_words = []

2.  

3. def get_clean_text(text):

4. words = text.split()

5. if len(words)>10 and len(words)<=1000:

6. clean_word_list = [ps.stem(word.strip()) for word in words]

7. all_words.extend(clean_word_list)

8. return " ".join(clean_word_list)

9. else:

10. return None

As shown above, we defined the function get_clean_text()  that takes a text as input and splits it. After splitting, we get a list of words from the given text. With the if  block in line 5 above, we filtered the complaint text having more than 10 and less than equal to 1000 in it. Any text having less than 10 words does not contain much information, and having more than 1000 words is too long to analyze. If this condition is not made, the function returns a null value None. In line 6 above, we used a comprehension list. For each word present in the list of words, we first used the strip function to remove the leading and trailing white spaces. Then, we extracted the word stems using the Porter Stemmer. All the unique word stems are stored in a list called all_words to generate a vocabulary for our data set. After stitching them back, the function returns the clean words using the join() function.

Now, we can apply the function get_clean_text() to the DataFrame column called "Complaints" and get the clean text in another column called "clean_text"  as shown in the following code. This process may take some time to run:

1. df['clean_text'] = df['Complaints'].apply(get_clean_text)

Since the function get_clean_text() returns a null value if the number of words in a text is less than 10 or greater than 1000, we will get some null values in the "clean_text" column. Let us drop these null values from the data frame as shown in the following code:

1. df = df.dropna()

We will now process our target column "Product" in the DataFrame. The values in the "Product" column are just text values. There are only three possible values in this column, as shown in the figure below:

![](images/Figure_10.10.png)

Figure 10.10: Unique products

We need to convert these string values into numerical labels using LabelEncoder from the Scikit Learn library. We also need to split the entire dataset into train and test sets. Please refer to the following code:

1. from sklearn.preprocessing import LabelEncoder

2. from sklearn.model_selection import train_test_split

3.  

4. le = LabelEncoder()

5. df["target"] = le.fit_transform(df["Product"])

6.  

7. X_train, X_test, y_train, y_test = train_test_split(df["clean_text"], df["target"], test_size=0.3)

As shown in the code above, we created a LabelEncoder instance le  and used its fit_transform()  function to convert the "Product" column of the DataFrame df into integer-encoded labels. We also used the train_test_split() function to split the data set into train and test sets, and 30% of the data are kept in the test set.

| Note: For simplicity, we used only one split here to get the train and test data. Learners should ideally make another split on train data using the train_test_split() function to get a train set and validation set. During training, the validation set should be passed to the validation_data argument of the model’s fit() function, and the test set should solely be used for model evaluation. |

We can check the sample values of the "product" and "target" columns of the DataFrame df using the head() function, as shown in the following figure:

![](images/Figure_10.11.png)

Figure 10.11: Sample product and target values

As shown above, the text values in the  "Product" column are now encoded into integer labels in the "target" column. The value of a Checking or Savings account is encoded as 0, the Credit card or prepaid card value is encoded as 1, and the Debt collection value is encoded as 2.

Also, we will make a set of unique words or vocabulary of the dataset from the all_words list, as shown in the code below:

1. all_words = list(set(all_words))

We will import TensorFlow and convert our train and test sets into TensorFlow tensors. We will then create TensorFlow datasets from these two tensors with predefined batch sizes and AUTOTUNE. Refer to the following code:

1. X_train = tf.convert_to_tensor(X_train)

2. X_test = tf.convert_to_tensor(X_test)

3. BATCH_SIZE = 64

4.  

5. train_ds = tf.data.Dataset.from_tensor_slices((X_train, y_train)).batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)

6. test_ds = tf.data.Dataset.from_tensor_slices((X_test, y_test)).batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)

We will now define the model architecture to be trained with these datasets.

## [Build and train sequence models](#toc.xhtml_zh111)

We will create an encoder for vectorizing the text data using TensorFlow’s TextVectorization layer. We learned about the TextVectorization layer in Chapter 8, Explore NLP for Advanced Text Analysis. The training dataset will be passed to the encoder to learn or adapt the vocabulary from tokens using the adapt()  function. With the adapt() function, this layer analyzes the dataset and creates a vocabulary. Instead of using adapt(), we could also use the argument called vocabulary of the class TextVectorization()  and pass the all_words list to it. Refer to the following code:

1. VOCAB_SIZE = len(all_words)

2.  

3. encoder = tf.keras.layers.TextVectorization(

4. max_tokens=VOCAB_SIZE)

5.  

6. encoder.adapt(train_ds.map(lambda text, label: text))

| Tip: If the input text is not preprocessed, we can also do some preprocessing inside the TextVectorization() function. This function has an argument called standardize that can be used to standardize text by setting the value to “lower_and_strip_punctuation”. The value of the argument split can be set to whitespace or character to split the input text. |

Given an input text, the encoder layer converts each word into its corresponding index in the vocabulary list. If we print the vocabulary using the get_vocabulary()  function, we can get the list as shown in the following figure:

![](images/Figure_10.12.png)

Figure 10.12: Vocabulary from the encoder

As shown above, the encoder layer can now encode the word “the” to 3 since “the” is located at the third position in the learned vocabulary list. Let us define the model architecture for the text classification.

### [LSTM model](#toc.xhtml_zs79)

We can now define the model architecture where the encoder  will be the first layer to encode the strings into integer values. We learned about TensorFlow’s Embedding and LSTM layers in detail in Chapter 8, Explore NLP for Advanced Text Analysis, and in Chapter 9, Up and Running with Sequence Models, respectively. The encoder  layer will be followed by TensorFlow’s Embedding layer, which converts the encoded strings into learned word embeddings. We must set the argument mask_zero  to True during embedding to handle the variable sequence lengths. We will use an LSTM layer with 64 units, a Dense layer of 64 units, and a final Dense  layer of 3 units. Refer to the following code:

1. model = tf.keras.Sequential([

2. encoder,

3. tf.keras.layers.Embedding(

4. input_dim=len(encoder.get_vocabulary()),

5. output_dim=64,

6. mask_zero=True),

7. tf.keras.layers.LSTM(64),

8. tf.keras.layers.Dense(64, activation='relu'),

9. tf.keras.layers.Dense(3)

10. ])

11.  

12. model.compile(loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),

13. optimizer=tf.keras.optimizers.Adam(1e-4),

14. metrics=['sparse_categorical_accuracy'])

The final layer has three units since we have three target classes to identify from each input text. Once the model architecture is defined, we can compile it with SparseCategoricalCrossentropy  loss. Please observe that the model’s final layer does not contain a softmax layer to provide the probabilistic score. Hence, we need to set the from_logits  argument to True for the SparseCategoricalCrossentropy loss function. We can use an Adam optimizer for the training. Post that, we need to fit the training data to the model and let it run for some epochs, as shown in the following code:

1. history = model.fit(train_ds, epochs=50,

2. validation_data=test_ds,

3. validation_steps=30, verbose=2)

| Tip: For all the models to be developed, try applying hyperparameter optimization, regularization, dropout layers, etc., for better model training. Make sure to use a GPU runtime in the Colab notebook. |

We need to evaluate the model on the test dataset to get the loss and accuracy. Refer to the following figure:

![](images/Figure_10.13.png)

Figure 10.13: Evaluating LSTM model

### [Bidirectional GRU model](#toc.xhtml_zs80)

A bidirectional recurrent neural network incorporates information from both past and future timesteps while making predictions, enabling it to capture more comprehensive contextual information from the entire sequence. Bidirectional RNNs can learn dependencies that might not be apparent when using only a simple RNN that processes information in one direction. Let us build a Bidirectional GRU-based model as shown in the following code:

1. model = tf.keras.Sequential([

2. encoder,

3. tf.keras.layers.Embedding(

4. input_dim=len(encoder.get_vocabulary()),

5. output_dim=64,

6. mask_zero=True),

7. tf.keras.layers.Bidirectional(tf.keras.layers.GRU(64)),

8. tf.keras.layers.Dense(64, activation='relu'),

9. tf.keras.layers.Dense(3)

10. ])

11.  

12. model.compile(loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),

13. optimizer=tf.keras.optimizers.Adam(1e-4),

14. metrics=['sparse_categorical_accuracy'])

15.  

16. history = model.fit(train_ds, epochs=50,

17. validation_data=test_ds,

18. validation_steps=30, verbose=2)

The evaluation result on the test dataset is shown in the following figure:

![](images/Figure_10.14.png)

Figure 10.14: Evaluating Bidirectional GRU model

### [Using pre-trained word embeddings](#toc.xhtml_zs81)

Pre-trained word embeddings or vectors refer to word representations learned from a large corpus of text data using unsupervised techniques. The idea behind pre-trained embeddings is to learn word representations by considering the distributional properties of words in a large corpus such as Wikipedia, Twitter, or extensive collections of news articles. By leveraging pre-trained word embeddings, developers can benefit from the knowledge encoded in them without needing to train a language model from scratch on their specific task or dataset. This saves time, computational resources, and labeled data requirements.

We learned about TensorFlow Hub in Chapter 6, Train and Deploy Object Detection Models. TensorFlow Hub is a repository of pre-trained machine learning models or modules, including pre-trained word embeddings, which can be reused for various tasks. We can easily integrate these modules into our TensorFlow-based NLP projects to leverage the power of pre-trained embeddings without the need to train them from scratch.

The “nnlm” module in TensorFlow Hub is a pre-trained neural network-based language model trained on large text data. The Neural Network Language Model (NNLM) indicates that the module is based on a neural network architecture. This module is available in multiple languages. We can use the module called “nnlm-en-dim50” where “en” denotes that the model is trained on English text, and “dim50” represents the dimensionality of the word embeddings generated by the model, which is 50\. This module provides word embeddings, which are dense vector representations of words. These embeddings capture words’ semantic and syntactic properties, allowing the model to understand the relationships and meanings between different words.

To get the pre-trained modules from TensorFlow Hub, we need to use a library called tensorflow_hub. We do not need to install it explicitly, as Google Colab has this library preinstalled. We can wrap a pre-trained, saved module from TensorFlow  Hub as a Keras Layer using the hub API, as shown in the following code:

1. import tensorflow_hub as hub

2. embedding_url = "https://tfhub.dev/google/nnlm-en-dim50/2"

3. embedding_layer = hub.KerasLayer(embedding_url, input_shape=[], dtype=tf.string, trainable=True)

As shown in the code above, the  embedding_url  is a handle to load the "nnlm-en-dim50"  model. The input_shape  argument contains an empty list. It means the layer expects only an input tensor of shape [BATCH_SIZE]. Recall that we already defined BATCH_SIZE earlier as 64 while creating the TensorFlow datasets from train and test data. The argument dtype  is set to string, so the layer expects a string-type input. Unlike earlier scenarios, we are not using any TextVectorization() layer to encode the input text to integers. Hence, this embedding layer gets the string values directly.

For a given text, the embedding_layer generates a 50-dimensional vector. But we know that a layer of a sequence model (such as RNN, LSTM, GRU, etc.) expects a three-dimensional tensor with shape [BATCH_SIZE, Time Steps, Features]. So, we need to reshape the output of the embedding_layer into a three-dimensional tensor before we pass it as input to an RNN-type layer. TensorFlow provides the reshape function as a layer: the layer, namely tf.keras.layers.Reshape() can reshape inputs into the given shape. We will use this Reshape layer in our model architecture. Refer to the following code:

1. model = tf.keras.Sequential([

2. embedding_layer,

3. tf.keras.layers.Reshape((1, 50)),

4. tf.keras.layers.GRU(64),

5. tf.keras.layers.Dense(64, activation='relu'),

6. tf.keras.layers.Dense(3)

7. ])

As shown above, we reshaped each 50-dimensional vector into a shape of (1, 50), where 1 is the timestep, and 50 is the shape of the feature vector. The model is then compiled and trained like earlier. Refer to the following code:

1. model.compile(loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),

2. optimizer=tf.keras.optimizers.Adam(1e-4),

3. metrics=['sparse_categorical_accuracy'])

4.  

5. history = model.fit(train_ds, epochs=50,

6. validation_data=test_ds,

7. validation_steps=30, verbose=2)

The model’s evaluation of test data is shown in the following figure:

![](images/Figure_10.15.png)

Figure 10.15: Evaluating model with pre-trained embeddings

Next, we will learn about 1-dimensional CNNs and apply that to this text classification use case.

### [Using GloVe word embeddings](#toc.xhtml_zs82)

We learned about the GloVe embeddings in Chapter 8, Explore NLP for Advanced Text Analysis Introduction. We can use that embedding on the text before applying the text to any sequence layer.

As learned in Chapter 8, Explore NLP for Advanced Text Analysis, we first need to download the GloVe vector files from the Stanford server and unzip the zipped file. Refer to the following code:

1. !wget "http://nlp.stanford.edu/data/glove.6B.zip"

2. !unzip "glove.6B.zip"

We will use Gensim’s KeyedVectors to read the embedding file and create an embedding model, as shown in the following code:

1. from gensim.models import KeyedVectors

2.  

3. glove_input_file = "glove.6B.50d.txt"

4. embedding_model = KeyedVectors.load_word2vec_format(glove_input_file, no_header=True)

We used the glove.6B.50d.txt  file in the above code. Hence, for each word, we will get a 50-dimensional vector. We will use the TextVectorization() layer to encode the text strings. We will create a dictionary to map the words to their index in the encoder’s vocabulary. Refer to the following code:

1. VOCAB_SIZE = len(all_words)

2.  

3. encoder = tf.keras.layers.TextVectorization(max_tokens=VOCAB_SIZE)

4. encoder.adapt(train_ds.map(lambda text, label: text))

5.  

6. word_to_index = dict()

7. vocab = encoder.get_vocabulary()

8.  

9. for i in range(len(vocab)):

10. word_to_index[vocab[i]] = i

As shown in line 9 in the above code, we applied a for  loop to create the word_to_index  dictionary that maps each word of the encoder’s vocabulary to its positional index in the vocabulary.

Next, we will create an embedding matrix that holds the vectors of all the words in the vocabulary. The vectors are extracted from the GloVe embedding model. Refer to the following code:

1. import numpy as np

2.  

3. word_vector_dim = 50

4. embedding_matrix = np.zeros((len(vocab), word_vector_dim))

5.  

6. for key in word_to_index.keys():

7. if key in embedding_model:

8. word_emb_vector = embedding_model[key]

9. embedding_matrix[i] = word_emb_vector

10.  

As shown in the above code, we initialized the embedding matrix with all zeroes. Since we used the glove.6B.50d.txt file, the dimension of the word vectors is 50\. The matrix will store 50-dimensional vectors of all the words present in the vocabulary. If the words from the word_to_index dictionary are also present in the GloVe embedding_model then their vectors are extracted and set at the corresponding locations in the embedding_matrix.

Finally, we can pass this embedding matrix to the weights  argument of the Embedding layer, as shown in the following code:

1. model = tf.keras.Sequential([

2. encoder,

3. tf.keras.layers.Embedding(

4. input_dim=len(encoder.get_vocabulary()),

5. output_dim=50,

6. weights=[embedding_matrix],

7. trainable=False),

8. tf.keras.layers.LSTM(64)

9. tf.keras.layers.Dense(64, activation='relu'),

10. tf.keras.layers.Dense(3)

11. ])

Please observe that an argument, namely trainable, is used in the embedding layer in the above code. Its value is set to False to prevent the weights from being updated during training. The model can now be compiled and trained as earlier.

Please note the pre-trained embeddings generally contain the whole words. We may not find the embeddings for all the words if we use the stemmed version of the words. We need to modify the function get_clean_text()  and remove the stemming function. Instead, we can use lemmatization. Also, in the complaint text, there are lots of misspelled words. Unless we have a reliable spelling corrector in place, embeddings for many words will not be extracted, and that will affect the model’s learning.

## [Build and train a 1-dimensional CNN model](#toc.xhtml_zh112)

Text classification is one of the fundamental tasks in NLP, where the goal is to automatically assign predefined categories or labels to textual data. Among various approaches, 1-Dimensional Convolutional Neural Networks (1D CNNs) have emerged as a powerful tool for text classification. CNNs were initially popularized in computer vision. However, they have also been successfully adapted to process sequential data such as text. 1D convolutions, also known as temporal convolutions, operate on one-dimensional data, making them ideal for analyzing text sequences. The key idea behind 1D convolution is to slide a small window, known as the filter or kernel, across the input sequence to extract local patterns and capture important features.

We learned about 2-dimensional or 2D CNN in Chapter 5, Develop CNN-based Image Classifier Apps. 1D CNN and 2D CNN differ in terms of the type of input data they process and how convolutional operations are applied. In 1D CNNs, the convolution operation involves sliding a 1D filter or kernel across the input sequence in a single direction (usually horizontally) to extract local patterns and features. In 2D CNNs, the convolution operation involves sliding a 2D filter or kernel across the input image or grid in two directions (horizontally and vertically) to capture spatial patterns and features.

1D CNNs offer several advantages for text classification tasks:

*   Local feature extraction: By sliding the kernel over the input sequence, the convolution operation extracts local features, effectively capturing essential patterns within the text.
*   Parameter sharing: In 1D convolutions, the same filter is applied to different parts of the input sequence, allowing the network to learn shared parameters. This property significantly reduces the number of parameters compared to fully connected layers, making the model more efficient.
*   Hierarchical representation: Multiple convolutional layers can be stacked to capture increasingly abstract features. The lower layers focus on basic patterns, such as character or word-level features, while higher layers learn more complex representations.
*   Translation invariance: Convolutional layers provide a level of translation invariance, meaning that the network can recognize patterns regardless of their exact position in the input sequence. In text data, this translates to the ability to identify critical features regardless of their position in a sentence, which is valuable for understanding the semantics of the text.
*   Feature interaction: Convolutional layers enable the model to capture interactions between adjacent elements in the input sequence. In the text, this can be beneficial for tasks where the relationship between words or characters is essential, such as language modeling, text generation, and sequence-to-sequence tasks.
*   Integration with pooling: Pooling layers, such as max pooling or average pooling, can be applied after the convolutional layers to reduce the dimensionality of the extracted features while preserving the most relevant information.
*   Compatibility with pre-trained word embeddings: 1D CNNs can leverage pre-trained word embeddings, such as Word2Vec or GloVe, to initialize the network’s word representations. This initialization helps the model to generalize better and improve performance, especially when the available training data is limited.

The 1D CNNs have proven to be a valuable approach for text classification in NLP tasks. Their ability to capture local features, hierarchical representation, and compatibility with pre-trained word embeddings make them attractive. By leveraging deep learning techniques like 1D convolution, we can effectively process and classify textual data, opening doors to various applications, including sentiment analysis, document categorization, and spam detection. As NLP continues to evolve, integrating 1D CNNs in text classification pipelines holds great promise for enhanced accuracy and efficiency.

We will use 1D CNN in classifying CFRB complaint text classification. TensorFlow provides 1D CNN as the layer called tf.keras.layers.Conv1D. Similar to the 2D CNN layer, this layer also takes the number of filters, kernel size, activation function, padding, etc., as input arguments. A GlobalAveragePooling1D layer follows the 1D CNN layer. This layer performs the average pooling on each output from each filter. Refer to the following code:

1. model = tf.keras.Sequential([

2. encoder,

3. tf.keras.layers.Embedding(

4. input_dim=len(encoder.get_vocabulary()),

5. output_dim=64,

6. mask_zero=True),

7. tf.keras.layers.Conv1D(filters=64, kernel_size=5, activation='relu', padding='same'),

8. tf.keras.layers.GlobalAveragePooling1D(),

9. tf.keras.layers.Flatten(),

10. tf.keras.layers.Dense(64, activation='relu'),

11. tf.keras.layers.Dense(3)

12. ])

13.  

14. model.compile(loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),

15. optimizer=tf.keras.optimizers.Adam(1e-4),

16. metrics=['sparse_categorical_accuracy'])

17.  

18. history = model.fit(train_ds, epochs=10,

19. validation_data=test_ds,

20. validation_steps=30, verbose=2)

The model’s evaluation of test data is shown in the following figure:

![](images/Figure_10.16.png)

Figure 10.16: Evaluating 1-D CNN model

Thus, we can develop the text classification application using different sequence models and embeddings. Let us use a trained model with our data.

When we are satisfied with a model’s performance, we can also test that model with our data. We can write a complaint or comment about some product and pass that text to the model to predict the target class. We will avoid the preprocessing steps to keep things simple and directly pass clean text to the model. Refer to the following figure:

![](images/Figure_10.17.png)

Figure 10.17: Predicting using the model

As shown above, we converted our complaint text into a TensorFlow dataset and fed it to the model’s predict() function. The function output shows the highest confidence in class 1, followed by class 0 and class 2. If we consider the class with the highest confidence, we can see that the complaint was about a Credit or prepaid card product. Refer to Figure 10.11 for a sample mapping between the product name and target class.

## [Conclusion](#toc.xhtml_zh113)

This chapter teaches us about text classification applications. We learned about the consumer complaints dataset and classifying the product category from the complaint text. The real-life natural language texts are pretty noisy. We used the Pandas library to read the dataset into a DataFrame object and applied different data manipulation techniques. We cleaned and preprocessed the text inside the DataFrame. We developed different sequence model architectures using TensorFlow 2, trained them, and evaluated the test data for these models. We learned to use pre-trained word embeddings in our models to convert the text into vector form. We also learned about the 1-dimensional convolutional neural network architecture and how it can be used to handle sequence data. The modern state-of-the-art transformer models can vectorize texts not only at the word level but at the sentence level, too.

In the next chapter, we will learn about the attention and transformer models and their enormous capabilities in shaping the future of natural language processing.

## [Points to remember](#toc.xhtml_zh114)

*   Text classification is the process of automatically categorizing or labeling text data into predefined categories or classes.
*   The CFPB complaint data is a valuable dataset for text classification tasks related to consumer complaints in the financial industry.
*   Pandas is a powerful Python library for data manipulation, cleaning, and preprocessing.
*   We built sequence models such as LSTM and Bidirectional RNN for text classification.
*   We used pre-trained word embeddings from TensorFlow Hub to vectorize text and develop sequence models. Global Vectors for Word Representation (GloVe) embeddings are also a popular choice for word representations in text classification. These embeddings are often precomputed based on large corpora and can be directly applied to the text data.
*   CNNs are not limited to image data and can be applied to text classification tasks using 1-dimensional convolutions.
*   We developed a 1-dimensional convolutional neural network and applied it for text classification.

## [References](#toc.xhtml_zh115)

*   Consumer Finance Protection Bureau: https://www.consumerfinance.gov/
*   Pandas official website: https://pandas.pydata.org/
*   Scikit Learn Label Encoder: https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html
*   TensorFlow Hub:  https://www.tensorflow.org/hub
*   TensorFlow Hub Keras layer: https://www.tensorflow.org/hub/api_docs/python/hub/KerasLayer
*   TensorFlow 1D Convolution layer: https://www.tensorflow.org/api_docs/python/tf/keras/layers/Conv1D
*   TensorFlow 1D Global Max Pooling layer: https://www.tensorflow.org/api_docs/python/tf/keras/layers/GlobalMaxPooling1D

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 11
Create Attention and Transformer Models](#toc.xhtml_zc11)

## [Introduction](#toc.xhtml_zh116)

The space of AI has been rapidly changing in the last couple of years. Especially the arrival of Large Language Models (LLMs) has taken the public’s attention. ChatGPT is the talk of the town. Within just half a decade, Transformer-based models have revolutionized the field of Natural Language Processing (NLP). The Transformer model has been extended to handle written language and other types of information like images or sounds. Language models are widely applied in several NLP use cases, such as text summarization, text generation, sentiment analysis, virtual assistant, named entity recognition, speech recognition, image annotation, text-to-speech synthesis, machine translation, programming code generation, etc. The attention mechanism is the primary motivational element behind the development of transformer models. The transformer model’s ability to capture complex relationships, handle long-range dependencies, and its effectiveness in various NLP tasks have made it a significant breakthrough in deep learning and NLP. This chapter will delve into the workings of attention and transformer-based models, their significance, and their impact on NLP applications.

## [Structure](#toc.xhtml_zh117)

In this chapter, we will cover the following topics:

*   Attention in RNN
*   The transformer architecture
*   Bidirectional encoder representations from transformers
*   Implementing an attention layer
*   Implementing a transformer block
*   Generative pre-trained transformers

## [Objectives](#toc.xhtml_zh118)

This chapter will teach us about the groundbreaking attention mechanism and transformer architecture. We will build models with attention and transformer layers using the TensorFlow library and use them for text classification. We will also learn the advanced transformer architecture, such as BERT, GPT, etc., and use their pre-trained models through APIs.

## [Attention in RNN](#toc.xhtml_zh119)

In Chapter 9, Up and Running with Sequence Models, we learned about traditional RNN architectures. Traditional RNNs face challenges when dealing with long sequences or handling relevant information across different time steps. To overcome these limitations, attention mechanisms have emerged as a powerful tool in improving the performance of RNNs.

At its core, an attention mechanism enables a model to focus on specific parts of the input sequence when generating a relevant output. It allows the model to assign weights or importance to different parts of the input sequence, thereby selectively attending to the most relevant information. In other words, attention mechanisms allow the model to decide where to pay attention in the input sequence, emphasizing certain elements or time steps more.

The attention mechanism was mostly developed for machine translation, but later, it was extended to many other application areas. Bahdanau, Cho, and Bengio introduced an innovative approach^([1](#chap11.xhtml_footnote-030)) to machine translation using neural networks and attention mechanisms. Their work was later refined and enhanced by Luong et al. and many other researchers. The proposed model by Bahdanau et al. consisted of an encoder-decoder architecture, similar to existing sequence-to-sequence models, as we learned in Chapter 9, Up and Running with Sequence Models. The encoder, a bidirectional Recurrent Neural Network (RNN), processed the source sentence (input sequence) step by step and generated annotations that captured the contextual information of each word. In RNNs, the encoder can be a recurrent layer such as a Long Short-Term Memory (LSTM) or a Gated Recurrent Unit (GRU). The attention mechanism within the decoder calculated attention weights for each word in the source sentence based on its relevance to the current target word being generated. The decoder can also be an RNN layer. Please refer to the following figure directly taken from Bahdanau’s paper:

![](images/Figure_11.1.png)

Figure 11.1: The attention mechanism

The figure above shows that the encoder side is built using a bidirectional RNN. A regular RNN is used on the decoder side. The attention weights are used to create a context vector, which combines the source annotations with their respective weights.

The attention-based model outperformed traditional approaches, achieving significantly improved translation accuracy. The attention mechanism allowed models to handle longer sentences, capture complex dependencies, and generate more accurate translations by selectively attending to relevant parts of the source sentence. This work laid the foundation for subsequent advancements in attention-based models and significantly influenced the field of NLP.

## [The transformer architecture](#toc.xhtml_zh120)

In deep learning, a Transformer refers to a specific type of neural network architecture introduced in the paper “Attention is All You Need” by Vaswani et al.^([2](#chap11.xhtml_footnote-029)) in 2017\. Transformers have revolutionized the field of NLP and have been widely adopted for various tasks. The key innovation of transformers is the self-attention mechanism, which allows the model to weigh the importance of different words or tokens in a sequence when processing them. Unlike traditional RNNs or Convolutional Neural Networks (CNNs), transformers do not rely on sequential processing or fixed-size convolutional filters. Instead, they can process the entire input sequence in parallel, making them highly efficient and well-suited for parallel computing.

### [The query, key, and value vectors](#toc.xhtml_zs83)

Imagine how a simple search engine works. We put queries to search using the search engine. Search engine already has an index that contains different search terms and the corresponding web pages where these terms can be found. The terms present in the index are keys. Once the search query is received, the search engine compares the query terms with the index keys and decides how relevant each web page is and how much attention to give to each page. Then, we get the information (value) from the relevant web page to answer our query.

In a transformer model, we need to create a query vector, a key vector, and a value vector for each word in the input sequence or sentence. The query refers to the word we want to pay attention to. The key vectors encode the information about each element in the input sequence. They are the reference for computing the attention scores between queries and keys. Value vectors contain the actual information or content associated with each element in the input sequence. They are computed as the weighted sum during the attention operation.

### [Self-attention mechanism](#toc.xhtml_zs84)

Self-attention, also known as intra-attention or scaled dot-product attention, is widely used in transformer models to capture the relationships between different tokens in the input sequence. Let us consider an example sentence as given below:

“Books are our best friends.”

In this sentence, if we consider performing self-attention for this sentence, we need to start from the first word, “Books”. This word is now the query word, and all the five words in this sentence are keys. We evaluate the term “Books” against all the keys to determine how much emphasis (self-attention) to place on other components of the input text. This self-attention is calculated by taking the dot products of the query vector and the key vectors. The results of these dot products are then passed through a SoftMax function to make the attention scores (of all keys) normalized that sum to 1.

The value vectors are multiplied with these SoftMax scores to give weightage to the relevant words and squash irrelevant words. The most relevant words have higher weights. The sum of these weighted values is the attention score of the first word.

Self-attention computation for different words is parallelized in transformer, as each word’s attention scores can be computed independently of others.

### [Encoder and decoder](#toc.xhtml_zs85)

The transformer architecture consists of an encoder and a decoder. The encoder takes an input sequence, such as a sentence or a document, and processes it in parallel, creating a sequence of embeddings of the input sequence. The decoder then generates an output sequence based on the embeddings.

The encoder part contains a stack of identical encoder layers. Each encoder layer has two sub-layers. The first layer is a multi-head, self-attention mechanism, and the second layer is a regular, fully connected feed-forward neural network. The encoder also contains residual connections around each of the two sub-layers. Recall that in Chapter 4, Explore Designing CNN with TensorFlow, we learned about residual layers with skip connections in the ResNet model. Layer normalization is applied to the encoders to normalize the activations of neurons within a layer. It is similar to batch normalization but operates on a per-sample basis rather than per mini-batch.

The decoder part also contains a stack of identical decoder layers. Each decoder layer consists of both the self-attention and feed-forward sub-layers similar to the encoders and an additional third sub-layer to perform multi-head attention (cross-attention) over the output of the encoder stack. Similar to the encoder, decoder layers contain residual connections and layer normalization. Refer to the following figure from the original transformer paper “Attention is all you need.”:

![](images/Figure_11.2.png)

Figure 11.2: The Transformer architecture

As shown in the above figure, the encoder part consumes the positional embedding of the texts along with the embeddings. Positional encoding is a technique that provides the transformer with information about the relative positions of words or elements in a sequence. This helps the model understand that the meaning of a word or element can depend not only on its features but also on its position within the sequence.

### [Multi-headed attention](#toc.xhtml_zs86)

The multi-headed attention is one of the innovative mechanisms used in transformer architecture. The transformer employs randomly initialized, multiple sets of query, key, and value weight matrices. Each head captures different relationships between words. These heads can be computed concurrently, distributing the computational load across multiple processors or GPUs.

Please understand that the transformer model shown in Figure 11.2 above is a sequence-to-sequence or many-to-many architecture. It was intended for machine translation, where we generate a sequence (the translated sentence) in the target language from another sequence (input sentence) in the source language. However, there are several applications in NLP where we do not need to generate sequences. For example, sentiment analysis can be a binary classification task where we generate a single output from a given sequence (sentence). Text classification can be a multiclass classification, too, where we generate output for a given set of classes. In these kinds of tasks, we do not need the decoder part of the transformer model, but we can use the encoder part to get the embeddings of the input sentences with attention.

The applications of transformers in NLP have been divided into two directions. One is generative AI that applies the complete sequence-to-sequence architecture of the encoder-decoder style transformer model for machine translation, text generation, text summarization, question-answering, etc. Another is predictive modeling that applies only encoder-style Transformer models for text classification, etc.

## [Bidirectional encoder representations from transformers](#toc.xhtml_zh121)

Bidirectional Encoder Representations from Transformers (BERT)^([3](#chap11.xhtml_footnote-028)) has undoubtedly transformed the field of natural language processing, paving the way for sophisticated and accurate language understanding by machines like never before. BERT, developed by researchers at Google, is a language model based on the transformer architecture. Unlike traditional models that consider words in isolation or a fixed context window, BERT is designed to understand the meaning of words by considering the entire context of a sentence. By doing so, it can capture the subtle relationships and dependencies between words, leading to a more comprehensive understanding of language.

One of the key features of BERT is its bidirectional nature. It processes a sentence in both directions, from left to right and right to left, allowing it to capture the full context and dependencies of words. This bidirectional approach eliminates the limitations of traditional models that rely solely on previous or subsequent words to interpret the current word’s meaning. As a result, BERT can understand and generate text that is more contextually accurate and coherent.

BERT’s effectiveness stems from its pre-training and fine-tuning process. Initially, BERT is pre-trained on a large corpus of text data, such as books or Wikipedia articles. During pre-training, the model randomly masks some of the words from the input. It then tries to predict the original vocabulary ID of the masked words based on the context and understand the relationships between words. This unsupervised pre-training enables BERT to develop a strong foundation of language understanding. Hence, BERT is called a Masked Language Model (MLM). After pre-training, BERT is fine-tuned for specific NLP tasks. Fine-tuning involves training the model on a smaller dataset specific to the target task, such as sentiment analysis or question answering. By fine-tuning, BERT adapts its knowledge to the nuances and requirements of the task, making it highly versatile and effective for various applications. The pre-training and fine-tuning processes of BERT are shown in the following figure. This figure is directly taken from the original BERT paper:

![](images/Figure_11.3.png)

Figure 11.3: Pre-training and fine-tuning BERT

We can see that the same architectures are used for both pre-training and fine-tuning a BERT model.

## [Implementing an attention layer](#toc.xhtml_zh122)

In this section, we will build a model for the text classification task using an attention layer. We will build this model in TensorFlow 2 using the IMDB movie dataset^([4](#chap11.xhtml_footnote-027)). IMDB, or Internet Movie Database, is an online database that stores information related to movies, television shows, video games, etc. Different kinds of data related to the video assets are stored, such as plot summaries, cast, production crews, biographies, ratings, reviews, etc., related to the video assets. The IMDB large movie review dataset consists of 25000 training and 25000 test data. The data in these datasets are text reviews of movies and can be used for binary sentiment classification.

In TensorFlow, the IMDB dataset is available in the tf.keras.datasets.imdb module. This module provides the load_data()  function to load the datasets. The load_data()  function contains an argument called num_words  that sets the number of most frequent words to keep in the training and test datasets. We will keep the 5000 most frequent words in the datasets. Refer to the following code:

1. import tensorflow as tf

2.  

3. num_words_to_keep = 5000

4. (X_train, y_train), (X_test, y_test) = tf.keras.datasets.imdb.load_data(num_words=num_words_to_keep)

The target variables y_train  and y_test are binary variables having only two possible values, 0 and 1\. It stands for the sentiment values of the reviews as positive and negative.

Since the IMDB dataset contains the text data of movie reviews, there can be sentences or sequences of different lengths. We will use the tf.keras.utils.pad_sequences function to pad all the sequences to the same length. We will also define the maxlen  argument that sets the maximum length of all sequences. That means, in every review, there will be a fixed maxlen  number of words. Refer to the following code:

1. max_words = 500

2. X_train = tf.keras.utils.pad_sequences(X_train, maxlen=max_words)

3. X_test = tf.keras.utils.pad_sequences(X_test, maxlen=max_words)

We can now build a sequence model using an Attention layer. We will first use the Attention layer available as a TensorFlow layer at tf.keras.layers.Attention.

### [Using TensorFlow’s attention layer](#toc.xhtml_zs87)

The tf.keras.layers.Attention class performs dot-product or Luong-style attention. This layer takes a list of two inputs – a query tensor and a value tensor. An optional key tensor can also be provided, but if not given, it uses the value tensor as both key and value. Since the attention layer takes multiple inputs, we cannot use the sequential API for building the model. We will use the functional API in this case. Refer to the following code:

1. text_input = tf.keras.Input(shape=(None,))

2.  

3. text_embeddings = tf.keras.layers.Embedding(num_words_to_keep, 32, input_length=max_words)(text_input)

4.  

5. sequence_encoding = tf.keras.layers.Conv1D(filters=100, kernel_size=4, padding='same')(text_embeddings)

6.  

7. attention_sequence = tf.keras.layers.Attention(use_scale=True, dropout=0.6)([sequence_encoding, sequence_encoding])

8.  

9. query_encoding = tf.keras.layers.GlobalAveragePooling1D()(sequence_encoding)

10. query_value_attention = tf.keras.layers.GlobalAveragePooling1D()(attention_sequence)

11.  

12. concat_layer = tf.keras.layers.Concatenate()([query_encoding, query_value_attention])

13.  

14. outputs = tf.keras.layers.Dense(1)(concat_layer)

15.  

16. model = tf.keras.Model(inputs=text_input, outputs=outputs)

17.  

18. model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True), optimizer=tf.keras.optimizers.Adam(1e-4), metrics=['accuracy'])

19.  

20. model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=20, batch_size=128, verbose=2)

The above code snippet demonstrates constructing a neural network model using the attention layer. The first line creates an input layer for variable-length integer sequences. The shape=(None,) indicates that the sequences can have any length. Next, we applied a tf.keras.layers.Embedding  layer to the input sequences to map each integer value in the sequences to a dense vector representation. The num_words_to_keep specifies the vocabulary size, 32 is the dimensionality of the embedding vectors in output, and input_length=max_words indicates the maximum length of the input sequences.

We created a 1D convolutional layer with 100 filters and a kernel size of 4\. The padding='same' ensures that the convolution output has the same shape as the input. We passed the input text_embeddings through the defined convolutional layer, resulting in the sequence_encoding, representing the encoded sequence. Next, we applied the attention layer to the sequence_encoding to compute query-value attention. We put the sequence_encoding twice in a list as the query and value vectors and fed the list as input to the Attention layer. The attention mechanism assigns different weights to different parts of the input sequence, capturing important information. We set the argument use_scale  to True to enable scaling of attention weights and specified a dropout rate to mitigate overfitting.

We applied the global average pooling to sequence_encoding along the sequence axis. It computes the average value of each filter across the sequence length, resulting in query encoding. Similarly, we applied global average pooling to attention_sequence to obtain the query-value attention. We concatenated the query encoding and query-value attention, resulting in a layer for the subsequent feedforward neural network part. Since this is a binary classification problem, we applied a dense layer with a single unit to the concatenated layer to produce the final output of the model. Finally, we instantiated the model by specifying the inputs and outputs. We compiled the model and trained it with the IMDB data for binary classification.

| Note: Instead of 1D convolution, we could also use an RNN-type layer for encoding. For example, in the above code, we could replace the Conv1D layer in line #5 with the LSTM layer, as shown below:1. sequence_encoding = tf.keras.layers.LSTM(100, return_sequences=True)(text_embeddings) |

The summary of the model is shown below:

![](images/Figure_11.4.png)

Figure 11.4: Pre-summary of the attention model

| Note: The review texts in the IMDB dataset available in the tf.keras.datasets.imdb module are already pre-processed, and each review text is encoded as a list of word indexes (integers). Hence, we do not need to use any TextVectorization layer to encode the raw texts. |

The final evaluation of the model on test data is shown in the following figure:

![](images/Figure_11.5.png)

Figure 11.5: Evaluating the model

The model achieved 87.56% accuracy on test data.

### [Using a custom attention layer](#toc.xhtml_zs88)

Instead of using TensorFlow’s attention layer, we can create a custom attention layer, too. In TensorFlow, custom layers can be created by inheriting the tf.keras.layers.Layer class. In the __init__ method, we can define any parameters specific to our layer and call super().__init__()  to initialize the base Layer class. Next, we need to implement the build() method to define the trainable variables (weights) of the layer. We can use the  add_weight method with the desired shape and initializers to create and register the weights with the layer. We also need to implement the call() method to define the forward pass logic of the layer. This is where we specify how the layer processes the inputs and produces the desired output. Once we define a custom layer, we can use it in our neural network models by creating an instance of the layer and adding it to the model’s architecture. By creating custom layers, you can extend the functionality of TensorFlow and implement specialized layers or complex operations that are not available in the standard layer set. Refer to the following code where we defined a custom attention layer:

1. class Attention(tf.keras.layers.Layer):

2. def __init__(self, return_sequences=True):

3. self.return_sequences = return_sequences

4. super(Attention,self).__init__()

5.

6. def build(self, input_shape):

7. self.W=self.add_weight(shape=(input_shape[-1],1), initializer="normal")

8. self.b=self.add_weight(shape=(input_shape[1],1), initializer="zeros")

9. super(Attention,self).build(input_shape)

10.  

11. def call(self, x):

12. dot_prod = tf.keras.activations.tanh(tf.matmul(x,self.W)+self.b)

13. attention = tf.keras.activations.softmax(dot_prod, axis=1)

14. out_sequences = x*attention

15.  

16. if self.return_sequences:

17. return out_sequences

18.  

19. return tf.math.reduce_sum(out_sequences, axis=1)

In the above code, we created the custom attention layer by subclassing the tf.keras.layers.Layer class. It takes an optional argument return_sequences. The  super() function is used to initialize the base Layer  class. In the  build() method, we created two weight variables: a weight matrix W of shape (64, 1) initialized using a normal distribution and a bias vector b of shape (500, 1) initialized with zeros. In the main model, we are going to keep a bidirectional LSTM of 32 units as the encoder. We will have to feed the encoder’s output to the attention layer. Since it is a bidirectional LSTM, the number of dimensions of each hidden state (one for each word) becomes 2 * 32 = 64, which is the dimension of the weight matrix W here. This value can be extracted from the last dimension of the input_shape. Also, we will see that each sequence in the output of the Embedding layer will become a 500-dimensional vector since we define the input_length  argument of the Embedding class as 500\. This is the dimension of the bias vector here. This value can be extracted from the 1st dimension of the input_shape.

In the call() method, we first calculated the dot product of input x and weight matrix W and applied the tanh activation function. The result is passed through the SoftMax activation function to obtain the attention weights. These weights are then multiplied elementwise with the input x to obtain the attended sequences. If  return_sequences  is set to True, it returns the attended sequences. Otherwise, it sums up the attended sequences, resulting in a single vector representation.

We can now define the model architecture using this custom attention layer. Refer to the following code:

1. text_input = tf.keras.Input(shape=(max_words,))

2.  

3. x = tf.keras.layers.Embedding(num_words_to_keep, 32, input_length=max_words)(text_input)

4. x = tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(32, return_sequences=True))(x)

5. x = Attention(return_sequences=True)(x)

6. x = tf.keras.layers.LSTM(32)(x)

7. outputs = tf.keras.layers.Dense(1)(x)

8. model = tf.keras.Model(inputs=text_input, outputs=outputs)

9. model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True), optimizer=tf.keras.optimizers.Adam(1e-4), metrics=['accuracy'])

| Note: If return_sequence is set to False in the Attention layer, we do not need the following LSTM layer. In that case, we need to remove line #6 from the above code. |

The summary of the model is shown in the following figure:

![](images/Figure_11.6.png)

Figure 11.6: Summary of the model

We can fit the data and train the model now in the usual way, as shown in the following code:

1. model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=20, verbose=2)

## [Implementing a transformer block](#toc.xhtml_zh123)

As per the architecture of the transformer model, a basic implementation of the transformer encoder needs multi-head attention, layer normalization, and a fully connected feedforward neural network. The encoder takes the concatenation of the positional and token embeddings of the input text. The architecture of the transformer decoder is almost similar. For this IMDB movie review classification use case, we will implement a transformer encoder-based classification model using TensorFlow’s built-in transformer layer as well as a custom layer.

### [Using layers from TensorFlow official models](#toc.xhtml_zs89)

TensorFlow Model Garden is a repository of machine learning models and related resources built using TensorFlow. The TensorFlow Model Garden provides a wide range of models, including state-of-the-art models for tasks such as image classification, object detection, natural language processing, and more. The Model Garden also includes other resources such as data preprocessing scripts, evaluation tools, and training pipelines. These models are implemented using TensorFlow and are accompanied by code, pre-trained weights, and detailed documentation to facilitate their usage and understanding. The TensorFlow official models are part of Model Garden. It is a collection of models that use TensorFlow’s high-level APIs. TensorFlow provides Transformer layers as a part of TensorFlow official models NLP Libraries.

To use transformer layers, we need to explicitly install the tf-models-official library. It does not come with the Google Colab by default. Refer to the following code:

1. !pip3 install tf-models-official

Once the library is installed, we need to import it first:

1. import tensorflow_models as tfm

We will use TransformerEncoderBlock, available at tfm.nlp.layers, to build a transformer encoder for our model. Notice that we are solving a binary classification problem here, and we do not need the decoder part of the transformer.

Earlier, we set the maxlen argument of the pad_sequences function to max_words  where the value of max_words  is 500. Hence, in our input data, for every review, there will be a fixed 500 words. Here, in our Transformer-based model, we will set the shape of the Input layer as per the expected length, and that is (max_words,).

In Figure 11.2, we observed that the encoder part of the transformer accepts a concatenation of positional embedding and regular token embedding of the input data. The token embedding can be generated by using the tf.keras.layers.Embedding  layer. The input dimension of this layer is the size of the vocabulary or num_words_to_keep that we set earlier as 5000. The positional embedding can be generated using the tfm.nlp.layers.PositionEmbedding layer, where we need to pass the maximum size of the input sequence as an argument. In our case, it is the  max_words that we set as 500 earlier. Refer to the code below:

1. inputs = tf.keras.layers.Input(shape=(max_words,))

2. embedding = tf.keras.layers.Embedding(input_dim =num_words_to_keep, output_dim=32)(inputs)

3. position = tfm.nlp.layers.PositionEmbedding(max_words)(embedding)

4.  

5. x = tf.keras.layers.add([embedding, position])

6. x = tfm.nlp.layers.TransformerEncoderBlock(num_attention_heads=2, inner_dim=32, inner_activation="tanh")(x)

7. x = tf.keras.layers.GlobalAveragePooling1D()(x)

8. x = tf.keras.layers.Dropout(0.1)(x)

9. x = tf.keras.layers.Dense(32, activation="relu")(x)

10. x = tf.keras.layers.Dropout(0.1)(x)

11. outputs = tf.keras.layers.Dense(1)(x)

12. model = tf.keras.Model(inputs=inputs, outputs=outputs)

13.  

14. model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True),

15. optimizer=tf.keras.optimizers.Adam(1e-4),

16. metrics=['accuracy'])

17. model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=20, verbose=2)

As shown in the above code, we generated token embedding and positional embedding in lines # 2 and 3. Then, we concatenated these two embeddings using the tf.keras.layers.add layer. We passed this concatenated input to the TransformerEncoderBlock layer. The tfm.nlp.layers.TransformerEncoderBlock layer combines a tf.keras.layers.MultiHeadAttention layer with a two-layer feedforward network. We defined the num_attention_heads, inner_dim, and  inner_activation arguments for the TransformerEncoderBlock layer. The transformer block is followed by global average pooling to aggregate information from all the tokens in the sequence and obtain a fixed-length representation of the entire input sequence. The dropouts were applied to mitigate overfitting. We passed the encoded output to the Dense layers for the final binary classification. The model was compiled, and input data was fit for training in the usual ways.

### [Creating a custom transformer layer](#toc.xhtml_zs90)

Similar to the custom attention layer created earlier, we can also create a custom transformer layer using TensorFlow’s API. We will create a class called TransformerLayer by inheriting the tf.keras.layers.Layer class. In the __init__() method, we will define the instances of a MultiHeadAttention layer, a feedforward neural network using the Sequential API, and LayerNormalization. MultiHeadAttention and LayerNormalization are provided as layers in TensorFlow. Next, we need to implement the call() method to define the forward pass logic of the layer. Refer to the code below:

1. class TransformerLayer(tf.keras.layers.Layer):

2. def __init__(self, embed_size, num_heads, ff_units, rate=0.1):

3. super().__init__()

4. self.attention = tf.keras.layers.MultiHeadAttention(num_heads=num_heads, key_dim=embed_size, dropout=rate)

5.  

6. self.feedforward = tf.keras.Sequential()

7. self.feedforward.add(tf.keras.layers.Dense(ff_units, activation="relu"))

8. self.feedforward.add(tf.keras.layers.Dense(embed_size))

9.  

10. self.layernormalization_1 = tf.keras.layers.LayerNormalization(epsilon=1e-6)

11. self.layernormalization_2 = tf.keras.layers.LayerNormalization(epsilon=1e-6)

12.  

13. def call(self, inputs):

14. attn_output = self.attention(inputs, inputs)

15. ln_out = self.layernormalization_1(inputs + attn_output)

16. ff_output = self.feedforward(ln_out)

17. return self.layernormalization_2(ln_out + ff_output)

We need to provide the concatenation of the positional and token embeddings of the input text to the transformer. Either we can use TensorFlow’s built-in layers as earlier, or we can create a custom layer for getting the token and position embedding.

For the custom layer, we will use TensorFlow’s basic tf.keras.layers.Embedding layer to generate both the token and position embeddings. Refer to the following code:

1. class TokenAndPositionEmbedding(tf.keras.layers.Layer):

2. def __init__(self, max_seq_len, vocab_size, embedding_dim):

3. super().__init__()

4. self.max_seq_len = max_seq_len

5. self.token_embedding = tf.keras.layers.Embedding(input_dim=vocab_size, output_dim=embedding_dim)

6. self.position_embedding = tf.keras.layers.Embedding(input_dim=max_seq_len, output_dim=embedding_dim)

7.  

8. def call(self, x):

9. position_tensor = tf.range(start=0, limit=self.max_seq_len, delta=1)

10. position_tensor = self.position_embedding(position_tensor)

11. x = self.token_embedding(x)

12. return x + position_tensor

As shown in the above code, the __init__()  method accepts  max_seq_len  as an argument, which is nothing but the max_words  or maximum number of words in an input sentence already defined earlier. We also need to pass the vocab_size  or the total number of unique tokens or words kept in the input corpus and embedding_dim  or embedding dimension as arguments. The token_embedding is an instance of tf.keras.layers.Embedding where the input_dim parameter is set to vocab_size. Hence, this layer takes the sequence of tokens as input and maps each token to a dense vector representation of embedding_dim dimensions. The position_embedding is another instance of tf.keras.layers.Embedding, but here, we set the input_dim parameter to max_seq_len. The key idea is to assign a unique embedding vector to each position in the sequence. These embeddings are learned during training and can be thought of as encoding the relative distances between different positions. In the call()  method, position_embedding  takes as input the position indices ranging from 0 to (max_seq_len – 1) and maps each position index to a dense vector representation of embedding_dim dimensions. The token embeddings and position embeddings are added together using the “+” operator, combining the information about the token and its position in the sequence. The resulting tensor is returned as the output of the layer.

We can now use these two custom layers and create our model as shown in the following code:

1. embed_size = 32

2. num_heads = 2

3. ff_units = 32

4.  

5. inputs = tf.keras.layers.Input(shape=(max_words,))

6. embedding_layer = TokenAndPositionEmbedding(max_words, num_words_to_keep, embed_size)

7. x = embedding_layer(inputs)

8. transformer_layer = TransformerLayer(embed_size, num_heads, ff_units)

9. x = transformer_layer(x)

10. x = tf.keras.layers.GlobalAveragePooling1D()(x)

11. x = tf.keras.layers.Dropout(0.1)(x)

12. x = tf.keras.layers.Dense(20, activation="relu")(x)

13. x = tf.keras.layers.Dropout(0.1)(x)

14. outputs = tf.keras.layers.Dense(1)(x)

15.  

16. model = tf.keras.Model(inputs=inputs, outputs=outputs)

If we do not want to create a custom layer for token and positional embeddings, we can use the built-in layers along with the custom transformer layer. Refer to the following code:

1. embed_size = 32

2. num_heads = 2

3. ff_units = 32

4.  

5. inputs = tf.keras.layers.Input(shape=(max_words,))

6. embedding = tf.keras.layers.Embedding(num_words_to_keep, embed_size)(inputs)

7. position = tfm.nlp.layers.PositionEmbedding(max_words)(embedding)

8. x = tf.keras.layers.add([embedding, position])

9. transformer_layer = TransformerLayer(embed_size, num_heads, ff_units)

10. x = transformer_layer(x)

11. x = tf.keras.layers.GlobalAveragePooling1D()(x)

12. x = tf.keras.layers.Dropout(0.1)(x)

13. x = tf.keras.layers.Dense(20, activation="relu")(x)

14. x = tf.keras.layers.Dropout(0.1)(x)

15. outputs = tf.keras.layers.Dense(1)(x)

16.  

17. model = tf.keras.Model(inputs=inputs, outputs=outputs)

We can now compile the model and train with the input data in the usual ways, as shown in the following code:

1. model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True), optimizer=tf.keras.optimizers.Adam(1e-4), metrics=['accuracy'])

2. model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=20, verbose=2)

### [Using pre-trained transformers](#toc.xhtml_zs91)

We can build transformer models by using pre-trained BERT models. BERT models are generally pre-trained with large amounts of text data and can be fine-tuned for specific NLP tasks. Recall that we learned about pre-trained models in Chapter 5, Develop CNN-based Image Classifier Apps, and use them for transfer learning. We will perform something similar in solving an NLP task using the pre-trained BERT models from TensorFlow Hub.

TensorFlow Hub is a library and platform within the TensorFlow ecosystem that enables the sharing and reuse of pre-trained machine learning models. It provides a central repository where developers can discover and download a wide range of pre-trained models across various domains, such as computer vision, natural language processing, and more.

TensorFlow Hub allows users to easily incorporate these pre-trained models into their TensorFlow projects, saving time and computational resources that would otherwise be required to train models from scratch. These models are often trained on large datasets and have learned to extract useful features or make predictions on specific tasks.

With TensorFlow Hub, developers can access and utilize these pre-trained models with just a few lines of code, making it straightforward to leverage the expertise and knowledge embedded in these models. It simplifies the process of transfer learning, where a pre-trained model is used as a starting point for a new task, and allows developers to fine-tune the models or use them directly for inference.

In addition to providing access to pre-trained models, TensorFlow Hub also offers tools and utilities to facilitate model exploration, visualization, and comparison. It serves as a hub for the TensorFlow community to share and collaborate on model development and deployment. To learn more about the Hub, visit the website:

https://tfhub.dev/

The pre-trained models from TensorFlow Hub perform different operations defined in a library called TensorFlow text. Hence, we need to install this library first since it does not come default with Colab notebook. Refer to the following code:

1. !pip install tensorflow-text

We will use a Small BERT^([5](#chap11.xhtml_footnote-026)) model from TensorFlow Hub. This type of model contains a smaller number of layers, a smaller hidden size, and a smaller number of attention heads and is suitable for tasks having limited computational resources. These pre-trained models accept plain text input that is first pre-processed by a model. The pre-processed data is then fed to the actual BERT encoder.

The pre-trained BERT models are available at TensorFlow Hub and can be seen at:

https://tfhub.dev/google/collections/bert/1

We will use a Small BERT encoder having six layers and hidden vectors having a size of 128. This model is available at:

https://tfhub.dev/tensorflow/small_bert/bert_en_uncased_L-6_H-128_A-2/2

The corresponding pre-processor model is available at:

https://tfhub.dev/tensorflow/bert_en_uncased_preprocess/3

We need both to perform the text classification task.

Since pre-trained BERT models accept the raw text as input to the pre-processors, we will not use the tf.keras.datasets.imdb module as earlier. This module has the movie review data already in vectorized format. We will use the same IMDB dataset with reviews in the raw text in the tensorflow_datasets library. Let us import the necessary libraries as shown in the following code:

1. import tensorflow as tf

2. import tensorflow_datasets as tfds

3. import tensorflow_hub as hub

4. import tensorflow_text as text

We will load the IMDB reviews as a train and test dataset. Refer to the following code:

1. dataset = tfds.load('imdb_reviews', as_supervised=True)

2. train_dataset, test_dataset = dataset['train'], dataset['test']

Let us look into a sample of the input training data as shown in the following figure:

![](images/Figure_11.7.png)

Figure 11.7: Sample input data

As shown above, the dataset contains a text tensor and an integer value. This integer is the label of the text. Since the text shown in the figure above is a negative review, the label is 0\. For positive reviews, the labels are 1.

Let us now convert these datasets into TensorFlow dataset objects:

1. train_dataset = train_dataset.batch(64).prefetch(tf.data.AUTOTUNE)

2. test_dataset = test_dataset.batch(64).prefetch(tf.data.AUTOTUNE)

As shown in the above code, we created batches of data, where each batch contains 64 examples. We also added a data prefetching step to the dataset pipeline. The tf.data.AUTOTUNE  value lets TensorFlow dynamically determine the optimal number of elements to prefetch based on available resources and the current execution context. Prefetching allows the model to overlap the pre-processing and training steps.

We can now set the URLs of the pre-processor and BERT encoder models to two variables. These two models will be downloaded from these given URLs. Refer to the following code:

1. bert_preprocessor = ("https://tfhub.dev/tensorflow/bert_en_uncased_preprocess/3")

2. bert_encoder = ("https://tfhub.dev/tensorflow/small_bert/bert_en_uncased_L-6_H-128_A-2/2")

We can use the  KerasLayer class provided by TensorFlow to use pre-trained models from TensorFlow Hub. Using KerasLayer, we can easily wrap a callable object and integrate it into our TensorFlow models. Refer to the following code:

1. preprocessor = hub.KerasLayer(bert_preprocessor)

As shown above, we created a pre-processor layer for the BERT encoder using the KerasLayer class. We may pass a sample text to this pre-processor layer and check its output. Refer to the following figure:

![](images/Figure_11.8.png)

Figure 11.8: Pre-processor output data

As shown in the figure above, the pre-processor layer returned a dictionary of three items – input_word_ids, input_mask, and input_type_ids. The pre-processed text can now be fed to the BERT encoder. Refer to the following code:

1. preprocessed_text = preprocessor(sample_text)

2. bert_model = hub.KerasLayer(bert_encoder)

3. bert_model(preprocessed_text)

As shown above, we created a layer for the BERT encoder and passed the pre-processed text to it. From the output of the bert_encoder  we will take the pooled_output array for further model building. It represents each input sequence.

Let us now develop the end-to-end model architecture as shown in the following code:

1. text_input = tf.keras.layers.Input(shape=(), dtype=tf.string)

2. preprocessor = hub.KerasLayer(bert_preprocessor)

3. preprocessed_text = preprocessor(text_input)

4. encoder = hub.KerasLayer(bert_encoder, trainable=True)

5. encoded_data = encoder(preprocessed_text)["pooled_output"]

6. x = tf.keras.layers.Dropout(rate=0.2)(encoded_data)

7. outputs = tf.keras.layers.Dense(1)(x)

8. model = tf.keras.Model(inputs=text_input, outputs=outputs)

9. model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True), optimizer=tf.keras.optimizers.Adam(1e-4), metrics=['accuracy'])

10. model.fit(train_dataset, validation_data=test_dataset, epochs=20, verbose=2)

We can see in the above code that we fed the raw text to the pre-processor layer. We passed the pre-processed text to the BERT encoder. In line #5, we selected the pooled_output  from the encoder’s output and fed that to the further feedforward neural network.

Once the model’s training is finished, we can pass a raw text review to the model and get a positive or negative score per its sentiment. Refer to the following figure:

![](images/Figure_11.9.png)

Figure 11.9: Model evaluation

As shown above, the model predicts a negative decimal value (-3.8075325) as the sentiment score of the given sentence. Hence, we conclude that the given sentence contains a negative review. For positive reviews, the score is supposed to be positive decimal numbers.

## [Generative pre-trained transformers](#toc.xhtml_zh124)

In the vast realm of artificial intelligence and natural language processing, Generative pre-trained transformers (GPT) is a pioneering milestone that marked the beginning of a language revolution. Developed by OpenAI, GPT emerged as a ground-breaking language model, captivating the world with its ability to generate coherent and contextually relevant text. Unlike BERT, GPT models are unidirectional and utilize a decoding technique called “autoregression.” Autoregressive models generate text one token at a time by conditioning their predictions on the previously generated tokens. Autoregressive decoding allows the model to capture long-range dependencies and generate coherent and contextually relevant responses. GPT is at the core of today’s most powerful LLMs, such as ChatGPT^([6](#chap11.xhtml_footnote-025)).

The year was 2018 when GPT-1^([7](#chap11.xhtml_footnote-024)) first graced the world stage. Its creators set out to create a model that could comprehend and generate human-like text through pre-training and fine-tuning techniques. The pre-training is an unsupervised task with the language modeling objective. It involves exposing the model to a vast amount of internet text, allowing it to learn the patterns, grammar, and semantics of the human language. The model used is a multi-layer transformer decoder having a multi-headed self-attention operation over the input context vectors and position-wise feedforward layers. The fine-tuning technique is a supervised task with labeled datasets.

GPT-1 paved the way for subsequent iterations, including GPT-2, GPT-3, and GPT-4, which built upon its foundation and pushed the boundaries of language generation even further. Researchers have shown that LLMs are capable of zero-shot and few-shot learning. Zero-shot learning and few-shot learning are techniques that address the problem of learning from limited or no labeled data. These techniques enable AI models to generalize and predict new classes or concepts, expanding their applicability in real-world situations.

GPT-2^([8](#chap11.xhtml_footnote-023)) was developed first in 2019. It is also based on transformer decoder architecture with 48 layers, trained on 40 GB of internet data. GPT-2 model boasts an impressive 1.5 billion parameters, enabling it to handle a wide range of language-related tasks with improved performance and fluency. The larger model size allows for a more detailed representation of language and a better capture of complex relationships within the text. Similar to its predecessor, GPT-2 undergoes a two-step process: pre-training and fine-tuning.

GPT-3^([9](#chap11.xhtml_footnote-022)) is a highly complex, large-scale language model comprising 175 billion parameters. It is trained on massive text data from diverse resources focusing on zero-shot, one-shot, and few-shot learning approaches. OpenAI released different base models of the GPT-3 series, such as davinci, curie, ada, babbage, etc. OpenAI also released a more powerful model series called GPT-3.5^([10](#chap11.xhtml_footnote-021)). There are models, such as text-davinci-002, text-davinci-003, etc., in the GPT-3.5 series called InstructGPT^([11](#chap11.xhtml_footnote-020)) models. InstructGPT models are built from a pre-trained GPT-3 base model (For example, a code-davinci-002 model) and fine-tuned using a mechanism called Reinforcement Learning from Human Feedback (RLHF) on prompt-response pairs generated. Humans rank model outputs to train a reward model. This reward model updates the pre-trained GPT-3 model using reinforcement learning via proximal policy optimization. InstructGPT models showed improvements in generating truthful, unbiased, and non-toxic content than their predecessors.

GPT-4^([12](#chap11.xhtml_footnote-019)) is the latest release from OpenAI, a large-scale, multimodal model. It exhibits human-level performance in several academic and professional benchmarks, including passing the Uniform Bar Exam.

| Note: GPT-2 onwards, OpenAI did not open-source the code or the model of the GPT series, stating their concerns about malicious applications of the technology in their official announcement^([13](#chap11.xhtml_footnote-018)). Many open-source alternatives of GPT have been proposed, such as OPT^([14](#chap11.xhtml_footnote-017)) by Meta, BLOOM^([15](#chap11.xhtml_footnote-016)), etc. |

It is important to note that the training process of LLMs requires significant computational resources, including specialized hardware such as Graphics Processing Units (GPUs) or Tensor Processing Units (TPUs), as well as large-scale distributed systems for parallel training. Hence, it is often beneficial to use a pre-trained LLM directly in our use case or fine-tune it for the specific task.

### [Using GPT models from Hugging Face](#toc.xhtml_zs92)

In Chapter 7, Create a Text and Image Reader, we learned about Hugging Face and its pre-trained transformer models. Hugging Face has developed several tools and frameworks for NLP, including Transformers, Tokenizers, Datasets, and more.  We will use pre-trained GPT models provided by Hugging Face for inference.

As learned in Chapter 7, Create a Text and Image Reader, we need to first install the transformers library provided by Hugging Face. Refer to the following code:

1. !pip install transformers

The transformers library provides the pipeline class, a wrapper for several tasks. It is a simple API used for inference. Transformers library provides several pre-trained state-of-the-art models available in Hugging Face’s model repository or Hub for inferencing. For NLP-related tasks, transformers can perform text classification, POS tagging, Named Entity Recognition (NER), question answering, text summarization, translation, language modeling, etc.

Using the pipeline API is quite straightforward. We need to define the type of task to be performed or, the model to be used, or both. Refer to the following figure, where we defined the language modeling task as ‘text-generation’ and used the GPT-2 model:

![](images/Figure_11.10.png)

Figure 11.10: Text generation by GPT-2

As shown in the figure above, the pipeline used the GPT-2 model and generated five possible sequences for the given input_text. We may generate longer sequences by setting a higher value to the max_length argument. Let us check the output for the same input_text  using the GPT-1 model. Refer to the following figure:

![](images/Figure_11.11.png)

Figure 11.11: Text generation by GPT-1

We may compare and see that the quality of the text generated by the GPT-2 model is better.

We can give multiple inputs to the model, too. Let us use multiple inputs for the sentiment analysis task. Refer to the following figure:

![](images/Figure_11.12.png)

Figure 11.12: Text classification with multiple inputs

As shown in the figure above, we defined the task as text classification. The pipeline downloaded a default model distilbert-base-uncased-finetuned-sst-2-english for the classification task. When a model is used for the first time, the model and associated files are downloaded by pipeline. We provided three sentences as input to the text classifier pipeline. The texts were classified as positive and negative, and the corresponding scores were given.

### [Using GPT models from OpenAI](#toc.xhtml_zs93)

OpenAI has not open-sourced its GPT models but exposed access to the GPT series through APIs. We can build several AI applications using OpenAI’s GPT models as a backend service. We will briefly discuss how to access OpenAI’s GPT models.

We need to first install the OpenAI Python library to use the GPT models. Refer to the following code:

1. !pip install openai

To use OpenAI’s APIs, we need to create an account and get a key for authentication. We will go to https://platform.openai.com/account/api-keys and sign up to create a new account using our email ID or log in if we are existing users. Once we log in, we can see an option to create a new secret key. Once the secret key is created, we must save it somewhere safe and accessible. The secret key generally starts with sk-. For security reasons, we cannot view the key again through our OpenAI account. If we lose this secret key, we must generate a new one.

We must import the openai  library and set the secret key to the api_key. Next, we can call the model with a given prompt and get the answer in the API response. Refer to the following figure:

![](images/Figure_11.13.png)

Figure 11.13: Using OpenAI GPT

As shown in the figure above, we used the text-davinci-003 model, a type of InstructGPT model belonging to the GPT-3.5 series. In the given prompt, we asked the GPT model to summarize a paragraph. The paragraph is taken from the Wikipedia page on “Climate change,” available at:

https://en.wikipedia.org/wiki/Climate_change

The temperature argument can be set between 0 and 2\. Higher values make the output more random, while lower values make it more focused and deterministic.

In the context of a language model like GPT, a “prompt” refers to the initial input or instruction provided to the model to generate a response. The prompt can be a single sentence, a paragraph, or even a longer piece of text that sets the context or specifies the desired task. The prompt serves as a guide for the language model to generate coherent and relevant text in response to the given input.

## [Conclusion](#toc.xhtml_zh125)

This chapter covers a vast area of state-of-the-art techniques used in natural language processing. We learned about the attention mechanism and how it evolved into the transformer architecture. We learned the nitty-gritty of the transformer architecture and its encoding and decoding techniques. The transformer architecture is a phenomenal advancement in NLP and AI. Its introduction has transformed the field and opened new possibilities for various language-related tasks. With its self-attention mechanism and parallelizable computations, the transformer architecture has significantly improved the efficiency and effectiveness of processing sequential data, making it a cornerstone in the development of state-of-the-art language models. We used different libraries in the TensorFlow ecosystem to build the attention layer and Transformer block. We also learned about transformer-based large language models such as BERT and GPT. The GPT architecture has revolutionized the way we approach and understand NLP, paving the way for advancements in a wide range of applications and domains.

The research on LLMs or Generative AI, in general, is going on at an unprecedented speed. The resource-rich tech giants are frequently coming up with new LLMs capable of doing generic or customized tasks. In the last few years, there has been a meteoric appearance of several foundation models^([16](#chap11.xhtml_footnote-015)) of the transformer family. This field is so dynamic that one should put good time and effort into remaining updated with the latest releases of the LLMs, their architecture, and their capabilities. However, it is a valuable investment of time and effort that keeps us at the forefront of NLP advancements and positions us for success in the field.

In the next chapter, we will learn about combining image and text analysis and generating image captions using transformers.

## [Points to remember](#toc.xhtml_zh126)

*   Attention mechanisms allow sequence models to focus on specific parts of the input sequence, improving their ability to capture long-range dependencies.
*   The transformer architecture revolutionized NLP by introducing a parallelizable, scalable, and highly effective architecture for sequence-to-sequence tasks. It uses self-attention mechanisms to weigh the importance of different input elements.
*   BERT is a pre-trained transformer-based model that has significantly improved the performance of various NLP tasks. It is a type of MLM.
*   We developed sequence models with the attention layer and Transformer block using both built-in layers and TensorFlow’s custom layer API.
*   GPT models are pre-trained transformers known for their text-generation capabilities. GPT is a type of Autoregressive Language model that generates text one token at a time by conditioning the predictions on the previously generated tokens.
*   We learned to use pre-trained LLMs through APIs.

## [References](#toc.xhtml_zh127)

*   An illustrated guide to the Attention mechanism: https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/
*   An illustrated guide to Transformers: http://jalammar.github.io/illustrated-Transformer/
*   TensorFlow Attention layer: https://www.tensorflow.org/api_docs/python/tf/keras/layers/Attention
*   TensorFlow Multi-Head Attention layer: https://www.tensorflow.org/api_docs/python/tf/keras/layers/MultiHeadAttention
*   TensorFlow base layer: https://www.tensorflow.org/api_docs/python/tf/keras/layers/Layer
*   TensorFlow Model Garden: https://github.com/tensorflow/models
*   TensorFlow Official Models: https://github.com/tensorflow/models/tree/master/official
*   Code and model for GPT-1: https://github.com/openai/finetune-transformer-lm
*   Code and model for a smaller version of GPT-2: https://github.com/openai/gpt-2
*   Hugging Face Transformers: https://huggingface.co/docs/transformers/index
*   A curated list of practical guide resources of LLMs: https://github.com/Mooler0410/LLMsPracticalGuide
*   Weng, Lilian. (Jan 2023). The transformer family version 2.0\. Lil’Log. https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/.
*   The Illustrated GPT-2 (Visualizing Transformer Language Models): https://jalammar.github.io/illustrated-gpt2/
*   How GPT3 Works - Visualizations and Animations: https://jalammar.github.io/how-gpt3-works-visualizations-animations/
*   OpenAI platform, documentation, API reference, examples, etc.: https://platform.openai.com/

* * *

[1](#chap11.xhtml_footnote-030-backlink) Dzmitry Bahdanau, Kyunghyun Cho, and Yoshua Bengio. “Neural machine translation by jointly learning to align and translate.” arXiv preprint arXiv:1409.0473 (2014).

[2](#chap11.xhtml_footnote-029-backlink) Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin. “Attention is all you need.” Advances in neural information processing systems 30 (2017).

[3](#chap11.xhtml_footnote-028-backlink) Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova. “Bert: Pre-training of deep bidirectional Transformers for language understanding.” arXiv preprint arXiv:1810.04805 (2018).

[4](#chap11.xhtml_footnote-027-backlink) Andrew L. Maas, Raymond E. Daly, Peter T. Pham, Dan Huang, Andrew Y. Ng, and Christopher Potts. (2011). Learning Word Vectors for Sentiment Analysis. The 49th Annual Meeting of the Association for Computational Linguistics (ACL 2011).

[5](#chap11.xhtml_footnote-026-backlink) Iulia Turc, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova. “Well-read students learn better: On the importance of pre-training compact models.” arXiv preprint arXiv:1908.08962 (2019).

[6](#chap11.xhtml_footnote-025-backlink) https://openai.com/blog/chatgpt

[7](#chap11.xhtml_footnote-024-backlink) Alec Radford, Karthik Narasimhan, Tim Salimans, and Ilya Sutskever. “Improving language understanding by generative pre-training.” (2018).

[8](#chap11.xhtml_footnote-023-backlink) Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, and Ilya Sutskever. “Language models are unsupervised multitask learners.” OpenAI blog 1, no. 8 (2019): 9.

[9](#chap11.xhtml_footnote-022-backlink) Tom Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared D. Kaplan, Prafulla Dhariwal, Arvind Neelakantan, et al. “Language models are few-shot learners.” Advances in neural information processing systems 33 (2020): 1877-1901.

[10](#chap11.xhtml_footnote-021-backlink) https://platform.openai.com/docs/models/gpt-3-5

[11](#chap11.xhtml_footnote-020-backlink) Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, Pamela Mishkin, Chong Zhang et al. “Training language models to follow instructions with human feedback.” Advances in Neural Information Processing Systems 35 (2022): 27730-27744.

[12](#chap11.xhtml_footnote-019-backlink) GPT-4 Technical Report: https://arxiv.org/abs/2303.08774

[13](#chap11.xhtml_footnote-018-backlink) https://openai.com/research/better-language-models

[14](#chap11.xhtml_footnote-017-backlink) Susan Zhang, Stephen Roller, Naman Goyal, Mikel Artetxe, Moya Chen, Shuohui Chen, Christopher Dewan et al. “Opt: Open pre-trained transformer language models.” arXiv preprint arXiv:2205.01068 (2022).

[15](#chap11.xhtml_footnote-016-backlink) Teven Le Scao, Angela Fan, Christopher Akiki, Ellie Pavlick, Suzana Ilić, Daniel Hesslow, Roman Castagné, et al. “Bloom: A 176b-parameter open-access multilingual language model.” arXiv preprint arXiv:2211.05100 (2022).

[16](#chap11.xhtml_footnote-015-backlink) Xavier Amatriain. “Transformer models: an introduction and catalog.” arXiv preprint arXiv:2302.07730 (2023).

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 12
Generating Captions for Images](#toc.xhtml_zc12)

## [Introduction](#toc.xhtml_zh128)

Image captioning is a fascinating field at the intersection of computer vision and natural language processing. It involves automatically generating descriptive captions or textual explanations for images. The main objective of image captioning is to generate captions that accurately depict the content and context of an image. For instance, an image captioning system should be able to recognize a group of people playing soccer in a park and generate a caption like “A group of friends enjoying a game of soccer in the park on a sunny day.”

Image captioning models typically combine the power of deep neural networks with natural language processing techniques. Computer vision models extract meaningful visual features from the images, and sequence models generate sequential and coherent textual descriptions based on the extracted visual features.

One of the primary challenges in image captioning is language’s inherent ambiguity and subjectivity. Different individuals may describe the same image in various ways, each with its nuances and interpretations. Moreover, images can contain complex scenes with multiple objects and intricate relationships, making the captioning task highly intricate.

## [Structure](#toc.xhtml_zh129)

In this chapter, we will cover the following topics:

*   Methodology and approach
*   Understanding the data
*   Preparing the data
*   Train and evaluate the caption-generating model
*   Using pre-trained captioning models from Hugging Face

## [Objectives](#toc.xhtml_zh130)

The objective of this chapter is to explore and develop the image-to-text image caption generation system. This system aims to automatically generate descriptive and contextually relevant captions for given input images. The primary goal is to bridge the gap between visual content and natural language understanding, enabling machines to comprehend and describe visual information human-likely. We will first have a comprehensive overview of the process of collecting and preparing a suitable dataset for training and evaluating the image caption generation system. We will discuss a publicly available image-caption dataset and the necessary preprocessing steps, including image feature extraction and text vectorization. We will learn the architecture and components of the different image captioning models and use pre-trained models with APIs.

## [Methodology and approach](#toc.xhtml_zh131)

In recent years, the image captioning field has witnessed significant advancements, thanks to the power of deep learning and artificial intelligence. Image captioning involves a systematic pipeline that transforms visual input into meaningful textual descriptions. The fundamental steps of this pipeline are:

1. Image preprocessing: The input image undergoes preprocessing to extract useful features. CNNs are commonly employed for this task, where pre-trained models (such as VGG-16, ResNet, etc.) extract high-level visual features from the image. The extracted visual features are encoded into a fixed-length vector to generate compact representations of the visual content.

2. Language modeling: The encoded visual features are concatenated with a language model, typically a sequence or transformer architecture. These models generate captions word by word, considering both the visual features and previously generated words. During the caption generation process, the language model predicts the most likely word at each step.

Combining visual and textual modalities has led to the development of multimodal models that leverage both image features and textual context. These models generate captions that describe the visual content and incorporate contextual information, leading to more comprehensive and informative captions.

While image captioning has made significant strides, it still faces several challenges that researchers are actively working to overcome. Some of the challenges are:

*   Ambiguity and subjectivity: Images can be interpreted differently, leading to multiple valid captions. Resolving the ambiguity and subjectivity of language poses a significant challenge. Techniques like attention mechanisms, which attend to specific regions of the image during caption generation, may help improve the alignment between visual and textual elements.
*   Handling complex scenes: Images can contain intricate scenes with multiple objects, relationships, and contextual information. Capturing these complex scenes accurately requires models with a strong contextual understanding and the ability to generate coherent and contextually relevant captions.
*   Data collection and annotation: Image captioning models rely on large, annotated datasets for training. Collecting and annotating such datasets is laborious, requiring human annotators to provide accurate and diverse captions for a wide range of images.

Image captioning has witnessed several exciting advancements, pushing the boundaries of what is possible. Integrating attention mechanisms and transformer architecture into image captioning models has greatly improved the quality and relevance of generated captions.

Transfer learning techniques, such as pre-training on large-scale image and text datasets, have proven beneficial in image captioning. Pre-trained models can effectively understand images and text, enabling them to generate captions that exhibit a deeper understanding of the visual content.

Image captioning has found practical applications in various domains, as explained below:

*   Accessibility: Image captioning is crucial in enhancing accessibility for visually impaired individuals. Generating textual descriptions of images enables visually impaired users to access visual content and better understand their surroundings.
*   Content generation: Image captioning has the potential to revolutionize content generation by automatically generating captions for large volumes of images. This application is particularly useful in scenarios where manual captioning is time-consuming and impractical, such as social media platforms, news agencies, or e-commerce websites.
*   Image search and retrieval: Image captioning can significantly improve the searchability of image databases. By generating descriptive captions and automatic tagging. Images become more searchable based on their content and context. This enables users to find relevant images more efficiently for personal use, research, or creative endeavors.
*   Multimedia storytelling: Image captioning can be leveraged to create engaging multimedia experiences. Combining images with relevant captions makes storytelling more immersive and interactive, enhancing user engagement in applications such as Virtual Reality (VR) and Augmented Reality (AR).

As with any AI technology, ethical considerations such as bias, privacy, and data security must be addressed in image captioning. Researchers and practitioners need to ensure fairness, inclusivity, and transparency in developing and deploying image captioning systems. As researchers continue to innovate and overcome challenges, we can anticipate more accurate, contextually rich, and versatile image captioning systems that facilitate our interactions with visual media in unprecedented ways.

## [Understanding the data](#toc.xhtml_zh132)

The Flickr8K^([1](#chap12.xhtml_footnote-014)) and Flickr30K^([2](#chap12.xhtml_footnote-013)) datasets are widely used benchmark datasets for image captioning. The Flickr8K dataset is a collection of 8,092 images, each accompanied by five captions describing the content of the image. The images in this dataset were sourced from the popular photo-sharing website Flickr. The dataset was initially introduced to facilitate research in image captioning and has since become a standard benchmark for evaluating image captioning models.

The images in the Flickr8K dataset were selected from a larger pool of images available on Flickr.com. The selection process aimed to ensure diversity in content, scenes, and photographic styles. The dataset encompasses a wide range of subjects, including people, animals, objects, indoor and outdoor scenes, landscapes, and more.

Each image in the dataset is associated with five unique captions, providing a diverse set of textual descriptions for the same visual content. The captions were collected by employing Amazon Mechanical Turk, where human annotators were presented with images and tasked with generating descriptive and meaningful captions. This annotation process helps capture the diversity of interpretations and descriptions associated with each image.

The Flickr8K dataset is commonly split into three subsets for training, validation, and testing purposes. The typical split is as follows:

*   Training set: Consists of 6,000 images, along with their corresponding captions. This subset is used to train image captioning models.
*   Validation set: Contains 1,000 images and their captions. It is employed for fine-tuning models and hyperparameter tuning during the development phase.
*   Test set: Comprises the remaining 1,000 images with associated captions. This subset is utilized to evaluate trained models’ performance and generalization capabilities.

The Flickr8k dataset consists of two main components: the image and caption datasets. Let us explore the files present in each component in detail:

*   Flickr8k_Dataset: This folder contains a collection of 8,000 images in JPEG format. The images represent a diverse range of subjects and scenes sourced from the Flickr platform.
*   Flickr8k.token.txt: This text file contains the captions associated with the images in the dataset. Each line in the file corresponds to a single caption and follows a specific format: “image_name#caption_number caption_text”. The image_name refers to the identifier of the image file, while the caption_text represents the descriptive text associated with that image. Multiple captions having caption_number 1 to 5 for the same image are listed sequentially.

Examples of five captions of the same image are shown below:

1000268201_693b08cb0e.jpg#0 A child in a pink dress is climbing up a set of stairs in an entry way.

1000268201_693b08cb0e.jpg#1 A girl going into a wooden building.

1000268201_693b08cb0e.jpg#2 A little girl climbs into a wooden playhouse.

1000268201_693b08cb0e.jpg#3 A little girl climbing the stairs to her playhouse.

1000268201_693b08cb0e.jpg#4 A little girl in a pink dress going into a wooden cabin.

*   Flickr_8k.trainImages.txt: This file contains the list of image identifiers that belong to the training set. Each line represents an image identifier that corresponds to the image files present in the Flickr8k_Dataset folder. These images are commonly used for training image captioning models. Examples of the first three lines of the file are shown below:

2513260012_03d33305cf.jpg

2903617548_d3e38d7f88.jpg

3338291921_fe7ae0c8f8.jpg

*   Flickr_8k.devImages.txt: This file contains the list of image identifiers for the development or validation set. Similar to the training set file, each line corresponds to an image identifier in the Flickr8k_Dataset folder. The images in this set are typically used for fine-tuning models and hyperparameter tuning during the development phase.
*   Flickr_8k.testImages.txt: This file contains the list of image identifiers for the test set. The images in this set are used to evaluate the performance and generalization capabilities of trained image captioning models. Each line corresponds to an image identifier present in the Flickr8k_Dataset folder.

Please note that the actual image files (JPEG) are present in the “Flickr8k_Dataset” folder, while the caption files (text) are present in the form of “Flickr8k.token.txt”, “Flickr_8k.trainImages.txt”, “Flickr_8k.devImages.txt”, and “Flickr_8k.testImages.txt”. These files collectively provide the necessary data for training, validating, and testing image captioning models on the Flickr8k dataset. The image identifiers provided in the caption files can be used to associate the captions with their respective image files in the “Flickr8k_Dataset” folder.

## [Preparing the data](#toc.xhtml_zh133)

We need to pre-process the image and text data before we feed that to the AI models. Let us open a Google Colab notebook and first download the data using the following code:

1. !wget https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_Dataset.zip

2. !wget https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_text.zip

Once the zipped files are downloaded to the Colab, we need to unzip them. Refer to the code below:

1. !unzip -q Flickr8k_Dataset.zip

2. !unzip -q Flickr8k_text.zip

As we get the required files and folder, we can delete the zipped files since they are no longer required. Refer to the following code:

1. !rm Flickr8k_Dataset.zip Flickr8k_text.zip

We now need to import the necessary libraries as shown below:

1. import numpy as np

2. import pandas as pd

3. import tensorflow as tf

4. from PIL import Image

5. import os

6. import joblib

7. import matplotlib.pyplot as plt

8.  

9. from tqdm.notebook import tqdm

10.  

11. from google.colab import drive

12. drive.mount('/gdrive')

In line #6, we imported the joblib library. It is a Python library that provides tools for high-level functions and object serialization. It is useful for efficiently storing and loading Python objects to and from disk for later use or distribution. We will use joblib to store the results of expensive computations on disk, avoiding recomputing them every time. This is especially beneficial when working with machine learning models or large datasets, as it can significantly speed up development and experimentation by eliminating redundant computations.

We also imported the tqdm  library in line #9\. It is a Python library that provides a simple and intuitive way to create progress bars for loops or tasks that take significant time to complete. The library is designed to enhance the loop iteration process by displaying a progress bar and estimated time remaining for completion.

We mounted the Google Drive to the Colab notebook for storing and loading serializable objects.

We will use the Pandas library to read the text files. The Pandas library provides the read_csv() function, which can read various file formats, including ".txt" files, and parse them into a pandas DataFrame. Let us read the Flickr8k.token.txt  file as shown in the following code:

1. cap_df = pd.read_csv("Flickr8k.token.txt", sep="\t", header=None)

2. cap_df.columns = ["file_name", "caption"]

We used read_csv() in the above code to read the Flickr8k.token.txt file. The sep parameter is set to "\t" to specify the file is tab-separated. Once the file is read,  cap_df becomes a pandas DataFrame that contains the contents of the Flickr8k.token.txt file. No header is present in the text file hence, we defined the column names for the DataFrame. Let us have a look at the data by using the head()  command, as shown in the following figure:

![](images/Figure_12.1.png)

Figure 12.1: Caption DataFrame

We can now perform various data manipulation and analysis operations on this DataFrame using the capabilities of pandas.

As explained above, the Flickr8k.token.txt file contains five captions for each image file. We can see in the figure above the file_name column contains the actual file name of the image and the caption ID. We need the actual file name to read the image from the Flickr8k_Dataset folder. Hence, we need to remove the "#" character and the caption ID from the file names. We will also append "./Flicker8k_Dataset/" to the actual file name to keep the complete path name as the file name. Refer to the code below:

1. cap_df["file_name"] = cap_df["file_name"].apply(lambda x: x.split("#")[0])

2. cap_df["file_name"] = cap_df["file_name"].apply(lambda x: "./Flicker8k_Dataset/"+x)

In line #1 of the code above, we applied a lambda function to  split the values in the "file_name" column of the DataFrame by the "#" character and keep only the first part of the split. The modified values are then assigned back to the "file_name" column. The code in line #2 prepends the string "./Flicker8k_Dataset/" to each value in the "file_name"  column of the DataFrame. The modified values are then assigned back to the "file_name" column.

We can now pre-process the data present in the "caption" column. Refer to the code below:

1. cap_df["caption"] = cap_df["caption"].str.replace('[^\w\s]','', regex=True)

2. cap_df["caption"] = cap_df["caption"].apply(lambda x: x.lower().strip())

3. cap_df["caption"] = cap_df["caption"].apply(lambda x: "[START] "+x+" [END]")

The first line in the above code uses regular expression (regex) to remove non-alphanumeric and non-whitespace characters from the values in the "caption" column of the DataFrame. The second line converts the values in the "caption" column to lowercase, removing any leading or trailing whitespace from each value. The last line adds the strings "[START] " and " [END]" to the beginning and end of each value in the "caption" column, respectively. The modified values are then assigned back to the "caption" column.

We will briefly discuss why we need to add the strings "[START] " and " [END]" to the beginning and end of the captions. In this application, we will generate a caption or sequence for an image. When using Sequence-to-Sequence (Seq2Seq) models, it is common to add special start and end sequence symbols to the input and output sequences. The start symbol marks the beginning of a sequence. It signals the model that a new sequence is starting and acts as an initial input to generate subsequent words or tokens. The end symbol indicates the end of a sequence. It helps the model understand when to stop generating output tokens and serves as a termination condition.

We can now display the first five rows of the modified DataFrame, cap_df, to examine the changes made by the previous operations:

![](images/Figure_12.2.png)

Figure 12.2: Caption DataFrame after pre-processing

There are some captions with a very small number of words and a lot of words. Let us first identify the rows from cap_df  having less than equal to five words and more than 30 words. Refer to the following code:

1. MIN_SEQ_LENGTH = 5

2. MAX_SEQ_LENGTH = 30

3. images_to_remove = cap_df[cap_df["caption"].apply(lambda x: len(x.split())<=MIN_SEQ_LENGTH or len(x.split())>MAX_SEQ_LENGTH)]

The above code defines two variables, MIN_SEQ_LENGTH and MAX_SEQ_LENGTH, representing the minimum and maximum allowed sequence lengths, respectively. It then filters the DataFrame cap_df to identify images with captions with lengths that fall outside the specified range. Line #3 above applies a lambda function to each value in the "caption" column of the DataFrame and creates a new DataFrame called images_to_remove that contains rows where the length of the caption (in terms of the number of words) is less than or equal to MIN_SEQ_LENGTH or greater than MAX_SEQ_LENGTH. Let us see a snippet of the new DataFrame images_to_remove  as shown in the following figure:

![](images/Figure_12.3.png)

Figure 12.3: Images to remove

We will now retrieve the values from the "file_name" column of images_to_remove DataFrame and convert them into a Python list having the same name, that is, images_to_remove. Next, we will filter the cap_df DataFrame based on the values in the images_to_remove list. Refer to the following code:

1. images_to_remove = images_to_remove["file_name"].to_list()

2. cap_df = cap_df[~cap_df["file_name"].isin(images_to_remove)]

In line #1, we created the images_to_remove list. In line #2, the isin() method checks if the values in the "file_name" column of cap_df are present in the images_to_remove list. The tilde (~) operator negates the condition, selecting rows where the "file_name" value is NOT in the images_to_remove list. We assigned back the result of this operation to cap_df, effectively removing the rows from cap_df where the "file_name" matches any of the filenames in images_to_remove.

We now have the cap_df  DataFrame with all image file names where captions are more than five words and less than or equal to 30 words long. The images_to_remove list is no longer required, and we may delete it using the following code:

1. del images_to_remove

The Flickr_8k.trainImages.txt  file contains the names of the 6000 training images. We need to read the file to generate the training dataset. Refer to the following code:

1. train_df = pd.read_csv("Flickr_8k.trainImages.txt", header=None)

2. train_df.columns = ["file_name"]

As shown above, there is only one column in the DataFarme, and we named it "file_name". Similarly, we read the "Flickr_8k.testImages.txt" file to build the test set of 1000 images. Refer to the following code:

1. test_df = pd.read_csv("Flickr_8k.testImages.txt", header=None)

2. test_df.columns = ["file_name"]

As performed on the cap_df  DataFrame earlier, we will append "./Flicker8k_Dataset/" to the actual file name in train_df and test_df DataFrames to keep the complete path name as the file name:

1. train_df["file_name"] = train_df["file_name"].apply(lambda x: "./Flicker8k_Dataset/"+x)

2. test_df["file_name"] = test_df["file_name"].apply(lambda x: "./Flicker8k_Dataset/"+x)

We can now filter the cap_df DataFrame based on the values in the "file_name" column in the respective "file_name" columns of train_df and test_df. We assigned the filtered training and test data back to train_df and test_df. Refer to the following code:

1. train_df = cap_df[cap_df["file_name"].isin(train_df["file_name"])]

2. test_df = cap_df[cap_df["file_name"].isin(test_df["file_name"])]

### [Building the model for image processing](#toc.xhtml_zs94)

For extracting meaningful features from image data, we will use a pre-trained model. Before feeding the image data to the model, we need to read the images and pre-process them. In this case, we will use an Xception^([3](#chap12.xhtml_footnote-012)) model architecture available at tf.keras.applications.xception.Xception. Xception is an interpretation of inception modules in convolutional neural networks. We will also write a function called extract_image_features that takes the pre-trained model and the image file names to read and pre-process the images. Refer to the following code:

1. image_model = tf.keras.applications.xception.Xception(include_top=False, pooling='avg')

2.  

3. def extract_image_features(model, files):

4. features = {}

5. for filename in tqdm(files):

6. image = Image.open(filename)

7. image = image.resize((299,299))

8. image = np.expand_dims(image, axis=0)

9. image = image/255.0

10.  

11. feature = model.predict(image, verbose=0)

12. features[filename] = feature

13. return features

As shown in the code above, we created an instance of tf.keras.applications.xception.Xception  as image_model. We did not include the fully connected layer at the top of the pre-trained Xception architecture. The model is pre-trained with the “imagenet” weights. In the extract_image_features function, we iterated through all the input image file names and read the image using the open()  function of the Image class of the PIL library. We resized the images to (299x299) since this is the default input image size for the Xception model. In line #8, we used expand_dims function from the NumPy library to add an extra dimension to the image array. The expand_dims function takes the original array and inserts a new dimension at the specified axis, effectively turning it into a 3-dimensional array. The size of the added dimension will be 1, while the other dimensions will remain the same as in the original image array. In line #8, we normalized the pixel values.

We fed the preprocessed image to the Xception model instance. We then stored the predicted image features in a dictionary where keys are the image file names and values are the corresponding feature vectors.

Please understand that predicting image features using the Xception model for the entire training dataset is time-consuming. It may take an hour to run. Hence, once the feature vectors for the training images are created, it is safe to save the entire dictionary containing all the vectors to the disk. Refer to the following figure:

1. features = extract_image_features(image_model, train_df["file_name"])

2. joblib.dump(features, "train_features.p")

As shown in the code above, we called the extract_image_features function, passing the Xception model instance and the train_df DataFrame as arguments. We then saved the generated dictionary called features into the file "train_features.p"  using joblib’s dump()  function. We can now download the  "train_features.p" file or save it to Google Drive for future use.

### [Building the model for captioning](#toc.xhtml_zs95)

Besides image data, we also need to process text data for captioning. We require a text vectorizer to map text features to integer sequences. Let us create a text vectorizer to process the caption texts as shown in the following code:

1. vectorizer = tf.keras.layers.TextVectorization(

2. standardize=None, ragged=True

3. )

4. vectorizer.adapt(list(cap_df["caption"]))

As shown in the code above, we created a text vectorizer using TensorFlow’s TextVectorization layer to convert text data into numerical vectors. Since we already transformed the caption text into lowercase and removed the punctuations, we set the standardize  argument to None. The ragged  argument indicates whether the input data can have varying lengths (ragged tensors). By setting it to True, the TextVectorization layer can handle sequences of different lengths.

In line #4, we called the adapt method on the vectorizer object to make it learn the vocabulary from the given data. During the adaptation process, the TextVectorization layer tokenizes the text, builds a vocabulary based on the unique tokens in the data, and assigns a unique integer index to each token. After adapting, the vectorizer object will be ready to transform new text data into numerical vectors using the learned vocabulary and tokenization scheme.

We can get the length of the vocabulary of the vectorizer object using the following code:

1. vocab_size = len(vectorizer.get_vocabulary())

Let us print the first 10 words of the vocabulary as shown in the figure below:

![](images/Figure_12.4.png)

Figure 12.4: Vectorizer vocabulary sample

As shown above, apart from the words extracted from the caption text, two more tokens have been added by the vectorizer. One for empty strings and another for unknown words.

We can apply the vectorizer on a sample sentence and get the vectorized form of the text, as shown in the following figure:

![](images/Figure_12.5.png)

Figure 12.5: Vectorizing sample text

For the image captioning model, we must pass the image and text together as input. The text input should be framed like a next-word prediction application. Here, we need to pass a set of words to predict the next word by the model. We will chunk each caption text so that each word is to be predicted by the model if the previous consecutive words of the text are given. For example, if the caption text is "[START] a girl going into a wooden building [END]", we will chunk this text as shown in the following table:

| Input text | Word to predict |
| [START] | a |
| [START] a | girl |
| [START] a girl | going |
| [START] a girl going | into |
| [START] a girl going into | a |
| [START] a girl going into a | wooden |
| [START] a girl going into a wooden | building |
| [START] a girl going into a wooden building | [END] |

Table 12.1: Text data

First, we will identify the maximum length or number of words of a caption in the given dataset. Refer to the following code:

1. max_length = max(cap_df["caption"].apply(lambda x:len(x.split())))

As shown in the code above, we applied a lambda function to each element in the "caption" column of the DataFrame cap_df. The lambda function splits each caption into words and returns the length of the resulting list of words. The max(...) function calculates the maximum value among the lengths of all the captions in the "caption" column, and the maximum value is assigned to the max_length  variable. We will use this maximum length for padding sequences to a fixed length when processing the captions further.

As shown above, we will write a function to chunk the caption text. This function will also generate inputs for the model where the image and text input will be combined. The next word in the caption will be given as output predicted from the given image input and the previous words. Refer to the following code:

1. def get_data(df, features, vectorizer):

2. while 1:

3. for i, row in df.iterrows():

4.   image_feature = features[row["file_name"]][0]

5.   input_image, input_sequence, output_word = get_sequences(vectorizer, row["caption"], image_feature)

6.   yield [[input_image, input_sequence], output_word]

7.  

8. def get_sequences(vectorizer, caption, image_feature):

9.   input_image, input_sequence, output_sequence = list(), list(), list()

10.   word_sequence = vectorizer(caption).numpy()

11.  

12.   for i in range(1, len(word_sequence)):

13. input_image.append(image_feature)

14. input_sequence.append(tf.keras.utils.pad_sequences([word_sequence[:i]], maxlen=max_length)[0])

15. output_sequence.append(word_sequence[i])

16.   return np.array(input_image), np.array(input_sequence), np.array(output_sequence)

The code above shows that the get_data()  function creates a generator that continuously yields data samples for the captioning model training loop. This function takes the training DataFrame, the features dictionary created earlier by the image_model, and the vectorizer as input. Inside the function, a while loop runs indefinitely (while 1), allowing the generator to keep generating data samples. Within the loop, we iterate over each row in the training DataFrame using a for loop. This function calls the get_sequences() function, passing the vectorizer, the caption text from the DataFrame row, and the image file name. The get_sequences() function converts the caption text to an integer sequence using the vectorizer. The function then iterates over this sequence from the second word (integer) to convert the vectorized caption text into chunks similar to the one shown in Table 12.1 above. Since the vectorizer creates ragged tensors, we need to pad the sequence using tf.keras.utils.pad_sequences  to the same length (max_length). The get_sequences() function returns a tuple of three numpy arrays. The get_data() function uses the yield statement to yield a list containing [[input_image, input_sequence], output_word] for each row in the given DataFrame. This means that each generator iteration will produce a pair of input data (input_image and input_sequence) and the corresponding output data (output_word).

We can test the get_data() function by passing the train_df  DataFrame. Since this function is a generator, we will use the next()  function to get the first single output. Refer to the following figure:

![](images/Figure_12.6.png)

Figure 12.6: Shapes of data

As shown in the figure above, the output x1 is the image vector, x2 is the input text, and y is the output text. For the Xception architecture used here, 2048 is the size of the image vector produced by the model. The caption text here is "[START] a child in a pink dress is climbing up a set of stairs in an entry way [END". Since there are 18 tokens or words from the beginning (“[START]”) till the second last word (“way”), the first dimension of the shape of x2 above is 18\. We have converted each input text chunk into a sequence of 30 integers using the vectorizer and pad_sequences. Hence, the second dimension of x2 is 30\. For y, it is just the 18 single words (integers) similar to the “Word to predict” column of Table 12.1 shown above.

We can now proceed to build the model for generating captions.

## [Train and evaluate the caption-generating model](#toc.xhtml_zh134)

Generating text captions from image data is an example of multi-modal learning. Since we deal with both image and text-type data in this case, the intended final model will not be genuinely sequential. We will use the functional API of TensorFlow to build the caption-generating model. Let us first try with a model architecture where text data is processed by an LSTM layer.

### [Creating an LSTM-based model](#toc.xhtml_zs96)

The caption-generating model will have three major components: the image feature extractor, the text feature extractor, and the decoder to generate the final caption. Let us define a function to create the model as shown in the following code:

1. def create_model(vocab_size, max_length):

2.   img_input = tf.keras.Input(shape=(2048,))

3.   x = tf.keras.layers.Dropout(0.5)(img_input)

4.   img_feature = tf.keras.layers.Dense(256, activation='relu')(x)

5.  

6.   txt_input = tf.keras.Input(shape=(max_length,))

7.   x = tf.keras.layers.Embedding(vocab_size, 256, mask_zero=True)(txt_input)

8.   x = tf.keras.layers.Dropout(0.5)(x)

9.   txt_feature = tf.keras.layers.LSTM(256)(x)

10.  

11.   x = tf.keras.layers.Add()([img_feature, txt_feature])

12.   x = tf.keras.layers.Dense(256, activation='relu')(x)

13.   outputs = tf.keras.layers.Dense(vocab_size)(x)

14.  

15.   model = tf.keras.Model(inputs=[img_input, txt_input], outputs=outputs)

16.  

17.   sparse_cat_loss = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)

18.   model.compile(loss=sparse_cat_loss, optimizer='adam')

19.  

20.   return model

As shown in the code above, the create_model()  function takes vocabulary size and the maximum length of the input sequence as inputs. We defined two inputs here. First, we defined an input layer for image data with a shape of (2048,), indicating that each input image has 2048 features. We know that the feature vectors generated by the Xception model are 2048 in size. We applied a dropout layer for regularization and a dense layer with 256 units to squash the image features from 2048 to 256\.

We defined another input layer for the text data, indicating that each input text sequence can have a maximum length of max_length. We applied an embedding layer to map each token in the input sequence to a dense vector representation. The vocab_size parameter specifies the number of unique tokens in the vocabulary, and the embedding size is set to 256\. We applied an LSTM layer with 256 units for processing the input sequential text data. In line #11, the image and text features are combined elementwise using an addition operation. We then fed the combined features to a dense layer. The final output layer with vocab_size units is added. This layer produces the model’s predictions, with each unit representing the probability of a specific token in the vocabulary. We compiled the model with the tf.keras.losses.SparseCategoricalCrossentropy loss function setting from_logits argument to True since we did not use any softmax activation in the final layer.

We can create and plot the model using tf.keras.utils.plot_model  utility as shown in the following code:

1. captioner_model = create_model(vocab_size, max_length)

2. tf.keras.utils.plot_model(captioner_model)

The plot of the model is shown in the following figure:

![](images/Figure_12.7.png)

Figure 12.7: Architecture of the LSTM-based model

As shown in the figure above, the model has two inputs: one for the image data and the other for the text data. We can now regularly start the training process. Refer to the following code:

1. generator = get_data(train_df, train_features, vectorizer)

2. captioner_model.fit(generator, epochs=20, steps_per_epoch=1000, verbose=1)

As shown in the code above, we first called the get_data() function to generate the input data and then fed the generator instance to the model for training.

| Note: We can try different models by adding more LSTM/GRU and Dense layers, bidirectional sequence layers (wrapper), more units per layer, a different pre-trained image model, more number of epochs, different learning rates, data augmentation, etc. While using a different pre-trained image model, we must check its input shape and resize our images accordingly. Here, for the Xception model, we resized each input image to (299, 299). For some other models (for example, MobileNetV3Large, DenseNet201, etc.), it can be (224, 224). The shape of the image data in the Input layer of the captioning model should also be changed according to the model architecture used. |

Once the model training is finished, we can use the model to generate captions for a given image. We will create two functions. The first one will pre-process a given image in the same way we did the pre-processing before the training process. This function will then use the image model to generate the feature vector of the given image. The second function will generate the caption from the feature vector of the image. Refer to the code below:

1. img_path = './Flicker8k_Dataset/3385593926_d3e9c21170.jpg'

2.  

3. def extract_image_features(model, files):

4.   features = {}

5.   for filename in tqdm(files):

6. image = Image.open(filename)

7. image = image.resize((299,299))

8. image = np.expand_dims(image, axis=0)

9. image = image/255.0

10.  

11. feature = model.predict(image, verbose=0)

12. features[filename] = feature

13.   return features

14.  

15.  

16. def generate_desc(model, vectorizer, image_feature, max_length):

17. caption = "[START]"

18.   for i in range(max_length):

19. sequence = vectorizer(caption).numpy()

20. sequence = tf.keras.utils.pad_sequences([sequence], maxlen=max_length)

21. pred = model.predict([image_feature,sequence], verbose=0)

22. pred_index = np.argmax(pred)

23.  

24. word = vectorizer.get_vocabulary()[pred_index]

25.  

26. if word is None:

27.   break

28.  

29. if word == "[END]":

30.   caption = caption + " " + word

31.   break

32.  

33. caption = caption + " " + word

34.  

35.   return caption

36.  

37.  

38. features = extract_image_features(image_model, [img_path])

39.  

40. description = generate_desc(captioner_model, vectorizer, features[img_path], max_length)

41.  

42. test_img = Image.open(img_path)

43. plt.imshow(test_img)

44. print(description)

As shown in the code above, there are two main functions: extract_image_features() and generate_desc(), which are used to extract features from an image and generate a description for the image, respectively. In the code snippet, we assigned an image path to the variable img_path to generate its caption. The extract_image_features() is a function that takes the image model and a list of file paths as inputs. This function processes each image file in the files list, resizes it to (299 299) pixels, normalizes the pixel values to the range [0, 1], and passes the processed image through the pre-trained image model to obtain a feature vector. These feature vectors are stored in a dictionary called features, where the filename is the key, and the feature vector is the value. This function returns the features dictionary.

The generate_desc() is another function that takes the captioning model, the vectorizer, the image feature vector generated by the extract_image_features() function, and the maximum length of the generated caption (max_length) as inputs. This function generates a textual description for the given image feature vector. It initializes the caption with the string "[START]" and iteratively predicts the next word in the caption until it reaches the maximum length or encounters the "[END]" token. The predicted word is appended to the caption, and the process continues. The function returns the generated caption.

In line #38, we called the extract_image_features() function to extract the features for the specified image. In line #40, we called the generate_desc() function. The given image and the generated caption are shown in the following figure:

![](images/Figure_12.8.png)

Figure 12.8: Generated caption of the image 3385593926_d3e9c21170.jpg

As shown in the figure above, we can see that the generated caption is [START] a dog is running through the snow [END] for the given image. Contextually, the generated caption is not entirely correct, but it is interesting to see that the model could detect the dog and snow in the image.

Let us try with another image having path ‘./Flicker8k_Dataset/101669240_b2d3e7f17b.jpg’. Refer to the following figure:

![](images/Figure_12.9.png)

Figure 12.9: Generated caption of the image 101669240_b2d3e7f17b.jpg

The generated caption says that [START] a man is riding a bike in the snow [END]. Interesting to see that the model properly detected a man, snow, and a man is riding something from the image. However, the model can even totally create nonsense captions for some images.

We may try to use a bi-directional LSTM for better caption generation. The code for the create_model()  function is given below:

1. def create_model(vocab_size, max_length):

2.   img_input = tf.keras.Input(shape=(2048,))

3.   x = tf.keras.layers.Dropout(0.5)(img_input)

4.   img_feature = tf.keras.layers.Dense(256, activation='relu')(x)

5.  

6.   # Bidirectional LSTM sequence model

7.   txt_input = tf.keras.Input(shape=(max_length,))

8.   x = tf.keras.layers.Embedding(vocab_size, 256, mask_zero=True)(txt_input)

9.   x = tf.keras.layers.Dropout(0.5)(x)

10.   txt_feature = tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(128))(x)

11.  

12.   # Merging both models

13.   x = tf.keras.layers.Add()([img_feature, txt_feature])

14.   x = tf.keras.layers.Dense(256, activation='relu')(x)

15.   outputs = tf.keras.layers.Dense(vocab_size)(x)

16.  

17.   model = tf.keras.Model(inputs=[img_input, txt_input], outputs=outputs)

18.  

19.   sparse_cat_loss = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)

20.   model.compile(loss=sparse_cat_loss, optimizer='adam')

21.  

22.   return model

As shown in the code above, in line #10, we used a bidirectional wrapper for the LSTM layer. Also, notice that we used 128 units for the LSTM layer, and due to the bidirectional nature, the total units will be 128*2=256\. That will allow us to add  the output from LSTM to the image feature vector of length 256\. A sample-generated caption is shown in the following figure:

![](images/Figure_12.10.png)

Figure 12.10: Generated caption

### [Creating an attention-based model](#toc.xhtml_zs97)

We learned about Attention in Chapter 11, Create Attention and Transformer Models, and created an Attention-based classification model. We can use a model based on a custom Attention layer like the one learned in Chapter 11, Create Attention and Transformer Models,  to create the feature vectors from text data. Refer to the following code of the create_model()  function:

1. class Attention(tf.keras.layers.Layer):

2.   def __init__(self, return_sequences=True):

3. self.return_sequences = return_sequences

4. super(Attention,self).__init__()

5.  

6.   def build(self, input_shape):

7. self.W=self.add_weight(shape=(input_shape[-1],1), initializer="normal")

8. self.b=self.add_weight(shape=(input_shape[1],1), initializer="zeros")

9. super(Attention,self).build(input_shape)

10.  

11. def call(self, x):

12. dot_prod = tf.keras.activations.tanh(tf.matmul(x,self.W)+self.b)

13. attention = tf.keras.activations.softmax(dot_prod, axis=1)

14. out_sequences = x*attention

15.  

16. if self.return_sequences:

17.   return out_sequences

18.  

19. return tf.math.reduce_sum(out_sequences, axis=1)

20.  

21. def create_model(vocab_size, max_length):

22.   img_input = tf.keras.Input(shape=(2048,))

23.   x = tf.keras.layers.Dropout(0.5)(img_input)

24.   img_feature = tf.keras.layers.Dense(256, activation='relu')(x)

25.  

26.   # Attention sequence model

27.   txt_input = tf.keras.Input(shape=(max_length,))

28.   x = tf.keras.layers.Embedding(vocab_size, 32, input_length=max_length)(txt_input)

29.   x = tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(128, return_sequences=True))(x)

30.   txt_feature = Attention(return_sequences=False)(x)

31.   #txt_feature = tf.keras.layers.LSTM(256)(x)

32.  

33.  

34.   # Merging both models

35.   x = tf.keras.layers.Add()([img_feature, txt_feature])

36.   x = tf.keras.layers.Dense(256, activation='relu')(x)

37.   x = tf.keras.layers.Dropout(0.6)(x)

38.   outputs = tf.keras.layers.Dense(vocab_size)(x)

39.  

40.   model = tf.keras.Model(inputs=[img_input, txt_input], outputs=outputs)

41.  

42.   sparse_cat_loss = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)

43.   model.compile(loss=sparse_cat_loss, optimizer='adam')

44.  

45.   return model

As shown in the code above, we used a custom attention layer to build the caption-generating model architecture. Refer to the following figure of the model architecture with the shapes:

![](images/Figure_12.11.png)

Figure 12.11: Architecture of the attention-based model

Once the model is trained, we can use it to generate captions from the given images, as we did earlier. Caption generated for the image ‘./Flicker8k_Dataset/1096395242_fc69f0ae5a.jpg’ is shown in the following figure:

![](images/Figure_12.12.png)

Figure 12.12: Generated caption of the image 1096395242_fc69f0ae5a.jpg

### [Creating a transformer-based model](#toc.xhtml_zs98)

We developed a custom transformer architecture in Chapter 11, Create Attention and Transformer Models. We can use a similar approach to develop the caption-generating model. Refer to the following code for a sample architecture:

1. class TransformerLayer(tf.keras.layers.Layer):

2.   def __init__(self, embed_size, num_heads, ff_units, rate=0.1):

3. super().__init__()

4. self.attention = tf.keras.layers.MultiHeadAttention(num_heads=num_heads, key_dim=embed_size, dropout=rate)

5.  

6. self.feedforward = tf.keras.Sequential()

7. self.feedforward.add(tf.keras.layers.Dense(ff_units, activation="relu"))

8. self.feedforward.add(tf.keras.layers.Dense(embed_size))

9.  

10. self.layernormalization_1 = tf.keras.layers.LayerNormalization(epsilon=1e-6)

11. self.layernormalization_2 = tf.keras.layers.LayerNormalization(epsilon=1e-6)

12.  

13.   def call(self, inputs):

14. attn_output = self.attention(inputs, inputs)

15. ln_out = self.layernormalization_1(inputs + attn_output)

16. ff_output = self.feedforward(ln_out)

17. return self.layernormalization_2(ln_out + ff_output)

18.  

19. class TokenAndPositionEmbedding(tf.keras.layers.Layer):

20.   def __init__(self, max_seq_len, vocab_size, embedding_dim):

21. super().__init__()

22. self.max_seq_len = max_seq_len

23. self.token_embedding = tf.keras.layers.Embedding(input_dim=vocab_size, output_dim=embedding_dim)

24. self.position_embedding = tf.keras.layers.Embedding(input_dim=max_seq_len, output_dim=embedding_dim)

25.  

26.   def call(self, x):

27. position_tensor = tf.range(start=0, limit=self.max_seq_len, delta=1)

28. position_tensor = self.position_embedding(position_tensor)

29. x = self.token_embedding(x)

30. return x + position_tensor

31.  

32. def create_model(vocab_size, max_length):

33.   embed_size = 32

34.   num_heads = 2

35.   ff_units = 32

36.   img_input = tf.keras.Input(shape=(2048,))

37.   x = tf.keras.layers.Dropout(0.5)(img_input)

38.   img_feature = tf.keras.layers.Dense(256, activation='relu')(x)

39.  

40.   # Transformer model

41.   txt_input = tf.keras.Input(shape=(max_length,))

42.   embedding_layer = TokenAndPositionEmbedding(max_length, vocab_size, embed_size)

43.   x = embedding_layer(txt_input)

44.   transformer_block = TransformerLayer(embed_size, num_heads, ff_units)

45.   x = transformer_block(x)

46.   x = tf.keras.layers.GlobalAveragePooling1D()(x)

47.   x = tf.keras.layers.Dropout(0.1)(x)

48.   x = tf.keras.layers.Dense(256, activation="relu")(x)

49.   txt_feature = tf.keras.layers.Dropout(0.1)(x)

50.  

51.   # Merging both models

52.   x = tf.keras.layers.Add()([img_feature, txt_feature])

53.   x = tf.keras.layers.Dense(256, activation='relu')(x)

54.   x = tf.keras.layers.Dropout(0.6)(x)

55.   outputs = tf.keras.layers.Dense(vocab_size)(x)

56.  

57.   model = tf.keras.Model(inputs=[img_input, txt_input], outputs=outputs)

58.  

59.   sparse_cat_loss = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)

60.   model.compile(loss=sparse_cat_loss, optimizer='adam')

61.  

62.   return model

As shown in the above code, we created a custom TransformerLayer  and TokenAndPositionEmbedding. We used it as an encoder in the caption-generating model to process the input text sequences.

## [Using pre-trained captioning models from Hugging Face](#toc.xhtml_zh135)

In Chapter 7, Create a Text and Image Reader, and Chapter 11, Create Attention and Transformer Models, we used the pre-trained Transformer models from Hugging Face. Here, we will use pre-trained image-to-text models Hugging Face provides for inference.

We need to first install the transformers library provided by Hugging Face. Refer to the code below:

1. !pip install transformers

The transformers library provides the pipeline class, a simple API used for inference. Using the pipeline API for generating image captions is relatively straightforward. We need to define the type of task to be performed and the model to be used. We will apply zero-shot image-to-text generation with the BLIP model.

Bootstrapping Language-Image Pre-training (BLIP^([4](#chap12.xhtml_footnote-011))) for Unified Vision-Language Understanding and Generation was proposed by the researchers from Salesforce. This model is now part of the Hugging Face Transformers library. BLIP is a vision-language pretraining framework that leverages noisy web data by bootstrapping the captions. Its captioner generates synthetic captions, and the filter removes the noisy ones. It achieved state-of-the-art performance on several vision-language tasks.

Refer to the following code to apply the BLIP model for the caption generation task:

1. from transformers import pipeline

2.  

3. image = Image.open("./Flicker8k_Dataset/1000268201_693b08cb0e.jpg")

4.  

5. captioner = pipeline("image-to-text", model="Salesforce/blip-image-captioning-base")

6. caption = captioner(image)

7.  

8. plt.imshow(image)

9.  

10. print("Caption: ", caption[0]["generated_text"])

As shown in the code above, we used the pipeline API from transformers. We defined the task as "image-to-text"  and the model to be used as BLIP. We generated a caption for the image having the path "./Flicker8k_Dataset/1000268201_693b08cb0e.jpg".  Refer to the following figure for the generated caption:

![](images/Figure_12.13.png)

Figure 12.13: Generated caption of the image 1000268201_693b08cb0e.jpg

As shown in the figure above, the caption generated for the given image was “a little girl in a pink dress”.

We can try another good caption-generating model called microsoft/git-base available in the Hugging Face transformers library, or Generative Image-to-text Transformer (GIT^([5](#chap12.xhtml_footnote-010))), which implements an image encoder and a text decoder under a single language modeling task. The pipeline instance will be changed as given in the following code. Rest is the same as performed earlier with the BLIP model:

1. captioner = pipeline("image-to-text",model="microsoft/git-base")

## [Conclusion](#toc.xhtml_zh136)

The image-to-text image caption generation field has made significant strides in recent years, thanks to advancements in deep learning and computer vision techniques. This chapter has explored various approaches and methodologies to generate descriptive and meaningful captions from images. We learned about multi-modal learning and creating datasets for multi-modal training. We developed models using LSTM, attention, and transformer layers and used pre-trained models, too.

The chapter also highlighted the importance of pre-processing data for training and evaluating image captioning models.

Image-to-text image caption generation has the potential to revolutionize fields such as image retrieval, assistive technologies, and content understanding. By enabling machines to comprehend and describe the visual world, these advancements open doors to new applications and opportunities.

In the next chapter, we will learn about Generative Adversarial Networks (GAN) and their applications.

## [Points to remember](#toc.xhtml_zh137)

*   Image captioning involves automatically generating descriptive and contextually relevant captions or textual explanations for images.
*   Generating text captions from image data is an example of multi-modal learning since we deal with both image and text-type data in this case.
*   Effective image captioning begins with feature extraction from images. CNN-based models are commonly used for this purpose. Captioning models are built based on Long Short-Term Memory (LSTM), Attention, and Transformers architecture. Leveraging pre-trained captioning models from platforms like Hugging Face can save time and resources.

## [References](#toc.xhtml_zh138)

*   Hugging Face BLIP model: https://huggingface.co/docs/transformers/main/en/model_doc/blip
*   COCO (Common Objects in Context) is another widely used dataset for image captioning applications: https://cocodataset.org/#home

* * *

[1](#chap12.xhtml_footnote-014-backlink) Micah Hodosh, Peter Young, and Julia Hockenmaier. “Framing image description as a ranking task: Data, models and evaluation metrics.” Journal of Artificial Intelligence Research 47 (2013): 853-899.

[2](#chap12.xhtml_footnote-013-backlink) Peter Young, Alice Lai, Micah Hodosh, and Julia Hockenmaier. “From image descriptions to visual denotations: New similarity metrics for semantic inference over event descriptions.” Transactions of the Association for Computational Linguistics 2 (2014): 67-78.

[3](#chap12.xhtml_footnote-012-backlink) François Chollet. “Xception: Deep learning with depthwise separable convolutions.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 1251-1258\. 2017.

[4](#chap12.xhtml_footnote-011-backlink) Li, Junnan, Dongxu Li, Caiming Xiong, and Steven Hoi. “Blip: Bootstrapping language-image pre-training for unified vision-language understanding and generation.” In International Conference on Machine Learning, pp. 12888-12900\. PMLR, 2022.

[5](#chap12.xhtml_footnote-010-backlink) Jianfeng Wang, Zhengyuan Yang, Xiaowei Hu, Linjie Li, Kevin Lin, Zhe Gan, Zicheng Liu, Ce Liu, and Lijuan Wang. “Git: A generative image-to-text transformer for vision and language.” arXiv preprint arXiv:2205.14100 (2022).

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 13
Learn to Build GAN Models](#toc.xhtml_zc13)

## [Introduction](#toc.xhtml_zh139)

In recent years, the field of artificial intelligence has witnessed tremendous advancements in the realm of generative models. Among the various techniques that garnered significant attention, Generative Adversarial Networks (GANs) stand out as one of the most revolutionary and influential approaches to generating realistic and high-quality synthetic data.

The concept of GANs was first introduced in 2014 by Ian Goodfellow[1](#chap13.xhtml_footnote-009) et al. GANs have demonstrated remarkable capabilities in generating images, music, text, and even videos that exhibit astonishing realism, thus opening a plethora of possibilities in various domains, such as art, entertainment, and data augmentation.

The chapter lays the foundation of GANs, explaining the core concepts and components that make up these powerful models. We delve into the adversarial framework, exploring the interplay between the generator and discriminator networks and how they work in tandem to learn and improve over time. GANs learn to generate data that exhibits striking similarities to the original training set. This adversarial training process results in a model that possesses the ability to capture intricate patterns and distributions present in the real data, enabling the generation of novel samples that are indistinguishable from the genuine ones. Additionally, we will know common challenges and considerations when working with GANs and the best practices to overcome these obstacles.

So, let us embark on this exciting journey and learn how to build GAN models that have the power to shape the future of generative AI.

## [Structure](#toc.xhtml_zh140)

This chapter will cover the following topics:

*   Generative model
*   Understanding GANs: An overview
*   Building a GAN model
*   Variational autoencoder
*   Building a variational autoencoder model

## [Objectives](#toc.xhtml_zh141)

The chapter begins by explaining the fundamental theory behind GANs, including the underlying concepts of the generator and discriminator networks and the adversarial training process. It explores the intuitive idea of pitting these two networks against each other, with the generator aiming to produce synthetic data that is indistinguishable from real data while the discriminator tries to correctly classify between real and fake samples. The chapter will cover the necessary steps to set up the development environment and create the neural network architecture for GAN and Variational Autoencoder (VAE) models in TensorFlow 2. Furthermore, the chapter will guide us through the process of training the generative models using appropriate loss functions, optimizers, and data pipelines.

## [Generative models](#toc.xhtml_zh142)

Generative models have emerged as a fascinating field in artificial intelligence, pushing the boundaries of what machines can create. Generative models are a class of machine learning models that excel at generating new and original content. They learn from a given dataset, capturing its patterns and structures, and then utilize this knowledge to generate new instances that closely resemble the training data. Two popular types of generative models are GANs and VAEs. We will explore these models and how they differ in their approach.

There are several interesting applications of generative models, including but not limited to generating realistic images, generating coherent and contextually relevant text, composing music, creating immersive virtual worlds, etc.

Refer to the following figure showing images synthetically generated by generative networks. This figure has been taken as it is from the paper on Plug and Play Generative Networks[2](#chap13.xhtml_footnote-008) by Anh Nguyen et al.:

![](images/Figure_13.1.png)

Figure 13.1: Images generated by GAN

While generative models offer tremendous creative potential, they also raise ethical concerns. The ability to generate convincing fake images, videos, and text can be misused for malicious purposes. Society needs to address authenticity, privacy, and trust issues in an era where AI-generated content is becoming increasingly prevalent. With continued research and innovation, generative models will undoubtedly shape the future of content creation, opening doors to unimaginable realms of creativity and innovation.

## [Understanding GANs: An overview](#toc.xhtml_zh143)

Imagine we want to create realistic-looking paintings, but we are not artists. We hire an artist to try to create authentic paintings and a detective to spot the fakes. This competition between these two persons is intriguing as through this iterative process, they learn from their mistakes and get better over time. The artist keeps trying to make better and better paintings to fool the detective. The detective gets better at telling real from fake paintings because they learn from all the paintings they have seen before.

As this competition goes on, something amazing happens. The painter gets so good at making paintings that the detective can hardly tell if they are real or fake anymore. The painter becomes a super-talented artist. The detective also gets good at spotting fake paintings because they have learned so much from the painter’s attempts. The detective becomes a super-smart detective.

Similarly, a GAN works like a game between two. At the heart of GANs lie two key components: a generator network and a discriminator network. The generator’s task is to produce synthetic data, such as images or text, while the discriminator aims to distinguish between the real data and the generated samples. These two networks engage in a competitive game, constantly trying to outperform each other. The generator generates synthetic data samples to deceive the discriminator into classifying them as real. Simultaneously, the discriminator improves its ability to differentiate between real and fake samples. Through this adversarial learning process, GANs iteratively refine the generator’s ability to produce more realistic outputs.

As mentioned earlier, Ian Goodfellow et al. proposed the GAN framework as an innovative solution to the problem of unsupervised learning. They introduced the idea of simultaneously training a generator and discriminator using a minimax game setup. The authors demonstrated that GANs could generate synthetic samples closely resembling the real data distribution without requiring explicit label information.

GANs differ from traditional generative models in several ways, giving them unique advantages and capabilities. Unlike other generative models that rely on an explicit probabilistic model, GANs implicitly learn the data distribution through adversarial learning. This enables GANs to capture complex patterns and generate more diverse outputs. Another key distinction is that GANs do not require explicitly labeled data during training. While other models rely on labeled data for supervision, GANs can leverage unlabeled data to learn and generate samples that closely resemble the training distribution. GANs exhibit a more interactive and dynamic training process than other generative models. The generator and discriminator continuously adapt and improve their performance through the adversarial interplay, generating increasingly realistic outputs.

### [The GAN architecture: Generator and discriminator](#toc.xhtml_zs99)

The generator and discriminator networks form the backbone of a Network GAN, working together to generate realistic synthetic data and discriminate between real and generated samples. Refer to Figure 13.2 showing the interplay between the generator and discriminator:

![](images/Figure_13.2.png)

Figure 13.2: The GAN architecture

#### [Generator](#toc.xhtml_za25)

The generator network plays a crucial role in GANs, generating synthetic data that mimics the real data distribution. It takes a random noise vector as input, often drawn from a simple distribution like Gaussian or Uniform, and transforms it into a complex output that resembles the real data.

The generator network typically consists of multiple layers, including fully connected layers, convolutional layers (in the case of image data), or recurrent layers (for sequential data). Each layer progressively transforms the input noise vector, gradually capturing the patterns and structures in the real data distribution. The final layer of the generator network usually employs an activation function, such as sigmoid or tanh, to ensure that the generated outputs fall within a specific range.

Architectural choices for the generator can vary depending on the nature of the data and the desired output. Using deconvolutional layers or upsampling operations is common to expand the dimensions and generate high-dimensional outputs like images.

#### [Discriminator](#toc.xhtml_za26)

The discriminator network acts as a binary classifier, distinguishing between the real and generated samples. Its primary objective is to correctly classify the inputs and provide feedback to the generator on improving its outputs.

Similar to the generator, the discriminator network consists of multiple layers. Convolutional layers are commonly used for image data to capture local patterns and features, while fully connected layers can be employed for other data types.

The discriminator network outputs a single scalar value representing the probability of the input sample being real. Activation functions such as sigmoid or softmax are typically used to squash the final output to a valid probability range.

The architecture of both the generator and discriminator networks can significantly impact the performance and quality of the GAN model. Some key architectural choices and design considerations include:

*   Depth and complexity: Deep networks with multiple layers allow for more expressive power and the ability to capture complex patterns and structures in the data. However, excessively deep networks can lead to training difficulties such as vanishing gradients or mode collapse. Finding the right balance is essential.
*   Network size: The number of neurons or filters in each layer affects the network’s capacity. A larger network may potentially capture more fine-grained details but might also be prone to overfitting. Regularization techniques like dropout or batch normalization can be applied to mitigate overfitting.
*   Activation functions: The choice of activation functions impacts the range and non-linearity of the network. Common choices include Rectified Linear Unit (ReLU) for hidden layers and sigmoid or tanh for the output layers. Newer activation functions like LeakyReLU or GELU are also worth exploring.
*   Regularization and normalization: Techniques such as dropout, batch normalization, or spectral normalization can improve the stability of training and prevent mode collapse.

The choice of training data and input representations is critical for the success of GANs. The training data should be representative of the target distribution to ensure the generator learns the desired patterns and structures. Preprocessing steps like normalization or data augmentation can be applied to enhance the data quality and diversity. For input representations, random noise vectors are commonly used as a starting point for the generator. These noise vectors can be drawn from a simple distribution like Gaussian or uniform. The size and dimensionality of the noise vector depend on the complexity of the target data and the desired output.

### [Training GANs: Adversarial learning](#toc.xhtml_zs100)

The core principle of GANs lies in a unique and dynamic process known as adversarial learning. The GAN training process can be formulated as a minimax game between the generator and discriminator. The generator seeks to minimize the discriminator’s ability to distinguish real from generated samples, while the discriminator aims to maximize its classification accuracy. Initially, both networks are randomly initialized, and the training begins with the generator producing synthetic samples and the discriminator classifying them. The gradients from the discriminator’s feedback are then used to update the parameters of the discriminator, improving its ability to distinguish between real and generated samples.

Next, the generator generates new samples based on the updated parameters, and the discriminator provides further feedback. The gradients from the discriminator are now used to update the parameters of the generator, enhancing its ability to generate more realistic samples. This iterative process of updating the generator and discriminator continues until convergence, where the generator produces outputs that are indistinguishable from real data, and the discriminator achieves a classification performance similar to random guessing.

Binary cross-entropy (BCE) is a widely used loss function in training GANs. It measures the difference between the predicted probabilities and the ground truth labels (real or fake). BCE loss encourages the generator to produce outputs that have similar distributions to real samples while urging the discriminator to accurately classify between real and generated samples. Training GANs involves striking a delicate balance between the performance of the generator and discriminator networks. If the generator becomes too dominant, it can produce samples that are too similar to the training data. Conversely, if the discriminator becomes too powerful, it can easily distinguish between real and generated samples, making it difficult for the generator to improve.

Training GANs can be challenging due to several factors that can hinder stability and convergence. Some common challenges include:

*   Mode collapse: Mode collapse occurs when the generator fails to capture the full diversity of the real data distribution and instead produces limited variations. This results in repetitive and similar outputs. Techniques such as mini-batch discrimination or architectural modifications can help mitigate mode collapse.
*   Vanishing gradients: GAN training is prone to the vanishing gradients problem, where the gradients become extremely small, hampering the learning process. Techniques like alternative training strategies, weight initialization, or gradient penalty can address this issue.
*   Training instability: GAN training can be unstable, with the generator and discriminator oscillating between performance levels. Techniques like feature matching, minibatch discrimination, or spectral normalization can stabilize the training process.
*   Hyperparameter sensitivity: GANs are sensitive to hyperparameter choices such as learning rates, batch sizes, and regularization terms. Careful tuning of these hyperparameters is crucial for achieving stable training.

## [Building a GAN model](#toc.xhtml_zh144)

In this section, we will build a Deep Convolutional Generative Adversarial Network (DCGAN) model using TensorFlow 2. DCGAN[3](#chap13.xhtml_footnote-007) is a specific type of GAN architecture that leverages deep convolutional neural networks for both the generator and discriminator. DCGANs address some of the challenges faced by earlier GAN architectures, such as mode collapse and unstable training.

Key characteristics of DCGANs include:

*   Convolutional architecture: DCGANs replace fully connected hidden layers in the generator and discriminator networks with convolutional layers. Convolutional layers allow the networks to efficiently process image data, capturing local features and spatial relationships.
*   Strided convolutions and transposed convolutions: DCGANs replace pooling layers with two types of convolutional layers. Strided convolutions are used in the discriminator to down-sample the feature maps, allowing the discriminator to capture high-level image representations. In Chapter 4, Explore Designing CNN with TensorFlow, we learned about the stride value. Strided convolution refers to the process of applying a stride value greater than 1 during the convolution operation. Transposed convolutions (also known as fractionally strided convolutions or sometimes wrongly mentioned as deconvolutions) are employed in the generator to upsample the noise vector into higher-resolution image-like outputs. Transposed convolution is the inverse operation of a regular convolution. During transposed convolution, the stride value is chosen greater than 1.
*   Batch normalization: DCGANs extensively utilize batch normalization in both the generator and discriminator networks. Batch normalization helps stabilize the training process by normalizing the layer inputs, reducing internal covariate shifts, and accelerating convergence.
*   Activation functions: DCGANs typically employ activation functions such as LeakyReLU in the discriminator to avoid the vanishing gradient problem and introduce non-linearity. The generator often uses ReLU activation, except for the output layer, where the tanh  activation is used. In TensorFlow, LeakyReLU is available as a layer at  tf.keras.layers.LeakyReLU.

| Note: In Chapter 3, Design My First Neural Network Model, we learned about the ReLU activation function. The Leaky ReLU activation function is a modified version of the ReLU activation function. While the ReLU function sets all negative values to zero, the Leaky ReLU introduces a small slope for negative inputs, allowing a small non-zero output. Mathematically, it is defined as:LeakyReLU(x) = max(a * x, x)Here, ‘a’ is a small positive constant that determines the slope of the function for negative inputs.When the input to a ReLU neuron is negative, its gradient becomes zero, resulting in the inability to update the weights and potentially leading to a dead neuron. By introducing a small slope for negative inputs, Leaky ReLU enables the network to continue learning and update the corresponding weights. This helps improve the training stability and allows for the representation of both positive and negative features. |

The combination of convolutional layers, strided convolutions, transposed convolutions, and batch normalization in DCGANs allows for the effective generation of realistic images with fine-grained details and spatial coherence. DCGANs have been widely adopted and have demonstrated impressive performance in various image synthesis tasks, including generating new images, image super-resolution, and image-to-image translation.

To build a DCGAN, we will first import the necessary libraries. Refer to the following code:

1. import numpy as np

2. import matplotlib.pyplot as plt

3. import tensorflow as tf

We will use the Fashion MNIST[4](#chap13.xhtml_footnote-006) dataset for building a DCGAN. The Fashion MNIST dataset is a benchmark dataset in the field of machine learning and computer vision. In Chapter 3, Design My First Neural Network Model, we used the original MNIST dataset consisting of grayscale images of handwritten digits (0-9). The Fashion MNIST dataset focuses on grayscale images of 10 different types of fashion items. The fashion MNIST dataset contains 60,000 training images and 10,000 test images, with each image being a 28x28-pixel square. The images are split into different fashion categories, including T-shirts/tops, trousers, pullovers, dresses, coats, sandals, shirts, sneakers, bags, and ankle boots. Each category contains an equal number of images, resulting in a balanced dataset.

We can load the Fashion MNIST dataset available in TensorFlow using the load_data()  function. It loads the data and returns the training and test datasets as tuples of NumPy arrays. Refer to the following code:

1. (train_images, train_labels), (test_images, test_labels) = tf.keras.datasets.fashion_mnist.load_data()

Since we will only use the training images with GAN to generate new images, we do not need the labels and test dataset. We may delete them as shown in the following code:

1. del train_labels, test_images, test_labels

If we check the shape of the NumPy array called train_images, we can see there are 60000 images of 28x28 shape. Refer to Figure 13.3:

![](images/Figure_13.3.png)

Figure 13.3: Shape of the images

Since the images are of grayscale type, every image has a single channel. The shape information shows that there is no dimension with channel information. We will add an extra dimension to define the channel, as shown in Figure 13.4:

![](images/Figure_13.4.png)

Figure 13.4: Shape of the images after expanding the dimension

As shown in the figure above, we added an extra dimension to the end of the NumPy array using the expand_dims()  function. We also converted the data type to float. The new shape of the array now shows the channel dimension.

In the original DCGAN paper, the authors did not apply any pre-processing to training images except scaling to the range of the tanh activation function [-1, 1]. We will do the same by normalizing the pixel values within the range of -1 to 1\. Refer to the following code:

1. train_images = (train_images - 127.5) / 127.5

We can create a dataset from the training image data as shown in the following code:

1. BUFFER_SIZE = 60000

2. BATCH_SIZE = 128

3. train_dataset = tf.data.Dataset.from_tensor_slices(train_images).shuffle(BUFFER_SIZE).batch(BATCH_SIZE).prefetch(1)

We can now define the architecture for the generator of our GAN model. Before writing the code, we will first have a look at the generator architecture of DCGAN, as shown in Figure 13.5. This image is taken as it is from the original DCGAN paper:

![](images/Figure_13.5.png)

Figure 13.5: The DCGAN architecture

We will develop a similar architecture for the Generator here to deal with the Fashion MNIST data. We will write a function called create_generator() to define the model. Refer to the following code:

1. def create_generator():

2. inputs = tf.keras.Input(shape=(100,))

3. x = tf.keras.layers.Dense(7*7*256, use_bias=False)(inputs)

4. x = tf.keras.layers.BatchNormalization()(x)

5. x = tf.keras.layers.ReLU()(x)

6. x = tf.keras.layers.Reshape((7, 7, 256))(x)

7.  

8. #block 1

9. x = tf.keras.layers.Conv2DTranspose(128, kernel_size=(5, 5), strides=(1, 1), padding='same', use_bias=False)(x)

10. x = tf.keras.layers.BatchNormalization()(x)

11. x = tf.keras.layers.ReLU()(x)

12.  

13. #block 2

14. x = tf.keras.layers.Conv2DTranspose(64, kernel_size=(5, 5), strides=(2, 2), padding='same', use_bias=False)(x)

15. x = tf.keras.layers.BatchNormalization()(x)

16. x = tf.keras.layers.ReLU()(x)

17.  

18. #block 3

19. outputs = tf.keras.layers.Conv2DTranspose(1, kernel_size=(5, 5), strides=(2, 2), padding='same', use_bias=False, activation='tanh')(x)

20. model = tf.keras.Model(inputs=inputs, outputs=outputs)

21. return model

To understand the flow of the code shown above, let us go backward. In this generator, we intend to generate images having a shape of (28x28x1) at the output layer. As shown in the code above, we used a single filter/kernel in line #19\. The number of kernels defines the number of channels. A Conv2DTranspose operation with stride 2 doubles both the dimensions (height and width) of an array. To generate a 28x28 array in block 3 using a Conv2DTranspose operation with stride 2, block 2 should generate arrays having height and width equal to 14. In a similar way, block 1 should generate arrays having height and width equal to 7\. Since we did not use stride 2 in block 1 (line #9), the size does not get doubled here. Hence, the input remains 7x7, as shown in line #3\. The number of kernels used in the input, block 1, and block 2 are 256, 128, and 64, respectively, which are chosen following the pattern used in Figure 13.5 above. We should notice that the model uses ReLU activation functions in all layers and tanh in the final layer.

The generator model accepts a noise vector of size 100\. This is then fed to a fully connected layer having 7*7*256=12544 neurons to generate an array of that shape at line #3\. After batch normalization and ReLU operations, the array is reshaped to have dimensions of (7x7x256) that will generate images having a shape of (28x28x1) at the end through upsampling operations.

We will now define a function to generate the noise vector to be fed to the generator. Refer to the following code:

1. def generate_noise(batch_size, noise_dimension):

2. noise = tf.random.normal([batch_size, noise_dimension])

3. return noise

The above code uses tf.random.normal()  function to generate random float values from a normal distribution. By default, the normal distribution has 0 mean and 1 standard deviation. We can ask the defined function to create a noise vector of batch_size 1 and dimension 10. The output is shown in Figure 13.6:

![](images/Figure_13.6.png)

Figure 13.6: Generated noise

Let us create a generator model using the  create_generator() function defined above. We will also generate a random noise vector and feed it to the generator to generate an image. Refer to the following code:

1. generator = create_generator()

2.  

3. noise = generate_noise(1, 100)

4. gen_image = generator(noise, training=False)

5.  

6. plt.imshow(gen_image[0], cmap='gray')

As shown in the code above, we created a generator model and generated random noise. The noise is a single noise vector of length 100\. In line #4, we passed the generated noise vector as input to the generator model, producing a generated image. We set the training argument to False, indicating that the model should not update its trainable parameters during this inference step. We used matplotlib’s imshow() function to display the image, and cmap='gray' specifies that the colormap used for display is grayscale. The image generated from complete noise data is shown in Figure 13.7:

![](images/Figure_13.7.png)

Figure 13.7: The generated image from the noise

Let us now define the discriminator model, which is a binary classifier. It will take image input and classify if the image is fake or real. Refer to the following code of the create_discriminator() function:

1. def create_discriminator():

2.   inputs = tf.keras.Input(shape=(28,28,1))

3.   x = tf.keras.layers.Conv2D(64, (5, 5), strides=(2, 2), padding='same')(inputs)

4.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

5.   x = tf.keras.layers.Dropout(0.4)(x)

6.  

7.   x = tf.keras.layers.Conv2D(128, (5, 5), strides=(2, 2), padding='same')(x)

8.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

9.   x = tf.keras.layers.Dropout(0.4)(x)

10.  

11.   x = tf.keras.layers.Conv2D(256, (5, 5), strides=(2, 2), padding='same')(x)

12.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

13.   x = tf.keras.layers.Dropout(0.4)(x)

14.  

15.   x = tf.keras.layers.Flatten()(x)

16.   outputs = tf.keras.layers.Dense(1)(x)

17.   model = tf.keras.Model(inputs=inputs, outputs=outputs)

18.   return model

As shown in the above code, the discriminator utilizes convolution layers just to extract the features of the image data. Finally, it uses a dense layer having a single neuron to perform the binary classification. We can notice that the discriminator model has LeakyReLU activation after every convolutional layer with the negative slope coefficient set to 0.2, as suggested in the original DCGAN paper.

We can pass the image generated by the generator from complete noise data to the discriminator for classification and check the predicted value. Refer to the following code:

1. discriminator = create_discriminator()

2. prediction = discriminator(generated_image)

The prediction result is shown in Figure 13.8:

![](images/Figure_13.8.png)

Figure 13.8: The prediction result

We need to define the loss function for the GAN. In this GAN model, the discriminator performs a binary classification. Hence, we will use the binary cross entropy loss available at tf.keras.losses.BinaryCrossentropy. We will define a function to calculate the loss. Refer to the following code:

1. def bce_loss(y_true, y_pred):

2.   loss_func=tf.keras.losses.BinaryCrossentropy(from_logits=True)

3.   return loss_func(y_true, y_pred)

As shown in the above code, the bce_loss()  function accepts y_true and y_pred  as inputs. We did not use any sigmoid activation in the final layer of the discriminator model. Hence, we set from_logits  to True  in BinaryCrossentropy.

Let us define the optimizers for the generator and discriminator. As suggested in the original DCGAN paper, we will use an Adam optimizer with a learning rate of 0.0002 and an exponential decay rate for the 1st-moment estimates of 0.5\. Refer to the following code:

1. generator_optimizer = tf.keras.optimizers.Adam(learning_rate=2e-4, beta_1=0.5)

2. discriminator_optimizer = tf.keras.optimizers.Adam(learning_rate=2e-4, beta_1=0.5)

Let us set some initial parameters before we start training. Refer to the following code:

1. EPOCHS = 50

2. noise_dimension = 100

3. num_images_to_generate = 20

4.  

5. seed = generate_noise(num_images_to_generate, noise_dimension)

As shown above, we will generate 20 images once the training process finishes after 50 epochs. We will pass a noise vector named seed to generate the images. Refer to the below code of the training process followed by the explanation:

1. for epoch in range(EPOCHS):

2.   print(epoch)

3.   for real_image_batch in train_dataset:

4. noise = tf.random.normal([BATCH_SIZE, noise_dimension])

5.  

6. with tf.GradientTape() as gen_tape, tf.GradientTape() as disc_tape:

7.   generated_images = generator(noise, training=True)

8.  

9.   real_preds = discriminator(real_image_batch, training=True)

10.   fake_preds = discriminator(generated_images, training=True)

11.  

12.   real_and_fake_preds = tf.concat([real_preds, fake_preds], axis = 0)

13.  

14.   y_true = tf.constant([[1.]] * len(fake_preds))

15.   generator_loss = bce_loss(y_true, fake_preds)

16.  

17.   y_true = tf.constant([[1.]] * len(real_preds) + [[0.]] * len(fake_preds))

18.   discriminator_loss = bce_loss(y_true, real_and_fake_preds)

19.  

20. gradients_generator = gen_tape.gradient(generator_loss, generator.trainable_variables)

21. gradients_discriminator = disc_tape.gradient(discriminator_loss, discriminator.trainable_variables)

22.  

23. generator_optimizer.apply_gradients(zip(gradients_generator, generator.trainable_variables))

24. discriminator_optimizer.apply_gradients(zip(gradients_discriminator, discriminator.trainable_variables))

25.  

26.   predictions = generator(seed, training=False)

27.  

28. predictions = generator(seed, training=False)

We performed the training for a specified number of epochs. The training data is iterated over in batches. For each batch, random noise is generated using tf.random.normal() having a shape of batch size and a predefined noise dimension.

We created two GradientTape contexts in line #6: one for the generator model and another for the discriminator model. These contexts will record operations for later gradient calculation during training.

We called the generator model in line #7 with the generated noise as input, producing a batch of generated images. Next, we called the discriminator model twice: once with the real images from the training batch and once with the generated images. This calculates the discriminator’s predictions for both types of images.

In line #12, we concatenated the discriminator’s predictions for both real and fake images to create a combined tensor. We needed to calculate the loss from the predictions. As a classifier, the discriminator predicts the real images as 1 and fake images as 0. The generator ideally creates fake images similar to real images. That means the generator should create the images that the discriminator would predict as real or 1\. The generator loss intends to reduce the difference between the fake predictions and 1s since 1 is the predicted value for the real images. The discriminator combines loss for real images and loss for fake images. It tries to increase the likelihood of predicting real images as 1s and fake images as 0s.

We calculated the binary cross-entropy loss for the generator and discriminator using the bce_loss() function. After the loss calculations, we calculated the gradients of the generator and discriminator losses concerning their trainable variables (weights) using the respective gradient tapes in lines #20 and #21\. We used these calculated gradients to update the trainable variables of the generator and discriminator models by applying gradients with the corresponding optimizers.

After completing the batch data, we called the generator model at line #26, with the seed variable defined earlier to generate new images. This step is performed with training=False to ensure that the generator is not affected by any training updates. This step is not compulsory to perform unless we print or collect the generator’s output at this stage to later check how the image quality improves over the iterations of training.

Finally, we stored the generated images from the generator in the predictions variable, representing the output of the GAN after training.

We can plot the generated images as shown in the following code:

1. fig = plt.figure(figsize=(4, 5))

2. for i in range(predictions.shape[0]):

3.   plt.subplot(4, 5, i+1)

4.   image = predictions[i,:,:,0] * 127.5 + 127.5

5.   plt.imshow(image, cmap='gray')

6.   plt.axis('off')

7. plt.show()

The normalized pixel values of the images earlier. In the above code, in line #4, we de-normalize the generated images before plotting. The plotted images are shown in Figure 13.9:

![](images/Figure_13.9.png)

Figure 13.9: The generated images

All the images shown in the figure above are generated by the DCGAN model and do not exist in the actual dataset.

## [Variational autoencoder](#toc.xhtml_zh145)

VAEs[5](#chap13.xhtml_footnote-005) are a class of generative models that have gained significant attention in the field of deep learning. They offer a powerful framework for learning latent representations of complex data distributions and have found applications in various domains, including image generation, anomaly detection, and data compression.

Before diving into VAE, let us first understand the basics of traditional autoencoders. An autoencoder is a neural network that is trained to learn a compressed representation of the input data, typically through an encoder-decoder architecture. The encoder maps the input data into a lower-dimensional latent space while the decoder reconstructs the original input from this latent representation. Autoencoders are primarily used for dimensionality reduction and data compression, as well as for denoising and anomaly detection. Refer to Figure 13.10:

![](images/Figure_13.10.png)

Figure 13.10: The VAE architecture

While traditional autoencoders are effective at learning useful latent representations, they lack control over the generation process. In other words, they are not designed to model the underlying probability distribution of the data. This limitation makes it difficult to generate new samples or perform meaningful interpolation in the latent space.

VAE addresses this limitation by introducing probabilistic modeling into the autoencoder framework. By modeling the latent space as a probability distribution, VAEs provide a powerful tool for generating new data points that follow the same distribution as the training data. VAE has found numerous applications across different domains:

*   VAEs can generate new samples by sampling from the latent space. This ability is particularly useful for generating realistic images, music, or text.
*   VAEs can learn a distribution of normal data, allowing them to identify anomalous samples that deviate significantly from this distribution.
*   By training on incomplete data and reconstructing the missing parts, VAEs can impute missing values in datasets, making them valuable for data preprocessing tasks.
*   VAEs can learn a shared latent representation from different domains, enabling the transfer of knowledge between domains and facilitating tasks like image style transfer.

### [Architecture](#toc.xhtml_zs101)

The architecture of a VAE consists of an encoder, a decoder, and a loss function. Let us examine each component in detail:

*   Encoder: The encoder takes the input data and maps it to the latent space. It typically consists of several hidden layers, which progressively reduce the input dimensions until they reach the desired latent space size. For image data, we can use convolutional layers. The output of the encoder is the mean and variance parameters of a multivariate Gaussian or normal distribution, which describe the latent representation.
*   Decoder: The decoder takes a sample from the latent space and maps it back to the original data space. Like the encoder, it usually comprises multiple layers that gradually increase the dimensions until they match the original input dimensions. For image data, we can use transposed convolutions for upsampling. The output of the decoder is a reconstructed version of the input.
*   Loss function: The loss function used in VAEs consists of two components: a reconstruction loss and a regularization term. The reconstruction loss measures the difference between the input and the output of the decoder, encouraging accurate reconstruction. The regularization term ensures that the latent space follows a desired distribution (typically a unit Gaussian) by penalizing deviations from this distribution.

VAEs offer a principled probabilistic framework that may generate blurry samples.

### [Training a variational autoencoder](#toc.xhtml_zs102)

Training a VAE involves optimizing the parameters of the encoder and decoder to reconstruct the input data accurately while ensuring that the latent space adheres to the desired probability distribution. The training process can be summarized as follows:

1. Sampling: Given an input sample, a latent vector is sampled from the distribution defined by the encoder outputs (mean and variance).

2. Reconstruction: The sampled latent vector is fed into the decoder, which reconstructs the input data.

3. Loss computation: The reconstruction loss is computed by comparing the output of the decoder with the original input. Additionally, the regularization term penalizes deviations from the desired distribution.

4. Backpropagation: The gradients of the loss function concerning the model parameters are computed, and the weights of the encoder and decoder are updated using an optimization algorithm such as Adam.

The training process continues for several iterations or epochs until the model converges, resulting in an encoder-decoder pair that can generate meaningful latent representations and produce high-quality reconstructions.

## [Building a variational autoencoder model](#toc.xhtml_zh146)

In this section, we will build a VAE model using TensorFlow 2\. First, we will load the Fashion MNIST data, perform some preprocessing, and create a dataset from it in the same way we did earlier for DCGAN. Refer to the following code:

1. import numpy as np

2. import matplotlib.pyplot as plt

3. import tensorflow as tf

4.  

5. (train_images, train_labels), (test_images, test_labels) = tf.keras.datasets.fashion_mnist.load_data()

6.  

7. train_images = np.expand_dims(train_images, -1).astype('float32')

8. test_images = np.expand_dims(test_images[:20], -1).astype('float32')

9.  

10. train_images = train_images/255.0

11. test_images = test_images/255.0

12.  

13. BUFFER_SIZE = 60000

14. BATCH_SIZE = 128

15. train_dataset = tf.data.Dataset.from_tensor_slices(train_images).shuffle(BUFFER_SIZE).batch(BATCH_SIZE).prefetch(1)

As shown in the code above, we are keeping the test images this time to feed as input for reconstruction later. In line #8, we kept only 20 samples from the test data that we will reconstruct. We can also notice that, unlike DCGAN, here we performed normalization by dividing pixel values by 255 since we will not use tanh  activation in VAE.

The encoder is defined in the following code:

1. latent_space_dim = 16

2. def create_encoder():

3.   inputs = tf.keras.layers.Input(shape=(28,28,1))

4.  

5.   x = tf.keras.layers.Conv2D(32, (3,3), padding="same")(inputs)

6.   x = tf.keras.layers.BatchNormalization()(x)

7.   x = tf.keras.layers.LeakyReLU()(x)

8.  

9.   x = tf.keras.layers.Conv2D(64, (3,3), padding="same", strides=2)(x)

10.   x = tf.keras.layers.BatchNormalization()(x)

11.   x = tf.keras.layers.LeakyReLU()(x)

12.  

13.   x = tf.keras.layers.Conv2D(64, (3,3), padding="same", strides=2)(x)

14.   x = tf.keras.layers.BatchNormalization()(x)

15.   x = tf.keras.layers.LeakyReLU()(x)

16.  

17.   x = tf.keras.layers.Conv2D(64, (3,3), padding="same")(x)

18.   x = tf.keras.layers.BatchNormalization()(x)

19.   x = tf.keras.layers.LeakyReLU()(x)

20.  

21.   x = tf.keras.layers.Flatten()(x)

22.  

23.   mean = tf.keras.layers.Dense(units=latent_space_dim)(x)

24.   log_var = tf.keras.layers.Dense(units=latent_space_dim)(x)

25.  

26.   def sampling(mean_log_var):

27. mean, log_var = mean_log_var

28. epsilon = tf.random.normal(shape=tf.shape(mean))

29. random_sample = mean + tf.math.exp(log_var/2) * epsilon

30. return random_sample

31.  

32.   outputs = tf.keras.layers.Lambda(sampling)([mean, log_var])

33.  

34.   model = tf.keras.Model(inputs=inputs, outputs=[mean, log_var, outputs])

35.   return model

As shown in the code above, in line #1, we first defined the dimension of latent space. The encoder is a typical Convolutional Neural Network (CNN) with a difference in having a sampling operation at the output. We flattened the output of the last convolutional layer using tf.keras.layers.Flatten() and convert the 2D feature maps into a 1D vector. Then, we added two fully connected layers to estimate the mean and log variance of the latent space distribution.

We defined the sampling function to perform the sampling operation required for the reparameterization trick in VAEs. It takes the mean and log variance as inputs and returns a random sample from the latent space. This is achieved by sampling from a normal distribution with mean 0 and variance 1, multiplying it by the exponential of half the log variance, and adding it to the mean. The outputs layer is created using tf.keras.layers.Lambda()  that wraps arbitrary expressions as a Layer object. This layer calls the sampling function with the mean and log_var inputs. This layer represents the sampled latent space values. The model returns mean, log variance, and sampling result as outputs.

Let us now define the decoder in the following code:

1. def create_decoder():

2.   inputs = tf.keras.layers.Input(shape=(latent_space_dim))

3.   x = tf.keras.layers.Dense(units=7*7*64)(inputs)

4.   x = tf.keras.layers.Reshape((7,7,64))(x)

5.   x = tf.keras.layers.Conv2DTranspose(64, (3, 3), padding="same")(x)

6.   x = tf.keras.layers.BatchNormalization()(x)

7.   x = tf.keras.layers.LeakyReLU()(x)

8.  

9.   x = tf.keras.layers.Conv2DTranspose(64, (3, 3), padding="same", strides=2)(x)

10.   x = tf.keras.layers.BatchNormalization()(x)

11.   x = tf.keras.layers.LeakyReLU()(x)

12.  

13.   x = tf.keras.layers.Conv2DTranspose(64, (3, 3), padding="same", strides=2)(x)

14.   x = tf.keras.layers.BatchNormalization()(x)

15.   x = tf.keras.layers.LeakyReLU()(x)

16.  

17.   x = tf.keras.layers.Conv2DTranspose(1, (3, 3), padding="same")(x)

18.   outputs = tf.keras.layers.LeakyReLU()(x )

19.   model = tf.keras.Model(inputs=inputs, outputs=outputs)

20.   return model

As shown in the code above, the decoder is similar to the generator part of GAN discussed earlier. We used transpose convolutions to upsample the latent vector into higher-resolution image-like outputs.

We can now create the encoder and decoder models and define the optimizers for them. Refer to the following code:

1. encoder_model = create_encoder()

2. decoder_model = create_decoder()

3. optimizer_enc = tf.keras.optimizers.Adam(learning_rate=5e-4)

4. optimizer_dec = tf.keras.optimizers.Adam(learning_rate=5e-4)

We will now define the loss function for VAE. The VAE loss function is the sum of two losses: the reconstruction loss and the Kullback-Leibler (KL) divergence. The reconstruction loss is simply the difference between real images fed to the encoder and the images reconstructed by the decoder. It is used to increase the likelihood of the generated output being similar to the input data. KL divergence measures the difference between one probability distribution and another. KL divergence is 0 if the two distributions are the same. Here, KL divergence is a regularization term that encourages the learned latent distribution to be close to a standard normal distribution. Refer to the following code:

1. def vae_loss(y_true, y_pred, mean, log_var):

2.   reconstruction_loss = tf.math.reduce_mean(tf.math.reduce_sum(tf.keras.losses.binary_crossentropy(y_true, y_pred), axis=(1, 2)))

3. kl_loss = -0.5 * (1 + log_var - tf.math.square(mean) - tf.math.exp(log_var))

4.   kl_loss = tf.math.reduce_mean(tf.math.reduce_sum(kl_loss, axis=1))

5.   return (reconstruction_loss + kl_loss)

In the above code, we calculated the reconstruction loss using the binary cross-entropy loss between the actual images (y_true) and reconstructed images (y_pred). We summed up the element-wise binary cross-entropy loss along the dimensions (1, 2), which corresponded to the height and width dimensions of the input images and calculated the mean of reconstruction loss across the batch.

We then calculated the KL divergence between the learned latent distribution and the standard normal distribution. We also summed up the kl_loss along axis 1 and then averaged across the batch using. The function returns the sum of the reconstruction loss and the kl_loss. We can now start the training process as shown in the following code:

1. EPOCHS=50

2. for epoch in range(EPOCHS):

3.   print(epoch)

4.   for image_batch in train_dataset:

5. with tf.GradientTape() as enc_tape, tf.GradientTape() as dec_tape:

6.   mean, log_var, enc_outputs = encoder_model(image_batch)

7.   reconstruction = decoder_model(enc_outputs)

8.   total_loss = vae_loss(image_batch, reconstruction, mean, log_var)

9.  

10. gradients_enc = enc_tape.gradient(total_loss, encoder_model.trainable_variables)

11. gradients_dec = dec_tape.gradient(total_loss, decoder_model.trainable_variables)

12.  

13. optimizer_enc.apply_gradients(zip(gradients_enc, encoder_model.trainable_variables))

14. optimizer_dec.apply_gradients(zip(gradients_dec, decoder_model.trainable_variables))

The training process shown in the above code is quite similar to that of the DCGAN model performed earlier. As defined in line #6, the encoder model returns mean, log variance, and sampling result as outputs. Line #7 feeds the sampling result or the latent space to the decoder model. We used the vae_loss()  function in this case.

Once the training is finished, we can feed the test images to the encoder model to generate the latent space. Then, we can pass that latent representation to the decoder model to get the reconstructed images. Refer to the following code:

1. mean, log_var, enc_outputs = encoder_model(test_images, training=False)

2. reconst = decoder_model(enc_outputs, training=False)

We can plot the reconstructed images as shown in the following code:

1. fig = plt.figure(figsize=(4, 4))

2. for i in range(20):

3.   ax = fig.add_subplot(5, 4, i+1)

4.   ax.axis('off')

5.   ax.imshow(reconst[i, :,:,0]*255.0, cmap = 'gray')

The reconstructed images are shown in Figure 13.11:

![](images/Figure_13.11.png)

Figure 13.11: The reconstructed images

The actual test images can be shown using the following code:

1. fig = plt.figure(figsize=(4, 4))

2. for i in range(20):

3.   ax = fig.add_subplot(5, 4, i+1)

4.   ax.axis('off')

5.   ax.imshow(test_images[i, :,:,0]*255, cmap = 'gray')

The test images are shown in Figure 13.12:

![](images/Figure_13.12.png)

Figure 13.12: The actual test images

By comparing the last two figures above, we can notice one of the common challenges with VAE is that they tend to generate blurry images. This blurriness arises due to the nature of the VAE’s objective function and the latent variable sampling process. We can try using deeper or wider neural networks or applying post-processing techniques, such as sharpening filters or denoising algorithms, to enhance the visual quality of the generated images.

It is important to note that while VAEs may generate blurry images, they still offer valuable properties, such as the ability to learn interpretable latent representations and perform controlled latent space manipulations.

## [Conclusion](#toc.xhtml_zh147)

This chapter has provided a comprehensive overview of building GAN models. We have explored the key components and concepts involved in GANs and discussed the process of training GANs to generate realistic and high-quality images.

Throughout the chapter, we examined the two primary components of a GAN: the generator and the discriminator. We discussed the importance of designing the architectures for the generator and discriminator and explored loss functions that play a crucial role in guiding the training process and optimizing the models.

Furthermore, we delved into the VAEs, which involve a probabilistic approach to generative modeling. VAEs leverage the power of both encoding and decoding neural networks, enabling them to learn meaningful representations of the input data and generate novel samples by sampling from the latent space.

Building GAN models is an exciting and rapidly evolving field within machine learning and computer vision. While challenges remain, GANs continue to push the boundaries of generative modeling and hold great potential for applications in art, entertainment, and many other domains.

In the next chapter, we will learn more about applying GAN for reconstructing images.

## [Points to remember](#toc.xhtml_zh148)

*   Generative models aim to learn and mimic the underlying data distribution to generate new, realistic data points.
*   GANs and VAEs are two popular generative models, each with its own approach to learning and generating data.
*   GANs consist of two neural networks, a Generator and a Discriminator, engaged in a two-player minimax game. The Generator aims to produce data that is indistinguishable from real data, while the Discriminator’s goal is to differentiate between real and generated data.
*   Deep Convolutional GANs (DCGANs) are a variant of GANs that use convolutional layers in both the Generator and Discriminator. Implementing a DCGAN involves defining generator and discriminator models, specifying loss functions, and training the GAN.
*   VAEs are generative models that incorporate ideas from both autoencoders and probabilistic modeling. They aim to learn a probabilistic mapping between data and a latent space, allowing for controlled data generation and interpolation. We developed a VAE model to reconstruct images.

## [References](#toc.xhtml_zh149)

*   GAN by Ian Goodfellow, a NIPS 2016 tutorial: https://www.youtube.com/watch?v=HGYYEUSm-0Q
*   Generative models by OpenAI: https://openai.com/research/generative-models
*   Convolution arithmetic: https://github.com/vdumoulin/conv_arithmetic
*   TensorFlow Conv2DTranspose layer official documentation: https://www.tensorflow.org/api_docs/python/tf/keras/layers/Conv2DTranspose
*   TensorFlow LeakyReLU layer official documentation: https://www.tensorflow.org/api_docs/python/tf/keras/layers/LeakyReLU

* * *

[1](#chap13.xhtml_footnote-009-backlink) Ian Goodfellow, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, and Yoshua Bengio. “Generative adversarial nets.” Advances in neural information processing systems 27 (2014).

[2](#chap13.xhtml_footnote-008-backlink) Anh Nguyen, Jeff Clune, Yoshua Bengio, Alexey Dosovitskiy, and Jason Yosinski. “Plug & play generative networks: Conditional iterative generation of images in latent space.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 4467-4477\. 2017.

[3](#chap13.xhtml_footnote-007-backlink) Alec Radford, Luke Metz, and Soumith Chintala. “Unsupervised representation learning with deep convolutional generative adversarial networks.” arXiv preprint arXiv:1511.06434 (2015).

[4](#chap13.xhtml_footnote-006-backlink) Han Xiao, Kashif Rasul, and Roland Vollgraf. “Fashion-mnist: a novel image dataset for benchmarking machine learning algorithms.” arXiv preprint arXiv:1708.07747 (2017).

[5](#chap13.xhtml_footnote-005-backlink) Diederik P. Kingma and Max Welling. “Auto-encoding variational bayes.” arXiv preprint arXiv:1312.6114 (2013).

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Chapter 14
Generate Artificial Faces Using GAN](#toc.xhtml_zc14)

## [Introduction](#toc.xhtml_zh150)

The field of artificial intelligence has witnessed remarkable advancements, particularly in the domain of computer vision. One area that has garnered substantial interest and has captivated researchers and enthusiasts alike is the generation of artificial faces. With the advent of Generative Adversarial Networks (GANs), a novel and powerful approach has emerged to create highly realistic and visually compelling synthetic faces.

The ability to generate artificial faces holds immense potential, spanning a wide range of applications such as video games, virtual reality, film production, facial recognition systems, and even human-computer interaction. GANs, a class of deep learning models, have revolutionized the field of image synthesis by enabling the creation of photorealistic images that are nearly indistinguishable from real ones. They have significantly advanced the state-of-the-art in generating facial images, overcoming many challenges and limitations of previous techniques.

This chapter provides an in-depth exploration of the techniques and methodologies employed in generating artificial faces using GANs. We will delve into the fundamental concepts and the underlying principles that enable the generation of convincing and diverse facial images.

Furthermore, we will investigate the challenges faced in generating artificial faces. We will examine a GAN variant called conditional GAN and delve into its unique feature of controllable face synthesis. This chapter aims to provide readers with a comprehensive overview of artificial face generation, ultimately pushing the boundaries of what is possible in computer vision and human-computer interaction.

## [Structure](#toc.xhtml_zh151)

This chapter will cover the following topics:

*   Conditional generative adversarial networks
*   Architecture and training of cGANs
*   Applications of cGANs
*   Understanding the data
*   Building the model
*   Training the cGAN model
*   Generate and plot the output

## [Objectives](#toc.xhtml_zh152)

This chapter demonstrates the implementation of a Conditional Generative Adversarial Network (cGAN) to create synthetic face images of a specific age category. The chapter aims to explore the capabilities of cGANs in generating realistic and diverse face images while conditioning the generation process on age labels. This chapter will introduce the concept of cGANs and describe how cGANs differ from traditional GANs. It will present the architecture of the conditional GAN to be developed in TensorFlow 2, comprising the generator and discriminator networks. It will also discuss the rationale behind the chosen architecture and any modifications made to accommodate age conditioning. Furthermore, the chapter will guide us through training cGANs using appropriate loss functions, optimizers, and data pipelines and demonstrate how to use the trained cGAN to generate artificial face images of a given age category.

## [Conditional generative adversarial networks](#toc.xhtml_zh153)

One significant extension of the GAN framework is the cGAN^([1](#chap14.xhtml_footnote-004)), which introduces the concept of conditional generation. We learned in Chapter 13, Learn to Build GAN Models, that a standard GAN consists of two primary components: a generator and a discriminator. The generator takes random noise as input and generates synthetic data, while the discriminator aims to distinguish between real and fake data. The generator and the discriminator are trained simultaneously in a two-player minimax game, where the generator tries to fool the discriminator, and the discriminator strives to correctly classify real and fake data.

A cGAN extends the conventional GAN architecture by incorporating additional information into the generator and discriminator. This extra information, known as conditioning variables, allows us to control the generation process and produce desired outputs. These conditioning variables can be any auxiliary information, such as class labels, text descriptions, or input images.

## [Architecture and training of cGANs](#toc.xhtml_zh154)

In a cGAN, the generator and discriminator architectures are modified to accommodate the conditioning variables. The generator receives random noise and the conditioning variables as inputs, generating samples conditioned on the provided information. The discriminator, in turn, takes real or generated samples along with the corresponding conditioning variables and classifies their authenticity. The architecture of cGAN is shown in Figure 14.1, taken as it is from the original cGAN paper:

![](images/Figure_14.1.png)

Figure 14.1: The cGAN architecture

During training, the objective is to optimize the generator and discriminator networks. The generator aims to generate samples that are not only realistic but also conditioned appropriately. Conversely, the discriminator learns to distinguish between real and fake samples while considering the conditioning variables. Through an iterative process, the generator and discriminator networks become increasingly adept at producing conditioned outputs that closely resemble the target distribution.

## [Applications of cGANs](#toc.xhtml_zh155)

There are many real-life applications of the cGANs. Some of them are explained below:

*   Image-to-image translation: cGANs excel at transforming images from one domain to another while preserving specific attributes. For instance, they can convert sketches to realistic images, transform day-time scenery into night-time scenes, or even turn horses into zebras based on the provided conditioning variables.

The generator takes in an input image from one domain (a grayscale image) and a conditional input (a label map or a partial target image). It generates an output image in the target domain. The discriminator also takes in the output image and the same conditional input used for the generator. It then attempts to distinguish between the generated output and real images from the target domain. Examples of image-to-image translation are shown below, which are taken from the paper^([2](#chap14.xhtml_footnote-003)) authored by Phillip Isola et al.:

![](images/Figure_14.2.png)

Figure 14.2: Image-to-image translation using cGAN

*   Semantic image synthesis: By conditioning the generator on class labels or textual descriptions, cGANs enable the generation of images that align with specific semantic concepts. This has wide-ranging applications in the domain of computer vision, including generating images of different object categories or even creating unique compositions based on textual input. In text-to-image synthesis, a conditional GAN takes a textual description as the conditioning input and generates an image corresponding to that description. Examples of text-to-image translation are shown below, which are taken as it is from the paper^([3](#chap14.xhtml_footnote-002)) authored by Scott Reed et al.:

![](images/Figure_14.3.png)

Figure 14.3: Text-to-image translation using cGAN

*   Interactive image generation: cGANs can be employed in interactive applications where users can control the generation process through conditioning variables. For instance, users can adjust the attributes of generated faces, such as age, gender, or emotions, providing a customizable and interactive experience.
*   Data augmentation: By conditioning the generator on specific attributes, cGANs can be utilized for data augmentation in training machine learning models. The generator takes the conditioning information and produces synthetic data samples, while the discriminator tries to distinguish between real and generated data, considering both the data and the conditioning information. The conditioning information for the synthetic samples needs to be consistent with the desired characteristics to augment. This helps to diversify the training data and improve the robustness and generalization of the models.

cGANs have demonstrated remarkable capabilities in generating realistic and conditioned outputs. In this chapter, we will discover how to develop a conditional generative adversarial network for generating artificial faces targeting different age groups. By incorporating conditioning variables into the generator and discriminator architectures, cGANs allow for precise control over the generated samples. As the field of cGANs continues to evolve, we can expect even more sophisticated and diverse applications, further blurring the line between the real and the synthetic in the world of artificial intelligence.

## [Understanding the data](#toc.xhtml_zh156)

To develop the cGAN mode for generating artificial faces, we will use the IMDB-WIKI face images^([4](#chap14.xhtml_footnote-001),[5](#chap14.xhtml_footnote-000)). The IMDB-WIKI Face Images with Age and Gender Labels dataset, available at ETH Zurich, is a comprehensive and widely used dataset in computer vision. It consists of a large collection of facial images and corresponding age and gender labels, making it a valuable resource for various tasks such as age estimation, gender classification, and face recognition. This dataset combines two existing datasets, the IMDb dataset and the Wikipedia dataset, to create a diverse and extensive collection of face images. The homepage of the dataset is https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/. We will use only the face images from Wikipedia, which is almost 1 GB in size. The website provides a Matlab (.mat) file containing all the meta information about the images. The meta information contains:

*   dob: date of birth
*   photo_taken: the year when the photo was taken.
*   full_path: path to the image file.
*   gender: 0 for female and 1 for male, NaN if unknown.
*   name: name of the celebrity.
*   face_location: location of the face.
*   face_score: detector score (the higher, the better). Inf implies that no face was found in the image.
*   second_face_score: detector score of the face with the second highest score. This is useful to ignore images with more than one face. This score is NaN if no second face was detected.

The dataset covers a wide range of ages, starting from newborns to elderly individuals, and encompasses a diverse set of individuals from different ethnicities, genders, and backgrounds. The images are sourced from publicly available IMDb and Wikipedia pages, providing a rich and varied representation of faces from different domains. In this dataset, each face image is associated with an age label, representing the approximate age of the individual when the image was taken. Along with age labels, the dataset also includes gender labels for each face image. This facilitates gender classification tasks and allows for exploring gender-related characteristics in facial images. This dataset serves as a valuable asset, enabling advancements in the understanding and analysis of facial images.

### [Preprocessing metadata](#toc.xhtml_zs103)

To start working on the face-generating application, we need to import the necessary libraries as shown in the following code:

1. import numpy as np

2. import pandas as pd

3. import tensorflow as tf

4. import scipy.io

5. from datetime import datetime, timedelta

6. import matplotlib.pyplot as plt

From the home page of the IMDB-WIKI face data, we can copy the location of the WIKI faces-only dataset as  https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/static/wiki_crop.tar. We need to get the dataset by the wget command. Then, we can extract the data from the tar archive file. Refer to the following code:

1. !wget -qq https://data.vision.ee.ethz.ch/cvl/rrothe/imdb-wiki/static/wiki_crop.tar

2. !tar -xf wiki_crop.tar

Once the above code is executed, we can see the wiki_crop  directory present in the left-hand side panel of the session files storage.

The wiki_crop  directory contains a Matlab file called wiki.mat  that contains the metadata of the image files. We will use the loadmat() function from scipy.io to read the Matlab file. Refer to the following code:

1. metadata = scipy.io.loadmat("wiki_crop/wiki.mat")

As shown in the code above, the variable metadata  contains the contents of the  wiki.mat file. The data is loaded as a dictionary from which we can access the data using the key called "wiki". We will extract the values of "dob",  "photo_taken",  "full_path", "name",  "face_score",  and  "second_face_score"  and create a pandas DataFrame from them. Refer to the following code:

1. df = pd.DataFrame(columns=["dob", "photo_taken", "full_path", "name", "face_score", "second_face_score"])

2. df["dob"] = metadata["wiki"][0, 0]["dob"][0]

3. df["photo_taken"] = metadata["wiki"][0, 0]["photo_taken"][0]

4. df["full_path"] = ["wiki_crop/"+i[0] for i in metadata["wiki"][0, 0]["full_path"][0]]

5. df["name"] = metadata["wiki"][0, 0]["name"][0]

6. df["face_score"] = metadata["wiki"][0, 0]["face_score"][0]

7. df["second_face_score"] = metadata["wiki"][0, 0]["second_face_score"][0]

As shown in the code above, we extracted the metadata using the key wiki. There are nested arrays, and then we got the values to insert into respective columns of the pandas DataFrame. Creating a pandas DataFrame will make the data manipulation part easy.

We need to keep the images having a single face. That means we will keep only the images with second_face_score as NaN. Refer to the following code:

1. df = df[df["second_face_score"].isna()]

Right now, if we check the shape of the DataFrame df  by running df.shape,  we should see that there are 58232 rows.

There are some images with no face detected, and they have the face_score  as -Inf or negative infinity. Since negative infinity is the lowest possible value, it is also the minimum value of the column face_score. If we consider the rows having face_score  greater than its minimum value, we can eliminate the images with no face detected. Refer to the following code:

1. df = df[df["face_score"] > min(df["face_score"])]

We will now calculate the age of the person in the photo by getting the difference between the date of birth and the photo taken. We will create a function to get the difference. Refer to the following code:

1. def get_age(taken, dob):

2.   birth = datetime.fromordinal(int(dob)) + timedelta(days=dob%1) - timedelta(days = 366)

3.   if birth.month < 7:

4. return taken - birth.year

5.   else:

6. return taken - birth.year - 1

7. df["age"] = df.apply(lambda x: get_age(x["photo_taken"], x["dob"]), axis=1)

As shown in the code above, the get_age()  function calculates the person’s age based on a given numerical representation of the date of birth (dob). Line #2 first converts the dob value to an integer and extracts the date part (year, month, and day). By dob % 1,  we calculated the fractional part of the dob, which represents the time within the day (hours, minutes, seconds, etc.). The timedelta(days=366) is subtracted to account for a leap year. We applied this get_age()  function to df  and created a new column called "age"  to hold the returned values.

There are some wrong values in the dob  and photo_taken  columns. Hence, some age values are calculated wrongly. We can filter the df  based on a realistic range (0 to 100) of the age value. Refer to the following code:

1. df=df[(df.age<100) & (df.age>0)]

We will now categorize the age value into different groups. We will write a function called get_age_group()  to implement that logic. Refer to the following code:

1. def get_age_group(age):

2.   if 0 < age <= 18:

3. return 0

4.   elif 19 < age <= 29:

5. return 1

6.   elif 30 < age <= 39:

7. return 2

8.   elif 40 < age <= 49:

9. return 3

10.   elif 50 < age <= 59:

11. return 4

12.   else:

13. return 5

14. df["age_group"] = df["age"].map(get_age_group)

As shown in the above code, we mapped the function get_age_group()  to the age  column of df and created a new column called "age_group"  with the returned values. We will use these age categories as the target variable in our conditional GAN model. As given in the above code, there will be six categories in the target variable - 0, 1, 2, 3, 4, and 5.

For faster training, we may further reduce the training data size by considering only the images having a significant face_score  value. Refer to the following code:

1. df = df[df["face_score"] > 3.23]

As shown above, we only considered the rows having face_score  greater than 3.23\. This is an optional step to consider a smaller dataset for faster training. We may skip this step and go ahead with the full dataset, too. After performing this step, there should be 20104 rows in df.

## [Building the model](#toc.xhtml_zh157)

We can now start building the conditional GAN model. First, we will define some constants to be used in the cGAN components. Refer to the following code:

1. BATCH_SIZE = 128

2. IMAGE_SHAPE = (64,64,3)

3. NUM_OF_CLASSES = 6

4. LATENT_DIM = 100

5. EPOCHS = 50

As shown above, line #3 defines the number of classes as 6 since there are only six possible categories in our target variable age_group.

### [Discriminator](#toc.xhtml_zs104)

The discriminator network acts as a binary classifier, distinguishing between the real and generated samples. Its primary objective is to correctly classify the inputs and provide feedback to the generator on improving its outputs. We will write a function called create_discriminator() to define the architecture of the discriminator. Refer to the following code:

1. def create_discriminator():

2.   inputs_label = tf.keras.Input(shape=(1,))

3.   x = tf.keras.layers.CategoryEncoding(num_tokens=NUM_OF_CLASSES, output_mode="one_hot")(inputs_label)

4.   units = IMAGE_SHAPE[0] * IMAGE_SHAPE[1]

5.   x = tf.keras.layers.Dense(units)(x)

6.   labels = tf.keras.layers.Reshape((IMAGE_SHAPE[0], IMAGE_SHAPE[1], 1))(x)

7.  

8.   inputs_image = tf.keras.layers.Input(shape=IMAGE_SHAPE)

9.   x = tf.keras.layers.Concatenate()([inputs_image, labels])

10.   x = tf.keras.layers.Conv2D(128, (3,3), strides=(2,2), padding='same')(x)

11.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

12.   x = tf.keras.layers.Dropout(0.4)(x)

13.   x = tf.keras.layers.Conv2D(128, (3,3), strides=(2,2), padding='same')(x)

14.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

15.   x = tf.keras.layers.Dropout(0.4)(x)

16.   x = tf.keras.layers.Flatten()(x)

17.   outputs = tf.keras.layers.Dense(1, activation='sigmoid')(x)

18.  

19.   model = tf.keras.Model([inputs_image, inputs_label], outputs)

20.   opt = tf.keras.optimizers.Adam(learning_rate=0.0002, beta_1=0.5)

21.   model.compile(loss='binary_crossentropy', optimizer=opt, metrics=['accuracy'])

22.   return model

As shown in the above code, the discriminator’s architecture has convolution layers to extract the features of the image data. This discriminator is conditioned on additional information (labels) to make the distinction. Line #2 feeds the label data as a single scalar input. Line #3 performs “one_hot” category encoding on the label input using the tf.keras.layers.CategoryEncoding layer. For example, since there are 6 classes, the label “3” will be converted to [0, 0, 0, 1, 0, 0]. Line #5 takes the one-hot encoded label and converts it into a dense representation. Line #6 reshapes the dense representation of the label into the same shape as the input image but with an additional channel (1). This allows the label information to be concatenated with the image data later. Line #8 reads the input images, and line #9 combines the image data with the label information along the channel dimension. It concatenates the image and labels to create a joint representation. The rest of the layers are straightforward and consist of convolutional operations. Finally, we used a dense layer in line #17, having a single neuron to perform the binary classification.

### [Generator](#toc.xhtml_zs105)

We will define the architecture for our cGAN model. In conditional GANs, the generator takes additional conditional input, such as class labels, along with the noise vector to generate samples that belong to specific classes. Refer to the following code:

1. def create_generator():

2.   inputs_label = tf.keras.Input(shape=(1,))

3.   x = tf.keras.layers.CategoryEncoding(num_tokens=NUM_OF_CLASSES, output_mode="one_hot")(inputs_label)

4.   units = 16 * 16

5.   x = tf.keras.layers.Dense(units)(x)

6.   labels = tf.keras.layers.Reshape((16, 16, 1))(x)

7.  

8.   inputs_lat = tf.keras.Input(shape=(LATENT_DIM,))

9.   units = 128 * 16 * 16

10.   x = tf.keras.layers.Dense(units)(inputs_lat)

11.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

12.   latent = tf.keras.layers.Reshape((16, 16, 128))(x)

13.   

14.   x = tf.keras.layers.Concatenate()([latent, labels])

15.   x = tf.keras.layers.Conv2DTranspose(128, (4,4), strides=(2,2), padding='same')(x)

16.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

17.   x = tf.keras.layers.Conv2DTranspose(128, (4,4), strides=(2,2), padding='same')(x)

18.   x = tf.keras.layers.LeakyReLU(alpha=0.2)(x)

19.   outputs = tf.keras.layers.Conv2D(3, (7,7), activation='tanh', padding='same')(x)

20.   model = tf.keras.Model([inputs_lat, inputs_label], outputs)

21.   return model

As shown in the above code, the generator has two input layers:

*   inputs_label: This is the input layer for the class labels. It expects a single integer representing the class label.
*   inputs_lat: This is the input layer for the noise vector (latent space). It has the shape of the dimension of the noise vector.

Similar to the discriminator model, here we used the CategoryEncoding layer to encode the class labels into one-hot vectors. After the one-hot encoding, we used a dense (fully connected) layer to map the one-hot vectors to a 16x16 grid with one channel. This grid will be later concatenated with the latent vector.

We passed the noise vector (inputs_lat) through a dense layer to map it to a 16x16 grid with 128 channels. Both the 16x16 grids from the latent vector and the labels are concatenated along the channel dimension, resulting in a 16x16 grid with 129 channels.

We applied transposed convolutions to the concatenated data to upscale the input grid to a larger size while learning the patterns and structure required to generate realistic images. Finally, we applied a convolution operation to generate the output with 3 channels (corresponding to RGB channels in an image).

This generator architecture takes noise vectors and class labels as inputs and generates synthetic images that belong to the specified classes. The discriminator and generator work together in the conditional GAN framework, with the goal of the generator learning to generate images that can fool the discriminator into classifying them as real samples.

### [The final cGAN model](#toc.xhtml_zs106)

We can now combine the discriminator and the generator defined above and create the overall cGAN model. Refer to the following code:

1. def create_cgan(g_model, d_model):

2.   d_model.trainable = False

3.   gen_noise, gen_label = g_model.input

4.   gen_output = g_model.output

5.   gan_output = d_model([gen_output, gen_label])

6.   model = tf.keras.Model([gen_noise, gen_label], gan_output)

7.   opt = tf.keras.optimizers.Adam(learning_rate=0.0002, beta_1=0.5)

8.   model.compile(loss='binary_crossentropy', optimizer=opt)

9.   return model

The above code defines a cGAN by combining a generator and a discriminator. We first set the discriminator to non-trainable. During the training of the cGAN, we only want to update the generator’s weights and keep the discriminator’s weights fixed. This is because we pre-train the discriminator to distinguish between real and fake samples before training the generator.

We passed the generated images along with their corresponding class labels as inputs to the discriminator model. The output of this operation represents the discriminator’s probability of classifying the generated images as real.

The cGAN model created by this function is trained to generate synthetic images corresponding to specific class labels. By combining the generator and the discriminator, the cGAN learns to generate realistic images that match the specified class distributions.

### [Loading dataset](#toc.xhtml_zs107)

Earlier we downloaded the WIKI face dataset, extracted the metadata, and preprocessed the metadata in a pandas DataFrame. Now is the time to define a TensorFlow dataset and load the image data. We will define two functions for preprocessing and loading the image data as a dataset. Refer to the following code:

1. def preprocess_data(img_path, trainy):

2.   img = tf.io.read_file(img_path)

3.   img = tf.io.decode_jpeg(img, channels=3)

4.   img = tf.image.resize(img, (IMAGE_SHAPE[0], IMAGE_SHAPE[1]))

5.   img = (img - 127.5) / 127.5

6.   return [img, trainy]

7.  

8. def create_dataset(images, trainy):

9.   dataset = tf.data.Dataset.from_tensor_slices((images, trainy))

10.   dataset = dataset.map(preprocess_data, num_parallel_calls=tf.data.AUTOTUNE)

11.   dataset = dataset.shuffle(BATCH_SIZE*8).batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)

12.   return dataset

The create_dataset() function defined above takes the image file paths and the labels (age_group) as inputs and creates a TensorFlow dataset. We then mapped the preprocess_data()  function to the dataset. This function reads the actual image file from the given file path, resizes it to a fixed dimension, and normalizes the pixel values to be between -1 and 1\. Dataset’s shuffle, batch, and prefetch methods are defined with corresponding values.

### [Creating latent points and fake data](#toc.xhtml_zs108)

We will define two functions to generate latent points and fake data. These functions will be utilized during the training process. Refer to the following code:

1. def create_latent_points(n_samples):

2. x_input = np.random.randn(LATENT_DIM * n_samples)

3. z_input = x_input.reshape(n_samples, LATENT_DIM)

4. labels = np.random.randint(0, NUM_OF_CLASSES, n_samples)

5. return [z_input, labels]

6.  

7. def create_fake_data(generator):

8. z_input, labels_input = create_latent_points(BATCH_SIZE)

9. images = generator.predict([z_input, labels_input])

10. y = np.zeros((BATCH_SIZE, 1))

11. return [images, labels_input], y

The above-provided code contains two functions related to creating latent points (random noise vectors and corresponding class labels) and generating fake data using the generator model. The create_latent_points() function creates random latent points and random class labels from normal distributions.

The create_fake_data() function generates fake data using the generator model of the cGAN. The generator takes noise vectors and class labels as inputs and generates synthetic images. It also creates a corresponding batch of target labels as an array of zeros. In the context of GANs, this batch of zero labels represents that the generated images are fake (not real samples). Overall, these functions play a crucial role during the cGAN’s training to improve the generator’s ability to produce more realistic samples.

## [Training the cGAN model](#toc.xhtml_zh158)

The cGANs are trained by the process known as adversarial learning. We will write a function to train the cGAN model. Refer to the following code:

1. def train(g_model, d_model, gan_model, dataset):

2.   for i in range(EPOCHS):

3. for batch in dataset:

4. if batch[0].shape[0] < BATCH_SIZE:

5. continue

6. X_real = batch[0]

7. labels_real = batch[1]

8. y_real = np.ones((BATCH_SIZE, 1))

9. real_data_loss, _ = d_model.train_on_batch([X_real, labels_real], y_real)

10.  

11. [X_fake, labels], y_fake = create_fake_data(g_model)

12. fake_data_loss, _ = d_model.train_on_batch([X_fake, labels], y_fake)

13.  

14. [z_input, labels_input] = create_latent_points(BATCH_SIZE)

15. y_gan = np.ones((BATCH_SIZE, 1))

16.  

17. gan_loss = gan_model.train_on_batch([z_input, labels_input], y_gan)

18. print("d1={0:.3f}, d2={1:.3f} g={2:.3f}".format(real_data_loss, fake_data_loss, gan_loss))

19.   g_model.save('cgan_generator.h5')

The above code implements the training loop for the cGAN. The training function takes four arguments: the generator model, the discriminator model, the cGAN model (combining both the generator and discriminator), and the training dataset iterable through batches of real data.

For the number of epochs specified for training, the function iterates over each batch in the training dataset. If the batch size is smaller than the defined BATCH_SIZE, it skips the current batch. This condition is used to ensure that the batch size is consistent. Line #8 creates a NumPy array y_real with ones to be used as the target output for the discriminator when training on real data samples. We trained the discriminator on real data samples along with their labels. The real_data_loss stores the discriminator loss during this training step, and "_" is used to discard the second return value (metric).

The function create_fake_data()  generates fake data samples using the generator and assigns corresponding labels to these fake samples. It also creates a NumPy array  y_fake with zeros to be used as the target output for the discriminator when training on fake data samples.

We then trained the discriminator on the fake data samples and their labels. The fake_data_loss stores the discriminator loss during this training step.

In line #14, the create_latent_points() function generates random latent points and corresponding labels as input to the generator. Line #15 creates a NumPy array with ones to be used as the target output for the cGAN during training.

We then trained the cGAN model using the random latent points and labels as input to the generator.

Finally, we saved the trained generator model to a file named "cgan_generator.h5" once the training loop was completed.

We can now call the above-mentioned training function to train the cGAN model. Refer to the following code:

1. d_model = create_discriminator()

2. g_model = create_generator()

3. gan_model = create_cgan(g_model, d_model)

4. dataset = create_dataset(np.array(df["full_path"]), np.array(df["age_group"]))

5. train(g_model, d_model, gan_model, dataset)

As shown in the code above, we created the discriminator, generator, and GAN model. We called the create_dataset()  function to build the TensorFlow dataset from the image files. We called the train()  function with the required input arguments to train the model.

## [Generate and plot the output](#toc.xhtml_zh159)

Once the training process is completed, we can use the trained generator to generate fake faces specifying the target age category. We will generate 36 fake faces and plot them. Refer to the following code:

1. model = tf.keras.saving.load_model('cgan_generator.h5')

2. latent_points, labels = create_latent_points(36)

3. labels = np.asarray([x for _ in range(6) for x in range(6)])

4. X = model.predict([latent_points, labels])

5. X = (X + 1) / 2.0

The above code snippet loads the trained generator model from the saved file cgan_generator.h5  using load_model() function. It then generates 36 synthetic data samples by providing 36 random latent points and specifying corresponding labels. These labels are manually set sequentially from 0 to 5, creating a grid pattern.

In line #4, the loaded generator model generates new data samples based on the provided random latent points and corresponding labels. After generating the samples, line #5 scales the data to a range between 0 and 1\. The cGAN generator model outputs data from -1 to 1, typical for GANs. To bring the data back to a more standard range of 0 to 1, this line performs a simple scaling operation.

| Note: Saving and loading the model to and from the h5 file is not compulsory. The above-mentioned training() function may also return the g_model instead of saving. The training process is long-running, so saving the model to a file is convenient. |

We can plot the grid of 36 fake faces using the following code:

1. def create_plot(examples, n):

2. for i in range(n * n):

3. plt.subplot(n, n, 1 + i)

4. plt.axis('off')

5. plt.imshow(examples[i, :, :])

6.   plt.show()

7.  

8. create_plot(X, 6)

As shown above, the create_plot()  function uses the generated samples. We also passed a value n  to create the required plot for the grid. The output is shown below:

![](images/Figure_14.4.png)

Figure 14.4: The generated face images

All the images shown in the figure above are generated by the cGAN model and do not exist in the dataset. Though these are synthetic faces of the given age categories, the generated data may be unrealistic. We can try some strategies to enhance the output quality of cGANs:

*   Deeper and more complex architectures for the generator and discriminator can help the model learn intricate features and details, leading to higher-quality outputs. Techniques like normalization (batch normalization, instance normalization, etc.) and skip connections can be beneficial.
*   Instead of using a standard binary cross-entropy loss for the discriminator, we may consider using a feature-matching loss. Feature matching involves matching the statistics (mean and covariance) of the real and generated image’s intermediate features. This can lead to more stable training and higher-quality outputs.
*   While training the discriminator, we can use label smoothing by assigning values slightly less than 1 to real samples and slightly more than 0 to fake samples. This can reduce the risk of the discriminator overfitting the labels and lead to more diverse and realistic generated samples. We may also try one-sided label smoothing, where only the real labels are smoothed, not the fake labels. This can prevent the discriminator from being too confident about its decisions and encourage the generator to produce more diverse and realistic samples. One way of generating smoothed labels in TensorFlow is given below:

1. y_real = np.ones((BATCH_SIZE, 1)) * 0.9

2. y_fake = np.zeros((BATCH_SIZE, 1)) + 0.1

*   Data augmentation techniques, like rotation, scaling, or flipping, to both real and generated data during training can increase the diversity of samples and improve the model’s ability to generate more realistic and varied outputs.
*   Gradually increasing the resolution of generated images during training (progressive growing) may improve the overall quality of the output.
*   Ensure the training dataset is balanced and contains sufficient examples for each class. Imbalanced data can lead to biased generation towards dominant classes and neglect of the less frequent ones. The age_group-wise distribution of the images in our dataset is shown in the following figure:

![](images/Figure_14.5.png)

Figure 14.5: The distribution of age group

*   Using ensemble methods by training multiple cGAN models and averaging their outputs can improve the diversity and quality of the generated samples.

It is important to note that the effectiveness of these techniques can depend on the specific dataset, problem domain, and other factors. Therefore, it is recommended to experiment with different combinations of these strategies and hyperparameters to find the best approach for a particular cGAN application.

## [Conclusion](#toc.xhtml_zh160)

In this chapter, we explored the powerful capabilities of GANs in generating artificial faces. Specifically, we focused on implementing a conditional GAN to create fake face images belonging to a specified age category. Throughout the chapters, we witnessed the transformation of theoretical concepts into practical applications, enabling us to witness the birth of entirely new faces from a mathematical framework.

Our journey began by understanding the underlying principles of conditional GANs and discovering their unique ability to control the generated data based on additional input information. This breakthrough allowed us to create customized face images tailored to specific age categories, showcasing the true power of conditional synthesis. We navigated the nuances of data manipulation, data preprocessing, architecture design, and optimization techniques, all of which were essential for the success of our conditional GAN model. Through careful experimentation and iteration, we honed our model to produce synthetic faces.

As we arrive at the closing chapter of this book, we reflect on the profound impact of neural networks on artificial intelligence. Throughout the chapters of this book, readers have explored various cutting-edge topics, ranging from vision models and natural language processing to transformers, image captioning, and GANs.

As we conclude this book, it is evident that artificial intelligence is an ever-evolving field brimming with possibilities and potential. From the promise of AI-driven medical diagnostics to the boundless creativity of AI-generated art, the impact of these technologies is far-reaching and transformative. While we celebrate the strides made in AI, it is crucial to acknowledge that this is merely the beginning. The path ahead will undoubtedly be paved with breakthroughs, challenges, and ethical considerations. As AI continues to shape our world, researchers, practitioners, and policymakers need to collaborate and ensure responsible development, transparency, and fairness in AI systems.

In parting, we hope this book has ignited your passion for artificial intelligence and empowered you to contribute to the exciting future of AI. Whether you are a student, a researcher, or an AI enthusiast, the knowledge gained from this exploration serves as a solid stepping stone to continue your journey into the captivating world of artificial intelligence. As we embark on the next chapter of AI’s evolution, let curiosity, creativity, and ethical consciousness be our guiding beacons. The possibilities are limitless, and the future of AI is in our hands.

## [Points to remember](#toc.xhtml_zh161)

*   cGANs provide a powerful framework for generating data with specific attributes or characteristics. They enable control over the generated output by providing conditional information to the generator and discriminator networks.
*   The cGAN architecture consists of the generator and the discriminator. They can be trained with conditional variables.
*   We developed a cGAN model and trained it to generate synthetic face images.

## [References](#toc.xhtml_zh162)

*   TensorFlow CategoryEncoding layer official documentation: https://www.tensorflow.org/api_docs/python/tf/keras/layers/CategoryEncoding
*   AI-generated fake faces: https://thispersondoesnotexist.com/

* * *

[1](#chap14.xhtml_footnote-004-backlink) Mehdi Mirza and Simon Osindero. “Conditional generative adversarial nets.” arXiv preprint arXiv:1411.1784 (2014).

[2](#chap14.xhtml_footnote-003-backlink) Phillip Isola, Jun-Yan Zhu, Tinghui Zhou, and Alexei A. Efros. “Image-to-image translation with conditional adversarial networks.” In Proceedings of the IEEE conference on computer vision and pattern recognition, pp. 1125-1134\. 2017\.

[3](#chap14.xhtml_footnote-002-backlink) Scott Reed, Zeynep Akata, Xinchen Yan, Lajanugen Logeswaran, Bernt Schiele, and Honglak Lee. “Generative adversarial text to image synthesis.” In International conference on machine learning, pp. 1060-1069\. PMLR, 2016.

[4](#chap14.xhtml_footnote-001-backlink) Rasmus Rothe, Radu Timofte, and Luc Van Gool. “Deep expectation of real and apparent age from a single image without facial landmarks.” International Journal of Computer Vision 126, no. 2-4 (2018): 144-157.

[5](#chap14.xhtml_footnote-000-backlink) Rasmus Rothe, Radu Timofte, and Luc Van Gool. “Dex: Deep expectation of apparent age from a single image.” In Proceedings of the IEEE international conference on computer vision workshops, pp. 10-15\. 2015.

**Join our book's Discord space**

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/Discord.png)

# [Index](#toc.xhtml_zc15)

## Symbols

1-Dimensional Convolutional Neural Networks (1D CNNs)

about

advantages

building

training

__init__ function

## A

adversarial learning

AlexNet

Anaconda distribution

reference link

Anaconda Navigator

anchor boxes

ANN model

building

compiling

evaluating

fitting

functional API, using

image pre-processing

loss and metrics values, plotting

model subclassing, using

sequential API, using

trainng

arithmetic operators

Artificial Intelligence (AI)

Artificial Neural Network (ANN)

about

activation function

backpropagation algorithm

basics

deep neural network

loss function

machine learning model

optimizer

attention-based model

creating

attention layer

custom attention layer, using

implementing

TensorFlow’s attention layer, implementing

Augmented Reality (AR)

Automated Speech Recognition (ASR)

average precision (AP)

## B

backpropagation algorithm

Backpropagation Through Time (BPTT)

batch normalization

Bidirectional Encoder Representations from Transformers (BERT)

bidirectional RNN

about

image captioning

natural language processing (NLP)

speech recognition

binary cross-entropy (BCE)

Bootstrapping Language-Image Pre-training (BLIP)

break statement

## C

caption-generating model

attention-based model, creating

evaluating

LSTM-based model, creating

training

transformer-based model, creating

Central Processing Unit (CPU)

CFPB complaint database

CIFAR-10 dataset

reference link

class inheritance

Cloud

CNN architecture

about

convolution layer

fully connected layer

pooling layer

ReLu layer

CNN model architecture

creating

evaluating

overfitting, reducing

training

Colab Notebooks

comma separated value (CSV)

comparison operators

Conditional Generative Adversarial Network (cGAN)

about

applications

architecture

building

dataset, loading

defining

discriminator

fake data, creating

generator

latent points, creating

training

conditional statement, keywords

elif statement

else statement

if statement

Consumer Financial Protection Bureau (CFPB)

continue statement

Continuous Bag of Words (CBOW)

Convolutional Neural Network (CNN)

convolution layer

about

filter

kernel

padding

striding

custom attention layer

using

custom image

using

custom transformer layer

creating

## D

data

data augmentation

data cleaning

data loading

data manipulation

with Python Pandas

data pre-processing

dataset

downloading

decoder

Deep Convolutional Generative Adversarial Network (DCGAN)

about

characteristics

deep neural network

Deep Neural Networks (DNN)

dropout

## E

encoder

evaluation metrics

about

average precision (AP)

F1 score

mean average precision (MAP)

precision and recall

precision-recall curve

receiver operating characteristic (ROC) curve

## F

F1 score

Feature Pyramid Network (FPN)

Flickr8k dataset

components

Flickr8K dataset

about

test set

training

validation set

for loop

fractionally strided convolutions

fully connected layer

functional API

using

## G

GAN architecture

about

discriminator

generator

GAN model

building

Gated Recurrent Unit (GRU) model

about

building

generalization techniques

about

overfitting, handling

underfitting, handling

Generative Adversarial Networks (GANs)

about

challenges

overview

training

Generative Image-to-text Transformer (GIT)

generative models

generative pre-trained transformers (GPT)

about

using, from Hugging Face

using, from OpenAI

GitHub

Google Colab, using

reference link

Global Vectors (GloVe)

about

using, in word embeddings

GloVe word embeddings

using

Google Colab

about

using

using, with GitHub

Google Drive

mounting

mouting

Graphics Processing Unit (GPU)

ground truth bounding box

## H

Histogram of Oriented Gradients (HOG)

Hugging Face

generative pre-trained transformers (GPT), using

pre-trained captioning model, using

hyperparameter tuning

## I

identity operators

image and text data

preparing

pre-trained model, building for captioning

pre-trained model, building for image processing

image captioning

about

challenges

domains

methods and approach

image classification

about

with pre-trained models

image pre-processing

image-to-image translation

image-to-text application

building, with TensorFlow 2

image-to-text intuition

inception network

indentation

interactive image generation

intersection area

Intersection over Union (IoU)

intra-attention

IoU calculation

## J

Jaccard index

join() function

## K

Keras

key vector

Kullback-Leibler (KL)

## L

language model

Large Language Model (LLM)

Lasso regression

layers

using, from TensorFlow model

LeNet

len() function

local environment

localization

local lab environment

setting up

logical operators

Long Short-Term Memory (LSTM)

about

basic structure

building

building, with TensorFlow

loss function

lower() function

LSTM-based model

creating

## M

many-to-many RNN

many-to-one RNN

Masked Language Model (MLM)

Matplotlib

Mean Absolute Error (MAE)

Mean Absolute Percentage Error (MAPE)

mean average precision (MAP)

Mean Squared Error (MSE)

membership operators

metadata

preprocessing

model subclassing

using

Modified National Institute of Standards and Technology (MNIST)

multi-headed attention

## N

Named Entity Recognition (NER)

Natural Language Processing (NLP)

about

NLTk, using

spaCy, using

Natural Language Toolkit (NLTK)

lemmatization

Part-of-Speech (POS) tagging

stemming

stopwords removal

tokenization

using, for NLP

Neural Network Language Model (NNLM)

neuron

Non-maximum suppression (NMS)

about

benefits

workflow

NumPy

about

matrix multiplication

number generation

reshaping array

transposing array

vectorization

## O

object detection

about

anchor boxes

basics

evaluation metrics

loss function

Non-maximum suppression (NMS)

object detection model

about

single-shot multibox detector (SSD)

object-oriented programming

class

in Python

method

object

OCR application

about

building, with Tesseract

one-to-many RNN

OpenAI

generative pre-trained transformers (GPT), using

Optical Character Recognition (OCR)

overfitting

batch normalization

data augmentation

dropout

handling

model architecture, redefining

reducing

regularization

## P

padding

Pandas

pooling layer

about

average-pooling

max-pooling

precision

precision-recall curve

predicted bounding box

pre-trained captioning model

using, from Hugging Face

pre-trained models

about

building, for captioning

building, for image processing

ResNet50 pre-trained model

using, in image classification

VGG16 pre-trained model

pre-trained transformer

using

pre-trained word embeddings

using

Python

about

conditional statements

Google Colab, using

indentation

loop

object-oriented object-oriented programming

variables

Python data structures

about

dictionary

list

Python function

set

string, revisiting

tuple

Python function

Python Imaging Library (PIL)

Python operators

about

arithmetic operators

comparison operators

identity operators

logical operators

membership operators

Python Pandas

using, in data manipulation

## Q

query vector

## R

range() function

about

syntax

recall

receiver operating characteristic (ROC) curve

Rectified Linear Unit (ReLU)

Recurrent Neural Network (RNN)

about

advantages

basic architecture

building

Region-based Convolutional Neural Network (R-CNN)

about

implementing

You Only Look Once (YOLO)

You Only Look Once (YOLO), implementing

regularization

Lasso regression

Ridge regression

Reinforcement Learning from Human Feedback (RLHF)

ReLu layer

Residual Network (ResNet)

ResNet50 pre-trained model

Ridge regression

RNN architectures

about

building, with TensorFlow

many-to-many RNN

many-to-one RNN

one-to-many RNN

## S

scaled dot-product attention

self-attention mechanism

semantic image synthesis

sequence generation

sequence models

about

bidirectional GRU model

building

GloVe word embeddings, using

image captioning

LSTM model

machine translation

music generation

pre-trained word embeddings, using

sentiment analysis

speech recognition

training

sequential API

using

sigmoid function

Single Shot Detector (SSD)

single-shot multibox detector (SSD)

about

advantages

using

workflow

spaCy library

dependency parsing

lemmatization

named entity recognition

part-of-speech (POS) tagging

similarity

tokenization

using, for NLP

spaCy library, components

Doc object

language class

models

pipeline

StringStore

token object

vocabulary

speech recognition

split() function

standard CNN architecture

about

AlexNet

inception network

LeNet

Residual Network (ResNet)

VGGNet

Stochastic Gradient Descent (SGD)

strided convolutions

striding

## T

Tanh function

TensorBoard

TensorFlow

about

building

dataset

GPU, utilizing

TPU, utilizing

used, for building LSTM

used, for building RNN architectures

word embeddings

TensorFlow 2

used, for building image-to-text application

TensorFlow 2 Detection Model

reference link

tensorflow_hub library

TensorFlow models

layers, using

loading

loading, after training

loading, at training

saving

saving, after training

saving, at training

TensorFlow’s attention layer

implementing

TensorFlow visualization toolkit

Tensor Processing Unit (TPU)

Term Frequency-Inverse Document Frequency (TF-IDF)

Term Frequency (TF)

Tesseract

used, for building OCR application

Tesseract OCR

limitations

text classification

trained generator mode

generating

transformer architecture

about

decoder

encoder

key vector

multi-headed attention

query vector

self-attention mechanism

value vector

transformer-based model

creating

transformer block

custom transformer layer, creating

implementing

layers, using from TensorFlow model

pre-trained transformer, using

## U

underfitting

approaches

handling

union area

upper() function

## V

value vector

Variational Autoencoder (VAE)

about

architecture

building

training

VGG16 pre-trained model

VGGNet

Virtual Reality (VR)

## W

while loop

Word2Vec

Continuous Bag of Words (CBOW)

skip-gram

word embeddings

about

dense

distributed

Global Vectors (GloVe), using

high-dimensional

in TensorFlow

transferable

## Y

You Only Look Once (YOLO)

about

characteristics

implementing