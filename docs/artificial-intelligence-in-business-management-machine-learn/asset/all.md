![](images/978-981-99-4558-0_CoverFigure.jpg)

Machine Learning: Foundations, Methodologies, and ApplicationsSeries EditorsKay Chen TanDepartment of Computing, Hong Kong Polytechnic University, Hong Kong, ChinaDacheng TaoUniversity of Technology, Sydney, Australia

Books published in this series focus on the theory and computational foundations, advanced methodologies and practical applications of machine learning, ideally combining mathematically rigorous treatments of a contemporary topics in machine learning with specific illustrations in relevant algorithm designs and demonstrations in real-world applications. The intended readership includes research students and researchers in computer science, computer engineering, electrical engineering, data science, and related areas seeking a convenient medium to track the progresses made in the foundations, methodologies, and applications of machine learning.

Topics considered include all areas of machine learning, including but not limited to:

*   Decision tree

*   Artificial neural networks

*   Kernel learning

*   Bayesian learning

*   Ensemble methods

*   Dimension reduction and metric learning

*   Reinforcement learning

*   Meta learning and learning to learn

*   Imitation learning

*   Computational learning theory

*   Probabilistic graphical models

*   Transfer learning

*   Multi-view and multi-task learning

*   Graph neural networks

*   Generative adversarial networks

*   Federated learning

This series includes monographs, introductory and advanced textbooks, and state-of-the-art collections. Furthermore, it supports Open Access publication mode.

Teik Toe TeohInformation Technology & Operations Management, Nanyang Technological University, Singapore, SingaporeYu Jin GohSingapore, SingaporeISSN 2730-9908e-ISSN 2730-9916Machine Learning: Foundations, Methodologies, and ApplicationsISBN 978-981-99-4557-3e-ISBN 978-981-99-4558-0[https://doi.org/10.1007/978-981-99-4558-0](https://doi.org/10.1007/978-981-99-4558-0)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors, and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Singapore Pte Ltd.

The registered company address is: 152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

Preface

This textbook is a practical guide for Artificial Intelligence in business management, co-authored by Dr Teoh Teik Toe from Nanyang Technological University and Goh Yu Jin. It provides many learning materials and practical examples accumulated over the years in applying Artificial Intelligence to business applications as practitioners.

Dr Teoh has been conducting research in Big Data, Deep Learning, Cyber-security, Artificial Intelligence, Machine Learning, and Software Development for more than 25 years. His works have been published in more than 50 journals, conference proceedings, books, and book chapters. He holds a PhD in Computer Engineering from Nanyang Technological University (NTU); a Doctor of Business Administration from the University of Newcastle; a Master of Law from the National University of Singapore (NUS); LLB and LLM from the University of London (UoL); and Chartered Financial Analyst (CFA), Association of Chartered Certified Accountants (ACCA), and Chartered Institute of Management Accountants (CIMA) qualification. With over 15 years of experience in Data Mining, Quantitative Analysis, Data Statistics, Finance, Accounting, and Law, he is passionate about the synergy between business and technology. He believes that Artificial Intelligence should be accessible to everyone and is eager to share his knowledge of the field.

Throughout his career, Dr Teoh has taught Artificial Intelligence to students from all backgrounds and levels of experience, including those with limited programming knowledge. Under his guidance, many of his students gained confidence in writing their own AI programs.

Yu Jin is an Artificial Intelligence Engineer with four years of working experience. He enjoys the challenges of using data to improve business processes and has 1.5 years of teaching experience in AI and Data Science. He coauthored two conference publications on AI and deep learning and is passionate about applying AI to a variety of use cases and making it accessible to everyone.

Artificial Intelligence is a broad field that involves creating systems capable of executing tasks that typically require human intelligence. With applications in time series, images, videos, speech, and text data, AI has become versatile enough to be applied across all types of businesses. However, developing develop good Artificial Intelligence programs requires a deep understanding of the field. While concepts used in self-driving cars and virtual assistants like Amazon’s Alexa may seem very complex and difficult to grasp, this book will cover them in a step-by-step manner with code snippets to provide tangible examples for readers to learn from. This approach ensures that the lessons are easy to follow.

This book aims to provide readers with an easy-to-understand explanation on how Artificial Intelligence can be applied to alleviate various pain points faced by businesses. We hope to empower individuals who are eager to learn about Artificial Intelligence and apply it to solve business problems. By introducing readers to the potential of Artificial Intelligence, this book seeks to help them understand how to make the most of the technology and how it can be used for their business. Through the materials compiled in this book, readers will gain the knowledge they need on how to create such systems to solve business problems.

Part I of the book introduces readers to various key concepts required to understand how Artificial Intelligence algorithms are developed. Topics in Artificial Intelligence such as classification, regression, and clustering are covered to build a solid foundation for beginners. Readers will be taught various methods of applying Artificial Intelligence to unstructured data to handle a wide variety of data appropriately.

This builds the foundation for Part II, where readers will be exposed to how Artificial Intelligence can be applied to various aspects of business. Various implementations of Artificial Intelligence are shared, allowing readers to generate their own Artificial Intelligence algorithms to perform various tasks such as lead scoring, contract analysis, SWOT analysis using reviews, and product demand forecasting.

Teik Toe TeohYu Jin GohSingapore, SingaporeAcknowledgments

We would like to express our gratitude to the many individuals who have enabled and supported us throughout the process of writing and publishing this work.

Firstly, we would like to thank all the people who have helped to collect and prepare the data used in the examples demonstrated within this book. The step-by-step examples written in this book can only be created because of your contributions in developing these datasets for people to practice Artificial Intelligence with.

Secondly, our tutorials and code were adapted from various sources. We would thus like to thank all the developers that we have learned from in the process of writing this book. Without the work of the authors in the references, our book would not have been possible.

Thirdly, we would like to extend our appreciation to the Springer team for the invaluable support and guidance provided in turning this book idea into reality.

Fourthly, we would like to thank our colleagues and bosses who have demonstrated their support in favor of writing this book. This book would not have been realized without the support we have received and we are deeply grateful for the opportunity.

Lastly, we would like to thank all our families and friends for their support and encouragement throughout this endeavor. Their love, support, and encouragement has helped motivate us to finish writing this book. Goh Yu Jin would like to thank his family, Goh Huang Sheng, Loh Lin See, and Goh Yan Xian, for the support they have provided during this journey.

# Part IArtificial Intelligence Algorithms

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_1](https://doi.org/10.1007/978-981-99-4558-0_1)

# 1. Introduction to Artificial Intelligence

Teik Toe Teoh^([1](#606044_1_En_1_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_1_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

## 1.1 Introduction

Intelligence refers to the capability of acquiring knowledge and applying them to solve difficult challenges. upGrad [[1](#606044_1_En_1_Chapter.xhtml_CR1)] Humans are highly intelligent beings that have been learning about and developing solutions to various problems for many centuries. Artificial intelligence is humanity’s attempt to replicate this powerful innate ability to learn in our machines.

Machines that can learn by themselves would be able to deepen their knowledge and make better decisions. Furthermore, combining artificial intelligence with robotics would allow us to benefit from the increased efficiency and automation of manual labor that it brings.

Through the use of artificial intelligence, it would be possible to develop solutions that are able to function autonomously without requiring human intervention.

The field of artificial intelligence is very broad and covers a multitude of topics. There are many different types of basic intelligence that is present in humans that artificial intelligence engineers hope to be able to recreate in their creations such as:

*   Visual-spatial intelligence

*   Linguistic intelligence

*   Logical intelligence

*   Bodily kinesthetic intelligence

*   Interpersonal intelligence

Developing artificial intelligence solutions requires a high amount of upfront investment to prepare and clean the data. This process is shown in Fig. [1.1](#606044_1_En_1_Chapter.xhtml_Fig1). In order to develop a useful model, the data collected much first be prepared in a way that these algorithms can use them, and feature extraction has to be performed to sieve out useful features, followed by model training and eventually model testing.![](images/606044_1_En_1_Chapter/606044_1_En_1_Fig1_HTML.png)

An llustration of the process and applications of machine learning. The process includes data preparation, feature extraction, model training, model, test data, and predictions.

Fig. 1.1

Process and applications of machine learning [[2](#606044_1_En_1_Chapter.xhtml_CR2)]

These algorithms can be developed for a wide variety of tasks across different data types as well. Some examples of tasks that can be used by artificial intelligence algorithms are:

1.  1.

    Image recognition

2.  2.

    Voice recognition

3.  3.

    Optical character recognition

4.  4.

    Intelligent data analysis

5.  5.

    Customized data types

6.  6.

    Sensory data analysis

Artificial intelligence algorithms are commonly applied to solve one of 4 different types of problems shown in Fig. [1.2](#606044_1_En_1_Chapter.xhtml_Fig2):

1.  1.**Classification**![](images/606044_1_En_1_Chapter/606044_1_En_1_Fig2_HTML.png)

    Four graphs demonstrate different types of machine learning tasks. They are labeled as follows. Binary classification, regression, clustering, and anomaly detection.

    Fig. 1.2

    Types of machine learning tasks [[3](#606044_1_En_1_Chapter.xhtml_CR3)]

    Classification tasks are used in categorizing the input data. The algorithms aim to categorize the data into various pre-defined categories that could be binary (e.g., spam vs. not spam) or multi-class such as (e.g., dog, cat, bird, fish).

2.  2.

    **Regression**

    Regression tasks are used to predict real or continuous values such as age and salary. Further analysis can be done to understand how the dependent variable will be impacted by the independent variable.

3.  3.

    **Clustering**

    Clustering aims to group data points into certain groups based on how similar they are from one another. It is generally an unsupervised learning problem and aims to identify naturally occurring patterns in the data.

4.  4.

    **Anomaly detection**

    Anomaly detection aims to identify anomalies by learning what is normal and predicting all things that fall out of normality as abnormal. Anomalies may not occur very often, and so specialized techniques are developed to try to solve these tasks.

## 1.2 History of Artificial Intelligence

One of the challenges in developing intelligent solutions is being able to measure its success. In 1950, Alan Turing developed the Turing Test that helped to determine whether or not a machine is intelligent.

Many other scholars and mathematicians apart from Turing were deeply interested in this topic. The phrase “artificial intelligence” was created during a symposium in 1956\. For many years, governments incubated the growth of artificial intelligence solutions up till the 1974 when the first AI winter began. AI research ceased at the time due to apathy and sluggish development of the field. However, interest in artificial intelligence picked up soon after using if-then logic that caused a boom in 1980 and faded in 1988 once the limitations of if-then logic surfaced. Artificial intelligence began to pick up greatly in 1995 when computational power and big data became widely available, thus increasing the possibilities for more complex artificial intelligence solutions to be developed.

AI has grown by leaps and bounds since then. In 1997, an IBM computer called Deep Blue defeated Russian champion Garry Kasparov at the game of chess. In 2016, Google’s AlphaGo had beaten a World Champion, Lee Sedol, at the game of Go.

Nowadays, artificial intelligence can be found everywhere from mobile phones to healthcare devices in hospitals. Numerous businesses are focusing on leveraging artificial intelligence to build better solutions and tackle various difficulties they face.

## 1.3 Types of Artificial Intelligence Algorithms

There are generally 3 main types of artificial intelligence algorithms as shown in Fig. [1.3](#606044_1_En_1_Chapter.xhtml_Fig3). Each of them comes with its own benefits and drawbacks:![](images/606044_1_En_1_Chapter/606044_1_En_1_Fig3_HTML.png)

A schematic of 3 types of artificial intelligence algorithms. They are labeled as follows. Supervised, task-driven to predict the next value. Unsupervised, data-driven to identify clusters. Reinforcement, learn from mistakes.

Fig. 1.3

Types of artificial Intelligence Algorithms [[4](#606044_1_En_1_Chapter.xhtml_CR4)]

1.  1.

    **Supervised learning**

    Supervised learning algorithms are the most widely used type of algorithms among the three. These algorithms are made to learn from human labeled data in an attempt to recognize patterns in the data required to predict and mimic the answers provided by the labelers. These algorithms are highly effective in learning the task at hand but require high amounts of labor from annotators in labeling the huge amounts of data required.

2.  2.

    **Unsupervised learning**

    Unsupervised learning algorithms are designed to learn from data without labels to identify naturally occurring patterns and clusters in the underlying data. Such algorithms can be highly effective in uncovering naturally occurring patterns from the data and can easily use large amounts of data as do not require the huge annotation effort required in supervised learning. However, it might be difficult to understand the results presented, and it may be hard to adapt to a specific task as the algorithm does not know what we want it to learn from the underlying data.

3.  3.

    **Reinforcement learning**

    Reinforcement learning algorithms are developed using a reward and punishment system. These algorithms learn by maximizing the rewards it can achieve when performing certain actions and minimizing the penalties in performing actions where punishments are dealt. Such algorithms are effective in learning tasks that can be hard to define which humans may not know how to go about achieving it. On the other hand, it is less effective in learning tasks which answers are provided for as compared to supervised algorithms since the algorithm also has to test and explore new outcomes. Deep Blue and AlphaGo are examples of reinforcement learning algorithms. ChatGPT was also finetuned using reinforcement learning to further improve user experience.

## 1.4 Organization of the Book

Artificial intelligence in business management aims to help management professionals exploit the predictive powers of AI and demonstrate to AI practitioners how their expertise can be applied in fundamental business operations. As such, the book has been organized into two parts: artificial intelligence algorithms and applications of artificial intelligence in business management.

Part I of the book aims to help readers build up their knowledge of common artificial intelligence algorithms, through the explanations of various algorithms and simple python examples provided. On the other hand, Part II highlights different problems faced by business management professionals across core business functions and illustrates how artificial intelligence could be utilized to alleviate them.

The content covered in Part I would be essential to business management professionals, which may not be as familiar with artificial intelligence, to gain a better understanding of how different kinds of artificial intelligence algorithms work. Readers would be exposed to different problems and types of data where artificial intelligence algorithms are used to solve. This knowledge acquired in Part I will be especially valuable in Part II, as these algorithms will be utilized to help solve various specific challenges in different business contexts. Therefore, Part II will be focused on how AI can be utilized to alleviate different kinds of issues faced by businesses.

In this way, basic concepts and simple problems in artificial intelligence will be covered first before working on applying AI to more complex business problems to facilitate learning. We hope that by reading this book, readers will be able to better leverage the potential of AI for business success.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_2](https://doi.org/10.1007/978-981-99-4558-0_2)

# 2. Regression

Teik Toe Teoh^([1](#606044_1_En_2_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_2_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning Outcomes**
> 
> *   Learn and apply basic models for regression tasks using sklearn and keras.
>     
>     
> *   Learn data processing techniques to achieve better results.
>     
>     
> *   Learn how to use simple feature selection techniques to improve our model.
>     
>     
> *   Data cleaning to help improve our model’s RMSE .

Regression looks for relationships among variables. For example, you can observe several employees of some company and try to understand how their salaries depend on the features, such as experience, level of education, role, city they work in, and so on.

This is a regression problem where data related to each employee represent one observation. The presumption is that the experience, education, role, and city are the independent features, and the salary of the employee depends on them.

Similarly, you can try to establish a mathematical dependence of the prices of houses on their areas, the numbers of bedrooms, distances to the city center, and so on.

Generally, in regression analysis, you usually consider some phenomenon of interest and have a number of observations. Each observation has two or more features. Following the assumption that (at least) one of the features depends on the others, you try to establish a relation among them.

The dependent features are called the dependent variables, outputs, or responses.

The independent features are called the independent variables, inputs, or predictors.

Regression problems usually have one continuous and unbounded dependent variable. The inputs, however, can be continuous, discrete, or even categorical data such as gender, nationality, brand, and so on.

It is a common practice to denote the outputs with *y* and inputs with *x*. If there are two or more independent variables, they can be represented as the vector ![$$\mathbf x = (x_1,\ldots ,x_r)$$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq1.png) , where *r* is the number of inputs.

Typically, you need regression when you need to answer whether some phenomenon influences the other and how do they influence each other. You may also need regression to understand how several variables are related. For example, you can use it to determine if and to what extent the experience or gender impacts salaries.

Regression is also useful when you want to forecast a response using a new set of predictors. For example, you could try to predict electricity consumption of a household for the next hour given the outdoor temperature, time of day, and the number of residents in that household.

Regression is used in many different fields: economy, computer science, social sciences, and so on. Its importance rises every day with the availability of large amounts of data and increased awareness of the practical value of data.

An important to note is that regression does not imply causation. It is easy to find examples of non-related data that, after a regression calculation, do pass all sorts of statistical tests. The following Fig. [2.1](#606044_1_En_2_Chapter.xhtml_Fig1) is a popular example that illustrates the concept of data-driven “causality.”![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig1_HTML.png)

A line graph titled number of people who drowned by falling into a pool correlates with the films Nicolas Cage appeared in. The correlation is 66.6%, r = 0.666004 plots swimming pool drownings versus year. The graph plots fluctuating curves for Nicolas Cage and swimming pool drownings, and both peak in 2007.

Fig. 2.1

Example of spurious correlations [[5](#606044_1_En_2_Chapter.xhtml_CR5)]

It is often said that correlation does not imply causation, although, inadvertently, we sometimes make the mistake of supposing that there is a causal link between two variables that follow a certain common pattern.

Dataset: “Alumni Giving Regression (Edited).csv”

You can obtain the dataset from this link:

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaaa_HTML.png)

A screenshot of a U R L address has some keywords including w w w dot dropbox dot com, alumni, giving % 20, regression % 20, % 28, and edited % 29 dot c s v.

Also, you may run the following code in order to download the dataset in google colab:

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaab_HTML.png)

A screenshot of a U R L address reads, w w w dot dropbox dot com alumni giving % 20 regression % 20 % 28 edited % 29 alumni giving regression left parenthesis edited right parenthesis dot c s v.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaac_HTML.png)

A screenshot of a U R L address has some keywords like w w w dot dropbox dot com alumni giving % 20 regression % 20 % 28 edited % 29 dot c s v ? d l = 0 - O- quiet double end quotes dot slash alumni giving regression left parenthesis edited right parenthesis dot c s v.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaad_HTML.png)

A code titled Importing Libraries needed, and note that Keras is generally used for deep learning as well. The code reads a few functions, including import, as, and print.

In general, we will import dataset for structured dataset using pandas. We will also demonstrate the code for loading dataset using numpy to show the differences between both libraries. Here, we are using a method in pandas call read_csv that takes the path of a csv file. 'CS' in CSV represents comma separated. Thus, if you open up the file in excel, you would see values separated by commas.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaae_HTML.png)

A code to fix a random seed for reproducibility is followed by a table with columns from a through f and five rows from 0 to 4 and specific data for it.

In pandas, it is very convenient to handle numerical data. Before doing any model, it is good to take a look at some of the dataset’s statistics to get a “feel” of the data. Here, we can simply call df.describe that is a method in pandas dataframe.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaaf_HTML.png)

A dataset with 6 column headers from A through F and 8 rows for count, mean, standard deviation, min, 25%, 50%, 75%, and max. All cells read values.

Furthermore, pandas provides a helpful method to calculate the pairwise correlation between 2 variables.

Correlation refers to a mutual relationship or association between quantities (numerical number). In almost any business, it is very helping to express one quantity in terms of its relationship with others. We are concerned with this because business plans and departments are not isolated! For example, sales might increase when the marketing department spends more on advertisements, or a customer’s average purchase amount on an online site may depend on his or her characteristics. Often, correlation is the first step to understanding these relationships and subsequently building better business and statistical models.

For example: “D” and “E” have a strong correlation of 0.93 that means that when D moves in the positive direction E is likely to move in that direction too. Here, notice that the correlation of A and A is 1\. Of course, A would be perfectly correlated with A.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaag_HTML.png)

A code reads, corr = df, dot corr, left parenthesis method = single inverted comma pearson, single inverted comma, right parenthesis, corr. A table below has 6 rows and 6 columns with headers a through f on both. All cells read values.

In general, we would need to test our model. train_test_split is a function in Sklearn model selection for splitting data arrays into two subsets for training data and for testing data. With this function, you do not need to divide the dataset manually. You can use from the function train_test_split using the following code sklearn.model_selection import train_test_split. By default, Sklearn train_test_split will make random partitions for the two subsets. However, you can also specify a random state for the operation.

Here, take note that we will need to pass in the X and Y to the function. X refers to the features, while Y refers to the target of the dataset.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaah_HTML.png)

A code reads, Y underscore position = 5, model underscore 1 underscore features = Square bracket open i for i in range, left parenthesis, 0 comma Y underscore position, right parenthesis, square bracket close. X = d f dot i l o c left square bracket colon comma model underscore 1 underscore features, right square bracket. Y = d f dot i l o c, left square bracket, colon comma Y underscore position, right square bracket.

## 2.1 Linear Regression

Linear regression is a basic predictive analytics technique that uses historical data to predict an output variable. It is popular for predictive modeling because it is easily understood and can be explained using plain English.

The basic idea is that if we can fit a linear regression model to observed data, we can then use the model to predict any future values. For example, let us assume that we have found from historical data that the price (P) of a house is linearly dependent upon its size (S)—in fact, we found that a house’s price is exactly 90 times its size. The equation will look like this: P = 90*S.

With this model, we can then predict the cost of any house. If we have a house that is 1,500 square feet, we can calculate its price to be: P = 90*1500 = $135,000.

There are two kinds of variables in a linear regression model:

*   The input or predictor variable is the variable(s) that helps predict the value of the output variable. It is commonly referred to as *X*.

*   The output variable is the variable that we want to predict. It is commonly referred to as *Y* .

To estimate *Y*  using linear regression, we assume the equation:

![$$Y_{e} = \alpha + \beta X$$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq2.png) ,

where ![$$Y_{e}$$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq3.png)  is the estimated or predicted value of *Y*  based on our linear equation. Our goal is to find statistically significant values of the parameters  ![$$\alpha $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq4.png)  and  ![$$\beta $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq5.png)  that minimize the difference between *Y*  and ![$$Y_{e}$$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq6.png) . If we are able to determine the optimum values of these two parameters, then we will have the line of best fit that we can use to predict the values of *Y* , given the value of *X*. So, how do we estimate  ![$$\alpha $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq7.png)  and ![$$\beta $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq8.png) ? We can use a method called ordinary least squares.

The objective of the least squares method is to find values of ![$$\alpha $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq9.png)  and *o* that minimize the sum of the squared difference between *Y*  and ![$$Y_{e}$$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq10.png) . Optimizing for parameters  ![$$\alpha $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq11.png)  and  ![$$\beta $$](images/606044_1_En_2_Chapter/606044_1_En_2_Chapter_TeX_IEq12.png)  will provide us with fitted line shown in Fig. [2.2](#606044_1_En_2_Chapter.xhtml_Fig2). ![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig2_HTML.png)

A scatterplot of y versus x plots the following values for data. (600, 0), (2000, 250000), and (3800, 290000). A regression line runs from (600, 40000) to (3800, 300000). Values are estimated.

Fig. 2.2

Regression example: house prices against house size

Here, we notice that when E increases by 1, our Y increases by 0.175399\. Also, when C increases by 1, our Y falls by 0.044160.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaai_HTML.png)

A code for model 1, linear regression has inputs for model 1, R M S E train 1, R M S E test 1, y predict 1, and coefficient decision tree. The code has some functions like for, in, zip, and print.

## 2.2 Decision Tree Regression

A decision tree is arriving at an estimate by asking a series of questions to the data, each question narrowing our possible values until the model gets confident enough to make a single prediction. The order of the question as well as their content is being determined by the model. In addition, the questions asked are all in a True/False form.

This is a little tough to grasp because it is not how humans naturally think, and perhaps the best way to show this difference is to create a real decision tree. In Fig. [2.3](#606044_1_En_2_Chapter.xhtml_Fig3), we can visualize how features are utilized to make predictions for the target variable y by asking True/False questions starting at the root node and being refined at various decision nodes. The final result obtained will be the value found at the terminal node.![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig3_HTML.png)

A decision tree of a root node has subdivisions, namely, decision nodes. The decision node on the right is subdivided into 2 terminal nodes, and the decision node on the left splits into a decision node and a terminal node.

Fig. 2.3

Splitting of a decision tree [[3](#606044_1_En_2_Chapter.xhtml_CR3)]

The decision of making strategic splits heavily affects a tree’s accuracy. The decision criteria are different for classification and regression trees. Decision tree regression normally uses mean squared error (MSE) to decide to split a node in two or more sub-nodes. Suppose we are doing a binary tree, the algorithm first will pick a value and split the data into two subsets. For each subset, it will calculate the MSE separately. The tree chooses the value with results in smallest MSE value.

Let us examine how is splitting performed for decision tree regressors in more details. The first step to create a tree is to create the first binary decision:

1.  1.

    In order to create an effective split, we need to pick a variable and the value to split on such that the two groups are as different from each other as possible.

2.  2.

    For each variable, for each possible value of the possible value of that variable see whether it is better.

3.  3.

    Take weighted average of two new nodes (mse*num_samples) .

To sum up, we now have:

*   A single number that represents how good a split is which is the weighted average of the mean squared errors of the two groups that create.

*   A way to find the best split which is to try every variable and to try every possible value of that variable and see which variable and which value gives us a split with the best score.

Training of a decision tree regressor will stop when some stopping condition is met:

1.  1.

    When you hit a limit that was requested (for example: max_depth)

2.  2.

    When your leaf nodes only have one thing in them (no further split is possible, MSE for the train will be zero but will overfit for any other set—not a useful model)

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaaj_HTML.png)

A code has commands for the model 2 decision tree. It has inputs for model 2, R M S E train 2, R M S E test 2, and y predict 2\. The code uses print functions to print the decision tree, decision tree train set, and decision tree test set. A print result of a code is as follows, Decision tree. Decision tree Train set colon R M S E 1.4739259778473743 e minus 36\. Decision tree Test set colon R M S E 0.008496.

## 2.3 Random Forests

The fundamental concept behind random forest is a simple but powerful one—the wisdom of crowds. In data science speak, the reason that the random forest model works so well is: A large number of relatively uncorrelated models (decision trees) operating as a committee will outperform any of the individual constituent models.

The low correlation between models is the key. Just like how investments with low correlations (such as stocks and bonds) come together to form a portfolio that is greater than the sum of its parts, uncorrelated models can produce ensemble predictions that are more accurate than any of the individual predictions. The reason for this wonderful effect is that the trees protect each other from their individual errors (as long as they do not constantly all err in the same direction). While some trees may be wrong, many other trees will be right, so as a group the trees are able to move in the correct direction. So the prerequisites for random forest to perform well are:

1.  1.

    There needs to be some actual signal in our features so that models built using those features do better than random guessing.

2.  2.

    The predictions (and therefore the errors) made by the individual trees need to have low correlations with each other.

So how does random forest ensure that the behavior of each individual tree is not too correlated with the behavior of any of the other trees in the model? It uses the following two methods:

1.  1.

    Bagging (Bootstrap Aggregation)—Decisions trees are very sensitive to the data they are trained on—small changes to the training set can result in significantly different tree structures. Random forest takes advantage of this by allowing each individual tree to randomly sample from the dataset with replacement, resulting in different trees. This process is known as bagging.

2.  2.

    Feature Randomness—In a normal decision tree, when it is time to split a node, we consider every possible feature and pick the one that produces the most separation between the observations in the left node vs. those in the right node. In contrast, each tree in a random forest can pick only from a random subset of features. This forces even more variation among the trees in the model and ultimately results in lower correlation across trees and more diversification.

As random forest is actually a collection of decision trees, this makes the algorithm slower and less effective for real-time predictions. In general, random forest can be fast to train, but quite slow to create predictions once they are trained. This is due to the fact that it has to run predictions on each individual tree and then average their predictions to create the final prediction.

Each individual tree in the random forest spits out a class prediction, and the class with the most votes becomes our model’s prediction. Decision trees do suffer from overfitting, while random forest can prevent overfitting resulting in better prediction most of the time.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaak_HTML.png)

A code of model 3 random forest has inputs for model 3, R M S E train 3, R M S E test 3, y predict test 3, and R M S E test 3\. The code uses print functions to print random forest regressor, random forest regressor train set R M S E, and random forest regressor test set R M S E. A print result of a code is as follows. Random forest regressor. Random forest regressor Train Set colon R M S E 0.0004964972448979589. Random forest regressor Test Set colon R M S E 0.004843255999999997.

## 2.4 Neural Network

Neural networks are the representation we make of the brain: neurons interconnected to other neurons, which forms a network. A simple information transits in a lot of them before becoming an actual thing, like “move the hand to pick up this pencil.”

The operation of a neural network is straightforward: variables at each layer are taken in as inputs (for example, an image if the neural network is supposed to tell what is on an image) and produce multiple outputs (probability of whether an image is a cat).

As shown in Fig. [2.4](#606044_1_En_2_Chapter.xhtml_Fig4), each blue circle represents inputs, x, and each orange circle represents a vertex where operations are performed. The vertices are connected by edges that have their own corresponding weight values, w, which is learned at training time. Each vertex will multiply the weights with the corresponding inputs and sum up all the values. The resulting value will be passed on to the next layer until it reaches the output.![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig4_HTML.png)

A neural network of 13 interconnected nodes arranged in layers 1 to 4\. Layers 1 and 2 have 4 nodes each, layer 3 has 3 nodes, and layer 4 has 2 nodes.

Fig. 2.4

Example of a neural network [[4](#606044_1_En_2_Chapter.xhtml_CR4)]

When an input is given to the neural network, it returns an output. On the first try, it cannot get the right output by its own (except with luck) and that is why, during the learning phase, every input comes with its label, explaining what output the neural network should have guessed. If the choice is the good one, actual parameters are kept and the next input is given. However, if the obtained output does not match the label, weights are changed. Those are the only variables that can be changed during the learning phase. This process may be imagined as multiple buttons that are turned into different possibilities every time an input is not guessed correctly. To determine which weight is better to modify, a particular process, called “backpropagation,” is done.

Below is the code to create a simple neural network in Python:

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaal_HTML.png)

A screenshot is as follows. Python model dot add left parenthesis Dense left parenthesis 64, input underscore dim = Y underscore position, 1 activation = relu right parenthesis right parenthesis.

The following code is telling Python to add a layer of 64 neurons into the neural network. We can stack the models by adding more layers of neuron. Or we can simply increase the number of neurons. This can be thought of as to increase the number of “neurons” in one’s brain and thereby improving one’s learning ability.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaam_HTML.png)

A code has commands for model 5 neural network. It has commands to compile mode, fit the model, and evaluate the model.

## 2.5 Improving Regression Performance

### 2.5.1 Boxplot

A boxplot is a standardized way of displaying the distribution of data based on a five number summary (“minimum,” first quartile (Q1), median, third quartile (Q3), and “maximum”) as shown in Fig. [2.5](#606044_1_En_2_Chapter.xhtml_Fig5). It tells you about your outliers and what their values are. It can also tell you if your data are symmetrical, how tightly your data are grouped, and if and how your data are skewed.![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig5_HTML.png)

A boxplot with outliers plots a box with the following labels from left to right. Minimum outliers, Q 1 minus 1.5 times I Q R, interquartile range Q 1 = 25th percentile to Q 1 = 75th percentile, and maximum outliers, Q 3 + 1.5 times I Q R.

Fig. 2.5

Example of a boxplot [[2](#606044_1_En_2_Chapter.xhtml_CR2)]

Figure [2.6](#606044_1_En_2_Chapter.xhtml_Fig6) shows how a boxplot represents the values found on a normal distribution:![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig6_HTML.png)

A boxplot with outliers plots a box with a 0 sigma median. A graph plots probability density versus data. (Negative 3 sigma, 0.00), (0 sigma, 0.40), and (4 sigma, 0.00). The graph is divided into five segments from left to right, as follows. 0.35%, 24.65%, 50%, 24.65%, and 0.53%. Values are estimated.

Fig. 2.6

Example of a boxplot [[2](#606044_1_En_2_Chapter.xhtml_CR2)]

As seen, a boxplot is a great way to visualize your dataset. Now, let us try to remove the outliers using our boxplot plot. This can be easily achieved with pandas dataframe. But do note that the dataset should be numerical to do this.

Code for boxplot:

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaan_HTML.png)

A code for Boxplot reads, import seaborn as sns. import pandas as pd. boxplot = d f dot boxplot left parenthesis right parenthesis.

As shown in Fig. [2.7](#606044_1_En_2_Chapter.xhtml_Fig7), there are values in column 0 that are outliers that are values that are extremely large or small. This can skew our dataset. A consequence of having outliers in our dataset is that our model cannot learn the right parameters. Thus, it results in a poorer prediction.![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig7_HTML.png)

A boxplot with outliers plots the boxes with medians as follows. From left to right, 17, 1, 0, 1.5, 2, and 0\. The outliers are the maximum for the boxplot with a median of 17 and ranges from (0, 5.1) to (0, 32). Values are estimated.

Fig. 2.7

Outliers visualized using a boxplot

### 2.5.2 Remove Outlier

The code below removes outlier that is more than 99th percentile. The result is shown in Fig. [2.8](#606044_1_En_2_Chapter.xhtml_Fig8).![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig8_HTML.png)

A boxplot with outliers plots the boxes with medians as follows. From left to right, 17, 1, 0, 1.5, 2, and 0\. The outliers are the maximum for the boxplot with a median of 17 and ranges from (0, 5.1) to (0, 27). Values are estimated.

Fig. 2.8

Boxplot after 99th percentile outliers removed

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaao_HTML.png)

A code to remove an outlier that is more than the 99th percentile reads, quantile 99 = =d f dot i l o c left square parenthesis colon, comma 0 right square bracket dot quantile left parenthesis 0 dot 99 right parenthesis. d f 1 = d f left square bracket d f dot i l o c left square bracket, colon comma 0 right square bracket, less than quantile 99 right square bracket. d f 1 dot boxplot left parenthesis right parenthesis.

Next, let us apply this on values lower than 1st percentile.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaap_HTML.png)

A code removes an outlier that is lower than the 1st percentile.

As shown in Fig. [2.9](#606044_1_En_2_Chapter.xhtml_Fig9), we have removed the 99th percentile outliers from the data successfully.![](images/606044_1_En_2_Chapter/606044_1_En_2_Fig9_HTML.png)

A boxplot with outliers has the following medians. From left to right, 17, 1, 0, 1.5, 2, and 0\. The outliers are the maximum for the boxplot with a median of 17 and range from (0, 5.2) to (0, 32). Values are estimated.

Fig. 2.9

Boxplot after 1st and 99th percentile outliers removed

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaaq_HTML.png)

A code reads, d f 2 dot shape. left parenthesis 118 comma 6 right parenthesis.

### 2.5.3 Remove NA

To drop all the rows with the NaN values, you may use:

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaar_HTML.png)

A code reads, d f dot dropna left parenthesis right parenthesis. d f 1 = d f 1 dot dropna left parenthesis right parenthesis.

### 2.5.4 Feature Importance

Apart from cleaning, we can apply use variables that we deem to be important to us. One way of doing so is via feature importance of random forest trees. In many use cases, it is equally important to not only have an accurate, but also an interpretable model. Oftentimes, apart from wanting to know what our model’s house price prediction is, we also wonder why it is this high/low and which features are most important in determining the forecast. Another example might be predicting customer churn—it is very nice to have a model that is successfully predicting which customers are prone to churn, but identifying which variables are important can help us in early detection and maybe even improving the product/service.

Knowing feature importance indicated by machine learning models can benefit you in multiple ways, for example:

1.  1.

    By getting a better understanding of the model’s logic, you cannot only verify it being correct but also work on improving the model by focusing only on the important variables.

2.  2.

    The above can be used for variable selection—you can remove x variables that are not that significant and have similar or better performance in much shorter training time.

3.  3.

    In some business cases, it makes sense to sacrifice some accuracy for the sake of interpretability. For example, when a bank rejects a loan application, it must also have a reasoning behind the decision, which can also be presented to the customer.

We can obtain the feature importance using this code:

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaas_HTML.png)

a code reads, importances = R F dot feature underscore importances underscore.

Then, we can sort the feature importance for ranking and indexing.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaat_HTML.png)

A code has commands for import numpy and a command to print the feature ranking.

Let us use the top 3 features and retrain another model. Here, we took a shorter time to train the model, yet the RMSE does not suffer due to fewer features.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaau_HTML.png)

A code to use the top three features to take a shorter time to train the model while not letting it suffer due to fewer features.

**Exercises**

We will utilize this dataset [[1](#606044_1_En_2_Chapter.xhtml_CR1)]:

[https://​www.​kaggle.​com/​datasets/​ashydv/​advertising-dataset](https://www.kaggle.com/datasets/ashydv/advertising-dataset)

The advertising dataset contains the amount of sales of a product, in thousands of units together with the advertising expenditure in thousands of dollars, across TV, radio, and newspapers.

In this exercise, try to predict the amount of sales generated based on the advertising budget allocated to the various advertising mediums.

Here you can put what you have learned into practice by creating, testing, and tuning the performance of various regression models.

![](images/606044_1_En_2_Chapter/606044_1_En_2_Figaav_HTML.png)

A 3-line code is as follows. Import pandas as p d. d f = p d dot read underscore csv left parenthesis single quote advertising dot csv single quote right parenthesis. d f dot head left parenthesis right parenthesis.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_3](https://doi.org/10.1007/978-981-99-4558-0_3)

# 3. Classification

Teik Toe Teoh^([1](#606044_1_En_3_Chapter.xhtml_Aff5), [2](#606044_1_En_3_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning Outcomes**
> 
> *   Learn the difference between classification and regression. Be able to differentiate between classification and regression problems.
>     
>     
> *   Learn and apply basic models for classification tasks using sklearn and keras.
>     
>     
> *   Learn data processing techniques to achieve better classification results.

We learned about regression previously. Now, let us take a look at classification. Fundamentally, classification is about predicting a label and regression is about predicting a quantity.

Classification predictive modeling is the task of approximating a mapping function (f) from input variables (X) to discrete output variables (y). The output variables are often called labels or categories. The mapping function predicts the class or category for a given observation.

For example, an email of text can be classified as belonging to one of two classes: “spam” and “not spam.” A classification can have real-valued or discrete input variables.

Here are different types of classification problem:

*   A problem with two classes is often called a two-class or binary classification problem.

*   A problem with more than two classes is often called a multi-class classification problem.

*   A problem where an example is assigned multiple classes is called a multi-label classification problem.

It is common for classification models to predict a continuous value as the probability of a given example belonging to each output class. The probabilities can be interpreted as the likelihood or confidence of a given example belonging to each class. A predicted probability can be converted into a class value by selecting the class label that has the highest probability.

For example, a specific email of text may be assigned the probabilities of 0.1 as being “spam” and 0.9 as being “not spam.” We can convert these probabilities to a class label by selecting the “not spam” label as it has the highest predicted likelihood.

There are many ways to estimate the skill of a classification predictive model, but perhaps the most common is to calculate the classification accuracy.

The classification accuracy is the percentage of correctly classified examples out of all predictions made.

For example, if a classification predictive model made 5 predictions and 3 of them were correct and 2 of them were incorrect, then the classification accuracy of the model based on just these predictions would be:

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaa_HTML.png)

accuracy = correct prediction by total prediction whole times 100. accuracy = 3 by 5 times 100, accuracy equals 60%.

An algorithm that is capable of learning a classification predictive model is called a classification algorithm.

Dataset: “Diabetes (Edited).csv”

You can obtain the dataset from this link [https://​www.​dropbox.​com/​s/​ggxo241uo g06yhj/​Diabetes (Edited).​csv?​dl=​0](https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%20%2528Edited%2529.csv?dl=0)

Also, you may run the following code in order to download the dataset in google colab:

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaab_HTML.png)

w get command is to download the dataset from a Dropbox link.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaac_HTML.png)

A code imports sequential from keras dot models, dense and dropout from keras dot layers, classification underscore report and confusion underscore matrix from s k learn dot metrics, train underscore test underscore split from s k learn dot model underscore selection, linear underscore model, preprocessing, and others from s k learn.

First, we will work on preprocessing the data. For numerical data, often we would preprocess the data by scaling it. In our example, we apply standard scalar, a popular preprocessing technique.

Standardization is a transformation that centers the data by removing the mean value of each feature and then scaling it by dividing (non-constant) features by their standard deviation. After standardizing data, the mean will be zero and the standard deviation one.

Standardization can drastically improve the performance of models. For instance, many elements used in the objective function of a learning algorithm assume that all features are centered around zero and have variance in the same order. If a feature has a variance that is orders of magnitude larger than others, it might dominate the objective function and make the estimator unable to learn from other features correctly as expected.

Here the code that does the scaling is as follows:

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaad_HTML.png)

Using TensorFlow backend.

Notice that we are using the scalar fitted on our X_train to transform values in X_test. This is to ensure that our model does not learn from the testing data. Usually, we would split our data before applying scaling. It is a bad practice to do scaling on the full dataset.

Apart from standard scaling, we can use other scalar such as MinMaxScalar. feature_range refers to the highest and lowest values after scaling. By default, “feature_range” is ![$$-$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq1.png) 1 to 1\. However, this range may prove to be too small as changes in our variable would be compressed to maximum of ![$$-$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq2.png) 1 to 1.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaae_HTML.png)

Code is scaler fitted on X underscore train to transform values in X underscore test.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaf_HTML.png)

A 4-line code for scaling using Min Max Scaler. It imports the scaler from the s k learn dot preprocessing library and uses it with feature range minus 3 comma 3\. The scaler is fitted on X underscore train to transform values in X underscore test.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaag_HTML.png)

A code performs the following tasks. Fix random seed for reproducibility, summarize statistics, create a model, and scale to around negative 2 to 2.

In order to reduce code duplication as seen in the chapter on Regression, we can abstract the model and create a function to help us train and predict. Here is the explanation for the code:

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaah_HTML.png)

An array with 768 rows and 9 columns. The count, mean, standard, G H I count, minimum, 25%, 50%, 75%, and maximum values for A, B, C, D, E, F, G, H, and I are mentioned.

We train the model using scaled_X_train and provide its label y_train

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaai_HTML.png)

model fit dot left parenthesis scaled underscore X underscore train comma y underscore train right parenthesis.

We predict the model on our testing data and store its result in the variable y_predicted

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaj_HTML.png)

y underscore predicted, assignment operator, model 3 dot predict left parenthesis scaled underscore X underscore test right parenthesis.

We create a confusion matrix given our y_test and y_pred. And what is a confusion matrix?

A confusion matrix is an N x N matrix used for evaluating the performance of a classification model, where N is the number of target classes. The matrix compares the actual target values with those predicted by the machine learning model. This gives us a holistic view of how well our classification model is performing and what kinds of errors it is making:

*   Expected down the side: Each row of the matrix corresponds to a predicted class.

*   Predicted across the top: Each column of the matrix corresponds to an actual class.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaak_HTML.png)

c m underscore test, assignment operator, confusion underscore matrix left parenthesis y underscore test comma y underscore p r e d right parenthesis.

Lastly, this code calculates the accuracy for us. Accuracy is the number of correctly predicted data points out of all the data points. More formally, it is defined as the number of true positives and true negatives divided by the number of true positives, true negatives, false positives, and false negatives. These values are the outputs of a confusion matrix.

Here, we are assuming a binary classification problem. For multi-class classification problem, I would highly recommend using sklearn’s accuracy function for its calculation.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaal_HTML.png)

a c c underscore test, assignment operator, left parenthesis, c m underscore test square bracket 0 comma 0 square bracket + c m underscore test square bracket 1 comma 1 square bracket, right parenthesis, divided by sum left parenthesis sum left parenthesis c m underscore test right parenthesis, right parenthesis.

## 3.1 Logistic Regression

Why not use linear regression?

Let us say we have some tumor size malignancy with values shown by the plotted X’s. As a classification issue, plotting shows that all values fall between 0 and 1\. From the plot, we can see that fitting the best regression line with the threshold set at 0.5 works well to classify our data [[2](#606044_1_En_3_Chapter.xhtml_CR2)]. As shown in Fig. [3.1](#606044_1_En_3_Chapter.xhtml_Fig1), we are able to select a point on the x-axis where all numbers to its left are negative and those to its right are positive.![](images/606044_1_En_3_Chapter/606044_1_En_3_Fig1_HTML.png)

A scatterplot of is malignant scale versus the tumor size. Datapoints for example data are plotted between 1 and 3 on the x axis at 0 and between 6 and 9 on the x axis at 1\. A linear regression line is plotted between (0, negative 0.4) and (9, 1.0). All values are estimated.

Fig. 3.1

Regression for classification

However, things would start to become messy if there are outliers in the data. In Fig. [3.2](#606044_1_En_3_Chapter.xhtml_Fig2), we illustrate what would happen if there were multiple outliers with a tumor size of 14 cm.![](images/606044_1_En_3_Chapter/606044_1_En_3_Fig2_HTML.png)

A scatterplot of is malignant scale versus the tumor size. Datapoints for example data are plotted between 1 and 3 on the x axis at 0, between 7 and 10 on the x axis at 1, and (14, 1). A linear regression line is plotted between points (0, 0) and (15, 1.0). All values are estimated.

Fig. 3.2

Problem using regression to classify when outliers are present

In the above example, if we keep the original threshold of 0.5, the best found regression line will not be good enough to help differentiate between the two classes. It will insert some samples from the positive class into the negative class. The initial decision boundary that distinguished between malignant and benign tumors would have resulted in misclassifications. When outliers are present, using linear regression in this way might lead to skewed results. As a result, for classification jobs, we often employ logistic regression instead.

As pointed out previously, logistic regression employs the sigmoid function, which is more resistant to outliers in classification tasks. The logistic function is a sigmoid function that accepts any real value between zero and one and is used to regress between binary classes in logistic regression. It is defined as follows:![$$\displaystyle \begin{aligned} {{\sigma(t)= \frac{e^{t}}{e^{t} + 1} = \frac{1}{1 + e^{-t}}}} \end{aligned}$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_Equa.png)And if we plot it, the graph drawn will be in the shape of an S curve as shown in Fig. [3.3](#606044_1_En_3_Chapter.xhtml_Fig3).![](images/606044_1_En_3_Chapter/606044_1_En_3_Fig3_HTML.png)

A scatterplot of is malignant scale versus the tumor size. Datapoints for example data are plotted between 1 and 3 on the x axis at 0 and between 7 and 10 on the x axis at 1\. An ascending S curve fits the dataset.

Fig. 3.3

Logistic regression for classification

As you can see in Fig. [3.4](#606044_1_En_3_Chapter.xhtml_Fig4), the logistic regression model is more robust to outliers in a binary classification task compared to linear regression.![](images/606044_1_En_3_Chapter/606044_1_En_3_Fig4_HTML.png)

A scatterplot of is malignant scale versus the tumor size. Datapoints for example data are plotted between 1 and 3 on the x axis at 0, between 7 and 10 on the x axis at 1 and at (14, 1). An ascending S curve fits the dataset.

Fig. 3.4

Logistic regression for classification with outliers

Take the scenario in which we are attempting to solve a classification issue and the ideal result would be a probability. Our probability output would range between the values of 0 to 1, representing the probability that the event occurred. However, applying linear regression would provide results ranging from 1 to infinity. On the other hand, when data points are mapped to a sigmoid function, they are mapped between 0 and 1, based on the linear regression outcome.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaam_HTML.png)

A code defines a function to train and predict using model. In it, model is trained using scaled underscore X underscore train, provided its label y underscore train, with its result stored in the variable y predicted and accuracy calculated.

Sample result:

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaan_HTML.png)

A code to apply the logistic regression model and calculate the accuracy.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaao_HTML.png)

Output reads, regression, 274, 31, 62, 93\. Regression train set, accuracy, 79.78%. 172, 23, 53, 60\. Regression test set, accuracy, 75.32%.

Here is an example of a confusion matrix in Python:

*   274 is when the actual class is true and predicted class is true.

*   31 is when the actual class is true and predicted class is false.

*   62 is when the actual class is false and predicted class is true.

*   93 is when the actual class is false and predicted class is false.

Improvement to Our Code

Recall we have written a helper function to help us to capture the logic of training the model, predicting the output and printing the train and test accuracy as well as confusion matrix? Let us put it to use here!

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaap_HTML.png)

Output reads, 274, 31, 62, 93\. Regression trainset accuracy, 79.98%.

We have managed to reduce multiple lines of code to a succinct function call. This is a huge improvement in terms of code maintenance and code changes. If we need to change any of our code, we only have to apply it on our train_and_predict_using_model function.

## 3.2 Decision Tree and Random Forest

The code and intuition behind decision tree and random forest is similar to that in regression. Thus, we will not be delving deeper into both models.

The code is as follows:

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaq_HTML.png)

Output reads, 274, 31, 62, 93.

## 3.3 Neural Network

In this section, we will introduce the neural network. Similar to logistic regression, we have to map our output from -inf to inf into 0 to 1. Here, we will have to add a Dense layer with a sigmoid activation function. For multi-class, we should use a softmax activation function.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaar_HTML.png)

train underscore and underscore predict underscore using underscore model left parenthesis single quote logistic regression single quote comma linear underscore classification parenthesis.

Here, we added a last layer mapping to a sigmoid function. Notice that we have 1 neuron in this layer as we would like to have 1 prediction. This might be different for multi-class, and we should always check out the documentation.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaas_HTML.png)

Output reads, logistic regression, training confusion matrix, 274, 31, 62, 93\. Trainset accuracy, 79.78%. 172, 23, 53, 60\. Test set accuracy, 75.32%.

Also, we would need to tell the model that we need to use a different loss function. Here, for binary problem (Yes/No). binary_crossentropy is the way to go. For multi-class problem, we might need to use categorical_ crossentropy as the loss function.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaat_HTML.png)

A code assigns the value of tree dot decision tree classifier function to decision underscore tree underscore c l f. It then calls the function train and predict using model, assigns value returned by random forest classifier to r f underscore c l f and uses the same to call the train and predict using model function.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaau_HTML.png)

An output window displays the training confusion matrices and trainset and test set accuracies for decision tree and random forest classifiers.

From above, notice that the training accuracy is at 71%, which might be a case of underfitting. Underfitting happens when our trained model is too simple to capture the complexity of the underlying data distribution. To improve our model, we can always increase the number of neurons / layer or increase the epoch for training.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaav_HTML.png)

model dot add, left parenthesis, dense, left parentheses, 1 comma activation assignment operator sigmoid inside single quote double right parenthesis.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaw_HTML.png)

model dot compile left parenthesis loss assignment operator single quote binary underscore cross-entropy single quote comma optimizer assignment operator single quote Adamax single quote comma metrics assignment operator left bracket single quote accuracy single quote right bracket right parenthesis.

Now, our accuracy on training has reached 99%. However, accuracy of test is still lower. This might be because of testing dataset differing from training dataset or overfitting. For overfitting, we will look at some regularization techniques. For now, adding Dropout layer and reducing training epoch would work just fine.

## 3.4 Support Vector Machines

The support vector machine is a widely used machine learning algorithm, often applied on classification, but sometimes also for regression and outlier detection tasks. The support vector machine algorithm aims to find a suitable hyperplane in a multidimensional space that can separate the data into two distinct classes.

However, there are many possible hyperplanes that can fit the above-mentioned criteria. Hence, instead of simply selecting a suitable hyperplane, the support vector machine algorithm is made to select the best plane. This is achieved by finding a plane that maximizes the distance between both classes. The data points that determine the position of this hyperplane are called support vectors, and they lie closest to the resulting hyperplane.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaax_HTML.png)

A code to do the following tasks. Evaluate, compile model, train and evaluate, fit the model, evaluate the model, convert to 0, 1 instead of true-false, and get accuracy from the confusion matrix.

### 3.4.1 Important Hyperparameters

For SVM here are some important parameters to take note of:

Kernel

Kernel functions generally transform the data so that a non-linear decision surface is transformed into a linear one in a higher number of dimension spaces. Some of the possible kernel functions are as follows:

*   Radial basis function (rbf)

*   Polynomial

*   Sigmoid

Here is an illustrated use of a rbf kernel in Fig. [3.5](#606044_1_En_3_Chapter.xhtml_Fig5). The rbf kernel maps the data into a higher dimensional space by calculating the dot products and squares against data in the training set. After mapping into this higher dimensional space, we can then apply SVM for the final linear classification.![](images/606044_1_En_3_Chapter/606044_1_En_3_Fig5_HTML.png)

Two dot plots plot data for class 1 and 2 using a radial basis function kernel. 1 is 2 D and the other is 3 D. In the former, the data is plotted in the shape of concentric circles, and the data in the latter has an ascending trend.

Fig. 3.5

Support vector machine using a radial basis function kernel

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaay_HTML.png)

An output displays the neural network trainset accuracy as 71.09% and the confusion matrix. It also displays the test set accuracy as 68.83%.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaz_HTML.png)

A code to do the following tasks. Compile model, train and evaluate, fit the model, evaluate the model, convert to 0, 1 instead of true-false and get accuracy from confusion matrix.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaaa_HTML.png)

An output displays the neural network trainset accuracy as 99.57% and the confusion matrix. It also displays the test set accuracy as 72.08%.

Another important parameter would be class_weight. Here, it is mainly used for imbalanced datasets.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaab_HTML.png)

A code reads, from s k learn import s v m. c l f assignment operator s v m dot S V C parentheses. train underscore and underscore predict underscore using underscore model left parenthesis double quotes S V M classifier double quotes comma c l f right parenthesis.

## 3.5 Naive Bayes

Naive Bayes is a classification technique based on Bayes’ theorem with an assumption of independence among predictors. In simple terms, a Naive Bayes classifier assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature.

For example, a fruit may be considered to be an apple if it is red, round, and about 3 inches in diameter. Even if these features depend on each other or upon the existence of the other features, all of these properties independently contribute to the probability that this fruit is an apple and that is why it is known as “Naive.”

Naive Bayes model is easy to build and particularly useful for very large datasets. Along with simplicity, Naive Bayes is known to outperform even highly sophisticated classification methods.

Bayes theorem provides a way of calculating posterior probability P(c|x) from P(c), P(x), and P(x|c) as shown in the equation below:

![$$P(c|x) = \frac {P(x|c)P(c)}{P(x)}$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq3.png)

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaac_HTML.png)

An output displays training confusion matrices and the accuracies of the training and test sets for S V M classifiers. The train set accuracy is 76.06%. The test set accuracy is 74.03%.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaad_HTML.png)

Line 1\. r b f underscore s v c assignment operator s v m dot S V C left parenthesis kernel assignment operator sigmoid within single quotes. Line 2\. train underscore and underscore predict underscore using underscore model, S V M sigmoid kernel inside double quotes comma r b f underscore s v c right parenthesis.

## 3.6 Improving Classification Performance

Similar to how we utilized feature importance for regression tasks, we can apply feature importance to classification tasks as well.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaae_HTML.png)

An output window displays the confusion matrices and trainset and testset accuracies of 76.06% and 74.03%, respectively, for S V M with R B F kernel.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaaf_HTML.png)

Line 1\. r b f underscore s v c assignment operator s v m dot S V C left parenthesis kernel assignment operator poly within single quotes. Line 2\. train underscore and underscore predict underscore using underscore model, S V M polynomial kernel inside double quotes comma r b f underscore s v c right parenthesis.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaag_HTML.png)

An output window displays the confusion matrices and trainset and testset accuracies of 73.62% and 66.88%, respectively, for S V M with polynomial kernel.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaah_HTML.png)

Line 1\. r b f underscore s v c assignment operator s v m dot S V C left parenthesis kernel assignment operator sigmoid within single quotes. Line 2\. train underscore and underscore predict underscore using underscore model, S V M sigmoid kernel inside double quotes comma r b f underscore s v c right parenthesis.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaai_HTML.png)

An output window displays the confusion matrices and trainset and testset accuracies of 67.59% and 61.04%, respectively, for S V M with sigmoid kernel.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaaj_HTML.png)

A code to fit the model and get the separating hyperplane using weighted classes.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaak_HTML.png)

An output window displays the confusion matrices and trainset and testset accuracies of 72.96% and 74.03%, respectively, for S V M with uneven class weight.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaal_HTML.png)

A code imports Gaussian N B function from s k learn dot naive underscore bayes library. It then assigns the value returned by gaussian N B function to g n b. This is passes as a parameter in the train and predict using model function.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaam_HTML.png)

An output window displays the confusion matrices and trainset and testset accuracies of 73.45% and 72.08%, respectively, for Naive Bayes.

**Exercises**

We will utilize this dataset [[1](#606044_1_En_3_Chapter.xhtml_CR1)]:

[https://​www.​kaggle.​com/​datasets/​yasserh/​titanic-dataset](https://www.kaggle.com/datasets/yasserh/titanic-dataset)

The titanic dataset contains the details of passengers aboard the titanic as well as whether they survived the sinking of the titanic. Here are the descriptions of the variables used:

| Variable | Definition | Key |
| --- | --- | --- |
| Survived | Whether the passenger was a survivor | 0 ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq4.png)  No, 1  ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq5.png)  Yes |
| Pclass | Passenger class | 1 ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq6.png)  1st, 2  ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq7.png)  2nd, 3  ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq8.png)  3rd |
| Name | Passenger name | Text |
| Sex | Sex of passenger | Male or female |
| Age | Age in years | Numerical |
| sibsp | Number of siblings/spouses aboard | Numerical |
|   | the Titanic |   |
| Parch | Number of parents/children aboard | Numerical |
|   | the Titanic |   |
| Ticket | Ticket number | Text |
| Fare | Passenger fare | Numerical |
| Cabin | Cabin number | Text |
| Embarked | Port of Embarkation | C ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq9.png)  Cherbourg, Q  ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq10.png)  Queenstown, |
|   |   | S ![$$=$$](images/606044_1_En_3_Chapter/606044_1_En_3_Chapter_TeX_IEq11.png)  Southampton |

In this exercise, try to predict whether or not each of the passengers survived.

Here you can put what you have learned into practice. Try to:

*   Perform data preparation by cleaning and converting the dataset to a suitable form.

*   Create, test, and tune the performance of various classification models.

*   Improve the performance by selecting suitable features.

![](images/606044_1_En_3_Chapter/606044_1_En_3_Figaaan_HTML.png)

A code imports make underscore classification from s k learn dot datasets and gaussian N B from s k learn dot naive underscore bayes. It then assigns the values returned by the make classification function to variables x and y and uses the gaussian N B function to fit the x and y values.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_4](https://doi.org/10.1007/978-981-99-4558-0_4)

# 4. Clustering

Teik Toe Teoh^([1](#606044_1_En_4_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_4_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning Outcomes**
> 
> *   Understand the difference between supervised and unsupervised algorithms.
>     
>     
> *   Learn and apply the K-means algorithm for clustering tasks using scikit-learn.
>     
>     
> *   Learn the Elbow method to select a suitable number of clusters.

## 4.1 Introduction to Clustering

Clustering is the task of dividing the population or data points into a number of groups, such that data points in the same groups are more similar to other data points within the group and dissimilar to the data points in other groups. Clustering is a form of unsupervised algorithm. This means that unlike classification or regression, clustering does not require ground truth labeled data. Such algorithms are capable of finding groups that are not explicitly labeled and identify underlying patterns that might appear in the dataset. In Fig. [4.1](#606044_1_En_4_Chapter.xhtml_Fig1), we can see an example of how the data are split into 3 distinct clusters. One of the simplest, yet effective clustering algorithms is the K-means algorithm.![](images/606044_1_En_4_Chapter/606044_1_En_4_Fig1_HTML.png)

An illustration of how the data is split into 3 distinct clusters. Cluster A is a group of stars. Cluster B is a group of triangles. Cluster C is a group of rhombuses. All three clusters are placed in a three-dimensional axis.

Fig. 4.1

Example of clustering [[1](#606044_1_En_4_Chapter.xhtml_CR1)]

## 4.2 K-means

K-means is used for a variety of cases [[1](#606044_1_En_4_Chapter.xhtml_CR1)], such as:

*   Customer profiling

*   Market segmentation

*   Computer vision

*   Geo-statistics

*   Astronomy

The K-means algorithm clusters data by trying to separate samples in n groups of equal variance, minimizing a criterion known as the inertia or within-cluster sum-of-squares. The K-means algorithm aims to choose centroid that minimizes the inertia, or within-cluster sum-of-squares criterion:![$$\displaystyle \begin{aligned} {\sum_{i=0}^{n}\min_{\mu_{j} \in C} (|| x_{i} - \mu_{j} ||)^{2}} \end{aligned}$$](images/606044_1_En_4_Chapter/606044_1_En_4_Chapter_TeX_Equa.png)The process for the K-means algorithm is as follows:

1.  1.

    Ask user how many clusters they would like (e.g., ![$$k=5$$](images/606044_1_En_4_Chapter/606044_1_En_4_Chapter_TeX_IEq1.png) ).

2.  2.

    Randomly guess *k*-cluster center locations.

3.  3.

    Each data point identifies which center it is closest to according to the sum-of-squares criterion. (Thus each center “owns” a set of data points.)

4.  4.

    Reposition the *k*-cluster center locations by minimizing the sum-of-squares criterion. This can be achieved by setting the new locations as the average of all the points in a cluster.

5.  5.

    Repeat steps 3 and 4 until no new data points are added or removed from all clusters, or the pre-defined maximum number of iterations has been reached.

Overtime, the associations to each cluster will stabilize and converge to a stable solution. Figure [4.2](#606044_1_En_4_Chapter.xhtml_Fig2) shows how the cluster associations progress over each iteration.![](images/606044_1_En_4_Chapter/606044_1_En_4_Fig2_HTML.png)

6 steps of clustering. It consists of six scatter plots, each with two clusters. The two clusters are divided by a line in steps 1, 3 and 6.

Fig. 4.2

Step-by-step K-means clustering [[1](#606044_1_En_4_Chapter.xhtml_CR1)]

## 4.3 The Elbow Method

As you can see in the first step of the K-means algorithm, the user has to specify the number of clusters to be used for the algorithm. We can do this by attempting the K-means for various values of K and visually selecting the K-value using the elbow method as shown in Fig. [4.3](#606044_1_En_4_Chapter.xhtml_Fig3). We would like a small sum-of-squares error; however, the sum-of-squares error tends to decrease toward 0 as we increase the value of k. Sum-of-squares will decrease toward 0 with increasing k because when k is equal to the number of data points, each data point is its own cluster, and there will be no error between it and the center of its cluster.![](images/606044_1_En_4_Chapter/606044_1_En_4_Fig3_HTML.png)

A line graph with a line passing through the coordinated, (1, 8000), (2, 3000), (3, 1000), (4, 800), (5, 600), (6, 500), (7, 400), (8, 300), (9, 200), and (10, 100). A label marks the point (3, 1000) as optimal number of clusters. The line illustrates a decreasing trend.

Fig. 4.3

The elbow method [[2](#606044_1_En_4_Chapter.xhtml_CR2)]

The following code example shows the K-means algorithm and the elbow visualization in figure 4.3 using the Iris dataset that can be obtained from [[3](#606044_1_En_4_Chapter.xhtml_CR3)]:

[https://​www.​kaggle.​com/​uciml/​iris](https://www.kaggle.com/uciml/iris)

![](images/606044_1_En_4_Chapter/606044_1_En_4_Figaaa_HTML.png)

A code snippet. It illustrates the K-means algorithm and the elbow visualization using the Iris dataset.

![](images/606044_1_En_4_Chapter/606044_1_En_4_Figaab_HTML.png)

An output text. It reads 150 rows by 5 columns. The column headers are sepal length, sepal width, petal length, petal width, and iris.

![](images/606044_1_En_4_Chapter/606044_1_En_4_Figa_HTML.png)

A line graph with a dual y-axis. It plots distortion score and fit time in seconds versus k. The distortion score has a gradually decreasing trend. The fit time has a fluctuating trend. The elbow line is at K equals 4, for a score of 57.318.

**Exercises**

We will utilize this dataset [[4](#606044_1_En_4_Chapter.xhtml_CR4)]:

[https://​www.​kaggle.​com/​datasets/​harrywang/​wine-dataset-for-clustering](https://www.kaggle.com/datasets/harrywang/wine-dataset-for-clustering)

The wine dataset contains the results of a chemical analysis of wines grown in the same region in Italy but may be derived from different cultivars. The analysis determined the quantities of 13 compounds present in the wine varieties. The information of which variety the wine belongs to has been removed to facilitate an unsupervised classification problem.

In this exercise, try to cluster the data into different clusters of wine types.

Here you can put what you have learned into practice. Try to:

*   Perform clustering on the dataset using clustering techniques covered in this chapter.

*   Select a suitable number of clusters.

![](images/606044_1_En_4_Chapter/606044_1_En_4_Figaac_HTML.png)

A code. It reads import pandas as p d. It further reads d f equals p d read c s v and d f head open and close parenthesis.

![](images/606044_1_En_4_Chapter/606044_1_En_4_Figaad_HTML.png)

An output text. It reads 5 rows by 6 columns. The column headers are flavanoids, non-flavanoid phenols, proanthocyanins, color-intensity, hue, O D 280, and proline.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_5](https://doi.org/10.1007/978-981-99-4558-0_5)

# 5. Time Series

Teik Toe Teoh^([1](#606044_1_En_5_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_5_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning outcomes:**
> 
> *   Understand what is stationarity and how to test for it.
>     
>     
> *   Understand concepts such as level, trend, and seasonality.
>     
>     
> *   Learn to model time series data with simple, double, and triple exponential smoothing.
>     
>     
> *   Understand difference between autoregressive models and moving average models.
>     
>     
> *   Learn about SARIMA models.
>     
>     
> *   Learn about heteroskedasticity and how to predict volatility of time series data.

## 5.1 Introduction to Time Series

A time series is a collection of data points listed in chronological order. Generally, cleaned time series data also ensure that any two consecutive data points have a fixed, defined time interval between them. We perform time series analysis in order to uncover underlying patterns and discover useful insights from the time series data. Time series data analysis is becoming increasingly significant in a variety of industries, including finance, pharmaceuticals, social media, online service providers, research, and many more businesses.

In this chapter, we will cover various forms of time series analysis and demonstrate how to model univariate time series problems.

The dataset we will use will come from the AirPassengers dataset, which can be obtained from this link [[6](#606044_1_En_5_Chapter.xhtml_CR6)]:

[https://​www.​kaggle.​com/​datasets/​rakannimer/​air-passengers](https://www.kaggle.com/datasets/rakannimer/air-passengers)

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaa_HTML.png)

A code snippet that reads import pandas as p d, d f equals p d dot read underscore c s v left parenthesis double quotations airpassengers dot c s v double quotations right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaab_HTML.png)

A command that reads d f dot head left parenthesis right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaac_HTML.png)

A table of months and the number of passengers in each month, from January 1949 to May 1949\. The data is as follows. In January 1949, 112. In February 1949, 118\. In March 1949, 132\. In April 1949, 129\. In May 1949, 121.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaad_HTML.png)

A code snippet is as follows. d f equals d f dot drop left parenthesis left bracket month right bracket, axis equals 1 right parenthesis, d f dot i l o c left bracket colon comma 0 right bracket equals p d dot to underscore numeric, and so on.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaae_HTML.png)

A code snippet is is as follows. D f equals d f dot dropna left parenthesis right parenthesis, d f equals d f dot interpolate left parenthesis right parenthesis, column underscore name equals d f dot columns left bracket 0 right bracket.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaf_HTML.png)

A Python code that splits a data frame d f into training and test sets. It calculates 80% of rows as train underscore row, selects the first train row rows as train, and the rest as test. It creates pred as a copy of the test.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaag_HTML.png)

A code snippet is as follows. Train dot plot left parenthesis, right parenthesis, test dot plot left parenthesis, right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figa_HTML.png)

2 line graphs plot the number of passengers. Top, it has more recurring peaks than the bottom one. For the top graph, the estimated data are as follows. (5, 150), (30, 200), (90, 425), and (100, 475). For the bottom graph, the estimated data are as follows. (115, 505), (127, 570), and (138, 625).

## 5.2 Stationarity

There are various types of time series trends as shown in Fig. [5.1](#606044_1_En_5_Chapter.xhtml_Fig1). One particular time series to take note of are stationary time series. A time series is only considered stationary when its mean, variance, and autocovariance do not change across time.![](images/606044_1_En_5_Chapter/606044_1_En_5_Fig1_HTML.png)

A line graph titled Types of Trend plots the quantity versus time period curves for stationary, linear, quadratic, and logarithmic series. The curve for quadratic series depicts the greatest incline, followed by logarithmic and linear.

Fig. 5.1

Types of trends [[5](#606044_1_En_5_Chapter.xhtml_CR5)]

If the time series is not stationary, you will need to use a model that captures trend and/or seasonality.

After developing the model, you can remove the trend and seasonality component away from the time series and then the label the residuals as stationary. If the residuals left are still not stationary, then the model used is not suitable or the time series cannot be accurately predicted.

We can test for stationarity using the Dickey–Fuller test if ![$${&gt;}0.05 =&gt;$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq1.png)  non stationary => needs to use trend and seasonality.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaah_HTML.png)

A code snippet to calculate the stationarity using the Dicky Fuller test and print the result. The code reads from statsmodels dot t s a dot stattools import adfuller. Dicky equals adfuller left parenthesis d f right parenthesis, print within parenthesis dicky left bracket 1 right bracket.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaai_HTML.png)

A value reads, 0.9918802434376408.

In this case, the data have a p-value ![$${&gt;}0.05$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq2.png) , and hence, it is not stationary.

## 5.3 Level, Trend, and Seasonality

Level: The average value of the series.

Trend: The increasing or decreasing value in the series.

Seasonality: The repeating short-term cycle in the series.

Noise: The random variation in the series.

Both trends and seasonality can be additive or multiplicative as shown in Fig. [5.2](#606044_1_En_5_Chapter.xhtml_Fig2).![](images/606044_1_En_5_Chapter/606044_1_En_5_Fig2_HTML.png)

4 line graphs of the additive and multiplicative trends versus additive and multiplicative seasonality. The additive trend graphs have a straight line with a positive slope that overlaps with an ascending sine wave. The multiplicative trend graphs have an ascending curved line with a sine wave.

Fig. 5.2

Types of trends [[5](#606044_1_En_5_Chapter.xhtml_CR5)]

We can decompose a time series into its various components as follows using an additive model.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaj_HTML.png)

A snippet of code from a model for decomposing a time series into its components reads as follows. From stats models dot t s a dot seasonal import seasonal underscore arrow decompose import mat plot lib dot p y plot as p l t.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaak_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figb_HTML.png)

4 time series graphs of the original, trend, seasonal, and residual. Values are estimated. Original and trend are increasing curves. Seasonal is a sinusoidal pattern that oscillates about y = 0, with amplitude 50. The residual is a scatterplot that has plots distributed along a horizontal path.

We can recompose the time series back by adding the various components together in an additive model.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaal_HTML.png)

A code snippet reads as follows. Series equals trend plus seasonal plus residual, p l t dot plot left parenthesis series comma linewidth equals 5 right parenthesis, p l t dot plot left parenthesis train right parenthesis, p l t dot show left parenthesis right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaam_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figc_HTML.png)

A line graph plots multiple unequal ascending peaks. The estimated data are as follows. (0, 110), (10, 100), (30, 210), (55, 300), (80, 375), (90, 425), and (100, 350).

Similarly, we can also decompose a time series using a multiplicative model.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaan_HTML.png)

A Python code that performs the decomposition of a time series into its components trend, seasonal, and residual. It plots the data using the multiplicative model.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaao_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figd_HTML.png)

4 time series graphs of the original, trend, seasonal, and residual. Values are estimated. Original and trend are increasing curves. Seasonal is a sinusoidal pattern that oscillates about y = 1, with 0.2 amplitude. The residual is a scatterplot that has plots distributed along a horizontal path.

And recompose it back by multiplying the elements.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaap_HTML.png)

A code snippet reads as follows. Series equals trend times seasonal times residual, p l t dot plot left parenthesis series comma linewidth equals 5 right parenthesis, p l t dot plot left parenthesis train right parenthesis, p l t dot show left parenthesis train right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaq_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Fige_HTML.png)

A line graph plots a curve with multiple peaks in ascending fashion. The estimated data are as follows. (5, 150), (20, 105), (30, 200), (40, 175), (60, 200), (80, 375), and (100, 300).

## 5.4 Exponential Smoothing

### 5.4.1 Simple Exponential Smoothing

Simple exponential smoothing forecasts future values based on a weighted average of previous values [[1](#606044_1_En_5_Chapter.xhtml_CR1)]. It is suitable for time series that have no trends and no seasonality.

The model only contains a level component.![$$\displaystyle \begin{aligned} {\hat{y}_{t} = \alpha\cdot y_{t-1} + (1 - \alpha)\cdot\hat{y}_{t-1}} \end{aligned}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_Equa.png)

The current level is equivalent to a mixture of the previous level and the currently observed value at time *t*. Alpha is the weight placed on the current observation and is called a smoothing constant.

When Alpha is equal to 1, the predicted value is only dependent on the most recent observed value.

When Alpha is equal to 0, the predicted value is only dependent on the past value where l0 = x0\.

Using simple exponential smoothing, let us forecast the entire test period.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaar_HTML.png)

A set of Python code that imports simple exp smoothing, holt, and exponential smoothing. Imports numpy as n p. Imports mean squared error from s k learn. metrics. The model uses simple exp smoothing with 0.6 smoothing for train. Calculates R M S E between E S forecasts and test.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaas_HTML.png)

A value reads 79.71276692933388.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaat_HTML.png)

A code snippet reads as follows. P l t dot plot within parenthesis train, p l t dot plot within parenthesis test, p l t dot plot within parenthesis pred left bracket single quotation E S single quotation right bracket, p l t dot show left parenthesis right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaau_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figf_HTML.png)

A line graph plots the simple exponential smoothing curve for a series without any trend or seasonality. The graph plots an ascending curve with multiple peaks of varying magnitudes. The estimated data are as follows. (10, 100), (40, 250), (60, 200), (80, 180), (100, 310), (120, 340).

### 5.4.2 Double Exponential Smoothing (Holt’s Exponential Smoothing)

Double exponential smoothing forecasts future values based on the level and a trend [[1](#606044_1_En_5_Chapter.xhtml_CR1)]. It is suitable for time series that have only trends and no seasonality.

The model only contains a level component and a trend component. A trend can be either additive or multiplicative, and the following shows the formulas for an additive model.![$$\displaystyle \begin{aligned} \begin{aligned} \ell_{t} = \alpha y_{t} + (1 - \alpha) (\ell_{t-1} + b_{t-1})\\ b_{t} = \beta (\ell_{t} - \ell_{t-1}) + (1 - \beta) (b_{t-1})\\ \hat{y}_{t+1} = \ell_{t} + b_{t}\\ \end{aligned} \end{aligned} $$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_Equb.png)

The trend is equivalent to a mixture of the previous trend value and the change in the level at time *t*. Beta is the weight placed on the change in the level and is another smoothing constant.

Note that the equation for level has been adapted to include the trend forecast at ![$$t{-}1$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq3.png) .

When Beta is equal to 1, the predicted value is only dependent on the most recent difference in level values.

When Beta is equal to 0, the predicted value is only dependent on the past trends.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaav_HTML.png)

A code snippet of Holt's linear exponential smoothing model used for time series forecasting. It uses an additive model and a multiplicative model on the first dataset. Forecasts are made for test data length, and MS error compares Holt's forecasts to actual test values.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaw_HTML.png)

A value reads, 70.67897411947663.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaax_HTML.png)

A Python code for displaying training and test data along with Holt's linear exponential smoothing forecast. Training data is depicted as train, test data as Test, and Holt's forecast as Holt. The legend is positioned optimally, and the plot visualizes the forecast comparison.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaay_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figg_HTML.png)

A line graph plots the double exponential smoothing curves for the train, test, and Holt components. The train curve is in the form of multiple ascending crusts and is followed by the test curve. The Holt curve is a straight ascending line on the test curve.

### 5.4.3 Triple Exponential Smoothing (Holt–Winters Exponential Smoothing)

Triple exponential smoothing forecasts future values based on the level, a trend, and seasonality [[1](#606044_1_En_5_Chapter.xhtml_CR1)]. It is suitable for time series that have trends and seasonality.

The model only contains a level component, a trend component, and a seasonality component. Seasonality can be either additive or multiplicative, and the following shows the formulas for an additive model.![$$\displaystyle \begin{aligned} \begin{aligned} \ell_{t} = \alpha (y_{t} - s_{t-p}) + (1-\alpha)(\ell_{t-1} + b_{t-1})\\ b_{t} = \beta (\ell_{t} - \ell_{t-1}) + (1 - \beta) (b_{t-1})\\ s_{t} = \gamma (y_{t} - \ell_{t}) + (1- \gamma)s_{t-p}\\ \hat{y}_{t+m} = \ell_{t} + mb_{t} + s_{t-p+1+(m-1)modp}\\ \end{aligned} \end{aligned} $$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_Equc.png)

The seasonality is equivalent to a mixture of the previous seasonality value and the difference between the current level and observation values at time t. Gamma is the weight placed on the change in the seasonality and is another smoothing constant. p is the seasonality period.

When Gamma is equal to 1, the predicted value is only dependent on the most recent difference between the current observation and level values.

When Gamma is equal to 0, the predicted value is only dependent on the past seasonality.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaz_HTML.png)

A Python model fitted to training data with additive trend and multiplicative seasonal components. Holt-Winters forecast is generated for the test data length. The non-empty forecast values are used to calculate R M S E between the Holt-Winters forecast and actual values.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaaa_HTML.png)

A value of 26.803585376637876.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaab_HTML.png)

A Python code for the training and test data plotted along with the Holt-Winters forecast. The plot is displayed for visualization.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaac_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figh_HTML.png)

A line graph plots curves with multiple peaks that are in ascending trend. The curves represent 3 different parameters.

## 5.5 Moving Average Smoothing

Moving average smoothing is a simple and effective time series forecasting technique that may be used in feature engineering or prediction [[2](#606044_1_En_5_Chapter.xhtml_CR2)].

It aims to eliminate noise and better reveal the signal of underlying causal processes by reducing fine-grained variance between time steps in time series. This is done by calculating a new series comprised of the average of raw observations within a sliding window from the original time series. Thus, the moving average requires the window size to be specified.

The term “moving average” refers to how the window of values indicated by the window size is moving along the time series to determine the values in the new series. Simple moving average, weighted moving average, and exponential moving average are some of the most commonly used moving average smoothing techniques used in time series forecasting.

Simple Moving Average: ![$$SMA_{t} = \frac {X_{1} + X_{2} + .... + X_{n}}{n}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq4.png) 

Weighted Moving Average: ![$$WMA_{t} = (W_{1}X_{1} + W_{2}X_{2} + .... + W_{n}X_{n})$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq5.png) 

Exponential Moving Average: ![$$EMA_{t} = EMA_{t-1} + \alpha (X_{t} - EMA_{t-1})$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq6.png) 

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaad_HTML.png)

A Python code computes a simple moving average using a rolling window of 12 data points. The root mean squared error (R M S E) is calculated between the S M A forecast and the actual test values.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaae_HTML.png)

A value of 71.81844893395912.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaaf_HTML.png)

A Python code plots the training and test data along with S M A. The plot is displayed for visualization.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaag_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figi_HTML.png)

A line graph plots 2 ascending curves with multiple peaks, and a line for 3 different values. The curves have multiple peaks of different amplitudes.

## 5.6 Autoregression

Autoregression means regression on self as we use data from the same input variable at earlier time steps [[3](#606044_1_En_5_Chapter.xhtml_CR3)].

Regression models, such as linear regression, predict an output value from a linear combination of input values.

![$$y = b_{0} + b_{1} * X_{1}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq7.png)

where *y* is the prediction, ![$$b_{0}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq8.png)  and  ![$$b_{1}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq9.png)  are coefficients learned from the training data, and *X* is an input value.

This approach may be applied to time series in which the input variables are taken as observations at past time steps, which are called lag variables. This is called autoregression.

For example, we may estimate the value at time step t using the observations from the previous two time steps ( ![$$t{-}1$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq10.png) and ![$$t{-}2$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq11.png) ).

![$$X_{t} = b_{0} + b_{1}*X_{t-1} + b_{2}*X_{t-2}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq12.png)

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaah_HTML.png)

A Python code model uses the AutoReg model with a lag of 12 on training data. The predictions are made for the test period. The test and predicted values are plotted. The root mean squared error (R M S E) is calculated and printed.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figj_HTML.png)

A line graph plots 2 overlapping curves with multiple peaks of varying magnitudes, representing 2 different sets of values.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaai_HTML.png)

The value of the test R M S E is 43.255.

## 5.7 Moving Average Process

The moving average model here refers to a moving average process, which is different from moving average smoothing. A moving average model is used to anticipate future values, whereas moving average smoothing is used to estimate previous value trend cycles [[4](#606044_1_En_5_Chapter.xhtml_CR4)]. The moving average model uses errors of previous forecasts to estimate future errors.

![$$y_{t} = c + \varepsilon _{t} + \theta _{1}\varepsilon _{t-1} + \theta _{2}\varepsilon _{t-2} + ... + \theta _{q}\varepsilon _{t-q}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq13.png)

where ![$$\varepsilon _{t}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq14.png)  is assumed to be white noise.

A moving average model of order q is called a MA(q) model. As you can see from the formula above, each value of ![$$y_{t}$$](images/606044_1_En_5_Chapter/606044_1_En_5_Chapter_TeX_IEq15.png)  can be viewed as a weighted moving average of the past few forecast errors.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaaj_HTML.png)

A Python code uses the A R I M A model, order 12, 0, and 12 examples using the first dataset column. The fitted A R M A forecast is generated, and the R M S E is computed between the A R M A forecast and the actual values in the dataset.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaak_HTML.png)

A value of 69.89049777416116.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaal_HTML.png)

A Python code reads as follows. P l t dot plot within parenthesis train, p l t dot plot within parenthesis test, p l t dot plot within parenthesis pred left bracket single quotation A R M A single quotation, right bracket, and p l t dot show left parenthesis and right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaam_HTML.png)![](images/606044_1_En_5_Chapter/606044_1_En_5_Figk_HTML.png)

A line graph plots 3 curves from 3 sets of the A R M A model data. The curves have multiple peaks of different amplitudes.

## 5.8 SARIMA

SARIMA is short for seasonal autoregressive integrated moving average model. This model extends the ARIMA algorithm by adding a seasonality component. Thus, SARIMA combines seasonality, autoregression, differencing, and moving average process and has many parameters to tune.

An ARIMA model is characterized by 3 terms: p, d, q,

where

p is the order of the AR term,

q is the order of the MA term,

and d is the number of differencing required to make the time series stationary.

Seasonal Elements

There are four seasonal elements that are not part of ARIMA that must be configured; they are:

P: Seasonal autoregressive order.

D: Seasonal difference order.

Q: Seasonal moving average order.

m: The number of time steps for a single seasonal period.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaan_HTML.png)

A Python code makes use of the S A R I M A X model imported from the Stats Model Library. Order (p, d, q) is set to (2, 2, 2), and seasonal order (P, D, Q, s) is set to (1, 1, 1, 12). The model fitted to the first column of the training data.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaao_HTML.png)

A value of 25.61952170892105.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaap_HTML.png)

A Python code reads as follows. P l t dot plot within parenthesis train, p l t dot plot within parenthesis test, p l t dot plot within parenthesis pred left bracket single quotation S A R I M A single quotation, right bracket, p l t dot show left parenthesis right parenthesis.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figl_HTML.png)

A line graph plots 3 sets of values generated as a result of the S A R I M A model code. The curves have multiple peaks of different amplitudes.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaar_HTML.png)

A Python code performs the Dickey-Fuller test on residuals. The test results are obtained with the p-value printed. If the p-value is greater than 0.05, the data is non-stationary, requiring a non-stationary model.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaas_HTML.png)

The p-value is equal to 0.000004.

## 5.9 ARCH/GARCH

Heteroskedasticity refers to a situation where the standard deviations of the residuals in a regression model are non-constant over different values of an independent variable or time periods.

Autoregressive conditional heteroskedasticity (ARCH) is a statistical model used to analyze volatility in time series in order to forecast future volatility.

GARCH is appropriate for time series data where the variance of the error term is serially autocorrelated following an autoregressive moving average process.

The innovation is the difference between the observed value of a variable at time t and the optimal forecast of that value based on information available prior to time *t*.

p: The number of lag variances.

q: The number of lag residual errors.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaat_HTML.png)

A Python code imports the arch model from the arch library and displays the results summary.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaau_HTML.png)

The generated output from an optimization process for an econometric model. The process is repeated to refine the parameters to minimize the negative log-likelihood. The optimization terminates successfully after 30 iterations.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaav_HTML.png)

A Python code applies the G A R C H model to the dataset using p =1 and q =1 for A R and M A orders. The model is fitted, and a summary of the results is generated.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaaw_HTML.png)

The output is generated by the G A R C H model code. The process is repeated to minimize the negative log-likelihood, and the process terminates after 23 iterations.

**Exercises**

We will utilize this dataset [[7](#606044_1_En_5_Chapter.xhtml_CR7)]:

[https://​www.​kaggle.​com/​datasets/​bhaveshsonagra/​monthly-milk-production](https://www.kaggle.com/datasets/bhaveshsonagra/monthly-milk-production)

The time series dataset measures pounds of milk produced per cow as its unit per month from January 1962 to December 1975.

In this exercise, try to forecast the production of milk using time series techniques.

Here you can put what you have learned into practice. Try to:

*   Test for stationarity.

*   Experiment with moving average smoothing.

*   Create, test, and tune the performance of various time series forecasting techniques covered in this chapter.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaax_HTML.png)

A Python code uses pandas imported as p d to read a C S V file named monthly dash milk dash production dash pounds dot c s v. The head left and right parentheses function is applied to display the initial records of the data frame.

![](images/606044_1_En_5_Chapter/606044_1_En_5_Figaaay_HTML.png)

The generated output for monthly milk production is in pounds per cow. The values are as follows. 1962 Jan, 589.0\. 1962 Feb, 561.0\. 1962 Mar, 640.0\. 1962 Apr, 656.0\. 1962 May, 727.0.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_6](https://doi.org/10.1007/978-981-99-4558-0_6)

# 6. Convolutional Neural Networks

Teik Toe Teoh^([1](#606044_1_En_6_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_6_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning outcomes:**
> 
> *   Understand how convolution, pooling, and flattening operations are performed.
>     
>     
> *   Perform an image classification task using convolutional neural networks.
>     
>     
> *   Familiarize with notable convolutional neural network (CNN) architectures.
>     
>     
> *   Understand transfer learning and finetuning.
>     
>     
> *   Perform an image classification task through finetuning a convolutional neural network previously trained on a separate task.
>     
>     
> *   Exposure to various applications of convolutional neural networks.

A fully connected neural network consists of a series of fully connected layers that connect every neuron in one layer to every neuron in the other layers. The main problem with fully connected neural networks is that the number of weights required is very large for certain types of data. For example, an image of ![$$224\times 224\times 3$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq1.png)  would require 150528 weights in just the first hidden layer and will grow quickly for even bigger images. You can imagine how computationally intensive things would become once the images reach dimensions as large as 8K resolution images ( ![$$7680\times 4320$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq2.png) ), and training such a network would require a lot of time and resources.

However for image data, repeating patterns can occur in different places. Hence, we can train many smaller detectors, capable of sliding across an image, to take advantage of the repeating patterns as shown in Fig. [6.1](#606044_1_En_6_Chapter.xhtml_Fig1). This would reduce the number of weights required to be trained.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig1_HTML.png)

An illustration of the sliding window detectors. The beaks of the two birds are highlighted and compressed to the same parameters. The upper left beak and the middle-break detector.

Fig. 6.1

Illustration of sliding window detectors [[4](#606044_1_En_6_Chapter.xhtml_CR4)]

A convolutional neural network is a neural network with some convolution layers (and some other layers). A convolution layer has a number of filters that do the convolution operation. Figure [6.2](#606044_1_En_6_Chapter.xhtml_Fig2) shows how the input image is processed with a convolution filter to produce the output feature maps.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig2_HTML.png)

An illustration. It represents the convolution operation. A grid indicating the inputs connects to the filter grid, which ends with an output.

Fig. 6.2

Illustration of convolution operation [[4](#606044_1_En_6_Chapter.xhtml_CR4)]

## 6.1 The Convolution Operation

The convolution operation as shown in Fig. [6.3](#606044_1_En_6_Chapter.xhtml_Fig3) is very similar to image processing filters such as the Sobel filter and Gaussian filter. The kernel slides across an image and multiplies the weights with each aligned pixel, element-wise across the filter. Afterward, the bias value is added to the output.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig3_HTML.png)

An illustration. It shows the convolution operation for a single channel. A grid representing the input data connects to the kernel grid, which is then convoluted.

Fig. 6.3

Illustration of convolution operation for single channel [[6](#606044_1_En_6_Chapter.xhtml_CR6)]

There are three hyperparameters deciding the spatial of the output feature map:

*   Stride (S) is the step each time we slide the filter. When the stride is 1, then we move the filters one pixel at a time. When the stride is 2 (or uncommonly 3 or more, though this is rare in practice), then the filters jump 2 pixels at a time as we slide them around. This will produce smaller output volumes spatially.

*   Padding (P): The inputs will be padded with a border of size according to the value specified. Most commonly, zero-padding is used to pad these locations. In neural network frameworks (Caffe, TensorFlow, Pytorch, MXNet), the size of this zero-padding is a hyperparameter. The size of zero-padding can also be used to control the spatial size of the output volumes.

*   Depth (D): The depth of the output volume is a hyperparameter too, and it corresponds to the number of filters we use for a convolution layer.

Given W as the width of input, and F is the width of the filter, with P and S as padding, the output width will be: ![$$(\mbox{W} + 2\mbox{P}{-}\mbox{F})/\mbox{S}+1$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq3.png)  Generally, set  ![$$\mbox{P}=(\mbox{F}-1)/2$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq4.png)  when the stride is S=1 ensures that the input volume and output volume will have the same size spatially.

For an input of ![$$7\times 7\times 3$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq5.png)  and an output depth of 2, we will have 6 kernels as shown below. 3 for the first depth output and another 3 for the second depth output. The outputs of each filter are summed up to generate the output feature map.

In the example shown in Fig. [6.4](#606044_1_En_6_Chapter.xhtml_Fig4), the output from each Kernel of Filter W1 is as follows:

*   Output of Kernel ![$$1 = 1$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq6.png) ![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig4_HTML.png)

    An illustration. It describes an example of convolutional operation for multiple channels. The input volume is filtered and then ends with an output volume.

    Fig. 6.4

    Example of convolution operation for multiple channels [[10](#606044_1_En_6_Chapter.xhtml_CR10)]

*   Output of Kernel ![$$2 = {-}2$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq7.png)

*   Output of Kernel ![$$3 = 2$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq8.png)

*   Output of Filter W1 = Output of Kernel 1 + Output of Kernel 2 + Output of Kernel 3 + bias ![$$= 1 {-} 2 + 2 + 0 = 1$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq9.png)

## 6.2 Pooling

Nowadays, a CNN always exploits extensive weight-sharing to reduce the degrees of the freedom of models. A pooling layer helps reduce computation time and gradually build up spatial and configuration invariance. For image understanding, pooling layer helps extract more semantic meaning. The max pooling layer simply returns the maximum value over the values that the kernel operation is applied on. The example below in Fig. [6.5](#606044_1_En_6_Chapter.xhtml_Fig5) illustrates the outputs of a max pooling and average pooling operation, respectively, given a kernel of size 2 and stride 2\.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig5_HTML.png)

An example of max pooling and average pooling. A four-part grid is divided into max pooling and average pooling sections.

Fig. 6.5

Example of max pooling and average pooling [[6](#606044_1_En_6_Chapter.xhtml_CR6)]

## 6.3 Flattening

Adding a fully connected layer is a (usually) cheap way of learning non-linear combinations of the high-level features as represented by the output of the convolution layer. The fully connected layer is learning a possibly non-linear function in that space.

As shown in Fig. [6.6](#606044_1_En_6_Chapter.xhtml_Fig6), flattening the image into a column vector allows us to convert our input image into a suitable form for our multi-level perceptron. The flattened output is fed to a feed-forward neural network and backpropagation applied to every iteration of training. Over a series of epochs, the model is able to distinguish between dominating and certain low-level features in images and classify them using the Softmax classification technique.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig6_HTML.png)

An illustration. It demonstrates the flattening of classification. Begin with 32 multiplication 32 multiplication 1 size input volume, then Re L U activation, output volume, and output nodes.

Fig. 6.6

Example of CNN using flattening for classification [[1](#606044_1_En_6_Chapter.xhtml_CR1)]

## 6.4 Building a CNN

We will build a small CNN using convolution layers, max pooling layers, and dropout layers in order to predict the type of fruit in a picture.

The dataset we will use is the fruits 360 dataset. You can obtain the dataset from this link [[5](#606044_1_En_6_Chapter.xhtml_CR5)]:

[https://​www.​kaggle.​com/​moltean/​fruits](https://www.kaggle.com/moltean/fruits)

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaaa_HTML.png)

A snippet of code. It illustrates code in 13 rows. It demonstrates fine tuning. The labels read import.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaab_HTML.png)

A snippet of code. It demonstrates fine tuning. Labels read train root equals pathlib path and test root equals pathlib path.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaac_HTML.png)

A code. It reads batch size equals 10.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaad_HTML.png)

A snippet of code. It demonstrates fine tuning. Labels read from sk image import i o and print image shape.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaae_HTML.png)

A code. It reads mat plot lib image axes image at 0 x 1543232 f 070. Thye upper part illustrates 3 numbers. They are 100, 100, and 3.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figa_HTML.png)

A photograph of a fruit. It is bordered with scales.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaaf_HTML.png)

A snippet of code. It dreads generator equals image data generator, train data equals generator flow from directory, and test data equals generator flow from directory.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaag_HTML.png)

A text. It reads found 67692 images belonging to 131 classes and found 22688 images belonging to 131 classes.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaah_HTML.png)

A snippet of code. It reads num class equals len.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaai_HTML.png)

A text. It reads 131.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaaj_HTML.png)

A snippet of a code. It starts with model equals sequential. It illustrates codes in 18 rows labeled model add.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaak_HTML.png)

A code snippet. It reads model compile and model fit.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaal_HTML.png)

A code snippet. It illustrates epoch 1 by 2 and epoch 2 by 2\. The lower part reads tensor flow python keras call backs history.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaam_HTML.png)

A code snippet. It reads score equals model evaluate train data print score and score equals model evaluate test data print score.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaan_HTML.png)

A code snippet. It reads 6770 by 6770 105 seconds and 2269 by 2269 34 seconds. More labels illustrate the loss and accuracy.

## 6.5 CNN Architectures

There are various network architectures being used for image classification tasks. VGG16, Inception Net (GoogLeNet), and ResNet are some of the more notable ones as shown in Fig. [6.7](#606044_1_En_6_Chapter.xhtml_Fig7).![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig7_HTML.png)

3 architectures. They are titled V G G, Google Net, and Res Net.

Fig. 6.7

VGG, Inception V3, and ResNet architectures [[3](#606044_1_En_6_Chapter.xhtml_CR3), [7](#606044_1_En_6_Chapter.xhtml_CR7), [8](#606044_1_En_6_Chapter.xhtml_CR8)]

### 6.5.1 VGG16

The VGG16 architecture garnered a lot of attention in 2014\. It makes the improvement over its predecessor, AlexNet, through replacing large kernel-sized filters (11 and 5 in the first and second convolution layers, respectively) with multiple ![$$3\times 3$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq10.png)  kernel-sized filters stacked together.

### 6.5.2 InceptionNet

Before the dense layers (which are placed at the end of the network), each time we add a new layer we face two main decisions:

1.  (1)

    Deciding whether we want to go with a pooling or convolution operation

2.  (2)

    Deciding the size and number of filters to be passed through the output of the previous layer

Google researchers developed the inception module shown in Fig. [6.8](#606044_1_En_6_Chapter.xhtml_Fig8) that allows us to apply different options all together in one single layer.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig8_HTML.png)

An illustration of the inception module. The previous layer is linked to the 1 multiplication 1 convolutions and 3 multiplication 3 max pooling. It is followed by the 3 multiplication 3 convolutions and filter concatenation.

Fig. 6.8

Illustration of inception module [[8](#606044_1_En_6_Chapter.xhtml_CR8)]

The main idea of the inception module is that of running multiple operations (pooling, convolution) with multiple filter sizes ( ![$$3\times 3, 5\times 5$$](images/606044_1_En_6_Chapter/606044_1_En_6_Chapter_TeX_IEq11.png) …) in parallel so that we do not have to face any trade-off.

### 6.5.3 ResNet

Researchers thought that increasing more layers would improve the accuracy of the models. But there are two problems associated with it:

1.  (1)

    Vanishing gradient problem—Somewhat solved with regularization like batch normalization, etc. Gradients become increasingly smaller as the network becomes deeper, making it harder to train deep networks.

2.  (2)

    The authors observed that adding more layers did not improve the accuracy. Also, it is not overfitting also as the training error is also increasing.

Thus, they developed the residual connection as shown in Fig. [6.9](#606044_1_En_6_Chapter.xhtml_Fig9). The basic intuition of the residual connections is that, at each convolution layer, the network learns some features about the data F(x) and passes the remaining errors further into the network. So we can say the output error of the convolution layer is H(x) = F(x) -x.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig9_HTML.png)

An illustration of the residual connections. The input data is sent to the weight layer. It then undergoes relu and ends with an output.

Fig. 6.9

Illustration of residual connections [[3](#606044_1_En_6_Chapter.xhtml_CR3)]

This solution also helped to alleviate the vanishing gradient problem as gradients can flow through the residual connections.

## 6.6 Finetuning

Neural networks are usually initialized with random weights. These weights will converge to some values after training for a series of epochs, to allow us to properly classify our input images. However, instead of a random initialization, we can initialize those weights to values that are already good to classify a different dataset.

Transfer learning is the process of training a network that already performs well on one task, to perform a different task. Finetuning is an example of transfer learning, where we use another network trained on a much larger dataset to initialize and simply train it for classification. In finetuning, we can keep the weights of earlier layers as it has been observed that the early layers contain more generic features, edges, and color blobs and are more common to many visual tasks. Thus we can just finetune the later layers that are more specific to the details of the class.

Through transfer learning, we would not require a dataset as big compared to having to train a network from scratch. We can reduce the required number of images from hundreds of thousands or even millions of images down to just a few thousands. Training time is also sped up during the retraining process as it is much easier due to the initialization.

In the exercise below, we will finetune a ResNet50, pretrained on imagenet (more than 14 million images, consisting of 1000 classes) for the same fruit classification task. In order to speed up the training process, we will freeze ResNet and simply train the last linear layer.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaao_HTML.png)

A code snippet. The highlighted components read tensor flow keras applications resnet, tensorflow keras layers, tensorflow keras models, softmax, and accuracy.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaap_HTML.png)

A snippet of code. It reads model summary. It ends with an open and a closed parenthesis.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaaq_HTML.png)

A table. Column headers read layer, output shape, and param. The lower part reads total params 23856131, trainable params 268419, and non trainable params 23587712.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaar_HTML.png)

A snippet of code. It reads model fit train data epoch equals 1.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaas_HTML.png)

A snippet of code. It reads 6770 by 9770, 388 seconds, loss 0.1312, accuracy 0.9728\. The lower part reads tensorflow python keras callbacks history at 0 x 15420 d 63490.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaat_HTML.png)

A snippet of code. It reads model evaluate train data and model evaluate test data. Highlighted region reads print.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaau_HTML.png)

A code snippet. It illustrates information in 2 rows. Row 1 illustrates loss 0.0214 and accuracy 0.9927\. Row 2 illustrates loss 0.3093 and accuracy 0.9347.

## 6.7 Other Tasks That Use CNNs

CNNs are used in many other tasks apart from image classification.

### 6.7.1 Object Detection

Classification tasks only tell us what is in the image and not where the object is. Object detection is the task of localizing objects within an image. CNNs, such as ResNets, are usually used as the feature extractor for object detection networks. An example of an object detection task is shown in Fig. [6.10](#606044_1_En_6_Chapter.xhtml_Fig10).![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig10_HTML.jpg)

A photograph. It presents a dog, a truck, and a bicycle. They are highlighted and represent the object detection task.

Fig. 6.10

Example of object detection task

### 6.7.2 Semantic Segmentation

Using fully convolutional nets, we can generate output maps that tell us which pixel belongs to which classes. This task, as shown in Fig. [6.11](#606044_1_En_6_Chapter.xhtml_Fig11), is called semantic segmentation.![](images/606044_1_En_6_Chapter/606044_1_En_6_Fig11_HTML.jpg)

2 illustrations. 1\. A photograph of 2 cows. 2\. An illustration representing the semantic segmentation task. It labels the photograph into trees, cow, grass, and sky.

Fig. 6.11

Example of semantic segmentation task [[9](#606044_1_En_6_Chapter.xhtml_CR9)]

**Exercises**

We will utilize this dataset [[2](#606044_1_En_6_Chapter.xhtml_CR2)]:

[https://​www.​kaggle.​com/​datasets/​gauravduttakiit/​ants-bees](https://www.kaggle.com/datasets/gauravduttakiit/ants-bees)

This dataset consists of Hymenoptera species, namely ants and bees.

In this exercise, try to develop a convolutional neural network to classify between the two species.

Here you can put what you have learned into practice. Try to:

*   Prepare and load the data using ImageDataGenerator in keras.

*   Build your own convolutional neural network and train it from scratch.

*   Finetune a pretrained CNN for this task.

*   Improve the performance of the networks by trying out different parameters such as learning rate.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figaav_HTML.png)

A code snippet. Highlighted regions read mat plot lib p y plot, O S, c v 2, Hymenoptera data train ants, ants, Hymenoptera data train bees, and bees.

![](images/606044_1_En_6_Chapter/606044_1_En_6_Figb_HTML.png)

2 illustrations. They represent photographs of ants and bees. The photographs are marked with scales on the outer sides.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_7](https://doi.org/10.1007/978-981-99-4558-0_7)

# 7. Text Mining

Teik Toe Teoh^([1](#606044_1_En_7_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_7_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning outcomes:**
> 
> *   Represent text data in structured and easy-to-consume formats for machine learning and text mining.
>     
>     
> *   Perform sentence classification tasks on text data.
>     
>     
> *   Identify important keywords for sentence classification.

Text mining combines both machine learning and natural language processing (NLP) to draw meaning from unstructured text documents. Text mining the driving force behind how a business analyst turns 50,000 hotel guest reviews into specific recommendations, how a workforce analyst improves productivity and reduces employee turnover, and how companies are automating processes using chatbots.

A very popular and current strategy in this field is vectorized term frequency and inverse document frequency (TF-IDF) representation. In fact, Google search engine also uses this technique when a word is searched. It is based on unsupervised learning technique. TF-IDF converts your document text into a bag of words and then assigns a weighted term to each word. In this chapter, we will discuss how to use text mining techniques to get meaningful results for text classification.

## 7.1 Preparing the Data

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaa_HTML.png)

A screenshot has a snippet of a 3-line code. It includes the functions of import pandas as p d and d f = p d dot read underscore j son, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaab_HTML.png)

A screenshot has a snippet of a 1-line code. It has the function of d f dot d types.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaac_HTML.png)

A screenshot has a snippet of a 7-line code. It includes functions of short underscore description, headline, date, link, d type, and object, among others, in 2 columns.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaad_HTML.png)

A screenshot has a snippet of a 2-line code. It includes functions of hashtag number of rows datapoints within parentheses and len d f within parentheses.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaae_HTML.png)

A screenshot has a snippet of the number 124989.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaf_HTML.png)

A screenshot has a snippet of a 2-line code. It includes functions of hashtag take sample of 3 to view the data and d f dot sample 3 within parentheses.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaag_HTML.png)

A screenshot has a snippet of several lines of code. It includes functions of short underscore description, headline, date, link, authors, and category with their respective examples assigned with various numbers.

Looking at the range of dates, articles are between July 2014 and July 2018.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaah_HTML.png)

A screenshot has a snippet of a 1-line code. It includes functions of d f dot date dot h i s t, f i g size, and color, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaai_HTML.png)

A screenshot has a snippet of a 2-line code. It includes functions of mat plot l i b dot axes, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figa_HTML.png)

An area graph of values from 0 to 14000 versus various months of the year from 2014 to 2018\. It plots a color gradient area with a decreasing trend.

Before we begin, we need to analyze the distribution of our labels. Looking at the data, there are a total of 31 categories.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaj_HTML.png)

A screenshot has a snippet of a 1-line code. It includes functions of len, set, d f, and values, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaak_HTML.png)

A screenshot has a snippet of the number 31.

Most of the articles are related to politics. Education-related articles have the lowest volume.![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaal_HTML.png)

A screenshot has a snippet of a 7-line code. It includes functions of import mat plot l i b, import numpy as n p, c map, r g b a, and d f, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaam_HTML.png)

A screenshot has a snippet of a 2-line code. It includes functions of mat plot l i b dot axes, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figb_HTML.png)

A bar graph of values from 0 to 30000 versus 31 categories of articles. Politics has the highest value, while education has the lowest value.

## 7.2 Texts for Classification

In our example, we will only use the headline to predict category. Also, we will only be using 2 categories for simplicity. We will use the CRIME and COMEDY categories from our dataset.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaan_HTML.png)

A screenshot has a snippet of an 8-line code. It includes functions of d f underscore o r i g, d f, print, d f dot head, and d f, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaao_HTML.png)

A screenshot has a snippet of a 3-line code. It includes functions of 6864, 6 within parentheses, and mat plot l i b dot axes, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figc_HTML.png)

A bar graph of values from 0 to 4000 versus comedy and crime. Comedy has the highest value of 3900 compared to crime with a value of 2700. All values are approximated.

## 7.3 Vectorize

Text vectorization is the process of converting text into numerical representation. Some of the more commonly used techniques for text vectorization are:

*   Binary term frequency

*   Bag of words (BoW) term frequency

*   (L1) Normalized term frequency

*   (L2) Normalized TF-IDF

*   Word2Vec

Binary Term Frequency

Binary term frequency captures the presence (1) or absence (0) of term in document. For this part, under TfidfVectorizer, we set binary parameter equal to true so that it can show just presence or absence.

Bag of Words (BoW) Term Frequency

Bag of words (BoW) term frequency captures frequency of term in document. Under TfidfVectorizer, we set binary parameter equal to false so that it can show the actual frequency of the term and norm parameter equal to none.

The following code is an example of bag of words term frequency:

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaap_HTML.png)

A screenshot has a snippet of a 9-line code. It includes functions of from s k learn dot feature underscore extraction, count vectorizer, sample underscore doc, c v, word underscore count underscore vector, and p d dot data frame, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaq_HTML.png)

A screenshot of a table has columns of blank, am, boy, hello, is, jill, my, name, and student with 3 rows of values.

An important note is the vocabulary is placed in a dictionary and python dictionaries are unsorted. Notice that the header in the following code is different from the first example.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaar_HTML.png)

A screenshot has a snippet of a 3-line code. It includes functions of hashtag hashtag wrong example and p d dot data frame, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaas_HTML.png)

A screenshot of a table has columns of blank, hello, am, boy, student, my, name, is, and jill with 3 rows of values.

This is because of dictionary in Python. See below:

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaat_HTML.png)

A screenshot has a snippet of a 1-line code. It has the function of c v dot vocabulary underscore.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaau_HTML.png)

A screenshot has a snippet of an 8-line code. It includes functions of hello, am, boy, student, my, name, is, and jill with their respective values.

Let us move on to our code example. Now, let us look at 10 words from our vocabulary. We have also removed words that appear in 95% of the documents. In text analytics, such words (stop words) are not meaningful. An intuitive approach to understanding removal of stop words is that in a sentence, many words are present because of grammatical rules and do not add extra content or meaning. Ignoring such words would allow us to distill the key essence of a document and sentence. Sweet, after removing stop words by having maxdf=0.95, our keywords are mostly crime and comedy related.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaav_HTML.png)

A screenshot has a snippet of a 9-line code. It includes functions of from s k learn dot feature underscore extraction, count vectorizer, docs = d f, c v, and list, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaw_HTML.png)

A screenshot has a snippet of a 10-line code. It includes functions of there, were, mass, shootings, in, texas, last, week, but, and only.

We can also use machine learning models learned previously to classify our headlines! See code below:

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaax_HTML.png)

A screenshot has a snippet of a 9-line code. It includes functions of from s k learn dot feature underscore extraction, from s k learn dot linear underscore model, d f, X underscore train, and split, among others.

Wow, we achieve 95.19% in classifying headlines. This is a remarkable feat for our machine!

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaay_HTML.png)

A screenshot has a snippet of an 8-line code. It includes functions of model 1, model 1 dot fit, y underscore p r e d, c m, print, and a c c, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaz_HTML.png)

A screenshot has a text that reads accuracy of a simple linear model with T F I D F is 95.19% with 2 sets of values above.

## 7.4 TF-IDF

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaaa_HTML.png)

A screenshot has a snippet of several lines of code. It includes functions of t f i d f underscore transformer, use underscore i d f, model 1, model 1 dot fit, t f i d f underscore x underscore test, c m, and print, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaab_HTML.png)

A screenshot has a text that reads accuracy of a simple linear model with T F I D F is 94.76% with 2 sets of values above.

Apart from text classification, we can use TF-IDF to discover “important” keywords. Here are a few examples that show the importance of each individual word. Such technique is simple and easy to use. But on a cautionary note, using TF-IDF is heavily dependent on the input data, and the importance of the text is closely related to the frequency in the document and across the entire data.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaac_HTML.png)

A screenshot has a snippet of several lines of code. It includes functions of hashtag hashtag important keywords extraction using t f i d f, print, vector, c o o underscore matrix, tuples, and sorted underscore tuple, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaad_HTML.png)

A screenshot has a text with a snippet of an 8-line code. The text reads Rachel Dolezal faces felony charges for welfare fund. It also includes functions of welfare, felony, fraud, and faces, among others with their respective values.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaae_HTML.png)

A screenshot has a snippet of several lines of code. It includes functions of hashtag hashtag important keywords extraction using t f i d f, print, vector, c o o underscore matrix, tuples, and sorted underscore tuple, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaaf_HTML.png)

A screenshot has a text with a snippet of a 13-line code. The text reads man faces charges after pulling knife, stun gun on Muslim students at McDonald's. It also includes functions of stun, pulling, knife, mcdonald, and muslim, among others with their respective values.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaag_HTML.png)

A screenshot has a snippet of a 3-line code. It includes functions of comedy underscore 1, headline, and print, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaah_HTML.png)

A screenshot has a text that reads Trump's new maga-themed swimwear sinks on Twitter.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaai_HTML.png)

A screenshot has a snippet of several lines of code. It includes functions of hashtag hashtag important keywords extraction using t f i d f, vector, c o o underscore matrix, tuples, and sorted underscore tuple, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaaj_HTML.png)

A screenshot has a snippet of an 8-line code. It includes functions of swimwear, sinks, maga, themed, and twitter, among others with their respective values.

## 7.5 Web Scraping

The BeautifulSoup4 package is used to send requests to various websites and return their html page. From there, you can search and extract relevant text information to perform analysis on.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaak_HTML.png)

A screenshot has a snippet of a 5-line code. It includes functions of import requests, from b s 4 import, page, soup, and print, among others.

## 7.6 Tokenization

Tokenization is used to break down larger chunks of text into smaller blocks called tokens. This allows us to assign a meaning to these smaller building blocks that can be reused in various documents.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaal_HTML.png)

A screenshot has a snippet of a 5-line code. It includes functions of from n l t k dot tokenize, t k n z r, s 0, and print, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaam_HTML.png)

A screenshot has a snippet of a 3-line code. It includes functions of this, is, hashtag dummy smiley, some, and arrows, among others with punctuation and other symbols.

## 7.7 Part of Speech Tagging

Part of speech tagging is used to label each word with a corresponding part of speech tag that describes how the word was used in a sentence. This includes nouns, verbs, adjectives, adverbs, and more. We can use the averaged perceptron tagger to tag our tokens with corresponding part of speech tags.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaan_HTML.png)

A screenshot has a snippet of an 8-line code. It includes functions of n l t k dot download, from n l t k dot tokenize, t k n z r, s 0, tokens, and tagged, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaao_HTML.png)

A screenshot has a snippet of a 5-line code. It includes functions of this, D T, is, V B Z, hashtag dummy smiley, N N, some, and arrows, among others with punctuation and other symbols.

## 7.8 Stemming and Lemmatization

Stemming removes common suffixes in an attempt to convert words back into their root words. For example, the four words, marketing, markets, marketed, and marketer, all have market as the root word. Thus stemming is used to convert all of them into market.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaap_HTML.png)

A screenshot has a snippet of a 7-line code. It includes functions of from n l t k dot stem import, p s, sample underscore words, print, and for, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaaq_HTML.png)

A screenshot has a snippet of a 5-line code. It includes the functions of marketing, markets, marketed, and marketer, among others.

However, this may not always work out well. For example, words such as busy and business will end up mapping to busi but have two completely different meanings. On the other hand, lemmatization handles this properly by converting words into their meaningful base form otherwise known as the lemma. It requires the use of a vocabulary and morphological analysis of the words used.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaar_HTML.png)

A screenshot has a snippet of an 8-line code. It includes functions of from n l t k dot stem import, import n l t k, n l t k dot download, w n l, and print, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaas_HTML.png)

A screenshot of a column has the words beaten, beat, woman, and happy.

**Exercises**

We will utilize this dataset [[1](#606044_1_En_1_Chapter.xhtml)]:

[https://​www.​kaggle.​com/​datasets/​team-ai/​spam-text-message-classification](https://www.kaggle.com/datasets/team-ai/spam-text-message-classification)

This dataset consists of SMS text messages that are labeled as spam or not spam (labeled as spam and ham, respectively).

In this exercise, try to develop a text classification model to classify between the two types of text.

Here you can put what you have learned into practice. Try to:

*   Analyze the label distribution.

*   Experiment with various text vectorizers covered in this chapter with various classification models.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaat_HTML.png)

A screenshot has a snippet of a 6-line code. It includes functions of import pandas as p d, d f, d f dot drop, and d f dot head, among others.

![](images/606044_1_En_7_Chapter/606044_1_En_7_Figaaau_HTML.png)

A screenshot of a table has 2 columns of message and spam with 5 rows of texts numbered from 0 to 4 and labels of false and true.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_8](https://doi.org/10.1007/978-981-99-4558-0_8)

# 8. Chatbot, Speech, and NLP

Teik Toe Teoh^([1](#606044_1_En_8_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_8_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning Outcomes**
> 
> *   Explore into speech to text capabilities in Python.
>     
>     
> *   Represent text data in structured and easy-to-consume formats for chatbots.
>     
>     
> *   Familiarize with the encoder–decoder architecture.
>     
>     
> *   Develop a chatbot to answer questions.

In this chapter, we will explore the speech to text capabilities with Python, and then we will assemble a seq2seq long short-term memory (LSTM) model using Keras Functional API to create an example chatbot that would answer questions asked to it. You can try integrating both programs together. However, do note that the code we have provided does not integrate both components.

Chatbots have become applications themselves. You can choose the field or stream and gather data regarding various questions. We can build a chatbot for an e-commerce website or a school website where parents could get information about the school.

Messaging platforms such as Allo have implemented chatbot services to engage users. The famous [https://​assistant.​google.​com/​](https://assistant.google.com/)Google Assistant, [https://​www.​apple.​com/​in/​siri/​](https://www.apple.com/in/siri/)Siri, [https://​www.​microsoft.​com/​en-in/​windows/​cortana](https://www.microsoft.com/en-in/windows/cortana)Cortana, and [https://​www.​alexa.​com/​](https://www.alexa.com/)Alexa were built using similar models.

So, let us start building our chatbot.

## 8.1 Speech to Text

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaaa_HTML.png)

A screenshot includes several lines of code for chatbot building. It includes different functions, such as try and except. It begins with hash p i p win install p y audio and ends with except colon print Opening parentheses, please retry... closing parentheses.

Here is how we can run the same speech to text function using pre-recorded wave files as well:

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaab_HTML.png)

A screenshot includes several lines of code for chatbot building. It begins with Please say something in 4 seconds... and wait for 4 seconds for the answer... and ends with You said hello hello.

The following code requires SpeechRecognition, pipwin, and pyaudio. Please install first before carrying out the code. The code adjusts according to the ambient noise that helps to capture what we have said. If there is an error, try adjusting the duration parameter in adjust_for_ambient_noise. Now we have managed to capture what is said in r.recognize_google(audio). We will be able to use this can pass it to our chatbot.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaac_HTML.png)

A screenshot includes several lines of code for chatbot building. It includes different functions, such as import, try, and except. It begins with from I Python dot display import audio.

## 8.2 Preparing the Data for Chatbot

### 8.2.1 Download the Data

The dataset we will be using comes from this link [[1](#606044_1_En_8_Chapter.xhtml_CR1)]:

[https://​github.​com/​shubham0204/​Dataset_​Archives/​blob/​master/​chatbot_​nlp.​zip?​raw=​true](https://github.com/shubham0204/Dataset_Archives/blob/master/chatbot_nlp.zip?raw=true)

This dataset contains pairs of questions and answers based on a number of subjects such as food, history, AI, etc.

To start, we will need to download the dataset and unzip the file. There should be a chatbot_nlp folder that contains the data we will be using.

### 8.2.2 Reading the Data from the Files

We will import [https://​www.​tensorflow.​org](https://www.tensorflow.org)TensorFlow and our beloved [https://​www.​tensorflow.​org/​guide/​keras](https://www.tensorflow.org/guide/keras)Keras. Also, we import other modules that help in defining model layers.

We parse each of the .yaml files:

*   Concatenate two or more sentences if the answer has two or more of them.

*   Remove unwanted data types that are produced while parsing the data.

*   Append <START> and <END> to all the answers.

*   Create a Tokenizer and load the whole vocabulary ( questions + answers ) into it.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaad_HTML.png)

A screenshot includes several lines of code for chatbot building. It begins with you said colon thank you for choosing the Olympus and ends with the simple, flexible, reliable, and secure solutions from Olympus.

### 8.2.3 Preparing Data for Seq2Seq Model

Our model requires three arrays namely encoder_input_data, decoder_ input_data, and decoder_output_data.

For encoder_input_data:

*   Tokenize the questions. Pad them to their maximum length.

For decoder_input_data:

*   Tokenize the answers. Pad them to their maximum length.

For decoder_output_data:

*   Tokenize the answers. Remove the first element from all the tokenized_ answers. This is the <START> element which we added earlier.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaae_HTML.png)

A screenshot includes several lines of code for chatbot building. It includes different functions. It begins with import numpy as n p and ends with models, preprocessing.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaaf_HTML.png)

A screenshot includes several lines of code for chatbot building. It includes different functions, such as for and in. It begins with from tensorflow dot keras import preprocessing, utils.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaag_HTML.png)

A text reads vocab size colon 1894.

## 8.3 Defining the Encoder–Decoder Model

The model will have embedding, LSTM, and dense layers. The basic configuration is as shown in Fig. [8.1](#606044_1_En_8_Chapter.xhtml_Fig1):![](images/606044_1_En_8_Chapter/606044_1_En_8_Fig1_HTML.png)

A schematic representation depicts input data ranging from X 1 through X n in the encoder. They lead to the encoder state and then the decoder state. Predictions range from Y 1 up to Y n.

Fig. 8.1

Illustration of the Seq2Seq architecture

*   2 Input Layers: One for encoder_input_data and another for decoder_ input_data.

*   Embedding layer: For converting token vectors to fix sized dense vectors. (Note: Do not forget the mask_zero=True argument here. )

*   LSTM layer: Provide access to long short-term cells.

Working:

1.  1.

    The encoder_input_data comes in the embedding layer (encoder_ embedding ).

2.  2.

    The output of the embedding layer goes to the LSTM cell, which produces 2 state vectors ***( h and c that are encoder_states ).

3.  3.

    These states are set in the LSTM cell of the decoder.

4.  4.

    The decoder_input_data comes in through the embedding layer.

5.  5.

    The embeddings go into LSTM cell (which had the states) to produce sequences.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaah_HTML.png)

A screenshot includes several lines of code for chatbot building. It includes different functions, such as d e f, for, and in. It begins with from gensim dot models import word 2 V e c.

## 8.4 Training the Model

We train the model for a number of epochs with RMSprop optimizer and categorical_crossentropy loss function.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaai_HTML.png)

A set of 3 rows with 3 different values. First row, opening parentheses 564, 22 closing parentheses 22\. Second row, opening parentheses 564, 74 closing parentheses. Third row, opening parentheses 564, 74, and 1894, closing parentheses.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaaj_HTML.png)

A text reads tokenized underscore questions 0 within box brackets, tokenized underscore questions 1 within box brackets.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaak_HTML.png)

A value of opening parentheses, opening box bracket 10, 7, 269 closing box bracket, opening box bracket 10, 7, 269 closing box bracket, closing parentheses.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaal_HTML.png)

A text reads padded underscore questions 0 within box brackets dot shape.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaam_HTML.png)

A value of opening parentheses 22, closing parentheses.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaan_HTML.png)

A screenshot includes several lines of code for chatbot building. It includes different functions, such as try and except. It begins with encoder underscore inputs = t dot f dot keras dot layers dot input opening parentheses shape = maxlen underscore questions, double closing parentheses.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaao_HTML.png)

A table of model colon model with double quotations has 4 columns of layer, output shape, param hash, and connected to. The row headers are input underscore 1, input underscore 2, embedding, embedding underscore 1, 1 s t m, 1 s t m underscore 1, dense.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaap_HTML.png)

A screenshot includes several lines of code for chatbot building. It begins with model dot fit opening parentheses and box bracket encoder underscore input underscore data, decoder underscore input underscore closing box bracket.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaaq_HTML.png)

A screenshot includes several lines of code for chatbot building. It starts with output = model dot predict opening parentheses, and opening box bracket encoder underscore input underscore data opening box bracket 0, n p.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaar_HTML.png)

A text reads output opening box bracket 0 closing box bracket, opening box bracket 0 closing box bracket.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaas_HTML.png)

Array opening parentheses opening box bracket 4.5021617 e dash 10, 2.7967335 e dash 06, 2.6644248 e dash 08, ... 7.4593916 e dash 12, 6.7842798 e dash 08, 1.0224695 e dash 08 closing box bracket, d type=float 32 closing parentheses.

## 8.5 Defining Inference Models

We create inference models that help in predicting answers.

Encoder Inference Model

Takes the question as input and outputs LSTM states (h and c).

Decoder Inference Model

Takes in 2 inputs, one are the LSTM states (output of encoder model), and second are the answer input sequences (ones not having the <start> tag). It will output the answers for the question which we fed to the encoder model and its state values.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaat_HTML.png)

A text reads n p dot argmax opening parentheses output opening box bracket 0 closing box bracket, opening box bracket 0 closing box bracket closing parentheses.

## 8.6 Talking with Our Chatbot

First, we define a method str_to_tokens that converts str questions into integer tokens with padding.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaau_HTML.png)

A numerical value of 132.

1.  1.

    First, we take a question as input and predict the state values using enc_model.

2.  2.

    We set the state values in the decoder’s LSTM.

3.  3.

    Then, we generate a sequence that contains the <start> element.

4.  4.

    We input this sequence in the dec_model.

5.  5.

    We replace the <start> element with the element that was predicted by the dec_model and update the state values.

6.  6.

    We carry out the above steps iteratively till we hit the <end> tag or the maximum answer length.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaav_HTML.png)

A text reads import pandas as p d.

Now we have a working demonstration of a chatbot that has been trained on our data. This example is a simple demonstration of how chatbots are trained, as it will face difficulties with words not in our dataset and also may not always give great answers. Chatbots such as Siri, Alexa, and Google Assistant are created with a larger vocabulary, significantly more data, and more complex architectures, which help them perform significantly better than the example provided.

**Exercises**

We will utilize this dataset [[2](#606044_1_En_8_Chapter.xhtml_CR2)]:

[https://​www.​kaggle.​com/​datasets/​rtatman/​questionanswer-dataset/​](https://www.kaggle.com/datasets/rtatman/questionanswer-dataset/)

This dataset consists of various Question and Answer pairs about many different topics.

In this exercise, try to develop a chatbot that can answer questions provided in the dataset.

Here you can put what you have learned into practice. Try to:

*   Perform data preparation by converting the Questions and Answer into tokens.

*   Consider cleaning up the Questions and Answers using the techniques learned.

*   Experiment with various network layer configurations such as increasing the number of hidden layers.

*   Touch up the interface by adding a speech to text module for inputs and text to speech for outputs.

![](images/606044_1_En_8_Chapter/606044_1_En_8_Figaaw_HTML.png)

A screenshot includes several lines of code for chatbot building. It starts with tokenizer underscore dict = opening curly bracket tokenizer dot word underscore index opening box bracket i closing box bracket colon i for i in.

# Part IIApplications of Artificial Intelligence in Business Management

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_9](https://doi.org/10.1007/978-981-99-4558-0_9)

# 9. AI in Human Resource Management

Teik Toe Teoh^([1](#606044_1_En_9_Chapter.xhtml_Aff5)  ) and Yu Jin Goh^([2](#606044_1_En_9_Chapter.xhtml_Aff6)  )(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, Singapore

> **Learning Outcomes**
> 
> *   Understand the roles and responsibilities of human resource departments.
>     
>     
> *   Be able to list some of the challenges that human resource departments face.
>     
>     
> *   Identify ways that artificial intelligence can be applied to human resource management.
>     
>     
> *   Develop artificial intelligence solutions for recommending salaries, recruitment, recommending courses, and predicting attrition.

## 9.1 Introduction to Human Resource Management

The human resource department is vital in managing one of the most precious resources in all businesses and its employees. Human resources is in charge of recruiting, onboarding, training, and managing employees from the time they apply for a job until they leave the company [[10](#606044_1_En_9_Chapter.xhtml_CR10)]. This comprehensive personnel management entails payroll and benefits administration, employee upskilling, developing a healthy workplace culture, improving staff productivity, managing employer–employee relationships, employee termination, and more. The human resources department is responsible for developing policies that create a balance between the interests of the company and the employees.

Today, the average human resources staff is responsible for more than just payroll and benefits administration, severance management, and post-retirement interactions. Their role now includes developing strategies to attract the ideal personnel, ensuring employee retention by resolving their concerns, managing employee separation, dealing with compliance and legal issues, and staying current on HR industry developments. Figure [9.1](#606044_1_En_9_Chapter.xhtml_Fig1) shows some of the roles and responsibilities of the human resource department.![](images/606044_1_En_9_Chapter/606044_1_En_9_Fig1_HTML.png)

A graphic presents some of the roles and responsibilities of human resource management. Leadership, potential, employee, skill, research, training, recruiting, and performance.

Fig. 9.1

Roles and responsibilities in human resource management [[11](#606044_1_En_9_Chapter.xhtml_CR11)]

Some of the tasks that human resources staff are responsible for include:

*   **Recruitment**

    Human resources is in charge of filling open positions inside an organization. Creating and publishing job descriptions, receiving applications, shortlisting prospects, organizing interviews, hiring, and onboarding are all part of the recruiting process. Each of these recruitment processes includes planning the workflow and executing it in such a way that the top applicants are hired. Many teams rely on recruiting software to assist with the automation of these procedures.

*   **Compensation and benefits**

    Handling employee salaries and benefits is a critical component of human resource duties. Compensation plays an essential role in recruiting and keeping top employees. HR must come up with inventive ways to compensate workers so that they are encouraged to remain and advance within the firm. In addition to payroll administration, it covers travel costs, paid vacation, sick leaves, retirement, health, and other benefits.

*   **Talent management**

    Employee attrition is a serious concern for many companies, as losing valuable employees can be costly financially and time-consuming to replace. High attrition rates indicate a serious problem within the organization and can be caused by a variety of factors, from salary dissatisfaction to poor management practices. In such cases, high attrition is a symptom of a bigger underlying issue that needs to be addressed. These issues are likely to harm the organization’s brand, making it harder to attract talented individuals to join the company.

*   **Defining organization culture**

    Human resources is responsible for more than recruiting employees and also ensuring that the environment is conducive to optimal performance. An organization needs a united culture to function effectively. HR must establish the desired corporate culture by creating workplace policies in cooperation with top management and ensuring that they are applied across the whole firm.

*   **Compliance with labor laws**

    Human resource managers should also be familiar with the rules and regulations of the state in order to effectively manage the department and deal with any legal concerns that may surface in the workplace. Understanding the law will enable them to combat discrimination and abuse, avoid liabilities, and manage legal concerns in human resource management. Labor laws are enacted by the government to protect everyone, resolve disputes, and promote a healthy workplace. HR professionals must have a thorough understanding of the law and the ability to articulate it to both employers and workers. It is also the responsibility of the HR department to make sure that the business complies with and upholds labor and employment regulations.

## 9.2 Artificial Intelligence in Human Resources

The landscape of human resource management is always changing, and human resource managers have to adapt to the evolving workplace. For example, as economies become increasingly globalized and the trend of remote working has begun to take off, there has been an increasing shift to remote work. Organizations and employees both have to adapt to this shift and it is the human resources department to develop and execute policies that will redefine the future of work for the company. Artificial intelligence has the ability to assist human resource departments in helping human resource organizations automate repetitive tasks and provide insights to help drive decision-making in human resources. Here are some of the potential use cases that artificial intelligence can bring in human resource management:

1.  1.

    **Hiring**

    Hiring for top talents is currently very competitive [[3](#606044_1_En_9_Chapter.xhtml_CR3)]. Candidates may already be hired by other competitors by the time you have reached out to them. In this aspect, artificial intelligence is able to speed up the recruitment process by crawling through a large number of applicants and ranking them based on their suitability for a role. Furthermore, screening software may help to eliminate unconscious biases by excluding features from personal information such as race, age, and gender. Chatbots can also help in the recruitment process by scheduling meetings, answering potential questions, and providing important information about the interview process.

2.  2.

    **Employee retention**

    After recruiting a great employee, the next challenge is to retain them. Artificial intelligence is able to help in this aspect by analyzing large amounts of data and providing insights to human resource departments that could help reduce attrition. AI can be used to help to ensure that employees are compensated fairly through analyzing salaries to keep up with the market rates. Additionally, AI can be used to predict the likelihood of attrition using data collected from salaries, surveys, and performance reviews. This can be used to help identify groups that are at risk of higher-than-normal turnover and help facilitate resource and policy planning.

3.  3.

    **Human resource policy-making**

    Human resources performs an important role in developing policies that shape an organization’s culture and workforce. Thus, it is important for them to be able to pay attention to the latest changes in the labor market. This can be done to analyze a large number of reviews to identify important features and rising trends, such as work–life balance or remote working, that can help attract or retain employees.

4.  4.

    **Learning and development**

    Artificial intelligence can be utilized in learning and development to create personalized training recommendations, tailored to each staff. This can be achieved by developing recommender systems that rank and recommend courses that an employee might be interested in. Improving learning and development can help develop the organization’s workforce and improve employee engagement.

5.  5.

    **Reduce administrative workload**

    Artificial intelligence can be used to help automate various HR functions such as scheduling and facilitating leave requests. This can help reduce administrative friction, improve employee satisfaction, and free up precious time for human resource staff to perform other important tasks.

In conclusion, artificial intelligence has the potential to change and shape the future of human resources through various applications, from streamlining the recruitment process to developing individualized learning programs for employees. This can help improve the overall efficiency of organizations and provide employees with a better working experience. Now, we will go through some simple examples of how artificial intelligence can be applied in human resource management.

## 9.3 Applications of AI in Human Resources

### 9.3.1 Salary Prediction

Ensuring that employees are well compensated is important for improving the overall morale and motivation of the staff, as well as reducing turnover, which is vital to the long-term success of any business. Companies that pay their employees well are in a much better position to attract and retain talented staff, which is key to establishing a successful business. In this respect, artificial intelligence can be used to predict worker salaries based on their job descriptions and skills. This can be used to provide better salary offers to potential employees and ensure that existing employees are properly compensated for their work. Companies that are able to use artificial intelligence to accurately predict worker salaries will be better positioned to attract and retain the best talent and, in turn, build a more successful business.

In this example, we will develop a model to predict the salaries of data scientists using data scrapped from glassdoor [[5](#606044_1_En_9_Chapter.xhtml_CR5)]. We can access the dataset from:

[https://​www.​kaggle.​com/​datasets/​lokkagle/​glassdoor-data](https://www.kaggle.com/datasets/lokkagle/glassdoor-data)

This dataset contains various job titles, descriptions, ratings, companies, and salaries of data scientists across the United States.

Now, let us begin by importing the relevant packages

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaa_HTML.png)

A set of program codes imports the p d, n p, s n s, p l t, Min Max Scaler, train test split, Random Forest Regressor, and mean absolute error.

Let us take a better look at the data.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaab_HTML.png)

A set of program codes loads the data and reads the Human Resources from the Glassdoor jobs c s v file.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaac_HTML.png)

A set of program codes lists the unnamed job title, salary estimate, Job Description Rating, Company Name, Location, Headquarters, Size found, Type of ownership, Industry, Sector, Revenue, and Competitors.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaad_HTML.png)

A program code reads the following, data dot info open parenthesis close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaae_HTML.png)

A set of program codes lists the range index and data columns as number, column, non-null, count, and D type.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaf_HTML.png)

A program code reads the following, data dot i s n a open parenthesis close parenthesis dot sum open parenthesis close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaag_HTML.png)

A program code lists the Unnamed, Job Title, Salary Estimate, Job Description, Rating, Company Name, Location, Headquarters, Size, Founded, Type of ownership, Industry, Sector, Revenue, Competitors, and d type.

Now, let us copy the data and remove the “Unnamed: 0” column which provides no useful information.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaah_HTML.png)

A set of program codes takes a copy of the data and removes the unnecessary attributes.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaai_HTML.png)

A program code is the output of a program. It lists the Job Title, Salary Estimate, Job Description, Rating, Company Name, Location, Headquarters, Size found, Type of ownership, Industry, Sector, Revenue, and Competitors.

Next, there are many variations in the job titles, and let us clean it up by categorizing them into their relevant categories.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaj_HTML.png)

A set of program codes defines how it cleans the titles by categorizing them into their relevant categories.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaak_HTML.png)

A program code lists the following. D-s c i 358, n a 219, D-e n g 158, analyst 124, manager 36, M L 26, R and D 19, director 16, Name Job Titles, and d type i n t 64.

Now, we will need to split the categories into senior, junior, and other roles.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaal_HTML.png)

A set of program codes defines how the categories are split into senior, junior, and other roles.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaam_HTML.png)

A program code lists the following. No Description 671, Senior 283, Junior 2, Name Job Seniority, and d type i n t 64.

We will also be able to binarize their skill sets based on the skills specified in their job descriptions.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaan_HTML.png)

A set of program codes defines how the skill sets are binarized based on the skills specified in their job descriptions as python, excel, r studio, spark, and a w s.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaao_HTML.png)

A set of program codes reads the name and d type in two rows and two columns for the python job, excel job, r studio job, spark job, and a w s job.

Now, let us clean up the company names.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaap_HTML.png)

A set of program codes defines how the company names are cleaned by applying the lambda rule.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaq_HTML.png)

A program code lists the following. Novartis 14, Mass Mutual 14, Takeda Pharmaceuticals 14, Reynolds American 14, Software Engineering Institute 13, ellipses, Systems Evolution Inc. 1, Centro 1, comScore 1, Genesis Research 1, Five stars 1, Name Company Name, Length 448, and d type i n t 64.

There are many cities that these data scientists are working at and the counts would be too small to extract anything meaningful. Let us aggregate the data by grouping the cities into states instead.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaar_HTML.png)

A set of program codes defines how the data is aggregated by grouping the cities into states by calling the location spots.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaas_HTML.png)

A program code lists the following. C A 210, M A 124, N Y 96, V A 56, I L 48, and d type i n t 64.

Now we will clean up the companies of competitors by specifying only the top competitor.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaat_HTML.png)

A set of program codes defines how the companies of competitors are cleaned by specifying only the top competitors.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaau_HTML.png)

A program code lists the following. no competitors 634, Novartis 14, Oak Ridge National Laboratory 12, Travelers 11, Roche 9, ellipses, Greystar 1, Ecolab 1, U S A A 1, Clear link 1, Belly 1, Name competitor company, Length 137, and d type i n t 64.

Clean up the ownership column as well.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaav_HTML.png)

A set of program codes defines how the ownership column is cleaned by calling the ownership a type of ownership.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaw_HTML.png)

A program code lists the following. Private 532, Public 237, others 176, 1 11, Name as Ownership, and d type as i n t 64.

We can also specify the revenue of the company that these data scientists work for to get a better estimate.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaax_HTML.png)

A set of program codes defines how the revenue of the company is specified for the employees.

Define the Headquarter location by the state instead of city as well.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaay_HTML.png)

A set of program codes defines how the headquarters locations are defined by the states instead of the city.

Clean up the company size.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaz_HTML.png)

A set of program codes defines how the company size is cleaned.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaaa_HTML.png)

A program code lists the following. 1001 to 5000 employees 177, 201 to 500 employees 160, 51 to 200 employees 155, 10000 + employees 154, 501 to 1000 employees 144, 5001 to 10000 employees 79, 1 to 50 employees 61, Unknown 15, others 11, Name as Size, and d type as i n t 64.

Now we will need to extract the minimum, maximum, and average salary from the salary range data provided by glassdoor. This requires cleaning up the text data and filling up the empty rows with the mean value.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaab_HTML.png)

A set of program codes imports the warnings, extracts the minimum, maximum, and average salary from the Glass door salary range provided by the employer, cleans the text data, and fills the empty rows with the mean value.

Now that the text is all cleaned up, let us create dummy variables to represent our categorical data columns.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaac_HTML.png)

A set of program codes defines how the dummy variables to represent the categorical data column are created on the cleaned text data.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaad_HTML.png)

A program code lists the output by categorizing the rating, python job, excel job, r studio job, a w s job, average salary, company names, competitors, and ownerships.

We will apply the min–max scaler to scale all features to between 0 and 1 so that all features are equally weighted by magnitude and will not skew the data with extreme numbers.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaae_HTML.png)

A set of program codes defines how the min-max scaler is applied to scale all features and the features are equally weighted by magnitude without skewing the data with extreme numbers.

Now that we are done, let us split the data and train our model.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaaf_HTML.png)

A set of program codes defines how the data is split and trained. It creates a random forest regression model, fits the dataset into the model, and prints the Average training error and Average test error.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaag_HTML.png)

A program code reads the following. Line 1\. Average training error, colon, 3799.53 dollars. Line 2\. Average test error, colon, 9666.36 dollars.

Now we have a model that can estimate salaries with an error of approximately $9.7k in annual compensation. This can be further improved with more data and finer grained features extracted from the job description and titles.

### 9.3.2 Recruitment

One of the most challenging parts of recruitment is the process of screening candidates from a long list of applications. It is very time-consuming and tedious. An average recruiter would spend approximately 15 hours to identify a suitable hire [[6](#606044_1_En_9_Chapter.xhtml_CR6)]. This problem is exacerbated by the ease of job searching in the digital age. As thousands of jobs can be easily found through a quick web search, the volumes of applications continue to increase significantly. With the same amount of manpower, human resource staff have to become more efficient in screening through resumes. This is where artificial intelligence can shine in the recruitment process as it can help automate and sort through a large number of resumes to provide rankings on the suitability of candidates. Furthermore, unconscious human biases can be reduced through this initial screening process. In this example, we will develop a simple AI algorithm to demonstrate how it can be used in the recruitment process [[9](#606044_1_En_9_Chapter.xhtml_CR9)].

We will be using the data provided from this link [[8](#606044_1_En_9_Chapter.xhtml_CR8)]:

[https://​www.​kaggle.​com/​datasets/​rafunlearnhub/​recruitment-data](https://www.kaggle.com/datasets/rafunlearnhub/recruitment-data)

The dataset contains features of various candidates for a recruitment process. The outcome is labeled under the Recruitment_Status column which indicates whether a candidate was eventually recruited or not.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaah_HTML.png)

A set of program codes defines the steps to import the n p, p d, p l t, tree, SMOTE, Decision Tree Classifier, Random Forest Classifier, accuracy score, and confusion matrix.

We will import and take a quick look at our data.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaai_HTML.png)

A set of program codes defines how the data is imported by reading the Human Resources recruitment c s v file.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaaj_HTML.png)

A set of program codes reads the output and lists the Serial number, Gender, Python e x p, Experience Years, Education, Internship, Score, Salary asterisk 10 E 4, Offer History, Location, and Recruitment Status.

Okay, our data contain various categorical and Boolean variables. Let us map them into numbers.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaak_HTML.png)

A set of program codes defines how the data with various categorical and Boolean variables are mapped into numbers and returns the recruitment status.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaal_HTML.png)

A set of program codes reads the output and lists the Serial number, Gender, Python e x p, Experience Years, Education, Internship, Score, Salary asterisk 10 E 4, Offer History, Location, and Recruitment Status in numbers.

Now, let us check for empty cells.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaam_HTML.png)

A program code reads the following. d f dot i s n a open parenthesis close parenthesis dot sum open parenthesis close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaan_HTML.png)

A program code lists the following. Gender as 13, Python e x p as 3, Experience Years as 15, Education as 0, Internship as 32, Score as 0, Salary asterisk 10 E 4 as 21, Offer History as 50, Location as 0, Recruitment Status as 0, and d type as i n t 64.

We will set female as the default gender, assume that blanks have no previous offers or internships, set the years of job experience and Python experience to be 0, and set blanks in salary to be the mean value.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaao_HTML.png)

A set of program codes defines how the default gender, years of job experience, Python experience, and salary are set.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaap_HTML.png)

A set of program codes reads the output and lists the Gender, Python e x p, Experience Years, Education, Internship, Score, Salary asterisk 10 E 4, Offer History, Location, and Recruitment Status with respective counts.

We will need to split our data into training and testing accordingly. In this case we will place 30% of our data into the testing set.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaaq_HTML.png)

A set of program codes defines how the data is split into training and testing sets and the recruitment status is plotted.

As our dataset is imbalanced in terms of classes, we will apply Synthetic Minority Oversampling Technique (SMOTE) to synthesize more of the minority class by interpolating between the features of the existing data points across the minority class.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaar_HTML.png)

A set of program codes defines how the S M O T E technique is applied to resample the x and y labels.

Now we can train our model and predict on our test set.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaas_HTML.png)

A set of program codes defines how the test dataset is trained and predicted using a Decision Tree Classifier.

Let us see how our model does.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaat_HTML.png)

A set of program codes prints the confusion matrix and accuracy score of the tested and predicted dataset.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaau_HTML.png)

A program code reads the following. Line 1\. Double open square bracket, 31 33, close square bracket. Line 2\. Open square bracket, 17 106, double close square bracket. Line 3\. 0.732620320855615.

Now we have created a model that can predict suitable candidates with 73% accuracy. Let us visualize the tree.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaav_HTML.png)

A set of program codes defines how the tree is plotted with figure size, model, and font size.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figa_HTML.gif) A tree diagram of hierarchical levels with a parent node of candidate X of 7 less than or equal to 1.0 has two subnodes. Each subnode has multiple root nodes. Each candidate has its own entropy, samples, and values.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaaw_HTML.png)

A program code reads the following. d f dot columns open square bracket 8 close square bracket.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaax_HTML.png)

A program code reads the following. Open single quotation mark Location close single quotation mark.

As you can see, the model places significant weightage on Location (x[7]) and Gender (x[0]) which may not be ideal. Gender bias can be removed by simply excluding such features from the model and location may not matter as much if companies are willing to spend more to support recruiting top talent around the world. Let us see what happens when we remove these features.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaay_HTML.png)

A set of program codes defines how the gender bias is removed by excluding the features from the model and location by using the Decision Tree Classifier, and prints the confusion matrix and accuracy score of the tested and predicted dataset.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaaz_HTML.png)

A program code reads the following. Line 1\. Double open square bracket, 34 30, close square bracket. Line 2\. Open square bracket, 21 102, double close square bracket. Line 3\. 0.7272727272727273.

It looks like our model seems to perform pretty well even without using these features. Let us visualize how it decides who is worth recruiting.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaba_HTML.png)

A set of program codes defines how the tree is plotted by the modified figure size, model, and font size.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figb_HTML.gif) A tree diagram of hierarchical levels with a parent node of candidate X of 6 less than or equal to 1.0 has two subnodes of different values of X. Each subnode has multiple root nodes. Each candidate has respective entropy, samples, and values.

Let us use a more complex model such as a Random Forest which is an ensemble of decision trees generated by randomly sampling subsets of the training set with replacement. The classes are determined by aggregating the votes across all decision trees.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabb_HTML.png)

A set of program codes defines how the tree is plotted using a Decision Tree Classifier, determines the aggregated classes, and prints the confusion matrix and accuracy score of the tested and predicted dataset.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabc_HTML.png)

A program code reads the following. Line 1\. Double open square bracket, 31 33, close square bracket. Line 2\. Open square bracket 14 109, double close square bracket. Line 3\. 0.7486631016042781.

We are able to get up to 74.8% accuracy with the random forest. Now we can rank our candidates using our model.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabd_HTML.png)

A set of program codes defines how the candidates are ranked based on the most suitable candidates by aggregating and sorting.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabe_HTML.png)

A program code reads the following. Open square bracket, 90 37 174 11 68 24 91 113 22 47, close square bracket, open square bracket, 1, dot, 1, dot, 1, dot, 0.99 0.99 0.99 0.99 0.99 0.98 0.98, close square bracket.

As you can see, the model is able to recommend the top few candidates that it believes suitable. This is a simple model that demonstrates what can be done with categorical and numerical variables. More complex models can be developed with more data and more descriptive features. For example, sentences in resumes can be processed by natural language processing and suitability can be assessed based on how well their resume matches a query job description to further improve the relevance to each individual job application.

### 9.3.3 Course Recommendation

Professionals require training to fill up their knowledge gaps, required for both their present responsibilities and career progression. Training and development play a significant role in fostering employee confidence and happiness at work. Thus, it is essential for HR departments to recognize skill gaps among employees and conduct training programs for them.

Training needs could originate from the employee, the employee’s supervisor, or job-specific requirements. Identifying such needs requires the collection and consolidation of data. Looking at training programs that are popular among peers with similar interests is one of the ways to go about it. AI will be able to assist by analyzing evaluations for various training programs and identifying programs that a particular employee may enjoy. In this example, we will look into how AI can be used for course recommendation [[2](#606044_1_En_9_Chapter.xhtml_CR2)].

Collaborative filtering is one of the techniques applied in recommendation systems for user item suggestion. This approach detects comparable users based on the items they share in common. For each user, the system suggests goods that comparable users have liked or purchased. Numerous e-commerce websites utilize this method to produce product suggestions for visitors. In the exercise, we will demonstrate how we can modify the process to develop a system for course recommendations.

We will be using the employee course ratings dataset from this link [[1](#606044_1_En_9_Chapter.xhtml_CR1)]:

[https://​www.​kaggle.​com/​datasets/​aryashah2k/​datasets-in-hr-analytics-applied-ai?​select=​employee_​course_​ratings.​csv](https://www.kaggle.com/datasets/aryashah2k/datasets-in-hr-analytics-applied-ai?select=employee_course_ratings.csv)

The dataset consists of employee evaluations collected from courses they completed as part of their training programs. The dataset consists of the employee ID, name of the employee who completed the course, course ID, course name, and the associated rating provided at the end of the course. The rating scores range between one and five, with five being the highest.

We will develop an algorithm to predict an employee’s rating of a course that he or she has not taken yet. We expect that employees would submit a higher rating if they found the training beneficial.

Let us begin by importing the libraries and dataset.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabf_HTML.png)

A set of program codes imports the reader, p d, o s, n p, math, torch, and train test split, and reads the Human Resources from the employee course rating dataset.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabg_HTML.png)

A set of program codes lists the employee I D, employee name, course I D, course name, and ratings in six rows and six columns.

We will build a list of unique employees and courses.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabh_HTML.png)

A set of program codes defines the build list of unique Employees as employee I D and employee name, and the build list of unique courses as course I D and course name, and prints the total courses.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabi_HTML.png)

A program code reads the following. Line 1\. Total Employees, colon, 638\. Line 2\. Total Courses, colon, 25.

Now we will need to split the data into training, validation, and testing.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabj_HTML.png)

A set of program codes defines how the data is split into training, validation, and testing.

We will need to define a torch dataset and dataloader in order to load our data for training and evaluation.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabk_HTML.png)

A set of program codes defines how the torch dataset and data loader are defined in order to load the data for training and evaluation by using the test dataset, batch size, and shuffle.

Word embedding is a common language modeling and feature learning technique often applied in deep learning, especially in the field of natural language processing. Word embeddings translate text into numerical values and represent the connections between words using vectors. After training on a dataset, it captures how various words relate to one another, with co-occurring terms receiving greater similarity scores.

In this use case, we will utilize employee IDs and course IDs instead of words to construct embeddings. Each employee ID and course ID will be represented by its own embedding. For each data point, we will concatenate the course ID embedding with the employee ID embedding before passing it through our network.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabl_HTML.png)

A set of program codes defines how the course I D is concatenated and embedded with the employee I D before passing it through the network by using the torch module.

Now that we have set up our model and dataset, let us define the loss and optimizer and begin training the model.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabm_HTML.png)

A set of program codes defines how the model and dataset are set, and loss and optimizer are defined, and trained. It prints the Epoch, training loss, and validation loss.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabn_HTML.png)

A set of program codes reads the output of a program by listing the Epochs from 0 to 49 with respective training loss and validation loss.

Now, let us evaluate our model on the test set.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabo_HTML.png)

A set of program codes defines how the test dataset is evaluated in the torch module and prints the average M S E.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabp_HTML.png)

A program code reads the following. 0.5740793323516846.

Our model can predict the test set well with an average of 0.57 error in the ratings.

In order to predict the rating for a particular course, we need to have both the employee ID and course ID to be fed into the model. We will demonstrate this for employee Harriot Laflin by predicting on all courses that he has not attended. After collecting all the rating predictions, we can use argsort to get the indexes and sort them by descending value. This will allow us to extract the highest rated five courses for him.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabq_HTML.png)

A program code gets the employee I D for the employee name, finds the already taken not taken courses by the employee, creates a list with the same employee I D repeated for the same number of times as the number of new courses, predicts ratings for the new courses, and recommends the top 5 courses.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabr_HTML.png)

A program code reads the output of a program by listing the rating, course I D, and course name.

As you can see, our model recommends the courses Analytical Reasoning, Mobile Development, People Management, Audio Production, and IT Architecture for Harriot Laflin.

### 9.3.4 Employee Attrition Prediction

Because recruitment is a costly process and top talents are in short supply, it is critical that onboarded employees stay with the firm for as long as feasible. HR is responsible for employee training and development, whether for a new recruit or an experienced employee, in cooperation with management. Given the increasingly interconnected nature of our society, it is now a lot simpler for competitors to snatch away top employees. In order to retain the company’s talents, human resource departments create a variety of initiatives to encourage employee loyalty and retention. Retaining employees requires significant effort to facilitate career growth, provide mentorship, perform succession planning, and facilitate interdepartmental transfers. Through the use of AI, we can use data collected from internal surveys to predict the likelihood that an employee would leave the organization. This can be useful in identifying individuals who are at risk of leaving and preventive measures can be taken to alleviate the problems that they may face.

In this example, we will use the dataset from the link below [[4](#606044_1_En_9_Chapter.xhtml_CR4)]:

[https://​www.​kaggle.​com/​datasets/​pavansubhasht/​ibm-hr-analytics-attrition-dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

This dataset contains various survey results and personal information collected from various employees within the company. Employees who have left will be marked with “Yes” under the attrition column. We will use this historical information to train a model to be able to predict how likely will a particular employee leave the company.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabs_HTML.png)

A set of program codes imports the p d, n p, s n s, train test split, X G B Classifer, label encoder, r o c a u c score, stratified K fold, accuracy score, confusion matrix, balanced accuracy score, and p l t.

Let us take a look at the data.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabt_HTML.png)

A set of program codes gets the employee attrition data by reading the H R Employee Attrition c s v file.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabu_HTML.png)

A program code reads the output of a program by listing the age, attrition, business travel, daily rate, department, Distance From Home, Education, Education Field, Employee Count, Employee Number, Relationship Satisfaction, Standard Hours, Stock Option Level, Working years, and experience.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabv_HTML.png)

A program code reads the following, employee underscore attrition underscore data dot info open parenthesis close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabw_HTML.png)

A program code reads the output of a program by reading the data frame and range index as 1470 entries from 0 to 1469\. It lists the data in 35 columns. It lists the number, column, non-null, count, and d type.

We have a total of 34 features collected and 1 “Attrition” ground truth column. Here is the explanation for what each number represents in the categorical features collected.

| Variable | Key |
| --- | --- |
| Education | 1 = ‘Below College’, 2 = ‘College’, 3 = ‘Bachelor’, 4 = ‘Master’, 5 = ‘Doctor’ |
| Environment Satisfaction | 1 = ‘Low’, 2 = ‘Medium’, 3 = ‘High’, 4 = ‘Very High’ |
| Job Involvement | 1 = ‘Low’, 2 = ‘Medium’, 3 = ‘High’, 4 = ‘Very High’ |
| Job Satisfaction | 1 = ‘Low’, 2 = ‘Medium’, 3 = ‘High’, 4 = ‘Very High’ |
| Performance Rating | 1 = ‘Low’, 2 = ‘Good’, 3 = ‘Excellent’, 4 = ‘Outstanding’ |
| Relationship Satisfaction | 1 = ‘Low’, 2 = ‘Medium’, 3 = ‘High’, 4 = ‘Very High’ |
| Work Life Balance | 1 = ‘Bad’, 2 = ‘Good’, 3 = ‘Better’, 4 = ‘Best’ |

Let us begin by mapping the binary variables into numbers.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabx_HTML.png)

A set of program codes defines how the binary variables are mapped into numbers by using employee attrition data.

For features with multiple categories such as Job Role, we will need to create dummy variables. Dummy variables are set to 1 if the employee belongs to a specific category, such as being a Healthcare Representative, and 0 if they do not.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaby_HTML.png)

A program code reads the following. Line 1\. d f equals p d dot get underscore dummies open parenthesis, d f, close parenthesis. Line 2\. d f dot head open parenthesis, close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaabz_HTML.png)

The output lists the Age, Daily Rate, Distance From Home, Education, Employee Count and Number, Environment Satisfaction, Hourly Rate, Job Involvement, Level, and Job Role as Manufacturing Director, Research Director, Research Scientist, Sales Executive, Sales Representative, and Marital status.

Now, let us plot our features, and we will overlay the features of those that quit over those that did not. This will allow us to explore and see if any feature is highly correlated with attrition.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaca_HTML.png)

A set of program codes defines how the features are plotted, overlayed, and correlated to plot the histograms with subplots of 9, 6 and figure sizes of 20, 30.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figc_HTML.gif) Thirty six histograms of Age, Daily Rate, Distance From Home, Education, Employee Count, Employee Number, Environment Satisfaction, Hourly Rate, Job Involvement, Job Level, monthly salary, performance, business travel frequency, departments, various job roles, Marital status.

From this plot, we can learn a lot about our data. For example, the proportion of sales representatives that remain is only slightly higher than those that have quit their jobs. Thus, the sales representative role in the company has a significant attrition issue. Furthermore, we can infer that younger staff and lower paid staff are more likely to quit. Let us take a look at the how likely is a sales representative to quit.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacb_HTML.png)

A set of program codes defines how the ratio of a sales representative to quit is calculated from employee attrition data and grouping by job role.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacc_HTML.png)

The output of a program lists the following Job Roles with respective numbers. Healthcare Representative, Human Resources, Laboratory Technician, Manager, Manufacturing Director, Research Director, Research Scientist, Sales Executive, Sales Representative, Name Quit, d type float 64.

Close to 40% of sales representatives eventually quit. That is very high. Let us take a look at the salary by jobs.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacd_HTML.png)

A set of program codes defines how the mean salary is taken from the employee attribution data by the monthly income.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaace_HTML.png)

The output of a program lists the following Job Roles with respective numbers. Healthcare Representative, Human Resources, Laboratory Technician, Manager, Manufacturing Director, Research Director, Research Scientist, Sales Executive, Sales Representative, Name Monthly Income, d type float 64.

Sales representatives have a low paying job overall which may contribute to the attrition issue. This is better visualized through a scatter plot of attrition against salary.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacf_HTML.png)

A program code reads the following. Line 1\. p l t dot scatter open parenthesis mean underscore salary comma ratio close parenthesis. Line 2\. p l t dot show, open parenthesis, close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figd_HTML.gif) A scatter graph of mean salary versus ratio. Datapoints are randomly scattered throughout the graph. The highest point is at (2500, 0.40), and the lowest is at (16000, 0.04). Data are approximate.

Now, let us split our dataset and train our model.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacg_HTML.png)

A set of program codes defines how the dataset is split and trained by using the X G B Classifier and prints the accuracy score and confusion matrix.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaach_HTML.png)

A program code reads the following. Line 1\. 0.8809523809523809\. Line 2\. Double open square bracket, 247 8, close square bracket. Line 3\. Open square bracket 27 12, double close square bracket.

We have achieved an accuracy of 88% on our dataset.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaci_HTML.png)

A program code reads the following, balanced underscore accuracy underscore score, open parenthesis, y underscore test, comma, model, dot, predict, open parenthesis, X underscore test, double close parenthesis.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacj_HTML.png)

A program code reads the following, 0.6381598793363499.

This can be further improved by using SMOTE to synthesize more examples of the minority class. SMOTE does this by interpolating between the features of the minority class.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaack_HTML.png)

A program code reads the following. from i m b learn, dot, over underscore sampling import S M O T E.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacl_HTML.png)

A set of program codes defines how the oversampling is done to improve the accuracy by using the S M O T E technique in the X G B Classifier data and prints the accuracy score, confusion matrix, and balanced accuracy score.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacm_HTML.png)

A program code reads the following. Line 1\. 0.8775510204081632\. Line 2\. Double open square bracket, 243 12, close square bracket. Line 3. open square bracket, 24 15, double close square bracket. Line 4. 0.6687782805429864.

It looks like our model’s accuracy dropped slightly, but we are better able to predict which staff are likely to quit. Let us perform k-fold cross validation to select the best split to further improve our performance.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacn_HTML.png)

A set of program codes imports the n d, K fold, and dee copy, and the best split is selected to improve the accuracy by implementing the k-fold cross validation algorithm in the X G B Classifier data and the balance accuracy score is predicted.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaaco_HTML.png)

A set of program codes calls the best split dataset and prints the accuracy score, confusion matrix, and balanced accuracy score.

![](images/606044_1_En_9_Chapter/606044_1_En_9_Figaacp_HTML.png)

A program code reads the following. Line 1\. 0.8741496598639455\. Line 2\. Double open square bracket, 236 7, close square bracket. Line 3\. open square bracket, 30 21, double close square bracket. Line 4. 0.6914790607601065.

Now we have a model that performs better in predicting attrition with a balanced accuracy score of 69% while maintaining a high accuracy score of 87.4%.

**Exercises**

1.  1.

    List at least three different roles and responsibilities of human resource departments.

2.  2.

    List three different challenges that human resource departments face.

3.  3.

    For each of the challenges listed in 2, identify one way that artificial intelligence could potentially be used to alleviate the problem.

4.  4.

    Predict employee attrition for healthcare workers.

    We will utilize this dataset [[7](#606044_1_En_9_Chapter.xhtml_CR7)]:

    [https://​www.​kaggle.​com/​datasets/​jpmiller/​employee-attrition-for-healthcare](https://www.kaggle.com/datasets/jpmiller/employee-attrition-for-healthcare)

    This dataset consists of information collected about various employees working in the healthcare sector and a label for whether there was attrition or not.

    In this exercise, try to use what you have learned so far to develop a model that can predict whether an employee is likely to leave the company.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_10](https://doi.org/10.1007/978-981-99-4558-0_10)

# 10. AI in Sales

Teik Toe Teoh^([1](#606044_1_En_10_Chapter.xhtml_Aff5), [2](#606044_1_En_10_Chapter.xhtml_Aff6) [ ](#606044_1_En_10_Chapter.xhtml_ContactOfAuthor3))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe TeohEmail: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)

> **Learning Outcomes**
> 
> *   Understand the roles and responsibilities of sales departments.
>     
>     
> *   Be able to explain the various segments of the sales cycle.
>     
>     
> *   Identify ways that artificial intelligence can be applied to business sales.
>     
>     
> *   Develop artificial intelligence solutions for lead scoring, chatbots, and recommending products.

## 10.1 Introduction to Sales

Sales is the process of convincing a potential customer to purchase goods and services. The typical sales process usually requires salespeople to contact leads that fit the profile of their target audience. These leads are often identified by the marketing department first, before being handed over to the sales team. The sales team will then qualify the leads produced by the marketing team. Leads that are qualified are called Sales Qualified Leads and are ready to be approached by the sales team. The salesperson will then persuade the lead to make a purchase by highlighting a problem that would be fixed by using the product.

This is achieved by developing and executing a sales plan. Sales strategies lay out explicit guideline and targets for the sales teams to follow. These strategies are developed to help maximize sales and also ensure that sales teams are on the same page. Prospecting, lead qualification, and developing persuasive messaging to demonstrate product value to potential buyers are all essential components of a successful sales strategy.

Sales representatives are often tasked to:

1.  1.

    **Convert prospective customers**

    The fundamental objective of any company’s sales team is to boost the company’s profits by generating more revenue. A successful sales team will be able to achieve a high conversion rate and boost the company’s profits.

2.  2.

    **Grow the business by building relationships**

    When the vast majority of your clientele are pleased with the service they receive, news quickly spreads about your company. New customers will be easier to convert into paying customers if they can readily obtain glowing recommendations from your present customers. An effective sales team establishes the framework for future expansion by fostering constructive, long-lasting connections with clients.

3.  3.

    **Retain existing customers**

    The cost of bringing in new consumers far outweighs the cost of keeping old ones. That is why it is so important for sales and account teams to follow up with customers after the transaction to make sure they are satisfied.

### 10.1.1 The Sales Cycle

The sales cycle in Fig. [10.1](#606044_1_En_10_Chapter.xhtml_Fig1) represents the various stages that a salesperson would have to accomplish in order to convert a client from a prospect into a customer. Good sales would eventually lead to more positive word of mouth advertisements and repeat purchases, thus restarting the sales cycle once more.

1.  1.**Prospecting**![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig1_HTML.png)

    A cycle chart for the sales cycle. Moving clockwise, the cycle flows through the following. Prospecting, making a contact, qualifying leads, lead nurturing, making an offer, handling objections, closing a sale, and delivery.

    Fig. 10.1

    The sales cycle

    The first stage of the sales cycle begins with prospecting leads. In this stage you will identify ideal customers and figure out a strategy to best position your product or services to them. You will also have to identify and compile a list of prospective leads to contact once the campaign has started.

    You may want to include the lead’s company, position, and other information in your list and categorize them by their industry or other factors.

2.  2.

    **Making Contact**

    Getting in touch with prospective clients is the next step. There are many ways to do this—via email, phone, face-to-face meetings, etc. These methods are useful but only if potential leads can see the value of your products instantly after contact. Start by establishing contact, convincing them of the value you are able to provide, and arranging a formal meeting with them.

3.  3.

    **Qualifying Leads**

    This stage happens after the first meeting with a prospective lead. Not everyone you add to the leads list may be a good fit, suitable leads are otherwise known as a qualified lead. This is why you will need a strong plan for qualifying your leads. By only contacting sales qualified leads who have shown interest in purchasing your products or services, you can save a lot of time and energy.

    Ask questions to get a better understanding of the potential customer’s needs and identify areas which you might be able to help with in the first meeting. Their expected schedule and budget are two important pieces of information to consider. This will help you assess whether working with them will be beneficial.

4.  4.

    **Lead Nurturing**

    Once leads have been successfully qualified, the next step is to begin nurturing them. Begin by identifying which of your leads are most likely to convert and start providing them with targeted information about your products. This can be easily done through email or social media channels.

    However, lead nurturing entails more than simply providing prospective leads with brand-related information. This process will entail convincing the lead that they need a product or service similar to what your business offers.

5.  5.

    **Making an Offer**

    Presenting offers to prospective leads is a critical next step in the sales cycle. This implies sales reps need to convince clients to believe your product or service is the greatest possible option for them. This stage not only requires the most amount of work but will also provide a possibility of conversion if executed well.

6.  6.

    **Handling Objections**

    When presented with an offer, the vast majority of your potential consumers will either reject it outright or flood the sales representatives with inquiries. Therefore, sales teams have to respond quickly and effectively to address their questions and concerns.

    Some of the common questions that might arise are “Why is the price so high?” or “What sets you apart from the competition/what is your unique selling proposition (USP)?” You must be ready to respond confidently and calmly to their questions.

7.  7.

    **Closing a Sale**

    If all the procedures up to this point were well executed, sales teams will have an easier time with this step. The outcome of this stage is dependent on how the previous stages were executed.

    The strategy you should adopt in this stage is dependent on how your clients established a connection with your brand in the previous stages. A direct approach is appropriate if you are confident that you have addressed all of their issues and that they are actively listened to what you have to say. Otherwise, if you believe they are not being adequately nurtured, a softer approach would be appropriate.

8.  8.

    **Delivery**

    After closing a sale, the process does not stop. You will still need to put in the effort to continuously win over your customer. Good delivery of your product or service can lead to word-of-mouth advertising and more purchases from satisfied customers. This is your opportunity to impress them and deliver on the promises you made earlier.

## 10.2 Artificial Intelligence in Sales

The concept of highly streamlined sales processes that are powered by artificial intelligence and machine learning is not just a fantasy; it is already a reality [[3](#606044_1_En_10_Chapter.xhtml_CR3)].

Through leveraging robust algorithms and in-depth data, intelligent, integrated AI-enabled sales solutions have the potential to enhance decision-making, boost sales rep productivity, and boost the efficiency of sales processes to produce a superior customer experience.

Including artificial intelligence enabled tools to revamp your sales process presents a new opportunity to differentiate yourself from the competition. Currently, firms are trying to align their sales processes with manners which customers are comfortable in.

A sustainable competitive advantage can be gained by businesses that identify, disseminate, and use best-selling techniques. This means that the vendors’ performance is now the single most important factor in determining victory rates.

To some extent, artificial intelligence may provide a problem for sales teams all by itself. However, AI has great promise for increased productivity, effectiveness, and sales success when integrated with a well-thought-out strategy.

Ways that AI is Changing Sales:

1.  1.

    Lead Scoring

2.  2.

    Price Optimization

3.  3.

    Managing for Performance

4.  4.

    Upselling and Cross-selling

5.  5.

    Forecasting

6.  6.

    Customer Improvement

7.  7.

    Practice Improvement

8.  8.

    Easier Prioritization

9.  9.

    Increased Sales

10.  10.

    Decreased Costs and Time

11.  11.

    Increased Human Touch

## 10.3 Applications of AI in Sales

### 10.3.1 Lead Scoring

Lead scoring is the process of assigning a score to each generated lead [[6](#606044_1_En_10_Chapter.xhtml_CR6)]. Most businesses use a point system: the better the fit and interest of the lead, the higher the lead’s score. Lead scoring helps marketing and sales focus their efforts so that they are always concentrating on the most promising leads to convert.

Inbound marketing is great because it brings in leads. When your inbound marketing approach is in full swing, you will notice a steady flow of qualified leads into your website and inbox.

However, not all leads are created equal, and your sales team only has so many hours in a day to close them. Lead scoring provides your marketing and sales teams with a standardized scoring framework to determine which leads to prioritize.

Therefore, lead scoring is necessary to help sales teams avoid burnout and help them focus on closing more relevant leads.

Most lead scoring models utilize a point system, whereby points are assigned based on attributes or qualities that a lead has. Points can be either positive or negative. As points are tallied for each lead, those with the highest score will be the most qualified.

The fit of a lead refers to how well they suit your product or service. If they are in your service region, operate in the appropriate industry, and have the appropriate job title or role at their organization, then they likely match your buyer profile. They are probably an excellent fit for your product or service.

However, even if a lead is a perfect match, they are not a high-quality lead if they lack interest in your organization, product, or services. When assessing leads, it is essential to consider both a lead’s suitability and interest. Webpage visits, interacting with offers and looked at your pricing pages are some ways to quantify a buyer’s interest in a product or service.

Lead scoring makes it simple to determine which incoming leads are most likely to convert. Therefore, your sales force will spend less time nurturing leads and more time closing deals.

When they are able to see at a glance the best qualified leads, they can invest their time in a way that will bring the largest impact to your bottom line. This would be accomplished by reaching out to and interacting with those leads first.

Lead scoring is useful for businesses that want to focus their efforts on prospects which will yield the most return.

Developing a lead scoring strategy that works for your firm requires some effort up front, but the result is that your marketing and sales teams are:

1.  1.

    Aligned on which leads are the most valuable.

2.  2.

    Concentrated on leads that are most likely to result in a profit.

In this dataset, an education company, XEducation, sells online courses. In this example we will create a lead scoring system to help recognizing and selecting promising leads that will most likely convert to paying customers. This will be done by assigning lead scores to each lead such that customers with a high lead score will have a higher chance of conversion.

The dataset can be obtained from [[2](#606044_1_En_10_Chapter.xhtml_CR2)]:

[https://​www.​kaggle.​com/​datasets/​ashydv/​leads-dataset](https://www.kaggle.com/datasets/ashydv/leads-dataset)

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaa_HTML.png)

A code imports Pandas as p d and Numpy as n p. It then reads as follows. Leads assignment operator p d dot read underscore c s v left parenthesis single quote sales underscore marketing forward slash leads dot c s v single quote right parenthesis, leads dot head left parenthesis right parenthesis.

Let us view the columns in our dataset

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaab_HTML.png)

An output lists columns for the following, among others. Prospect i d, lead number, lead origin, lead source, converted, total visits, total time spent on the website, page views per visit, get updates on D M content, lead profile, city, asymmetric activity index and score, and asymmetric profile index and score.

Now we will need to drop:

1.  1.

    Irrelevant columns as they do not provide useful information.

2.  2.

    Columns with too many incomplete information for simplicity instead of figuring out how to fill missing values.

3.  3.

    Drop columns with 99% of all answers being a single option as this does not help discriminate between leads.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaac_HTML.png)

A textbox exhibits codes for dropping irrelevant columns of information, columns with too much incomplete information, and columns with answers being a single option.

Afterward, we are left with 11 columns only.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaad_HTML.png)

An output lists the non-null count and d type for the following. The column headers are lead origin, lead source, do not email, converted, total visits, total time spent on the website, and the last notable activity, amounting to 14 column headers.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaae_HTML.png)

An output table lists the column, non null count, and d type. It has a list of 14 entries under column some of them are of lead origin. lead source, last activity, specialization, lead profile, and so on.

For each of the remaining columns, let us drop the null rows.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaf_HTML.png)

A textbox reads cols = leads dot columns. For i in cols colon. Leads = leads square bracket open, tilde, pd dot i snull, bracket open, leads square bracket open i square bracket close, bracket close, square bracket close. Print bracket open, len, bracket open, leads bracket close, bracket close. 6372

We now have 6000 ![$$+$$](images/606044_1_En_10_Chapter/606044_1_En_10_Chapter_TeX_IEq1.png) rows to still work with. Let us replace all the values that contain “Select” with “others.”

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaag_HTML.png)

A single line code reads. leads = leads, dot replace Bracket open, single inverted comma, select, single inverted comma, comma, single inverted comma, others, single inverted comma, bracket close.

We need to create one-hot categorical variables for columns which are not numerical.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaah_HTML.png)

A five-line code to generate one hot categorical variable for lead origin, lead source, do not email, last activity, specialization, how did you hear about X, education, and so on.

Now we will scale numerical features to lie between 0 and 1.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaai_HTML.png)

An output lists the converted, total visits, total time spent on the website, and pages per visit.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaj_HTML.png)

The continued data output with column headers, such as the last notable activity page visited on the website, the last notable activity S M S sent, the last notable activity unreachable, and the last five notable activity unsubscribed with the same rows numbered from 0 to 4.

Now that our data is all cleaned up, we can split the dataset into training and testing data. We will drop our target variable from the features, “Converted,” which represents leads that were successfully converted. We will use it for our labels instead.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaak_HTML.png)

A code prepares a dataset for training a machine learning model by splitting it into training and testing sets. X underscore train and X underscore test are feature matrices for training and testing, respectively. Y underscore train and y underscore test are target variables for training and testing, respectively.

Now let us train our model.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaal_HTML.png)

A code calculates and prints the training and testing accuracies, predicts a confusion matrix, and prints a classification report. An output below displays the training accuracy as 0.81412, the testing accuracy as 0.80439, a confusion matrix, and the precision, recall, f 1 score, and support values.

Our model has achieved a testing accuracy of 80.4%, which means we can correctly classify whether a lead will be converted or not with 80% accuracy. We can further rank the leads based on the probability scores provided by the logistic regression function where index 1 represents the probability of a lead converting. This score is our lead score. Let us view which are the top 10 leads in our test set.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaam_HTML.png)

A code to reverse the order since a r g sort returns results in ascending order.

Great, now we know which leads our sales reps should focus on first.

### 10.3.2 Sales Assistant Chatbot

Salespeople are under consistent pressure to generate new business. However, they are often bogged down by administrative tasks that prevent them from focusing on what really matters: closing deals and developing relationships with prospects [[4](#606044_1_En_10_Chapter.xhtml_CR4)].

Shortening the sales cycle will mean increasing the productivity of the sales teams, thus bringing in more sales to the company. However, improving the sales cycle is easier said than done. In order to do so, we need to be fully aware of the things happening at every stage of the cycle to identify practices that work and things that need improvement.

For example, improving the quality of your leads or identifying leads that are more likely to become loyal customers will help you save time and effort in nurturing unqualified leads.

Artificial intelligence can be utilized in sales to boost the productivity of the sales operations. This can come in the form of chatbots and virtual assistants that can help reduce the administrative and repetitive work that sales teams encounter. For example, chatbots can help ask and answer simple and repetitive questions that can reduce time spent by the sales representative.

Simple questions such as “Are you an existing customer?” ensure that chats are correctly routed to customer support instead of sales. Other questions such as “What are you looking for?” can help determine which products the customer might be interested in. With existing information about the customer, personalized chats can be tailored to improve customer experience and engagement. All of this information would allow the chatbot to route the appropriate sales team based on interest, location, industry, and many other factors.

Benefits will include:

1.  1.

    **Better customer engagement and reduced churn with instant responses**

    Research indicates that leads are more likely to convert into customers if you respond quickly under the first five minutes [[5](#606044_1_En_10_Chapter.xhtml_CR5)]. Chatbots enable 24/7 instant conversations, and thus this allows people to engage with businesses anytime, anywhere. This allows businesses to engage with their potential customers and increase the chances of converting them into paying customers.

    Conversational commerce is also picking up via messenger apps which allows chatbots to help drive businesses and sales through platforms such as WhatsApp, Telegram, and Facebook Messenger.

2.  2.

    **Customer-centric conversations**

    Personalization is a key feature of chatbots as they can analyze the customers, data, conversations, and behavior to effectively respond, recommend, or nudge them into making a purchase. This helps drive customer satisfaction and increases sales efficiency.

    For example, chatbots are able to re-target prospective customers who stop halfway while making a purchase, thus creating new opportunities with no human intervention [[1](#606044_1_En_10_Chapter.xhtml_CR1)]. The bot re-engages with these clients to answer their questions and convince them to make the purchase by offering exclusive deals and discounts for a limited time. This has the potential to increase customer engagement by 15% and speed up sales by 15–20%.

3.  3.

    **Allowing sales teams to better focus on selling**

    Sales teams are able to better focus on selling tasks rather than administrative duties that can be offloaded by the chatbot. This can help increase conversions in a business as sales teams are able to provide higher quality interactions with potential customers and reach out to more leads. Furthermore, conversation guidance can help recommend ideas and messages to sales representatives to help tailor to the customer and improve their sales pitches.

    After sales, customer service can also be assisted by chatbots by sending follow-up messages and collecting feedback. This will help sales teams to help improve customer satisfaction.

Here we will demonstrate how to develop a simple telegram chatbot using the SnatchBot platform.

To begin, please visit [https://​snatchbot.​me/​](https://snatchbot.me/) and register for a free account.

After you are done, login to your account and you should be directed to your dashboard with a navigation sidebar on the left. Click on “My Bots” on the sidebar as shown in Fig. [10.2](#606044_1_En_10_Chapter.xhtml_Fig2) to manage your chatbots.![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig2_HTML.png)

A screenshot of the Snatch Bot window. The dashboard is selected from the left pane. The dashboard on the right pane displays that a total of 214 messages were exchanged in the last 7 days. An arrow highlights the My Bots option in the left pane.

Fig. 10.2

Click on my bots

This page will allow you to see all your bots.

Click on “Create Bot” as shown in Fig. [10.3](#606044_1_En_10_Chapter.xhtml_Fig3) to create your first bot.![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig3_HTML.png)

A screenshot of the Snatch Bot window with My Bots selected from the left pane. An arrow highlights the Create Bot option on the top right side of the right pane.

Fig. 10.3

Click on create bot

Now click on “Blank Bot” as shown in Fig. [10.4](#606044_1_En_10_Chapter.xhtml_Fig4).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig4_HTML.png)

A screenshot displays the create bot window listing the templates for a data importing bot and a customer support bot, along with a blank bot. An arrow highlights the blank bot option.

Fig. 10.4

Click on blank bot

Decide on a name for your bot, write a description, select your language of choice, and upload a profile photo for your bot as shown in Fig. [10.5](#606044_1_En_10_Chapter.xhtml_Fig5).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig5_HTML.png)

A cropped screenshot displays the bot options with a designated space for uploading an image on the left and field entries for name, description, and language on the right. The name is a required field.

Fig. 10.5

Fill in name

Now that the bot has been created, we will need to develop the chat interface.

Click on “Add new interaction/Plugin” as shown in Fig. [10.6](#606044_1_En_10_Chapter.xhtml_Fig6) to create the opening message.![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig6_HTML.png)

A screenshot of the Snatch Bot window with the build option selected from the left pane. The right pane lists a demo bot with the option to add a new interaction or plugin.

Fig. 10.6

Add interaction

On this page, select the “Bot Statement” option, name the interaction “Welcome,” and click “Add” as shown in Fig. [10.7](#606044_1_En_10_Chapter.xhtml_Fig7).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig7_HTML.png)

A cropped screenshot of the add new interaction list with 12 listed interactions and 5 plugins. The bot statement is selected from the interactions. The interaction name is entered as welcome.

Fig. 10.7

Add bot statement

Type in a message in the message box, shown in Fig. [10.8](#606044_1_En_10_Chapter.xhtml_Fig8), you would like the customer to see. For example, you could craft a message saying “Hello welcome to XYZ store, we are a business that sells sneakers. How may I help you?”![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig8_HTML.png)

A screenshot displays the bot message menu with options for the following, along with a field entry for the message. Prior responses, custom variables, attributes, chat bubbles, embed media, arithmetic operations, logic operations, and interaction. The text-to-speech option is off.

Fig. 10.8

Add message

In this example, let us assume the customer wants to know about the latest sneakers you have in stock. To do that, you will need to craft a response and create a connection.

Let us create a new response by clicking on “Add new interaction / plugin” again to create another response, just like how the Welcome statement was created.

Once again, select the “Bot Statement” option, name the interaction “Response,” and click “Add.”

Write a response such as “Our latest sneaker additions in March are the Adidas NMD 360 shoes and the Nike Air Max 270.”

Now that you have crafted a response, you will need to set up a connection.

Go back to “Welcome” (Fig. [10.9](#606044_1_En_10_Chapter.xhtml_Fig9)).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig9_HTML.png)

A screenshot of the Snatch Bot window with the build option selected from the left pane. The welcome option with 3769015 bot statements is selected from the demo bot menu on the right pane.

Fig. 10.9

Click on welcome

In the tabs shown in Fig. [10.10](#606044_1_En_10_Chapter.xhtml_Fig10), select “Connections.”![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig10_HTML.png)

A screenshot displays the connections menu with the checkbox selected for displaying quick replies in one scrollable line under the quick reply option.

Fig. 10.10

Select connections tab

Type in a quick reply option such as “See New Arrivals” and click on the “+” button to add the quick reply. A prompt will ask you whether you would like to add a new connection to your quick reply. Click on “Yes” to proceed. You will see the dialog below in Fig. [10.11](#606044_1_En_10_Chapter.xhtml_Fig11).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig11_HTML.png)

A screenshot of the add connection window with if response to this interaction, contains any part, and response selected as the field entries for item, condition, and interaction, respectively.

Fig. 10.11

Add quick reply

Under Item, select “Response to this interaction.” Under condition, select “contains (any part).” Under interaction, select “Response.” Click ”Add Quick Reply” as shown in Fig. [10.11](#606044_1_En_10_Chapter.xhtml_Fig11).

Congrats! you have created your first chatbot!

Now let us deploy it on telegram.

Download telegram.

Create an account.

Go to telegram web at [https://​web.​telegram.​org/​](https://web.telegram.org/)

Type BotFather in the search bar shown in Fig. [10.12](#606044_1_En_10_Chapter.xhtml_Fig12).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig12_HTML.png)

A cropped screenshot of the Telegram messenger list displays 27 messages received from an account named Lightening Risk Update.

Fig. 10.12

Telegram search bar

Click on the start button, and you now will see the prompts in Fig. [10.13](#606044_1_En_10_Chapter.xhtml_Fig13).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig13_HTML.png)

A screenshot of a chat displays the bot named Bot Father listing all the prompts like new bot, my bots, and my games, along with prompts for edit bots and bot settings, after introducing itself on activating it by typing start.

Fig. 10.13

Create new bot

Type /new bot.

Type the name of your telegram bot, e.g., “XYZ store.”

Type the unique telegram username for your bot, and this will be how people can find your bot publicly on telegram.

Copy the token shown in Fig. [10.14](#606044_1_En_10_Chapter.xhtml_Fig14).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig14_HTML.png)

A screenshot of a chat with the bot named Bot Father displays the user prompting for a new bot and Bot Father assisting him with the name and token to access the H T T P A P I key of the new bot created by the user.

Fig. 10.14

HTTP API key

Go back to the SnatchBot webpage.

Click on channels.

Click on telegram as shown in Fig. [10.15](#606044_1_En_10_Chapter.xhtml_Fig15).![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig15_HTML.png)

A screenshot of the Snatch Bot window with the channels option selected from the left pane. The demo bot on the right pane lists the following applications. Facebook, Slack, other A P I, email, Skype, Webchat, Twilio, Line, Viber, and Telegram. Webchat is enabled in the list.

Fig. 10.15

Set up telegram bot

Scroll down to click on step 3.

Paste the Telegram API token into the text box as shown in Fig. [10.16](#606044_1_En_10_Chapter.xhtml_Fig16), and click “Deploy.”![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig16_HTML.png)

A cropped screenshot displays step 3, listing 3 points for starting a chat, using a command, and copy-pasting the token in the input field below after the successful creation of the bot. The input field reads Telegram A P I Token.

Fig. 10.16

Fill in HTTP API key

Now your bot is running live on telegram!

In this example, we have shown how a simple chatbot can be created via the SnatchBot platform. There are many more things that can be done with chatbots.

1.  1.

    Complex conversations and better insights can be enabled with the use of Natural Language Processing techniques.

2.  2.

    Live agents can be directed into the chatbot when more assistance is required.

3.  3.

    Collection and verification of personal details such as emails, phone numbers, addresses, and identity numbers.

4.  4.

    Schedule and arrange delivery dates, meetings, and other appointments.

5.  5.

    Redirect users to appropriate websites.

6.  6.

    Direct users to answers via search engines.

7.  7.

    Perform translation to a different language.

8.  8.

    Perform sales of goods and collecting payments using payment gateways.

A good use of AI chatbots can immensely benefit businesses in driving sales and shortening the sales cycles.

### 10.3.3 Product Recommender Systems

Recommendation systems are software that analyze a wide range of data collected from customers through online interactions. It can then intelligently analyze each user’s usage patterns based on this vast amount of data and provide recommendations for the goods, offers, and bargains that are most likely to appeal to them.

The algorithm powering a recommendation system takes into account things like a person’s page views, product interests, time spent on the site, and the types of pages they visit to determine what goods and categories to propose to that user.

Some systems also use language analysis, which enables them to determine which keywords will have the biggest influence when tailoring the shopping experience.

There are generally 2 main types of recommender systems [[7](#606044_1_En_10_Chapter.xhtml_CR7)]:

1.  1.

    **Content filtering**

    This is the quickest recommendation system to create. With a single user, the system may begin to study their activity and generate customized recommendations. It offers personalized recommendations based on the customer’s browsing activity.

    The most well-known examples are Netflix and Spotify, which are built on personalization algorithms that assess the content consumption of each visitor in order to recommend films, television shows, and music that correspond to their preferences.

    Content-based suggestions analyze a customer’s previous visits and purchases in order to determine which products best suit their apparent preferences.

    The disadvantage of this type of system is that it requires a large amount of constant data input and must evaluate massive amounts of data if the store has a high volume of traffic. This needs several hours of analysis, as well as repeating and revising forecasts whenever new buyers visit or the product catalog is updated.

    In addition, for such recommendation systems to be successful and beneficial to the consumer, product content must be well organized and categorized. Only then will the system be able to return the most relevant suggestions.

2.  2.

    **Collaborative filtering**

    Recommendations are generated by providing visitors with suggestions of products or items that have received high ratings from users with comparable characteristics. Instead of producing personalized recommendations based on each user’s preferences, the system functions as a bridge between similar customers. Unlike content filtering, collaborative filtering does not need the items to be categorized. However, it does need a lot of transactions from different users.

    Amazon popularized this approach, and you will identify it by the “Other customers also bought” section.

Recommender systems—whether they are using content-based, item-based, or user-based filtering methods—all have one requirement in common: their underlying algorithms require a good amount of information for them to generate a relevant product recommendation. When products are new and few customers have purchased them, the amount of information available to recommender systems can be too low to calculate a correlation and the products may not appear within recommendations. This is known as the “cold start.” It takes a time for products to warm up and generate enough data to allow recommender systems to produce relevant results.

After attaining sufficient data, we can use AI to analyze objects that are frequently bought together and recommend them to customers who have added one of the items to cart. This will help to increase the number of products sold and boost the revenue of the business.

In this example, we will be creating a recommender system based on collaborative filtering using the Online Retail dataset. The dataset can be obtained from:

[https://​archive.​ics.​uci.​edu/​ml/​machine-learning-databases/​00352/​Online Retail.​xlsx](https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx)

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaan_HTML.png)

A code line reads import panda as p d.

First, let us read the data and take a quick look at it.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaao_HTML.png)

A code reads, d f assignment operator p d dot read underscore excel left parenthesis sales underscore marketing forward slash online retail dot x l s x within double quotes right parenthesis. d f dot head left parenthesis right parenthesis. An output table lists the invoice number, stock code, description, quantity, invoice date, unit price, customer i d and country.

We are only interested in the InvoiceNo, StockCode, Description, and Quantity, so let us filter it out.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaap_HTML.png)

A code reads as follows. d f underscore baskets assignment operator left bracket left bracket invoice number within single quotes comma stock code within single quotes comma description within single quotes comma quantity within single quotes. d f underscore baskets dot head left parenthesis right parenthesis.

Now we will convert the dataset into a sparse matrix, listing the items purchased in each transaction using pandas’s pivot table.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaq_HTML.png)

An output lists columns for the following, along with the wrongly coded. Description, purple flock dinner candles, 50s Christmas gift bag large, Dolly girl beaker, I love London mini backpack and rucksack, 9-drawer office tidy, oval wall mirror diamante, red spot gift bag large, and set 2 tea towels I love London.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaar_HTML.png)

A code prepares a dataset for training a machine learning model by splitting it into training and testing sets. X underscore train and X underscore test are feature matrices for training and testing, respectively. Y underscore train and y underscore test are target variables for training and testing, respectively.

### 10.3.4 Recommending via Pairwise Correlated Purchases

One simple way to recommend products frequently purchased together is to use correlation to identify objects which are often purchased together in the same transaction. When two objects are frequently purchased together, the correlation score would be high. On the other hand, the correlation score would be low if they are not frequently purchased together. In this example, we can further filter results to have a minimum correlation of 0.3 to filter out weak correlations.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaas_HTML.png)

A code reads, def get underscore recommendations left parenthesis df, item, threshold = 0.3 right parenthesis colon. It helps generate a set of product recommendations and a matrix of items purchased, containing product recommendations.

By querying for the WHITE HANGING HEART T-LIGHT HOLDER, we can see that GIN ![$$+$$](images/606044_1_En_10_Chapter/606044_1_En_10_Chapter_TeX_IEq2.png)  TONIC DIET METAL SIGN and FAIRY CAKE FLANNEL ASSORTED COLOUR have a high correlation score of 0.8 and would make a great recommendation.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaat_HTML.png)

An output displays the description and correlation with 8 rows and corresponding values.

However, using correlations in this manner will only tell us about the relationships between two items. In order to find a third recommendation when pairs of items were purchased together, we will need to group the itemsets together and there will be many pairings. Another way we can identify prominent recommendations is by association rule mining.

Association rules are “if-then” statements, which help to show the probability of relationships between data items, within large data sets in various types of databases.

Association rule mining is the process of engineering data into a predictive feature in order to fit the requirements or to improve the performance of a machine learning model. The Apriori Algorithm is an algorithm used to perform association rule mining over a structured dataset.

An itemset is a set of items in a transaction. An itemset of size 3 means there are 3 items in the set. In general, it can be of any size, unless specified otherwise.

Association Rule

*   Forms: X => Y.

*   X associated with Y.

*   X is the “antecedent” itemset, and Y is the “consequent” itemset.

*   There might be more than one item in X or Y.

In order to select the interesting rules out of multiple possible rules from this small business scenario, we will be using the following measures:

*   Support

    Support is an indication of how frequently the item appears in the dataset. For example, how popular a product is in a shop.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaau_HTML.png)

A textbox reads, the support for combination A and B would be, - P left parenthesis A B right parenthesis or P left parenthesis a right parenthesis for Individual A.

*   Confidence

    Confidence is an indication of how often the rule has been found to be true. It indicates how reliable the rule is. For example, how likely is it that someone would buy toothpaste when buying a toothbrush.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaav_HTML.png)

A textbox reads, in other words, confidence is the conditional probability of the consequent given the antecedent, - P left parenthesis B pipe A right parenthesis, where P left parenthesis B pipe A right parenthesis = P left parenthesis A B forward slash P, left parenthesis A right parenthesis.

*   Lift

    Lift is a metric to measure the ratio of the confidence of products occurring together if they were statistically independent. For example, how likely is another product purchased when purchasing a product, while controlling how popular the other product is.

    A lift score that is smaller than 1 indicates that the antecedent and the consequent are substitutes of each other. This means that the occurence of the antecedent has a negative impact on the occurence of the consequent. A lift score that is greater than 1 indicates that the antecedent and consequent are dependent to each other, and the occurrence of antecedent has a positive impact on the occurrence of consequent. A lift score that is smaller than 1 indicates that the antecedent and the consequent are substitute each other that means the existence of antecedent has a negative impact to consequent or vice versa.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaw_HTML.png)

A textbox reads, consider an association rule if A then B. It has a rule as well.

*   Conviction

    Conviction score is a ratio between the probability that one product occurs without another while they were dependent and the actual probability of one product’s existence without another. It measures the implied strength of the rule from statistical independence, for example, if the (oranges) ![$$\rightarrow $$](images/606044_1_En_10_Chapter/606044_1_En_10_Chapter_TeX_IEq3.png)  (apples) association has a conviction score of 1.5; the rule would be incorrect 1.5 times more often (50% more often) if the association between the two were totally independent.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaax_HTML.png)

A textbox reads, the conviction score of A to B would be defined as colon - left parenthesis 1 - support left parenthesis b right parenthesis forward slash left parenthesis 1 - confidence left parenthesis A to B right parenthesis.

Using this small example in Fig. [10.17](#606044_1_En_10_Chapter.xhtml_Fig17), we can calculate the support, confidence, and lift of a rule.![](images/606044_1_En_10_Chapter/606044_1_En_10_Fig17_HTML.png)

A table titled example database has columns for transaction I D, milk, bread, butter, beer, and diapers. It lists 5 such transactions.

Fig. 10.17

Example transaction database

For example, for the rule {milk, bread} => Butter, we can calculate the following measures:

*   Support ({milk}) = 2/5 = 0.4

*   Support ({milk, bread}) = 2/5 = 0.4

*   Confidence ({milk, bread} => Butter)= 1/2 = 0.5

*   Lift ({milk, bread} => Butter) = (1/2) / (2/5) = 1.25

We can find multiple rules from this scenario. For example, in a transaction of milk and bread, if milk is bought, then customers also buy bread.

In the following example, we will mine for good association rules to identify good recommendations by analyzing the data.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaay_HTML.png)

A code reads, import numpy an np. d f underscore associations = left parenthesis d f underscore items greater than equal to 1 right parenthesis dot astype left parenthesis n p dot int right parenthesis.

We will use a small support of 0.02 as the data is sparse since there are many transactions and many item options for our customers to purchase. A confidence threshold of 0.5 is set so that we select good associations.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaz_HTML.png)

A code reads as follows. from mlxtend dot frequent underscore patterns import apriori, space, enter association rules. item = apriori left parenthesis d f underscore associations, use underscore colnames = true, space enter, min underscore support = 0.02 right parenthesis item dot head left parenthesis, right parenthesis. It is followed by an output table with two column headers and five rows.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaaa_HTML.png)

An output lists data for the following. Antecedents, support, consequent, support, confidence, lift, leverage, and conviction.

From the earlier analysis, we can see that people who purchase ALARM CLOCK BAKELIKE RED tend to also purchase ALARM CLOCK BAKELIKE GREEN. Thus, it might be meaningful to consider creating discounted variety packs for alarm clocks to encourage more purchases.

Additionally, we are able to recommend other similar products to help the customer pick better products across relevant searches. This could help raise customer satisfaction by allowing them to products that would better suit their needs.

In this example, we will implement a text-based search engine

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaab_HTML.png)

A code reads, import pandas as pd. d f = p d dot read underscore excel left parenthesis double inverted comma Sales underscore marketing forward slash online retail dot xlsx double inverted comma right parenthesis.

In this example, we will search for products with descriptions similar to the “WHITE HANGING HEART T-LIGHT HOLDER.” To do this, we will convert all the descriptions found in the dataset into a document embedding using the flair library and compare it against the document embedding of “WHITE HANGING HEART T-LIGHT HOLDER.”

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaac_HTML.png)

A code reads, from flair dot embeddings import word embeddings, from flair dot data import sentence import torch.

First, we need to convert all the descriptions in the dataset to embeddings.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaad_HTML.png)

A code to generate a set of product recommendations using item-based collaborative filtering. It returns the recommendations with pandas data frame containing the recommendations.

Now let us get the document embedding of “WHITE HANGING HEART T-LIGHT HOLDER.” We will use cosine similarity to identify the top 5 most similar descriptions. In this case, we can see that the “RED HANGING HEART T-LIGHT HOLDER” and “PINK HANGING HEART T-LIGHT HOLDER” are other possible relevant items that the user could be interested in.

![](images/606044_1_En_10_Chapter/606044_1_En_10_Figaaae_HTML.png)

Code to create an example sentence and then embed the sentence with our document embedding

Through various uses such as lead scoring, recommendation systems, and chatbots, artificial intelligence is able to help streamline and optimize sales processes, bringing in increased productivity and profit for businesses.

**Exercises**

1.  1.

    List the different roles and responsibilities of the sales team.

2.  2.For each stage of the sales cycle below, explain how making improvements to each stage will impact the sales process.

    *   Prospecting

    *   Making contact

    *   Qualifying leads

    *   Lead nurturing

    *   Making an offer

    *   Handling objections

    *   Closing a sale

    *   Delivering

3.  3.

    List three different challenges that sales departments face.

4.  4.

    For each of the challenges listed in 2, identify one way that artificial intelligence could potentially be used to alleviate the problem.

5.  5.

    Develop a chatbot that helps answer customer queries and direct the flow of conversation to different sales teams.

    Assume that you work in a business that sells beauty products. The company sells skincare, body wash, shampoo, and makeup products targeted for people of different age groups and gender.

    In this exercise, try to use what you have learned so far to develop a chatbot that can:

    *   Direct potential buyers to the relevant sales team.

    *   Help answer frequently asked questions to potential customers.

    *   Schedule meetings with salespeople.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_11](https://doi.org/10.1007/978-981-99-4558-0_11)

# 11. AI in Marketing

Teik Toe Teoh^([1](#606044_1_En_11_Chapter.xhtml_Aff5) [ ](#606044_1_En_11_Chapter.xhtml_ContactOfAuthor3)) and Yu Jin Goh^([2](#606044_1_En_11_Chapter.xhtml_Aff6) [ ](#606044_1_En_11_Chapter.xhtml_ContactOfAuthor4))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe Teoh (Corresponding author)Email: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)Yu Jin Goh (Corresponding author)Email: [yujin_g1995@hotmail.com](mailto:yujin_g1995@hotmail.com)

> **Learning Outcomes**
> 
> *   Understand the roles and responsibilities of marketing departments.
>     
>     
> *   Be able to explain the differences in roles between sales and marketing teams.
>     
>     
> *   Identify ways that artificial intelligence can be applied to marketing.
>     
>     
> *   Develop artificial intelligence solutions for customer segmentation and identify word which brands are associated with.

## 11.1 Introduction to Marketing

Marketing is the process of attracting potential clients to a company’s products or services. The overarching purpose of marketing is to persuade customers to buy a product or service by communicating the benefits it can bring. Market research helps businesses determine their target audience and understand their needs. Based on their research, marketing teams will develop a marketing strategy to formulate the 4Ps of marketing: Product, Pricing, Promotion, and Place.

The marketing department is tasked with cultivating interest for the company’s products and is also responsible for creating and maintaining the image of a company. The scope of marketing teams includes:

1.  1.

    **Brand image and perception**

    Brand image is the customer’s impression about a brand and is developed over time. Customers’ perceptions of a brand are formed based on their experiences and interactions with the brand. These interactions can occur in a variety of ways, not just through the purchase or use of a product or service.

    When a consumer makes a purchase, he or she is also purchasing the image associated with the product or service offered. Therefore, brands need to be distinctive, positive, and immediately recognizable. Brand communication, such as product packaging, advertisements, word-of-mouth marketing, and other forms of promotion, can also be used to bolster the brand’s reputation.

2.  2.

    **Market research**

    Market research provides critical information essential to understand your market and competitive landscape. Knowing how your target audience views your business is important in expanding your business. It can provide insights to better engage with them, analyze our performance compared to the competition, and highlight the way forward. All these insights will lead to better product development, return on advertising, customer satisfaction, and lead generation.

3.  3.

    **Developing and disseminating promotional content**

    Content marketing provides answers to audience inquiries while also fostering relationships, enhancing conversions, and generating leads. Customers are more likely to do business with a company if they feel confident that they are dealing with industry experts. Thus, content marketing is a great way to prove your brand’s knowledge and credibility in your niche. Content marketing can help build trust in your brand while imparting useful information that will enable the reader to make a wiser choice when making a purchase.

4.  4.

    **Tracking trends and monitoring competition campaigns**

    Keeping up with the latest trends helps to generate more original ideas and knowing which trends are popular might help you produce similar content and remain relevant. By monitoring and analyzing these trends, marketing teams can identify ways to improve, reach, and engage the target audience better. To stay ahead of the competition, it is important to pay attention to the latest industry trends and find out how to implement them into your own firm.

    Understanding the competition will enable businesses to better anticipate the innovations of rivals and strategize how to respond to them. Keeping an eye on the competition can also help avoid making poor business choices. Furthermore, we can avoid making mistakes by learning from their failures.

5.  5.

    **Performing optimization of marketing campaigns**

    Improving marketing campaigns can be done in a variety of ways such as working on search engine optimization, improving content scores, identifying better target audiences, etc. Through search engine optimization, we can improve online traffic and increase the reach of products and services to a greater number of people. This will allow us to generate more leads which will ideally increase sales.

    Content scoring enables us to evaluate and measure the potential of a piece of content by monitoring the performance of prior individual content pieces in terms of lead generation and conversion. Improving the quality of content is pivotal to the success of marketing campaigns and can help improve engagement with the audience.

### 11.1.1 Sales vs Marketing

Sales and marketing teams seem to have many similar goals, such as getting more leads, turning those leads into new customers, and making as much money as possible. While these two departments must cooperate to successfully achieve their objectives, there are a few key differences.

1.  1.

    Objectives: Marketing focuses on generating interest in your business’s products or services, while sales teams aim to convincing potential customers to make their purchases.

2.  2.

    Methods: Sales teams generally contact leads using more personal interactions such as trade show networking, face-to-face meetings, cold calling, and retail interaction. Marketing strategies typically utilize a more impersonal approach, such as print and TV advertising, social media marketing, email marketing, search engine optimization (SEO), and digital marketing.

3.  3.

    Scope: Sales performance indicators are oriented toward hitting short-term quotas, while marketing objectives usually focus on long-term big-picture targets.

4.  4.

    Responsibilities: Sales teams are responsible for selling existing products and services. Whereas marketing teams may be included in the product development process through providing insights gained from market research and translating that into product properties which would appeal to a target demographic.

5.  5.

    Tools: Sales departments manage the sales cycle, organize communication with leads, and prioritize tasks through the use of CRM software (customer relationship management). On the other hand, marketing departments mainly utilize marketing automation software to manage their digital and email marketing campaigns, as well as track marketing-qualified leads.

## 11.2 Artificial Intelligence in Marketing

These days, artificial intelligence and machine learning are at the forefront of the advertising world. This is primarily due to the fact that such technologies provide an opportunity to transform marketing tools and datasets into valuable marketing insights, which would help a company increase its return on investment. When it comes to content marketing, a company risks losing its edge in the market if it does not implement marketing solutions using artificial intelligence.

AI enables organizations to extract insights from online activity about their followers, which helps them to target more relevant content and advertisements to the appropriate audiences. Furthermore, machine learning and natural language processing can help us gather insights about what customers are looking for and analyze the content they have posted on their social media profiles.

The use of AI may also enable marketing teams to reply quickly to these clients while still being relevant and helpful though suggested responses. Blog posting and content creation can also be assisted by AI though generating ideas and creating initial drafts for marketing teams to vet through and improve on. It can also analyze consumer behavior, engagement, and sentiment to assist future marketing decisions. By responding to consumer posts in real time and tailoring its marketing to those customers, the incorporation of AI into marketing has the potential to provide more customized experiences for the company’s customers.

Ways that AI is Changing Marketing:

1.  1.

    Lead Generation

2.  2.

    Customer Segmentation

3.  3.

    Content Creation

4.  4.

    Personalized website experiences

5.  5.

    Competition Analysis

6.  6.

    Brand Analysis

7.  7.

    Market Basket Analysis

## 11.3 Applications of AI in Marketing

### 11.3.1 Customer Segmentation

Customer segmentation is the process of splitting customers into smaller groups which contain similar kinds of people for the purpose of marketing.

Customer segmentation operates under the premise that marketing efforts would be better served if they targeted particular, smaller groups with messages relevant to those customers and encourage them to purchase something.

Additionally, companies also hope to obtain a deeper understanding of their consumers’ tastes and demands, so as to determine what each client segment values most. This information would help to target their marketing materials more precisely to the relevant groups.

When determining customer segmentation practices, many factors are considered such as demographic, geographic, psychographic, and behavioral attributes.

The dataset we will be using can be obtained from the link [[3](#606044_1_En_11_Chapter.xhtml_CR3)]:

[https://​www.​kaggle.​com/​datasets/​vjchoudhary7/​customer-segmentation-tutorial-in-python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

This dataset contains information about the customers who visit a specific supermarket mall. Information about their spending habits is collected from membership card sign ups and spending habits. The spending score is assigned to customers based on known customer behaviors according to their preferences and purchasing data. Our task here is to provide the marketing team with insights about the different customer groups and characterize their spending habits for targeted advertising campaigns.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaaa_HTML.png)

A set of program codes imports the O S, pandas, numpy, seaborn, matplot, reads the sales market of a mall, renames the annual income and spending score, and prints the number of observations, columns, and missing values in the dataset.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaab_HTML.png)

A code snippet. The output obtained from a program reads the observations, columns, and missing values in the dataset with a table listing the customer I D, gender, age, annual income, and spending score.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaac_HTML.png)

A set of program codes imports the customer I D in the axis and gives the caption as Summary Statistics of Numeric Variables.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaad_HTML.png)

A program code. Open angular bracket, pandas, dot, i o, dot, formats, dot, style, dot, Styler at 0 x 1 8 1 3 d 5 d a 8 2 0, close angular bracket.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaae_HTML.png)

A set of program codes prints the gender as women if i = female, else men. It selects the types of objects and sets the caption as Summary Statistics of Categorical Variables.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaaf_HTML.png)

A program code reads the following. Open angular bracket, pandas, dot, i o, dot, formats, dot, style, dot, Styler at 0 x 1 8 1 5 e d c 7 e b, close angular bracket.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaag_HTML.png)

A set of program codes imports the mat plot and seaborn from the library. It creates a subplot with multiple plots and plots histograms for all columns.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figa_HTML.gif) Four histograms compare the gender as men and women, age, annual income, and spending scores based on the customer ID.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaah_HTML.png)

A set of program codes prints the customer as gender if i = women else prints men, imports the K-means algorithm, plots the clusters of customers, calculates silhouette average, and prints the number of clusters, silhouette score, Best silhouette score, and Recommended number of clusters.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaai_HTML.png)

The output of the K-means clustering program. It prints the number of clusters with their respective silhouette score, Best silhouette score, and Recommended number of clusters.

It seems like the algorithm recommends 6 clusters based on the silhouette score. Let us plot our clusters with respect to the original features to visualize how it is clustering the data.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaaj_HTML.png)

A set of program codes defines the K Means algorithm, and plots the K Means cluster, based on the Spending Score and Annual Income of genders and ages. It assigns the axis as Spending Score and the axis as Annual Income.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figb_HTML.gif) A scatter plot of annual income versus spending score. It plots six clusters of data points for cluster 0, cluster 1, cluster 2, cluster 3, cluster 4, and cluster 5 randomly throughout the graph. Clusters 2 and 4 overlap with each other.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figc_HTML.gif) Two scatter graphs. A. gender versus spending score. B. Age versus spending score. Both plots have six clusters of data points for cluster 0, cluster 1, cluster 2, cluster 3, cluster 4, and cluster 5\. Graph A plots the clusters at the top and bottom while B plots randomly throughout the graph.

It seems that 6 clusters express the data well. 5 clusters seem distinct when using the Annual income attribute, but when looking at the Age attribute, the center cluster of clusters 2 and 4 could be split further into 2 more distinct clusters. Let us plot the two attributes out.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaak_HTML.png)

A set of program codes defines the range of the best cluster member and plots the scatter graph by Annual Income and Age. It labels the x-axis as Annual Income and the y-axis as Age.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figd_HTML.gif) A scatter plot of age versus annual income. It plots six clusters of data points for cluster 0, cluster 1, cluster 2, cluster 3, cluster 4, and cluster 5 randomly throughout the graph.

Thus we can cluster our customers into 6 types:

Cluster 0:

young and low income (high spending score)

Cluster 1:

old and high income (low spending score)

Cluster 2:

old and middle income (average spending score)

Cluster 3:

young and high income (high spending score)

Cluster 4:

young and middle income (average spending score)

Cluster 5:

old and low income (low spending score)

In this example, we have demonstrated how to perform customer segmentation based on their attributes. Through this, we are able to better profile the different types of customers and characterize their spending habits for marketing teams to understand their audience profiles better and create better targeted advertisements. For example, we could create promotion campaigns for daily needs to entice specifically older people to visit by aiming for volume since they spend lesser. On the other hand, we could focus on promoting lifestyle products to younger customers that may be more expensive but attractive as they are more willing to spend.

### 11.3.2 Analyzing Brand Associations

In this example, we will try to identify words that people associate with a particular brand in comparison to others. This helps to identify differentiating features that make up the brand identity and also helps marketers understand how effective their campaigns for brand awareness are. We will achieve this by training a Logistic Regression model to differentiate brands from one another and identify the words that carry the most weight to identify a particular brand.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaal_HTML.png)

A set of program codes imports the T f i d fTransformer, train test split, Logistic Regression, confusion matrix, balanced accuracy score, Count Vectorizer, stop words, and word tokenize from respective libraries.

Let us import the dataset.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaam_HTML.png)

A program code. Line 1\. reviews equals p d, dot, read, underscore, c s v, open parenthesis, open double quotation, Sales, underscore Marketing, slash, car, underscore, 5, underscore, brands, dot, c s v, close double quotation, close parenthesis. Line 2\. reviews, dot, head, open parenthesis, close parenthesis.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaan_HTML.png)

The imported dataset displays the unnamed, rating, car year, brand name, and date with their reviews.

Now we will prepare the brand labels by mapping brands to integer classes.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaao_HTML.png)

A set of program labels maps the brand and enumerates the reviews based on brand name and brand labels.

We will next drop all empty reviews.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaap_HTML.png)

A program code reads the following. reviews, dot, drop n a, open parenthesis, subset, equals, open square bracket, open single quotation mark, review, close single quotation mark, close square bracket, comma, in place, equals, True, close parenthesis.

Drop all tokens with numbers in them as they usually do not describe a brand well.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaaq_HTML.png)

A set of program codes drops all the tokens with numbers by reviewing the processed text and applying the lambda rule.

We will also predict and drop nouns as we are interested in words that can define a brand apart from its products and services.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaar_HTML.png)

A set of program codes predicts and drops the nouns by reviewing the processed text and applying the lambda rule. It tokenizes the row based on the tags.

Now we will need to remove the stopwords, brand_name, lowercase the words, and use CountVectorizer to count the occurrence of each word. Then we can split the data into the training and testing sets.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaas_HTML.png)

A set of program codes removes the stop words, brand names, and lowercase words, uses Count Vectorizer to count the occurrence of each word, and splits the data into the training and testing sets.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaat_HTML.png)

A program code reads the following. n p, dot, unique, open parenthesis, y underscore train, comma, return underscore counts equals True, close parenthesis.

Let us check the class counts.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaau_HTML.png)

A program code reads the following. n p, dot, unique, open parenthesis, y, underscore, train, comma, return, underscore, counts, equals, True, close parenthesis.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaav_HTML.png)

A program code of two lines defines the array of 0, 1, 2, 3, and 4 and d types as integer 64, array of 4839, 4895, 3436, 6454, 5926, and d type as integer 64.

It looks relatively balanced. Now we will apply TF-IDF to extract the importance of the terms and train the model.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaaw_HTML.png)

A set of program codes applies the T F-I D F to extract the importance of the terms, trains the model, and prints the Accuracy of a simple linear model with T F I D.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaax_HTML.png)

A program code reads the following. Line 1\. Accuracy of a simple linear model with T F-I D F is, ellipses, 29.52%.

It looks like we can classify the brand with 30% accuracy, which is higher than 20% for 5 brands. Keep in mind that we have removed most of the easily differentiating words such as brand-specific products and items. Now let us see which words are more correlated with a particular brand.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaay_HTML.png)

A set of program codes finds the words that have the same relationships with a particular brand by mapping and labeling.

![](images/606044_1_En_11_Chapter/606044_1_En_11_Figaaz_HTML.png)

The output of a program displays the most correlated words of the brands Audi, Lexus, Infiniti, B M W, and Mercedes Benz.

For the top words, we can identify descriptive words that people associate with the brand.

Audi is more associated with words such as turbo and supercharged.

Lexus is more associated with words such as quiet, smooth, and luxurious.

INFINTI is more associated with words such as intelligent, spacious, and dependable.

BMW is more associated with words such as ultimate and convertible.

Mercedes-Benz is more associated with words such as safest, modern, and sophisticated.

**Exercises**

1.  1.

    List at least three different roles and responsibilities of marketing departments.

2.  2.List the differences between sales teams and marketing teams for each of the following points:

    *   Objectives

    *   Methods

    *   Scope

    *   Responsibilities

    *   Tools used

3.  3.

    Identify three different challenges that human resource departments face.

4.  4.

    For each of the challenges listed in 3, identify one way that artificial intelligence could potentially be used to alleviate the problem.

5.  5.

    Predict a marketing lead score for potential term deposit customers for a bank.

    We will utilize this dataset [[1](#606044_1_En_11_Chapter.xhtml_CR1)]:

    [https://​www.​kaggle.​com/​datasets/​janiobachmann/​bank-marketing-dataset](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset)

    This dataset consists of information collected about various leads that were previously contacted and whether or not they eventually opened up a deposit account.

    In this exercise, try to use what you have learned so far to develop a model that can provide a marketing lead score to help marketers identify suitable potential customers for targeted advertising.

6.  6.

    Perform customer segmentation on automobile customers.

    We will utilize this dataset [[2](#606044_1_En_11_Chapter.xhtml_CR2)]:

    [https://​www.​kaggle.​com/​datasets/​akashdeepkuila/​automobile-customer](https://www.kaggle.com/datasets/akashdeepkuila/automobile-customer)

    This dataset consists of information collected about various automobile customers.

    In this exercise, discard the segmentation grouping provided and try to use what you have learned so far to develop a model that can segment the customers into different groups for better targeted marketing.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_12](https://doi.org/10.1007/978-981-99-4558-0_12)

# 12. AI in Supply Chain Management

Teik Toe Teoh^([1](#606044_1_En_12_Chapter.xhtml_Aff5) [ ](#606044_1_En_12_Chapter.xhtml_ContactOfAuthor3)) and Yu Jin Goh^([2](#606044_1_En_12_Chapter.xhtml_Aff6) [ ](#606044_1_En_12_Chapter.xhtml_ContactOfAuthor4))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe Teoh (Corresponding author)Email: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)Yu Jin Goh (Corresponding author)Email: [yujin_g1995@hotmail.com](mailto:yujin_g1995@hotmail.com)

> **Learning Outcomes**
> 
> *   Understand the roles and responsibilities of supply chain departments.
>     
>     
> *   Be able to explain the various segments of the supply chain cycle.
>     
>     
> *   Be able to list examples of supply chain models.
>     
>     
> *   Be able to define what is the bullwhip effect.
>     
>     
> *   Be able to list potential causes of variation in quantity ordered.
>     
>     
> *   Recommend ways to reduce the bullwhip effect.
>     
>     
> *   Identify ways that artificial intelligence can be applied to supply chain management.
>     
>     
> *   Develop artificial intelligence solutions for demand forecasting, automating quality assurance, predicting delivery time, and optimizing deliveries.

## 12.1 Introduction to Supply Chain Management

### 12.1.1 Supply Chain Definition

A supply chain is an interrelated series of processes within a firm and across different firms covering the entire chain of supply and operations from raw materials to the end customer [[4](#606044_1_En_12_Chapter.xhtml_CR4)].

Supply chain management is a set of approaches utilized to efficiently integrate suppliers, manufacturers, warehouses, and stores, so that merchandise is produced and distributed in the right quantities, and at the right time, in order to minimize system-wide costs while satisfying service level requirements.

By optimizing the supply chain, businesses can reduce extra expenses and expedite product delivery to consumers. This is accomplished by maintaining tighter control over internal inventories, internal manufacturing, distribution channels, sales, and vendor stocks.

Supply chain cycle as shown in Fig. [12.1](#606044_1_En_12_Chapter.xhtml_Fig1) consists of 5 operations which are planning, sourcing, manufacturing, delivering, and returning.![](images/606044_1_En_12_Chapter/606044_1_En_12_Fig1_HTML.png)

A diagram represents the supply chain cycle. The processes include Planning, Sourcing, Manufacturing, Delivering, and Returning.

Fig. 12.1

The supply chain cycle

1.  1.

    **Planning**

    The supply chain management (SCM) process often begins with planning to align supply with customer and production expectations. Companies are required to forecast their future demands for the availability and quantity of raw materials required at various points in the SCM process, as well as the capabilities and constraints of relevant equipment and the number of workers required. Large organizations frequently rely on Enterprise Resource Planning (ERP) system modules to aggregate data and develop these plans.

2.  2.

    **Sourcing**

    Effective SCM operations rely primarily on reliable supplier relationships. Sourcing requires collaborating with suppliers to obtain the necessary raw materials for the production process. A corporation may be able to plan ahead and collaborate with a supplier to procure goods. However, several businesses have distinct sourcing requirements. Typically, SCM sourcing involves ensuring:

    *   The raw materials satisfy the manufacturing requirements necessary for the manufacture of commodities.

    *   The prices paid are in accordance with market expectations.

    *   Due to unforeseen situations, the provider has the ability to send emergency supplies.

    *   The supplier has a track record of on-time high-quality product delivery.

        When businesses are working with perishable commodities, supply chain management is very crucial. When sourcing materials, businesses should consider lead time and a supplier’s ability to meet those requirements.

1.  3.

    **Manufacturing**

    Supply chain management revolves around the company’s ability to create something new out of raw materials through the application of energy, time, and other resources. This final product is the end result of the manufacturing process, although it is not the last step in supply chain management.

    The manufacturing procedure can be subdivided into tasks such as assembly, testing, inspection, and packing. During the production process, a company must be cautious of waste and other controllable elements that may result in deviations from the plans. For instance, if a company uses more raw materials than intended and sourced for due to a lack of employee training, the organization must address the issue or revisit the previous stages of SCM.

2.  4.

    **Delivering**

    Once things are produced and sales are completed, a business must deliver them to customers. Distribution is frequently viewed as an important factor to the organization’s brand image since the customer has not yet interacted with the product at this point. An organization with excellent SCM procedures has reliable logistical resources and distribution channels to guarantee the timely, risk-free, and cost-effective transport of goods. This includes having a backup distribution method or multiple distribution methods in the event that one source of transportation is temporarily unavailable.

3.  5.

    **Returning**

    The management of the supply chain finishes with support for product and customer returns. It is bad when a client must return a product and is worse when the return is due to an error on the company’s side. This procedure is referred to as reverse logistics, and the organization must have the capacity to handle returned products and appropriately issue refunds. Regardless of the reason for a return, be it a product recall or customer dissatisfaction, the return has to executed and the underlying issue has to be rectified.

    Many view customer returns as a form of contact between the customer and the business. However, the communication between businesses to determine the cause of a defect is crucial to the success of the customer return process. Without addressing the root cause of a customer return, subsequent returns are likely to continue.

### 12.1.2 Types of Supply Chain Models

Supply chain management differs from company to company. Every organization’s SCM process is shaped by its own set of objectives, limitations, and advantages. Typically, there are six primary models a firm can utilize to direct its supply chain management activities.

*   **Continuous Flow Model**

    This model, which is one of the more classic supply chain strategies, is frequently best suited for mature industries. The continuous flow approach relies on a company manufacturing the same product again and anticipating minimal volatility in consumer demand.

*   **Agile Model**

    This model is ideal for businesses whose demand is unpredictable or whose products are made to order. This approach promotes adaptability, as a company may at any time have a special need and must be prepared to pivot accordingly. This model is usually suited for a product with a short life cycle to have rapid turnovers.

*   **Fast Model**

    A business seeks to capitalize on a trend, produce goods rapidly, and ensure that all products are sold before the trend ends when using a fast chain model.

*   **Flexible Model**

    The flexible model is most effective for seasonal businesses. Some businesses may have substantially higher demand requirements during peak season, while others may have minimal volume requirements. A flexible form of supply chain management facilitates the ramping up or winding down of production.

*   **Efficient Model**

    For businesses operating in industries with extremely slim profit margins, the most efficient supply chain management technique may provide a competitive advantage. This comprises the optimal utilization of equipment and machinery, as well as the management of inventories and processing of orders.

*   **Custom Model**

    If none of the aforementioned models meet a company’s demands, it can always choose for a custom model. This is typically the case in highly specialized businesses with stringent technological standards, such as the automobile industry.

### 12.1.3 Bullwhip Effect

The various parties in the supply chain such as customers, suppliers, manufacturers, and merchants have minimal power over the supply chain, yet their activities have an impact on everyone else [[1](#606044_1_En_12_Chapter.xhtml_CR1)]. As these parties attempt to respond to demand changes, ripple effects propagate down the supply chain. This effect is known as the bullwhip effect. This phenomenon was named after the movement of a bullwhip, in which a slight wrist movement results in a considerably bigger, uncontrolled movement at the whip’s end.

The bullwhip effect occurs in a supply chain when each party steadily escalates an originally tiny increase in demand, causing the demand to spiral out of control. Each participant in the supply chain overcompensates for this demand with excess demand for raw materials, which results in higher output, erroneous demand forecasting, and uneven inventory.

### 12.1.4 Causes of Variation in Orders

*   **Structural**

    *   **Order batching**: To keep things simple, members of the supply chain may round their orders up or down, or they may wait until a given date to place an order which makes forecasting demand challenging.

    *   **Promotion**: Discounts, promotions, and other special offers have an impact on ordinary demand and can lead to erroneous estimates as buyers try to adjust their usual forecasting metrics for these deals.

    *   **Long lead time**: If replenishment merchandise takes a long time to reach the seller, it will not be in sync with demand and will hinder the seller’s ability to meet client demands.

*   **Behavioural**

    *   **Shortage gaming**: When upstream inventory becomes low, retailers and suppliers order substantially higher quantities and build up their own supplies to ensure they can satisfy demand, often harming the entire supply chain in the process.

    *   **Over reaction to backlog**: Meeting client demands frequently necessitates extra options, such as in-store pickups and direct-from-vendor shipments. The supply chain may become more complex as a result of these various requirements, which may also raise the pressure to have supplies on hand. Overstocking may result from trying to ensure a supply of all possible choices.

    *   **Fear of empty stock**: Members of the supply chain may fear having an empty stock and losing customers as a result. Under high demand, they may place excessive orders and cause a bullwhip effect.

### 12.1.5 Reducing the Bullwhip Effect

The bullwhip effect is exacerbated because supply chain stakeholders lack a comprehensive understanding of why buyers are raising demand. Improving chain-wide visibility can help everyone understand the context of demand shifts. For example, the rise in orders could be attributable to a promotion, seasonal demands, or something else. Members can identify potential causes of overreactions and resolve them before the situation spirals out of control.

Having precise, current demand information is the best method to combat the bullwhip effect [[8](#606044_1_En_12_Chapter.xhtml_CR8)]. To do this, we must switch from a forecast-driven ordering system to the one that enables information sharing with supply chain partners and, hence, full awareness of actual customer demand. Kanban System, Vendor Managed Inventory (VMI), Strategic Supply Chain Partnerships, Lean Management, Real-Time Information Sharing, and Just-in-Time Inventory Replenishment System are a few of the common measures that companies around the world employ to combat the bullwhip effect and establish a demand-driven supply chain.

*   **Vendor Managed Inventory**

    VMI programs enable suppliers to obtain sales and forecast data from downstream partners in real time. In conjunction with predetermined settings such as minimum/maximum shelf presence, the data is analyzed by an algorithm for machine learning to generate replenishment recommendations. By utilizing VMI, suppliers no longer have to wait for retailers or distributors to run out of stock before replenishing. Instead, businesses can plan for a new shipment to arrive at the optimal time to avoid stockouts and excess inventory.

*   **Kanban System**

    Kanban is a tool for optimizing the supply chain that organizations can employ to increase productivity. It is a lean or just-in-time manufacturing method in which just the necessary components and stock are replenished at that time. This allows businesses to increase productivity while decreasing inventories.

*   **Strategic Supply Chain Partnerships**

    Reducing the product’s required travel distance by sourcing for local suppliers can reduce lead times and expenses. This approach is not always realistic, but it is always possible to locate dependable, swift partners that can help to reduce lead times. Strategic collaboration involves working with your partners to increase forecast accuracy, fortify connections, and head off problems before they even happen. Aligning your key performance indicators (KPIs) and other performance measurements can assist in keeping everyone on the same page. Strong collaboration is one of the most effective safeguards against the bullwhip effect, which is typically caused by fragmented inventory practices.

*   **Lean Management**

    Lean supply chain management entails minimizing waste and saving costs as a result. The lean strategy emphasizes efficient, simplified processes, and the elimination of anything that does not provide value to the customer-facing product or service. Lean supply chain management prioritizes dependability and predictability over adaptability and flexibility.

*   **Real-Time Information Sharing**

    To lessen the impact of the “bullwhip effect,” participants in the supply chain should coordinate their actions. Sharing information is very important in this case because it lets different groups work together and see more of the supply chain than just the part they control. Collaboration is of utmost importance in increasingly globalized supply chains, as items may cross international borders and pass through numerous businesses.

*   **Just-in-Time Inventory Replenishment System**

    Just-in-time inventory management ensures that inventory arrives precisely when it is required for manufacturing or to fulfill consumer demand and no earlier. The objective is to eliminate waste and improve operation efficiency. Long-term contracts with dependable suppliers are required for this to work because the primary focus is on frequency quality and not pricing. Just-in-time is an example of lean management. All components of a manufacturing or service system, including people, are integrated in just-in-time. They are interdependent and mutually dependent on producing good outcomes.

By incorporating one or more of the aforementioned methods and management philosophies, we can not only mitigate the bullwhip effect in our supply chain but also benefit from improved long-term strategic alliances.

## 12.2 Artificial Intelligence in Supply Chain Management

Artificial intelligence has many use cases in supply chain management and can bring about advancements in many segments of the supply chain [[7](#606044_1_En_12_Chapter.xhtml_CR7)]. These applications include:

1.  1.

    **Back-office automation**

    By combining conversational AI with Robotic Process Automation (RPA), labor-intensive and repetitive tasks such as document processing can be automated.

2.  2.

    **Logistics automation**

    Artificial intelligence and automated processes can also help improve supply chain logistics. Major investments in transport automation technology, such as driverless trucks, would be able to improve the efficiency and scale of our supply chain.

3.  3.

    **Warehouse automation**

    Automatic warehouse management is bolstered by AI-enabled technologies such as collaborative robots which improves efficiency, productivity, and safety of warehouses.

4.  4.

    **Automated quality checks**

    Product quality checks can be aided through the use of AI-powered computer vision systems. Since these systems do not become exhausted, they can improve productivity and accuracy in the quality assurance process. Through employing computer vision, defects can be detected automatically, thus automating and improving the quality of products.

5.  5.

    **Automated inventory management**

    Bots with computer vision and AI/ML capabilities can be used to automate repetitive operations in inventory management, such as real-time inventory scanning. Inventory scanning bots like this can also be used in retail businesses. However, before implementing such solutions, it is important to analyze their feasibility and assess their long-term benefits.

6.  6.

    **Inventory optimization**

    By examining historical demand and supply data and patterns, AI-powered systems can assist in determining ideal inventory levels.

7.  7.

    **Region-specific forecasts**

    The supply chain AI can also provide comprehensive regional demand data to assist corporate leaders in making better decisions. For example, each region has its own festivals, holidays, fashions, and so on. AI-powered forecasting systems can help customize fulfillment procedures based on region-specific requirements by employing region-specific parameters.

8.  8.

    **Bullwhip effect prevention**

    The bullwhip effect is a significant source of concern in supply chain management. This is because tiny changes at one end of the supply chain are amplified as they move upstream/downstream. By integrating data collected from customers, suppliers, manufacturers, and distributors, AI-powered forecasting solutions can help mitigate demand and supply swings to regulate the bullwhip effect. This would lead to the reduction of stockouts and backlogs.

9.  9.

    **Improved supplier selection**

    AI-enabled supplier relationship management (SRM) software can help with supplier selection based on aspects like pricing, buying history, sustainability, and so on. AI-powered systems can also assist in tracking, analyzing, and ranking supplier performance data.

10.  10.

    **Improved supplier communications**

    RPA and other AI-powered tools can also help automate typical supplier communications such as invoice sharing and payment reminders. Automation of these activities can aid in avoiding delays, such as forgetting to pay a vendor on time, which can have a detrimental impact on shipment and output.

11.  11.

    **Greener transport logistics**

    Using factors like traffic, road closures, and weather, AI-powered systems can help optimize transportation routes by reducing the distance traveled. AI can be used, for instance, to optimize vehicle routes and reduce fuel use, resulting in reduced emissions and enhanced sustainability.

12.  12.

    **Greener warehousing**

    Carbon emissions associated with excess inventory storage and transit can be minimized through employing AI in maintaining ideal inventory levels. Smart energy usage solutions can also help to reduce greenhouse gas emissions associated with warehouse energy consumption.

13.  13.

    **Route Optimization**

    Shorter and more cost-efficient routes can be found and planned using AI to help optimize and reduce the costs incurred by suggesting better routes. Real-time route suggestion can also be done to help reduce implications of road conditions such as weather and traffic jams.

14.  14.

    **Resource Allocation**

    Artificial intelligence can also help to automate resource planning requirements through taking into account the production and requirements of different segments in the supply chain such that the number of deliveries and time taken to transport logistics are minimized.

## 12.3 Applications of AI in Supply Chain Management

### 12.3.1 Demand Forecasting with Anomaly Detection

AI in demand forecasting can help to predict micro- and macro-trends used for optimizing the amount of goods to be produced and help determine the amount of raw materials to be purchased from suppliers. This will help to reduce the bullwhip effect brought about by over or under productions through generating better consumer demand and supply estimates.

Anomalous demand can also be flagged out by the system when the actual demand is significantly more or less than forecasted. This would enable managers to determine whether the effect is due to a long-term trend or a short-term spike to guide future predictions.

Through the use of AI in demand forecasting, organizations would be able to capture macro- and micro-trends in consumer behaviors quickly and accurately, as well as reduce the time needed to react to drivers of change in demand, thus bringing improved profitability to the organizations.

In this example we will use the pytrends library to extract the worldwide Google trends for sunscreen between 1 Jan 2017 to 1 Jan 2022. This will give us an estimate of the interest in a particular type of product.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaa_HTML.png)

Two snippets of codes. The first one comprises the import statements for p y trends, trend requests, and pandas. The second one sets the values of t r and extracts the worldwide Google trends for sunscreen between 1 January 2017 to 1 January 2022.

tr.interest_over_time() returns a pandas dataframe object. We will reset the index such that the index will correspond to the row number. We will print the top few rows using head to visualize what the dataframe looks like.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaab_HTML.png)

A set of 3 code snippets returns the pandas data frame object, resets the index, and lists the sunscreens by date, sunscreen, and is-partial values by reading the Sunscreen Google Trends c s v file.

As you can see, the data contains the relative number of searches for sunscreen, where 100 is the date with the highest search and 0 is the date with the least amount of searches. We can plot this to visualize what the demand looks like over time.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaac_HTML.png)

A snippet of code assigns the d f as sunscreen and plots a line graph.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figa_HTML.gif) A simulated line graph plots the relative number of searches for sunscreens. The x-axis ranges from 0 to 250, and the y-axis ranges from 0 to 100\. It plots a fluctuating curve with multiple spikes and dips, with a peak at (240, 100). Data are approximate.

From the graph, we can see that sunscreen searches are increasing over time and exhibit some form of annual seasonality, likely due to higher demands in sunscreen during summer months where the sun is the hottest within a year.

We will continue by splitting our data into training and testing, where the testing data is the last 20% of dates we extracted.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaad_HTML.png)

A snippet of code imports Simple Exponential Smoothing, mean squared error, plot, and numpy from the respective datasets and splits the data into training and testing.

Let us train our model with an additive trend and multiplicative seasonality as we observed from the data collected.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaae_HTML.png)

Two sets of codes train the model with an additive trend and multiplicative seasonality by exponential smoothing, predict the sunscreens in the winter, and plot the training and testing. The result is denoted at the bottom.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figb_HTML.gif) A simulated line graph plots the number of searches for sunscreens over time. The x-axis ranges from 0 to 250, and the y-axis ranges from 0 to 100\. It plots a fluctuating curve with multiple spikes and dips. Two solid-colored waves overlap at the end.

From the graph, it seems that our model performs relatively well. We can use this model to forecast the increase in demand for sunscreen over time. However, there are certain occasions in the year where the demand is significantly higher than our forecast.

Such instances can be flagged out through anomaly detection methods applied on our model, so that the organization can assess whether the change in trend is something to be concerned about.

In this example, we will use the Brutlag algorithm for anomaly detection to add on the Holt winters time series [[2](#606044_1_En_12_Chapter.xhtml_CR2)].

Confidence bands are bands which classify whether a data point is considered an anomaly. Data points are considered as anomalies when they go above the upper band or below the lower band. The confidence bands for the Brutlag algorithm are as follows [[2](#606044_1_En_12_Chapter.xhtml_CR2)]:![$$\displaystyle \begin{aligned} \displaystyle \begin{aligned} \hat{y}_{max_{t}} = L_{t-1} + P_{t-1} + S_{t-p} + md_{t-p}\\ \hat{y}_{min_{t}} = L_{t-1} + P_{t-1} + S_{t-p} - md_{t-p}\\ d_{t} = \gamma|y_{t} - \hat{y}_{t}| + (1 - \gamma)d_{t-p}\\ \hat{y}_{max_{t}} = \hat{y}_{t} + m(\gamma|y_{t-p} - \hat{y}_{t-p}| + (1-\gamma)d_{t-2p})\\ \hat{y}_{min_{t}} = \hat{y}_{t} - m(\gamma|y_{t-p} - \hat{y}_{t-p}| + (1-\gamma)d_{t-2p})\\ \end{aligned} \end{aligned} $$](images/606044_1_En_12_Chapter/606044_1_En_12_Chapter_TeX_Equa.png)where

*   *k* represents number of measurements in time series.

*   t represents the moment in time.

*   ![$$y_{t}$$](images/606044_1_En_12_Chapter/606044_1_En_12_Chapter_TeX_IEq1.png)  represents the predicted value of variable at moment *t*.

*   ![$$y_{t}$$](images/606044_1_En_12_Chapter/606044_1_En_12_Chapter_TeX_IEq2.png)  represents the real measured observation in moment *t*.

*   *p* represents the time series period.

*   ![$$\upalpha $$](images/606044_1_En_12_Chapter/606044_1_En_12_Chapter_TeX_IEq3.png)  represents the data smoothing factor.

*   ![$$\upbeta $$](images/606044_1_En_12_Chapter/606044_1_En_12_Chapter_TeX_IEq4.png)  represents the trend smoothing factor.

*   ![$$\upgamma $$](images/606044_1_En_12_Chapter/606044_1_En_12_Chapter_TeX_IEq5.png)  represents the seasonal change smoothing factor

*   *m* represents the scaling factor for Brutlag confidence band.

Let us begin by calculating the difference between the data points and our model’s prediction.![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaf_HTML.png)

Three snippets of codes to calculate the difference between the data points and the model’s prediction, implement the Brutlag Algorithm to find the seasonal period, seasonality component, scaling factor, upper bound, and lower bound, and form the difference table.

Let us calculate the upper and lower confidence bands.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaag_HTML.png)

A set of 2 code snippets to calculate the upper and lower confidence bands and print the difference between actual and predicted values. A table at the bottom denotes the actual, predicted, difference, U B, and L B values.

Now that we have determined the upper and lower confidence bands, we can classify each data point as either normal or an anomaly.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaah_HTML.png)

Two snippets of codes classify each data point as either normal or an anomaly and load the anomaly data of sunscreen from the given range.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaai_HTML.png)

Two snippets of codes classify each data point as either normal or an anomaly and print the data points classified as anomaly. The result at the bottom reads that 40 data points are classified as anomaly.

Now let us visualize our work so far.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaj_HTML.png)

A snippet of code plots the data points after classification as anomaly and normal, plots the Data points classified as anomaly in red and normal in green, plots brutlag confidence bands, and formats the graph.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figc_HTML.gif) A simulated line graph plots the number of searches for sunscreens over time. The x-axis ranges from 0 to 250, and the y-axis ranges from 0 to 100\. It plots four fluctuating curves with multiple spikes and dips for normal, anomaly, upper bound, and lower bound.

### 12.3.2 Quality Assurance

One of the other significant use cases of applying artificial intelligence to the supply chain is in quality assurance. Through the use of computer vision, quality assurance in the supply chain can be automated to work round the clock with good accuracy rates. This can help to reduce the number of defective products shipped out, therefore increasing customer satisfaction and strengthen brand reliability.

For this exercise, we will be using the dataset from [[5](#606044_1_En_12_Chapter.xhtml_CR5)]:

[https://​www.​kaggle.​com/​datasets/​ravirajsinh45/​real-life-industrial-dataset-of-casting-product](https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product)

The dataset will be used to detect defects in a casting manufacturing product. Casting is a manufacturing process in which a liquid material is usually poured into a mold, which contains a hollow cavity of the desired shape, and then allowed to solidify. However, casting defects may occur in these casts which are undesired irregularities formed during the metal casting process and need to be detected.

There are many types of defects in casts such as blow holes, pinholes, burr, shrinkage defects, mold material defects, pouring metal defects, metallurgical defects, etc.

The quality inspection department is in charge of ensuring the quality of the casts. However, the inspection process is carried out manually and is a very time-consuming process which is subjected to human error and is not 100% accurate as well. Thus we will create a model to classify between acceptable casts and defective casts automatically.

These all photos are top view of a submersible pump impeller. The dataset contains the total 7348 image data in total. These all are the size of (300*300) pixels gray-scaled images. In all images, data augmentation has already been applied.

There are mainly two categories:

1.  1.

    Defective

2.  2.

    Ok

The data have been split with the following distribution:

train: deffront has 3758 images and okfront has 2875 images

test: deffront has 453 images and ok_front has 262 images

In this example, we will apply transfer learning by using the weights of some other model previously trained on a separate task. We will achieve this by training only the last few layers of our model. Transfer learning is effective in training models with small datasets as it uses pre-trained features from other big datasets and simply finetunes the network for the new task. This works because the features learned by CNNs on larger datasets are able to capture a variety of descriptive features that are sufficient to describe the data, and thus we can simply train the last layer to classify between the defective samples and the normal samples.

We will begin by importing the relevant packages and visualizing the datasets used for training.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaak_HTML.png)

Two code snippets import the relevant packages, visualize the datasets used for training by supply chain and casting data, and set the titles as okay sample and defective sample.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figd_HTML.gif) Two contour graphs trace an image of an okay sample and a defective sample. Both exhibit circular discs with a hole in the center. The defective sample is darker than the okay sample.

As you can see, there are tiny dents in the defective sample that differentiates it from the okay samples. We will train our convolutional neural network to differentiate between the two. To do that, we will first have to create our data generators.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaal_HTML.png)

Two snippets of codes, along with their respective outputs. The codes train and test the data generators of similar batch sizes by supply chain and casting data. The output at the top denotes 6633 images found. The bottom output denotes 715 images.

In this case we will be finetuning the Xception network trained original on ImageNet.

We need to specify the input shapes for the images we will feed the model and set include_top to False as we want to include other layers to the end the Xception model to be trained on our own data.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaam_HTML.png)

A snippet of code specifies the input shapes for the images, sets the included top to False, and includes the other layers to the end of the Xception model.

In this case we will set the xcept.layers to not be trainable as we want to preserve the already trained weights. We will just add additional layers to the end for the classification task.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaan_HTML.png)

A snippet of code sets the layer dot trainable value as false at the top. It adds additional layers to the end.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaao_HTML.png)

A line of code reads, model dot summary with parentheses. A table at the bottom details the layer, output shape, and parameters. The following values are denoted at the bottom. Total parameters, 54416425. Trainable parameters, 33554945\. Non-trainable parameters, 20861480.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaap_HTML.png)

A snippet of code sets the Train epochs, steps per epoch, validation dataset, and validation steps. The results of step loss, validation loss, validation accuracy, and accuracy are denoted at the bottom.

As you can see, the model is able to predict the dataset well with up to 97.76% accuracy. Let us plot the loss and accuracy graphs.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaq_HTML.png)

A snippet of code imports s n s, plots, and plots the graph by labeling the x-axis as epochs, and y-axis as metrics, and the legend as train loss and v a l loss.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Fige_HTML.gif) A line graph is labeled Loss plots metrics versus Epochs. It plots two decreasing trends for train loss and validated loss. The training loss has a peak at (1, 12), while the validate loss has its peak at (1, 2). Data are approximate.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaar_HTML.png)

A snippet of code imports subplots and plots the graph by labeling the x-axis as epochs, and y-axis as metrics, and the legend as train accuracy and v a l accuracy.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figf_HTML.gif) A line graph is labeled Accuracy plots metrics versus Epochs. It has two increasing trends for train accuracy and validated accuracy. Both have their peak at (10, 0.95). Data are approximate.

### 12.3.3 Estimating Delivery Time

In order to allocate resources efficiently, supply chain managers have to be able to estimate the time required to transfer one resource or product from one place to another. Underestimating the time required to deliver a resource may lead to delays down the supply chain and overestimating the time required would lead to inefficient resource allocation. Thus it is important for supply chain managers to be able to monitor and predict how long their deliveries would take. Artificial intelligence is able to take into account information from a multitude of sources in order to accurately predict the delivery time, so that supply chain managers can plan accordingly. In this example, we will develop a model to predict the delivery time for food deliveries from the restaurant to the delivery location.

The dataset that we will be using will be taken from this link [[3](#606044_1_En_12_Chapter.xhtml_CR3)]:

[https://​www.​kaggle.​com/​datasets/​gauravmalik26/​food-delivery-dataset?​select=​train.​csv](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset?select=train.csv)

Let us begin by importing the packages required and the data.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaas_HTML.png)

A set of lines of code imports the p d, n p, geodesic, train test split, random Forest Regressor, grid search C V, r 2 score, and mean absolute error.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaat_HTML.png)

A snippet of code and a table at the bottom. The code reads the supply chain train c s v file. The table lists the I D, delivery person, age, ratings, restaurant latitude, longitude, location latitude, delivery location longitude, order date, time of order, and pick time, along with other details.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaau_HTML.png)

A table denotes the continuation of previous data. It provides the details of the type of order, type of vehicle, multiple deliveries, Festival, City, and Time taken. A text at the bottom denotes 45593 rows by 20 columns.

Now we will perform some feature engineering by converting the latitude and longitude values of the restaurant and delivery location into a distance metric using the geodesic distance. We will also need to format our data accordingly such that the time taken is a float and strip the prefix for the weather conditions column.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaav_HTML.png)

A snippet of code converts the latitude and longitude values of the restaurant and delivery location into a distance metric by geodesic distance, formats the data by time taken as a float, and strips the prefix for the weather conditions.

Next, we will need to drop columns that would not be helpful in predicting the time taken for the delivery to happen.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaw_HTML.png)

A snippet of code to drop the columns of Time ordered, Time Order picked, Delivery person I D, I D, Order Date, Restaurant latitude, Restaurant longitude, Delivery location latitude, and Delivery location longitude.

Here we will format our data into the appropriate types.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaax_HTML.png)

A snippet of code to format the data into the appropriate types. The data frames include vehicle condition, delivery person age, and delivery person ratings.

Non-numerical variables will need to be converted into dummy variables to indicate the presence or the absence of a particular condition. For example, in sunny weather, we will have a True value in the Sunny column and False in the Windy, Stormy, Cloudy, Fog, and Sandstorms columns.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaay_HTML.png)

A line of code reads the following. d f = p d dot get underscore dummies open parenthesis d f close parenthesis.

Now we will need to format our dataset into features and labels, as well as split it into training and testing.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaz_HTML.png)

A snippet of code formats the datasets in x and y for time taken in minutes and splits into training and testing.

Let us train our model and evaluate its performance.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaaa_HTML.png)

A snippet of code trains the model, evaluates its performance by Random Forest Regressor, and obtains the result.

Great, we were able to get a high regression score of 0.825 and our model has an average error of 3.1 minutes in prediction.

### 12.3.4 Delivery Optimization

Delivery optimization helps identify the most time and cost-effective way to get from point A to point B by choosing the most effective delivery routes.

More complex optimization algorithms help businesses fill orders while taking into account things like driver schedules, available hours, total stops, fulfillment estimates, and legal requirements. The fastest or cheapest route is not the focus of the optimization. Finding a path that effectively and adequately takes into account all of the relevant factors is the goal.

In this example, we will demonstrate how we can optimize supply chains by determining how many croissants should be delivered to each café from each bakery in Manhattan [[6](#606044_1_En_12_Chapter.xhtml_CR6)]. We will achieve this by minimizing the Wasserstein loss, otherwise known as the Earth mover’s distance.

We will be using the Python Optimal Transport package for this task [[6](#606044_1_En_12_Chapter.xhtml_CR6)].

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaab_HTML.png)

Two snippets of codes import o t and install POT, imports n p, plot, time, and o t.

The data that we are using was extracted through a Google maps query for bakeries and cafés in Manhattan. Fictional production and sales values were synthesized that both add up to the same number of croissants. The file can be downloaded from [[6](#606044_1_En_12_Chapter.xhtml_CR6)]:

[https://​github.​com/​PythonOT/​POT/​blob/​master/​data/​manhattan.​npz?​raw=​true](https://github.com/PythonOT/POT/blob/master/data/manhattan.npz?raw=true)

In this case the solution will be generated by finding the Earth mover’s distance. The Earth mover’s distance is the minimum cost incurred to convert one distribution (production of croissants) into another (consumption of croissants) when provided a cost matrix.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaac_HTML.png)

A snippet of code imports the load from the supply chain of Manhattan and prints the Bakery production, Cafe sale, and Total croissants. The outputs are denoted at the bottom.

Let us plot the location and the quantities supplied/demanded on the map. Larger circles will represent larger quantities demanded/supplied.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaad_HTML.png)

A snippet of code to plot the map, label the bakeries and cafes, and provide the title as Manhattan Bakeries and Cafes. The output at the bottom reads 0.5, 1.0, Manhattan Bakeries and cafes.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figg_HTML.gif) A Google Earth map spots the Bakeries and Cafes in Manhattan in two different colored dots.

We will now compute the cost matrix between the bakeries and the cafés, which will be the transport cost matrix. The ot.dist will return the squared Euclidean distance between the locations. It can also return other distance metrics such as the Manhattan distance. This cost matrix can also be populated using other methods such as the estimated delivery timings from the earlier example or even a fusion of metrics.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaae_HTML.png)

A set of lines of code plots the map, and defines the font size, font weight, h a, and v a. The title is set as Manhattan Bakeries and Cafes. It computes the transport cost matrix between the bakeries and the cafes.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figh_HTML.gif) Two images. 1\. A Google Earth map spots the Bakeries and Cafes in Manhattan in two different colored dots. 2\. A heat map labeled cost matrix plots bakeries versus cafes in different color gradients. A scale ranges from 0 to 200000.

The red cells in the matrix image show the bakeries and cafés that are further away and thus more costly to transport from one to the other, whereas the blue ones show those that are closer to each other, with respect to the squared Euclidean distance.

Now let us find the solution by using ot.emd.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaaf_HTML.png)

A snippet of code finds the solution for bakery production and cafe production by using o t dot e m d and prints the time in seconds. The output is denoted at the bottom.

Now let us visualize the solution. The thick lines should show the larger amounts of croissants that need to be transported from one bakery to another.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaag_HTML.png)

A snippet of code plots the matrix and the map by giving the title of the map as Manhattan Bakeries and Cafes and computes the cost matrix between the bakeries and Cafes.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figi_HTML.gif) Two figures. 1\. A map spots the Bakeries and Cafes in Manhattan in numerics. The numbers are linked by solid lines. 2\. A Transport matrix of bakeries versus cafes plots the cell values in different colors. Maximum cells have a value of 0.

We can calculate the minimized loss value for comparison as well.

![](images/606044_1_En_12_Chapter/606044_1_En_12_Figaaah_HTML.png)

A snippet of code calculates the minimized loss value for comparison and prints the Wasserstein loss of E M D.

**Exercises**

1.  1.

    List three different roles and responsibilities of supply chain departments.

2.  2.For each stage of the supply chain cycle below, explain how making improvements to each stage will impact the supply chain.

    *   Planning

    *   Sourcing

    *   Manufacturing

    *   Delivering

    *   Returning

3.  3.

    List three examples of supply chain models and state its benefits.

4.  4.

    Define the bullwhip effect.

5.  5.

    List three potential reasons for variations in quantity ordered.

6.  6.

    Provide three solutions to reduce the bullwhip effect.

7.  7.

    Identify three different challenges in supply chain management.

8.  8.

    For each of the challenges listed in 7, identify one way that artificial intelligence could potentially be used to alleviate the problem.

9.  9.Perform demand forecasting using google trends data for a few products:

    *   Beanies

    *   Tote bags

    *   Bicycles

    Observe the differences between the trends of the products and determine what kind of trend and seasonality suits them better.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_13](https://doi.org/10.1007/978-981-99-4558-0_13)

# 13. AI in Operations Management

Teik Toe Teoh^([1](#606044_1_En_13_Chapter.xhtml_Aff5) [ ](#606044_1_En_13_Chapter.xhtml_ContactOfAuthor3)) and Yu Jin Goh^([2](#606044_1_En_13_Chapter.xhtml_Aff6) [ ](#606044_1_En_13_Chapter.xhtml_ContactOfAuthor4))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe Teoh (Corresponding author)Email: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)Yu Jin Goh (Corresponding author)Email: [yujin_g1995@hotmail.com](mailto:yujin_g1995@hotmail.com)

> **Learning Outcomes**
> 
> *   Understand the roles and responsibilities of operations departments.
>     
>     
> *   Explain the steps performed in business process management.
>     
>     
> *   Explain the steps performed in Six Sigma.
>     
>     
> *   Identify ways that artificial intelligence can be applied to operations management.
>     
>     
> *   Develop artificial intelligence solutions for predicting root causes, predicting machine failures, and performing process automation.

## 13.1 Introduction to Operations Management

Operations management (OM) is the management of business execution in order to achieve the highest level of planning within an organization. It is concerned with converting materials and labor into goods and services as efficiently as feasible in order to increase an organization’s profit. The operations management team strives to achieve the maximum net operational profit feasible by balancing costs and income.

Operations management is concerned with the use of assets such as workers, resources, appliances, and technology. Operations managers acquire, expand, and supply commodities to clients based on client wants and the company’s capabilities.

Operations management is responsible for a variety of critical organizational decisions. Some examples are determining the scale of manufacturing factories, project administration procedures, and maintaining the information technology infrastructure. Other operational difficulties include inventory level management, which includes business process levels and raw material purchases, quality control, manual handling, and maintenance standards.

### 13.1.1 Business Process Management

Business process management is a practice where you evaluate, optimize, and automate your business processes [[2](#606044_1_En_13_Chapter.xhtml_CR2)]. Business process management must be done regularly as processes in order to continuously improve processes to increase the operational efficiency.

The lifecycle of business process management includes five steps as shown in Fig. [13.1](#606044_1_En_13_Chapter.xhtml_Fig1):

1.  1.Design and analyze ideas for how to improve and optimize the process.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig1_HTML.png)

    A cycle diagram represents the cycle of processes under business process management. The processes include design, modeling, execution, monitoring, and optimization.

    Fig. 13.1

    Business process management [[5](#606044_1_En_13_Chapter.xhtml_CR5)]

2.  2.

    Model how the changes would impact the process and the entire organization.

3.  3.

    Execute your new processes using software that allows you to easily create and edit them.

4.  4.

    Monitor and control your processes to ensure that they are working properly.

5.  5.

    Optimize and refine your implementation continuously.

In certain instances, it is preferable to re-engineer your business processes rather than making incremental improvements. This implies that you are beginning over by recreating your business procedures from scratch. Sometimes, new technologies can help to simplify this task and make it easier than current operational processes.

### 13.1.2 Six Sigma

Six Sigma is a management method to help improve the quality of goods and services by identifying issues with the current processes. Six Sigma aims to achieve less than 3.4 inadequacies or inefficiencies across one million opportunities.

DMAIC is the most widely used tool for implementing the Six Sigma methodology. It works to improve manufacturing processes in 5 easy steps as outlined in Fig. [13.2](#606044_1_En_13_Chapter.xhtml_Fig2):![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig2_HTML.png)

An illustration represents the following elements around Six Sigma. Control, define, measure, analyze, and improve.

Fig. 13.2

Six sigma [[6](#606044_1_En_13_Chapter.xhtml_CR6)]

Define – Measure – Analysis – Improvement – Control

*   **Define**: Determine the issue with a certain manufacturing process and how it might be improved. Identify the appropriate tools or resources to employ.

*   **Measure**: Quantify the performance of the process. This could help to figure out the best way forward to improve performance.

*   **Analysis**: Analyze the process to find out what was done wrong or could be improved.

*   **Improvement**: Identify solutions and determine the best option forward.

*   **Control**: Make small changes across each new process so that results can be easily comparable against previous results to determine if things are getting better or not.

### 13.1.3 Supply Chain Management (SCM) vs. Operations Management (OM)

Supply chain management and operations management are two areas that are closely related, and some executives in both fields are well-versed in both [[4](#606044_1_En_13_Chapter.xhtml_CR4)]. There are discrepancies in what each type of executive handles, including the fact that they supervise different parts of the organization. If you are strong at organizing, transmitting, and managing information, either field could be a good fit for you.

The following are some of the differences between supply chain management and operations management [[4](#606044_1_En_13_Chapter.xhtml_CR4)]:

*   **Management of Force vs. Management of Functions**

    Supply chain management is mostly about managing the flow of goods and services. Operations management, on the other hand, is mostly about managing operations or functions.

*   **Concerns Within Company vs. Outside Company

    Supply chain management is primarily concerned with events that occur outside of the company or trade, such as the delivery of products to appropriate areas, the acquisition of materials, and so on, whereas operations management is primarily concerned with what occurs within a business or trade.

*   **Supply vs. Process**

    Supply chain management manages the supply or movement of goods and products, whereas operations management manages the process of goods and products.

*   **Evaluation vs. Planning**

    The majority of supply chain management time is spent on appraising, which is analyzing and approving distributors based on qualitative and quantitative criteria, and on negotiable contracts, which is creating contracts between parties. In contrast, the majority of time in operations management is spent planning, directing, arranging, and executing.

*   **Supply Chain Activities vs. Development Activities**

    The supply chain management process involves the design, planning, execution, control, and monitoring of all supply chain activities. The operation management process includes planning, coordinating, and directing work, which leads to increased development.

*   **Reduction in Operating Costs vs. Increase in Revenue**

    Supply chain management benefits include lower operational expenses, increased cash flow, reduced risk, improved quality control, and so on. Operations management benefits include increased revenue, engaged employees, improved customer happiness, improved product quality, and so on.

*   **Difference in Objectives**

    The primary goals of supply chain management are to increase the total value generated, improve overall organizational performance, effectively regulate inventories, and so on, whereas the primary goals of operations management are leveraging organizational resources to develop products, services, or goods, boosting customer satisfaction, and providing things of desired quality on schedule.

## 13.2 Artificial Intelligence in Operations Management

Artificial intelligence can be used to increase the efficiency of business operations in many ways through efficiently utilizing data for predicting events. This can help operation managers reduce the amount of repetitive work done by staff or deliver insights that can help reduce costs in the organization. Some examples of how artificial intelligence can be applied to business operations are as follows:

1.  1.

    **Predicting operational failures**: This can help flag out aberrations and allow the organization to avoid critical catastrophes. Such AI-enabled systems should be able to monitor the materials, machines, and equipments in order to predict potential failures. Furthermore, they can also be extended to systems that interact with customers such as orders and supply–procurement.

2.  2.

    **Automating repetitive processes**: As a result of outsourcing the mundane to “smart” technologies, the workers can focus on more value-adding jobs and the unit can run more efficiently with fewer personnel.

3.  3.

    **Predict causes of failures**: Common issues that often occur can be fed into these intelligent algorithms that can help recommend the best way to tackle incidences that occur during operations.

4.  4.

    **Improving product quality checks**: Product defects in the manufacturing process can be reduced through the use of AI to flag out anomalies in the quality checking process by utilizing past data to train models to detect defects, thus improving the quality of the manufacturing process.

## 13.3 Applications of AI in Operations

### 13.3.1 Root Cause Analysis for IT Operations

Root cause analysis is an iterative, questioning strategy used to investigate the cause-and-effect links of a fundamental problem.

When a problem occurs, we are only able to observe the problem’s symptoms. The symptoms must be mapped to a root cause by asking a series of exploratory questions and executing a battery of diagnostic tests. This is comparable to how a physician links a symptom, such as a fever, to its underlying cause, such as a viral infection.

IT operations receive numerous service incidents from users every day. These incidences usually describe only the symptoms seen by the user. IT operation engineers will need to investigate the issue further and uncover more symptoms. This process requires analyzing the symptoms in order to identifying the underlying cause as specifically as possible.

For example, symptoms might be a user observing a message stating, “We are unable to save your changes. Please contact the administrator.” This might be due to having no disk space in the database. Time is required for the IT operations staff to find out the root cause, and this process of investigation can impact resolution times significantly. This may require the help of other experts, which could be the developers or the product vendor which could lengthen resolution times. AI can help here by observing the symptoms and helping to make a data-driven guess on what the root cause might be, thus helping staff to fix the root causes faster. In this example, we will build an AI model that can help predict the root cause of the problems faced using features extracted from logs.

The data we will be using is called root_cause_analysis.csv. It can be obtained from [[1](#606044_1_En_13_Chapter.xhtml_CR1)]:

[https://​www.​kaggle.​com/​datasets/​aryashah2k/​datasets-in-it-ops-applied-ai](https://www.kaggle.com/datasets/aryashah2k/datasets-in-it-ops-applied-ai).

This data describes the symptoms observed for various problems reported by users and are gathered by IT operation engineers. Each symptom is a separate attribute with values containing either one if the symptom is seen or zero when it is not. The symptoms are CPU load, memory load, delays, and whether some of these specific error codes were seen in the log files. The root cause attribute is the target variable that contains classes of root causes.

This example uses a simple set of symptoms. However, in real-life scenarios, there can be numerous symptoms. Symptoms can be further classified based on where they are observed. For example, was the CPU load at the load balancer or a single micro-service? Text mining can also be used to extract symptoms from broad text.

We will begin by loading up the dataset and preprocess it to make it ready for machine learning consumption.

First we load the CSV into a Pandas dataframe using the read_csv method. We then print the data types and contents of the dataframe to check if the loading happened successfully.

Next, we need to convert data to formats that can be consumed. In this case, the root cause is in text which needs to be converted into an integer. We will use the label encoder from Scikit-learn to transform the root cause into an integer. We then separate the features into X and labels into Y.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaaa_HTML.png)

A snippet of code for importing the necessary libraries, loading the data file into a Pandas data frame, and exploring the data loaded.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaab_HTML.png)

A sample output of a code denotes the data types of I D, C P U load, memory load, delay, errors from 1000 to 1003, and root cause, along with a table representing the values of the mentioned labels.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaac_HTML.png)

A snippet of code for converting input data to formats that can be used by M L algorithms. It converts Pandas data frame to a numpy vector, extracts the feature variables X and target variable Y, and prints the shape of the feature and target variables.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaad_HTML.png)

A sample output of a code denotes the shape of feature variables, (1000, 7) and the shape of the target variable, 1000.

Let us create a decision tree model to predict the root cause based on the symptoms. Decision tree models allow us to trace the various conditions that may lead to the error observed. To illustrate this with a simpler example, we will set the max_depth to 3 and visualize the trained model.

For testing, we will set aside 20% of the records to be used to evaluate our models.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaae_HTML.png)

A snippet of code imports the training and testing datasets, cross-validation score, and decision tree classifier. It prints the accuracy score and plots a tree diagram at the end.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaaf_HTML.png)

A sample output reads the accuracy score as 73.50%.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figa_HTML.png)

A tree diagram represents a set of 800 samples divided into a group of 478 and 322 with different values and a condition where x is less than or equal to 0.5\. Both branches are divided into 2 sub-branches, followed by 2 more sub-branches under each.

With a depth of 3, the tree is able to isolate certain cases of NETWORK DELAYS very well. In the leaf node where the gini coefficient is 0.039 and the training samples containing classes of [3, 0, 148], these cases are defined when DELAY is True, but both CPU_LOAD and MEMORY_LOAD are False. This makes sense as the error is not caused by the computer, but rather a network issue.

In the example above, we restricted the model to only a depth of 3 for simple visualization. But because of that, it can only look at 3 binary features. We will now remove the restriction and perform k-fold cross validation to estimate the expected accuracy of the trained model. K-fold cross validation trains 5 models with 5 different splits of the data. Once it is done, we can calculate the average accuracy over the 5 models for a reliable estimate of the model’s performance when deployed.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaag_HTML.png)

A snippet of code imports the decision tree classifier and prints the accuracy score for training sets X and Y.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaah_HTML.png)

A sample output reads the accuracy score as 84.10%.

We see that the model can achieve an accuracy of 84.10% with the test data. Now that we have the model setup, let us train it with our split.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaai_HTML.png)

A snippet of code imports the decision tree classifier and prints the accuracy score for testing sets X and Y.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaaj_HTML.png)

A sample output of a code represents an accuracy score of 86.00%.

Our current model predicts 86% of the test set correctly. Now we will demonstrate how this model can be used to predict root causes.

Now that we have developed a Root Cause Analysis model, we can use it to predict the cause for a new incident. When a new incident happens, we can identify the symptoms of the incident and populate the related feature variables here, like CPU load, memory load, delays, and error codes.

These features are then passed to the model’s prediction function which will return a class prediction for the root cause. The class will then be translated into the underlying root cause, wherein this case would be either DATABASE_ISSUE, MEMORY, or NETWORK_DELAY.

In the below example, we demonstrate that when CPU_LOAD is high and when ERROR_1003 appears, it is likely due to a MEMORY issue. This could help IT operations staff quickly try to isolate the problem by looking into the server’s memory.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaak_HTML.png)

A snippet of code for the prediction of the C P U load, memory load, delay, and error codes 1000, 1001, 1002, and 1003\. It denotes the values of the mentioned labels at the top in the form of 0 and 1.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaal_HTML.png)

A rectangular block denotes the text memory inside the square brackets.

Through this example, we have demonstrated how AI can be used to help identify the root causes of issues in IT operations. This can be further improved by monitoring more features of the system and feeding in more accurate features that can better describe the issues faced by the system.

Improved root cause analysis could potentially help speed up the time taken to resolve issues in IT operations as staff are able to identify and fix the problem quicker.

### 13.3.2 Predictive Maintenance

Predictive maintenance software employs data science and predictive analytics to forecast when a piece of equipment will break, allowing remedial maintenance to be arranged before the problem occurs. The goal is to plan maintenance at the most convenient and cost-effective time, allowing the equipment’s lifespan to be maximized to the greatest extent possible, but before the equipment is impaired.

Predictive maintenance solutions often have an underlying architecture that includes data acquisition and storage, data transformation, condition monitoring, asset health evaluation, prognostics, a decision support system, and a human interface layer.

Nondestructive testing methods such as acoustic, corona detection, infrared, oil analysis, sound level measurements, vibration analysis, and thermal imaging predictive maintenance, which measure and gather operations and equipment real-time data via wireless sensor networks, are examples of predictive maintenance technologies. These measures and predictive maintenance machine learning techniques, such as the classification approach or the regression approach, are used by predictive maintenance service providers to discover equipment weaknesses.

In this example, we will develop a predictive maintenance model for the Air Pressure system (APS) in Scania trucks. The dataset can be obtained here [[7](#606044_1_En_13_Chapter.xhtml_CR7)]:

[https://​www.​kaggle.​com/​datasets/​uciml/​aps-failure-at-scania-trucks-data-set](https://www.kaggle.com/datasets/uciml/aps-failure-at-scania-trucks-data-set).

This collection is made up of data obtained from large Scania vehicles in normal use. The system under consideration is the Air Pressure System (APS), which produces pressured air for use in various truck tasks such as braking and gear changes. The datasets’ positive class consists of component failures for a given APS system component. Trucks in the negative class have failed for reasons unrelated to the APS. The data is a subset of all accessible data chosen by specialists.

For proprietary reasons, the data attribute names have been anonymized. It is made up of both single-number counters and histograms made up of bins with varying conditions. Histograms typically feature open-ended conditions at each end. For example, if we measure the ambient temperature “T,” the histogram might be characterized as having four bins.

The properties are as follows: class, anonymized operational data, and so on. The operational data has an identifier and a bin id, such as “Identifier Bin.” There are 171 attributes in all, 7 of which are histogram variables. “na” represents missing values.

The steps already applied for preprocessing the data in aps_failure_training_set_ processed_8bit.csv and aps_failure_test_set_processed_8bit.csv are as follows:

1.  1.

    Replace missing fields such as “na” with NaN.

2.  2.

    Map binary-valued column “class” to { ![$$-$$](images/606044_1_En_13_Chapter/606044_1_En_13_Chapter_TeX_IEq1.png) 1,1} instead of 1 and 0 for neural network models that use the hyperbolic tangent function, tanh(), as the activation function. 

3.  3.

    Fill missing fields using a K-nearest neighbors estimate of the fancyimpute Python package for training and test data separately.

4.  4.

    Normalize feature columns to zero mean, unit variance in training data. Apply normalization coefficients calculated for training data to test data.

5.  5.

    Clip feature columns to [ ![$$-$$](images/606044_1_En_13_Chapter/606044_1_En_13_Chapter_TeX_IEq2.png) 1, 1] to dampen the effect of outliers.

6.  6.

    Lower the precision of the data so that each value can fit in a single byte. Before this step, all fields were in the [ ![$$-$$](images/606044_1_En_13_Chapter/606044_1_En_13_Chapter_TeX_IEq3.png) 1, 1] range and were of np.float32 dtype. After this step, they are in the [ ![$$-$$](images/606044_1_En_13_Chapter/606044_1_En_13_Chapter_TeX_IEq4.png) 0.9921875, 0.9921875] range.

Let us begin by importing the data.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaam_HTML.png)

A snippet of code imports the confusion matrix, balanced accuracy score, and logistic regression. It reads the training and test datasets from the c s v files.

The company has determined that the cost incurred for calling in an unnecessary maintenance check is $10 and the cost incurred for a truck breakdown is $500\. Let us calculate the current cost incurred by the company without implementing a maintenance prediction system.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaan_HTML.png)

A snippet of code defines the values of cost 1 and cost 2, makes the prediction, and prints the cost of checking all the trucks every day, the cost of not checking the trucks, and the minimum cost.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaao_HTML.png)

A sample output of a code denotes the following data. The cost of checking all trucks every day is 187500 dollars. The cost of not checking trucks is 156250 dollars. The minimum cost is 156250 dollars per 16000 truck days.

According to what we have calculated, the cost incurred by the company would be 156250 dollars for not checking any trucks, fixing them only after a breakdown. Using AI to predict the possibility of a breakdown occurring, we can try to reduce the cost incurred to maintain the truck fleet.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaap_HTML.png)

A snippet of code to print the test accuracy of the test data sets x and y.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaaq_HTML.png)

A sample output of a code represents an accuracy score of 98.9500%.

In this case we have developed a model that can predict with 98.95% accuracy. This looks great, but in actual fact, regular accuracy may not represent the data well as there are more cases of no breakdowns than breakdowns. Instead, we should use the balanced accuracy score metric which calculates the accuracy score for each class and averages them so that all classes get an equal weightage.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaar_HTML.png)

A snippet of code prints the number of operational truck days, the number of breakdowns, and the balanced accuracy score.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaas_HTML.png)

A sample output of a code denotes the following values. Number of operational truck days, 15625\. Number of breakdowns, 375\. Balanced accuracy score, 83.5861%.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaat_HTML.png)

A snippet of code makes the prediction, calculates the cost, and prints the cost in dollars per truck days.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaau_HTML.png)

An output reads the cost is 61460 dollars per 16000 truck days.

With the current model, we have been able to decrease the cost of operations from 156250 down to 61460 per 16000 truck-days.

Knowing that the data is imbalanced with 59 times more cases of no breakdown than breakdowns, the model would be biased to predict that there is no breakdown. Thus, we can try to reduce this effect by applying SMOTE to create more samples of the under-represented class by creating more synthetic samples through interpolating between features of breakdowns.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaav_HTML.png)

A snippet of code for oversampling the training sets X and Y using SMOTE and storing the values in X train 2 and Y train 2.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaaw_HTML.png)

A snippet of code for printing the balanced accuracy score, calculating the cost based on the confusion matrix, and printing the cost as dollars per truck days.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaax_HTML.png)

A sample output of a code denotes the following values. The balanced accuracy score is 95.3696%. The cost is 16470 dollars per 16000 truck days.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaay_HTML.png)

A snippet of code prints the cost saving in percentage.

![](images/606044_1_En_13_Chapter/606044_1_En_13_Figaaz_HTML.png)

A sample output of a code denotes the cost savings in percent = 89.4592%.

After accounting for class imbalance, we were able to further reduce the cost down to 16470 dollars per 16000 truck-days. Through this example, we have demonstrated that a model trained for predictive maintenance is able to reduce the operational cost by 89.45%.

### 13.3.3 Process Automation

Operations can be further streamlined through the use of AI by process automation. Instead of having humans to perform mundane and repetitive tasks, we can automate these tasks through the use of robotic process automation.

Robotic process automation (RPA) is a technology that automates digital operations by using robots that mimic human actions. Bots can mimic and learn rule-based actions, as well as interact with any system or program in the same way that humans do. RPA bots, on the other hand, can work around the clock without tiring and do not exhibit bias in procedures like humans. Artificial intelligence is used in RPA to help deal with semi-structured and unstructured data from various media such as text, images, webpages, PDFs, and videos. For example, Optical Character Recognition is one of the most common forms of AI that is applied in RPA to recognize printed and handwritten characters on scanned documents.

As a result, RPA services have become an essential component of business operations. Many corporate operations duties, including marketing, information technology (IT), scheduling, and time tracking, can be automated. The IT system, which is the backbone of any firm, is the biggest benefit of RPA technology.

In this example, we will go through how RPA can be used to automate a form filling process using UiPath [[3](#606044_1_En_13_Chapter.xhtml_CR3)].

Step 1: Let us begin by creating a csv file containing fake personal details as shown below in Fig. [13.3](#606044_1_En_13_Chapter.xhtml_Fig3). The Google forms will be populated with this data.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig3_HTML.png)

A screenshot of a spreadsheet denoting the details of name, Email, and address. There are 3 rows of data.

Fig. 13.3

Step 1: Example excel

Step 2: Open your UiPath studio and click on Process as shown in Fig. [13.4](#606044_1_En_13_Chapter.xhtml_Fig4).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig4_HTML.png)

A screenshot denotes the interface for starting a new project in the U i path studio application. It highlights the process option in the right panel under the new project menu.

Fig. 13.4

Step 2: Click on process

Step 3: Select a name for your process and click on the Create button as shown in Fig. [13.5](#606044_1_En_13_Chapter.xhtml_Fig5).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig5_HTML.png)

A screenshot of a dialog box titled new blank process. There are boxes to input the name, location, description, and compatibility, along with selecting the language for creating the blank project.

Fig. 13.5

Step 3: Create process

Step 4: Click on Open Main Workflow as shown in Fig. [13.6](#606044_1_En_13_Chapter.xhtml_Fig6).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig6_HTML.png)

A screenshot of the U i path studio application denoting the interface to open the main window. The Design tab is selected at the top. A list of projects is in the left panel and the right panel denotes the descriptions under the object repository.

Fig. 13.6

Step 4: Open workflow

Step 5: Click on “Drop Activity Here” and then search for “Sequence” activity from the activity box as shown in Fig. [13.7](#606044_1_En_13_Chapter.xhtml_Fig7).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig7_HTML.png)

A screenshot highlights the sequence option under the search result and a dialog box of the main sequence indicating an icon to drop activity here.

Fig. 13.7

Step 5: Create sequence activity

Step 6: After selecting a sequence activity, click on “Drop Activity Here,” search for Read CSV activity, and add it as shown in Fig. [13.8](#606044_1_En_13_Chapter.xhtml_Fig8). The Read CSV activity is used for reading the CSV file.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig8_HTML.png)

A screenshot highlights the Read c s v result under the search bar and a dialog box titled sequence under the main sequence indicating an icon to drop an activity.

Fig. 13.8

Add Read CSV operation

Step 7: Click on the folder icon to provide the address of your csv file. Then create a new output variable by clicking on the “+” icon followed by clicking on “Create Variable” as shown in Fig. [13.9](#606044_1_En_13_Chapter.xhtml_Fig9). Check the csv header file so that we can use the csv headers such as Name, Address, and Contact.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig9_HTML.png)

A screenshot represents the interface to create variables. A dialog box titled read c s v denotes the path of a file in the c drive, under the add button of Sequence. It highlights the create variable option for creating the output variable.

Fig. 13.9

Step 7: Create variables

Step 8: Name the variable as data and press Enter as shown in Fig. [13.10](#606044_1_En_13_Chapter.xhtml_Fig10).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig10_HTML.png)

A screenshot of the dialog box titled read c s v. There is a file path under read from file and the variable name under output to. There is a checkmark beside the option labeled has headers.

Fig. 13.10

Step 8: Name variable

Step 9: Now add For Each Row activity by clicking on the “ ![$$+$$](images/606044_1_En_13_Chapter/606044_1_En_13_Chapter_TeX_IEq5.png) ” button and searching for it in the search bar as shown in Fig. [13.11](#606044_1_En_13_Chapter.xhtml_Fig11). This will allow us to process every row of the CSV file line by line.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig11_HTML.png)

A screenshot highlights an option from the search result that reads for each row in data table. A plus icon is highlighted under the settings of the read c s v dialog box.

Fig. 13.11

Step 9: Iterate through rows

Step 10: Under “ForEach,” provide an iteration variable named CurrentRow as shown in Fig. [13.12](#606044_1_En_13_Chapter.xhtml_Fig12). Under ‘In,” click on the “data” variable that we have defined earlier from our read_csv process.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig12_HTML.png)

A screenshot of a dialog box titled for each row in data table. It denotes the settings for each current row in the data. A dropdown list comprises a list of options starting with the prefix term data.

Fig. 13.12

Step 10: Iterate through rows

Step 11: Now open up the link to the Google form you want to fill in a browser of your choice as shown in Fig. [13.13](#606044_1_En_13_Chapter.xhtml_Fig13).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig13_HTML.png)

A screenshot of a web browser denoting a Google form to input the name, email, and address in the specified places. There is a submit button at the bottom.

Fig. 13.13

Step 11: Open webpage

Step 12: Now in the body of each row activity, click on the “+” button and add the Use Application/Browser activity as shown in Fig. [13.14](#606044_1_En_13_Chapter.xhtml_Fig14). This will allow us to open our browser.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig14_HTML.png)

A screenshot denotes 8 search results for the keyword browser. It highlights the first option named use application slash browser. It also highlights a plus icon at the bottom to add activity.

Fig. 13.14

Step 12: Open webpage

Step 13: Click on the “Indicate application to automate” button as shown in Fig. [13.15](#606044_1_En_13_Chapter.xhtml_Fig15).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig15_HTML.png)

A screenshot highlights the interface of the Use application slash browser. It highlights an option that reads, indicate application to automate.

Fig. 13.15

Step 13: Select application to automate

Step 14: Provide the Google form link under Browser URL. Click on the “+” sign, search for the “type into” activity, and add it to the sequence as shown in Fig. [13.16](#606044_1_En_13_Chapter.xhtml_Fig16). In this example we will create 3 sets of type into activities because I have 3 fields in my Google form, but you can add as many according to your requirement.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig16_HTML.png)

A screenshot denotes the interface to set up automatic typing. It highlights the option at the top labeled type into. At the bottom, it exhibits the browser U R L along with a plus button to add activity.

Fig. 13.16

Step 14: Set up automatic typing

Step 15: First make sure that your Google form opened in the background of your UiPath and after that click on “Indicate in Edge” (Fig. [13.17](#606044_1_En_13_Chapter.xhtml_Fig17)).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig17_HTML.png)

A screenshot of a dialog box titled type into. It highlights a button at the top labeled indicate in edge, personal details. There is a block to type the text and settings to empty the field before typing and click before typing.

Fig. 13.17

Step 15: Click on indicate in Edge

Step 16: Click on the field on the webpage where you want to type/ add data into and anchor it to something descriptive as shown in Fig. [13.18](#606044_1_En_13_Chapter.xhtml_Fig18).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig18_HTML.png)

A screenshot of a web browser represents a form to input the personal details. There are spaces to input the name, email, and address. The section to input the name is highlighted.

Fig. 13.18

Step 16: Click on anchors in the webpage

Step 17: Type “CurrentRow(“Name”).toString” to reference the Name variable in the csv file as shown in Fig. [13.19](#606044_1_En_13_Chapter.xhtml_Fig19). Repeat steps 14 to 17 for all the fields required for the “Type Into Activities” actions.![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig19_HTML.png)

A screenshot of a dialog box titled Type into Name. It highlights a dropdown box indicating to type a command that reads, current row, open parenthesis, name, closed parenthesis, dot to string.

Fig. 13.19

Step 17: Assign values from the csv file to variables

Step 18: Now search for “Click Activity” and add it as shown in Fig. [13.20](#606044_1_En_13_Chapter.xhtml_Fig20).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig20_HTML.png)

A screenshot represents a set of search results for a keyword click and highlights the first result. It also highlights a plus icon at the bottom to add the click activity.

Fig. 13.20

Step 18: Add click activity

Step 19: Anchor the click to the submit button by clicking once on the button and another time on the “Submit” word as shown in Fig. [13.21](#606044_1_En_13_Chapter.xhtml_Fig21).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig21_HTML.png)

A screenshot of a web browser represents a Google form to input personal details. There are spaces to input the name, email, and address. The submit button at the bottom is highlighted.

Fig. 13.21

Step 19: Anchor submit button

Step 20: Click on the “ ![$$+$$](images/606044_1_En_13_Chapter/606044_1_En_13_Chapter_TeX_IEq6.png) ” button and search for “Navigate Browser”. Add it to the sequence as shown in Fig. [13.22](#606044_1_En_13_Chapter.xhtml_Fig22).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig22_HTML.png)

A screenshot highlights the path of an option named Navigate Browser. A plus icon is highlighted at the bottom to add the navigate browser activity.

Fig. 13.22

Step 20: Add navigate browser activity

Step 21: Select “Close Tab” to close the form as shown in Fig. [13.23](#606044_1_En_13_Chapter.xhtml_Fig23).![](images/606044_1_En_13_Chapter/606044_1_En_13_Fig23_HTML.png)

A screenshot highlights the action to close the tab under the activity panel named Navigate Browser, close tab.

Fig. 13.23

Step 21: Automate tab closing

Step 22: Now our Process is Ready and you just Run by clicking on the green “Play” button. The RPA script will read all the rows available in our CSV file and fill them all into the Google Form one by one without any human interaction needed.

This example demonstrates how RPA can be used to automate repetitive tasks such as filling details into Google forms. There are many other useful applications of RPA such as invoice automation, employee onboarding, payroll automation, and many others. The automation of various business operations can help reduce the amount of tasks done by humans and therefore increasing operational efficiency across the business.

**Exercises**

1.  1.

    List three different roles and responsibilities of operations departments.

2.  2.

    Explain the purpose of the business process management and list the five steps involved.

3.  3.

    Explain the purpose of Six Sigma and list the five steps involved.

4.  4.

    Identify three different challenges in operations management.

5.  5.

    For each of the challenges listed in 4, identify one way that artificial intelligence could potentially be used to alleviate the problem.

6.  6.

    Develop a process automation robot that can help create new accounts and send confirmation emails using UiPath.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_14](https://doi.org/10.1007/978-981-99-4558-0_14)

# 14. AI in Corporate Finance

Teik Toe Teoh^([1](#606044_1_En_14_Chapter.xhtml_Aff5) [ ](#606044_1_En_14_Chapter.xhtml_ContactOfAuthor3)) and Yu Jin Goh^([2](#606044_1_En_14_Chapter.xhtml_Aff6) [ ](#606044_1_En_14_Chapter.xhtml_ContactOfAuthor4))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe Teoh (Corresponding author)Email: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)Yu Jin Goh (Corresponding author)Email: [yujin_g1995@hotmail.com](mailto:yujin_g1995@hotmail.com)

> **Learning outcomes:**
> 
> *   Understand the roles and responsibilities of corporate finance departments.
>     
>     
> *   Be able to list some of the challenges that corporate finance departments face.
>     
>     
> *   Identify ways that artificial intelligence can be applied to corporate finance.
>     
>     
> *   Develop artificial intelligence solutions for predicting credit defaults and predicting credit card fraud.

## 14.1 Introduction to Corporate Finance

The finance department is in charge of overseeing all operations within the company that utilizes money. Tasks such as financing, risk analysis, investments, accounting, and compliance are performed by the finance department [[1](#606044_1_En_14_Chapter.xhtml_CR1)].

Financing

A firm needs money, or capital, to operate, and there are multiple ways for them to get it. The finance department is in charge of deciding the capital structure of the business and sourcing for the capital to fund operations. There are many instruments that a business can use to finance their operations. These include corporate bonds, bank loans, equities, and other financial instruments. In order to secure the capital required, the finance department negotiates loan terms, connects with potential investors, and maintains relations with the existing shareholders. They also have to consider the pros and cons of each financing option to best match the needs of the company.

Investments

Business leaders seek guidance from the finance department about how to invest available funds. Advisors in the finance department identify lucrative opportunities that business can take. They compare different investment projects (both internal and external to the company) by analyzing the projected returns of various opportunities as well as the capital required to fund these projects. They will also have to decide which projects to fund and how much to fund these projects in a way that would help maximize profits for the company.

Risk Analysis

Assessing financial risks is one of the ways the financial department supports the success of a business. They can manage risk by reviewing the terms of loans, researching the credit history of their clients, and reviewing price changes in their industry. By conducting financial analysis on the operations of the business, the financial department can advise the business on the best way forward to minimize financial risk.

Account Management

Accounts receivable and accounts payable are overseen by members of the finance department. They make ensure that the organization fulfills its contractual commitments by paying the money that it owes, sending out invoices, and making steps to reclaim money that is still owed to it. Finance departments are also in charge of tracking and documenting all transactions to facilitate financial audits.

Compliance

The finance department also contributes to the maintenance of compliance with applicable financial legislation and policies. This involves conducting an audit of the firm’s financial procedures, engaging with regulatory officials, and making certain that corporate assets and financial records are in agreement with one another. Additionally, they are responsible for the preparation of any necessary reports for the public disclosure of the company’s earnings or financial policies.

## 14.2 Artificial Intelligence in Finance

The use of artificial intelligence to corporate finance is of the utmost significance. Corporate finance investment and transactions are key forms of corporate activity that have a considerable influence not just on specific industrial sectors but also on national and regional economies and, by extension, on society as a whole.

1.  (1)

    **Process automation**

    Process automation can be used in the finance department to streamline repetitive processes. Processing claims by extracting information and verifying the legitimacy of the transactions can be performed using artificial intelligence and robotic process automation to detect and recognize texts in an invoice. Documents can also be classified so that they can be properly tagged and routed to the right teams. Such examples can help reduce time spent by finance teams and allow them to perform more complex tasks.

2.  (2)

    **Credit defaults**

    Bankruptcy and defaults are significant risks to the company as they may never be able to receive the cash for services provided or even capital that was loaned to debtors. We can utilize AI to predict bankruptcy, taking into account the financial status of the companies that we are transacting with. A higher accuracy in predicting defaults would allow business to better anticipate and plan to collect money back effectively.

3.  (3)

    **Fraud detection**

    Fraud is another financial risk that companies face. Businesses can lose money or inventory through fraudulent transactions that are performed by bad actors. Chargeback fraud is one example, where customers request a refund for a transaction directly with the payment processor after receiving the goods, through the chargeback process without informing the business. Such cases lead to a loss of inventory as the costs would be borne by the business. Artificial Intelligence can be utilized to reduce such risks by flagging out potentially fraudulent activity and provide a probability that a transaction is fraudulent.

4.  (4)

    **Enforce regulation**

    Business operations are required to comply with financial regulations in the country of operation, and failure to comply with these regulations can lead to detrimental consequences for a business. One such example is anti-money laundering laws, which are created to prevent illicit funds from being disguised as legitimate transactions. In such cases, artificial intelligence may be used to help comply with regulation requirements through facilitating identity verification and conducting customer due diligence.

## 14.3 Applications of AI in Corporate Finance

### 14.3.1 Default Prediction

Credit risk modeling is the process of assessing the likelihood of a borrower defaulting on their loan [[2](#606044_1_En_14_Chapter.xhtml_CR2)]. This is accomplished by extracting insights from historical data of previous borrowers. Banks and other financial organizations utilize credit risk models in order to improve their decision-making processes about the individuals to whom they lend money, the amount of money they lend, and when they should draw back. Similarly, businesses can apply the same techniques to determine the credit risk of their customers’ business to business (B2B) credit transactions.

When businesses have a better grasp of the elements that contribute to the risk that a borrower would default on their loans, they are able to make more educated decisions on who to lend money to, how much money to extend, and when to draw back. One way they do this is by improving their ability to predict credit risk by using machine learning. Machine learning models are able to draw insights from past data and identify customers which may default on their loans. In addition, algorithms that use machine learning may acquire new knowledge from data over time, which allows them to improve their predictions as more data are collected.

In this exercise we will be predicting whether a company will or will not become bankrupt and hence default on their payments. We will achieve this using Support Vector Machines with SMOTE.

First, let us begin by downloading and importing the data. The dataset we will be using can be obtained from [[3](#606044_1_En_14_Chapter.xhtml_CR3)]:

https://www.kaggle.com/datasets/lupitaastari/bankruptcy?select=bankruptcy\_Train.csv.

We will split the data provided in bankruptcy_Train into training and testing as the test set provided does not provide labels for us to verify how successful our model would be in predicting bankruptcy.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaa_HTML.png)

A 4-line Python code segment to import libraries of panel data and numerical Python and read the bankruptcy train c s v file and bankruptcy data field.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaab_HTML.png)

A text reads d f.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaac_HTML.png)

A table of numerical data with 10,000 rows and 65 columns for 64 attributes and their class values related to bankruptcy prediction.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaad_HTML.png)

A 2-line Python code segment. Line 1 reads open curly bracket i dot split open parenthesis, double quote back slash x a 0 hyphen double quote, close parenthesis, open square bracket 0 close square bracket, colon i dot split open parenthesis double quote back slash x a 0 hyphen, close quote.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaae_HTML.png)

A Python code for the function financial ratios computes financial ratios for 64 attributes from the data. The class response variable is listed as 0 for did not bankrupt and 1 for bankrupt.

Then let us visualize the class counts.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaf_HTML.png)

A Python code segment to plot a bar graph of the value counts of the class column.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaag_HTML.png)

A code segment reads, left angular bracket axes subplot colon right angular bracket.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figa_HTML.gif) A column chart plots two columns for 0 and 1\. The estimated values are (0, 9800) and (1, 50).

Split the data into training and testing.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaah_HTML.png)

A 2-line Python code segment to split the data frame into train and test sets.

Visualize the class counts for train and test, respectively.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaai_HTML.png)

A Python code segment to plot a bar graph of train set class counts.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaj_HTML.png)

A code segment reads left angular bracket axes subplot colon right angular bracket.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figb_HTML.gif) A column chart plots two columns for 0 and 1\. The estimated values are (0, 7800) and (1, 50).

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaak_HTML.png)

A Python code segment to plot a bar graph of test set class counts.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaal_HTML.png)

A code segment reads left angular bracket axes subplot colon right angular bracket.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figc_HTML.gif) A column chart plots two columns for 0 and 1\. The estimated values are (0, 1900) and (1, 50).

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaam_HTML.png)

A 2-line Python code segment to calculate the ratio of class 1 to class 0.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaan_HTML.png)

An output value reads 0.020720628763907317.

Let us split the data into features (X) and labels (Y).

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaao_HTML.png)

A 8-line code segment in Python that imports Counter from collections, splits datasets, and counts and prints class values.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaap_HTML.png)

An output reads, counter open parenthesis open curly brace 0 colon 7838 comma 1 colon 162 close curly brace close parenthesis.

As you can see, the class distribution is highly imbalanced. Bond defaults only account for approximately 2% of the dataset. Training a classifier on such a dataset would yield bad results as the model would simply predict all transactions as unlikely to default since that would lead to a 98% accuracy.

For example, let us try a Logistic Regression classifier with the current imbalanced data.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaq_HTML.png)

A 7-line code segment in Python that imports logistic regression and balanced accuracy score libraries, and fits the logistic regression model and evaluates its performance.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaar_HTML.png)

A code segment in Python presents a 2 D array of integers with 64 bits of memory. Row 1\. 1956, 3\. Row 2\. 41, 0.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaas_HTML.png)

A code segment in Python presents how to measure a model's accuracy.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaat_HTML.png)

An output value reads 0.4992343032159265.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaau_HTML.png)

A code segment in Python to compute the recall score of a model’s predictions.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaav_HTML.png)

An array has two values of 0.99846861 and 0 dot.

As you can see from the confusion matrix and the recall scores, due to the class imbalance, the model predicts that no one will become bankrupt as such cases are very rare. In order to combat the imbalanced dataset, we can use SMOTE for generating more of the minority class.

SMOTE operates by selecting 2 samples that are close in the feature space, calculating a line between them in the feature space, and generating a new point by sampling a new point along the line.

Specifically, a random sample from the minority class is selected to begin with. Then we searched for k of its nearest neighbors for that sample. One of these selected neighbors is chosen and a new example is created randomly at a selected point that lies between the two examples in feature space.

Let us see how it works.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaw_HTML.png)

A code segment in Python to import the Smote method from the I M B learn library.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaax_HTML.png)

A 4-line code segment in Python to import P C A from S K learn and fit, and transform train X values.

This is a plot of the minority class before SMOTE.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaay_HTML.png)

A 3-line code segment in Python to import the mat plot library and plot a scatter plot of the data.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaz_HTML.png)

A 2-line Python code segment that plots a path collection object using the Matplotlib plotting library.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figd_HTML.gif) A scatterplot of imported data plots is concentrated on the left along an increasing slope and dispersed around.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaaa_HTML.png)

A 6-line code segment that uses the Smote method to oversample the minority class in a dataset and summarize the new class distribution.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaab_HTML.png)

An output reads, Counter open parenthesis open curly brace 0 colon 7838 comma 1 colon 7838 close curly brace close parenthesis.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaac_HTML.png)

A code segment transforms training data with P C A and stores it.

This is a plot of the minority sample after SMOTE.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaad_HTML.png)

A 2-line code segment plots the two P C A components of the sample.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaae_HTML.png)

A code segment presents the output of the P C A components.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Fige_HTML.gif) A scatterplot where the data is concentrated between negative 1 and 1 on the horizontal axis and 2 and negative 2 on the vertical axis.

Now that we have equal classes in the training set, let us train the Logistic Regression classifier once more.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaaf_HTML.png)

A 4-line Python code segment for logistic regression with fit and prediction methods.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaag_HTML.png)

A code segment that calls the function has a confusion matrix with test and predicted labels.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaah_HTML.png)

A code segment that creates a 2 D array of integers with two rows and two columns of data type integer 64\. The first row contains 1478 and 481, and the second row contains 5 and 36.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaai_HTML.png)

A code segment that invokes the balanced accuracy score function with test Y and predicted labels as parameters.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaaj_HTML.png)

An output value reads 0.8162576725307835.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaak_HTML.png)

A code segment to compute the recall score for each class using the recall score function.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaal_HTML.png)

A code segment that creates a 1 D array of floating-point numbers with two elements. The first element is 0.75446656, and the second element is 0.87804878.

As you can see, we have achieved 80.4% in the balanced accuracy score, and we were able to recall 85% of all defaults (and hence, avoid purchasing) in the test set.

Using Logistic Regression, we are able to predict the probability of default. The earlier model predicts a default when the probability of default is greater than 50%. We can lower it to be more conservative to recall more defaults, but some bonds that we have previously deemed unlikely to default may now also be considered to be at risk of defaulting.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaam_HTML.png)

A code segment that assigns the predicted probabilities from the model to a variable named probability of default.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaan_HTML.png)

A 3-line code segment that creates a binary prediction based on a probability threshold and converts it to an integer type.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaao_HTML.png)

A code segment that calls the confusion matrix function with test Y and predicted labels as parameters.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaap_HTML.png)

A code segment that creates a 2 D array with two rows and two columns of data type integer 64\. The first row contains 1144 and 815, and the second row contains 1 and 40.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaaq_HTML.png)

A code segment that invokes the balanced accuracy score function with test Y and predicted labels as parameters.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaar_HTML.png)

An output value reads 0.7797905850421445.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaas_HTML.png)

A code segment to compute the recall score for each class using the recall score function.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaat_HTML.png)

A code segment to create a 1 D array of floating-point numbers with two elements. The first element is 0.58397141, and the second element is 0.97560976.

As you can see, setting a lower threshold of 20% instead of 50% on our model allows us to be more conservative. As a result, we detected 97.6% of all defaults.

### 14.3.2 Predicting Credit Card Fraud

Chargeback fraud is when a person dishonestly disputes a payment transaction through the issuing bank or the payment processor, which ultimately results in a chargeback [[4](#606044_1_En_14_Chapter.xhtml_CR4)]. The fundamental objective of the purchaser is to acquire a refund while retaining possession of the good(s). The customer starts a chargeback on purpose instead of contacting the business where they made the purchase. Through this process, they are able to steal from the company through the chargeback process.

Every chargeback results in a cost being imposed to the business. If a business wants to dispute a chargeback, they usually go through a long dispute process. In the event that the consumer wins their case throughout the dispute procedure, the company is obligated to issue a refund for the amount that was originally charged to the client. Businesses lose billions of dollars yearly due to chargebacks, and a rapidly growing percentage of that loss is attributed to fraudulent chargebacks.

It is essential for businesses to maintain a low chargeback rate in order to avoid incurring excessive costs and maintain their ability to accept major credit cards. With the prevalence of both chargeback fraud and friendly fraud on the rise, it is becoming increasingly hard for businesses to keep their chargeback rate low.

In this example we will develop a model that can accurately detect fraudulent credit card transactions [[5](#606044_1_En_14_Chapter.xhtml_CR5)]. The problem is significant because false positive fraud detections can result in inconvenience for customers, while false negatives can result in monetary losses for the credit card company.

The dataset contains transactions made by European credit cardholders in September 2013\. The transactions have been transformed with Principal Component Analysis (PCA), with the exception of the “Time” and “Amount” features. The “Class” feature represents whether a transaction is fraudulent (1) or not (0). The dataset is highly imbalanced, with only 0.172% of transactions being fraudulent.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaau_HTML.png)

A 12-line code segment to import various libraries and modules such as Pandas, Seaborn, Matplotlib, and Pipeline for data analysis and to perform logistic regression with cross-validation.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaav_HTML.png)

A code segment reads a C S V file containing credit card data and assigns it to a data frame variable.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaaw_HTML.png)

A code segment that prints the number of rows and columns in a data frame.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaax_HTML.png)

A code output has a data frame with 284807 rows and 31 columns.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaay_HTML.png)

A 3-line code segment to print the overview and head of a data frame.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaaz_HTML.png)

A table of numerical data with 31 columns and 5 rows gives the overview and head of a data frame, with values for time, V 1 to V 28, amount, and class.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaaba_HTML.png)

A code segment to print the summary information of a data frame.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabb_HTML.png)

A code output gives the summary information of a data frame in 31 columns with column headers of hash, column, non-null, count, and datatype.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabc_HTML.png)

A code segment to print the descriptive statistics of a data frame.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabd_HTML.png)

A table of numerical data with 8 rows and 31 columns gives the descriptive statistics of a data frame, in columns of time, V 1 to V 28, amount, and class.

We will take a look and count how many transactions are not fraudulent and compare it against how many that are fraudulent.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabe_HTML.png)

A 12-line code segment is to create a plot for each class in the target variable, using the class column for plotting.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabf_HTML.png)

An output that gives the value counts of the class column in a data frame, which has two values, 0 and 1\. The name is class, and the datatype has an integer 64.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figf_HTML.gif) A column chart plots count versus class. The estimated values are (0, 280000) and (1, 0.5).

As shown by the plots, the dataset is highly imbalanced, with the bulk samples belonging to class 0 (not fraudulent) and only a tiny percentage belonging to class 1 (fraudulent) (fraudulent). Specifically, there are 284315 examples from class 0 and just 492 samples from class 1\. This imbalance in the target variable will hurt the performance of the machine learning models because it is likely that the model will be biased toward the majority class.

Now let us plot the distribution of the amount transacted for both non-fraudulent and fraudulent transactions. The first plot shows the distribution of class 0 (non-fraud) in blue with respect to the amount transacted. On the other hand, the second plot shows the distribution for class 1 (fraud) in red. By comparing the two groups visually, we can identify notable differences that help separate the fraudulent transactions from the non-fraudulent ones.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabg_HTML.png)

A 15-line code segment to create a subplot with two plots presenting the distribution of amounts for class 0 and class 1.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figg_HTML.gif) 2 graphs titled class 0 and 1 plot count versus amount. Both plot a right-skewed histogram and a wave with a sharp peak over the bars. The right has many smaller range bars. The left has a few medium-count bars.

As you can see, the red plot has a smaller range of amounts transacted than the blue plots, indicating that fraudulent transactions usually happen with small amounts transacted to avoid drawing attention.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabh_HTML.png)

A 12-line code to create a subplot with multiple plots and plot histograms for all columns.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figh_HTML.gif) A set of 32 histograms. The last histogram is unnamed and blank. Charts 1 to 31 plot count versus time, V 1, 2, 3, to V 28, amount, and class. Time has fluctuating bars. The rest have right- or left-skewed or symmetric distributions.

Let us visualize the histograms of all features in our dataset so that we can better understand the distribution of each of the variables. Examining the histograms enables us to determine if the data is regularly distributed, skewed to the left or right, or has several peaks. This information can help with preprocessing the data, like transforming or scaling the variables, and choosing the right modeling techniques.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabi_HTML.png)

A 3-line code segment to split the data into features and target for x and y.

Sampling and data scaling are crucial steps in the data preparation process. However, it is important to perform these operations only using the training data to avoid data leakage. Data leakage occurs when information from the test set is used to train the model, which can result in overfitting and poor performance on new unseen data.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabj_HTML.png)

A 11-line code. Line 1 reads X underscore train, X underscore test, Y underscore train, Y underscore test = train underscore test underscore split open parenthesis x comma.

Now that we have generated our predictions, let us evaluate the results.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabk_HTML.png)

An 18-line code segment to calculate precision, recall, and f 1 score and print the metrics.

![](images/606044_1_En_14_Chapter/606044_1_En_14_Figaabl_HTML.png)

An output has the value 0.9760715625586194, an accuracy score of 0.976, a recall fraudulent of 0.918, a recall non-fraudulent of 0.976, and a balanced accuracy score of 0.947\. A 2 D array with two rows. Row 1 has the values 83255 and 2041\. Row 2 has the values 12 and 135.

As you can see, we have successfully recalled 91.8% of all fraudulent transactions while ensuring that 97.6% of normal transactions would not be flagged out by our model. Only 2.4% of transactions may be declined or require further verification.

**Exercises**

1.  (1)

    List three different roles and responsibilities of corporate finance departments.

2.  (2)

    Be able to list some of the challenges that corporate finance departments face.

3.  (3)

    Identify three different challenges in corporate finance.

4.  (4)

    For each of the challenges listed in 3, identify one way that artificial intelligence could potentially be used to alleviate the problem.

5.  (5)

    Develop artificial intelligence solutions for predicting e-commerce fraud.

    We will utilize this dataset [[6](#606044_1_En_14_Chapter.xhtml_CR6)]:

    [https://​www.​kaggle.​com/​datasets/​vbinh002/​fraud-ecommerce](https://www.kaggle.com/datasets/vbinh002/fraud-ecommerce).

    This dataset consists of information collected about various purchase transactions.

    In this exercise, try to use what you have learnt so far to develop a model that can classify whether a transaction is fraudulent or not.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_15](https://doi.org/10.1007/978-981-99-4558-0_15)

# 15. AI in Business Law

Teik Toe Teoh^([1](#606044_1_En_15_Chapter.xhtml_Aff5), [2](#606044_1_En_15_Chapter.xhtml_Aff6) [ ](#606044_1_En_15_Chapter.xhtml_ContactOfAuthor3))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe TeohEmail: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)

> **Learning outcomes:**
> 
> *   Recognize what constitutes business law.
>     
>     
> *   Analyze the differences between business structures and remember the considerations when selecting one to use.
>     
>     
> *   Be able to list the different types of business laws.
>     
>     
> *   Identify how artificial intelligence can be applied in business laws.
>     
>     
> *   Develop artificial intelligence solutions for legal document summarization, contract review, and legal research.

## 15.1 Introduction to Business Law

A law is a widely accepted and upheld concept or causal connection that, when broken, carries a punishment like harm, suffering, failure, or loss [[12](#606044_1_En_15_Chapter.xhtml_CR12)]. Laws are enforceable regulations that govern how people and corporations must behave. They are created to establish responsibility and uphold the rule of law. A law is primarily the result of formal or informal legislation by a local authority figure, such as a legislature or a king. Laws have the authority and power of the enacting entity, and anyone who disobeys them faces repercussions.

Laws get their legitimacy by being founded on commonly recognized ideas, such as the sovereign authority of the person passing them or the justice of each law. Laws, which are frequently derived through observations or experiments, define precise connections between the causes and effects of occurrences.

Business law, often known as mercantile law or commercial law, is the body of regulations that governs businesses engaged in commercial activities [[5](#606044_1_En_15_Chapter.xhtml_CR5)]. Business law covers all laws that are relevant to businesses which include formation law, employment law, intellectual property law, contract law and negotiations, taxes, lawsuits, bankruptcy laws, and antitrust laws. These regulations may be passed by:

*   Agreement

*   Convention

*   International or national legislation

Businesses of all types have one thing in common: they must follow the required guidelines and regulations [[5](#606044_1_En_15_Chapter.xhtml_CR5)]. Whether it’s formation laws that assist businesses in getting started, or bankruptcy laws that help a business dissolve, the entire lifeline of a business is built on these rules and norms that regulate it and give it structure.

There are various types of business structures and each of which is governed differently by the law. Below are some of the considerations in selecting a suitable business structure [[3](#606044_1_En_15_Chapter.xhtml_CR3)]:

*   **Taxes**

    Tax obligations, payers, and applicable tax exemptions vary based on how a business is organized.

*   **Liabilities**

    In certain business structures, the owner’s personal assets may be at risk if the business fails to meet its financial obligations.

*   **Hierarchies**

    The size and responsibilities of corporate ladders vary based on the business formation structure chosen.

*   **Documents and Permits**

    The process of filing with entities and obtaining necessary permits will differ depending on the type of business structure. As a result, the annual reporting and documentation requirements will differ.

### 15.1.1 Types of Businesses

Selecting a suitable type of business to operate is an important strategy that will affect how your business is run. Different types of business structures have different responsibilities, liabilities, privileges, and restrictions. Below are some of the different types of business structures:

*   **Sole Proprietorship**

    In a sole proprietorship, you and your businesses are the same. The advantage is that the formation costs are lower, and you have complete control over all business decisions. The disadvantage is that you have no liability protection and are putting your personal assets at risk.

*   **Partnership**

    A partnership is formed when several people share their resources to run a business. This can be done in a variety of ways, but it is usually formalized through a partnership agreement that specifies partner ownership and profit/loss percentages within the business.

    *   General Partnership: All partners in a general partnership have equal rights and obligations. The day-to-day management of the company is split among partners.

    *   Limited Partnership: Some partners in this business structure are “silent partners,” meaning they are not held liable for the company’s responsibilities. Their main obligation is to invest money. In limited partnerships, at least one general partner is in charge of making decisions. The personal assets of the silent partners are insulated from responsibility due to their minimal involvement in the business. The general partners are the ones putting their own money at risk.

    *   Limited Liability Partnership: Every partner is accountable for making business decisions. Each partner, however, is insulated from the liabilities of the other partners. Partners are protected from the possibility of losing personal assets if one of the other partners is sued.

    *   Limited Liability Limited Partnership: These are limited partnerships where both the general and quiet partners are protected from liability.

*   **Corporations**

    A corporation is a corporate entity that is owned by investors and a board of directors. The purpose of for-profit corporations is to be profitable in the best interests of the shareholders. Shareholders can benefit from the chance to return their investment while being protected from the risk of lenders pursuing their personal assets.

    *   S-Corporation: S-Corp businesses are exempt from paying taxes. S-corporations can only have 100 shareholders.

    *   C-Corporation: C-Corp is subject to double taxation, and thus the business will have to pay its taxes. Its shareholders, however, are liable to personal income tax. The number of members in a C-Corps is not limited.

    *   B-Corporation: A B-Corp, often known as a “benefit corporation,” is a certification for a corporation that ensures that the company’s aim is to benefit the public (workers, customers, suppliers, etc.) rather than its shareholders. The goal is to create a profit while also benefiting society. B-Corps, like C-Corps, has a double-taxation scheme.

*   **Limited Liability Companies**

    A limited liability company (LLC) is a popular business structure. The advantages of being a company include lower potential liability. LLCs prevent company members from disclosing personal assets to pay off penalties. LLCs are pass-through entities. On their personal tax returns, members record business profits and losses. This avoids the problem of double taxes that corporations incur.

    *   Single Member LLC: A single-member LLC is owned by an individual or group.

    *   Multi-Member LLC: A multi-member LLC has multiple persons or groups registered as business owners. Multi-member LLCs, like other businesses, must file a tax return.

*   **Non-profit**

    Non-profit organizations are formed to assist various groups of individuals and public entities. Unlike other businesses, their mission statement is not purely for profit and generally includes the language of the society the firm seeks to serve. Furthermore, the charitable nature of many firms qualifies them for state and federal tax breaks.

    Non-profits and B-Corps are similar, but there are significant differences. Non-profits are not owned by anyone, whereas B-Corps are held by shareholders.

    Non-profits, on the other hand, are governed by a board of trustees. Non-profits can also host fundraisers and collect donations from investors to raise revenue. At the same time, B-Corps are limited to traditional methods such as borrowing or selling stock.

### 15.1.2 Types of Business Laws

Business law refers to all laws that govern businesses. As such there are many different types of laws that fall under business law such as [[5](#606044_1_En_15_Chapter.xhtml_CR5)]:

*   **Formation Law**

    Formation laws are the rules that a corporation must follow in order to be founded and recognized as a legal entity. A firm cannot legally operate until it has gotten the official recognition from the law. To ensure the legitimacy of a company’s classification, the proper documentation must be filled out and the relevant criteria must be fulfilled. This is true in many areas of formation and incorporation law. Businesses must settle on a classification and their method of operation. The type of business founded will have an impact on the taxes paid, the management style, the rules to abide by at the national and state level, and much more.

*   **Employment Law**

    Employment law governs both employers’ and employees’ rights and responsibilities. Sexual harassment, improper workplace behavior, salaries, workplace health and safety, and unlawful discrimination are all topics covered in employment law. Both recruiters and workers have certain rights and duties that must be observed according to the employment law. Employment law defines the rules that regulate these laws and also deals with scenarios and organizations that fail to follow the established employment norms.

*   **Intellectual Property Law**

    Businesses constantly invest money to develop fresh, ground-breaking, and forward-thinking concepts all the time. Because there are so many cutting-edge solutions that are always being developed, they want to be sure that their concept was not stolen or created by someone else.

    Intellectual property includes inventions, intellectual and creative works, designs, trademarks, brands, and logos used in business. Intellectual property law allows businesses to protect their creative talents. Intellectual property law is divided into various sections, including copyright and trademarks.

*   **Tax Law**

    Taxes are monetary charges imposed and enforced by the federal and state governments. Businesses must pay their fair share of taxes or risk suffering severe repercussions. These penalties include hefty fines and/or severe jail term. Some examples of taxes include sales tax, employee and payroll tax, income tax, and property tax.

*   **Contract Law**

    Contract law governs the development, implementation, and execution of business contracts. Business contract law makes it easier for businesses and groups to make agreements. Contract law is an essential part of business law. Because many firms and enterprises are involved in numerous agreements and discussions, it is essential to find someone who can handle the responsibility of addressing the needs and desires of all parties and aiding them in making an agreement.

*   **Antitrust Law**

    Antitrust laws are recommendations that aim to assist firms maintain fair competition. The purpose of antitrust legislation is to establish a level playing field for all players or enterprises in a certain industry. These regulations are in place to assist in combating businesses that amass too much power and act unfairly to the detriment of others. Market allocation, price fixing, and monopolies are some of the issues that antitrust laws attempt to address.

*   **Bankruptcy Law**

    Although no one likes to file for bankruptcy, it is something that certain companies have to do. Filing for bankruptcy provides a business with various options, each with its own set of advantages and disadvantages. Part of the legal procedure for declaring bankruptcy is deciding on the best alternative to assist the struggling firm. Bankruptcy is governed by federal law. When a business decides to file for bankruptcy, it must appear in court to declare and restructure its debts.

## 15.2 Artificial Intelligence in Business Law

Laws have profound impact on every aspect of how a business operates [[11](#606044_1_En_15_Chapter.xhtml_CR11)]. Almost all business transactions such as sales, purchases, partnerships, mergers, acquisitions, and even reorganization are upheld by legally binding contracts. Without strong laws that help protect creative and intellectual property of businesses, innovation would not be able to flourish. Whether we realize it or not, our legal system permeates all facets of our lives and influences how we live.

In the world today, the amount of information generated for legal cases is increasing quickly. Even though there might be a lot of useful information being collected, it takes a significant amount of time to examine. This is especially the case when practicing law which can be monotonous and frustrating. At the same time, lawyers face increasing demands for speed by clients, regulatory agencies, and courts.

Even though the global market for legal services is one of the largest, it still remains incredibly under digitalized. The legal profession is famously sluggish in the uptake of new tools and technological advancements, due to its tradition-bound nature.

Artificial intelligence has a tremendous potential to improve the efficiency of legal services. Through its ability to extract information and identify patterns in large amounts of legal documents, artificial intelligence is able to find relevant information, spot errors, and identify inconsistencies. All this can help boost the productivity of lawyers and mitigate potentially expensive errors.

There are five aspects of legal activities where NLP is becoming more prevalent [[4](#606044_1_En_15_Chapter.xhtml_CR4)]:

*   **Legal research**

    Finding information for use in legal decision-making is done through legal research. This typically entails scouring both statute and case law to discover what is relevant to the particular issue at hand. Statutes are documents produced by the legislature, whereas case laws are produced by the courts.

*   **Electronic discovery**

    The process of locating and gathering electronically stored information in response to a demand for production in a legal proceeding or investigation is known as electronic discovery or e-discovery. A major challenge in this situation is sorting through the potentially hundreds of thousands of files on a standard hard drive to determine what content is relevant and what is not.

*   **Contract review**

    Lawyers frequently evaluate contracts, offer suggestions for improvement, and counsel clients on whether to sign or argue for better terms. The contracts in question can range from being small and straightforward, like non-disclosure agreements (NDAs) to being quite large and intricate, numbering hundreds of pages.

    Automated contract review tools can be utilized to examine papers whose content is largely regular and predictable. The procedure entails breaking down the contract into component sections or clauses and then analyzing each one, either to extract significant information or to compare against some standard (which could be a set of other similar contracts held by a firm). Therefore, a contract review system might, for instance, flag the absence of a phrase to address bribery or highlight that a clause for price rises is missing a percentage limit.

*   **Document automation**

    Document automation systems often employ a fill-in-the-blanks method that enables the development of a customized legal document based on a set of criteria. The information needed to produce the document could, however, be acquired using an iterative question-and-answer dialog, such as a chatbot. In such situations, the document automation system’s user interface is comparable to that of a legal advising system.

*   **Legal advice**

    Legal advisers are interactive systems that generate advice specific to the user’s needs and circumstances based on a series of questions it asks. Usually, this involves a question-and-answer format, specific to the case at hand. Legal advice could be delivered in the form of document automation since the outcome is frequently some sort of legal document.

## 15.3 Applications of AI in Business Law

### 15.3.1 Legal Document Summarization

Legal research is a labor-intensive and time-consuming procedure. For instance, legal practitioners must read court cases that can be up to 100 pages lengthy just to sum up the most crucial details and determine whether their business should take on the case. As a result, Natural Language Processing (NLP) methods like information extraction and summarization provide excellent prospects to save law firms time.

Document summarization can reduce the amount of text that legal practitioners needed to understand the overall content of the document. This can help increase the efficiency for them in identifying relevant documents for their work through searching case abstracts instead of delving into lengthy documents.

In this example, we will perform text summarization of a litigation case published by the Securities and Exchange Commission about the manipulative trading of securities. It will be done using a model pre-trained on summarizing legal documents [[9](#606044_1_En_15_Chapter.xhtml_CR9)].

The text used was extracted from this website: [https://​www.​sec.​gov/​news/​press-release/​2018-28](https://www.sec.gov/news/press-release/2018-28)

To generate the summary, we will have to import the model with its pre-trained weights, tokenize the text, and run it on our text.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaa_HTML.png)

A code segment includes the input functions for tokenizer, padding, model, and text to generate a summary of a legal document.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaab_HTML.png)

A code segment includes the input functions for input tokenized, summary i ds, number beams, length penalty, minimum and maximum length, and summary to generate a summary of a legal document.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaac_HTML.png)

A code segment for the print function to generate the summary of the input text.

Now let us view what the model has generated.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaad_HTML.png)

A text output includes a summarized text of the legal document generated using a code.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaae_HTML.png)

A code segment includes the print function with the length details of the generated summary of the text.

Let us see how much the model was able to summarize.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaf_HTML.png)

Text output reads, summarized 818 words into 301 words.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaag_HTML.png)

A code segment uses the input functions for import, model path, configuration, model, and tokenizer class, data, and questions to generate answers from within the text.

The model was able to compress the article by 63% into 301 words.

### 15.3.2 Contract Review Assistant

The traditional method of managing contracts requires a lot of manual effort and takes a lot of time [[13](#606044_1_En_15_Chapter.xhtml_CR13)]. Not to mention, it is a significant waste of the time that fee earners could use to charge clients and generate business for their firm.

Artificial intelligence can help alleviate this by helping to automate certain tasks. For instance, during a session of generating proposals, AI algorithms can learn to distinguish between a collection of non-disclosure agreements (NDAs). AI can identify NDAs in collections of documents and then design subsequent procedures in accordance with your needs. It can also help facilitate the process of contract checking by creating processes according to pre-defined data rules, such as “Send this contract to x employee for compliance checks if it is an NDA.”

AI is able to uncover patterns in massive texts and find the connections between various contracts. Furthermore, it can spot mistakes and irregularities and develop patterns to improve business contracts. You can use it to extract useful information like the time to sign and frequently renegotiated contract terms.

This means that the information collected during the contract review process can be used to enhance procedures, assist renegotiation tactics, spot upselling possibilities, and gradually enhance operations.

In this example, we will be demonstrating how artificial intelligence can be used to assist in the contract review process by answering questions about the text within the contract provided [[7](#606044_1_En_15_Chapter.xhtml_CR7), [8](#606044_1_En_15_Chapter.xhtml_CR8)].

First let us begin by downloading the dataset in the link below [[6](#606044_1_En_15_Chapter.xhtml_CR6)]:

[https://​github.​com/​TheAtticusProjec​t/​cuad/​raw/​main/​data.​zip](https://github.com/TheAtticusProject/cuad/raw/main/data.zip). and unzip the contents into a folder named cuad-data.

Then now we will download the model weights from [https://​zenodo.​org/​record/​4599830/​files/​roberta-base.​zip?​download=​1](https://zenodo.org/record/4599830/files/roberta-base.zip?download=1) and unzip the contents into a folder named cuad-model.

We can then begin by importing the pre-trained model, tokenizer, and dataset for question and answers. The model has been previously trained on this dataset which has been curated for commercial contract understanding and will be able to answer questions about the contract.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaah_HTML.png)

Text reads, questions, and 2 within square brackets.

Here is an example of a question that would be asked about the contract.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaai_HTML.png)

A 3-line text indicating the question and the details required in the ouput.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaj_HTML.png)

Text reads, paragraph, and 0 is to 1000 within square brackets.

This will be the contract paragraph that the model will have to look through to provide us with an answer.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaak_HTML.png)

A text in a paragraph indicating the part of the input document that is related to the contract agreement.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaal_HTML.png)

A code segment lists instructions to concatenate and encode questions and paragraphs, extract embedding for model prediction, get tokens, make model predictions, get the start and end logits, retrieve start and end tokens with the highest probability, and retrieve the answer predicted by the model.

We can feed the question into the model together with the text that we want it to search from, in order to provide us with an answer.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaam_HTML.png)

A text output reads, seventh day of September, 1999.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaan_HTML.png)

A code segment has import functions for several datasets to import the following. Torch, time, and imports specific data from torch utils data, transformers, transformers data processors squad, and transformers data metrics squad metrics libraries.

As you can see, the model was able to determine the agreement date from the text provided.

However, you may have noticed that we only fed in the first 1000 characters from the contract into the model. Transformer models are trained with a fixed length input and cannot be fed more tokens than what it was trained on. Thus, we will need to work around it by splitting our inputs into multiple chunks so that our network will be able to process them one at a time and merge the results afterward.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaao_HTML.png)

A code segment for setting parameters includes input variables for maximum sequence length, document stride, n best size, and more.

We will set the following hyperparameters for our algorithm. These can be tuned according to different use cases.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaap_HTML.png)

A code segment includes functions to form question and answers in a given format from an input text. The last 2 lines include the variable strings assigned to the imported data.

We will use the Squad Examples and Squad Results to help us process our dataset for large chunks of text. This is done by having the network predict whether each word is a start token or end token for the answer. To get this, the question will be repeated to the network at every segment of the text that was split from the contract.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaq_HTML.png)

A text output to convert squad examples to features and example index and unique i d.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaar_HTML.png)

A code segment for the results includes the functions for device, batch in evaluation dataloader with model number and batch, and example index in enumerate to generate the aggregate results.

Now it is time for inference. We have split the dataset into smaller chunks of text, and now we will need to infer through all of them and aggregate the results. The final answer will be the sentence that lies between the highest start token score and the highest end token score.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaas_HTML.png)

A code segment for the answers to compute predictions has a variable string with specified values for all examples, all features, all results, n best size, maximum answer length, and more.

Let us consolidate the answers from the logits.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaat_HTML.png)

A code segment with a print function to print from a specific folder.

We will now predict for the first 10 questions in the dataset for this contract and visualize the answers generated.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaau_HTML.png)

A text output comprises a set of 10 questions, their details, and answers listed together.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaav_HTML.png)

A code segment includes a series of import functions to import relevant packages and datasets.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaw_HTML.png)

A code segment includes the functions to open, read, and write documents from a dataset.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaax_HTML.png)

A text output lists the first 5 and the last 5 rows of case file names. A text at the bottom within square brackets reads, 2914 rows x 1 columns.

### 15.3.3 Legal Research Assistant

In countries following the Common Law system (e.g., UK, USA, Canada, Australia, India), there are two primary sources of law—Statutes (established laws) and Precedents (prior cases). Statutes deal with applying legal principles to a situation (facts/scenario/circumstances which lead to filing the case). Precedents or prior cases help a lawyer understand how the court has dealt with similar scenarios in the past and prepare the legal reasoning accordingly.

When a lawyer is presented with a situation (which will potentially lead to filing of a case), it will be very beneficial to him/her if there is an automatic system that identifies a set of related prior cases involving similar situations as well as statutes/acts that can be most suited to the purpose in the given situation. Such a system shall not only help a lawyer but also benefit a common man, in a way of getting a preliminary understanding, even before he/she approaches a lawyer. It shall assist him/her in identifying where his/her legal problem fits, what legal actions he/she can proceed with (through statutes), and what were the outcomes of similar cases (through precedents).

In this exercise, we will be developing an artificial intelligence legal research assistant that helps to sort cases by their relevance [[1](#606044_1_En_15_Chapter.xhtml_CR1)]. This will help to increase the efficiency of lawyers when performing legal research as relevant cases are more likely to be presented to them first. To start, we will first have to download the dataset and place it in a folder named AILA_2019_dataset.

The dataset can be obtained from this website [[10](#606044_1_En_15_Chapter.xhtml_CR10)]:

[https://​www.​kaggle.​com/​datasets/​ananyapam7/​legalai](https://www.kaggle.com/datasets/ananyapam7/legalai)

Once we are done, we can begin by importing the relevant packages and datasets.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaay_HTML.png)

A code segment includes functions to read and evaluate columns from a given dataset.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaz_HTML.png)

A text output lists the first 5 and the last 5 rows of query-case pairs. The results are presented in columns titled query number, document, and relevance. A text at the bottom within square brackets reads, 145700 rows x 3 columns.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaaa_HTML.png)

A code segment includes functions to read the columns in a given file.

We will need to import the evaluation data which contains labels on whether a case document is relevant to a particular query document. The relevance will be marked as 0 if the document is irrelevant and 1 if it is relevant. This dataset should have a total of 195 relevant query–case pairs.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaab_HTML.png)

A text output lists the first 5 and the last 5 rows of case files. A text at the bottom within square brackets reads, 2914 rows x 1 columns.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaac_HTML.png)

A code segment includes input functions to concatenate to join 2 separate columns into a single file with specified axis.

Now let us import the case documents.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaad_HTML.png)

A text output lists the first 5 and the last 5 rows of case files. A text at the bottom within square brackets reads, 2914 rows x 2 columns.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaae_HTML.png)

A code function to find the length of the data frame.

We will need to know which text came from which case file, so we will concatenate the filenames to the text.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaaf_HTML.png)

A text output reads, 2914.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaag_HTML.png)

A code segment includes input functions to convert lowercase, remove punctuation and character, and then strip, and print the result.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaah_HTML.png)

A text output to convert words to lowercase with removed punctuations, numbers, and special characters. Each word is placed within single inverted commas and is separated by a comma.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaai_HTML.png)

A code segment includes functions to import the files and remove stop words, and then print the results.

There is a total of 2914 case records.

Preprocessing the data

We first need to convert the texts to lowercase, remove punctuation, numbers, and special characters, using RegEx and strip. Numbers are removed as they often do not add much meaning to these texts apart from the dates.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaaj_HTML.png)

A text output to remove stop words. Each word is placed within single inverted commas and is separated by a comma.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaak_HTML.png)

A code segment includes functions to import the file and lemmetize the input data.

The next thing we should do is to remove stopwords. Stopwords are words that do not provide much meaning to a text. These are removed to reduce wasting computation on these words and also ensure that the algorithms do not take them into account.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaal_HTML.png)

A text output of the lemmatization function includes words within inverted commas separated by a comma each.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaam_HTML.png)

A code segment to apply all the techniques such as tokenization, removing stopwords, lemmetization, and join the tested output.

Lastly, we will need to perform lemmatization. Lemmatization allows us to retrieve the base word of a provided word. This allows us to reduce the variation of the tokens used in the text as words with the same meaning would be grouped together. For example, run, runs, and running would all be lemmatized to run.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaan_HTML.png)

A code segment includes input functions to remove specific characters from the given file.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaao_HTML.png)

A code segment includes input functions to clean text under specific conditions.

Now let us put it all together in one function for pre-processing our dataset.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaap_HTML.png)

2 sets of text outputs for text and clean text lists 5 relevant cases numbered 0 to 4.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaaq_HTML.png)

A code segment includes functions to clean text and assign a variable name to it to print top 5 samples.

Let us run our function on all the text and save the outputs under clean_text.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaar_HTML.png)

A text output lists 5 points of relevant cases numbered 0 to 4, with the following text below it. Name clean underscore test, and d type object is listed under it.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaas_HTML.png)

A code segment includes functions to assign specific functions to read the given file.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaat_HTML.png)

A code segment includes functions to assign specific functions to test the given file.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaau_HTML.png)

A code segment include functions to check the changed dataset.

Now we will read in our query documents and perform the same pre-processing steps.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaav_HTML.png)

2 text outputs for the query, and the processed query lists the relevant cases numbered 0 to 4.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaaw_HTML.png)

A code segment for tokenizing the text includes the following input functions. Corpus array processed, train array, query array, tokenized corpus array, and tokenized query array.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaax_HTML.png)

A 3-line text output to check the required function.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaay_HTML.png)

A code segment to strip the test file.

After pre-processing out text, we will need to tokenize them into various tokens to be fed into our model. Tokenization will split the sentence into a sequence of words.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaaz_HTML.png)

A text output lists the first 5 and the last 5 rows of case files. A text at the bottom reads, name name, length 2914, and d type object.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaaba_HTML.png)

A code segment includes functions to import a specific file and check according to a specific test case.

We will strip the “.txt” extension and the “C” in front of each case document so that we can easily compare the results.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabb_HTML.png)

An output text within angle brackets read, rank underscore b m 25 point B M 25 Plus at 0 x 208 c f 32 e c 40.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabc_HTML.png)

A code segment includes input functions to count the length of given arrays and then print them.

For the retrieval algorithm, we will use BM25+ which is an improved variant of the Best Match 25 (BM25) ranking function. BM25 builds upon TF-IDF in order to better represent the relevance function. Like TF-IDF, BM25 rewards term frequency and penalizes document frequency but takes into account the limitations of its assumptions. For example, having twice the frequency of a high occurring word does not make a text twice as relevant. Furthermore, the length of a document compared to the mean document length should be put into consideration as well as more text but the same number of word occurrences would make a document less relevant.

We have set a k1 value higher at 10 as the text is significantly longer in legal applications and higher occurrences of a word is more significant.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabd_HTML.png)

An output text reads, 38.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabe_HTML.png)

A code segment includes input functions to count the length of 2 arrays and assign a variable name to it, and then print it.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabf_HTML.png)

An output text reads, 0.050666666666666665 and 0.19487179487179487.

![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabg_HTML.png)![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabh_HTML.png)![](images/606044_1_En_15_Chapter/606044_1_En_15_Figaabi_HTML.png)

As you can see, by applying our algorithm, we can retrieve 19.5% of relevant texts by searching the top 15 documents out of 2914.

**Exercises**

1.  (1)

    Explain the difference between Limited Partnership and Limited Liability Partnership.

2.  (2)

    Explain the difference between a C-corporation and an S-corporation.

3.  (3)

    List at least five different types of business laws.

4.  (4)

    Identify three ways that artificial intelligence could potentially be used in business law.

5.  (5)

    Develop artificial intelligence solutions for predicting the judgement of a court.

    We will utilize this dataset [[2](#606044_1_En_15_Chapter.xhtml_CR2)]:

    [https://​www.​kaggle.​com/​datasets/​deepcontractor/​supreme-court-judgment-prediction](https://www.kaggle.com/datasets/deepcontractor/supreme-court-judgment-prediction)

    This dataset consists of information collected about various court proceedings and whether the first party won the case.

    In this exercise, try to use what you have learnt so far to develop a model that can classify whether who won the case.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2023T. T. Teoh, Y. J. GohArtificial Intelligence in Business ManagementMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-99-4558-0_16](https://doi.org/10.1007/978-981-99-4558-0_16)

# 16. AI in Business Strategy

Teik Toe Teoh^([1](#606044_1_En_16_Chapter.xhtml_Aff5) [ ](#606044_1_En_16_Chapter.xhtml_ContactOfAuthor3)) and Yu Jin Goh^([2](#606044_1_En_16_Chapter.xhtml_Aff6) [ ](#606044_1_En_16_Chapter.xhtml_ContactOfAuthor4))(1)Nanyang Technological University, Singapore, Singapore(2)Singapore, SingaporeTeik Toe Teoh (Corresponding author)Email: [ttteoh@ntu.edu.sg](mailto:ttteoh@ntu.edu.sg)Yu Jin Goh (Corresponding author)Email: [yujin_g1995@hotmail.com](mailto:yujin_g1995@hotmail.com)

> **Learning outcomes:**
> 
> *   Be able to define what are business strategies.
>     
>     
> *   Be able to list examples of business strategies.
>     
>     
> *   Be able to list and understand various commonly used business strategy frameworks.
>     
>     
> *   Be able to list different examples of barriers to entry.
>     
>     
> *   Identify ways that artificial intelligence can be applied to business strategy.
>     
>     
> *   Develop artificial intelligence solutions for recommending acquisitions and identifying closest competitors and SWOT analysis.

## 16.1 Introduction to Business Strategy

A business strategy is an organized approach to accomplishing a company’s overarching aims and objectives. It defines how a firm intends to compete in its selected market, including the products and services it plans to offer, intended customer demographics, and sales and marketing strategies. A business strategy may also include details about the organization’s structure, alliances, and other factors that are important to the company’s success. A business strategy’s main objective is to develop a sustained competitive advantage for the organization.

### 16.1.1 Types of Business Strategies

1.  1.

    **Cost leadership**

    This strategy involves being the lowest cost producer in a market. Companies using this strategy aim to produce goods or services at a lower cost than their competitors, which allows them to offer lower prices to customers. Walmart is a well-known example of a company that uses a cost leadership strategy.

2.  2.

    **Differentiation**

    This strategy involves creating a unique product or service that is not offered by competitors. Companies using this strategy aim to differentiate themselves from competitors by offering something that is unique and valuable to customers. Apple is an example of a company that has used a differentiation strategy to great success.

3.  3.

    **Market niche**

    This strategy involves targeting a specific, narrow market segment with specialized products or services. Companies using this strategy aim to become the best in their chosen niche, rather than trying to compete in a broader market. Tesla is an example of a company that has used a market niche strategy, focusing on electric cars and sustainable energy.

4.  4.

    **Diversification**

    This strategy involves adding new products, services, or markets to a company’s portfolio. Companies using this strategy aim to reduce risk by spreading their investments across different areas. GE is an example of a company that has used a diversification strategy, with businesses in industries such as aviation, healthcare, and energy.

5.  5.

    **Structuralist**

    A structuralist business plan is founded on the existing market and industry standards. Everything, from goods to processes, is designed around the current market environments and industry standards, and the company strategy is built around it.

6.  6.

    **Growth**

    Growth strategies are focused on increasing a company’s size and market share. This can be accomplished through entering new markets, inventing new goods or services, or acquiring other businesses. Growth strategies can be risky but can also lead to increased market share and profitability.

7.  7.

    **Price-skimming**

    Price-skimming strategies involve charging a high price for a product or service in the early stages of its life cycle. This can be an effective strategy for companies with a strong brand or a unique product that is in high demand. The goal of price-skimming is to maximize profits while demand is high before competition enters the market and prices drop.

8.  8.

    **Acquisition**

    Acquisition strategies involve acquiring other companies to achieve strategic objectives, such as growth, cost savings, diversification, competitive advantage, or access to new technology or resources. Acquiring a company can be a fast and efficient way to achieve these objectives, but it can also be risky and requires careful planning and execution.

### 16.1.2 Business Strategy Frameworks

Strategy frameworks are tools that help businesses structure their ideas and guide them as they grow and achieve their goals. They are often used to examine and build strategies. The following are some strategy frameworks which are commonly employed:

1.  1.Porter’s Five Forces: This framework as shown in Fig. [16.1](#606044_1_En_16_Chapter.xhtml_Fig1), developed by Michael Porter, examines the competitive forces in an industry and how they impact a company’s ability to generate profits. It can help a company to understand the competitive landscape and identify potential opportunities for differentiation or cost leadership.![](images/606044_1_En_16_Chapter/606044_1_En_16_Fig1_HTML.png)

    A chart titled Porter’s five forces. It lists the symbols for the following. Threat of new entrants. Bargaining power of buyers. Threat of substitute products or services. Bargaining power of suppliers. Rivalry among competitors.

    Fig. 16.1

    Porter’s five forces

2.  2.BCG Matrix: The Boston Consulting Group (BCG) matrix, shown in Fig. [16.2](#606044_1_En_16_Chapter.xhtml_Fig2), is a tool for analyzing a company’s portfolio of products or business units. It lists various products on a chart of annual growth against market share. It helps a company to visualize which business units generate the most profits and which use the most resources. This information can be used to make strategic decisions about which business units to invest in, divest, or grow.![](images/606044_1_En_16_Chapter/606044_1_En_16_Fig2_HTML.png)

    A, 2 by 2 matrix titled B C G matrix, the growth-share matrix. It plots market growth rate versus market share. The cells are stars, question marks, cash cows, and dogs.

    Fig. 16.2

    Boston consulting group matrix [[6](#606044_1_En_16_Chapter.xhtml_CR6)]

3.  3.Value Chain Analysis: Value chain analysis, shown in Fig. [16.3](#606044_1_En_16_Chapter.xhtml_Fig3), is a tool that helps to identify the activities that a company performs and the value that is added at each step. It helps a company to understand how it creates value and where it can create more value.![](images/606044_1_En_16_Chapter/606044_1_En_16_Fig3_HTML.png)

    A chart for the value chain. It lists primary and support activities with profit. Inbound logistics, operations, outbound logistics, marketing and sales, and service are primary activities. Firm infrastructure, human resource management, procurement, and technology development are support activities.

    Fig. 16.3

    Value chain analysis [[10](#606044_1_En_16_Chapter.xhtml_CR10)]

4.  4.PESTLE analysis: PESTLE analysis shown in Fig. [16.4](#606044_1_En_16_Chapter.xhtml_Fig4) is a tool that helps to identify the external factors that may impact a company. It looks at the political, economic, social, technological, legal, and environmental factors that can influence a business.![](images/606044_1_En_16_Chapter/606044_1_En_16_Fig4_HTML.png)

    A circular chart of PESTLE analysis. Moving clockwise the chart lists 6 illustrations titled political, economic, social, technological, legal, and environment.

    Fig. 16.4

    PESTLE analysis [[8](#606044_1_En_16_Chapter.xhtml_CR8)]

5.  5.Product Life Cycle Analysis: Analyzing the product life cycle can help a business shape its strategy by providing insights into where a product or service is in its life cycle and what actions the business should take to maximize its revenue and profits. By understanding where a product or service is in its life cycle, a business can make more informed decisions about how to allocate resources and make strategic changes to optimize revenue and profits. Figure [16.5](#606044_1_En_16_Chapter.xhtml_Fig5) shows the different stages of a product’s life cycle.![](images/606044_1_En_16_Chapter/606044_1_En_16_Fig5_HTML.png)

    A line graph titled product life cycle. It plots sales versus time with a gradually increasing curve for introduction. The next phase labeled growth sees a rapid rise in the curve. The third phase labeled maturity plots the peak. The fourth phase labeled decline illustrates a fall in the curve.

    Fig. 16.5

    Product life cycle analysis [[9](#606044_1_En_16_Chapter.xhtml_CR9)]

6.  6.SWOT analysis: SWOT analysis, shown in Fig. [16.6](#606044_1_En_16_Chapter.xhtml_Fig6), is a tool that can be used to evaluate a company’s internal strengths and weaknesses, as well as external opportunities and threats. It is often used as a starting point for developing a business strategy, by providing an overview of a company’s current position in the market.![](images/606044_1_En_16_Chapter/606044_1_En_16_Fig6_HTML.png)

    A chart titled SWOT. It lists strengths, weaknesses, opportunities, and threats in 4 labeled blocks. They are arranged in 2 rows and 2 columns.

    Fig. 16.6

    SWOT analysis [[7](#606044_1_En_16_Chapter.xhtml_CR7)]

All these frameworks are designed to help companies to understand their internal and external environment, identify opportunities and risks, and make informed decisions about their business strategy. The choice of which framework to use depends on the company’s goals and what it wants to achieve.

### 16.1.3 Barriers to Entry

Barriers to entry refer to the obstacles that make it difficult for new companies to enter a market and compete with established players. The higher the barriers to entry, the more difficult it is for new companies to enter the market and compete. High barriers to entry can help protect a company’s competitive advantages by making it difficult for new companies to enter the market and compete. This allows established companies to maintain their dominant position and continue to reap the benefits of their competitive advantages.

Companies can develop various barriers to entry to deter potential threats from other companies. Some examples of these are:

1.  1.

    **Technical barriers**

    Developing and maintaining a high-quality, reliable, and scalable solution requires significant technical expertise and resources. This can be a significant barrier to entry for new companies, as they may not have the necessary experience or resources to develop a competitive product.

2.  2.

    **Economies of scale**

    Companies that have already established a large customer base can benefit from economies of scale, which can make it difficult for new companies to compete on price.

3.  3.

    **Network effects**

    In some cases, the value of a product increases as more customers use it. This creates a network effect, which can make it difficult for new companies to attract customers, as their product may not be as valuable without a large customer base.

4.  4.

    **Brand recognition**

    Established companies often have a strong brand recognition and reputation, which can make it difficult for new companies to attract customers.

5.  5.

    **Capital requirements**

    Developing and scaling certain businesses can be capital-intensive, and new companies may not have the resources or access to funding to compete with established players.

6.  6.

    **Intellectual Property**

    Strong patents, trademarks, and copyrights can protect a company’s products or processes, making it difficult for new companies to enter the market.

7.  7.

    **Customer Relationships**

    A company that has established strong relationships with its customers, such as through loyalty programs, can have a significant advantage over new entrants, as it can be difficult for new companies to attract these customers.

8.  8.

    **Government Regulations**

    Certain industries, such as healthcare and energy, are heavily regulated, and the process of obtaining licenses, permits, and approvals can be a significant barrier to entry for new companies.

## 16.2 Artificial Intelligence in Business Strategy

Artificial intelligence has demonstrated magnificent results in strategy development. Games like chess and go have been tackled by artificial intelligence with amazing results, demonstrating strong potential in its application in strategy development. In fact, artificial intelligence has been applied to model and monitor the strategic decision-making of governments and corporations. One such example is a machine learning model based on China’s decision-making called the Policy Change Index which predicts the most relevant issues faced by the country, based on the text provided by the People’s Daily newspapers [[4](#606044_1_En_16_Chapter.xhtml_CR4)]. This information highlights what current issues are the government most concerned with and hence would provide clues to how the Chinese government will be allocating its resources.

However, completely automating corporate strategies using artificial intelligence is still far away in the future. Artificial intelligence researchers are working on science fiction concepts such as artificial general intelligence, but it is a long way to go before these ideas get realized and that form of AI is simply irrelevant to the present. While many use cases of artificial intelligence show promise in strategy, it generally works well in conditions where the consequences of each action are known before making a decision. However, it is only until recently that artificial intelligence has had some success in making decisions under incomplete information scenarios. Furthermore, understanding how complex artificial intelligence algorithms make decisions is still largely unsolved. Furthermore, strategic decisions have enormous repercussions. Thus, it is imperative for executives to be able to understand the reasons behind its predictions and identify which set of data is it extrapolating from. Only then they are able to assess whether they can trust these predictions.

While it is not possible to perform a high level of automation on strategic business decisions, there are many possibilities for incorporating AI into strategy building blocks to significantly improve the decision-making process. Artificial intelligence can be used to assist and crawl through large amounts of data points from various sources such as reviews, financial statements, and social media to analyze the competitive landscape businesses face. Through such use cases, artificial intelligence can help provide useful insights to business leaders for strategic decision-making. In this chapter, we will go through some examples of use cases that artificial intelligence can bring.

## 16.3 Applications of AI in Business Strategy

### 16.3.1 Startup Acquisition

Mergers and acquisitions (M&A) activity has been demonstrated to be highly linked with corporate performance and is becoming an increasingly important aspect of a successful business strategy in today’s society. Acquiring successful startups can bring many benefits to larger businesses. By capitalizing on the strengths of the acquired company’s targets, the acquiring company can expand its primary business or access brand new markets for revenue growth. These are some of the reasons that acquiring a startup can be a good business strategy [[2](#606044_1_En_16_Chapter.xhtml_CR2)]:

1.  1.

    **Filling a product gap**

    Rather than developing technology from scratch, businesses frequently acquire and integrate it into their product pipeline. In order to complement their primary offering, businesses frequently purchase an anchor component in a new product category. Acquisitions are one strategy that a corporation may employ to improve the primary goods or services that it provides to customers.

2.  2.

    **Expanding the customer base**

    A corporation can expand through the acquisition of a target with a relevant consumer base. This can assist the organization reach new markets and increase the reputation of the product/service, allowing it to achieve a greater market share.

3.  3.

    **Recruiting domain experts**

    Possessing the appropriate competencies may provide a significant edge over one’s competitors and should be a priority for any business. By acquiring experienced personnel, M&A may improve the acquirer’s internal capabilities and core product. These are relatively minor acquisitions that will complement the acquirer’s main digital business strategy and skills.

For companies that are looking to use strategic acquisitions as a business strategy, monitoring and identifying successful startups to acquire would be highly important. However, investigating whether a company is worth acquiring requires a lot of research and can be very time-consuming. It becomes even more difficult as identifying suitable acquisition targets can be very challenging when there are hundreds of thousands of startups across the world. In this aspect, predicting startup success can be useful to pre-filter potential acquisition targets and facilitate strategic acquisitions.

In this example, we will work on predicting the likelihood that a startup is worth acquiring [[1](#606044_1_En_16_Chapter.xhtml_CR1)].

The data can be obtained from [[3](#606044_1_En_16_Chapter.xhtml_CR3)]:

[https://​www.​kaggle.​com/​datasets/​manishkc06/​startup-success-prediction](https://www.kaggle.com/datasets/manishkc06/startup-success-prediction)

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaa_HTML.png)

A list of python code header files. It imports pandas, numpy, mat plot lip dot p y plot, seaborn, s k learn dot model selection, s k learn dot linear model, preprocessing, decomposition, feature selection, and ensemble. It uses the train test split command.

Let us read the data.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaab_HTML.png)

A 2-line code and data in 4 tables with 5 rows. The first line reads d f equals p d dot read c s v left parenthesis double quotation business underscore strategy slash startup data dot c s v double quotation end right parenthesis. The second line reads d f dot head left parenthesis right parenthesis.

Now let us see what columns are there.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaac_HTML.png)

A code. It reads d f dot info left parenthesis right parenthesis. Data from class, pandas dot core, in 3 columns and 10 rows. It lists columns titled, hash, column, non-null count, and D type.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaad_HTML.png)

Continuation of data from class, pandas dot core, in 3 columns and 49 rows. It lists columns titled, hash, column, non-null count, and D type.

Let us drop the irrelevant columns such as location information.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaae_HTML.png)

A 7-line code to drop the following irrelevant columns. They are labeled unnamed 0 and 6, i d, state code, category code, state code 1, latitude, longitude, zip code, city, name, closed at, founded at, first funding at, last funding at, and object I d. Data in 5 by 5 rows and 3 to 6 columns.

As we can see from the data, label 1, indicates that a startup was successful and was acquired by another company, whereas 0 means that a startup was not successful.

Now let us check out data for empty values.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaf_HTML.png)

A code to check out data for empty values, and the output. The code reads. d f dot is null left parenthesis right parenthesis, dot sum left parenthesis right parenthesis, dot sort underscore values left parenthesis ascending equals false right parenthesis, dot head left parenthesis right parenthesis.

We have 152 empty values in both the “age_first_milestone_year” and “age_last_milestone_year” columns. We will fill these empty values with the median values of the column.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaag_HTML.png)

A code to fill the 152 empty values in both age first and age last milestone years with the median values of the column. The code uses the fill n a method with the median for both age first and last milestone years. The parameter assigned to in place is true.

Now we need to separate the features from the ground truth labels.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaah_HTML.png)

A 2-line code. The first line reads X = d f dot drop left parenthesis left bracket double quotation status double quotation, double quotation labels double quotation, right bracket, axis = 1 right parenthesis. The second line reads Y = d f dot labels.

We will split our dataset into training and testing with a ratio of 70% in training and 30% in testing.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaai_HTML.png)

A code. It reads X train, X test, Y train, Y test = train test split, left parenthesis X, Y, test size = 0.30, random state = 42 right parenthesis.

We will normalize each feature to have mean 0 and standard deviation 1\. This will allow our features to equally weighted when using PCA to perform dimensionality reduction.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaj_HTML.png)

A code. It reads scaler = standard scaler left parenthesis right parenthesis, scaler dot fit left parenthesis X train right parenthesis, X train = scaler dot transform left parenthesis X train right parenthesis, X test = scaler dot transform left parenthesis X test right parenthesis.

We can see how much of the original data is explained by the number of principal components used in the graph below. As you can see, the last few principal components do not contribute as much after the 90th percentile.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaak_HTML.png)

2 set of codes with 29 decimal numbers in between it. The first code has n components, p c a dot fit transform, explained variance ratio, and n p dot cumsum. The second code has n components, p c a new dot fit transform, new explained variance ratio, and new n p dot cumsum.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figa_HTML.gif) A line graph. It plots a concave-down increasing curve. It has the following approximated values. (0, 0.15), (5, 0.41), (10, 0.61), (15, 0.78), (20, 0.9), (25, 0.98), and (28, 1.0).

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figb_HTML.gif) A line graph. It plots a concave-down increasing curve. It has the following estimated values. (0, 0.14), (2.5, 0.31), (5.0, 0.42), (7.5, 0.52), (10, 0.62), (12.5, 0.7), and (17.5, 0.85).

Let us use PCA to transform our features.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaal_HTML.png)

A, 2 line code. It reads X train p c a equals p c a new dot transform left parenthesis X train right parenthesis. X test p c a equals p c a new dot transform left parenthesis X test right parenthesis.

Now we can train our model. We will train the random forest classifier algorithm to predict the success of the startups and evaluate it on the test set.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaam_HTML.png)

An algorithm and output. It uses the random forest classifier, forest fit, forest predict, classification report, confusion matrix, and accuracy score functions. It trains a random forest classifier, makes predictions on both training and test sets, and evaluates the classifier’s performance.

Let us predict the probability of success for the first 10 startups in the test set.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaan_HTML.png)

A code to predicts the probability of success of the first ten startups in the test set. It includes ground truth in zip, forest dot predict proba, round, and print functions. The output has 10 decimal numbers with 1 or 0 value next to it.

Now let us rank the startups by most likely to become successful and identify the top 5 most worth looking into, according to our model.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaao_HTML.png)

An algorithm and output. It uses the forest predict proba, probability of success a r g sort, and print functions. It identifies the top 5 startups that are most likely to succeed. The output gives the list of startups that are most likely to succeed in the test set and probabilities.

### 16.3.2 Identifying Closest Competitors

Brands are often compared against one another in various reviews, and this can provide insights to business leaders on which companies do they have to watch out for the most within their industry. In this example we will map out the competitive landscape and see which brands are often mentioned together in reviews [[5](#606044_1_En_16_Chapter.xhtml_CR5)].

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaap_HTML.png)

A list of python code header files. It maps out the competitive landscape and lists the brands that are often mentioned together in reviews by importing various libraries. It downloads package stop words, Word Net and Punk T to a location and displays package is already up to date. It displays True, at end.

The model details table lists which brand does a car model belong to.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaq_HTML.png)

A code to list the brand of a car model reads. model details = p d read c s v left parenthesis r double quotation business strategy backward slash text hyphen mining hyphen car hyphen review hyphen data backward slash models c s v double quotation right parenthesis, model details head left and right parentheses.

The attributes table categorizes various key words into topic categories.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaar_HTML.png)

A code to categorize key words into topics reads. attributes = p d read c s v left parenthesis r double quotation dot backward slash text hyphen mining hyphen car hyphen review hyphen data backward slash attributes c s v double quotation right parenthesis, attributes head left parenthesis right parenthesis.

The aspirational table lists words that represent interest in purchasing a particular model.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaas_HTML.png)

A code and output. It reads aspirational = p d read c s v left parenthesis r double quotation business strategy backslash text hyphen mining hyphen car hyphen review hyphen data backslash aspirational c s v double quotation right parenthesis, aspirational head left parenthesis right parenthesis.

In this example, we have extracted text reviews from this forum: [https://​forums.​edmunds.​com/​discussion/​7526/​general/​x/​midsize-sedans-2-0](https://forums.edmunds.com/discussion/7526/general/x/midsize-sedans-2-0)

The forum discusses on various mid-size sedan models and brands which provides useful insights on how people view the various car brands for the mid-size sedan category.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaat_HTML.png)

A code and output in 5 columns. It reads d f = p d read c s v left parenthesis r double quotation business strategy backslash text hyphen mining hyphen car hyphen review hyphen data backslash Edmunds extraction c s v double quotation right parenthesis. d f head left parenthesis right parenthesis.

We will begin preprocessing the reviews by decontracting contractions by converting words such as “won’t” into “will not.”

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaau_HTML.png)

A code to expand specific and general contraction words. It imports re and applies the de-contracted phrase function to each row of the data frame.

Next we will remove trailing whitespaces and full stops and perform tokenization to split the reviews into smaller tokens for text analysis.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaav_HTML.png)

A code and output. It directs to tokenize the comments column. It uses the def token, x dot strip, word underscore tokenize, return token, d f dot apply, lambda row, and token functions and methods. d f left bracket single quotation comment token single quotation right bracket.

The text comes in various cases which is not ideal as the same word could be captured differently due to capitalization. Hence, we will convert all letters to its lower case.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaw_HTML.png)

A code to lower case the tokenized comments. It uses the d e f lower case, ret, words dot lower, ret dot append, d f dot apply, lambda row, and lower case, row. d f dot head left parenthesis right parenthesis. The output has serial numbers, counter, date, user, comment, comment 1, and comment token.

We will do the same for the model details table.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaax_HTML.png)

A code to convert all letters to its lower case for the model details table. It applies the lower function to model underscore details data frame in both columns using the x dot lower function.

In order to determine how the overall brand is viewed between mid-size sedans, we will first begin by replacing all of the car models discussed by their corresponding car brands. This will allow us to aggregate the information provided across various car models in a particular brand.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaay_HTML.png)

A code to replace the model names with brand names by using the in range and d f functions with the if statement. The output lists serial numbers, counter, date, user, comment, comment 1, and comment token. Each column lists five rows ranging from 0 to 4\. The date ranges from April 11 to 13, 2007.

Now we will remove the punctuations from the comments as well and delete all tokens containing empty strings.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaz_HTML.png)

A 10-line code. It directs to remove punctuations. It uses the re dot compile, post underscore punctuation, ret, punctuation dot sub, len, ret dot append, d f, d f dot apply, lambda row, and post underscore punctuation functions and methods.

Stopwords such as “a,” “the,” and “and” do not provide additional information about a review and should be removed to reduce unnecessary computation and increase the emphasis on more important words.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaaa_HTML.png)

A 10-line code. It directs to remove stop words. It uses the set stop words English, def remove stop words, filtered sentence, for w in x, if w not in stop words, filtered sentence dot append w, return filtered sentence, d f dot apply, lambda row, and remove underscore stop words.

Here we will lemmatize our words so that the similar words such as fuel, fueling, and fueled will be converted to fuel. This is best done by providing the part of speech tags to the lemmatizer. The part of speech tag describes whether a word is used as a Noun, Adjective, Verb, or Adverb. Below we will use the averaged perceptron tagger to provide the part of speech tags for each token in the sentences.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaab_HTML.png)

A code to lemmatize words. It uses P O S tagging, n l k t dot download, d f, apply functions, word net P O S. It gives the user a more accurate lemmatization by using the else if statement and word net lemmatization. I f tag starts with J, V, N, R, it returns A D J, verb, noun, A D V, or else noun.

Now we will further remove duplicate words.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaac_HTML.png)

An algorithm. It directs to remove all the duplicate words from the text or comments. The words include all the adjectives and verbs.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaad_HTML.png)

A code reads d f dot head left parenthesis right parenthesis. The output lists columns for serial number, counter, date, user, comment, and comment 1.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaae_HTML.png)

A continuation of output. It lists columns for the serial numbers, counter, date, user, comment, comment 1, comment token, comment token p u n c t, comment token p u n c t stop words, p o s tag, word net p o s, lemmatized, and comment token p u n c t stop words unique.

For this exercise, we will focus on the top 10 most frequently discussed brands with sufficient data points.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaaf_HTML.png)

A code of the frequency distribution. It uses the f r e q dist, range, len, d f, and f dist functions. The f r e q list uses the range, len, model underscore details, unique, f dist, f r e q list dot append, p d dot data frame, and f r e q table dot sort values methods and functions.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaag_HTML.png)

The frequency distribution output code. f r e q underscore table dot head left parenthesis 10 right parenthesis. The output has 3 columns of serial number, model, and frequency.

Now to see which brand is the closest competitor, we will see which brands are often mentioned within the same reviews. This will allow us to determine which cars are often being compared against one another and identify which is the closest competitor. We will create a co-occurrence matrix that counts the number of times two brands appear in a review.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaah_HTML.png)

A code to compare and identify which brand is the closest competitor. It uses the p d dot data frame, range, len, d f, model list, comment token p u n c t stop words unique, and cooccur underscore mat model list. The output has matrix of 10 by 10 car model and comparison values.

Great, now we have created our co-occurrence matrix. However, this needs to be further processed as brands which are more talked about would have higher counts. In order to represent whether the comparison between two cars is more than normal, we will calculate the lift of two car brands. A lift greater than 1 indicates that the two brands are compared more than normal, whereas a lift less than 1 indicates the brands are compared less than normal.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaai_HTML.png)

A code to calculate the lift of 2 car brands. It uses len d f, 5,000, lift p d dot Data Frame, for i and j in range col underscore r e q, total asterisk cooccur underscore mat, model list i, j over f r e q table dot i loc i,1 asterisk f r e q table dot i loc j,1, lift. The output has matrix of 10 by 10 model and values.

Now we will generate a dissimilarity matrix. To do this, we need to calculate the reciprocal of this function and replace infinity values with zero. This is because brands with higher lift values should be closer to one another than those with lower lift values in a distance metric. For example, the high lift value between the Mazda and Subaru should mean that the distance between them is smaller.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaaj_HTML.png)

A code to generate a dissimilarity matrix reads. test = 1 over lift. test = test dot replace left parenthesis n p dot i n f, 0 right parenthesis. test. The output has matrix of 10 by 10 car model and comparison values.

Now we will plot out our results by performing Multidimensional Scaling on our dataset. Multidimensional Scaling finds a nonlinear mapping to map the dissimilarity matrix provided by us, into a 2-dimensional coordinate system that preserves the dissimilarity. This allows us to intuitively visualize which brand is more similar to one another.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaak_HTML.png)

A code to replace i n f with zero. It uses M D S n components, precomputed, m d s dot fit test, results dot fit transform test. It uses another way to plot M D S by results dot embedding, face colors, edge colors, f r e q table model, first dimension, second dimension, and dissimilarity among car brands.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figc_HTML.gif) A dot plot. It plots the second dimension versus the first dimension. It has estimated values labeled Ford (negative 0.6, 0.21), Chrysler (negative 0.5, negative 0.3), Toyota (negative 0.1, 0.5), Honda (0.0, negative 0.6), and Nissan (0.4, 0.2).

Now we have a nice visualization of how similar the public perception of various mid-sized sedan car brands is. From the graph, we can therefore extract valuable insights. Here are some example insights that we can infer from the graph:

1.  1.

    We can see that Toyota is very close to Saturn and Chevrolet, which means that these are their closest competitors that they may need to watch out for as they are being compared more often than normal.

2.  2.

    On the other hand, Toyota is rarely compared with Honda and Mazda. Therefore, competition against brands is less of a concern.

3.  3.

    Interestingly, ford is significantly far from all other brands which indicates that they have been successful in brand differentiation.

### 16.3.3 SWOT Analysis

SWOT analysis is a useful tool for understanding a company’s current position and identifying potential opportunities and risks.

Once a SWOT analysis has been conducted, the information can be used to identify potential opportunities for the company to pursue and areas that need to be addressed. For example, if a company’s strengths include a strong brand and a loyal customer base, it may want to consider a differentiation strategy that leverages those assets. On the other hand, if a company’s weaknesses include high production costs, it may want to focus on a cost leadership strategy.

In addition, SWOT analysis can help a company to identify potential threats and take steps to mitigate them. For example, if a company identifies a potential new competitor entering the market, it may want to consider a strategy to defend its market position.

The results can then be used to inform the development of a business strategy that is well aligned with the company’s strengths and weaknesses, as well as the external market opportunities and threats.

In this example, we will perform an automated SWOT analysis using reviews gathered from the forum in our analysis of the competitive landscape.

First let us reload the earlier dataframe as we will be breaking down the reviews into smaller sentences.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaal_HTML.png)

A code to break down the reviews into smaller sentences. It uses p d dot read c s v, r Business Strategy, Text, Mining, Car, Review, Data, Edmunds extraction dot c s v. The output has columns of serial number, counter, date, user, and comment.

Once again we will perform decontraction

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaam_HTML.png)

A code to perform decontraction. It uses d f dot apply, lambda row, decontracted, row comment, axis=1, d f. The output has columns of serial number, counter, date, user, and comment.

Now we will perform sentence tokenization to break a long review into smaller sentences.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaan_HTML.png)

A code to perform sentence tokenization. It uses for i in d f columns, sentence, comment 1, for col in d f columns, sent d f col dot append line col, sentence append, p d dot Data Frame dot from d i c t. The output has columns of serial number, counter, date, user, comment, comment 1, and sentence.

Now we will perform the same preprocessing on the sentences. However, we will also record down which brands were mentioned and what topics were the reviewers talking about. This will allow us to break down and understand which aspects of a brand are being talked about in the reviews.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaao_HTML.png)

A code to review the sentences by brands and reviews. It uses sentence token, sentence, brand, model, and model details to list. It replaces certain related words to form larger attribute categories.

Now we will drop all entries that do not contain any brands or attributes.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaap_HTML.png)

A 5 line code to drop all entries that do not contain any brands or attributes. It uses brands inplace = True and attributes inplace = True values. It gives the output 2,438.

Now we will drop duplicate words.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaaq_HTML.png)

A code to drop duplicate words. It uses sent underscore d f, sentence underscore token underscore p u n c t underscore stop words underscore unique.

Merge the tokens together into complete sentences for our sentiment analyzer to take in.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaar_HTML.png)

A code to merge the tokens together into complete sentences for our sentiment analyzer to take in. It uses sent underscore d f, processed underscore sentence, join row, sentence underscore token underscore p u n c t underscore stop words underscore unique.

Now let us begin by importing Vader, our sentiment analysis model, and use it to score the sentiment of the sentences.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaas_HTML.png)

A code to import Vader and use it to score the sentiment of the sentences. It uses Sentiment Intensity Analyzer, downloads vader lexicon, sent d f vader score, and sid dot polarity scores, row, processed sentence.

We will collate the results in separate rows.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaat_HTML.png)

A code to collate the results in separate rows. It uses sent d f neutral, vader score, neu, sentiment, and compound.

Let us drop all sentences that are completely neutral.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaau_HTML.png)

A code to drop all sentences that are completely neutral. It reads sent underscore d f dot drop, left parenthesis sent underscore d f, left bracket sent underscore d f, left bracket prime neutral prime right bracket, = = 1.0 right bracket, dot index, inplace = True right parenthesis.

Now we want to find out which attributes were more discussed about for car brands.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaav_HTML.png)

A 17 line code to find out which attributes were more discussed about for car brands. It uses discussed attributes, orient = index, columns = frequency, sort values by frequency, inplace = True, and discussed attributes, index, to list.

Now we can see the most discussed topics with engine having the highest frequency. Let us break our dataframe into smaller dataframes, specific to each of the topics identified.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaaw_HTML.png)

A code to break dataframe into smaller dataframes, specific to each of the topics identified. It uses topic d f s, for a t t r in a t t r list, and a t t r in row attributes.

Now that we have broken down our data into relevant topics, let us perform a SWOT analysis for Saturn.

In SWOT analysis, we can define the strengths of our company as areas where our company has a higher sentiment score in comparison to the industry average. Similarly, the weaknesses will be defined as area which our company is performing poorly in as compared to the industry.

Opportunities and threats are external factors which will come from our competitive landscape. This will be done by analyzing the sentiments of our competitors and categorizing them as threats if they are close or above our sentiment score for that category. On the other hand, if the sentiments of our competitors are lower compared to ours significantly, we will classify it as an opportunity that we can differentiate our brand by and capitalize on.

To make things simpler, let us analyze reviews which mention about 1 brand in the sentence as comparisons between two brands can be more complex to analyze.

First let us begin by defining the function that will provide us with brand and industry scores.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaax_HTML.png)

A code of 21 lines to define the function that will provide with brand and industry scores. It uses brand scores, industry scores, topic d f s, a t t r, sentiment, and brands. For attributes which were not mentioned in the reviews, it has to be set equal to the industry.

Great, now let us pretend that we are working for Chevrolet and want to perform a SWOT analysis for our company. Let us see how we fare.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaay_HTML.png)

A code to perform SWOT analysis for Chevrolet. It uses Chevrolet, chevrolet scores, industry scores, sentiment scores, a t t r list, and topic d f s. The output is as follows. Performance 0.108 0.229\. Look 0.469 0.33\. Cost 0.639 0.227\. Gas 0.219 0.229\. Size 0.178 0.296.

Our scores look pretty decent.

Now that we have our brand’s sentiment scores against the larger automotive industry, let us categorize them into strengths and weaknesses.

Let us set some thresholds to define what would we consider a strength or weakness. Here we will define attributed with scores that are at least 0.05 higher against the industry to be classified as strengths, and attributes with scores at least 0.05 below the industry to be considered as weaknesses.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaaz_HTML.png)

A code to identify strength or weakness. It uses if score minus industry scores a t t r greater than 0.05, strengths dot append, if score minus industry scores a t t r lesser than 0.05, weaknesses dot append.

Now let us see what the scores are for some of our closest competitors, Saturn and Toyota.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaaba_HTML.png)

A code to check the scores for closest competitors, Saturn and Toyota. It uses both brands scores, industry scores = get brand sentiment scores, for a t t r round score, 3, and round industry scores, a t t r, 3.

We will now compare Chevrolet’s sentiment scores to our competitors’ sentiment scores. This time we will be stricter as it is important to monitor companies that we are close to in terms of performance. Therefore, we will list competitors that are within 0.05 of our score to be threats that need to be monitored. Subsequently, we will list our competitors’ attributes that have a score greater than our corresponding score ![$$+0.05$$](images/606044_1_En_16_Chapter/606044_1_En_16_Chapter_TeX_IEq1.png)  as threats that are stronger than us. Lastly, we will list our competitors’ attributes that have a score less than our corresponding score  ![$$-0.05$$](images/606044_1_En_16_Chapter/606044_1_En_16_Chapter_TeX_IEq2.png)  as opportunities.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaabb_HTML.png)

A code of 26 lines to identify opportunities or threats. It uses for a t t r, score in Chevrolet scores dot items, if Toyota scores a t t r lesser than score minus 0.05, opportunities dot append, if a b s Toyota scores a t t r minus score lesser than 0.05, threats dot append.

Let us collate our results from our SWOT analysis.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaabc_HTML.png)

A code collates the result from SWOT analysis. It gives print strengths for strength in strengths, print weaknesses for weakness in Weaknesses, print opportunities for opportunity in opportunities, and print threats for threat in threats.

![](images/606044_1_En_16_Chapter/606044_1_En_16_Figaabd_HTML.png)

A list. Opportunities. Toyota's cost is weaker than ours. Saturn's look is weaker than ours. Saturn's cost is weaker than ours. Threats. Toyota's performance is stronger than ours. Toyota's look is close to ours. Toyota's gas is close to ours. Toyota's size is stronger than ours.

Great, so now we know that we are maintaining our competitiveness against Toyota and Saturn through our cost advantage and better looking cars. On the other hand, we will need to improve our performance and size.

**Exercises**

1.  1.

    Define what is a business strategy.

2.  2.

    List three different examples of business strategies.

3.  3.

    List three different commonly used business strategy frameworks and explain how it helps the business in developing a business strategy.

4.  4.

    List three different examples of barriers to entry.

5.  5.

    Identify two ways that artificial intelligence can be applied to business strategy.

IndexAAccuracy15, 25, 30, 33, 37, 38, 40–43, 5254, 61, 94–96, 98, 99, 110, 150, 153–155164, 170–172, 187, 219, 221, 230, 231, 239243–245, 265, 266, 268–270, 285, 290, 293, 294302, 352Acquisitions309, 338, 345Activation function40, 267Adamax Optimizer21, 40, 41, 52Adam Optimizer94, 98, 243Advertising178, 210–212, 218AlexNet95AlphaGo6Anomaly5, 236, 238, 239, 261Anomaly detection5, 233, 236, 238Antecedent203, 205Antitrust306, 309Apriori Algorithm202, 205Assets257, 284, 287, 288, 306, 307, 367Association rules202–205Audit284Autocorrelation81Autocovariance67Autoregression65, 77, 80, 81BBacklogs229, 232Backpropagation20, 91Bagging18Bag of Words103, 107, 108Bankruptcy285, 286, 306, 309Barriers to entry337, 343Batch normalization96Bayes’ theorem46B-Corporations307, 308Best Match 25 (BM25)333Binary classification29, 33, 36Binary term frequency107Bonds17, 283, 293Boston Consulting Group (BCG) matrix339Branding137, 177, 178, 209, 210, 212, 219–222, 227239, 309, 338, 343, 353–355, 358, 362–367, 369–374Brutlag Algorithm236, 237, 239Bullwhip effect225, 228–233Business formation306, 308Business process management257, 258Business strategy337, 339, 341, 343–345, 367Business structure305–307CCapital283–285, 288, 343Case laws310C-Corporations307Chargeback285, 294Chatbot117, 119–121, 129, 130, 138, 175, 188, 189192, 194, 207, 311Classification4, 11, 15, 29–31, 33–36, 39, 43, 4446, 87, 91, 95, 97, 99, 103, 106109–111, 187, 221, 236, 238, 240, 242, 262267, 284, 290, 292, 308, 351, 352, 372374Clustering5, 57, 215Collaborative filtering156, 197–199, 202Competitive advantage178, 228, 337, 338, 343Competitive landscape analysis210, 212, 339, 344, 353, 367, 372Computer vision57, 231, 239Confidence203–205Confidence band236–239Confidence score30, 118, 293Confusion matrix11, 30, 33, 34, 37, 38, 42, 4345–47, 52, 54, 61, 109, 110, 150, 153–155164, 170–172, 186, 187, 219, 221, 268–270, 290292–294, 302, 352Consequent203, 205Consumer behaviour212, 233Content filtering196, 198Content generation212Content marketing210Contracts231, 261, 284, 305, 306, 309, 310, 315–319321–323Conviction204, 205Convolution87–89, 91, 95–97Convolutional neural networks (CNNs)87, 88, 90, 91, 95, 99, 100, 240241Copyright309, 343Corporate finance283–285Correlation10, 12, 17, 18, 167, 198, 201, 202221Cost leadership337–339Credit default283, 285, 286, 290, 293Credit risk285, 286Cross entropy40–42, 52, 94, 98, 125, 243Customer segmentation209, 212, 218DDecision tree15–18, 38, 39, 52, 54, 155, 264Decoder117, 121, 123–125, 127–129Deep learning11, 158Demand forecasting225, 228, 233Dense layers11, 20, 21, 31, 40–42, 52, 92, 9496, 98, 123, 125, 129, 241, 243Dependent variable5, 9, 13, 72, 73, 75Digital marketing211Dimensionality reduction349Directors93, 142, 143, 167, 169, 307Distribution channels225, 227Diversification18, 338Dropout11, 21, 31, 42, 43, 52, 91, 9294, 98, 241, 243EEarth mover’s distance249Economies of scale343Elbow method57, 59, 61Electronic discovery310Embeddings123–125, 129, 158, 159, 206, 207, 318, 366Employee attrition135, 137, 138, 163–167, 169, 172Employee retention135, 138, 163Employment137, 306, 308Encoder117, 121, 123–125, 127–129, 164, 170–172, 263, 264266Enterprise Resource Planning (ERP)226Epoch21, 41–43, 52, 91, 94, 97, 98, 125160, 161, 243–245Equities283Exponential Moving Average76Exponential Moving Average (EMA)76Exponential smoothing65, 72, 73, 75FFalse negatives33, 294False positives33, 294Feature importance25, 26, 47Financial instruments283Financial statements344Financing283Finetuning87, 97, 242Flattening87, 91, 92, 94, 98, 162, 241, 243Fraud111, 283, 285, 294, 297–299, 302, 313, 315GGovernment6, 137, 142, 309, 344HHeteroskedasticity65, 81Histograms214, 267, 299Human resources135–138, 150, 163, 169Hyperbolic tangent42, 267Hyperparameters88, 89, 319Hyperplane43, 46IImage processing88Imbalanced data46, 153, 270, 271, 290, 294, 298Inception Net95Independence203, 204Independent variable5, 9, 10, 46, 81Inference128–130, 320, 366Intellectual property306, 308, 309, 343Invariance90Investors283, 307, 308Invoice199, 201, 232, 276, 284KKanban system230Kernel functions44Key performance indicators (KPIs)230K-fold cross validation171, 265K-means61, 213, 215, 216K-nearest neighbours267, 291LLabor laws137Laws137, 285, 305, 306, 308–310, 323, 324LBFGS Optimizer52Lead nurturing177Lead qualification175–177, 179, 180Leads175–177, 179–189, 210, 211Lead scoring175, 179, 180, 183, 187, 207Lean management230, 231Leaves136, 138Legislation284, 305, 306, 309, 310Lemmatization115, 329, 331, 353, 359, 360, 362Level65, 68, 72–75Liabilities137, 287, 288, 306, 307Lift203–205, 364, 365Limited liability307, 308, 313, 317Linear regression13, 15, 27, 34, 36, 52, 77Loans25, 283–286Logistic regression34–36, 38, 40, 187, 219, 290, 292, 293Long short-term memory (LSTM)117, 123–125, 128, 129Loss function40, 125, 244, 254Loyalty programs344MMachine learning25, 33, 103, 109, 142, 178, 202, 211230, 262, 267, 286, 298, 344Marketing12, 114, 175, 179, 180, 199, 206, 209–213218, 219, 271, 337Marketing-qualified leads211Marketing strategy209Market research209–211Market share338, 339, 345Mean31, 67, 83, 84, 146, 152, 333, 349Mean squared error (MSE)15–17, 19, 21, 26, 27, 52, 78, 149160, 161Mergers309, 345Monopoly309Moving average process65, 79–81Moving average smoothing76Multidimensional Scaling365NNaive Bayes46, 47Natural language processing (NLP)103, 156–158, 194, 211, 311Nesterov Adam Optimizer160Network effects343Neural network19–21, 40–43, 52, 54, 87–91, 95, 97, 99100, 240, 241, 267Neural network architecture87, 95, 117, 130Niche210, 338Non-profit308Normalization96, 107, 268, 349OObject detection99Operations225, 226, 231, 257–262, 266–271, 276, 283–285, 308315Optical character recognition271Optimizer21, 40–42, 52, 92, 94, 98, 125, 159160, 243Order batching229Ordinary least squares14Outliers21–23, 34–36, 43, 268Overfitting16, 18, 43, 301PPadding89, 123, 129, 312, 313Parameters14, 20, 23, 44, 80, 232Partnerships230, 306, 307, 309Part of speech tagging114Patent343Payables284Payment194, 232, 285, 286, 294Payroll135, 136, 276, 309Perceptron91, 114, 209, 329, 330, 359, 360, 366PESTLE analysis339Policies135, 137, 138, 257, 284, 344Pooling90–92, 94, 96, 98Porter’s five forces339Precedents324Predictive maintenance267, 268, 271Preprocessing11, 30–32, 49, 92, 119–121, 123, 129, 139164, 185, 213, 220, 241, 264, 267, 294301, 327, 331, 332, 346, 355, 369Price-skimming338Pricing180, 209, 231, 232Principal Component Analysis (PCA)291, 292, 294, 346, 349–351Product development210, 211Product lifecycle341Promotions209, 210, 218, 229Prospecting175–177, 180–183, 188, 189QQuality assurance225, 231, 239, 240, 257, 259, 261Question and answer117, 120, 121, 123, 127–130, 311, 316–318, 321323RRadial basis function (rbf)44, 45Random forest17–19, 25, 38, 39, 52, 54, 149, 155351, 352Receivables284, 288Recommender systems138, 156, 159, 160, 162, 195, 196, 198199, 201, 202, 204, 205, 207Recruitment135, 136, 138, 150–153, 163Regression5, 9, 10, 13, 15, 21, 27, 2934–37, 43, 52, 54, 77, 81, 149, 187219, 249, 267, 290, 292Regularization43, 96Regulations137, 284, 285, 305, 306, 308–310, 313, 344Reinforcement learning7Residual67, 69–71, 81, 83, 84Residual connections97ResNet95, 97–99Reverse logistics227RMSprop Optimizer42, 125Robotic process automation (RPA)231, 232, 271, 276, 284Root mean square error (RMSE)9, 15, 17–19, 21, 26, 27, 78SSalary5, 9, 10, 135–141, 146–152, 165, 169, 170308Sales12, 175–180, 187–189, 194, 199, 206, 207, 209–211213, 219, 225, 227, 230, 249, 288, 309337Sales qualified leads175, 176Scaling31, 301, 346, 349, 365Scheduling138, 271S-Corporations307Search engine optimization (SEO)210, 211Seasonality65, 67–73, 75, 80, 229, 234–237Semantic segmentation100Sentence classification103Sentiment analysis212, 371–375Seq2Seq117, 121, 312Shareholders283, 307, 308Shortage gaming229Sigmoid35, 36, 40–42, 44, 45, 52, 243Silhouette score213, 215Simple moving average (SMA)76Six Sigma257, 259Social media marketing211Softmax40, 91, 94, 98, 125Sole proprietor306Speech117–119, 359Speech to text117, 119Standard deviation31, 81, 349Standardization31Stationarity65, 67, 68, 80, 81Statutes310, 324Stemming114, 115Stockouts230, 232Stopwords219, 220, 328, 331, 332, 353, 354, 359360, 362, 363, 371Strategy frameworks339, 343Stride88–90, 94, 319, 320Structuralist338Structured data11, 103Summarization290, 292, 305, 311, 315Supervised learning6, 7, 57Supplier relationship management (SRM)232Supply chain225–232, 239, 245, 249, 259–261Support187, 203–205, 352Support vector machine43–46, 286SWOT analysis337, 341, 367, 372, 373, 376Synthetic Minority Oversampling Technique (SMOTE)150, 153, 171, 172, 270, 286, 290–292, 294301TTalent management136Target audience175, 209–211Targeted advertising212, 218Taxation306–309Term frequency103, 107, 108, 333Term frequency and inverse document frequency (TF-IDF)103, 107, 109–112, 219–221, 333Termination135Text classification103, 111Text mining103, 262Time series65, 67, 68, 70, 72, 73, 75–77, 8081, 236, 237Tokenization113, 220, 311, 316, 332, 356, 357, 368Trademark309, 343Training and development138, 156, 163Transfer learning87, 97, 240Trend65, 67–75, 79, 137, 138, 233–236True negative33True positive33UUnderfitting41Unstructured data103, 271Unsupervised learning5–7, 57, 103VValue chain analysis339Vanishing gradient96Variance31, 58, 67, 76, 81, 268Vendor managed inventory (VMI)230VGG1695Vocabulary108, 109, 120, 123, 130WWasserstein distance249, 254Weighted moving average (WMA)76Word embedding158, 206Workplace culture135, 137