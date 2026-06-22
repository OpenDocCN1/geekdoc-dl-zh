![](images/cover.jpg)

![image](images/cover.jpg)

# Ultimate Deepfake
Detection Using
Python

![](images/line.jpg)

# Master Deep Learning Techniques like CNNs,
GANs, and Transformers to Detect Deepfakes in
Images, Audio, and Videos Using Python

![](images/line.jpg)

# Dr. Nimrita Koul

![](images/logo.jpg)

[www.orangeava.com](http://www.orangeava.com)

Copyright © 2024 Orange Education Pvt Ltd, AVA™

All rights reserved. No part of this book may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, without the prior written permission of the publisher, except in the case of brief quotations embedded in critical articles or reviews.

Every effort has been made in the preparation of this book to ensure the accuracy of the information presented. However, the information contained in this book is sold without warranty, either express or implied. Neither the author nor **Orange Education Pvt Ltd** or its dealers and distributors, will be held liable for any damages caused or alleged to have been caused directly or indirectly by this book.

**Orange Education Pvt Ltd** has endeavored to provide trademark information about all of the companies and products mentioned in this book by the appropriate use of capital. However, **Orange Education Pvt Ltd** cannot guarantee the accuracy of this information. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.

**First Published:** September 2024

**Published by:** Orange Education Pvt Ltd, AVA™

**Address:** 9, Daryaganj, Delhi, 110002, India

275 New North Road Islington Suite 1314 London,

N1 7AA, United Kingdom

**ISBN (PBK):** 978-81-97953-42-2

**ISBN (E-BOOK):** 978-81-97953-48-4

**Scan the QR code to explore our entire catalogue**

![](images/cqr.jpg)

[www.orangeava.com](http://www.orangeava.com)

# Dedicated To

*Bhagwan Shri Ramana Maharshi*

*The Saint of Arunachala, Who Saved Me*

# About the Author

**Dr. Nimrita Koul** is an Associate Professor of Computer Science and Engineering at Reva University in Bangalore, Karnataka, India. With a PhD in Machine Learning and an academic and research career spanning over 19 years, she is an active researcher in the areas of Machine Learning, Natural Language Processing, and Generative AI.

Dr. Koul is a senior member of IEEE and a member of ACM, and she has been the principal investigator for multiple research projects worth over 1.3 crores, funded by the Department of Science and Technology, Government of India. Her expertise has been recognized through several prestigious awards, including the Research Accelerator Award in 2021, the Jetson Nano Grant in 2020, and the IBM Generative AI Award in 2023.

A passionate educator, Dr. Koul is committed to using AI to enhance education, particularly in remote and underserved areas. She has delivered numerous international workshops and seminars on Data Analysis, Machine Learning, Natural Language Processing, and Generative AI, and is a sought-after speaker at global conferences such as GHC2023 and WomenWhoConnect Forward 2021.

In addition to her academic pursuits, Dr. Koul is actively involved in mentoring and inspiring the next generation of technologists, particularly women in tech, through her role as an ambassador for Google Women Techmakers.

In this book, *Ultimate Deepfake Detection Using Python*, Dr. Koul combines her extensive knowledge of AI with practical Python programming to guide readers through the latest techniques in detecting deepfake videos. The book also explores recent advancements in the field, offering insights into the future directions of deepfake detection research.

# About the Technical Reviewer

**Astha** is a Senior Data Scientist at a top Fortune 10 company, where she designs recommendation engines for digital platforms to help customers find the right products and patients access the right health services and support. She also leads AI initiatives, including generative AI, and oversees the entire search portfolio across the app and web. Astha holds a master's in Analytics from the University of Minnesota and a B.Tech in Electronics and Communication from VIT University.

With nine years of experience in data science at tech companies like Oracle and Twilio, Astha is now applying her expertise to healthcare. With a background in healing and alternative therapies, she is researching how to integrate AI, health, and healing. Astha is passionate about empowering healthcare professionals with the knowledge and tools they need to excel. She recently contributed chapters to a book in collaboration with the Indian Fertility Society, focusing on AI in counseling for Assisted Reproduction Technology. As one of the 19 members of the national core team in India, she is leading the technology and AI platform for Counselor Empowerment Program (CEP), with a mission to provide data-driven AI systems to support counselors and patients in IVF centers across the country.

Her work is unique in that it merges traditional healing therapies and psychotherapy with artificial intelligence, using Python-based models built on anonymized data combined with technology like OpenAI and Gemini, and using architectures such as RAG to ensure contextual and reliable AI. This approach allows for hyper-personalized treatment plans for individuals while maintaining data privacy and accountability. In the context of IVF patients, this method aims to prevent additional burdens like depression, ensuring they receive comprehensive support during their challenging journey.

In addition to this, Astha is a speaker, author, and mentor. As a founding board member and vice president of Women Who Do Data, she helps women advance in data science. Astha has been recognized among the top 250 women globally in AI and ML and has received the Indian Achiever Award, Global Recognition Award, and Excellence in Applied Research Award.

# Acknowledgements

This book is the culmination of a long period of intense research, teaching, and collaboration. It would not have been possible without the support and encouragement of many people in my life.

First and foremost, I owe my deepest gratitude to my parents Late Shri Chand Kishen Koul and Smt. Gudhi Dhar Koul for believing in me. I am grateful to my sister Mrs. Amrita Koul Arora for constantly motivating me in my endeavors, my brother-in-law Mr. Tarun Arora and my dearest nephew Agastya Arora for their patience and unwavering support throughout this journey. Their motivation, love, and belief in me have been the foundation upon which this book was built.

I am deeply thankful to the brilliant researchers, scientists, developers, academicians, and practitioners whose work and insights have been invaluable. Their contributions to the field have inspired and informed my own efforts, helping to shape the content of this book.

I would also like to express my sincere appreciation to the exceptional AVA^(TM) team at Orange Education. Their timely and insightful reviews, as well as their willingness to provide me with sufficient time needed to complete this book have been crucial in bringing this work to fruition.

# Preface

The advent of Generative AI models has revolutionized the way we create and manipulate digital content. Among the many applications of this technology, deepfakes have garnered significant attention for their ability to produce hyper-realistic media that is often indistinguishable from authentic content. While this technology has opened new avenues for creativity and innovation, it has also introduced serious ethical and security concerns, making the detection of deepfakes a critical task in today’s digital landscape.

*Ultimate Deepfake Detection Using Python* is designed to provide readers with a comprehensive understanding of deepfake technology and the methods used to detect it along with the Python code for hands-on learning. Whether you are a researcher, a practitioner, or simply someone interested in the intersection of AI and cybersecurity, this book will equip you with the knowledge and practical skills needed to address the challenges posed by deepfakes.

This book is structured into ten comprehensive chapters that guide you through the essential aspects of deepfake detection. It begins with the foundational concepts of generative models and deepfake technology, exploring the principles behind detecting deepfake media. You will then learn about Python as a powerful tool for deepfake detection, followed by an in-depth examination of the relevant datasets and deep learning approaches critical for building robust detection systems. The book provides detailed Python code for creating deepfake detection systems specifically tailored to images, videos, and audio. Finally, it culminates in a thorough case study of an award-winning deepfake detection system, offering practical insights and expert techniques.

**[Chapter 1. Introduction to Generative AI and Deepfake Technology:](#c01.xhtml)** This chapter sets the stage by introducing the foundational concepts of Generative AI models and deepfake technology. It explores the capabilities of these models to generate hyper-realistic data, the potential applications of deepfakes, and the risks they pose to individuals and society.

**[Chapter 2. Deepfake Detection Principles and Challenges:](#c02.xhtml)** This chapter delves into the tell-tale signs and artifacts that betray the presence of deepfakes. It also examines the underlying principles of deepfake detection and discusses the factors that make accurate detection a challenging technical problem.

**[Chapter 3. Ethical Considerations with the Use of Deepfakes:](#c03.xhtml)** This chapter shifts the focus to the ethical implications of deepfake technology. As deepfakes become increasingly prevalent, the ethical concerns surrounding their use must be carefully considered, particularly in terms of privacy, misinformation, and the potential for abuse.

**[Chapter 4. Setting Up your Machine for Deepfake Detection using Python:](#c04.xhtml)** This chapter provides a detailed guide to setting up your computer to run Python code for deepfake detection. It covers system requirements, the importance of Python in this domain, essential libraries, and installation procedures.

**[Chapter 5. Deepfake Datasets:](#c05.xhtml)** This chapter takes you through several prominent and publicly available datasets that are invaluable for building deepfake detection systems. Understanding these datasets is crucial for anyone looking to develop or improve deepfake detection algorithms.

**[Chapter 6. Techniques for Deepfake Detection:](#c06.xhtml)** This chapter dives deep into the world of deep learning, exploring various approaches such as convolutional neural networks (CNNs) and their advanced variants, including XceptionNet and Capsule Net. These techniques form the backbone of modern deepfake detection systems.

The subsequent chapters focus on specific types of deepfake content and the corresponding detection techniques.

**[Chapter 7. Detection of Deepfake Images:](#c07.xhtml)** This chapter covers deepfake images, providing insights into both the generation and detection of these images, along with practical Python code for implementation of deepfake image detection system.

**[Chapter 8. Detection of Deepfake Video:](#c08.xhtml)** This chapter follows a similar structure for deepfake videos, detailing the methods used to create and detect fake videos and offering Python-based solutions for detection.

**[Chapter 9. Detection of Deepfake Audio:](#c09.xhtml)** This chapter addresses the growing concern of deepfake audio. It explains how deepfake audio is generated and the methods used for its detection, and the Python code required to detect deepfake audio.

**[Chapter 10. Case Study in Deepfake Detection:](#c10.xhtml)** This chapter presents a case study of the top-winning entry by Selim Seferbekov in the Deepfake Detection Challenge. This case study not only highlights the techniques used by leading experts in the field but also provides practical insights into building effective deepfake detection systems.

Throughout this book, the goal has been to make the complex topic of deepfake detection accessible and practical. By the end of this book, you will gain a solid understanding of the deepfake phenomenon and acquire the tools necessary to contribute to the ongoing effort to combat the misuse of this technology.

# Downloading the code
bundles and colored images

Please follow the link or scan the QR code to download the
***Code Bundles and Images*** of the book:

# [https://github.com/ava-orange-education/Ultimate-Deepfake-Detection-Using-Python](https://github.com/ava-orange-education/Ultimate-Deepfake-Detection-Using-Python)

![](images/qr.jpg)

The code bundles and images of the book are also hosted on
**[*https://rebrand.ly/50b413*](https://rebrand.ly/50b413)**

![](images/qr1.jpg)

In case there’s an update to the code, it will be updated on the existing GitHub repository.

# Errata

We take immense pride in our work at **Orange Education Pvt Ltd** and follow best practices to ensure the accuracy of our content to provide an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@orangeava.com](mailto:errata@orangeava.com)**

Your support, suggestions, and feedback are highly appreciated.

# DID YOU KNOW

Did you know that Orange Education Pvt Ltd offers eBook versions of every book published, with PDF and ePub files available? You can upgrade to the eBook version at [**www.orangeava.com**](http://www.orangeava.com) and as a print book customer, you are entitled to a discount on the eBook copy. Get in touch with us at: **[info@orangeava.com](mailto:info@orangeava.com)** for more details.

At **[www.orangeava.com](http://www.orangeava.com)**, you can also read a collection of free technical articles, sign up for a range of free newsletters, and receive exclusive discounts and offers on AVA™ Books and eBooks.

# PIRACY

If you come across any illegal copies of our works in any form on the internet, we would be grateful if you would provide us with the location address or website name. Please contact us at **[info@orangeava.com](mailto:info@orangeava.com)** with a link to the material.

# ARE YOU INTERESTED IN AUTHORING WITH US?

If there is a topic that you have expertise in, and you are interested in either writing or contributing to a book, please write to us at [**business@orangeava.com**](mailto:business@orangeava.com). We are on a journey to help developers and tech professionals to gain insights on the present technological advancements and innovations happening across the globe and build a community that believes Knowledge is best acquired by sharing and learning with others. Please reach out to us to learn what our audience demands and how you can be part of this educational reform. We also welcome ideas from tech experts and help them build learning and development content for their domains.

# REVIEWS

Please leave a review. Once you have read and used this book, why not leave a review on the site that you purchased it from? Potential readers can then see and use your unbiased opinion to make purchase decisions. We at Orange Education would love to know what you think about our products, and our authors can learn from your feedback. Thank you!

For more information about Orange Education, please visit **[www.orangeava.com](http://www.orangeava.com)**.

# [CHAPTER 1](#toc.xhtml_c01)

# [Introduction to Generative AI and Deepfake Technology](#toc.xhtml_c01)

# [Introduction](#toc.xhtml_s1a)

In this introductory chapter, the reader will be introduced to the concepts of generative AI models and their remarkable ability to create highly realistic data. We will also understand the meaning of deepfakes and their potential harms. This opening chapter lays the foundation for your exploration of the fascinating and complex world of generative AI and deepfake technology. We will delve into the core concepts, dive into their capabilities, and unveil the potential benefits and challenges they present.

# [Structure](#toc.xhtml_s2a)

In this chapter, we will discuss the following topics:

*   Generative AI
    *   Core Principles
    *   Working
    *   Types
    *   Applications
*   Deepfakes
    *   History
    *   Types
    *   Impact
    *   Ethical Considerations

# [Generative AI](#toc.xhtml_s3a)

Generative artificial intelligence (Gen AI) is a subset of deep learning (DL) that concerns itself with the generation of new data or content in the form of text, images, videos, 3D designs, and more. That is, while the conventional machine learning (ML) focuses on predicting values of data by learning patterns from existing data, generative AI enables you to create new data.

![](images/Figure1.1.jpg)

**Figure 1.1:** Relationship between various terms in AI domain

# [Artificial Intelligence](#toc.xhtml_s4a)

**Artificial intelligence (AI),** as defined by Mitchel (1997), is a field in computer science that aims at building machines having human-like intelligent abilities. As humans, we have the natural intelligence which gives us an ability to learn, reason, solve problems, make decisions and act according to the new information. To enable the machines to have these abilities, we need to build intelligence into them. Since this intelligence is not natural to the machines, it is known as **Artificial Intelligence (AI).**

A prominent and most successful technique for building artificial intelligence is **machine learning (ML)** and its subsets - **deep learning (DL), natural language processing (NLP), and reinforcement learning (RL)**. Machine learning uses data to learn patterns in it and then uses these patterns for prediction. However, there are alternative approaches to build AI. These approaches include Symbolic systems (Expert systems), Evolutionary algorithms, Logic-based systems, and their hybrids.

**Symbolic systems** or expert systems encode the human knowledge and reasoning rules about an application domain into a software or hardware system’s knowledge base. Thus, the knowledge base of a symbolic system contains the facts about a domain and their relationships. These are useful if the domain knowledge and the rules are clear and well known.

**Evolutionary algorithms** are inspired by the process of biological evolution and natural selection (selection of the fittest). Biological evolution is characterized by a population of members of a species and their environmental challenges. The members who have the ability to adapt to the environmental challenges and survive them are the fittest ones. These members get to procreate and carry forward their genes into the next generation. Procreation allows the genes to mix, there may also be spontaneous mutations in the genes. Those who can’t adapt, perish. Based on this paradigm of natural selection, evolutionary algorithms begin with a population of all possible solutions (known as the candidate solution), a task and a performance metric. The candidate solutions who perform well on the task are iteratively selected to form the next generations of candidate solutions. These algorithms allow for candidate solutions to have mutations (random changes to portions of it) to enhance the performance.

**Logic-based algorithms** use the principles of formal logic for the knowledge representation and reasoning to reach a conclusion. It uses reasoning based on existing knowledge. However, it is often challenging to represent real-world problems, with changing scenarios and requirements, using formal logic. The problems which involve learning from experience also are not suitable to be solved using logic-based algorithms.

**Machine learning** builds intelligence into the machines by allowing them to learn from data without explicitly being programmed. Unlike all the methods we saw earlier, in ML we don’t need to have a rule base, or an algorithm to solve a problem. Instead, the rules and patterns in data are learned by an ML algorithm from the data itself. This makes ML applicable to almost any domain where sufficient data is available to learn from. ML is a data driven approach that can be used for the tasks of predictive analytics, data classification, and informed decision making.

# [Machine Learning](#toc.xhtml_s5a)

Machine learning (Mitchel, 1997) encompasses a variety of algorithms and techniques which are applicable to a diverse range of problems. ML techniques are broadly classified into following four categories:

*   Supervised Learning
*   Unsupervised Learning
*   Semi-supervised Learning
*   Reinforcement Learning

![](images/Figure1.2.jpg)

**Figure 1.2:** Types of Machine Learning

# [Supervised Learning](#toc.xhtml_s6a)

Data is at the heart of all types of ML. This data is often organized in the form of a table consisting of rows and columns of data. Supervised learning is learning from labeled data.

**Labeled Data** (Mitchel, 1997) comprises a collection of data points and their associated labels. For example, a set of images of various animals where each image is labeled with the name of the animal it contains (for example, cat or dog), or a set of text tweets where each tweet is associated with the label capturing the sentiment of the tweet (positive, negative, neutral). *[Table 1.1](#c01.xhtml_tab1_1)* shows a labeled tweets dataset:

| **Tweet-text** | **Sentiment** |
| I loved the movie | Positive |
| This is such a pathetic situation | Negative |
| He will visit the town tomorrow | Neutral |
| Congratulations on your brilliant performance | Positive |

**Table 1.1:** A Labeled Dataset for the Classification Task

The labels in the dataset act as the ground truth or the correct answer for each row of data (a datapoint) in the dataset. This implies they tell a supervised learning algorithm what output it should produce for that row. If the output predicted by a learning algorithm does not match the label given in the dataset, then it counts as an error made by the learning algorithm. The total error made by an algorithm is used to update the configuration parameters (hyperparameters) of the learning algorithm until its predicted output closely matches the actual label given in the dataset. This update is often carried out using an optimization algorithm like Gradient Descent or one of its variants.

Thus, supervised learning algorithms learn a pattern/model/mathematical relationship between data points and their labels and then use the learned pattern to predict the labels for yet unseen data points.

On the other hand, unlabeled data consists of data points without an associated label. For example, a set of satellite images from across the world, a set of uncategorized tweets. Unlabeled data is used by unsupervised learning algorithms that can learn from the inherent properties of the data and discover the relationships in it.

Supervised learning is applied to two wide categories of tasks: classification and regression.

Classification is the task of categorizing data points into two or more predefined classes or labels. For example, the task of categorizing emails as spam or no-spam, diagnosing MRI images as showing a cancerous tumor or a benign tumor, classifying apples as of good or bad quality, and more. The dataset shown in *[Table 1.1](#c01.xhtml_tab1_1)* is an example of a classification task.

Regression is the task of predicting a continuous valued target variable. For example, based on past performance of a stock, predicting its value in future, predicting salary based on age and experience of candidates. The dataset shown in *[Table 1.2](#c01.xhtml_tab1_2)* is an example of a task which can be solved using regression.

| **State** | **Year** | **Longitude (^° W)** | **Latitude (^° N)** | **Rainfall in inches** |
| Alabama | 2020 | -86.9023 | 32.3182 | 70 |
| Florida | 2020 | -81.5158° | 27.6648 | 54 |
| Arizona | 2022 | -111.0937 | 34.0489° | 12.3 |
| Colorado | 2023 | -105.3589 | 39.1130 | 18.94 |

**Table 1.2:** A Labeled Dataset for the Regression Task

# [Unsupervised Learning](#toc.xhtml_s7a)

Unsupervised learning aims at learning the inherent structure of the data and using this learning to group similar data together or to simplify complex data by extracting the most important features of the data. Unsupervised learning does not require a labeled dataset, it uses self-learning to discover patterns in unlabeled data.

Suppose the ecommerce retailer ABC.com plans to launch a new product in the selected states of the USA. Before launching the product, the marketing head of ABC.com wants to know the customer profile of its buyers in the area. She requests the data science team to categorize the buyers by their purchase history, spending patterns, product category interest, loyalty, and more. This categorization helps the marketing team to show targeted recommendations for the new product to the customers for whom the probability of a purchase is higher for this product. The data science team must use unsupervised learning to learn similarities among customer profiles to cluster or segment them into groups.

Clustering, dimensionality reduction and mining association rules are three prominent tasks in unsupervised learning.

Clustering is the technique of discovering the inherent similarities among the uncategorized data points and then grouping similar data points together in a conceptual group defined by the similarity. This is useful for tasks such as customer segmentation, outlier detection, anomaly analysis, document clustering, and more.

![](images/Figure1.3.jpg)

**Figure 1.3:** Unsupervised Clustering of data based on similarity

Dimensionality reduction techniques are used in machine learning to reduce the number of features in input data. It is an important task due to the following advantages:

*   Helps overcome the curse of dimensionality. With more features, an ML model needs exponentially more quantities of data to train well, reducing the number of features reduces this need for more training data.
*   The reduced dimensionality also reduces the model complexity and hence the computational costs of the model.

Association rule mining is a task in data mining that discovers frequently occurring relationships or associations between data items in a dataset. This is achieved by identifying groups of items (itemsets) that appear together frequently in transactions involving the data, formulating rules to express the association among items and finally evaluating these rules based on certain metrics like support and confidence.

# [Semi-Supervised Learning](#toc.xhtml_s8a)

Semi-supervised learning involves the characteristics of both supervised learning and unsupervised learning. It uses some amount of labeled data to learn insights that are then used to guide the learning from a larger unlabeled dataset.

In semi-supervised learning, the labeled data is used to train a base-learner using supervised learning. The base learner can be any one of the supervised learning algorithms like decision tree, support vector machine, neural network, and more. The model learned by the base learner captures the patterns and relationships in the labeled data. The unlabeled data is used to improve the base learner by self-training. The base learner is used to predict the labels on unlabeled data and the high confidence predictions are added to the labeled dataset. Then the base learner is trained again on this new enhanced labeled dataset. Inherent relationships or similarities in unlabeled data guide the labeling of these datapoints.

Semi-supervised learning is an important learning method for tasks where the amount of labeled data is very limited and it is too expensive to obtain enough labeled data, but the unlabeled data is readily available.

Semi-supervised learning improves the performance of tasks like anomaly detection and reduces the human effort required for labelling data.

# [Reinforcement Learning](#toc.xhtml_s9a)

Reinforcement learning (RL) is a type of machine learning which involves learning from feedback. It is like how a pet dog learns to follow commands of its parents. The parent will reinforce the desired behavior of the pet with a reward in the form of a snack or petting and will penalize an undesired behavior with a rebuke or denial of a snack.

In the case of reinforcement learning, there is an agent (software, or a combination of software and hardware) that learns to achieve a goal within a specific environment. Achieving a goal often involves making a sequence of decisions. For each decision taken by the agent, the environment generates a feedback signal (reward).

For the agent, the goal is to maximize the cumulative reward earned from the environment. In the RL, the agent discovers the best or optimal sequence of decisions (those that help it optimize its long-term goal of maximizing the cumulative reward.)

Reinforcement learning models the problem to be solved in the form of a Markov decision process. The Markov decision process assumes that each state of the agent’s environment is dependent only on its current state, not on the past ones (Markov property). As the agent takes decisions and gets rewards (or penalties) for its decisions, it eventually learns the best sequence of actions in each of the states of its environment. This sequence of actions is known as a policy.

Thus, to learn the optimal policy (one that maximizes the cumulative reward), the agent has to try new decisions (explore the decision space) and once it has learned good decisions, it has to apply those decisions (exploitation) to earn rewards. The agent must again use a trade-off of exploration (trying new decisions) and exploitation (applying the learned decisions) to optimize its reward.

Reinforcement learning is very useful in the tasks where the data (both labeled and unlabeled) is not available, and the rules are very complex. These are the characteristics of problems like game playing, recommendation systems, robot training, financial markets, and predictions. And in the age of large language models like Gemini and ChatGPT, the reinforcement learning from human feedback is helping make these models more accurate and aligned with human values.

![](images/Figure1.4.jpg)

**Figure 1.4:** Important Elements of Reinforcement Learning Framework

# [Deep Learning](#toc.xhtml_s10a)

Deep learning is a subset of machine learning algorithms that use deep artificial neural networks (ANNs) for prediction. ANNs are inspired by how the human brain processes information and learns from input signals. Deep learning can be applied to supervised learning as well as unsupervised learning tasks.

Basic unit of processing in the human brain is called a **neuron (a biological neuron)**. The neurons are connected to each other through connections known as the dendrites and the axons. This neuron receives inputs through its dendrites in the form of electrochemical signals from sensory organs or from other neurons in the brain. The neuron combines all the inputs it receives, if the combined signal exceeds a certain threshold signal level, the neuron transmits a signal to the next neuron through its axons.

An **artificial neuron** is a unit of computation modeled after the working of a biological neuron. It receives inputs which are numerical values from the user or from other neurons, it associates a weight (a numerical value) with each input. Every artificial neuron has an additional input called the bias (with a fixed value of -1) and a weight associated with it. This neuron computes the sum of weighted inputs and applies an activation function to this weighted sum. The activation function is akin to the threshold used by a biological neuron to decide whether to transmit the signal further or not. Activation function transforms the weighted sum into an output value and decides whether the output will be transmitted as the final output or to the next neuron.

An **artificial neural network (ANN)** (Goodfellow, Bengio, and Courville, 2016) is an interconnection of several artificial neurons. The neurons are arranged in the form of layers. The first layer is the **input layer** which consists of just the input values from data, the final layer is the **output layer** which consists of the final outputs from the ANN. Between the input layer and the output layer there are one or more intermediate layers of neurons known as the **hidden layers**.

Each layer of neurons transforms the inputs it receives from the previous layer. An ANN with more than one hidden layer of neurons is known as a **deep neural network (DNN). Deep learning** is the type of machine learning done by using deep neural networks. The ability of an ANN to learn complex relationships in input data increases with every additional layer of neurons in its architecture. This has allowed deep learning to be successfully applied for tasks like image classification, language translation, and more.

![](images/Figure1.5.jpg)

**Figure 1.5:** Deep Neural Network

# [Training Deep Neural Networks](#toc.xhtml_s11a)

DNNs require large amounts of data to learn from. Before a model is trained, this data needs to be cleaned and pre-processed. The data pre-processing is a critical step in building successful AI models.

As we saw, every neuron in a DNN has weights associated with it. During the initialization of the DNN these weights are assigned with random values and the learning involves learning the correct values of these weights such that the error in predicting the target values in the dataset is minimized. An optimization algorithm like Gradient Descent is used to calculate the amount of change to be applied to the weights based on the gradient of the error function.

An error function is a mathematical function that measures the error rate in the predictions made by the DNN. A learning algorithm for example, back propagation, is used to iteratively update all the weights in all the layers of a DNN starting from the output layer backwards to the first hidden layer.

# [Deep Neural Network Architectures](#toc.xhtml_s12a)

Deep neural networks come in multiple topologies based on the type of data and the problem they are required to solve. Deep neural networks can be used for supervised as well as unsupervised learning tasks. *[Table 1.3](#c01.xhtml_tab1_3)* shows a classification of DNN architectures for these two types of tasks:

| **Deep Neural Network Architectures** |
|  | **DNN Architecture** | **Sub-Type** | **Tasks** |
| Supervised Learning | Deep Neural Network |  | Image recognition, sentiment analysis, spam detection |
| Convolutional Neural Network |  | Applicable to image data type for tasks like image classification, object detection, image segmentation |
| Recurrent Neural Network | Long Short-Term Memory | Applicable to sequential data like text for tasks line machine translation, text summarization, sentiment analysis, question answering, speech recognition, text generation, sign language recognition, time series forecasting |
| Gated Recurrent Unit |
| Transformer Models |  | Transformer models are used for both supervised and unsupervised learning tasks. They are used for supervised NLP tasks like machine translation, text summarization, question answering, sentiment analysis and unsupervised tasks like generative pretraining and unsupervised machine translation. |
| **Unsupervised Learning** | Autoencoders |  | Dimensionality reduction, anomaly detection, clustering, feature extraction, generative modeling |
| Variational Autoencoders | Generative Modeling |
| Restricted Boltzmann Machines (RBM) and Deep Belief Networks |  | RBM is used during unsupervised pre-training for Deep Belief Networks. They are used for feature learning and collaborative filtering, information retrieval, and failure prediction. |
| Generative Adversarial Networks |  | GANs can be used with both supervised and unsupervised learning.For unsupervised learning, the discriminator is trained on a dataset of shuffled real data samples, forcing the generator to learn meaningful representations without labels. |

**Table 1.3:** Deep Neural Network Architectures

# [Deep Learning Architectures for Generative AI](#toc.xhtml_s13a)

Machine learning models are classified as generative models and discriminative models. Discriminative models learn the statistical relationship between the features of input data and the corresponding target values. Given a dataset X and the class labels Y, these models learn the conditional probability p(Y|X), that is, what is the probability of the target labels being Y given that the dataset is X. These models learn to discriminate between data points based on their features and the target values. Common discriminative models for example, support vector machines, decision trees, convolutional neural networks, recurrent neural networks are used for classification and regression tasks.

Generative models on the other hand, learn the joint distribution over all the variables in data, that is, they learn the joint probability p(X,Y) in case of labeled data and p(X) in case of unlabeled data. They learn the probability of finding data that is given in the dataset. This allows these models to simulate the data generation processes in the real world. This modeling of the probability distribution of the data itself allows generative models to sample new points of similar probability distribution. These new points are the newly generated data points. It is this probability modeling of natural languages like English, Hindi, German, and more, that allows the large language models like Gemini and GPT-4 to predict the next word in a sequence of words and generate a plausible response for a user prompt.

The year 2022 ushered us into the era of generative AI (GenAI) models. Generative AI models specialize in the generation of new content in the form of text, images, video, and audio. The Gen AI models learn the joint probability distribution of the input data and the target labels. Then, to the model samples from this learned distribution to create new data points.

Large language models (LLMs) like Google’s Gemini and OpenAI’s GPT 3.5/4 are powerful text generation models that can generate human quality text. There are many open source LLMs like LLaMa2, Mistral, Gemma that work exceptionally well too. Text to image generation models like Stable Diffusion can generate photo-realistic images based on a text description input to the model. Video generation models like SoRA from OpenAI can generate almost realistic videos.

**Important components in Gen AI models are:**

*   A deep neural network architecture like generative adversarial network, transformer, and variational autoencoder.
*   Data for training in the form of images, text, audio, code, and more. The gen AI models are deep neural networks, so they need large quantities of training data. Not just the quantity, the quality of the data is also important.
*   An appropriate loss function is chosen to quantify the difference between the model’s generated output and the desired output. The loss function is used by the training algorithm to update model weights.
*   An optimization algorithm like Stochastic Gradient Descent, Adam, RMSProp is used to decide the amount of update to be applied to each weight of the model during successive iterations of the training.
*   Task specific model evaluation metrics are used to evaluate the performance of the model. For example, for text generation tasks, a measure known as perplexity score, or BLEU score is used. Perplexity score measures how well the model predicts the next word in a sequence of words, BLEU score measures the similarity of generated text with human generated reference text. For image generation tasks, the metrics like Inception score or Fréchet Inception Distance are used. Inception score measures the overall image quality and diversity and Fréchet Inception Distance measures the similarity between the real and the generated image data distributions.
*   To improve the model performance, we often train the model with different values of hyperparameters like the learning rate and batch size and observe the evaluation metrics. This is called the process of hyperparameter tuning and it is repeated till we find a set of optimal hyperparameters.
*   Often the Gen AI models like transformers are pretrained on massive datasets in an unsupervised fashion. During pretraining the model learns the general patterns and representations of input data. Later, during Fine Tuning, the model learns task specific features.

**Prominent deep learning architectures for generative AI models**:

*   Generative Adversarial Networks
*   Variational Autoencoders
*   Transformer Models

# [Generative Adversarial Networks (GANs)](#toc.xhtml_s14a)

A generative adversarial network (GAN) is a deep learning architecture that consists of two deep neural networks- a generator network and a discriminator network. The output of the generator network is fed as input to the discriminator network.

A generator network learns to generate fake data which is like the real or original data. A discriminator network learns to differentiate between the fake data generated by the generator and the original data. The generator is penalized each time the discriminator can detect fake data. As the generator gets better at generating fake data, the discriminator gets worse at detecting it.

GANs are trained using back propagation. The errors made by the discriminator in classifying fake samples from the original ones are fed as a loss function to the generator to help it update its weights and get better at generating fake data. The training algorithm for GANs must train both the generator and the discriminator alternately. Iteratively, the discriminator is trained for a few epochs followed by the training of the generator for a few epochs. This alternating training continues till the network is fully trained. While the discriminator is being trained, the generator is kept fixed and while the generator is training, the discriminator is kept fixed.

The loss function typically used for GAN training is minimax loss and Wasserstein loss. These loss functions capture the difference between the probability distribution of the data generated by the GAN and the probability distribution of the original data. There is a separate loss function for the generator and the discriminator training.

![](images/Figure1.6.jpg)

**Figure 1.6:** Architecture of a Generative Adversarial Network

**Minimax Loss**

The minimax loss function computes the cross-entropy between the probability distribution of the real data and that of the generated data. It is given by the following expression:

**Ex[log(D(x))] + Ez[log(1 – D(G(z)))]**

Where,

**D(x)** is the probability that discriminator identifies a real data point x as real

**E[x]** is the expected value of **log(D(x)** of all real data points

**G(z)** is the output of the generator from input noise z

**D(G(z))** is the probability that the discriminator identifies a generated (fake) data point z as real

**E[z]** is the expected value of **log(1 – D(G(z))** over all generated fake data points **G(z)**

During the generator training, **log(D(G(z))** is maximized

**Wasserstein Loss**

Wasserstein loss is used by the Wasserstein GAN or WGAN. WGAN is a variant of the original GAN architecture. In WGAN, the discriminator, known as a *critic*, outputs a number (not restricted to lie between 0 and 1) for each input data point instead of outputting a probability (probabilities must lie between 0 and 1). This number is a bigger number for real data points than for fake data points.

The Wasserstein loss functions for the discriminator (critic) and the generator are given by:

**Discriminator Wasserstein Loss: D(x) – D(G(z))**

This is the Earth mover’s distance (Wasserstein metric) and measures the dissimilarity between two frequency distributions. Discriminator’s loss returns a number which is the difference between the output of the discriminator for real data point x and its output for a fake data point **G(z).** Discriminator tries to maximize this difference.

**Generator Wasserstein Loss: D(G(z)**

The generator tries to maximize the discriminator’s output for its fake data points.

Wasserstein loss enables the Wasserstein GANs to avoid the problem of vanishing gradients and that of getting stuck in early stages of GAN training.

Let us see the details of the generator and the discriminator components now.

# [Generator](#toc.xhtml_s15a)

The generator deep neural network creates fake data points and sends them to the discriminator for classification. The aim of the generator is to fool the discriminator into classifying fake data as real, that is, it wants to generate data that is as close to the real data as possible. If the discriminator correctly classifies the fake data as fake, the generator’s training is not over. It is when the generator can successfully convince the discriminator into classifying fake data as real, its training is complete. Therefore, the output of the discriminator is important feedback that guides the training of the generator.

# [Generator Training](#toc.xhtml_s16a)

The generator training involves the following components of GAN:

*   Random noise input vector
*   Generator neural network
*   Discriminator neural network
*   Output of the discriminator

The generator takes a noise vector as its input. This allows the generator to generate diverse new data by sampling from different areas of the target distribution. The noise vector usually is a random sample from a particular distribution like uniform distribution or a normal distribution. This random noise is transformed within the hidden layers of the generator network to create new data points resembling the real data in the training dataset.

The generator is trained based on the discriminator outputs. If the discriminator correctly identifies a fake data sample as fake, it is a loss for the generator. Thus, the discriminator determines the training/weight update of the generator. The weights of the discriminator remain fixed during the training of the generator.

The steps in generator training are:

1.  Take a sample random input
2.  Generate a fake data point based on the sampled random noise
3.  Pass it to the discriminator for its classification output
4.  Based on the discriminator output, calculate loss
5.  Back propagates the loss from discriminator output backwards through the discriminator to the generator. During this back propagation, the discriminator weights are not changed, only those of the generator are updated to maximize discriminator’s error.

# [Discriminator](#toc.xhtml_s17a)

The discriminator in a GAN tries to discriminate the data generated by the generator (fake date) from the real data. Thus, the discriminator is a simple classifier network which uses its loss to train by back propagation.

The inputs to the discriminator are the real data samples (the positive samples) and the fake data samples (the negative samples) from the generator. Discriminator’s loss function measures its misclassification rate of fake samples, and the discriminator aims to minimize it. But the generator aims to fool the discriminator into classifying fake samples as real, that is, it tries to maximize its misclassification rate. Thus, the discriminator and the generator act like adversaries in a game where one party tries to outdo the other.

# [Discriminator Training](#toc.xhtml_s18a)

The discriminator also uses its own output for calculating its loss and updating its weights through backpropagation. While the discriminator’s weights are updated, the generator’s weights remain fixed.

# [Applications of Generative Adversarial Networks](#toc.xhtml_s19a)

Important applications of GANs include:

*   **Image generation**: GANS can generate new, photorealistic images. This has a wide application in the fashion industry, art, media, and entertainment industry.
*   **Image editing**: You can use GANs for replacing parts of an image (image inpainting), adding color to images, or changing style of images.
*   **Enhancing resolution of images**: You can use GANs to enhance the resolution of images.
*   **Creative writing**: GANs can be used for creating text in various formats like poems, code, scripts, emails, and more.
*   **Video generation**: GANs can also be used for generating realistic videos.

Though these models have the power to generate new data, the new data even magnifies the bias that is inherent in the human generated data. And this power to generate new data which resembles the real data so well has led to their misuse for creation of fake data to inflict harm, injury, loss, or insult.

# [Variational Autoencoders](#toc.xhtml_s20a)

Variational autoencoder (VAE) (Kingma and Welling, 2019), is a type of autoencoder (Michelucci, 2022). An Autoencoder is a deep neural network architecture used to learn efficient representations (encodings) of the unlabeled input data (unsupervised learning).

# [Autoencoders](#toc.xhtml_s21a)

An autoencoder has two components: an encoder network and a decoder network. During the training of an autoencoder, the encoder is responsible for transforming the input data into compressed representations in a latent space. The decoder’s job is to reconstruct the original data from these compressed representations with minimal difference between the original and the reconstructed data.

Autoencoders are of four main types – standard autoencoders, sparse autoencoders, denoising autoencoders (DAE) and variational autoencoders (VAE). While standard autoencoder takes as input clean data and reconstructs its compressed encodings, a denoising autoencoder injects noise in the input data. Its encoder learns the representations of the data with noise. The decoder’s task is to reconstruct the clean input data from the noisy representations. Sparse autoencoder ensures that only a few neurons of its hidden layers are activated at a time, this enables the autoencoder to learn more focused and independent features in the data. Thus, producing more efficient latent representations. Sparse autoencoder uses L1 regularization for model sparsity and KL divergence loss to generate sparse distribution.

![](images/Figure1.7.jpg)

**Figure 1.7:** Architecture of Autoencoder Neural Network

# [Variational Autoencoder (VAE)](#toc.xhtml_s22a)

Autoencoders implement unsupervised representation learning of input data. To model the variations in data and encode them into representations, autoencoders are augmented with a mechanism that can help it learn causal factors of variation in data which are semantically meaningful and statistically independent. This variant of autoencoders is known as a variational autoencoder (VAE). The representations learned by VAE are semantically meaningful and useful for reconstruction of data.

VAE consists of encoder and decoder components like an autoencoder. The encoder represents the data into semantically meaningful representations and the decoder generates data based on these representations. A variational autoencoder learns probabilistic mappings between the original input space and the latent space. The input space is typically high dimensional, and its distribution is complex, the latent space is lower dimensional and has a simpler probability distribution.

Variational autoencoder uses a probabilistic approach to inject randomness into the latent space representation of input data. For an input data point, the latent space representation is a probability distribution (mean and variance of the distribution) over the latent space. This allows the VAEs to have a diverse set of latent space representations. The sampling layer in the decoder is responsible for sampling a data point from this distribution of the latent space. Thus, variational autoencoders not only reconstruct the original input but also generate new data points from the same distribution as the input data.

# [Training of VAE](#toc.xhtml_s23a)

The aim of training VAEs is to ensure that the decoder can reconstruct the original data fully from the latent space representation. For this, the latent space must be continuous. The loss function of VAEs includes two loss terms jointly known as Evidence Lower Bound (ELBO):

*   **Reconstruction loss**: This loss measures how well the decoder can reconstruct the input data from the latent space representations.
*   **KL Divergence loss:** This loss regularizes the latent space to be continuous and follow a prior distribution (a normal distribution with zero mean and unit variance). KL divergence measures the difference between the learned latent distribution from the encoder and the prior distribution.

ELBO loss is a lower bound on the likelihood of observing the input data. Optimizing ELBO ensures that the reconstruction accuracy and smoothness of latent space are optimized. VAEs use the reparameterization trick to transform a standard normal distribution (randomness) using the parameters of the distribution (mean and variance) produced by the encoder. This enables the VAE to train using gradient descent algorithms.

The training process is as follows:

1.  Encoder receives the input data.
2.  It learns a distribution (mean and variance) of the input and produces it as latent space.
3.  Reparameterization trick converts normal distribution (normal distribution) to a distribution characterized by mean and variance of latent space.
4.  Decoder samples a latent vector from latent space and reconstructs the original input data from this vector.
5.  From the output of the decoder, the input data, and the prior distribution, the reconstruction loss and KL divergence loss and hence the ELBO loss is computed. The gradient of this loss is used to update the weights using stochastic gradient descent.
6.  This training iterates till the model achieves good reconstruction accuracy and smoothness of latent space.

# [Applications of VAEs](#toc.xhtml_s24a)

VAEs have a wide application in generating text, audio and image data that resembles the original data. They can be also used for manipulation and editing of images, for example, changing the lighting of a photograph, changing facial expressions, and so on. With text data, the latent representations can be applied for NLP tasks like machine translation, summarization, text generation, and varying text styles. VAEs can be used in recommendation systems to learn salient features (latent representations) of products and users, they can be used to generate new music and in drug discovery, VAEs can be used to generate new molecule structures.

# [Transformer Model](#toc.xhtml_s25a)

Transformer model (Vaswani, et al.) is a deep learning architecture that has led to the development of large language models (LLMs) like Gemini, GPT, Claude, Llama2, and more. These models have revolutionized the tasks that involve sequential data processing like natural language processing. Sequential data includes natural language text, time series data, genomic data, voice, and more. Transformer models use the **self-attention mechanism** (Vaswani, et al.) that allows them to capture long-range dependencies in the sequences of input data. Attention mechanism allows the model to assign a weight to the different elements in the input. These weights represent the relative importance of each element of the input to the output being generated. Each element/word in the input sentence is first converted into a corresponding **word embedding**. A word embedding is a numerical vector. A sentence is therefore a sequence of word embeddings.

Though the transformer architecture handles sequential data like the recurrent neural networks (RNNs), yet it does not process the input data sequentially, it does not use recurrence and convolutions. This allows transformers to process data parallelly and very fast.

# [Transformer Architecture](#toc.xhtml_s26a)

**Components of the Transformer Architecture:**

The transformer architecture has two important blocks – an **encoder block** and a **decoder block.** The encoder block consists of a stack of one or more encoders. The original paper (Vaswani, et al.) used the transformer with the encoder block consisting of 6 identical encoders and the decode block with 6 identical decoders. An encoder takes as input a sequence of data and produces a contextual representation (encoding) of each element in the input sequence. The encoding for each element of the input includes the positional information about that element in the overall input sequence. For example, in a sentence of natural language, each word will be encoded into a representation that includes the information about the position of the word in the sentence. The final input representation including the positional encoding is known as an input embedding.

Each encoder in the encoder block consists of two sublayers – multiheaded self-attention and a position wise fully connected feed-forward network. Residual connections are used around each of these two sub-layers which is followed by layer normalization. The output dimension for the encoder layer is 512.

The decoder block consists of a stack of one or more decoders. A decoder uses the encoded representation of the input sequence created by the encoder to generate the output sequence. The output sequence may be the translation of the input sequence in another language, its summary, answer to a question or completion of the input sequence. In addition to the self-attention and fully connected sublayers, the decoder has an additional encoder multiheaded attention sublayer.

The decoder receives input from the encoder stack, the task of the encoder multiheaded attention sublayer in the decoder is to apply self-attention to the output of the encoder stack which it receives as input. Decoder also has residual connections around each of its sub-layers and finally the layer normalization. The self-attention sublayer in the decoder uses a mask matrix to prevent the attention being paid to the words which follow the current word in the output sequence. Also, the output embeddings are offset by one position for this reason. This ensures a left-to-right generation of output.

# [Self-Attention Mechanism](#toc.xhtml_s27a)

Self-attention mechanism in transformers allows one to identify the closely related words in an input sentence by scanning all the words of the sentence and computing similarity scores for the words which share some kind of relationship. This helps transformers correctly understand the meaning and context of a current word in the input sequence and generate a correct encoding for it.

The working of self-attention involves creation of three vectors for each embedding in the input sequence. For each embedding a Query vector (Q), Key vector (K) and the Value vector (V) are created. Each of these vector spaces is a weighted linear transformation of the input embedding and are learned during the training. While the embeddings have a dimensionality of 512, the Q, K and V vectors are usually lower dimensional (64).

**Creation of Q, K and V vectors:**

For creation of Q, K and V vectors corresponding to an embedding, the embedding is multiplied by the corresponding weight matrices WQ, WK and WV. These matrices are trainable parameters and are learned during the training of the model. They are initialized randomly and then as the transformer trains on the data, the model weights including the WQ, WK and WV matrices are updated through back propagation. Once these matrices are learned, they are used as linear transformations on the word embeddings and they project the embedding vector into a Q vector, K vector and V vector.

![](images/Figure1.8.jpg)

**Figure 1.8:** Transformer Architecture based on the paper Attention is All You Need

# [Deepfakes](#toc.xhtml_s28a)

As a noun, a fake is something that is not what it purports to be. For example, a fake signature, a fake photograph. As a verb, fake means to manipulate, to counterfeit with the aim of deceiving.

The word *deepfake* is a concatenation of the words *deep learning* and *fake*, that is, the fakes created using deep learning techniques like generative adversarial networks. Using deep learning techniques, it is possible to fabricate data in multiple media like text, images, audio, video that resembles the real data in these modalities.

The deepfakes so convincingly resemble the real data that they lead to deception and harm. For instance, a miscreant might generate a fake image in which someone’s face is placed on the body of a porn actor. Many revenge porn incidents have been reported on the internet, this may be done for defamation and social shaming. There have been cases where fake audio in the voice of an authority, for example, a bank president, was used to illegitimately elicit money from bank workers. There are incidents involving fake videos of famous people from politics, business, and actors.

For the generation of deepfakes, the deep learning models need to be trained on a large amount of real data, for instance, to generate fake, realistic-looking videos of some person, the model needs to train on many videos and images of the target person.

# [History](#toc.xhtml_s29a)

The history of deepfakes dates to the photo manipulation which involves alteration of a photograph to deceive or lie. From still photographs, the manipulation soon spread to video, and audio. With the improvements in artificial intelligence techniques, the deepfake technology improved considerably and could generate more realistic fakes. In the 1990s, deepfake technology was researched and developed by academic researchers. Academic deepfake research studies deepfake development as an intersection of computer vision research and social sciences covering the social, ethical, and aesthetic aspects of deepfakes. Soon the technology got into the hands of general users and the industry.

A 1997 project named Video Rewrite laid the groundwork for automated facial reanimation using machine learning. The term deepfakes emerged in 2017 from a Reddit user of the same name.

An online community on Reddit, r/deepfakes, became a hub for sharing deepfake creations. Initially, many videos involved manipulating celebrity faces onto actors in pornographic content. Soon it expanded to non-pornographic deepfakes. A popular example was inserting Nicolas Cage’s face into various movies. Another Reddit community, r/SFWdeepfakes, focuses on non-pornographic scenarios featuring celebrities and politicians.

In 2017, a deepfake video featuring Barrak Obama, the former president of the USA, was released. It was created using an application Synthesizing Obama (2017) which allows photorealistic lip-synching to convince the audience that the former President of the USA said what he appeared to be saying in the deepfake video. Other applications like Face2Face and FaceSwap enable real time swapping of faces in pictures.

FakeApp, an application developed in 2018, allowed everyone to easily create and share face-swapped videos. Other opensource applications like Faceswap, DeepFaceLab, and DeepfakesWeb.com enabled a wide population to create and share deepfake videos.

Soon industry adopted deepfake development. Companies like Synthesia began using deepfake technology to create training videos featuring personalized avatars with synthesized voices. Mobile giant Momo introduced Zao, an app that lets users superimpose their faces onto movie clips with just one picture. DataGrid, a Japanese AI company, developed technology in 2019 to create entirely synthetic deepfakes of people from scratch, with applications in the fashion and apparel industries. In 2020, audio deepfakes emerged, which can replicate voices after just 5 seconds of listening. Impression is a mobile app that allowed creation of celebrity deepfakes directly from phones.

More recent deepfake incidents involve manipulation of medical images to remove or inject cancerous tumors in CT scans of people.

This rapid advancement in creation of deepfakes, fueled an advancement in their detection technologies.

**Legitimate applications of deepfakes:**

*   **Entertainment and cinema**: Use of deepfakes in parodies of celebrities is a common application of deepfakes. They can also be used to develop humorous memes. In movies and TV programs, in case an actor is unavailable or not willing to perform a stunt or a particular scene, another actor can do it and then the face of the original actor can be swapped on the body of the double. The deepfake technology can also be used to bring to life legendary actors and celebrities who have passed on.

    As new experiments with deepfakes in film making, deepfakes allow for manipulation of actors in existing/classical films, enabling playful rewrites of film history. However, this raises questions about the “human face” as a central element of cinema.

    Film makers and researchers in file making, are analyzing how deepfakes can be used to explore gender and racial stereotypes by “queering” performances, destabilizing traditional classifications in familiar movie scenes.

    Deepfake creation can be seen as a form of artistic performance, prompting discussions about its potential and ethical considerations within the context of theatre.

*   **Gaming**: In the case of video games, deepfake technology can help create the photorealistic avatars for the gamers.
*   **Education**: Deepfake technology can help create interesting educational material and presentations by using the personas of famous scientists like Albert Einstein.
*   **Social Awareness**: Deepfakes can help recreate historic figures like Abraham Lincoln to create awareness among people on certain issues. In 2018, a deepfake of Barack Obama with Peele’s voice was created. It served as a public service announcement to increase awareness of deepfakes.
*   **Advertisement**: Advertising agencies can use the face and voice of famous and influential people to advertise and endorse their products.

**Harmful applications of deepfakes:**

There have been many incidents of misuse of this technology, and these keep growing day by day.

*   Deepfakes are seen as a potential threat to knowledge and society due to the spread of misinformation. This requires strong legal and regulatory frameworks to address the misuse of deepfakes for malicious purposes. In 2020, the Belgian branch of Extinction Rebellion published a deepfake video of Belgian Prime Minister Sophie Wilmès on Facebook. The video promoted a possible link between deforestation and COVID-19\. It had more than 100,000 views within 24 hours and received many comments. On the Facebook page where the video appeared, many users interpreted the deepfake video as genuine. During the 2020 US presidential campaign, many deepfakes surfaced purporting Joe Biden in cognitive decline—falling asleep during an interview, getting lost, and misspeaking—all bolstering rumors of his decline.
*   Use of deepfakes for creating material for child sexual abuse.
*   Creation of celebrity porn images or videos and their distribution over the internet for fun without the consent of the persons involved. This is damaging to the reputation of the persons involved and causes social humiliation.
*   Creation of revenge porn for causing damage, social humiliation, and trauma to someone. Revenge porn is the creation and the distribution of sexually explicit images or videos of persons without their consent. This is often done to seek revenge from someone like an ex-romantic partner or a romantic interest.
*   Manipulation of public opinion with fake news or advertisements. Use of deepfake technology can be used for creating videos of influential people speaking or acting as per the wish of the creator of such deepfakes. These can be used to manipulate public opinion, rigg the results of an election, lure away customers, mislead the public or spread fear and uncertainty. In 2019, the United States House Intelligence Committee held hearings on the malicious use of deepfakes to sway elections.
*   Deepfakes can be used to bully someone by portraying them doing something embarrassing like stealing, cheating, involving in anti-national or terrorist activities. This can lead to damage in reputation and punishment from the law. This can also erode trust in the victim, cause a souring of relationships and lead to social exclusion and psychological distress like anxiety, and depression. Deepfakes exacerbate existing cyberbullying issues by taking them to a new level of realism and potential impact.
*   Deepfakes pose a growing threat in the realm of financial fraud due to their ability to create realistic impersonations. Deepfakes can be used to create synthetic identities by combining real and fake information. Criminals can use deepfake videos during video verification processes for opening of new bank accounts or applying for credit cards. Deepfakes can be used to impersonate existing account holders, mimicking their voice and facial expressions to gain access to the victim’s accounts through phone calls or over the internet.
*   Using deepfake videos impersonation scams can be carried on individuals or businesses. A criminal might create a deepfake video of a company executive or a trusted financial advisor tricking the victim into transferring money or sharing confidential information.
*   Sharing fake information is easy with deepfakes. Criminals may create a video of a trusted person sharing something false and the people will believe the false information because it appears to come from a trusted person. In 2023, a deepfake video of Vice President of USA, Kamala Harris, slurring her words and speaking nonsensically was shared. In 2023, a presidential campaign used a deepfake to misrepresent Donald Trump.
*   The impact of deepfakes on people’s perception of reality and social interactions is a growing area of concern and needs to be studied thoroughly.

**Impact on society**

Deepfake technology has an enormous impact on society, including:

*   It raises concerns regarding privacy of the individuals, social units and businesses as the identities can be easily manipulated without their information or permission. This is a serious concern as it can ruin reputations, erode trust, and damage relationships.
*   Deepfakes raise ethical concerns, particularly regarding their use in pornography and the potential lack of consent from those depicted. It challenges the right of consent of individuals. Since the identities can be stolen, the right to consent is violated.
*   Deepfakes can widely exacerbate the spread of misinformation and propaganda to a wide audience. Deepfakes are a potential threat to knowledge and society due to the spread of misinformation.
*   It also raises serious security challenges because of its ability to steal identities and break security systems that use face recognition or voice recognition.
*   The impact of deepfakes on people’s perception of reality and social interactions is a growing area of concern.
*   We as society could fall into an age where it is impossible to distinguish whether a medium’s content is truth or fabricated. This will cause the erosion of trust in media, political discourse, and ultimately, the ability of citizens to effectively govern themselves.
*   Deepfakes can cripple core democratic processes like identifying shared goals, debating issues, making informed decisions, and taking collective action.
*   Deepfakes threaten society by warping the information landscape, making it difficult to identify common ground, have productive discussions, and base decisions on truth.

**Challenges in creation of deepfakes:**

*   Creation of deepfakes requires training of deep learning models on huge volumes of training data. Balancing training data requirements with model efficiency for creating high-quality deepfakes of new identities is a challenging task.
*   The training of such models is often with labeled or paired data. Finding sufficient paired data (input and desired output) for training models on diverse identities and facial behaviors is a challenge.
*   It is possible to leak the identity of the creator of deepfake into the deepfake.
*   Creating realistic deepfakes for photos or videos when parts of the face are obscured (for example, by glasses, hair) poses a challenge.
*   Ensuring smooth transitions and avoiding temporal inconsistencies and flickering artifacts in deepfake videos is a challenge.

**Challenges in deepfake detection:**

The evolving nature of deepfakes makes their detection very challenging. As deepfake technology improves, it becomes increasingly difficult to distinguish between the real and the manipulated media.

Here are some of the key challenges in detecting deepfakes:

*   Deepfake creation techniques are constantly evolving. As AI algorithms used to generate deepfakes become more sophisticated, they can produce increasingly realistic content that can bypass existing detection methods.

    To keep up with the improvements in deepfake generation technology, we need to stay ahead of the curve in terms of detection algorithms. This requires ongoing research and development efforts to adapt to the ever-changing deepfake landscape.

*   Training robust deepfake detection models requires a large amount of data that includes both real and deepfake examples. Obtaining a balanced dataset with enough high-quality deepfakes can be challenging. This can lead to biased models that perform poorly on unseen deepfakes. There are ethical considerations regarding the collection and use of real people’s data for training deepfake detection models.
*   Deepfakes often target subtle nuances of human appearance like facial expressions, blinking patterns, or skin texture. Detecting these subtle manipulations can be difficult for algorithms, especially when dealing with high-resolution videos.
*   Existing detection methods might be effective against specific deepfake generation techniques they were trained on. However, they may not be able to detect new and less common techniques.
*   Training and deploying advanced deepfake detection models can be computationally expensive, requiring significant resources. This can be a barrier for smaller organizations.
*   Detecting deepfakes in real-time (for example, during a video call) has additional pre-processing and computational requirements as compared to offline analysis. There is a trade-off between accuracy and speed of the deepfake detection techniques for real-time detection.

# [Towards Developing Robust Deepfake Detection Techniques](#toc.xhtml_s30a)

Many techniques are being explored to develop robust techniques for detection of deepfakes. These techniques involve:

*   Use of deep learning techniques like convolutional neural networks and generative adversarial networks for detection.

    Convolutional Neural Networks (CNNs) are commonly used for image and video analysis. Researchers are exploring advanced CNN architectures that can learn to identify subtle inconsistencies in lighting, skin texture, and facial expressions that might be indicative of manipulation. Thus, these CNNs can be used for detection of deepfakes.

    Generative Adversarial Networks (GANs) which are used to create deepfakes can also be used to detect them. Researchers are exploring adversarial training techniques where one GAN generates deepfakes, and another GAN tries to distinguish them from real videos. This adversarial process can help improve the ability of the detection GAN to identify even very realistic deepfakes.

*   Analysis of temporal inconsistencies. Creation process of deepfakes often introduces temporal inconsistencies like unnatural eye and head movements, irregular blinking, flickering, unnatural lip movements, shaking, and more. Researchers are exploring the techniques that analyze videos for these temporal inconsistencies to detect fake media from the real ones.
*   Analysis of biometric features like blood flow patterns or subtle eye movements can also help researchers develop methods to detect deepfake.
*   In case of audio deepfakes, an analysis of audio characteristics like pitch of the voice, intonation and spectral variations can be used to distinguish a deepfake from a real one.
*   Digital watermarking is a technique of embedding identifiable information in the video, images, audio, or text. This watermark can be detected to identify an authentic media. This requires unintrusive watermarking techniques that do not alter the original content and are robust against manipulation attempts.
*   Collaboration among researchers and sharing of technology and datasets can help them build robust detection techniques. Researchers are collaborating to build publicly available datasets that can be used to train and improve detection models.

Development of foolproof deepfake detection techniques is an ongoing challenge. The continuous evolution of deepfake creation techniques necessitates constant adaptation and improvement of detection methods. To develop robust detection methods for a safer digital environment requires a multifaceted approach leveraging advanced AI techniques, analyzing various aspects of video and audio content, and collaboration among researchers.

# [Conclusion](#toc.xhtml_s31a)

In this chapter, we covered the generative artificial intelligence technology and the deep learning architectures enabling it. We also got a broad overview of the deep fakes, their impact on society, and the ethical issues around their use. Generative AI is a powerful technology and it is here to stay and proliferate our lives further in various aspects such as work, entertainment, art, health care, and scientific discovery. With this, the technology to generate deepfakes is also improving fast, blurring the lines between reality and the fakes. There are serious concerns about the spread of misinformation, social manipulation and criminal misuse of the deepfakes. The only hope is the ongoing research and improvement in the technology to detect the deep fakes, thereby reducing the harm on the society.

In the next chapter, we will cover the principles of deepfake detection and the challenges involved in creating effective techniques for the detection.

# [References](#toc.xhtml_s32a)

*   Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning.* Cambridge, MA: MIT Press.
*   Kingma, D. P., & Welling, M. (2019). An Introduction to. *arXiv.org*.
*   Michelucci, U. (2022). An Introduction to Autoencoders. *arXiv.org*.
*   Mitchel, T. (1997). *Machine Learning.* McGraw-Hill Education.
*   Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., … Polosukhin, I. (n.d.). Attention Is All You Need. *arxiv.org*.

# [CHAPTER 2](#toc.xhtml_c02)

# [Deepfake Detection Principles and Challenges](#toc.xhtml_c02)

# [Introduction](#toc.xhtml_s33a)

This chapter will explore the various indicators and telltale signs in deepfakes that can help in the detection of deepfakes. We will also discuss the factors that make the accurate detection of deepfakes challenging. Robust and accurate detection of deepfakes is necessary due to their huge potential for spreading misinformation, causing social and psychological harm.

# [Structure](#toc.xhtml_s34a)

In this chapter, we will discuss the following topics:

*   Principles of Deepfake Detection
    *   Identifying Fake Content
    *   Inconsistencies and Telltale Signs in Video Deepfakes
    *   Inconsistencies and Telltale in Image Deepfakes
*   Challenges in Deepfake Detection
    *   Rapid Pace of Deepfake Technology
    *   Data Availability
    *   Data Issues – Bias, Imbalance, Transparency

# [Deepfakes](#toc.xhtml_s35a)

A deepfake is a piece of manipulated or completely synthetic content like an image, a piece of audio or speech, a video that resembles an authentic media but is a manipulation of an original or completely generated by deep learning techniques.

![](images/Figure2.1.jpg)

**Figure 2.1:** Some Deepfake Images
**Image Credits:** The Digital Forensics 2023 Dataset – DF2023 [https://zenodo.org/records/7326540](https://zenodo.org/records/7326540)
(Fischinger and Boyer, 2023) (Lin, et al., 2014) Creative Commons Attribution 4.0 International

The manipulation of source media or creation of entirely new media using AI can be done by using one or more of the following techniques:

*   **Reenactment**: This means to manipulate an image, video, or audio of a person to make it appear like the person is saying or doing something other than what they are doing in the original media.
*   **Replacement**: This means to replace/change the face, or audio content of someone in the original media.
*   **Editing:** This involves manipulation like cutting parts of the media, adding effects, or manipulating the timing to change the narrative.
*   **Synthesis**: This involves the use of AI to create new media with realistic appearance with the aim of fooling or causing harm.

Deepfakes have both pros and cons. On a positive side, they can be used to enhance entertainment and creative experiences, for example, in virtual try-on of clothes, video translation of movies to any language. On the negative side, deepfakes can be misused to cause social and psychological damage. For instance, a fake image showing someone taking a bribe by switching their face on the body of someone else or a video showing someone in objectionable acts.

Deepfakes spread misinformation and mistrust, identity theft, manipulate public opinion, spoil reputations, cause psychological harm, they can be used to break into security systems of financial institutions by impersonating the voice or image of an authorized person, cyberbullying, and more. It is therefore pivotal to have robust techniques for detection and identification of such fake media.

*[Figure 2.2](#c02.xhtml_fig2_2)* shows a deepfake image of a human. Notice the incoherence in the rendering of the eyes and the inconsistent skin tones around the ears and neck.

![](images/Figure2.2.jpg)

**Figure 2.2:** Incoherent Eyes and Skin Tone in a deepfake image
**Image Credit:** OpenForensics: Multi-Face Forgery Detection and Segmentation In-The-Wild Dataset [V.1.0.0] Dataset downloaded from [https://zenodo.org/records/5528418](https://zenodo.org/records/5528418)
Creative Commons Attribution 4.0 International

Since the deepfake content spreads fast and wide through smart phones and the internet along with social media platforms such as Facebook, Instagram, TikTok and so on, its power to harm is magnified exponentially.

Following are a few reasons for having effective and robust deepfake detection techniques in place:

*   They help us combat misinformation and curb false narratives by enabling us to flag fake content thus maintaining trust in the online information. Thus, they help improve the accountability and transparency in digital media with responsible content creation.
*   They help us protect the privacy and reputation of individuals who often fall prey to crimes like revenge porn, cyber bullying, impersonation, and financial frauds.
*   These techniques can also be used to validate financial, legal, and healthcare data before using this data to base any actions upon. Thus, they help reduce fraud, other types of crimes and enforce law.
*   We have seen incidents of misuse of deepfakes to rig election results by manipulating public opinion, and effective detection methods can help prevent this.
*   The robust deepfake detection techniques can encourage innovation, originality, and creativity among individuals.

# [Identifying Fake Content](#toc.xhtml_s36a)

There are several inconsistencies that can help detect such media. Some of these include inconsistent eye blinking patterns and eye movements, inconsistent reflection of surroundings in eyes, skin texture, and nerve patterns on skin.

Deepfake generation tools often leave behind some telltale signs or fingerprints in the media they generate. Deep learning techniques can be used to train on large datasets of authentic media and deepfakes to detect the deepfakes. However, absence of sufficient data, incomplete data and noise in data makes it hard to train such models.

Despite the challenges, researchers all over the world have been trying to develop technology to detect the fake content. As a part of this, many international deepfake detection challenges have been organized by big companies like Meta, Google, and Amazon. Participants from all over the world try to develop more and more accurate techniques to detect deepfakes during these challenges.

Many large-scale datasets have been created to help researchers train and test their detection models. Some of these data sets include- the FaceForensics++ dataset (Rossler, et al., 2019) for detection of forged faces in videos. It contains 1000 authentic and 1000 fake videos, UADFV dataset (Yang, Li, and Lyu, 2019) for detection of fake faces from videos. It contains 49 authentic and 49 fake videos, Deepfake-TIMIT dataset (Korshunov and Marcel, 2018) ( Sanderson and Lovell, 2009) containing 640 deepfake videos, the Google-Jigsaw DeepFake detection dataset (Dufour, et al., 2019) with 3068 fake videos, 363 authentic videos, the Meta Deepfake detection challenge dataset (Dolhansky, Howes, Pflaum, Baram, and Ferrer, 2019) contains 5000 videos featuring two facial modification algorithms, OpenForensics Dataset (Le, Nguyen, Yamagishi, and Echizen, 2021) (Zenodo. [https://doi.org/10.5281/zenodo.5528418](https://doi.org/10.5281/zenodo.5528418)).

![](images/Figure2.3.jpg)

**Figure 2.3:** Image Credits: [https://github.com/ondyari/FaceForensics/blob/master/images/DDD_samples.gif](https://github.com/ondyari/FaceForensics/blob/master/images/DDD_samples.gif) (Rossler, et al., 2019)

*Copyright 2018 Andreas Rössler, Davide Cozzolino, Luisa Verdoliva, Christian Riess, Justus Thies, Matthias Nießner Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:*

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

**Telltale signs of a deepfake images:**

*   Deepfake images may show unnatural proportions in face or body, distortion in facial features, such as oversized or undersized features, distorted shapes, lack of symmetry in face or body. Other telltale signs include a lack of emotion or a frozen facial expression of a person in the image, unnatural hair, unusual clothing, or accessories.
*   Deepfakes may have blurred edges and pixelated areas near the regions where manipulation has been done.
*   An AI generated image may show inconsistencies in skin texture, color, and smoothness as compared to a real image.
*   Inconsistent lighting in different areas of the image. Shadows not consistent with the size and direction of the objects in the image, shadows falling in different directions, unnatural highlights, and ambient lighting not matching match the scene’s context.
*   Inaccurate or inconsistent reflections in reflective surfaces like eyes, glasses, mirrors, water, and more.
*   Inconsistencies in background or perspective of the image, such as warped textures and duplicated objects.
*   Consider if the image’s setting and context align with reality. Deepfake images may feature individuals in unlikely scenarios or environments that do not align with their usual context.
*   Inconsistencies in pixel patterns and digital fingerprints left behind by the editing software or AI based manipulation techniques.

![](images/Figure2.4.jpg)

**Figure 2.4:** Deepfake Image,
**Image Credit:** OpenForensics: Multi-Face Forgery Detection and Segmentation In-The-Wild Dataset [V.1.0.0] Dataset downloaded from [https://zenodo.org/records/5528418#.YpdlS2hBzDd](https://zenodo.org/records/5528418#.YpdlS2hBzDd)
Creative Commons Attribution 4.0 International

![](images/Figure2.5.jpg)

**Figure 2.5:** Deepfake Image,
**Image Credit:** OpenForensics: Multi-Face Forgery Detection and Segmentation In-The-Wild Dataset [V.1.0.0] Dataset downloaded from [https://zenodo.org/records/5528418#.YpdlS2hBzDd](https://zenodo.org/records/5528418#.YpdlS2hBzDd)
Creative Commons Attribution 4.0 International

**Telltale signs of a deepfake audio:**

To detect deep faked speech, we can use following telltale signs and anomalies:

*   You may find AI generated or manipulated audio to have robotic, monotone delivery with an inconsistent pace unlike normal human speech.
*   Voice characteristics such as tone, pitch, volume, rhythm, speed, and articulation may sound abnormal and unnatural. A fake speech audio may have inconsistent audio quality, with sudden shifts in clarity, volume levels, or background noise that are not typical in unedited recordings.
*   All normal authentic speech will have some background noise matching the context, an absence of background noise may indicate a fake speech. Similarly, unrealistic, or inconsistent background sounds that do not match the context of the recording also indicate a fake.
*   Presence of abrupt transitions, cuts or edits may indicate a manipulation.
*   Inconsistent accent, unusual pronunciation, strange articulation of consonants and vowels, such as exaggerated mouth movements or mispronunciations that deviate from natural speech patterns can indicate a fake audio.
*   Logical inconsistencies in the speaker’s statements, emotions, or intentions.
*   Analyze the audio file using techniques like spectrogram analysis for presence of digital artifacts, editing traces, or metadata anomalies that suggest tampering or manipulation.

**Telltale signs of a deepfake video:**

Since a video is a sequence of frames/images, the telltale signs that apply for fake images also apply to the videos. Additionally, these signs can give away a manipulated or AI generated video:

*   In manipulated deepfake videos, the start and the end of the video may show the original content of the video and hence give away the fakeness.
*   **Irregular changes in facial expressions**: Deepfake videos may show abnormal eye movements and blinking patterns, the facial muscles may move in an unnatural manner or appear frozen with a limited number of repetitive expressions, an inconsistency between facial expression and what is being said or the theme of the video also can be an indicator of the video being fake.
*   **Lip sync issues between audio and video**: A lack of synchronization between lip movements and the audio can indicate fakeness.
*   **Unnatural facial and body features and posture**: AI generated video may show unusual body postures, abnormally long limbs, or facial features like nose, ears.
*   **Inconsistent lighting and shadows**: Discrepancies between lighting angles in a video, the shadows that don’t align with the objects in the video, reflections that seem odd, changing shadows while the object stands at one location and the lighting appears fixed all can be pointing towards the video being generated by AI.
*   Reflections in the eyes of people in the video can help you determine fakeness of the video. A missing or irregular reflection is a telltale sign.
*   Distortions or irregularities in background, a background mismatched with the context of the video or rest of the contents in the video can indicate a fake video.
*   Blurred or distorted edges around faces, objects, or backgrounds.
*   Complex or fast paced scenes in manipulated videos can show visual artifacts, glitches or pixelation.
*   In some fake videos, the objects which should be three dimensional as per the surroundings show a lack of depth and anomalous spatial relationships.

As common users of the social media, we can look out for following clues to try to identify if the media we are viewing or listening to is fake:

Most often the manipulated media concentrate the manipulations around the facial region. With a careful visual inspection of the face and its surrounding region, we may be able to detect manipulated media.

*   Such manipulation may be in the form of extra smoothening of the region or the region being extra wrinkly as compared to other parts of the face. This is usually done to hide the graft regions where the face has been swapped.
*   You can look for inconsistency in the skin features in different regions of the face or between the skin around the face and other parts of the body.
*   Inspect the area around eyes, do you see the normal reflection in the eyes, do you see the shadows as they would appear in a natural scene.
*   If the picture or video contains someone wearing glasses, do the glasses show normal reflection, is there any glare, do the reflections and the glare change with movement of the person.
*   Look at minute features like eyelashes, facial hair do they look natural. Look for asymmetries in eyebrows, eyelashes, or other minute details.
*   Look out for a mismatch in earrings.

The detection methods for deepfakes are still being researched and developed, especially because the technology for creation and disbursement of deepfakes is advancing at an exponential rate. Researchers are trying hard to catch up with this pace.

To effectively detect deepfakes, we need a strong technical expertise of - the way AI creation techniques work, advanced algorithms for discriminating fake from authentic media, compute power and memory resources.

Some of the principles used to build tools for deepfake detection are as follows:

*   Looking for digital watermarks. Some deepfake generation tools add their identification to the generated media in the form of digital watermarks. These watermarks make it easy to spot fakes.
*   Looking for visual irregularities and inconsistencies. This includes inconsistencies in facial features of persons in an image or video, irregular lighting, or shadows. For instance, a lack of temporal coherence in how pixels change across video frames reveals a manipulation. Inconsistency between movement of objects and their shadows, irregular lighting in different areas of the frame may reveal a fake.
*   Looking for unnatural, disconnected movements, and gestures in frames of a video.
*   Audio and spectrogram analysis can be used to detect a manipulation of audio inside a video. A lack of synchronization between spoken words and lip movements also may hint towards a fake.
*   Analyzing the behavior of users who share the fake content, the sharing timelines, platforms used, groups posted in, social networks of the user who interact with such content can also reveal fake content.
*   Collaboration among AI experts, researchers, developers, forensic analysts, videographers, law enforcement bodies worldwide can help with sharing of data, technology and legal regulations to build robust deepfake detection systems.
*   Physiological analysis of subtle features like that of facial blood flow patterns due to heartbeat in an authentic and fake media.
*   Using common sense and general knowledge and cross checking with other sources can also help you identify a video as fake. For example, if a celebrity is known for adhering to certain moral or ethical standards, and you see them in a viral porn video, you might question the authenticity of the content. It is best to cross check with news or other sources to confirm that they might just have been deepfaked.
*   Use of blockchain technology for content verification to track its origin and history can make it easier to trace fakes.
*   Continuous training of powerful deep learning models on many authentic and fake media datasets to keep deepfake detection technology ahead of the generation technology.

# [General Architecture of a Deepfake Detection System](#toc.xhtml_s37a)

Deep learning based deepfake detection systems generally have the following steps:

1.  **Training Data**: These systems need a massive dataset of real and deepfake videos/images. This dataset allows the system to learn the subtle differences between authentic and manipulated content.
2.  **Feature Extraction**: Architectures like the Convolutional Neural Networks (CNNs) extract features from the videos/images, focusing on aspects like facial features, blinking patterns, skin texture, and lighting inconsistencies.
3.  **Classification**: Based on the extracted features, the model classifies the content as real or deepfake. This classification can involve assigning a probability score indicating the likelihood of manipulation.

As the deepfake generation techniques evolve fast, the detection techniques also need to adapt and stay ahead of the game. As we saw, deepfake generation techniques often introduce inconsistencies in their products, the detection systems need to be trained to capture these mistakes. The modern deepfake generation techniques are very robust and can generate almost non-distinguishable content, so the detection techniques need to go beyond visual analysis and perform deeper analysis of the content to detect fake images and videos.

Thus, deepfake detection is an evolving field, as the generation technology changes and the new types of deepfakes emerge, the detection technology evolves as well.

# [Challenges in Deepfake Detection](#toc.xhtml_s38a)

To build an automated software to identify a deepfake media is a challenging task. In this section, we will see the reasons that make it so.

Machine learning based deepfake detection models are binary classifiers that classify a media as either fake or authentic. To train such models, large amounts of data in all modalities (video, image, audio), of both classes (fake and authentic), is required.

As the deepfake generation technology has become easily accessible, the proliferation of fake media has become global, and it is ever increasing. This has made it very difficult to create balanced datasets for training of detection models. The datasets that have been created, often suffer from quality related issues.

Earlier detection models based on traditional machine learning models like k-nearest neighbors, support vector machines, relied on handcrafted features of the media. That is, the human experts were required to extract the distinguishing features between an authentic and fake media and then these were represented to the machine learning models for detection. This was an error prone and slow process; the accuracy and the generalization of such models was very poor.

Approaches that use deep learning (Passos, et al., 2024) for detection of fake media have been comparatively more successful. There is an important limitation to these methods that the methods for detection of fakes in one modality do not easily work with fakes in other data modality. That is, the detection model which works well for detecting fake images, does not work so well for videos. Another problem with such models is a lack of standardization for the validation of these models.

Some detection methods are based on the principle of exploiting the weakness of the generation methods. This implies that some generation methods fail to recreate the uniformity of fine facial features, such as facial hair, wrinkles while doing a face swap. Such models often use smoothening in the areas of the image where the generated face is grafted on the body of another person to hide the inconsistencies.

However, there has been unforeseen improvement in the generative models for creation of deepfakes. Generative Adversarial Networks (GANs) can produce fake images that are almost non-distinguishable from the authentic ones. Hopefully, detection models using GANs can help us recognize the fakes by analyzing the pixel level information of the images.

Common methods for detection of deepfake images and videos involve the use of Conventional Neural Networks (CNN) and Region Convolutional Neural Networks (RCNN). While CNNs use the spatial information in an image and in the individual frames of a video to detect manipulations or AI generated images, RCNNs combine the idea of using temporal information (borrowed from Recurrent Neural Networks) and the idea of spatial information (from CNN) to detect fake videos.

Some tools for deepfake detection are listed as follows:

*   **Sensity AI**: Sensity AI can detect deepfake images with a high accuracy.
*   **Truepic:** Truepic can detect deepfake photos and videos. It can identify manipulation, verify authenticity, perform forensic analysis and real-time verification of the images.
*   **D-ID**: D-ID is a tool for face anonymization. That is, it prevents face recognition systems from identifying a person in photos to protect privacy of the persons. It is robust to adversarial attacks.
*   **DeepSecure.AI**: The DeepSecure.AI performs a semantic analysis of videos for detecting fake videos.
*   **Deeptrace**: Deeptrace uses a combination of audio, visual and text analysis to identify deepfake video content.
*   **Cogito**: Cogito performs a behavioral analysis for real-time detection of deepfakes.
*   **Veracity.ai**: This tool can be used to detect deepfakes in audio, video, and images. It can be applied to live streaming videos as well.
*   **FaceForensics++:** It is a program for detection of forged faces.

Researchers and experts all over the world are trying to develop effective methods for detection of deepfake media. However, they encounter several challenges (Nguyen, et al., 2022) in implementation of robust and efficient deepfake detection methods:

*   The deep learning models to detect deepfakes are classification models that learn a separating boundary between the authentic and fake media. These models need a large amount of data both in terms of authentic and fake media to train well. However, as of now there are very few benchmark datasets for validation of such models. Most of the detection models are trained on fragmented datasets. There is a need for building and continuously updating large benchmark datasets that can be used to train detection models.
*   Separate datasets for validation and testing of such detection models are also required to prevent the detection models from overfitting and give them enough generalizability to detect the deepfakes of other kinds than their training data. Generalization challenges also arise due to variations in lighting, background, facial expressions, and other factors.
*   The detection methods we have at present are limited by specific distribution of data, specific compression ratio which makes them lag the deepfake generation technology. Whatever data that is available for training of the deepfake detection models, is biased or imbalanced. The training data may have a higher proportion of certain types of deepfakes. To create a labeled dataset by manual labeling of deepfake and real videos is time-consuming, error prone and subjective. The task of handcrafting features to identify a deepfake requires expertise and time. The imbalance of classes is a big challenge with the training datasets. For a single, authentic media there can be hundreds of fakes.
*   At present, the deepfake detection methods rely on exploiting the weakness of deepfake generation techniques like the telltale signs seen in an earlier section. However, very clever and adversarial techniques for creation of deepfakes may not leave any such telltale signs. This means that the detection methods usually use handcrafted features based on inconsistencies and artifacts caused by the generation methods. However, the deepfake generation methods are improving fast and they now use explicit mechanisms to clear any artifacts or inconsistencies that may have occurred in the generated media. Using adversarial approaches, the algorithms for creation of deepfakes may also try to actively fool a deepfake detector, for example, with perturbation attacks (Nguyen, et al., 2022).
*   Many deepfake detection methods are based on short range features like presence of artifacts in one frame of a video or in a small portion of the image, it may help to build more powerful detection methods that can analyze the complete video or media to detect manipulation or fakeness.
*   The deepfake generation technology is more advanced at present and evolving continuously as compared to the detection technology. New methods creating more and more realistic deepfakes are being developed continuously, this makes the problem of deepfake detection a moving target and hence even more difficult to achieve. This is further complicated because many features like dynamic lighting, multiple camera angles are now used in authentic media as well which makes it more difficult to distinguish between deepfakes and the authentic media.
*   Advanced postprocessing techniques used by deepfake generation methods to improve realism of deepfakes can make detection of deepfakes even more difficult.
*   Presence of a wide variety of techniques for generation of deepfakes mandates an understanding of all of them and the methods to identify deepfakes produced by these varied techniques.
*   It is even more difficult to perform deepfake detection in real-time on live-streaming content because of a lack of powerful and robust algorithms which can handle streaming data.
*   Researchers working on deepfake detection research and development often collaborate in small groups located in different parts of the world. They share their work periodically through conferences, seminars, or journal publications. A wider collaboration, sharing of ideas and dataset among global teams might be a better approach in building systems for detection of deepfakes. Teams working on development often use separate evaluation metrics and there is a lack of uniformity in the performance evaluation techniques. There is a lack of standardization in benchmarks and evaluation metrics for detection methods.
*   Implementation and deployment of deepfake detection models requires huge amounts of compute power, datasets, technical expertise for building complex deep neural network architectures which is not available widely.
*   Training of detection models requires large amounts of training data, this raises the ethical concerns related to consent, privacy, and freedom of expression of the persons whose images, video or audio might occur in the training data. There are concerns regarding misuse of detection technologies as well.
*   The academic community still lacks a deep understanding of deepfake detection research and often lacks the necessary infrastructure for implementation.
*   At present, there is still a need for more awareness and discretion among the public towards the extensive presence of deepfakes on social media.

# [Conclusion](#toc.xhtml_s39a)

In this chapter, we got familiar with different inconsistencies which can be used for detection of deepfake media. We learned the principles used by the detection methods and saw many challenges that make deepfake detection a difficult task.

To address these challenges effectively, and to develop effective and robust deepfake detection methods, there is a need for interdisciplinary efforts from researchers across multiple fields of expertise such as computer vision, machine learning, cybersecurity, and ethics.

In the next chapter, we will cover in detail different ethical issues associated with creation, use and detection of deepfakes.

# [CHAPTER 3](#toc.xhtml_c03)

# [Ethical Considerations with the Use of Deepfakes](#toc.xhtml_c03)

# [Introduction](#toc.xhtml_s40a)

In this chapter, we will learn about the ethical concerns raised by the prevalent use of deepfake technology. Because the use of deepfakes has enormous potential to spread misinformation and manipulate public opinion, it can totally erode the trust in all kinds of media, and information sources. The distinction between reality and fabrication can be completely lost. There are serious concerns about violation of privacy, threatening personal and institutional security, and loss of autonomy.

# [Structure](#toc.xhtml_s41a)

In this chapter, we will discuss the following topics:

*   Deleterious Effects of Deepfake Technology

    *   Consent and Privacy Violations
    *   Financial Frauds and Security Breaches
    *   Reputation Loss and Psychological Harm
    *   Precautions to Safeguard Ourselves

    Societal Harm Caused by Deepfakes

    *   Misinformation and False Narratives
    *   Erosion of Trust
    *   Undermining Law and Justice System
    *   Threat to Democracy and National Security
    *   Perpetuation of Bias
*   Attempts at Regulation of Deepfakes

# [Understanding Deepfakes](#toc.xhtml_s42a)

A deepfake is a piece of manipulated or completely synthetic content like an image, a piece of audio or speech, a video that resembles an authentic media but is a manipulation of an original or completely generated by deep learning techniques. A deepfake may show an event that never happened, it may depict a real person doing something they never did thus creating false information. A deepfake may show an honest and popular political candidate saying something anti-national or pro-terrorism just a day before the elections. It may show a nice girl who refused someone’s sexual advances indulging in pornography.

As the deep learning techniques like generative adversarial networks for creation of deepfakes and digital impersonation keep getting better, the deepfakes are becoming more and more realistic and indistinguishable from the real media. Easy and wide availability of tools and techniques for deepfake creation has put this technology into hands of all kinds of users with all kinds of intentions. Deepfakes can be created with the consent of the actors involved in the deepfake media, however, they are mostly created and shared without such consent.

Artificial Intelligence techniques are being used both constructively and destructively as per the intention of the users. While AI is used for creation of deepfakes, it is also used to build AI tools to detect deepfakes and solutions to prevent fraud with deepfakes. The researchers, companies and governments across the world must work collaboratively to exchange knowledge, data, and expertise to combat the negative use of deepfake technology.

Positive use of the deepfake technology can enhance education, art, entertainment, and creative experiences, for example, creating immersive entertainment and shopping experiences. With deepfake technology, educators can create more appealing modes of transferring knowledge, for example, videos, audio, educational films, and so on. This technology can also be used in the art and entertainment industry, to create satirical or parody videos of popular movies or persons. A useful application of deepfake technology is for voice cloning to help the patients of ALS. Using deepfake audio, the voice of such people can be recreated in future when the patients completely lose their voice due to the progression of the disease. Deepfake technology can help build more personalized and immersive video games based on virtual reality. Another positive application of deepfake technology can be in improving human-computer interactions and video conferencing.

The negative use of deepfake technology can be disastrous. Deepfakes can be misused to cause social and psychological damage. They can be used to distort reality by spreading misinformation. Since the deepfake content spreads fast and wide through smart phones and the internet along with social media platforms like Facebook, Instagram, TikTok, and more, its power to harm is magnified exponentially. Through the social media platforms, the deepfakes can quickly reach millions or billions of viewers globally. Platforms like Instagram, Snapchat, and TikTok provide users with easy options to edit faces with filters, and other video editing tools which encourages manipulation of the authentic media. Besides online circulation, the deepfake content can also be shared through traditional media like TV, newspapers, and magazines.

This massive spread of false information through online or offline media is exacerbated because we as the audience don’t pay attention to the facts we already know, or to the credibility of the information newly presented or to the source of information and we keep forwarding the social media posts, especially the negative, sensational, and controversial posts including the hoaxes, blindly. In addition to human users contributing to the circulation of deepfakes online, the social media sites like Facebook, X are infested with automated bots that generate and share fake content. Our cognitive biases for negative content, sensational information, confirmatory biases all help the deepfake content to spread wider.

According to the Identity Fraud Report 2023 by sumsub ([https://sumsub.com/](https://sumsub.com/), 2024), the deepfake attacks have increased by 17.6 % in Spain, 13.3 % in the United Kingdom and 12.1 % in Germany with a total increase of around 780% in the region as compared to the previous year 2022\. In the Asia-Pacific region too, there has been a significant increase of 1530% in the use of deepfakes led by countries like Japan and Vietnam. In the Middle East and Africa, the deepfake use increased by 450% with UAE leading the charts at 36.1 %, South Africa at 19.7%, Saudi Arabia and Nigeria at 11.5%. In Latin America, Brazil reported an increase of 49.6% in the use of deepfakes, followed by Argentina at 19.7%, Colombia at 13.7%. In the United States and Canada, the USA reported a whopping increase of 79.2% in the use of deepfakes for committing fraud in 2023 followed by Canada at 20.8 %.

According to the same report, the most affected sectors are cryptocurrency and fintech. This is because of the nature of these domains - they involve wealth, are digitized and the regulatory frameworks around these sectors are not as robust.

Thus, deepfakes can cause loss of trust, damage reputations and cause psychological harm, they can be used to perpetrate identity theft and privacy violations, manipulate public opinion, break into security systems of financial institutions by impersonating the voice or image of an authorized person. Miscreants can use deepfakes for cyberbullying. There is a risk that deepfakes can be used to undermine democratic processes and national security measures. Thus, there are huge costs that we may have to pay as individuals, as a society, as a country for the misuse of deepfake technology.

As deepfakes seamlessly blend with the authentic information, they have the power to humiliate, defame, instigate, influence, solicit, command, exploit, and sabotage.

![](images/Figure3.1.jpg)

**Figure 3.1:** Percentage growth in use of deepfakes worldwide from the year 2022 to the year 2023.
**Data Source:** Identity Theft Report 2023, sumsub (Identity Fraud Report 2023, 2023)

# [Deleterious Effects of Deepfake Technology](#toc.xhtml_s43a)

Next, we will see the deleterious effects of deepfake technology in depth.

# [Identity Theft of the Individuals](#toc.xhtml_s44a)

Deepfake technology poses serious risks of identity theft and causing harm based there on. Over the last few years, the way we work, shop, entertain ourselves, and network have increasingly moved to an online mode and in this online world, we identify each other by our names, photos, videos, or audio. This means a lot of data about humans and our behavior is available online to train deepfake generation models. It is easy to digitally impersonate anyone for whom enough photos, voice clips are available. Impersonation or identity theft has following risks associated with it:

*   With a deepfake video or audio, miscreants can impersonate as anyone in the world and use this to commit financial crimes like tricking someone into sending money. Extortion and financial fraud are very serious misuse of the deepfake technology. The use of deepfakes to steal identity without the consent leads to violation of the consent and privacy rights of the victims besides causing harm.

    As the users of financial and banking services, we must be extremely careful about calls asking for money. If the caller seems to be your loved one or someone you would trust, you need to first ask them some personal questions to verify their identity, try to delay your response to them and in the meanwhile try calling their numbers. They will not receive your call if they are using a spoofed number, you can also call other common friends to verify if there is a real need. You should also use your common sense and judgement to weigh the legitimacy of the call (Khatsenkova, 2023).

*   Deepfakes can also be used to break into the security systems like the face recognition or voice recognition systems by impersonating someone’s face or voice.

    According to the Identity Fraud Report 2023 published by sumsub ([https://sumsub.com/](https://sumsub.com/), 2024), an identity verification platform that verifies users, businesses and transactions, there was 10 times increase in the number of deepfakes detected worldwide in 2023 as compared to in 2022.

    Audio deepfakes are being used to scam people to penetrate accounts increasingly. A journalist from Vice (Vice Journal, 2024) published on the website of this journal how he broke into his bank account with his own AI-generated voice (Cox, Vice, 2023). Since the banks in US and Europe use voice ID of the users to enable them to log into their bank accounts, the journalist used free voice creation AI service to generate his own voice and used it to log into his account. For this, he called the bank’s automated service line, and instead of speaking he played the audio file from his laptop which contained his AI-cloned voice. With this cloned voice, he could log into his account thus subverting the bank’s identity verification system.

    ![](images/Figure3.2.jpg)

    **Figure 3.2:** Deepfake Audio Breaches a Bank’s Voice-Based Authentication System
    **Source:** [https://www.vice.com/en/article/dy7axa/how-i-broke-into-a-bank-account-with-an-ai-generated-voice](https://www.vice.com/en/article/dy7axa/how-i-broke-into-a-bank-account-with-an-ai-generated-voice), accessed 18.4.2024, 16.32 PM (Indian Standard Time)

    Many online users have used AI tools to create voice clones of people without their consent. They just need to access a few clips of the person’s actual voice to train the AI model to clone this voice and make it say anything. People like journalists, actors, social activists, vloggers, influencers whose voice clips are easy to find online are easy victims for audio cloning deepfakes.

    There have been the incidents of creation of audio deepfakes featuring celebrities like Emma Watson reading Adolf Hitler’s Mein Kampf (Cox, 2023), and the video game voice actors being doxed. Many voice actors were the targets of audio deep fakes when their sound clips were posted on social media. In the clips they were heard speaking their home addresses, using controversial, racially insensitive, and sexually abusive language. This leads to a loss of reputation, psychological harm due to social shaming of the victims.

*   Deepfake media can be used to gain trust of the audience and make them reveal sensitive personal information like business secrets, nude pictures, and so on. This information can be used to intimidate, blackmail, or bully them. Or by impersonating someone known and trusted friend, a miscreant can commit crimes like kidnappings.
*   Deepfake can be used for creating revenge porn or celebrity porn to perpetrate sextortion. It can also be used to create embarrassing videos or audio of someone. This can damage the reputation of the people who are impersonated in such deepfake media. For example, a deepfake video of the US President Joe Biden appeared on TikTok, in which while speaking about inflation, the president started singing the “Baby Shark” song (Goldin, 2022). There have been reported incidents of someone creating porn videos of a girl by scraping her photos from her Instagram and Facebook accounts (Dodge and Johnstone, 2018). Most victims of deepfake porn videos are women and girls.
*   Identity theft can cause severe psychological harm and trauma to persons who fall victims to deepfakes without their consent. The victims lose their freedom of thought and action because they are shown to do or say what they have never done or said. For example, the victims of deepfake porn suffer severe humiliation, fear, psychological damage, and social trauma. This can even extend to destruction of businesses, relationships, careers, and families.
*   Not just deepfake porn, but non-sexual deepfakes representing someone indulging in illegal, embarrassing actions or expressions can also cause harm and loss. For example, a deepfake video showing a CEO of a company revealing business secrets to the business rivals, an honest politician taking bribes from anti-national elements. Even if the fakeness of the media is established later, the damage suffered by the victim is lasting and has deleterious effects on their wellbeing.

![](images/Figure3.3.jpg)

**Figure 3.3:** A deepfake audio featured actor Emma Watson reading Aldolf Hitler’s Mein Kampf
**Source:** [https://www.euronews.com/next/2023/03/25/audio-deepfake-scams-criminals-are-using-ai-to-sound-like-family-and-people-are-falling-fo](https://www.euronews.com/next/2023/03/25/audio-deepfake-scams-criminals-are-using-ai-to-sound-like-family-and-people-are-falling-fo)

*[Figure 3.4](#c03.xhtml_fig3_4)* shows the report of how audio deepfakes were used to dox and harass video game voice actors. The deepfake audio was used to make the actors speak out their addresses and other objectionable things.

![](images/Figure3.4.jpg)

**Figure 3.4:** Audio Deepfakes used to dox voice actors as an act of retaliation
**Source:** [https://www.vice.com/en/article/93axnd/voice-actors-doxed-with-ai-voices-on-twitter](https://www.vice.com/en/article/93axnd/voice-actors-doxed-with-ai-voices-on-twitter)

There are some precautions we can exercise to safeguard ourselves and our loved ones against such impersonation with deepfake technology. We must remember that once you put a picture of yourself online, it gets out there in the world and stays there indefinitely. Even if you delete it later, it might already have been copied or downloaded by someone, somewhere in the world. It reaches the hands of all kinds of people with good and bad intentions. We must avoid sharing personal or intimate pictures of ourselves and our loved ones online through any media.

As informed users of digital and social media, we must pay attention to telltale signs in manipulated or fabricated deepfake media and refrain from sharing such media. This will hold in check the cascading shares and viral circulation of such false information which may cause pain or harm to someone. Such media should also be reported to the social media platform for appropriate action.

![](images/Figure3.5.jpg)

**Figure 3.5:** A deepfake of Elon Musk speaking about a cryptocurrency scam
**Source:** X/Twitter, [https://twitter.com/sensityai/status/1318565385449373697?s=20&t=n0UCLDvPx0HqODbc2xi98Q](https://twitter.com/sensityai/status/1318565385449373697?s=20&t=n0UCLDvPx0HqODbc2xi98Q), Accessed 19-04-2024

**Societal Harm caused by deepfakes:**

Deepfake technology can harm individuals as seen in the preceding instances. It can also harm societies, families, countries, institutions, and businesses (Chesney and Citron, 2019) in several ways, including:

*   Spread of false information to manipulate public opinion for personal gains or to create tensions in the society is a big threat due to the deepfake technology. Miscreants can use deepfakes to manipulate public opinion just like advertisers use influential actors and sportsmen to persuade people into buying specific products and services. For example, a fake of a popular actor can be used to promote some malicious agenda or a substandard product.
*   People will lose trust in all societal institutions. Information from government officials, judiciary, media agencies, schools and universities, businesses, religious organizations will all be suspected to be fake. With deepfakes becoming as prevalent and as realistic as the authentic media, people will start suspecting all the information from all sources. It means, if there is an authentic video of a corrupt politician dealing with traitors of the country, people may ignore it considering it a deepfake, on the other hand, if there is a deepfake video of an honest security personnel revealing secret documents to the enemy country, people may believe it to be truth and that officer may be persecuted. This means that people will lose trust in all media of information from all sources.
*   Loss of trust in journalism and all communication media is another threat caused by deepfake content. Journalists will find it difficult to trust any evidence in the form of a video, audio, or photo for an event, this may result in them not reporting the events or delayed reporting. News organizations and media centers may be reluctant to run news stories in the face of prevalent deepfake media which can report false news. On the other hand, deepfakes can lead to a plethora of deepfake news being shown by media and news agencies. Deepfakes have the risk of being used for political, emotional, or financial micro-targeting that allows the creators of deepfakes to send personalized deepfakes to the individual users that may resonate with them more.
*   Deepfakes can be used to undermine the law and justice system. A murder culprit can produce a fake alibi video of himself being at another location during the time of murder. Law breakers and miscreants can use deepfakes to escape punishments. Manipulated court evidence can be used to prove an innocent person as guilty and free a criminal. The false proofs in the form of deepfake audio, video, images can undermine justice and legal systems world over. For example, in a divorce case, a spouse can produce fake evidence of the infidelity of the other, in case of child custody, someone could prove the other parent as not worthy of child custody by showing a false proof of their bad conduct.
*   Democracies will be undermined. Miscreants can use deepfakes to malign the character of political candidates and manipulate voters with provocative content featuring sensitive people and content. Deepfakes can be used to manipulate the legitimate campaigns or political parties or to create a totally false and apparently anti-social campaign for a political party.
*   Deepfakes can be used for causing conflict in the society and destabilizing it. Our societies are heterogeneous with multiple communities, religions, and races. Miscreants can use deepfakes to cause conflict and provoke violence among sections of the society. For example, a video showing a religious leader condemning the leader of another religion can incite communal tension and violence. Similarly, the fake media can be used to incite racial hatred and violence as well.
*   Deepfakes can be used to undermine national security. Enemies can make and share deepfakes featuring security forces of a country killing their own people, thus causing an outrage, mistrust, and hatred towards their own security forces among the citizens. This is disastrous because the trust of the countrymen is a great source of motivation for the security forces and an absence of this trust can cause them to lose hope and influence the outcomes of a physical war or indirect infiltrations. Not only this, but deep fakes can also be used to mislead security forces during a war by manipulating their maps, or other vital information. Similar attacks can be carried out on security and intelligence agencies as well to disrupt their operations and to mislead them.
*   Harming diplomatic relations among nations. Similarly, deepfakes can also be used to disrupt diplomatic relations between countries or to incite wars. For example, a recording of a state head planning to attack a neighboring state can cause diplomatic relations between the states to sour.
*   Deepfakes can also be used for causing panic and fear among the society. For example, fake video messages featuring the state head announcing statewide emergency or a false bomb alarm in a locality.
*   Deepfakes can be used to manipulate people into taking decisions which they would not otherwise take, thus taking away their freedom to make choices.
*   Deepfakes may perpetuate bias and stereotypes in society. For example, a deepfake generation tool may generate videos featuring people of color as criminals, or people of a specific gender as indulging in porn activities. This is usually because the training data for these generation algorithms is biased.
*   It is very difficult to track the creators of the deepfake content, this makes it even easier for people to create and share harmful, fabricated content.

![](images/Figure3.6.jpg)

**Figure 3.6:** A deepfake used to impersonate a CEO’s voice to demand an amount of $243,000
**Source:** [https://www.wsj.com/articles/fraudsters-use-ai-to-mimic-ceos-voice-in-unusual-cybercrime-case-11567157402](https://www.wsj.com/articles/fraudsters-use-ai-to-mimic-ceos-voice-in-unusual-cybercrime-case-11567157402), Accessed 19.4.2024

Thus, with the prevalence of deepfake media, there will be an increasing loss of trust in all important pillars of a good society – journalism, democracy, justice system, national security, international relations, and so on.

We as consumers of information share the responsibility to be careful and discern the truthfulness of the content we consume as far as we can. We should try to establish the authenticity of the information, try to investigate our own cognitive biases before believing any information shared to us and before sharing it to others.

There is an urgent need for regulatory frameworks for use of deepfake technology at all levels of use.

# [Attempts at Regulation of Deepfakes Across the World](#toc.xhtml_s45a)

As of 2024, we still do not have strong regulations about the use of AI technology in general and about the use of deepfake technology in particular.

At the global level, there is no single, comprehensive regulation about creation or use of deepfakes. Accepted norm is to abide by the existing laws of the land around issues like privacy violations and defamation for the public. The industry uses its own regulations.

The reasons that prevent establishment of the regulations are primarily these:

*   The deepfake technology is a dual use technology, while it allows freedom of expression to the citizens, it has immense potential to cause harm.
*   It is difficult to detect deepfakes and the malicious intent behind them.
*   The deepfake creation technology evolves at an alarming pace, making it difficult to establish stable regulations around their creation and use.
*   Sometimes the technology enthusiasts resist the regulations making the establishment and enforcement of regulations harder.

Let us see a few examples of attempts at creating regulatory frameworks for deepfakes:

*   On 16 April 2024, the Ministry of Justice, government of the United Kingdom, created a new law under which making of sexually explicit deepfakes will be treated as legal offense and will be punishable under the law with prosecution and fines. In the year 2023, their government has already criminalized the sharing of deepfake intimate images. The new law is an amendment to the Criminal Justice Bill making it a criminal offense to take or create intimate images or videos of someone without consent, with the intent to harm, humiliate or cause distress, or for sexual gratification.
*   In November 2022, the European Union enacted the Digital Services Act that increases platform monitoring for disinformation, including deepfakes. The Code of Practice on Disinformation (June 2022) requires the social media companies to remove deepfakes. The fines are payable for non-compliance.

    The European Union’s regulatory landscape includes constitutional norms, regulations, and directives around use of AI, data protection, copyrights, e-commerce directive, digital services act, audio-visual media directive, code of practice on disinformation, action plan on disinformation, and Democracy action plan. Their policy for regulation of deepfakes and reducing the harms caused by it identifies five important dimensions involved in deepfake – the technology (AI techniques and the persons that produce and provide this technology), the creators and users of deepfakes, the sharers of deepfakes (persons and the platforms used for sharing), the target (the victim of the deepfake), the audience (everyone who views/hears the deepfake). For each of these five dimensions, they have formulated rules to regulate and mitigate harm.

*   In January 2023, China established provisions in the Cyberspace Administration of China (CAC). According to it, the creators of deepfakes must label their content as synthetic and prohibit its use for malicious purposes. In 2019, China has already introduced laws that made it necessary for individuals and organizations to disclose their use of deepfake technology with a disclaimer that the content has been generated using AI. Under the Cybersecurity Act of China, the users are required to register on social media platforms using identifiable information, the platforms need to have channels to record user complaints, audio and visual service providers need to issue industry standards and guidelines and have a credit system, government departments regularly inspect the platform to regulate online video and audio for compliance with service agreements.
*   In January 2023, California in the United States passed laws for deepfake pornography (California’s AB 602) and political manipulation (California’s AB 730). California and Texas passed laws in 2019 making it illegal to distribute manipulated content featuring political candidates within some period before an election. In 2020, a New York law was passed to introduce the right of private action against pornographic deepfakes.
*   India is also in the process of creating regulations for social media platforms which requires them to take strict actions against deepfakes.

![](images/Figure3.7.jpg)

**Figure 3.7:** Government of UK makes creation of deepfake porn a legally punishable offense
**Source:** [https://www.gov.uk/government/news/government-cracks-down-on-deepfakes-creation](https://www.gov.uk/government/news/government-cracks-down-on-deepfakes-creation)

# [Conclusion](#toc.xhtml_s46a)

In this chapter, we saw how the misuse of deepfake technology impacts the individuals, the institutions, businesses, and the societies. The societal impact of deepfakes have wide and deep consequences.

Though there are no strict rules and regulations that govern the deepfake technology for its creation and sharing. The countries across the world have started working on formulating rules to mitigate the harm caused by deepfakes. Still, the legal landscape for the victims of deepfake attacks is unclear and difficult because of various factors involved in deepfake life cycle. There is also conflicting issue of the right to expression of the creators. Most of the time, the creators of deepfakes are anonymous, making it difficult to track them.

As users of the digital media, we must responsibly use AI technology and use our discretion before believing and sharing anything we see or hear online or in traditional media. AI technology providers must assume responsibility for safeguarding safe and legal use of their technologies. Policy makers must formulate wholesome policies considering all the players and aspects involved in creation and circulation of deep fakes.

In the next chapter, we will cover the details of how to set up your computer for running Python code to work with deepfakes.

# [References](#toc.xhtml_s47a)

*   Sanderson, C., & Lovell, B. C. (2009). Multi-Region Probabilistic Histograms for Robust and Scalable Identity Inference. Lecture Notes in Computer Science (LNCS), Vol. 5558., 199-208.
*   Chesney, B., & Citron, D. (2019). Deep Fakes: A Looming Challenge for Privacy, Democracy and National Security. California Law Review, 1753-1820.
*   Cox, J. (2023, 2 23). Retrieved from Vice: [https://www.vice.com/en/article/dy7axa/how-i-broke-into-a-bank-account-with-an-ai-generated-voice](https://www.vice.com/en/article/dy7axa/how-i-broke-into-a-bank-account-with-an-ai-generated-voice)
*   Cox, J. (2023, 1 30). Vice Article. Retrieved from Vice: [https://www.vice.com/en/article/dy7mww/ai-voice-firm-4chan-celebrity-voices-emma-watson-joe-rogan-elevenlabs](https://www.vice.com/en/article/dy7mww/ai-voice-firm-4chan-celebrity-voices-emma-watson-joe-rogan-elevenlabs)
*   Dodge, A., & Johnstone, E. (2018, 4 25). [http://withoutmyconsent.org/blog](http://withoutmyconsent.org/blog). Retrieved from [http://withoutmyconsent.org](http://withoutmyconsent.org): [https://withoutmyconsent.org/perch/resources/2018-04-25deepfakedomesticviolenceadvisory.pdf](https://withoutmyconsent.org/perch/resources/2018-04-25deepfakedomesticviolenceadvisory.pdf)
*   Dolhansky, B., Howes, R., Pflaum, B., Baram, N., & Ferrer, C. C. (2019). The Deepfake Detection Challenge (DFDC) Preview Dataset. arXiv:1910.08854v2.
*   Dufour, N., Gully, A., Karlsson, P., Vorbyov, A. V., Leung, T., Childs, J., & Bregler, C. (2019). Deepfakes detection dataset by google & jigsaw. Google and Jigsaw.
*   Fischinger, D., & Boyer, M. (2023). DF2023: The digital forensics 2023 dataset for image forgery detection. IMVIP - 25th Irish Machine Vision and Image Processing conference.
*   Goldin, M. (2022, October 19). [https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873](https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873). Retrieved from apsnews.com: [https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873](https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873)
*   Gong, L. Y., & Li, J. X. (2024). A Contemporary Survey on Deepfake Detection: Datasets, Algorithms, and Challenges.
*   Handbook of Digital Face Manipulation and Detection. (2022). Springer Link.
*   [https://sumsub.com/](https://sumsub.com/). (2024, 4 18). Retrieved from [https://sumsub.com/](https://sumsub.com/): [https://sumsub.com/](https://sumsub.com/)
*   Identity Fraud Report 2023. (2023). Retrieved from sumsub: [https://sumsub.com/guides-reports/identity-fraud-report-2023/](https://sumsub.com/guides-reports/identity-fraud-report-2023/)
*   Khatsenkova, S. (2023, 3 25). Retrieved from Euornews: https://www.euronews.com/next/2023/03/25/audio-deepfake-scams-criminals-are-using-ai-to-sound-like-family-and-people-are-falling-fo#:~:text=The%20call%20you%20received%20was,it’s%20very%20much%20a%20reality.&text=This%20new%20technology%20is%20called,%22%
*   Kingma, D. P., & Welling, M. (2019). An Introduction to. arXiv.org.
*   Korshunov, P., & Marcel, S. (2018). DeepFakes: a New Threat to Face Recognition? Assessment and Detection. arXiv:1812.08685.
*   Le, T.-N., Nguyen, H. H., Yamagishi, J., & Echizen, I. (2021). OpenForensics: Large-Scale Challenging Dataset for Multi-Face Forgery Detection and Segmentation In-The-Wild. International Conference on Computer Vision (ICCV2021).
*   Lin, T.-Y., Maire, M., Belongie, S., Hays, J., Perona, P., Ramanan, D., … Zitnick, L. (2014). Microsoft coco: Common objects in context. In ECCV. European Conference on Computer Vision.
*   Michelucci, U. (2022). An Introduction to Autoencoders. arXiv.org.
*   Nguyen, T. T., Nguyen, Q. V., Nguyen, D. T., Nguyen, D. T., Huynh-The, T., Nahavandi, S., … Pham, Q.-V. (2022). Deep learning for deepfakes creation and detection: A survey. Computer Vision and Image Understanding.
*   Passos, L. A., Jodas, D., Costa, K. A., Souza Junior, L. A., Rodrigues, G., Ser, J. D., … Paulo, J. (2024). A Review of Deep Learning-based Approaches for Deepfake Content Detection. arXiv:2202.06095v3 [cs.CV] 15 Feb 2024.
*   Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). Faceforensics++: Learning to detect manipulated facial images. The IEEE/CVF international conference on computer vision. (pp. 1-11). IEEE.
*   Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., … Polosukhin, I. (n.d.). Attention Is All You Need. arxiv.org.
*   Vice Journal. (2024, 4 18). Retrieved from vice: [www.vice.com](http://www.vice.com)
*   Yang, X., Li, Y., & Lyu, S. (2019). Exposing deep fakes using inconsistent head poses. ICASSP 2019-2019 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP). (pp. 8261-8265). IEEE.

# [CHAPTER 4](#toc.xhtml_c04)

# [Setting Up your Machine for Deepfake Detection using Python](#toc.xhtml_c04)

# [Introduction](#toc.xhtml_s48a)

In this chapter, we will learn the procedure to set up your computer to run the Python code for the detection of deepfake content. We will discuss the system requirements for this task, why Python is an important tool, the necessary Python libraries, and how to install them.

# [Structure](#toc.xhtml_s49a)

In this chapter, we will discuss the following topics:

*   System Requirements
*   Native Python
*   Anaconda Python and Jupyter Notebook
*   Installing Python
*   Python Package Managers
*   Python Virtual Environments
*   Libraries for Deep Learning
*   Installing Libraries

# [Deepfake Detection](#toc.xhtml_s50a)

With the use of deep learning techniques, it has been possible to precisely imitate the real images, videos and audio and create fake media. Just like deep learning is used to create fake content, it is also used to detect fake content.

The first deep learning application named FakeApp was created by a user of the Reddit platform. FakeApp used the deep learning architecture known as encoder-decoder pair. In this architecture, the encoder learns the latent features of input images (images of human faces in the case of FakeApp), and the decoder learns to reconstruct the input image from the latent features learned by the encoder. It is possible to use this encoder-decoder architecture to swap faces between two images of a human face using an architecture consisting of a couple of encoder-decoder pairs. In this architecture, if we train each pair of encoder-decoders on a different set of images of human faces (of two different people), then the encoder’s parameters are shared between two pairs of networks (effectively both pairs have the same encoder). This allows the common encoder to learn similarities between two sets of input images.

# [Python for Deepfake Detection](#toc.xhtml_s51a)

Python is the most suitable programming tool for machine learning and deep learning tasks. This is the reason Python is most suited to build deepfake detection tools using deep learning algorithms. The reasons for the huge popularity that Python enjoys are as follows:

*   Python has a rich and extensive ecosystem of libraries that provide a ton of built-in functionalities. Python has libraries for scientific computing, number crunching, and data analysis including libraries like NumPy, SciPy, Statsmodels, and Pandas. Besides these, there are specialized libraries for machine learning and deep learning algorithms – sklearn, PyTorch, and TensorFlow.

    Python also has excellent plotting libraries like matplotlib, seaborn, plotly, bokeh, and more. Then there are libraries for computer vision and image processing like OpenCV, scikit-image, PIL, and more. It is very easy to build a user interface for your Python applications using libraries like Streamlit, Flask, Gradio, and more. Python has libraries for data access and collection, web scraping such as, BeautifulSoup, Scrapy, and more.

    The availability of a strong set of libraries enables users across the world to code and build their apps using Python. The number of libraries and their functionality is growing every day making Python a powerful, evolving, and interesting tool for building your applications.

*   A strong community of developers and users is another great feature of Python. This means that you will find lots of resources and help online in case you get stuck in your work or to help you get started.
*   Python has a simple syntax, almost resembling the natural English language. This makes the code easy to read and understand. Readable code is easy to share, modify and maintain.
*   Python has a modular, object-oriented design which makes it easy to build large, complex applications, for example, deep fake detection applications using Python.
*   Python code written on any platform can be run without major changes on any platform. For example, code written for Windows can run on a Linux or Mac machine easily.
*   Python is open-source and free. You don’t have to buy licenses or pay subscription fees of any kind to use Python or its libraries.

Though Python is an excellent choice for building deep learning applications, Python is an interpreted language. This means that a Python application is generally slower to run as compared to an application written in a compiled programming language like C or C++. Since these languages don’t offer as much support in terms of libraries, community or resources, they are tougher to work with, especially for non-expert programmers.

For this book, we will use Python 3 as the programming language for building deepfake detection tools using deep learning algorithms. Python 3 is the current version of Python. An older version of Python is Python 2.x which reached its end of life in January 2020\. There are some differences in Python 2.x and Python 3.x syntax. It is highly recommended to install and work with Python 3.

# [System Requirements for Running Python](#toc.xhtml_s52a)

Python is lightweight and has minimum hardware requirements as follows:

*   In Operating Systems, Python 3 works on Windows 7 or later, macOS X10.11 or higher, and most Linux distributions.
*   In processors, Python works on any x86-64-bit processor with Intel or AMD architecture.
*   Python 3 works with 4GB, however, for any meaningful data science and machine learning-related projects, a minimum of 8GB of RAM is recommended. While working with deep learning projects for deepfake detection which require training of massive datasets of images, video, or audio, you would need as much RAM as you can procure, and your system can support.
*   Basic Python 3 installation requires 5GB of hard disk space, you will need more space for additional libraries, datasets, project files, and more.
*   For deep learning projects such as deep-fake detection projects, acceleration provided by Graphical Processing Units (GPUs) is highly recommended. It speeds up the training by factors of 10x or even more depending on the model, dataset, and hardware. You can use the local GPU (or multiple local GPUs for parallel training), or you can use GPUs provided by cloud platforms like Google Colab, Amazon SageMaker, Microsoft Azure, and more. These cloud providers charge some fee for giving you access to GPUs through the internet.

# [Installing Python](#toc.xhtml_s53a)

You can install a Python interpreter in two ways:

1.  As a native Python installation from **[www.python.org](http://www.python.org)**
2.  As Anaconda Python distribution from **[www.anaconda.com](http://www.anaconda.com)**

The native Python installation does not include a lot of libraries that are usually used for specialized tasks like data analysis, plotting, and machine learning. You will have to separately install these libraries based on your task. This installation is done with the help of a special utility called **pip** – python package manager, which is pre-bundled with native Python installation.

The Anaconda Python installation comes pre-bundled with several libraries required for tasks like data analysis, plotting, machine learning, and more. You can install additional libraries on your Anaconda Python as well using the **conda** package manager or the **pip** package manager.

Let us see the installation procedure in detail.

# [Installing Standard/Native Python](#toc.xhtml_s54a)

Python can be used on many operating systems including Windows, Linux/Unix, macOS, AIX, IBM i, iOS, iPADOS, OS/390, z/OS, RISC OS, Solaris, UEFI Environment, VMS, HP-UX. You can download the version of Python suitable for your operating system and the platform from **[www.python.org/downloads](http://www.python.org/downloads)**.

# [Installing for Windows](#toc.xhtml_s55a)

As you can see in *[Figure 4.1](#c04.xhtml_fig4_1),* the latest version of Python available for Windows OS is Python 3.12.3 which was released on 10^(th) October 2023 and the Python 3.13 is in pre-release status and will be released on 1^(st) October 2024\. You can download the latest release or choose a specific release version from those listed on this page.

When you download the Python release from **[www.python.org](http://www.python.org)**, you get the core Python language interpreter and will need to use the **pip** package manager to install additional libraries. Python has over 350000 additional packages. This Python installation is lightweight and offers you the flexibility to choose the specific libraries you wish to use depending on the programming task, including general-purpose programming, web development, scripting, automation, and more.

When downloading for Windows OS, you can download an installer executable (.exe) file appropriate for your system architecture (32-bit or 64-bit). Once the installer downloads completely, run it. Now, the installer guides you through the process of installation- it shows you the default installation directory and allows you to perform a custom installation.

With custom initialization, you can choose an alternative directory location on your computer to install Python, and can choose which optional features of Python you wish to install. These optional features include - documentation files, pip package manager, tcl/tk (tkinter), IDLE development environment), Python test suite of the standard library test suite, and global py launcher. During this installation, you also get advanced options like - adding Python to your system’s PATH, and whether to install Python for your user account for all the users on the machine. It is highly recommended to check the box for **`“Add Python 3.x to PATH”`** during installation, this adds the Python to your system’s PATH variable and makes it easily discoverable when running Python from the command prompt.

After selecting your chosen options or using the default options, you can click **`Install`** to begin the installation. The installation may take a few minutes as during the installation, the installer copies all required files to your computer.

Once the installation is complete, you can verify it by opening a new command prompt and typing the following command and pressing *Enter*:

`python --version`

The output of the preceding command should display the version of Python you have just installed.

For Windows OS users, you also have an option to install Python from the Microsoft Store.

![](images/Figure4.1.jpg)

**Figure 4.1:** Downloading native Python from [www.python.org](http://www.python.org)

# [Installing Python on Linux/Unix](#toc.xhtml_s56a)

Most Linux/Unix distributions come pre-bundled with Python installation. However, you can install a different version of Python if you wish. You can check the version of the installed Python using the following command at the Linux/Unix command shell:

`python --version`

To install a different version of Python on Linux/Unix, you can:

1.  Use the package manager specific to your Linux distribution to install Python3\.

    You can use package managers like **`sudo apt-get install python3`** (for Debian/Ubuntu Linux) and **`sudo dnf install python3`** (for Fedora) to install Python.

    This command will ask for your Linux system password, enter the password and then it downloads and installs the required version of Python from the repositories. This is the recommended approach to install Python as it is easy, clean, and straightforward.

2.  Or you can download the suitable Linux release of Python source in the form of a tar file from **[www.python.org/downloads](http://www.python.org/downloads)**. This process is a bit complex and takes some time. Though it gives you more control over the installation process. The steps involved are:

    1.  Download the source code from the website in the form of a tar file (refer to *[Figure 4.2](#c04.xhtml_fig4_2)*).
    2.  Install the dependencies for the build process depending on your system.
    3.  Extract the source code contents of the tar file.
    4.  Run scripts to configure the build processes, specifying the options like installation prefixes.
    5.  Run commands to build and install Python on your machine.

    You can easily manage multiple versions of Python on a Linux machine if you have projects requiring different versions of Python.

    ![](images/Figure4.2.jpg)

    **Figure 4.2:** Downloading Python Source Tar from [www.python.org/downloads](http://www.python.org/downloads) for Linux/Unix

3.  Or if you are an expert Python user, you can compile Python from source.

    In this case, you will need to clone the source from the official Python Git repository: **[https://github.com/python/cpython](https://github.com/python/cpython)** to your local directory. Next, configure your local directory and use make, make test and sudo make install commands to install Python. This is the most difficult option to install Python.

# [Installing on macOS](#toc.xhtml_s57a)

Your macOS computer has Python already installed on it, however, it may not be the latest version, or you may want to work with a different version of Python. The installation of Python on macOS can be done by following these steps:

1.  Go to the appropriate downloads page (for macOS) of the Python website - **[https://www.python.org/downloads/macos/](https://www.python.org/downloads/macos/)** and download the required macOS installer (.pkg file). The downloaded file will usually be in the Downloads folder.
2.  Run the installer by double-clicking it and follow the instructions. Agree to the software license agreement, accept the default installation directory, or set the directory for installation. You may need to enter your administrator password during this installation process. During installation, you can enter the required options though it is recommended to keep the default options. Click on next till the installation is complete.
3.  Once the installation is complete, a new folder (Python 3.12.3) will appear on your desktop. You can open this folder and see various files like Integrated Development and Learning Environment (IDLE), License.rtf, Python Launcher, and more in this folder. IDLE is an IDE and a development environment that is bundled with Python. You can also verify your installation by opening a new Terminal and typing in the following command:

    `python3 -–version`

When you press *Enter* after the preceding command, you should see the version of Python you just installed.

![](images/Figure4.3.jpg)

**Figure 4.3:** macOS Python Releases at [www.python.org/downloads/macos](http://www.python.org/downloads/macos)

# [Creating a Virtual Environment in Standard Python](#toc.xhtml_s58a)

In Python, a virtual environment is a self-contained directory containing the following files:

*   A particular version of the Python Interpreter
*   Specific versions of libraries/packages installed in the site directory
*   Binary fines required to support a particular project

A virtual environment is created on top of an existing Python installation known as a base environment. The packages installed in a virtual environment are isolated from contents in other virtual environments and of the base environment. Once you create a virtual environment and activate it, the packages you install using **pip** will be installed into this virtual environment.

The directory containing a virtual environment is conventionally named either **`venv`** or **`.venv`** in the project directory. You can also have a container directory which contains many virtual environments. Such a container directory is known as **`.virtualenvs`**. Virtual environments are not checked into the source control software systems like Git. Refer to this link for detailed documentation about venv: **[https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html).**

Creating a separate virtual environment under your system-wide Python installation has the following advantages:

*   Virtual environments isolate the dependencies of your projects from one another and the system-wide installation. This prevents conflicts between different versions of the same libraries that may be required by different projects you are working on. For example, if you are working on two Python projects, one requiring NumPy 1.22 and the other requiring NumPy 1.16 then keeping both versions of NumPy in the same directory under system-wide installation will cause conflicts and may lead to failures. To prevent this, we create two separate virtual environments, one for each project. Now, you can install the required versions of libraries suitable to each project in its own virtual environment without conflicting with other projects or with system-wide libraries.
*   Having a separate virtual environment makes your projects more portable. You can create a requirements.txt file listing all the dependencies (libraries along with version numbers). When you share your projects with others, they can easily set up the same environment by activating your virtual environment and installing the listed dependencies from the requirements.txt file.

**Creating a virtual environment using the “venv” command**

In standard Python installation, you can create a virtual environment using the venv module. You will need to run the following command at the command prompt (if you have already installed native Python):

`python -m venv /path_of_the_new_virtualenvironment`

The preceding command creates the target directory (including parent directories specified in the **`path_of_the_new_virtualenvironment`** parameter), and it adds a **`pyvenv.cfg`** file in it and a **`home`** key that points to the Python installation from which this command was run. Usually, the name of the target directory is**`.venv`**. The preceding command also creates a **`bin`** (Linux) or **`Scripts`** (Windows) subdirectory containing a copy or symbolic link of Python binaries, it also creates **`lib/PythonX.Y/site-packages`** (POSIX) or **`lib\site-packages`** (Windows) subdirectory.

A virtual environment can be activated by using a script in its binary directory, this prepends the directory of the virtual environment to your PATH variable.

You can activate a virtual environment using the following command in Windows:

From cmd.exe:

`C:\> <venv>\Scripts\activate.bat`

From PowerShell:

`PS C:\> <venv>\Scripts\Activate.ps1`

# [Installing Anaconda Python](#toc.xhtml_s59a)

Anaconda Distribution is a Python/R data science distribution that includes 250+ packages for data processing, data science, scientific programming, data visualization, predictive analytics, and machine learning. These include popular packages like – numpy, scipy, Numba, pandas, Dask, matplotlib, Bokeh, HoloViews, sklearn, TensorFlow, H2O, and Theano. This means when you install the Anaconda distribution of Python on your computer, these packages usually used for data science and machine learning projects are automatically installed on your computer.

Anaconda also includes IDEs like Jupyter Notebook, JupyterLab, Spyder and R Studio (because Anaconda also supports R Programming language). This makes Anaconda a great platform for working with data science and machine learning projects.

Anaconda distribution includes a package and environment manager called **conda**. With **conda,** it is easy to install, manage and update packages in Anaconda. **Conda** handles package dependencies and avoids conflicts. Conda allows you to create virtual environments for different projects.

You can install the Anaconda distribution of Python from **[www.anaconda.com/downloads](http://www.anaconda.com/downloads)**. Anaconda distribution of Python is available for all prominent operating systems and hardware architectures.

Once it is installed, you can open the Anaconda Navigator, which is a GUI for you to launch the tools that have been installed as a part of your Anaconda installation. These tools include – Jupyter Notebook, R Studio, Spyder, and more.

Jupyter Notebook is an open-source web-based interface for interactive data exploration and visualization. It is accessible through a browser. A Jupyter Notebook is divided into cells (modular design) – code cells and text cells. You can write code in a code cell, execute it, and see the output directly below the code cell. Text cells can be used for writing mark-up content. Thus, you can combine code, rich text, and visualizations in a single notebook. These are excellent for iteratively developing code (prototyping), exploring data, and creating reports that include explanations alongside code.

Jupyter Notebooks are a great tool to collaborate and share your code with others too. Google Colab **([https://colab.research.google.com/](https://colab.research.google.com/)**) offers an online Jupyter Notebook application.

Spyder is a powerful desktop Python IDE for scientific computing with the features of advanced editing, interactive execution, debugging, code completion, syntax highlighting, variable inspection, and introspection. It is more suitable for long-term development projects.

Thus, while standard/native Python installations give you the basic Python interpreter and the standard Python library (core library), needing you to install project or task-specific libraries separately, the Anaconda distribution of Python gives you the Python interpreter, the standard library and the Python libraries and packages commonly used in data science and machine learning projects. This makes it a specialized environment to do your ML and data science projects.

Anaconda is available for download to individual users (Free Individual Edition) as well as to enterprise customers (Commercial Edition). For our purpose, we will use only the individual (and free) edition of Anaconda. You can see the detailed documentation about installing Anaconda here: **[https://docs.anaconda.com/free/anaconda/install/index.html](https://docs.anaconda.com/free/anaconda/install/index.html)**

As a part of Anaconda Distribution, you get access to the Anaconda Public Repository containing 8000+ open-source data science and machine learning packages that you can install using conda or Anaconda Navigator**.**

As said, the Anaconda distribution of Python includes hundreds of packages so this is resource heavy. In case you do not want these many packages, you can install Miniconda (**[https://docs.anaconda.com/free/miniconda/](https://docs.anaconda.com/free/miniconda/)**), which is a minimal version of Anaconda that includes conda, its dependencies, the Python interpreter and a small number of required packages (around 70). While Anaconda Distribution needs around 5GB of disk space (250+ packages), Miniconda needs around 500MB (<70 packages).

# [Installing Anaconda for Windows](#toc.xhtml_s60a)

To install individual Anaconda Python distributions on your Windows PC, visit the Anaconda download page: **[https://www.anaconda.com/download](https://www.anaconda.com/download)**. You will see the details of the distribution and a registration form asking for your email address, you can skip this registration. Now you will be brought to the **[https://www.anaconda.com/download/success](https://www.anaconda.com/download/success)** page. On this page, you will see a green download button that allows you to directly download the most recent version of the installer for your specific machine. In addition to this, you will also see a list of installers for different Operating Systems. You can download the installer that matches your system’s architecture. The version of Python that is available with the current Anaconda installer is Python 3.11. (We saw that **[www.python.org/downloads](http://www.python.org/downloads)** already provides a higher version - Python 3.12.3)

![](images/Figure4.4.jpg)

**Figure 4.4:** Anaconda Download Page

The name of the installer is usually Anaconda3-version-Windows-x86_64.exe. It is around 500MB in size. Once the installer downloads completely, click it to launch the installation wizard. Windows may ask permission to make changes to your device. Click **`“Yes”`** to proceed. Now, the installer will ask you about the settings for your Anaconda Installation. Read the options and information on the installer screens and choose your responses. The following are the important choices:

Click **`“Next”`** on the welcome screen of the wizard, read the license agreement, and click **`“I Agree”.`**

The wizard asks for your choice to install for just the current user account **`(“Just Me”)`** or all users on the computer, choose **`“Just Me”`**, and click **`“Next”`**. It is recommended to install Anaconda for only the current user, it does not require administrator permissions. You may install Anaconda for all users (system-wide), you will need administrator permissions for this, and this type of installation requires more resources on your machine.

Wizard shows you the default directory path in which the Anaconda3 will be installed, it is recommended to keep the default path. However, if you wish to change the default path for any reason, you can customize it on this screen. The directory path must not contain spaces or Unicode characters. Then, click **`“Next”`**.

You will see a check box for the option **`“Add Anaconda to PATH”`** on the installation screen, UNCHECK this checkbox. It is not recommended to add Anaconda to your PATH environment variable as it can interfere with other software on your machine. On the same installer screen, you will see a checkbox **`“Register Anaconda3 as my default Python”`**, it is checked by default, leave it checked. Click **`“Next”`**.

Installer will offer to install optional software like **`“PyCharm”`**, choose the option if you wish but it is not required for our purposes. Then click **`“Next”`**.

Click **`“Finish”`** to begin the installation. Installation may take 20 to 40 minutes to complete. Once installed, Anaconda may occupy a minimum of 5GB hard disk space on your Windows machine. With additional packages and virtual environments, this requirement will increase.

When the installation is completed, you will see a Thank you screen.

To verify your installation, click the Start menu and browse through the list of installed apps or programs, you should see **`Anaconda3`** in the list. Click it to see the list of apps installed under Anaconda3.

![](images/Figure4.5.jpg)

**Figure 4.5:** Anaconda3 and the Tools Contained in it listed in Installed Apps in Windows 11 PC

You can also search for **`“Anaconda Navigator`**” in the taskbar search. You can also search for **`“Anaconda Prompt”`**, and click it, this will open a new command prompt. You can run one of the following commands in this Anaconda Prompt to verify that your installation was successful:

`conda list`

The preceding command should display a list of packages installed in your active environment and their versions.

`anaconda-navigator`

The preceding command should open the Anaconda Navigator.

Anaconda Navigator is a desktop graphical user interface included in Anaconda distribution. It is available for all Operating Systems. Anaconda Navigator allows you to launch applications, and manage conda packages, environments, and channels. It allows you to search for packages on Anaconda.org or in your local Anaconda repository. The Home page of Navigator displays the available applications.

![](images/Figure4.6.jpg)

**Figure 4.6:** Anaconda Navigator Home

# [Installing Anaconda for Linux/Unix](#toc.xhtml_s61a)

The first step is to download the Anaconda installer for Linux from [www.anaconda.com/downloads/success](http://www.anaconda.com/downloads/success). Choose the installer suitable for your Linux flavor and system architecture. You can download the installer by using the following command at the Linux command prompt:

`Replace <INSTALLER_VERSION> with the version of the installer file you want to download`

`# For example, https://repo.anaconda.com/archive/Anaconda3-2023.09-0-Linux-x86_64.sh`

`# All installers can be found at repo.anaconda.com/archive/`

`curl -O https://repo.anaconda.com/archive/Anaconda3-<INSTALLER_VERSION>-Linux-x86_64.sh`

Visit this link for the details of the command to be used for different Linux flavors:

[https://docs.anaconda.com/free/anaconda/install/linux/](https://docs.anaconda.com/free/anaconda/install/linux/)

Once downloaded, you can run the installer using the following command:

`# Include the bash command even if you aren’t using the Bash shell`

`# Replace ~/Downloads with the path to the installer file, if necessary`

`# Replace <INSTALLER_VERSION> with the version of the installer file`

`# For example, Anaconda3-2023.09-0-Linux-x86_64.sh`

`bash ~/Downloads/Anaconda3-<INSTALLER_VERSION>-Linux-x86_64.sh`

The installer will ask you to review the license agreement, press *Enter* to review it, press and hold *Enter* key to scroll to the end of the agreement, and enter **yes** to agree to the license agreement. Then you will see the default installation directory for Anaconda, you can accept it or change it. Installation continues thereafter, it takes 20 to 30 minutes to complete. You will be asked if you want to initialize Anaconda Distribution by running conda init, it is recommended to enter **`yes`** for it.

`# Replace <PATH_TO_CONDA> with the path to your conda install`

`source <PATH_TO_CONDA>/bin/activate`

`conda init`

Once the installation is complete, you will see a **`“Thank you for installing Anaconda3”`** screen.

After this, you should close and reopen your terminal window for the installation to take effect.

To verify your installation, you can open Anaconda Navigator by running the following command:

`anaconda-navigator`

Or

`conda-list`

The preceding command should display the list of packages and their versions installed in your currently active environment.

# [Installing Anaconda for macOS](#toc.xhtml_s62a)

As for other operating systems, the first step is to download the appropriate installer from **[www.anaconda.com/downloads/success](http://www.anaconda.com/downloads/success)** page. Once the installer is completely downloaded, double-click it and click **Continue** to launch the installer. Answer the questions about Introduction, Read Me, and License in the installer screens.

When prompted, choose **`Install for me only`**, you can go with the default installation directory or enter a custom path for installation by choosing **`Install on a specific disk`**. Please refer to this for detailed guidance on installation on macOS: **[https://docs.anaconda.com/free/anaconda/install/mac-os/](https://docs.anaconda.com/free/anaconda/install/mac-os/)**

![](images/Figure4.7.jpg)

**Figure 4.7:** Installing Anaconda Distribution on macOS

Then click **`Install`**, when installation is complete, click **`Continue`**. You will see a **`Thank you for installing Anaconda Distribution`** screen finally.

To verify your installation, click **`Launchpad`** and select **`Anaconda Navigator`**, this should open Anaconda Navigator if you have successfully installed Anaconda. You can also open Navigator from Spotlight Search by pressing the *Cmd+Space* keys.

You can also verify your installation from the Terminal by using the following commands:

`conda-list`

The preceding command should display a list of packages and their version numbers installed in your active Anaconda environment. Or, you can use the command:

`anaconda-navigator`

This command should open Anaconda Navigator in a successful installation.

To update your **`conda`** package manager to the latest version in your base environment, you can use this command in Anaconda Prompt in Windows or a Terminal in Linux or macOS:

`conda update -n base conda`

To update Anaconda to the latest version in your base environment, you can use the following command in your Anaconda Prompt in Windows or a Terminal in Linux or macOS:

`conda update -n base anaconda`

To install a specific version of Anaconda in your base environment, use the following command in your Anaconda Prompt in Windows or a Terminal in Linux or macOS:

`conda install -n base anaconda=<VERSION_NUMBER>`

If the version of conda you are updating requires a new version of Python as a dependency, **`conda`** will update the Python package in your base environment (along with any other dependency packages).

# [Creating a Virtual Environment in Anaconda](#toc.xhtml_s63a)

You can use the conda package and environment manager to create, export, list, remove and update environments in Anaconda Distribution. You can share an environment file with others.

See this documentation for details: **[https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).**

**To create an environment from Anaconda Prompt you can use the following steps:**

1.  Create a new environment using the following command:

    `conda create --name <myenv>`

    Where `<my-env>` is the name of the new environment you wish to create (substitute the name of your environment for **`<myenv>`**.

2.  Enter *y* to proceed:

    `proceed ([y]/n)?`

    Entering `y` creates a new environment called **`myenv`** in the directory **`/envs/`**. No packages are installed in this environment.

3.  To create an environment with a specific version of Python, use the following command:

    `conda create -n myenv python=3.9`

4.  To create an environment with a specific package, use the following command:

    `conda create -n myenv scipy`

The preceding command creates a new environment called **`myenv`** and installs the package **`scipy`** in it.

You can also achieve this by using the following sequence of commands:

`conda create -n myenv python`

`conda install -n myenv scipy`

This first creates a new environment called **`myenv`** with Python and then installs **`scipy`** in it.

You can specify the version of a package to be installed as follows:

`conda create -n myenv python`

`conda install -n myenv scipy=0.17.3`

You can create an environment with a specific Python version and multiple packages as follows:

`conda create -n myenv python=3.9 scipy=0.17.3 matplotlib pandas`

It is recommended to install all the programs in the new environment at the same time.

To activate an environment named **`myenv`**, you can use the following command:

`conda activate myenv`

To see the list of packages installed in your currently active environment, use the following command:

`conda list`

To see the list of packages installed in an existing but not active environment named **`myenv`**, use the following command:

`conda list -n myenv`

To see whether a specific package (for example, **`scipy`**) is installed in a specific environment (such as, **`myenv`**), you can use the following command:

`conda list -n myenv scipy`

You can also use Python package manager pip in your Anaconda Environments. First, you will need to install pip in your environment, activate the environment, and then use pip.

`conda install -n myenv pip`

`conda activate myenv`

`pip <pip_subcommand>`

You should avoid using **`conda`** and pip together. Use **`conda`** to install as many packages as possible, use pip only if necessary. Instead of modifying an environment, create a new one instead of running **`conda`** after pip.

To deactivate a currently active environment, you can use the following command:

`conda deactivate`

To remove an environment, you can use the following command:

`conda env remove --name myenv`

Or use the following command:

`conda remove --name myenv --all`

To see the list of all available environments use the following command:

`conda info –envs`

Or

`conda env list`

**To create an environment from an environment.yml file:**

You can also create a new environment in Anaconda by using an **`environment.yml`** file. **`environment.yml`** file is a YAML formatted file used to define dependencies for a specific Python environment (just like the **`requirements.txt`** file). It specifies the packages, their version numbers, and channels (repositories) from where the packages can be installed.

The first line in the **`environment.yml`** file specifies the name of the new environment to be created.

The channels section of the **`environment.yml`** file specifies the Anaconda channels or repositories from where **`conda`** will search for packages. By default, **`conda`** searches through the Anaconda official channels though you can specify additional channels.

The dependencies section of the **`environment.yml`** file defines the list of packages and their version numbers that must be installed in the environment. If you do not specify the version numbers of packages, the latest available versions will be installed automatically. Otherwise, the specified versions will be installed.

You must use proper indentation in an **`environment.yml`** file, and separate the elements within lists (channels, dependencies) with a new line and a hyphen.

**An example** **`environment.yml`** **file:**

`name: myenv`

`channels:`

`- conda-forge`

`dependencies:`

`- python=3.8`

`- numpy=1.23.4`

`- pandas=1.4.1`

`- matplotlib`

For the code in this book, we are using Anaconda Distribution of Python.

# [Deep Learning Libraries](#toc.xhtml_s64a)

Implementation of deep fake detection algorithms often involves tasks like - data preprocessing, exploratory data analysis and visualization, deep learning algorithms like convolutional neural networks or their variants, and generative adversarial networks or their variants.

Python has a vast collection of packages and libraries to enable you to perform tasks related to scientific computing (NumPy, SciPy, SymPy, Statsmodels), data analysis and data science (NumPy, Pandas, Dask), data visualization (Matplotlib, Seaborn, Bokeh, Plotly, Mayavi, NetworkX, Altair), machine learning (sklearn, Pandas, NumPy, SciPy, Streamlit, Gradio), deep learning (TensorFlow, PyTorch, Keras, Caffe, MXNet, Chainer, Streamlit, Gradio), and web development (Django, Flask, Requests, BeautifulSoup). Python also has powerful computer vision libraries (OpenCV, scikit-image) and the libraries for working with the audio data (Librosa, PyAudio).

Now that we have installed Python on our machine, let us see how to install the important libraries required to perform the tasks involved in deep fake detection:

# [NumPy (Numerical Python)](#toc.xhtml_s65a)

NumPy (**[https://numpy.org/](https://numpy.org/)**) is the fundamental Python package for scientific and numerical computing. The basic data structure provided by NumPy is a multidimensional array object (ndarray or n-dimensional array). It also offers several objects derived from ndarray, including masked arrays and matrices. Besides the objects, NumPy provides routines for vectorized mathematical and logical operations, and for shape manipulation, sorting, and selecting operations on arrays. You can also perform discrete Fourier transforms, basic linear algebra, statistical operations, and random number simulation using NumPy. NumPy supports almost all hardware and software platforms and can be used on GPUs and distributed systems. NumPy’s core is written in optimized C-code. Therefore, NumPy operations are fast (being compiled instead of interpreted), yet NumPy is easy to use due to the C-core being wrapped in the easy Python code.

The latest version of NumPy as of 5^(th) May 2024 is NumPy 1.26.0. If you have Anaconda Distribution of Python installed, you will already have NumPy, and several other packages required for data science and machine learning-related tasks already installed on your machine. However, to install NumPy for your native Python installation or to install a specific version of NumPy under Anaconda, the procedure is as follows:

1.  **Installing using pip ([https://numpy.org/install/](https://numpy.org/install/))**

    You can use the pip package manager to install NumPy by running the following line at your Python prompt in the command window or the Anaconda prompt:

    `pip install numpy`

    The preceding **`pip`** command installs the latest version of NumPy. To install a specific version, use the syntax:

    `pip install numpy==<version_number>`

    Example, to install version 1.23.4, use the following command:

    `pip install numpy==1.23.4`

2.  **Installing using conda for your Anaconda Distribution**

    `conda install numpy`

    or

    `conda install numpy==1.23.4`

    You can search for available versions of a package using **`pip search <package_name>`**. For example, pip search numpy would display all available NumPy versions on PyPI.

    Once a package is installed, you can start using it after importing it into your current workspace using the **`import`** statement like this:

    `import numpy`

    After import, you can check the version of **`numpy`** installed on your machine with the following code:

    `numpy.__version__`

# [Pandas](#toc.xhtml_s66a)

Pandas is a powerful tool for real-world data analysis and manipulation in Python. It provides a fast, flexible, and expressive data structure called **`DataFrame`** to work with relational or labeled data stored in a tabular form (csv, xml, other spreadsheets, databases). Pandas also supports time series data with its extensive toolset for working with dates, times, and time-indexed data. In addition to numerical data, with Pandas, you can also work with text data and perform text pre-processing and analysis.

You can easily explore, clean, and process your data with Pandas. It also supports integration with other file formats and data sources like excel, sql, json, parquet, and more, with build-in functions like **`read_csv, read_json, read_sql`** to read data from these file formats into a data frame objects and functions like **`to_csv, to_json, to_sql`** to store the contents of a data frame object into these file formats. You can easily create new columns from existing columns or add new rows and columns to an existing DataFrame object. It is also very easy to combine data from multiple dataframes into a single dataframe.

Pandas allows you to easily select specific rows and/or columns of a data frame either unconditionally or based on a specific condition. You can specify row and column names or integer indexes/column numbers to slice a portion of a DataFrame.

Pandas has built-in functionality to compute statistical summary for your data in the DataFrame object, this enables easy exploratory analysis. Pandas has built-in integration with Matplotlib, and you can directly plot from a DataFrame object without explicitly importing the matplotlib library.

# [Installation](#toc.xhtml_s67a)

If you have Anaconda Distribution of Python, you will already have Pandas installed. However, you can also install pandas using pip or conda package managers as we say for NumPy:

1.  **Installing using pip ([https://pypi.org/project/pandas/](https://pypi.org/project/pandas/))**

    To install the latest version of pandas, use the following command:

    `pip install pandas`

    Or to install a specific version of pandas, use the following command:

    `pip install pandas == 2.1.2`

2.  **Installing using** **`conda`** **([https://anaconda.org/anaconda/pandas](https://anaconda.org/anaconda/pandas))**

    `conda install anaconda::pandas`

**Required Dependencies**

Pandas requires the following libraries to be already installed on your machine for it to run correctly: **`NumPy, python-datautil, pytz,`** and **`tzdata`**.

When you install Pandas using either **`pip`** or **`conda`**, the dependencies are downloaded and installed automatically.

See this official documentation page for detailed information on Pandas and its relationship with other Python libraries: **[https://pandas.pydata.org/docs/getting_started/install.html#install](https://pandas.pydata.org/docs/getting_started/install.html#install)**

# [Matplotlib](#toc.xhtml_s68a)

Matplotlib (**[https://matplotlib.org/](https://matplotlib.org/)**) is a powerful library for creating static, animated and interactive visualizations in Python. You can create publication-quality plots and interactive figures that can pan, zoom, and update. It is easy to customize the style and layout of your plots. You can export your matplotlib plots to many file formats and embed them in JupyterLab and graphical user interfaces. Many advanced visualization tools use Matplotlib at their core. Matplotlib is also pre-installed with Anaconda Distribution, however, to install it in native Python or to install a different version under Anaconda use the following:

**Installation ([https://matplotlib.org/stable/users/installing/index.html](https://matplotlib.org/stable/users/installing/index.html))**

To install matplotlib using pip, use the following command at the Python prompt:

`pip install matplotlib`

This installs the latest version of matplotlib.

To install using **`conda`**, use the following command at the Anaconda Prompt:

`conda install -c conda-forge matplotlib`

# [Scikit learn](#toc.xhtml_s69a)

**Scikit-learn** (**[https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)**) is an open-source, simple and efficient Python library for predictive data analysis. It is built on top of libraries NumPy, SciPy, and matplotlib.

Scikit-learn supports the following machine learning tasks – data preprocessing with feature extraction and normalization, classification, regression, clustering, dimensionality reduction, and model selection by allowing you to compare, validate and choose parameters and modes.

Scikit-learn provides the built-in implementation of several machine learning algorithms and models. It provides a PipeLine object to combine data transformers (preprocessors) and ML models (estimators/predictors).

**Installing scikit-learn ([https://scikit-learn.org/stable/install.html#installation-instructions](https://scikit-learn.org/stable/install.html#installation-instructions))**

Scikit-learn will be pre-installed with your Anaconda Distribution, however, to install for native Python or to install a different version of scikit-learn for Anaconda, use the following commands:

1.  Installing using **`pip`**, use the following command at your Python prompt:

    `pip install -U scikit-learn`

    Or to install a specific version of **`scikit-learn`**, use this:

    `pip install scikit-learn==1.0.1`

2.  Installing using **`conda`**, use the following command at your Anaconda Prompt:

    `conda install conda-forge scikit-learn`

After installation, you can check your installation using the following commands:

`import sklearn`

`sklearn.__version__`

# [TensorFlow](#toc.xhtml_s70a)

TensorFlow (**[https://www.tensorflow.org/](https://www.tensorflow.org/))** is a comprehensive open-source deep learning framework that enables you to build and deploy powerful deep neural network applications. It is an end-to-end platform for building deep learning applications that can run in any environment on any device, such as desktop, mobile, web, and cloud.

TensorFlow enables you to work with massive datasets and complex models on CPUs, GPUs and TPUs. It supports several programming paradigms and customization.

TensorFlow API is low-level and gives you finer control over the building blocks of your neural network. This may be a bit difficult to learn especially for beginners. For this reason, we often use Keras, a high-level neural network API as an abstraction layer on top of TensorFlow. When using Keras, it translates the high-level Keras code into the lower-level TensorFlow operations to perform the computations.

**Installing TensorFlow ([https://www.tensorflow.org/install](https://www.tensorflow.org/install))**

You can install TensorFlow on 64-bit systems having Python 3.9 or higher.

**Install using pip:**

To install TensorFlow using pip, you must have the latest version of pip installed.

If you do not have a GPU, you should install the CPU-only version of TensorFlow. The following lines of code help you upgrade pip and install the latest stable release of TensorFlow for CPU.

`pip install –upgrade pip`

`pip install tensorflow`

To verify the preceding installation, run the following at your Python prompt or in a cell inside a Jupyter Notebook:

`import tensorflow`

`print(tensorflow.__version__)`

The preceding code should display the version of TensorFlow installed on your machine.

If you do have a GPU, install TensorFlow using these commands:

`pip install –upgrade pip`

`Pip install tensorflow[and-cuda]`

Verify your installation using the following code, on your Python prompt or in a Jupyter Notebook cell:

`import tensorflow as tf`

`print(tf.config.list_physical_devices(‘GPU’))`

If your installation of TensorFlow for GPU is successful, you should see the list of GPUs as the output of the preceding code.

# [Keras](#toc.xhtml_s71a)

Keras is a high-level deep learning API to simplify the task of creating deep learning projects. It is written in Python and can be run on top of three low-level deep learning libraries: TensorFlow, PyTorch or JAX.

As Keras can work with multiple backends (TensorFlow, PyTorch, JAX), it enables you to select the backend based on your task and dataset to train your best models. Keras allows you seamless interchangeability and interoperability between the backends it supports. You can create custom layers, models, metrics, loss functions and optimizers that will work across TensorFlow, PyTorch and JAX.

The core data structures offered by Keras are Layers and Models. Your simplest Keras model is a linear stack of layers known as the Sequential Model. To build more complex deep neural models with arbitrary graphs of layers, you need to use the Keras functional API; it also allows you to create models from scratch by subclassing the Keras classes. (**[https://keras.io/getting_started/intro_to_keras_for_engineers/](https://keras.io/getting_started/intro_to_keras_for_engineers/)**)

You can also use the specialized extensions of Keras built on top of Keras 3 for the tasks of computer vision and natural language processing. These libraries are KerasCV and KerasNLP. KerasCV provides modular computer vision components for tasks like data augmentation, classification, object detection, segmentation, image generation, and more. KerasNLP is also built on Keras 3 and extends the core Keras API to support natural language processing tasks.

There are two major versions of Keras: Keras 2 and Keras 3\. While Keras 2 primarily works with the TensorFlow backend, Keras 3 fully supports TensorFlow, JAX and PyTorch. It is important to note that some code written in Keras 2 may not work in Keras 3.

# [Installing Keras 3](#toc.xhtml_s72a)

Since, Keras 3 runs on top of a backend library like TensorFlow, PyTorch or JAX, you should have a backend installed before you use Keras 3 (**[https://keras.io/getting_started/](https://keras.io/getting_started/)**).

When you install libraries like TensorFlow, it automatically installs the Keras backend, so you do not need to separately install Keras. However, if you wish to install a particular version of Keras you can use the following procedure:

**Installing Keras 3 using pip:**

You can install Keras 3 using the **`pip`** command at the Python prompt as follows:

`pip install -–upgrade keras`

Once the installation is complete, you can test it by running the following code in the Python prompt or your Jupyter Notebook:

`import keras`

`print(keras.__version__)`

The preceding code should print the version number of Keras installed on your machine.

**Installing KerasCV and KerasNLP**

Use the following **`pip`** commands at your Python prompt:

`pip install –upgrade keras-cv`

`pip install –upgrade kernas-nlp`

`pip install –upgrade keras`

**Installing using Anaconda:**

Again, you do not need to install it separately, you would already have it if you installed TensorFlow, PyTorch or JAX.

# [PyTorch](#toc.xhtml_s73a)

PyTorch (**[https://pytorch.org/](https://pytorch.org/)**) is a powerful, flexible, and efficient deep learning framework written in Python.

The core data structure offered by PyTorch is a tensor (a multidimensional array) for efficient computation. It offers a comprehensive collection of modules to help you build neural networks. PyTorch offers automatic differentiation, that is, it automatically calculates gradients for backpropagation using the loss function. It provides eager execution of computing operations on the fly. PyTorch supports distributed training on multiple GPUs or machines.

# [Installing PyTorch 2.3](#toc.xhtml_s74a)

You can install (**[https://pytorch.org/get-started/locally](https://pytorch.org/get-started/locally)**) the latest version of PyTorch on Python 3.8 and above. It works on Windows, Linux and macOS. Depending on whether you wish to use PyTorch with a CPU-only machine or have a GPU, your install command will change.

While installing PyTorch using **`pip`** or **`conda`**, it is recommended to install **`torchvision`** and **`torchaudio`** libraries in addition to the torch library. **`torchvision`** and **`t`** are useful for computer vision and audio processing tasks. PyTorch has **`numpy`** as a dependency. If your machine has an NVIDIA GPU, and you wish to use PyTorch with GPU, you need to install systemwide CUDA toolkit (**[https://developer.nvidia.com/cuda-toolkit](https://developer.nvidia.com/cuda-toolkit)**) and cuDNN (**[https://developer.nvidia.com/cudnn](https://developer.nvidia.com/cudnn)**) library for accelerating deep learning training on these GPUs.

**Installing with pip:**

Use the following **`pip`** command at your Python prompt to install PyTorch for CPU-only machines:

`pip3 install torch torchvision torchaudio`

Use the following **`pip`** command at your Python prompt to install PyTorch for a GPU machine with CUDA 11.8:

`pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118`

Use the following **`pip`** command at your Python prompt to install PyTorch for a GPU machine with CUDA 12.1:

`pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121`

**Installing with Anaconda:**

Use the following **`conda`** command at your Anaconda prompt to install PyTorch for CPU-only machines:

`conda install pytorch torchvision torchaudio cpuonly -c pytorch`

Use the following **`conda`** command at your Anaconda prompt to install PyTorch for a GPU machine with CUDA 11.8:

`conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia`

Use the following **`conda`** command at your Anaconda prompt to install PyTorch for a GPU machine with CUDA 12.1:

`conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia`

Once you have installed PyTorch, you can verify your installation by running the following code at Python prompt or in a Jupyter Notebook cell:

`import torch`

`print(torch.__version__)`

**You can check if your GPU driver and CUDA are enabled and accessible by PyTorch using the following code:**

`import torch`

`torch.cuda.is_available()`

# [OpenCV](#toc.xhtml_s75a)

OpenCV (Open-Source Computer Vision) is a powerful, open-source library for real-time computer vision tasks.

It contains an implementation of over 2500 algorithms for image and video processing tasks, including image filtering, feature extraction, image transformations and video analysis, and machine learning algorithms for tasks, such as object detection, face recognition, image classification, motion tracking, and more. OpenCV allows you to work with real-time video streams for tasks like video surveillance, anomaly detection, augmented reality, human-computer interaction systems, and so on.

OpenCV contains packages for core functionality, image processing, video analysis, camera calibration and 3D reconstruction, 2D features framework, object detection, high-level GUI, video input/output and some helper modules like GFLANN. You can check the detailed documentation here: **[https://docs.opencv.org/4.x/d1/dfb/intro.html](https://docs.opencv.org/4.x/d1/dfb/intro.html).**

In addition to Python, OpenCV supports C++, JavaScript, and Android as well (**[https://opencv.org/get-started/](https://opencv.org/get-started/)**). You can use OpenCV on Linux, Windows and macOS.

# [Installing OpenCV](#toc.xhtml_s76a)

**Installing using pip:**

To install using **`pip`**, run the following command in your Python prompt:

`pip3 install opencv-python`

To verify your installation, run the following code in your Python prompt or a Jupyter Notebook:

`import cv2 as cv`

`img = cv.imread(“cat.png”)`

`cv.imshow(“Display Window”, img)`

**`“cat.png”`** is an image file that must be present in your current directory.

**Installing using conda:**

To install **`opencv`** using **`conda`**, run any one of the following commands at your Anaconda prompt:

`conda install conda-forge::opencv`

`conda install conda-forge/label/broken::opencv`

`conda install conda-forge/label/cf201901::opencv`

`conda install conda-forge/label/cf202003::opencv`

`conda install conda-forge/label/gcc7::opencv`

# [PyAudio](#toc.xhtml_s77a)

PyAudio (**[https://people.csail.mit.edu/hubert/pyaudio/](https://people.csail.mit.edu/hubert/pyaudio/)**) is a cross-platform Python library that connects your Python code to the underlying audio hardware of your computer. It provides Python bindings for PortAudio, the cross-platform audio input-output library. PyAudio allows you to use Python code to record, play and stream audio. It supports real-time processing with low latency and supports several audio formats on Windows, Linux and macOS.

# [Installing PyAudio](#toc.xhtml_s78a)

You can install it using **`pip`** or **`conda`**. Commands differ based on your operating system, check this page for details about installation: [https://people.csail.mit.edu/hubert/pyaudio/](https://people.csail.mit.edu/hubert/pyaudio/)

The latest version works with Python 3.8 and higher.

**Installing using pip:**

Use the following **`pip`** command at your Python prompt on a Windows machine:

`Pip install pyaudio`

**Installing using conda:**

Use the following **`conda`** command at your Anaconda prompt:

`conda install anaconda::pyaudio`

# [Librosa](#toc.xhtml_s79a)

Librosa is a Python package for the analysis of music and audio. The core functionality of Librosa includes functions to load audio, compute spectrograms, and many tools for music analysis. Besides this core functionality, it also provides multiple submodules for functions like estimating tempo and detecting beat events, harmonic-percussive source separation and generic spectrogram decomposition, visualization, time-domain audio processing (pitch shifting and time stretching), and low-level feature extraction (chromagrams, Mel spectrogram, and more).

# [Installing Librosa](#toc.xhtml_s80a)

You can install Librosa using **`pip`** or **`conda`**.

**Installing using pip:**

Use the following command at your Python prompt:

`pip install librosa`

**Installing using conda:**

Use the following command at your Anaconda prompt:

`conda install -c conda-forge librosa`

# [Ffmpeg](#toc.xhtml_s81a)

If you are using Librosa on Windows OS, you need to download and install **`ffmpeg`** ([https://www.ffmpeg.org/](https://www.ffmpeg.org/)) separately. ffmpeg is an open-source project that provides functionality for audio and video conversion between formats, basic video editing, audio and video processing, streaming, muxing and demuxing for audio and video streams. You can download Ffmpeg here: **[https://www.ffmpeg.org/download.html](https://www.ffmpeg.org/download.html)**

# [Conclusion](#toc.xhtml_s82a)

In this chapter, we covered the details about how to set up your machine to run Python. We also explored Python libraries which are essential to run your data science and deep learning projects, which are required for deepfake detection.

In the next chapter, we will explore different data sets used for building deepfake detection systems. You will also learn to access and analyze these datasets and their features.

# [CHAPTER 5](#toc.xhtml_c05)

# [Deepfake Datasets](#toc.xhtml_c05)

# [Introduction](#toc.xhtml_s83a)

In this chapter, we will learn about several publicly available datasets that have been used for building deepfake detection programs. We will see how to access these data sets, how to analyze them and their distinctive features.

# [Structure](#toc.xhtml_s84a)

In this chapter, we will discuss the following topics:

*   The Threat of Deepfakes
    *   Deepfake Detection Models
*   Deepfake Detection Datasets
    *   Summary of Deepfake Datasets
*   Techniques for Data Annotation and Labeling
    *   Importance of Annotations and Labeling of Datasets
    *   Annotations and Labeling for Image and Video Datasets
    *   Annotations and Labeling for Speech and Audio Datasets
*   Ethical Consideration and Challenges in Deepfake Datasets

# [The Threat of Deepfakes](#toc.xhtml_s85a)

Deepfakes are the AI manipulated or completely AI-generated media which can be mistaken to represent the real media. Deepfake media includes images, videos, and audio. Typically, deepfakes involve replacing an original person’s image, voice, message, or action with that of someone else or something else. This manipulation poses several and a variety of threats.

Prominent threats posed by deepfakes include:

*   Spreading misinformation and misleading people
*   Causing loss of reputation and psychological damage due to identity theft
*   Financial fraud and security breaches
*   Threat to democracy, national security, and social harmony
*   Erosion of trust in institutions like media and journalism

We have seen details of the threats posed by deepfakes in *[Chapter 3, Ethical Considerations with the use of Deepfakes](#c03.xhtml)*.

# [Deepfake Detection Models](#toc.xhtml_s86a)

Deepfake detection models are artificial intelligence software that can distinguish a deepfake media from an authentic one. These models can analyze media like images, audio or video and determine whether the media has been manipulated using AI techniques.

These models are binary classifiers that use machine learning techniques to learn the distinguishing patterns (features) in the real and the deepfake media and then use the learned patterns to distinguish them. These models are trained on massive datasets comprising both authentic and deepfake media. Such datasets are known as deepfake datasets. Besides the training datasets, we also need benchmark datasets for the validation of detection models.

The deepfake detection models built using deep learning techniques have shown promising results for the task and they automatically extract the relevant features from the training data, while the traditional machine learning models require handcrafting of the features.

Deepfake detection models are critical for defending ourselves from the harm caused by prevalent deepfake techniques and manipulated content. Early detection of a deepfake media can prevent its widespread circulation and thus prevent it from causing widespread misinformation or damage. Tagging of deepfake porn as fake by a detection model can protect the social reputation of the person appearing in the video. Similarly, a robust detection model capable of correctly identifying an impersonation can prevent cybersecurity breaches and financial crimes. Such models can also restore the trust in original news and journalism. The creation and use of deepfake detection models will also discourage malicious use of deepfake technology.

Deepfake detection models being the machine learning models need to be trained on datasets containing both the authentic as well as the deepfake data points. For example, a model for detecting deepfake videos needs to be trained on both the authentic videos as well as the deepfake videos to learn the statistical nuances of each class.

The deepfake techniques keep evolving constantly, creating ever more realistic and convincing deepfake media, corresponding detection techniques need to keep up with this in order to be effective. One way of doing this is to include the most recent deepfake datasets in the training data.

In addition to the training datasets being recent, the datasets need to be diverse. That is, the detection model must train on a wide variety of deepfakes which are representative of diverse ethnicities, geographical locations, lighting conditions, and deepfake generation techniques.

The available datasets can be augmented to increase their size or diversity. Data augmentation for deepfake datasets involves adding variation to data by transforming the existing data points (rotating, flipping), adding noise, changing the lighting conditions, and more.

The robustness of a deepfake detection model depends on the quality of training datasets. The more recent and comprehensive the training data is, the more robust a detection model can be.

# [Deepfake Detection Datasets](#toc.xhtml_s87a)

Any media including images, video and audio can be faked using deep learning techniques. We will next see the details of some popular available deepfake datasets that can be downloaded from the internet.

Deepfake datasets for images, video and audio often contain both the real as well as the deepfake media to enable us to train a supervised detection model.

Let us now delve into popular deepfake datasets that are available for download over the internet. Some of these datasets are provided under unrestricted license and can be used for any kind of task, the majority of them are provided under non-commercial license.

*   **FaceForensics++** **Dataset** (Rossler A., et al., 2019): The FaceForensics++ dataset consists of 1000 original video clips containing 509914 images from real sources including YouTube. The dataset also contains 1.8 million manipulated images synthesized from the images in 1000 real videos using face manipulation methods. Additionally, the dataset contains the target ground truth for those 1.8 million face images.

    This dataset allows us to train a supervised-learning-based forgery detection model for facial image manipulation.

    The dataset can be downloaded here: (Rossler A., et al., FaceForenscis++ GithHub, 2019): **[https://github.com/ondyari/FaceForensics](https://github.com/ondyari/FaceForensics)** (last accessed on 12.5.2024)

*   **Deepfake Detection Challenge Dataset (DFDC):** The Deepfake Detection Challenge (DFDC) Dataset (Dolhansky, et al., 2020) contains a massive collection of face swap videos for training of detection models. This dataset was created for the Kaggle competition named as Deepfake Detection Challenge.

    DFDC is the largest publicly available video dataset with around 124000 video clips featuring 3426 paid actors. It has over 470 GB of video clips of which a majority are deepfakes.

    The dataset is imbalanced with the majority of videos being fake because each real media has been deepfaked multiple times with an average of 5.19 deepfakes for each real image. This dataset also represents the diverse deepfake creation techniques used while creating the fakes. Experts from around the world use the DFDC dataset to benchmark their deepfake detection models.

    DFDC dataset can be downloaded (Dolhansky, et al., DFDC Download, 2020) from this site: **[https://ai.meta.com/datasets/dfdc/](https://ai.meta.com/datasets/dfdc/)**(last accessed on 12.5.2024).

    ![](images/Figure5.1.jpg)

    **Figure 5.1:** GitHub Page of FaceForensics++ Dataset
    **Source URL:** [https://github.com/ondyari/FaceForensics](https://github.com/ondyari/FaceForensics).

    *[Figure 5.2](#c05.xhtml_fig5_2)* shows the download page for the DFDC dataset. This dataset was created for the Deepfake Detection Challenge (DFDC) in 2019 by Meta in collaboration with multiple corporate and academic partners.

    ![](images/Figure5.2.jpg)

    **Figure 5.2:** Download Page of DFDC Dataset
    **Source URL:** [https://ai.meta.com/datasets/dfdc/](https://ai.meta.com/datasets/dfdc/)

*   **Celeb-DF Dataset** (Li, Yang, Sun, Qi, & Lyu, 2020): This dataset has a version 1 and a version 2\. Celeb-DF V1 contains 408 original videos collected from YouTube and 795 deepfake videos created from the original videos. These videos feature persons from different ages, ethnic groups, and genders of celebrities.

    Celeb-DF V2 contains 590 original videos from YouTube and 5639 deepfake videos created from the original ones. The dataset contains facial details and expressions of the persons in the images and can be used for training the models for detecting manipulated human faces.

    You can download the Celeb-DF datasets here: **[https://github.com/yuezunli/celeb-deepfakeforensics/tree/master/Celeb-DF-v1](https://github.com/yuezunli/celeb-deepfakeforensics/tree/master/Celeb-DF-v1)**

*   **Vid-TIMIT Dataset** (Sanderson & Lovell, Multi-Region Probabilistic Histograms for Robust and Scalable Identity Inference, 2009): The VidTIMIT dataset contains video and corresponding audio recordings of 43 people reciting short sentences. Each person speaks 10 sentences, and performs a head rotation sequence by moving their head to the left, right, back to center, up, then down and finally returning to center.

    The video of each person is stored as a numbered sequence of JPEG images with a resolution of 512x384 pixels. Audio is stored as a mono, 16-bit, 32kHz WAV file. The VidTIMIT dataset contains 44 files with a total size of 3GB. Each zip file is around 71 Mb.

    You can use this dataset for research in the following areas: automatic lip reading, multi-view face recognition, multi-modal speech recognition, and person identification.

    The dataset can be downloaded here: **[https://conradsanderson.id.au/vidtimit/](https://conradsanderson.id.au/vidtimit/)**

*   **Deepfake TIMIT** **Dataset** (Korshunov & Marcel, 2018): Deepfake TIMIT contains videos where faces are swapped using open-source GAN-based methods (faceswap-GAN, 2018).

    The creators of this dataset used the videos of 16 similar-looking pairs of people from the VidTIMIT dataset and for each of these 32 persons and generated 620 videos with faces swapped. Audio tracks were not manipulated.

    You can download the dataset here: **[https://www.idiap.ch/en/scientific-research/data/deepfaketimit](https://www.idiap.ch/en/scientific-research/data/deepfaketimit)** (last accessed on 13.5.2024).

*   **UADFV** **Dataset** (Yang, Li, & Lyu, 2019): UADFV dataset contains 49 real videos and corresponding 48 deepfake videos with a total of 98 videos. Each video is approximately 11.14 seconds long with a resolution of 294 x 500 pixels. This dataset has fake face images that have been created by slicing face regions synthesized using a deep neural network.

    You can access this dataset here: **[https://www.kaggle.com/datasets/ahmadawad732/uadfv-dataset-new](https://www.kaggle.com/datasets/ahmadawad732/uadfv-dataset-new)** (last accessed on 14.5.2024).

*   **Labeled Faces in the Wild (LFW**) Dataset (Huang, Ramesh, Berg, & Learned-Miller, 2007): Labeled Faces in the Wild is a database of face photographs designed for studying the problem of unconstrained face recognition.

    The dataset contains over 13000 face images collected from the web. Face images are labeled with the name of the person featured in it. In these 13000 face images, 1680 persons have multiple distinct images. This dataset can be used as a public benchmark for face verification tasks.

    You can download the dataset here: [https://vis-www.cs.umass.edu/lfw/](https://vis-www.cs.umass.edu/lfw/) (last accessed on 14.5.2024).

    ![](images/Figure5.3.jpg)

    **Figure 5.3:** Download Page for Labeled Faces in the Wild Dataset
    **Source:** [https://vis-www.cs.umass.edu/lfw/](https://vis-www.cs.umass.edu/lfw/)

*   **WildDeepfake Dataset** (Zi, Chang, Chen, Ma, & Jiang, 2021): This dataset contains 4314 face clips extracted from 707 deepfake videos collected from the web.

    You can download the dataset here: **[https://github.com/deepfakeinthewild/deepfake-in-the-wild](https://github.com/deepfakeinthewild/deepfake-in-the-wild)** (last accessed on 14.5.2024).

    ![](images/Figure5.4.jpg)

    **Figure 5.4:** Download Page for WildDeepfake Dataset

*   **ChokePoint Dataset** (Wong, Chen, Mau, Sanderson, & Lovell, 2011): This dataset has 48 video clips and 64204 face images. Each video has a framerate of 30 fps, and each image is 800x600 pixels. A total of 54 persons (42 male and 12 female) appeared in the videos. In each video, only one person is present in the frame.

    The first 100 frames of each video are for background modeling and have no foreground objects. The dataset also contains video clips with continuous occlusion and a few sequences with crowded scenarios.

This dataset can be used for the following tasks:

*   Person re-identification
*   Image set matching
*   Face quality measurement
*   Face clustering
*   3D face reconstruction
*   Pedestrian/face tracking
*   Background estimation and subtraction

You can download this dataset from here: [https://arma.sourceforge.net/chokepoint/#overview](https://arma.sourceforge.net/chokepoint/#overview) (last accessed on 14.5.2024).

*   **Flickr-Faces-HQ Dataset (FFHQ**) (Karras, Laine, & Aila, 2019): FFHQ is a high-quality image dataset of human faces. It was created as a benchmark for generative adversarial networks.

    This dataset contains 70000 high-quality images in PNG format with a resolution of 1024x1024 scrapped from Flickr. The images are representative of diverse ages, ethnicities, and image backgrounds. The dataset covers accessories like eyeglasses, sunglasses, hats, and so on.

    You can download this dataset here: [https://github.com/NVlabs/ffhq-dataset](https://github.com/NVlabs/ffhq-dataset) (last accessed on 14.5.2024).

    ![](images/Figure5.5.jpg)

    **Figure 5.5:** Download Page of FFHQ Dataset

*   **Diverse Fake Face Dataset (DFFD)** (Dang, Liu, Stehouwer, Liu, & Jain, 2020): This dataset contains authentic images from CelebA, FFHQ and FaceForensics++ datasets and deepfake images created from these authentic images using publicly available methods. It has a total of 58703 real images and 240336 fake images.

    This dataset contains 47.7% male subjects and 52.3% female subjects in the images and video frames, the majority of the subjects are in the age range of 21 to 50 years. The images are both low and high quality for real as well as fake images. Thus, this dataset is diverse and provides a fair distribution of gender, age, and image qualities.

    You can download this dataset here: **[https://cvlab.cse.msu.edu/dffd-dataset.html](https://cvlab.cse.msu.edu/dffd-dataset.html)** (last accessed on 15.5.2024).

*   **1 million Fake Faces Dataset** (Reben, 2019): This dataset contains one million fake images of human faces created using AI. It has 100 tar files each containing 10000 images. Each image has a resolution of 1024x1024\.

    You can download this dataset here: [https://archive.org/details/1mFakeFaces](https://archive.org/details/1mFakeFaces) (last accessed on 15.5.2024).

*   **140K Real and Fake Faces** Dataset (Kaggle 140k Real and Fake Faces, 2020): This dataset contains 70000 real faces from the Flickr-Faces-HQ dataset and the 70000 fake faces sampled from 1 million FAKE faces dataset generated by StyleGAN.

    You can download this dataset here: **[https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data](https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data)** (last accessed on 15.5.2024).

*   **FakeAVCeleb** Dataset (Khalid, Tariq, Kim, & Woo, 2022): This is a multimodal dataset that contains deepfake videos and the corresponding synthesized cloned audios. This dataset is available under a full CC0 Public Domain license and can be used for commercial purposes as well.

    You can download this dataset here: [https://github.com/hasam6400/fakevaceleb](https://github.com/hasam6400/fakevaceleb) (last accessed on 15.5.2024).

*   **Korean Deepfake Detection Dataset (KoDF)** (Kwon, You, Nam, Park, & Chae, 2021): KoDF is the largest publicly available dataset consisting of 62166 real video clips (of 90 seconds duration each), 175776 synthetic video clips (of the duration of 15 seconds or more each) featuring 403 mostly Korean persons, it has clips with adversarial attacks as well as metadata. Each clip represents one of the three sentiment classes – positive, negative, and neutral.

    The deepfake samples in this dataset have been generated with 6 different synthesis models – FaceSwap (FaceSwap, 2024), DeepFaceLab (Petrov, et al., 2021), FSGAN (Nirkin, Keller, & Hassner, 2019), FOMM (Siarohin, Lathuiliere, Tulyakov, Ricci, & Sebe, 2019), ATFHP (Yi, Ye, Zhang, Bao, & Liu, 2020) and Wav2Lip (Prajwal, Mukhopadhyay, Namboodiri, & Jawahar, 2020).

    FaceSwap, DeepFaceLab and FSGAN are models for face swapping, FOMM is a video-driven face re-enactment model, Audio driven Talking Face Head Pose (ATFHP) and Wav2Lip are audio-driven face re-enactment models. Before and after the actual synthesis, video clips are processed to reduce noise and improve clarity.

    You can download this dataset here: **[https://deepbrainai-research.github.io/kodf/](https://deepbrainai-research.github.io/kodf/)**(last accessed on 17.5.2024).

*   **DeeperForensics-1.0 Dataset** (Jiang, Li, Wu, Qian, & Loy, 2020): DeeperForensics-1.0 is the largest dataset for the task of face forgery detection. It contains 60000 videos with a total of 17.6 million frames. The videos feature 100 paid actors from 26 countries.

    The source videos are diverse with respect to the identities of persons featured in them, poses, expressions, emotions, and lighting conditions shown in the videos. Real-world perturbations are applied to improve the diversity and scale of the dataset and make the dataset a more challenging benchmark. This benchmark also has a hidden test dataset of manipulated videos which achieve a high deception score in human evaluations.

    All source videos in this dataset are collected from various sources, the fake videos are generated using an end-to-end face-swapping framework. This dataset is publicly available with a non-commercial use license.

    You can download the dataset here: **[https://github.com/EndlessSora/DeeperForensics-1.0](https://github.com/EndlessSora/DeeperForensics-1.0)** (last accessed on 17.5.2024).

    ![](images/Figure5.6.jpg)

    **Figure 5.6:** DFFD Dataset contains data from diverse datasets

    *[Figure 5.7](#c05.xhtml_fig5_7)* shows the landing page for the DeeperForencisc-1.0 dataset which is the largest dataset for the task of face forgery detection.

    ![](images/Figure5.7.jpg)

    **Figure 5.7:** DeeperForensics-1.0 Dataset can be used for detection of Face Forgery

*   **ASVspoof 2019** Dataset (Wang, et al., 2020): ASVspoof 2019 is a dataset containing original and spoofed speech (including synthetic speech and converted voice signals) generated using AI techniques. It also contains carefully controlled simulations of replayed speech. This dataset was used for the third Automatic Speaker Verification Spoofing and Countermeasures challenges, 2019 (ASVspoof 2019).

    This dataset can be used for the task of Automatic Speaker Verification (ASV) and the detection of fake audio. This dataset focuses on three major forms of spoofing attacks – replay, speech synthesis, and voice conversion.

    You can download this dataset here: [https://datashare.ed.ac.uk/handle/10283/3336](https://datashare.ed.ac.uk/handle/10283/3336) (last accessed on 17.5.2024).

*   **COHFACE** Dataset (Heusch, Anjos, & Marcel, 2017): The COHFACE dataset contains 160 one-minute-long RGB video clips of 40 human faces (28 males and 12 females) synchronized with heart rate and breathing rate of the persons featured in the videos. Videos are taken at a framerate of 20Hz with a resolution of 640x480 pixels. Along with the video, the dataset also records the blood volume, pulse, and breathing rate of the subjects. This is a remote photoplethysmography (rPPG) dataset.

    You can download this dataset here: [https://www.idiap.ch/en/scientific-research/data/cohface](https://www.idiap.ch/en/scientific-research/data/cohface).

*   **WaveFake** Dataset (Frank & Schönherr, 2021): The WaveFake dataset contains over 104885 deepfake audio clips (16-bit PCM wav format) for a total duration of approximately 175 hours. It can be used for the task of audio deepfake detection.

    The dataset was created using two reference datasets – LJSpeech (Ito & Johnson, 2017) and basic5000 corpus from JSUT (Takamichi, 2017) dataset. LJSpeech is a public domain dataset containing 13100 short audio clips (1 to 10 seconds each) of a single speaker. JUST is a Japanese speech corpus connecting speech, song, and audio clips. The basic5000 corpus contains 5000 sentences in the Japanese language spoken by a native female Japanese speaker.

    The models used to generate synthetic clips from the reference dataset were – MelGAN, Parallel WaveGAN, Multi-Band MelGAN, Full-Band MelGAN, HiFi-GAN, and WaveGlow. You can download this dataset here: **[https://zenodo.org/records/5642694](https://zenodo.org/records/5642694)**

    The code for models used to generate the clips can be found here: **[https://github.com/rub-syssec/wavefake](https://github.com/rub-syssec/wavefake)**

*   **Localized Audio Visual DeepFake** **Dataset (LAV-DF)** (Cai, Stefanov, Dhall, & Hayat, 2023): The LAV-DF is a content-driven audio-visual deepfake dataset for the task of learning temporal forgery localization within a video.

    The sentiment polarity of the original videos was manipulated with strategic content-driven audio-visual manipulations. The dataset is benchmarked with the 3DCNN (O. de Lima, 2020) model.

    You can download this dataset from here: **[https://github.com/ControlNet/LAV-DF](https://github.com/ControlNet/LAV-DF)**

*   **DeepFake MNIST+** (Huang, Wang, Bo, Du, & Xu, 2021): DeepFake MNIST+ is a deepfake facial animation dataset. It contains 10000 original face videos and 10000 videos generated by using these real 10000 videos as sources.

    The generated videos contain 10 different facial actions including head movement and emotion changes. These 10 actions are blinking, opening the mouth, yawning, nodding, right slope head, left slope head, looking up and smiling, surprise, and embarrassment. It also contains emotional expressions of anger, disgust, fear, joy, sadness, surprise, contempt, and pride. 22 actors shot these videos.

    The quality and challenge of the dataset are improved by filtering the generation with liveness detection models.

    You can download the dataset here: **[https://github.com/huangjiadidi/DeepFakeMnist](https://github.com/huangjiadidi/DeepFakeMnist)**

    ![](images/Figure5.8.jpg)

    **Figure 5.8:** DeepFake MNIST+ Dataset contains 10 different facial animations

*   **ForgeryNet** Dataset (He, et al., 2021): ForgeryNet dataset is a massive face dataset for detection of face forgery. It contains 2.9 million images, 221247 videos, 7 image-level manipulation techniques, 8 video-level manipulation techniques, 36 independent perturbations and many mixed perturbations. It also has 6.3 million classification labels and 2.9 million manipulated area annotations, along with 221247 temporal forgery segment labels.

    It has unified annotations in image and video level data across four tasks, including image forgery classification, spatial forgery localization, video forgery classification, and temporal forgery localization.

    You can download this dataset here: **[https://yinanhe.github.io/projects/forgerynet.html](https://yinanhe.github.io/projects/forgerynet.html)**

*   **Deepfake Videos Generated from Different Models (DFDM) Dataset** (Jia, Li, & Lyu, 2022): The DFDM dataset contains a total of 6450 deepfake videos generated using several Autoencoder models. The source videos for generating these fakes were taken from the Celeb-DF dataset containing 590 YouTube videos of 59 celebrities.

    You can download this dataset here: **[https://github.com/shanface33/Deepfake_Model_Attribution](https://github.com/shanface33/Deepfake_Model_Attribution)**

*   **DeePhy: On DeepFake Phylogeny Dataset** (Narayan, et al.): DeePhy dataset contains 100 real videos and 5040 deepfake videos generated using three generation techniques in a sequential manner. All videos are in MPEG4.0 format with an average video duration of 20 seconds, a resolution of 720*720 pixels and a framerate of 25fps.

    The deepfake generation techniques to create the deepfakes were applied over several iterations of face swapping. It contains 840 videos of one-time swapped deepfakes, 2520 videos of 2-times swapped deepfakes, and 1680 videos of 3-times swapped deepfakes. The total size of the dataset is around 30GB.

    You can use this dataset for the tasks of Deepfake detection, model attribution of deepfakes as well as the prediction of the sequential order of application of deepfake generation technique.

    The download link for the dataset is here**: [https://iab-rubric.org/deephy-database](https://iab-rubric.org/deephy-database)**

    ![](images/Figure5.9.jpg)

    **Figure 5.9:** ForgeryNet Dataset can be used to detect facial forgery

*   **AV-Deepfake1M** Dataset (Cai, et al., 2023): This dataset contains over 1 million manipulated videos, audio, and audio-visuals with a duration of 1886 hours and featuring 2068 persons.

    This is a content-driven audio-visual dataset created with the help of large language models and it can be used for identifying temporal deepfakes. The manipulation strategies used to create deepfakes are – replacement, deletion, and insertion. The source videos for this dataset have been taken from the Voxceleb2 dataset. Voxceleb2 (Chung, Nagrani, & Zisserman, 2018) dataset contains 1 million audio clips of 6112 celebrities extracted from YouTube videos. The audio was extracted from the original source videos, and then OpenAI’s Whisper model was used to generate a transcript for the audio. Then this transcript is manipulated using ChatGPT. Then with the manipulated transcript, high quality is generated in the style of the original speaker.

    The generated videos preserve the background and the identity present in the original video while the content is manipulated with content-driven audio-visual data

    You can download this dataset here: [https://github.com/ControlNet/AV-Deepfake1M](https://github.com/ControlNet/AV-Deepfake1M)

*   **Deep-Voice** Dataset (Bird & Lotfi, 2023): This dataset contains 62 minutes and 22 seconds of real human speech from eight persons and AI-manipulated speech in which the speech of one person is converted to another using Retrieval-based voice conversion.

    The dataset represents diversity with respect to background noise, audio recording quality and studio hardware quality.

    The real speech is first split using an encoder-decoder convolutional neural network, then these vocals are converted to the style of another person using a retrieval-based voice conversion model. This model uses a conditional variational autoencoder trained using adversarial training. Ambient noise is preserved, only the speaker’s voice is converted.

    You can download this dataset here: **[https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition](https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition)**

*   **Diffusion Deepfake** Dataset (Bhattacharya, Wang, Zhang, Kim, & Zhu, 2024): This dataset contains high-quality generated face images from several diffusion models that were trained on billions of real-world photographs from diverse sources.

    The dataset has two benchmarks – DiffusionDBFace and JourneyDB-Face, containing diverse head poses, facial attributes, photo styles, and realistic appearances. This dataset is particularly useful for the task of detecting deepfakes generated by the diffusion models.

    You can download the dataset here: [https://surrey-uplab.github.io/research/diffusion_deepfake/](https://surrey-uplab.github.io/research/diffusion_deepfake/)

*   **GOTCHA** Dataset (Mittal, Hegde, & Memon, 2024): This dataset contains three parts – the original samples, the deepfakes, and the fidelity score dataset. It has 675 original videos of a total of 673000 frames and 3 frame sizes each.

    The deepfakes present in this dataset are generated by 4 different techniques. 26085 videos with 5 million frames are generated by technique 1, 7215 videos with 4.6 million frames are generated by technique 2, 25433 videos with 4.6 million frames are generated by technique 3 and 25662 videos with 5 million frames are generated by technique 4\. The fidelity score dataset has 49603 fake videos and 816 real videos.

    This dataset can be used for tasks for deepfake detection, face recognition under adversarial conditions, deepfake forensics, and more.

    You can download this dataset here: **[https://github.com/mittalgovind/gotcha-deepfakes](https://github.com/mittalgovind/gotcha-deepfakes)** **(last accessed on 18.5.2024)**

*   **ForenSynths** Dataset (Wang, Wang, Zhang, Owens, & Efros, 2020): ForenSynths is a dataset of images generated using 11 Convolutional Neural Network models using methods like - unconditional image generation, super-resolution and deepfakes.

    You can download this dataset here: [https://github.com/PeterWang512/CNNDetection/tree/master/dataset](https://github.com/PeterWang512/CNNDetection/tree/master/dataset) (last accessed on 20.5.2024).

*   **Individualized Deepfake Detection** Dataset (Rahman, Liu, Wong, & Dai, 2023): This dataset contains 32000 images featuring 45 well-known people. Training set images are extracted from Celeb-DF (YouTube videos) and test images are from cross-age facial image datasets of the same public figures.

    You can download this dataset here: [https://ieee-dataport.org/documents/individualized-deepfake-detection-dataset](https://ieee-dataport.org/documents/individualized-deepfake-detection-dataset) (accessed on 20.5.2024).

    ![](images/Figure5.10.jpg)

    **Figure 5.10:** GOTCHA Dataset can be used for detecting real-time deepfakes

*   **Deepfake Synthetic-20K Dataset** (Karras, et al., 2020): This dataset consists of 20000 fake human faces generated using the StyleGAn-2 model. The dataset has four different versions based on image resolutions – 1024x1024, 512x512, 256x256 and 128x128, you can choose the appropriate resolution dataset based on your available hardware and compute resources.

    You can download this dataset here: [https://ieee-dataport.org/documents/deepfake-synthetic-20k-dataset](https://ieee-dataport.org/documents/deepfake-synthetic-20k-dataset) (last accessed on 20.5.2024).

*   **OpenForensics** Dataset (Le, Nguyen, Yamagishi, & Echizen, OpenForensics: Large-Scale Challenging Dataset For Multi-Face Forgery Detection And Segmentation In-The-Wild, 2021): This dataset contains 115000 images with 334000 human faces. Each image contains face-wise rich annotations which are helpful for the task of human face-forgery detection and segmentation. The dataset has diverse image backgrounds and contains images of people from various age groups, and genders. Facial images have various poses, positions, and face occlusions.

    You can download this dataset here: [https://zenodo.org/records/5528418](https://zenodo.org/records/5528418) (last accessed on 20.5.2024).

*   **The Digital Forensics 2023 Dataset DF2023** (Fischinger & Boyer, DF2023: The Digital Forensics 2023 Dataset for Image Forgery Detection, 2023): This dataset has training and validation dataset with 1000K and 5K manipulated images, respectively.

    This training dataset contains 1000K images generated using the following diverse methods - 100K forged images created using the inpainting operation of removal of image parts, 200K images produced by image enhancement techniques, 300K images created by copy-move manipulations and 400K spliced images.

    You can download this dataset here: [https://zenodo.org/records/7326540](https://zenodo.org/records/7326540) (last accessed on 20.5.2024).

    ![](images/Figure5.11.jpg)

    **Figure 5.11:** OpenForensics Dataset has rich facial annotations to help you with face-forgery detection tasks

# [Summary of Deepfake Datasets](#toc.xhtml_s88a)

Let us review the important characteristics of the deepfake datasets covered in this chapter and explore their potential uses:

| **Dataset** | **Type of Media** | **Deepfake Detection Task** | **URL** |
| FaceForensics++ | Video, Images | Face Forgery Detection | FaceForensics++ [https://github.com/ondyari/FaceForensics](https://github.com/ondyari/FaceForensics) |
| DFDC | Video | Deepfake Detection | [https://ai.meta.com/datasets/dfdc](https://ai.meta.com/datasets/dfdc) |
| Celeb-DF | Video | Deepfake Detection | [https://github.com/yuezunli/celeb-deepfakeforensics/tree/master/Celeb-DF-v1](https://github.com/yuezunli/celeb-deepfakeforensics/tree/master/Celeb-DF-v1) |
| Vid-TIMIT | Video, Audio | Person Identification, Automated Lip Reading, Multi-view Face Recognition, Multimodal Speech Recognition | [https://conradsanderson.id.au/vidtimit](https://conradsanderson.id.au/vidtimit) |
| Deepfake TIMIT | Video | Deepfake Detection | [https://www.idiap.ch/en/scientific-research/data/deepfaketimit](https://www.idiap.ch/en/scientific-research/data/deepfaketimit) |
| UADFV | Video | Deepfake Detection | [https://www.kaggle.com/datasets/ahmadawad732/uadfv-dataset-new](https://www.kaggle.com/datasets/ahmadawad732/uadfv-dataset-new) |
| Labeled Faces in the Wild (LFW) | Face Photographs | Unconstrained Face Recognition | [https://vis-www.cs.umass.edu/lfw/](https://vis-www.cs.umass.edu/lfw/) |
| WildDeepfake | Videos | Deepfake Detection | [https://github.com/deepfakeinthewild/deepfake-in-the-wild](https://github.com/deepfakeinthewild/deepfake-in-the-wild) |
| ChokePoint | Video, Images | Person Re Identification, Image Set Matching, Face Quality Measurement, Face Clustering, 3D Face Reconstruction, Face Tracking, Background Estimation and Subtraction | [https://arma.sourceforge.net/chokepoint/#overview](https://arma.sourceforge.net/chokepoint/#overview) |
| Flickr-Faces-HQ Dataset | Human Face Images | Deepfake Detection | [https://github.com/NVlabs/ffhq-dataset](https://github.com/NVlabs/ffhq-dataset) |
| Diverse Fake Face Dataset | Images From Multiple Datasets | Deepfake Detection | [https://cvlab.cse.msu.edu/dffd-dataset.html](https://cvlab.cse.msu.edu/dffd-dataset.html) |
| 1 million Fake Faces Dataset | Human Face Images | Person Identification | [https://archive.org/details/1mFakeFaces](https://archive.org/details/1mFakeFaces) |
| 140K Real and Fake Faces | Human Face Images | Person Identification | [https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data](https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data) |
| FakeAVCeleb | Video, Audio | Deepfake Detection | [https://github.com/hasam6400/fakevaceleb](https://github.com/hasam6400/fakevaceleb) |
| Korean Deepfake Detection Dataset (KoDF) | Video | Deepfake Detection | [https://deepbrainai-research.github.io/kodf/](https://deepbrainai-research.github.io/kodf/) |
| DeeperForensics-1.0 | Video, Images | Deepfake Detection | [https://github.com/EndlessSora/DeeperForensics-1.0](https://github.com/EndlessSora/DeeperForensics-1.0) |
| ASVspoof | Audio (Speech) | Deepfake Audio Detection, Automated Speaker Verification, Spoofing Attacks Detection | [https://datashare.ed.ac.uk/handle/10283/3336](https://datashare.ed.ac.uk/handle/10283/3336) |
| COHFACE | RGB Human Face Videos | Person Identification | [https://www.idiap.ch/en/scientific-research/data/cohface](https://www.idiap.ch/en/scientific-research/data/cohface) |
| WaveFake | Audio Clips | Audio Deepfake Detection | [https://zenodo.org/records/5642694](https://zenodo.org/records/5642694) |
| Localized Audio Visual DeepFake Dataset (LAV-DF) | Audio, Video | Deepfake Detection | [https://github.com/ControlNet/LAV-DF](https://github.com/ControlNet/LAV-DF) |
| DeepFake MNIST+ | Facial Animation Videos | Emotion Recognition, Deepfake Detection | [https://github.com/huangjiadidi/DeepFakeMnist](https://github.com/huangjiadidi/DeepFakeMnist) |
| ForgeryNet | Images, Video | Image Forgery Classification, Spatial Forgery Localization, Video Forgery Classification Temporal Forgery Localization | [https://yinanhe.github.io/projects/forgerynet.html](https://yinanhe.github.io/projects/forgerynet.html) |
| Deepfake Videos Generated from Different Models (DFDM) | Video | Deepfake Detection | [https://github.com/shanface33/Deepfake_Model_Attribution](https://github.com/shanface33/Deepfake_Model_Attribution) |
| DeePhy | Video | Deepfake Detection, Model Attribution of deepfakes, Prediction of the sequential order of application of the deepfake generation technique | [https://iab-rubric.org/deephy-database](https://iab-rubric.org/deephy-database) |
| AV-Deepfake1M | Audio, Video, Audio-Visuals | Speaker Verification, Deepfake Detection | [https://github.com/ControlNet/AV-Deepfake1M](https://github.com/ControlNet/AV-Deepfake1M) |
| Deep-Voice Dataset | Speech | Deepfake Voice Recognition | [https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition](https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition) |
| Diffusion Deepfake | Face Images | Deepfake Face Detection | [https://surrey-uplab.github.io/research/diffusion_deepfake/](https://surrey-uplab.github.io/research/diffusion_deepfake/) |
| GOTCHA | Video, Images | Deepfake Detection, Face Recognition under Adversarial Conditions, Deepfake Forensics | [https://github.com/mittalgovind/gotcha-deepfakes](https://github.com/mittalgovind/gotcha-deepfakes) |
| ForenSynths | Images | Deepfake Image Detection | [https://github.com/PeterWang512/CNNDetection/tree/master/dataset](https://github.com/PeterWang512/CNNDetection/tree/master/dataset) |
| Individualized Deepfake Detection | Face Images | Deepfake Image Detection | [https://ieee-dataport.org/documents/individualized-deepfake-detection-dataset](https://ieee-dataport.org/documents/individualized-deepfake-detection-dataset) |
| Deepfake Synthetic-20K | Face Images | Deepfake Image Detection | [https://ieee-dataport.org/documents/deepfake-synthetic-20k-dataset](https://ieee-dataport.org/documents/deepfake-synthetic-20k-dataset) |
| OpenForensics | Face Images | Multi-Face Forgery Detection | [https://zenodo.org/records/5528418](https://zenodo.org/records/5528418) |
| The Digital Forensics 2023 Dataset (DF2023) | Images | Image Forgery Detection | [https://zenodo.org/records/7326540](https://zenodo.org/records/7326540) |

**Table 5.1:** Summary of Deepfake Datasets

# [Techniques for Data Annotation and Labeling](#toc.xhtml_s89a)

For training of the accurate deepfake detection models, it is particularly important to have our dataset properly prepared for the task. Preparation of the dataset involves the steps which are applied to the data once it is collected, gathered or created. This includes steps like data cleaning, managing missing values, handling outliers, data exploration, data annotation, data labeling, and more.

# [Importance of Annotations and Labeling of Datasets](#toc.xhtml_s90a)

*   With correct annotations and labeling, we enable the detection model to focus on specific aspects of the data. Annotations like bounding boxes and landmark points help a model pay attention to specific areas in a video or an image to analyze for markers of manipulation.
*   Since deepfake detection often relies on identifying patterns and inconsistencies in data, annotation like temporal classification in videos can help the model learn natural progression in lighting or face expression changes across the frames in the video, this could help the model identify inconsistent progression.
*   Labeling like emotional labeling in speech data and attribute labeling in image data can help detection models learn a wider variety of manipulations that might be present in deepfakes.
*   Annotations in datasets also help in creating benchmark datasets that can be used to evaluate the performance of deepfake detection models. These datasets also provide the baseline data that can be used for the creation of new algorithms for deepfake detection.
*   Labeling can help in identifying and including rare cases in training data thus making the detection models more robust.
*   Annotations and labeling increase the interpretability, transparency and accountability of your detection process and thus increase the user trust in deepfake detection systems. With proper annotation, we can reduce bias in training datasets.
*   Labeled data helps with error analysis of the model, thus helps improve the model.

Depending on the media type in the dataset, different annotation and labeling techniques are used. Annotations and labeling can be performed using the following methods:

*   Use of online **crowdsourcing** platforms to hire the services of people across the world for annotations and labeling of data. Human annotators can use tools like Labelbox, VGG Image Annotator, LabelImg, and LabelMe to annotate real and fake media.
*   Use of **a pre-trained model** to guide the annotation process, prioritizing data points where it is most uncertain.
*   Use **of automated tools** for annotation and labeling.

# [Annotations and Labeling for Image and Video Datasets](#toc.xhtml_s91a)

Common annotations applied to image and video data image are as follows:

*   **Frame-by-Frame Annotation or Temporal Classification of Frames in a Video**: Each frame in a video can be manually labeled as real or fake. This can be done using tools like the Computer Vision Annotation Tool. Ensuring that annotations are consistent across consecutive frames is crucial for detecting temporal inconsistencies in deepfakes.
*   **Labeling Motion Inconsistencies**: By labeling inconstant motions, such as unnatural head movements or blinking patterns can help the model to identify fakes.
*   **Bounding Boxes**: Specific regions in an image or a video frame can be identified using bounding boxes.
*   **Landmark or Key-point Annotations**: Key areas in an image, like eyes, nose, and mouth in a face image can be annotated as landmarks. Deviations in the landmarks can then be identified as manipulations by the detection model.
*   **Attribute Labeling**: Additional attributes like lighting conditions, pose, and skin texture might be labeled to help the detection model consider factors that could be affected by the manipulation.
*   **Semantic Segmentation**: Images can be segmented into parts and each part may be labeled to distinguish the real and manipulated regions.
*   Annotation of video metadata can also help with deepfake detection.

# [Annotations and Labeling for Speech and Audio Datasets](#toc.xhtml_s92a)

Common annotations applied to speech and audio datasets are as follows:

*   **Human Annotators**: It can listen and transcribe audio and label them as real or fake. This can be done using tools like Audacity.
*   **Speech Activity Detection**: Parts of audio can be labeled as containing speech, silence, or background noise. This helps the detection model to identify inconsistencies in speech patterns that might help it classify deepfakes correctly.
*   **Speaker Diarization**: This involves the identification of real and fake speakers in audio recordings. Inconsistencies in speaker identity can expose fake audio.
*   **Emotional and Intonation Labeling**: By labeling the emotions or intonations present in a speech or audio clip, we can help a detection model to identify deviations in emotions or intonations and catch a deepfake audio.
*   **Voice Conversion Techniques**: An audio clip can be labeled with the type of voice conversion technique used to create the deepfake audio (for example, voice cloning). This may help the detection model recognize specific manipulation techniques.
*   **Phoneme-Level Annotations**: This can help detect subtle manipulations.
*   **Spectrogram and Waveform Analysis and Labeling**: Analysis of speech/audio spectrogram and labeling of any anomalies can help in correct deepfake detection.
*   **Acoustic Feature Labeling:** Labeling of features like pitch, timbre, and rhythm can help detect inconsistencies.
*   **Metadata Analysis and Labeling**: Labeling of metadata can also help identify manipulations.
*   **Contextual Analysis of Audio**: Labeling the context information like the background noise inconsistency can help identify fake audio.

It is important to regularly review the annotations and labels for our data to ensure consistency in annotations across the dataset. We can use multiple tools and platforms for data annotation and labeling, combining manual and automated effort. Whichever method we use to annotate our data, it is important to ensure accurate and consistent labeling to build robust deepfake detection models.

# [Ethical Considerations and Challenges in Deepfake Datasets](#toc.xhtml_s93a)

Several ethical considerations and challenges arise during the preparation of deepfake datasets. Let us look at these concerns.

*   **Privacy and Consent of the Individuals:** The real persons whose image, or voice is used in a media have the right to deny you from using that media for training your models. It is necessary to obtain informed consent from these individuals whose data is being used to train models. This is difficult, especially for large, publicly available datasets. Wherever possible we should anonymize the data to protect individual privacy.
*   **Preventing Data Misuse:** Data leakage from these datasets to malicious users is another concern. The deepfake datasets can be used not only to train deepfake detection models but also to create new deepfake generation models. Deepfakes showing nudity, violence, or other harmful content are a major ethical challenge. Including such content in datasets could contribute to its normalization and spread. Careful curation and filtering of dataset content are necessary. We must be careful while sharing datasets and restrict sharing to trusted partners only. Protecting the dataset from unauthorized access and potential leaks is critical, especially when it contains sensitive information.
*   **Bias:** The human annotators might bring their personal biases into their annotations or labeling decisions. This requires the use of quality control and bias mitigation strategies while training a model. Datasets which contain any kind of bias (gender, age, color, ethnicity, and more) can lead to biased detection models. These models then will be incapable of detecting deepfakes on people outside the dominant dataset demographic. This means we need to ensure a diverse and bias-free dataset.
*   **Balancing Security and Transparency**: We need to balance the need for transparent datasets with the need to provide security and privacy to the subjects featured in the dataset. Researchers should clearly document the data collection, data annotation, and data processing steps.
*   **Balancing Cost and Efficiency**: It takes a lot of money, time, and resources to create large, diverse, and ethically sourced datasets. It is important to find a balance between the costs and usefulness of these datasets.
*   **Complying with Legal and Intellectual Property Regulations:** While collecting, using, and sharing datasets, we must adhere to the legal regulations governing our geographic location like GDPR, CCPA and others. Similarly, we must adhere to the copyright and other intellectual property rules and rights that apply to the data we are working with.
*   **Obtaining High-Quality Data:** Obtaining high-quality data and annotations is challenging, cost and effort-intensive. Verification of annotations of data is also expensive. Collecting a diverse set of data that covers various deepfake techniques, different demographics, and various contexts is difficult. Gathering and annotating large-scale datasets in a scalable manner while maintaining quality is a significant challenge.
*   **Quick Evolution of Deepfake Generation Method:** Deepfakes evolve quickly over time, requiring continuous updates to datasets and labels to stay current with new manipulation techniques.

# [Conclusion](#toc.xhtml_s94a)

In this chapter, we covered commonly used deepfake datasets that can be used to train deepfake detection models. We also saw different ethical considerations and challenges associated with the collection and preparation of such datasets.

In the next chapter, we will explore different deep learning methods used for deepfake analysis.

# [References](#toc.xhtml_s95a)

*   Sanderson, C., & Lovell, B. C. (2009). Multi-Region Probabilistic Histograms for Robust and Scalable Identity Inference. *Lecture Notes in Computer Science (LNCS), Vol. 5558.*, 199-208.
*   Bhattacharya, C., Wang, H., Zhang, F., Kim, S., & Zhu, X. (2024). Diffusion Deepfake. *arxiv:2404.01579*.
*   Bird, J. J., & Lotfi, A. (2023). Real-time Detection of AI-Generated Speech for DeepFake Voice Conversion. *arXiv:2308.12734*.
*   Cai, Z., Ghosh, S., Adatia, A. P., Hayat, M., Dhall, A., & Stefanov, K. (2023). AV-Deepfake1M: A Large-Scale LLM-Driven Audio-Visual Deepfake Dataset. *arXiv:2311.15308v1*.
*   Cai, Z., Stefanov, K., Dhall, A., & Hayat, M. (2023). Do You Really Mean That? Content Driven Audio-Visual Deepfake Dataset and Multimodal Method for Temporal Forgery Localization. *arXiv:2204.06228v2*.
*   Chesney, B., & Citron, D. (2019). Deep Fakes: A Looming Challenge for Privacy, Democracy and National Security. *California Law Review*, 1753-1820.
*   Chung, J. S., Nagrani, A., & Zisserman, A. (2018). VixCeleb2 Dataset. *INTERSPEECH.* Retrieved from [https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox2.html](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox2.html)
*   Cox, J. (2023, 2 23). Retrieved from Vice: [https://www.vice.com/en/article/dy7axa/how-i-broke-into-a-bank-account-with-an-ai-generated-voice](https://www.vice.com/en/article/dy7axa/how-i-broke-into-a-bank-account-with-an-ai-generated-voice)
*   Cox, J. (2023, 1 30). *Vice Article*. Retrieved from Vice : [https://www.vice.com/en/article/dy7mww/ai-voice-firm-4chan-celebrity-voices-emma-watson-joe-rogan-elevenlabs](https://www.vice.com/en/article/dy7mww/ai-voice-firm-4chan-celebrity-voices-emma-watson-joe-rogan-elevenlabs)
*   Dang, H., Liu, F., Stehouwer, J., Liu, X., & Jain, A. (2020). On the Detection of Digital Face Manipulation. *IEEE Computer Vision and Pattern Recognition (CVPR 2020).* IEEE.
*   Dodge, A., & Johnstone, E. (2018, 4 25). *[http://withoutmyconsent.org/blog](http://withoutmyconsent.org/blog)*. Retrieved from [http://withoutmyconsent.org](http://withoutmyconsent.org): [https://withoutmyconsent.org/perch/resources/2018-04-25deepfakedomesticviolenceadvisory.pdf](https://withoutmyconsent.org/perch/resources/2018-04-25deepfakedomesticviolenceadvisory.pdf)
*   Dolhansky, B., Bitton, J., Pflaum, B., Lu, J., Howes, R., Wang, M., & Ferrer, C. C. (2020). *DFDC Download*. Retrieved from [https://ai.meta.com/datasets/dfdc/](https://ai.meta.com/datasets/dfdc/)
*   Dolhansky, B., Bitton, J., Pflaum, B., Lu, J., Howes, R., Wang, M., & Ferrer, C. C. (2020). The DeepFake Detection Challenge(DFDC) Dataset. *arXiv:2006.07397*.
*   Dolhansky, B., Howes, R., Pflaum, B., Baram, N., & Ferrer, C. C. (2019). The Deepfake Detection Challenge (DFDC) Preview Dataset. *arXiv:1910.08854v2*.
*   Dufour, N., Gully, A., Karlsson, P., Vorbyov, A. V., Leung, T., Childs, J., & Bregler, C. (2019). Deepfakes detection dataset by google & jigsaw. *Google and Jigsaw.*
*   *FaceSwap*. (2024, May 17). Retrieved from [https://github.com/deepfakes/faceswap](https://github.com/deepfakes/faceswap)
*   *faceswap-GAN*. (2018). Retrieved from GitHub: [https://github.com/shaoanlu/faceswap-GAN](https://github.com/shaoanlu/faceswap-GAN)
*   Fischinger, D., & Boyer, M. (2023). DF2023: The digital forensics 2023 dataset for image forgery detection. *IMVIP - 25th Irish Machine Vision and Image Processing conference.*
*   Fischinger, D., & Boyer, M. (2023). DF2023: The Digital Forensics 2023 Dataset for Image Forgery Detection. *IMVIP - 25th Irish Machine Vision and Image Processing conference.*
*   Frank, J., & Schönherr, L. (2021). WaveFake: A Data Set to Facilitate Audio Deepfake Detection. *Thirty-fifth Conference on Neural Information Processing Systems Datasets and Benchmarks Track.*
*   Goldin, M. (2022, October 19). *[https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873](https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873)*. Retrieved from apsnews.com: [https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873](https://apnews.com/article/fact-check-biden-baby-shark-deepfake-412016518873)
*   Gong, L. Y., & Li, J. X. (2024). A Contemporary Survey on Deepfake Detection: Datasets, Algorithms, and Challenges. *Electronics*.
*   *Handbook of Digital Face Manipulation and Detection.* (2022). Springer Link.
*   He, Y., Gan, B., Chen, S., Zhou, Y., Yin, G., Song, L., … Liu, Z. (2021). ForgeryNet: A Versatile Benchmark for Comprehensive Forgery Analysis. *arXiv:2103.05630*.
*   Heusch, G., Anjos, A., & Marcel, S. (2017). A Reproducible Study on Remote Heart Rate Measurement. *arXiv:1709.00962v1*.
*   *[https://sumsub.com/](https://sumsub.com/)*. (2024, 4 18). Retrieved from [https://sumsub.com/](https://sumsub.com/): [https://sumsub.com/](https://sumsub.com/)
*   Huang, J., Wang, X., Bo, D., Du, P., & Xu, C. (2021). DeepFake MNIST+: A DeepFake Facial Animation Dataset. *[https://arxiv.org/pdf/2108.07949v1](https://arxiv.org/pdf/2108.07949v1)*.
*   *Identity Fraud Report 2023*. (2023). Retrieved from sumsub: [https://sumsub.com/guides-reports/identity-fraud-report-2023/](https://sumsub.com/guides-reports/identity-fraud-report-2023/)
*   Ito, K., & Johnson, L. (2017). *LJ Speech Dataset*. Retrieved from [https://keithito.com/LJ-Speech-Dataset/](https://keithito.com/LJ-Speech-Dataset/)
*   Jia, S., Li, X., & Lyu, S. (2022). MODEL ATTRIBUTION OF FACE-SWAP DEEPFAKE VIDEOS. *arXiv:2202.12951v1*.
*   Jiang, L., Li, R., Wu, W., Qian, C., & Loy, C. C. (2020). DeeperForensics-1.0: A Large-Scale Dataset for Real-World Face Forgery Detection. *arXiv:2001.03024v2*.
*   *Kaggle 140k Real and Fake Faces*. (2020). Retrieved from Kaggle.com: [https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data](https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces/data)
*   Karras, T., Laine, S., & Aila, T. (2019). A Style-Based Generator Architecture for Generative Adversarial Networks. *arXiv:1812.04948v3*.
*   Karras, T., Laine, S., Aittala, M., Hellsten, J., Lehtinen, J., & Aila, T. (2020). Analyzing and improving the image quality of stylegan. *IEEE/CVF conference on computer vision and pattern recognition*, (pp. 8110-8119).
*   Khalid, H., Tariq, S., Kim, M., & Woo, S. S. (2022). FakeAVCeleb: A Novel Audio-Video Multimodal Deepfake Dataset. *arXiv:2108.05080v4*.
*   Khatsenkova, S. (2023, 3 25). Retrieved from Euornews: https://www.euronews.com/next/2023/03/25/audio-deepfake-scams-criminals-are-using-ai-to-sound-like-family-and-people-are-falling-fo#:~:text=The%20call%20you%20received%20was,it’s%20very%20much%20a%20reality.&text=This%20new%20technology%20is%20called,%22%
*   Kingma, D. P., & Welling, M. (2019). An Introduction to. *arXiv.org*.
*   Korshunov, P., & Marcel, S. (2018). DeepFakes: a New Threat to Face Recognition? Assessment and Detection. *arXiv:1812.08685*.
*   Korshunov, P., & Marcel, S. (2018). DeepFakes: a New Threat to Face Recognition? Assessment and Detection. *arXiv:1812.08685 and Idiap Research Report*.
*   Kwon, P., You, J., Nam, G., Park, S., & Chae, G. (2021). KoDF: A Large-scale Korean DeepFake Detection Dataset. *IEEE/CVF International Conference on Computer Vision (ICCV)* (pp. 10744-10753). IEEE.
*   Le, T.-N., Nguyen, H. H., Yamagishi, J., & Echizen, I. (2021). OpenForensics: Large-Scale Challenging Dataset For Multi-Face Forgery Detection And Segmentation In-The-Wild. *International Conference on Computer Vision (ICCV2021).*
*   Le, T.-N., Nguyen, H. H., Yamagishi, J., & Echizen, I. (2021). OpenForensics: Large-Scale Challenging Dataset For Multi-Face Forgery Detection And Segmentation In-The-Wild. *International Conference on Computer Vision ICCV.*
*   Li, Y., Yang, X., Sun, P., Qi, H., & Lyu, S. (2020). Celeb-DF: A Large-scale Challenging Daaset for DeepFake Forensics. *IEEE Conference on Computer Vision and Patten Recognition (CVPR).* IEEE.
*   Lin, T.-Y., Maire, M., Belongie, S., Hays, J., Perona, P., Ramanan, D., … Zitnick, L. (2014). Microsoft coco: Common objects in context. *In ECCV. European Conference on Computer Vision.*
*   Michelucci, U. (2022). An Introduction to Autoencoders. *arXiv.org*.
*   Milborrow, S., Morkel, J., & Nicolls, F. (2010). The MUCT Landmarked Face Database. *Pattern Recognition Association of South Africa*.
*   Mittal, G., Hegde, C., & Memon, N. (2024). GOTCHA: Real-Time Video Deepfake Detection via Challenge-Response. *arXiv:2210.06186v3*.
*   Narayan, K., Agarwal, H., Thakral, K., Mittal, S., Vatsa, M., & Singh, R. (n.d.). DeePhy: On Deepfake Phylogeny. *arXiv:2209.09111v1*.
*   Nguyen, T. T., Nguyen, Q. V., Nguyen, D. T., Nguyen, D. T., Huynh-The, T., Nahavandi, S., … Pham, Q.-V. (2022). Deep learning for deepfakes creation and detection: A survey. *Computer Vision and Image Understanding*.
*   Nirkin, Y., Keller, Y., & Hassner, T. (2019). Fsgan: Subject. *IEEE International* (pp. 7184–7193). IEEE.
*   O. de Lima, S. F. (2020). Deepfake Detection using Spatiotemporal Convolutional Networks. *arXiv:2006.14749*.
*   Passos, L. A., Jodas, D., Costa, K. A., Souza Junior, L. A., Rodrigues, G., Ser, J. D., … Paulo, J. (2024). A Review of Deep Learning-based Approaches for Deepfake Content Detection. *arXiv:2202.06095v3 [cs.CV] 15 Feb 2024*.
*   Petrov, I., Gao, G., Chervoniy, N., Liu, K., Marangonda, S., Umé, C., … Zhang, W. (2021). DeepFaceLab: Integrated, flexible and extensible face-swapping framework. *arXiv:2005.05535v5*.
*   Prajwal, K., Mukhopadhyay, R., Namboodiri, V., & Jawahar, C. (2020). A lip sync expert is all you need for speech to lip generation in the wild. *28th ACM International Conference on Multimedia.*
*   Rahman, M., Liu, R., Wong, C.-W., & Dai, H. (2023). Individualized Deepfake Detection Exploiting Traces Due to Double Neural-Network Operations. *arXiv:2312.08034v1*.
*   Reben, A. (2019, 04 18). *Archive 1 million fake faces.* Retrieved from Archive.org: [https://archive.org/details/1mFakeFaces](https://archive.org/details/1mFakeFaces)
*   Rossler, A., Cozzolino, D., Verdoliva, L., Reiss, C., Thies, J., & Nießner, M. (2019). FaceForensics++: Learning to Detect Manipulated Facial Images. International Conference on Computer Vision (ICCV).
*   Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). *FaceForenscis++ GithHub*. Retrieved from [https://github.com/ondyari/FaceForensics](https://github.com/ondyari/FaceForensics)
*   Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). Faceforensics++: Learning to detect manipulated facial images. *The IEEE/CVF international conference on computer vision.* (pp. 1-11). IEEE.
*   Sanderson, C., & Lovell, B. C. (2009). Multi-Region Probabilistic Histograms for Robust and Scalable Identity Inference. *Lecture Notes in Computer Science (LNCS), Vol. 5558,*, 199-208.
*   Siarohin, A., Lathuiliere, S., Tulyakov, S., Ricci, E., & Sebe, N. (2019). First order motion model for image animation. *Advances in Neural Information Processing Systems (NeurIPS).*
*   Takamichi, S. (2017). *JSUT Dataset*. Retrieved from [https://sites.google.com/site/shinnosuketakamichi/publication/jsut?pli=1](https://sites.google.com/site/shinnosuketakamichi/publication/jsut?pli=1)
*   Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., … Polosukhin, I. (n.d.). Attention Is All You Need. *arxiv.org*.
*   *Vice Journal*. (2024, 4 18). Retrieved from vice: [www.vice.com](http://www.vice.com)
*   Wang, S.-Y., Wang, O., Zhang, R., Owens, A., & Efros, A. A. (2020). CNN-generated images are surprisingly easy to spot... for now. *CVPR.*
*   Wang, X., Yamagishi, J., Todisco, M., Delgado, H., Nautsch, A., Evans, N., … Vestman, V. (2020). ASVspoof 2019: A large-scale public database of synthesized, converted and replayed speech. *Computer Speech & Language*.
*   Wong, Y., Chen, S., Mau, S., Sanderson, C., & Lovell, B. C. (2011). Patch-based Probabilistic Image Quality Assessment for Face Selection and Improved Video-based Face Recognition. *IEEE Biometrics Workshop, Computer Vision and Pattern Recognition (CVPR) Workshops* (pp. 81-811). IEEE.
*   Yang, X., Li, Y., & Lyu, S. (2019). Exposing Deep Fakes Using Inconsistent Head Poses. *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).*
*   Yang, X., Li, Y., & Lyu, S. (2019). Exposing deep fakes using inconsistent head poses. *ICASSP 2019-2019 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).* (pp. 8261-8265). IEEE.
*   Yi, R., Ye, Z., Zhang, J., Bao, H., & Liu, Y. (2020). Audio-driven talking face video generation with learning-based personalized head pose. *arXiv:2002.10137*.
*   Zi, B., Chang, M., Chen, J., Ma, X., & Jiang, Y.-G. (2021). WildDeepfake: A Challenging Real-World Dataset for Deepfake. *arXiv:2101.01456v1*.

# [CHAPTER 6](#toc.xhtml_c06)

# [Techniques for Deepfake Detection](#toc.xhtml_c06)

# [Introduction](#toc.xhtml_s96a)

Huge growth in the use of deepfakes and the threats associated with it has made it critically important for us to have tools and techniques that can reliably detect deepfake information.

In this chapter, we will learn about the deep learning methods that are used for building systems for the detection of deepfakes. We will explore powerful deep learning techniques like convolutional neural networks and its variants like XceptionNet, Capsule Net that are used for the detection of deepfake images and videos. We will also cover techniques like Recurrent Neural Networks, Attention mechanism, and the transformer models used for the purpose of deepfake detection.

# [Structure](#toc.xhtml_s97a)

In this chapter, we will discuss the following topics:

*   The Need for Deepfake Detection
*   Evolution of Deepfake Generation Techniques
*   Tools for Deepfake Detection
    *   A Few Commercial Tools for Deepfake Detection
    *   A Few Opensource Tools for Deepfake Detection
*   Techniques for Deepfake Detection
    *   Convolutional Neural Networks
    *   XceptionNet Architecture
    *   Recurrent Neural Networks
    *   Generative Adversarial Networks
    *   Variational Autoencoders
    *   Capsule Networks
    *   Attention Mechanism
    *   Transformer Model

# [The Need for Deepfake Detection](#toc.xhtml_s98a)

A deepfake is a manipulated or completely synthetic piece of information in the form of images, video, audio, or a mix of these modalities, which appears real. Typically, deepfakes involve replacing an original person’s image, voice, message, or action with that of someone else or something else with the intention of deception or causing harm.

Deepfake generation technology has evolved to such a degree that the hyper-realistic deepfakes are non-distinguishable to the human eyes and ears. It is quite easy for malicious users to misuse deepfakes for unethical, illegal, anti-social, or anti-national activities. With a small amount of data and a simple computer, anyone can create a deepfake using many existing and publicly available deepfake creation apps. During the year 2023, the number of fraud attempts using deepfakes increased by 3000% (Deepfake Fraud Rises 3000%, 2023). This is attributed to readily available tools for deepfake generation and generative artificial intelligence platforms.

Several cases of deepfake celebrity porn, revenge porn, or student deepfake porn have been reported. There have been incidents of deepfake video and audio being used to break the security systems of banks.

Following are the known threats posed by misuse of deepfakes:

*   Identity theft, loss of reputation, and psychological damage due to it.
*   Spreading misinformation and misleading people
*   Financial fraud and security breaches
*   Threat to democracy, national security, and social harmony
*   Erosion of trust in institutions like media and journalism

In the face of the rapidly growing threat of deepfakes, it is vital to develop systems that can detect deepfake media so that its circulation and impact can be mitigated. Robust deepfake detection systems are essential to combat the growing threat of manipulated media.

However, since deepfakes come in many forms and evolve rapidly, it is exceedingly difficult for a single deepfake detection system or software to detect all kinds of deepfakes. All AI detection methods have failure rates and the aim for researchers is to build more robust detection methods for maintaining and certifying the authenticity of media and information we encounter.

# [Evolution of Deepfake Generation Techniques](#toc.xhtml_s99a)

Computer vision is a field of artificial intelligence that enables computers to analyze and understand visual data from images and videos. It allows computers to extract information from visual data. Computer vision involves the use of large volumes of data to train machine learning models to identify patterns.

Research in computer vision has a long history. In 1997, computer vision researchers used machine learning to create a program that could change the lip movements of a person in a video clip to make the person appear to speak something other than what the person was saying in the original clip.

During the mid-2010s, researchers started using deep neural networks for computer vision tasks like face recognition and image classification. In 2013 and 2014, when variational autoencoder (VAE) (Kingma & Welling, 2013), generative adversarial networks (GAN), and architectures were introduced, deep neural networks began to be used for the generation of image and video content, and with this began the era of synthetic content.

In deepfake images/videos, the identities of real people can be changed with those of the victims of deep faking using two primary techniques – replacement and reenactment. Replacement or a face swap means to replace the face of one person with that of someone else. This changes the identity of the person in the manipulated image or video. Reenactment is manipulation in which the identity of the person remains the same, but their actions/speech/expressions are changed by copying those of another person. In 2015, LSTM deep neural network (Shimba, Sakurai, Yamazoe, & Lee, 2015) was used for the task of facial reenactment.

The term “deepfake” emerged in 2017 when a Reddit user created a page named “r/deepfakes” ([www.vice.com](http://www.vice.com), 2017) on which he shared porn videos created using AI technology. These videos featured deepfakes of many celebrity film stars. Soon this page was taken off the air; however, the explosion of deepfakes had already begun.

In 2017, conditional adversarial networks were used to create a general-purpose solution (pix2pix) for image-to-image translation (Isola, Zhu, Zhou, & Efros, 2017). These networks not only learned the mapping from an input image to an output image but also learned a loss function to train this mapping. With this approach, researchers could synthesize photos from label maps, reconstruct objects from edge maps, colorize images, and more.

In 2018, researchers introduced conditional generative adversarial networks and semantic label maps to generate photo-realistic images in high resolution (Wang et al., 2018).

In 2019, researchers introduced models for transferring body movements from one person to another with videos collected from the internet (Zhou, Wang, Fang, Bui, & Berg, 2019). In this approach, researchers used a single video to train a model to generate videos of the person featured in this video, combining it with the target motion styles of other people from other videos. The approach used two generative networks - one for generating a foreground photo-realistic image in target poses and the other for combining this foreground with the appropriate background incorporating features like shadows, reflections, and more.

Since then, it has become quite easy and accessible to generate fake content or to manipulate authentic content with the use of openly available apps built using deep learning techniques. With a computer equipped with a graphics processing unit (GPU) and open-source freely available software, anyone can create deepfakes.

# [Generation of Deepfakes](#toc.xhtml_s100a)

Creation of deepfakes usually involves the following steps (how-easy-is-it-to-make-and-detect-a-deepfake, 2022):

1.  Collecting data for source and target media. For deepfake video creation, it means a collection of video clips of the source video and those of the target video. The duration of both the source and the target video clips should be several minutes long. There must be similarity in source and target videos; otherwise, the video or image created by mixing the source and target videos will show obvious signs of manipulation.
2.  Splitting of source and target videos into frames.
3.  Identification of faces through face landmarks within frames of source and target video frames.
4.  A deep neural network model like an encoder/decoder network is trained on an aligned set of faces from source and target video frames. Batches of aligned and masked faces from these videos are given as input to the same encoder network. The encoder learns the lower dimensional latent representation of all input faces. These latent representations are passed to two separate decoders. The decoders try to recreate the source and the target videos separately from the latent representations.

    Faces generated by the decoder are compared against the original faces to compute loss. The loss is back propagated to update the weights of the encode-decoder network. This learning goes on for a fixed number of epochs or till when the loss is acceptable.

5.  Now the trained deep neural network can be used for the creation of deepfakes. For example, to swap faces in two video frames, the aligned masked input face from one frame is input to the encoder, and the encoder has already learned latent representations of faces from source and target videos. When the output of the encoder is sent to the decoder of B, it will generate a frame containing a face that is swapped with the face of the input frame.
6.  Finally, the output frames are post-processed to remove any obvious artifacts, correct the mistakes like color inconsistencies and others, and combine them into an output video in which the faces of people have been swapped with faces in target videos (used during training). There are many tools available to perform post-processing on the AI-generated videos.

Training of complex AI models for generating high-quality deepfakes requires significant computational power. Limited resources can lead to lower-quality results, with artifacts or inconsistencies in the final product.

Besides compute requirements, the quality of deepfake media generated depends on the following factors:

*   Quality and quantity (duration in minutes) of training videos including source and target video clips. For generating a realistic deepfake, the generative model requires a massive amount of visual information about the target person (facial expressions, skin texture, lighting variations). Low-resolution or limited training data can lead to blurry, unnatural-looking deepfakes.

    The training data should encompass a variety of poses, expressions, lighting conditions, and angles the target person might be in. A diverse dataset allows the AI to generalize better and create convincing deepfakes in different scenarios.

*   Architecture of the deep neural network, such as depth, number of latent nodes, encoding, and decoding dimensions. More sophisticated models can capture finer details and nuances, leading to more realistic deepfakes. However, these models require more computational power and training time.
*   Hyperparameters, such as the number of epochs of training, learning rate, loss function, and the training algorithm can significantly impact the quality of the final output.
*   Specific techniques used to manipulate the source video and impose the target person’s face can affect quality. More advanced techniques that address subtle details like eye movement, blinking patterns, and head pose can create a more convincing deepfake. It is important to ensure smooth transitions between frames in the deepfake video. The use of post-processing techniques to remove inconsistent lighting, jerky movements, or unnatural blinking patterns can significantly improve the quality of the final output.

# [Tools for Deepfake Detection](#toc.xhtml_s101a)

The tools for the detection of deepfake media are available both as paid commercial products or services and as open-source implementations. Let us look at some commercially available and open-source tools for deepfake detection.

# [Few Commercial Tools for Deepfake Detection](#toc.xhtml_s102a)

1.  Sensity (Sensity, 2024) is an online platform for deepfake detection for images, audio, and video. It can identify face swap, face reenactment, GAN-generated human faces, synthetic audio, lip sync, and AI-generated images. It also provides services like ID document verification, face recognition, liveness detection, prevention of deepfake injection in KYC services, and AI-powered forensic analysis on images, video, and audio.
2.  Microsoft’s Video Authenticator (Microsoft Blog, 2020) can analyze still photos or videos and give a confidence score about the media being manipulated by AI. For a video, the Microsoft Video Authenticator does a frame-by-frame analysis and provides the confidence score for the authenticity of each frame in the video. The criteria used include the analysis of blending boundary or the grey scale elements in the frames as well as the subtle fading patterns that are not easily detected by the human eyes.

    Intel’s FakeCatcher (Intel, 2022) uses face recognition and landmark detection algorithms implemented using the OpenCV library to detect deepfake videos with remarkably high accuracy in real-time.

    While deep learning-based detection techniques analyze raw data to identify signs of manipulation, FakeCatcher analyses clues of authenticity in real videos; for example, the presence of signs of blood flow (change in color of veins) in the pixels of a sequence of video frames. These blood flow signals are collected from all over the face and translated by algorithms into spatiotemporal maps. These maps can then be used to classify a video as real or fake.

3.  Sentinel.AI (Sentinel AI, 2024) is an AI-based platform on which you can upload digital media through their website or API, it analyses your media for AI manipulation and provides a detailed report with visualization of the manipulated regions in the media.
4.  BlackBird.AI (Blackbird.AI, 2024) uses machine learning along with human intelligence to verify the authenticity of media with an accuracy of 98%. You can use it via API.
5.  Pindrop (Pindrop Security, 2024) is a solution for the detection of deepfake voice and audio. It provides authentication, anti-fraud services for call centers, IoT and consumer devices security for automotives and smart homes, as well as mobile app voice ID+ security.
6.  AI OR NOT (AI OR NOT, 2024) is a solution for the detection of deepfake images and audio for businesses and individuals. It can be used for identity verification, verification of political ads and smear campaigns, anti-money laundering compliance, customer verification and verification of insurance claims, and document verification.
7.  HyperVerge (HyperVerge, 2024) is a tool for identity verification, face recognition, and robust liveness checks.
8.  AI Voice Detector (AI Voice Detector, 2024) is a tool to identify deepfake voices. You can use it through a browser extension or by uploading an audio file to their website.
9.  Deepware (Deepware, 2024) is an online platform for the detection of deepfake videos. You can upload a video or a link to your video to scan it for being a deepfake.

    ![](images/Figure6.1.jpg)

    **Figure 6.1:** Sensity AI is a Commercial Tool for Deepfake Detection

# [Few Opensource Tools for Deepfake Detection](#toc.xhtml_s103a)

*   Deepstar (Deepstar Github, 2024) is a toolkit to build, evaluate, and enhance techniques for the detection of deepfake videos. You can access the GitHub repository for Deepstar at: [https://github.com/zerofox-oss/deepstar](https://github.com/zerofox-oss/deepstar) (accessed on 24.5.2024).
*   Fake Detection Tool (FDT) (Raj, Mathew, & Mondal, 2023) uses various manipulation techniques for the detection and visualization of deepfakes. It is also integrated with X.com (Formerly Twitter) for streaming facial image posts based on hashtags. As it output, it provides a dataframe with statistics of virality, sentiments, and more. The tool has been trained on a wide range of large-scale datasets and is capable of robust deepfake detection.

    You can access the GitHub repository for FDT at:

    [https://github.com/ElsevierSoftwareX/SOFTX-D-22-00358](https://github.com/ElsevierSoftwareX/SOFTX-D-22-00358) (accessed on 24.5.2024).

*   MesoNet (Afchar, Nozick, Yamagishi, & Echizen, 2018) is an open-source implementation for efficient detection of face tampering in videos. It uses a deep learning architecture with two neural networks. Both networks have a small number of layers to focus on the mesoscopic properties of the video frames. You can access the GitHub repository of MesoNet at: [https://github.com/DariusAf/MesoNet](https://github.com/DariusAf/MesoNet) (accessed on 24.5.2024).
*   Deepfake-O-Meter (Li et al., 2021) is an open platform integrating several state-of-the-art deepfake detection methods, developed by the University of Buffalo Media Forensics Lab (UB MDFL). As a user, you can use it for analysis of any deepfake media with multiple state-of-the-art detection algorithms. The results are delivered securely and privately.

    As a developer of deepfake detection algorithms, you can use the API to wrap individual algorithms and run them on a remote machine. As a researcher of digital media forensics, you can use it as an evaluation/benchmarking platform to compare the performance of several algorithms on the same input.

    You can find it at: [https://github.com/yuezunli/deepfake-o-meter](https://github.com/yuezunli/deepfake-o-meter) (accessed on 24.5.2024).

    CNNDetection (Wang, Wang, Zhang, Owens, & Efros, CNN-generated images are surprisingly easy to spot...for now, 2020) is a detection software for deepfake images generated using a CNN model irrespective of the architecture or the dataset used to create the images. The detection model is trained on images generated from ProGAN and evaluated on fake images generated using 11 CNN architectures

    You can find the GitHub repository of this system at:

    [https://github.com/peterwang512/CNNDetection](https://github.com/peterwang512/CNNDetection) (accessed on 25.5.2024).

*   NPR-DeepfakeDetection (Tan et al., 2023) is a deep learning model trained on ProGAN for the detection of deepfake images. It achieved a detection accuracy of 92.8% on deepfake images generated using 28 generation models.

    You can see a demo of this system here and visit its GitHub code at: [https://huggingface.co/spaces/tancc/Generalizable_Deepfake_Detection-NPR-CVPR2024](https://huggingface.co/spaces/tancc/Generalizable_Deepfake_Detection-NPR-CVPR2024) (accessed on 25.5.2024), [https://github.com/chuangchuangtan/NPR-DeepfakeDetection](https://github.com/chuangchuangtan/NPR-DeepfakeDetection) (accessed on 25.5.2024).

*   PyDeepFakeDet (Wang et al., 2022) is an integrated and scalable tool for the detection of deepfakes. It provides the deepfake detection models and interfaces for the training and evaluation of new deepfake detection models.

    You can find the GitHub repository of this tool at: [https://github.com/wdrink/PyDeepFakeDet](https://github.com/wdrink/PyDeepFakeDet) (accessed on 25.5.2024).

![](images/Figure6.2.jpg)

**Figure 6.2:** PyDeepFakeDet Deepfake Detection Tool at GitHub

# [Techniques for Deepfake Detection](#toc.xhtml_s104a)

A deepfake detection system uses an AI model to identify inconsistencies and artifacts in a media that may indicate manipulation by another AI model.

Earlier deepfake detection systems used statistical methods and machine learning algorithms, such as Support Vector Machines, Random Forests, K-Nearest Neighbours, and more to classify media. However, deep neural networks have been more successful in the task. This is because of the higher modeling powers of the deep neural networks with different architectures, availability of large publicly accessible datasets, and availability of high-power computing through GPUs and other high-performance computing systems. These factors have led to the evolution and sophistication of deepfake generation techniques as well as of the techniques for deepfake detection.

These machine learning models are binary classifiers that learn the distinguishing patterns (features) in the real and the deepfake media and then use the learned patterns to distinguish them. The deep learning-based detection models are trained on massive datasets comprising of both authentic and deepfake media. Such datasets are known as deepfake datasets. Besides the training datasets, we also need benchmark datasets for the validation of detection models.

While earlier methods of deepfake detection focussed on capturing physiological inconsistencies, such as the absence of an eyeblink in a video, more recent methods focus on these physiological inconsistencies, features like head poses, speaking-action patterns, and a combination of these. In addition to these, the recent methods also search for potential tell-tale signs of AI-based manipulation of the media. The data-driven deepfake detection methods using deep learning are efficient at learning the intricate features and patterns in the input media and these methods have a higher generalizability.

A significant advantage of deep learning-based methods is the automatic feature extraction that happens in the initial few layers of the deep neural network. This enables deep learning-based detection methods to identify the patterns and features in the media, which may not be easily captured with manual feature engineering.

Automatic feature extraction in the initial layers of a deep neural network is one of the reasons that the deep learning-based deepfake detection models demonstrated superior performance for the task. Another reason for better performance of deep learning-based deepfake detection methods is the use of a deeper neural network and massive training datasets, which enables the neural networks to learn the nuances of the real and fake data better.

The quality and size of training, validation, and test data are crucial for building robust deepfake detection models. Appropriate techniques for data cleaning, analysis, and preparation along with augmentation techniques are employed to ensure the quality of the datasets. Besides this, the datasets must be diverse and bias mitigation strategies need to be applied to make the results of deepfake detection fair. To keep the detection systems up to date, it is important to keep the training datasets recent and diverse besides improving the architecture of the detection model. That is, the detection model must train on a wide variety of deepfakes, which are representative of diverse ethnicities, geographical locations, lighting conditions, and deepfake generation techniques.

A deepfake detection system that is useful in real-life usages must be robust, interpretable, and generalizable. Next, let us look at a few prominent deep neural architectures used for building deepfake detection systems.

# [Convolutional Neural Networks](#toc.xhtml_s105a)

Convolutional neural networks (CNN) (Lecun, Bottou, Bengio, & Haffner, 1998) is an architecture of deep neural networks that is suitable for the use of media types like images and time-series data. Images can be thought of as a two-dimensional grid of pixel values. These media types possess two special characteristics: Spatial Locality and Translation Invariance. A CNN can also work with inputs with varying spatial dimensions; for example, a set of images with different widths and heights.

Consider an image containing a specific object like a human face; in a human face, a set of pixels with specific properties will usually be in close neighborhood. For example, the group of pixels representing eyes or mouth. This is called as spatial locality. Similarly, the pattern of pixels and their relative positions representing the human face will be the same, no matter where in the image the human face is present. This is known as translational invariance. When trained, convolutional neural networks use these properties of images to detect subtle inconsistencies in pixel patterns in the deepfake images and video frames.

CNNs-based models are effective in extracting spatial relationships from images and video frames. This makes these models useful for detecting spatial inconsistencies that might be present in manipulated or deepfake media.

Common CNN-based architectures used for the task of deepfake detection include – VGG16 (Simonyan & Zisserman, 2014) (Li & Lyu, 2018), ResNet (He, Zhang, Ren, & Sun, 2015) (Li & Lyu, 2018), XceptionNet (Tolosana, Romero-Tapiador, Fierrez, & VeraRodriguez, 2021), HRNet (Wang et al., 2020), EfficientNetB7 (Tan & Le, 2019). XceptionNet architecture uses depth-wise separable convolutions for detecting deepfake images. VGGNet variants, VGG-16 and VGG-19, are also used for the task.

**Basic architecture of a convolutional neural network:**

![](images/Figure6.3.jpg)

**Figure 6.3:** Architecture of a Basic Convolutional Neural Network

# [Layers in a Convolutional Neural Network](#toc.xhtml_s106a)

The typical convolutional neural network is composed of three stages: the convolutional stage that produces a set of linear activations, the non-linear activation stage that applies a non-linear activation like Rectified Linear Unit (ReLU) to the output of the previous stage, and the pooling stage. The output from the pooling layer is then passed on to the fully connected layer for classification.

# [Convolutional Layer](#toc.xhtml_s107a)

The convolution layer applies a mathematical operation known as **convolution** on the input data. Convolution operation (Courville, Goodfellow, & Bengio, 2016) combines two functions (often known as a signal and a filter or as input and a kernel) to produce a new function that captures overlapping features between the input and the kernel. The convolutional layers together with pooling layers are the feature extractors that extract progressively more informative features from the input data.

Convolution operation captures how well the filter matches the input at various positions in the input. The output is a weighted and smoothed estimate of the original input and of often known as a feature map. The input to a CNN is typically a multidimensional array of numerical data representing the pixel values of an image in RGB channels. A multidimensional array is also known as a tensor. The kernel also is a multidimensional array of weights often learned using a learning algorithm. However, the dimensions of the kernel are often much smaller than that of the input.

The kernel slides across the input data, performing elementwise dot product at each location. This dot product produces a feature map that highlights the presence of specific features in the input that the kernel is meant to detect. Often a CNN uses multiple kernels, each for detecting a different feature. For example, a kernel may be for detecting edges, another for detecting textures, and another for detecting a specific shape. By applying multiple filters with diverse patterns, the convolutional layer builds a rich set of feature maps, each representing the activation of a particular feature across the input.

The kernels are learned during the training of the CNN, which means the network adjusts the weights of these kernels to optimize their ability to identify relevant features for the specific task; for example, recognizing objects in images.

CNN can work with input sizes of different dimensions. For example, an input dataset containing images of different width and height. For such inputs, the kernel is applied different number of times depending on the size of the input.

While traditional neural network layers multiply the input matrix by the weight matrix, enabling every output unit to interact with every input unit, CNN has sparse interactions as the size of the kernel is smaller than the input.

For example, an image input has a dimensionality of 512x512 pixels, and the kernel is of size 8x8. With this small kernel, we can detect features like edges in the input image by convolving the kernel with the input image and sliding it across the image from left to right, top to bottom. As CNN has smaller kernel sizes, a smaller number of parameters need to be stored and hence the memory requirements are smaller.

Unlike a traditional neural network where every neural-input connection has a unique weight, CNN shares the same parameters for than one function in a model, that is, it has tied weights. Each element in the kernel is used at every position in the input except at the boundaries. Thus, only one set of values needs to be learned for one kernel, further reducing the memory requirement and the computational complexity of the CNN.

Parameter sharing also affords the property of **equivariance to translation** to the layers of a CNN. This means that as the input changes, the output changes similarly.

# [Pooling](#toc.xhtml_s108a)

The output of the convolutional layer is passed through the pooling layer which reduces the dimensionality of its input. A pooling function is often a summary statistic function like max(), min(), or avg(), which is applied to a group of nearby values. Thus, pooling layer applies dimensionality reduction to the feature maps learned during convolutional operations.

In addition to dimensionality reduction, the pooling operation also builds translational invariance in the network.

Based on the type of summary statistic used, the pooling is of three types – max pooling, min pooling, or average pooling.

Max pooling returns the maximum value present within a small rectangular grid of neighboring values in the input of the pooling layer. L2 norm pooling returns the L2 norm of the values in the small rectangular grid of neighboring values, and average pooling returns the average or a weighted average value of neighboring values in a rectangular grid. This reduces the spatial dimensions (width and height) of the data, making the network more computationally efficient and less prone to overfitting.

All types of pooling improve the translation invariance of the input. This means that translation of the input by a small amount does not change the values of most of the pooled outputs. Translation invariance is useful in feature detection tasks, for example, in tasks like face detection in an image.

Pooling enables a CNN to work with inputs of varying sizes. Even though the size of input images may differ, the classification layer of the CNN requires its input to be in a fixed size. Pooling layer accomplishes this by varying the size of an offset between pooling regions so that the classification layer always receives the input of the same size.

# [Fully Connected Layer](#toc.xhtml_s109a)

The fully connected layer in a CNN takes as input the output of the last pooling layer, which is typically flattened into a one-dimensional vector. Each element of this flattened vector is connected to every neuron in the FC layer. This creates a dense interconnection between all features.

Through this dense network of connections, the FC layer performs a complex linear transformation on the features, allowing the network to learn higher-level, abstract representations of the input data and perform the classification. Fully connected layers lose the spatial information of the input data because they operate on a flattened representation.

A fully connected layer takes the processed features and maps them to the desired number of output classes. For example, in image recognition, the final FC layer might have neurons corresponding to different object categories (dog, cat, and more). FC layers can also be used for regression tasks, where the output is a continuous value instead of a class label.

Fully connected layers are usually placed towards the end of a CNN architecture, after the convolutional and pooling layers have processed the input data. In practice, CNNs often have multiple FC layers stacked on top of each other. Each layer further refines the features learned by the previous layer. This allows the network to build increasingly complex representations of the input data.

Therefore, the fully connected layer of CNN acts as the decision-making unit. It leverages the rich feature maps generated by the convolutional layers to make a classification or prediction based on the learned patterns in the input data. They work within a larger feature extraction architecture of a CNN inputting pre-processed, flattened data, learning high-level, task-specific representations, and producing results of the CNN.

# [XceptionNet Architecture](#toc.xhtml_s110a)

Xception (Chollet, 2017) is an architecture of deep convolutional neural network implementing depth-wise separable convolutions. A depth-wise separable convolution is a depth-wise convolution followed by a point-wise convolution. This architecture is inspired by the Inception (Szegedy et al., 2015) architecture, which uses Inception modules instead of simple convolutional layers.

A simple convolution layer in a CNN learns filters in a three-dimensional space with two spatial dimensions (width and height) and a channel dimension. The fundamental hypothesis used by the Inception module is that the cross-channel correlations and the spatial correlations in image data are independent of each other and it is better to map them independently.

The Inception module explicitly factors this process of learning filters into a series of operations that perform cross-channel correlations independently of the spatial correlations in the input image data. This simplifies the task and improves efficiency.

Inception first computes at cross-channel correlations using a set of 1x1 convolutions, mapping the input data into 3 or 4 separate spaces that are smaller than input space and then maps all correlations in these smaller 3D spaces using 3x3 or 5x5 convolutions.

Xception module uses the hypothesis that the mapping of cross-channel correlations and spatial correlations in feature maps of CNNs can be fully decoupled. This hypothesis is a stronger version of the hypothesis used by the Inception architecture, so this architecture is named as Extreme Inception or Xception.

Xception first uses a 1x1 convolution to map cross-channel correlations and then maps the spatial correlations of every output channel. It is a depth-wise convolution, which means a spatial convolution performed independently over each channel of an input, followed by a pointwise convolution, that is, a 1x1 convolution, which projects the channel’s output by the depth-wise convolution onto a new channel space.

Depth-wise separable convolutions perform channel-wise spatial convolution first and then 1x1 convolution is performed. In depth-wise separable convolutions, non-linearities are not implemented.

In depth-wise separable convolution, we apply a convolution of size d x d x 1, that is, we do not make the convolution computation over all the channels of input but only 1 by 1\. Depth-wise convolution is followed by point-wise convolution, which operates a classical convolution with 1 x 1 x N over the result returned by the depth-wise convolution.

Original Xception architecture had 36 convolutional layers forming the feature extraction base of the network, with one or more fully connected layers before the final logistic regression layer. The 36 convolutional layers were structured into 14 modules, all of which had linear residual connections around them, except for the first and last modules.

Xception architecture is a linear stack of depth-wise separable convolution layers, with residual connections making the architecture easy to define and modify.

![](images/Figure6.4.jpg)

**Figure 6.4:** Xception Architecture
**Source:** (Chollet, 2017)

# [Recurrent Neural Networks](#toc.xhtml_s111a)

A recurrent neural network (RNN) (Rumelhart, Hinton, & Williams, 1985) is a deep learning architecture used with sequential data like text, audio, and video or for time series data. Sequential data often has temporal dependencies, that is, the components are interdependent and interrelated based on semantics and syntactic rules. For example, the words to be used later in a valid sentence in a natural language like English depend on the words used earlier in it. RNNs are often used for natural language processing tasks like language translation, speech recognition, and image captioning.

![](images/Figure6.5.jpg)

**Figure 6.5:** An Unrolled RNN, the outputs at each time step depend on input at that step and the hidden activations received from the previous step

Contrary to the traditional deep neural network architecture which assumes that the inputs and outputs are independent of each other, RNN allows previous outputs to be used as inputs to capture the temporal dependencies in data. This means, when deciding about the current output, an RNN considers the previous inputs along with the current input. This is possible through the use of hidden states, which allow the information from the previous input to influence the current input and output.

Thus, RNN has some memory of past input. However, this is a short memory. It remembers the short-range dependencies only. In the case of a natural language sentence with long-range dependency, RNN fails. For example, this sentence,

**“The man who the woman with the green hat met yesterday speaks French.”**

In the preceding sentence, the subject for the verb “speaks” is far away from it. RNNs struggle with such sentences with long-range dependencies.

RNN architecture differs from the traditional feed-forward neural network architecture in more ways. In the RNN architecture, the layers share parameters that are learned using backpropagation through time (BPTT). BPTT sums errors at each time step. This is contrary to the conventional feed-forward neural network, which uses backpropagation algorithm for learning and does not sum errors as the parameters are not shared across each layer. Because of this summing of errors, RNNs are prone to the problems of exploding gradients and vanishing gradients.

These problems of vanishing and exploding gradients can be overcome with the use of advanced architectures like the Transformer architecture. RNN architecture variants, like Long Short-Term Memory (LSTM), can learn long-term dependencies in the input data. This helps LSTMs prevent the problem of vanishing gradient that is present in plain RNNs.

For the task of deepfake detection, RNN variants like LSTMs can be used for analysis of video sequences to identify temporal inconsistencies and thus detect manipulation. The researchers have used a hybrid of CNN and LSTM architectures to build a deepfake video detection system (Guera & Delp, 2018).

This convolutional LSTM architecture used a CNN for extraction of frames from videos and then used LSTM for temporal analysis of frame sequences. For a sequence of frames from the test video, the model obtained a set of features generated by the CNN from each frame. Then, these features were analyzed by the LSTM for temporal inconsistencies. The output is the likelihood of the test video being a deepfake or not.

![](images/Figure6.6.jpg)

**Figure 6.6:** Convolutional LSTM Architecture for Video Deepfake Detection

# [Generative Adversarial Networks](#toc.xhtml_s112a)

Generative adversarial network (GAN) (Goodfellow et al., 2014) is a deep learning architecture that employs the principle of adversarial training to learn the correct probability distribution of the training data. GAN architecture consists of two neural networks – the generator and the discriminator. These two neural networks act like two adversaries in the game of two-player minimax, trying to outdo one another.

Generator network tries to capture the probability distribution of the training data, it then samples from this estimated distribution to create (fake) a data sample and passes it to the discriminator for recognition. The discriminator’s task is to estimate the probability that a data sample it receives belongs to real training data rather than the distribution estimated by the generator, that is, the discriminator must discriminate between the real and the fake data samples.

During GAN training, the generator is trained to maximize the probability that the discriminator makes a mistake, that is, fails to recognize a fake, and the discriminator is trained to maximize the probability of correctly classifying real and fake data samples.

This is analogous to a two-player game of minimax. In this game, the two players are a maximizer and a minimizer. Maximizer aims to achieve the highest score and the minimizer aims to minimize the score of the maximizer, thus acting like adversaries with contrary goals. The minimax algorithm considers both players’ perspectives when making decisions. It explores all game paths from the current state, simulating the opponent’s best moves at each step. This allows the maximizer to choose the action that leads to the highest score achievable, considering the minimizer’s best efforts to minimize it.

Let G represent the generator neural network with parameters *θ[g]*, D represent the discriminator neural network with parameters θ[d], and *x* represent a data sample. Generator learns a distribution *p[g]* over data *x.* The generator uses a prior on input noise variables *p[z](z)* to learn this distribution. Then, it generates a data sample from z as G(z; *θ[g]*). Discriminator D(x; θ[d]) produces a scalar output D(x), representing the probability that x came from real training data rather than the distribution estimated by the generator, *p[g.]*

Discriminator is trained to maximize the probability of assigning correct labels to all data samples (log(D(x)), and generator is simultaneously trained to minimize the probability that the discriminator correctly classifies the samples generated by the generator (log(1-D(G(z))).

That is, the discriminator is the maximizer, and the generator is the minimizer of this adversarial game of GAN.

The overall value function for this GAN, V(G,D) is defined as in Equation 6.1 (Goodfellow et al., 2014):

![](images/144.jpg)

*[Figure 6.7](#c06.xhtml_fig6_7)* shows the architecture of a GAN:

![](images/Figure6.7.jpg)

**Figure 6.7:** GAN Architecture Consisting of the Generator and the Discriminator

GANs are used to both create and detect deepfakes. Deepfake detectors based on GANs use the discriminator neural network to distinguish between real and fake media leveraging the adversarial training.

GAN models used for deepfake detection include CycleGAN, which is used for deepfake image detection. DeepFakeDetector GAN is a custom GAN architecture for deepfake detection. GANs can be trained to identify subtle artifacts like irregularities in facial movements, lip-syncing, or audio patterns introduced during the deepfake creation process.

# [Variational Autoencoders](#toc.xhtml_s113a)

Variational Autoencoders (VAEs) are a stochastic generative neural network architecture consisting of two separate neural networks. The encoder network learns a compressed representation (latent space) of the inputs capturing the statistical properties of the input in the form of probability distributions. The decoder network attempts to reconstruct the original input from the latent representations.

![](images/Figure6.8.jpg)

**Figure 6.8:** A pair of encoder-decoder blocks

In an encoder-decoder architecture, the encoder takes the training images as input, captures key features like facial structure, expressions, lighting conditions, and more, and converts this information into a lower dimensional representation(a latent space). The decoder uses the latent representations to generate data resembling the current input image and the latent representations learned by the appropriate encoder.

![](images/Figure6.9.jpg)

**Figure 6.9:** Generation of a fake face by combining latent features of Input Face 1 and a decoder trained on Output Face 1

Unlike traditional autoencoders, the latent space of the VAEs is in the form of a probability distribution, which allows the encoder to have more efficient representation learning and the decoder to generate more realistic and diverse outputs since the probabilistic latent representations also capture the inherent variations within input data. That is, unlike regular autoencoders, VAEs introduce randomness in the encoding process.

In the context of deepfake detection, VAEs can be used for unsupervised anomaly detection in scenarios where the labeled data is scarce and supervised classification methods are not effective.

OC-FakeDect (Khalid & Woo, 2020) is a one-class variational autoencoder with an additional encoder structure for training only on normal data. The one-class approach assumes all the training data to belong to only one class (“normal”). Any data not matching the class of training data is classified as anomalous.

This model has achieved good accuracy for the task of deepfake detection. This is a generalizable approach to deepfake detection as it only needs human images as input. VAEs excel at learning the underlying structure of data, such as faces in images.

# [Capsule Networks](#toc.xhtml_s114a)

Capsule Networks (Hinton, Krizhevsky, & Wang, 2011) are a deep neural network architecture that can capture spatial hierarchies in data. They are used to detect intricate details and spatial relations more effectively and hence can be used to detect various kinds of spoofs like replay attacks from printed images, recorded videos, or computer-generated videos (Nguyen, Yamagishi, & Echizen, 2018).

Capsule networks are a deep learning architecture that can improve pose estimation in input by combining the strengths of traditional methods like histogram of oriented gradients (HOG) and spatial pyramids with the learning capabilities of CNN for the task of object recognition and precise spatial relationship detection.

In the capsule networks, the neurons are replaced with capsules. The capsules perform complex internal computations on inputs and generate a small vector with richer information as output. Each capsule learns to recognize a specific visual entity within a limited range of viewpoints and deformations.

The output vector includes two parts:

*   **Probability of Presence**: This value indicates the likelihood of the entity being present, and it is viewpoint-invariant within the capsule’s domain.
*   **Instantiation Parameters**: This set of values captures the specific pose, lighting, and deformation of the entity relative to a standard form. These parameters are “equivariant,” meaning they change proportionally with viewpoint changes.

Thus, capsule network captures not only the presence of an object in an input image or video frame but also its specific characteristics and pose. Capsule networks perform a simple part-based recognition. The ability of capsules to output explicit pose information allows for a straightforward method to recognize objects by recognizing their constituent parts and their spatial relationships.

Capsules establish a part-whole hierarchy in the input. For establishing a part-whole hierarchy using capsules, the lowest-level capsules need to extract explicit pose parameters directly from the image data (pixel intensities). Providing the capsule network with non-visual information about the image transformations during training helps it effectively learn to extract pose parameters.

This information can be provided by including additional data channels alongside the image data that specify the transformations applied. First-level capsules in a capsule network need to learn to convert raw pixel intensities into a representation that captures the pose of visual entities in the image.

Transforming autoencoders (TAE) are special types of neural network architecture used to train the first level of capsules in a capsule network. They convert raw image data (pixel intensities) into a representation that captures the pose of visual entities in the image.

Each capsule has two sets of units:

*   **Recognition Units**: These hidden layer units compute the horizontal position (x), vertical position (y), and probability (p) of the visual entity being present in the image.
*   **Generation Units**: These units calculate the capsule’s contribution to the transformed image based on the position values (x+Δx and y+Δy) and probability (p). Inactive capsules (p close to 0) have no effect on the output.

The TAE is trained using pairs of images – an original image and a shifted version of the same image (with known horizontal and vertical shifts, Δx and Δy). The TAE learns to associate the pixel intensities in the original image with the corresponding positions of visual entities in that image. The additional input of known horizontal and vertical shifts helps the TAE understand how these positions change when the image is shifted.

*[Figure 6.8](#c06.xhtml_fig6_8)* shows three capsules of a transforming auto-encoder that models the translations. These three capsules in the figure have three recognition and four generation units. The network learns the weights on the connections through backpropagation of loss between the actual and target outputs.

![](images/Figure6.10.jpg)

**Figure 6.10:** Capsule Network consisting of three capsules of transforming auto-encoder
**Source:** (Hinton, Krizhevsky, & Wang, 2011)

# [Attention Mechanism](#toc.xhtml_s115a)

Attention mechanism (Vaswani et al., 2017) is a computational technique used in deep neural networks that allows the neural networks to selectively focus on important parts or aspects of the input data. It assigns weights known as attention scores to different parts of the input. These attention scores capture the relative relevance of the input to the current task.

The attention weights are calculated based on a comparison between the current element of the input and all other elements in the input sequence or the data structure. These scores are typically normalized using a SoftMax function, resulting in a probability distribution over the input elements, signifying their relative attention.

As the attention mechanism allows models to focus on important parts of the input data, they enable the models to handle long-range dependencies in sequential data, overcoming the limitations of models like RNN. Attention mechanism has helped significantly improve the model performance in tasks involving large and complex datasets.

For the task of deepfake detection, the attention mechanism allows the neural network to focus on the specific regions or features of an input image/video frame or a sequence of video frames that may represent the artifacts introduced during deepfake creation. These artifacts may be inconsistencies in lighting, blur around regions like neck where usually face swap takes place, or unnatural eye movements and irregular eye blinks.

Attention scores can dynamically vary for each pixel of the input representing the model’s belief in how relevant that element is for the task of identifying a deepfake. This is unlike conventional neural networks like CNN where the weights are applied uniformly across the entire input.

By focussing on areas with a high attention score, the model can extract more meaningful features (Nguyen, Yamagishi, & Echizen, Exploring Self-Supervised Vision Transformers for Deepfake Detection: A Comparative Analysis, 2024) from such high-attention regions that can help it classify a deepfake more accurately (Khormali & Yuan, 2021). Attention mechanism can potentially adapt to various deepfake generation methods by focusing on specific artifacts that each technique introduces in the fakes produced by it.

Transformer model (Vaswani et al., 2017) is a deep neural network architecture that relies on the attention mechanism (self-attention) to capture relationships between the elements of its inputs.

# [Transformer Model](#toc.xhtml_s116a)

Transformer deep neural network uses self-attention mechanism to focus on relevant parts of its input. These models have revolutionized the field of natural language processing and are now being applied to image and video analysis.

Transformers with attention mechanisms are being used to enhance the performance of deepfake detection models by enabling them to focus on specific parts of an image or video sequence that are more likely to contain manipulation artifacts.

Transformers follow an encoder-decoder architecture. The encoder usually processes the input sequence and generates a compressed representation of the input, capturing the relevant information essential for the task. The decoder uses this encoded information to generate the output based on the task.

Unlike architectures like CNN, transformers can focus on long-range dependencies in a sequence of video frames and identify artifacts of AI-based deepfake generation or manipulation processes spread across multiple frames. These models can not only handle individual video frames but also the features extracted from these frames, enhancing the model’s discriminative power.

Pre-trained vision transformers are being used in the task of deepfake detection. The frozen backbones of these transformers can be used as multi-level feature extractors (Nguyen, Yamagishi, & Echizen, Exploring Self-Supervised Vision Transformers for Deepfake Detection: A Comparative Analysis, 2024) for the task of deepfake detection. Later layers of these models can also be fine-tuned for this task. Self-supervised learning using vision transformers that have been pre-trained for tasks other than deepfake detection can help improve the performance of the deepfake detection task on images and videos.

Another transformer model that is used for video classification is TimeSformer (Bertasius, Wang, & Torresani, 2021). TimeSformer adapts the standard Transformer architecture to video by enabling spatiotemporal feature learning directly from a sequence of frame-level patches. Researchers have suggested that the use of divided attention, where temporal attention and spatial attention are separately applied within each block of the transformer, gives the best accuracy for the task of video classification. TimeSformer can be used for the task of deepfake video detection.

![](images/Figure6.11.jpg)

**Figure 6.11:** Transformer Architecture Image
**Source:** (Vaswani et al., 2017)

# [Conclusion](#toc.xhtml_s117a)

In this chapter, we covered the evolution of deepfake generation technologies and learned about various deep learning architectures and techniques used for the task of deepfake detection. We also covered a few commercial and open-source tools for deepfake detection.

In the next chapter, we will explore different techniques for the detection of deepfake images using Python programming.

# [References](#toc.xhtml_s118a)

*   Afchar, D., Nozick, V., Yamagishi, J., & Echizen, I. (2018). MesoNet: a Compact Facial Video Forgery Detection Network. *arXiv:1809.00888v1*.
*   *AI OR NOT*. (2024). Retrieved from [https://www.aiornot.com/](https://www.aiornot.com/)
*   *AI Voice Detector*. (2024). Retrieved from [https://aivoicedetector.com/](https://aivoicedetector.com/)
*   Bertasius, G., Wang, H., & Torresani, L. (2021). Is Space-Time Attention All You Need for Video Understanding? *arXiv:2102.05095*.
*   *Blackbird.AI*. (2024). Retrieved from [https://blackbird.ai/](https://blackbird.ai/)
*   Chollet, F. (2017). Xception: Deep Learning with Depthwise Separable Convolutions. *IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, (pp. 1800-1807).
*   Courville, A., Goodfellow, I., & Bengio, Y. (2016). *Deep Learning.* MIT Press.
*   *Deepfake Fraud Rises 3000%*. (2023, November 15). Retrieved from The next web: [https://thenextweb.com/news/deepfake-fraud-rise-amid-cheap-generative-ai-boom](https://thenextweb.com/news/deepfake-fraud-rise-amid-cheap-generative-ai-boom)
*   *Deepstar Github*. (2024). Retrieved from [https://github.com/zerofox-oss/deepstar](https://github.com/zerofox-oss/deepstar)
*   *Deepware*. (2024). Retrieved from [https://scanner.deepware.ai/](https://scanner.deepware.ai/)
*   Goodfellow, I. J., Pouget-Abadie, J., Mirza, M., Xu, B., Warde-Farley, D., Ozair, S., … Bengio, Y. (2014). Generative Adversarial Networks. *arXiv:1406.2661v1*.
*   Guera, D., & Delp, E. J. (2018). Deepfake Video Detection Using Recurrent Neural Networks. *15th IEEE International Conference on Advanced Video and Signal Based Surveillance (AVSS)*, (pp. 1-6). Auckland.
*   He, K., Zhang, X., Ren, S., & Sun, J. (2015). Deep Residual Learning for Image Recognition. *arXiv:1512.03385v1*.
*   Hinton, G. E., Krizhevsky, A., & Wang, S. D. (2011). Transforming Auto-encoders. *Artificial Neural Networks and Machine Learning – ICANN 2011\. ICANN 2011.*
*   *how-easy-is-it-to-make-and-detect-a-deepfake*. (2022, March 14). Retrieved from [https://insights.sei.cmu.edu/](https://insights.sei.cmu.edu/): [https://insights.sei.cmu.edu/blog/how-easy-is-it-to-make-and-detect-a-deepfake/](https://insights.sei.cmu.edu/blog/how-easy-is-it-to-make-and-detect-a-deepfake/)
*   *HyperVerge*. (2024). Retrieved from [https://hyperverge.co/](https://hyperverge.co/)
*   *Intel*. (2022, November 14). Retrieved from [https://www.intel.com/content/www/us/en/newsroom/news/intel-introduces-real-time-deepfake-detector.html#gs.9tn5eb](https://www.intel.com/content/www/us/en/newsroom/news/intel-introduces-real-time-deepfake-detector.html#gs.9tn5eb)
*   Isola, P., Zhu, J.-Y., Zhou, T., & Efros, A. A. (2017). Image-to-Image Translation with Conditional Adversarial Networks. *IEEE Conference on Computer Vision and Pattern Recognition.* IEEE.
*   Khalid, H., & Woo, S. S. (2020). OC-FakeDect: Classifying Deepfakes Using One-class Variational Autoencoder. *IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW)*, (pp. 2794-2803). Seattle.
*   Khormali, A., & Yuan, J.-S. (2021). ADD: Attention-Based DeepFake Detection Approach. *Big Data and Cognitive Computing*.
*   Kingma, D. P., & Welling, M. (2013). Auto-Encoding Variational Bayes. *arXiv:1312.6114v11*.
*   Lecun, Y., Bottou, L., Bengio, Y., & Haffner, P. (1998). Gradient-based learning applied to document recognition. *Proceedings of the IEEE* (pp. 2278-2324). IEEE.
*   Li, Y., & Lyu, S. (2018). “Exposing deepfake videos by detecting face warping artifacts. *arXiv:1811.00656*.
*   Li, Y., Zhang, C., Sun, P., Ke, L., Ju, Y., Qi, H., & Lyu, S. (2021). DeepFake-o-meter: An Open Platform for DeepFake Detection. *2021 IEEE Symposium on Security and Privacy Workshops.* IEEE. Retrieved from [http://zinc.cse.buffalo.edu/ubmdfl/deep-o-meter/landing_page](http://zinc.cse.buffalo.edu/ubmdfl/deep-o-meter/landing_page)
*   *Microsoft Blog*. (2020, September 1). Retrieved from [https://blogs.microsoft.com/on-the-issues/2020/09/01/disinformation-deepfakes-newsguard-video-authenticator/](https://blogs.microsoft.com/on-the-issues/2020/09/01/disinformation-deepfakes-newsguard-video-authenticator/)
*   Nguyen, H. H., Yamagishi, J., & Echizen, I. (2018). Capsule-Forensics: Using Capsule Networks to Detect Forged Images and Videos. *arXiv:1810.11215v1*.
*   Nguyen, H. H., Yamagishi, J., & Echizen, I. (2024). Exploring Self-Supervised Vision Transformers for Deepfake Detection: A Comparative Analysis. *arXiv:2405.00355v1*.
*   *Pindrop Security*. (2024). Retrieved from [https://www.pindrop.com/](https://www.pindrop.com/)
*   Raj, S., Mathew, J., & Mondal, A. (2023). FDT: A Python toolkit for fake image and video detection. *SoftwareX*.
*   Rumelhart, D. E., Hinton, G., & Williams, R. J. (1985). *Learning internal representations by error propagation.* San Diego: California: Institute for Cognitive Science, University of California.
*   *Sensity*. (2024). Retrieved from [https://sensity.ai/](https://sensity.ai/)
*   *Sentinel AI*. (2024). Retrieved from [https://thesentinel.ai/](https://thesentinel.ai/)
*   Shimba, T., Sakurai, R., Yamazoe, H., & Lee, J.-H. (2015). Use of deep learning architectures like autoencoders and generative adversarial networks has enabled creation of hyper-realistic fakes that are almost impossible to identify with naked eyes. *IEEE/SICE International Symposium on System Integration (SII).*
*   Simonyan, K., & Zisserman, A. (2014). Very Deep Convolutional Networks for Large-Scale Image Recognition. *arXiv:1409.1556v6*.
*   Szegedy, C., Liu, W., Jia, Y., Sermanet, P., Reed, S., Anguelov, D., … Rabinovich, A. (2015). Going deeper with convolutions. *IEEE Conference on Computer Vision and Pattern Recognition*, (pp. 1-9).
*   Tan, C., Liu, H., Zhao, Y., Wei, S., Gu, G., Liu, P., & Wei, Y. (2023). Rethinking the Up-Sampling Operations in CNN-based Generative Network for Generalizable Deepfake Detection. *arXiv:2312.10461v2*.
*   Tan, M., & Le, Q. (2019). Efficientnet: Rethinking model scaling for convolutional neural networks. *International Conference on Machine Learning.*
*   Tolosana, R., Romero-Tapiador, S., Fierrez, J., & VeraRodriguez, R. (2021). Deepfakes evolution: Analysis of facial regions and fake detection performance. *International Conference on Pattern Recognition, 2021.*
*   Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., … Polosukhin, I. (2017). Attention Is All You Need. *arXiv:1706.03762v7*.
*   Wang, J., Sun, K., Cheng, T., Jiang, B., Deng, C., Zhao, Y., … Xiao, B. (2020). Deep High-Resolution Representation Learning for Visual Recognition. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 3349--3364.
*   Wang, J., Wu, Z., Ouyang, W., Han, X., Chen, J., Lim, S.-N., & Jiang, Y.-G. (2022). M2TR: Multi-modal Multi-scale Transformers for Deepfake Detection. *ICMR.*
*   Wang, S.-Y., Wang, O., Zhang, R., Owens, A., & Efros, A. A. (2020). CNN-generated images are surprisingly easy to spot...for now. *CVPR.*
*   Wang, T.-C., Liu, M.-Y., Zhu, J.-Y., Tao, A., Kautz, J., & Catanzaro, B. (2018). High-Resolution Image Synthesis and Semantic Manipulation with Conditional GANs. *IEEE/CVF Conference on Computer Vision and Pattern Recognition.*
*   *[www.vice.com](http://www.vice.com)*. (2017, 12 12). Retrieved from [https://www.vice.com/en/article/gydydm/gal-gadot-fake-ai-porn](https://www.vice.com/en/article/gydydm/gal-gadot-fake-ai-porn)
*   Zhou, Y., Wang, Z., Fang, C., Bui, T., & Berg, T. L. (2019). Dance Dance Generation: Motion Transfer for Internet Videos. *IEEE/CVF International Conference on Computer Vision Workshop (ICCVW).*

# [CHAPTER 7](#toc.xhtml_c07)

# [Detection of Deepfake Images](#toc.xhtml_c07)

# [Introduction](#toc.xhtml_s119a)

Detection of AI-manipulated or generated images is an important task to combat deception caused by deepfakes.

In this chapter, we will learn about various categories of face manipulation techniques used for the creation of deepfake images. We will cover the active and passive methods of detection of deepfake images with a special focus on deep learning-based deepfake detection. We will see Python code to classify fake and real images.

# [Structure](#toc.xhtml_s120a)

In this chapter, we will discuss the following topics:

*   Deepfake Images
*   Categories of Face Manipulation for Creation of Deepfakes
*   Techniques for Detection of Deepfake Images
    *   Active Methods
    *   Passive Methods
    *   Deep Learning-Based Deepfake Image Detection
*   Building a CNN-Based Deepfake Image Detection System
*   Evaluation Metrics for Deepfake Image Detection

# [Deepfake Images](#toc.xhtml_s121a)

A deepfake image is an image that is manipulated or completely synthesized by using AI, especially using deep learning techniques. A deepfake image often features people who have been digitally manipulated by changing or completely changing their face or body or their surroundings. These usually depict completely fictional individuals or real people in fabricated situations. The aim of creating a deepfake is to make it appear authentic to steal the identity of real individuals, to deceive, to cause harm by spreading misinformation, or just for fun.

Generative deep learning algorithms like Generative Adversarial Networks (GANS) have improved to such a degree that the deepfake images created by these algorithms are almost non-distinguishable to the human eye. This has enabled miscreants to use deepfakes to cause privacy violations and damage reputations, spread false information, cause harm or harassment, commit fraud and blackmail, influence public opinion, and lead to erosion of trust in sources of information.

Several deepfake nudes, especially of women and girls, even young students populate the Web today, similarly fabricated images of celebrities, politicians, and common citizens can be found easily.

Identification and detection of fake images is critically important due to the following reasons:

*   Preserving trust in social institutions. If people cannot distinguish between fake and real images, they lose trust in the media, institutions, and all sources of digital content including individuals. This loss of trust has wider implications for important pillars of society like politics and democracy, national security, journalism, and social interactions. Early and reliable detection of a deepfake image can prevent this loss of trust.
*   Prevention of damage and loss to the individual and the society. As deepfake technology can be used for identity theft to create objectionable content featuring non-consenting individuals, it can be used to harass, blackmail, or defame them. This can cause serious psychological and emotional distress to the victims and damage their social reputations. A timely detection of deepfakes can prevent this damage.
*   Protecting national security and social harmony (Political Deepfakes: social media trend or genuine threat?, 2022). Miscreants have used deepfake technology to create content featuring politicians and influencers to incite communal hatred and violence. The fake content has been used to spread misinformation about election candidates, military operations, and other critical issues like diplomatic relations among nations of the world. Accurate detection of fake media can help protect against this damage to society and nations.
*   Preventing cybercrime and financial fraud. Deepfake images can be used to breach the security of financial institutions like banks by impersonating authentic account holders or persons in authority. Robust detection of fake content can help save millions of dollars.

We as individuals and as a society need to address these challenges associated with the misuse of deepfake technology by taking the following steps earnestly:

1.  Use technology for an accurate and reliable detection of deepfake media so that its circulation does not cause as much damage as the undetected media.
2.  Create legal and regulatory enforcement regarding the creation and use of the deepfake technology at multiple levels.
3.  Create awareness among the citizens about the prevalence of deepfakes on social media and in other sources of digital content. This includes awareness about the prominent tell-tale signs of fake or manipulated media.

Understanding the importance of creating robust deepfake detection systems, researchers across the world (Media Forensics (MediFor), 2024) have been working to improve the deepfake detection technology. For example, researchers at Massachusetts Institute of Technology have created this website to create awareness about tell-tale signs in deepfakes.

However, the rate of evolution of the deepfake generation technology has continuously outpaced the rate of development of the detection techniques (Detect DeepFakes: How to counteract misinformation created by AI, 2024).

A research project (Groh, Epstein, Firestone, & Picard, 2021) **Detect Fakes** hosted at Northwestern University by researchers at the Kellogg School of Management examines how people distinguish truth from fiction in online media. On their website, you can look at real and AI-generated images and classify them (AI-generated or Real?, 2024).

The degree of adoption of the available deepfake detection techniques by the vast number of social media platforms and other content-sharing platforms present today is non-determinable, though governmental regulations may require these platforms to use these techniques. Certain content-sharing platforms avoid the use of such detection techniques because the deepfakes often are more sensational and increase their viewership.

It is the responsibility of every responsible user of digital content to be aware and utilize the available resources to verify that the content they believe in is authentic by cross-checking with reliable sources, to refrain from sharing what they think might be fake. Users can also report fake content to platform authorities or governmental bodies based on the law.

![](images/Figure7.1.jpg)

**Figure 7.1:** Northwestern University provides this page to familiarize yourself with deepfake images
**Source Credits:** [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)

*[Figure 7.2](#c07.xhtml_fig7_2)* shows the home page of the project launched by MIT to create awareness about deepfakes.

![](images/Figure7.2.jpg)

**Figure 7.2:** MIT’s Detect Fakes Website to Create Awareness About Identifying Deepfakes
**Source Credit:** [https://www.media.mit.edu/projects/detect-fakes/overview/](https://www.media.mit.edu/projects/detect-fakes/overview/)

# [Categories of Face Manipulation for Creation of Deepfakes](#toc.xhtml_s122a)

There are several types of manipulation that can be conducted to create a deepfake image:

*   **Generating a non-existing face**: Deep learning methods, such as Generative Adversarial Networks and StyleGANs, when trained on vast datasets containing human faces can generate hyper-realistic images of non-existing human faces. Datasets used to train such models include DFFD, 100k-StyleGAN, and iFake-FaceDB.
*   **Swapping faces**: This technique, also known as face-swap, replaces the face of one person with that of another in an image. This technique requires two input images, the source image, and the target image. The face in the source image is replaced with the face in the target image. This swapping of identities can be done using graphics-based techniques as well as using deep learning models.
*   **Face Editing**: This type of manipulation involves changing the attributes of a face like hairstyle, skin color, gender- and age-based features, accessories, and more. StyleGANs are often used for this type of manipulation to transfer the style of a target image to a source image.
*   **Face Reenactment**: This involves manipulating the facial expressions of a person in a source image using the expression of a target image.
*   **Face Morphing**: This involves the use of AI for creating biometric face samples that resemble the faces of actual persons with the goal of thwarting face recognition-based biometric identification systems.
*   **Face Deidentification**: This technique involves manipulating images to remove any artificial biometric fingerprints from images, for example, by blurring an image or pixelating it.

# [Techniques for Detection of Deepfake Images](#toc.xhtml_s123a)

Artificial Intelligence techniques used to create deepfakes often introduce subtle or obvious inconsistencies in the generated image. The obvious inconsistencies may be caught with a simple inspection of the deepfake media, while subtle inconsistencies may require us to use the principles of feature analysis using technologies like signal processing, image processing, and time-based analysis of the media to detect features that indicate a manipulation or fabrication (Artificial Intelligence, Deepfakes, and the Uncertain Future of Truth, 2019).

As deep learning algorithms have evolved to a high degree of sophistication, the deepfake media may not be distinguishable to the human eye, it may even be difficult to be correctly detected by methods like feature analysis and use of traditional machine learning algorithms like support vector machines and random forests. For such deepfake media, detection using deep learning algorithms like Convolutional Neural Networks and their variants have shown promising results.

There are two main categories of deepfake detection techniques: the traditional methods that rely on image feature analysis and the use of a statistical or machine learning algorithm for the classification of images as real or fake, and the deep learning-based deepfake detection methods.

Whether using traditional or deep learning-based deepfake detection methods, one of the prior tasks is to recognize a human face(s) in the image. This task of face recognition also aids the task of deep fake detection by helping recognize valid face expressions and emotions conveyed by a human face.

# [Traditional Methods](#toc.xhtml_s124a)

While deep learning-based methods for deepfake detection are efficient at capturing image-based features and use them for binary classification of real and fake images, these methods may not be efficient in representing semantic or non-physical facial features like unnatural skin color shades, irregular hairlines, and eyebrow shapes. Besides, these methods are less interpretable.

Conventional image manipulation techniques used to change an image involve the use of image processing techniques like resizing, rotating, stretching, splicing, cropping, or inpainting. Detection of such manipulations in an image can be used to identify fake images. Traditional methods for detection of image manipulation involve the use of techniques like image feature analysis and the use of statistical and machine learning algorithms to classify the images based on the features.

These detection techniques can be classified as active or passive (Malik, Kuribayashi, Abdullahi, & Khan, 2022).

Active methods for the detection of manipulations involve the extraction of prior information that is embedded in the media during its creation process. This prior information includes watermarks and digital signatures. Passive methods do not need prior knowledge, they rely on the inherent statistical information in the media to classify it as real or fake.

# [Active Methods](#toc.xhtml_s125a)

Active methods of deepfake detection aim at embedding an identification mark like a watermark or a digital signature in the media at the time of creation, later the media can be verified for authenticity based on the presence of this identification mark. This is a pro-active approach to avoid the deepfakes from being believed to be true because they lack the identification mark. The active approaches are less reliant on identifying specific artifacts in the media; therefore, they are more adaptable to evolving deepfake generation techniques.

Media that have valid watermarks and or digital signatures embedded in them during the creation process can be validated for authenticity by extracting these watermarks or digital signatures. However, recent advances in the generation of hyper-realistic deepfakes of human face images and videos have reduced the effectiveness of techniques like watermarks and digital signatures.

However, the active methods modify the original image by embedding the identification mark, thus may not be suitable for all purposes.

# [Passive Methods](#toc.xhtml_s126a)

Passive methods of deepfake detection rely on analyzing the media for the presence of artifacts left in the media by the generation process.

These methods for deepfake detection use specific features of the media for analysis, for example, inconsistencies in the skin smoothness, eye blinking patterns, and more; therefore, these methods are not easily generalizable to deepfakes created by different methods of deepfake generation. Passive methods are prone to be defied by the evolving techniques for deep fake generation. Yet, passive methods are the more commonly used ones.

Common techniques employed in passive methods for identification of manipulations in an image are as follows:

# [1\. Face Recognition and Identification of Key Facial Landmarks](#toc.xhtml_s127a)

Recognizing face(s) and analyzing the positions of key facial features like eyes, nose, mouth, and ears help in identifying inconsistencies in the relative positions of these facial landmarks. These inconsistencies may be an indicator of the AI manipulation or generation process.

# [2\. Analysis of Inconsistencies in Image](#toc.xhtml_s128a)

This involves the analysis of an image for the following types of inconsistencies:

*   **Inconsistent lighting in the image**: Images manipulated or created by AI techniques may show unnatural lighting. This can be used to identify a deepfake.
*   **Inconsistent shadows**: Like the inconsistent lighting, shadows in a manipulated or AI-generated image may be out of proportion to the shape and size of the object.
*   **Inconsistent skin texture and hair colors**: AI-generated or manipulated images may show irregularities in skin color or texture like blur or pixelation around the areas where manipulation has taken place.
*   **Inconsistent background**: Like irregularities in skin texture as an artifact of AI-generation process, a fake image may also show mismatched or inconsistent background.

![](images/Figure7.3.jpg)

**Figure 7.3:** An AI-Generated Image; look at the unnatural fingers in the left hand
**Source Credit:** Detect Deepfakes, Northwestern University, [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)

# [3\. Analysis of Statistical Anomalies in Image Data](#toc.xhtml_s129a)

This involves the analysis of an image for the presence of the following types of anomalies:

1.  **Image Format Analysis**

    Image format analysis can be a helpful tool in the initial stages of passive deepfake detection. This involves analysis of the image header based on the image format, for example, JPEG analysis, Fourier transform analysis, and more.

    JPEG analysis can be used to identify artifacts. JPEG compression introduces some artifacts in highly compressed images. These artifacts may highlight inconsistencies in manipulated areas of an image. However, these compression artifacts can also be present in any authentic compressed image and modern deepfake generation techniques ensure minimal compression, so these artifacts are minimized.

    Techniques like Fast Fourier Transform are used to transform an image into the frequency domain. Deepfake generation methods may introduce unusual frequency patterns in the generated image. Analyzing the high-frequency components of Fourier transforms can reveal patterns typical of generative models used in deepfake creation, which might not be present in natural images.

    Image format analysis can be used as a preliminary step in a deepfake detection system.

2.  **Pixel Level Image Analysis**

    Pixels are the building blocks of a digital image. They are the smallest units of visual display on a digital screen. A pixel represents a single point of intensity and color information in an image.

    The appearance of a pixel depends on the image format. A black-and-white image has a pixel with only two colors – black and white, a grayscale image has pixels ranging from white to black through levels of grey (combinations of white and black). In an RGB (Red-Green-Blue) image, the color of a pixel is determined by a mix of colors of red, green, and blue channels.

    The resolution of an image is the number of pixels in it. It is measured in megapixels, (millions of pixels) in an image. A higher resolution means more pixels per unit area of the image. A higher-resolution image conveys finer details.

    Pixel density or the number of pixels in a unit area in an image is also an important marker of clarity of an image. Pixel density is often measured in pixels per inch (PPI) or pixels per centimeter (PPCM). A higher pixel density means that the image conveys finer details.

    A high megapixel image if printed or displayed at a large size may appear pixelated and lack clarity. It is the pixel density (PPI or PPCM) that determines how sharp the image looks at a specific display size.

    ![](images/Figure7.4.jpg)

    **Figure 7.4:** Pixels in an image
    **Source Credits:** [https://commons.wikimedia.org/wiki/File:Closeup_of_pixels.JPG](https://commons.wikimedia.org/wiki/File:Closeup_of_pixels.JPG)
    (CC BY-SA 4.0)

A pixel-level analysis of an image may help in the detection of finer artifacts of manipulation or generation process in deepfake images. A deepfake image is generated by a deep learning model pixel by pixel based on a learned probability distribution; however, this process may result in inconsistencies at pixel level.

Important pixel-level analysis techniques involve the following: error-level analysis, pixel value analysis, and noise analysis.

1.  **Error level analysis** includes saving an image at a lower resolution and comparing two images. Areas with significant differences may be potentially manipulated ones.
2.  **Local Binary Patterns** **analysis** is a technique used to identify pixel-level texture patterns in an image. Any irregularity in these patterns may be an indication of manipulation.
3.  **Pixel-Level Anomaly Analysis** using deep learning algorithms, such as convolutional neural networks, involves training a deep neural network on a dataset containing real and fake images to learn the pixel-level patterns in both classes of images and using this trained network to detect deepfakes.
4.  **Pixel-Level Color Distribution Analysis** can reveal artifacts of manipulation. This may reveal a mismatch between the color balance and lighting in different areas of an image, hinting at manipulation in the specific areas in the image. This can reveal artifacts like unnatural edges, blurriness, or irregularities in textures that often result from the blending of synthetic and real image parts.

    Pixel-level analysis can also identify the patterns in the pixels of an image left behind by the generation models like GANs.

5.  **Analysis of Local Noise in an Image**. Authentic images have a consistent noise pattern across the entire image. Deepfake images might have inconsistent noise patterns. A pixel-level analysis of local noise in different areas of the image can capture this inconsistency.

    ![](images/Figure7.5.jpg)

    **Figure 7.5:** Incoherence in the AI-Generated Image
    **Source Credit:** Detect Deepfakes, Northwestern University, [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)

The deepfake generation techniques have evolved and today’s generation technique can generate hyper-realistic images. Often detection systems for these deepfakes must combine multiple techniques to reliably detect the deepfake images.

*[Figure 7.6](#c07.xhtml_fig7_6)* shows a photo-realistic AI-generated image of former US president Obama.

![](images/Figure7.6.jpg)

**Figure 7.6:** AI Generated Image of Former US President Obama Image
**Source Credit:** Detect Deepfakes, Northwestern University, [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)

# [4\. Deep Learning-Based Deepfake Image Detection](#toc.xhtml_s130a)

Deep learning algorithms are a prominent approach for the task of deepfake image detection. These methods primarily use algorithms like Convolutional Neural Networks, and its variants like XceptionNet (Chollet, 2017) and EfficientNet (Tan & Le, 2019) for the task. Stacked autoencoders, Recurrent Neural Networks (RNNs), Long Short-Term Memory (LSTM) networks, or hybrid architectures have also been used to detect deepfake images. Recently, attention mechanisms and transformer models have also been employed for this task.

The deep learning-based detectors try to capture several types of manipulations in an image, including generic manipulations, resampling, splicing, and more, to classify the fake images.

A generalized deepfake detector is often challenging to build because of the diversity of artifacts in deepfake images based on the generation techniques used to create them. Researchers have proposed approaches to build generalized systems, but none have been perfect so far.

Generalizability requires that the fakeness artifacts of manipulated images be represented at finer levels and classification be done at these levels, considering the hierarchical dependencies between them. This approach uses comprehensive features of the images as well as the inherent hierarchical nature of different fakeness artifacts (Guo, Liu, Ren, Grosz, & Masi, 2023).

Several detection systems have been developed that work well to detect images generated by known Generative Adversarial Network architectures. This is because of the unstable features like frequency artifacts introduced by these GANS in the images they generate. However, such detection systems do not perform well for the images generated by an unknown GAN model and even are not resilient to perturbation attacks.

The aforementioned challenge can be overcome by using a detection system that does not rely on only the GAN-specific features of the images but uses a diverse set of features based on several discrepancies in the distribution of the fake and real images. Such systems can be generalized to deepfakes generated by any GAN architecture.

**Detection Based on Frequency-Agnostic Image Features**

An example of a generalizable deepfake detection framework (Liu, Zhu, Shen, & Zhou, 2023) first learns various view-to-image tasks and uses these to model the diverse distributions of genuine images. The discrepancies in these distributions can represent frequency-agnostic features, which can be used by the completion model to detect unknown fake patterns. A classification model then uses these to identify fake images.

**Commonsense-Based Deepfake Detection Using Vision and Language Transformers**

Another recent deepfake detection system proposed to use commonsense knowledge and reasoning used by human beings in identifying fake faces. Humans use commonsense knowledge like unnatural skin smoothness or shading and even appearance of non-physical facial attributes to identify fake images and to explain their decisions.

This system models human intuition by building commonsense-based reasoning rules (Zhang, Colman, Shahriyari, & Bharaj, 2024) to enable the detector to explain the reason behind classifying an image as fake or real, thus making the system interpretable. The system uses a vision and language transformer-based framework for deepfake detection and visual question answering (DD-VQA) to explain the decision. The system can generate real/fake classification labels for the images and the corresponding explanations for the decision.

While deepfake detectors built using deep learning architectures like convolutional neural networks are primarily binary classifiers, they do employ saliency maps to increase the interpretability of the system. However, these systems offer limited interpretability.

![](images/Figure7.7.jpg)

**Figure 7.7:** Deepfake Detection with Visual Question Answering (DD-VQA)
**Source Credits:** (Zhang, Colman, Shahriyari, & Bharaj, 2024)

**Detection Using Resampling Features**

Resampling is the task of manipulating a digital image. This manipulation may include changes in the image resolution, orientation, sampling points, and more (Gurjar & Padmanabhan, 2005). With resampling, you change the total number of pixels in the image; if you increase the number of pixels, you upsample it by adding data to the image. If you decrease the number of pixels, you downsample it by removing data from the image. Any type of resampling degrades the quality of the image.

Thus, resampling is an important signature of manipulated images. Deep learning can be used to identify resampling features and use them to classify deepfakes. For example, Bunk et al. (2017) computed the Radon transform of resampling features on overlapping image patches and then used deep learning classifiers and a Gaussian conditional random field model to create a heatmap. Then, the tampered regions of the image are localized using a Random Walker segmentation method. Similarly, resampling features are computed on overlapping image patches and used as inputs to an LSTM network for classification and localization (Bunk et al., 2017). This approach uses convolution layers along with an LSTM network for detection tasks.

![](images/Figure7.8.jpg)

**Figure 7.8:** Framework for detection and localization of digital image manipulations using resampling features and deep learning
**Source Credits:** (Bunk et al., 2017)

# [Building a CNN-Based Deepfake Image Detection System](#toc.xhtml_s131a)

In this section, we will use Python code to build a convolutional neural network for the detection of deepfake images. We will use the Python libraries – OpenCV, MTCNN, Keras and Tensorflow, and EfficientNet for TensorFlow Keras.

**Steps involved:**

1.  Install Python 3
2.  Install required Python libraries
3.  Gather image data
4.  Extract faces from images
5.  Split data into training and testing datasets
6.  Train the model for binary classification of images as real or fake
7.  Evaluate the trained model

**Dataset:**

The dataset used in this implementation is downloaded from Kaggle ([https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/input](https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/input)), (Lopez, 2024). It is extracted from the OpenForensics dataset that contains both the real and the fake images. The OpenForensics dataset (Le, Huy H, Junichi, & Isao, 2021) is available at: [https://zenodo.org/records/5528418#.YpdlS2hBzDd](https://zenodo.org/records/5528418#.YpdlS2hBzDd) under the CC-BY 4.0 License.

This dataset is richly annotated with multiple face-wise annotations, including forgery categories, forgery boundaries, bounding boxes, segmentation masks, and general facial landmarks. This dataset is suitable for the tasks of face-forgery detection. The overall dataset contains 115,000 images containing 334000 human images.

For this implementation, the images used for training the deepfake detection model are stored in a top-level folder named “shorter_df_images.” The images are organized in three different folders - Train, Test, and Validation sets. Each of these folders contains two sub-folders – Fake and Real, containing the fake and real images, respectively. There are one thousand images each in the Fake as well as the Real folders in each of the Train, Test, and Validation folders.

![](images/Figure7.9.jpg)

**Figure 7.9:** Folder Structure for Storing the Image Data for Training a Detection Model

*[Figures 7.9](#c07.xhtml_fig7_9) and [7.10](#c07.xhtml_fig7_10)* show the folder organization for storing your images to train this detection model:

![](images/Figure7.10.jpg)

**Figure 7.10:** Each of the Train, Test, and Validation Images Folders Contains Fake and Real Images

# [Code:](#toc.xhtml_s132a)

You can refer to the official TensorFlow tutorial for image classification (Image Classification, 2024) to implement this deepfake detection code. We have implemented this code in Jupyter Notebook under Anaconda 3 Python Distribution (Python 3.11.9) on ourWindows 11 PC.

**Step 1: Import All Required Python Libraries**

For this implementation, we are using TensorFlow and Keras.

![](images/Figure7.11.jpg)

**Figure 7.11:** Code block 1: Importing required libraries

**Step 2: Loading Images as Tensor Objects**

Let us construct a path for the folders containing our train, test, and validation images.

![](images/Figure7.12.jpg)

**Figure 7.12:** Code block 2: Constructing path variables for folders containing data

Now, we will load the images from the disk using **`tf.keras.utils.image_dataset_from_directory`** utility function. This utility converts the images in a directory on the disk to a **`tf.data.Dataset`** object. We will create three such datasets – **`train_ds`**, **`test_ds`**, and **`validation_ds`**.

First, we define the parameters, **`batch_size, img_height`**, and **`img_width`**, for the image loader, and then we create the dataset objects. We have set **`batch_size`** to 32, and image height and image width to 128.

![](images/Figure7.13.jpg)

**Figure 7.13:** Code block 3: Load training, test, and validation images in tensor datasets

The **`class_names`** attribute of the created datasets corresponds to the directory names present in the folders (“Fake” and “Real” in our case).

**Let us print the names of classes in train_ds:**

![](images/Figure7.14.jpg)

**Figure 7.14:** Code block 4: Printing class names (image labels)

**Step 3: Plot Images from Fake and Real Classes**

![](images/Figure7.15.jpg)

**Figure 7.15:** Code block 5: Displaying first nine images in train_ds dataset

*[Figure 7.17](#c07.xhtml_fig7_17)* shows nine images sampled from the train_ds dataset.

Let us print the **`image_batch`** and **`labels_batch`** properties of **`train_ds`**:

![](images/Figure7.16.jpg)

**Figure 7.16:** Code block 6: Displaying image_batch and labels_batch properties of train_ds

Here, **`image_batch`** is a tensor of the shape (32, 180, 180, 3), which means a batch of 32 images, each image of the shape 180x180x3\. The 3 in the shape refers to the RGB color channel.

The **`label_batch`** is a tensor of the shape (32,), containing the corresponding labels for the 32 images in the **`image_batch`**.

![](images/Figure7.17.jpg)

**Figure 7.17:** Nine Images sampled from train_ds

**Step 4: Build a Keras CNN Model for Image Classification**

![](images/Figure7.18.jpg)

**Figure 7.18:** Code block 7: Building Keras model for image classification

The preceding code creates a sequential CNN model in Keras. Input shape is 128*128*3. There are five levels of convolution, each containing two convolution layers followed by a max pooling layer.

This is followed by a **`flatten`** and **`dropout`** layer. Finally, we have a fully connected layer and an output layer.

The code line **`model.summary()`** prints the structure of the created CNN model:

![](images/Figure7.19.jpg)

**Figure 7.19:** The summary of the CNN model created for Image Classification

**Step 5: Compile and Fit the Model**

![](images/Figure7.20.jpg)

**Figure 7.20:** Code block 8: Compiling and fitting the model for 25 epochs

We have used the **`adam`** optimizer and the **`BinaryCrossEntropy`** loss function to compute the accuracy of our classification model. Here, we have trained the model for 500 epochs.

**Step 6: Evaluate the model on test_ds**

![](images/Figure7.21.jpg)

**Figure 7.21:** Code block 9: Evaluating the trained model on test_ds

The preceding code evaluates the trained model on the test dataset **`test_ds`**.

**Step 7: Plot the Accuracy and Loss of the Trained Model**

![](images/Figure7.22.jpg)

**Figure 7.22:** Code block 10: Plotting training and validation accuracy and loss curves

**Step 8: Save the Trained Model**

You can save your trained Keras model using the following code:

![](images/Figure7.23.jpg)

**Figure 7.23:** Code block 11: Saving the trained model for reuse

Thus, we have trained a CNN model from scratch for the classification of images as real or fake. In this example, the dataset was already pre-processed. In real-world deepfake image detection systems, an important part of the task is image data pre-processing. For detecting deepfakes created using advanced deep learning techniques, we often must use large deep neural networks with convolutional, recurrent, or hybrid architectures.

# [Evaluation Metrics for Deepfake Image Detection Systems](#toc.xhtml_s133a)

A deepfake detection system is useful if it is accurate, generalizable, practicable, fast, and robust (Lu & Ebrahimi, 2024).

Most commonly deepfake detection systems are binary classifiers, which label the input media as either **fake** or **real**. **Fake** is the **positive** class and **real** is the **negative** class.

The effectiveness and the performance of the Deepfake detection programs are evaluated using certain evaluation metrics. The most prominent evaluation metrics for this task are accuracy, precision, area under the curve (AUC), and weighted false positives of precision (Lin et al., 2024).

**1\. Accuracy**

Accuracy is defined as the ratio of correctly classified media samples (images) to the total number of samples classified by the deepfake detection program.

![](images/177.jpg)

Let us define a few more terms:

A **Fake** image belongs to the **positive** class and a **real** to the **negative** class.

A **True Positive** is a sample that is correctly classified as F**ake**, and a **True Negative** is a sample that is correctly classified as R**eal**. So, both the number of true positives and true negatives count towards the correct classification made by the detector.

A False Positive is a sample that is incorrectly identified as Fake, and a False Negative is a sample that is incorrectly identified as Real by the detector. So, both the number of false positives and the false negatives count towards the false classifications made by the detector.

The sum of true positives, true negatives, false positives, and false negatives gives the total number of classifications made by the detector.

So, the accuracy can also be defined as :

![](images/178.jpg)

This provides a general measure of the performance but can be misleading in cases of imbalanced datasets.

**2\. Precision**

Precision is defined as the ratio of the number of true positives to the total number of positive predictions.

![](images/178a.jpg)

The precision of a deepfake detector is thus the ratio of the number of fakes it correctly identifies to the total number of images it identifies as fake.

**3\. Recall or Sensitivity**

Recall is the ratio of true positives identified by the detector to the number of actual positives in the dataset. The actual number of positives in the dataset includes the true positives as well as the false negatives identified by the detector.

![](images/178b.jpg)

**4\. Area under the Curve**

Area under the curve (AUC) measures the ability of the detector to distinguish between the fake (positive class) and the real (negative class) images. A higher AUC detector is better than a detector with a lower AUC. AUC is an important metric to compare the performance of different detector models.

**5\. Weighted Precision**

In the case of an imbalanced dataset, where the number of fake and real images is out of proportion, a metric known as weighted precision is often used. Weighted precision assigns a higher weight to True Positives (correctly classifying a fake image), reflecting the greater cost of missing a deepfake.

![](images/178c.jpg)

# [Conclusion](#toc.xhtml_s134a)

The fight against deepfakes is an ongoing effort. As generation techniques evolve, the detection techniques must catch up too.

In this chapter, we explored the diverse categories of face manipulation used in deepfakes, along with the active and passive techniques employed to identify them. We delved into the power of deep learning for passive detection. Finally, we explored the evaluation metrics used to assess the effectiveness of these techniques.

In the next chapter, we will explore different techniques for the detection of deepfake videos.

# [References](#toc.xhtml_s135a)

*   *AI-generated or Real?* (2024, June 10). Retrieved from [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/): [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)
*   *Artificial intelligence, deepfakes, and the uncertain future of truth*. (2019, February 14). Retrieved from [https://www.brookings.edu/](https://www.brookings.edu/): [https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/](https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/)
*   Bunk, J., Bappy, J. H., Mohammed, T. M., Nataraj, L., Flenner, A., Manjunath, B. S., … Peterson, L. (2017). Detection and Localization of Image Forgeries using Resampling Features and Deep Learning. *arXiv:1707.00433v1*.
*   Chollet, F. (2017). Xception: Deep Learning with Depthwise Separable Convolutions. *IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, (pp. 1800-1807).
*   *Detect DeepFakes: How to counteract misinformation created by AI*. (2024, June 10). Retrieved from [https://www.media.mit.edu/](https://www.media.mit.edu/): [https://www.media.mit.edu/projects/detect-fakes/overview/](https://www.media.mit.edu/projects/detect-fakes/overview/)
*   Groh, M., Epstein, Z., Firestone, C., & Picard, R. (2021). Deepfake detection by human crowds, machines, and machine-informed crowds. *PNAS*, 119 (1) e2110013119.
*   Guo, X., Liu, X., Ren, Z., Grosz, S., & Masi, L. (2023). Hierarchical Fine-Grained Image Forgery Detection and Localization. *arXiv:2303.17111v1*.
*   Gurjar, S. B., & Padmanabhan, N. (2005). Study of various resampling techniques for high-resolution remote sensing imagery. *Journal of the Indian Society of Remote Sensing*.
*   Le, T.-N., Huy H, N., Junichi, Y., & Isao, E. (2021). OpenForensics: Multi-Face Forgery Detection And Segmentation In-The-Wild Dataset [V.1.0.0]. *International Conference on Computer Vision.*
*   Lin, C., Deng, J., Hu, P., Shen, C., Wang, Q., & Li, Q. (2024). Towards Benchmarking and Evaluating Deepfake Detection. *arXiv:2203.02115v2*.
*   Liu, C., Zhu, T., Shen, S., & Zhou, W. (2023). Towards Robust GAN-generated Image Detection: a Multi-view Completion Representation. *arXiv:2306.01364v1*.
*   Lopez, D. G. (2024, May). *It’s an AI or a Person*. Retrieved from Kaggle.com: [https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/notebook](https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/notebook)
*   Lu, Y., & Ebrahimi, T. (2024). Assessment framework for deepfake detection in real-world situations. *EURASIP Journal on Image and Video Processing*.
*   Malik, A., Kuribayashi, M., Abdullahi, S. M., & Khan, A. N. (2022). DeepFake Detection for Human Face Images.
*   *Media Forensics (MediFor)*. (2024, June 10). Retrieved from [https://www.darpa.mil/](https://www.darpa.mil/): [https://www.darpa.mil/program/media-forensics](https://www.darpa.mil/program/media-forensics)
*   *Political Deepfakes: social media trend or genuine threat?* (2022, September 06). Retrieved from [https://www.dacbeachcroft.com/](https://www.dacbeachcroft.com/): [https://www.dacbeachcroft.com/en/What-we-think/political-deepfakes-social-media-trend-or-genuine-threat](https://www.dacbeachcroft.com/en/What-we-think/political-deepfakes-social-media-trend-or-genuine-threat)
*   Tan, M., & Le, Q. (2019). Efficientnet: Rethinking model scaling for convolutional neural networks. *International Conference on Machine Learning.*
*   Zhang, Y., Colman, B., Shahriyari, A., & Bharaj, G. (2024). Common Sense Reasoning for Deepfake Detection. *arXiv:2402.00126v1*.

# [CHAPTER 8](#toc.xhtml_c08)

# [Detection of Deepfake Video](#toc.xhtml_c08)

# [Introduction](#toc.xhtml_s136a)

There has been a staggering increase of 3000% in the deepfake media circulating on the internet during 2023 (The rise of deepfakes: navigating their impact on reputation and business, 2024). The total number of deepfake videos present online in 2023 was 95,820, which is a 550% increase since 2019: 98% of these deepfake videos are porn featuring women 99% time (State of Deepfakes, 2023); 71% of users are not even aware that the media they are witnessing is a deepfake ([www.thesslstore.com](http://www.thesslstore.com), 2023). In 2024, which is the election year for many countries, deepfake videos pose a major threat of being used to tarnish the reputation of political candidates and parties and spread misinformation. It is not just celebrities and politicians who are a target for deepfake creators, common citizens, especially children, girls, and women, are targeted very frequently. This makes the task of detection of deepfake video critically important.

In this chapter, we will learn about various techniques and methods used to build deepfake video detection systems.

# [Structure](#toc.xhtml_s137a)

In this chapter, we will discuss the following topics:

*   Deepfake Video
*   Types of Manipulations Used to Create Deepfake Videos
*   Techniques for Detection of Deepfake Videos
*   Building a Deepfake Video Detection System
*   Evaluation Metrics for Deepfake Video Detection Systems

# [The Staggering Increase in Deepfakes](#toc.xhtml_s138a)

*[Figure 8.1](#c08.xhtml_fig8_1)* shows the web report from Mishcon.com, highlighting the many-fold increase in the number of deepfakes prevalent on social media:

![](images/Figure8.1.jpg)

**Figure 8.1:** Staggering increase in the number of deepfake media over the last few years
**Image Source Credits:** [https://www.mishcon.com/news/the-rise-of-deepfakes-navigating-their-impact-on-reputation-and-business](https://www.mishcon.com/news/the-rise-of-deepfakes-navigating-their-impact-on-reputation-and-business)

Ninety-eight percent of deepfake videos available in 2023 were deepfake porn, amounting to a total of 95,820 videos.

![](images/Figure8.2.jpg)

**Figure 8.2:** Prevalence of deepfake porn
**Image Source Credits:** [https://www.securityhero.io/state-of-deepfakes/#overview-of-current-state](https://www.securityhero.io/state-of-deepfakes/#overview-of-current-state)

# [Deepfake Video](#toc.xhtml_s139a)

A deepfake video is a completely synthetic video created using artificial intelligence techniques or a video that has been manipulated to alter its contents using artificial intelligence techniques. Deep learning algorithms like generative adversarial networks (GANS) are often used to produce these deepfake videos because of their ability to produce hyper-realistic synthetic videos. These generative deep learning models are trained on large datasets of videos and audio of real people to enable them to generate realistic media or manipulate existing media leaving little or no trace of manipulation.

In these deepfake videos, individuals’ faces, voices, or other distinguishing features are altered or completely replaced with those of others, creating the illusion that the person is performing actions or speaking words they never actually did.

Identification and detection of fake videos are critically important for the following reasons:

*   **Preserving trust in social institutions**: If people cannot distinguish between fake and real media, they lose trust in the media, institutions, and all sources of digital content including individuals. This loss of trust has wider implications for important pillars of society like politics and democracy, national security, journalism, and social interactions. Early and reliable detection of a deepfake image can prevent this loss of trust.
*   **Prevention of damage and loss to the individual and the society**: As deepfake technology can be used for identity theft to create objectionable content featuring non-consenting individuals, it can be used to harass, blackmail, or defame them. This can cause serious psychological and emotional distress to the victims and damage their social reputations. A timely detection of deepfakes can prevent this damage and mitigate cyberbullying and harassment caused using deepfakes.
*   **Protecting national security and social harmony (Political Deepfakes: social media trend or genuine threat? 2022)**: Miscreants have used deepfake technology to create content featuring politicians and influencers to incite communal hatred and violence. The fake content has been used to spread misinformation about election candidates, military operations, and other critical issues like diplomatic relations among nations of the world. Accurate detection of fake media can help protect against this damage to society and nations.
*   **Preventing cybercrime and financial fraud**: Deepfake videos can be used to breach the security of financial institutions like banks by impersonating authentic account holders or persons in authority. Robust detection of fake content can help save millions of dollars.

![](images/Figure8.3.jpg)

**Figure 8.3:** A doctored video of Joe Biden, presidential nominee for the USA elections
**Image Source Credit:** [https://thehill.com/homenews/house/514390-scalise-on-altered-biden-video-it-shouldnt-have-been-edited/](https://thehill.com/homenews/house/514390-scalise-on-altered-biden-video-it-shouldnt-have-been-edited/)

To prevent the misuse of deepfake technology and deepfake media, we as individuals and as a society can adopt these measures:

*   Create awareness among the citizens about the prevalence of deepfakes on social media and in other sources of digital content. This includes awareness about the prominent tell-tale signs of fake or manipulated media. Encouraging critical thinking and media literacy can go a long way in mitigating the harmful effects of deepfakes.

    When trying to make sure that the media we are watching is real, we can carefully observe the facial features of the persons featured in a visual media like an image or a video. Very often the AI-based manipulations change the facial attributes of the persons.

    To verify the authenticity of a media, you can watch out for artifacts as follows (Detect DeepFakes: How to counteract misinformation created by AI, 2024):

    *   Irregular skin tones at different places in the face or other parts of the body of the same person. Abnormally smooth or wrinkly skin.

        ![](images/Figure8.4.jpg)

        **Figure 8.4:** Images generated using StyleGAN have shiny blobs that appear like water splotches
        **Image Source Credit:** [https://www.whichfaceisreal.com/learn.html](https://www.whichfaceisreal.com/learn.html)

    *   Look for shadows and reflections in the eyes of the persons featured in the media. Are the shadows and reflections as per the expectation of the natural physical world?

        ![](images/Figure8.5.jpg)

        **Figure 8.5:** Irregularities in shadows in two eyes in deepfake images
        **Image Source Credit:** [https://www.cnet.com/science/deepfakes-can-be-detected-by-analyzing-light-reflections-in-eyes-scientists-say](https://www.cnet.com/science/deepfakes-can-be-detected-by-analyzing-light-reflections-in-eyes-scientists-say)

    *   Look for the changes in glare and reflections in the glasses if worn by the persons in a media. The asymmetry in two sides of a frame of glasses or mismatched earrings is a common AI artifact.

        ![](images/Figure8.6.jpg)

        **Figure 8.6:** Two sides of a frame show asymmetry
        **Image Source:** [https://www.whichfaceisreal.com/learn.html](https://www.whichfaceisreal.com/learn.html)

    *   Look for abnormalities in facial hair or mustache.

        ![](images/Figure8.7.jpg)

        **Figure 8.7:** Asymmetry in moustache or earrings
        **Image Source:** [https://www.whichfaceisreal.com/learn.html](https://www.whichfaceisreal.com/learn.html)

    *   Observe the eye-blinking patterns. Irregular or abnormal eye-blinking patterns may indicate a deepfake.
    *   Abnormal lip movements also indicate a deepfake media.
*   Verify the authenticity of any media we witness online or offline before reacting to it or sharing it with others. Several fact-checking websites (Google Fact Check, 2024) (AP Fact Check, 2024) (Politics Fact Check, 2024) ([www.snopes.com](http://www.snopes.com), 2024) (Politifact, 2024) (Fake News & Digital Media Literacy: Fact-Checking Online Content, n.d.) and tools can help us with this. We as the users of social media must be cautious lest our thoughtless actions breach someone’s privacy and cause harm.
*   Use technology for an accurate and reliable detection of deepfake media so that its circulation does not cause as much damage as the undetected media.
*   Report any suspicious media we encounter on social media platforms to the authorities.
*   Create legal and regulatory frameworks regarding the creation and use of the deepfake technology at multiple levels. Governments and regulatory bodies need to proactively address this and issue and enforce ethical guidelines for the creation and use of deepfakes. Social media platforms and other hosting platforms must be made responsible for the deepfake content on their sites.
*   Governments and corporate bodies must support and fund the research initiatives for building accurate deepfake detection systems. Academic institutions must include deepfake media detection in their curricula.

The degree of adoption of the available deepfake detection techniques by the vast number of social media platforms and other content-sharing platforms present today is non-determinable, though governmental regulations may require these platforms to use these techniques. Certain content-sharing platforms avoid the use of such detection techniques because the deepfakes often are more sensational and increase their viewership.

It is the responsibility of every responsible user of digital content to be aware and utilize the available resources to verify that the content they believe in is authentic by cross-checking with reliable sources, and to refrain from sharing what they think might be fake.

The research and development of accurate deepfake video detection systems has been ongoing in several academic and corporate research groups throughout the world. Yet, the rate of evolution of the deepfake generation technology has continuously outpaced the rate of development of the detection techniques (Detect DeepFakes: How to counteract misinformation created by AI, 2024).

![](images/Figure8.8.jpg)

**Figure 8.8:** A deepfake video of Mark Zuckerberg
**Image Source Credit:** [https://www.vice.com/en/article/ywyxex/deepfake-of-mark-zuckerberg-facebook-fake-video-policy](https://www.vice.com/en/article/ywyxex/deepfake-of-mark-zuckerberg-facebook-fake-video-policy)

Prominent research labs at academic institutions and corporate houses that are working towards the development of efficient methods for the detection of deepfake video are as follows:

*   Google, in collaboration with Jigsaw, has released datasets and tools for the task of deepfake detection (Google Research Blog, 2019). Google is directly involved in the development of AI-powered deepfake detection tools.
*   Meta has been working on and investing in deepfake detection research. Meta along with AWS, Microsoft, and some academics hosted the Deepfake Detection Challenge (Benpflaum et al., 2019) [**[https://www.kaggle.com/c/deepfake-detection-challenge](https://www.kaggle.com/c/deepfake-detection-challenge)**], which invited participants from across the world to build deepfake detection solutions.
*   Deep Media AI offers services and solutions for the detection of deepfake media and AU security (Deep Media AI, 2024).
*   MIT Media Labs (Groh, Epstein, Firestone, & Picard, Deepfake detection by human crowds, machines, and machine-informed crowds, 2022)
*   Stanford University AI Labs (Using AI to Detect Seemingly Perfect Deep-Fake Videos, 2020)
*   University of California, Berkeley – Berkeley AI Research (BAIR) Lab, USA (New Research Combats Burgeoning Threat of Deepfake Audio, 2024)
*   Carnegie Mellon University, USA (A Machine Learning Pipeline for Deepfake Detection, 2022)
*   University at Albany, State University of New York (Tackling the DeepFake Detection Challenge, 2019)
*   Brookings University (Fighting deepfakes when detection fails, 2019).

![](images/Figure8.9.jpg)

**Figure 8.9:** Google released a massive database of deepfakes to help research into deepfake detection tasks
**Image Source Credit:** [https://research.google/blog/contributing-data-to-deepfake-detection-research/](https://research.google/blog/contributing-data-to-deepfake-detection-research/)

*[Figure 8.10](#c08.xhtml_fig8_10)* shows the home page of Deep Media.AI, which offers solutions for the detection of deepfake content:

![](images/Figure8.10.jpg)

**Figure 8.10:** Deepmedia.ai offers solutions for the detection of deepfake media
**Image Credit Source:** [https://deepmedia.ai/](https://deepmedia.ai/)

# [Types of Manipulations Used to Create Deepfake Videos](#toc.xhtml_s140a)

*   The most common manipulation used to create a deepfake video is to swap the face of someone with that of someone else (the target person).

    To carry out this manipulation, a convolutional neural network may be trained on some photographs of a target person. The network learns the facial features of a target person. The deep neural network can be then used to generate images in which the face of the original person has been swapped out with that of the target person as learned by CNN. This approach is an example of a style transfer task, and it preserves the conditions of the original photo such as lighting conditions, facial expression, and pose (Korshunova, Shi, Dambre, & Theis, 2017).

    Another approach used for face swapping is to use only one RGB image as the target and a video as the source of the original face. In this approach, a generative model is used to learn the texture deformations from the single target image and each frame of the source video. Then, the face in each frame of the source video is replaced with that of the target image (Olszewski, 2017).

    Several advancements like FaceSwap-GAN ([https://github.com/shaoanlu/faceswap-GAN](https://github.com/shaoanlu/faceswap-GAN)), VGGFace ([https://github.com/rcmalli/keras-vggface](https://github.com/rcmalli/keras-vggface)), DeepFaceLab (Perov et al., 2020), and FaceShifter (Li, Bao, Yang, Chen, & Wen, 2020) have been proposed that can generate deepfakes with face swap that are indistinguishable to the human eye.

*   Another common manipulation used for the creation of deepfake video is face reenactment. Face enactment involves changing the expressions or actions of the person featured in the video to represent the person as saying or doing something he/she has not actually said or done.

    Facial reenactment techniques often use a parametric model to manipulate specific parts of the face, such as the Face2Face approach (Thies, Zollhofer, Stamminger, Theobalt, & Niebner, 2016) for the real-time reenactment of videos. The target videos were taken from YouTube, the source video was taken from a live video camera. The facial expressions of the persons in the target video were to be manipulated according to those of the persons featured in the source video. This involves the task of face recognition in video frames, followed by the task of tracking the facial expressions of persons in the source and target videos, and then reenactment is performed using the style transfer technique.

    An advanced approach to facial reenactment overcomes the shortcomings of the above approach, which often resulted in videos with audio inconsistencies. This approach tried to learn the mappings from audio to video sequentially so that the manipulated video could feature the person speaking the same audio content. Recurrent neural network was used to extract audio features from input video sequences, the output of this RNN was a sparse mouth shape for each video frame in the target video. Then, these mouth shapes were merged into the source video (Suwajanakorn, Seitz, & Kemelmacher-Shlizerman, 2017).

    There have been further improvements to the task of facial reenactment, including editing a talking head video to make it appear to speak something other than the originally spoken content (Fried et al., 2019). Another improvement (Kim et al., 2018) used generative deep neural networks to change rough face images to photorealistic video portraits.

Let us next look at commonly used techniques for the detection of deepfake videos.

# [Techniques for Detection of Deepfake Videos](#toc.xhtml_s141a)

Several approaches used to detect deepfake videos have been proposed by the researchers. These approaches may analyze the videos for inconsistencies or artifacts left behind by the generative AI models or they can focus on identifying more fundamental features in the real and fake videos to make a more accurate and generalizable classification of real and fake media.

The approaches for the detection of fake videos can be categorized into five classes (Yu, Xia, Fei, & Lu, 2021):

*   Methods that use a deep neural network classifier, like a CNN, to classify every frame of the video as real or fake. The final decision is made by averaging or taking a majority vote on the number of fake or real frames in the video. This group of methods does not consider the visual and temporal similarities or relationships between the sequence of frames in a video. This class of methods can either use transfer learning to leverage existing deep neural networks or they can train a deep neural network classifier from scratch.

    Transfer learning-based methods can use pre-trained networks like GoogleNet (Zhou, Han, Morariu, & Davis, 2018) for the classification of real and fake videos and strengthen the classifier with the analysis of additional features like steganalysis features, including sharp edges close to the lips, blurring in forehead or other areas, abnormally smooth or wrinkled skin.

    ![](images/Figure8.11.jpg)

    **Figure 8.11:** Transfer Learning used in deepfake video detection
    **Image Source Credit:** (Yu, Xia, Fei, & Lu, 2021)

    Another example of the use of transfer learning for the task is the use of XceptionNet on FaceeForensics++ dataset (Rossler et al., 2019), which resulted in a detection system with the best-in-class performance.

    Ensembling, which involves combining many classifiers into a strong classifier, can also be used to improve the performance of deepfake detection methods. For example, multiple trained convolutional neural network classifiers can be ensembled (Bonettini et al., 2020) to obtain improved deepfake face detection. The approach used EffieientNetB4 with attention and Siamese training.

    It is important to apply preprocessing to videos before feeding them to the classifiers to avoid overfitting in the classification models.

    Specialized networks like Capsule networks (Nguyen, Yamagishi, & Echizen, 2018) use a pre-trained VGG-19 network for feature extraction, which is then passed on to the capsule network. The capsule network includes several capsules and has two output capsules. Another specialized network is MesoInception-4, which used inception modules.

*   Methods that analyze temporal features of video and look for temporal inconsistencies between the consecutive frames to identify fake videos. Consecutive frames of an authentic video are characterized by a strong time continuity and correlation, which may be disturbed by the AI manipulation or may not be present in the AI-synthesized videos.

    Methods that use temporal features often use a combination of CNN and RNN or one of the RNN variant networks (Guera & Delp, 2018). Convolutional LSTMS uses a pre-trained deep convolutional neural network (Szegedy, Vanhoucke, Loffe, Shlens, & Wojna) to extract features from every frame of a video and create a deep representation of each frame and then the LSTM analyses frames for temporal incoherence.

    ![](images/Figure8.12.jpg)

    **Figure 8.12:** Deepfake video detection using the analysis of temporal incoherence

*   Methods that analyze visual features of video and look for visual inconsistencies within a frame and between consecutive frames to identify fake videos. AI-manipulated or AI-generated videos often show inconsistencies at the boundaries where the consecutive frames blend. CNN models like VGG16 and ResNet are often used to implement such detection methods. This group of methods tries to learn any spatial inconsistencies among the sequence of frames in a video.

    Common spatial inconsistencies that can appear in deepfake videos include face warps (Li & Lyu, 2018) in AI-manipulated images, inconsistencies in boundaries (Li et al., 2019) where the image foreground and the background were blended, and inconsistent poses in deepfakes (Yang, Li, & Lyu, 2018).

    The methods that use spatial attributes for deepfake video identification are often more accurate, but they are specific to one or more spatial inconsistency types in deepfakes.

*   Methods that analyze videos for camera fingerprints. Camera fingerprints are the artifacts left in the media captured by a specific make and model of the camera. It is assumed that AI-manipulated or AI-generated media will lack such artifacts or have inconsistencies in them.

    The main types of camera fingerprints that are used to detect deepfake video include photo response non-uniformity analysis (Koopman, Rodriguez, & Geradts, 2018), noise print, and video noise patterns. Photo response non-uniformity pattern is a noise pattern that is inserted by small factory defects in the camera sensors. This pattern is camera-specific to help identify manipulated video as the manipulated video frames often have disturbed local patterns of photo response non-uniformity.

    In addition to photo response non-uniformity, other types of noise inserted by the camera can also be used as an artifact to detect real and fake images or videos. For example, the approach defined by Cozzolino and Verdoliva (2018) used a Siamese network to distinguish images captured using different cameras based on the camera noise.

*   Methods that use the biological properties of subjects featured in the video to determine the fakeness of the video. AI-generated videos often do not capture the biological features, such as blood rush on the face, pulsating nerves and blood vessels, eye blinking patterns, heart rate, and more, which are present in authentic videos of human subjects. These methods analyze videos for these biological features.

    Deep learning models like long-term recurrent convolutional neural networks have been used to detect eye blinking frequency as a feature in videos for the task of detection of deepfake videos (Donahue et al., 2015). This model can capture spatial features of input with a CNN and the temporal dynamics with LSTM in the input video frames.

    An authentic video of a person shows the changes in face skin color due to heart rate and the blood pumping beneath the skin. This property can be used to identify deepfake videos by building mathematical and computational models that can capture these skin variations. For example, the approach defined by Fernandes et al. (2019) trained a neural ordinary differential equation model to predict the heart rate of fake videos. When this prediction was compared to the heart rate in the real videos, a significant variation was found.

    Another approach (Qi et al., 2020) that uses changes in the skin color of the face due to heart rate as a distinguishing feature to detect deepfake video uses visual photoplethysmography to learn the heartbeat rhythm in real and fake videos. This method uses dual-spatial-temporal attention mechanism to learn these rhythms in distinct types of fake videos.

# [Building a Deepfake Video Detection System](#toc.xhtml_s142a)

In this section, we will use Python code to build a program for the classification of videos as fake or real. You will need to have Anaconda Python 3 installed on your system, and you will also need to install the following Python libraries: OpenCV, Keras, and Tensorflow, in addition to the usual data science libraries, such as NumPy, Pandas, and Matplotlib.

**Here are the steps involved:**

1.  Install Python 3.
2.  Install required Python libraries.
3.  Load the dataset consisting of real and fake videos.
4.  Extract frames from videos.
5.  Crop central region of frames.
6.  Use the pre-trained Inception Net with preset weights of ImageNet dataset to extract feature vectors from each video frame.
7.  We will use a CNN + RNN model architecture for video classification.
8.  Train the model for binary classification of videos as real or fake.
9.  Evaluate the trained model.
10.  Use the model for inference.

**Dataset:**

We will use the Deepfake Detection Challenge’s sample training data set available on Kaggle (Deepfake Detection Challenge Data, 2019). This sample data contains 800 video files (real videos and fake videos included) in .mp4 format. The videos are placed in two folders – training and testing – with 400 videos each. A **`metadata.json`** file indicates the following four pieces of information for each video: the filename of the video file, whether the video is real or fake as its label, the name of the original video if the video is fake (indicating the name of the original video from which the fake was created), and the split, which is train for all videos in the training folder.

**Code:**

The following code is inspired by the Keras blog on Video classification (Paul, 2021) and these Kaggle Notebooks - DeepFake Starter Kit page at Kaggle (Deepfake Starter Kit, Kaggle, 2020) and (DB, 2022). Both notebooks were released under the Apache 2.0 Licence ([https://www.apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0)).

This code was implemented in Jupyter Notebook under Anaconda 3 Python Distribution (Python 3.11.9) on Windows 11 PC.

**Step 1: Import all required Python Libraries**

![](images/Figure8.13.jpg)

**Figure 8.13:** Code block 1 – Importing required libraries

**Step 2: Access the video data stored in your computer**

![](images/Figure8.14.jpg)

**Figure 8.14:** Code block 2 – Accessing the video

**Step 3: Read the** **`metadata.json`** **file into a dataframe**

The **`metadata.json`** file present in the training videos subfolder contains the following fields about each video file in the training sample videos:

1.  Name of the video file (mp4 format)
2.  **label**: ‘FAKE’ or ‘REAL’
3.  **split**: split has a value of ‘train’ for all the videos
4.  **original**: name of the original video from which this deepfake was created. This attribute has a value of ‘None’ for all REAL videos.

![](images/Figure8.15.jpg)

**Figure 8.15:** Snapshot of the metadata.json file

![](images/Figure8.16.jpg)

**Figure 8.16:** Code block 3 – Reading the metadata.json file into a pandas dataframe

![](images/Figure8.17.jpg)

**Figure 8.17:** metadata.json converted into a pandas dataframe

**Step 4: Let us get the list of all video file names in** **`test_dir`** **and store it as a dataframe**

![](images/Figure8.18.jpg)

**Figure 8.18:** Code block 4 – List of all test videos in a pandas dataframe

**Step 5: Next, we will need to specify the properties for our input and model’s training**

In the following code, we specify the size of each input frame to be 224 * 224 pixels, each frame has 3 color channels. So, the input layer of the classification model will take in the input frames of shape 224 * 224 * 3\. Other important parameters include batch size, number of epochs of training, maximum number of frames we want to be considered from each video, and the number of features to be extracted from each frame.

![](images/Figure8.19.jpg)

**Figure 8.19:** Code block 5 – Specify input properties

**Step 6: Now, we write some utility functions to extract frames from training videos and crop the central region of the extracted frames**

![](images/Figure8.20.jpg)

**Figure 8.20:** Code block 6 – Function to extract frames from video and crop the central portion of each frame

**Step 7: The function** **`extract_video_features()`** **is required to extract the landmark features from each video frame**

We have used the Inception Net model ‘’InveptionV3’’ pre-trained on the ImageNet dataset to extract the features from our video frames.

![](images/Figure8.21.jpg)

**Figure 8.21:** Code block 7 – Function to extract features from each video using InceptionV3 model

**Step 8: The function** **`preprocess_videos()`** **navigates over all videos and calls the** **`extract_video_features()`** **function to extract features from all frames of all the videos, it also creates a Boolean mask for each feature for each frame. The values in the Boolean mask indicate whether the corresponding feature is present in the frame or not.**

![](images/Figure8.22.jpg)

**Figure 8.22:** Code block 8 – Function to preprocess and prepare video for training the model

**Step 9: Let us split the training sample videos into train and test portions**

![](images/Figure8.23.jpg)

**Figure 8.23:** Code block 9 – Split training sample videos into two sub-portions for training and testing

**Output:**

`(360, 3) (40, 3)`

**Step 10: We will call the** **`preprocess_videos()`** **function to preprocess both the train and test videos created using** **`train_test_split()`** **above**

![](images/Figure8.24.jpg)

**Figure 8.24:** Code block 10 – Call preprocess_videos() to preprocess train and test subsets of videos

**Output:**

`Frame features in train set: (360, 40, 2048)`

`Frame masks in train set: (360, 40)`

Let us see what a mask looks like:

![](images/Figure8.25.jpg)

**Figure 8.25:** Code block 11 – A Boolean Mask for a specific video frame

**Step 11: Next, we define the structure of our RNN (GRU) model for video classification**

The comments in the following code explain the significance of each line of code here.

![](images/Figure8.26.jpg)

**Figure 8.26:** Code block 12 – Defining the GRU model for video classification

The following figure shows the details of our GRU model:

![](images/Figure8.27.jpg)

**Figure 8.27:** Structure of the model we will train for video classification task

**sStep 12: Next, we will train the above-defined model with the specified hyperparameters**

![](images/Figure8.28.jpg)

**Figure 8.28:** Code block 13 – Defining model checkpoint parameters and training the model

**Step 13: Let us now plot the training and validation accuracy and loss plots**

![](images/Figure8.29.jpg)

**Figure 8.29:** Code block 14 – Plotting the training and validation accuracy and loss plots

![](images/Figure8.30.jpg)

**Figure 8.30:** Training and Validation Accuracy Plots for the Video Classification Model

**Step 14: We will evaluate the trained model on the test videos**

![](images/Figure8.31.jpg)

**Figure 8.31:** Code block 15 – Evaluate the trained model on test videos

**Step 15: Using the model for inference - to predict the class of a single video**

To use the trained model for inference, we will need to first preprocess the input video in the same manner we pre-processed the training videos. The function **`preprocess_a_testvideo()`** does this and returns the features of every frame of the video and the frame mask.

![](images/Figure8.32.jpg)

**Figure 8.32:** Code block 16 – Preprocessing a single test video before running inference

The function **`classify_a_testvideo()`** calls the **`preprocess_a_testvideo()`** function for feature extraction and applies the trained model on the test video to predict its class – FAKE or REAL.

![](images/Figure8.33.jpg)

**Figure 8.33:** Code block 17 – Function to call mode.predict() to classify a pre-processed test video

Let us finally call the function **`classify_a_testvideo()`** to predict the class of a video using our trained model:

![](images/Figure8.34.jpg)

**Output:**

![](images/Figure8.34a.jpg)

**Figure 8.34:** Code block 18 – Classification label for the test video

# [Evaluation Metrics for Deepfake Video Detection Systems](#toc.xhtml_s143a)

Prominent metrics for evaluating the detection performance of the deepfake video detection systems include accuracy, log loss, and area under the ROC curve (AUC - ROC). Besides these, the time taken to make the decision and robustness to adversarial attacks are also a crucial factor, especially with real-time deepfake detection systems.

**1\. Accuracy**

Accuracy is the ratio of the number of correctly classified videos to the total number of videos classified by the detection system. In terms of true positives, true negatives, false positives, and false negatives (we defined these terms in *[Chapter 7, Detection of Deepfake Images](#c07.xhtml)*), accuracy is defined as:

![](images/206.jpg)

**2\. Log Loss**

Logarithmic loss measures the performance of a classifier that outputs probabilities. It is measured using the following formula:

![](images/206a.jpg)

Where,

*   **`pi`** is the predicted probability that the ith video sample belongs to the positive class (class 1, i.e., is fake).
*   **`yi`** is the actual class of the ith video sample (0 if it is real or 1 if it is fake).

When yi =1,

![](images/206b.jpg)

When yi = 0,

![](images/206c.jpg)

The Log Loss metric penalizes the model for being confident about an incorrect prediction (that is, *𝑝𝑖* close to 1 when *𝑦𝑖* is 0 or *𝑝𝑖* close to 0 when *𝑦𝑖* is 1).

**3\. Area under Receiver Operating Systems Curve (AUC-ROC)**

The area under the receiver operating curve (AUC-ROC) (Classification: ROC Curve and AUC, 2024) measures the ability of a classifier to distinguish between the positive and the negative classes in data. Calculation of AUC-ROC requires measuring the true positive rate and the false positive rate of the classifier.

True positive rate (sensitivity) is the ratio of the number of true positives identified by the classifier (number of fake videos correctly classified as fake by the classifier) to the total number of fake videos in the dataset. It measures how well the classifier detects deepfakes.

![](images/207.jpg)

False positive rate is the ratio of the number of videos incorrectly classified as fake (the videos that are real) to the total number of real videos in the dataset. It measures the classifiers tendency to misclassify real videos as fake:

![](images/207a.jpg)

AUC-ROC plots the curve showing the true positive rate versus the false positive rate of the classifier at various values of the threshold. The area under this curve is the value of AUC-ROC metric. A high value of AUC-ROC indicates a higher discrimination power of the detection system.

# [Conclusion](#toc.xhtml_s144a)

In this chapter, we explored various techniques used to create deepfakes, including face replacing and face enactment. We learned about various techniques like spatial and temporal analysis used by the researchers to detect deepfake videos. We also saw a step-by-step implementation of a deepfake video detection program. Finally, we saw important evaluation metrics for measuring the performance of the deepfake detection systems.

In the next chapter, we will explore different techniques for the detection of deepfake audio.

# [References](#toc.xhtml_s145a)

*   Fernandes, S., Raj, S., Ortiz, E., Vintila, I., Salter, M., Urosevic, G., & Jha, S. (2019). Predicting Heart Rate Variations of Deepfake Videos using Neural ODE. *IEEE/CVF International Conference on Computer Vision Workshop (ICCVW), Seoul, Korea (South).* Seoul.
*   Fried, O., Tewari, A., Michael, Z., Finkelstein, A., Shechtman, E., & Goldman, D. B. (2019). Text-based Editing of Talking-head Video. *arXiv:1906.01524v1*.
*   *Google Fact Check*. (2024). Retrieved from [https://toolbox.google.com/factcheck](https://toolbox.google.com/factcheck); [https://toolbox.google.com/factcheck/explorer/search](https://toolbox.google.com/factcheck/explorer/search)
*   Kim, H., Garrido, P., Tewari, A., Xu, W., Thies, J., & Nießner, M. (2018). Deep Video Portraits. *arXiv:1805.11714v1*.
*   Koopman, M., Rodriguez, A. M., & Geradts, Z. (2018). Detection of Deepfake Video Manipulation. *Proceedings of the 20th Irish Machine Vision and Image Processing Conference.*
*   Yu, P., Xia, Z., Fei, J., & Lu, Y. (2021). A Survey on Deepfake Video Detection. *IET Biometrics*.
*   *A Machine Learning Pipeline for Deepfake Detection*. (2022, November 11). Retrieved from [https://insights.sei.cmu.edu/](https://insights.sei.cmu.edu/); [https://insights.sei.cmu.edu/library/a-machine-learning-pipeline-for-deepfake-detection/](https://insights.sei.cmu.edu/library/a-machine-learning-pipeline-for-deepfake-detection/)
*   *AI-generated or Real?* (2024, June 10). Retrieved from [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/); [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)
*   *AP Fact Check*. (2024). Retrieved from [https://apnews.com/ap-fact-check](https://apnews.com/ap-fact-check): [https://apnews.com/ap-fact-check](https://apnews.com/ap-fact-check)
*   *Artificial intelligence, deepfakes, and the uncertain future of truth*. (2019, February 14). Retrieved from [https://www.brookings.edu/](https://www.brookings.edu/); [https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/](https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/)
*   Benpflaum, B., Dj, D., Kofman, I., Tester, J., Elliott, J., Metherd, J., … Kim, W. (2019). *Deepfake Detection Challenge. Kaggle.* Retrieved from [https://kaggle.com/competitions/deepfake-detection-challenge](https://kaggle.com/competitions/deepfake-detection-challenge)
*   Bonettini, N., Cannas, E. D., Mandelli, S., Bondi, L., Bestagini, P., & Tubaro, S. (2020). Video face manipulation detection through. *arXiv:2004.07676*.
*   Bunk, J., Bappy, J. H., Mohammed, T. M., Nataraj, L., Flenner, A., Manjunath, B. S., … Peterson, L. (2017). Detection and Localization of Image Forgeries using Resampling Features and Deep Learning. *arXiv:1707.00433v1*.
*   Chollet, F. (2017). Xception: Deep Learning with Depthwise Separable Convolutions. *IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, (pp. 1800-1807).
*   *Classification: ROC Curve and AUC*. (2024). Retrieved from [https://developers.google.com/](https://developers.google.com/): [https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc)
*   Cozzolino, D., & Verdoliva, L. (2018). Noiseprint: a CNN-based camera model fingerprint. *arXiv:1808.08396v1*.
*   DB, K. (2022). *Deepfake Detection on Images and Videos*. Retrieved from [https://www.kaggle.com](https://www.kaggle.com): [https://www.kaggle.com/code/krooz0/deep-fake-detection-on-images-and-videos](https://www.kaggle.com/code/krooz0/deep-fake-detection-on-images-and-videos)
*   *Deep Media AI*. (2024). Retrieved from [https://deepmedia.ai/](https://deepmedia.ai/)
*   *Deepfake Detection Challenge Data*. (2019). Retrieved from [https://www.kaggle.com](https://www.kaggle.com): [https://www.kaggle.com/competitions/deepfake-detection-challenge/data](https://www.kaggle.com/competitions/deepfake-detection-challenge/data)
*   *Deepfake Starter Kit, Kaggle*. (2020). Retrieved from [https://www.kaggle.com](https://www.kaggle.com): [https://www.kaggle.com/code/gpreda/deepfake-starter-kit/notebook](https://www.kaggle.com/code/gpreda/deepfake-starter-kit/notebook)
*   *Detect DeepFakes: How to counteract misinformation created by AI*. (2024, June 10). Retrieved from [https://www.media.mit.edu/](https://www.media.mit.edu/): [https://www.media.mit.edu/projects/detect-fakes/overview/](https://www.media.mit.edu/projects/detect-fakes/overview/)
*   Donahue, J., Hendricks, L. A., Rohrbach, M., Venugopalan, S., Guadarrama, S., Saenko, K., & Darrell, T. (2015). Long-term Recurrent Convolutional Networks for Visual Recognition and Description. *CVPR 2015.*
*   *Fake News & Digital Media Literacy: Fact-Checking Online Content*. (n.d.). Retrieved from 2024: [https://centralmethodist.libguides.com/fake_news/fact-checking_online_content](https://centralmethodist.libguides.com/fake_news/fact-checking_online_content)
*   *Fighting deepfakes when detection fails*. (2019, November 14). Retrieved from [https://www.brookings.edu](https://www.brookings.edu): [https://www.brookings.edu/articles/fighting-deepfakes-when-detection-fails/](https://www.brookings.edu/articles/fighting-deepfakes-when-detection-fails/)
*   *Google Research Blog*. (2019, September 24). Retrieved from [https://research.google/blog](https://research.google/blog); [https://research.google/blog/contributing-data-to-deepfake-detection-research/](https://research.google/blog/contributing-data-to-deepfake-detection-research/)
*   Groh, M., Epstein, Z., Firestone, C., & Picard, R. (2021). Deepfake detection by human crowds, machines, and machine-informed crowds. *PNAS*, 119 (1) e2110013119.
*   Groh, M., Epstein, Z., Firestone, C., & Picard, R. (2022). Deepfake detection by human crowds, machines, and machine-informed crowds. *Proceedings of the National Academy of Sciences* (p. e2110013119). PNAS.
*   Guera, D., & Delp, E. J. (2018). Deepfake video detection using recurrent. *15th IEEE International Conference on Advanced Video and Signal Based Surveillance (AVSS).*
*   Guo, X., Liu, X., Ren, Z., Grosz, S., & Masi, L. (2023). Hierarchical Fine-Grained Image Forgery Detection and Localization. *arXiv:2303.17111v1*.
*   Gurjar, S. B., & Padmanabhan, N. (2005). Study of various resampling techniques for high-resolution remote sensing imagery. *Journal of the Indian Society of Remote Sensing*.
*   *Image Classification*. (2024). Retrieved from [https://www.tensorflow.org/tutorials](https://www.tensorflow.org/tutorials): [https://www.tensorflow.org/tutorials/images/classification](https://www.tensorflow.org/tutorials/images/classification)
*   Korshunova, I., Shi, W., Dambre, J., & Theis, L. (2017). Fast face-swap using convolutional neural networks. *IEEE International Conference on Computer Vision* (pp. 3697–3705). IEEE.
*   Le, T.-N., Huy H, N., Junichi, Y., & Isao, E. (2021). OpenForensics: Multi-Face Forgery Detection And Segmentation In-The-Wild Dataset [V.1.0.0]. *International Conference on Computer Vision.*
*   Li, L., Bao, J., Yang, H., Chen, D., & Wen, F. (2020). FaceShifter: Towards High Fidelity And Occlusion Aware Face Swapping. *CVPR 2020.*
*   Li, L., Bao, J., Zhang, T., Yang, H., Chen, D., Wen, F., & Guo, B. (2019). Face X-ray for More General Face Forgery Detection. *arXiv:1912.13458*.
*   Li, Y., & Lyu, S. (2018). Exposing DeepFake Videos By Detecting Face Warping Artifacts. *arXiv:1811.00656*.
*   Liu, C., Zhu, T., Shen, S., & Zhou, W. (2023). Towards Robust GAN-generated Image Detection: a Multi-view Completion Representation. *arXiv:2306.01364v1*.
*   Lopez, D. G. (2024, May). *It’s an AI or a Person*. Retrieved from Kaggle.com: [https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/notebook](https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/notebook)
*   Malik, A., Kuribayashi, M., Abdullahi, S. M., & Khan, A. N. (2022). DeepFake Detection for Human Face Images.
*   *Media Forensics (MediFor)*. (2024, June 10). Retrieved from [https://www.darpa.mil/](https://www.darpa.mil/); [https://www.darpa.mil/program/media-forensics](https://www.darpa.mil/program/media-forensics)
*   *New Research Combats Burgeoning Threat of Deepfake Audio*. (2024, January 23). Retrieved from [https://www.ischool.berkeley.edu/](https://www.ischool.berkeley.edu/); [https://www.ischool.berkeley.edu/news/2024/new-research-combats-burgeoning-threat-deepfake-audio](https://www.ischool.berkeley.edu/news/2024/new-research-combats-burgeoning-threat-deepfake-audio)
*   Nguyen, H. H., Yamagishi, J., & Echizen, I. (2018). Capsule-Forensics: Using Capsule Networks to Detect Forged Images and Videos. *arXiv:1810.11215v1*.
*   Olszewski, K. (2017). Realistic Dynamic Facial Textures from a Single Image Using GANs. *2017 IEEE International Conference on Computer Vision (ICCV)* (pp. 5439-5448). Venice, Italy: IEEE.
*   Paul, S. (2021, 12 08). *[https://keras.io](https://keras.io)*. Retrieved from Video Classification: [https://keras.io/examples/vision/video_classification/](https://keras.io/examples/vision/video_classification/)
*   Perov, I., Geo, D., Chervoniy, N., Liu, K., Marangonda, S., Ume, C., … Facenheim, C. (2020). DeepFaceLab: Integrated, flexible and extensible face-swapping framework. *arXiv:2005.05535v5*.
*   *Political Deepfakes: social media trend or genuine threat?* (2022, September 06). Retrieved from [https://www.dacbeachcroft.com/](https://www.dacbeachcroft.com/); [https://www.dacbeachcroft.com/en/What-we-think/political-deepfakes-social-media-trend-or-genuine-threat](https://www.dacbeachcroft.com/en/What-we-think/political-deepfakes-social-media-trend-or-genuine-threat)
*   *Politics Fact Check*. (2024). Retrieved from [https://www.npr.org](https://www.npr.org); [https://www.npr.org/sections/politics-fact-check](https://www.npr.org/sections/politics-fact-check)
*   *Politifact*. (2024). Retrieved from [https://www.politifact.com/](https://www.politifact.com/)
*   Qi, H., Guo, Q., Juefei-Xu, F., Xie, X., Ma, L., Feng, W., … Zhao, J. (2020). DeepRhythm: Exposing DeepFakes with Attentional Visual Heartbeat Rhythms. *arXiv:2006.07634*.
*   Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). *FaceForenscis++ GithHub*. Retrieved from [https://github.com/ondyari/FaceForensics](https://github.com/ondyari/FaceForensics)
*   *State of Deepfakes*. (2023). Retrieved from [www.homesecurityheroes.com](http://www.homesecurityheroes.com); [https://www.homesecurityheroes.com/state-of-deepfakes/#key-findings](https://www.homesecurityheroes.com/state-of-deepfakes/#key-findings)
*   Suwajanakorn, S., Seitz, S. M., & Kemelmacher-Shlizerman, I. (2017). Synthesizing Obama: learning lip sync from audio. *ACM Transactions on Graphics (TOG)*, 1-13.
*   Szegedy, C., Vanhoucke, V., Loffe, S., Shlens, J., & Wojna, Z. (n.d.). Rethinking the inception architecture for computer vision. *IEEE Conference on Computer Vision and Pattern Recognition*, (pp. 2818-2826).
*   *Tackling the DeepFake Detection Challenge*. (2019). Retrieved from [https://www.albany.edu](https://www.albany.edu); [https://www.albany.edu/cnse/news/2019-tackling-deepfake-detection-challenge](https://www.albany.edu/cnse/news/2019-tackling-deepfake-detection-challenge)
*   Tan, M., & Le, Q. (2019). Efficientnet: Rethinking model scaling for convolutional neural networks. *International conference on machine learning*, (pp. 6105–6114).
*   *The rise of deepfakes: navigating their impact on reputation and business*. (2024, March 20). Retrieved from [www.mishcon.com](http://www.mishcon.com); [https://www.mishcon.com/news/the-rise-of-deepfakes-navigating-their-impact-on-reputation-and-business#:~:text=Deepfake%20fraud%20material%20has%20reportedly,money%20or%20sensitive%20commercial%20information](https://www.mishcon.com/news/the-rise-of-deepfakes-navigating-their-impact-on-reputation-and-business#:~:text=Deepfake%20fraud%20material%20has%20reportedly,money%20or%20sensitive%20commercial%20information).
*   Thies, J., Zollhofer, M., Stamminger, M., Theobalt, C., & Niebner, M. (2016). Face2Face: Real-time Face Capture and Reenactment of RGB Videos. *arXiv:2007.14808v1*.
*   *Using AI to Detect Seemingly Perfect Deep-Fake Videos*. (2020, October 13). Retrieved from [https://hai.stanford.edu/](https://hai.stanford.edu/); [https://hai.stanford.edu/news/using-ai-detect-seemingly-perfect-deep-fake-videos](https://hai.stanford.edu/news/using-ai-detect-seemingly-perfect-deep-fake-videos)
*   *[www.snopes.com](http://www.snopes.com)*. (2024). Retrieved from [https://www.snopes.com/](https://www.snopes.com/)
*   *[www.thesslstore.com](http://www.thesslstore.com)*. (2023, December 11). Retrieved from Generative AI Statistics: [https://www.thesslstore.com/blog/generative-ai-statistics/](https://www.thesslstore.com/blog/generative-ai-statistics/)
*   Yang, X., Li, Y., & Lyu, S. (2018). Exposing Deep Fakes Using Inconsistent Head Poses. *arXiv:1811.00661*.
*   Zhang, Y., Colman, B., Shahriyari, A., & Bharaj, G. (2024). Common Sense Reasoning for Deepfake Detection. *arXiv:2402.00126v1*.
*   Zhou, P., Han, X., Morariu, V. I., & Davis, L. S. (2018). Two-stream neural networks for tampered face detection. *arXiv:1803.11276v1*.

# [CHAPTER 9](#toc.xhtml_c09)

# [Detection of Deepfake Audio](#toc.xhtml_c09)

# [Introduction](#toc.xhtml_s146a)

A deepfake audio is a piece of audio that is created by manipulating an original audio using AI or is completely generated using AI. Deepfake audio though can be useful for certain tasks like giving their voice back to the patients of Amyotrophic Lateral Sclerosis (ALS) by voice cloning, and text-to-speech systems, they also have been misused in many ways. Manipulating or imitating a human voice (logical access voice spoofing) is often carried out to deceive automated voice recognition systems. People with malicious intentions have used deepfake audio to impersonate people by mimicking their voices and commit financial fraud; it has been used to manipulate public opinion and disturb democratic societies.

In this chapter, we will learn about various techniques and methods used to build deepfake audio detection systems.

# [Structure](#toc.xhtml_s147a)

In this chapter, we will discuss the following topics:

*   Deepfake Audio
*   Creation of Deepfake Audio
*   Techniques for Detection of Deepfake Audio
*   Building a Deepfake Audio Detection System

# [Deepfake Audio](#toc.xhtml_s148a)

A deepfake audio is a piece of audio containing human voice or speech that has been generated entirely using AI or by manipulating authentic audio using AI. The artificially generated voice can be used to build personal digital assistants like Google Alexa, read out digital books to us in multiple languages, or enable people who have lost their voice due to illness to communicate verbally again. However, there is a strong potential for their misuse as well.

Voice cloning has been used to spread misinformation, to carry out financial frauds, and to break into the security systems of institutions. There have been incidents of voice-based phishing to steal money or blackmail people. In 2020, fraudsters used deepfake technology to clone the voice of the director of a company to convince a branch manager to transfer $35 million to them (Brewster, 2023).

![](images/Figure9.1.jpg)

**Figure 9.1:** Fraudsters steal millions of dollars from a Japanese company (Brewster, 2023)

There have been other controversial uses of deepfake audio technology. For example, the voice of the celebrity chef and presenter Anthony Bourdain who passed away in 2028 was recreated using deepfake audio technology to read short extracts of his writings in a movie based on the life of the late actor. This use of AI to generate the voice of the late actor was not disclosed to the viewers, and apparently, it was indistinguishable from his real voice (AI narration of chef Anthony Bourdain’s voice sparks row, 2021).

![](images/Figure9.2.jpg)

**Figure 9.2:** AI Voice cloning was used to recreate the voice of a deceased person for a movie (AI narration of chef Anthony Bourdain’s voice sparks row, 2021)

Artists in the music and entertainment industry are exploring the use of AI not only to get creative ideas but also to generate lyrics, music, videos, or all of them using AI. This is not received well by most of the fans who want the piece of art from their favorite artists to come from the heart of the artist and reflect their authentic emotions (Lawton, 2024).

![](images/Figure9.3.jpg)

**Figure 9.3:** Cloning the voice of actors using deepfake technology (Palmai, 2021)

During 2023 Slovakia elections, deepfake audio was used to tarnish the reputation of two political party leaders. This deepfake audio shared on Facebook represented them discussing how to rig the country’s election (Meaker, 2023).

![](images/Figure9.4.jpg)

**Figure 9.4:** Deepfake audio can hurt the democratic process

# [Generation of Deepfake Audio](#toc.xhtml_s149a)

Over the last few years, deep learning models for text-to-speech synthesis and voice conversion have been able to generate speech that is almost indistinguishable from human speech. Deepfake audio generation requires the generative deep neural network models to be trained on the actual voice of a person for a specific duration.

With advances in generative AI technology, we can now train these models on truly short audio clips (as short as 3 seconds) of the target person to generate realistic audio clones that capture not just the accent and pronunciation of the target person but also deeper properties including – timber (harmonic content and overall sound characteristics), pitch (frequency of the voice), prosody (intonation, rhythm, and stress), speed of talking and pattern of pauses in speech, emotional tone, loudness and dynamic variations in volume of a person’s speech, and other subtle articulations. Known deepfake audio attacks often implement voice impersonation, replay, voice conversion, or complete synthesis using AI (Evans, Kinnunen, & Yamagishi, 2013).

Let us see the components of an audio that can be manipulated or generated using AI to create deepfake audio:

*   Characteristics of the voice of a human speaker like pitch, tone, accent, dialect, and speaking style: By learning these characteristics, AI models can generate audio mimicking a real person’s audio. This includes precise matching of phonemes and articulation of words and sentences in the generated voice to that of the original human speaker. AI models can also recreate speech with disorders in case the original human speaker has them.
*   AI can generate multiple speaker conversations by generating several distinct voices that can interact with one another following a correct contextual logical flow: AI models can generate audio suitable for specific contexts like casual conversation, formal speeches, and professional discussions.
*   Ambient sounds and room acoustics: AI models can inject background sounds and noise to create realistic deepfake audio. This includes traffic noises, sound of rain or thunder, noises of humans talking, sound of footsteps, human sighs, coughs, laughter or breathing, sounds of door creaks, noise of a pet animal, and so on. AI models can also generate noise to simulate the reverberation for distinct types of environments like an indoor room, a stage, or an open-air stadium.
*   AI models can inject specific emotional expressions, including happiness, sadness, surprise, and more, to match the verbal content of an audio being generated: This also includes matching the prosody (intonation, stress, and rhythm) of different emotions in the audio.

Based on the type of manipulation carried out, deepfake audio can be of one of the following types:

*   A Text-to-Speech (TTS) deepfake in which a human speaker is impersonated, or the contents of a human’s speech are manipulated using AI.
*   Voice Conversion deepfake in which a speaker is impersonated.
*   Emotion deepfake in which the emotion of the original audio is manipulated to change the message and the impact of the audio.
*   Acoustic scene deepfake in which the acoustics of the audio are manipulated.

In addition to cloning human speech, AI models can also synthesize or manipulate the following types of sounds:

*   Animal calls resembling realistic calls of animals like dogs, cats, and cows.
*   Sound of musical instruments and complete musical compositions.
*   Natural sounds like rain, thunder, and wind.
*   Sounds of machinery, engines, and electronic devices.

AI-generated voice is often used to give speech for characters in animated movies and to give robots a voice that matches the style of a human. It is used in personalized text-to-speech systems, digital assistants, and translation systems. AI-generated voice has a great application in enabling people with diseases like Amyotrophic Lateral Sclerosis (ALS) to use their own again by voice cloning.

However, this technology has also been misused to spread fake information and propaganda to manipulate public opinion and destabilize societies. Deepfake audios are being used to swindle or threaten people and steal money by pretending to be legitimate service providers or a family member.

As the use of voice to interface with computers and other digital devices grows, it is vital to have robust techniques to identify deepfake audio from authentic audio and perform automatic speaker verification.

# [Techniques for Detection of Deepfake Audio](#toc.xhtml_s150a)

Various techniques can be used for the detection of deepfake audio. These techniques try to identify anomalies that may indicate an AI manipulation in the audio. In the audio deepfake detection competitions like Audio Deep synthesis Detection challenge (ADD) (Audio Deep Synthesis Detection, 2021) and Automated Speaker Verification and Spoofing Countermeasures Challenge (ASVspoof) (Automated Speaker Verification and Spoofing Countermeasures Challenge, 2024), participants contributed many effective methods for the task of audio deepfake detection.

In 2015, statistical models like Hidden Markov Models (HMMs) and Gaussian Mixture Models were used for the task of detecting deepfake audio (Wu, et al., 2015). These models analyzed the statistical properties of the audio signals to identify patterns and clusters in the audio input. With the use of deep learning methods, the performance of deepfake audio detection has improved.

Commonly used techniques for deepfake audio detection (Yi, et al., 2023) belong to two categories – first, the techniques that first extract features from the audio and then use those features to classify the audio as fake or real, and second category of techniques perform an end-to-end detection task on audio input.

*   Techniques that first extract the features from audio and then use the extracted features with a classification algorithm for deepfake audio detection:

    These techniques extract the discriminative features from a piece of audio using signal processing techniques like Fourier transform or Wavelet transform and then use these features with a classification algorithm to identify deepfake audio (Chen, Kumar, Nagarsheth, Sivaraman, & Khoury, 2020).

    While Fourier transform can help analyze the frequency characteristics of the audio signal, Wavelet transform enables the analysis of both time and frequency domain components of the audio signal. This allows for more accurate pattern recognition in the signal. The extracted features capture the artifacts due to the use of AI to manipulate or generate the audio.

    Prominent classes of features that are useful for audio classification tasks include short-term and long-term spectral features, prosodic features, and deep neural network (DNN) features. While the spectral and prosodic features often involve handcrafting, deep features are the features extracted by the initial layers of a deep neural network automatically.

    Short-term spectral features consisting of short-term magnitude and phase information of the audio are extracted from short audio clips of a duration of 20-30 milliseconds using Short-Term Fourier transform on them. These features are derived from magnitude, power, and phase spectrum of the signal (Yi, et al., 2023).

    They capture only features within a short context length of the audio. Long-term features can capture the essence of longer contexts in an audio clip. Prosodic features like pitch, phone duration and pause statistics, and energy distribution are long-term features and capture the essential information in the longer contexts of audio.

    DNN features are automatically learned by a deep neural network. First, a Short-Term Fourier transform is applied to the audio signals to obtain spectrograms. These spectrograms are then used as input to the deep neural networks for extraction of features.

    In (Yu, Tan, Ma, & Guo, 2017), the authors used a neural network known as Filter Bank Neural Network (FBNN) to extract features. This FBNN used short-term power spectrum of the audio as input, and the first hidden layer (using linear activation function) extracted non-negative, band-limited filter banks from the input. The learned weights at the first hidden layer were used as a filter bank matrix.

    These learned filter banks captured more discriminative features of an audio signal. After cepstral analysis of the filter banks, they obtained a new type of feature known as deep neural network filter bank cepstral coefficients, which were shown to be highly effective in discriminating fake audio using a Gaussian Mixture Model maximum-likelihood classifier.

    Other approaches to extract DNN features include the use of a convolutional restricted Boltzmann machine architecture and a one-dimensional convolutional neural network.

*   Techniques that perform end-to-end detection of fake audio:

    This group of techniques does not use hand-crafted features usually. It uses a deep neural network in which the initial layers perform feature extraction and the later layers classify the input sample. Prominent deep learning models used for deepfake audio detection include convolutional neural networks, residual networks (ResNet), graph neural networks, transformers, and differentiable architecture search networks. These deep neural network-based classifiers can learn spectral features of an audio signal directly from the raw audio waveforms.

    Researchers in (Zeghidour, et al., 2018) used a CNN architecture to learn time-domain filter banks to extract features from raw waveforms, which were then fed to further layers of the CNN for the task of classifying phones. The time-domain features in this approach are the fine-tuned versions of mel-frequency spectral coefficients (MFSC) or mel-filterbanks. The mel-frequency spectral coefficients are known to capture essential information about speech features.

    RawNet (Jung, Heo, Kim, Shim, & Yu, 2019) is a deep learning architecture with two deep neural networks: first, the network takes in raw waveforms of speech and extracts feature embeddings, and the second neural network performs classification. RawNet2 (Jung, Kim, Shim, Kim, & Yu, 2020) is an improvement over the RawNet architecture.

    The advantage to using raw waveforms as input is that it can lead to the extraction of multiple frequency responses by convolutional kernels as compared to when spectrograms are used as input. This is primarily because spectrograms consist of linear combinations of frequency bands restricting CNN kernels to seeing only fixed frequency regions at a time.

    The deep learning architecture used in RawNet consisted of an input layer, a convolutional layer, few residual blocks, followed by a gated recurrent unit, speaker embeddings, and a final output layer.

    Residual networks (ResNet), which are deep neural networks with residual mappings, are also used for the task of detecting fake speech (Ma, Ren, & Xu, 2021). Transformer models are also used to model local and global features in raw audio waveforms. Rawformer (Liu, et al., 2023) is a deep learning architecture consisting of a convolutional layer and a transformer model.

# [Building a Deepfake Audio Detection System](#toc.xhtml_s151a)

In this section, we will use Python code to build a program for the classification of audio as fake or real. You will need to have Anaconda Python 3 installed on your computer and you also need to install the Python libraries – tensorflow, keras, and librosa – besides the usual data science libraries – NumPy, Pandas, sklearn, and Matplotlib.

**Here are the steps involved:**

1.  Install Python 3.
2.  Install required Python libraries.
3.  Load the dataset consisting of real and fake audio.
4.  Extract the Mel-frequency cepstral coefficient (MFCC) features from audio files using librosa library and record the labels of real and fake audio files
5.  Split the feature set and labels into training and test portions.
6.  Train a CNN model on audio features and labels.
7.  Evaluate the trained model.
8.  Use the model for inference.

**Dataset:**

We will use the DEEP-VOICE (Bird & Lotfi, 2023) dataset available on Kaggle (**[https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition?select=KAGGLE](https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition?select=KAGGLE)**) for the task of detecting AI-generated speech.

The dataset has samples (**`.wav`** files) of the actual speech of eight celebrities and the deepfake speech samples, which are generated by an AI technique called as retrieval-based voice conversion. All audio files are placed in two subfolders named REAL and FAKE, respectively, within a folder named **`“Audio”.`** The name of the subfolder is used as the label for the files contained in it.

Real audio files are named with the name of the speaker, and fake audio files are named in the format **`“originalspeaker-to-convertedspeaker.wav”`**. In these fake samples, the voice of one person has been converted to that of others. The dataset is available under the MIT License.

# [Code](#toc.xhtml_s152a)

The code given here is inspired by the solutions to DEEP-VOICE: DeepFake Voice Recognition at Kaggle.com ([https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition](https://www.kaggle.com/datasets/birdy654/deep-voice-deepfake-voice-recognition))

This code was implemented in Jupyter Notebook under Anaconda 3 Python Distribution (Python 3.11.9) on a Windows 11 PC.

**Step 1: Import all required Python Libraries**

![](images/Figure9.5.jpg)

**Figure 9.5:** Code block 1: Import required libraries

**Step 2: Load real and fake audio files and their labels**

![](images/Figure9.6.jpg)

**Figure 9.6:** Code block 2 – Load data and labels

The dataset has 8 real files and 56 fake files, so a total of 64 audio files. Hence, there are 56 “FAKE” labels and 8 “REAL” labels.

**Output:**

![](images/Figure9.7.jpg)

**Figure 9.7:** Output showing file paths and their labels

**Step 3: Let us plot the Mel-spectrogram of a real audio musk-original.wav and that of the Mel-spectrogram corresponding fake audio musk-original.wav using librosa:**

![](images/Figure9.8.jpg)

**Figure 9.8:** Code block 3 – Plotting Mel-Spectrograms for real and fake audio

![](images/Figure9.9.jpg)

**Figure 9.9:** Mel-Spectrogram plot of Real and Fake audio file

**Step 4: Let us write a function to extract Mel-Frequency Cepstral Coefficients from audio files**

![](images/Figure9.10.jpg)

**Figure 9.10:** Code block 4 – Function to extract features from audio

**Step 5: Call the** **`extract_mfcc_features ()`** **function on our audio files**

![](images/Figure9.11.jpg)

**Figure 9.11:** Code block 5 – Extract features and observe their shape

**Step 6: Split feature set and labels into train and test portions**

![](images/Figure9.12.jpg)

**Figure 9.12:** Code block 6 – Split features and labels into train and test portions

**Step 7: Initialize a CNN model for classification using features and labels**

![](images/Figure9.13.jpg)

**Figure 9.13:** Code block 7 – Define the CNN model for classification

**Step 8: Compile and fit the model**

We are using **`adam`** optimizer, with **`binary_crossentropy`** loss function, to measure the accuracy metric of the classification model. The training will run for 500 **`epochs`** on a **`batch size`** of 32.

![](images/Figure9.14.jpg)

**Figure 9.14:** Code block 8 – Compile and train the model

![](images/Figure9.15.jpg)

**Figure 9.15:** Summary of the classification model

**Step 9: Evaluate the model performance on test set**

![](images/Figure9.16.jpg)

**Figure 9.16:** Code block 9 – Evaluate the model on test data

**Step 10: Let us see the labels predicted by the model and the real labels**

![](images/Figure9.17.jpg)

**Figure 9.17:** Code block 10 – Labels predicted by the model and the real labels

**Step 11: Use the trained model to infer label of a test audio**

First, we need a function to extract features from the single audio file. This function extracts features similar to the features used to train the model.

![](images/Figure9.18.jpg)

**Figure 9.18:** Code block 11 – Function to extract features from a single audio

Next, we define a function to classify the single audio based on the extracted features.

![](images/Figure9.19.jpg)

**Figure 9.19:** Code block 12 – Function to classify single audio based on the extract features

**Step 12: Use the above function to predict the label of an audio**

![](images/Figure9.20.jpg)

**Figure 9.20:** Code block 13 – Inference on a single audio file

Prominent metrics for evaluating the detection performance of the deepfake video detection systems include accuracy, log loss, and area under the ROC curve (AUC - ROC). Besides these, the time taken to make the decision and robustness to adversarial attacks are also crucial factors, especially with real-time deepfake detection systems.

# [Conclusion](#toc.xhtml_s153a)

In this chapter, we learned about various types of attacks that can be perpetrated using deepfake audio. We saw the techniques used to generate deepfake audio, including the components of an audio that can be manipulated using AI to create deepfakes. We explored various techniques used to detect deepfake audio, including techniques that separate feature extraction from classification and the end-to-end techniques of detection. We finally built an audio classification system that differentiates real audio from fake one.

In the next chapter, we will explore a complete case study of a deep fake detection system.

# [References](#toc.xhtml_s154a)

*   Fernandes, S., Raj, S., Ortiz, E., Vintila, I., Salter, M., Urosevic, G., & Jha, S. (2019). Predicting Heart Rate Variations of Deepfake Videos using Neural ODE. *IEEE/CVF International Conference on Computer Vision Workshop (ICCVW), Seoul, Korea (South).* Seoul.
*   Fried, O., Tewari, A., Michael, Z., Finkelstein, A., Shechtman, E., & Goldman, D. B. (2019). Text-based Editing of Talking-head Video. *arXiv:1906.01524v1*.
*   *Google Fact Check*. (2024). Retrieved from [https://toolbox.google.com/factcheck](https://toolbox.google.com/factcheck); [https://toolbox.google.com/factcheck/explorer/search](https://toolbox.google.com/factcheck/explorer/search)
*   Kim, H., Garrido, P., Tewari, A., Xu, W., Thies, J., & Nießner, M. (2018). Deep Video Portraits. *arXiv:1805.11714v1*.
*   Koopman, M., Rodriguez, A. M., & Geradts, Z. (2018). Detection of Deepfake Video Manipulation. *Proceedings of the 20th Irish Machine Vision and Image Processing conference.*
*   Yu, P., Xia, Z., Fei, J., & Lu, Y. (2021). A Survey on Deepfake Video Detection. *IET Biomerics*.
*   *A Machine Learning Pipeline for Deepfake Detection*. (2022, November 11). Retrieved from [https://insights.sei.cmu.edu/](https://insights.sei.cmu.edu/); [https://insights.sei.cmu.edu/library/a-machine-learning-pipeline-for-deepfake-detection/](https://insights.sei.cmu.edu/library/a-machine-learning-pipeline-for-deepfake-detection/)
*   *AI narration of chef Anthony Bourdain’s voice sparks row*. (2021, July 16). Retrieved from [https://www.bbc.com](https://www.bbc.com); [https://www.bbc.com/news/technology-57842514](https://www.bbc.com/news/technology-57842514)
*   *AI-generated or Real?* (2024, June 10). Retrieved from [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/): [https://detectfakes.kellogg.northwestern.edu/](https://detectfakes.kellogg.northwestern.edu/)
*   *AP Fact Check*. (2024). Retrieved from [https://apnews.com/ap-fact-check](https://apnews.com/ap-fact-check)
*   *Artificial intelligence, deepfakes, and the uncertain future of truth*. (2019, February 14). Retrieved from [https://www.brookings.edu/](https://www.brookings.edu/); [https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/](https://www.brookings.edu/articles/artificial-intelligence-deepfakes-and-the-uncertain-future-of-truth/)
*   *Audio Deep Synthesis Detection*. (2021). Retrieved from addchallenge.cn: [http://addchallenge.cn/](http://addchallenge.cn/)
*   *Automated Speaker Verification and Spoofing Countermeasures Challenge*. (2024). Retrieved from [https://www.asvspoof.org/](https://www.asvspoof.org/); [https://www.asvspoof.org/](https://www.asvspoof.org/)
*   Benpflaum, B., Dj, D., Kofman, I., Tester, J., Elliott, J., Metherd, J., … Kim, W. (2019). *Deepfake Detection Challenge. Kaggle.* Retrieved from [https://kaggle.com/competitions/deepfake-detection-challenge](https://kaggle.com/competitions/deepfake-detection-challenge)
*   Bird, J. J., & Lotfi, A. (2023). Real-time Detection of AI-Generated Speech for DeepFake Voice Conversion. *arXiv:2308.12734*.
*   Bonettini, N., Cannas, E. D., Mandelli, S., Bondi, L., Bestagini, P., & Tubaro, S. (2020). Video face manipulation detection through. *arXiv:2004.07676*.
*   Brewster, T. (2023, May 2). *Fraudsters Cloned Company Director’s Voice In $35 Million Heist, Police Find*. Retrieved from [https://www.forbes.com/](https://www.forbes.com/); [https://www.forbes.com/sites/thomasbrewster/2021/10/14/huge-bank-fraud-uses-deep-fake-voice-tech-to-steal-millions/](https://www.forbes.com/sites/thomasbrewster/2021/10/14/huge-bank-fraud-uses-deep-fake-voice-tech-to-steal-millions/)
*   Bunk, J., Bappy, J. H., Mohammed, T. M., Nataraj, L., Flenner, A., Manjunath, B. S., … Peterson, L. (2017). Detection and Localization of Image Forgeries using Resampling Features and Deep Learning. *arXiv:1707.00433v1*.
*   Chen, T., Kumar, A., Nagarsheth, P., Sivaraman, G., & Khoury, E. (2020). Generalization Of Audio Deepfake Detection. *The Speaker and Language Recognition Workshop (Odyssey 2020).* Tokyo.
*   Chollet, F. (2017). Xception: Deep Learning with Depthwise Separable Convolutions. *IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, (pp. 1800-1807).
*   *Classification: ROC Curve and AUC*. (2024). Retrieved from [https://developers.google.com/](https://developers.google.com/); [https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc)
*   Cozzolino, D., & Verdoliva, L. (2018). Noiseprint: a CNN-based camera model fingerprint. *arXiv:1808.08396v1*.
*   DB, K. (2022). *Deepfake Detection on Images and Videos*. Retrieved from [https://www.kaggle.com](https://www.kaggle.com); [https://www.kaggle.com/code/krooz0/deep-fake-detection-on-images-and-videos](https://www.kaggle.com/code/krooz0/deep-fake-detection-on-images-and-videos)
*   *Deep Media AI*. (2024). Retrieved from [https://deepmedia.ai/](https://deepmedia.ai/)
*   *Deepfake Detection Challenge Data*. (2019). Retrieved from [https://www.kaggle.com](https://www.kaggle.com); [https://www.kaggle.com/competitions/deepfake-detection-challenge/data](https://www.kaggle.com/competitions/deepfake-detection-challenge/data)
*   *Deepfake Starter Kit, Kaggle*. (2020). Retrieved from [https://www.kaggle.com](https://www.kaggle.com); [https://www.kaggle.com/code/gpreda/deepfake-starter-kit/notebook](https://www.kaggle.com/code/gpreda/deepfake-starter-kit/notebook)
*   *Detect DeepFakes: How to counteract misinformation created by AI*. (2024, June 10). Retrieved from [https://www.media.mit.edu/](https://www.media.mit.edu/); [https://www.media.mit.edu/projects/detect-fakes/overview/](https://www.media.mit.edu/projects/detect-fakes/overview/)
*   Donahue, J., Hendricks, L. A., Rohrbach, M., Venugopalan, S., Guadarrama, S., Saenko, K., & Darrell, T. (2015). Long-term Recurrent Convolutional Networks for Visual Recognition and Description. *CVPR 2015.*
*   Evans, N., Kinnunen, T., & Yamagishi, J. (2013). Spoofing and countermeasures for automatic speaker verification. *Proc. Interspeech*, (pp. 925-929).
*   *Fake News & Digital Media Literacy: Fact-Checking Online Content*. (n.d.). Retrieved from 2024: [https://centralmethodist.libguides.com/fake_news/fact-checking_online_content](https://centralmethodist.libguides.com/fake_news/fact-checking_online_content)
*   *Fighting deepfakes when detection fails*. (2019, November 14). Retrieved from [https://www.brookings.edu](https://www.brookings.edu); [https://www.brookings.edu/articles/fighting-deepfakes-when-detection-fails/](https://www.brookings.edu/articles/fighting-deepfakes-when-detection-fails/)
*   *Google Research Blog*. (2019, September 24). Retrieved from [https://research.google/blog](https://research.google/blog): [https://research.google/blog/contributing-data-to-deepfake-detection-research/](https://research.google/blog/contributing-data-to-deepfake-detection-research/)
*   Groh, M., Epstein, Z., Firestone, C., & Picard, R. (2021). Deepfake detection by human crowds, machines, and machine-informed crowds. *PNAS*, 119 (1) e2110013119.
*   Groh, M., Epstein, Z., Firestone, C., & Picard, R. (2022). Deepfake detection by human crowds, machines, and machine-informed crowds. *Proceedings of the National Academy of Sciences* (p. e2110013119). PNAS.
*   Guera, D., & Delp, E. J. (2018). Deepfake video detection using recurrent. *15th IEEE International Conference on Advanced Video and Signal Based Surveillance (AVSS).*
*   Guo, X., Liu, X., Ren, Z., Grosz, S., & Masi, L. (2023). Hierarchical Fine-Grained Image Forgery Detection and Localization. *arXiv:2303.17111v1*.
*   Gurjar, S. B., & Padmanabhan, N. (2005). Study of various resampling techniques for high-resolution remote sensing imagery. *Journal of the Indian Society of Remote Sensing*.
*   *Image Classification*. (2024). Retrieved from [https://www.tensorflow.org/tutorials](https://www.tensorflow.org/tutorials): [https://www.tensorflow.org/tutorials/images/classification](https://www.tensorflow.org/tutorials/images/classification)
*   Jung, J.-w., Heo, H.-S., Kim, J.-h., Shim, H.-j., & Yu, H.-J. (2019). RawNet: Advanced end-to-end deep neural network using raw waveforms for text-independent speaker verification. *[https://arxiv.org/pdf/1904.08104v2](https://arxiv.org/pdf/1904.08104v2)*.
*   Jung, J.-w., Kim, S.-b., Shim, H.-j., Kim, J.-h., & Yu, H.-J. (2020). Improved RawNet with Feature Map Scaling for Text-independent Speaker Verification using Raw Waveforms. *arXiv:2004.00526v2*.
*   Korshunova, I., Shi, W., Dambre, J., & Theis, L. (2017). Fast face-swap using convolutional neural networks. *IEEE International Conference on Computer Vision* (pp. 3697–3705). IEEE.
*   Lawton, M. (2024, July 16). *Will K-pop’s AI experiment pay off?* Retrieved from [https://www.bbc.com](https://www.bbc.com): [https://www.bbc.com/news/articles/c4ngr3r0914o](https://www.bbc.com/news/articles/c4ngr3r0914o)
*   Le, T.-N., Huy H, N., Junichi, Y., & Isao, E. (2021). OpenForensics: Multi-Face Forgery Detection And Segmentation In-The-Wild Dataset [V.1.0.0]. *International Conference on Computer Vision.*
*   Li, L., Bao, J., Yang, H., Chen, D., & Wen, F. (2020). FaceShifter: Towards High Fidelity And Occlusion Aware Face Swapping. *CVPR 2020.*
*   Li, L., Bao, J., Zhang, T., Yang, H., Chen, D., Wen, F., & Guo, B. (2019). Face X-ray for More General Face Forgery Detection. *arXiv:1912.13458*.
*   Li, Y., & Lyu, S. (2018). Exposing DeepFake Videos By Detecting Face Warping Artifacts. *arXiv:1811.00656*.
*   Liu, C., Zhu, T., Shen, S., & Zhou, W. (2023). Towards Robust GAN-generated Image Detection: a Multi-view Completion Representation. *arXiv:2306.01364v1*.
*   Liu, X., Liu, M., Wang, L., Lee, K.-A., Zhang, H., & Dang, J. (2023). Leveraging positional-related local-global dependency for synthetic speech detection. *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP).*
*   Lopez, D. G. (2024, May). *It’s an AI or a Person*. Retrieved from Kaggle.com: [https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/notebook](https://www.kaggle.com/code/diegoguizanlopez/it-s-an-ai-or-a-person/notebook)
*   Ma, Y., Ren, Z., & Xu, S. (2021). Rw-resnet: A novel speech anti-spoofing model using raw waveform. *Interspeech*.
*   Malik, A., Kuribayashi, M., Abdullahi, S. M., & Khan, A. N. (2022). DeepFake Detection for Human Face Images.
*   Meaker, M. (2023, Oct 3). *Slovakia’s Election Deepfakes Show AI Is a Danger to Democracy*. Retrieved from [https://www.wired.com](https://www.wired.com); [https://www.wired.com/story/slovakias-election-deepfakes-show-ai-is-a-danger-to-democracy/](https://www.wired.com/story/slovakias-election-deepfakes-show-ai-is-a-danger-to-democracy/)
*   *Media Forensics (MediFor)*. (2024, June 10). Retrieved from [https://www.darpa.mil/](https://www.darpa.mil/); [https://www.darpa.mil/program/media-forensics](https://www.darpa.mil/program/media-forensics)
*   *New Research Combats Burgeoning Threat of Deepfake Audio*. (2024, January 23). Retrieved from [https://www.ischool.berkeley.edu/](https://www.ischool.berkeley.edu/); [https://www.ischool.berkeley.edu/news/2024/new-research-combats-burgeoning-threat-deepfake-audio](https://www.ischool.berkeley.edu/news/2024/new-research-combats-burgeoning-threat-deepfake-audio)
*   Nguyen, H. H., Yamagishi, J., & Echizen, I. (2018). Capsule-Forensics: Using Capsule Networks to Detect Forged Images and Videos. *arXiv:1810.11215v1*.
*   Olszewski, K. (2017). Realistic Dynamic Facial Textures from a Single Image Using GANs. *2017 IEEE International Conference on Computer Vision (ICCV)* (pp. 5439-5448). Venice, Italy: IEEE.
*   Palmai, K. (2021, July 12). *Voice cloning of growing interest to actors and cybercriminals*. Retrieved from [https://www.bbc.com](https://www.bbc.com); [https://www.bbc.com/news/business-57761873](https://www.bbc.com/news/business-57761873)
*   Perov, I., Geo, D., Chervoniy, N., Liu, K., Marangonda, S., Ume, C., … Facenheim, C. (2020). DeepFaceLab: Integrated, flexible and extensible face-swapping framework. *arXiv:2005.05535v5*.
*   *Political Deepfakes: social media trend or genuine threat?* (2022, September 06). Retrieved from [https://www.dacbeachcroft.com/](https://www.dacbeachcroft.com/); [https://www.dacbeachcroft.com/en/What-we-think/political-deepfakes-social-media-trend-or-genuine-threat](https://www.dacbeachcroft.com/en/What-we-think/political-deepfakes-social-media-trend-or-genuine-threat)
*   *Politics Fact Check*. (2024). Retrieved from [https://www.npr.org](https://www.npr.org); [https://www.npr.org/sections/politics-fact-check](https://www.npr.org/sections/politics-fact-check)
*   *Politifact*. (2024). Retrieved from [https://www.politifact.com/](https://www.politifact.com/)
*   Qi, H., Guo, Q., Juefei-Xu, F., Xie, X., Ma, L., Feng, W., … Zhao, J. (2020). DeepRhythm: Exposing DeepFakes with Attentional Visual Heartbeat Rhythms. *arXiv:2006.07634*.
*   Rossler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M. (2019). *FaceForenscis++ GithHub*. Retrieved from [https://github.com/ondyari/FaceForensics](https://github.com/ondyari/FaceForensics)
*   *State of Deepfakes*. (2023). Retrieved from [www.homesecurityheroes.com](http://www.homesecurityheroes.com); [https://www.homesecurityheroes.com/state-of-deepfakes/#key-findings](https://www.homesecurityheroes.com/state-of-deepfakes/#key-findings)
*   Suwajanakorn, S., Seitz, S. M., & Kemelmacher-Shlizerman, I. (2017). Synthesizing Obama: learning lip sync from audio. *ACM Transactions on Graphics (TOG)*, 1-13.
*   Szegedy, C., Vanhoucke, V., Loffe, S., Shlens, J., & Wojna, Z. (n.d.). Rethinking the inception architecture for computer vision. *IEEE Conference on Computer Vision and Pattern Recognition*, (pp. 2818-2826).
*   *Tackling the DeepFake Detection Challenge*. (2019). Retrieved from [https://www.albany.edu](https://www.albany.edu): [https://www.albany.edu/cnse/news/2019-tackling-deepfake-detection-challenge](https://www.albany.edu/cnse/news/2019-tackling-deepfake-detection-challenge)
*   Tan, M., & Le, Q. (2019). Efficientnet: Rethinking model scaling for convolutional neural networks. *International conference on machine learning*, (pp. 6105–6114).
*   *The rise of deepfakes: navigating their impact on reputation and business*. (2024, March 20). Retrieved from [www.mishcon.com](http://www.mishcon.com); [https://www.mishcon.com/news/the-rise-of-deepfakes-navigating-their-impact-on-reputation-and-business#:~:text=Deepfake%20fraud%20material%20has%20reportedly,money%20or%20sensitive%20commercial%20information](https://www.mishcon.com/news/the-rise-of-deepfakes-navigating-their-impact-on-reputation-and-business#:~:text=Deepfake%20fraud%20material%20has%20reportedly,money%20or%20sensitive%20commercial%20information).
*   Thies, J., Zollhofer, M., Stamminger, M., Theobalt, C., & Niebner, M. (2016). Face2Face: Real-time Face Capture and Reenactment of RGB Videos. *arXiv:2007.14808v1*.
*   *Using AI to Detect Seemingly Perfect Deep-Fake Videos*. (2020, October 13). Retrieved from [https://hai.stanford.edu/](https://hai.stanford.edu/); [https://hai.stanford.edu/news/using-ai-detect-seemingly-perfect-deep-fake-videos](https://hai.stanford.edu/news/using-ai-detect-seemingly-perfect-deep-fake-videos)
*   Wu, Z., Kinnunen, T., Evans, N., Yamagishi, J., Hanilci, C., Sahidullah, M., & Sizov, A. (2015). Asvspoof 2015: the first automatic speaker verification spoofing and countermeasures challenge. *Sixteenth Annual Conference of the International Speech Communication Association.*
*   *[www.snopes.com](http://www.snopes.com)*. (2024). Retrieved from [https://www.snopes.com/](https://www.snopes.com/)
*   *[www.thesslstore.com](http://www.thesslstore.com)*. (2023, December 11). Retrieved from Generative AI Statistics: [https://www.thesslstore.com/blog/generative-ai-statistics/](https://www.thesslstore.com/blog/generative-ai-statistics/)
*   Yang, X., Li, Y., & Lyu, S. (2018). Exposing Deep Fakes Using Inconsistent Head Poses. *arXiv:1811.00661*.
*   Yi, J., Wang, C., Tao, J., Zhang, X., Zhang, C. Y., & Zhao, Y. (2023). Audio Deepfake Detection: A Survey. *arXiv:2308.14970v1*.
*   Yu, H., Tan, Z.-H., Ma, Z., & Guo, J. (2017). DNN Filter Bank Cepstral Coefficients for Spoofing. *arXiv:1702.03791v1*.
*   Zeghidour, N., Usunier, N., Kokkinos, I., Schatz, T., Synnaeve, G., & Dupoux, E. (2018). Learning Filterbanks from Raw Speech for Phone Recognition. *arXiv:1711.01161v2*.
*   Zhang, Y., Colman, B., Shahriyari, A., & Bharaj, G. (2024). Common Sense Reasoning for Deepfake Detection. *arXiv:2402.00126v1*.
*   Zhou, P., Han, X., Morariu, V. I., & Davis, L. S. (2018). Two-stream neural networks for tampered face detection. *arXiv:1803.11276v1*.

# [CHAPTER 10](#toc.xhtml_c10)

# [Case Study in Deepfake Detection](#toc.xhtml_c10)

# [Introduction](#toc.xhtml_s155a)

In this chapter, we will see a practical and in-depth analysis of an existing open-source deep fake detection system. This case study will help in understanding the implementation details, different subtasks, and steps needed to implement an effective real-world deep fake detection system. We will also learn about different augmentation techniques that help in improving the performance of such systems.

# [Structure](#toc.xhtml_s156a)

In this chapter, we will discuss the following topics:

*   Deepfake Detection Challenge (DFDC)
*   Selim Seferbekov’s Winning Entry for DFDC
    *   Neural Network Models Used
    *   Data Preparation Steps
    *   Techniques to Improve the Model Performance
    *   Python Implementation of the Solution
    *   Open Issues in Deepfake Detection
*   Recent Advancements
*   Future Directions in Deepfake Detection

# [Deepfake Detection Challenge (DFDC)](#toc.xhtml_s157a)

Deepfake Detection Challenge (DFDC) (Pflaum et al., 2019) (**[https://www.kaggle.com/c/deepfake-detection-challenge](https://www.kaggle.com/c/deepfake-detection-challenge)**) was a global code competition organized by Meta in partnership with Microsoft, the Partnership on AI, and academic researchers from leading technical universities around the world **([https://ai.meta.com/blog/deepfake-detection-challenge-results-an-open-initiative-to-advance-ai/](https://ai.meta.com/blog/deepfake-detection-challenge-results-an-open-initiative-to-advance-ai/))**. It has a first prize of $500,000 USD, a second prize of $300,000 USD, a third prize of $100,000 USD, and fourth and fifth prizes of $60,000 USD and $40,000 USD, respectively. The participants were expected to build innovative technologies for the detection of deepfakes or AI-manipulated media that have facial or voice manipulations. The competition was open from 11 December 2019 to 24 August 2020 and had 2114 participants who submitted more than 35,000 models to the challenge.

# [Datasets for the Competition](#toc.xhtml_s158a)

DFDC challenge used four groups of datasets (Deepfake Detection Challenge Data, 2019) as follows:

*   The training dataset containing over 100,000 high-quality videos is more than 470 GB in size and spans 38.5 days of play duration. It consists of real and fake video files and their corresponding target labels featuring 3500 paid actors with sufficient diversity in attributes like gender, age, skin color, ethnicity, and more. The fake videos were generated using several deepfake generation models and techniques like image enhancement, use of AR face filters, addition of random images to each video frame, augmentation, blurring, overlays, modification of frame rate and resolution, and more.
*   Public validation dataset consisting of 400 videos and their target labels.
*   Public test dataset used to evaluate the code submissions of the participants of this challenge and generate a public leaderboard of submissions. The top-performing model achieved an accuracy of 82.56 percent on this public test dataset.
*   Private test dataset was a black box dataset containing 10,000 videos used to evaluate participant entries and compute a private leaderboard of the participants to this challenge. Private test dataset had real and fake videos similar in format and distribution to that of the above three datasets, and it was not shared with the participants. The top model submission by Selim Seferbekov (DeepFake Detection (DFDC) Solution by @selimsef, 2020) obtained an accuracy of 65.18 percent on this private test dataset (Dolhansky et al., 2020).

The submissions were scored using Log Loss (cross-entropy loss) metric. Log Loss is used to compare the performance of classification models that output probabilities of the class to which a data sample belongs. It is a measure of how close the predicted probabilities of a class of a data sample are to its actual class probabilities (for a two-class problem like that of FAKE and REAL videos, the real videos have a probability 0 of belonging to positive class FAKE and fake videos have a probability 1 of belonging to positive class FAKE).

It is negative of the log of the likelihood function. The likelihood function involves multiplication of probability values, which are between 0 and 1, and the product can become small very quickly; to keep it trackable, the log of likelihood is taken, and to continue with the convention that lower loss is better, negative of log of likelihood is used to measure log loss.

Log loss metric is defined as follows:

![](images/237.jpg)

Where:

Log represents natural logarithm operation

n represents the number of videos for which labels are predicted

![](images/234a.jpg) represents the probability predicted by the model that the video is fake

y[i] is 1 for a FAKE video and 0 for a REAL video

The log loss of the top five entries in DFDC is shown in *[Figure 10.1](#c10.xhtml_fig10_1)*:

![](images/Figure10.1.jpg)

**Figure 10.1:** Log Loss of top five winning entries in DFDC challenge
**Source:** [https://ai.meta.com/blog/deepfake-detection-challenge-results-an-open-initiative-to-advance-ai/](https://ai.meta.com/blog/deepfake-detection-challenge-results-an-open-initiative-to-advance-ai/)

Common characteristics of top-performing models in this challenge were as follows:

*   All top-performing methods used cropped face region from an image or video frame. Landmarks or a deep neural network with an attention mechanism were used to crop the face regions.
*   Use of augmentation techniques like blending of real and AI-generated faces and using blending coefficient as predicted variable.
*   EfficientNet architecture was the most used model for the classifier.
*   Digital forensics techniques like the fingerprints of the image creation process were not used.

# [Deepfake Detection Challenge Solution by Selim Seferbekov](#toc.xhtml_s159a)

Selim Seferbekov is a Kaggle Competitions Grandmaster with the highest ever rank of 7 out of 205,626 candidates (**[https://www.kaggle.com/selimsef](https://www.kaggle.com/selimsef)**). In this paper (Das, Seferbekov, Datta, Islam, & Amin, 2021) co-authored by Selim Seferbekov, the authors identified the reasons for overfitting in deepfake detection models, proposed a new data augmentation technique called as “Face-Cutout”, and provided a data preprocessing guideline for training and evaluation of deepfake detection models to improve their generalizability.

The “Face-Cutout” technique involves dynamically cutting out the facial regions of an image or video frame based on the face landmarks. This cut-out helps the detection model to pay specific attention to the important regions in the input image. With this augmentation technique, they significantly reduced the Log Loss of their detector.

The complete solution of Selim to DFDC is available on GitHub under the MIT License ([https://github.com/selimsef/dfdc_deepfake_challenge](https://github.com/selimsef/dfdc_deepfake_challenge)). This deepfake detection system used several advanced techniques and models.

# [Neural Networks Models Used](#toc.xhtml_s160a)

The deep neural network architectures used for the task of face detection and feature encoding, respectively, were – Multi Task Cascaded Convolution Network (MTCNN) (Zhang, Zhang, Li, & Qiao, 2016) and the EfficientNet (Tan & Le, 2020) B7 model pretrained on ImageNet.

# [For Face Detection in Each Video Frame](#toc.xhtml_s161a)

Each video was analyzed frame by frame. Multi-Task Cascaded Convolutional Network (MT-CNN) was used for face detection from every video frame. MTCNN was found to be the fastest and most efficient deep neural network architecture for this task.

For each video, the input size for the face detector network was calculated based on the resolution of the video with the following rules:

*   For videos with less than 300 pixels on the wider side, the input was 2X the video resolution.
*   For videos with wider sides between 300 and 1000 pixels, the input size was the same as the size of the original video frame.
*   For videos with a wider side resolution of more than 1000 pixels, a 0.5X resolution was used in input frames.
*   For videos with a wider side resolution of more than 1900 pixels, a 0.33X resolution was used.

# [For Encoding](#toc.xhtml_s162a)

EfficientNet B7 model (from PyTorch Image Models (timm) library) pretrained on ImageNet dataset was used as the backbone for extraction of features. The size of input to each EfficientNet model was 380x380 pixels.

Noisy student training was employed to improve the robustness and generalizability of the models. Noisy student training exposes the model to noisy or perturbed versions of its own predictions, forcing the model to learn more generalized features that are less sensitive to small variations or noise in the data. This improves the model’s ability to handle diverse real-world data.

# [Data Preparation Steps](#toc.xhtml_s163a)

Prominent steps for preparing the frames extracted from videos before feeding them to the deepfake classifier included:

1.  Locate faces and extract bounding boxes around faces. This was carried out using MTCNN from the facenet library. MTCNN detects faces in the frames of a video and stores them in the form of JSON files in a folder.
2.  Crop the portions identified by bounding boxes in Step 1\. The bounding boxes learned and stored in Step 1 are used to extract the cropped image regions from videos. The cropped regions are saved in a folder.
3.  Generation of face landmarks. MTCNN is again used to process the cropped regions and extract facial landmarks from them. The landmarks are stored in a folder.
4.  Extraction of Structural Similarity (SSIM) difference masks between real and fake frames. An SSIM map is a visual representation of the differences between two images considering their luminance, contrast, and structure. SSIM difference mask highlights the regions in the images where they differ structurally. The difference mask is visualized as a heatmap or grayscale image overlay, where brighter regions indicate higher discrepancies between the images. SSIM index (a value between -1 and 1) is a scalar value quantifying this structural difference.
5.  Generation of data folds for cross-validation. The training data was split into 16 folds, with 0 to 2 folds as the hold-out set at a time.

# [Techniques Applied to Improve the Model Performance](#toc.xhtml_s164a)

The solution applied certain techniques to enhance the performance and robustness of their detector. These techniques included data augmentation, crop margins, and averaging of frame-by-frame predictions before generating a final prediction for the video.

# [Data Augmentation](#toc.xhtml_s165a)

The solution used the Albumentations Python library for image augmentation of the input data. Albumentations is an image augmentation library commonly used to enhance the performance of computer vision tasks. Image augmentation operations create new training samples by introducing changes in the existing ones.

Augmentations applied in this solution included:

*   **Isotropic Image Resize**

    Isotropic image resizing of an image preserves its aspect ratio and the image is scaled uniformly in all directions avoiding any distortions to the image. This consistency in scaling helps in ensuring that the model interprets spatial relationships in the augmented images correctly.

    Isotropic resizing is a preferred resizing technique in computer vision and image processing applications where precise spatial relationships or features are important to improve the performance of a deep learning model. This includes applications like deepfake detection, medical imaging, object recognition, and satellite imagery analysis.

    Commonly used isotropic resizing includes image padding, cropping, and rescaling. Padding involves adding blank space around an image to preserve its aspect ratio, cropping involves removing portions of an image from the edges to retain the central regions and achieve a specific aspect ratio. Rescaling involves changing the dimensions of an image using interpolation techniques.

*   **Image Resize 4X and Back**

    This involves magnifying an image to four times the original size and then downsizing it back to the original size. This achieves robustness to scaling as the model learns to detect features that are invariant to size changes, it also simulates artifacts like blurring and loss of detail caused by the AI manipulation of the media. This also helps prevent overfitting of the model.

*   **Random-Sized Cropping of Non-Empty Masks If They Exist**

    This involves randomly cropping different regions of varying sizes from an image while retaining the non-empty regions and regions that contain significant information such as face. This augmentation forces the model to learn from different regions of the image and makes it better at detecting deepfake artifacts that may be localized to specific regions of the image. It also enables the model to handle occlusions and variability.

*   **Dropping Artifacts and Parts of Face (Cutout)**

    This augmentation involves randomly cutting out (masking out) parts of an image, including the facial region and other informative regions to simulate occlusions and missing parts that may occur in an image. It forces the detector to learn global patterns in input, reduces reliance on specific features, and increases the generalizability of the mode.

*   **Image Compression**

    This image augmentation was applied to inputs to simulate the artifacts of deepfake creation process, which introduces compression, distortion, and loss of detail in media. This increases models’ robustness to detect deepfakes of varying resolutions and prevents overfitting to high-resolution input.

*   **Binary Erosion and Dilation of Image**

    Binary erosion is an operation in mathematical morphology that is applied to black-and-white images. The operation involves a small kernel or filter that is moved across every pixel in the image. For each pixel, the kernel is overlain on the image with this pixel as center of the kernel. If all pixels under the structuring element in the original image are of high intensity (foreground), the center pixel retains its high intensity in the output image. If any pixel under the kernel is zero in intensity, the center pixel’s intensity is set to zero. This operation shrinks or erodes the foreground regions, thins out the thicker regions eroding their boundaries, and completely removes thin foreground regions.

    This augmentation simulates input degradations and noise in input and increases the robustness of the detector to subtle manipulations. It reduced overfitting to high-quality images.

*   **Rotation by 90 Degrees**

    Rotating each image by 90 degrees helps the model learn different orientations of the same facial features, increasing its robustness to rotational changes in input.

*   **Gaussian Blur**

    Gaussian blur occurs in real images and videos due to issues like camera focus quality, motion of hand, and more. Gaussian blur augmentation of input images enables the detector to learn to detect the deepfakes even in the presence of these blurring effects and with lower-quality media.

*   **Horizontal Blur**

    Horizontal blur refers to the blurring introduced in an image or a video when the object or the camera is moving horizontally (horizontal blur) while the media is being captured. This augmentation helps the model to learn features and inconsistencies that are oriented horizontally.

*   **Adjustment of Brightness and Contrast**

    Varying the brightness and contrast of input samples enables the model to learn to recognize deepfakes under different conditions of lighting and camera exposures. Changes in contrast help simulate unnatural contrast levels in deepfakes and enhance feature differentiation by highlighting or making obscure certain features.

*   **Crop Margin**

    To each cropped face region, an extra margin of 30 percent was added from each side to increase the detection accuracy.

*   **Averaging of Frame-by-Frame Predictions**

    The predictions from 32 frames of each video were averaged using a heuristic to handle varying confidence levels effectively. The averaged prediction was used as the overall prediction about the label of the video.

# [Training Hardware](#toc.xhtml_s166a)

The training for the five EfficientNet B7 models was carried out on the optimized development workstation with four Titan V GPUs (Nvidia) with over 12 GB of RAM with model checkpoints saved for each epoch of training. The batch size for training will vary based on whether the GPU is a 1080Ti or a 2080Ti.

# [Python Implementation of the Solution](#toc.xhtml_s167a)

Next, let us see the Python implementation of the isotropic resizing and other transformations applied to the video frames in this solution. *[Figure 10.2](#c10.xhtml_fig10_2)* shows a snippet of the code from the solution. This code shows the implementation of isotropic resizing operations.

![](images/Figure10.2.jpg)

**Figure 10.2:** Code snipped to perform Isotropic Image Resize Code
**Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/transforms/albu.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/transforms/albu.py)

The **`isotropically_resize_image()`** function in the preceding code calculates the scale factor to resize the image uniformly. It uses **`OpenCV’s cv2.resize()`** function to resize the images based on the calculated dimensions and chosen interpolation method.

The class IsotropicResize has methods for applying transformations to the images:

*   The **`apply()`** method applies isotropic resizing to the input image using the function **`isotropically_resize_image()`**.
*   The function **`apply_to_mask()`** applies resizing specifically to masks using nearest neighbor interpolation to preserve mask integrity.
*   The function **`get_transform_init_args_names()`** returns initialization arguments for the transformation class.

*[Figure 10.3](#c10.xhtml_fig10_3)* shows another class for applying image transformations Resize4xAndBack:

![](images/Figure10.3.jpg)

**Figure 10.3:** Code snippet showing class for image augmentation Resize4XAndBack
**Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/transforms/albu.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/transforms/albu.py)

Class **`Resize4XAndBack`** has method **`apply()`** to scale an image by a factor of 2 or 4\. It randomly chooses a scaling factor (2 or 4), resizes the image, and then undoes the resize operation using different interpolation methods.

![](images/Figure10.4.jpg)

**Figure 10.4:** Code snippet showing class for image augmentation RandomSizedCropNonEmptyMaskifExists()
**Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/transforms/albu.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/transforms/albu.py)

*[Figure 10.4](#c10.xhtml_fig10_4)* shows the class containing code for the application of transformations to randomly crop an image based on a non-empty mask if one is available for the image. Mask is a binary image where non-zero values indicate areas of interest, that is, regions needing augmentation.

The parameter **`min_max_height`** specifies the range of height for the cropping operation, and the parameter **`w2h_ratio`** specifies the range of width-to-height ratios for the crop.

Methods **`apply()`** crops the image based on the specified parameters, **`get_params_dependent_on_targets()`** generates crop parameters based on the provided masks, ensuring that the crop region overlaps with non-zero regions of the mask, and method **`get_transform_init_args_names()`** returns initialization arguments for the transformation class.

The above three classes and their methods contain the image augmentation techniques that were applied to video frames before feeding them to the feature extractor and the classifier.

Now, we will see the entire set of steps applied to prepare the training dataset for classification based on the code given in the solution’s GitHub repository (**[https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)**).

1.  Import the required libraries: **`math, os, random, sys, traceback, cv2, numpy, pandas, skimage, Albumentations, scipy, torch.utils.data, dlib`**, and more.

    ![](images/Figure10.5.jpg)

    **Figure 10.5:** Code snippet showing the required imports
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

2.  Generate different masks based on the shape of the input image. The masks divide an image into different quadrants and halves. This is implemented by the function **`prepare_bit_masks(mask)`**. The function performs the following operations:

    ![](images/Figure10.6.jpg)

    **Figure 10.6:** Code snippet showing the generation of masks
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

    *   Calculates the height and width of the input mask and determines the middle row and column indices.
    *   Creates an empty list **`masks`** to store the generated masks.
    *   Iteratively creates six binary masks, appends them to the list **`masks`**, and returns it:
        *   mask 1 in which the top half is 0, and the bottom half is 1
        *   mask 2 in which the top half is 1, and the bottom half is 0
        *   mask 3 in which the left half is 0, and the right half is 1
        *   mask 4 in which the left half is 1, and the right half is 0
        *   mask 5 in which the top-left and bottom-right quadrants are 0, others are 1
        *   mask 6 in which the top-right and bottom-left quadrants are 0, others are 1.
3.  Initialize models for face detection and prediction of facial landmarks in the images.

    The third step is to initialize models for the detection of faces and facial landmarks in the images using **`dlib`** Python library. The function **`get_frontal_face_detector()`** in the dlib library initializes a pre-trained model for detecting frontal human faces in images.

    ![](images/Figure10.7.jpg)

    **Figure 10.7:** Code snippet showing the functions for face detection and facial landmark detection
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

4.  Function for performing random blackout/dropout operation on a face detected in Step 3\. This is done using the function **`blackout_convex_hull()`**

    ![](images/Figure10.8.jpg)

    **Figure 10.8:** Code snippet showing the functions for blackout of random regions in detected faces
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

    The preceding code detects faces and face landmarks from an image, converts landmarks to NumPy array, and uses a subset of landmarks to define an outline of the face, including the jawline, eyebrows, and nose bridge. It then uses **`skimage.draw.polygon`** function to create a binary mask based on the convex hull outline. Pixels inside the polygon representing face area are set to 1, rest are set to 0\. Then, it randomly blacks out either the top/bottom or left/right portions of the image. Thus, this function detects a face, creates a mask based on the convex hull of the face image, and randomly blacks out either the top/bottom or left/right half of the face area in the image.

    *[Figure 10.9](#c10.xhtml_fig10_9)* shows the effect of applying dropout augmentation on cropped face regions from video frames:

    ![](images/Figure10.9.jpg)

    **Figure 10.9:** Dropout Augmentation applied to cropped face regions in Selim’s Solution
    **Image Source Credit:** [https://github.com/selimsef/dfdc_deepfake_challenge](https://github.com/selimsef/dfdc_deepfake_challenge)

5.  Definition of functions to calculate Euclidean distance between two points and to remove specific facial features (eyes, nose, and mouth) and landmarks from the image. The functions **`remove_eyes()`**, **`remove_nose()`**, **`remove_mouth()`**, and **`remove_landmark()`** remove specific facial features (eyes, nose, mouth, landmark) based on the detected landmarks.

    ![](images/Figure10.10.jpg)

    **Figure 10.10:** Code snippet showing the functions for removing facial features based on detected landmarks
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

    The function **`remove_eyes()`** creates a copy of the input image and extracts the coordinates of the first two landmarks representing the outer corners of the eyes. It then creates a mask filled with zeros, of the same size as the image. The mask is used to black out the region. It draws a line between two eye corner points on the mask as the initial basis for the eye region.

    Then the function calculates the distance between two eye corner points and uses a quarter of this distance as the dilation factor to determine the size of the area to be blacked out around the eyes. It then dilates the line on the mask using binary dilation operation to expand the eye region and sets the pixel values in the original image to zero where the dilated mask is non-zero to black out the eye region. Finally, it returns the modified image with the eyes blacked out.

    Other functions similarly blackout other facial features.

6.  Function to remove landmarks.

    This function randomly removes features, such as eyes, mouth, and nose, for an image based on provided facial landmarks.

    ![](images/Figure10.11.jpg)

    **Figure 10.11:** Code snippet showing the function that calls predefined functions to remove specific facial features
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

7.  Definition of functions to change padding around an image.

    ![](images/Figure10.12.jpg)

    **Figure 10.12:** Code snippet showing the function that changes padding around an image
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

8.  Definition of function to blackout random portions of an image.

    ![](images/Figure10.13.jpg)

    **Figure 10.13:** Code snippet showing the function that blacks out portions of an image based on a given mask and a label
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

    The **`blackout_random()`** function introduces random occlusions to an image while trying to preserve some information based on the provided mask and label.

9.  Definition of a function to blend warped and blurred versions of the detected face regions back onto an original image.

    ![](images/Figure10.14.jpg)

    **Figure 10.14:** Code snippet showing the function that blends transformed image and the original image
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

    This function performs additional data augmentation by taking a detected face, warping it slightly, blending it back onto the original image, and introducing some blurring and compression effects. This helps deep learning models to see faces under various distortions and transformations.

10.  Definition of a class **`DeepFakeClassifierDataset`** to load and preprocess data for training of the deepfake classifier model. This custom dataset class loads video data, performs various pre-processing steps including data augmentation, and returns a dictionary containing the processed image, label, and additional information for training a deep learning model. This class has a method _oversample(), besides other methods, to perform oversampling on a pandas dataframe to balance the number of samples in real and fake video classes.

    ![](images/Figure10.15.jpg)

    **Figure 10.15:** Code snippet showing the function of the **`DeepFakeClassifierDataset class`** that oversamples to balance the number of fake and real videos
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/datasets/classifier_dataset.py)

11.  Training configuration for the deepfake classifiers.

    ![](images/Figure10.16.jpg)

    **Figure 10.16:** Code snippet showing the training configuration for the deep neural network-based deepfake classifier
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/tools/config.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/tools/config.py)

12.  Implementation of EfficientNet-based encoders for feature extraction from faces.

    ![](images/Figure10.17.jpg)

    **Figure 10.17:** Code snippet showing the parameters for EfficientNet encoders
    **Code Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

13.  Implementation of deepfake classifier with several components.

    1.  Specific Region Method (SRM) is used for noise analysis. This method calculates SRM kernels to detect noise patterns in the input image and creates a convolutional layer using these kernels.
    2.  EfficientNet encoders pretrained on ImageNet are used for feature extraction.
    3.  DeepFakeClassifierSRM is implemented to use an SRM layer for extraction of noise features, followed by an EfficientNet encoder backbone, standard average pooling, dropout, and a fully connected layer for classification.
    4.  GlobalWeightedAvgPool2d is implemented to use Global Weighted Average Pooling (GWAP) for feature aggregation.
    5.  DeepFakeClassifier and DeepFakeClassifierGWAP are two classifier models in addition to DeepFakeClassifierSRM. DeepFakeClassifier uses a standard average pooling layer, while DeepFakeClassifierGWAP uses a Global Weighted Average Pooling layer.

    The solution has implemented building blocks for creating deepfake classifiers. The building blocks include:

    *   A noise analysis module using SRM
    *   Different encoder architectures
    *   Two pooling strategies (standard average pooling and GWAP)
    *   Basic classification layers

    These components can be combined to create various deepfake classifier models for experimentation and evaluation.

    ![](images/Figure10.18.jpg)

    **Figure 10.18:** Code snippet showing implementation of DeepFakeClassifierSRM
    **Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

14.  Implementation of Global Weighted Average Pooling 2D class.

    ![](images/Figure10.19.jpg)

    **Figure 10.19:** Code snippet showing implementation of Global Weighted Average Pooling
    **Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

15.  Implementation of DeepFakeClassifier with Adaptive Average Pooling 2Dand Global Weighted Average Pooling 2D layers.

    ![](images/Figure10.20.jpg)

    **Figure 10.20:** Code snippet showing implementation of Deepfake Classifiers
    **Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py](https://github.com/selimsef/dfdc_deepfake_challenge/blob/master/training/zoo/classifiers.py)

16.  Plot the weighted Loss of selected model checkpoints.

The **`fake_loss`** and **`real_loss`** values from the log file are used to calculate the weighted loss using the following formula:

Weighted Loss = (¼*fake_loss +real_loss)/2

The weighted loss is the average of the combined losses for fake videos and real videos.

*[Figure 10.21](#c10.xhtml_fig10_21)* shows the plot of the lowest losses and the corresponding epochs of training. The loss for epochs below 16 is ignored because of being noisy.

![](images/Figure10.21.jpg)

**Figure 10.21:** Weighted Loss of the solution
**Image Source:** [https://github.com/selimsef/dfdc_deepfake_challenge/tree/master](https://github.com/selimsef/dfdc_deepfake_challenge/tree/master)

This solution was the best-performing deepfake classifier on the black box private dataset of the DFDC challenge hosted by Meta, Microsoft, and the academic institutions worldwide. Next, we will cover some open challenges, recent advances, and future directions in the field of deep fake detection.

# [Open Issues in Deepfake Detection](#toc.xhtml_s168a)

Deepfake detection is a challenging process made even more difficult by the evolving nature of the deepfake generation technology (Patel et al., 2023). Open challenges in the field of deepfake detection include the following:

*   **Generalizability**

    The deepfake detection solutions often work well in identifying the deepfakes generated using a specific deep learning algorithm like a particular GAN variant but fail to identify the fakes generated using a more advanced version of the algorithm. This makes it challenging to keep up with the pace of quickly evolving deepfake generation techniques.

    Another aspect of generalizability of deepfake detection methods is to make them perform well on datasets that are different from the training data that the models were trained on. Unless a detection model can work with real data in the wild, its usefulness remains limited.

    The research towards building deepfake detection systems that can identify deepfakes regardless of the technique and tools that have been used to generate them is ongoing among researchers and scientists throughout the world (Han et al., 2024).

*   **Robustness and Reliability**

    Adversarial attacks may fool deepfake detection systems into wrongly classifying fake content as real. It is an ongoing endeavor to enhance the robustness of detection systems to adversarial attacks and make their decisions more dependable (Zhou et al., 2022).

*   **Realtime Detection**

    Real-time detection of deepfakes is important for applications like video conferencing, live broadcasting, video or voice-based authentication. These systems are required to respond accurately and quickly in real-time. However, this is made difficult by the varied nature of deepfakes (based on the generation technique used) and due to compression applied to the media during transmission over a network. This real-time detection task is computationally intensive and technically challenging.

*   **Explainability**

    Often the deepfake detection systems classify a media as real or fake without providing the human users with the explanation or reasoning used to arrive at the decision. This lack of explainability makes it difficult for human users to justify the actions taken based on the decision of the detection algorithm.

    The research to enhance the explainability and interpretability of the detection models to understand how the model is making its decisions regarding the fakeness or realness of a media is an ongoing endeavor (Mathews, Trivedi, House, Povolny, & Fralick, 2022).

*   **Multi-model Deepfake Detection**

    Researchers are working on the development of models that can identify deepfakes containing multiple modalities, each of which may be manipulated independently or any one of which may be manipulated (Zhou, Yang, Ying, Qian, & Zhang, 2023).

*   **Privacy-Preserving Deepfake Detection**

    Deepfake detection models are often trained on real and fake media (images, videos, audio) of real people. All these media comprise the personal identity and information of the subjects.

    If this information is leaked or misused without consent, it can cause serious violations of privacy, security breaches, loss of reputation, social injustice, and trauma to the subjects featured in these media. It is, therefore, crucial to research the privacy-preserving deepfake detection approaches (Chen, Liu, Xia, & Zhao, 2023).

# [Recent Advancements in Deepfake Detection](#toc.xhtml_s169a)

The recent advancements in the field of deepfake detection include:

*   Development of comprehensive benchmarks and diverse datasets. The construction of diverse and large datasets consisting of samples generated using multiple deepfake generation techniques helps test the deepfake detection techniques on realistic and diverse deepfakes.

    For example, in (Yan, et al., 2024) researchers have built the DF40 benchmark dataset, which consists of deepfake samples (video and images) generated using 40 deepfake generation approaches. They have comprehensively evaluated this dataset using multiple evaluation protocols and deepfake detection methods, including evaluations of diverse forgery methods with the same data domains and that of different data domains with the same forgery methods.

*   Use of foundational models to extract features from data. Researchers are using foundational models trained on extremely large datasets to extract generalizable representations of data (video, images, text), which can be used with a classifier to detect deepfakes. These foundational models include Vision Transformers for image and video data.

    For example, researchers in ( Ojha, Li, & Lee, 2024) used the features extracted by a vision transformer ViT-L/14 (Dosovitskiy et al., 2020), a large vision-language foundational model trained for the task of understanding image-text pairs using a technique called as Contrastive Language-Image Pretraining CLIP (Radford et al., 2021). The features were used with the nearest neighbor classifier and a single-layer linear neural network with a sigmoid activation classifier to detect fake and real images.

*   Evaluating deepfake detectors for their robustness towards adversarial attacks using hyper-realistic deepfakes generated using generative models like Stable Diffusion (Rombach, Blattmann, Lorenz, Esser, & Ommer, 2021) and StyleCLIP (Patashnik, Wu, Shechtman, Cohen-Or, & Lischinski, 2021), which use text prompts to generate and manipulate images. Images generated by these models are realistic enough to fool deepfake detection systems. It is important to evaluate the deepfake detection systems against these deepfakes generated by powerful generative models. There is ongoing research to improve the deepfake detection methods to enable them to identify modern deepfakes.

# [Future Research Directions](#toc.xhtml_s170a)

Future research in deepfake detection algorithms needs to overcome the challenges and issues identified in the previous section and improve the performance of the detection systems. Prominent research directions in this area include:

*   Use of transfer learning and dataset diversity to enhance the generalizability of the deepfake detection systems. Future deepfake detectors will need to be trained on comprehensive datasets that cover a wide range of deepfake techniques, including both image and video manipulation methods. These detectors may generalize well across several types of deepfakes and new manipulation techniques that may emerge in the future.
*   Building multi-modal, cross-domain detection systems that can analyze data of different modalities jointly to learn more in-depth features of the joint modalities and use them for classification. The use of temporal features in addition to visual intraframe features may also help improve the performance of the deepfake video detection systems.
*   Research can explore ensembling techniques to create more powerful models for deepfake detection. Besides this, the research into the development of deep learning algorithms specifically for the task of deepfake detection is a possibility.
*   Reverse engineering of generative models for deepfake detection. Meta AI has worked on reverse engineering from a single AI deepfake image to the generative model that was used to generate it (Reverse engineering generative models from a single deepfake image, 2021). This method reveals the unique pattern of the AI model that generated the deepfake. The ability to trace back to the generative model from a single image can help in discovering malicious deepfake attacks to spread misinformation or commit a cybercrime.
*   Researchers must have a continued focus on the ethical and legal implications of the use of deepfake technology and develop techniques, frameworks, and regulations to address the negative impact that is possible due to the misuse of this technology. Governments, societal institutions, and individual users of technology and media must work together with researchers to create and enforce policies and regulations to mitigate the misuse of deepfake technology.

# [Conclusion](#toc.xhtml_s171a)

In this chapter, we covered a detailed case study of Selim Seferbekov’s top-winning entry in the Deepfake Detection Challenge (DFDC) as a practical illustration of an open-source deepfake detection system. This approach uses sophisticated ensemble learning methods combining multiple models and diverse data augmentation techniques with rigorous data preprocessing to achieve high detection accuracy

We saw the recent advancements in the field of deepfake detection, including the introduction of comprehensive benchmarks like DF40, the use of foundation models as feature extractors, and the development of detection methods that are robust against adversarial attacks.

Looking ahead, we covered the proposed future research directions, which include the development of real-time detection systems, the integration of multi-modal analysis, and the creation of diverse and comprehensive datasets.

As we bring this book to a close, let us reiterate that deepfake detection is not only a technically challenging problem but also a social imperative. The potential for misuse of deepfake technology poses significant risks to privacy, security, and trust in digital media. However, the advancements and future directions discussed in this book provide a robust foundation for developing robust detection systems that can mitigate the negative impact.

We hope that this book has provided a thorough understanding of the current landscape, inspired innovative thinking, and contributed to the ongoing efforts to combat the pervasive threat of deepfake technology. This book will help you get started with your own journey of exploring the exciting and quickly evolving field of deepfake detection techniques.

The fight against deepfakes is a collective and ongoing endeavor. Researchers, practitioners, administrators, policymakers, users of technology, and digital media must work together to ensure a safer and more trustworthy digital world.

# [References](#toc.xhtml_s172a)

*   Dolhansky, B., Bitton, J., Pflaum, B., Lu, J., Howes, R., Wang, M., & Ferrer, C. C. (2020). The DeepFake Detection Challenge (DFDC) Dataset. *arXiv:2006.07397v4*.
*   Ojha, U., Li, Y., & Lee, Y. J. (2024). Towards Universal Fake Image Detectors that Generalize Across Generative Models. *arXiv:2302.10174v2 [cs.CV]*.
*   Chen, B., Liu, X., Xia, Z., & Zhao, G. (2023). Privacy-preserving DeepFake face image detection. *Elsevier Digital Signal Processing*.
*   Das, S., Seferbekov, S., Datta, A., Islam, M., & Amin, M. (2021). Towards Solving the DeepFake Problem: An Analysis on Improving DeepFake Detection Using Dynamic Face Augmentation. *IEEE/CVF International Conference on Computer Vision (ICCV) Workshops*, (pp. 3776-3785).
*   *DeepFake Detection (DFDC) Solution by @selimsef*. (2020, Jun 6). Retrieved from [https://github.com/](https://github.com/); [https://github.com/selimsef/dfdc_deepfake_challenge](https://github.com/selimsef/dfdc_deepfake_challenge)
*   *Deepfake Detection Challenge Data*. (2019). Retrieved from [https://www.kaggle.com](https://www.kaggle.com); [https://www.kaggle.com/competitions/deepfake-detection-challenge/data](https://www.kaggle.com/competitions/deepfake-detection-challenge/data)
*   Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., … Houlsby, N. (2020). An image is worth 16x16 words: Transformers for image recognition at scale. *arXiv:2010.11929v2*.
*   Han, Y.-H., Huang, T.-M., Lo, S.-T., Huang, P.-H., Hua, K.-L., & Chen, J.-C. (2024). MODEL, TOWARDS MORE GENERAL VIDEO-BASED DEEPFAKE DETECTION THROUGH FACIAL FEATURE GUIDED ADAPTATION FOR FOUNDATION. *arXiv:2404.05583v1*.
*   Mathews, S., Trivedi, S., House, A., Povolny, S., & Fralick, C. (2022). An explainable deepfake detection framework on a novel unconstrained dataset. *Complex & Intelligent Systems, Springer*.
*   Patashnik, O., Wu, Z., Shechtman, E., Cohen-Or, D., & Lischinski, D. (2021). StyleCLIP: Text-Driven Manipulation of StyleGAN Imagery. *arXiv:2103.17249v1*.
*   Patel, Y., Tanwar, S., Gupta, R., Bhattacharya, P., Davidson, I. E., Nyameko, R., … Vimal, V. (2023). Deepfake Generation and Detection: Case Study and Challenges. *IEEE Access*, 143296-143323.
*   Pflaum, B., G, B., Dj, D., Kofman, I., Tester, J., Elliot, J., … Kim, W. (2019). *Deepfake Detection Challenge. Kaggle*. Retrieved from [https://kaggle.com/](https://kaggle.com/); [https://kaggle.com/competitions/deepfake-detection-challenge](https://kaggle.com/competitions/deepfake-detection-challenge)
*   Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., … Sutskever, I. (2021). Learning Transferable Visual Models From Natural Language Supervision. *arXiv:2103.00020v1*.
*   *Reverse engineering generative models from a single deepfake image*. (2021, June 16). Retrieved from [https://ai.meta.com/](https://ai.meta.com/); [https://ai.meta.com/blog/reverse-engineering-generative-model-from-a-single-deepfake-image/](https://ai.meta.com/blog/reverse-engineering-generative-model-from-a-single-deepfake-image/)
*   Rombach, R., Blattmann, A., Lorenz, D., Esser, P., & Ommer, B. (2021). High-Resolution Image Synthesis with Latent Diffusion Models. *arXiv:2112.10752v2*.
*   Tan, M., & Le, Q. V. (2020). EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks. *arXiv:1905.11946v5*.
*   Yan, Z., Yao, T., Chen, S., Zhao, Y., Fu, X., Zhu, J., … Wu, Y. (2024). DF40: Toward Next-Generation Deepfake Detection. *arXiv:2406.13495v1*.
*   Zhang, K., Zhang, Z., Li, Z., & Qiao, Y. (2016). Joint Face Detection and Alignment using Multi-task Cascaded Convolutional Networks. *arXiv:1604.02878 IEEE Signal Processing Letters*.
*   Zhou, S., Liu, C., Ye, D., Zhu, T., Zhou, W., & Yu, P. S. (2022). Adversarial Attacks and Defenses in Deep Learning: From a Perspective of Cybersecurity. *ACM Computing Surveys*, 1-39.
*   Zhou, Y., Yang, Y., Ying, Q., Qian, Z., & Zhang, X. (2023). Multi-modal Fake News Detection on Social Media via Multi-grained Information Fusion. *arXiv:2304.00827v1*.

# [Index](#toc.xhtml_ind)

A

Anaconda [70](#c04.xhtml_page70), [71](#c04.xhtml_page71)

Anaconda, aspects

Linux/Unix, installing [75](#c04.xhtml_page75), [76](#c04.xhtml_page76)

macOS, installing [76](#c04.xhtml_page76)-[78](#c04.xhtml_page78)

virtual environment, analyzing [78](#c04.xhtml_page78)-[80](#c04.xhtml_page80)

Windows, installing [71](#c04.xhtml_page71)-[74](#c04.xhtml_page74)

Anaconda Navigator [74](#c04.xhtml_page74)

Artificial intelligence (AI) [2](#c01.xhtml_page2), [3](#c01.xhtml_page3)

Artificial Neural Network (ANN) [9](#c01.xhtml_page9)

Attention Mechanism [149](#c06.xhtml_page149)

Autoencoders [17](#c01.xhtml_page17)

Autoencoders, types [17](#c01.xhtml_page17)

C

Capsule Networks [147](#c06.xhtml_page147)

Capsule Networks, units

Generation [148](#c06.xhtml_page148)

Recognition [148](#c06.xhtml_page148)

Capsule Networks, vector [147](#c06.xhtml_page147)

Clustering [6](#c01.xhtml_page6)

CNNs, layers

convolutional layer [137](#c06.xhtml_page137), [138](#c06.xhtml_page138)

fully connected, layer [139](#c06.xhtml_page139), [140](#c06.xhtml_page140)

pooling [138](#c06.xhtml_page138), [139](#c06.xhtml_page139)

Convolutional Neural Networks (CNNs) [136](#c06.xhtml_page136)

D

Data Annotation [116](#c05.xhtml_page116)

Data Annotation, aspect [117](#c05.xhtml_page117), [118](#c05.xhtml_page118)

Data Annotation, importance [116](#c05.xhtml_page116), [117](#c05.xhtml_page117)

Data Annotation, key points

acoustic, labeling [118](#c05.xhtml_page118)

contextual, audio [118](#c05.xhtml_page118)

human annotators [118](#c05.xhtml_page118)

intonation, labeling [118](#c05.xhtml_page118)

metadata, analyzing [118](#c05.xhtml_page118)

speaker diarization [118](#c05.xhtml_page118)

spectrogram, analyzing [118](#c05.xhtml_page118)

speech activity, detecting [118](#c05.xhtml_page118)

voice conversion [118](#c05.xhtml_page118)

Data Augmentation [240](#c10.xhtml_page240)

Data Augmentation, techniques [240](#c10.xhtml_page240)-[242](#c10.xhtml_page242)

Deepfake Audio [213](#c09.xhtml_page213)-[216](#c09.xhtml_page216)

Deepfake Audio Detection [218](#c09.xhtml_page218), [219](#c09.xhtml_page219)

Deepfake Audio Detection, building [221](#c09.xhtml_page221)-[228](#c09.xhtml_page228)

Deepfake Audio Detection, techniques [219](#c09.xhtml_page219)-[221](#c09.xhtml_page221)

Deepfake Audio Generation [217](#c09.xhtml_page217)

Deepfake Audio Generation, components [217](#c09.xhtml_page217), [218](#c09.xhtml_page218)

Deepfake Datasets, challenges [119](#c05.xhtml_page119), [120](#c05.xhtml_page120)

Deepfake Datasets, characteristics [113](#c05.xhtml_page113)

Deepfake Detection [61](#c04.xhtml_page61)

Deepfake Detection Challenge (DFDC) [235](#c10.xhtml_page235), [236](#c10.xhtml_page236)

Deepfake Detection, commercial tools [131](#c06.xhtml_page131), [132](#c06.xhtml_page132)

Deepfake Detection Datasets [94](#c05.xhtml_page94)-[103](#c05.xhtml_page103)

Deepfake Detection, future trends [260](#c10.xhtml_page260)

Deepfake Detection, importance [127](#c06.xhtml_page127)-[129](#c06.xhtml_page129)

Deepfake Detection, issues

explainability [258](#c10.xhtml_page258)

generalizability [257](#c10.xhtml_page257), [258](#c10.xhtml_page258)

multi-model, deepfake [258](#c10.xhtml_page258)

privacy-preserving [259](#c10.xhtml_page259)

realtime, detecting [258](#c10.xhtml_page258)

robustness, reliability [258](#c10.xhtml_page258)

Deepfake Detection, key points [259](#c10.xhtml_page259), [260](#c10.xhtml_page260)

Deepfake Detection Models [93](#c05.xhtml_page93), [94](#c05.xhtml_page94)

Deepfake Detection, opensources tools [132](#c06.xhtml_page132)-[134](#c06.xhtml_page134)

Deepfake Detection, techniques [135](#c06.xhtml_page135), [136](#c06.xhtml_page136)

Deepfake Images [155](#c07.xhtml_page155), [156](#c07.xhtml_page156)

Deepfake Images, challenges [157](#c07.xhtml_page157)

Deepfake Images, manipulation types

face deidentification [159](#c07.xhtml_page159)

face, editing [159](#c07.xhtml_page159)

face, generating [159](#c07.xhtml_page159)

face, morphing [159](#c07.xhtml_page159)

face reenactment [159](#c07.xhtml_page159)

faces, swapping [159](#c07.xhtml_page159)

Deepfake Images Metrics, evaluating [177](#c07.xhtml_page177), [178](#c07.xhtml_page178)

Deepfake Images, reasons [156](#c07.xhtml_page156)

Deepfake Images, steps [168](#c07.xhtml_page168)-[177](#c07.xhtml_page177)

Deepfake Images, techniques [159](#c07.xhtml_page159), [160](#c07.xhtml_page160)

Deepfake Images, traditional methods

active methods [160](#c07.xhtml_page160), [161](#c07.xhtml_page161)

passive methods [161](#c07.xhtml_page161)

Deepfakes

about [22](#c01.xhtml_page22), [30](#c02.xhtml_page30)

challenges [27](#c01.xhtml_page27)

concepts [45](#c03.xhtml_page45), [46](#c03.xhtml_page46)

cons [25](#c01.xhtml_page25), [26](#c01.xhtml_page26)

fake content, identifying [33](#c02.xhtml_page33)-[37](#c02.xhtml_page37)

history [23](#c01.xhtml_page23)

impact [26](#c01.xhtml_page26), [27](#c01.xhtml_page27)

Deepfakes, applications

advertisement [24](#c01.xhtml_page24)

education [24](#c01.xhtml_page24)

entertainment, cinema [24](#c01.xhtml_page24)

gaming [24](#c01.xhtml_page24)

social awareness [24](#c01.xhtml_page24)

Deepfakes Detection, challenges [39](#c02.xhtml_page39), [40](#c02.xhtml_page40)

Deepfakes Detection, key challenges [27](#c01.xhtml_page27), [28](#c01.xhtml_page28)

Deepfakes Detection, methods [41](#c02.xhtml_page41)-[43](#c02.xhtml_page43)

Deepfakes Detection, principles [38](#c02.xhtml_page38), [39](#c02.xhtml_page39)

Deepfakes Detection, reasons [32](#c02.xhtml_page32), [33](#c02.xhtml_page33)

Deepfakes Detection, steps

classification [39](#c02.xhtml_page39)

data, training [39](#c02.xhtml_page39)

feature, extracting [39](#c02.xhtml_page39)

Deepfakes Detection, techniques [28](#c01.xhtml_page28), [29](#c01.xhtml_page29)

Deepfakes Detection, tools

Cogito [41](#c02.xhtml_page41)

DeepSecure.AI [41](#c02.xhtml_page41)

Deeptrace [41](#c02.xhtml_page41)

D-ID [41](#c02.xhtml_page41)

FaceForensics++ [41](#c02.xhtml_page41)

sensity [40](#c02.xhtml_page40)

Truepic [40](#c02.xhtml_page40)

Veracity.ai [41](#c02.xhtml_page41)

Deepfakes, staggering [181](#c08.xhtml_page181), [182](#c08.xhtml_page182)

Deepfakes, techniques

Editing [32](#c02.xhtml_page32)

Reenactment [31](#c02.xhtml_page31)

Replacement [31](#c02.xhtml_page31)

Synthesis [32](#c02.xhtml_page32)

Deepfakes, threats [92](#c05.xhtml_page92), [93](#c05.xhtml_page93)

Deepfake Technology, effects [47](#c03.xhtml_page47)-[51](#c03.xhtml_page51)

Deepfake Technology, reasons [54](#c03.xhtml_page54)-[56](#c03.xhtml_page56)

Deepfake Technology, ways [52](#c03.xhtml_page52)-[54](#c03.xhtml_page54)

Deepfake Video [183](#c08.xhtml_page183)

Deepfake Video Detection, building [194](#c08.xhtml_page194)-[205](#c08.xhtml_page205)

Deepfake Video Detection, techniques [190](#c08.xhtml_page190)-[193](#c08.xhtml_page193)

Deepfake Video, manipulating [189](#c08.xhtml_page189), [190](#c08.xhtml_page190)

Deepfake Video, methods [187](#c08.xhtml_page187), [188](#c08.xhtml_page188)

Deepfake Video Metrics, evaluating [205](#c08.xhtml_page205)-[207](#c08.xhtml_page207)

Deepfake Video, reasons [183](#c08.xhtml_page183)-[187](#c08.xhtml_page187)

Deep Learning [8](#c01.xhtml_page8), [9](#c01.xhtml_page9)

Deep Learning, libraries

Ffmpeg [91](#c04.xhtml_page91)

Keras [86](#c04.xhtml_page86)

Librosa [90](#c04.xhtml_page90)

Matplotlib [83](#c04.xhtml_page83), [84](#c04.xhtml_page84)

NumPy [81](#c04.xhtml_page81), [82](#c04.xhtml_page82)

OpenCV [89](#c04.xhtml_page89)

Pandas [82](#c04.xhtml_page82), [83](#c04.xhtml_page83)

PyAudio [90](#c04.xhtml_page90)

PyTorch [87](#c04.xhtml_page87)

Scikit-Learn [84](#c04.xhtml_page84)

TensorFlow [85](#c04.xhtml_page85)

Deep Neural Networks (DNNs) [10](#c01.xhtml_page10)

DFDC, challenges [236](#c10.xhtml_page236), [237](#c10.xhtml_page237)

DFDC, characteristics [237](#c10.xhtml_page237)

DFDC Data Preparation, steps [239](#c10.xhtml_page239)

DFDC Performance, analyzing [240](#c10.xhtml_page240)

DFDC Python, visualizing [242](#c10.xhtml_page242)-[251](#c10.xhtml_page251)

DNNs, tasks [10](#c01.xhtml_page10)

E

error function [10](#c01.xhtml_page10)

Evidence Lower Bound (ELBO) [19](#c01.xhtml_page19)

F

Face Detection [238](#c10.xhtml_page238)

G

GANs [13](#c01.xhtml_page13)-[15](#c01.xhtml_page15)

GANs, applications

creative, writing [17](#c01.xhtml_page17)

image, editing [17](#c01.xhtml_page17)

image, generating [17](#c01.xhtml_page17)

resolution, enhancing [17](#c01.xhtml_page17)

video, generating [17](#c01.xhtml_page17)

GANs, components

Discriminator [16](#c01.xhtml_page16)

Generator [15](#c01.xhtml_page15)

Gen AI, components [12](#c01.xhtml_page12), [13](#c01.xhtml_page13)

Gen AI, history [12](#c01.xhtml_page12)

Gen AI, models

GANs [13](#c01.xhtml_page13)

Variational Autoencoders (VAE) [17](#c01.xhtml_page17)

Generative Adversarial Networks (GANs) [144](#c06.xhtml_page144), [145](#c06.xhtml_page145)

Generative AI (Gen AI) [2](#c01.xhtml_page2), [12](#c01.xhtml_page12)

Generator, components [16](#c01.xhtml_page16)

I

image_batch [172](#c07.xhtml_page172)

isotropically_resize_image() [243](#c10.xhtml_page243)

J

Jupyter Notebook [70](#c04.xhtml_page70)

K

Keras, installing [86](#c04.xhtml_page86), [87](#c04.xhtml_page87)

L

label_batch [172](#c07.xhtml_page172)

Labeled Data [4](#c01.xhtml_page4)

Librosa, installing [91](#c04.xhtml_page91)

M

Machine Learning [3](#c01.xhtml_page3)

Machine Learning, types

Deep Learning [8](#c01.xhtml_page8), [9](#c01.xhtml_page9)

Reinforcement Learning (RL) [7](#c01.xhtml_page7), [8](#c01.xhtml_page8)

Semi-Supervised Learning [7](#c01.xhtml_page7)

Supervised Learning [4](#c01.xhtml_page4), [5](#c01.xhtml_page5)

Unsupervised Learning [5](#c01.xhtml_page5), [6](#c01.xhtml_page6)

macOS, installing [67](#c04.xhtml_page67)

N

neuron [9](#c01.xhtml_page9)

NumPy [81](#c04.xhtml_page81), [82](#c04.xhtml_page82)

O

OpenCV, installing [89](#c04.xhtml_page89)

P

Pandas [82](#c04.xhtml_page82), [83](#c04.xhtml_page83)

installation [83](#c04.xhtml_page83)

passive methods, techniques

anomalies, analyzing [162](#c07.xhtml_page162)-[165](#c07.xhtml_page165)

Deep Learning Algorithms [166](#c07.xhtml_page166)-[168](#c07.xhtml_page168)

face, recognizing [161](#c07.xhtml_page161)

inconsistencies, analyzing [161](#c07.xhtml_page161), [162](#c07.xhtml_page162)

preprocess_videos() [198](#c08.xhtml_page198)

PyAudio, installing [90](#c04.xhtml_page90)

Python [61](#c04.xhtml_page61)

Python, installing [63](#c04.xhtml_page63)

Python, reasons [61](#c04.xhtml_page61), [62](#c04.xhtml_page62)

Python, system requirements [62](#c04.xhtml_page62), [63](#c04.xhtml_page63)

Python With Linux, preventing [65](#c04.xhtml_page65)-[67](#c04.xhtml_page67)

Python With Windows, analyzing [63](#c04.xhtml_page63), [64](#c04.xhtml_page64)

PyTorch, installing [87](#c04.xhtml_page87), [88](#c04.xhtml_page88)

R

Recurrent Neural Networks (RNNs) [142](#c06.xhtml_page142), [143](#c06.xhtml_page143)

Reinforcement Learning (RL) [7](#c01.xhtml_page7), [8](#c01.xhtml_page8)

S

Self-Attention Mechanism [21](#c01.xhtml_page21)

Selim Seferbekov [238](#c10.xhtml_page238)

Semi-Supervised Learning [7](#c01.xhtml_page7)

Spyder [71](#c04.xhtml_page71)

Supervised Learning [4](#c01.xhtml_page4), [5](#c01.xhtml_page5)

Supervised Learning, categories

Classification [5](#c01.xhtml_page5)

Regression [5](#c01.xhtml_page5)

T

Transformer Architecture, components [20](#c01.xhtml_page20)

Transformer Model [20](#c01.xhtml_page20)

U

Unsupervised Learning [5](#c01.xhtml_page5), [6](#c01.xhtml_page6)

V

VAE, applications [19](#c01.xhtml_page19)

VAE, concepts [18](#c01.xhtml_page18)

Variational Autoencoders (VAEs) [145](#c06.xhtml_page145)-[147](#c06.xhtml_page147)

virtual environment [69](#c04.xhtml_page69)

virtual environment, advantages [69](#c04.xhtml_page69), [70](#c04.xhtml_page70)

X

Xception [140](#c06.xhtml_page140), [141](#c06.xhtml_page141)