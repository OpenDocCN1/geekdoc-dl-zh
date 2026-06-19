![](images/cover.jpg)

![image](images/cover.jpg)

# Implement
NLP Use-cases
Using BERT

![](images/line.jpg)

# *Explore the Implementation of
NLP Tasks Using the Deep Learning
Framework and Python*

![](images/line.jpg)

# Amandeep

![](images/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

**FIRST EDITION 2021**

**Copyright © BPB Publications, India**

**ISBN: 978-93-90684-625**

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

*My beloved Parents
and
Siblings
for their continuous guidance, support,
encouragement, understanding, and
faith in my efforts.*

# About the Author

**Amandeep** was working as a technical lead in the field of software development at the time of publishing this book. He has worked for almost eight years in a few of the top MNCs. He has a wide horizon of interests in coding in Java and Python with an inclination in deep learning. He has worked in numerous data science fields, especially Natural Language Processing. He completed his master's degree with a specialization in Data Analytics from the Birla Institute of Technology and Science, Pilani. He has reviewed a few research papers under ‘IEEE Transactions on Neural Networks and Learning Systems’. He has earned certifications from multiple MOOCs on data science, machine learning, deep learning, image processing, natural language processing, artificial intelligence, algorithms, statistics, mathematics, and other related courses.

# About the Reviewers

**Dr. Syed Hassan Amin** has done PhD in Computer Science from Imperial College London, United Kingdom and MS in Computer System Engineering from GIKI, Pakistan. He has worked on Image Processing, Computer Vision, Databases, Business Intelligence and Data Science.

In his current role, Dr. Hassan Amin has been working as Director Technology at i2c inc since 2017\. He has been involved in designing/developing business intelligence solution, and developing organizational capacity for building data science solutions. He has also been involved in guiding solutions for payment fraud, and other applications of data science in payment processing industry. He is a passionate data scientist, teacher, developer and is actively involved in data science discussions and competitions on Kaggle.

**Ojasvi Mehta** is a doctoral candidate in the School of Medicine at the University of Nottingham, UK. Her research concerns investigating the role of the microbiome in human health and diseases. She had studied Bioinformatics for her master’s degree and Biotechnology for her under graduation. She has worked as Research Assistant for two years at the Indian Council of Medical Research, New Delhi where she skilled in scientific documentation and funds management. She holds an enthusiasm for helping mankind through science and that made her work as Research Fellow for over five years as a molecular geneticist at Translational Health Sciences and Technology Institute, Faridabad which is a Department of Biotechnology-funded Institute. After researching molecular genetics Ojasvi intends to shift the paradigm of her interest back to computational and in-silico analysis. Her research interest revolves around data analysis of the high throughput 'omics' data using tools for sequence analysis and statistical inferences implying biostatistics, deep learning and NLP. She has contributed to over seven scientific publications as authors in peer-reviewed journals and has been awarded travel awards to present her work at international conferences.

# Acknowledgement

Writing a book on any topic that is understood very well by beginners requires immense effort. The writing process is similar to passing through a tunnel, where it is dark but when you pass through, you see a valley full of beautiful flowers. This book has given me a similar feeling for which I am very grateful to my parents and siblings for being patient and supporting me during this journey.

My gratitude also goes to the team at BPB Publications for being supportive enough to provide me enough time to finish the first part of the book and also allow me to publish the book in multiple parts, since Natural Language Processing, being a vast and very active area of research, it was impossible to explain classes and types of problems in a single book, especially by not making it too voluminous.

# Preface

This book covers many different aspects of natural language processing through a brief description of different types of problems – starting from text classification to the recent advancements in text analytics with machine learning and deep learning models. The key focus is to set a strong foundation for NLP understanding and then finally leverage the state-of-the-art general-purpose language model named BERT developed by Google. This book describes the theoretical concepts required to solve a problem and talks a little about the mathematical perspective as well to make it easy for the reader to understand. It also provides some cutting-edge solutions to a few advanced problems where we have limited tagged data and a trained model comes as a blessing in disguise.

The primary goal of this book is for anyone looking to develop the fundamental concepts in natural language processing and explore more advanced problems. Typical target readers will be NLP developers who want to learn how to write code in Python to solve some typical text problems using BERT. The reader should have some knowledge of Python as a programming language and some programming experience. Also, it will be good for the reader to have some basic knowledge about natural language processing (though not mandatory) in computers and some basic math background.

This is the first part of the book and it consists of the following 6 chapters which cover the following topics:

**[Chapter 1](#c01.xhtml),** aims at giving a basic understanding of NLP in general. It also explains the different use-cases across different industries and also explains a few techniques used for text preprocessing.

**[Chapter 2](#c02.xhtml),** focuses on the primary use-case of text classification and takes a deep dive into this problem. It also provides some details of different algorithms suitable to solve text classification problems.

**[Chapter 3](#c03.xhtml),** focuses on another use case which is Named Entity Recognition (NER) and describes industry-specific problems around the same. It also explains popular NER models which would be helpful for the readers. It also provides a proven approach to solve NER problems.

**[Chapter 4](#c04.xhtml),** focuses on the state-of-the-art general-purpose trained NLP language model - BERT. It describes the underlying architecture used in BERT and the text vectorization methodology which would be fruitful even if the reader doesn’t like to use BERT as a bundle.

**[Chapter 5](#c05.xhtml),** focuses on solving text classification use-cases via transfer learning with BERT. It explains a little about possible changes in the existing BERT architecture to solve text classification problems.

**[Chapter 6](#c06.xhtml),** discusses the practical implementation of previous chapters with Python code.

# Downloading the coloured images:

Please follow the link to download the
***Coloured Images*** of the book:

# [https://rebrand.ly/j9cia6c](https://rebrand.ly/j9cia6c)

# Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@bpbonline.com](mailto:errata@bpbonline.com)**

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

Did you know that BPB offers eBook versions of every book published, with PDF and ePub files available? You can upgrade to the eBook version at **[www.bpbonline.com](http://www.bpbonline.com)** and as a print book customer, you are entitled to a discount on the eBook copy. Get in touch with us at **[business@bpbonline.com](mailto:business@bpbonline.com)** for more details.

At **[www.bpbonline.com](http://www.bpbonline.com)**, you can also read a collection of free technical articles, sign up for a range of free newsletters, and receive exclusive discounts and offers on BPB books and eBooks.

# BPB is searching for authors like you

If you're interested in becoming an author for BPB, please visit [**www.bpbonline.com**](http://www.bpbonline.com/) and apply today. We have worked with thousands of developers and tech professionals, just like you, to help them share their insight with the global tech community. You can make a general application, apply for a specific hot topic that we are recruiting an author for, or submit your own idea.

The code bundle for the book is also hosted on GitHub at **[https://github.com/bpbpublications/Implement-NLP-Use-cases-Using-BERT](https://github.com/bpbpublications/Implement-NLP-Use-cases-Using-BERT)**. In case there's an update to the code, it will be updated on the existing GitHub repository.

We also have other code bundles from our rich catalog of books and videos available at **[https://github.com/bpbpublications](https://github.com/bpbpublications)**. Check them out!

# PIRACY

If you come across any illegal copies of our works in any form on the internet, we would be grateful if you would provide us with the location address or website name. Please contact us at [**business@bpbonline.com**](mailto:business@bpbonline.com) with a link to the material.

# If you are interested in becoming an author

If there is a topic that you have expertise in, and you are interested in either writing or contributing to a book, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/)

# REVIEWS

Please leave a review. Once you have read and used this book, why not leave a review on the site that you purchased it from? Potential readers can then see and use your unbiased opinion to make purchase decisions, we at BPB can understand what you think about our products, and our authors can see your feedback on their book. Thank you!

For more information about BPB, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/)

# [CHAPTER 1](#toc.xhtml_c01)

# [Introduction to NLP and Different Use-Cases](#toc.xhtml_c01)

# [Introduction](#toc.xhtml_s1a)

This chapter will introduce the Natural Language Processing concept in simple words that can easily be understood by any novice. Additionally, readers would get to know a brief introduction of 10+ NLP use-cases, which will build better exposure to the applicability of NLP, along with fundamental pre-processing steps.

# [Structure](#toc.xhtml_s2a)

*   Understanding of NLP
*   List of NLP use-cases
*   Brief Introduction of each use-case
*   Text pre-processing techniques
*   Conclusion

# [Objective](#toc.xhtml_s3a)

To enable the reader for contributing to any discussion related to NLP Use-Cases by providing his views or understanding around the topic.

# [1.1 What is Natural Language Processing or NLP?](#toc.xhtml_s4a)

NLP is an acronym for multiple terms, but in this book, it will stand for Natural Language Processing. **Natural language processing** (**NLP**) is a subfield overlapping artificial intelligence, computer science, and linguistics that focuses on aiding computers to understand the natural language of humans.

It empowers machines to understand the text and the enormous amount of unstructured data, which is growing exponentially. Hence, we can say that NLP will play a pivotal role in next-generation computer systems.

The ultimate objective of NLP is to classify, extract, understand, translate, correct, paraphrase documents written in human languages and thus, utilizes the same to search for answers automatically for the questions or queries asked.

It has been published on various websites that Machine Learning Engineer and Data Scientists come under the top 10 most demanding jobs in the software industry that has the responsibility to inject intelligence in the applications. We have reached some level of saturation for learning from organized or structured data, and there is an ample amount of focus required to extract insights from unstructured data (approximately 80% of internet data is unstructured). It seems to me that text data should be at least 50% of unstructured data. Therefore, finding insights from the text is the need of the hour.

# [1.2 NLP use-cases](#toc.xhtml_s5a)

There are a plethora of NLP use-cases (a few of them are overlapping as well), and brief introductions of the same are provided below. We will take a deep dive into the first two of these in subsequent chapters.

*   Text/Document/Sentence classification
    *   Emotion classification or sentiment analysis
    *   Subjectivity analysis
    *   Sarcasm detection:
    *   Intent classification
    *   Hate speech detection
*   Information extraction
    *   Named entity recognition
*   QA (questions and answers)
*   Chat-bot
*   Relation extraction
*   Entity linking
*   Text summarization
*   Morphological analysis
*   Semantic textual similarity
*   Word sense disambiguation
*   Spelling correction
*   Grammatical error correction
*   Language Modeling
*   Slot filling
*   Topic Modeling
*   Paraphrase generation

# [1.3 Quick sneak on NLP use-cases](#toc.xhtml_s6a)

Let's take a quick overview of mentioned use-cases:

# [Text/Document/Sentence classification](#toc.xhtml_s7a)

It is a supervised machine learning problem where we classify text into one of the predefined categories such as whether the text is having polite language or offensive one.

Text or document may be interchanged, though it depends upon the individual. Additionally, these can have single or multiple sentences. So, some may use document classification for even sentence classification.

There are multiple applications of text classification, which are described below:

# [Emotion classification or sentiment analysis](#toc.xhtml_s8a)

Although some believe that sentiments [shown in square shapes] are after-effects of emotions [shown in oval shapes], we have considered it as one application.

![](images/Figure-1.1.jpg)

**Figure 1.1:** Sentiments and Emotions

In this use-case, the task is to classify emails into any of 3 sentiments/emotions: positive, negative, or neutral.

Real-life use-cases:

*   **Proactive customer feedback**:
    *   The customer support team has the responsibility to keep **NPS** (**Net Promoter Score**), which is an evaluation metric for customer experience or satisfaction level.
    *   Every organization wants to expand its business and feedback plays a pivotal role in doing so; however, it is quite difficult to enforce customers to fill the feedback form as it is a monotonous task.
    *   In such a scenario, one can leverage the interactions, which happen with the customers, based on the daily grind.
    *   In this, we try to extract the satisfaction level of different customersbased on different email communication happening with the clients.
    *   **Bonus Point:** When the customers are large enterprise applications, we can also identify the specific person from a big team, who is not happy with our service. After that, we can simply engage that customer for knowing the feedback and building a better relationship.
*   **Segregator of reviews**:
    *   All e-commerce website has a plethora of user reviews which can be utilized for finding the areas of improvements; nevertheless, before extracting the entities, one needs to classify the reviews into negative reviews and rest type of reviews.
    *   For this classification, we need to classify each review depending upon the sentiments.
    *   Then, we will apply **NER** (**Named Entity Recognition**) on only those reviews that have complaining sentiments.

# [Subjectivity analysis](#toc.xhtml_s9a)

Subjectivity analysis helps in understanding whether the given text contains facts or an expression of one's opinion.

It is a subtask of sentiment analysis on a broader level which is also called **opinion mining**.

It focuses on discovering the subjective or biased or prejudiced words and texts that mark the presence of beliefs and evaluations vs objective words and texts, used to present actual or factual information.

In other words, it is a binary text classification having the following two classes:

*   Objective (facts)
*   Subjective (opinions)

| **Subjectivity analysis** | **Sentiment analysis** |
| Subjective | Positive |
| Objective | Negative |
| Neutral |

**Table 1.1:** Subjective analysis classes

Examples of subjective analysis:

*   **Objective**: I wake up early in the morning.
*   **Subjective**: Waking up early in the morning is a healthy habit.

There is a nice illustration of twitter data about Twitter data using the Text Blob library:

| **Tweets** | **Subjectivity value** |
| Protest at sholinganallurMohamed sathaka.j college of arts and science students against Delhi violence | 0.0 |
| Picture speaks everything!! #ShameOnX | 1.0 |

**Table 1.2:** Subjectivity of tweets

Sample code has been committed in the following location:

**[https://gitlab.com/research_and_publications/books/001_nlp_usecases_using_bert/-/blob/master/chapter_001/subjectivity_analysis.py](https://gitlab.com/research_and_publications/books/001_nlp_usecases_using_bert/-/blob/master/chapter_001/subjectivity_analysis.py)**

Sample output of the same is shown below:

![](images/Figure-1.2.jpg)

**Figure 1.2:** Sample output of committed code

Real-life use-cases:

*   Filtering out objective sentences while extracting insights from social networking websites about different opinions of the person on the street.

# [Sarcasm detection](#toc.xhtml_s10a)

It is a step forward from sentiment analysis, as many times while finding the sentiments, one can encounter ironic language which has been used to mock or convey contempt.

An example is "I work for 40 hours a week for us to be this poor."

*   **Situation:** Wife asked with anger for the reason of being late from her husband, who got late to reach home after his hectic work schedule.
*   **Sarcasm remark:** I was enjoying just 12 hours today for us to be this poor

Let's check out the relation between sentiment analysis and sarcasm detection.

![](images/Figure-1.3.jpg)

**Figure 1.3:** Sentiments and sarcasm

Few approaches for sarcasm detection are depicted below:

Sarcasm Detection

![](images/Figure-1.4.jpg)

**Figure 1.4:** Sarcasm detection methodologies

Real-life use-cases:

*   Election campaigning via social media:
    *   Twitter, Facebook, and etcetera are social networking websites, which are being used by many political parties across the globe.
    *   Since different political parties add sarcasm while spreading things against other political parties, a simple sentiment analysis approach wouldn't suffice the need of identifying areas where one needs to focus; sarcasm identification is of utmost importance.
    *   Please refer Facebook-Cambridge Analytica: data scandal for more details

# [Intent classification](#toc.xhtml_s11a)

It is a type of Natural Language Processing that is used to build intelligent chat-bots. It enables bots to understand the intention of users' requests, which eventually is mapped to some action.

Depending upon the intent, scope of bot application, user profile and few other features which are dependent on the specific business need; the mapped action is executed.

It is a kind of state-machine graph at the back-end of each intelligent chat-bot.

Although it seems quite simple, it is more complex as it captures more context and offers a personalized conversational experience to each user.

Broadly there are two categories of this Implementation:

*   **Rule-based NLP Techniques:**
    *   Rule-based NLP Technique involves leveraging regex patterns to extract the intent from the user's request.
    *   Depending upon different rules configured in the application, requests get classified into pre-configured intents, and eventually, actions will be triggered.
*   **Advanced NLP techniques (using ML/DL):**
    *   Using different vector space models (word2vec, doc2vec, tf-idf, and etcetera) to train the multi-class classification model.
    *   Depending upon the predicted intent, an action is chosen to be applied in the user context.
    *   **Some popular frameworks:**
        *   **Dialog-flow:**
            *   It has been developed by Google, which is supporting both text and voice-based conversational interfaces such as Google Assistant, Amazon Alexa, Mobile apps, Messenger, etcetera.
            *   As it runs on GCP (Google Cloud Platform), it is ready to scale, and it can serve hundreds of millions of users.
            *   It supports many programming languages, including Go, Java, and Python.

                ![](images/Figure-1.5.jpg)

                **Figure 1.5:** Dialog-Flow Flow

                Above figure taken from '**[https://geekflare.com/chatbot-development-frameworks/](https://geekflare.com/chatbot-development-frameworks/)**'

        *   **IBM Watson:**
            *   IBM has built this framework by training neural networks of one billion Wikipedia words.
            *   Watson Assistant helps to industrialize an operational bot quickly.
        *   **Rasa:**
            *   It is an open-source framework that has two components:
                *   **Rasa NLU:**
                    *   Identifies the Intent and Entities
                *   **Rasa Core:**
                    *   Propose the possible next actions with a confidence level.

![](images/Figure-1.6.jpg)

**Figure 1.6:** Rasa-Library Components

Above fig. taken from '**[https://geekflare.com/chatbot-development-frameworks/](https://geekflare.com/chatbot-development-frameworks/)**'

**Real-life use-cases:**

*   **Intelligent chat-bots:**
    *   For a given scope, we have a certain number of intentions which we need to adjust in the chat-bot.
    *   Unfortunately, different persons have a different way of expressing their intents, and fortunately, with the help of AI/ML, we can approximately identify the intention behind a free text.
    *   Once, we can map the intent with the pre-configured intents; we are good to execute the configured action behind it.

# [Hate speech detection](#toc.xhtml_s12a)

Different societies have varied definitions of 'Hate Speech', please find below two popular definitions:

*   "Hate speech is speech that attacks a person or group based on attributes such as race, religion, ethnic origin, national origin, sex, disability, sexual orientation, or gender identity."→ taken from the encyclopedia of the American Constitution.
*   "We define hate speech as a direct attack on people based on what we call protected characteristics—race, ethnicity, national origin, religious affiliation, sexual orientation, caste, sex, gender, gender identity, and serious disease or disability. We also provide some protections for immigration status. We define attack as violent or dehumanizing speech, statements of inferiority, or calls for exclusion or segregation."→ by Facebook.

For more details, please refer to the following link:

*   **Hate speech detection:** Challenges and solutions
*   Hate Speech Identification

Real-life use-cases:

*   Election campaigning via social media: Already discussed in sarcasm detection brief Introduction.

# [Information extraction](#toc.xhtml_s13a)

Information extraction is a concept of automatically extracting useful information from an unstructured or semi-structured text, which can be represented in some structured schema.

It generally comprises of three-steps:

*   Named Entity Recognition (NER)
*   Named Entity Linking (NEL)
*   Relation Extraction

**Information Extraction vs Information Retrieval:**

*   Information Extraction (IE) extracts structured information from structured or semi-structured data.
    *   Extracting details, such as product brand, model number, price, body type, warranty tenure, etcetera from the textual product description.
*   Information Retrieval (IR) retrieves information (documents in most cases) to satisfy an information need. Information need is expressed in terms of queries. For example:
    *   If you want to know about Narendra Modi, this is the information you need.
    *   You form a query like "details about Narendra Modi (say)" and you fire it on Google.
    *   Google retrieves documents related to Narendra Modi. This retrieval of documents is called as Information Retrieval.

Is it the same as the question answering system?

| **Information extraction** | **Question and answering system** |
| It can just extract entities | It is a step forward of IE and can answer complex queries. |
| Unstructured ---> structured | Intelligent search engine with specific answers |

**Table 1.3:** Question & answering system VS chat-bots

**Named Entity Recognition** (**NER**) is one of the techniques used for IE.

# [Named Entity Recognition (NER)](#toc.xhtml_s14a)

Named Entity Recognition is all about locating and extracting fields from unstructured text.

These fields could be, for instance, names of person, location, organization, etcetera; other quantitative attributes in the text such as duration, time, timestamp, and many domain-dependent custom tags such as the ID of a particular instrument (banking domain), circuit (telecom domain), tournament (gaming domain) and so on.

Additionally, these fields could be one word or a combination of words. To exemplify, '2020-02-20 22:00:22' is a combination of two words if we are using a simple word tokenizer (tokenizing the sentences using space as the delimiter)

NER data tagging for the text "I am currently associated with Orange Business Services, which is a France-based telecom company. It has its presence in more than 200 countries; however, it just has a total of 7 to 8 MSEs across the globe which are imperative for Orange operations. In Asia, it has branches in Gurgaon and Mumbai, and Gurgaon office is the largest MSE across the world." is shown below:

**NOTE: Following images have been taken from the demo tool provided by explosion.ai.**

![](images/Figure-1.7.jpg)

**Figure 1.7:** NER tagging via a pre-trained model by explosion.ai

Another illustration is "The Indian military attacked the check post on 2020-02-20 at sharp 22 hours, which proved to be imperative for successful colonization of the enemy territory.".

**NOTE: Following images have been taken from the demo tool provided by explosion.ai.**

![](images/Figure-1.8.jpg)

**Figure 1.8:** NER tagging via a pre-trained model by explosion.ai

Another illustration is "When Amandeep thought to buy a new smartphone online; he first started exploring Amazon during Great India Sale. Later, he realized that Flipkart has a plethora of brands such as Samsung, Apple, and Nokia. Additionally, Groupon has plenty of discount coupons for Flipkart. Finally, he bought his Samsung S20 smartphone from Flipkart with a discount of 35% on the market price".

**NOTE: Following images have been taken from the demo tool provided by explosion.ai.**

![](images/Figure-1.9.jpg)

**Figure 1.9:** NER tagging via a pre-trained model by explosion.ai

# [QA (Questions and Answers)](#toc.xhtml_s15a)

Questions and Answers system is an application of information retrieval in the field of natural language processing, which is capable of automatically answering questions asked by humans.

Is it the same as chat-bots?

| **Question and Answering system** | **Chat-bots** |
| It may be stateless and can just act as an interface to search in the large knowledge-based corpus. | Conversational context is of utmost importance. |
| The intention is to clarify doubts or enhance the knowledge of the users automatically with ease and accuracy. | The intention is to resolve issues of the customers automatically by either rules-based or intent-based systems. |
| For example, Internal search engine for HR policies. | A chatbot for the customers so that the common queries or doubts can be clarified quickly. |

**Table 1.4:** Question & answering system VS chat-bots

Types of questions:

*   Factoid type questions [what, which, when, who]
*   List type questions [How many]
*   Confirmation questions [yes or no]
*   Causal questions [why or how]
*   Hypothetical questions [what would happen if]
*   Complex questions (requiring referring multiple documents)

# [Chatbot](#toc.xhtml_s16a)

Chatbot is a software application that is designed to simulate conversation with human users, especially over the internet or intranet. It is going to be the future of "human to machine" interactions, which leverages varied NLP concepts for a different scope of Implementation. There is a plethora of applications for chat-bot; a few of them are below:

![](images/Figure-1.10.jpg)

**Figure 1.10:** Chatbot's applications

# [Relation extraction](#toc.xhtml_s17a)

It is the task of finding a relationship among entities.

**To exemplify, in the sentence:**

"Amandeep and Rahul are both software engineers and both are working in 'Orange Business Services' and 'Royal Bank of Scotland' respectively."

**In the above sentence:**

*   Entity "Person→ Amandeep" is linked with the entity "Organization →'Orange Business Services'".
*   Entity "Person→ Rahul" is linked with the entity "Organisation→'Royal Bank of Scotland'".

One approach to implement relation extraction is shown on the next page:

**Real-life use-cases:**

*   **Automated Root Cause Analysis:**
    *   It could be applicable for any domain where there is a ticketing system; however, I would specifically be talking about networking companies, where a client using a network/device of a company raises tickets for any issue.
    *   Suppose, it is a complex issue, and another field engineer started working on this ticket and the prior engineer had already completed his shift and added few comments. He would put another set of comments with some possibility of root cause and also what pointers have been eliminated to be considered as an issue.
    *   In the end, the issue got resolved, but we now want to know the touchpoints for a particular issue. In this case, we need to have different entities with their relations, so that we can identify what is the source of the issue, and eventually, we could work on fixing that issue proactively. In this way, we may build a model for "Intelligent Trouble-shooter" as well.

        ![](images/Figure-1.11.jpg)

        **Figure 1.11:** Relation Extraction

# [Entity linking](#toc.xhtml_s18a)

Entity linking is a concept of assigning some identity to each entity in a particular text.

In other words, it is the task of linking entities with their corresponding entities in the knowledge base.

Entity Linking is famous by many names such as named-entity linking, **named-entity disambiguation** (**NED**), **named-entity recognition and disambiguation** (**NERD**), and **named-entity normalization** (**NEN**).

In the text "Ireland Baldwin is an American fashion model and actress", the word Ireland is not the country name but the first name of a popular personality of America.

Generally, experts suggest following a three-step approach taken from the paper "Entity Linking with a Knowledge Base: Issues, Techniques, & Solutions":

![](images/Figure-1.12.jpg)

**Figure 1.12:** Entity Linking Steps

**Real-life use-cases:**

*   **Semantic Web Enricher:**
    *   The 'Semantic Web' is a term coined by Tim, which represents a dense network of data that can be leveraged by machines to provide any meaningful insights.
    *   We can utilize NEL to automatically enrich existing semantic web stores by locating and linking the entities for helping the readers to understand every term beforehand.

# [Text summarization](#toc.xhtml_s19a)

It is the concept of creating a concise and meaningful summary of a comparatively larger text while preserving crucial information and the implicit meaning of the content. There are two approaches to Text Summarization:

![](images/Figure-1.13.jpg)

**Figure 1.13:** Approaches to Text Summarization

*   **Extractive Summarization:**
    *   In this approach, we simply identify important words or sentences and show that as the summary.
    *   To illustrate, try google search engine and analyze the results of any query:

        ![](images/Figure-1.14.jpg)

        **Figure 1.14:** Extractive Summarization

*   **Abstractive summarization:**
    *   Abstractive Summarization is quite interesting approach as the output sentences might not be present in the input text.
    *   Hence, this will be implemented in deep learning to have a fluent summary.
    *   To exemplify, Microsoft Meeting summarizer

        ![](images/Figure-1.15.jpg)

        **Figure 1.15:** Abstractive Summarization

# [Morphological analysis](#toc.xhtml_s20a)

Morphology is a subfield of linguistics (the scientific study of language and its structure, including the study of grammar, syntax, and phonetics) that studies the internal structure of words i.e how words are created, their origin, etcetera. It includes words segmentation into smaller units (called morpheme) such as activated → activate + ed (past tense)

A morpheme is the atomic linguistic unit that has semantic meaning. For instance, "bring", "s", "less", "ly", "de","activate", "un", "important", etcetera.

**Types of Morphology:**

| **Inflectional morphology** | **Derivational morphology** |
| Modification of words to fit into different grammatical contexts | Formation of new words which are syntactically or semantically different |
| Modification is done primarily by grammatical markers, such as 's', 'er', 'est', 'ed', 'ing', 'en', etcetera | Examples of affixes are 'less', 'ness', 'hood', 'ian', etcetera |
| Creates new forms | Creates new words |

**Table 1.5:** Types of morphological analysis

**Approaches of morphological analysis:**

| **Approach** | **Uses** | **Word?** | **Stem?** | **Morpheme?** |
| Syllabus-based | syllabus structure of the word | ✓ | ❌ | ✓ |
| Root-&-Pattern | root word to form stems | ❌ | ✓ | ✓ |
| Lexeme-based | item and process approach | ❌ | ✓ | ❌ |
| Morpheme-based | item and arrangement approach | ✓ | ❌ | ✓ |
| Word-based | existing word to form a new word | ✓ | ❌ | ✓ |
| Stem-based | uses databases of lexical knowledge | ✓ | ✓ | ✓ |

**Table 1.6:** Approaches to morphological analysis

# [Semantic textual similarity](#toc.xhtml_s21a)

**Semantic Textual Similarity** (**STS**) assesses how similar two texts are by the underlying semantic information they are holding.

It is quite trivial for humans to perform this task; however, it is quite complex to make machines achieve their success. This assessment takes the form of a score which could vary as per the algorithm.

**Different methodologies:**

*   **Statistical/ Corpus-Based Similarity:** It leverages the concepts of statistics to build a model from the given data for similarity estimation. For example:
    *   Latent Semantic Analysis
    *   Generalized Latent Semantic Analysis
    *   Explicit Semantic Analysis
    *   Pointwise Mutual Information
    *   Normalized Google Distance
    *   Hyperspace Analogue to Language (HAL)
*   **String-based Similarity Measure:**
    *   **Character-based Similarity Measure:**

        *   **Longest Common Sub-sequence (LCS):**

            ![](images/ent1.jpg) It is an algorithm to extract the longest matching substring and measure similarity based on the same.

            ![](images/eq-1.jpg)
        *   **Damerau-Levenshtein:**

            ![](images/ent1.jpg) It is an edit distance of converting one string into another string using insertion, deletion, substitution or transposition (adjacent ones) operations.

        *   **Jaro:**

            ![](images/ent1.jpg) It is also an edit distance between two strings and its value ranges from 0 to 1.

            ![](images/ent1.jpg) **Below formula is taken from Wikipedia, where:**

            ![](images/ent2.jpg) |si| is the length of string si

            ![](images/ent2.jpg) m is the number of matching characters.

            ![](images/ent2.jpg) t is half the number of transpositions.

            ![](images/eq-2.jpg)
        *   **Jaro-Winkler:**

            ![](images/ent1.jpg) It is a variant of Jaro Similarity and below is the formula taken from Wikipedia where:

            ![](images/ent2.jpg) simj is Jaro similarity

            ![](images/ent2.jpg) l is the length of the common prefix

            ![](images/ent2.jpg) p is the constant scaling factor.
            *sim[w] = sim[j] + lp < 1 - sim[j]>*

            ![](images/ent2.jpg) More on this can be found at Wikipedia.

        *   **Needleman-Wunsch:**

            ![](images/ent1.jpg) It is the similarity metric used in bioinformatics to align protein or nucleotide sequences.

            ![](images/ent1.jpg) For its calculation, we need to draw a calculation table as we do in the dynamic programming algorithms.

            ![](images/ent1.jpg) More on this can be found on Wikipedia.

        *   **Smith-Waterman:**

            ![](images/ent1.jpg) It is a variation of Needleman-Wunsch which performs local sequence alignment instead of looking at the entire sequence.

            ![](images/ent1.jpg) More on this can be found on Wikipedia.

        *   **n-gram:**

            ![](images/ent1.jpg) It is the statistical method of predicting the next word in any sequence:

            ![](images/ent1.jpg) For example, character 2-grams for Aman would be Am, ma, an

        *   **syntactic n-gram:**

            ![](images/ent1.jpg) It is an advanced version of n-gram that focuses on syntactic structure such as dependency relations, rather than linear structure.

            ![](images/ent1.jpg) To illustrate, syntactic n-gram for the sentence – "India is also suffering from Corona."

            ![](images/ent2.jpg) India suffering.

            ![](images/ent2.jpg) Suffering from Corona.

        *   **Term-Based Similarity Measure:**

            ![](images/ent1.jpg) **Block Distance:**

            It has many names:

            ![](images/ent2.jpg) City block distance

            ![](images/ent2.jpg) Snake distance

            ![](images/ent2.jpg) Manhattan distance

            ![](images/ent2.jpg) Manhattan length

            ![](images/ent2.jpg) L1 distance

            ![](images/ent2.jpg) Taxicab distance

            ![](images/eq-3.jpg)

            ![](images/ent1.jpg) **Cosine similarity:**

            ![](images/ent2.jpg) It is the cosine of the angle between two vectors, usually preferred as vector normalization is not required in this similarity matrix.

            ![](images/ent2.jpg) Since cosine similarity of two similar vectors is 1, whereas, that is why the cosine similarity of two opposite vectors is 0

            ![](images/eq-4.jpg)

            ![](images/ent1.jpg) **Soft Cosine similarity:**

            ![](images/ent2.jpg) In short, it is just an advanced version of cosine similarity which also considers the semantic meaning of words.

            ![](images/ent2.jpg) In cosine similarity, we simply create vectors of sentences by concatenating vectors of words build by CountVectorizer or TfIdfVectorizer; however, for soft cosine similarity, we leverage word embeddings so that semantic knowledge of words would also be utilized to find similarity of sentences or documents.

            ![](images/ent1.jpg) **Sorensen-Dice index:**

            ![](images/eq-5.jpg)

            ![](images/ent1.jpg) **Euclidean Distance:**

            ![](images/ent2.jpg) It is the distance between two points or vectors in Euclidean space.

            ![](images/eq-6.jpg)

        ![](images/ent1.jpg) **Jaccard Index:**

        ![](images/ent2.jpg) It is defined as the intersection of two sets divided by the union of the same two sets.

        ![](images/Eq-7.jpg)

        ![](images/ent1.jpg) **Simple Matching Coefficient (SMC):**

        ![](images/ent2.jpg) It is defined as the number of matching attributes divided by the total number of attributes.

        ![](images/eq-8.jpg)

        ![](images/ent1.jpg) **Overlap Co-efficient:**

        ![](images/ent2.jpg) Also called "Szymkiewicz-Simpson coefficient".

        ![](images/ent2.jpg) The overlap between two finite sets is defined as:

        ![](images/eq-9.jpg)

        ![](images/ent2.jpg) If set A is a subset of B, then the overlap coefficient is equal to 1.

# [Word sense disambiguation](#toc.xhtml_s22a)

In any language, there are few words that have more than one meaning and to derive its meaning one has to understand the context in which the word has been used.

**To exemplify, the tie has different meanings:**

*   To fasten
*   To form a knot or bow
*   To unite in marriage
*   To make or have an equal score within a contest

Word sense disambiguation is a concept using which we can sense the meaning of the word by understanding the context by its surrounding words or sentences. It is useful for many NLP tasks: Information Extraction, Question Answering System, Machine Translation, and etcetera

Approaches and methods to **Word Sense Disambiguation** (**WSD**):

*   **Dictionary-based or knowledge-based methods:**
    *   It is a system created by a range of linguistic experts, which measures the overlap between different definitions of the same word based on the surrounding words.
*   **Supervised methods:**
    *   It leverages the tagged data (with sense tagging) to build an algorithm to predict the meaning of a particular word.
*   **Semi-supervised methods:**
    *   Supervised methods have a huge limitation that requires tagged data, and for better learning, we need an enormous amount of data. So, we enhance the small amount of data that has been manually annotated by some bootstrapping techniques and then train on the entire augmented data.
*   **Unsupervised methods:**
    *   This method is utilized when we don't have any annotated data; however, have hold of a large corpus of data, which can be leveraged to learn different senses of the text using clustering word occurrences and other of unsupervised methods.

# [Spelling correction](#toc.xhtml_s23a)

Some humans are very bad at writing skills and need some tool to correct the same; examples of the same are built-in spell checkers in Microsoft Word or Google docs. Moreover, while training any machine learning natural language model, cleaning and pre-processing of data is imperative, and spelling correction plays an important role in the same.

**Algorithm:** [Implementation can be found here]

*   Take the word to correct.
*   Return the same word if that's present in the list of valid words.
*   Else,
    *   Get a list of different words that are created from the givenword by doing any of the following actions once or twice or any other configured value:
        *   Delete a character.
        *   Insert a character.
        *   Replace a character.
        *   Swap two characters.
    *   Now you can find probabilities of co-occurrence of words surrounding the given work [this is skipped in the sample code] and sort the list in descending order.
    *   Return the first element from the list.

# [Grammatical error correction](#toc.xhtml_s24a)

It is the task of correcting varied grammatical errors in the given text, such as spelling, punctuation, plural/singular forms, and etcetera. A website named 'grammarly.com' is a perfect example of the same.

Grammatical Error Correction can be achieved by linguistic rules based on POS and also leveraging some variant of sequence to sequence model of deep learning.

The benchmark dataset for grammatical error correction is here.

# [Language Modelling](#toc.xhtml_s25a)

Languages can be broadly classified into two categories:

*   Formal languages such as programming languages
*   Natural languages, which humans in general use to communicate their views.

A certain set of compiler rules can easily define formal languages; however, it is next to impossible to achieve the same accuracy for natural languages as humans use it as an effective communication medium. It leverages the context, common sense, way of articulation, etcetera to shorten the sentences.

Language Modelling for natural language can be done in mainly two ways:

*   **Statistical language modelling:**
    *   It includes a probabilistic model that understands/learns the text/language in a way that it can predict properties (including word itself) of an upcoming sequence of words/tokens.
    *   It learns the probabilities of word occurrence in the training text. Few models built probabilistic models based on word sequence, and others learn the same at sentence or paragraph levels.
*   **Neural language models:**
    *   An advanced approach to language modelling is neural language modelling, which has better results as compared to older methods.
    *   To implement this approach, the following points need to be pondered:
        *   Should we represent each word from the vocabulary with distributed word representations or discrete word representations?
        *   Should we keep word representations as it is or need to learn that as well, additing to parameters of a neural network?
        *   Also, how to implement joint probabilities or any other variant of probabilities to learn the parameters.

# [Slot filling](#toc.xhtml_s26a)

It is also a sequence tagging task like named-entity recognition; however, it is primarily used for knowledge base population tasks. In laymens terms, it is the task of interpreting user queries/commands by intent extraction and the relevant attributes/slots. For instance:

*   **Query**: Is there any holiday between 1st April 2020 and 15th April 2020?
    *   **Intent**: To know the holidays in the given period.
    *   **Slots**:
        *   **Start date**: 1st April 2020
        *   **End date**: 15th April 2020

There are primarily three approaches for this:

*   **Rule-based approach:**
    *   This approach uses linguistic and grammatical rules defined by language experts.
    *   It has a high accuracy; however, writing rules manually is a complex, time-consuming task, which also needs to be updated manually for any introduction of new words in the language or any grammar rule change. Hence, it is less practical or maintainable.
*   **Machine learning approach:**
    *   We can also leverage machine learning techniques to implement slot filling applications; however, we would requirethe tagged sequence of training data.
    *   After careful consideration of machine learning experts, the following seems to be good features; however, it all depends upon the data and can vary as per the training data:
        *   Form of a word: capital, lowercase, uppercase, etcetera.
        *   What are the previous words and their POS tag?
        *   What are the next words and their POS tag?
        *   What are the previous slots?
        *   What are the next slots?
    *   We, somehow, find a technique to calculate the conditional probabilities for all possible tags and accordingly choose the class having the highest conditional probability.
*   **Deep learning approach:**
    *   It is an advanced version of the previous technique (actually it's the sub-category of machine learning; however, its results are so high that it requires a separate mention).
    *   Here, the intention is that we don't do feature engineering manually; rather, machines learn the representation from the tagged data or sometimes also just raw data.
    *   Hidden layers of the neural network do feature engineering or extraction.
    *   RNN, GRU, LSTM with or without attention are significant ways of implementing this approach for slot filling.

# [Topic modelling](#toc.xhtml_s27a)

Topic Modelling is the task of finding the main topics of the given text. Topic Modeling is generally compared with other machine learning concepts:

*   **Dimensionality reduction:**
    *   It can be compared with dimensionality reduction for text; in place of representing a text in terms of words, we represent the text in the form of topics.
*   **Clustering (unsupervised learning):**
    *   It can also be compared with clustering, where several clusters can be treated as several topics. For instance, k is treated as a hyper-parameter in the k-means clustering algorithm.
*   **Text classification (supervised learning):**
    *   It can also be considered as classifying text into given topics.

Topic modelling could prove to be useful in many applications, a few of which are given below:

*   **Understanding the large corpus:**
    *   It helps to decode the trend from online publications and articles.
*   **Recommender system:**
    *   We can use a semi-supervised technique leveraging topic modelling for similar grouping topic related articles so that if anyone likes one article, others from the same group can be recommended.
*   **Text classification:**
    *   It can be helpful in text classification in a way that segmentation can be done initially from the large set of documents and then depending upon different topics, we can have different classification algorithms or models. Thus the accuracy could be improved in such scenarios.

**Common algorithms:**

*   **LDA** (**Latent Dirichlet Allocation**)
*   **LSA** (**Latent Semantic Analysis**)
*   **NMF** (**Non-Negative Matrix Factorization**)

# [Paraphrase generation](#toc.xhtml_s28a)

Paraphrasing is a concept of generating new text, which carries the semantic meaning as the given text but word order, form and sequence could be different.

Paraphrase generation could play a pivotal role in simulating human behaviour and intelligence in many applications such as question answering, chatbots, summarization, reporting applications etcetera.

Paraphrase Generation can be considered as the sequence transformation problem which can be implemented via different methods, and few of them are below:

*   Sequence to Sequence Models [Google NMT]
*   Reinforcement Learning.
*   Combining two translation models would also work.
*   There could be a few others as well.

![](images/Figure-1-16.jpg)

**Figure 1.16:** Abstractive Summarization

# [Conclusion](#toc.xhtml_s29a)

To recapitulate, NLP is quite interesting tool to extract different insights from text and thus help reduce human efforts to organize or utilize unstructured data.

# [CHAPTER 2](#toc.xhtml_c02)

# [Text Classification](#toc.xhtml_c02)

# [Introduction](#toc.xhtml_s30a)

This chapter will elaborateon text classification techniques of Natural Language Processing.

# [Structure](#toc.xhtml_s31a)

In this chapter, we will discuss the following topics:

*   Definition of text classification
*   Text classification use-cases in the industry
*   Popular text classification models
*   Steps to approach a text classification use-cases
*   Conclusion

# [Objective](#toc.xhtml_s32a)

To enable the reader to contribute to any discussion related to NLP “Text Classification” by providing his views or understanding around the topic.

# [2.1 Definition of text classification?](#toc.xhtml_s33a)

“Text Classification” is a supervised machine learning problem, where we classify text into one of the predefined categories, for example, whether the text is having polite language or offensive one.

In operations, we can classify any email or chat message, or service ticket raised, into two categories as - whether this requires immediate action or can be treated into negative or positive feedback for a particular service or product.

Additionally, text classification can be implemented into a semi-supervised approach as we sometimes do not have many tagged examples (training data), on which we can build our classifier.

To exemplify, if we consider the text classification use-case in the domain of customer satisfaction, we first try to categorize the entire corpus into two categories in such a way that one group has positive sentiments and the other has negative sentiments. There has minimal need to manually tag the data. We can build our text classifier on top of this categorized dataset.

Now, there could be one question around how to categorize the entire corpus into two groups which segregate the data into positive and negative sentiments. For this, there is a naïve way of leveraging the subset of the entire corpus which is tagged and then vectorize these tagged texts and find two centroids for the positively and negatively tagged subset of the corpus. Then we initialize the initial centroids (despite randomly initializing it) of the k-means algorithm with these centroids and run it on the entire corpus. This approach has good changes to cleanly segregate the corpus into two groups.

However, to improve these groups further, we can implement early stopping of k-means and then exclude all texts (sentences) which have more distance as compared to a decided threshold (which would act as a hyper-parameter in this case). This step results in a lesser number of tagged samples; however, we will be more confident upon this dataset as compared to the entire two groups. To conclude, this would have two merits:

*   Less computational resources (due to early stopping)
*   Better accuracy of data-tagging.

# [2.2 Text classification use-cases in the industry](#toc.xhtml_s34a)

In the industry, the following use-cases of text classification is quite popular:

# [2.2.1 Emotion classification or sentiment analysis](#toc.xhtml_s35a)

We have grouped emotions and sentiment into the same type of text classification; however, a few believe that sentiments are kind of after results of emotions:

*   **Emotions**:
    *   Joy
    *   Sadness
    *   Disgust
    *   Trust
    *   Fear
    *   Anger
    *   Anticipation
*   **Sentiments**:
    *   Positive
    *   Negative
    *   Neutral

Implementation of this use-case is inevitable as every business has some customers or clients, and their emotions or sentiments are directly related to the feedback of our product and service. All businesses can be benefited from a good implementation of this text classification use-case; examples of a few are described below:

*   **Education**:

    In the education industry, this would help rank the most valuable books as per the reviews provided by the readers.

    Based ona certain number of classification models, we can calculate the number of models categorizing the book as good and after that give it a ranking. However, this can be better implemented by finding the confidence or probability of a certain prediction.

    We can also take feedback from students for the faculty via an online form and then classify each form output to identify whether faculties are doing good or bad.

*   **Ecommerce**:

    In e-commerce, for example, Amazon.com, we have many reviews of the products, which can be automatically be classified into positive and negative sentiments.

    Then we can simply provide a filter to the user if one is only interested in positive reviews at a single point of time or the only negative ones.

    Additionally, we can have a comparison of reviews of two different products belonging to the same class. Then we can easily compare different features which are good for product #1, are these the same or better than the other product.

*   **Banking**:

    Sentiment classification solution can be integrated with chat solutions which are also in the market for different banks, such as ICICI’s iMobile chatbot, which could increase customer service if we intervene the chat with a real customer care representative in case of a negative comment or a comment which shows anger or frustration of bot responding to the customer’s chat.

    We also have different email communication with our customers (banks’ customers), so we can utilize this use-case implementation to prioritize the email to be responded to.

*   **Telecom**:

    Telecom or networking companies provide many services or products which primarily include connectivity (VPN, routers, circuits, etc.), so there need to be practical issues associated with these.

    Hence there would be too many conversations with the clients, including text conversations either by email, chat, or support tickets.

    Hence, we can proactively prioritize the operations of a telecom company by leveraging emotional text classification.

    Such prioritization helps us to avoid escalations in the support function.

*   **Logistics**:

    In this specific domain, there might not be too many written communications happening, but there must be some discussions around the service on the tele customer care support.

    So, we can convert voice call logs into text dialogue logs, which can further be analyzed for classifying different arguments or dialogues into different categories, and then it can be used to qualify the satisfaction of the customers.

*   **Cloud services**:

    Finding a customer satisfaction score by finding the number of positive emails/chats divided by the total number of emails/chats could be a naïve solution, which can be implemented using text classification.

    Additionally, we can have different reviews, and some would be highlighting the area of improvement into a specific service.

    For example, the “EC2 service” could have been improved. Now, based on text classification, we can first remove positive reviews and then do some NER (Named Entity Recognition) on negative emails to extract characteristics to work on.

# [2.2.2 Subjectivity analysis:](#toc.xhtml_s36a)

Subjectivity analysis is a concept of understanding the provided textual data. This helps in identifying whether it contains some real facts or one’s opinion/expression.

Sometimes, it is also considered as a special type of sentiment analysis, and is also called as an “Opinion Mining”.

The prime objective is toinfer subjective words/sentences/texts that mark the presence of beliefs/disbeliefs/evaluations in comparison to the objective words and texts, used to present actual or factual information.

At this point in time, there are not many use-cases, which seem to be implemented in the industry; however, there is one that is filtering out objective sentences while extracting insights from social networking websites about different opinions of common people.

Shortly, as companies, especially telecom companies, are moving towards content-driven network providers, these use-cases could play an important role in pre-processing different arguments before feeding the data into a specific machine learning model.

Also, as people are more driven towards social networking websites, it could play important roles in identifying the user’s identity or attitude towards a particular government policy or public event; however, before feeding the data straightaway to train a particular machine learning model, one has to use opinion mining: this would help to filter out the facts as those are not required to rate a particular’s attitude; this would lead to better accuracy of the mail model which we want to train. Last but not least; it would save some computational resources.

Furthermore, this can be fruitful to be implemented in building a recommendation system on an e-commerce website, which is taking consideration of opinion mining to group different users or customers.

The same kind of application of this use-case can be found in other domains such as logistics, education, banking, finance, insurance, and so on.

# [2.2.3 Sarcasm detection](#toc.xhtml_s37a)

Sometimes, we must leverage sentiment analysis for improving our business; however, it is not working as expected.

The probable reason for the same is sarcasm. So sarcasm detection needs to be implemented in this case, which requires different training data. We cannot simply use a publicly available dataset of sentiments or pre-trained sentiments analysis models like the ones provided by the text-blob libraries, and others.

There might be some data available for sarcasm detection, which can be used; however, we need to find an intermediate method of leveraging both aspects of the problem.

So, what is sarcasm detection in the first place? It is a step forward from sentiment analysis, as many times while finding the sentiments, one can encounter ironic language which has been used to mock or convey contempt.

An example is “I work 40 hours a week for us to be this poor.”

Sarcasm is generally linked with a situation or context:

**Example #1**:

*   **Situation:** Wife asked with anger for the reason of being late from her husband, who got late to reach home after his hectic work schedule.
*   **Sarcasm Remark:** At this, her husband replied that He was just trying to enjoy his 12 hours of that day for them to become poorer.

**Example #2**:

*   **Situation:** Wife politely asked her husband about the reason for teasing her by doing things which she does not like or rather hates looking at her husband doing it.
*   **Sarcasm Remark:** At this, her husband replied that she looks prettier when she gets angry and he wanted her always to look beautiful and pretty.

Let’s check out the relation between sentiment analysis and sarcasm detection again.

![](images/Figure-2.1.jpg)

**Figure 2.1:** Sentiments and Sarcasm

Let’s revisit a few approaches of sarcasm detection that are depicted below:

![](images/Figure-2.2.jpg)

**Figure 2.2:** Sarcasm detection methodologies

**Real-life use-cases:**

*   Election campaigning via social media:
    *   Twitter, Facebook, and etcetera are social networking websites, which are being used by many political parties across the globe.
    *   Since different political parties add sarcasm while spreading things against other political parties, a simple sentiment analysis approach wouldn’t suffice the need of identifying areas where one needs to focus; sarcasm identification is of utmost importance.
    *   Please refer Facebook-Cambridge Analytica: data scandal for more details.
*   **Ecommerce**: Amazon reviews could also be a place where we might need to implement sarcasm detection to improve the accuracy of sentiment models.

# [2.2.4 Intent classification](#toc.xhtml_s38a)

It is a type of Natural Language Processing that is used to build intelligent chatbots.

It enables bots to understand the intention of users’ requests, which eventually is mapped to some action.

Depending upon the intent, scope of bot application, user profile, and few other features which are dependent on the specific business need, the mapped action is executed.

It is a kind of state-machine graph at the back-end of each intelligent chatbot.

Although it seems quite simple, it is more complex as it captures more context and offers a personalized conversational experience to each user.

Broadly there are two categories of this implementation:

*   **Rule-based NLP Techniques:**
    *   Rule based technique involves leveraging regex patterns to extract the intent from the user’s request.
    *   Depending upon different rules configured in the application, requests get classified to pre-configured intents, and eventually, action will be triggered.
*   **Advanced NLP Techniques (using ML/DL):**
    *   Using different vector space models (word2vec, doc2vec, tf-idf, and so on) to train the multi-class classification model.
    *   Depending upon the predicted intent, an action is chosen to be applied in the user context.
    *   Some popular frameworks:
        *   **Dialog-flow:**

            ![](images/ent1.jpg) It has been developed by Google, which is supporting both text and voice-based conversational interfaces such as Google Assistant, Amazon Alexa, Mobile apps, Messenger, and so on.

            ![](images/ent1.jpg) As it runs on GCP (Google Cloud Platform), it is ready to scale, and it can serve hundreds of millions of users.

            ![](images/ent1.jpg) It supports many programming languages, including Go, Java, and Python.

        *   **IBM Watson:**

            ![](images/ent1.jpg) IBM has built this framework by training neural networks of one billion Wikipedia words.

            ![](images/ent1.jpg) Watson Assistant helps to industrialize an operational bot quickly.

        *   **Rasa:**

            ![](images/ent1.jpg) It is an open-source framework that has two components:

            ![](images/ent2.jpg) Rasa NLU:

            ![](images/ent3.jpg) Identifies Intent and Entities

            ![](images/ent2.jpg) Rasa Core:

            ![](images/ent3.jpg) Propose possible next actions with a confidence level.

    *   **Real-life use-cases:**
        *   **Intelligent Chatbots:**

            ![](images/ent1.jpg) For a given scope, we have a certain number of intentions that we need to adjust in the chatbot.

            ![](images/ent1.jpg) Unfortunately, different people have a different way of expressing their intents, and fortunately, with the help of AI/ML, we can approximately identify the intention behind a free text.

            ![](images/ent1.jpg) Once, we can map the intent with the pre-configured intents; we are good to execute the configured action behind it.

*   Hate speech detection:
    *   Different societies have varied definitions of ‘Hate Speech’, please find below two popular definitions:
        *   “Hate speech is a speech that attacks a person or group based on attributes such as race, religion, ethnic origin, national origin, sex, disability, sexual orientation, or gender identity.” → taken from the encyclopedia of the American Constitution.
        *   “We define hate speech as a direct attack on people based on what we call as protected characteristics—race, ethnicity, national origin, religious affiliation, sexual orientation, caste, sex, gender, gender identity, and serious disease or disability. We also provide some protections for immigration status. We define attack as violent or dehumanizing speech, statements of inferiority, or calls for exclusion or segregation.” → by Facebook.
    *   Real-life use-cases:
        *   Election campaigning via social media: Already discussed in the sarcasm detection’s brief introduction.
        *   Again, in e-commerce as well, there could be hate reviews for different products, and we might need to implement this concept in analyzing those texts.
        *   In other domains, there are comparatively lower chances of hate speeches so we trade-off accuracy a bit with this extra effort of implementing this concept.

# [2.3 Popular text classification models](#toc.xhtml_s39a)

Let’s quickly classify popular models into three categories:

*   Rule-based NLP:
    *   In this concept, we right a few rules after carefully analyzing the text.
    *   Let’s check out a few naïve rule-based NLP solutions:
        *   Word-list based approach:

            ![](images/ent1.jpg) First, we need to find the list of words with the polarity of being positive or negative and for this, the following are the few possible options:

            ![](images/ent2.jpg) AFINN lexicon.

            ![](images/ent2.jpg) Bing Liu’s lexicon

            ![](images/ent2.jpg) MPQA subjectivity lexicon

            ![](images/ent2.jpg) SentiWordNet

            ![](images/ent2.jpg) VADER lexicon

            ![](images/ent2.jpg) TextBlob lexicon

            ![](images/ent1.jpg) Search all-important words (list of words in the above dictionary) present in the provided text and extract its polarity provided in the selected dictionary.

            ![](images/ent1.jpg) Depending on the above the scale of polarity provided by the dictionary and the scale of output polarity; we can either do sum → normalize or take an average of all the polarities of the present words.

        *   Identify important words by frequency approach:

            ![](images/ent1.jpg) Assume that the problem we need to solve is sentiment analysis, and we have training data, which means that there are primarily two categories:

            ![](images/ent2.jpg) Text with positive sentiments

            ![](images/ent2.jpg) Text with negative sentiments

            ![](images/ent2.jpg) Now we need to find the words with maximum occurrence from the positive sentiments, which has the least occurrence in negative sentiments and vice versa.

            ![](images/ent1.jpg) Now according to the presence or absence of these words, one can predict whether any unseen text/sentence is positive or negative.

            ![](images/ent1.jpg) **Note:** we need to remove stop-words and if possible, lemmatize the words present in the sentences/text.

            ![](images/ent1.jpg) Improvement of an existing model by regex:

            ![](images/ent2.jpg) Despite writing rules with an exact match, regex expressions are generally preferred as these reduce the number of lines of codes, and it covers much more comparisons.

            ![](images/ent2.jpg) Though there are a few drawbacks that are mentioned below, it is generally preferred:

            ![](images/ent3.jpg) Requires more computational resources.

            ![](images/ent3.jpg) Makes the code complex, thus difficult to maintain.

            ![](images/ent2.jpg) To exemplify, if we want to match any of the following text, there requires just one regex expression r’(?i)name\s’:

            ![](images/ent3.jpg) “Name:”

            ![](images/ent3.jpg) “nAme-“

            ![](images/ent3.jpg) “name “

            ![](images/ent3.jpg) ‘name.’

            ![](images/ent3.jpg) ‘Name>’

            ![](images/ent3.jpg) ‘name=’

            ![](images/ent3.jpg) ‘name|’

            ![](images/ent1.jpg) It also handles typos efficiently.

            ![](images/ent2.jpg) For instance, regex helps to match following text with a simple regex expression as: `r"(?i)no{0,2}t?[^\w]+worki?n?g?[^\w]*p?r?o?p?e?r?` `l?y?[^\w]*"`

            ![](images/ent3.jpg) 'not working'

            ![](images/ent3.jpg) 'no work'

            ![](images/ent3.jpg) 'no working proper'

            ![](images/ent3.jpg) 'not working properly'

            ![](images/ent3.jpg) 'n work'

            ![](images/ent3.jpg) 'noo work'

            ![](images/ent3.jpg) 'noot work'

            ![](images/ent3.jpg) 'not workin'

            ![](images/ent3.jpg) 'not workig'

*   **Machine learning NLP:**

    Machine learning is a statistical way of solving any problem which requires mathematical operations to be done on the data.

    Now if data is text, then how can we do calculations on text, it must be some number. So, we first need to convert text into a number, and this concept is called “text to vector conversion”.

    Different types of text to numeric vector conversion:

    *   Bag of wordsvectors: (one-hot encoding)
        *   We represent each document/text by a vector whose length would be equivalent to the size of the vocabulary.
        *   Each index of the vector represents the existence of that word in the document/text.
        *   It neither encodes the relative position of words and Frequency of the words and in this way, there is some information loss; however, for many use-cases is works well, keeping the calculations simple.
    *   Count/Frequencyvectors:
        *   It is almost same as the Bag of words vectorization techniques;it’s just that despitethe existence of the word, it keeps track of occurrences/frequency of a particular word in a particular document/text.
        *   In bag-of-words vectors and count-vectors, each word has a different tracking in the final vector.
    *   TF-IDF:
        *   It stands for “Term Frequency–Inverse Document Frequency.”
        *   To understand this concept, we first need to understand a few terminologies:

            ![](images/ent1.jpg) Term frequency:

            ![](images/ent2.jpg) [Frequency of a word/term in each document/text] divided by [total number of terms present in the same document/text].

            ![](images/ent2.jpg) It tries to find how common the word is.

            ![](images/ent1.jpg) Inverse document frequency:

            ![](images/ent2.jpg) [Number of documents/texts] divided by [Number of documents/text containing the provided term/word]

            ![](images/ent2.jpg) It tries to find the uniqueness or rareness of the provided word/term.

        *   Unlike the above to different vectorization types, it can have float/decimal values corresponding to each word/term; however, still, vector size would be equivalent to the size of the vocabulary.
    *   Distributed representation:
        *   In all the above text representations or vectorizations, we don’t capture the semantic meaning of the words, which eventually means we can’t compare two different texts/documents if they don’t have the same words. If they have synonyms, then we can’t compare two sentences.
        *   So, we do try to capture the semantic meaning of every word and convert it into vectors by taking advantage of the neighbours of the words.

            ![](images/ent1.jpg) In this way, we capture the semantic meaning of the words in a text/document and thus work on a wide spectrum of vocabulary.

            ![](images/ent1.jpg) This representation is learned from deep learning neural network (PCA over simple one-hot encoding, won’t still capture meaning, thought dimension would be reduced), so it should be considered as DeepNLP technique.

        *   There must be some other techniques as well, such as doc2vec of genism (which eventually uses the distribution representation concept in some way); however, the above ones are primarily used.
*   Deep learning NLP:

    Deep learning methods are proving to bring state-of-the-arts results in both computer vision and text analytics. We have already discussed the distribution representation of text which brings great results.

    LSTM, GRU are other deep learning neural networks that revolutionized the results in the field of NLP.

# [2.4 Steps to approach a text classification use-case](#toc.xhtml_s40a)

Let’s follow the general skeleton to implement any machine learning or deep learning use-case.

*   **Identify the task**
    *   In the context of text classification, we need to understand the use-case
    *   This step includes the possible values or classes into which a particular text can be classified.
*   **Collect the data:**
    *   In this step, we need to build our dataset by following any of the following methods:
        *   Tagged public datasets

            ![](images/ent1.jpg) Government/Universities websites

            ![](images/ent2.jpg) Johns Hopkins University

            ![](images/ent2.jpg) The Stanford NLP Group

            ![](images/ent2.jpg) UCSanDiego

            ![](images/ent2.jpg) Text REtrieval Conference (TREC)

            ![](images/ent1.jpg) Privately owned websites

            ![](images/ent2.jpg) Reddit

            ![](images/ent2.jpg) The big bad NLP database

            ![](images/ent2.jpg) DoltHub

            ![](images/ent2.jpg) Kaggle

            ![](images/ent2.jpg) Yelp

            ![](images/ent1.jpg) APIs

            ![](images/ent2.jpg) Torchtext (pypi)

            ![](images/ent2.jpg) nlp (pypi)

            ![](images/ent2.jpg) pytorch-nlp (pypi)

            ![](images/ent2.jpg) OMDb API

            ![](images/ent1.jpg) Untagged public dataset:

            ![](images/ent2.jpg) Washington University Law

            ![](images/ent2.jpg) Supreme Court Cases (also available on GitHub)

            ![](images/ent1.jpg) The untagged dataset from the business:

        *   Text classification is primarily a supervised problem (though there are a few tweaks to implement it with untagged data, still it is a supervised problem). To get data tagged, we primarily have the following three options:

            ![](images/ent1.jpg) Get it tagged by users

            ![](images/ent1.jpg) Get it tagged by some crowdsource

            ![](images/ent1.jpg) Get intelligent tagging (specific to the particular use-case)

*   **Choose the function/model:**
    *   This step is nothing buta function that needs to be fit.
    *   For example, for a binary classification, which is linearly separable, we can simply take an “mx+c” as the function, which denotes a straight line.
    *   If we find values of m and c for the line which completely segregates the dataset into two expected classes, then we don’t need to try to fit more complex functions.
    *   There area plethora of examples of function/model:
        *   Linear regression
        *   Logistic regression
        *   Polynomial functions.
        *   Decision trees
        *   Support Vector Machines (SVM, SVC)
        *   Naïve Bayes
        *   Nearest neighbours
        *   K-means
        *   K-medoids
        *   Neural Networks:

            ![](images/ent1.jpg) DNN

            ![](images/ent1.jpg) CNN

            ![](images/ent1.jpg) RNN

            ![](images/ent1.jpg) LSTM

            ![](images/ent1.jpg) GRU

*   **Select the loss function:**
    *   In this way, we find how close we are to the conversion of fitting the model.
    *   In some way, we try to calculate the average loss from the expected output from the dataset present in a batch/epoch.
    *   There are many loss functions:
        *   **Root mean square error** (**RMSE**)
        *   Absolute Difference:
        *   Cross entropy loss.
*   **Choose a training mechanism:**
    *   Gradient Descent is the most popular training mechanism; however, there are other few as well, like Markov Random fields, Simulated Annealing, Genetic Algorithms, and so on. We will focus on Gradient Descent only:
    *   Gradient descent is simply a way of minimizing a particular expression (in a machine learning context, it would be the loss function), by incrementally taking a fewer step towards the consecutive point towards the downhill of the expression.
    *   **Variants of Gradient Descent:**
        *   Batch gradient descent:

            ![](images/ent1.jpg) It computes the gradient of loss/cost function for the entire dataset

            ![](images/ent1.jpg) 1 epoch = 1 batch

        *   Stochastic gradient descent

            ![](images/ent1.jpg) It computes the gradient of loss/cost function for each record

            ![](images/ent1.jpg) 1 batch = 1 record (1 epoch = number of records batch)

        *   Mini-batch gradient descent

            ![](images/ent1.jpg) It computes the gradient of loss/cost function for n records, where n is less than the total number of records

            ![](images/ent1.jpg) Each epoch would have x number of batches, and each batch would have more than one record, and for every batch, we would find the loss/cost function.

    *   **Gradient descent algorithms:**
        *   Momentum:

            ![](images/ent1.jpg) It simulates the behavior of inertia of a ball rolling down the hill. If the ball is going down for x consecutive steps, it would have more speed.

            ![](images/ent1.jpg) We keep track of the history of steps by combining the following two formulas:

            ![](images/eq-2.1.jpg)

            ![](images/ent1.jpg) The `momentum_term` is a coefficient that signifies the fraction of keeping previous step details; it is generally a range between 0.7 – 0.9 in most of the algorithms.

            ![](images/ent1.jpg) This parameter would act as a hyper-parameter.

        *   **NAG (Nesterov accelerated gradient):**

            ![](images/ent1.jpg) It is an improvement in the momentum algorithm.

            ![](images/ent1.jpg) As we have observed that a ball going down the hill, hits harder to the base surface and rebounds harder. This will lead to to-and-fro movement, to avoid that we will improve the algorithm which will intelligently detect that the base surface is near, and the ball should slow down now.

            Following is the equation for the same:

            ![](images/eq-2.2.jpg)

            ![](images/ent2.jpg) Calculating “![](images/eq-2.2a.jpg)” in advance helps us to approximate the future step, so this is helpful to slow down.

            ![](images/ent1.jpg) **AdaGrad:**

            ![](images/ent2.jpg) We must have seen thatdifferent features have a different scale of values, however, it has also been observed that there is a need to learn the gradient of each feature separately as one feature might be constant for a duration where some other feature is changing at a higher pace.

            ![](images/ent2.jpg) So, in this case, we use an adaptive gradient, which adapts as per the specific feature/parameter values

            ![](images/eq-2.3.jpg)

            ![](images/ent1.jpg) **Adadelta:**

            ![](images/ent2.jpg) It’s an improvement or variation in AdaGrad.

            ![](images/ent2.jpg) Instead of keeping the entire history of steps, it just keeps a window of history of steps to decide upon the next step

            ![](images/eq-2.5.jpg)

            ![](images/ent1.jpg) **RMS-Prop:**

            ![](images/ent2.jpg) RMS-Prop is another way of keeping control over the aggressiveness of the AdaGrad;it is proved to be highly efficient for NLP tasks

            ![](images/eq-2.6.jpg)

            ![](images/ent1.jpg) **Adam:**

            ![](images/ent2.jpg) It stands for Adaptive Moment Estimation

            ![](images/ent2.jpg) It is a combination of momentum and RMS-Prop:

            ![](images/eq-2.7.jpg)

            ![](images/ent2.jpg) There are other few variants of such algorithms:

            ![](images/ent3.jpg) AdaMax

            ![](images/ent3.jpg) Nadam

*   Select accuracy metrics
    *   To find how good our algorithm is working, we can leverage different accuracy metrics, a few of them are described below:
        *   **Confusion matrix:**

            ![](images/ent1.jpg) It describes how many records have correctly matched to the expected output and how many have been misclassified, taking into consideration of each class separately.

            | **Confusion Matrix** | **Actual** |
            | **Cancer** | **Not Cancer** |
            | Predicted | Cancer | 1 | 0 |
            | Not Cancer | 11 | 88 |

*   If we see the above table, it shows good details of each combination of actual and predicted values.
    *   In the above table, we have certain values:
        *   **True positive:**

            ![](images/ent1.jpg) These are those values that were true in reality and predicted as true.

            ![](images/ent1.jpg) In the above table, this value is 1.

        *   **False positive:**

            ![](images/ent1.jpg) These are those values that were mistakenly predicted as true.

            ![](images/ent1.jpg) In the above table, this value is 0.

        *   **True negative:**

            ![](images/ent1.jpg) These are those values which were false in reality and predicted as false.

            ![](images/ent1.jpg) In the above table, this value is 88.

        *   **False negative:**

            ![](images/ent1.jpg) These are those values that were mistakenly predicted as false.

            ![](images/ent1.jpg) In the above table, this value is 11.

*   **Accuracy:**
    *   It can be simply defined as the total number of correct predictions divided by the total number of predictions made so far.
    *   It is generally applied when the prediction is unbiased. Since this is more specifically for classification problems, unbiased means that all classes have the same significance, so we give equal weightage to all the predictions, whether it is wrong or right.
    *   Classification accuracy is great, but it has a drawback that it doesn’t make sense for different weighted classes, for example, if we talk about detecting cancer which happens only 1% in the population, and if our machine learning algorithm just returns not cancer to 100 patients and if originally it has one cancer patient, then in that case accuracy is 99%; however, our algorithm plays no attention to the criticality of that one miss, which could be harmful.
    *   In this example, it would be 89%
*   **Precision:**
    *   It can be defined as a measure to find how many predictions are corrected
    *   Precision= True_Positive/ (True_Positive+ False_Positive)
    *   In this example, it would be 1%
*   **Recall:**
    *   It can be defined as a fraction of samples from a class which are correctly predicted by the model.
    *   Recall= True_Positive/ (True_Positive+ False_Negative)
    *   In this example, it would be 0.09%
*   **F1 Score:**
    *   It is a combination of recall and precision.
    *   F1-score = 2*Precision*Recall/(Precision+Recall)
    *   In this example, it would be 0.16 %
*   **ROC Curve: (Receiver Operating Characteristic Curve)**
    *   It is a plot between the true positive rate (TPR) against the false positive rate (FPR) for various threshold values.
    *   Most of the application of classification problems comes with probabilities and to convert it into a class; we use some threshold, the ROC curve is used to pick a final thresholds value.
*   **AUC (Area Under the Curve):**
    *   It is a measure to find the overall performance of a binary classifier on all possible threshold values, and therefore it is independent of the threshold value.
    *   It is a graph between FPR and TPR
    *   The higher the AUC, the better the model is.
*   **MSE:**
    *   For regression problems, this is the most popular accuracy metric, which means we will take the mean of the squares of differences between the actual value and the predicted value.
    *   It is almost the same as RMSE, which is the squareroot of MSE.
*   **MAE:**
    *   It is the mean of the absolute difference between the actual value and the predicted value.

# [2.5 Conclusion](#toc.xhtml_s41a)

To recapitulate, text classification is an abstract term that needs to be deciphered into any of the specialized sub-type of text classification, and accordingly, we need to collect/create a dataset for the problem.

For most of the NLP tasks, we should use RMS-Prop or Adam optimizer for the learning. For text classification, the accuracy metric would be either of the following:

*   Accuracy
*   Precision
*   Recall
*   Confusion metric

# [2.6 Questions](#toc.xhtml_s42a)

1.  What are the steps to approach a text classification problem?
2.  My business is not cooperating with me to tag domain-specific data; what are the possible options to collect the data?
3.  Which is the recommended accuracy matrix for text classification use-cases?
4.  Classify amazon reviews dataset and compare simple machine learning algorithms and deep learning algorithms.

# [CHAPTER 3](#toc.xhtml_c03)

# [Named Entity Recognition](#toc.xhtml_c03)

# [Introduction](#toc.xhtml_s43a)

This chapter will elaborate on the named entity recognition techniques of Natural Language Processing.

# [Structure](#toc.xhtml_s44a)

In this chapter, we will discuss the following topics:

*   Definition of Named Entity Recognition
*   Named Entity Recognition use-cases in the industry
*   Popular Named Entity Recognition models
*   Steps to approach a Named Entity Recognition use-case
*   Conclusion

# [Objective](#toc.xhtml_s45a)

To enable the reader for contributing to any discussion related to NLP “Named Entity Recognition” by providing his views or understanding around the topic.

# [3.1 Definition of Named Entity Recognition?](#toc.xhtml_s46a)

“Named Entity Recognition” is a supervised machine learning problem where we classify a sequence of tokens (words particularly) into one of the predefined entity categories such as; whether a word or a phraseof words signifies person entity or location entity or any other custom entity.

Named Entity Recognition is an important type of information extraction.

In operations, it would be quite useful to extract some meaningful information from unstructured data such as any email or chattingmessage or service ticket raised. For instance, there could be an email from the customer regarding some issue related to a product, and we might need to do product analysis based on the issues raised for a particular product from emails. Now, in this case, we would extract product details using Named Entity Recognition.

# [3.2 Named-Entity Recognition use-cases](#toc.xhtml_s47a)

In the industry, the following use-cases of NER is quite popular:

# [3.2.1 Unstructured to structured data conversion:](#toc.xhtml_s48a)

Let’s start this discussion with an example.

*   I hope most of us have visited any e-commerce site where there is a product description (all unstructured text) and tabular information of product details.
*   Many of the products originally have an unstructured description, and we might need to hire someone to extract some specific details about the product.
*   This manual effort can be automated using Named Entity Recognition. At this point of time, you can consider the Named Entity Recognition model as a black box that given an input of text, returns a dictionary (or map) where the key is the entity name and value is the list of an extracted substring from the text which it thinks to be the entity.

    ![](images/Figure-3.1.jpg)

    **Figure 3.1:** NER modelexample

    *   Moreover, if we talk about some service operations team, which is receiving emails about complaints:
        *   These emails must be having details about the issue in the unstructured email body.
        *   If we could extract this information correctly, we can seamlessly hit an API to create a support ticket and reply with a Ticket ID to the customer. In the same communication, we can state that we have started working on that issue.
        *   This would impact our customer satisfaction level and our efficiency to resolve any particular issue.
        *   Extracting such information can also be classified under this category of use-cases.

            ![](images/Figure-3.2.jpg)

            **Figure 3.2:** NER model example

    *   Implementation of this use-case could prove to be very profitable for every business that has a large customer base, as they can reduce the operational cost of their support function by making them more efficient or by keeping it as a thin team.
    *   All businesses can be benefited from a nice implementation of this text classification use-case; examples of a few are described below:
    *   **Education:**
        *   Using Named Entity Recognition, we can create a question answering system, which can automatically answer basic queries of students.
        *   Moreover, it can also be helpful for auto-tagging the concepts used for any new question asked. It would be a combination of text classification and named entity recognition.
    *   **Ecommerce:**
        *   In e-commerce, for example, Amazon.com, we already stated an example of converting unstructured information about the product description ina structured way.
        *   This transformation then would be helpful to apply filters on the attributes of the products and thus improves the usability of the web application.
        *   Additionally, we can also extract entities from the negative reviews and thus can conclude what exactly needs to be improved in a particular project.
    *   **Banking:**
        *   We might need to automate the information extraction from any scanned form (image), which has a lot of meaningful information.

            ![](images/ent1.jpg) For this, we have to first convert the image into text using some OCR or any computer vision technique.

            ![](images/ent1.jpg) Once, we get the text; we can apply named entity recognition on top of it.

            ![](images/ent1.jpg) Please note that we can implement this by writing some generic rules as well, also called rule-based natural language processing, so please don’t consider that the suggested application of the named entity recognition is the only way to implement this solution.

    *   **Telecom:**
        *   Telecom or networking companies provide many services or products that primarily includes connectivity (VPN, routers, circuits, etc.), so there need to be practical issues associated with these.

            ![](images/ent1.jpg) Hence there would be too many conversations with the clients, including text conversations either by email or chat or support tickets.

            ![](images/ent1.jpg) Hence, we can proactively convert that unstructured text into a more structured and readable format for quick resolution or action.

            ![](images/ent1.jpg) This helps us to avoid escalations in the support function.

    *   **Logistics:**
        *   For doing network optimization, we might need to scan the address details which have been mentioned on the envelope.
        *   To do this, we have primarily two options:

            ![](images/ent1.jpg) Manually extract the address details, which then can be feed into a network optimization algorithm for making routes for the delivery boy.

            ![](images/ent1.jpg) Or, we can have a bot extracting that information from millions of orders and thus saving some operational cost around that extraction.

            ![](images/ent1.jpg) Additionally, if we would like to create an intelligent navigation system, which reads the signboards and place labels’ boards, we might require injecting the named entity concepts.

    *   **Cloud services:**
        *   Like many other service providers have customer support, in the same way, cloud service providers such as Amazon’s AWS, Microsoft’s Azure, and Google’s GCP have that department.
        *   In such departments, this is quite crucial to serve the customers promptly and efficiently. Many times, it has been seen that we compromise on that metrics because of low the availability of man-force at certain spikes where we have trouble in our infrastructure.
        *   To resolve this kind of issue, there are primarily two important changes; any cloud provider can do:

            ![](images/ent1.jpg) To prevent incidents such as spikes in the issues, by adding mature monitoring and implementing best cloud practices.

            ![](images/ent1.jpg) Secondly, we can make our systems intelligent that doesn’t rely a lot on humans or by making smaller teams more efficient to resolve the issues.

        *   To improve on efficiency, we can again rely on machines to filter-out non-technical details about the issue so that any customer support person can focus on the details which he/she requires to fix quickly.
        *   This segregation or extraction of the information can also be implemented using named entity recognition, though there might be other options as well.
        *   For example, the “EC2 service” could have been improved. Now, based on text classification, we can first remove positive reviews and then do some Named Entity Recognition on malicious emails to extract characteristics to work on.

# [3.2.2 Chat-bots](#toc.xhtml_s49a)

Subjectivity analysis is a concept of understanding the provided textual data and helps in identifying whether it contains some real facts or one’s opinion/expression.

Sometimes, it is also considered as a special type of sentiment analysis, and it is also called **Opinion Mining**.

The prime objective is toinfer subjective words/sentences/texts that mark the presence of beliefs/disbeliefs/evaluations in comparison to the objective words and texts, used to present actual or factual information.

At this point intime, there are not many use-cases, which seem to be implemented in the industry; however, there is one that is filtering out objective sentences while extracting insights from the social networking websites about different opinions of common people.

*   In the near future, as companies, especially telecom companies, are moving towards content-driven network providers, these use-cases could play important roles in pre-processing different arguments before feeding the data into a specific machine learning model.
*   Also, as people are more driven towards social networking websites, it could play an important role in identifying the user’s identity or attitude towards a particular government policy or public event; however, before feeding the data straightaway to train a particular machine learning model, one has to use opinion mining: this would help to filter out the facts as those are not required to rate a particular’s attitude; this would lead to better accuracy of the main model which we want to train. Last but not least; it would save some computational resources.
*   Furthermore, this can be fruitful to be implemented in building a recommendation system on an e-commerce website, which is taking consideration of opinion mining to group different users or customers.
*   The same kind of application of this use-case can be found in other domains such as logistics, education, banking, finance, insurance, and etcetera.

# [3.3 Popular Named-Entity Extraction models](#toc.xhtml_s50a)

Let’s quickly classify popular models into three categories:

*   **Rule-based extraction:**
    *   In this concept, we divide the text into key-value pairs.
    *   We create extraction pipelines for each type of key (class) and pass the entire data sequentially from the pipeline (though we can also do the same in parallel as well):
        *   Word-based rules considering spatial reference:

            ![](images/ent1.jpg) This implementation could be beneficial when we have a dedicated template, and we don’t expect any changes in the template.

            ![](images/ent1.jpg) The most important benefit it has is its simplicity, which eventually leads to low maintenance cost.

            ![](images/ent1.jpg) For example, if there is a template where the key value is separated by a colon and every new key-value pair is separated by a new line, or it could be possible that every cell in the table (maybe html table) has key-value pair, then this would be the preferred option.

            ![](images/Figure-3.3.jpg)

            **Figure 3.3:** Word-based information extraction

        *   **Regex approach – to generalize the rules:**

            ![](images/ent1.jpg) Despite writing rules with an exact match, regex expressions are generally preferred as these reduce the number of lines of codes, and it covers much more comparisons.

            ![](images/ent1.jpg) Though there are a few downsides that is mentioned below, it is generally preferred.

            ![](images/ent2.jpg) Requires more computational resources

            ![](images/ent2.jpg) Makes the code complex, thus difficult to maintain

            ![](images/ent1.jpg) To exemplify, if we want to match any of the following text, there requires just one regex expression:r'(?i)start[\s\w]?time[\-\s\w()\[\]]*\w{0,3}[\]\)]?':

            ![](images/Figure-3.4.jpg)

            **Figure 3.4:** One regex multiple matches

            ![](images/ent1.jpg) It also handles typos efficiently.

            ![](images/Figure-3.5.jpg)

            **Figure 3.5:** regex handling types

            ![](images/Figure-3.6.jpg)

            **Figure 3.6:** Information Extraction using regex

*   **Machine learning NLP:**
    *   Machine learning is a statistical approach to solving any data-specific problem.
    *   Since we have already covered the basics of text to number conversion, also calledctext vectorization, we won’t be repeating the same now.
    *   Let’s discuss two primary concepts of Named Entity Recognition Modelling:
        *   **HMM** (**Hidden Markov Models**)
        *   **CRF** (**Conditional Random Fields**)
    *   Before we discuss the above models, we need to understand the following two things:
        *   **Generative models:**

            ![](images/ent1.jpg) It is a way of learning parameters by maximizing the joint probability of X and Y, i.e. P(X, Y)

            ![](images/ent1.jpg) It focuses on how the data is generated, like which class (or Y) is likely to generate the given data

            ![](images/ent1.jpg) Examples are:

            ![](images/ent2.jpg) Naves Bayes

            ![](images/ent2.jpg) HMM

            ![](images/ent1.jpg) **Discriminative models:**

            ![](images/ent2.jpg) It is all about training a model that would predict an output among a few possible options.

            ![](images/ent2.jpg) Here the concept of learning parameters is maximizing the conditional probability Y given X, i.e. P(Y|X)

            ![](images/ent2.jpg) It focuses on just classifying the data, with little interest in the data generation logic.

    *   **HMM (Hidden Markov Model):**
        *   Let’s first see why there is a prefix of hidden?

            ![](images/ent1.jpg) It is because the inference is built on top of Markov’s assumption which is “If the present is given, then future doesn’t depend on the past” which can also be stated as the current state is sufficient for predicting the future state.

        *   **Intuition:**

            ![](images/ent1.jpg) We will calculate the joint probability of a set of hidden states (latent states), and thus eventually, the joint probability of a sequence of hidden states.

            ![](images/ent1.jpg) We will then choose a sequence with the highest joint probability of the sequence of hidden states.

    *   **How to calculate joint probability?**
        *   For this, we particularly need to calculate the following three things:

            ![](images/ent1.jpg) **Transition probability**: It is the chances of transitioning to a new state given a present state

            ![](images/ent1.jpg) **Emission probability**: It is the chances of transitioning to an observed state given a hidden state.

            ![](images/ent1.jpg) **Initial probability**: This is the prior probability.

            ![](images/ent1.jpg) After this, we can find the joint probability of a sequence Y = y(1), y(2), ….. y(L) would be summation over x on multiplication of P(Y|X) and P(X)

    *   **CRF (Conditional Random Fields):**
        *   The main challenge for named entity recognition is the rare entities thatneed to be classified.
        *   The easiest approach to implement named entity recognition use-case is to classify each word/token as independent, but that would be a highly biased model as we would assume that entity labels are independent and this shouldn’t be considered as correct.

            ![](images/ent1.jpg) For example, Sachin Pilot wanted to become a pilot but ended up becoming an MLA of Rajasthan government.

        *   To handle these kinds of issues, we use conditional random fields for the sequential type of input and output data.

            ![](images/ent1.jpg) In a very simple implementation, for every prediction of entity type, we takeconsideration of the previous token and its entity type as well.

            ![](images/ent1.jpg) In terms of probability, we try to find P(Y|X) which means given an input feature set X (including current token, previous token, previous token entity type, etc.), what would be the probability of Y=”one of the entity type.”

            ![](images/ent1.jpg) We will find the probability for each of the expected entity types and then predict the entity type with the maximum value of conditional probability.

*   **Deep learning NLP:**
    *   Deep learning methods are proving to bring state-of-the-arts results in both computer vision and text analytics. We have already discussed the distribution representation of text which brings out great results.
    *   In deep learning, we can leverage LSTM or Bi-LSTM or other variants of it to implement CRF and HMM models, which are described above.
    *   If we talk about pytorch-based implementations, the following are the classes thatcan be used to implement CRF respectively:
        *   From torchcrf import CRF
    *   We generally prefer CRF as it has better results practically.

# [3.4 Steps to approach a named entity use-case](#toc.xhtml_s51a)

Let’s follow the general skeleton to implement any machine learning or deep learning use-case.

*   **Identify the task:**
    *   In the context of text classification, we need to understand the use-case
    *   This includes the possible values or classes into which a particular text can be classified.
*   **Collect the data:**
    *   In this step, we need to build our dataset by following any of the following methods, whose examples have already been shared in previous chapters:
        *   Tagged public datasets

            ![](images/ent1.jpg) Government/Universities websites

            ![](images/ent1.jpg) Privately owned websites

            ![](images/ent1.jpg) APIs

        *   Untagged public dataset:
        *   The untagged dataset from the business:
    *   Named Entity Recognition is primarily a supervised problem (though there are a few tweaks to implement it with untagged data, still it is a supervised problem). To get data tagged, we have primarily the following three options:
        *   Get it tagged by users
        *   Get it tagged by some crowdsource
        *   Get intelligent tagging (specific to the particular use-case)
*   **Choose the function/model:**
    *   This is nothing buta function that needs to be fit.
    *   For example, for a binary classification, which is linearly separable, we can take an “mx+c” as the function, which denotes a straight line.
    *   If we find values of m and c for the line which completely segregates the dataset into two expected classes, then we don’t need to try to fit in more complex functions.
    *   There area plethora of examples of function/model, which have been described briefly in previous chapters.
    *   If we talk about deep learning, then BiLSTM is a good model to fit for sequence models.
*   **Select the loss function:**
    *   It is the way we find how close we are to the conversion of fitting the model.
    *   In some way, we try to calculate the average loss to the expected output from the dataset present in a batch/epoch.
    *   There are many loss functions:
        *   Root mean square error (RMSE)
        *   Absolute difference:
        *   Cross-Entropy Loss.
        *   Negative log-likelihood.
*   **Choose a training mechanism:**
    *   Already covered in the previous chapters.
*   Select accuracy metrics
    *   If we talk about evaluating any named-entity recognition model, there are primarily two levels we can do that:
        *   Token level

            ![](images/ent1.jpg) This level simply means talking in terms of the tokens we have generated and whether they are classified correctly or not.

            ![](images/ent1.jpg) But what if we want to know if our model is good at predicting PERSON or LOC entity, as eventually there might be a business requirement where few entities are optional, and others are mandatory to be extracted.

            ![](images/ent2.jpg) In this case, we might need a different level of evaluation, which is described below as Named Entity Level.

        *   **Named entity level:**

            ![](images/ent1.jpg) As per business needs, it has been observed that it is more meaningful to evaluate the named entity recognition model based on how much the model has completed tasks.

            ![](images/ent1.jpg) For instance, if we take an example of service operations team which look for communications related to a different type of maintenance such as planned, adhoc, etc.

            ![](images/ent2.jpg) Additionally, there are different types of stages for these events such as scheduled, re-scheduled, canceled, postponed until further notice, completed, failed, etc.

            ![](images/ent2.jpg) If for any such event message, we need more than one entity then token-based evaluation won’t be quoted to the business team, as they don’t bother if the overall accuracy of the model is 80%; however, no email was scanned such that it extracts all the entities.

            ![](images/ent2.jpg) This could be considered as 0% accuracy by the business, as users need to scan each email, so it’s of no use for them especially when we don’t have a mechanism of the review window.

    *   If we talk about the token-level evaluation of the named-entity recognition model, we have the following three options:
        *   **Precision:**

            ![](images/ent1.jpg) It can be defined as a measure to find how many predictions are corrected

            ![](images/ent1.jpg) Precision= True_Positive/ (True_Positive+ False_Positive)

            ![](images/ent1.jpg) In this example, it would be 1%

        *   **Recall:**

            ![](images/ent1.jpg) It can be defined as a fraction of samples from a class that are correctly predicted by the model.

            ![](images/ent1.jpg) Recall= True_Positive/ (True_Positive+ False_Negative)

            ![](images/ent1.jpg) In this example, it would be 0.09%.

        *   **F1 Score:**

            ![](images/ent1.jpg) It is a combination of recall and precision.

            ![](images/ent1.jpg) F1-score = 2*Precision*Recall/(Precision+Recall)

            ![](images/ent1.jpg) In this example, it would be 0.16 %

    *   Now, when we want to evaluate the model based onnamed-entity, and now we will discuss the same.
        *   We have the following methods:

            ![](images/ent1.jpg) CoNLL (Computational Natural Language Learning)

            ![](images/ent1.jpg) Automatic Content Extraction (ACE)

            ![](images/ent1.jpg) Message Understanding Conference (MUC)

            ![](images/ent1.jpg) International Workshop on Semantic Evaluation (SemEval)

            ![](images/ent1.jpg) Exact Match (i.e., strict and exact)

            ![](images/ent1.jpg) Partial Match (i.e., partial and type)

        *   To understand the above, we first need to understand the following possible scenarios:

            ![](images/ent1.jpg) Surface string and entity type match

            ![](images/ent2.jpg) Boundaries of token and associated tags get predicted correctly.

            ![](images/ent1.jpg) System hypothesized an entity

            ![](images/ent2.jpg) The model predicts an extra entity, by this, we mean that an entity which should be marked as O, but got predicted as some other tag

            ![](images/ent1.jpg) System misses an entity

            ![](images/ent2.jpg) The model predicts a particular token as O; however, it should be something else

            ![](images/ent1.jpg) The system assigns the wrong entity type

            ![](images/ent2.jpg) The model predicts a particular token (say `TAG_1`); however, it should be some other tag (say `TAG_2`)

            ![](images/ent1.jpg) The system gets the boundaries of the surface string wrong

            ![](images/ent2.jpg) The model does not correctly predict the boundary of the token

            ![](images/ent1.jpg) The system gets the boundaries and entity type wrong

            ![](images/ent2.jpg) When both boundaries, as well as the associated tag, are not correct.

# [3.5 Conclusion](#toc.xhtml_s52a)

To recapitulate, named entity recognition is a subset of NLP concepts, which helps in understanding the main entities in the given text.

For most of the NLP tasks, we should use RMS-Prop or Adam optimizer for the learning. For named entity recognition, the accuracy metric would be either of the following:

*   Precision
*   Recall
*   F1-score

# [3.6 Questions](#toc.xhtml_s53a)

1.  What are the steps to approach a named entity recognition problem?
2.  My business is not cooperating with me to tag domain-specific data; what are the possible options to collect the data for named entity recognition modeling?
3.  Which is the recommended accuracy matrix for named-entity recognition use-cases?

# [CHAPTER 4](#toc.xhtml_c04)

# [BERT and Its Application](#toc.xhtml_c04)

# [Introduction](#toc.xhtml_s54a)

This chapter will focus on BERT, which is an NLP framework that breaks all its previous NLP benchmarks as a multi-purpose NLP model. It is a fact that it has changed how we used to approach NLP use-cases, starting from scratch to doing minor fine-tuning in the pre-trained BERT model. It is indeed a model that introduces the concept of transfer learning in the NLP landscape. Hence, we need a separate chapter to focus on BERT and its applications.

# [Structure](#toc.xhtml_s55a)

In this chapter, we will discuss the following topics:

*   What is BERT?
*   An in-depth view of BERT
*   How does it work in the industry
*   Different deep learning frameworks with BERT
*   Appendix
*   Conclusion

# [Objective](#toc.xhtml_s56a)

The objectives of this chapter are:

*   To enable the reader to start leveraging transfer learning for different NLP use-cases.
*   To enable the reader to be more productive with alesser data-collection burden as compared to traditional ways of approaching an NLP use-case.

# [4.1 What is BERT?](#toc.xhtml_s57a)

“BERT” is an acronym for “Bidirectional Encoder Representations from Transformers”. It is a multi-purpose bidirectional (which means that it takes into account both the left and the right context while predicting) deep learning model which is pre-trained on alarge text corpus (Wikipedia and book corpus), which can be fine-tuned with just one additional output layer to create a state-of-the-art NLP model for different types of NLP tasks.

But what’s new in BERT is that it has such astonishing results in the NLP world.

*   Before BERT, any NLP developer used to pick a model and try to get all its parameters learned from scratch.
    *   In traditional practices (before the concepts of deep learning, word embedding, distributed representation, text vectorization with semantic meaning etcetera), developers had fewer parameters to learn, and it was observed that it can be achieved with a decent amount of data; however, these models were more bias as compared to deep neural networks. So, they have certain limitations of accuracy.
    *   Now, as we move towards deep neural networks, it has been noticed that it works well as compared to previous practices on the NLP datasets available online.
        *   These online available NLP datasets are well organized, and the quantity of the same is enough to train an enormous number of parameters.
        *   However, when we talk about any industry (say telecom), we have some terms specific to our business domain, and a few words mean a bit different. For instance, backbone and network would be the same in the telecom industry, but it might not be considered the same for the health industry.
        *   This brought up the need to collect a business-specific dataset. Unlike traditional approaches, we need a big corpus of tagged data (talking about the supervised problem) so that millions of parameters in a deep neural network can be learned during the training.
        *   Eventually, this created another problem, which is to collect a tagged dataset. This is the biggest problem these days in the world of text analytics.
        *   If let’s say we can collect the same data somehow, but how to validate the quality of the data? what if we need to filter out specific outliers or exceptions from the dataset? This is very difficult as the dataset is huge.
        *   Don’t worry; we have a solution for this → Transfer learning.
    *   Now, using transfer learning on top of some pre-trained models we don’t need less data for even deep neural networks, and we only need to tune certain thousands of parameters as compared to learning millions of parameters.
        *   Moreover, since the dataset size is small, we have checked its quality and manipulate it further while optimizing the final accuracy of the model.
        *   BERT is almost (Elmo, ULMfit, GPT) the first NLP model that promoted transfer learning in the NLP field. Earlier, it was there in the computer vision field. However, NLP developers were still struggling with the data collection task before BERT, but not anymore.

# [4.2\. In-depth view of BERT](#toc.xhtml_s58a)

Let’s take an in-depth view of what’s there in the pre-trained BERT model. Since it is a deep neural network, it might be having different components in it, same will be discussed below as an Architecture of BERT:

*   The underlying component of BERT architecture is the concept of Transformers; there are two variants of BERT as described below:
    *   **BERT-base:**
        *   It has 12 layers of transformer block with 768 hidden and 12 attention heads.
        *   Overall, it has 110 million trained parameters.
        *   It has some other sub-variants:

            ![](images/ent1.jpg) Uncased

            ![](images/ent1.jpg) Cased→ should be given priority when there are chances that considering letter casing will help make the model.

            ![](images/ent1.jpg) Multilingual Cased with 104 languages, there was one older version with 102 languages’ support

    *   **BERT-large:**
        *   It has 24 layers of transformer block with 1024 hidden and 16 attention heads.
        *   Overall, it has 340 million trained parameters.
        *   It has some other sub-variants:

            ![](images/ent1.jpg) Uncased

            ![](images/ent1.jpg) Cased

            ![](images/Figure-4.1.jpg)

            **Figure 4.1:** BERT models

*   Before proceeding further, let’s peel the concepts in BERT architecture:
    *   What is an encoder, which has been stacked one over the other in the architecture diagram above?
        *   This is a concept of deep learning which was introduced in 2014 in a paper “Sequence to Sequence Learning with Neural Networks.”
        *   It was part of Encoder-Decoder architecture, which was developed for machine translation problems. Where an encoder reads an input text sequence entirely [end is identified by the token <EOS> which means the end of sentence]. It gets encoded to a fixed-length internal representation. This internal representation is then passed to the decoder, which then translates the input text sequence into some other language by just leveraging the internal representation shared by the encoder.
        *   LSTMs were used for both the components → Encoder and Decoder. The idea was to read one token at a time, and before internal representation would be passed to the decoder, the encoder will read <EOS> token, once internal representation is passed to the decoder, it generates one token at a time, till the generated token is <EOS>
        *   Let’s take a machine translation example to convert “I love India” to “मैं भारत से प्यार करता हूँ”:

            ![](images/ent1.jpg) **Step #1**: Text Pre-processing and ready for input. Practically, we also need to append the end of the sentence token so that the decoder would know when to stop.

            ![](images/Figure-4.2.jpg)

            **Figure 4.2:** Encoder-Decoder Architecture – Step #1 for processing

            ![](images/ent1.jpg) **Step #2**: Now, one after another, each token or word in this example will go inside the Encoder block. In this step, ‘I’ gets passed to the “Encoder”.

            ![](images/Figure-4.3.jpg)

            **Figure 4.3:** Encoder-Decoder Architecture – Step #2 for processing

            ![](images/ent1.jpg) **Step #3**: In this step, ‘love’ gets passed to the “Encoder”.

            ![](images/Figure-4.4.jpg)

            **Figure 4.4:** Encoder-Decoder Architecture – Step #3 for processing

            ![](images/ent1.jpg) **Step #4**: In this step, ‘India’ gets passed to the “Encoder”.

            ![](images/Figure-4.5.jpg)

            **Figure 4.5:** Encoder-Decoder Architecture – Step #4 for processing

            ![](images/ent1.jpg) **Step #5**: In this step, ‘<EOS>’ gets passed to the “Encoder”.

            ![](images/Figure-4.6.jpg)

            **Figure 4.6:** Encoder-Decoder Architecture – Step #5 for processing

            ![](images/ent1.jpg) **Step #6**: In this step, the encoder would create an internal representation of the entire text (or sentence in this case) and pass it to the decoder. This internal representation might be of much lower dimensions as compared to the input dimensions.

            ![](images/Figure-4.7.jpg)

            **Figure 4.7:** Encoder-Decoder Architecture – Step #6 for processing

            ![](images/ent1.jpg) **Step #7**: In this step, “Decoder” would get the internal representation, which was encoded by the encoder.

            ![](images/Figure-4.8.jpg)

            **Figure 4.8:** Encoder-Decoder Architecture – Step #7 for processing

            ![](images/ent1.jpg) **Step #8**: In this step, “Decoder” would understand the internal representation, which was encoded by the encoder.

            ![](images/Figure-4.9.jpg)

            **Figure 4.9:** Encoder-Decoder Architecture – Step #8 for processing

            ![](images/ent1.jpg) **Step #9**: In this step, “Decoder” starts giving its predictions.

            ![](images/Figure-4.10.jpg)

            **Figure 4.10:** Encoder-Decoder Architecture – Step #9 for processing

            ![](images/ent1.jpg) **Step #10**: In this step, the decoder will predict ‘भारत’.

            ![](images/Figure-4.11.jpg)

            **Figure 4.11:** Encoder-Decoder Architecture – Step #10 for processing

            ![](images/ent1.jpg) **Step #11**: In this step, the decoder will predict ‘से’.

            ![](images/Figure-4.12.jpg)

            **Figure 4.12:** Encoder-Decoder Architecture – Step #11 for processing

            ![](images/ent1.jpg) **Step #12**: In this step, the decoder will predict ‘प्यार’.

            ![](images/Figure-4.13.jpg)

            **Figure 4.13:** Encoder-Decoder Architecture – Step #12 for processing

            ![](images/ent1.jpg) **Step #13**: In this step, the decoder will predict ‘करता’.

            ![](images/Figure-4.14.jpg)

            **Figure 4.14:** Encoder-Decoder Architecture – Step #13 for processing

            ![](images/ent1.jpg) **Step #14**: In this step, the decoder will predict ‘हूँ’.

            ![](images/Figure-4.15.jpg)

            **Figure 4.15:** Encoder-Decoder Architecture – Step #14 for processing

            ![](images/ent1.jpg) **Step #15**: In this step, the decoder will predict ‘<EOS>’ and stop predicting any token further.

            ![](images/Figure-4.16.jpg)

            **Figure 4.16:** Encoder-Decoder Architecture – Step #15 for processing

    *   We wanted to know the encoder, but you have explained encoder-decoder architecture. What is an encoder in BERT?
        *   Since BERT is a pre-trained model, which is meant to generate a language model so that it can be used as a base for different NLP tasks, only an encoder mechanism is necessary. Our dense layer which is specific to the underlying NLP task would act as a decoder to make the complete transformer concept.
    *   It was told that BERT-base has 768 hidden, but it was not quite visible in the *[figure 4.1](#c04.xhtml_fig4_1)*, could you please explain the same?
        *   This is the number of neurons in each layer within the encoder. Let’s checkout BERT-base a bit more closely.
        *   If you download the BERT-base model and then try to print the same, the following output will be shown:

            `BertVanillaClassifier(`

            `(bert): BertModel(`

            `(embeddings): BertEmbeddings(`

            `(word_embeddings): Embedding (28996, 768, padding_idx=0)`

            `(position_embeddings): Embedding (512, 768)`

            `(token_type_embeddings): Embedding (2, 768)`

            `(LayerNorm): LayerNorm ((768,), eps=1e-12, elementwise_affine =True)`

            `(dropout): Dropout(p=0.1, inplace=False)`

            `)`

            `(encoder): BertEncoder(`

            `(layer): ModuleList(`

            `(0): BertLayer(`

            `(attention): BertAttention(`

            `(self): BertSelfAttention(`

            `(query): Linear(in_features =768, out_features=768, bias=True)`

            `(key): Linear (in_ features=768, out_features=768, bias=True)`

            `(value): Linear (in_features =768, out_features=768, bias=True)`

            `(dropout): Dropout(p=0.1, inplace=False)`

            `)`

            `(output): BertSelfOutput(`

            `(dense): Linear(in_features=768, out_features=768, bias=True)`

            `(LayerNorm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)`

            `(dropout): Dropout (p=0.1, inplace=False)`

            `)`

            `)`

            `(intermediate): BertIntermediate(`

            `(dense): Linear(in_ features=768, out_features=3072, bias=True)`

            `)`

            `(output): BertOutput(`

            `(dense): Linear(in_features= 3072, out_features=768, bias=True)`

            `(LayerNorm): LayerNorm ((768,), eps=1e-12, elementwise_affine=True)`

            `(dropout): Dropout (p=0.1, inplace=False)`

            `)`

            `)`

            `(1): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(2): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(3): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(4): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(5): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(6): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(7): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(8): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(9): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(10): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `(11): BertLayer(`

            `… … … # same as BertLayer (0) mentioned above`

            `)`

            `)`

            `)`

            `(pooler): BertPooler(`

            `(dense): Linear(in_features=768, out_features=768, bias=True)`

            `(activation): Tanh()`

            `)`

            `)`

            `(drop): Dropout(p=0.3, inplace=False)`

            `(out): Linear(in_features=768, out_features=4, bias=True)`

            `)`

    *   Now, what were the embeddings before the encoder component of BERT model?
        *   **BERT uses three types of embeddings:**

            ![](images/ent1.jpg) **Token embedding:**

            ![](images/ent2.jpg) This is the embedding that transforms each token into a fixed-size vector.

            ![](images/ent2.jpg) It would always be the same for a given word, no matter what its position or segment in the context is.

            ![](images/ent2.jpg) In BERT, this embedding has a dimension of 768.

        *   **Segment embedding:**

            ![](images/ent1.jpg) As already mentioned, that BERT is a multi-purpose NLP pre-trained model, it also helps in solving problems where two sentence structures are involved. Such as Question Answering, Semantic Similarity of two sentences, etcetera, and so on.

            ![](images/ent1.jpg) Now the question is; how BERT distinguishes these two segments within the single input, as input must be single to align the model with other NLP tasks which just need a single input.

            ![](images/ent1.jpg) To handle this situation, BERT has used segment embedding.

            ![](images/ent1.jpg) In segment embedding, BERT learn or transform to a unique embedding for sentence #1 and sentence #2, so that the model can distinguish it.

            ![](images/ent1.jpg) In the below illustration,S1 represents sentence #1 and S2 represents embedding for sentence #2.

        *   **Position embedding:**

            ![](images/ent1.jpg) As we have seen that BERT is nothing but a stack of encoders, which unlike RNN doesn’t encode the sequence relation among tokens; however, this could be important for many NLP tasks, so we need to find a way to introduce it in the model.

            ![](images/ent1.jpg) For this purpose, position embedding is being used in BERT architecture.

            ![](images/ent1.jpg) It simply means that the same words can have different vector representations due to their different positions or context.

            ![](images/ent1.jpg) To illustrate, I love India as I born here.

            ![](images/ent2.jpg) In this example, the word ‘I’isthe 1st word in the sentence, and the 5th word ‘I’ means the same thing.

            ![](images/ent2.jpg) However, it shouldn’t be having the same vector representation, if we are considering the sequence of the words.

            ![](images/ent1.jpg) Hence, the position embedding concept has been added in BERT architecture, and since it takes consideration of the token’s position, it is given this name.

            ![](images/Figure-4.17.jpg)

            **Figure 4.17:** BERT embedding types and its composition

*   **Token embedding example:**
    *   Let’s take an example (say “India is my motherland”) to illustrate what is token embedding.
    *   Steps involved in the below example are:
        *   **Step #1**: Tokenization of input text:

            ![](images/ent1.jpg) In this step, we try to find the words in the vocabulary and use it’s vector representations.

            ![](images/ent1.jpg) BERT uses the concept of word-piece tokenization (more on this is in the appendix), which somehow has almost no unknown token because if a complete word is not in available token list, then it breaks the words into some combinations of words which are present in the vocabulary.

            ![](images/Figure-4.18.jpg)

            **Figure 4.18:** Word-piece tokenization

        *   **Step #2**: Use token vocabulary to get pre-learned token representation in vector form:

            ![](images/ent1.jpg) The above figure shows that all alphabets have some representation in BERT vocabulary. So, in the worst case (when no other match is found in the dictionary), these can form the vector of the out-of-vocabulary word.

        *   **Step #3**: Create a tensor for the entire sentence (7 tokens means (7,768) or (1,7,768) dimension tensor) as shown below.

            ![](images/ent1.jpg) These steps are shown below in the figure, and the word-piece tokenization concept has been elaborated in the appendix.

            ![](images/Figure-4.19.jpg)

            **Figure 4.19:** BERT token embedding

*   Segment embeddingexample:
    *   **Step #1**:Tokenize the sentences into BERT tokens, such as:
        *   “motherland” → “mother” + “##land”
        *   “homeland” → “homeland.”
    *   **Step #2**: Join using the special tokens, such as:
        *   [CLS] → To start of the input
        *   [SEP] → To separate or end the sentence

            ![](images/Figure-4.20.jpg)

            **Figure 4.20:** BERT segment embedding

    *   **Step #3**: Add segment number as the label for each token
        *   0 → 1st segment
        *   1 → 2nd segment
    *   **Step #4**: Use segment vocabulary to get pre-learned token representation in vector form for each label (0 or 1). To be clear, there are just two vectors in the segment vocabulary, and only those two would be used here.
    *   **Step #5**: Create a tensor for the entire sentence (12 tokens means (12,768) or (1,12,768) dimension tensor) as shown above.
*   **Position embedding example:**
    *   Whenever you would see a sample example of BERT, you will see that the maximum length for any input would be 512, but why is that?
    *   The reason is simple → Position Embedding.
    *   Since we want to capture the sequence order, BERT has been designed in a way that it has learned embedding for all the positions. Now it cannot learn this for infinite positions, and somehow, it needs to be put to a certain limit.
    *   Finally, after considering this to be a general-purpose model, it was concluded 512\. So in a way, position embedding maintains a dictionary of 512 keys where each value has 768 dimension vectors, or we can say that it is (512, 768) dimension tensor.
    *   So, in a way, if we talk about the following two sentences:
        *   I love India
        *   India is my motherland
    *   The word ‘I’ in the first sentence would have the same vector as the word ‘India’ in the second sentence as they have the same position relative to their sentence.
    *   But it doesn’t make sense if this position embedding gets used this way. Yes, it is true, that’s why all the above-discussed embeddings get added to give the final embedding that isto be used for any NLP Task.
    *   The illustration is shown below:

        ![](images/Figure-4.21.jpg)

        **Figure 4.21:** BERT position embedding

    *   **Step #1**: Tokenize the sentences into BERT tokens, such as:
        *   “motherland” → “mother” + “##land”
        *   “homeland” → “homeland.”
    *   **Step #2**: Join using special tokens, such as:
        *   [CLS] → To start of the input
        *   [SEP] → To separate or end the sentence
    *   **Step #3**: Add position number as the label for each token up to 512 position
    *   **Step #4**: Use position vocabulary to get pre-learned token representation in vector form for each label (which is the position). To be clear, there are just 512 vectors in the position vocabulary, and only 12 would be used here.
    *   **Step #5**: Create a tensor for the entire sentence (12 tokens means (12, 768) or (1, 12, 768) dimension tensor) as shown above.
*   As shown in *[figure 4.17](#c04.xhtml_fig4_17),* for a given input with tokens=n, we would get the following embedding with the below dimensions:
    *   Token embedding – (n, 768) dimension
    *   Segment embedding – (n, 768) dimension
    *   Position embedding – (n, 768) dimension
*   These vectors are summed element-wise to have the final embedding with (n, 768), which is passed to the BERT encoder stack.
*   What is self-attention?
    *   Attention is a concept where we improve the performance of the sequence-to-sequence models (neural machine translation tasks) which primarily used RNN models to get trained on sequence dependency. However, every computation needs to wait for the previous computation to be completed which made it slow.
    *   Now transformer introduces the option of training the model considering the positions of words without this limitation (which means that it can still run in parallel even when it considers the relative/absolute position of tokens/words) via the concept of attention and this concept outweighs the performance of Google’s machine translation implementation.
*   So let’s first discuss Transformers:
    *   The transformer is a concept introduced in the paper “Attention is all you need”.
    *   It uses the encoder-decoder architecture, which was described earlier in this chapter, but now we will explore it further.
    *   Let’s see its high-level architecture:

        ![](images/Figure-4.22.jpg)

        **Figure 4.22:** Transformer architecture

        *   The one above is a very high-level architecture. Let’s look at individual components more closely starting with 1st encoder:

            ![](images/Figure-4.23.jpg)

            **Figure 4.23:** First Encoder [encoder in the base]

        *   **Intermediate encoders:** (just take inputs from the previous encoder):

            ![](images/Figure-4.24.jpg)

            **Figure 4.24:** Intermediate Encoder [encoder in the base]

        *   **Last encoder:** (output is given to the decoders as no next encoder exists):

            ![](images/Figure-4.25.jpg.jpg)

            **Figure 4.25:** Last Encoder

        *   **Decoder:** all decoders have the same internal architecture

            ![](images/Figure-4.26.jpg)

            **Figure 4.26:** Decoder

*   Let us deep dive Encoder component to understanding the flow of data:
    *   **Step #1**:
        *   Input = “I love India.”

            ![](images/ent1.jpg) Let’s suppose the maximum length of the input sentence is three tokens only, for example, in this example; it’s: “I”, “love”, and “India”.

    *   **Step #2**: Use embedding (assuming this is the final embedding considering – token embedding, segment embedding, position embedding): (e1→ embedding for the first word)
        *   I →e1
        *   love →e2
        *   India →e3
    *   **Step #3**:
        *   This passes to Encoder #1, where each word is independent in the flow from another word. Thus, parallelism benefits are there to some extent, as the neural network is all parallel now for each word, unlike RNN where each word is dependent upon the previous work, during the entire course of processing.
        *   Each encoder component includes below two layers and input for the first encoder would pass through the embedding layer, for the rest of the encoders, it is the output of the previous encoder which gets passed to the next encoder directly without embedding layer:

            ![](images/ent1.jpg) Self-attention layer

            ![](images/ent1.jpg) Neural network layer

            ![](images/Figure-4.27.jpg)

            **Figure 4.27:** Words passing through the Transformer component: Encoder #1

        *   Let’s now see what self-attention and why we need it:

            ![](images/ent1.jpg) In layman’s terms, self-attention is a concept by which we use the context of a word while encoding its vector representation without waiting for its previous work encoding to be completed.

            ![](images/ent1.jpg) Let us take a new example to understand the need for attention:

            ![](images/ent2.jpg) “All Indians are less prone to Corona Virus as they have better immunity as compared to other people around the globe.”

            ![](images/ent1.jpg) If we look at the above sentence, it is clear that the word ‘they’ is being used for the Indians; however, if we talk about the machine, we have to find a mechanism that helps it to learn these relations.

            ![](images/ent1.jpg) If we talk about RNN type models, then for any subsequent word representation, they always have a hidden state vector (actually some part of the vector representation of the previous word) that contributes to the vector representation of the current word. Hence if we talk about LSTM (helping us to refer back to farther steps and this helps us to give them weightage while encoding current word) helps to look back a little farther as compared to RNN to analyze which word should contribute more etcetera. So, in a way, it has that mechanism with a limitation that it’s quite slow.

            ![](images/ent2.jpg) Now transformer wanted to leverage the benefits of parallelism; however, it is also must that it incorporates the sequential order of the tokens or words. For this, we need self-attention were introduced.

        *   Let us deep dive into self-attention:

            ![](images/ent1.jpg) First of all, there are three important vectors for every token which are being used in the concept of attention:

            ![](images/ent2.jpg) Query vector

            ![](images/ent2.jpg) Key vector

            ![](images/ent2.jpg) Value vector

            ![](images/ent1.jpg) The dimension of these vectors is a hyper-parameter; however, in the paper itself it was used as 64

            ![](images/ent1.jpg) To learn these vectors, we pass the same input to the three fully connected linear layers, as shown below:

            ![](images/Figure-4.28.jpg)

            **Figure 4.28:** Query, Key and Value Vectors

            ![](images/ent1.jpg) While encoding a given word, we need to find the score of all words (including the current word) which are present in the input, which signifies how much that individual words are important while encoding the given word. It is calculated by the dot product of the query vector of the given wordwith key vectors of all the words for which, we are trying to calculate the importance.

            ![](images/ent1.jpg) Now your question could be that since query vector and key vector would be the same for any word which does not mean that a word equally contributes to all other words, how come the significance of a given word is used.

            ![](images/ent1.jpg) The answer to this is that we will be using the query vector of the given word and do a dot product with the key vector of all the words in the input one-by-one, now this captures the variation.

            ![](images/ent1.jpg) After finding the score, we divide each of these scores of the different combinations with the square-root of the dimension of key vectors; it has been said that the benefit of this step is that it leads to stable gradients.

            ![](images/ent1.jpg) After this, we take a softmax across all the scores, which normalizes the scores in a way that all are positive and the sum of these scores would be equal to 1.

            ![](images/ent1.jpg) After that, we need to multiply this scaler score with the corresponding value vector, so that we can filter out less important words while encoding the given word.

            ![](images/ent1.jpg) At last, we add these value vectors to give the final vector representation of the given word, which we send to the neural network for further processing. Please note that there is a step of normalization in between; however, it has been removed to simplify the concept.

            ![](images/Figure-4.29.jpg)

            **Figure 4.29:** Self-Attention [how to find attent ion representation]

    *   **Step #4**: Step #3 was a little longer, so now we are continuing with Step #4, where we are just taking inputs from previous encoders recursively and pass it to the next encoder till the last encoder arrives.
    *   **Step #5**: The last encoder would give the output to the decoder when we talk about the transformer concept. However, BERT just used an encoder stack, so we are closing our discussion about transformers here itself.
        *   Despite sending its output to the decoder step, BERT passes this vector with a semantic and syntactic understanding of language to our custom neuron layer which can vary as per the NLP problem we have in our hand. This layer could be:

            ![](images/ent1.jpg) Just simple dense layer

            ![](images/ent1.jpg) Combination of dense layer and drop out layers

            ![](images/ent1.jpg) Combinations of dense, drop out or GRU/LSTM or any other neural architecture models

*   I hope the concept of self-attention is clear now.
*   In BERT, we are not using vanilla self-attention, we use a multi-headed self-attention layer, which is nothing special. It just does whatever is being done in vanilla self-attention several times, to be specific it does that n times if we are using n-headed self-attention layer.
    *   To add more light on this, the query vector, key vector, and value vector for the 1-headed self-attention layer (the vanilla self-attention layer) is 1. Still, in the n-headed self-attention layer, each of these vectors has n different replicas.
    *   The advantage of having multiple heads in self-attention is that it captures more relations by considering more than 1 position at a time.
    *   But what ensures that these heads capture non-overlapping or different positions?
        *   The query vectors, key vectors and value vectors all are initialized randomly, so there are high chances that these would be learned differently, and they capture different relations.
    *   But what would happen with the ‘i vector’ (internal vector – output of the self-attention layer), if we have multiple heads?
        *   Nice question, since we have multiple heads, we would be having multiple I vectors coming out of the same self-attention layer, we need a way to combine them.
        *   To align the dimension of multiple I vectors, we do the following:

            ![](images/ent1.jpg) **Step #1**: Concatenate the i-vectors (coming from different self-attention heads)

            ![](images/ent1.jpg) **Step #2**: Multiply with a matrix of parameters, which we learn during the training.

            ![](images/ent1.jpg) **Step #3**: The result would have the required dimension.

    *   For illustration, let’s take an example for 2-headed attention, and we will be talking about just one token, suppose the output of two different attentions for word #1 is i11 and i12

        ![](images/Figure-4.30.jpg)

        **Figure 4.30:** Self-Attention [merging output of different self-attention heads]

*   What exactly has been done in the BERT pre-training step?
    *   Firstly, we need to discuss that training can be done on different types of tasks. We can classify these tasks into the following two broad categories:
        *   **Original task:**

            ![](images/ent1.jpg) It is astraightforward task which we want to solve.

            ![](images/ent1.jpg) For example, if we talk about sentiment classifier, then we would be training our model on the given data to finally classify each document/text into one of the sentiments.

            ![](images/ent1.jpg) This is mostly to solve a particular problem, and thus the scope is confined by the same, and hence model can learn specific things that are comparatively easy.

            ![](images/ent1.jpg) However, this requires a lot of data in the first place, and the data should be all tagged data which is quite costly if not ready.

            ![](images/ent1.jpg) Do not worry; we have fake tasks to reduce the dependency on so much data.

        *   **Fake task:**

            ![](images/ent1.jpg) These are the tasks that are easy to formulate on a large untagged corpus of data and is there just to understand the given language; however, it might not solve any specific problem.

            ![](images/ent1.jpg) To solve a specific problem, we use this pre-trained model, which is trained on fake tasks and is aware of the language, by using the concept of transfer learning.

            ![](images/ent1.jpg) This means that we just append an additional layer to the pre-trained model with some tagged data so that it learns the parameters of just this additional layer and then make this general-purpose pre-trained model being fine-tuned over a particular task.

    *   Now BERT is a general-purpose pre-trained model that has been trained on two fake tasks, which are elaborated below. Please note that the model gets trained on these tasks simultaneously:
        *   **Masked Language Modelling [MLM]:**

            ![](images/ent1.jpg) For any sentence in the corpus, just mask some works which we expect the BERT model to predict.

            ![](images/ent1.jpg) For example, if we take an example of a well-known sentence that is used by the students to improve their typing speed because it has all the alphabets in it:

            ![](images/ent2.jpg) “The quick brown fox jumps over a lazy little dog.”

            ![](images/ent1.jpg) If we mask any two words from this sentence, suppose brown and little, then the following would be passed to BERT (number of hashes doesn’t signify the length of the word)

            ![](images/Figure-4.31.jpg)

            **Figure 4.31:** Masked Language Model

        *   But what is the benefit of having such a task:

            ![](images/ent1.jpg) It helps BERT to learn the bidirectional context within the sentence as to predict any word, it learns the context of the word on both sides.

*   **Next sentence prediction [NSP]:**
    *   In this task, we give two sentences to the BERT, and just like a binary classification model, it answers true or false signifying whether the second sentence follows the first sentence or not.

        ![](images/Figure-4.32.jpg)

        **Figure 4.32:** Next Sentence Prediction

    *   **But what is the benefit of having such a task:**
        *   It helps BERT to learn the relationship between two sentences, and it would be helpful for the following tasks:
    *   Question answering tasks.
    *   Semantic similarity tasks.
*   Now the question could be how these tasks are used to train the model simultaneously?
    *   The answer to this is very simple; it works by adding the expected output of both the tasks in the output layer, and this has been done using the following architecture:

        ![](images/Figure-4.33.jpg)

        **Figure 4.33:** BERT Training Architecture

        *   Now to find the loss between the predicted output layer and the expected output layer, we need to use each word vector. Then it is required to be passed to a fully connected layer where the output layer hasthe same number of neurons which are equal to the total number of neurons in the vocabulary and then need to do softmax.
        *   Now this large vector needs to be compared with the one-hot encoding vector for the expected word using the cross-entropy loss function.
        *   Now there might be a lot of words. However, the loss function just considers the masked words; this has been implemented this way because we want to give more focus to the masked values as compared to other words.

# [4.3\. How does it work in the industry?](#toc.xhtml_s59a)

In the industry, we want to leverage the knowledge of the natural language, its semantics, its syntax, and etcetera that BERT has learned from the pre-training which was done on a large corpus of Wikipedia and Books’ data.

To do this, we have primarily two tasks:

*   Download the pre-trained model using deep learning framework such as:
    *   Hugging-face’s transformer for Pytorch
    *   “tf-models-official” for Tensorflow
    *   Keras
*   Fine-tuning the BERT model for the task in hand

# [4.4\. Different deep learning frameworkswith BERT](#toc.xhtml_s60a)

There are a plethora of deep learning frameworks or libraries these days; here, we would explore a few names which have BERT implementations:

*   **TensorFlow:**
    *   Pre-trained BERT models are available in the official library at `official.nlp.bert.bert_models`.
*   **Keras:**
    *   BERT implementation is in the library called transformer provided by hugging face.
*   **Pytorch: (personally prefer this library)**
    *   BERT implementation is in the library called transformer provided by hugging face.
*   **MXNet:**
    *   Though never used it, but it seems that BERT is available with GLUON library for this framework

# [4.5\. Appendix](#toc.xhtml_s61a)

This is the appendix for a detailed understanding of some of the concepts which were referred to in this chapter:

**Techniques to segment words:**

*   When we talk about NLP tasks, there could be many challenges a developer can face, such as data collection, data tagging, defining the accuracy metric, etc. In this section, we would be discussing the problem of rare words.
*   Many NLP tasks related algorithms work on the concept of defining a vocabulary, and a new token representation is kept for rare or unknown words (also called out-of-vocabulary words) as per that defined vocabulary.
    *   Now if the occurrence of such rare or unknown words (also called out-of-vocabulary words) is less in the unseen data, the model predicts with decent accuracy.
    *   But what if it is not that way?
*   The naïve solution to this problem is character embedding.
*   **Character embedding:**
    *   When word embedding (word2vec) was introduced to inject semantics of the word in its representation itself, it drastically improved the accuracy of NLP models that too with reduced need of a lot of training data. Later one, doc2vec was introduced, which also contributed positively to some specific NLP task.
    *   While exploring these options, an innovative idea got explored – why not learn representations of characters and then like using a word embedding to create sentence/document vector, we will make word vectors using characters it contains. Google has tried this approach and published a model as well named as “lm_1b” (language model for 1 billion words)
    *   But what was the motivation behind attempting this model in the first place?
        *   As long as we have the embedding of every character which formed a word, we won’t be having any out-of-vocabulary words, which means that there wouldn’t be any word with no embedding. And there wouldn’t be any two different words that have the same embedding as we have a token named as unknown for unseen words and such unseen words have the same embedding if in case we are using vanilla word embedding.
        *   It works better for misspelled words as compared to word embedding.
        *   Additionally, it works better for rare words as well. The reason being in word embedding for rare words, we don’t have enough training data, but since the same character can contribute to rare as well as frequent words, there is no such limitation or challenge.
        *   It is more efficient to store just fewer numbers of character embedding as compared to 1 billion or more vocabulary words.
*   Now the question might arrive, is there any specific NLP tasks that specifically works better with character embedding?
    *   The answer is yes; there are many such tasks such as:
        *   Chat-bots → which are more prone to spelling errors
        *   Word prediction/completion of language model
        *   Sentiment analysis or on a broader level text classification
        *   Named Entity Recognition / POS tagging (especially when working with different forms of date, duration, date and the time entities)
    *   The story does not end at character embedding; a lot ofimprovementsare made in the way we mitigate the rare words or out-of-the-vocabulary words issue. There are two main techniques to segment words into sub-words:
        *   Word Piece
        *   BPE (Byte Pair Encoding)
    *   **Word Piecealgorithm:**
        *   **Step #1**: Initialize the vocabulary with all the possible characters with a single character at a time.
        *   **Step #2**: Train the language model based onthe above vocabulary.
        *   **Step #3**: Combine two words (at the first run it would be just characters) from the current word-piece vocabulary after considering all the possible combinations and then pick the combination with the highest likelihood after adding it to the vocabulary as per the training data.
        *   **Step #4**: Loopback to Step #2, until any of the following condition matches:

            ![](images/ent1.jpg) Word limit in the vocabulary meets.

            ![](images/ent1.jpg) There is no significant increase in the likelihood post adding a new combination.

    *   **BPE (Byte Pair Encoding) Algorithm:**
        *   It is almost similar to word piece algorithms; it’s just different in the way it chooses the pair to combine from the existing word.
        *   The concept of picking a pair is the co-occurrence count of that pair, so pair having the highest co-occurrence count is chosen to be combined.
    *   But how word-piece and BPE algorithms handle out-of-vocabulary words or rare words?
        *   It simply decomposes such words into frequently occurring sub-words.
        *   The benefit is that we have a lesser number of keys in the token to vector dictionary.
        *   For example, it might be possible that motherland word is not present in the training corpus; however, words mother, land, landline, etc. are there, which would be helpful to vectorize motherland as well.
        *   A better example would be a verb; for example,“lovely” might not be present in the vocabulary. Still, love, loved, lover, most, most, etc. are there and so lovely can be decomposed into “love” + “ly” and thus can be vectorized.
    *   It shouldn’t be said that one way of embedding is better than the other way, it’s just that they all complement an NLP developer. Sometimes, we just a blend of more than one embedding for fruitful output and I must say that Bi-DAF is a perfect example:
        *   What is Bi-DAF?

            ![](images/ent1.jpg) It is a popular question answering model which is scoped with a given knowledge repository which is called the context in terms of this model.

            ![](images/ent1.jpg) So, all in all, this model revolves around the following three concepts:

            ![](images/ent2.jpg) **Context**: Amandeep loves India. India is his motherland.

            ![](images/ent2.jpg) **Query**: Who loves India?

            ![](images/ent2.jpg) **Answer**: Amandeep

        *   What are the different types of embedding it uses?

            ![](images/ent1.jpg) It uses the following three different types of embedding at the same time:

            ![](images/ent2.jpg) **Word embedding**: For words, it simply uses glove pre-trained word-embedding.

            ![](images/ent2.jpg) **Character embedding**: As glove embedding simply replace out-of-vocabulary words by random vectors, it used character embedding which got generated using one-dimensional convolution neural network (via the use of many kernels and max-pooling layers)

            ![](images/ent2.jpg) **Context embedding**: Though word embedding is being used, which has a limitation for homonyms (words with the same spelling but different meaning such as a bank – river bank or financial institution), a bidirectional long short term model is being used to generate these embedding.

# [Conclusion](#toc.xhtml_s62a)

To summarize, BERT is a state-of-the-art general-purpose pre-trained model, which has given a new direction to the NLP world to solve problems.

It has been trained on two fake tasks. The First one is “Masked Language Model”, which means that we need to mask few words and the second one is “Next Sentence Prediction”, which takes two inputs and predicts true or false depending upon whether these sentences seem ok to be consecutive or not.

The underlying architecture of BERT is a stacked-encoders component of the transformer architecture which utilizes positional embedding to encode the sequential order of the tokens while still keeping the parallel computation.

# [Questions](#toc.xhtml_s63a)

1.  What is BERT?
2.  My business is not cooperating with me to tag domain-specific data; what are the possible options to collect the data for NLP tasks?
3.  If I would give BERT maximum token length to 512, does that mean that the maximum number of characters in the string is 512?

# [CHAPTER 5](#toc.xhtml_c05)

# [BERT for Text Classification](#toc.xhtml_c05)

# [Introduction](#toc.xhtml_s64a)

This chapter will elaborate on the various text classification techniques of Natural Language Processing using the BERT framework. It includes the concept around changes required to be done on the general-purpose pre-trained model architecture of BERT so that it can be fine-tuned for the text classification problem.

# [Structure](#toc.xhtml_s65a)

In this chapter, we will discuss the following topics:

*   Text classification recap
*   Text classification in BERT
*   Conclusion

# [Objective](#toc.xhtml_s66a)

The objective of this chapter is to gain a better understanding of the underlying concept of text classification using transfer learning on BERT.

# [5.1 Text classification recap](#toc.xhtml_s67a)

**Text classification** is a supervised machine learning problem where we classify text into one of the predefined categories such as whether the language of the text is polite or offensive.

In operations, we can classify any email, chat message, or service ticket into two categories such as whether this requires immediate action or this can be treated into negative or positive feedback for a particular service or product.

Additionally, text classification can be implemented into a semi-supervised approach as we sometimes don’t have many tagged examples (training data), on which we can build our classifier.

To exemplify, if we consider the text classification use-case in the domain of customer satisfaction, we first try to categorize the entire corpus into two categories in such a way that one group has positive sentiments and the other has negative sentiments. There is minimal need to manually tag the data. We can build our text classifier on top of this categorized dataset.

Now, there could be one question around how to categorize the entire corpus into two groups which segregate the data into positive and negative sentiments. For this, there is a naïve way of leveraging the subset of the entire corpus that is tagged and then vectorizing these tagged texts and finding two centroids for positively and negatively tagged subsets of the corpus, and then initializing the initial centroids (despite randomly initializing it) of the k-means algorithm with these centroids and run it on the entire corpus. This has good changes of cleanly segregating the corpus into two groups.

However, to improve these groups further, we can implement early stopping of k-means and exclude all the text (sentences) that has more distance as compared to a decided threshold (would act as a hyper-parameter in this case). This results in a lesser number of tagged samples; however, we will be more confident upon this dataset as compared to the entire two groups. To conclude, this will have two merits:

*   Less computational resources (due to early stopping)
*   Better accuracy of data-tagging

# [5.2 Text classification in BERT](#toc.xhtml_s68a)

Now we know what text classification is, and we are also aware ofthe BERT framework: how is it trained, what is the architecture of BERT, and so on.

Now, we will focus on how to leverage the pre-trained BERT model for text classification models using transfer learning.

# [5.2.1 Architecture changes in BERT](#toc.xhtml_s69a)

In the previous chapter, we have seen the BERT architecture that was used for BERT training on the large corpus of unlabelled text.

It used the following two fake tasks:

*   **Masked Language Model** (**MLM**)
*   **Next Sentence Prediction** (**NSP**)

In the last layer, just above the last encoder, we have to keep neurons where we can validate both of these tasks and thus these tasks need to be validated accordingly.

For any text classification neural network, we know that the output layer denotes the neurons as per the number of classes:

*   For a 2-class problem, only one neuron suffices
*   For a 3-class problem, we can have three neuron
*   For a 4-class problem, we can have four neurons
*   So for the n-class problem, we have just n neurons in the last layer

However, in the BERT training architecture, we had around maximum sentence size (including both the sentences with a separator) +1 neurons. It doesn’t have any relation with the number of classes in the text classification problem in hand.

Now the question arises, can we use the same BERT training architecture to solve the given text classification NLP problem with a given number of classes?

*   No, we shouldn’t be using the same architecture. The reason for this can be understood only after looking at that architecture again.
*   Let's check that architecture here once again:

    ![](images/Figure-5.1.jpg)

    **Figure 5.1:** BERT training architecture

*   Looking at the top-most layer, it is evident that say for a binary classification problem, we would have unnecessary neurons in that layer. Thus, unnecessary parameters associated with these neurons can be removed.
*   Hence, it is suggested not to use the same existing BERT training architecture; however, we can utilize the language understanding learned by BERT, which is kept in the stack of encoders.

Let's now see one of the possible BERT architectures for a binary classifier.

![](images/Figure-5.2.jpg)

**Figure 5.2:** BERT architecture for classification tasks

# [5.2.2 Data pre-processing before passing to BERT](#toc.xhtml_s70a)

In the previous *[Figure 5.2](#c05.xhtml_fig5_2)*, we see that before passing a sentence to the BERT architecture, we need to pre-process the sentence by following three different processing steps:

1.  **Tokenize the sentence using BERT tokenizer:**
    *   Please note that whatever model we want to use (case or uncase, we would be having a corresponding tokenizer, which we need to use).
    *   A single word might get divided into multiple tokens after passing it to the BERT tokenizer.
    *   If somehow we can’t break any word into one of the valid BERT tokens, we use an identifier for an unknown token which is [UNK]
2.  **Prefix the sentence by [CLS] and suffix the sentence by [SEP]:**
    *   **[CLS]:** This signifies the start of the sentence.
    *   **[SEP]:**This signifies the end of the sentence and helps BERT to understand that no further processing is required even if it is not the last neuron.
3.  Add padding to the maximum decided number of tokens for the defined model architecture:
    *   For example, in the preceding architecture, the maximum length was decided to be 30.
    *   After adding [CLS] and [SEP] tokens, we count the number of tokens present in the sentence.
    *   Now, we need to add pad tokens to make the number of tokens equal to the maximum number of tokens configured in the neural architecture configuration.

Please note that in addition to the sentence tokens, we also pass the attention tokens that are used to avoid processing pad tokens:

*   For [PAD] tokens, the value would be 0
*   For other tokens, the value would be 1

# [5.3 Conclusion](#toc.xhtml_s71a)

To conclude, we can’t simply use BERT training architecture to solve a text classification problem; we need to change the output layer of the architecture so that we make the prediction align with the problem in hand.

Furthermore, we don’t need to clean data but still pre-processing is required. For example, we need to add prefix token ‘[CLS]’ for every record and suffix token ‘[SEP]’ for every record. Additionally, we need to add pad tokens ‘[PAD]’ to make every record of the maximum length supported by the model.

# [5.4 Questions](#toc.xhtml_s72a)

1.  What kind of pre-processing is required when we want to implement text classification using BERT?
2.  Which method do we need to use as a pre-processing step while implementing BERT for text classification—stop-words removal, lemmatization, or stemming?
3.  Which model is better for sentiment analysis—cased or uncased BERT model?
4.  What will happen if we use the BERT tokenizer for a pre-trained cased model with a pre-trained uncase BERT model?

# [CHAPTER 6](#toc.xhtml_c06)

# [BERT Code for Text Classification](#toc.xhtml_c06)

# [Introduction](#toc.xhtml_s73a)

This chapter will showcase the implementation oftext classification techniques of Natural Language Processing using the BERT framework.

# [Structure](#toc.xhtml_s74a)

In this chapter, we will discuss the following topics:

*   Code sampleto use model after training
*   Code sample to fine-tune BERT

# [Objective](#toc.xhtml_s75a)

The objective of this chapter is to enable the reader for implementing text classification using transfer learning on BERT.

# [6.1 Code sample to use the model after training](#toc.xhtml_s76a)

Let's try to understand what would be the code for implementing BERT for text classification.

Just hold on, before we proceed, it should be highlighted that the output layer could be simply a dense layer with or without a drop-out layer or a layer of BiLSTM/GRU/RNN/CNN or a combination of these or any different type of architecture; however, we would keep it simple, will use just a drop-out layer followed by a dense linear layer with four neurons as we would be using the 4-class classifier.

Also, we would be using a library called `aiops` [current version is 0.0.0.55] and is hosted on `pypi` as well. Please refer to this link for more details: [https://pypi.org/project/aiops/](https://pypi.org/project/aiops/)

*   First, check the main class which can be used for the prediction

    `import pandas as pd`

    `import torch`

    `from transformers import BertTokenizer`

    `from aiops.pretrained.models.bert_vanilla_classifier import BertVanillaClassifier, BertVanillaClassifierPredictor, BertVanillaClassifierDataLoader`

    `class Prediction:`

    `def __init__(self) -> None:`

    `super().__init__()`

    `self.pretrained_model_name = 'bert-base-cased'`

    `self.model = BertVanillaClassifier(n_classes=4, \`

    `pre_trained_model_name=self.pretrained_model_name)`

    `self.model.load_state_dict(PATH_TO_MODEL, \`

    `map_location=torch.device('cpu')))`

    `self.predictor = BertVanillaClassifierPredictor(\`

    `model=self.model)`

    `self.bert_tokenizer = BertTokenizer.from_pretrained(\`

    `self.pretrained_model_name)`

    `self.class_to_target = {`

    `'RED': 0,`

    `'AMBER': 1,`

    `'GREY': 2,`

    `'GREEN': 3}`

    `self.target_to_class = {v: k for k, v in \`

    `self.class_to_target.items()}`

    `def get_prediction(self, text_list):`

    `df = pd.DataFrame({`

    `"text": text_list,`

    `"sentiment": [2] * len (text_list)})`

    `_, y_preds, y_pred_probs, _ = self.predictor.predict(\`

    `BertVanillaClass ifierDataLoader.` `create_data_loader(df, \`

    `self.` `bert_tokenizer, batch_size=1, num_workers=0))`

    `return y_preds, y_pred_probs`

Let's deep dive a bit into the `aiops` library code, we first explore 4 classes under the module:`aiops\pretrained\models\bert_vanilla_classifier.py`:

*   `BertVanillaClassifier` signifies the BERT model with the output layer as vanilla linear layer (with just a drop-out layer, not any complex LSTM or GRU architecture):

    `class BertVanillaClassifier(nn.Module):`

    `def __init__(self, n_classes, \`

    `pre_trained_model_name='bert-base-cased'):`

    `super(BertVanillaClassifier, self).__init__()`

    `self.bert = BertModel.from_pretrained(pre_trained_model_name)`

    `self.drop = nn.Dropout(p=0.3)`

    `self.out = nn.Linear(self.bert.config.hidden_size, n_classes)`

    `def forward(self, input_ids, attention_mask):`

    `_, pooled_output = self.bert(`

    `input_ids=input_ids,`

    `attention_mask=attention_mask`

    `)`

    `output = self.drop(pooled_output)`

    `return self.out(output)`

*   `BertVanillaClassifierPredictor` signifies how we should use this trained model to make predictions:

    `class BertVanillaClassifierPredictor:`

    `def __init__(self, model: BertVanillaClassifier):`

    `self.model = model`

    `def predict(self, data_loader, device=torch.device('cpu')):`

    `model = self.model.eval()`

    `texts = []`

    `predictions = []`

    `prediction_probs = []`

    `real_values = []`

    `with torch.no_grad():`

    `for d in data_loader:`

    `texts = d["text"]`

    `input_ids = d["input_ids"].to(device)`

    `attention_mask = d["attention_mask"].to(device)`

    `targets = d["targets"].to(device)`

    `outputs = model(`

    `input_ids=input_ids,`

    `attention_mask=attention_mask`

    `)`

    `_, preds = torch.max(outputs, dim=1)`

    `probs = F.softmax(outputs, dim=1)`

    `texts.extend(texts)`

    `predictions.extend(preds)`

    `prediction_probs.extend(probs)`

    `real_values.extend(targets)`

    `predictions = torch.stack(predictions).cpu()`

    `prediction_probs = torch.stack(prediction_probs).cpu()`

    `real_values = torch.stack(real_values).cpu()`

    `return texts, predictions, prediction_probs, real_values`

*   `BertVanillaClassifierDataset` signifies that the dataset should be pre-processed following the `torchtext` library:

    `class BertVanillaClassifierDataset(Dataset):`

    `def __init__(self, texts, targets, tokenizer, max_len=180):`

    `self.texts = texts`

    `self.targets = targets`

    `self.tokenizer = tokenizer`

    `self.max_len = max_len`

    `def __len__(self):`

    `return len(self.texts)`

    `def __getitem__(self, item):`

    `text = str(self.texts[item])`

    `target = self.targets[item]`

    `encoding = self.tokenizer.encode_plus(`

    `text,`

    `add_special_tokens=True,`

    `max_length=self.max_len,`

    `truncation=True,`

    `return_token_type_ids=False,`

    `pad_to_max_length=True,`

    `return_attention_mask=True,`

    `return_tensors='pt',`

    `)`

    `return {`

    `'text': text,`

    `'input_ids': encoding['input_ids'].flatten(),`

    `'attention_mask': encoding['attention_mask'].flatten(),`

    `'targets': torch.tensor(target, dtype=torch.long)`

    `}`

*   `BertVanillaClassifierDataLoader` extends the `dataloader` class of the `torchtext` library, this proves to be helpful while training the model and defining batches for the dataset:

    `class BertVanillaClassifierDataLoader:`

    `@staticmethod`

    `def create_data_loader(df: pd.DataFrame, tokenizer, \`

    `batch_size=16, max_len=180, num_workers=4):`

    `ds = BertVanillaClassifierDataset(`

    `texts=df.text.to_numpy(),`

    `targets=df.sentiment.to_numpy(),`

    `tokenizer=tokenizer,`

    `max_len=max_len,`

    `)`

    `return DataLoader(`

    `ds,`

    `batch_size=batch_size,`

    `num_workers=num_workers`

    `)`

# [6.2\. Code sample to fine-tune BERT](#toc.xhtml_s77a)

First of all, let's define a few configuration parameters for training:

`EPOCHS = 10`

`model = BertVanillaClassifier(n_classes=4, \`

`pre_trained_model_name=self.pretrained_model_name)`

`Parameters = model.parameters()`

`optimizer = transformers.AdamW(parameters, lr=2e-5, correct_bias=False)`

`total_steps = len(train_data_loader) * EPOCHS`

`scheduler = transformers.get_linear_schedule_with_warmup(`

`optimizer,`

`num_warmup_steps=0,`

`num_training_steps=total_steps`

`)`

`loss_fn = torch.nn.CrossEntropyLoss()`

Let's now check the training utility method:

`def train_epoch(`

`model,`

`data_loader,`

`loss_fn,`

`optimizer,`

`device,`

`scheduler,`

`n_examples`

`):`

`model = model.train()`

`losses = []`

`correct_predictions = 0`

`for d in data_loader:`

`input_ids = d["input_ids"].to(device)`

`attention_mask = d["attention_mask"].to(device)`

`targets = d["targets"].to(device)`

`outputs = model(`

`input_ids=input_ids,`

`attention_mask=attention_mask`

`)`

`_, preds = torch.max(outputs, dim=1)`

`loss = loss_fn(outputs, targets)`

`correct_predictions += torch.sum(preds == targets)`

`losses.append(loss.item())`

`loss.backward()`

`nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)`

`optimizer.step()`

`scheduler.step()`

`optimizer.zero_grad()`

`return correct_predictions.double() / n_examples, np.mean(losses)`

Let us now check evaluation utility method:

`def eval_model(model, data_loader, loss_fn, device, n_examples):`

`model = model.eval()`

`losses = []`

`correct_predictions = 0`

`with torch.no_grad():`

`for d in data_loader:`

`input_ids = d["input_ids"].to(device)`

`attention_mask = d["attention_mask"].to(device)`

`targets = d["targets"].to(device)`

`outputs = model(`

`input_ids=input_ids,`

`attention_mask=attention_mask`

`)`

`_, preds = torch.max(outputs, dim=1)`

`loss = loss_fn(outputs, targets)`

`correct_predictions += torch.sum(preds == targets)`

`losses.append(loss.item())`

`return correct_predictions.double() / n_examples, np.mean(losses)`

Let's now start the training where we would be using the preceding two utilities:

`history = defaultdict(list)`

`best_accuracy = 0`

`for epoch in range(EPOCHS):`

`print('Starting epoch {}/{}….'.format(epoch + 1, EPOCHS))`

`training_acc, training_loss = train_epoch(`

`model,`

`train_data_loader,`

`loss_fn,`

`optimizer,`

`device,`

`scheduler,`

`len(df_train)`

`)`

`print('Training Accuracy: {}'.format(training_acc))`

`print('Training Loss: {}'.format(training_loss))`

`validation_acc, validation_loss = eval_model(`

`model,`

`val_data_loader,`

`loss_fn,`

`device,`

`len(df_val)`

`)`

`print('Validation Accuracy: {}'.format(validation_acc))`

`print('Validation Loss: {}'.format(validation_loss))`

`history['training_acc'].append(training_acc)`

`history['training_loss'].append(training_loss)`

`history['validation_acc'].append(validation_acc)`

`history['validation_loss'].append(validation_loss)`

`if validation_acc > best_accuracy:`

`torch.save(model.state_dict(), 'best_bert_vanilla_classifier-10.bin')`

`best_accuracy = validation_acc`

# [6.3\. Conclusion](#toc.xhtml_s78a)

To conclude, we need to define different components for implementing the BERT for the text classification model. This list includes classifier model (which is a minor variation over BERT inbuilt architecture), predictor, custom dataset class (which takes care of how the dataset is organized), and data loader (deals with batch size and other loading properties).

# [6.4 Questions](#toc.xhtml_s79a)

1.  In the code, what is the purpose using the `map_location` parameter while loading the model in the memory?
2.  What if we don’t use a clipping gradient while training the model?
3.  If we want to implement a binary classifier, how many neurons should be configured in the last layer?
4.  What are the benefits of using a data loader?

# [Index](#toc.xhtml_ind)

A

abstractive summarization [21](#c01.xhtml_page21)

accuracy metrics

accuracy [57](#c02.xhtml_page57)

AUC (Area Under the Curve) [58](#c02.xhtml_page58)

confusion matrix [56](#c02.xhtml_page56)

F1 score [58](#c02.xhtml_page58)

MAE [59](#c02.xhtml_page59)

MSE [59](#c02.xhtml_page59)

precision [58](#c02.xhtml_page58)

recall [58](#c02.xhtml_page58)

ROC Curve [58](#c02.xhtml_page58)

Adadelta [55](#c02.xhtml_page55)

AdaGrad [54](#c02.xhtml_page54)

Adam [55](#c02.xhtml_page55)

Advanced NLP techniques (using ML/DL) [9](#c01.xhtml_page9)

AUC (Area Under the Curve) [58](#c02.xhtml_page58)

Automated Root Cause Analysis, relation extraction use-cases [17](#c01.xhtml_page17), [18](#c01.xhtml_page18)

B

BERT

about [81](#c04.xhtml_page81)-[83](#c04.xhtml_page83)

architecture changes [125](#c05.xhtml_page125)

deep learning frameworks [116](#c04.xhtml_page116)

embeddings [95](#c04.xhtml_page95)

in-depth view [84](#c04.xhtml_page84)

Masked Language Modelling [MLM] [113](#c04.xhtml_page113)

next sentence prediction [NSP] [114](#c04.xhtml_page114), [115](#c04.xhtml_page115)

BERT architecture

about [84](#c04.xhtml_page84)

BERT-base [84](#c04.xhtml_page84)

BERT-large [84](#c04.xhtml_page84)

encoder [85](#c04.xhtml_page85)

for binary classifier [127](#c05.xhtml_page127)

machine translation example [86](#c04.xhtml_page86)

BERT-base model [92](#c04.xhtml_page92), [95](#c04.xhtml_page95)

BERT pre-training step

fake task [113](#c04.xhtml_page113)

implementing, in industry [116](#c04.xhtml_page116)

original task [112](#c04.xhtml_page112)

BERT tokenizer

using [127](#c05.xhtml_page127)

BERT training architecture [125](#c05.xhtml_page125), [126](#c05.xhtml_page126)

Bi-DAF [120](#c04.xhtml_page120)

block distance [25](#c01.xhtml_page25)

BPE (Byte Pair Encoding) Algorithm [119](#c04.xhtml_page119), [120](#c04.xhtml_page120)

C

Character-based Similarity Measure

Damerau-Levenshtein [23](#c01.xhtml_page23)

Jaro [23](#c01.xhtml_page23)

Jaro-Winkler [23](#c01.xhtml_page23)

Longest Common Sub-sequence (LCS) [23](#c01.xhtml_page23)

Needleman-Wunsch [24](#c01.xhtml_page24)

n-gram [24](#c01.xhtml_page24)

Smith-Waterman [24](#c01.xhtml_page24)

syntactic n-gram [24](#c01.xhtml_page24)

character embedding [117](#c04.xhtml_page117)-[120](#c04.xhtml_page120)

chat-bot

about [16](#c01.xhtml_page16), [67](#c03.xhtml_page67), [68](#c03.xhtml_page68)

applications [16](#c01.xhtml_page16)

clustering [31](#c01.xhtml_page31)

code, for BERT implementation for text classification [132](#c06.xhtml_page132)-[136](#c06.xhtml_page136)

code sample, for training [137](#c06.xhtml_page137)-[139](#c06.xhtml_page139)

confusion matrix [56](#c02.xhtml_page56)

context embedding [121](#c04.xhtml_page121)

cosine similarity [25](#c01.xhtml_page25)

CRF (Conditional Random Fields) [73](#c03.xhtml_page73)

D

Damerau-Levenshtein [23](#c01.xhtml_page23)

data pre-processing [127](#c05.xhtml_page127), [128](#c05.xhtml_page128)

decoder [105](#c04.xhtml_page105)

deep learning frameworks, with BERT

Keras [116](#c04.xhtml_page116)

MXNet [116](#c04.xhtml_page116)

Pytorch [116](#c04.xhtml_page116)

TensorFlow [116](#c04.xhtml_page116)

Deep learning NLP [50](#c02.xhtml_page50)

Dialog-flow [9](#c01.xhtml_page9), [43](#c02.xhtml_page43)

dimensionality reduction [31](#c01.xhtml_page31)

discriminative models [72](#c03.xhtml_page72)

E

embeddings

position embedding [96](#c04.xhtml_page96)

segment embedding [95](#c04.xhtml_page95)

token embedding [95](#c04.xhtml_page95)

emission probability [72](#c03.xhtml_page72)

emotions [37](#c02.xhtml_page37)

encoder component

data flow [105](#c04.xhtml_page105), [106](#c04.xhtml_page106)

neural network layer [106](#c04.xhtml_page106)

self-attention layer [106](#c04.xhtml_page106)

encoder-decoder architecture [91](#c04.xhtml_page91)

Entity Linking

about [19](#c01.xhtml_page19)

real-life use-cases [19](#c01.xhtml_page19)

Euclidean Distance [26](#c01.xhtml_page26)

extractive summarization [20](#c01.xhtml_page20)

F

F1 score [58](#c02.xhtml_page58)

fake task [113](#c04.xhtml_page113)

first encoder [103](#c04.xhtml_page103)

G

generative model [71](#c03.xhtml_page71)

gradient descent

about [52](#c02.xhtml_page52)

variants [53](#c02.xhtml_page53)

gradient descent algorithms

Adadelta [55](#c02.xhtml_page55)

AdaGrad [54](#c02.xhtml_page54)

Adam [55](#c02.xhtml_page55), [56](#c02.xhtml_page56)

momentum [53](#c02.xhtml_page53)

NAG (Nesterov accelerated gradient) [54](#c02.xhtml_page54)

RMS-Prop [55](#c02.xhtml_page55)

grammatical error correction [28](#c01.xhtml_page28)

H

Hate speech

definition [12](#c01.xhtml_page12), [45](#c02.xhtml_page45)

Hate speech detection

about [12](#c01.xhtml_page12), [45](#c02.xhtml_page45)

real-life use-cases [12](#c01.xhtml_page12), [45](#c02.xhtml_page45)

reference link [12](#c01.xhtml_page12)

HMM (Hidden Markov Models) [72](#c03.xhtml_page72)

I

IBM Watson [10](#c01.xhtml_page10), [44](#c02.xhtml_page44)

information extraction [12](#c01.xhtml_page12), [13](#c01.xhtml_page13)

Named Entity Linking (NEL) [12](#c01.xhtml_page12)

Named Entity Recognition (NER) [12](#c01.xhtml_page12), [13](#c01.xhtml_page13)

relation extraction [12](#c01.xhtml_page12), [17](#c01.xhtml_page17)

versus, information retrieval [13](#c01.xhtml_page13)

versus, question answering system [13](#c01.xhtml_page13)

initial probability [72](#c03.xhtml_page72)

Intelligent chat-bots, intent classification use-cases [11](#c01.xhtml_page11)

intent classification [8](#c01.xhtml_page8), [9](#c01.xhtml_page9), [43](#c02.xhtml_page43)

Advanced NLP techniques (using ML/DL) [9](#c01.xhtml_page9), [43](#c02.xhtml_page43)

real-life use-cases [11](#c01.xhtml_page11), [44](#c02.xhtml_page44)

Rule-based NLP Technique [9](#c01.xhtml_page9), [43](#c02.xhtml_page43)

intermediate encoders [104](#c04.xhtml_page104)

inverse document frequency [49](#c02.xhtml_page49)

J

Jaccard Index [26](#c01.xhtml_page26)

Jaro [23](#c01.xhtml_page23)

Jaro-Winkler [23](#c01.xhtml_page23)

joint probability [72](#c03.xhtml_page72)

K

Keras [116](#c04.xhtml_page116)

L

language modelling

about [28](#c01.xhtml_page28), [29](#c01.xhtml_page29)

neural language modelling [29](#c01.xhtml_page29)

statistical language modelling [29](#c01.xhtml_page29)

last encoder [104](#c04.xhtml_page104)

Longest Common Sub-sequence (LCS) [23](#c01.xhtml_page23)

M

machine learning NLP [48](#c02.xhtml_page48)

machine translation example, BERT [86](#c04.xhtml_page86)-[91](#c04.xhtml_page91)

MAE [59](#c02.xhtml_page59)

Masked Language Modelling [MLM] [113](#c04.xhtml_page113)

morpheme [21](#c01.xhtml_page21)

morphological analysis

about [21](#c01.xhtml_page21)

approaches [22](#c01.xhtml_page22)

morphology

about [21](#c01.xhtml_page21)

derivational morphology [21](#c01.xhtml_page21)

inflectional morphology [21](#c01.xhtml_page21)

MSE [59](#c02.xhtml_page59)

MXNet [116](#c04.xhtml_page116)

N

NAG (Nesterov accelerated gradient) [54](#c02.xhtml_page54)

named-entity disambiguation (NED) [19](#c01.xhtml_page19)

Named-Entity Extraction models

deep learning NLP [73](#c03.xhtml_page73)

machine learning NLP [71](#c03.xhtml_page71)

rule-based extraction [68](#c03.xhtml_page68)

named-entity normalization (NEN) [19](#c01.xhtml_page19)

named-entity recognition and disambiguation (NERD) [19](#c01.xhtml_page19)

named-entity recognition model

methods [77](#c03.xhtml_page77), [78](#c03.xhtml_page78)

Named Entity Recognition Modelling [71](#c03.xhtml_page71)

CRF (Conditional Random Fields) [73](#c03.xhtml_page73)

HMM (Hidden Markov Models) [72](#c03.xhtml_page72)

Named Entity Recognition (NER)

about [5](#c01.xhtml_page5), [13](#c01.xhtml_page13), [14](#c01.xhtml_page14), [15](#c01.xhtml_page15), [61](#c03.xhtml_page61)

definition [62](#c03.xhtml_page62)

named entity use-case, implementation steps

data collection [74](#c03.xhtml_page74)

function/model, selecting [75](#c03.xhtml_page75)

loss function, selecting [75](#c03.xhtml_page75)

named entity level [76](#c03.xhtml_page76)

task identification [74](#c03.xhtml_page74)

training mechanism, selecting [75](#c03.xhtml_page75)

Natural language processing. See NLP

Needleman-Wunsch [24](#c01.xhtml_page24)

NER use-cases

about [62](#c03.xhtml_page62)

banking [65](#c03.xhtml_page65)

chat-bot [67](#c03.xhtml_page67)

cloud services [66](#c03.xhtml_page66), [67](#c03.xhtml_page67)

e-commerce [64](#c03.xhtml_page64)

education [64](#c03.xhtml_page64)

logistics [66](#c03.xhtml_page66)

telecom [65](#c03.xhtml_page65)

unstructured to structured data conversion [62](#c03.xhtml_page62)-[64](#c03.xhtml_page64)

neural language modelling [29](#c01.xhtml_page29)

next sentence prediction [NSP] [114](#c04.xhtml_page114)

n-gram [24](#c01.xhtml_page24)

NLP

about [2](#c01.xhtml_page2)

use cases [2](#c01.xhtml_page2)

NPS (Net Promoter Score) [4](#c01.xhtml_page4)

O

opinion mining [5](#c01.xhtml_page5), [67](#c03.xhtml_page67)

original task [112](#c04.xhtml_page112)

overlap coefficient [26](#c01.xhtml_page26)

P

Paraphrase generation

about [32](#c01.xhtml_page32)

implementing methods [32](#c01.xhtml_page32)

Paraphrasing [32](#c01.xhtml_page32)

position embedding

about [96](#c04.xhtml_page96)

example [100](#c04.xhtml_page100)-[102](#c04.xhtml_page102)

precision [58](#c02.xhtml_page58)

Pytorch [116](#c04.xhtml_page116)

Q

Questions and Answers system

about [15](#c01.xhtml_page15)

versus, chat-bots [16](#c01.xhtml_page16)

R

Rasa

about [10](#c01.xhtml_page10), [44](#c02.xhtml_page44)

Rasa Core [10](#c01.xhtml_page10)

Rasa NLU [10](#c01.xhtml_page10)

recall [58](#c02.xhtml_page58)

relation extraction

about [17](#c01.xhtml_page17)

real-life use-cases [17](#c01.xhtml_page17)

RMS-Prop [55](#c02.xhtml_page55)

ROC curve [58](#c02.xhtml_page58)

rule-based extraction, Named-Entity Extraction models

regex approach [69](#c03.xhtml_page69), [70](#c03.xhtml_page70)

word-based information extraction [68](#c03.xhtml_page68)

Rule-based NLP Technique

about [9](#c01.xhtml_page9), [45](#c02.xhtml_page45)

rule-based NLP solutions [46](#c02.xhtml_page46), [47](#c02.xhtml_page47)

S

sarcasm detection

about [7](#c01.xhtml_page7), [40](#c02.xhtml_page40)

approaches [8](#c01.xhtml_page8), [42](#c02.xhtml_page42)

example [7](#c01.xhtml_page7)

real-life use-cases [8](#c01.xhtml_page8), [42](#c02.xhtml_page42)

relation, with sentiment analysis [7](#c01.xhtml_page7), [41](#c02.xhtml_page41)

use-cases [41](#c02.xhtml_page41)

segment embedding

about [95](#c04.xhtml_page95)

example [99](#c04.xhtml_page99), [100](#c04.xhtml_page100)

self-attention [102](#c04.xhtml_page102)

self-attention layer, encoder component

about [106](#c04.xhtml_page106)-[112](#c04.xhtml_page112)

n-headed self-attention layer [111](#c04.xhtml_page111)

Semantic Textual Similarity (STS)

about [22](#c01.xhtml_page22)

methodologies [22](#c01.xhtml_page22)

Statistical/ Corpus-Based Similarity [22](#c01.xhtml_page22)

String-based Similarity Measure [23](#c01.xhtml_page23)

Semantic Web [19](#c01.xhtml_page19)

Semantic Web Enricher, Entity Linking use-cases [19](#c01.xhtml_page19)

sentiment analysis

about [4](#c01.xhtml_page4)

negative [4](#c01.xhtml_page4)

neutral [4](#c01.xhtml_page4)

positive [4](#c01.xhtml_page4)

real-life use-cases [4](#c01.xhtml_page4)

sentiment analysis, real-life use-cases

banking [38](#c02.xhtml_page38)

cloud services [39](#c02.xhtml_page39)

e-commerce [38](#c02.xhtml_page38)

education [37](#c02.xhtml_page37), [38](#c02.xhtml_page38)

logistics [39](#c02.xhtml_page39)

proactive customer feedback [4](#c01.xhtml_page4)

segregator of reviews [5](#c01.xhtml_page5)

telecom [38](#c02.xhtml_page38), [39](#c02.xhtml_page39)

sentiments [37](#c02.xhtml_page37)

Simple Matching Coefficient (SMC) [26](#c01.xhtml_page26)

slot filling

about [29](#c01.xhtml_page29)

deep learning approach [31](#c01.xhtml_page31)

machine learning approach [30](#c01.xhtml_page30)

rule-based approach [30](#c01.xhtml_page30)

Smith-Waterman [24](#c01.xhtml_page24)

soft cosine similarity [25](#c01.xhtml_page25)

Sorensen-Dice index [26](#c01.xhtml_page26)

spelling correction

about [27](#c01.xhtml_page27), [28](#c01.xhtml_page28)

statistical language modelling [29](#c01.xhtml_page29)

String-based Similarity Measure

Character-based Similarity Measure [23](#c01.xhtml_page23)

Term-Based Similarity Measure [25](#c01.xhtml_page25)

subjectivity analysis

about [5](#c01.xhtml_page5), [39](#c02.xhtml_page39), [40](#c02.xhtml_page40)

examples [6](#c01.xhtml_page6)

real-life use-cases [7](#c01.xhtml_page7)

syntactic n-gram [24](#c01.xhtml_page24)

Szymkiewicz-Simpson coefficient. See overlap coefficient

T

techniques, to segment words [117](#c04.xhtml_page117)

TensorFlow [116](#c04.xhtml_page116)

Term-Based Similarity Measure

block distance [25](#c01.xhtml_page25)

cosine similarity [25](#c01.xhtml_page25)

Euclidean Distance [26](#c01.xhtml_page26)

Jaccard Index [26](#c01.xhtml_page26)

overlap coefficient [26](#c01.xhtml_page26)

Simple Matching Coefficient (SMC) [26](#c01.xhtml_page26)

soft cosine similarity [25](#c01.xhtml_page25)

Sorensen-Dice index [26](#c01.xhtml_page26)

term frequency [49](#c02.xhtml_page49)

Term Frequency-Inverse Document Frequency (TF-IDF) [49](#c02.xhtml_page49)

text classification

about [3](#c01.xhtml_page3), [4](#c01.xhtml_page4), [31](#c01.xhtml_page31), [124](#c05.xhtml_page124)

definition [36](#c02.xhtml_page36)

emotion classification [4](#c01.xhtml_page4), [37](#c02.xhtml_page37)

Hate speech detection [12](#c01.xhtml_page12), [45](#c02.xhtml_page45)

intent classification [8](#c01.xhtml_page8), [43](#c02.xhtml_page43)

sarcasm detection [7](#c01.xhtml_page7), [40](#c02.xhtml_page40)

sentiment analysis [4](#c01.xhtml_page4), [37](#c02.xhtml_page37)

subjectivity analysis [5](#c01.xhtml_page5), [39](#c02.xhtml_page39), [40](#c02.xhtml_page40)

use-cases [37](#c02.xhtml_page37)

text classification, in BERT [125](#c05.xhtml_page125)

text classification models

about [45](#c02.xhtml_page45)

Deep learning NLP [50](#c02.xhtml_page50)

machine learning NLP [48](#c02.xhtml_page48)

Rule-based NLP [45](#c02.xhtml_page45)

text classification use-case, implementation

about [50](#c02.xhtml_page50)

accuracy metrics, selecting [56](#c02.xhtml_page56)

data collection [50](#c02.xhtml_page50)

function/model, selecting [51](#c02.xhtml_page51), [52](#c02.xhtml_page52)

loss function, selecting [52](#c02.xhtml_page52)

task, identifying [50](#c02.xhtml_page50)

training mechanism, selecting [52](#c02.xhtml_page52)

text summarization

about [20](#c01.xhtml_page20)

abstractive summarization [21](#c01.xhtml_page21)

extractive summarization [20](#c01.xhtml_page20)

text to numeric vector conversion

about [48](#c02.xhtml_page48)

bag of words vectors [48](#c02.xhtml_page48)

count/frequency vectors [48](#c02.xhtml_page48)

distributed representation [49](#c02.xhtml_page49), [50](#c02.xhtml_page50)

TF-IDF [49](#c02.xhtml_page49)

text to vector conversion [48](#c02.xhtml_page48)

token embedding

about [95](#c04.xhtml_page95)

example [97](#c04.xhtml_page97), [98](#c04.xhtml_page98)

token-level evaluation, of named-entity recognition model

F1 score [77](#c03.xhtml_page77)

precision [77](#c03.xhtml_page77)

recall [77](#c03.xhtml_page77)

Topic Modelling

about [31](#c01.xhtml_page31)

large corpus, understanding [31](#c01.xhtml_page31)

recommender system [32](#c01.xhtml_page32)

text classification [32](#c01.xhtml_page32)

transformer [103](#c04.xhtml_page103)

transformer architecture

about [103](#c04.xhtml_page103)

decoder [105](#c04.xhtml_page105)

first encoder [103](#c04.xhtml_page103)

intermediate encoders [104](#c04.xhtml_page104)

last encoder [104](#c04.xhtml_page104)

transition probability [72](#c03.xhtml_page72)

U

use-cases, NLP

about [2](#c01.xhtml_page2)

information extraction [12](#c01.xhtml_page12)

overview [3](#c01.xhtml_page3)

text classification [3](#c01.xhtml_page3)

use-cases, text classification [37](#c02.xhtml_page37)

V

variants, of gradient descent

batch gradient descent [53](#c02.xhtml_page53)

mini-batch gradient descent [53](#c02.xhtml_page53)

stochastic gradient descent [53](#c02.xhtml_page53)

W

word embedding [120](#c04.xhtml_page120)

Word Piecealgorithm [119](#c04.xhtml_page119)

Word Sense Disambiguation (WSD) [26](#c01.xhtml_page26), [27](#c01.xhtml_page27)

dictionary-based or knowledge-based methods [27](#c01.xhtml_page27)

semi-supervised methods [27](#c01.xhtml_page27)

supervised methods [27](#c01.xhtml_page27)

unsupervised methods [27](#c01.xhtml_page27)