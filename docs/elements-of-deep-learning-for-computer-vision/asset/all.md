![](images/cover.jpg)

![image](images/cover.jpg)

# Elements of
Deep Learning for
Computer Vision

![](images/line.jpg)

# *Explore Deep Neural Network
Architectures, PyTorch, Object
Detection Algorithms, and Computer
Vision Applications for Python Coders*

![](images/line.jpg)

# Bharat Sikka

![](images/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

**FIRST EDITION 2021**

**Copyright © BPB Publications, India**

**ISBN: 978-93-90684-687**

All Rights Reserved. No part of this publication may be reproduced, distributed or transmitted in any form or by any means or stored in a database or retrieval system, without the prior written permission of the publisher with the exception to the program listings which may be entered, stored and executed in a computer system, but they can not be reproduced by the means of publication, photocopy, recording, or by any electronic and mechanical means.

**LIMITS OF LIABILITY AND DISCLAIMER OF WARRANTY**

The information contained in this book is true to correct and the best of author’s and publisher’s knowledge. The author has made every effort to ensure the accuracy of these publications, but publisher cannot be held responsible for any loss or damage arising from any information in this book.

All trademarks referred to in the book are acknowledged as properties of their respective owners but BPB Publications cannot guarantee the accuracy of this information.

**Distributors:**

**BPB PUBLICATIONS**

20, Ansari Road, Darya Ganj

New Delhi-110002

Ph: 23254990/23254991

**MICRO MEDIA**

Shop No. 5, Mahendra Chambers,

150 DN Rd. Next to Capital Cinema,

V.T. (C.S.T.) Station, MUMBAI-400 001

Ph: 22078296/22078297

**DECCAN AGENCIES**

4-3-329, Bank Street,

Hyderabad-500195

Ph: 24756967/24756400

**BPB BOOK CENTRE**

376 Old Lajpat Rai Market,

Delhi-110006

Ph: 23861747

![](images/logo1.jpg)

Published by Manish Jain for BPB Publications, 20 Ansari Road, Darya Ganj, New Delhi-110002 and Printed by him at Repro India Ltd, Mumbai

[www.bpbonline.com](http://www.bpbonline.com/)

# Dedicated to

*My beloved Parents:*

*Shrimati Asha Sikka
Shri Ramesh Kumar Sikka*

*&*

*My Sister:*

*Dr Pooja Arora*

# About the Author

**Bharat Sikka** is a Data Scientist based in Mumbai, India. Over the years, he has worked on implementing algorithms like YOLOv3/v4, Faster-RCNN, Mask-RCNN, among others and is currently working as a Data Scientist at State Bank of India.

He also has a thorough knowledge and understanding of various programming languages such as Python, R, MATLAB and Octave for Machine Learning, Deep Learning, Data Visualization and Analysis in Python, R and through Power BI, Tableau.

Bharat holds a MS in Data Science and Analytics from Royal Holloway, University of London and BTech in Information Technology from Symbiosis International University and has earned multiple certifications including MOOCs on varied fields including machine learning.

He is a science fiction fanatic, loves travelling and a great cook.

# About the Reviewer

**Dr. Khuong** An Nguyen holds a Ph.D, an M.Phil (Cantab), and a B.Sc (Hons) at Royal Holloway University and University of Cambridge. For the past decade, his research has been around navigation and tracking, with an emphasis on contact tracing and healthcare monitoring. Dr Nguyen was awarded "The Most Outstanding Vietnamese Student in the UK" title by Vietnam Embassy in 2014, "The Golden Globe Computer Science Award" (at the age of 15) by Prime Minister Phan Van Khai, and was among 100 scientific advisers for Prime Minister Nguyen Xuan Phuc.

# Acknowledgement

There are a few people I want to thank for the continued and ongoing support they have given me during the writing of this book. First and foremost, I would like to thank my mother for continuously encouraging me to write the book — I could have never completed this book without her support. I thank my sister Dr. Pooja Arora and cousin Atul Bhatia for their continuous support and motivation in writing this book.

Thanks to my friends, who have taken care of me during my hard times and also supported me in writing this book, to Roshni Mathur and Anjali Wisnarama it would have been really difficult for me without your support.

I am grateful to my professors at Royal Holloway University of London for their excellent teaching and efforts that provided me a great educational experience in Data Science and Analytics and my professors at Symbiosis Institute of Technology that gave shape to the engineer in me.

My gratitude also goes to the team at BPB Publications for being supportive enough to provide me good enough time to finish and publish the book, Deep Learning, is a vast and really active area of research where this book covers the computer vision aspect of it and it wouldn’t have been possible to complete the book without the team’s support and acknowledgment.

# Preface

Artificial Intelligence is something that brings curiosity in many people around the world, some find it really interesting and want to understand if human intelligence can be replicated while some feel scared as it may bring something which might be a reason to apocalypse. Scientists, researchers and mathematicians keep debating on AI's consequences but would it really be something that can overpower human intelligence? Some of the biggest scientists believe it can replace humans while some say a pre-cautious way of moving forward in AI could really help humanity better. There have been many ways AI has evolved over time and it has seen defeats, but could this generation AI be really it? AI grabs attention of philosophers around the world, since Intelligence is something for which when a simple definition is required to be framed, it becomes a quite complicated topic to understand(how unintelligent?). We all are curious to understand it more, businesses want to use it more and the expectation of humanity to get better from AI is something enough to make us pursue it more.

This generation AI comes with a statistical learning approach which includes one such really research extensive method known as Deep Learning and this book covers a specific Computer Vision aspect to it. The book includes explanations of the areas in the wide field of Data Science and elaborates how Deep Learning has evolved in the current years for businesses to start trusting and incorporating it. The key focus of this book is to give the reader an easy understanding of Deep Learning firstly, which is then focused towards computer vision using python libraries including PyTorch giving the reader an understanding theoretically and practically.

The book aims to explain the theoretical concepts in a way that the reader from any background having a basic knowledge of mathematic (statistics) and computer programming is able to understand it. The book demonstrates multiple different algorithms based on computer vision including images and videos, which work on basic image processing techniques for the reader to read, understand and implement, while also implementing various complex Deep Learning techniques giving the reader a holistic view of Deep Learning with Computer Vision.

This book dives deep into understanding Deep Learning by providing a background study of its various techniques using its core concepts and summarizing relevant research papers to make the reader understand the origins of the techniques, thereby getting the reader up to date on the research and applications available in the area. The hands-on implementations provided in the book are performed using very simplistic approaches in Python and for any Deep Learning related tasks the book utilizes PyTorch library in Python.

The book starts from by explaining the basics of Data Science, Artificial Intelligence, Machine Learning and Deep Learning by including comparisons and correlations, while also explaining the concepts which lead to the development of Deep Learning and PyTorch for its easy implementations. The book then explains Computer Vision individually, demonstrating different libraries, algorithms and programmes such as face detection and also a fun program on an image which went really viral and puzzled a lot of people, providing versatility while working on different aspects of Computer Vision. The book then progresses towards combining both the concepts of Deep Learning and Computer Vision by explaining the concepts focused specifically in these, dicussing some of the most complex problems using multiple research papers. It then progresses towards one of the most complex problems in the field known as Object Detection, it explains how huge businesses around the world compete to excel in it and how such techniques can be utilized by businesses for their own utilization too. The book finally concludes by explaining another implementation that provides a really easy solution for developing an object detection model at a basic level giving the reader a good understanding of its concepts and implementations.

The primary goal of this book is to contribute in the field of Artificial Intelligence primarily Computer Vision, to motivate readers to research in it and resolve much more world issues that can probably be resolved through AI. Typical target readers will be Deep Learning/Computer Vision researchers and enthusiasts who want to understand the fundamentals and learn how to implement them while also being able to take it at production levels in businesses. The reader should have a good understanding of Python as a programming language and it would be really beneficial if the reader understands Machine Learning basic concepts and how to implement them.

The book consists of five sections, in which the reader will learn the following:

**[Section 1](#p01.xhtml)** is the introductory section of Deep Learning and will explain the basics of Data Science as a field, it will also reflect on how Aritifical Intelligence has grown through the years, what do the terms like learning in Machine Learning and Gradient Descent actually mean and how do neural networks work to provide us Deep Learning. It will explain the basics required for the reader to understand the main key words of the book and help the reader to correlate how systems really gather intelligence. This chapter includes the most theoretical part of the book and also explains how python library from Facebook AI called PyTorch is going to support us throughout the book. This section also includes an implementation of a program to Classify flower species from a very famous Iris dataset using Neural Networks developed on PyTorch, also including more popular libraries such as scikit-learn and numpy.

**[Section 2](#p02.xhtml)** will focus solely on Computer Vision, it explains the basics and how computer vision has been an application to many really important projects around different sectors including defence, medical and also mars rover. This section introduces the reader with two different libraries in Python, one which is developed on C++ and has a binding on Python (OpenCV), the other developed in Python itself (PIL). It also includes two implementations of python programs developed on both the libraries including Face Detection using OpenCV and a simpler program to understand the dominant colours of an image by using a viral image (“The Dress”) which puzzled many people from its colours.

**[Section 3](#p03.xhtml)** comibines the earlier two sections to explain the reader how computer vision works in Deep Learning using Convolutional Neural Networks to provide extra ordinary state of the art algorithms that resolve many computer vision problems with much higher accuracy and better performances. It also discusses how deep learning algorithms can be used in a more cost effective environment by rather than training all the models from scratch they can be reused by Transfer Learning strategies of deep learning. It further explains and evaluates the models developed by huge institutions and organisations like Google, Microsoft and University of Oxford.

**[Section 4](#p04.xhtml)** will discuss one of the most complex issues of Computer Vision in Deep Learning which is Object Detection, it discusses how localization and classification is combined using different techniques to finally provide us object detection. This section explains the various algorithms again developed by huge organisations and universities which compete in competitions worldwide to present their best networks each year. It also discusses and explains the accuracy metric used in object detection field to evaluate the models. This section includes two different approaches of object detection implementation and compares their performances for the reader to understand their own respective business requirements and according to it further deploy these models at development and even production levels using the techniques discussed later in the section.

**[Section 5](#p05.xhtml)** concludes the book with explanation and implementation of custom object detection using networks and algorithms explained in previous sections, this section explains a Python library known as Detecto used for training your own custom object detection model with a simplicity equivalent to scikit-learn libraries, allowing the reader to understand how to fully train their own objects in images including annotationing/labelling of images and training the model.

# Downloading the coloured images:

Please follow the link to download the
***Coloured Images*** of the book:

# [https://rebrand.ly/qxnw4h5](https://rebrand.ly/qxnw4h5)

# Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@bpbonline.com](mailto:errata@bpbonline.com)**

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

Did you know that BPB offers eBook versions of every book published, with PDF and ePub files available? You can upgrade to the eBook version at **[www.bpbonline.com](http://www.bpbonline.com)** and as a print book customer, you are entitled to a discount on the eBook copy. Get in touch with us at **[business@bpbonline.com](mailto:business@bpbonline.com)** for more details.

At **[www.bpbonline.com](http://www.bpbonline.com)**, you can also read a collection of free technical articles, sign up for a range of free newsletters, and receive exclusive discounts and offers on BPB books and eBooks.

# BPB is searching for authors like you

If you're interested in becoming an author for BPB, please visit [**www.bpbonline.com**](http://www.bpbonline.com/) and apply today. We have worked with thousands of developers and tech professionals, just like you, to help them share their insight with the global tech community. You can make a general application, apply for a specific hot topic that we are recruiting an author for, or submit your own idea.

The code bundle for the book is also hosted on GitHub at **[https://github.com/bpbpublications/Elements-of-Deep-Learning-for-Computer-Vision](https://github.com/bpbpublications/Elements-of-Deep-Learning-for-Computer-Vision)**. In case there's an update to the code, it will be updated on the existing GitHub repository.

We also have other code bundles from our rich catalog of books and videos available at **[https://github.com/bpbpublications](https://github.com/bpbpublications)**. Check them out!

# PIRACY

If you come across any illegal copies of our works in any form on the internet, we would be grateful if you would provide us with the location address or website name. Please contact us at [**business@bpbonline.com**](mailto:business@bpbonline.com) with a link to the material.

# If you are interested in becoming an author

If there is a topic that you have expertise in, and you are interested in either writing or contributing to a book, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/)

# REVIEWS

Please leave a review. Once you have read and used this book, why not leave a review on the site that you purchased it from? Potential readers can then see and use your unbiased opinion to make purchase decisions, we at BPB can understand what you think about our products, and our authors can see your feedback on their book. Thank you!

For more information about BPB, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/)

# [SECTION 1](#toc.xhtml_p01)

# [Introductory Concepts](#toc.xhtml_p01)

**"Any sufficiently advanced technology is indistinguishable from magic."**

*-Arthur C. Clarke, Profiles of the Future (revised edition, 1973)*

The upcoming three chapters mark the introductory section of this book. These chapters explain details about AI and deep learning, that are essential, and recommended for readers to understand the upcoming sections; you can move to *Section 2: Computer Vision* if you already have a good understanding of the basic concepts.

# [CHAPTER 1](#toc.xhtml_c01)

# [An Introduction to Deep Learning](#toc.xhtml_c01)

In this chapter we will understand the basics of deep learning (DL) and how it is a subset of the popular terms i.e. Machine Learning (ML) and Artificial Intelligence (AI). We need to know how AI works and how it serves our purpose, there are many definitions developed by different people in society, which unless understood properly can cause confusion. We will dive deep into the background of these terms to understand their origins and how AI has evolved through the years.

The following topics will be covered in this chapter:

*   Deep learning and its basic concepts
*   Artificial intelligence, deep learning, and machine learning
*   History of AI and relationship with data science
*   Focus of this book i.e. computer vision
*   A brief understanding of a popular neural network developed by the University of Oxford
*   Future of deep learning

# [Objectives](#toc.xhtml_s1a)

By the end of this chapter, you should be able to:

*   Understand how AI has evolved through the years from 1950s to 2020s.
*   Understand the meaning of AI, ML, neural networks and deep learning.
*   Develop an intuition of how neural networks look like.

![](images/Figure-1.1.jpg)

**Figure 1.1:** Artificial intelligence hierarchy

# [1.1 Artificial intelligence](#toc.xhtml_s2a)

There has been a huge hype about AI and data science in some recent years, from engineers and researchers to data analysts and business decision makers, everyone has been able to relate their work and have found a keen curiosity in understanding these terms. Many companies have promised a future of driverless cars, intelligent robots to reduce the human manual effort, or to be handled only by robots/AI altogether. The economist also mentions that data has become more valuable than oil [12] and data, information and knowledge further attributes to the development of AI but how do we define intelligence? Ability to understand patterns and predict? Many abilities represent intelligence but once we are able to explain it, it doesn't seem so intelligent.

Some see it as automation or to reduce manual effort and human error, while many have seen it as a decision making support by first analyzing data and then forecasting. AI has been known to exist from a long time and is probably older than many people reading this book. AI has existed since the 1950s when only a handful of computer science experts started asking if computers could be made to think. We are going to study the vision challenge of AI and by the end of this book, you will be able to develop various different computer vision-based applications which can be used in an AI agent to provide aid visually.

*AI is not a single algorithm which performs a single intelligent task but a complete infrastructure that successfully automates the tasks humans generally perform and require intelligence.*

AI currently is termed along with Machine learning and deep learning, while earlier the approach to make an AI was to find and automate all the sub tasks of a bigger task or automating a set of rules rather than the algorithm learning to make decisions. For example, for automating a chess game, earlier the tasks were hard coded with a huge set of rules and there was no particular learning involved. This type of approach to AI was known as symbolic AI and until the 1980s it was the primary practice. But if symbolic AI was able to play chess and can be referred to as an intelligence, why do we need machine learning or deep learning? Even though symbolic AI can perform really well in chess and can be a good approach, it is really complex and is not able to perform tasks like image classification, language translation, etc. Hence, we reach at another explanation of AI, that AI must be developed from experience rather than programming tasks.

*An AI is a program whose behavior is substantially determined by its experience rather than its original programming. Experience may consist of observation, data mining, receiving instruction, or problem analysis.*

*—Conrad McDonnell*

One of the most popular personalities in AI, *Andrew Ng,* also made a bold claim about AI in regards to automation, that any decision made by a person within a second can and should be automated, while this statement can be totally correct but some 1 second decisions might also require us to make decisions which might take more than a second to perform.

In order to understand deep learning conceptually, we need to first dive into ML and neural networks which would form the basics of deep learning and the upcoming chapters in this book.

![](images/Figure-1.2.jpg)

**Figure 1.2:** Image from Microsoft's COCO dataset with detections such as human, motorcycle etc. publicly available [1]

# [1.2 Machine learning](#toc.xhtml_s3a)

ML is both a concept and a field of study where machines or systems understand and learn from experience to make themselves better in decision making, and perform tasks using algorithms. These pattern recognition algorithms then help us predict further occurrences of data from the already provided data. *Learning* in ML is used to describe the process of reducing errors while predicting patterns to reach a minimum error rate; after which predictions can be made with accuracy or minimum errors to predict future occurrences in data. ML can be categorized into various categories by the type of learning:

*   **Statistical learning**: Using conventional statistical learning techniques that include parameterized approaches like linear regression, logistic regression, and non-parameterized approaches like k-nearest neighbors (KNN).
*   **Neural networks**: Using neurons and neural networks, this is the main area of learning in this book with a focus on computer vision.
*   **Reinforcement learning**: Using conventional animal learning techniques, utilizing factors like state, action, reward, and policy. We use algorithms and techniques such as the Markov decision process, Bellman equation, and Q-learning for achieving learning.

![](images/Figure-1.3.jpg)

**Figure 1.3:** Machine Learning categorized by learning techniques

We will only discuss neural networks in the subsequent chapters and other topics such as statistical learning and reinforcement learning are beyond the scope of this book. A prior understanding of statistical learning would be really beneficial in the upcoming chapters and is advised, before moving further. ML can also categorized according to the available dataset:

*   **Supervised learning**: When data is available with examples or labels in the dataset, and patterns are required to be understood with the help of these examples.
*   **Unsupervised learning**: When there are no examples or labels of data, and patterns are required to be understood from the data with some known information.
*   **Semi-supervised learning**: A type of learning where there is some information about the data and only definite amount examples are provided in the dataset which may not be enough for supervised learning.

We have mentioned earlier that ML algorithms are pattern recognition algorithms, but what are these patterns in data and how do we perceive and understand them?

![](images/Figure-1.4.jpg)

**Figure 1.4:** Machine learning categorized by learning techniques

There are multiple types of patterns and to understand these, let us try to visually perceive them using the *Gestalt's Principles of Visual Perception* [41, 32] which are proximity, similarity, enclosure, closure, continuity, connection. These principles give us an intuition of how the patterns are perceived and are not an exact representation of ML algorithms, while these are also important points of discussion in UI design. Let’s take a look at each of these principles:

*   **Proximity**: Three different groups giving understanding of three different clusters:

    ![](images/Figure-1.5.jpg)

    **Figure 1.5:** Proximity[24]

*   **Enclosure**: Groups according to some sort of border are perceived together.

    ![](images/Figure-1.6.jpg)

    **Figure 1.6:** Enclosure [24]

*   **Closure**: We perceive objects as full or complete or regular whenever there is a reason to do so.

    ![](images/Figure-1.7.jpg)

    **Figure 1.7:** Closure[24]

*   **Continuity**: We perceive objects belonging to one another if they appear to form a continuation.

    ![](images/Figure-1.8.jpg)

    **Figure 1.8:** Continuity[24]

*   **Similarity**: We perceive groups according to color shape and size.

    ![](images/Figure-1.9.jpg)

    **Figure 1.9:** Similarity [24]

*   **Connection**: We perceive objects as belonging to one another if they are connected.

    ![](images/Figure-1.10.jpg)

    **Figure 1.10:** Connection [24]

ML algorithms require training; in supervised learning algorithms like linear regression and logistic regression, data is provided with examples and our algorithms are trained to give an output, or rules that are further utilized to predict new patterns.

While for unsupervised learning some information (not examples/labels) is provided about the data, which is some knowledge already known for example in clustering approach like k-means clustering, even though no answers are provided for the data, we still require information or rules such as the number of clusters to get predictions for future data.

Hence to perform ML on a task or to understand the rules required to perform a ML task, there are three requirements:

*   **Input data or samples**: The main data or inputs (samples or unlabeled data).
*   **Examples or labels of the data**: The examples of the input data or labels (target or response or output).
*   **Measure of the algorithm**: Accuracy measure or loss of an algorithm, to measure how correct an algorithm is.

While we use the rules in this book as mentioned above; be careful while using these terms with statisticians, as ‘samples’ mean a set of observations and not a single data sample. While a training set or dataset is also not a mathematical set, it can consist of multiple copies of data.

We have used learning multiple times, but what does it mean for an algorithm to learn? We have understood that we train algorithms with sample data and labels but how is it getting trained? How is learning associated with training and what is the change? To understand these questions, let us try to understand *induction*, which is also a common term in multiple disciplines such as mathematics and biology, which means based on our dataset (sample + labels), we arrive at a general hypothesis which tells us the information about the unseen data. The hypothesis that we develop in ML algorithms includes parameters; while we train our algorithms, the parameters are the ones that change in our training process. For the data being trained, the labels help in the process of deciding the error in our predictions from the hypothesis and according to this error our parameters are changed to reduce or minimize the error as much as possible. Thus, learning for any algorithm is to find the correct patterns and the final objective is to minimize the error while making predictions.

![](images/Figure-1.11.jpg)

**Figure 1.11:** Induction process

# [1.3 Deep learning](#toc.xhtml_s4a)

Deep learning is an extensive branch of neural networks, which is a learning technique in ML that includes multiple layers of neurons in the networks connected to each other. Though it takes its inspiration from neurobiology, deep learning is not a complete representation of it. There are many articles across the internet that believe neural networks and deep learning represent what happens in the brain, but there are no proofs for such claims and should not be confused.

![](images/Figure-1.12.jpg)

**Figure 1.12:** A small neural network with 8 neurons and 2 layers

The neurons in these neural networks carry weights or parameters and bias, these neurons are activations performing calculations. These networks have layers of such neurons connected to each other and adding more layers is a step towards deep learning. The *deep* in deep learning signifies multiple layers of neurons; the more layers that are added to our neural network, the deeper it gets. Neural networks that include only 2 or 3 layers of neurons are referred to as shallow networks, while in deep learning we see many layers in the network, for example, a full connected 16-layered VGGNet. While *deep* does not really indicate or refer to a deeper understanding of the approach, it does depict a deeper representation of neural networks:

![](images/Figure-1.13.jpg)

**Figure 1.13:** A look inside a neuron

But how do these layers work to serve our purpose? Let’s consider a case of classification, where we have 3 different classes of Iris i.e. Iris setosa classified as class 1, Iris versicolor as class 2, and Iris virginica as class 3.

![](images/Figure-1.14.jpg)

**Figure 1.14:** A neural network with 4 layers classifying Irish setosa image as class 1

A visual representation of a neural network performing classification would look something like *[figure 1.14](#c01.xhtml_fig1_14)*. Iris dataset[20] is a really popular dataset used by many beginners, intermediates, and professionals in the field of data science, the example mentioned here represents the case with images of Iris plants; the Iris dataset however only consists of numerical data and not images, this includes the petal length and width, and the sepal length and width. This dataset in machine learning has been used for understanding classification. Within these multiple layers, there are multiple representations of the image which are formed by the neural network to understand the picture and its object clearly, it can be imagined as different shades of the same image with pixels dilated, brightness decreased, etc. Specific information of what a neuron does to an image is stored in the neuron weights or parameters. These parameters are upgraded with each iteration thereby changing the weights of any neuron that would affect the weight of the other neurons. Since ML and deep learning can perform similar tasks like classification and regression, why was there a need for deep learning and getting into such deep architectures? Neural networks help in resolving the complex task of feature selection, where the features to use and update are decided by the neurons in the neural network, besides deep learning has shown much greater accuracies in case of tasks such as image classification, object detection, text processing for **natural language processing** (**NLP**), etc. We are primarily focusing on the vision part of deep learning in this book, while for NLP there are different deep neural networks working on understanding text and language, for example Google's **Bidirectional Encoder Representations from Transformers (BERT)**. Let us briefly check the famous state-of-the-art deep neural net from the **Visual Geometric Group (VGG)** from University of Oxford, called VGGNet,[38] as seen in *[figure 1.15](#c01.xhtml_fig1_15)*. It is trained to classify 1000 different classes with over 14 million images with around 144 million trainable parameters. VGGNet has provided an accuracy of around 92.7%, the figure shows a 16-layer architecture or VGG16\. There are multiple versions like VGG19, which we will discuss in detail later in the coming chapters and compare it with other state-of-the-art models.

![](images/Figure-1.15.jpg)

**Figure 1.15:** VGG16, 16-layered deep learning architecture[15]

# [1.4 Future of deep learning](#toc.xhtml_s5a)

Deep learning has provided us near-human solutions and automation in a variety of different fields including image classification, object detection, speech recognition, and near-human autonomous driving. There are still research going on to understand the full extent of deep learning.

We have noticed remarkable developments which seem to be promising, but can the intelligence developed through such algorithms really provide for and prove better as compared to human intelligence? *Francois Chollet*,[24] the developer of Keras, in his popular book *Deep Learning with Python*, talks about the third winter of AI. Just like when AI was first developed i.e. Symbolic AI, it received huge support at the time but did decline after the 1970s and was referred to as the first AI winter. The second time AI came into existence was with expert systems, which yet again received huge support and research funding did fall again, though its maintenance proved to be really expensive and limited in scope, giving us the second AI winter. The problem is similar for any technology when it fails to deliver, the research investments fall, leading to such prolonged winters. But could the recent developments in AI through deep learning lead to an AI winter or maybe we already are in an AI winter? It’s important to believe in AI; there have been many different technologies that have suffered a huge decline in interest over the course of their development, the easiest example being internet, which suffered a huge decline in the early 2000s but look how it turned out, we need to believe in it to achieve it. There are multiple areas of research in ML and deep learning to provide AI that are being continuously researched and developed. It is really important to explain its significance and knowledge to the technically less-familiar population to generate interest as well as to provide clarity on what deep learning can and cannot deliver.

*The future is AI, it is here in the present, we can see more coming, and it will change the world in a different way.*

# [CHAPTER 2](#toc.xhtml_c02)

# [Supervised Learning](#toc.xhtml_c02)

This chapter will take us slightly further in understanding ML and deep learning. In *[Chapter 1](#c01.xhtml)*, *An Introduction to Deep Learning*, we discussed different notions and definitions of AI, in this chapter we will discuss how a major form of learning i.e. supervised learning is performed in neural networks and deep learning, and how we can implement them. We will understand one of the four important parts of a neural network i.e. activations in this chapter, and the other three in *[Chapter 3](#c03.xhtml)*, *Gradient Descent*.

In this chapter we will discuss the following topics:

*   Data and supervised learning
*   Activations
*   Introduction to PyTorch
*   Classifications of Iris dataset using a neural network

# [Objectives](#toc.xhtml_s6a)

By the end of this chapter you should be able to:

*   Understand the meaning and classifications of data, data samples, and data labels.
*   Understand the basics of Facebook's AI Research (FAIR) Torch library.
*   Understand neural networks and be confident enough to implement a small program in Torch.

![](images/Figure-2.1.jpg)

**Figure 2.1:** Artificial intelligence hierarchy

# [2.1 Data and supervised learning](#toc.xhtml_s7a)

Supervised learning is the main focus of this book, where we will address training of neural networks in a supervised fashion. The data that is provided in supervised learning already has labels or examples of the data or samples provided in the dataset. But before we move on further, let’s try and understand data, and explain the use cases in this book.

What is data? Data can be referred to as a collection of data objects and its attributes. These attributes define an object, for example, sepal length of an Iris plant or the number of rooms in a house.

![](images/Figure-2.2.jpg)

**Figure 2.2:** Data and its structures

An overall collection of such attributes describe the object of our data. Data can be categorized according to its structure in the following ways:

*   **Structured**: Structured data can generally be found in databases where there is data in multiple formats including relations and can be arranged for easy understanding depending on the use case. An object can be related to any other object in the dataset.
*   **Unstructured**: Unstructured data does not form a particular pattern for arrangement; data in raw text files and images are good examples of unstructured data. We cannot assume a particular structure or predefined format since it has multiple bits, colors, or even examples in case of images. Besides the height, width, and size, the fourth dimension is 1 for greyscale but for multiple colors it is 3\. Unstructured data in images and videos is the data we would be using primarily in this book and would be explained later.
*   **Semi-structured**: The third category of data in terms of structure includes cases such as emails; the structure in emails are predominantly raw text and unstructured, but variables like 'To', 'From', 'CC', or 'BCC' play an important role in structuring the mail, thereby this form is known as a semi-structured type of data.
*   **Time series**: Another type of data is where data is gathered over time. The simplest form is a long series of continuous measurements gathered at equal intervals. Time series data is helpful for knowing temporal behavior in the underlying mechanism that produces the data, it has a significant usage in a variety of areas of study like meteorology for weather based metrics such as temperature and in medicine for data such as blood pressure and heart rate.

Further data attributes can be categorized into two categories based upon its values:

*   **Discrete**: This type of data attribute has only a finite set of values and is represented as integer type values, for example, number of rooms in a house.
*   **Continuous**: Continuous attributes include real numbers such as values, generally represented as floating point numbers for example temperature, height, etc.

While data is available in varied structures, in the real world data is always known to be dirty, meaning that it is generally incomplete, noisy, inconsistent, or intentional. There are various reasons for dirty data:

*   **Incomplete**: Incomplete data is seen in case of missing values in fields like 'Middle name:'. This is generally in non-applicable cases as when you don’t carry a middle name and is different with time; these cases can also occur due to human or machine error. Incomplete data in case of images, generally leads to corrupt data files.
*   **Noise**: When there are outliers in data such as 'Age: -32'. This can occur due to human error or faulty data acquisition. In case of images, noisy data is said to be captured when images are captured with irregular configurations such as high brightness or contrast issues.
*   **Inconsistent**: Inconsistent data can be seen in cases of different date formats such as 'DDMMYY: 041620'. This may occur when data is collected from different sources.
*   **Intentional**: Intentional in cases when data is disguised, such as keeping every joining date as 'Date Of Joining: 010101' and for cases in images with image type as greyscale only.

Now, that we have understood some basics of data, let us try to understand different data types that are primarily used in deep learning also known as Tensors. Tensors are multidimensional array structures or containers of mostly just numeric data, it can also be seen as a matrix which is 2D tensors or tensors of 2 dimensions, hence tensors are data containers with random dimensions. In case of tensors, we generally use the term axes when speaking about dimensions. There are multiple representations of tensors which are according to its axes, scalars represent tensors of zero axis or a single valued tensor, vectors are tensors of single or one axis, matrices of dimensions or axis, and multiple axes tensors for example 3D tensors. Tensors have three primary attributes and are required to be of utmost importance when creating tensors:

*   **Count of axes**: The number of axes of the tensor.
*   **Shape:** This describes the shape of tensors or the number of dimensions along each axes, a tuple for example is a 3D tensor that looks something like (224, 253, 3).
*   **Data type**: This describes the data type of the tensor. These can be *integers*, *float32,* and *float64*. It is quite rare to see *char* tensors and in many other libraries such as NumPy, string tensors don't exist.

We will further discuss how to create tensors using PyTorch later in this chapter.

The type of tensors we will primarily use in this book involves computer vision through the usage of image and video data. Image data generally has 3 dimensions—height, width, and color depth. Greyscale images have a color depth of only 1 while colored images have a depth of 3 which is red, green and blue. Image data is used in batches and hence the tensors formed in case of batches looks like (batch, height, width, color channels), or as an example (64, 450, 300, 3), where 64 is the batch size or number of samples, 450 is the height of images, 300 the width, and 3 for describing colored images. There are different conventions for image data tensors in different frameworks. PyTorch and TensorFlow works on image data tensors as (batch/samples, height, width, channels), Theano uses color channels before height and width as (batch/samples, channels, height, width).

![](images/Figure-2.3.jpg)

**Figure 2.3:** 4 dimensional image data tensor

Video data on the other hand are 5D tensors, which is one more than image data including one more dimension for frames. The 5D tensor can be described as (samples/batches, frames, height, width, channels).

# [2.2 Tasks in supervised learning](#toc.xhtml_s8a)

Now that we have a clear understanding of data and its types, let’s dive further into supervised learning and try to understand the different types of supervised learning:

*   **Regression**: The set of examples or labels of the samples are infinite. The values are not fixed and can be integer or floating points, for example predicting house prices or stock prices.
*   **Classification**: The set of examples or labels of this sample are limited or finite. In such a case the labels are generally known as classes. Classification can further be divided into 2 classes:
    *   **Binary classification**: Classification of the dataset where only 2 classes are known as binary classification. For example, predicting whether cancer is malignant or benign.
    *   **Multi-class classification**: Classification of a dataset in multiple classes, for example in the case of hand writing number recognition of classes in the set {1, 2, 3,…, 9}.

Further, supervised learning is divided into protocols of learning, which defines the data structure through which the model is trained:

*   **Batch learning**: In this, data is provided to the machine learning model in a batch, in such cases a batch of for example 20 samples are provided and a prediction with 20 labels of such samples are require . Batch learning is performed in two stages:
    *   **Exploration**: In this stage of batch learning, the algorithm is trained; we analyze the training set and find a possible hypothesis for it.
    *   **Exploitation**: The hypothesis developed from exploration stage is further utilized in this stage of batch learning to predict the test data.
*   **Online learning**: In online learning the data is generally time series data and is learned and predicted by the organization of data in series or as a function of time, for example stock market predictions.

# [2.3 Neurons and layers](#toc.xhtml_s9a)

Every neural network is built with layers of the network containing multiple neurons in these layers connected to the neurons in the next layer unless regularized. These layers may have neurons with different activation functions and are configurable. The neural network consists of the following objects:

*   **Layers**: A combination of neurons added to the network as a layer.
*   **Input/samples and targets/labels**: Samples are mapped to labels of the neural network.
*   **Loss function**: Defines the feedback for learning.
*   **Optimizer**: Updates weights to progress training.

The process of a neural network includes the input samples mapping to the output targets or labels processed through a set of hidden layers in between. The loss function then compares the predicted value from the labels and gives a loss value which the optimizer utilizes to update the weights or parameters of the network to reduce the loss. Every connection between two neurons has an adjustable weight which can be any value including positive or negative and integer or decimal.

But how do these neurons perform calculations? While the neurons perform different types of calculations according the requirement of the task which is regression or classification. They perform such calculations through activation functions to learn complex patterns in data. These activation functions are responsible for the data that is forwarded to the next layer from the current layer which is then said to be activated.

While adding layers to our neural networks, we mention the activation functions that the neurons carry. Some of the most popular activation functions are as follows:

*   **Sigmoid**: The sigmoid function has a smooth gradient which prevents any jumps in output values by normalizing the output between 0 and 1 and gives clear predictions. Sigmoid while performing well in many cases, gives issues of vanishing gradient for very high or low input values which does almost no change in the predictions causing a vanishing gradient. The sigmoid is normalized between 0 and 1, which means it is not zero centric, hence negative values are not included and is computationally expensive as the complexity becomes exponential O(2^n), below is the formula for calculating sigmoid of a value *x* and a simple code in Python for calculating and plotting a sigmoid function using *Numpy* library and *Matplotlib* to plot:

    ![](images/p40.jpg)

    `//Loading libraries`

    `import matplotlib.pyplot as plt`

    `import numpy as np`

    `import math`

    `//Create a list of 100 random values in between -10 and 10.`

    `x = np.linspace(-10, 10, 100)`

    `//getting the value of Z as in the sigmoid expression` `for each random value`

    `z = 1/(1 + np.exp(-x))`

    `//Plot the values of x and Z, add labels for both axis and display`

    `plt.plot(x, z)`

    `plt.xlabel("x")`

    `plt.ylabel("Sigmoid(x) or z")`

    `plt.show()`

    ![](images/Figure-2.4.jpg)

    **Figure 2.4:** Sigmoid function of x **ε** [-10,10]

*   **Tanh**: This function is similar to Sigmoid but zero centric and includes negative values too. Tanh allows value that are strongly negative/positive or neutral. Similar to sigmoid, Tanh also has the problem of vanishing gradient and is computationally expensive. The mathematical formula for Tanh is a shifted and scaled version of sigmoid to arrive at zero center, the formula and implementation of which is as follows:

    ![](images/c2eq-2.jpg)

    `//Load Libraries`

    `import matplotlib.pyplot as plt`

    `import numpy as np`

    `import math`

    `//Get random values and derive values for b as per expression.`

    `x = np.linspace(-10, 10, 100)`

    `b = (np.exp(x)-np.exp(-x))/(np.exp(x)+np.exp(-x))`

    `//plot graph, label axis and display`

    `plt.plot(x, b)`

    `plt.xlabel("x")`

    `plt.ylabel("tanh(x) or b")`

    `plt.show()`

    ![](images/Figure-2.5.jpg)

    **Figure 2.5:** Tanh function of x **ε** [-10,10]

*   **ReLU**: ReLU function is another activation function that converges really quickly, making it computationally efficient. ReLU has a derivative function which makes it non-linear while it still faces an issue known as **'Dying ReLU'** where when the inputs approach zero the network is not able to perform back propagation (explained later in the chapter) and does not learn or update the weights, if you check the mathematical expression it means that the output is the value itself if it is greater than zero otherwise its always zero, a simple implementation is as follows:

    ![](images/c2eq-3.jpg)

    `//Loading Libraries`

    `import matplotlib.pyplot as plt`

    `import numpy as np`

    `import math`

    `//Generate random values and return the maximum between zero and value, giving us the random value only if greater than 0`

    `x = np.linspace(-10, 10, 100)`

    `r = np.maximum(x,0)`

    `//Plot and label the graph`

    `plt.plot(x, r)`

    `plt.xlabel("x")`

    `plt.ylabel("Relu(x) or r")`

    `plt.show()`

    ![](images/Figure-2.6.jpg)

    **Figure 2.6:** ReLU function of x **ε** [-10,10]

*   **Leaky ReLU**: An improvement to ReLU, this activation function resolves the issue of 'Dying ReLU' which is through adding a small positive slope in the area less than 0 or negative area, hence allowing back propagation for negative values too. While proving to be an improvement, Leaky ReLU does not provide efficient predictions for negative inputs. It works by allowing a small gradient *a(0.01)* on the values less than or equal to zero and then compare if it is greater than 0, otherwise similar to ReLU or 0:

    ![](images/c2eq-4.jpg)

    `//Import Libraries`

    `import matplotlib.pyplot as plt`

    `import numpy as np`

    `import math`

    `//Generate random values and find value of l using gradient and maximum function`

    `x = np.linspace(-10, 10, 100)`

    `l = np.maximum(0.1*x,x)`

    `//Plot values, create labels and display graph`

    `plt.plot(x, l)`

    `plt.xlabel("x")`

    `plt.ylabel("Leaky Relu(x) or l")`

    `plt.show()`

    ![](images/Figure-2.7.jpg)

    **Figure 2.7:** Leaky ReLU function of x ε [-10,10]

Now that we have understood activation functions, let us see an examples of how a neural network performs calculations in a neuron. We will use a single neuron with ReLU activation with three inputs, their weights, and a bias, as seen in *[figure 2.8](#c02.xhtml_fig2_8)*:

![](images/Figure-2.8.jpg)

**Figure 2.8:** A single ReLU neuron

In the neuron you can see how the ReLU neuron calculates inputs and its weights to finally provide a final output. We have already seen earlier that a ReLU neuron passes the positive outputs further so here in the example the inputs of 0.5, 1.5, and 2 are first multiplied with their weights 1, -2, and 3.1 to give 0.5, -3, and 6.2, respectively. Finally, these input weight values are added with the bias, which is 0.5 to give an output of 4.2, now since the neuron has received a positive value the output is 4.2. While if this neuron gets a negative value as an addition of inputs, weights, and bias the neuron would have passed a 0 or null/nan value:

![](images/Figure-2.9.jpg)

**Figure 2.9:** Backpropogation in a ReLU neuron

This gives an intuition of how calculations are performed in a neuron in forward propagation, but this is still not a complete representation as it does not explain how weights are updated in back propagation. Back propagation as seen in *figure 2.9*, works after we receive a value from the next neuron to which the information was passed in forward propagation. Now if a back propagation signal of 1 is passed to the neuron, it is further multiplied with the output of weight (0.5) divided by the input noticed during forward propagation (1), which would provide us 0.5, 1.5, and 2 for our weights, while the bias receives a value of 1\. The input neuron thus receives weight values or 1, -2, and 3.1\. While these calculations may seem a little confusing right now, but it would get clear further when we elaborate more in the next chapter about gradient descent.

# [2.4 Regression and classification output neurons](#toc.xhtml_s10a)

Now that we have got a good idea about the calculations within a neural network, we will take a look at the outputs of these neurons. The outputs depend upon the last layer of the network. For regression, a single neuron output would provide scalar values while for vector values, multiple neurons could be used in the final layer. But for classification tasks the outputs are probabilities which we get using a final softmax layer.

Softmax functions convert the outputs into probabilities and the output with the highest probability is taken as the output class of our classification task. For calculating the probability of a class occurring using softmax, following is the formula:

![](images/p46.jpg)

y[i] denotes the predicted value or *y*ˆ

In a softmax operation the exponential values of the predicted output is divided by the sum of exponential values of all the predicted output giving us a probability of the class occurrence. We have now understood the architecture of neural networks and how neural networks work in cases of regression and classification, we are still yet to understand loss functions and optimizers as mentioned earlier, which will be explained in detail in the next chapter on gradient descent which explains us how the loss is minimized from back propagation of our neural network.

# [2.5 Neural networks using PyTorch](#toc.xhtml_s11a)

Let us now proceed further with the implementation part of this book using the framework developed by Facebook's AI Research Lab known as PyTorch[11]. This framework is developed over Torch, another scientific computing framework[13] which is developed on Lua language and is no more under development as earlier named, Torch. PyTorch is a framework developed with vast support including production deployment and cloud support. The installation of PyTorch is pretty simple and can be performed in a few steps, while it also provides an easy to use interface for neural network development and computer vision tasks in different programming languages including Python, C++, and Java. PyTorch provides an extensive **Compute Unified Device Architecture** (**CUDA**) support in deep learning developed by NVIDIA for its GPUs and is also compatible with CPUs. It supports other Python libraries including NumPy, which we will discuss in further topics. We will now proceed with installation steps and a few examples on how to make tensors in PyTorch.

# [PyTorch requirements](#toc.xhtml_s12a)

*   **Windows**:
    *   Windows 7 and greater; Windows 10 or greater recommended
    *   Windows Server 2008 r2 or greater
*   **macOS**: macOS 10.10 (Yosemite) or above
*   **Linux** glibc v2.17 or above
    *   **Arch** Linux: 15-07-2012 or above
    *   **CentOS**: 7.3-1611 or above
    *   **Debian**: 8.0 or above
    *   **Fedora**: 24 or above
    *   **Mint**: 14 or above
    *   **OpenSUSE**: 42.1 or above
    *   **PCLinuxOS**: 2014.7 or above
    *   **Slackware**: 14.2 or above
    *   **Ubuntu**: 13.04 or above
*   Python 3.x
    *   Anaconda
    *   Python at source
    *   Chocolatey

# [PyTorch installation](#toc.xhtml_s13a)

To install PyTorch, perform the following steps:

1.  Check if your PC/laptop fulfils the requirements mentioned in the section *PyTorch requirements*.
2.  Check GPU and CPU availability:
    *   If GPU is available, check for compute capability of the GPU.
    *   If GPU compute capability is above 5.0, proceed to step 3.
    *   If GPU compute capability is less than 5.0, proceed to step 4.
3.  Access the PyTorch website **[https://pytorch.org/](https://pytorch.org/)** and select your configurations.

    ![](images/Figure-2.10.jpg)

    **Figure 2.10:** PyTorch installation guide on the PyTorch website

4.  Access the PyTorch previous versions website **[https://pytorch.org/get-started/previous-versions/](https://pytorch.org/get-started/previous-versions/)** and select your configurations, these might not work for some upcoming code in this book.
5.  Copy the command mentioned as per configurations give in *Step 3* or *Step 4*.
6.  Open terminal with Python environment and run the script

    ![](images/Figure-2.11.jpg)

    **Figure 2.11:** A PyTorch Installation example on Anaconda

7.  PyTorch is now installed on your PC/laptop with other libraries including torchvision and CUDA Toolkit, in case of GPUs.

Now that our PyTorch libraries are installed, we are all set to work with neural networks. Let us begin by creating a few tensors with multiple axes using PyTorch's tensor constructor:

1.  Creating a scalar tensor:

    `\\scalartensor.py`

    `import torch`

    `\\Create a tensor from a python list`

    `y = torch.Tensor([[1., -1.]])`

    `print(y)`

    **`Output: tensor([[1., -1.]])`**

2.  Creating a Vector tensor:

    `\\vectortensor.py`

    `import torch`

    `\\Create tensor from a multiple dimension python list`

    `y = torch.Tensor([[1, 2, 3], [4, 5, 6]])`

    `print(y)`

    **`Output: tensor([[1., 2., 3.], [4., 5., 6.]])`**

3.  Creating a vector tensor using Numpy array:

    `\\numpytensor.py`

    `import torch`

    `import numpy as np`

    `\\Create list/array from numpy and convert to tensor`

    `y = torch.Tensor(np.array([[5, 8, 3], [1, 5, 76]]))`

    `print(y)`

    **`Output: tensor([[5., 8., 3.], [1., 5., 76.]])`**

After this brief introduction, you are advised to play further with PyTorch and perform basic Python operations with and without using NumPy.

# [2.6 Classification of Iris species using Iris dataset and PyTorch](#toc.xhtml_s14a)

Let us now implement a small example of classification using PyTorch. In this example we will use a number of different libraries including *scikit-learn* and *numpy* but primarily PyTorch. We will train a small neural network of 4 layers with 2 hidden layers to classify the popular Iris dataset. This classification exercise gives us 97% accuracy in classifying the Iris plant according to its dimensions including sepal length/width and petal length/width. This is just an initial example of PyTorch, and many concepts of this examples are yet to be explained. So it is not expected for you to understand each part of the code at this stage of the book.

Configurations of the neural network are as follows:

*   **Dataset**: Iris from *scikit-learn*
*   **Number of Layers**: 4, 2 hidden
*   **Dataset split**: Default 80 (train) : 20 (test)
*   **Optimizer**: RMSProp
*   **Loss**: Cross Entropy
*   **Epochs**: 200
*   **Accuracy**: 97.36

    `\\irisdataset.py`

    `import numpy as np`

    `import torch`

    `from torch import nn`

    `from torch.autograd import Variable from sklearn.datasets import load_iris`

    `from sklearn.model_selection import train_test_split import torch.nn.functional as F`

    `#Making the model or Neural Network`

    `class Model(nn.Module):`

    `def __init__ (self, input_dim):`

    `super(Model, self).__Init__()`

    `self.layer1 = nn.Linear(input_dim,50)`

    `self.layer2 = nn.Linear(50, 30)`

    `self.layer3 = nn.Linear(30, 20)`

    `self.layer4 = nn.Linear(20, 3)`

    `def forward(self, x):`

    `x = F.relu(self.layer1(x))`

    `x = F.relu(self.layer2(x))`

    `x = F.relu(self.layer3(x))`

    `x = F.softmax(self.layer4(x))`

    `return x`

    `#Loading Dataset`

    `iris = load_iris()`

    `xtrain,xtest,ytrain,ytest = train_test_split(iris.data,iris.target, random_state=0, shuffle=True)`

    `#Adding Optimizers and Loss function model = Model(xtrain.shape[1])`

    `optimiser = torch.optim.RMSprop(model.parameters(), lr=0.01)`

    `loss_function = nn.CrossEntropyLoss()`

    `epochs = 200`

    `#Training the model`

    `x_train, y_train = Variable(torch.from_numpy(xtrain)).float(), Variable(torch.from_numpy(ytrain)).long()`

    `for epoch in range(1, epochs+1):`

    `print ("Epoch Number: ",epoch)`

    `y_pred = model(x_train)`

    `loss = loss_function(y_pred, y_train)`

    `print('Loss Value: ', loss.item())`

    `optimiser.zero_grad()`

    `loss.backward()`

    `optimiser.step()`

    `#Predicting Outputs for test data`

    `x_test = Variable(torch.from_numpy(xtest)).float()`

    `pred = model(x_test)`

    `pred = pred.detach().numpy()`

    `# Checking accuracy`

    `print ("The accuracy is", np.mean(ytest == np.argmax(pred, axis=1)))`

In this example, we created a class module (*Model*) for the neural network with two hidden layers. We also created a linear model, and the activations are defined in the function forward, the first layer takes in the input dimensions and output layer addresses how many outputs need to be generated by the neural network or the number of classes to be predicted in this example. We load the dataset from `sklearn.datasets` module and split it further using `train_test_split` another module in sklearn. The optimizer used in this case is RMSProp and cross entropy as a loss function.

We convert the dataset into torch variables further from the numpy arrays in PyTorch format and run a for loop to run multiple epochs on the dataset, printing the loss in each epoch. Once the model is trained with the variables we predict the test dataset and convert back to numpy arrays, getting the final accuracy.

# [CHAPTER 3](#toc.xhtml_c03)

# [Gradient Descent](#toc.xhtml_c03)

In this final chapter of *[Section 1](#p01.xhtml)* we will discuss gradient descent. We have already understood in the previous chapter how neural networks perform calculations and one primary of neural networks i.e. activations and performed a classification task which I'm sure would have raised a lot of doubts in your mind (don't worry). In this chapter we will discuss the next three important factors, regularizations, loss functions, and optimizers, that help with updating the weights/parameters to completely train our networks. This chapter will also help you understand how to improve your network to get the best accuracy we can from it with the least possible loss using hyper-parameter tuning which would help you understand the full classification task performed in the previous chapter.

In this chapter we will discuss the following topics:

*   Gradient descent
*   Overfitting and underfitting
*   Regularizations, loss functions, and optimizers

# [Objectives](#toc.xhtml_s15a)

After this chapter you should be able to:

*   Understand the other two primary concepts of working on neural networks i.e. loss function and optimizers.
*   Understand different training issues including underfitting and overfitting.
*   Tune the network for best inferences.

# [3.1 Gradient descent](#toc.xhtml_s16a)

We have already looked into the structure of neurons in neural networks and how forward propagation in neural networks actually works. We will now try to understand back propagation and how weights are updated using loss values.

Gradient descent is the process of optimizing our hypothesis by iteratively decreasing the loss to reach a minima or minimum loss after which our hypothesis gives accurate predictions generally with a certain loss. Here gradient means the partial derivative while descent is the downward motion of the gradient. We will further see how our algorithms might have multiple minima i.e. local minima and global minima; our prime focus is to reach the global minima. There are multiple ways to optimize gradient descent and we will discuss this later in this chapter:

![](images/Figure-3.1.jpg)

**Figure 3.1:** A representation of gradient descent on an error surface of a linear neuron

Let’s try to find gradient of one of the loss functions (explained later in this chapter) used to evaluate errors while training networks such as:

![](images/c3eq-1.jpg)

The gradient being the partial derivative of the loss function on the predicted label thus becomes:

![](images/p55.jpg)

With the basics of gradient descent clear, let us bring back the neuron we had mentioned in the previous chapter and try to understand back propagation further:

![](images/Figure-3.2.jpg)

**Figure 3.2:** A single ReLU neuron

Let’s try to calculate the gradient of *x1* by introducing a negligible weight of *0.01*. The gradient with respect to *x1* can be represented as:

![](images/c3eq-3.jpg)

While with the 0.01 addition we can also represent it as:

![](images/c3eq-4.jpg)

Where,

![](images/c3eq-5.jpg)

After adding values to variables we get:

![](images/c3eq-6.jpg)

Hence,

![](images/c3eq-7.jpg)

Which is the weight of neuron 1 or its gradient from back propagation, similarly all the gradients of other neurons, weights, and bias (always 1) can be calculated giving us the values as following:

![](images/c3eq-8.jpg)

With this and the previous forward propagation example in the last chapter you should be able to understand how gradients are calculated and how back propagation actually works to update the weights.

But is reaching the minimum loss the only requirement for getting a better algorithm? Does the algorithm always predict well once it reaches the minimum amount of loss? No, in supervised learning we want to build a model which learns from our learning or training data and predicts well on unknown or unseen data that has the same characteristics of the training data and hence, here comes the concept of underfitting and overfitting of algorithms.

# [3.2 Overfitting and underfitting](#toc.xhtml_s17a)

While our algorithms may reach a minima in the loss for predicting the test data, there is a surprising phenomenon seen in which having low loss algorithms tend to perform poorly in case of unseen data. Such a phenomena is known as **overfitting** and is seen in case the algorithms that learn more than the required pattern or also learns the noise in the dataset, thus giving incorrect predictions. Another such phenomena when the algorithm is not able to capture the pattern of the dataset is known as **underfitting**. There are multiple ways to resolve overfitting and underfitting but first let’s try to understand what are the optimal points or sweet spots after which our algorithms start misbehaving, also known as the *U shape phenomena*. Let us assume a case of regression where the loss is evaluated using **Mean Squared Error** (**MSE**) and **Residual Sum of Squares** (**RSS**) where values are to be minimized and interpreted as:

![](images/c3eq-9.jpg)

Training MSE is the error calculated from the training dataset and test MSE is the error calculated from the test dataset. As seen in *figure 3.3*, as the flexibility or complexity increases, the train MSE keeps reducing to reach a minimum but the test MSE shows a 'U' shape phenomena and after a period. The test MSE increases, or the predictions start getting incorrect and the model starts overfitting. Yellow box in the figure represents the area of overfitting where the model has learned more than what is required including noise, while the green box represents the area of underfitting where the model has not learned enough to predict well and needs to be trained with more data. The **‘sweet spot**’ is the area with the best accuracy from our model where the train MSE and test MSE are closest, and our model predicts the best. The dashed line is the line of irreducible error which indicates the lowest achievable test MSE among all possible methods also known as the variance of error term. When the model shows overfitting it is also knows as a model with high variance and low bias while a model with underfitting is also known as a model with low variance and high bias. Variance is when a model is learning too much or fitting too well with the data and the training set accuracy in this case is usually really high while test accuracy is not, while bias is a case of underfitting where the model isn’t learning well, the accuracy for training set is less in this case and for test set too. In case of regression, our algorithm could hence be represented as:

![](images/p58.jpg)

Considering a prediction rule and an object, that yields the prediction *y = f (x)*, our expectation can be interpreted as:

![](images/c3eq-13.jpg)![](images/Figure-3.3.jpg)

**Figure 3.3:** U Shape Phenomena

Thus,

![](images/c3eq-14.jpg)

Let us now try to understand the ways to resolve underfitting and overfitting in our algorithms.

# [3.3 Regularizations and learning rate](#toc.xhtml_s18a)

Regularizations are used to add penalty to your model. These are generally utilized in the case of overfitting when the model is learning too well to fit the training dataset better but fails to find patterns in test dataset.

There are multiple regularizations that can be used to handle overfitting. Let us discuss three of the most popular regularizations:

*   **L1 regularization**: Also known as **least absolute shrinkage and selection operator** (**LASSO**) type of regularization. The weights or parameters in this type can be reduced to zero and it assumes usage of only a few features. Since it is able to zero some parameters it is also known to perform *model selection* or models that only involve some of the features in an ensemble of models. It can also be represented as:

    | **Underfitting** | **Overfitting** |
    | Increase complexity of network | Reduce complexity of network |
    | Try to find a better architecture for the network | Check validation loss throughout network |
    | Try a new optimizer | Try regularization |
    | Check gradient throughout learning | Get more data |
    | Examine misclassification or bad data |  |

    **Table 3.1:** How to handle overfitting and underfitting

    ![](images/c3eq-16.jpg)
*   **L2 regularization**: Also known as *ridge* type of regularization, the weights, or parameters in this type are reduced towards zero unless the regularization parameter becomes infinity. It may also complicate the model interpretation if *P* is large. It can also be represented as:![](images/c3eq-18.jpg)
*   **Dropout regularization**: This is primarily used in case of neural networks and works by dropping some random neurons from the network, *1-p* fraction of the neural network is dropped and p is generally taken as 0.3 or 0.5\. The effect of dropout is to force neural networks to become redundant and for information to flow along many different paths:

    ![](images/Figure-3.4.jpg)

    **Figure 3.4:** Dropout regularization

    We have seen an illustration of gradient descent on an error surface in a linear neuron in *[figure 3.1](#c03.xhtml_fig3_1)*, but it is not an exact representation of a neuron besides linear, for non-linear neurons the error surface can be represented as a quadratic bowl as seen in *[figure 3.5](#c03.xhtml_fig3_5)* where the axis represent the weights:

    ![](images/Figure-3.5.jpg)

    **Figure 3.5:** Quadratic Bowl error surface for non-linear neurons

*   **Learning Rate** is the parameter that controls the movement of error to reach the minima. If the learning rate is kept too high the gradients move too fast to reach the minima and often misses the minima. While if the learning rate is kept too low it may take many iterations for the gradient to reach its minima. Our learning rate should be set in a way that moves fast in the directions with small but consistent gradients or it will move slowly in the direction with big but inconsistent gradients:

    ![](images/Figure-3.6.jpg)

    **Figure 3.6:** High Learning Rate

# [3.4 Stochastic Gradient Descent](#toc.xhtml_s19a)

Gradient descent can be computed in multiple ways and some of the ways work so well that it helps us in regularizing our network too. Let us try to understand how the gradient can be updated using different techniques as per our data:

*   **Full or online gradient descent**: In this case, gradient is updated at every step or iteration. This is the default case in most neural networks until specified, and works as required.
*   **Batch gradient descent**: In this case we update and compute the gradients in batches. These batches can be of different sizes and depending upon the data, redundancy can be a minimum of two. The extreme version of batch gradient descent where the batch size is kept as one is called online gradient descent.

A good example to understand batch gradient descent is in the case of a dataset having a lot of redundancy where the gradient can be computed in the first half of the dataset. We can get and use the same gradient for the weights in the second half of the dataset, thereby reducing complexity and compute.

While the full gradient descent has been seen to work pretty well, another case of mini-batch gradient descent has been noticed to perform better than online gradient descent. It requires less computation and work efficiently in case of GPUs as simultaneous matrix to matrix multiplication of cases are required. Learning rate can be configured in mini-batches according to the error and in case of no error reduction can be reduced further.

# [3.5 Loss Functions and optimizers](#toc.xhtml_s20a)

Loss functions are the entities that are minimized while training a neural network from a dataset. It is the metric for evaluation of our model. Loss functions differ according to the task at hand. Some of the most popular loss functions are as follows:

*   **Mean squared error (MSE)**: We have seen this earlier in this chapter. MSE is used in the case of regression and is widely popular for the same. The activation function in this case is not required to be set and only the output class numbers or just one output value can be mentioned in regression in the final layer or output layer.
*   **Binary cross entropy**: Used as cross entropy, it estimates the likelihood of binary classification tasks where the class can either be 1 or 0\. It requires a sigmoid activation at the final or output neuron.
*   **Multi-class cross entropy**: Also used as cross entropy but for multiple classes. Similar to binary, it is cross entropy in structure but its output neurons consist of Softmax activation, thereby giving probabilities according to multiple classes.

    **Optimizers** are the entities that decide how a network will be updated using the loss function. It implements gradient descent for the loss function to minimize. Some of the most popular optimizers are as follows:

*   **Momentum**: We earlier seen earlier, how we use gradient to change the position of the weight property. With momentum we change the velocity rather than the position.

    This can be better understood by imagining a ball in the error surface. It starts with following the gradient but once it achieves a velocity, momentum makes it keep going in the previous direction by building up speed in the direction with a consistent gradient. It can be represented with velocity as:

    ![](images/c3eq-20.jpg)

    The effect of gradient ![](images/c3eq-22.jpg) here is to increment the previous velocity and weight change is equal to the current velocity. Similarly, weight change can also be depicted in terms of previous weight change and current gradient as:

    ![](images/c3eq-23.jpg)
*   **RMSProp**: Designed as an upgrade to **resilient backpropagation** (**RProp**) which serves really well in case of full gradient descent. RProp follows the idea of adapting the sign of the gradient with the adapting step size separately for each weight. It follows an approach of increasing the step size multiplicatively, if the signs of the previous two gradients agree, otherwise decreasing the step size multiplicatively. This robust approach does not work well in case of stochastic gradient descent or mini-batches hence **root mean squared propagation** (**RMSProp**) was introduced. A typical rescaled gradient in RMSProp would have a magnitude of 1\. RMSProp follows the approach of keeping a moving average of the squared gradient for each weight. Considering a case where a weight gets a gradient of +0.2 in the first 5 mini-batches and -0.8 in the next 5 mini-batches, *mean square* of the weight could be given as:

    ![](images/c3eq-24.jpg)

    Thus by dividing the gradient with gives a much better learning and can be represented as:

    ![](images/c3eq-25.jpg)
*   **Adam optimization**: Similar to RMSProp, but in Adam optimization the rescaled gradient has a magnitude of less than 1 and not 1\. The weight updates in Adam optimization are set equal to the rescaled gradients multiplied by the learning rate. Adam optimization includes a *bias correction* step which solves the problem of large first update steps.

# [Conclusion](#toc.xhtml_s21a)

With this we conclude the first section and also the introductory section of this book. By now you should have a clear understanding of AI, deep learning, and ML. You should also understand the workings of a neural network and the variety of tasks and operations that can be performed in it. You should be able to calculate and solve various tasks related to neural networks and tune it to perform better using the best parameters for your network. We also saw how we can understand when our model is overfitting or underfitting and what to do when it happens to resolve it. You should also fully understand all the concepts required to run and evaluate the programs mentioned in the supervised learning chapter on classifying an Iris flower according to its characteristics. If you look back at the code in *[Chapter 2: Supervised Learning](#c02.xhtml),* you will understand that we have performed categorical cross entropy since we have used multiple classes (3) and RMSProp optimizer. You are free to run this code and try different optimizers mentioned in this chapter or you could also check few more optimizers from the PyTorch website. Happy coding!

# [SECTION 2](#toc.xhtml_p02)

# [Computer Vision](#toc.xhtml_p02)

**"Machine Learning is a core, transformative way by which we are rethinking how we are doing everything ."**

*- Sundar Pichai, Google CEO*

The upcoming two chapters mark the Computer Vision section of this book, these chapters would explain basics about Open Computer Vision libraries developed by Intel and Python Imaging Library(PIL) or Pillow. We will look at various ways to work with Images and Videos and after this section you can choose your favourite way to move forward in the coming few chapters.

# [CHAPTER 4](#toc.xhtml_c04)

# [OpenCV with Python](#toc.xhtml_c04)

We have discussed deep learning thoroughly in the previous section and I’m pretty sure you have understood the basics of it too. It’s now time to address the vision focus of this book. We will now look at computer vision basics. This chapter will help you understand how to perform operations on videos and images. We will understand the OpenCV library in this chapter and perform the basic operations that we generally need when working on computer vision. We will not use many of the deep learning or ML techniques in this chapter.

In this chapter we will discuss the following topics:

*   Computer vision and its basics
*   Open Source Computer Vision (OpenCV) library

# [Objectives](#toc.xhtml_s22a)

By the end of this chapter you should be able to:

*   Understand computer vision.
*   Understand OpenCV and its applications.
*   Implement a small face detection program.

# [4.1 Computer vision](#toc.xhtml_s23a)

Computer vision is an interdisciplinary field of Computer Science which includes working with unstructured data of images and videos to achieve a high level understanding and perform operations in areas with a requirement to automate human vision.

In the use case of this book and for the coming chapters we will work on using the knowledge gained in the earlier section on deep learning to train our models that understand image/video data and then predict in new unseen images and videos. Besides that, there are multiple tasks in computer vision that necessarily don’t require AI. Some of these popular tasks that are also covered in this book include:

*   **GUI features**: Includes operations like drawing rectangles, circles, different color palettes, and operations that you can perform on tools like paint.
*   **Image processing**: Image handling, resizing, and reconstruction including morphing, smoothing, edge, and contour detection etc. Also known as image analysis.
*   **Feature detection**: Includes operations like corner detection, feature transformations, and feature matching.

Many tasks of computer vision are simplified using ML models and as we have discussed earlier. Neural networks simplify the process of feature sampling. Some of the popular tasks in AI and computer vision that we’ll cover in this book include:

*   **Image classification**: One or more predefined classes are recognized in images, for example recognizing different dog breeds in images.
*   **Object localization**: Finding or localizing the objects in the images, finding there positions are performing more calculations accordingly.
*   **Object detection**: A combination of both the above cases, where the objects are localized in images and then classified accordingly.

Computer vision has been seen and utilized in many applications in the industry. There has been use cases where computer vision has been used as the primary source of application and not just a verification procedure. Some of these applications/fields are:

*   **Medicine**: Medicine has been an important field of application for computer vision. From critical applications such as tumor detection to subjective areas of detecting depression in patients have been some major applications of this field and research.

    ![](images/Figure-4.1.jpg)

    **Figure 4.1:** MRI scans for medical computer vision applications

*   **Machine vision**: Used in various industries to provide support in the manufacturing process. It has been used interchangeably many times with computer vision itself, but this area covers industrial applications such as package inspection for defects (similar to outlier detection), barcode readers, etc.
*   **Autonomous vehicles**: Another really interesting field for computer vision is autonomous vehicles. These vehicles have run on Mars and computer vision has been one of the most important aspects of it. Unmanned vehicles including drones and driverless cars equipped with obstacle and pedestrian detection through computer vision has proven to be an area to learn and watch for.

    ![](images/Figure-4.2.jpg)

    **Figure 4.2:** Drones with computer vision support

# [4.2 OpenCV](#toc.xhtml_s24a)

OpenCV is a computer vision library initially developed by Intel in 1999 by *Gary Bradsky* and has also been credited to *Vadim Pisarevsky* later during further development. The first release came out in the year 2000, and since then it has been used in multiple different areas. Currently, it is one of the core requirements in many ML and deep learning frameworks working in computer vision:

![](images/Figure-4.3.jpg)

**Figure 4.3:** Curiosity Mars Rover ([https://www.nasa.gov](https://www.nasa.gov)) [8]

OpenCV was developed on C/C++ and in our use case we will work on the Python wrapper for OpenCV C++ implementation. The support for NVIDIA’s CUDA core for high performance GPU support is also under development with OpenCV. This will help us to train the neural networks really fast by utilizing GPUs.

This book focuses on the OpenCV 3.X version and its Python binding OpenCV-Python with version 4.X. We are going to follow the simple approach of installing OpenCV using *pip*. Run the following command on your Python Command Prompt:

**`pip install opencv-python`**

Next import OpenCV using its abbreviation *cv2*:

`import cv2`

OpenCV supports many Python libraries like *NumPy* as well as *Matplotlib*; we will utilize both of them extensively in our programs throughout this book.

Let’s now start with a small program of working with images in OpenCV. Some of the basic utilities are as follows:

*   **Read an image**: `cv2.imread()` is the command used to read any image, in the format:

    `cv2.imread(‘Image Path’, ‘image read type’)`

    First argument is the path of the image. `cv2` loads any type of image. Second argument describes how an image should be read; this includes three different ways:

    *   **Color or cv2.IMREAD_COLOR**: Reads colored images, it is the default flag, also used as 1 argument.
    *   **Grey Scale or cv2.IMREAD_GRAYSCALE**: Reads images in grey scale only, also used as 0 argument.
    *   **Unchanged or cv2.IMREAD_UNCHANGED**: Reads the images with alpha channels, also used as -1 argument:![](images/Figure-4.4.jpg)

    **Figure 4.4:** A picture of a guinea pig

    `import cv2`

    `image = cv2.imread(r’path\to\ginu.jpeg’,1)`

    As discussed in the previous section, image data is loaded in arrays, therefore, to find the structure of your image just print the image without displaying:

    `import cv2`

    `image = cv2.imread(r’path\to\ginu.jpeg’,1)`

    `print(image)`

    `print(image.shape)`

    This will display first the array of the image and then the dimensions describing the array structure. The guinea pig picture used in *[figure 4.4](#c04.xhtml_fig4_4)* comes out with the dimensions (2048, 1536, 3), which means that it has height of 2048 and width of 1536 with 3 channels or colored (RGB), height multiplied by width provides the number of pixels used in the image.

*   **Display an image**: Images can be displayed using the `cv2.imshow()` command, the format for it is as follows:

    ![](images/Figure-4.5.jpg)

    **Figure 4.5:** Greyscale picture of the guinea pig

    `cv2.imshow(‘Image Name/String’,image-to-be-displayed)`

    First argument is a string which can be set by the user as the image’s name, the second argument is the image which was earlier read/loaded with OpenCV:

    `import cv2`

    `image = cv2.imread(r’path\to\ginu.jpeg’,1) cv2.imshow(‘ginu’,image)`

    `cv2.waitKey(0)`

    `cv2.destroyAllWindows()`

    ![](images/Figure-4.6.jpg)

    **Figure 4.6:** A color changed image of the guinea pig

    The image while being displayed, needs a few more instructions, as mentioned in the program above, *cv2.waitkey()* and *cv2.destroyAllWindows()* are the settings which describe how the window displaying the image will perform.

    *   `cv2.waitkey(0)`: An OpenCV keyboard binding functionality that informs the program how long should the display window should wait for a key stroke, after which the program will continue. The time is mentioned in the brackets, in milliseconds. If the value is passed as zero (0), it remains open indefinitely until a key stroke is registered.
    *   `cv2.destroyALLWindows()`: Destroys any open image window. To destroy any particular window, use `cv2.destroyWindow(‘window-name’)`.
*   **Write an image**: Images can be saved after processing using the `cv2.imwrite()` command:

    `cv2.imwrite(‘String or path-to-image’, image)`

    First argument of the command includes the name of the new image to be saved. This includes the path name in the string and stores the image in the location. Second argument is the image variable of the processed image:

    `import cv2`

    `image = cv2.imread(r’path\to\ginu.jpeg’,1)`

    `cv2.imshow(‘ginu’,image)`

    `cv2.waitKey(0)`

    `cv2.destroyAllWindows()`

    `cv2.imwrite(r’path\to\image.png’,image)`

    With the basics of Image operations covered, let’s try and understand some basic video operations. Videos are nothing but frames of images streaming really fast. Similar to images, videos also have three basic operations as follows:

    *   **Live Video Capture**: Video capture in OpenCV is done using the OpenCV’s `VideoCapture()` object. This object takes one argument that defines the camera being used, and if only one camera is being utilized, values ‘0’ or ‘-1’ would work fine. This object has a read functionality that captures each frame of the video and also provides a result if the frame is successfully captured. Let us look at a simple code for capturing a video through the webcam or primary camera of your computer:

        `import cv2`

        `capture = cv2.VideoCapture(0)`

        `while(True):`

        `result, frame = capture.read()`

        `print(result)`

        `cv2.imshow(‘frame’,frame)`

        `if cv2.waitKey(1) & 0xFF == ord(‘z’):`

        `break`

        `capture.release()`

        `cv2.destroyAllWindows()`

        In the above program, capture is the object created for capturing the video from the primary ‘0’ camera. The `read()` method of capture object provides us the frame and result of the image. If the frame is captured, this program would print `‘True’` while displaying a window of the running Video.

        The program also includes a trigger to stop the playing video. This program includes a `waitKey` of 1 millisecond and breaks when keyword ‘`z`’ is entered. Never forget to add such a trigger, remember the video is running on an infinite loop. Also, never forget to release the capture object; it makes sure that the video has been stopped capturing and finally similar to images destroys the window at the end.

        The details or property identifiers of the video captured can also be found using the capture object. The `capture.get(PropID)` method provides 18 such features including height and width of the frames, which can also be modified according to requirements. Additional details regarding these property identifiers are out of scope of this book.

    *   **Playing a Saved Video**: Let’s try to play a video saved in our computer through OpenCV. We have earlier discussed that in order to play a live video from camera, we need to mention the camera number in `VideoCapture(0)` object, in our case ‘`0`’.

        Similarly now since the source of our video capture is the video saved in memory itself, we will provide the video name with its path in the `VideoCapture()` object. The code is as follows:

        `import cv2`

        `capture=cv2.VideoCapture(‘sample-mp4-file.mp4’) while(capture.isOpened()):`

        `result, frame = capture.read()`

        `cv2.imshow(‘frame’,frame)`

        `if cv2.waitKey(1) & 0xFF == ord(‘z’):`

        `break`

        `capture.release()`

        `cv2.destroyAllWindows()`

        We can see from the code here that it is not very different from the previous code. The two primary differences here are the video file name and the capture object’s `isOpened()` method. The `isOpened()` method tells the loop to run until the video has finished as it cannot be an infinite loop.

        Besides the basic changes, the `waitKey()` method needs to have a different value too. Currently in the program it is set as 1, but once you run the above program you will know that the video is playing too fast. This is because the frames are just too fast for the video to play, you can slow it down by increasing the value of `waitKey()` to 25 frames/s and if you’d like to watch it in slow-motion, you can further slow it down to a 100 frames/s.

    *   **Saving a processed video**: Finally, the basics of working with video requires storing the video developed during work. It is similar to working with live videos, but it also requires a `VideoWriter()` object for saving the video and `VideoWriter_fourcc()` object for declaring the codec of the developed video file. Currently OpenCV only supports the `‘DIVX’` codec for Windows. The format for `VideoWriter()` object is as follows:

        `cv2.VideoWriter(‘path-to-save-file.avi’, codec, frames per second, (height,width), colour channels)`

        We will use the following program for developing a greyscale video of our live video capture from earlier:

        `import cv2`

        `capture = cv2.VideoCapture(0)`

        `codec = cv2.VideoWriter_fourcc(*’XVID’)`

        `outvideo = cv2.VideoWriter(‘greyvideo.avi’,codec, 60.0, (640,480),0)`

        `while(capture.isOpened()):`

        `_, frame = capture.read()`

        `Gray = cv2.cvtColor(frame,cv2.COLOR_BGR2GRAY) outvideo.write(gray)`

        `cv2.imshow(‘frame’,gray)`

        `if cv2.waitKey(1) & 0xFF == ord(‘z’): break`

        `capture.release()`

        `outvideo.release()`

        `cv2.destroyAllWindows()`

        This program involves creating a `VideoCapture(0)` object for capturing the video from supported camera in our computer, we then declare our video codec using `VideoWriter_fourcc(*’XVID’)` object which is how ‘ `DIVX` ’ gets declared as a codec. Next we set up our `VideoWriter()` object where we have added the configurations for our video, in the above program. Then we develop a 60 frames/s video with ‘0’ as the value for color channels, describing a greyscale video. Later in the loop, we convert our frames into greyscale which are then saved in `greyvideo.avi` file using `outvideo.write()` . We finally release our capture object and `outvideo` object with a break point `z` and destroy all windows.

# [Further operations on images](#toc.xhtml_s25a)

Now that we have understood the features of images and videos in OpenCV and we have a basic understanding of how to work with image and video data, let’s see a few basic operations on images that are always required when working with computer vision.

# [Image properties and resizing](#toc.xhtml_s26a)

Image properties in OpenCV can be accessed as follows:

*   **Image size**

    `print(image.size)`

    Output:

    `9437184`

*   **Image shape**

    `print(image.shape)`

    Output:

    `(2048, 1536, 3)`

*   **Image data type**

    `print(image.dtype)`

    Output:

    `uint8`

*   **Image resizing**

    `resized_image = cv2.resize(img, (100, 50))`

    `print(resized_image.shape)`

    `print(resized_image.size)`

    Output:

    `(50, 100, 3)`

    `15000`

# [Pixel manipulation](#toc.xhtml_s27a)

Let’s take a pixel from the 100th row and the 500th column of the image and print its color channels:

`px = img[100,500] print(px)`

`#Red`

`print(img[100,500,0])`

`#Green`

`print(img[100,500,1])`

`#Blue`

`print(img[100,500,2])`

Output:

`[29 38 42]`

`29`

`38`

`42`

As we can see this pixel is not a full red, green, or blue pixel. Next we will manipulate this pixel to convert it into a white pixel i.e. (255,255,255).

`img[100,500] = [255,255,255]`

`#Red`

`print(img[100,500,0])`

`#Green`

`print(img[100,500,1])`

`#Blue`

`print(img[100,500,2])`

Output:

`[255 255 255]`

`255`

`255`

`255`

# [Region of image and padding](#toc.xhtml_s28a)

We often require only a specific region of the image or a cropped image, OpenCV also provides this operation by cropping the image according to the dimensions provided. These dimensions can be understood as `[x:width,y:height]`, where `(x,y)` are the starting points of the cropped image:

`new = img[500:1200, 100:1400]`

`cv2.imshow(‘image’, Image)`

![](images/Figure-4.7.jpg)

**Figure 4.7:** A cropped picture of the guinea pig using ROI

Another requirement for image processing has been for adding padding or frames to images, also an important requirement in deep learning, explained in the further chapters. OpenCV provides most popular padding options are:

*   `Border_Constant (Constant border for the image):`

    **Structure:**

    s

    `cv2.copyMakeBorder(image,’top’,’bottom’,’right’ ,’left’,cv2.BORDER_CONSTANT)`

    `constant= cv2.copyMakeBorder(Image,10,10,10,10 ,cv2.BORDER_CONSTANT)`

    ![](images/Figure-4.8.jpg)

    **Figure 4.8:** A constant border

*   `Border_Wrap (Image Wrapped border):`

    **Structure**:

    `cv2.copyMakeBorder(image,’top’,’bottom’,’right’ ,’left’,cv2.BORDER_WRAP)`

    `constant= cv2.copyMakeBorder(Image,20,20,20,20, cv2.BORDER_WRAP)`

    ![](images/Figure-4.9.jpg)

    **Figure 4.9:** A wrap border

*   `Border_Reflect (Reflective border):`

    **Structure**:

    `cv2.copyMakeBorder(image,’top’,’bottom’,’right’ ,’left’,cv2.BORDER_REFLECT)`

    `constant= cv2.copyMakeBorder(Image,20,20,20,20,cv2\.` `BORDER_REFLECT)`

    ![](images/Figure-4.10.jpg)

    **Figure 4.10:** A Reflect border

    We have now implemented many features and operations required for a basic understanding of images and videos through OpenCV. Hopefully, you can now understand images and videos better through this brilliant library and explore more features to become an expert.

# [Face recognition](#toc.xhtml_s29a)

We will now implement a small program in OpenCV that performs face recognition on an image. It is simple program that uses OpenCV’s Haar-cascade detection. You should be able to understand most part of the script; explanations for Haar Cascade is out of scope of this book and I hope after implementing this program you will be curious enough to want to study and understand it further.

This program involves downloading an xml script for Haar Cascades available at OpenCV’s public GitHub repository (**[https://github.com/opencv/opencv/tree/master/data/haarcascade](https://github.com/opencv/opencv/tree/master/data/haarcascade)**):

`import cv2 #Load XML`

`detection_xml = cv2.CascadeClassifier(cv2.data.haarcascades + “haarcascade_frontalface_default.xml”)`

`image = cv2.imread(r’path\to\image\geek.jpg’) #Convert Image to GreyScale`

`grey = cv2.cvtColor(image, 0) #Detect faces`

`facedetection = detection_xml.detectMultiScale(grey, 1.5, 4) #Draw Bounding boxes`

`for (x,y,w,h) in facedetection:`

`image = cv2.rectangle(image,(x,y),(x+w,y+h),(0,255,0),2) #Print and Save`

`cv2.imshow(‘Image’,image)`

`cv2.waitKey(0)`

`cv2.destroyAllWindows()`

`cv2.imwrite(r’path\to\image\detected\facedetected.jpg’,image)`

![](images/Figure-4.11.jpg)

**Figure 4.11:** Face Detection

The above code is a simple implementation of face recognition in Python and OpenCV. Here the parameters for face recognition or Haar Cascade parameters are utilized by OpenCV to detect faces in images.

The code starts with a simple input from an xml file available through the Cascade Classifier module in CV2\. We further input the image as explained above and convert the image into greyscale. Furthermore, we provide the Cascade Classifier with an image to identify the faces as per the parameters. The result of this is further displayed by creating a CV2 rectangle and displaying the image.

# [Conclusion](#toc.xhtml_s30a)

This chapter explored the amazing library of OpenCV. A library that is trusted by multiple organizations for applications in computer vision. We worked on multiple tasks to understand the basic requirements in the library. We further performed face detection using only a few lines of code that is baseline for multiple different applications that use face detection. We recommend reading and exploring more about this library and exploring other implementations as well.

# [CHAPTER 5](#toc.xhtml_c05)

# [Python Imaging Library and Pillow](#toc.xhtml_c05)

In the previous chapter we saw a library built on C/C++ in a Python wrapper which covers all the computer vision tasks and is really popular. Let’s now try to understand a library which is built primarily for and on Python. The Python Imaging Library (PIL) is an imaging-based library that provides you with a variety of operations to work on images.

In this chapter we will discuss the following topics:

*   Python Imaging Library (PIL)
*   Image specific operations in PIL

# [Objectives](#toc.xhtml_s31a)

By the end of this chapter you should be able to:

*   Understand the Python-based imaging library.
*   Implement and understand the basic functionalities for imaging in PIL.
*   Differentiate between OpenCV and PIL.
*   Implement a small program to understand and find the colors of an image.

# [5.1 Python Imaging Library](#toc.xhtml_s32a)

PIL is an open source Python library developed by *Fredrik Lundh* [9, 10] from Secret Labs, AB in 1995, development for which was continued till Python versions 1.5.2 – 2.7, until 2011\. The most recent version of PIL was 1.1.7 which was released in 2009; currently the library is forked with the project ‘Pillow’ which continues its development for Python 3.x. It is primarily an image processing library and unlike OpenCV which runs on Python containers, this library is developed in Python and C itself.

PIL ideally should not be considered as an alternative to OpenCV as it is primarily an imaging library which includes reading GIFs, while OpenCV covers the whole wide field of computer vision. You can use many features and operations interchangeably from these two libraries at your leisure but be sure to check the performance, as OpenCV having being developed on C/C++ offer much better processing performance, while PIL provides you with a much better ease of development.

The primary features of PIL that are generally used in computer vision tasks and are in the scope of this book are covered in the following sections.

# [Basic image operations](#toc.xhtml_s33a)

All the basic image operations such as read, display, and save are performed through the image module of the PIL library that provides a class with the same name to represent a PIL image. The operations as described earlier are really easy to perform and are more Python-oriented.

# [Reading an image](#toc.xhtml_s34a)

Reading an image in PIL is similar to opening a file in Python but using the image module class. The format and implementation is as follows:

`PIL.Image.open(‘File name/path’,mode)`

*   `File name/path`: string, `pathlib.path` or file object.
*   `mode`: Default value and if provided should always be ‘`r`’.

    `from PIL import Image`

    `img = Image.open(‘saphira.jpg’)`

# [Displaying an image](#toc.xhtml_s35a)

Displaying an image is using the `show()` function of `Image` class. Let’s modify an image by first converting it into greyscale using PIL and then we’ll display it. The format and implementation is as follows:

![](images/Figure-5.1.jpg)

**Figure 5.1:** Image of a Labrador

`img.show()`

*   `img`: image read earlier

    `from PIL import Image`

    `img = Image.open(‘saphira.jpg’)`

    `img = img.convert(“L”)`

    `img.show()`

If you noticed here, the conversion to greyscale images in PIL is performed using the `img.convert()` function. We will discuss the different types of image formats and their conversions further in this chapter.

# [Writing/saving an image](#toc.xhtml_s36a)

Saving an image processed with PIL is performed using the `save()` function. The format, and implementation is as follows:

`img.save(‘File name/path’, ‘File format’)`

*   `img`: image read earlier
*   `File name/path: string`, `pathlib.path` or file object.

    `File Format`: image format, default `‘JPEG’`.

    ![](images/Figure-5.2.jpg)

    **Figure 5.2:** Greyscale converted image of the Labrador

    `from PIL import Image`

    `img = Image.open(‘saphira.jpg’)`

    `img = img.convert(“L”)`

    `img.show()`

    `img.save(‘saphira-grey.jpg’)`

# [Image properties and resizing](#toc.xhtml_s37a)

In PIL, image properties are similar to OpenCV, though the implementation is a bit different. The code for finding properties is as below:

`from PIL import Image`

`img = Image.open(‘saphira.jpg’)`

`print(img.size)`

`print(img.mode)`

`print(img.format)`

**Output:**

`(952, 959) RGB JPEG`

Image size in PIL represents only the height and width of an image unlike OpenCV where we would get the number of pixels of an image when we use the `size` function. PIL’s `size` function provides an output which is similar to OpenCV’s shape excluding the color channels/bands, which is represented by PIL’s `mode` function. To get the number of pixels in a PIL image, multiply the weight and height of the image with the number of channels/band. In case of a colored image, as is here, the pixel values should be 952*959*3 which is equal to 2738904.

Image channels are represented by the ‘`mode`’ function in PIL, the major types of modes in PIL are as below:

*   **1**: 1 bit bi-level (only 2 colors), 0 means black and 255 means white.

    `from PIL import Image`

    `img = Image.open(r’saphira.jpg’)`

    `img = img.convert(“1”)`

    `print(img.size)`

    `print(img.getpixel((100,600)))`

    `print(img.getpixel((100,700)))`

    **Output:**

    `(952, 959)`

    `255`

    `0`

    ![](images/Figure-5.3.jpg)

    **Figure 5.3:** Labrador image in 1 bit bi-level mode

*   **L**: 8 bit greyscale, 0 means black and 255 means white.

    `from PIL import Image`

    `img = Image.open(r’saphira.jpg’)`

    `img = img.convert(“L”)`

    `print(img.size)`

    `print(img.getpixel((100,600)))`

    `print(img.getpixel((100,700)))`

    **Output:**

    `(952, 959)`

    `154`

    `129`

*   **P**: 8-bit palette mapped image, palette mapping reduces the size of the image by reducing the colours to 256\.

    `from PIL import Image`

    `img = Image.open(r’saphira.jpg’)`

    `img = img.convert(“P”)`

    `print(img.size)`

    `print(img.getpixel((100,600)))`

    `print(img.getpixel((100,700)))`

    **Output:**

    `(952, 959)`

    `67`

    `66`

*   **RGB**: 24 bit true color.

    `from PIL import Image`

    `img = Image.open(r’saphira.jpg’)`

    `img = img.convert(“RGB”)`

    `print(img.size)`

    `print(img.getpixel((100,600)))`

    `print(img.getpixel((100,700)))`

    **Output:**

    `(952, 959)`

    `(148, 170, 88)`

    `(119, 147, 63)`

*   **RGBX:** 8-bit true colour with pad.

    `from PIL import Image`

    `img = Image.open(r’saphira.jpg’)`

    `img = img.convert(“RGBX”)`

    `print(img.size)`

    `print(img.getpixel((100,600)))`

    `print(img.getpixel((100,700)))`

    **Output:**

    `(952, 959)`

    `(148, 170, 88, 255)`

    `(119, 147, 63, 255)`

Resizing in PIL is similar to OpenCV and has the same function name `resize`, while the input arguments in PIL’s resize is just the coordinates (width, height) and the function is called as the image object’s method.

`from PIL import Image`

`img = Image.open(r’saphira.jpg’)`

`print(img.size)`

`img = img.resize((400,400))`

`print(img.size)`

**Output:**

`(952, 959)`

`(400, 400)`

# [Pixel manipulation](#toc.xhtml_s38a)

For pixel manipulation, we need to first know the colors in a pixel and then we need to modify these pixel values to successfully manipulate them. The two functions we will use are:

*   `image.getpixel()`: Gets the pixel value of the required coordinates.
    *   **Format**: `img.getpixel((x,y))`
        *   **(x,y):** coordinates of the pixel in the image in XY
*   `image.putpixel()`: Adds/overwrites pixel of requirement at the coordinate mentioned.
    *   **Format**: `img.putpixel((x,y),(r,g,b))`
        *   **(x,y):** coordinates of the pixel in the image in xy plane

            ![](images/ent.jpg) `(r,g,b)`: colour band to add/overwrite

Pixel manipulation can therefore be performed as:

`from PIL import Image`

`img = Image.open(r’saphira.jpg’)`

`print(img.getpixel((100,500)))`

`img.putpixel((100,500),(255,255,255))`

`print(img.getpixel((100,500)))`

**Output:**

`(159, 193, 99)`

`(255, 255, 255)`

# [Region of image and padding](#toc.xhtml_s39a)

To get a region of an image or crop a part of the image, PIL uses a simple function `Image.crop(box)`. The box measurements can be understood as (left, upper, right, lower). Implementation is as follows:

`from PIL import Image`

`img = Image.open(r’saphira.jpg’)`

`box = (100,350,830,750)`

`img = img.crop(box)`

`img.show()`

![](images/Figure-5.4.jpg)

**Figure 5.4:** Cropped Image of the Labrador

Padding in PIL unlike OpenCV doesn’t have any predefined functions and needs to be coded manually. So, if you are looking for padding options I would recommend using OpenCV to pad and further utilizing padded images in your PIL operations. Coding for the image padding yourself is always a very interesting task to perform.

Another important functionality from PIL is rotating the images. Rotating an image might not occur as an important task but in case of deep learning algorithms (to be discussed further), we sometimes find cases where we are provided with small datasets and we need to augment images. These augmentations are of various types and one of the most preferable ones is through rotating the images. PIL provides a simple function `Image.Rotate()` that works really. The implementation is as follows:

`img.rotate(degree)`

*   `degree`: mentioned in anti-clockwise direction.

    `from PIL import Image`

    `img = Image.open(r’saphira.jpg’)`

    `img = img.rotate(45)`

    `img.show()`

    ![](images/Figure-5.5.jpg)

    **Figure 5.5:** Rotated Image of the Labrador

    If you notice carefully, PIL adds the black margin automatically after rotating the image.

# [Image enhancing](#toc.xhtml_s40a)

The last operation that we‘ll discuss is image enhancement. PIL allows enhancing images features which serve really well when working on image related tasks and when making augmentations. Unlike the earlier operations that were performed in the image module, enhancements come under the `ImageEnhance` module. The features that can be enhanced through PIL include:

![](images/Figure-5.6.jpg)

**Figure 5.6:** Sharpness(top left), Contrast (top-right), Color (bottom-left), Brightness(bottom-right)

*   **Color**: Used to adjust colors of the image. The function is called using a band between 0 and 1, where 1 gives the original image.

    **Format**: `ImageEnhance.Color(image).enhance(band)`

    `from PIL import Image, ImageEnhance`

    `img = Image.open(r’saphira.jpg’)`

    `img = ImageEnhance.Color(img).enhance(0.2)`

    `img.show()`

*   **Contrast**: Adjusts the contrast of the image, implementation is similar to color.

    **Format**: `ImageEnhance.Contrast(image).enhance(band)`

    `img = ImageEnhance.Contrast(img).enhance(0.2)`

*   **Brightness**: Adjusts the brightness of the image.

    **Format**: `ImageEnhance.Brightness(image).enhance(band)`

    `img = ImageEnhance.Brightness(img).enhance(0.2)`

*   **Sharpness**: Adjusts the sharpness of the image

    **Format**: `ImageEnhance.Sharpness(image).enhance(band)`

    `img = ImageEnhance.Sharpness(img).enhance(0.2)`

There are many more operations and modules that you can learn and perform with PIL. For example earlier in the OpenCV chapter, we had discussed about decoders for video and image processing and saving. PIL allows you to develop your own decoders. I would recommend that you explore more techniques and operations in PIL (Pillow, [https://pillow.readthedocs.io/en/stable/](https://pillow.readthedocs.io/en/stable/)) and see how you can perform different types of image processing tasks through it.

# [A viral image](#toc.xhtml_s41a)

Now that we are clear with the basics of PIL, let us now address an implementation of a famous human sight problem and see if we can solve it through our computer vision techniques.

A famous dress picture clicked in 2015, went really viral since different people saw different colors in the picture including blue-black or golden-white. There have been multiple theories which explain about how the human vision and how the brain works. Let’s try to find out using the skills we have acquired until now to understand what color the dress actually was through computer’s vision.

`from PIL import Image, ImageEnhance`

`import webcolors`

`img = Image.open(r’Dress_jpg.jpg’)`

`#Get Colour Name`

`def colour(colour):`

`min_colours = {}`

`for key, name in webcolors.css3_hex_to_names.items():`

`r_c, g_c, b_c = webcolors.hex_to_rgb(key)`

`rd = (r_c - colour[0]) ** 2`

`gd = (g_c - colour[1]) ** 2`

`bd = (b_c - colour[2]) ** 2`

`min_colours[(rd + gd + bd)] = name`

`return min_colours[min(min_colours.keys())]`

`#Iterate over the pixels to find the pixel bands pixellist= []`

`width, height = img.size`

`for x in range(width):`

`for y in range(height):`

`[r,g,b] = img.getpixel((x,y))`

`pixellist.append(colour_name((r,g,b)))`

`#Get all unique colours and count repetitions across image`

`fullist = {}`

`allcolours = []`

`for i in set(pixellist):`

`closest_name = colour(i)`

`allcolours.append(closest_name)`

`freq = {}`

`for item in allcolours:`

`if (item in freq):`

`freq[item] += 1`

`else:`

`freq[item] = 1`

`#Sort the list to give us the most occuring colour`

`freq = {k: v for k, v in sorted(freq.items(), key=lambda item: item[1])}`

`for key, value in freq.items():`

`print (“% s : % d”%(key, value))`

![](images/Figure-5.7.jpg)

**Figure 5.7:** The Dress

In the above program we have used an additional Python library `webcolors` which provides us with an English name for the pixel band values. From the code developed above the top 10 occurring colors of the image are:

*   dimgrey: 5273
*   lightslategrey: 3634
*   darkslategrey: 2632
*   darkolivegreen: 2599
*   slategrey: 2409
*   darkgrey: 2053 7.
*   grey: 1499
*   lightsteelblue: 926 9
*   tan: 551
*   silver: 485

This output clearly suggests that the image is more a black and blue image rather than a white and golden image, which actually is the correct answer to what color ‘The Dress’ really is. So if you see a white and golden dress (like I do), you may be wrong but there’s surely a good explanation for that.

# [Conclusion](#toc.xhtml_s42a)

With this we conclude the chapter and another section of this book. I recommend that you dive deeper into these really interesting libraries, since both of them (OpenCV and PIL) are libraries big enough to have an entire book on themselves. Now that we have understood the basics of computer vision and deep learning, in the coming sections we will explore and focus more on developing neural networks using the techniques we learned in this section.

# [SECTION 3](#toc.xhtml_p03)

# [Convolutional Neural Networks for Vision](#toc.xhtml_p03)

**“Success in creating AI would be the biggest event in human history. Unfortunately, it might also be the last, unless we learn how to avoid the risks.”**

*-Stephen Hawking,
Theoretical Physicist,
Cosmologist, and Author*

In this section and the upcoming two chapters, we will learn how deep learning algorithms work in vision. We have already understood deep learning and computer vision basics and now it’s time that we explored how a combination of both works. We will learn about Convolutional Neural Networks and how they work. Later we will look at some of the most popular neural networks developed by huge organizations and universities for vision.

# [CHAPTER 6](#toc.xhtml_c06)

# [Introduction to Convolutional Neural Networks](#toc.xhtml_c06)

This chapter combines the basics of deep learning and computer vision that we have covered so far in the first two sections of this book. In this chapter, we will understand the networks that have revolutionized the vision field, while various computer vision techniques using OpenCV that have been used all over the world for many tasks, but it is **Convolutional Neural Networks** (**CNNs**) that changed the game forever with its accuracy and feature selection less techniques. There are many benefits of using CNNs and this chapter is another really necessary guide for you to understand deep learning with computer vision.

In this chapter we will discuss the following topics:

*   Convolutional Neural Networks (CNNs)
*   Weight sharing in CNN
*   Transfer learning
*   PyTorch CNN development

# [Objectives](#toc.xhtml_s43a)

By the end of this chapter you should be able to:

*   Understand Convolutional Neural Networks (CNNs).
*   Understand transfer learning and PyTorch implementations of CNN.
*   Implement a small program to classify CIFAR10 dataset with 10 different classes using PyTorch.

# [6.1 Convolutional Neural Networks (CNNs)](#toc.xhtml_s44a)

CNN is another type of ML algorithm that works particularly well in case of images and videos. It is one of the most popular deep learning algorithms that can easily perform calculations using images and videos as well as can be really useful when working with text and sound data. It removes the need for manual feature extraction and has been a really important application in various areas such as video recommendations, image analysis, and even self-driving cars.

CNNs involves two specific tasks, including:

*   Feature Learning
*   Classification

These tasks involve multiple different layers in the architecture which together works to give us classifications with high accuracy as compared to traditionally used detectors. The elements of a general CNN include:

*   Feature Learning
    *   Input
    *   Convolutional layer + RELU
    *   Pooling
    *   Convolutional layer + RELU
    *   Pooling
*   Classification
    *   Flatten
    *   Fully connected layer
    *   Softmax/sigmoid output (classifying activation)

The traditional methods of image classification using detectors included a huge amount of pre-processing, while CNN reduces most of the pre-processing (not all), yet it performs much better than many other classification algorithms. A fundamental difference between CNN and traditional methods would be that other classification algorithms would learn global patterns, while CNNs work in local spaces within the images to understand local patterns.

![](images/Figure-6.1.jpg)

**Figure 6.1:** CNN architecture [2]

Every CNN inputs image tensors of shape (height, width, channels) which we have seen earlier in the previous sections and declares the convolutional layers in different frameworks like PyTorch, Keras maybe different so even though the concepts would be same their representations or format might change. A convolutional layer includes 5 specific parameters listed below:

*   `in_channels`: Number of channels in the input image or the number of channels of the image that are inputted in the specific layer. Channels are as explained earlier, 1 for greyscale images and 3 for colored images.
*   `out_channels`: Output channels of the image in the layer where the in_channels were loaded.
*   `kernel_size`: Number of convolutions, the size of the kernel defines the convolution size and also helps us understand the number of parameters in a convolutional layer.
*   `stride`: Number of pixels shifted in a convolutional layer are also known as stride of a convolution, default value is set as 1.
*   `padding`: Padding is added to the edges of an image, default value is set as 0.

A convolutional layer can be seen as a variant of various dimensions for example 1D, 2D, or 3D, which basically means that the convolutions performed would have kernels of the mentioned dimensions, a 2 dimensional convolutional layer in PyTorch is therefore initialized as:

`nn.Conv2d(in_channels=1, out_channels=5, kernel_size=3, stride=1, padding=1)`

CNNs are distinguished from other classifiers and traditional detectors using the following characteristics for pattern recognition:

*   **Translational invariant**: There is a lot of confusion in case when the images are either aligned on a different axis or the image class to be identified is not vertically or horizontally aligned. But that does not affect any learnings in CNN layers, this is due to its translational invariant pattern learning, if the object occurs anywhere in the image like upper left or lower right it would still be recognized making it really data efficient when processing images which in case of other layers in neural networks would require products to be trained in that particular axis too to understand and recognize properly.

    ![](images/Figure-6.2.jpg)

    **Figure 6.2:** Translational Invariant Pattern Recognition

*   **Spatial hierarchies**: The features of an image class are learned in the hierarchies of layers, which means that small features of an image might be learned in the first layer while in the further layers bigger features or larger patterns may be recognized, allowing CNNs to understand complex patterns.

    ![](images/Figure-6.3.jpg)

    **Figure 6.3:** Spatial hierarchy pattern recognition

After understanding CNNs and its contents, let’s now try to understand how it works on images provided to the network. CNNs process kernel sizes or convolutions explained as above. These kernels slide in 3 x 3 or 5 x 5 size over the images with stride step size extracting all the features it can gather from the 3D patch of the image. Each such patch is then converted into 1D vectors which is further spatially joined together to provide 3D output, which has a shape of (height, width, depth).

# [Weights and parameters](#toc.xhtml_s45a)

Convolutional networks have another property known as **weight Sharing** or **tied weights** in which the same neuron with the same input weights is repeated for every position in the image while the activation of each of these neurons is computed using an input from a different small rectangle of the image, but with only the same weights that are same in all locations of the neuron. In this case, when the weights are changed, the change is same for all the neurons in the network layer. Hence, the weights for all the neurons in a convolutional layer are always the same:

![](images/Figure-6.4.jpg)

**Figure 6.4:** Image convolutions

We can also calculate the trainable weights and parameters in a convolutional layer, these calculations involve the kernel size, the channels or bands in the image and the number of layers of convolutions. Let’s try to calculate in a colored image with an input size (50,50) having twenty five 3x3 convolutions in the first layer.

This layer would provide us an output of a tensor 50x50x25 and the weights can be calculated as:

Total parameters = Weights + Bias

Number of weights = Convolution size * Number of channels of the image

Number of trainable weights = Number of weights * Number of convolutions+ 1 (bias weight)

Hence, Number of weights = 3x3x3 = 27

And, number of trainable weights = 27 x 25+1 = 675+1 = 676

Now since we cannot really just work with one layer, lets add another layer to this case with 20 more convolutional layers and since this is the second layer, weights get manipulated as:

Number of trainable weights for each neuron = 3x3x25 (previous layer) + 1 (bias weight) = 225 + 1 = 226

And with 20 more convolutions our final amount of trainable weights become = 226 x 20 = 4520

Through this you can easily understand that with an increasing number of color channels our parameters and trainable weights also increase. For example in case of a greyscale image the number of channels are 1, hence the parameters are also only multiplied by 1 to give you lesser number of parameters.

But what if we want to work on colored images but also reduce the number of parameters? We can always reduce our kernel size to perform such activities. Let’s try to compare a case of 5x5 convolutions and 3x3 convolutions to understand the workings better.

Suppose we have an image of only 1 color band, let’s try to find the parameters required in a 5x5 convolutions case:

Number of parameters = 5x5x1 + 1 = 26 weights

So instead of using 5x5 convolutions you can just use two 3x3 convolutions to reduce the parameters as:

3x3x1+1 + 3x3x1+1 = 10 + 10 = 20 weights

Similarly, reducing the kernel size can help you reduce the number of parameters. Now that we have completely understood the convolutional layer of the CNN architecture, let us try to understand the other layers as shown in *[figure 6.1](#c06.xhtml_fig6_1)*.

# [Pooling](#toc.xhtml_s46a)

The pooling layer play an important role as a down sampling strategy in case of CNNs. It basically involves pooling values of pixels to create one pixel reducing the size of the image while capturing the most information. These layers generally don’t have any trainable weights or parameters and just help the convolutional layers to down sample.

To understand better, let’s take an example of pooling 4 pixels into one pixel as illustrated in *[figure 6.5](#c06.xhtml_fig6_5)*. The pixels of the image in *[figure 6.5](#c06.xhtml_fig6_5)* are down sampled similar to pixels in *[figure 6.6](#c06.xhtml_fig6_6)*, using the strategy of max pooling, which takes the maximum of the four pixels in a 2x2 shape. Gradients in such a case propagate back to the neuron with maximum output only:

![](images/Figure-6.5.jpg)

**Figure 6.5:** Image by pixel values

In this case, you can also see the stride is set to 2 i.e. the kernel moves 2 positions to provide a maximum output from the 2x2 kernel. While this strategy also tends to lose some information as we only accept the maximum value, it still works really well. PyTorch implementation of MaxPool depends upon the dimensions, and when working on general cases MaxPool of 2 dimensions is utilized. The implementation is as follows:

![](images/Figure-6.6.jpg)

**Figure 6.6:** Max Pooled Image pixels

`torch.nn.MaxPool2d(3, stride=2)`

Parameters of the pooling layer include:

*   **Pooling**: Defines the pool size.
*   **Stride**: Defines the stride of a kernel.

# [Padding](#toc.xhtml_s47a)

One of the major issues that CNNs face is shrinking output. This can be found in images where a good amount of information is at the edges of an image. To resolve this, we have earlier seen a CNN’s parameter known as padding, this allows us to pad the image with an extra layer of zero pixels so that most of the information at the edges can also be understood well. The convolutions are thus divided into two categories:

*   **Valid convolutions**: No padding is required in the image and we are free to proceed further.
*   **Same convolutions**: We pad in a way that the output size of the image is still the same as the original input size.

A simple formula to add padding in such a way is given below:

![](images/p107.jpg)

*   **P**: Padding size
*   **K**: Kernel size or frame size

# [Transfer learning](#toc.xhtml_s48a)

The final topic to discuss before we move on to the implementations of a CNN classifier program is transfer learning. We have already seen and understood earlier that in deep learning we are working with a huge number of layers, parameters, and our computations increase as we work on image data that includes multi-dimensional arrays. For training neural networks, it might take days or weeks on multiple GPUs on huge datasets, hence we need to have a way to reduce this time complexity.

Specifically for such issues, we use the strategy of transfer learning, where in, we want to train a network with less amount of data and reduced time. We use the weights of a pre-trained network and add it to the second last layer of our network and re-train it with our data. This gives us an acceptable performance network with much less data and time required to train the full network again.

# [CNN classifier implementation using CIFAR 10 and PyTorch](#toc.xhtml_s49a)

With all this information understood, let’s proceed to the implementation of CNN classifier program. The dataset we will use in this program is called the CIFAR10 dataset developed by *Alex Krizhevsky*[29], it consists of 60,000 images of 32x32 size of 10 classes, with 6000 images of each class. The 10 classes in the dataset are:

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

All the classes are mutually exclusive, and the class truck is not included in the `Automobile` class. For loading the dataset in PyTorch we will use the `torchvision` library from PyTorch that provides us with various tools, famous networks, and datasets for working on computer vision tasks in PyTorch. We will discuss more on this library in the upcoming chapters and it’s all right if you don’t understand it completely in this implementation.

`import torch import torchvision`

`import torchvision.transforms as transforms`

`import torch.nn as nn`

`import torch.nn.functional as F`

`import torch.optim as optim`

`#Tranforming Images to Tensors`

`transform = transforms.Compose([transforms.ToTensor(),`

`transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])`

`#Downloading and Loading the Dataset`

`trainset = torchvision.datasets.CIFAR10(root=’./CIFAR10’, train=True, download=True, transform=transform)`

`trainloader = torch.utils.data.DataLoader(trainset, batch_size=16,`

`shuffle=True, num_workers=0)`

`testset = torchvision.datasets.CIFAR10(root=’./CIFAR10’, train=False, download=True, transform=transform)`

`testloader = torch.utils.data.DataLoader(testset, batch_size=16, shuffle=False, num_workers=0)`

`#Class values`

`classes = (‘plane’, ‘car’, ‘bird’, ‘cat’, ‘deer’, ‘dog’, ‘frog’, ‘horse’, ‘ship’, ‘truck’)`

`#Setting up the Network class Net(nn.Module):`

`def init (self):`

`super(Net, self).` `init ()`

`#First Convolutional Layer`

`self.conv1 = nn.Conv2d(3, 8, 5)`

`#MaxPool Layer`

`self.pool = nn.MaxPool2d(2, 2)`

`#Second Convolutional Layer`

`self.conv2 = nn.Conv2d(8, 16, 5)`

`#Linear Flattening Layer`

`self.fc1 = nn.Linear(16 * 5 * 5, 120)`

`#Further Flattening of the layer`

`self.fc2 = nn.Linear(120, 84)`

`#Output with 10 classes`

`self.fc3 = nn.Linear(84, 10)`

`def forward(self, x):`

`x = self.pool(F.relu(self.conv1(x)))`

`x = self.pool(F.relu(self.conv2(x)))`

`x = x.view(-1, 16 * 5 * 5)`

`x = F.relu(self.fc1(x))`

`x = F.relu(self.fc2(x))`

`x = self.fc3(x)`

`return x`

`net = Net()`

`#Setting up the loss function and Optimizer`

`criterion = nn.CrossEntropyLoss()`

`optimizer = optim.Adamax(net.parameters(), lr=0.01)`

`#Running the epochs num_epoch = 5`

`total_step = len(trainloader)`

`for epoch in range(num_epoch):`

`running_loss = 0.0`

`for i, data in enumerate(trainloader, 0):`

`inputs, labels = data`

`optimizer.zero_grad()`

`outputs = net(inputs)`

`loss = criterion(outputs, labels)`

`loss.backward()`

`optimizer.step()`

`running_loss += loss.item()`

`if i % 2000 == 1999:`

`print(‘Epoch [%d/%d], Step [%d/%d], Loss: %.3f’ %(epoch`

`+ 1, num_epoch, i + 1,total_step, running_loss / 2000))`

`running_loss = 0.0`

`#Calculating Accuracy of the model developed true = 0`

`total = 0`

`with torch.no_grad():`

`for data in testloader:`

`images, labels = data`

`outputs = net(images)`

`_, predicted = torch.max(outputs.data, 1)`

`total += labels.size(0)`

`true += (predicted == labels).sum().item()`

`print(‘Accuracy: %d %%’ % (100 * true / total))`

`#Printing Accuracy Class Wise`

`true_class = [0.0] * len(classes)`

`total_classes = [0.0] * len(classes)`

`with torch.no_grad():`

`for data in testloader:`

`images, labels = data`

`outputs = net(images)`

`_, predicted = torch.max(outputs, 1)`

`c = (predicted == labels).squeeze()`

`for i in range(4):`

`label = labels[i]`

`true_class[label] += c[i].item()`

`total_classes[label] += 1`

`for i in range(10):`

`print(‘Accuracy of %5s : %2d %%’ % (`

`classes[i], 100 * true_class[i] / total_classes[i]))`

**Output**:

`0it [00:00, ?it/s]Downloading h``ttps://www.cs.toron``to.edu/ kriz/cifar-10-python.tar.gz to ./CIFAR10cifar-10-python.tar.gz`

`100170500096it [01:00, 2230950.04it/s]`

`Epoch [1/5], Step [2000/3125], Loss: 1.682`

`Epoch [2/5], Step [2000/3125], Loss: 1.379`

`Epoch [3/5], Step [2000/3125], Loss: 1.263`

`Epoch [4/5], Step [2000/3125], Loss: 1.178`

`Epoch [5/5], Step [2000/3125], Loss: 1.101`

`Accuracy: 57 %`

`Accuracy of plane : 67 %`

`Accuracy of car : 72 %`

`Accuracy of bird : 42 %`

`Accuracy of cat : 41 %`

`Accuracy of deer : 31 %`

`Accuracy of dog : 50 %`

`Accuracy of frog : 75 %`

`Accuracy of horse : 49 %`

`Accuracy of ship : 78 %`

`Accuracy of truck : 65 %`

![](images/Figure-6.7.jpg)

**Figure 6.7:** 16 randomly taken images from CIFAR10 dataset

The above program performs the full operation of CNN Classification with the properties as below:

*   **Training Set**: 50000 images
*   **Test Set**: 10000 images
*   **Image size**: 32x32
*   **Accuracy**: 57%
*   **Optimizer**: Adamax
*   **Loss Function**: Categorical Cross Entropy

The implementation process of the program can be understood as:

*   Load dataset and transform to tensors
*   Set up the network
*   Add optimizer and loss function
*   Train the network
*   Calculate accuracy of the network on test set and class-wise accuracy

# [Conclusion](#toc.xhtml_s50a)

This script provides a simple solution to first create your own CNN, we have used the standard layers here. I’d recommend performing more hands on operations by adding more different types of layers and try to achieve a better accuracy. You are free to add regularizations like dropout as the above implementation is just the core model. In the coming chapter we will discuss about the library `torchvision` we implemented in this program above and through that implement famous neural network architectures.

# [CHAPTER 7](#toc.xhtml_c07)

# [GoogLeNet, VGGNet, and ResNet](#toc.xhtml_c07)

Previous chapter explained so much about CNNs and how it performs really well in case of vision data, but we also saw that the accuracies on CIFAR10 dataset weren’t that great either. This might give us some values and we may be able to tweak it further to get a lesser loss, but would it still be good enough for a production level use case? I wouldn’t think so, we need a better algorithm or a better network architecture that reduces the loss further. Hence, we will look at three such state of the art architectures in this chapter which have been known throughout the world for their performances and a library from PyTorch that makes our life really easy in implementing such architectures.

In this chapter we will discuss the following topics:

*   GoogLeNet
*   VGGNet
*   ResNet
*   Torchvision

# [Objectives](#toc.xhtml_s51a)

By the end of this chapter you should be able to:

*   Understand some of the most popular state of the art architectures.
*   Understand and implement `torchvision` library from PyTorch.

# [7.1 GoogLeNet](#toc.xhtml_s52a)

GoogLeNet is an incarnation of state of the art architecture developed by **Google for ImageNet Large-Scale Visual Recognition Challenge 2014** (**ILSVRC14**) code named Inception[39] and also the winner of classification tasks in the competition. This architecture has twenty two deep network layers with parameters or twenty seven including pooling layers, while it actually represents around 100 layers. GoogLeNet had surpassed the best architectures in case of accuracies and had also utilized almost 12 times fewer parameters, it has been developed keeping in mind real world use and not just for academic development. It utilizes the Inception module developed by Google itself and includes an increased network depth.

![](images/Figure-7.1.jpg)

**Figure 7.1:** GoogLeNet Architecture [39]

A general understanding for improving a neural network is by increasing the size of network as well as increasing the width or number of units in a network. While this comes out to be a promising approach it also faces an issue of *vanishing gradient* since the network starts forgetting gradients as the network size increases, this is due to the activation function and their effects from their properties, for example, chain rule in tanh and in sigmoid since the output is reduced between 0 and 1 leading to a significant change in input but less or no change in output. Computations in neural networks is another factor of issue that is seen in cases of big architectures, a higher number of convolutional layers also mean higher numbers of computations and in the case of CNNs a single uniform increase in convolutions is equivalent to quadratic increase in computations.

GoogLeNet resolves such issues by replacing fully connected layers with sparsely connected or distributed layers, which is inspired from the ground-breaking work published in a paper from *Princeton* and Microsoft known as **Provable Bounds for Learning Some Deep Representations**[18]. The paper describes that the network topology of a sparse deep network can be constructed in layers using the correlation statistics of the preceding layer and by clustering neurons with highly correlated outputs.

The Inception architecture’s main focus is to compare how an optimum sparse or scattered network can be utilized with sparse components rather than densely connected or fully connected components while still built on convolutional blocks and had started with the same concept of trying to find a hypothetical output of a sophisticated network built on sparse structure.

![](images/Figure-7.2.jpg)

**Figure 7.2:** Inception Module[39]

GoogLeNet includes the following layers:

*   Convolution
*   Inception
*   Max pool
*   Average pool
*   Dropout
*   Linear
*   Softmax

These layers can be understood better in *[table 7.1](#c07.xhtml_tab7_1)*. GoogLeNet’s Inception model utilizes multiple inception modules for learning, these come with weighted layers and for counting the number of layers in the model you should check out the depth or number of layers of model. The base model is always a CNN model and a thorough understanding of the previous chapter on CNN would help you to easily understand how more layers are fit into the CNN model making it deeper and better in performance:

| **Layer** | **Patch Size/Stride** | **Depth** |
| Convolution | 7x7/2 | 1 |
| Max Pool | 3x3/2 | 0 |
| Convolution | 3x3/1 | 2 |
| Max Pool | 3x3/2 | 0 |
| Inception(3a) |  | 2 |
| Inception(3b) |  | 2 |
| Max Pool | 3x3/2 | 0 |
| Inception(4a) |  | 2 |
| Inception(4b) |  | 2 |
| Inception(4c) |  | 2 |
| Inception(4d) |  | 2 |
| Inception(4e) |  | 2 |
| Max Pool | 3x3/2 | 0 |
| Inception(5a) |  | 2 |
| Inception(5b) |  | 2 |
| Average Pool | 7x7/1 | 0 |
| Dropout(40%) | 7x7/1 | 0 |
| Linear |  | 1 |
| Softmax |  | 0 |

**Table 7.1:** GoogLeNet Inception model

# [7.2 VGGNet](#toc.xhtml_s53a)

We have briefly seen this architecture earlier in the first section, lets now try to understand it better. VGGNet was the neural network architecture that held the first runners up position in ILSVRC14 after GoogLeNet.

It is another famous state of the art deep neural net from the Visual Geometric Group of University of Oxford [38] (*[figure 7.3](#c07.xhtml_fig7_3)*). VGGNet while was the runner up in case of the classification task, it came first in the localization task of the same competition. Localization as a topic that would come up later in the next section, but an initial definition for it is to accurately create a bounding box of the identified object/class in an image:

![](images/Figure-7.3.jpg)

**Figure 7.3:** VGG-16, 16 layered deep learning architecture [15]

The authors of VGGNet were particularly trying to reduce the number of parameters utilized for less computation complexity by reducing the convolution sizes as explained earlier in the previous chapter for example by using two 3x3 convolutions instead of one 5x5 convolutions.

The layers in the VGGNet include:

*   Convolutional layers with smaller receptive fields (3x3 and 1x1) with ReLU activations
*   Max Pool
*   Fully rectified or connected layer with ReLU activations
*   Softmax

VGGNet has two specific high performing variations i.e. VGG16 and VGG19, and a total of 6 variations according to the layers, kernel size and number of channels. Let’s look at these variations below:

*   **VGG11(A)**: Architecture with 11 weighted layers, having 3x3 convolutions.
*   **VGG11(A-LRN)**: Architecture with 11 weighted layers and a non-weighted local response normalization, having 3x3 convolutions.
*   **VGG13(B)**: Architecture with 13 weighted layers, having 3x3 convolutions.
*   **VGG16(C)**: Architecture with 16 weighted layers, having 3x3 and 1x1 convolutions.
*   **VGG16(D)**: Architecture with 16 weighted layers, having 3x3 convolutions.
*   **VGG19(E)**: Architecture with 19 weighted layers, having only 3x3 convolutions.

The C and D configurations are the ones that perform really well, and the only difference noticed is the use of different convolutions in layer depth. All the architectures follow a similar style of number of channels used according to the layers and stride 1.

The usage of 1x1 convolutions help in reducing the parameters involved, thus reducing number of computations and more importantly it also increases the non-linearity of decision function without affecting the receptive fields of the convolutional layers. The architecture of VGG16 (C) therefore can be seen as: the full architecture follows a single stride value which allows it to convolve throughout the image at each and every pixel value.

VGG19 (E) gives the least validation error on the ImageNet dataset of only 25.5% for top-1 classes at a single scale i.e. the image input and output scale set as same, while VGG16 (D) with lesser parameters and layers gives 25.6%. Similar is the case of best performing top-5 classes where VGG19 (E) gives only 8.0% error and VGG16 (D) 8.1%. Thus even though having lesser number of layers and parameters both perform really similar. These error values only reduce further when the scale for input and output is different and multiple and both the nets give the same error of 24.8% for top-1 and 7.5% for top-5 classes.

# [7.3 ResNet](#toc.xhtml_s54a)

We have already discussed two of the best architectures that scored really good results in ILSVRC 2014, these architectures provided us error percentages less than 10% and were the best of competitors each reigning in their specific areas i.e. classification and localization. But ILSVRC 2015 and COCO 2015 gave us another deep neural network developed by experts at Microsoft that came by storm and had no competition:

| **Layer** | **Patch Size/Stride(Channels)-Number** | **Depth** |
| Convolution | 3x3/1(64) | 2 |
| Max Pool |  | 0 |
| Convolution | 3x3/1(128) | 2 |
| Max Pool |  | 0 |
| Convolution | 3x3/1(256)-2,1x1/1(256)-1 | 3 |
| Max Pool |  | 0 |
| Convolution | 3x3/1(512)-2,1x1/1(512)-1 | 3 |
| Max Pool |  | 0 |
| Convolution | 3x3/1(512)-2,1x1/1(512)-1 | 3 |
| Max Pool |  | 0 |
| Fully Connected(4096) |  | 1 |
| Fully Connected(4096) |  | 1 |
| Fully Connected(1000) |  | 1 |
| Softmax |  | 0 |

**Table 7.2:** VGG-16 model C

The **Residual Neural Network** (**ResNet**)[27] developed by Microsoft was the winner of ILSVRC 2015 and COCO 2015 in all the categories for computer vision which included ImageNet classification, ImageNet localization, and COCO detection, COCO segmentation with an error of only 3.57% on top-5 for the ImageNet dataset which is almost half of what VGG16 or VGG19 provides.

Let’s first try to understand how this network performed so well beating the former two networks in every area and then look at the architecture properly in detail.

We have already discussed in GoogLeNet that as the layers of networks increase and gets deeper, it develops the issue of vanishing gradient which is taken care with normalized initialization allowing the networks with multiple layers to converge with back propagation. But another issue that comes up from this convergence is that the accuracy also starts to degrade rapidly which is not caused by overfitting and thus adding more layers lead to higher training errors:

![](images/Figure-7.4.jpg)

**Figure 7.4:** ResNet34[27]

To address such an issue, ResNet uses deep residual learning, which basically involves identity mapping or instead of passing values to each stacked layers directly, fits a desired underlying mapping or explicitly fits these layers with residual mapping, which according to ResNet’s team makes it easier to optimize the residual mapping than to original mapping. These networks provide accuracy gains substantially better when increasing depths of the network producing better results:

![](images/Figure-7.5.jpg)

**Figure 7.5:** Residual Learning

Let’s now look at the layers in ResNet:

*   Convolutional
*   Max pool
*   Average pool
*   Fully connected
*   Softmax

Similar to VGGNet, ResNet also provides multiple layered architectures as follows:

*   **ResNet18**: 18 weighted layers, having 3x3 convolutions
*   **ResNet34**: 34 weighted layers, having 3x3 convolutions
*   **ResNet50**: 50 weighted layers, having 3x3 and 1x1 convolutions
*   **ResNet101**: 101 weighted layers, having 3x3 and 1x1 convolutions
*   **ResNet152**: 152 weighted layers, having 3x3 and 1x1 convolutions

A good question that would come into anyone’s mind after reading the number of layers in ResNet 152 is *What about the computational complexity? It must increase if there are so many layers*. ResNet152 while being 8 times deeper than VGG nets still has lower complexity than VGG nets, another reason why they are so amazing.

ResNet maintain a stride of throughout the network. Let’s look at ResNet50’s architecture by each layer since in the upcoming sections on object detection. We will be using ResNet50 mostly. With all these architectures discussed, you can get a good intuition of how much research and effort is put into providing the world with such state of the art architectures, that give amazing accuracies and are computationally efficient too. There are many more such architectures which participate, and I would totally recommend you to look through them:

| **Layer** | **Patch Size/Stride(Channels)-Number** | **Depth** |
| Convolution | 7x7/2(64) | 1 |
| Max Pool | 3x3/2 | 0 |
| Convolution | 3x3/2(64)-3,1x1/2(64)-3,1x1/2(256)-3 | 9 |
| Convolution | 3x3/2(128)-4,1x1/2(128)-4,1x1/2(512)-4 | 12 |
| Convolution | 3x3/2(256)-6,1x1/2(256)-6,1x1/2(1024)-6 | 18 |
| Convolution | 3x3/2(512)-3,1x1/2(512)-3,1x1/2(2048)-3 | 9 |
| Average Pool |  | 0 |
| Fully Connected(1000) |  | 1 |
| Softmax |  | 0 |

**Table 7.3:** ResNet-50 model

Now it’s the time to understand a library that brings such beautiful architectures without needing to code them from scratch to our rescue, PyTorch’s vision library `torchvision`.

# [7.4 Torchvision](#toc.xhtml_s55a)

Torchvision is a library in PyTorch which is specifically created for computer vison focus in PyTorch’s deep learning module. We have understood and implemented many things from scratch until now including the CNN classifier implementation in the previous chapter, but now since we have understood a great deal of architectures which is actually a hectic job to implement from scratch, let’s use this library to use the before mentioned architectures and understand its usage.

Torchvision library is downloaded generally when installing PyTorch (remember the procedure?) and can also be separately installed according to your PyTorch version.

![](images/Figure-7.6.jpg)

**Figure 7.6:** PyTorch Installation Guide on PyTorch Website

It includes six important methods for utilization as listed below:

*   Datasets
*   IO
*   Models
*   Ops
*   Transforms
*   Utils

Let’s iteratively look at these methods and understand its implementation for us to work on them.

# [Datasets](#toc.xhtml_s56a)

Torchvision provides us with a great deal of datasets. These datasets are really popular and generally are or have been utilized in competitions of computer vision. The datasets need to be loaded using PyTorch’s `Dataloader` method. Let’s go through this important utility before we move on to our `Datasets` method.

PyTorch’s utility library includes a method for data which includes a class known as **Data Loader**, this class represents a Python iterable to run over and read a dataset is represented as:

`torch.utils.data.DataLoader(dataset, batch_size=1, shuffle=False, sampler=None, batch_sampler=None, num_workers=0, collate_fn=None, pin_memory=False, drop_last=False, timeout=0, worker_init_fn=None)`

Where:

*   `dataset`: Represents the dataset that needs to be loaded.
*   `batch_size`: Batch size of the dataset to be loaded.
*   `shuffle`: Shuffle the dataset when loading.
*   `Sampler`: For loading samples of iterable datasets.
*   `batch_sampler`: For loading samples of iterable datasets in batches.
*   `Num_worker`: Workers (jobs in CPU) assigned to process the data loading.
*   `Collate_fn`: Process a list of samples to form a batch.
*   `pin_memory`: Host to device transfer of the dataset.
*   `drop_ast`: For ignoring the last batch in the dataset.
*   `timeout`: timeout utility.
*   `worker_init_fn`: Assigning workers to subset of data.

Now that we have understood how we can load our dataset in our programs, let’s discuss further on the `Datasets` class of `Torchvision`. We have seen earlier, how to load CIFAR10 dataset, lets revisit it again here:

`import torch`

`import torchvision`

`import torchvision.transforms as transforms`

`transform = transforms.Compose([transforms.ToTensor(),`

`transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))])`

`cifar_data = torchvision.datasets.CIFAR10(root=r’\Desktop\Datasets-torchvision’, train=True, download=True, transform=transform)`

`data_loader = torch.utils.data.DataLoader(cifar_data, batch_size=4, shuffle=True, num_workers=0)`

This program if dataset not found in the root directory mentioned, downloads a TAR file `cifar-10-python.tar.gz` first and then extracts it to create a folder `cifar-10-batches-py` which includes the dataset divide into batches of small datasets, test dataset, and a metadata file for the dataset. The transforms are applied to normalize the images into a standard format (explained in further chapters), the `DataLoader` then loads the data in batch sizes mentioned and shuffles it, thereby providing us a dataset of images in a matter of minutes.

There are multiple datasets available through this class including ImageNet and COCO which we have discuss earlier.

# [IO](#toc.xhtml_s57a)

IO class in `torchvision` provides the utility to read, write, and load videos in PyTorch. There are currently three methods in this class as follows:

*   `read_video`: Used for reading a video from a file, including video and audio frames.

    `torchvision.io.read_video(filename, start_pts=0, end_pts=None, pts_unit=’pts’)`

    *   `filename`: Name of the video file.
    *   `start_pts`: Defines the starting points, inputs float, or `int` value depending upon `pts` unit.
    *   `end_pts`: Defines the end point of the video capture.
    *   `pts_unit`: Defines the parameter of video usage, points/frames, (`int`) or seconds(`float`).
*   `read_video_timestamps`: Reading the timestamps of video file.

    `torchvision.io.read_video_timestamps(filename, pts_unit=’pts’)`

    *   `filename`: Name of the video file.
    *   `pts_unit`: Defines the parameter of video usage, points/frames (`int`) or seconds(float).
*   `write_video`: Writing a video to a file.

    `torchvision.io.write_video(filename, video_array, fps: Union[int, float], video_codec=’libx264’, options=None)`

    *   `filename`: Name of the video file.
    *   `video_array`: Tensor containing the individual frames as uint8 as [T,H,W,C] format.
    *   `fps`: Frames per second of the video.

# [Models](#toc.xhtml_s58a)

The `models` subpackage is probably the one we have been waiting for, it contains the definitions of many important models that have been developed already and are ready for use with some processing. These models are divided into four categories according their respective tasks, some of the examples are as follows:

*   **Classification**: GoogLeNet, VGGNet, ResNet
*   **Semantic Segmentation**: FCN ResNet50, ResNet101
*   **Object Detection, Instance Segmentation and Person Keypoint Detection**: Faster R-CNN ResNet-50 FPN
*   **Video Classification**: ResNet 3D

We have already understood classification well for now and to import the model is as follows:

`torchvision.models.resnet50(pretrained=False, progress=True, **kwargs)`

*   `Pretrained`: Returns a pre-trained model if True, otherwise an untrained model.
*   `Progress`: Provides the progress bar of the download progress of the model.

We will discuss object detection models in the next section and it’s recommended that you check the other models out and get a good grasp of it.

# [Ops, Transforms, and Utils](#toc.xhtml_s59a)

Torchvision library includes three more subpackages that are really necessary for usage in computer vision tasks and include the operations which are similar to the tasks explained in the computer vision section with OpenCV and PIL. The topics are out of scope of this chapter and would be discussed further in the next section of object detection which would utilize all of these functionalities more and would give you an intrinsic idea of their usage.

# [Conclusion](#toc.xhtml_s60a)

This concludes our third section of CNN for computer vision, I hope by now you can understand CNNs enough to implement them yourself. You also now know how the greatest companies and universities in the world compete in competitions providing the world with state of the art architectures. We further understood the architectures of GoogLeNet, VGGNet and ResNet and how `Torchvision` library allows you to go hands on in such architectures and implement them yourself, bringing them into your control. I would recommend you look into these architectures further and implement them on different datasets. There are many ways to dive inside these models in PyTorch and you have already understood transfer learning to reuse them, so try and maybe improve them further. All the best!

# [SECTION 4](#toc.xhtml_p04)

# [Object Detection](#toc.xhtml_p04)

**“It seems probable that once the machine thinking method had started, it would not take long to outstrip our feeble powers. They would be able to converse with each other to sharpen their wits. At some stage therefore, we should have to expect the machines to take control.”**

*-Alan Turing*

In this section, we will understand one of the most difficult tasks in vision for deep learning, object detection. We have already seen different popular architectures and have a good understanding of vision tasks. We have understood classification, but how do we understand detection? How do we find where the object or class is present in the image? In the coming four chapters, we will understand and answer such questions, we will also implement multiple algorithms on two different frameworks for our better and comparative understanding.

# [CHAPTER 8](#toc.xhtml_c08)

# [Understanding Object Detection](#toc.xhtml_c08)

In the earlier chapters, we saw how popular networks are built around the basic CNN model to give us great accuracies in image classification and how they compete in challenges that score them on the basis of image classification and localization. In this chapter we will discuss these attributes further along with one of the really important topics in computer vision with deep learning i.e. object detection. We will understand the basics of performing object detection and also discuss an important metric to evaluate our algorithms on the same. Topics discussed in this chapter will set the basis for further chapters and give you a good understanding of how to implement object detection algorithms in the coming chapters.

In this chapter we will discuss the following topics:

*   Introduction to object detection
*   Classification
*   Localization
*   Detection
*   mean Average Precision (mAP)

# [Objectives](#toc.xhtml_s61a)

By the end of this chapter you should be able to:

*   Understand the basics of implementing any object detection algorithm.
*   Understand how algorithms are evaluated in object detection.

# [8.1 Introduction to object detection](#toc.xhtml_s62a)

Object detection in simple words finds objects in images and categorizes or classifies them. This term broadly can be understood easily but it gets a little complex when you try to interpret it in computer vision. There are multiple ways of performing object detection and similar to other areas like classification it does not need to be done through deep learning only for example the Haar Cascade’s face detection implementation in *[Chapter 4: OpenCV with Python](#c04.xhtml)* on OpenCV, reason for using deep learning is again similar i.e. to to increase our accuracy. In the previous chapters, we saw that in Image Classification competitions like ImageNet and COCO, the two important attributes are image classification and localization, which help us identify which network performs better. Thus the three important tasks we need to understand really well before moving forward that are also the subtask of its next task are[37]:

*   Classification
*   Localization
*   Detection

![](images/Figure-8.1.jpg)

**Figure 8.1:** Object Detection on the previously used images

# [8.2 Classification](#toc.xhtml_s63a)

For a simple classification task, the images generally have a single dominant object and the whole image is classified accordingly. We have already discussed classification as a task earlier in the previous sections and have performed an exercise to classify images according to the object in the image (CIFAR10 dataset classification).

It’s important to notice that in basic image classification practice, algorithms do not particularly provide any dimension to find where the class exists in the image as you can see in the *[figure 8.2](#c08.xhtml_fig8_2)*, we only get a class name which is dominant in the image:

![](images/Figure-8.2.jpg)

**Figure 8.2:** Image Classification

# [8.3 Localization](#toc.xhtml_s64a)

To find the position of object in the image we require the object to be localized, this localization is performed using regression layers in the networks which provide us with bounding box coordinates at each spatial location and scale. The model is trained with bounding box coordinates of the training set objects to return bounding box coordinates of the predicted class or test set objects. One of the most generalized way in which bounding boxes are defined and utilized by most frameworks and algorithms is:

![](images/c8eq-1.jpg)

Here and signifies the minimum of your (x,y) coordinates and , the maximum.

![](images/Figure-8.3.jpg)

**Figure 8.3:** Image Localization and Classification

Some more tools for image processing and visualizations like `matplotlib` in Python can be really useful for such a case. Matplotlib’s `Patches` subclass includes a `Rectangle` patch which makes it really easy for plotting the bounding boxes while the calculations required by a `Rectangle` patch is little different and can be understood as a standard for many image processing tools in different programming languages. It can be represented as:

![](images/c8eq-2.jpg)

Where,

![](images/c8eq-3.jpg)

Localization works along with classification in network layers. The features are shared between both classifications and regression layers and the final Softmax layer provides us probabilities or confidence levels of the class predicted in the boxes.

In competitive scenarios, the bounding box coordinates predicted should have an intersection of at least 50% with the original ground truth boxes or the criterion of **intersection over union** (**IoU**)[7] and to understand IoU better let’s first understand detection in vision.

# [8.4 Detection](#toc.xhtml_s65a)

Detection is the case of identifying or detecting objects in images. It includes both the tasks mentioned before and can be better understood in case of images with multiple objects to be detected.

In the *[figure 8.4](#c08.xhtml_fig8_4)*, you can see multiple objects are being recognized in the same image. They have been localized with bounding boxes and classified according to their classes. There are multiple different algorithms through which we address object detection altogether with its subtasks, which would be explained in the next chapter.

![](images/Figure-8.4.jpg)

**Figure 8.4:** Object Detection

Now that we have a brief idea, let’s further understand IoUs and its relevance in object detection. IOU is an evaluation metric necessary in object detection. We already know that for classification we can use entropy or Log Loss to evaluate our model, but in case of object detection the bounding boxes need to be compared to get a better understanding of the model’s performance. For training our object detection models, we use images and bounding box coordinates as mentioned in the localization subtopic. These are further passed into multiple classifications and regression layers of our model that share weights as they are convolutions and provide us with generally three predictions for new images which are:

*   **Bound box coordinates**: The bounding boxes of the objects detected in the coordinates as .
*   **Labels**: Labels or class names of the bounding boxes predicted above.
*   **Confidence scores**: Confidence or Probability scores of the classes detected.

These predicted bounding boxes values look really accurate when observed from a naked eye, but it would be really ambitious to think that these boxes fit perfectly or have the same dimensions as the ground truth boxes developed for the objects in image. But if the predicted boxes are not exactly as the ground truth boxes, are we to think that the model is not performing well? No, if the classes are predicted well in the boxes, it may have a slight difference than the ground truth. This brings in the important concept of IoU, which basically is to find how well the two boxes i.e. ground truth and predicted boxes meet and intersect. Thus, IoU can be represented as:

![](images/c8eq-4.jpg)

In general circumstances and even at competitive levels the accepted minimum IoU has been 50%, which basically means, that the overlap of the bounding boxes should be more than 50% in IoU and obviously should be of the same class. Many competitions have also utilized IoUs like 75% and even 90% to evaluate their models which again makes it more competitive and accurate.

![](images/Figure-8.5.jpg)

**Figure 8.5:** Intersection Over Union

We have very well understood the metric to calculate the localization performance of our algorithm, but it’s still not sufficient to understand the real performance of our model. Let’s now look at the evaluation metric that is used globally to check performance of any object detection model.

![](images/Figure-8.6.jpg)

**Figure 8.6:** IoU values, good (top-left), great (top-right), not acceptable (mid-bottom)

# [8.5 mean Average Precision (mAP)](#toc.xhtml_s66a)

For classification tasks, some of the most important metrics for evaluation include confusion matrix which provides us with precision and recall values, thus giving us F1 score. But in case of evaluating object detection, we need to consider the IoU with precision and recall values. Therefore, we use the mean Average Precision (mAP) score, let’s first revisit confusion matrix to thoroughly understand mAP score.

As in the given *[figure 8.7](#c08.xhtml_fig8_7)*, confusion matrix has four specific values that we require moving forward in understanding the mAP score. These values combined with IoU values are used as:

![](images/Figure-8.7.jpg)

**Figure 8.7:** Confusion Matrix

The variables mentioned in the confusion matrix are as follows:

*   **True positive**: Intersection of the ground truth box and prediction box is greater than 50% and both belong to the correct class.

    ![](images/Figure-8.8.jpg)

    **Figure 8.8:** True Positive box with more than 50% IoU

*   **False negative**: Intersection is greater than 50% with the incorrect class or there is no detection in the image.

    ![](images/Figure-8.9.jpg)

    **Figure 8.9:** False Negative box with more than 50% IoU and incorrect class

*   **False positive**: Intersection is less than 50% or has a duplicate predicted box.

    ![](images/Figure-8.10.jpg)

    **Figure 8.10:** False Positive box with less than 50% IoU and duplicate box

*   **True negative**: A case not considerable for evaluation typically means no detection in both ground truth and predicted case.

    Further, we evaluate the average precision using interpolated precision which penalizes the calculations, it is evaluated using the below mentioned three metrics:

*   **Precision**:![](images/c8eq-5.jpg)
*   **Recall**:![](images/c8eq-6.jpg)
*   **Confidence Level**: The probability or confidence scores received from predictions using Softmax.

Interpolated precision is further calculated using the formula:

![](images/c8eq-7.jpg)

Where:

*p[inter] (r)-Interpolated Precision*

*p(r')- Precision of the element's respective recall value.*

Average Precision is given by:

![](images/p139.jpg)

Let’s now take two different examples to understand these values better and calculate the mAP score on some few values:

**Example 1:**

Consider a case of 8 samples with 7 true positives and 1 false positive. For this example, let’s keep the false positive sample with the second least confidence level in the whole set. We sort the samples according to their confidence levels and the results of which can be seen as in *[Table 8.1](#c08.xhtml_tab8_1)*.

In competitive environments such as Pascal VOC2008, an average of 11 point interpolated average precision is calculated which is dividing the space into eleven values, we would distribute the interpolated precision values as in *[Table 8.2](#c08.xhtml_tab8_2)*. Hence our average precision is thus equal to:

![](images/p139a.jpg)

AP*100 gives us the average precision percentage, which makes it 97.6%.

| **Sample** | **Precision** | **Recall** | **Interpolated Precision** |
| True Positive | 1/1 =1 | 1/7 = 0.14 | 1 |
| True Positive | 2/2 =1 | 2/7 = 0.28 | 1 |
| True Positive | 3/3 =1 | 3/7 = 0.42 | 1 |
| True Positive | 4/4 =1 | 4/7 = 0.57 | 1 |
| True Positive | 5/5 =1 | 5/7 = 0.71 | 1 |
| True Positive | 6/6 =1 | 6/7 = 0.85 | 1 |
| False Positive | 6/7 =0.85 | 6/7 =0.85 | 1 |
| True Positive | 7/8 =0.87 | 7/7 = 1 | 0.87 |

**Table 8.1:** Example 1: mAP Score

| 0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0.87 | 0.87 |

**Table 8.2:** Example 1: 11 Point Interpolated AP

**Example 2**

In the second example to get a better hold on how the algorithm penalizes with incorrect labels or false positives, let’s take the same 8 samples with 7 true positives and 1 false positive, but this time let’s keep the false positive with the second highest confidence level. The new tables generated from such a change are *[Table 8.3](#c08.xhtml_tab8_3)* and *[Table 8.4](#c08.xhtml_tab8_4)*. Hence our average precision in example 2 is thus equal to:

![](images/c8eq-11.jpg)

Finally giving us an average precision of 82.36%. This explains how a change in confidence levels could affect our average precision as if the model is confident in predicting an incorrect class, then it definitely means that the model is not performing well, while in case the model predicts a false positive but with lower confidence, it doesn’t affect the accuracy much.

After achieving this average precision for supposedly two examples here, we further find the mean of these two APs or the mean Average Precision which becomes:

| **Sample** | **Precision** | **Recall** | **Interpolated Precision** |
| True Positive | 1/1 =1 | 1/7 = 0.14 | 1 |
| False Positive | 1/2 =0.5 | 1/7 = 0.14 | 1 |
| True Positive | 2/3 =0.66 | 2/7 = 0.28 | 0.66 |
| True Positive | 3/4 =0.75 | 3/7 = 0.42 | 0.75 |
| True Positive | 4/5 =0.8 | 4/7 = 0.57 | 0.8 |
| True Positive | 5/6 =0.83 | 5/7 = 0.71 | 0.83 |
| True Positive | 6/7 =0.85 | 6/7 =0.85 | 0.85 |
| True Positive | 7/8 =0.87 | 7/7 = 1 | 0.87 |

**Table 8.3:** Example 2: mAP Score

| 0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 1 |
| 1 | 1 | 0.66 | 0.75 | 0.75 | 0.75 | 0.8 | 0.8 | 0.83 | 0.85 | 0.87 |

**Table 8.4:** Example 2: 11 Point Interpolated AP

![](images/p141.jpg)

Here with no threshold (50%) mentioned for confidence levels, we achieve a 89.95% mAP score, which for just two of these cases is fine but really different from what we see in real world scenarios.

# [Conclusion](#toc.xhtml_s67a)

With these topics discussed, I hope you get a good understanding of the basics of object detection and its evaluation. All the explanations in this chapter will help you move further to the next chapter in this section, where we will understand the different algorithms that work really well for object detection and explain the process that sets these algorithms while utilizing the mentioned basics in this chapter.

# [CHAPTER 9](#toc.xhtml_c09)

# [Popular Algorithms for Object Detection](#toc.xhtml_c09)

Previous chapters have explained the basics of understanding object detection. We addressed the underlying concepts and also understood the method to evaluate object detection algorithms. In this chapter, we will look at popular algorithms that perform object detection in their respective different ways and how they are considered when looking for solutions in object detection. We will go through five specific algorithms and while there are multiple more, these will provide you a good understanding and hopefully motivate you to look at many others over time.

In this chapter we will discuss the following topics:

*   OverFeat
*   R-CNN
*   Fast R-CNN
*   Faster R-CNN
*   Yolo

# [Objectives](#toc.xhtml_s68a)

By the end of this chapter you should be able to:

*   Understand the basics of popular algorithms for object detection and their working.
*   Understand how we consider algorithms when working on different tasks.

# [9.1 OverFeat](#toc.xhtml_s69a)

In the earlier chapter of CNNs (*[Chapter 6](#c06.xhtml)*), we discussed about different popular architectures which compete in different competitions like **ImageNet Large Scale Visual Recognition Challenge** (**ILSVRC**)[6] and common objects in context challenge. We also discussed how these networks compete in performing different tasks including classification and localization. OverFeat as mentioned in[37] is a detection algorithm which was the winner in ILSVRC 2013 localization challenge and provided really competitive results in classification and detection. The best detector or feature extractor which was developed by this team was known as OverFeat.

The whole architecture works on a single CNN and the idea was to combine multiple localization predictions to perform detection without training on background samples as in previous techniques where both background and foreground data was taken into perspective. In some cases of object detection there is a requirement to train on foreground and background of the object samples to reject negative samples and only use positive samples i.e. the foreground values. OverFeat does not train on background samples and thus the network provides a higher accuracy since it mainly focuses on the positive samples.

Image datasets used in competitions like ILSVRC contain an almost centered object that includes most of the image as shown in *[figure 9.1](#c09.xhtml_fig9_1)* and only sometimes the object may vary in size and positions within image. This gave the first idea for object detection in OverFeat which tries to identify the object in a sliding window fashion on the image and with different multiple scales. While it looks like an interesting approach it doesn’t really solve and provide a perfect response as multiple sliding windows may have perfectly identifiable objects which may not provide us the full object in the image, for example, a sliding window not covering the whole polar bear in the image and only includes the face of the bear.

![](images/Figure-9.1.jpg)

**Figure 9.1:** Polar Bear[3]

This made OverFeat to include another idea of training the algorithm to not only produce a class name/label/category but also the location and bounding box values relative to the window. And, finally accumulating all the values including location, bounding boxes for each class and size.

# [Working and implementation](#toc.xhtml_s70a)

OverFeat as a feature extractor is a single CNN model performing classification, localization and detection. Two different implementations have been used for all the tasks namely:

*   Fast
*   Accurate

We will discuss accurate models here that come with more accuracy at only 14.18% error and fast has an error rate of 16.39% but is faster in training and testing predictions. The layers are same in both the models and only the channels differ in both the cases. The layers for the *Accurate* model is given in *[Table 9.1](#c09.xhtml_tab9_1)*. If you look at it carefully, you will be able to understand here that many networks that came in the later years of ImageNet including VGG16 had really similar layer architectures. It is recommended that you revisit VGG16 model architecture again from the CNN for Vision section (*[Chapter 7](#c07.xhtml)*). The final layer of the network as see in *[Table 9.1](#c09.xhtml_tab9_1)* inputs a stride of only 1x1 signifying a sliding window approach and at test time the last layers are replaced with convolutions of 1x1 kernels for thresholding operations.

In OverFeat, as discussed earlier the image is explored by densely running the network architecture at each location and with multiple scales. It makes it easy to understand that the algorithm becomes computationally expensive this way and such a technique is prohibitive in many areas but is efficient in CNNs since they share computations and weights common to overlapping regions.

The initial weighted layers or the feature extraction layers (1-6 Convolutional layers excluding Max Pool layers) work in opposite ways to the final layers or classifier outputs. All the features are convolved in one pass in the feature extraction layers with the sliding window approach which are reversed in classifier layers where it looks for a fixed size representation no matter the size of image over different positions and scales, for us to achieve a fixed output value:

| **Layer** | **Patch Size/Stride(Channels)** |
| Convolution | 7x7/2(96) |
| Max Pool | 3x3/3 |
| Convolution | 7x7/1(256) |
| Max Pool | 2x2/2 |
| Convolution | 3x3/1(512) |
| Convolution | 3x3/1(512) |
| Convolution | 3x3/1(1024) |
| Convolution | 3x3/1(1024) |
| Max Pool | 3x3/3 |
| Fully Connected(4096) |  |
| Fully Connected(4096) |  |
| Fully Connected(1000) |  |

**Table 9.1:** Accurate OverFeat Model

In localization the classifier layers are replaced with regression layers to predict the bounding boxes which are combined with values of classifier layers to provide the output at each location and scale due to same feature extraction layers. A Softmax layer in the final layers provides the confidence levels of the boxes predicted. OverFeat while being computationally efficient, easy to understand, fast inferences, and limited false positives achieved the third position in ILSVRC 2013 competition for object detection with a mAP score of only 19.4% and a later optimization of this network increased the score to 24.3%. While the mAP score was still less as compared to the other two algorithms in the competition which utilized ensemble methods that typically combined low level image features with high level context.

# [9.2 Region-based CNN](#toc.xhtml_s71a)

For PASCAL VOC Challenge datasets[21], most of the algorithms had reached a stage where most algorithms performed at a similar accuracy and mAP levels or had plateaued[25]. With the introduction of **region-based CNNs** (**R-CNN**), the object detection scene changed drastically by giving a mAP score of more than 50% as compared to other algorithms in the VOC 2012 challenge achieving 62.4%.

This object detector worked in a different way as compared to other strategies, it performed object detection and segmentation by utilizing regions which were further output as bounding boxes or pixel level segmentation masks for segmentation.

R-CNN performs classification just like other algorithms by using futuristic convolutional networks, it differs from other algorithms in localization by operating within *recognition using regions* paradigm that proves to be successful in both the cases of detection as well as semantic segmentation.

![](images/Figure-9.2.jpg)

**Figure 9.2:** Region-Based CNN

The localization is performed at test time by first finding 2000 category-independent region proposals for the test image, it then extracts a fixed-length feature vector from each region proposal using a CNN and then classifies every region accordingly using class/category specific linear **support vector machines** (**SVMs**). R-CNN also uses a fixed size warping technique which provides the CNN with a fixed sized input for each region proposal regardless of its shape.

Neural networks in general also boasts its scalability and speed compared to many different algorithms. R-CNN scales really well as almost all object categories share computations and takes only 30ms more to detect 200 classes when compared with 20 class on CPU, but when predicting images, it also takes almost 10 to 45 sec on GPU depending on the network used as it each region proposal is passed through the network independently and as mentioned earlier R-CNN makes 2000 region proposals for an image.

# [Selective search](#toc.xhtml_s72a)

Selective search[42] is the search technique used for finding region proposals in R-CNN. While there are multiple ways to find region proposals for example objectness, category independent object proposals, R-CNN utilized selective search to perform its region proposal in ILSVRC 2013\. The procedure for selective search is as follows:

1.  Generate initial sub-segmentation of input image[22].
2.  Recursively combine similar smaller regions to larger regions which are subject to color, texture, size, and fill of the regions using greedy algorithms run through multiple iterations.
3.  Use segmented region proposals to generate object locations.

![](images/Figure-9.3.jpg)

**Figure 9.3:** Selective Search for regions

# [Working and implementation](#toc.xhtml_s73a)

R-CNN is proposed with OxfordNet which was later termed as VGGNet or VGG16\. The architecture can be revisited again in the earlier sections. For computing the features of the region proposal, R-CNN first converts the image data into CNN compatible form by first dilating the tight bounding box for creating ‘*p*’ pixels around the bounding box and then warping the pixels in a tight bounding box around it to the required size.

For testing, R-CNN performs the following procedure:

1.  Selective search first creates 2000 region proposals which are propagated to the CNN to compute features.
2.  For each class, feature vectors are scored using SVM trained for that class.
3.  For all scored regions, greedy non-maximum suppression rejects region having IoU overlap with a higher scoring selected region greater than the threshold set.

For ILSVRC 2013, R-CNN works much better than OverFeat providing 31.4% mAP score, while OverFeat having a lesser accuracy is still found to be faster in test with speed almost 9x that of R-CNN.

# [9.3 Fast R-CNN](#toc.xhtml_s74a)

We saw that while R-CNN worked well and provided a better accuracy, it still lacked in case of speed for training as well as testing. Hence *Ross Girshick* from Microsoft presented an update to the existing R-CNN which substantially increased the mAP score to 66% from the earlier 62% R-CNN. The training speed for VGG16 architecture increased by 9x and test speed increased by a whopping 213x. NN generates region proposals of different sizes due to the different feature maps from the same feature extractor but this causes issues when using fully connected layers since they only work with a fixed size input, thus the speed for training and testing R-CNN gets affected.

To resolve this conflict of dynamic feature vectors, Fast R-CNN introduced the **region of interest** (**RoI**) pooling layer which was inspired by *Spatial Pyramid Pooling In Deep Convolutional Networks* paper[26].

# [Region of interest pooling](#toc.xhtml_s75a)

RoI Pooling layer works by down sampling feature maps with different sizes into fixed feature maps, thus now same fully connected layers can be used for variant feature maps.

It uses max pooling layer to convert features inside any valid region of interest which is defined by H X W. Region of interest is a rectangular bounding box in its convolutional feature map defined by *tuple (r,c,h,w)* where *r* and *c* denote the top-left corner and *h*, *w* define the height and width of RoI. The whole procedure for RoI max pooling works by first dividing RoI windows into H X W grid of sub windows approximately of size h/H X w/W and then further max pooling these values in each subwindow into the corresponding output grid cell.

![](images/Figure-9.4.jpg)

**Figure 9.4:** Region-Based CNN

# [Working and implementation](#toc.xhtml_s76a)

The implementation of Fast R-CNN can be understood by the following steps:

1.  The Fast R-CNN convolutional network processes the whole image with its various layers and produces a feature map.
2.  For each region proposal, a RoI pooling layer extracts a fixed length vector from the feature map.
3.  Each fixed length vector is then passed on to sequence of fully connected layers that are further passed to two branches of fully connected layers.
4.  One branch produces Softmax probability estimates plus a background class.
5.  Other branch produces four real values that represent the bounding box.

With this update to R-CNN, Fast R-CNN provides a much better speed for training and testing while also increasing the mAP score, thereby getting the positives of both OverFeat and R-CNN.

# [9.4 Faster R-CNN](#toc.xhtml_s77a)

With Fast R-CNN we appeared to reach a region proposal computation bottleneck by reducing the running time and getting the most accuracy. From this *Ross Girshick* from Fast R-CNN along with his team started to evaluate and see if instead of setting up algorithms that perform region proposals could we train neural networks that perform region proposals.

This idea paved the way for **Region Proposal Networks** (**RPN**) which unlike region proposal algorithms earlier is a neural network that is trained to predict regions in the images thereby making the region proposals almost cost-free. An RPN is a fully convolutional network that predicts object bounds and objectness scores[35].

RPN is merged with Fast R-CNN into a single network by sharing its convolutional features; this state of the art architecture achieves much better accuracies than its predecessors and most of the other algorithms with only 300 region proposals per image.

RPNs and Fast R-CNN are combined together while training by alternating the fine tuning of region proposal and for object detection, while keeping the proposals fixed. This scheme or way converges quickly while producing a unified network with convolutional features shared between both tasks. Faster R-CNN utilizes two modules as follows:

*   First module includes the deep fully CNN that proposes regions.
*   Second module is the Fast R-CNN detector that uses the proposed regions.

The entire architecture works as a single unified network that uses a terminology in neural networks known as *attention mechanisms*[19] which is widely used in handwritten synthesis.

# [Working and implementation](#toc.xhtml_s78a)

Faster R-CNN works on the assumption that both the networks i.e. RPN and Fast R-CNN share a common set of convolutional layers. Region proposals are generated by sliding a small network over the convolutional feature map by the last shared convolutional layer of the networks. This small network takes as input a n X n spatial window of the input feature map and each sliding window is mapped to a lower-dimensional feature. This feature is further fed into two sibling fully connected layers a regression layer and a classification layer.

![](images/Figure-9.5.jpg)

**Figure 9.5:** Faster R-CNN [36]

# [Anchors](#toc.xhtml_s79a)

For each sliding window multiple region proposals are predicted, and the number of maximum possible proposals is denoted as *k*. The regression layer provides 4k outputs and classification layer provides 2k outputs which estimate the probability of object for each proposal. These k proposals are parameterized relative to *k* references also known as **anchors**, the anchor are centered at the sliding window and is associated with scale and aspect ratio. There are three different scales used for anchors 1282, 2562, and 5122 and three aspect ratios 1:1, 1:2, and 2:1\. The anchor boxes that cross boundaries are ignored and do not contribute to the loss during training, for an image of size 1000 x 600 there are almost 20,000 anchors in total and with cross boundary anchors ignored it comes to only 6,000 anchors per image. While in testing a fully convolutional RPN is utilized. Non max suppression is utilized to reduce redundancy on the proposals based on the classification layer scores.

Faster R-CNN took the ILSVRC and COCO 2015 competitions by a storm securing first place entries in several tracks:

![](images/Figure-9.6.jpg)

**Figure 9.6:** Anchor[36]

# [9.5 You Only Look Once (YOLO)](#toc.xhtml_s80a)

Most of the algorithms discussed above address classification and localization separately to perform detection making the algorithms a little hard to understand and hence a quest to simplifying the architectures led to another object detection algorithm the YOLO or You Only Look Once[33].

This particular architecture while lagging in accuracy is much faster than most algorithms in testing as well as training, the algorithm boasts a speed of 45 frames per second for detection in real time which is much higher than most real time object detection algorithms, but since it comes with a cost it also makes more localization errors while still achieving double the mAP as that of R-CNN.

YOLO is inspired from the GoogLeNet architecture which is explained in earlier sections, it predicts multiple bounding boxes and classification scores from a single convolutional neural network. It sees the entire image at once unlike sliding window and region proposal based algorithms and implicitly encodes contextual information about the classes or categories. YOLO also learns only generalizable representations which allows it to outperform algorithms like R-CNN.

![](images/Figure-9.7.jpg)

**Figure 9.7:** YOLO detection with grids[33]

# [Working and implementation](#toc.xhtml_s81a)

The YOLO architecture follows the following steps in its implementation:

1.  YOLO divides the input image into S x S grid (generally 7) and is responsible for detecting objects falling in the grid.
2.  Each grid predicts the bounding boxes and scores for the objects. If no object is found in the grid, confidence score should be zero, otherwise the confidence score should be equal to the IoU between ground truth and predicted box.
3.  Each bounding box includes 5 predictions i.e. x, y, w, h and confidence, where x and y denote the center of the box while w and h denote the width and height of the box.
4.  Each grid cell also predicts the conditional class probability, Pr (Classi—Object) and only one set of class probabilities are predicted per grid cell, regardless of the number of boxes.

The YOLO architecture is inspired from GoogLeNet, but instead of having inception modules it uses 1x1 reduction layers followed by 3x3 convolutions. While being a really efficient algorithm it also faces another issue of spatial constraints, YOLO only includes 2 bounding boxes per grid cell with only one class in it which limits it to predict nearby objects, due to this reason too it YOLO struggles with smaller objects in the images. YOLO also finds its limitations in objects with different aspect ratio or configurations. While still the main source of error is incorrect localizations.

# [Conclusion](#toc.xhtml_s82a)

With all these algorithms discussed you can now easily understand the trade-off between speed and accuracy in object detection algorithms. There are algorithms that perform significantly well in accuracy like Faster R-CNN, but they may not be able to provide a speed relative to other algorithms with a much more focus on real time or live detection like YOLO which itself is of no match to Faster-RCNNs in terms of accuracy. This helps into perspective defined by the application usage or sensitivity of the application for example in case of areas like moving object detection in CCTV cameras YOLO might be the choice while areas such as face detection for forensics might be a Faster R-CNN application. There are multiple different algorithms developed and even the ones mentioned in this chapter are developed further with newer versions, I hope that you have understood the basics from these and I would really recommend looking at the advances made in these algorithms or any new object detection algorithm in general.

# [CHAPTER 10](#toc.xhtml_c10)

# [Faster R-CNN with PyTorch and YOLOv4 with Darknet](#toc.xhtml_c10)

The previous chapter gave us good explanations of how object detection algorithms developed by popular universities and companies around the world work and compete with each other. In the previous section, we also saw popular CNN architectures which work with these detection algorithms combined to provide us classification, localization, and now detection. In this chapter let’s implement two of these object detection algorithms i.e. Faster R-CNN and YOLO using two different frameworks namely PyTorch and Darknet. We will also cover the libraries of `torchvision` that we had left in the earlier section which would make much more sense now that you understand object detection better.

In this chapter we will discuss the following topics:

*   Torchvision libraries continued
*   Object Detection using PyTorch
*   Object Detection using YOLO

# [Objectives](#toc.xhtml_s83a)

By the end of this chapter you should be able to:

*   Understand the complete `torchvision` library.
*   Understand and implement object detection of almost 80 classes from COCO dataset.

# [10.1 Torchvision libraries continued](#toc.xhtml_s84a)

In the previous section we discussed multiple different sub-libraries of `torchvision` library[14] but there are a few more topics that are required to be covered here since they are more related to object detection. The two other important topics in `torchvision` library are:

*   Transforms
*   Utils

Let us discuss these two really important libraries first before moving into the implementations of object detection, these libraries cover areas which include transforming of images and datasets similar to the image transformations covered in the section for computer vision and some more utilities.

# [Transforms](#toc.xhtml_s85a)

Transforms include the common transformation that can be performed using `torchvision` library on the images provided. This library also provides support for performing various transformations in pipelines for images provided. The transformation capabilities of this sub-library are immense and we would explore the more generic transformation here, the multiple categories of `Transform` sub-libraries are:

# [Transforms on PIL image](#toc.xhtml_s86a)

These transforms are PIL (Pillow) based transformations and only work on images loaded with PIL. These transformations make your work really easy when working on complex neural networks and datasets, while also fulfilling the PIL’s lapse in case of image processing for example padding.

These transformations are performed in pipelines using the `Compose` function which allows multiple transformations to be defined together first and when images are passed through this functions, it gets transforms as per the pipeline.

`transforms.Compose([transforms.ColourJitter(0,0,0,0), transforms.ToTensor(),])`

The various transforms for PIL images are:

![](images/Figure-10.1.jpg)

**Figure 10.1:** Guinea Pig in a plant

*   `CenterCrop`: `CenterCrop` crops the images from the center, it specifically looks at the center of the image and crops according to the value provided.

    `from torchvision import transforms from PIL import Image`

    `img = Image.open(r’IMG_4741.JPEG’)`

    `trans = transforms.Compose([transforms.CenterCrop(600)])`

    `img = trans(img)`

    `img.show()`

    ![](images/Figure-10.2.jpg)

    **Figure 10.2:** Cropped Guinea Pig in a plant

*   `ColorJitter`: `ColorJitter` performs transforms according to the four parameters of the image i.e. brightness, contrast, saturation, and hue.

    `from torchvision import transforms from PIL import Image`

    `img = Image.open(r’IMG_4741.JPEG’)`

    `trans = transforms.Compose([transforms.ColorJitter(0,0,0,0.5)])`

    `img = trans(img)`

    `img.show()`

    ![](images/Figure-10.3.jpg)

    **Figure 10.3:** Hue at 0.5

*   `FiveCrop`: `FiveCrop` crops the image from all four corners and the center. The output of this transform is tuple of 5 images which represent the cropped images.

    `from torchvision import transforms`

    `from PIL import Image`

    `img = Image.open(IMG_4741.JPEG’)`

    `trans = transforms.Compose([transforms.FiveCrop(500)])`

    `img = trans(img)`

    `for i in range(5):`

    `img[i].save(‘ginutr_’+str(i)+’.jpg’)`

    ![](images/Figure-10.4.jpg)

    **Figure 10.4:** Fivecrop image

*   **Grayscale**: Simple transform to convert the image into grayscale.

    `from torchvision import transforms`

    `from PIL import Image`

    `img = Image.open(’IMG_4741.JPEG’)`

    `trans = transforms.Compose([transforms.Grayscale(1)])`

    `img = trans(img)`

    `img.show()`

*   **Pad**: Add padding to PIL images unlike PIL which doesn’t have an inbuilt functionality for the same. The paddings are of four types including constant, edge, reflect, and symmetric. The pad function inputs three parameters namely padding, fill, and `padding_mode`. Padding is either an integer or tuple where a single integer value would pad on each border, tuple with length 2 signifies padding on left/right and top/bottom, and a tuple with length 4 signifies padding on all four borders. Fill signifies the color of the pad, where default is 0 meaning a black pad otherwise if a tuple of length 3 is provided it signifies an RGB value.

    ![](images/Figure-10.5.jpg)

    **Figure 10.5:** Grey scaled image

    `padding_mode`: This signifies the type of padding i.e. constant, edge, reflect, and symmetric.

    `from torchvision import transforms`

    `from PIL import Image`

    `img = Image.open(‘IMG_4741.JPEG’)`

    `trans = transforms.Compose([transforms.Pad((20,15,10,30), fill=(150,220,100),`

    `padding_mode=’constant’)])`

    `img = trans(img) img.show()`

    ![](images/Figure-10.6.jpg)

    **Figure 10.6:** Padded image

*   **Random functions**: Transforms provide multiple random functions for image data, these random transform are generally used in augmentation techniques. While these transforms are selected here randomly we can use functional transforms where we can select any specific transforms with the variation as required, to be discussed in the coming items.

    Some of the most commonly used random functions include:

    *   `RandomAffine`: Affine transformation randomly performed with values including `degrees`, `translate`, `scale` `shear`, `resample`, `fillcolor` keeping the center invariant.
    *   `RandomApply`: Applies random transformation from a list or tuple of values provided with a probability also set.
    *   `RandomChoice`: Applies a single random transformation from a list provided.
    *   `RandomCrop`: Crops the image at any random location, it can also perform padding on images if mentioned.
    *   `RandomOrder`: Applies a list of transformations in a random order.
    *   `RandomRotation`: Rotates the image at any random angle.![](images/Figure-10.7.jpg)

    **Figure 10.7:** Random Affine on an image at 60 degrees

# [Transforms on torch](#toc.xhtml_s87a)

These transformations are performed specifically on tensors which help in modifying the images as per the requirements for example size adjustment, standardizing all images in the dataset, the three types of transformations include:

*   **Linear transformation**: This transformation inputs a transformation matrix and mean vector of a tensor; it first subtracts the mean vector from the image tensor and then computes the dot product with transformation matrix which is finally reshaped in the form of original tensor.

    `transforms.LinearTransformation(transformation_matrix, mean_vector)`

*   **Normalize**: It normalizes the tensor of an image with mean and standard deviation. It inputs mean, standard deviation, and in place value which signifies a `Bool` value to make the normalization in place. It normalizes each channel of the input as:

    ![](images/c10eq-2.jpg)

    `torchvision.transforms.Normalize(mean, std, inplace=False)`

*   **Random erasing**: Randomly erases a part of the image provided to this transformation. This transformation follows the concepts of[43], for performing augmentation. The optional parameters for this transformation include probability or random erasing, scale representing the area of proportion erased, ratio signifying the aspect ratio of the area, value representing the value to erase and `inplace` signifying the Boolean to make this transform `inplace`.

    `transforms.RandomErasing(p=0.3, scale=(0.01, 0.2), ratio=(0.1, 1.1), value=0, inplace=False)`

*   **Conversion transforms**: These are the basic transforms which converts either the PIL image to tensor or tensor to PIL image.
    *   `ToPILImage`: Convert an image tensor to PIL image according to the mode specified. Mode values are the channels of an image, for example, RGB, RGBA, LA.

        `torchvision.transforms.ToPILImage(mode=None)`

    *   `ToTensor`: Converts a PIL Image or NumPy array of an image to image tensor.

        `torchvision.transforms.ToTensor`

*   **Generic transforms**: Applies a user specified or generic lambda function transformation, this is similar to utilizing any other lambda function in other libraries of Python.

    `torchvision.transforms.Lambda(lambd)`

*   **Functional Transforms**: Since the random functions performed earlier may be required for fixed transformations too, functional transformations provides all those without any random settings. Some of such popular transformations are:
    *   `functional.adjust_brightness(image tensor, brightness_factor)`
    *   `functional.adjust_contrast(image tensor, contrast_factor)`
    *   `functional.affine(image, angle, translate, scale, shear, resam ple=0, fillcolor=None)`
    *   `functional.center_crop(img, output_size)`
    *   `functional.convert_image_dtype(image tensor, dtype)`
    *   `functional.five_crop(img, size)`

# [Utils](#toc.xhtml_s88a)

Utils is another sub library that provides two different and important functionalities as mentioned below:

*   `make_grid`: Makes a grid of images provided as tensors, the size of images are required to be same for this utility. The parameters provided include `nrow` signifying number of rows in the grid, `padding` for adding pad to the images, `normalize` of images, `range` for setting a normalization scale, `scale_each` for scaling the images and `pad_value` for providing a pad value for the padding.

    `utils.make_grid(tensor, nrow= 2, padding= 2, normalize = False,`

    `range(Optional)= None, scale_each= False, pad_value= 0)`

*   `save_image`: Another utility by `torchvision` to save images from tensors.

    `utils.save_image(tensor, filepath, format(Optional)= None)`

With this we complete the `torchvision` library; the library possibly includes everything you need to work in deep learning for computer vision. We have addressed many areas of this library and there are more to be covered too. We have seen the basics here covering more than we require in this book. Now with this explained, lets proceed to the implementation of object detection using some of the best networks and algorithms we have seen earlier.

# [10.2 Object detection using PyTorch](#toc.xhtml_s89a)

In the earlier sections, we discussed about ResNet50 architecture for image classification and in the previous chapter we discussed about Faster R-CNN object detection algorithms that provides us the best accuracy while being really fast.

We will now using PyTorch, try to implement Faster R-CNN using ResNet-50 as the backbone (predifined in PyTorch) on the famous COCO dataset [31].

`import torchvision`

`from PIL import Image`

`import matplotlib.pyplot as plt`

`from matplotlib import patches`

`import cv2`

`import torchvision.transforms as T`

`model = torchvision.models.detection.fasterrcnn_resnet50_fpn(pretrained=True)`

`model.eval()`

`#Mentioning Class Names`

`COCO_Class_NAMES = [`

`‘ background ‘, ‘person’, ‘bicycle’, ‘car’, ‘motorcycle’, ‘airplane’, ‘bus’,`

`‘train’, ‘truck’, ‘boat’, ‘traffic light’, ‘fire hydrant’, ‘N/A’, ‘stop sign’,`

`‘parking meter’, ‘bench’, ‘bird’, ‘cat’, ‘dog’, ‘horse’, ‘sheep’, ‘cow’,`

`‘elephant’, ‘bear’, ‘zebra’, ‘giraffe’, ‘N/A’, ‘backpack’, ‘umbrella’, ‘N/A’, ‘N/A’, ‘handbag’, ‘tie’, ‘suitcase’, ‘frisbee’, ‘skis’, ‘snowboard’, ‘sports ball’,`

`‘kite’, ‘baseball bat’, ‘baseball glove’, ‘skateboard’, ‘surfboard’, ‘tennis racket’,`

`‘bottle’, ‘N/A’, ‘wine glass’, ‘cup’, ‘fork’, ‘knife’, ‘spoon’, ‘bowl’,`

`‘banana’, ‘apple’, ‘sandwich’, ‘orange’, ‘broccoli’, ‘carrot’, ‘hot dog’, ‘pizza’,`

`‘donut’, ‘cake’, ‘chair’, ‘couch’, ‘potted plant’, ‘bed’, ‘N/A’, ‘dining table’,`

`‘N/A’, ‘N/A’, ‘toilet’, ‘N/A’, ‘tv’, ‘laptop’, ‘mouse’, ‘remote’, ‘keyboard’, ‘cell phone’,`

`‘microwave’, ‘oven’, ‘toaster’, ‘sink’, ‘refrigerator’, ‘N/A’, ‘book’,`

`‘clock’, ‘vase’, ‘scissors’, ‘teddy bear’, ‘hair drier’, ‘toothbrush’`

`]`

`#Load image, transform and provide to model to predict object dimensions`

`img = Image.open(‘new.jpg’)`

`transform = T.Compose([T.ToTensor()])`

`image = transform(img)`

`pred = model([image])`

`thresh = 0.5`

`#Getting labels and scores of all the boxes`

`predicted_labels = [COCO_Class_NAMES[i] for i in list(pred[0][‘labels’].numpy())]`

`predicted_boxes = [[i[0], i[1], i[2], i[3]] for i in list(pred[0][‘boxes’].detach().numpy())]`

`predicted_score = list(pred[0][‘scores’].detach().numpy())`

`predicted_t = [predicted_score.index(x) for x in predicted_score`

`if x > thresh][-1]`

`predicted_boxes = predicted_boxes[:predicted_t+1]`

`predicted_labels = predicted_labels[:predicted_t+1]`

`#Display Image and the predicted boxes`

`plt.imshow(img)`

`for i in range(len(predicted_boxes)):`

`print(predicted_boxes[i])`

`print(predicted_labels[i])`

`rect = patches.Rectangle((predicted_boxes[i][0],predicted_boxes[i][1]),`

`predicted_boxes[i][2 plt.gca().add_patch(rect) plt.text(predicted_boxes[i][0],`

`predicted_boxes[i][1], ‘{}’.format(predicted_labels[i]), color = ‘blue’, size=10)`

`plt.axis(‘off’)`

`plt.savefig(r’new_pred.jpg’,bbox_inches=’tight’)`

![](images/Figure-10.8.jpg)

**Figure 10.8:** Faster R-CNN Predicted Image for 3 dogs

In the above code we start with first setting up a Faster R-CNN model with ResNet-50 backbone, we use a pretrained version of the model which has its weights loaded in the network. Since the model is defined according to COCO architecture, we then define the class names of the dataset which includes 80 different classes.

We further load the image we need to predict and perform transformations to convert the image into a tensor. We finally predict the image from the model and set a threshold of 50% to only get detections of objects with more than 50% confidence level.

The model predicts the image with labels, boxes and scores, we filter these predictions according to our threshold. Further we display these bounding boxes using `matplotlib` library’s rectangle patch and save the predicted image:

*   Prediction time on CPU: 8.5 sec
*   Prediction time on GPU(Nvidia 1080Ti): 0.2 sec

# [10.3 Object detection using YOLO](#toc.xhtml_s90a)

We would now try to implement Yolo object detection using Yolo developer *Joseph Redmon*’s development[33] on Darknet framework. This implementation is Linux-based only, there are implementations of the same for Windows too but here we would implement the original Linux based implementation.

The implementation is simple and requires cloning Darknet repository using[17].

`git clone https://github.com/pjreddie/darknet cd darknet`

`make`

We further download the weights file for `yolov3`, available at **[https://pjreddie.com/media/files/yolov3.weights](https://pjreddie.com/media/files/yolov3.weights)** using.

`wget https://pjreddie.com/media/files/yolov3.weights`

Once the weights file is downloaded, run the object detector:

**`./darknet detect cfg/yolov3.cfg yolov3.weights data/dog.jpg`**

The above command utilizes `yolov3` configuration file that contains the network configurations, the weights file we downloaded earlier and according to these predict the image provided

![](images/Figure-10.9.jpg)

**Figure 10.9:** Yolov3 prediction

Yolo prediction time:

*   CPU: 5 sec
*   GPU: 11 ms

# [Conclusion](#toc.xhtml_s91a)

From the implementations above, you should be able to differentiate between different algorithms and their architectures. We were able to differentiate between the timings of the algorithms but to understand the accuracy difference between the algorithms, it is recommended that you to work on these and gather more inferences. Since we are already using a preloaded dataset in both the cases, accuracy may not be what you may see in real life but would surely provide you a really good idea. The COCO dataset includes more than 200,000 labeled images of 80 different classes, I would recommend that you scroll through these images and find inferences.

# [CHAPTER 11](#toc.xhtml_c11)

# [Comparing Algorithms and API Deployment with Flask](#toc.xhtml_c11)

In the previous chapter we implemented two most popular and widely used object detection algorithms, both the algorithms have their own structures and reflect the trade-off between speed and accuracy. Faster R-CNN uses ResNet-50 which we saw earlier is probably one of the best performing architectures for classification and also provides really good detection with Faster R-CNN, on the other hand we also worked on Darknet framework’s YOLO implementation which provides such good real time performance which much better speed than most algorithms utilizing GoogLeNet architecture but lags in accuracy. In this chapter we would check and compare mAP values of both the algorithms since we have already discussed before that mAP is one metric that really helps us evaluate our object detection models better. Later we will see how to deploy our object detection models using RESTful Flask web service and see how we can utilize them at development levels in organizations.

In this chapter we will discuss the following topics:

*   Comparing mean Average Precision (mAP) of Faster R-CNN and YOLO
*   Model deployment using Flask

# [Objectives](#toc.xhtml_s92a)

By the end of this chapter you should be able to:

*   Understand the difference between Faster R-CNN and Yolo at mAP levels
*   Deploy object detection models using Flask API.

# [11.1 Comparing mean Average Precision (mAP) of Faster R-CNN and YOLO](#toc.xhtml_s93a)

We have earlier discussed how mean average precision is calculated for multiple algorithms, we also learned that mAP scores also include the IoUs in its calculations. We mentioned only about a 50% IoU when calculating mAP score, but when evaluated at a competition level 50% alone might be a of less competency, therefore we evaluate mAP scores over a range of different values too. Some of these values include:

*   IoU@0.50: Simply means mAP score is evaluate at 50% IoU.
*   IoU@0.75: Another variant with a slightly higher IoU of 75% when evaluating mAP and rejecting bounding boxes with less than 75% IoU.
*   IoU@0.5:0.95: A variant which includes a series of IoUs between 0.50% to 0.95% and provides the average of all. This generally comes with a step value of 0.05, hence the IoUs considered when evaluating mAP are in (0.5, 0.55, 0.6, 0.65, 0.7, 0.75, 0.8, 0.85, 0.9, 0.95).

Now let’s see the mAP scores of Faster R-CNN and YOLO using these values.

# [Faster R-CNN performance in mAP](#toc.xhtml_s94a)

*[Table 11.1](#c11.xhtml_tab11_1)* represents the mAP scores of Faster R-CNN on COCO dataset but using the VGG-16 network as the backbone, this table is based out the official research paper and even though may look less in mAP is actually really well considering the backbone:

| **Method** | **Training Data** | **Validation Data** | **mAP@0.5** |
| Faster R-CNN | train 2012 | val 2012 | 41.5 |
| Faster R-CNN | trainval 2012 | val 2012 | - |
| Faster R-CNN | trainval 2012 | test-dev 2012 | 42.1 |
| Faster R-CNN | trainval 2012 | test-dev 2012 | 42.7 |

**Table 11.1:** Faster R-CNN on VGG-16 for COCO dataset map@0.5[35]

Let’s now look at another table representing metrics evaluated from YOLO developers when evaluating there model against Faster R-CNN. *[Table 11.2](#c11.xhtml_tab11_2)* provides much better values as compared to the earlier table using VGG16, it represents two networks ResNet-101 as discussed earlier and Inception ResNet which is not discussed in this book but can be understood from the name as it is a ResNet backbone that uses inception modules in its implementation.

| **Method** | **Training Data** | **Validation Data** | **mAP@[0.5:0.95]** |
| Faster R-CNN | train 2012 | val 2012 | 21.2 |
| Faster R-CNN | trainval 2012 | val 2012 | - |
| Faster R-CNN | trainval 2012 | test-dev 2012 | 21.5 |
| Faster R-CNN | trainval 2012 | test-dev 2012 | 21.9 |

**Table 11.2:** Faster R-CNN on VGG-16 for COCO dataset mAP@[0.5:0.95] [35]

| **Method** | **Backbone** | **AP** | **AP@0.50** | **AP@0.75** |
| Faster R-CNN | ResNet-101-C4 | 34.9 | 55.7 | 37.4 |
| Faster R-CNN | Inception ResNet | 34.7 | 55.5 | 36.7 |

**Table 11.3:** Faster R-CNN for COCO dataset [34]

Next let’s evaluate YOLO’s performance on the same COCO dataset.

# [YOLO performance](#toc.xhtml_s95a)

We have already understood well that while YOLO performing really well in terms of speed does have a disadvantage of accuracy.

While *[Table 11.3](#c11.xhtml_tab11_3)* gives us a good explanation of how both the methods as compared to each other perform let us also look at YOLOv3 which is an incremental approach to YOLO and the implementation we performed in the earlier chapter on COCO dataset:

| **Method** | **Training Data** | **mAP** | **FPS** |
| Yolo | Pascal VOC 2007+12 | 66.4 | 21 |
| Faster R-CNN | Pascal VOC 2007+12 | 73.2 | 7 |

**Table 11.4:** Yolo and Faster R-CNN with VGG 16 backbone [33]

Yolov3’s performance gets better with bigger dimensions of the image but that also means a higher computation complexity and lesser speed of evaluation/inference, this increment is definitely a good competition to the basic Faster R-CNN model which again has more increments implemented too. *[Figure 11.1](#c11.xhtml_fig11_1)* compares the errors of both the algorithms, explaining the difference in various factors includes correct detections and localizations.

With both the algorithms compared above I hope you would be able to understand which one to implement for your solutions. Generally, in areas like self-driving cars or crucial object detection areas the accuracy is always considered as a priority and developers don’t look any further than Faster R-CNN, but for areas such as surveillance cameras where the requirement is more FPS based and where less computation complexity is available there is a preference towards YOLO, while both the methods have many increments already developed, they are always in competition.

![](images/Figure-11.1.jpg)

**Figure 11.1:** Error Analysis of both the algorithms [33]

The reader is advised to look at these increments like Yolov3, Yolov4, or even PP-YOLO and for Faster R-CNN look for feature pyramid networks increments. You should be able to understand most of the coming increments after reading this book since you would have a good grasp of their basics. With this let’s move on to the next level of object detection and deep learning utilization that is model deployment using web services:

| **Method-(Image)** | **Training Data** | **Validation Data** | **mAP@0.5** |
| Yolov3-320 | COCO trainval | COCO test-dev | 51.5 |
| Yolov3-416 | COCO trainval | COCO test-dev | 55.3 |
| Yolov3-608 | COCO trainval | COCO test-dev | 57.9 |

**Table 11.5:** Faster R-CNN on VGG-16 for COCO dataset [34]

# [11.2 Model deployment using Flask](#toc.xhtml_s96a)

We have understood all the major areas of deep learning by now, we have discussed model training, model evaluation, and we have also seen how we can choose the best models for our usage while also utilizing pre-trained models trained on different datasets for detections.

We have already seen that deep learning algorithms require huge computational capabilities which are generally overcome using GPUs, thus increasing costs. But does that mean for using deep learning we always need GPUs everywhere?

No not everywhere, we definitely need GPUs to train our deep learning algorithms otherwise it might just take months on huge datasets, we also need to GPUs for inferences or predictions of deep learning algorithms which can be interchanged with high performing CPUs, but in fast production environments GPUs would still be required for inferences. So then what else?

While inference performing servers can have GPUs, we can expose these models using web services which run again on the GPU servers but provide us predictions through the web on our non-GPU systems.

Here we would expose our deep learning models using a famous REST web service library known as Flask[4]. It is a micro web framework written in Python, while we won’t be going through the whole documentation of Flask in this chapter we would understand the core requirements for exposing our deep learning models.

# [Installation](#toc.xhtml_s97a)

Flask installation is pretty easy to perform, just like other Python installations it can be done using `pip`:

`pip install Flask`

# [Initialization and Hello World!](#toc.xhtml_s98a)

After installing Flask, the next step is to import and initialize flask application, we create a Python script for our application and just to check that our Flask web service program is working we will make a `‘Hello World’` application:

`#flaskapp.py`

`from flask import Flask`

`app = Flask(name)`

`@app.route(‘/’) def hello():`

`return ‘Hello World!’`

This script first imports `Flask` library which is loaded as a constructor called `app` which is responsible for the routing of web requests. Here in this script we route any web requests forwarded to **localhost (http://127.0.0.1/**) to the function/method defined below it which returns `Hello World` whenever called. We do not mention any request types for example Get, Post right now.

After saving this `flaskapp.py` script, we will initiate this script by first setting the environment from command line depending upon the OS environment as:

*   **Windows**

    `set FLASK_APP=flaskapp.py`

*   **Unix Bash(Linux, Mac)**

    `export FLASK_APP=flaskapp.py`

    Next we run our flask web `app` from command line as:

    `flask run`

    The output should look like:

    `Serving Flask app “flaskapp.py” (lazy loading)`

    `Environment: development`

    `Debug mode: on`

    `Restarting with windowsapi reloader`

    `Debugger is active!`

    `* Debugger PIN: 312-564-896`

    `Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)`

    Depicting our Flask app is running at localhost which is `http://127.0.0.1` at 5000 port which is by default from Flask. Now to check this just hit the URL `http://127.0.0.1:5000/` on your browser, which would return `Hello World`.

    Once you have tested everything well, let’s expose our Faster R-CNN model developed earlier in the previous chapter.

    We need to first understand how would images be passed through the API to the model for it to predict. Any image passed to the API needs to be sent as a file which is converted into bytes, these bytes when received at the GPU web service hosting server needs to be converted back into an image. Let’s look at the core function of this process:

    `@app.route(‘/fasterrcnn’, methods=[‘POST’])`

    `def hello():`

    `if request.method == ‘POST’:`

    `file = request.files[‘file’]`

    `imgbyte = file.read()`

    `img = Image.open(io.BytesIO(imgbyte))`

    `transform = T.Compose([T.Resize(255),T.ToTensor()])`

    `image = transform(img)`

    `pred = model([image])`

    `thresh = 0.9`

    `predicted_labels = [COCO_Class_NAMES[i] for i in`

    `list(pred[0][‘labels’].numpy())]`

    `predicted_boxes = [[i[0], i[1], i[2], i[3]] for i in`

    `list(pred[0][‘boxes’].detach().numpy())]`

    `predicted_score = list(pred[0][‘scores’].detach().numpy())`

    `predicted_t = [predicted_score.index(x) for x in`

    `predicted_score if x > thresh][-1]`

    `predicted_boxes = predicted_boxes[:predicted_t+1]`

    `predicted_labels = predicted_labels[:predicted_t+1]`

    `predicted_score = predicted_score[:predicted_t+1]`

    `print(type(predicted_labels), type(predicted_boxes),`

    `type(predicted_score))`

    `return jsonify({‘labels’: predicted_labels,`

    `‘boxes’:str(predicted_boxes),`

    `‘scores’:str(predicted_score)})`

In the above function you can see we receive an image sent as a `POST` request to the API, it is a file format image which is received in bytes, we use `io` library for converting these bytes into an image and load it using `Pillow` library.

The other function is similar to what we saw earlier, we predict the image using the model and output labels, boxes and scores. We then utilize Flask’s `jsonify` method to convert our data into JSON format. Since the predicted boxes are in floating point values we convert it into string values and then return.

For sending an image to the API we use `requests` library and `POST` the file using the same as:

`import requests`

`resp = requests.post(“http://127.0.0.1:5000/fasterrcnn”,`

`files={“file”: open(r’path\to\file.jpg’,’rb’)})`

`print(resp.content)`

The output of `resp.content` provides us the result of our predictions, as seen earlier it includes predicted bounding boxes, labels and scores in a JSON format. Also the parameter we used to call the API is `fasterrcnn` which is added after the URL of the web service.

`‘{\n “boxes”: “[[2.6502419, 6.5161133, 179.51283, 205.8842],`

`[187.4854, 51.435917, 453.0, 219.32565]]”,`

`\n “labels”: [\n “person”, \n “cat”\n],`

`\n “scores”: “[0.99532974, 0.97812176]”\n}`

Thereby, exposing our model through a web service and calling it from anywhere we like without having to perform complex computation or having GPUs everywhere.

The full code for the `api` service is:

`#flaskappfasterrcnn.py`

`import torchvision`

`from PIL import Image`

`import matplotlib.pyplot as plt`

`from matplotlib`

`import patches`

`import cv2`

`import torchvision.transforms as T`

`from flask import Flask,request,jsonify`

`import io`

`model = torchvision.models.detection.fasterrcnn_resnet50_fpn(pretrained=True)`

`model.eval()`

`app = Flask(name)`

`@app.route(‘/fasterrcnn’, methods=[‘POST’]) def hello():`

`if request.method == ‘POST’:`

`file = request.files[‘file’]`

`imgbyte = file.read()`

`img = Image.open(io.BytesIO(imgbyte))`

`transform = T.Compose([T.Resize(255),T.ToTensor()])`

`image = transform(img)`

`pred = model([image])`

`thresh = 0.9`

`predicted_labels = [COCO_Class_NAMES[i] for i in`

`list(pred[0][‘labels’].numpy())]`

`predicted_boxes = [[i[0], i[1], i[2], i[3]] for i in`

`list(pred[0][‘boxes’].detach().numpy())]`

`predicted_score = list(pred[0][‘scores’].detach().numpy())`

`predicted_t = [predicted_score.index(x) for x in`

`predicted_score if x > thresh][-1]`

`predicted_boxes = predicted_boxes[:predicted_t+1]`

`predicted_labels = predicted_labels[:predicted_t+1]`

`predicted_score = predicted_score[:predicted_t+1]`

`print(type(predicted_labels), type(predicted_boxes),`

`type(predicted_score))`

`return jsonify({‘labels’: predicted_labels,`

`‘boxes’:str(predicted_boxes), ‘scores’:str(predicted_score)})`

`COCO_Class_NAMES = [`

`‘ background ‘, ‘person’, ‘bicycle’, ‘car’, ‘motorcycle’, ‘airplane’, ‘bus’,`

`‘train’, ‘truck’, ‘boat’, ‘traffic light’, ‘fire hydrant’, ‘N/A’, ‘stop sign’,`

`‘parking meter’, ‘bench’, ‘bird’, ‘cat’, ‘dog’, ‘horse’, ‘sheep’, ‘cow’,`

`‘elephant’, ‘bear’, ‘zebra’, ‘giraffe’, ‘N/A’, ‘backpack’, ‘umbrella’, ‘N/A’, ‘N/A’,`

`‘handbag’, ‘tie’, ‘suitcase’, ‘frisbee’, ‘skis’, ‘snowboard’, ‘sports ball’,`

`‘kite’, ‘baseball bat’, ‘baseball glove’, ‘skateboard’, ‘surfboard’, ‘tennis racket’,`

`‘bottle’, ‘N/A’, ‘wine glass’, ‘cup’, ‘fork’, ‘knife’, ‘spoon’, ‘bowl’,`

`‘banana’, ‘apple’, ‘sandwich’, ‘orange’, ‘broccoli’, ‘carrot’, ‘hot dog’, ‘pizza’,`

`‘donut’, ‘cake’, ‘chair’, ‘couch’, ‘potted plant’, ‘bed’, ‘N/A’, ‘dining table’,`

`‘N/A’, ‘N/A’, ‘toilet’, ‘N/A’, ‘tv’, ‘laptop’, ‘mouse’, ‘remote’, ‘keyboard’, ‘cell phone’,`

`‘microwave’, ‘oven’, ‘toaster’, ‘sink’, ‘refrigerator’, ‘N/A’, ‘book’,`

`‘clock’, ‘vase’, ‘scissors’, ‘teddy bear’, ‘hair drier’, ‘toothbrush’`

`]`

`if name == ‘ main ‘:`

`app.run()`

# [Conclusion](#toc.xhtml_s99a)

With this we conclude another section of this book on object detection covering all the basics in object detection, a comparative understanding, and even its implementations. While we have only used pre-trained models in this section, we also need to know how to train new models for performing object detection on custom datasets, since the class that you want to try for detection might not always be on famous datasets available online. In the next section, we will train our custom object detection model on the same ResNet-50 architecture using a PyTorch based library. We have discussed multiple different algorithms and it’s really important for you to understand and implement more with coming time too. It is recommended that you implement more object detection algorithms and evaluate them on the famous datasets available online so that you have a baseline to compare your results in your assignment. Good luck!

# [SECTION 5](#toc.xhtml_p05)

# [Further Usage and Applications in Real Life](#toc.xhtml_p05)

**"What all of us have to do is to make sure we are using AI in a way that is for the benefit of humanity, not to the detriment of humanity."**

*-Tim Cook*

In this final section of the book we implement custom object detection on a dataset. It is not always that you can find the specific class or object you desire to detect in images and videos on the pre-defined datasets provided, for this reason we will implement and train our custom dataset for object detection in this section.

# [CHAPTER 12](#toc.xhtml_c12)

# [Applications in Real World](#toc.xhtml_c12)

The previous sections have explained all the basics you require for object detection. We looked at different perspectives and algorithms for our needs and understood the different tasks of object detection and how PyTorch comes to rescue for us to work on any such tasks. In this final chapter, we will finally train our own custom dataset for object detection; firstly because we can do it and secondly because we wouldn't always be able to find the classes to detect in predefined datasets and models trained on them. So to conclude this book, we will train our model on a custom dataset to detect dog breeds using a popular open source library known as Detecto[16].

In this chapter we will discuss the following topics:

*   Introduction to Detecto
*   Labelling/annotating a dataset
*   Training a model using Detecto

# [Objectives](#toc.xhtml_s100a)

By the end of this chapter you should be able to:

*   Implement custom dataset object detection.
*   Understand how datasets are prepared for custom object detection.

# [12.1 Introduction to Detecto](#toc.xhtml_s101a)

Detecto is an open source library built on top of PyTorch that helps us train custom object detection models in just a few lines of code. The library utilizes the Fast R-CNN technique and ResNet-50 for object detection. Since Detecto is built on top of PyTorch it would be easy for you to understand and if required make changes to it as well.

Detecto simplifies training models in PyTorch making it easy for you to develop your own custom object detection models; it also provides multiple functions and methods that can be utilized in the post processing of these models. Let’s dive deeper into this library and train our own custom object detection model.

# [Installation](#toc.xhtml_s102a)

Installation for Detecto is simple and easy just like any other package installation using `pip`:

`pip3 install detecto`

The installation checks through PyTorch installations which we already performed in *[Chapter 2: Supervised Learning](#c02.xhtml)* of this book. It’s always better to install PyTorch libraries according to your computer specifications first and then install the Detecto library.

Detecto also performs checks for both the CPU and GPU in the computer for inferences and training of object detection algorithms, but we already know that CPU processing would be too slow for inferences/prediction and might just take months in training on GPUs. Detecto therefore recommends training our models on Google Colab[5] which comes with a free GPU. We would thus be training on Google Colab; you are free to utilize any personal GPU with the same code.

# [Dataset](#toc.xhtml_s103a)

Detecto utilizes the Pascal VOC data format along with images annotated for training.

The dataset preparation for training a model on Detecto requires another tool that creates an annotation file of the image where we first manually identify the objects and make bounding boxes around it to mark position of the object in the image.

There are multiple tools for annotating objects in images; in this book will utilize `LabelImg`[41] to understand it better. It is developed on Python and is an image annotation tool that uses Qt to create graphical interfaces and is really easy to understand and utilize.

`LabelImg` is available at **[https://tzutalin.github.io/labelImg/](https://tzutalin.github.io/labelImg/)** to download; It is recommended that you download the latest version of the same. At the time of writing, we have used Windows v1.8.0 as seen in *[figure 12.1](#c12.xhtml_fig12_1)*. `LabelImg` will download as a ZIP file which when extracted provides a folder containing the application file and a `data` directory.

![](images/Figure-12.1.jpg)

**Figure 12.1:** LabelImg tool[41]

The application file runs `LabelImg` while the data folder contains a text file named `predifined_classes.txt` which contains the labels/classes that the dataset is required to be trained on. The default values of `predifined_classes.txt` are shown in *[figure 12.2](#c12.xhtml_fig12_2)*:

![](images/Figure-12.2.jpg)

**Figure 12.2:** Predefined classes

Before we begin labeling/annotating, it is recommended that you first delete old classes and add your classes/labels in this text file. In the Windows version of `LabelImg`, you can label in two different annotation formats, each suited for the type of algorithm being trained for. These formats include:

*   **Pascal VOC (default)**: A popular and known format for annotating that generates label files in the `.xml` format.
*   **YOLO**: Annotations used for training the YOLO object detector using Darknet. This generates files in the `.txt` format

The calculations for both the annotations are a little different since both use different measurements for finding bounding boxes. Before we compare these formats, let’s label one image to understand how to create a bounding box and label it to a class we mentioned in the `predefined_classes.txt` file.

# [Labelling/annotating a dataset](#toc.xhtml_s104a)

We will begin by creating our class list with labels in the `predifined_classes.txt` file and then start the application.

![](images/Figure-12.3.jpg)

**Figure 12.3:** Labeling an Image

We will then select the folder containing the image or the image itself using the **`Open`** and **`Open Dir`** buttons provided in the tool. We can also select a different location for creating the annotation file using **`Change Save Dir`**, which by default always saves the annotation file in the same folder as the original image.

Next, we will select the type of annotations we need to perform in the menu on the left. We are using the default value of **`PascalVOC`**, to select the **`Yolo`** format you need to click on the button named PascalVOC, and it will change to save the annotations in the format required. We will then select the **`Create RectBox`** button and start making our bounding boxes around the object in the image. Once a bound box is created, a class list menu pops up beside the bounding box for you to select the class. Similarly you can create all the bounding boxes in the image as required.

On the right-side of the screen you can see all the labels you have created and selecting any of them will highlight your labeled bounding box. Below this screen you will find the image name with its location and in case of multiple images in a folder, it will list all the images and let you label all of them.

After creating all the boxes, you can save the image where it will prompt you again to select the location to save the file. After saving the file you can find the annotation file `(.xml)` created for the image with the same name as the image `(.jpeg)` but a different format:

![](images/Figure-12.4.jpg)

**Figure 12.4:** Annotated Image and its file

The content of the `annotated` file contains the image and bounding boxes information:

`<annotation>`

`<folder>windows_v1.8.0</folder>`

`<filename>london.JPEG</filename>`

`<path>windows_v1.8.0\london.JPEG</path>`

`<source>`

`<database>Unknown</database>`

`</source>`

`<size>`

`<width>1536</width>`

`<height>2048</height>`

`<depth>3</depth>`

`</size>`

`<segmented>0</segmented>`

`<object>`

`<name>person</name>`

`<pose>Unspecified</pose>`

`<truncated>0</truncated>`

`<difficult>0</difficult>`

`<bndbox>`

`<xmin>1075</xmin>`

`<ymin>1017</ymin>`

`<xmax>1234</xmax>`

`<ymax>1334</ymax>`

`</bndbox>`

`</object>`

`<object>`

`<name>car</name>`

`<pose>Unspecified</pose>`

`<truncated>0</truncated>`

`<difficult>0</difficult>`

`<bndbox>`

`<xmin>634</xmin>`

`<ymin>1030</ymin>`

`<xmax>1004</xmax>`

`<ymax>1239</ymax>`

`</bndbox>`

`</object>`

`<object>`

`<name>car</name>`

`<pose>Unspecified</pose>`

`<truncated>0</truncated>`

`<difficult>0</difficult>`

`<bndbox>`

`<xmin>1243</xmin>`

`<ymin>1021</ymin>`

`<xmax>1404</xmax>`

`<ymax>1158</ymax>`

`</bndbox>`

`</object>`

`</annotation>`

This annotation file includes all the details required by the object detection model to identify the bounding boxes. It starts with folder, name, and path of the image of which these annotations are generated. It further mentions the shape of image including the number of channels (3).

The file then mentions the objects for bounding boxes, where it gives the class or label name of each box with more information regarding the `pose`, `truncation`, and `difficult` values that are generally not utilized in our method it mentions the bounding box coordinates. Similarly other objects are also defined with their specific class/label names.

While `PascalVOC` annotations include many details of the image `Yolo`, annotations are actually really simple. Let’s generate a Yolo annotation file for the same image and the same values.

![](images/Figure-12.5.jpg)

**Figure 12.5:** Yolo Annotations

Yolo annotations include only class index and bounding box values; these class indexes follow the values provided in the `predifined_classes.txt` file starting from 0 as the current class list we are using in the image is:

`dog person cat`

`tv car`

The classes therefore in the text file indicate person (1) and car (4) along with their respective bounding boxes.

The bounding boxes have different values of the coordinates as shown in the annotation files; these values can be understood as below:

Let’s assume the following:

Pascal VOC Coordinates: [u, x, y, z]

width of box: y - u

height of box: z - x

Yolo Coordinates: [a, b, c, d]

With the labeling clear, let’s move on to coding Detecto and training our object detection models.

# [Training a model using Detecto](#toc.xhtml_s105a)

Detecto really simplifies the training experience with just 5 lines of code. We will use a sample of Stanford's dog dataset[28] provided in the Detecto documentations at **[http://vision.stanford.edu/aditya86/ImageNetDogs/](http://vision.stanford.edu/aditya86/ImageNetDogs/)**. Let’s start by setting up our Google Colab notebook as:

`import os`

`from google.colab import drive`

`!pip install detecto`

This will install Detecto on your notebook and can be used for further utilization. We will also upload the `dog` dataset to a folder in the Google Drive and mount it as:

`drive.mount('/content/drive') os.chdir('/content/drive/My Drive/dogdataset'`

It's always easier to use this code if you’re adding your annotations file (`train_labels`) to the `images` folder. You can start training your model by using the following commands:

`from detecto import core, utils,`

`visualize dataset = core.Dataset('images')`

`model = core.Model(['Chihuahua','golden_retriever'])`

`model.fit(dataset)`

In the above code we used Detecto's core package, which is used to load the dataset function i.e. our dog dataset kept in the images folder along with its annotations. Now we will create a model which is a ResNet-50 pretrained model at the backend and mention classes of our dataset. We will further fit this model with the dataset and start training our object detection model. This code might take a while to train the dataset, so don't worry if you don't get a response anytime soon.

You can further custom train this model by adding more configurations for which Detecto also includes a `DataLoader` sub package, used for mentioning the batch size and for shuffling the dataset.

`From detecto.core import DataLoader, Model`

`loader = DataLoader(dataset, batch_size=2, shuffle=True)`

`model.fit(loader, verbose=True)`

Detecto also allows you to track the progress of your training by utilizing the validation set. You can set up the number of epochs you’d like to train your model for and tune the hyper-parameters by using the following commands:

`val_set = Dataset('validation_set/')`

`losses = model.fit(dataset, val_set, epochs=15, learning_rate=0.01,`

`verbose=True)`

While fitting the model, we have mentioned the validation set to calculate and provide us with the loss at each `epoch`, the number of epochs we would like to train for, and the learning rate. We can also make further changes for other parameters such as optimizer and loss Function in the code but that would require you to make changes in the `core` subpackage of Detecto.

**Note: Change Runtime Type of Google Colab for using GPU otherwise it would run on CPU and training would be really slow.**

After the model training is completed, you can further find inference or predict your images using Detecto's utility subpackage known as `utils` by:

`image = read_image('path_to_image.jpg')`

`predictions = model.predict(image)`

The predictions include 2 tensors of boxes and confidence scores and a list of labels of the classes predicted, as we have seen in the earlier chapters. Detecto also allows you to visualize your predicted image and videos with the bounding boxes and its labels using `visualize` subpackage, which utilizes `matplotlib` in its back end. Detecto allows static images and videos, as well as live video predictions too as below:

`from detecto.visualize import show_labeled_image, detect_video, detect_live`

`#Image`

`show_labeled_image(image, boxes, labels)`

`#Static Video`

`detect_video(model, 'input_video.mp4', 'output_file.avi')`

`#Live Video`

`detect_live(model, score_filter=0.7)`

The models developed using Detecto are standard PyTorch models with `.pth` extension and can be saved just like any other PyTorch models. Loading is further simplified with Detecto by using the `Model` sub package of `Core`, which allows you to simply add the model name and class list for the model to load it.

`from detecto.core import Model`

`model.save('your_save_file.pth')`

`model = Model.load('your_save_file.pth', classlist)`

Training your custom model gets really simplified using Detecto and gives you a great experience. There are many more things to check and modify in Detecto and I would totally recommend you to explore it more.

In real life applications modules like Detecto help you a lot for faster training set ups and model utilizations, it brings the training experience similar to training models on `scikit-learn` and gives user accessibility of model utilizations on even live streaming, there are other methods to train your models in PyTorch but this could possibly help you understand training of models much better than others.

# [Conclusion](#toc.xhtml_s106a)

With this final chapter, we conclude this book on Deep Learning with Computer Vision using PyTorch. The final chapter gave you a good glance of how to train your own object detection models but its just a stepping stone for you to discover more, I hope I was able to generate the curiosity in you. For finally deploying your models you would need to understand much more including the number of images required, quality of images, and finally calculating mAP scores, since mAP score is the true metric for evaluating your object detection models. The race to achieve highest mAP is always on and businesses require the best of your knowledge to achieve it.

I hope by the end of this book you were able to understand all the different areas of Deep Learning for Computer Vision and possibly give you a step forward towards Artificial Intelligence and Data Science.

The field is huge, and research is being conducted everyday, the more contributions made to this field the better we can serve our future. There are multiple books being published on AI and your curiosity will surely lead you to explore further. If you’d like to learn more about the advancements in AI, in a less technical way, we recommend Kai-Fu Lee's AI Superpowers[30], it is a very well written book that explains how countries like China and US are competing to be the next big AI super power, and it’ll surely motivate you further to read and research AI, maybe even to bring your country in this AI race.

Happy training, reading, researching and contributing!

# [References](#toc.xhtml_ref)

1\. Coco - common objects in context. **[https://cocodataset.org/#home](https://cocodataset.org/#home)**. (Accessed on 06/28/2020).

2\. Convolutional neural network - matlab & simulink. **[https://uk.mathworks.com/solutions/deep-learning/convolutional-neural-network.html](https://uk.mathworks.com/solutions/deep-learning/convolutional-neural-network.html)**. (Accessed on 08/01/2020).

3\. File:polar bear - alaska.jpg - wikimedia commons. **[https://commons.wikimedia.org/wiki/File:Polar_Bear_-_Alaska.jpg](https://commons.wikimedia.org/wiki/File:Polar_Bear_-_Alaska.jpg).** (Accessed on 08/23/2020).

4\. Flask (web framework) - wikipedia. **[https://en.wikipedia.org/wiki/Flask_(web_framework)](https://en.wikipedia.org/wiki/Flask_(web_framework))**. (Accessed on 09/06/2020).

5\. **https://colab.research.google.com. https://colab.research.google.com/**. (Accessed on 09/17/2020).

6\. Imagenet large scale visual recognition competition 2013 (ilsvrc2013). **[http://image-net.org/challenges/LSVRC/2013/](http://image-net.org/challenges/LSVRC/2013/)**. (Accessed on 08/23/2020).

7. Intersection over union (iou) for object detection - pyim-agesearch. **[https://www.pyimagesearch.com/2016/11/07/intersection-over-union-iou-for-object-detection/](https://www.pyimagesearch.com/2016/11/07/intersection-over-union-iou-for-object-detection/)**. (Accessed on 08/16/2020).

8\. Mars curiosity image gallery — nasa. **[https://www.nasa.gov/mission_pages/msl/images/index.html](https://www.nasa.gov/mission_pages/msl/images/index.html)**. (Accessed on 07/19/2020).

9\. Python imaging library - wikipedia. **[https://en.wikipedia.org/wiki/Python_Imaging_Library](https://en.wikipedia.org/wiki/Python_Imaging_Library)**. (Accessed on 07/26/2020).

10\. Python imaging library (PIL). **[http://www.pythonware.com/products/pil/](http://www.pythonware.com/products/pil/)**. (Accessed on 07/26/2020).

11\. Pytorch. **[https://pytorch.org/](https://pytorch.org/)**. (Accessed on 07/06/2020).

12\. Regulating the internet giants - the world's most valuable resource is no longer oil, but data — leaders — the economist. **[https://www.economist.com/leaders/2017/05/06/the-worlds-most-valuable-resource-is-no-longer-oil-but-data](https://www.economist.com/leaders/2017/05/06/the-worlds-most-valuable-resource-is-no-longer-oil-but-data)**. (Accessed on 06/27/2020).

13\. Torch (machine learning) - Wikipedia. **[https://en.wikipedia.org/wiki/Torch_(machine_learning)](https://en.wikipedia.org/wiki/Torch_(machine_learning))**. (Accessed on 07/06/2020).

14\. torchvision.transforms — pytorch 1.6.0 documentation. **[https://pytorch.org/docs/stable/torchvision/transforms.html](https://pytorch.org/docs/stable/torchvision/transforms.html)**. (Accessed on 08/30/2020).

15\. Vgg16 - convolutional network for classification and detection. **[https://neurohive.io/en/popular-networks/vgg16/](https://neurohive.io/en/popular-networks/vgg16/)**. (Accessed on 06/28/2020).

16\. Welcome to detecto's documentation! — detecto 1.0 documentation. **[https://detecto.readthedocs.io/en/latest/](https://detecto.readthedocs.io/en/latest/)**. (Accessed on 09/13/2020).

17\. Yolo: Real-time object detection. **[https://pjreddie.com/darknet/yolo/](https://pjreddie.com/darknet/yolo/)**. (Accessed on 08/31/2020).

18\. Sanjeev Arora, Aditya Bhaskara, Rong Ge, and Tengyu Ma. Provable bounds for learning some deep representations. In International Conference on Machine Learning, pages 584–592, 2014.

19. Jan K Chorowski, Dzmitry Bahdanau, Dmitriy Serdyuk, Kyunghyun Cho, and Yoshua Bengio. Attention-based models for speech recognition. In Advances in neural information processing systems, pages 577–585, 2015.

20\. Dheeru Dua and Casey Graff. UCI machine learning repository, 2017.

21\. M. "Everingham, L. Van Gool, C. K. I. Williams, J. Winn, and A." Zisserman. "the pascal visual object classes (voc) challenge". "International Journal of Computer Vision", "88"("2"):"303–338", june "2010".

22\. Pedro F Felzenszwalb and Daniel P Huttenlocher. Efficient graph-based image segmentation. International journal of computer vision, 59(2):167–181, 2004.

23\. Stephen Few. Information dashboard design. 2006.

24\. Chollet Francois. Deep learning with python, 2017.

25\. Ross Girshick, Jeff Donahue, Trevor Darrell, and Jitendra Malik. Region-based convolutional networks for accurate object detection and segmentation. IEEE transactions on pattern analysis and machine intelligence, 38(1):142–158, 2015.

26\. Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. Spatial pyramid pooling in deep convolutional networks for visual recognition. IEEE transactions on pattern analysis and machine intelligence, 37(9):1904–1916, 2015.

27\. Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. Deep residual learning for image recognition. In Proceedings of the IEEE conference on computer vision and pattern recognition, pages 770–778, 2016.

28\. Aditya Khosla, Nityananda Jayadevaprakash, Bangpeng Yao, and Li Fei-Fei. Novel dataset for fine-grained image categorization. In First Workshop on Fine-Grained Visual Categorization, IEEE Conference on Computer Vision and Pattern Recognition, Colorado Springs, CO, June 2011.

29\. Alex Krizhevsky and Geoff Hinton. Convolutional deep belief networks on cifar-10\. Unpublished manuscript, 40(7):1–9, 2010.

30. Kai-Fu Lee. AI superpowers: China, Silicon Valley, and the new world order. Houghton Mifflin Harcourt, 2018.

31\. Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Doll´ar, and C Lawrence Zitnick. Microsoft coco: Common objects in context. In European conference on computer vision, pages 740–755\. Springer, 2014.

32\. James R Pomerantz. Visual form perception: An overview. Pattern recognition by humans and machines: Visual perception, 2:1–30, 1986.

33\. Joseph Redmon, Santosh Divvala, Ross Girshick, and Ali Farhadi. You only look once: Unified, real-time object detection. In Proceedings of the IEEE conference on computer vision and pattern recognition, pages 779–788, 2016.

34\. Joseph Redmon and Ali Farhadi. Yolov3: An incremental improvement.

35\. arXiv preprint arXiv:1804.02767, 2018.

36\. Shaoqing Ren, Kaiming He, Ross Girshick, and Jian Sun. Faster r-cnn: Towards real-time object detection with region proposal networks. In Advances in neural information processing systems, pages 91–99, 2015.

37\. Shaoqing Ren, Kaiming He, Ross B. Girshick, and Jian Sun. Faster R-CNN: towards real-time object detection with region proposal networks. CoRR, abs/1506.01497, 2015.

38\. Pierre Sermanet, David Eigen, Xiang Zhang, Micha¨el Mathieu, Rob Fergus, and Yann LeCun. Overfeat: Integrated recognition, local-ization and detection using convolutional networks. arXiv preprint arXiv:1312.6229, 2013.

39\. Karen Simonyan and Andrew Zisserman. Very deep convolutional networks for large-scale image recognition. arXiv preprint arXiv:1409.1556, 2014.

40\. Christian Szegedy, Wei Liu, Yangqing Jia, Pierre Sermanet, Scott Reed, Dragomir Anguelov, Dumitru Erhan, Vincent Vanhoucke, and Andrew Rabinovich. Going deeper with convolutions. In Proceedings of the IEEE conference on computer vision and pattern recognition, pages 1– 9, 2015.

41. Dejan Todorovic. Gestalt principles. Scholarpedia, 3(12):5345, 2008.

42\. LabelImg Tzutalin. Git code (2015).

43\. Jasper RR Uijlings, Koen EA Van De Sande, Theo Gevers, and Arnold WM Smeulders. Selective search for object recognition. International journal of computer vision, 104(2):154–171, 2013.

44\. Zhun Zhong, Liang Zheng, Guoliang Kang, Shaozi Li, and Yi Yang. Random erasing data augmentation. In AAAI, pages 13001–13008, 2020.

# [Index](#toc.xhtml_ind)

A

Adam optimization [46](#c03.xhtml_page46)

anchors [134](#c09.xhtml_page134)

Artificial Intelligence (AI) [4](#c01.xhtml_page4)-[6](#c01.xhtml_page6)

B

batch learning, stages

exploitation [21](#c02.xhtml_page21)

exploration [21](#c02.xhtml_page21)

Bidirectional Encoder Representations from Transformers (BERT) [13](#c01.xhtml_page13)

binary cross entropy [44](#c03.xhtml_page44)

C

CIFAR10 dataset [89](#c06.xhtml_page89)

classification

about [115](#c08.xhtml_page115)

output neurons [28](#c02.xhtml_page28)

classification, types

binary classification [20](#c02.xhtml_page20)

multi-class classification [20](#c02.xhtml_page20)

closure [9](#c01.xhtml_page9)

CNN classification

properties [94](#c06.xhtml_page94)

CNN classifier program

implementing, with CIFAR [10](#c01.xhtml_page10) [89](#c06.xhtml_page89), [90](#c06.xhtml_page90)

implementing, with PyTorch [89](#c06.xhtml_page89), [90](#c06.xhtml_page90)

computer vision

about [50](#c04.xhtml_page50)

feature detection [50](#c04.xhtml_page50)

GUI features [50](#c04.xhtml_page50)

image processing [50](#c04.xhtml_page50)

computer vision, tasks

image classification [50](#c04.xhtml_page50)

object detection [50](#c04.xhtml_page50)

object localization [50](#c04.xhtml_page50)

computer vision, use cases

autonomous vehicle [51](#c04.xhtml_page51)

machine vision [51](#c04.xhtml_page51)

medicine [51](#c04.xhtml_page51)

Compute Unified Device Architecture (CUDA) [29](#c02.xhtml_page29)

confusion matrix [119](#c08.xhtml_page119)

confusion matrix, variables

confidence level [121](#c08.xhtml_page121)

False negative [120](#c08.xhtml_page120)

False positive [120](#c08.xhtml_page120)

precision [120](#c08.xhtml_page120)

recall [121](#c08.xhtml_page121)

True negative [120](#c08.xhtml_page120)

True positive [119](#c08.xhtml_page119)

connection [9](#c01.xhtml_page9)

continuity [9](#c01.xhtml_page9)

convolutional layer, parameters

in_channels [83](#c06.xhtml_page83)

kernel_size [83](#c06.xhtml_page83)

out-channels [83](#c06.xhtml_page83)

padding [83](#c06.xhtml_page83)

stride [83](#c06.xhtml_page83)

Convolutional Neural Networks (CNNs)

about [82](#c06.xhtml_page82), [83](#c06.xhtml_page83)

padding [88](#c06.xhtml_page88)

pooling [87](#c06.xhtml_page87), [88](#c06.xhtml_page88)

tasks [82](#c06.xhtml_page82)

transfer learning [89](#c06.xhtml_page89)

weights and parameters [85](#c06.xhtml_page85)-[87](#c06.xhtml_page87)

convolutions

same convolutions [89](#c06.xhtml_page89)

valid convolutions [89](#c06.xhtml_page89)

D

data

about [16](#c02.xhtml_page16), [17](#c02.xhtml_page17)

semi-structured data [17](#c02.xhtml_page17)

structured data [17](#c02.xhtml_page17)

time series [17](#c02.xhtml_page17)

unstructured data [17](#c02.xhtml_page17)

data attributes

continuous [18](#c02.xhtml_page18)

discrete [18](#c02.xhtml_page18)

Data Loader [106](#c07.xhtml_page106)

datasets [105](#c07.xhtml_page105)-[107](#c07.xhtml_page107)

deep learning

about [11](#c01.xhtml_page11)-[13](#c01.xhtml_page13)

future [14](#c01.xhtml_page14)

detection [116](#c08.xhtml_page116)-[118](#c08.xhtml_page118)

Detecto

about [168](#c12.xhtml_page168)

dataset [168](#c12.xhtml_page168)-[170](#c12.xhtml_page170)

dataset, annotating [171](#c12.xhtml_page171)-[174](#c12.xhtml_page174)

dataset, labelling [171](#c12.xhtml_page171)-[174](#c12.xhtml_page174)

installing [168](#c12.xhtml_page168)

used, for training model [175](#c12.xhtml_page175)-[177](#c12.xhtml_page177)

dropout regularization [42](#c03.xhtml_page42)

Dying ReLU [24](#c02.xhtml_page24)

E

enclosure [8](#c01.xhtml_page8)

F

face recognition [63](#c04.xhtml_page63), [64](#c04.xhtml_page64)

Faster R-CNN

about [133](#c09.xhtml_page133)

anchors [134](#c09.xhtml_page134)

implementing [133](#c09.xhtml_page133), [134](#c09.xhtml_page134)

performance, in mAP [154](#c11.xhtml_page154), [155](#c11.xhtml_page155)

working [133](#c09.xhtml_page133), [134](#c09.xhtml_page134)

Fast R-CNN

about [131](#c09.xhtml_page131)

implementing [132](#c09.xhtml_page132)

region of interest (RoI) [131](#c09.xhtml_page131), [132](#c09.xhtml_page132)

working [132](#c09.xhtml_page132)

Flask

about [157](#c11.xhtml_page157)

initializing [158](#c11.xhtml_page158)-[161](#c11.xhtml_page161)

installing [157](#c11.xhtml_page157)

using, for model deployment [157](#c11.xhtml_page157)

G

Google for ImageNet Large-Scale Visual Recognition Challenge 2014 (ILSVRC14) [96](#c07.xhtml_page96)

GoogLeNet

about [96](#c07.xhtml_page96), [97](#c07.xhtml_page97)

layers [97](#c07.xhtml_page97), [98](#c07.xhtml_page98)

gradient descent [36](#c03.xhtml_page36)-[38](#c03.xhtml_page38)

I

image enhancing

about [73](#c05.xhtml_page73), [74](#c05.xhtml_page74)

features [74](#c05.xhtml_page74)

ImageNet Large Scale Visual Recognition Challenge (ILSVRC) [126](#c09.xhtml_page126)

image operations

about [59](#c04.xhtml_page59)

image properties [59](#c04.xhtml_page59)

image region [61](#c04.xhtml_page61)

image resizing [59](#c04.xhtml_page59)

padding [61](#c04.xhtml_page61)

pixel manipulation [60](#c04.xhtml_page60)

image operations, PIL

image displaying [67](#c05.xhtml_page67)

image properties [68](#c05.xhtml_page68)

image reading [66](#c05.xhtml_page66)

image resizing [68](#c05.xhtml_page68)

image saving [67](#c05.xhtml_page67)

image writing [67](#c05.xhtml_page67)

image region [72](#c05.xhtml_page72), [73](#c05.xhtml_page73)

intersection over union (IoU) [116](#c08.xhtml_page116)

IO class

about [108](#c07.xhtml_page108)

methods [107](#c07.xhtml_page107)

Iris species classification

with Iris

dataset [34](#c02.xhtml_page34)

with Iris dataset [32](#c02.xhtml_page32)

with PyTorch [32](#c02.xhtml_page32), [34](#c02.xhtml_page34)

L

L1 regularization [41](#c03.xhtml_page41)

layers [21](#c02.xhtml_page21)

Leaky ReLU [25](#c02.xhtml_page25)-[28](#c02.xhtml_page28)

learning rate [41](#c03.xhtml_page41), [43](#c03.xhtml_page43)

least absolute shrinkage and selection operator (LASSO) [41](#c03.xhtml_page41)

localization [115](#c08.xhtml_page115), [116](#c08.xhtml_page116)

loss functions

about [44](#c03.xhtml_page44)

Adam optimization [46](#c03.xhtml_page46)

binary cross entropy [44](#c03.xhtml_page44)

mean squared error (MSE) [44](#c03.xhtml_page44)

momentum [45](#c03.xhtml_page45)

multi-class cross entropy [45](#c03.xhtml_page45)

root mean squared propagation (RMSProp) [45](#c03.xhtml_page45), [46](#c03.xhtml_page46)

M

machine learning (ML)

about [6](#c01.xhtml_page6)-[8](#c01.xhtml_page8), [10](#c01.xhtml_page10)

semi-supervised learning [7](#c01.xhtml_page7)

supervised learning [7](#c01.xhtml_page7)

unsupervised learning [7](#c01.xhtml_page7)

machine learning (ML), type

neural networks [6](#c01.xhtml_page6)

reinforcement learning [6](#c01.xhtml_page6)

statistical learning [6](#c01.xhtml_page6)

mAP of Faster R-CNN

versus YOLO [154](#c11.xhtml_page154)

mAP score

calculating [121](#c08.xhtml_page121)-[123](#c08.xhtml_page123)

mean Average Precision (mAP)

about [119](#c08.xhtml_page119)

Faster R-CNN, performance [154](#c11.xhtml_page154), [155](#c11.xhtml_page155)

mean squared error (MSE) [39](#c03.xhtml_page39), [44](#c03.xhtml_page44)

ML task

requirement [10](#c01.xhtml_page10)

model

training, with Detecto [175](#c12.xhtml_page175)-[177](#c12.xhtml_page177)

model deployment

with Flask [157](#c11.xhtml_page157)

momentum [45](#c03.xhtml_page45)

multi-class cross entropy [45](#c03.xhtml_page45)

N

natural language processing (NLP) [13](#c01.xhtml_page13)

neural network, objects

input/samples [21](#c02.xhtml_page21)

layers [21](#c02.xhtml_page21)

loss function [21](#c02.xhtml_page21)

optimizer [21](#c02.xhtml_page21)

targets/labels [21](#c02.xhtml_page21)

neural networks

PyTorch, using [29](#c02.xhtml_page29)

neurons [21](#c02.xhtml_page21)

O

object detection

about [114](#c08.xhtml_page114)

using, for YOLO [152](#c10.xhtml_page152)

with PyTorch [148](#c10.xhtml_page148), [151](#c10.xhtml_page151)

with YOLO [151](#c10.xhtml_page151)

OpenCV [52](#c04.xhtml_page52), [53](#c04.xhtml_page53)

OpenCV, utilities

display an image [54](#c04.xhtml_page54), [55](#c04.xhtml_page55)

read an image [53](#c04.xhtml_page53), [54](#c04.xhtml_page54)

write an image [55](#c04.xhtml_page55)

optimizers [44](#c03.xhtml_page44), [45](#c03.xhtml_page45)

OverFeat

about [126](#c09.xhtml_page126), [127](#c09.xhtml_page127)

implementing [127](#c09.xhtml_page127), [128](#c09.xhtml_page128)

working [127](#c09.xhtml_page127), [128](#c09.xhtml_page128)

overfitting [39](#c03.xhtml_page39), [40](#c03.xhtml_page40)

P

padding

about [72](#c05.xhtml_page72), [73](#c05.xhtml_page73), [88](#c06.xhtml_page88)

options [61](#c04.xhtml_page61)

pattern recognition, characteristics

spatial hierarchies [84](#c06.xhtml_page84), [85](#c06.xhtml_page85)

translational invariant [84](#c06.xhtml_page84)

pixel manipulation [71](#c05.xhtml_page71), [72](#c05.xhtml_page72)

pooling layer, parameters

pooling [88](#c06.xhtml_page88)

stride [88](#c06.xhtml_page88)

proximity [8](#c01.xhtml_page8)

Python Imaging Library (PIL)

about [66](#c05.xhtml_page66)

image operations [66](#c05.xhtml_page66)

image region [72](#c05.xhtml_page72), [73](#c05.xhtml_page73)

mode types [69](#c05.xhtml_page69)-[71](#c05.xhtml_page71)

padding [72](#c05.xhtml_page72), [73](#c05.xhtml_page73)

pixel manipulation [71](#c05.xhtml_page71), [72](#c05.xhtml_page72)

PyTorch

installing [30](#c02.xhtml_page30)

reference link [30](#c02.xhtml_page30)

requirement [29](#c02.xhtml_page29)

using, for object detection [148](#c10.xhtml_page148), [151](#c10.xhtml_page151)

using, in neural networks [29](#c02.xhtml_page29), [31](#c02.xhtml_page31)

R

Region-based CNNs (R-CNN)

about [129](#c09.xhtml_page129), [130](#c09.xhtml_page130)

implementing [130](#c09.xhtml_page130), [131](#c09.xhtml_page131)

selective search [130](#c09.xhtml_page130)

working [130](#c09.xhtml_page130), [131](#c09.xhtml_page131)

region of interest (RoI) [131](#c09.xhtml_page131)

Region Proposal Networks (RPN) [133](#c09.xhtml_page133)

regression

output neurons [28](#c02.xhtml_page28)

regularizations

about [41](#c03.xhtml_page41)

dropout regularization [42](#c03.xhtml_page42)

L1 regularization [41](#c03.xhtml_page41)

L2 regularization [42](#c03.xhtml_page42)

learning rate [43](#c03.xhtml_page43)

ReLU function [24](#c02.xhtml_page24)

Residual Neural Network (ResNet)

about [100](#c07.xhtml_page100)-[102](#c07.xhtml_page102), [104](#c07.xhtml_page104)

layers [103](#c07.xhtml_page103)

multiple layered architectures [103](#c07.xhtml_page103)

Residual Sum of Squares (RSS) [39](#c03.xhtml_page39)

resilient backpropagation (RProp) [45](#c03.xhtml_page45)

ridge type [42](#c03.xhtml_page42)

root mean squared propagation (RMSProp) [45](#c03.xhtml_page45), [46](#c03.xhtml_page46)

S

Sigmoid function [22](#c02.xhtml_page22)

similarity [9](#c01.xhtml_page9)

spatial hierarchies [84](#c06.xhtml_page84), [85](#c06.xhtml_page85)

stochastic gradient descent

about [43](#c03.xhtml_page43), [44](#c03.xhtml_page44)

batch gradient descent [44](#c03.xhtml_page44)

full or online gradient descent [44](#c03.xhtml_page44)

supervised learning [16](#c02.xhtml_page16), [17](#c02.xhtml_page17)

supervised learning, tasks

about [20](#c02.xhtml_page20)

batch learning [21](#c02.xhtml_page21)

classification [20](#c02.xhtml_page20)

regression [20](#c02.xhtml_page20)

support vector machines (SVMs) [129](#c09.xhtml_page129)

T

Tanh function [23](#c02.xhtml_page23)

tensors, primary attributes

count of axes [19](#c02.xhtml_page19)

data type [19](#c02.xhtml_page19)

shape [19](#c02.xhtml_page19)

tied weights [85](#c06.xhtml_page85)

Torchvision

about [104](#c07.xhtml_page104), [105](#c07.xhtml_page105)

datasets [105](#c07.xhtml_page105)-[107](#c07.xhtml_page107)

IO class [107](#c07.xhtml_page107), [108](#c07.xhtml_page108)

models [108](#c07.xhtml_page108)

Ops [109](#c07.xhtml_page109)

transforms [109](#c07.xhtml_page109)

utils [109](#c07.xhtml_page109)

Torchvision libraries

about [140](#c10.xhtml_page140)

transforms [140](#c10.xhtml_page140)

transfer learning [89](#c06.xhtml_page89)

transformation, types

conversion transform [146](#c10.xhtml_page146)

functional transform [147](#c10.xhtml_page147)

generic transform [147](#c10.xhtml_page147)

linear transformation [146](#c10.xhtml_page146)

normalize [146](#c10.xhtml_page146)

random erasing [146](#c10.xhtml_page146)

transforms

about [140](#c10.xhtml_page140)

on PIL image [140](#c10.xhtml_page140)-[145](#c10.xhtml_page145)

on torch [146](#c10.xhtml_page146)

translational invariant [84](#c06.xhtml_page84)

U

underfitting [39](#c03.xhtml_page39), [40](#c03.xhtml_page40)

Utils [147](#c10.xhtml_page147), [148](#c10.xhtml_page148)

V

VGGNet

about [13](#c01.xhtml_page13), [98](#c07.xhtml_page98)-[100](#c07.xhtml_page100)

layers [99](#c07.xhtml_page99)

VGGNet, variations

VGG11(A) [100](#c07.xhtml_page100)

VGG11(A-LRN) [100](#c07.xhtml_page100)

VGG13(B) [100](#c07.xhtml_page100)

VGG16(C) [100](#c07.xhtml_page100)

VGG16(D) [100](#c07.xhtml_page100)

VGG19(E) [100](#c07.xhtml_page100)

video operations

live video capture [56](#c04.xhtml_page56), [57](#c04.xhtml_page57)

processed video, saving [58](#c04.xhtml_page58), [59](#c04.xhtml_page59)

saved video, playing [57](#c04.xhtml_page57)

viral image [75](#c05.xhtml_page75), [77](#c05.xhtml_page77)

Visual Geometric Group (VGG) [13](#c01.xhtml_page13)

W

weight sharing [85](#c06.xhtml_page85)

Y

You Only Look Once (YOLO)

about [135](#c09.xhtml_page135)

implementing [136](#c09.xhtml_page136), [137](#c09.xhtml_page137)

performance [155](#c11.xhtml_page155), [156](#c11.xhtml_page156)

using, for object detection [151](#c10.xhtml_page151), [152](#c10.xhtml_page152)

versus mAP of Faster R-CNN [154](#c11.xhtml_page154)

working [136](#c09.xhtml_page136), [137](#c09.xhtml_page137)