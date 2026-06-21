![](images/978-981-99-1999-4_CoverFigure.jpg)

Raymond S. T. LeeUnited International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, ChinaISBN 978-981-99-1998-7e-ISBN 978-981-99-1999-4[https://doi.org/10.1007/978-981-99-1999-4](https://doi.org/10.1007/978-981-99-1999-4)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors, and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Singapore Pte Ltd.

The registered company address is: 152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

*This book is dedicated to all readers and students taking my undergraduate and postgraduate courses in Natural Language Processing, your enthusiasm in seeking knowledge incited me to write this book.*

Preface

## Motivation of This Book

Natural Language Processing (NLP) and its related applications become part of daily life with exponential growth of Artificial Intelligence (AI) in past decades. NLP applications including Information Retrieval (IR) systems, Text Summarization System, and Question-and-Answering (Chatbot) System became one of the prevalent topics in both industry and academia that had evolved routines and benefited immensely to a wide array of day-to-day services.

The objective of this book is to provide NLP concepts and knowledge to readers with a 14-h 7 step-by-step workshops to practice various core Python-based NLP tools: NLTK, spaCy, TensorFlow Keras, Transformer, and BERT Technology to construct NLP applications.

## Organization and Structure of This Book

This book consists of two parts:

Part I Concepts and Technology (Chaps. [1](#533412_1_En_1_Chapter.xhtml)–[9](#533412_1_En_9_Chapter.xhtml))

Discuss concepts and technology related to NLP including: Introduction, N-gram Language Model, Part-of-Speech Tagging, Syntax and Parsing, Meaning Representation, Semantic Analysis, Pragmatic Analysis, Transfer Learning and Transformer Technology, Major NLP Applications.

Part II Natural Language Processing Workshops with Python Implementation (Chaps. [10](#533412_1_En_10_Chapter.xhtml)–[16](#533412_1_En_16_Chapter.xhtml))

7 Python workshops to provide step-by-step Python implementation tools including: NLTK, spaCy, TensorFlow Keras, Transformer, and BERT Technology.

This book is organized and structured as follows:

Part I: Concepts and Technology

*   Chapter [1](#533412_1_En_1_Chapter.xhtml): Introduction to Natural Language Processing

    This introductory chapter begins with human language and intelligence constituting six levels of linguistics followed by a brief history of NLP with major components and applications. It serves as the cornerstone to the NLP concepts and technology discussed in the following chapters. This chapter also serves as the conceptual basis for Workshop#1: Basics of Natural Language Toolkit (NLTK) in Chap. [10](#533412_1_En_10_Chapter.xhtml).

*   Chapter [2](#533412_1_En_2_Chapter.xhtml): N-gram Language Model

    Language model is the foundation of NLP. This chapter introduces N-gram language model and Markov Chains using classical literature *The Adventures of Sherlock Holmes* by Sir Conan Doyle (1859–1930) to illustrate how N-gram model works that form NLP basics in text analysis followed by Shannon’s model and text generation with evaluation schemes. This chapter also serves as the conceptual basis for Workshop#2 on N-gram modelling with NLTK in Chap. [11](#533412_1_En_11_Chapter.xhtml).

*   Chapter [3](#533412_1_En_3_Chapter.xhtml): Part-of-Speech Tagging

    Part-of-Speech (POS) Tagging is the foundation of text processing in NLP. This chapter describes how it relates to NLP and Natural Language Understanding (NLU). There are types and algorithms for POS Tagging including Rule-based POS Tagging, Stochastic POS Tagging, and Hybrid POS Tagging with Brill Tagger and evaluation schemes. This chapter also serves as the conceptual basis for Workshop#3: Part-of-Speech using Natural Language Toolkit in Chap. [12](#533412_1_En_12_Chapter.xhtml).

*   Chapter [4](#533412_1_En_4_Chapter.xhtml)—Syntax and Parsing

    As another major component of Natural Language Understanding (NLU), this chapter explores syntax analysis and introduces different types of constituents in English language followed by the main concept of context-free grammar (CFG) and CFG parsing. It also studies different major parsing techniques, including lexical and probabilistic parsing with live examples for illustration.

*   Chapter [5](#533412_1_En_5_Chapter.xhtml): Meaning Representation

    Before the study of Semantic Analysis, this chapter explores meaning representation, a vital component in NLP. It studies four major meaning representation techniques which include: first-order predicate calculus (FOPC), semantic net, conceptual dependency diagram (CDD), and frame-based representation. After that it explores canonical form and introduces Fillmore’s theory of universal cases followed by predicate logic and inference work using FOPC with live examples.

*   Chapter [6](#533412_1_En_6_Chapter.xhtml): Semantic Analysis

    This chapter studies Semantic Analysis, one of the core concepts for learning NLP. First, it studies the two basic schemes of semantic analysis: lexical and compositional semantic analysis. After that it explores word senses and six commonly used lexical semantics followed by word sense disambiguation (WSD) and various WSD schemes. Further, it also studies WordNet and online thesauri for word similarity and various distributed similarity measurement including Point-wise Mutual Information (PMI) and Positive Point-wise Mutual information (PPMI) models with live examples for illustration. Chapters [4](#533412_1_En_4_Chapter.xhtml) and [5](#533412_1_En_5_Chapter.xhtml) also serve as the conceptual basis for Workshop#4: Semantic Analysis and Word Vectors using spaCy in Chap. [13](#533412_1_En_13_Chapter.xhtml).

*   Chapter [7](#533412_1_En_7_Chapter.xhtml): Pragmatic Analysis

    After the discussion of semantic meaning and analysis, this chapter explores pragmatic analysis in linguistics and discourse phenomena. It also studies coherence and coreference as the key components of pragmatics and discourse critical to NLP, followed by discourse segmentation with different algorithms on Co-reference Resolution including Hobbs Algorithm, Centering Algorithm, Log-Linear Model, the latest machine learning methods, and evaluation schemes. This chapter also serves as the conceptual basis for Workshop#5: Sentiment Analysis and Text Classification in Chap. [14](#533412_1_En_14_Chapter.xhtml).

*   Chapter [8](#533412_1_En_8_Chapter.xhtml): Transfer Learning and Transformer Technology

    Transfer learning is a commonly used deep learning model to minimize computational resources. This chapter explores: (1) Transfer Learning (TL) against traditional Machine Learning (ML); (2) Recurrent Neural Networks (RNN), a significant component of transfer learning with core technologies such as Long Short-Term Memory (LSTM) Network and Bidirectional Recurrent Neural Networks (BRNNs) in NLP applications, and (3) Transformer technology architecture, Bidirectional Encoder Representation from Transformers (BERT) Model, and related technologies including Transformer-XL and ALBERT technologies. This chapter also serves as the conceptual basis for Workshop#6: Transformers with spaCy and Tensorflow in Chap. [15](#533412_1_En_15_Chapter.xhtml).

*   Chapter [9](#533412_1_En_9_Chapter.xhtml): Major Natural Language Processing Applications

    This is a summary of Part I with three core NLP applications: Information Retrieval (IR) systems, Text Summarization (TS) systems, and Question-and-Answering (Q&A) chatbot systems, how they work and related R&D in building NLP applications. This chapter also serves as the conceptual basis for Workshop#7: Building Chatbot with TensorFlow and Transformer Technology in Chap. [16](#533412_1_En_16_Chapter.xhtml).

Part II: Natural Language Processing Workshops with Python Implementation in 14 h

*   Chapter [10](#533412_1_En_10_Chapter.xhtml): Workshop#1 Basics of Natural Language Toolkit (Hour 1–2)

    With the basic NLP concept being learnt in Chap. [1](#533412_1_En_1_Chapter.xhtml), this introductory workshop gives a NLTK overview and system installation procedures are the foundations of Python NLP development tool used for text processing which include simple text analysis, text analysis with lexical dispersion plot, text tokenization, and basic statistical tools in NLP.

*   Chapter [11](#533412_1_En_11_Chapter.xhtml): Workshop#2 N-grams Modelling with Natural Language Toolkit (Hour 3–4)

    This is a coherent workshop of Chap. [2](#533412_1_En_2_Chapter.xhtml) using NTLK technology for N-gram generation and statistics. This workshop consists of two parts. Part I introduces N-gram language model using NLTK in Python and N-grams class to generate N-gram statistics on any sentence, text objects, whole document, literature to provide a foundation technique for text analysis, parsing and semantic analysis in subsequent workshops. Part II introduces spaCy, the second important NLP Python implementation tools not only for teaching and learning (like NLTK) but also widely used for NLP applications including text summarization, information extraction, and Q&A chatbot. It is a critical mass to integrate with Transformer Technology in subsequent workshops.

*   Chapter [12](#533412_1_En_12_Chapter.xhtml): Workshop#3 Part-of-Speech Tagging with Natural Language Toolkit (Hour 5–6)

    In Chap. [3](#533412_1_En_3_Chapter.xhtml), we studied basic concepts and theories related to Part-of-Speech (POS) and various POS tagging techniques. This workshop explores how to implement POS tagging by using NLTK starting from a simple recap on tokenization techniques and two fundamental processes in word-level progressing: stemming and stop-word removal, which will introduce two types of stemming techniques: Porter Stemmer and Snowball Stemmer that can be integrated with WordCloud commonly used in data visualization followed by the main theme of this workshop with the introduction of PENN Treebank Tagset and to create your own POS tagger.

*   Chapter [13](#533412_1_En_13_Chapter.xhtml): Workshop#4 Semantic Analysis and Word Vectors using spaCy (Hour 7–8)

    In Chaps. [5](#533412_1_En_5_Chapter.xhtml) and [6](#533412_1_En_6_Chapter.xhtml), we studied the basic concepts and theories related to meaning representation and semantic analysis. This workshop explores how to use spaCy technology to perform semantic analysis starting from a revisit on word vectors concept, implement and pre-train them followed by the study of similarity method and other advanced semantic analysis.

*   Chapter [14](#533412_1_En_14_Chapter.xhtml): Workshop#5 Sentiment Analysis and Text Classification (Hour 9–10)

    This is a coherent workshop of Chap. [7](#533412_1_En_7_Chapter.xhtml), this workshop explores how to position NLP implementation techniques into two important NLP applications: text classification and sentiment analysis. TensorFlow and Kera are two vital components to implement Long Short-Term Memory networks (LSTM networks), a commonly used Recurrent Neural Networks (RNN) on machine learning especially in NLP applications.

*   Chapter [15](#533412_1_En_15_Chapter.xhtml): Workshop#6 Transformers with spaCy and TensorFlow (Hour 11–12)

    In Chap. [8](#533412_1_En_8_Chapter.xhtml), the basic concept about Transfer Learning, its motivation and related background knowledge such as Recurrent Neural Networks (RNN) with Transformer Technology and BERT model are introduced. This workshop explores how to put these concepts and theories into practice. More importantly, is to implement Transformers, BERT Technology with the integration of spaCy’s Transformer Pipeline Technology and TensorFlow. First, it gives an overview and summation on Transformer and BERT Technology. Second, it explores Transformer implementation with TensorFlow by revisiting Text Classification using BERT model as example. Third, it introduces spaCy’s Transformer Pipeline Technology and how to implement Sentiment Analysis and Text Classification system using Transformer Technology.

*   Chapter [16](#533412_1_En_16_Chapter.xhtml): Workshop#7 Building Chatbot with TensorFlow and Transformer Technology (Hour 13–14)

    In previous six NLP workshops, we studied NLP implementation tools and techniques ranging from tokenization, N-gram generation to semantic and sentiment analysis with various key NLP Python enabling technologies: NLTK, spaCy, TensorFlow and contemporary Transformer Technology. This final workshop explores how to integrate them for the design and implementation of a live domain-based chatbot system on a movie domain. First, it explores the basis of chatbot system and introduce a knowledge domain—the Cornell Large Movie Conversation Dataset. Second, it conducts a step-by-step implementation of movie chatbot system which involves dialog preprocessing, model construction, attention learning implementation, system integration, and performance evaluation followed by live tests. Finally, it introduces a mini project for this workshop and present related chatbot datasets with resources in summary.

## Readers of This Book

This book is both an NLP textbook and NLP Python implementation book tailored for:

*   Undergraduates and postgraduates of various disciplines including AI, Computer Science, IT, Data Science, etc.

*   Lecturers and tutors teaching NLP or related AI courses.

*   NLP, AI scientists and developers who would like to learn NLP basic concepts, practice and implement via Python workshops.

*   Readers who would like to learn NLP concepts, practice Python-based NLP workshops using various NLP implementation tools such as NLTK, spaCy, TensorFlow Keras, BERT, and Transformer technology.

## How to Use This book?

This book can be served as a textbook for undergraduates and postgraduate courses on Natural Language Processing, and a reference book for general readers who would like to learn key technologies and implement NLP applications with contemporary implementation tools such as NLTK, spaCy, TensorFlow, BERT, and Transformer technology.

Part I (Chaps. [1](#533412_1_En_1_Chapter.xhtml)–[9](#533412_1_En_9_Chapter.xhtml)) covers the main course materials of basic concepts and key technologies which include N-gram Language Model, Part-of-Speech Tagging, Syntax and Parsing, Meaning Representation, Semantic Analysis, Pragmatic Analysis, Transfer Learning and Transformer Technology, and Major NLP Applications. Part II (Chaps. [10](#533412_1_En_10_Chapter.xhtml)–[16](#533412_1_En_16_Chapter.xhtml)) provides materials for a 14-h, step-by-step Python-based NLP implementation in 7 workshops.

For readers and AI scientists, this book can be served as both reference in learning NLP and Python implementation toolbook on NLP applications by using the latest Python-based NLP development tools, platforms, and libraries.

For seven NLP Workshops in Part II (Chaps. [10](#533412_1_En_10_Chapter.xhtml)–[16](#533412_1_En_16_Chapter.xhtml)), readers can download all JupyterNB files and data files from my NLP GitHub directory: [https://​github.​com/​raymondshtlee/​nlp/​](https://github.com/raymondshtlee/nlp/). For any query, please feel free to contact me via email: raymondshtlee@uic.​edu.​cn.

Raymond S. T. LeeZhuhai, ChinaAcknowledgements

I would like to express my gratitude:

To my wife Iris for her patience, encouragement, and understanding, especially during my time spent on research and writing in the past 30 years.

To Ms. Celine Cheng, executive editor of Springer NATURE and her professional editorial and book production team for their support, valuable comments, and advice.

To Prof. Tang Tao, President of UIC, for the provision of excellent environment for research, teaching, and writing this book.

To Prof. Weijia Jia, Vice President (Research and Development) of UIC for their supports for R&D of NLP and related AI projects.

To Prof. Jianxin Pan, Dean of Faculty of Science and Technology of UIC, and Prof. Weifeng Su, Head of Department of Computer Science of UIC for their continuous supports for AI and NLP courses.

To research assistant Mr. Zihao Huang for the help of NLP workshops preparation. To research student Ms. Clarissa Shi and student helpers Ms. Siqi Liu, Mr. Mingjie Wang, and Ms. Jie Lie to help with literature review on major NLP applications and Transformer technology, and Mr. Zhuohui Chen to help for bugs fixing and version update for the workshop programs.

To UIC for the prominent support in part by the Guangdong Provincial Key Laboratory IRADS (2022B1212010006, R0400001-22), Key Laboratory for Artificial Intelligence and Multi-Model Data Processing of Department of Education of Guangdong Province and Guangdong Province F1 project grant on Curriculum Development and Teaching Enhancement on course development UICR0400050-21 CTL for the provision of an excellent environment and computer facilities for the preparation of this book.

Dr. Raymond Lee

December 2022

Beijing Normal University-Hong Kong Baptist University United International College

Zhuhai

China

About the Book

This textbook presents an up-to-date and comprehensive overview of Natural Language Processing (NLP) from basic concepts to core algorithms and key applications. It contains 7 step-by-step workshops (total 14 h) to practice essential Python tools like NLTK, spaCy, TensorFlow Kera, Transformer, and BERT.

The objective of this book is to provide readers with fundamental knowledge, core technologies, and enable to build their own applications (e.g. Chatbot systems) using Python-based NLP tools. It is both a textbook and toolbook intended for undergraduate students from various disciplines who want to learn, lecturers and tutors who want to teach courses or tutorials for undergraduate/graduate students on the subject and related AI topics, and readers with various backgrounds who want to learn and build practicable applications after completing 14 h Python-based workshops.

Abbreviations

AI

Artificial intelligence

ASR

Automatic speech recognition

BERT

Bidirectional encoder representations from transformers

BRNN

Bidirectional recurrent neural networks

CDD

Conceptual dependency diagram

CFG

Context-free grammar

CFL

Context-free language

CNN

Convolutional neural networks

CR

Coreference resolution

DNN

Deep neural networks

DT

Determiner

FOPC

First-order predicate calculus

GRU

Gate recurrent unit

HMM

Hidden Markov model

IE

Information extraction

IR

Information retrieval

KAI

Knowledge acquisition and inferencing

LSTM

Long short-term memory

MEMM

Maximum entropy Markov model

MeSH

Medical subject thesaurus

ML

Machine learning

NER

Named entity recognition

NLP

Natural language processing

NLTK

Natural language toolkit

NLU

Natural language understanding

NN

Noun

NNP

Proper noun

Nom

Nominal

NP

Noun phrase

PCFG

Probabilistic context-free grammar

PMI

Pointwise mutual information

POS

Part-of-speech

POST

Part-of-speech tagging

PPMI

Positive pointwise mutual information

Q&A

Question-and-answering

RNN

Recurrent neural networks

TBL

Transformation-based learning

VB

Verb

VP

Verb phrase

WSD

Word sense disambiguation

About the AuthorRaymond Lee

is the founder of the Quantum Finance Forecast System (QFFC) ([https://​qffc.​uic.​edu.​cn](https://qffc.uic.edu.cn)) and currently an Associate Professor at United International College (UIC) with 25+ years’ experience in AI research and consultancy, Chaotic Neural Networks, NLP, Intelligent Fintech Systems, Quantum Finance, and Intelligent E-Commerce Systems. He has published over 100 publications and authored 8 textbooks in the fields of AI, chaotic neural networks, AI-based fintech systems, intelligent agent technology, chaotic cryptosystems, ontological agents, neural oscillators, biometrics, and weather simulation and forecasting systems. Upon completion of the QFFC project, in 2018 he joined United International College (UIC), China, to pursue further R&D work on AI-Fintech and to share his expertise in AI-Fintech, chaotic neural networks, and related intelligent systems with fellow students and the community. His three latest textbooks, Quantum Finance: Intelligent Forecast and Trading Systems (2019), Artificial Intelligence in Daily Life (2020), and this NLP book have been adopted as the main textbooks for various AI courses in UIC.

# Part IConcepts and Technology

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_1](https://doi.org/10.1007/978-981-99-1999-4_1)

# 1. Natural Language Processing

Raymond S. T. Lee^([1](#533412_1_En_1_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

*Consider this scenario: Late in the evening, Jack starts a mobile app and talks with* *AI Tutor* *Max.*

## 1.1 Introduction

There are many chatbots that allow humans to communicate with a device in natural language nowadays. Figure [1.1](#533412_1_En_1_Chapter.xhtml_Fig1) illustrates dialogue between a student who had returned to dormitory after a full day classes and initiated communication with a mobile application called *AI Tutor* *2.0* (Cui et al. [2020](#533412_1_En_1_Chapter.xhtml_CR3)) from our latest research on AI tutor chatbot. The objective is to enable the user (Jack) not only can learn from book reading but also can communicate candidly with *AI Tutor 2.0* (Max) to provide knowledge responses in natural language. It is different from chatbots that respond with basic commands but is human–computer interaction to demonstrate how a user wishes to communicate in a way like a student convers with a tutor about subject knowledge in the physical world. It is a dynamic process consisting of (1) world knowledge on simple handshaking dialogue such as greetings and general discussions. This is not an easy task as it involves knowledge and common sense to construct a functional chatbot with daily dialogues, and (2) technical knowledge of a particular knowledge domain, or domain expert as it required to learn from author’s book *AI in Daily Life* (Lee [2020](#533412_1_En_1_Chapter.xhtml_CR10)) first which covers all basic knowledge on the subject to form a knowledge tree or ontology graph that can be served as a new type of publication and interactive device between human and computer to learn new knowledge.![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig1_HTML.jpg)

Fig. 1.1

A snapshot of AI Tutor chatbot

Natural language processing (NLP) is related to several disciplines including human linguistic, computation linguistic, statistical engineering, AI in machine learning, data mining, human voice processing recognition and synthesis, etc. There are many genius chatbots initiated by NLP and AI scientists which become commercial products in past decades.

This chapter will introduce this prime technology and components followed by pertinent technologies in subsequent chapters.

## 1.2 Human Language and Intelligence

There is an old saying: *The way you behave says more about who you are*. It is because we never know what people think, the only method is to evaluate and judge their behaviors.

NLP core technologies and methodologies arose from famous *Turing Test* (Eisenstein [2019](#533412_1_En_1_Chapter.xhtml_CR4); Bender [2013](#533412_1_En_1_Chapter.xhtml_CR2); Turing [1936](#533412_1_En_1_Chapter.xhtml_CR20), [1950](#533412_1_En_1_Chapter.xhtml_CR21)) proposed by Sir Alan Turing (1912–1954) in 1950s, the father of AI. Figure [1.2](#533412_1_En_1_Chapter.xhtml_Fig2) shows a human judge convers with two individuals in two rooms. One is a human, the other is either a robot, a chatbot, or an NLP application. During a 20 min conversation, the judge can ask human/machine technical/non-technical questions and require response on every question so that the judge can decide whether the respondent is a human or a machine. NLP in Turing Test is to recognize, understand questions, and respond in human language. It remains a popular topic in AI today because we cannot see and judge people’s thinking to define intelligence. It is the ultimate challenge in AI.![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig2_HTML.png)

Fig. 1.2

Turing test (Tuchong [2020a](#533412_1_En_1_Chapter.xhtml_CR18))

Human language is a significant component in human behavior and civilization. It can be categorized into (1) written and (2) oral aspects generally. Written language undertakes to process, store, and pass human/natural language knowledge to next generations. Oral or spoken language acts as a communication media among other individuals.

NLP has examined the basic effects on philosophy such as meaning and knowledge, psychology in words meanings, linguistics in phrases and sentences formation, computational linguists in language models. Hence, NLP is cross-disciplinary integration of disciplines such as philosophy in human language ontology models, psychology behavior between natural and human language, linguistics in mathematical and language models, computational linguistics in agents and ontology trees technology as shown in Fig. [1.3](#533412_1_En_1_Chapter.xhtml_Fig3).![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig3_HTML.png)

Fig. 1.3

Various discipline related to NLP

## 1.3 Linguistic Levels of Human Language

Linguistic levels (Hausser [2014](#533412_1_En_1_Chapter.xhtml_CR7)) are regarded as functional analysis of human-written and spoken languages. There are six levels in linguistics analysis (1) phonetics, (2) phonology, (3) morphology, (4) syntax, (5) semantics, and (6) pragmatics (discourse) classified in basic sound linguistic. The six-levels of linguistic are shown in Fig. [1.4](#533412_1_En_1_Chapter.xhtml_Fig4).![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig4_HTML.png)

Fig. 1.4

Linguistic levels of human languages

The basic linguistic structure of spoken language includes phonetics and phonology. Phonetics refers to the physical aspects of sound, the study of production and perception of sounds called *phones*. Phonetics governs the production of human speech often without preceding knowledge of spoken language, organizes sounds, and studies the phonemes of languages that can provide various meanings between words and phrases.

Direct language structure is related to morphological and syntactic levels. *Morphology* is the *form* and *word level* determined by grammar and syntax generally. It refers to the smallest form in linguistic analysis, consisting of sounds, to combine words with grammatical or lexical function.

*Lexicology* is the study of vocabulary from a word form to a derived-form. Syntax represents the primary level of clauses and sentences to organize meaning of different words order, i.e. addition and subtraction of spoken language, and deals with related sentence patterns and ambiguous analysis.

The advanced structure deals with actual language meaning at semantic and pragmatic levels. Semantic level is the domain of meaning that consists of morphology and syntax but is seen as a level that requires one’s own learning to assign correct meaning promptly with vocabulary, terminology form, grammar, sentence, and discourse perspective. Pragmatics is the use of language in definitive settings. The meaning of discourse does not have to be the same as abstract form in actual use. It is largely based on concept of speech acts and the contents of statement with intent and effect analysis of language performance.

## 1.4 Human Language Ambiguity

In many language models, cultural differences often produce identical utterance with more than single meaning in conversation. Ambiguity are the capabilities to understand sentence structures in many ways. There are (1) lexical, (2) syntactic, (3) semantic, and (4) pragmatics ambiguities in NLP.

*Lexical ambiguity* arises from words where a word meaning depends on contextual utterance. For instance, the word *green* is normally a noun for color. But it can be an adjective or even a verb in different situations.

*Syntactic ambiguity* arises from sentences that are parsed differently, e.g. *Jack watched Helen with a telescope*. It can describe either Jack watched Helen by using a telescope or Jack watched Helen holding a telescope.

*Semantic ambiguity* arises from word meaning that can be misinterpreted, or a sentence has ambiguous words or phrases, e.g. *The van hits the boar while it is moving*. It can describe either *the van hits the boar while the van is moving*, or *the van hits the boar while the boar is moving*. It has more than a simple syntactic meaning and required to work out the correct interpretation.

*Pragmatic ambiguity* arises from a statement that is not clearly defined when the context of a sentence provides multiple interpretations such as *I like that too*. It can describe *I like that too*, *other likes that too* but the description of *that* is uncertain.

NLP analyzes sentences ambiguity incessantly. If they can be identified earlier, it will be easier to define proper meanings.

## 1.5 A Brief History of NLP

There are several major NLP transformation stages in NLP history (Santilal [2020](#533412_1_En_1_Chapter.xhtml_CR15)).

### 1.5.1 First Stage: Machine Translation (Before 1960s)

The concept of NLP was introduced in seventeenth century by philosopher and mathematician Gottfried Wilhelm Leibniz (1646–1716) and polymath René Descartes (1596–1650). Their studies of the relationships between words and languages formed the basis for language translation engine development (Santilal [2020](#533412_1_En_1_Chapter.xhtml_CR15)).

The first patent for an invention related to machine translation was filed by inventor and engineer Georges Artsrouni in 1933, but formal study and research was rendered by Sir Alan Turing from his remarkable article *Computing Machinery and Intelligence* published in 1950 (Turing [1936](#533412_1_En_1_Chapter.xhtml_CR20), [1950](#533412_1_En_1_Chapter.xhtml_CR21)) and his famous *Turing test* officially used as an evaluation criterion for machine intelligence since NLP research and development were mainly focused on language translation at that time.

The first and second International Conference on Machine Translation held in 1952 and 1956 used basic rule-based and stochastic techniques. The 1954 Georgetown-IBM experiment engaged wholly automatic machine translation of more than 60 Russian sentences into English and was over optimistic that the whole machine translation problem can be solved within a few years. However, breakthrough on NLP was achieved by Emeritus Prof. Noam Chomsky on universal grammar for linguistics in 1957, but since the ALPAC report published in 1966 revealed deficient progress for AI and machine translation in the past 10 years signified the first winter of AI.

### 1.5.2 Second Stage: Early AI on NLP from 1960s to 1970s

NLP major development was focused on how it can be used in different areas such as knowledge engineering called agent ontology to shape meaning representations following AI grew popular over time. BASEBALL system (Green et al. [1961](#533412_1_En_1_Chapter.xhtml_CR6)) was a typical example of Q&A-based domain expert system of human and computer interaction developed in 1960s, but inputs were restrictive and language processing techniques remained in basic language processing.

In 1968, Prof. Marvin Minsky (1927–2016) developed a more powerful NLP system. This advanced system used an AI-based question-answering inference engine between humans and computers to provide knowledge-based interpretations of questions and answers. Further, Prof. William A. Woods proposed an augmented translation network (ATN) to represent natural language input in 1970\. During this period, many programmers started to transcribe codes in different AI languages to conceptualize natural language ontology knowledge of real-world structural information into human understanding mode status. Yet these expert systems were unable to meet expectation signified the second winter of AI.

### 1.5.3 Third Stage: Grammatical Logic on NLP (1970s–1980s)

Research turned to knowledge representation, programming logic, and reasoning in AI. This period was regarded as the grammatical logic phase of NLP in which powerful sentence processing techniques such as SRI’s core language engine and discourse representation theory, a new pragmatic representation and discourse interpretation with practical resources and tools such as parsers and Q&A chatbots. Although R&D was hampered by computational power but lexicon in 1980s aimed to expand NLP.

### 1.5.4 Fourth Stage: AI and Machine Learning (1980s–2000s)

The revolutionary success of Hopfield Network in the field of machine learning proposed by Prof. Emeritus John Hopfield activated a new era of NLP research using machine learning techniques as an alternative to complex rule-based and stochastic methods in the past decades.

Computational technology upgrades in computational power and memory complemented Chomsky’s theory of linguistics had enhanced language processing from machine learning methods of corpus linguistics. This development stage was also known as NLP lexical, and corpus referred to grammar emergence in lexicalization method in late 1980s, which signified the IBM DeepQA project led by Dr. David Ferrucci for their remarkable question-answering system developed in 2006.

### 1.5.5 Fifth Stage: AI, Big Data, and Deep Networks (2010s–Present)

NLP statistical technique and rule-based system R&D had evolved into cloud computing technology on mobile computing and big data in deep network analysis, e.g. recurrent neural networks using LSTM and related networks. Google, Amazon, Facebook contributed to agent technologies and deep neural networks development in 2010 to devise products such as auto-driving, Q&A chatbots, and storage development are under way.

## 1.6 NLP and AI

NLP can be regarded as automatic or semi-automatic processing of human language (Eisenstein [2019](#533412_1_En_1_Chapter.xhtml_CR4)). It requires extensive knowledge of linguistics and logical theory in theoretical mathematics, also known as *computational linguistics*. It is a multidisciplinary study of epistemology, philosophy, psychology, cognitive science, and agent ontology.

NLP is an area of AI which computer machines can analyze and interpret human speech for human–computer interaction (HCI) to generate structural knowledge for information retrieval operations, text and automatic text summarization, sentiment and speech recognition analysis, data mining, deep learning, and machine translation agent ontologies at different levels of Q&A chatbots (Fig. [1.5](#533412_1_En_1_Chapter.xhtml_Fig5)).![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig5_HTML.png)

Fig. 1.5

NLP and AI (Tuchong [2020b](#533412_1_En_1_Chapter.xhtml_CR19))

## 1.7 Main Components of NLP

NLP consists of (1) Natural Language Understanding (NLU), (2) Knowledge Acquisition and Inferencing (KAI), (3) Natural Language Generation (NLG) components as shown in Fig. [1.6](#533412_1_En_1_Chapter.xhtml_Fig6).![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig6_HTML.png)

Fig. 1.6

NLP main components

NLU is a technique and method devised to understand the meanings of human spoken languages by syntax, semantic, and pragmatic analyses.

KAI is a system to generate proper responses after spoken languages are fully recognized by NLU. It is an unresolved knowledge acquisition and inferencing problem in machine learning and AI by conventional rule-based system due to the intricacies of natural language and conversation, i.e. an *if-then-else* types of query-response used in expert systems, most KAI systems strive to regulate knowledge domain at a specific industry for resolution, i.e. customer service knowledge for insurance, medical, etc. Further, agent ontology has achieved favorable outcome.

NLG includes answer, response, and feedback generation in human–machine dialogue. It is a multi-facet machine translation process that converts responses into text and sentences to perform text-to-speech synthesis from target language and produce near human speech responses.

## 1.8 Natural Language Understanding (NLU)

Natural Language Understanding (NLU) is a process of recognizing and understanding spoken language in four stages (Allen [1994](#533412_1_En_1_Chapter.xhtml_CR1)): (1) speech recognition, (2) syntactic (syntax) analysis, (3) semantic analysis, and (4) pragmatic analysis as shown in Fig. [1.7](#533412_1_En_1_Chapter.xhtml_Fig7).![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig7_HTML.png)

Fig. 1.7

NLU systematic diagram

### 1.8.1 Speech Recognition

*Speech recognition* (Li et al. [2015](#533412_1_En_1_Chapter.xhtml_CR11)) is the first stage in NLU that performs phonetic, phonological, and morphological processing to analyze spoken language. The task involves breaking down the stems of spoken words called utterances, into distinct tokens representing paragraphs, sentences, and words in different parts. Current speech recognition models apply spectrogram analysis to extract distinct frequencies, e.g. the word *uncanny* can be split into two-word tokens *un* and *canny*. Different languages have different spectrogram analysis.

### 1.8.2 Syntax Analysis

*Syntax analysis* (Sportier et al. [2013](#533412_1_En_1_Chapter.xhtml_CR17)) is the second stage of NLU direct response speech recognition, analyzing the structural meaning of spoken sentences. This task has two purposes: (1) check syntax correctness of the sentence/utterance, (2) break down spoken sentences into syntactic structures to reflect syntactic relationship between words. For instance, the utterance *oranges to the boys* will be rejected by syntax parser because of syntactic errors.

### 1.8.3 Semantic Analysis

*Semantic analysis* (Goddard [1998](#533412_1_En_1_Chapter.xhtml_CR5)) is the third stage in NLU which corresponds to syntax analysis. This task is to extract the precise meaning of a sentence/utterance, or dictionary meanings defined by the text and reject meaningless, e.g. semantic analyzer rejects word phrase like *hot snowflakes* despite correct syntactic words meaning but incorrect semantic meaning.

### 1.8.4 Pragmatic Analysis

*Pragmatic analysis* (Ibileye [2018](#533412_1_En_1_Chapter.xhtml_CR9)) is the fourth stage in NLU and a challenging part in spoken language analysis involving high level or expert knowledge with common sense, e.g. *will you crack open* the *door? I’m getting hot*. This sentence/utterance requires extra knowledge in the second clause to understand *crack* is to break in semantic meaning, but it should be interpreted as to open in pragmatic meaning.

## 1.9 Potential Applications of NLP

After years of research and development from machine translation and rule-based systems to data mining and deep networks, NLP technology has a wide range of applications in everyday activities such as machine translation, information retrieval, sentiment analysis, information extraction, and question-answering chatbots as in Fig. [1.8](#533412_1_En_1_Chapter.xhtml_Fig8).![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig8_HTML.png)

Fig. 1.8

Potential NLP applications

### 1.9.1 Machine Translation (MT)

*Machine translation* (Scott [2018](#533412_1_En_1_Chapter.xhtml_CR16)) is the earliest application in NLP since 1950s. Although it is not difficult to translate one language to another yet there are two major challenges (1) naturalness (or fluency) means different languages have different styles and usages and (2) adequacy (or accuracy) means different languages may present independent ideas in different languages. Experienced human translators address this trade-off in creative ways such as statistical methods, or case-by-case rule-based systems in the past but since there have been many ambiguity scenarios in language translation, the goal of machine translation R&D nowadays strive several AI techniques applications for recurrent networks, or deep networks backbox systems to enhance machine learning capabilities.

### 1.9.2 Information Extraction (IE)

*Information extraction* (Hemdev [2011](#533412_1_En_1_Chapter.xhtml_CR8)) is an application task to extract key language information from texts or utterances automatically. It can be structural, semi-structural machine-readable documents or from users’ languages of NLP in most cases. Recent activities in complex formats such as audio, video and even interactive dialogue can be extracted from multiple medias. Hence, many commercial IE programs become domain-specific like medical science, law, or AI Tutor specified AI knowledge in our case. By doing so, it is easier to set up an ontology graph and ontology knowledgebase to contain all the retrieved information can be referenced to these domain knowledge graphs to extract useful knowledge.

### 1.9.3 Information Retrieval (IR)

*Information retrieval* (Peters et al. [2012](#533412_1_En_1_Chapter.xhtml_CR13)) is an application for organizing, retrieving, storing, and evaluating information from documents, source repositories, especially textual information, and multimedia such as video and audio knowledge bases. It helps users to locate relevant documents without answering any questions explicitly. The user must make a request for IR system to retrieve the relevant output and respond in document form.

### 1.9.4 Sentiment Analysis

*Sentiment analysis* (Liu [2012](#533412_1_En_1_Chapter.xhtml_CR12)) is a kind of data mining system in NLP to analyze user sentiment towards products, people, ideas from social media, forums, and online platforms. It is an important application for extracting data from messages, comments, and conversations published on these platforms; and assigning a labeled sentiment classification as in Fig. [1.9](#533412_1_En_1_Chapter.xhtml_Fig9) to understand natural language and utterances. Deep networks are ways to analyze large amounts of data. In Part II: NLP Implementation Workshop will explore how to implement sentiment analysis in detail using Python spaCy and Transformer technology.![](images/533412_1_En_1_Chapter/533412_1_En_1_Fig9_HTML.png)

Fig. 1.9

NLP on *sentiment analysis*

### 1.9.5 Question-Answering (Q&A) Chatbots

*Q&A systems* is the objective in NLP (Raj [2018](#533412_1_En_1_Chapter.xhtml_CR14)). A process flow is necessary to implement a Q&A chatbot. It includes voice recognition to convert into a list of tokens in sentences/utterances, syntactic grammatical analysis, semantic meaning analysis of whole sentences, and pragmatic analysis for embedded or complex meanings. When enquirer’s utterance meaning is generated, it is necessary to search from knowledge base for the most appropriate answer or response through inferencing either by rule-based system, statistical system, or deep network, e.g. Google BERT system. Once a response is available, reverse engineering is required to generate natural voice from verbal language called voice synthesis. Hence, Q&A system in NLP is an important technology that can apply to daily activities such as human–computer interaction in auto-driving, customer services support, and language skills improvement.

The final workshop will discuss how to integrate various Python NLP implementation tools including NLTK, spaCy, TensorFlow Keras, and Transformer Technology to implement a Q&A movies chatbot system.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_2](https://doi.org/10.1007/978-981-99-1999-4_2)

# 2. N-Gram Language Model

Raymond S. T. Lee^([1](#533412_1_En_2_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 2.1 Introduction

NLP entities like word-to-word tokenization using NTLK, spaCy technologies in Workshop 1 (Chap. [10](#533412_1_En_10_Chapter.xhtml)) analyzed words in insolation, but the relationship between words is important in NLP. This chapter will focus on word sequences, its modeling and analysis.

In many NLP applications, there are noises and disruptions effecting incorrect words pronunciation regularly in applications like speech recognition, text classification, text generation, machine translation, Q&A chatbots, Q&A conversation machines or agents being used in auto-driving.

Humans experience mental confusion about spelling errors as in Fig. [2.1](#533412_1_En_2_Chapter.xhtml_Fig1) often caused by pronunciations, typing speeds, and keystroke’s location. They can be corrected by looking up in a dictionary, a spell checker, and grammars usage.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig1_HTML.png)

Fig. 2.1

Common spelling errors

Applying *word prediction* in a word sequence can provide automatic spell-check corrections, its corresponding concept terminology can model words relationships, estimate occurrence frequency to generate new texts with classification, and apply in machine translation to correct errors.

Probability or word counting method can work on a large databank called *corpus* (Pustejovsky and Stubbs [2012](#533412_1_En_2_Chapter.xhtml_CR14)) which can be the collection of text documents, literatures, public speeches, conversations, and other online comments/opinions.

A text highlights spelling and grammatic errors in yellow and blue colors is shown in Fig. [2.2](#533412_1_En_2_Chapter.xhtml_Fig2). This method can calculate words probabilities occurrence frequency to provide substitution of higher frequency probability but cannot always present accurate options.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig2_HTML.png)

Fig. 2.2

Spelling and grammar checking tools

Figure [2.3](#533412_1_En_2_Chapter.xhtml_Fig3) illustrates a simple scenario of *next* *word prediction* in sample utterances *I like photography*, *I like science,* and *I love mathematics*. The probability of *I like* is *0.67 (2/3)* compared with *I love* is *0.33 (1/3)*, the probability of *like photography* and *like science* is similar at *0.5 (1/2)*. Assigning probability to scenarios, *I like photography* and *I like science* are both *0.67 × 0.5 = 0.335*, and *I love mathematics* is *0.33 × 1 = 0.33*.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig3_HTML.png)

Fig. 2.3

Next word prediction in simple utterances

When applying probability on language models, it must always note (1) domain specific verity of keywords togetherness and terminology knowledge varies according to domains, e.g. medical science, AI, etc., (2) syntactic knowledge attributes to syntax, lexical knowledge, and (3) common sense or world knowledge attributes to the collection of habitual behaviors from past experiences, and (4) languages usage significance in high-level NLP.

When applying probability on words prediction in an utterance, there are words often proposed by *rank* and *frequency* to provide a sequential optimum estimation.

For example:

*   [2.1] I notice three children standing on the ??? (ground, bench …)

*   [2.2] I just bought some oranges from the ??? (supermarket, shop …)

*   [2.3] She stopped the car and then opened the ??? (door, window, …)

The structure of [2.3] is perplexed because word counting method with a sizeable knowledge domain is adequate but *common sense*, *world knowledge,* or specific *domain knowledge* are among the sources. It involves scenario syntactic knowledge that attributes to do something with superior level at scene such as descriptive knowledge to help the guesswork. Although it is plain and mundane to study preceding and words tracking but it is one the most useful techniques on words prediction. Let us begin with some simple word counting methods in NLP, the *N-gram* *language model*.

## 2.2 N-Gram Language Model

It was learnt that the motivations on words prediction can apply to voice recognition, text generation, and Q&A chatbot. *N-gram* *language model*, also called *N-gram model* or *N-gram* (Sidorov [2019](#533412_1_En_2_Chapter.xhtml_CR18); Liu et al. [2020](#533412_1_En_2_Chapter.xhtml_CR13)) is a fundamental method to formalize words prediction using probability calculation. N-gram is statistical model that consists of word sequence in *N*-number, commonly used N-grams include:

*   *Unigram* refers to a single word, i.e. *N* = 1\. It is seldomly used in practice because it contains only one word in N-gram. However, it is important to serve as the base for higher order N-gram probability normalization.

*   *Bigram* refers to a collection of two words, i.e. *N* = 2\. For example: *I have, I do, he thinks, she knows, etc*. It is used in many applications because its occurrence frequency is high and easy to count.

*   *Trigram* refers to a collection of three words, i.e. *N* = 3\. For example: *I noticed that, noticed three children, children standing on, standing on the*. It is useful because it contains more meanings and not lengthy. Given a count knowledge of first three words can easily guess the next word in a sequence. However, its occurrence frequency is low in a moderate corpus.

*   *Quadrigram* refers to a collection of four words, i.e. *N* = 4\. For example: *I noticed that three, noticed that three children, three children standing on*. It is useful with literatures or large corpus like Brown Corpus because of their extensive words’ combinations.

A sizeable N-gram can present more central knowledge but can pose a problem. If is too large, it means that probability and occurrence of word sequence is infrequent and even 0 in terms of probability counts.

Corpus volume and other factors also affect performance. N-gram model training is based on an extensive *knowledge base (KB)* or *databank* from specific domains such as public speeches, literatures, topic articles like news, finance, medical, science, or chat messages from social media platforms. Hence, a moderate N-gram is the balance by *frequency* and *proportions*.

The knowledge of counts acquired by a N-gram can assess to conditional probability of candidate words as the next word in a sequence, e.g. *It is not difficult. It is* a bigram which means to count the occurrence of *is* given that *it* has already mentioned from a large corpus, or the conditional probability of *it is* given that *it* has already mentioned or can apply it one by one to calculate the conditional probability of an entire words sequence. It is like words and sentences formation of day-to-day conversations which is a psychological interpretation in logical thinking. N-gram progresses in this orderly fashion.

It serves to rank the likelihood of a sequence consisting of various alternative hypotheses in a sentence/utterance for application like automatic speech recognition (ASR), e.g*. [2.4] The cinema staff told me that popcorn/amelcorn sales have doubled.* It is understood that it refers to *popcorn* and not *amelcorn* because the concept of *popcorn* is always attributed to conversations about cinema. Since the occurrence of *popcorn* in a sentence/utterance has a higher rank than *amelcorn*, it is natural to select *popcorn* as the best answer.

Another purpose is to assess the likelihood of a sentence/utterance for text generation or machine translation, e.g. *[2.5] The doctor recommended a cat scan to the patient*. It may be difficult to understand what a *cat scan* is or how can a scan be related to a *cat* without any domain knowledge. Since the occurrence of doctor is attributed to medical domains, it is natural to search articles, literatures, websites about medical knowledge to learn that *CAT scan* refers to a *computerized axial tomography scanner* as in Fig. [2.4](#533412_1_En_2_Chapter.xhtml_Fig4) instead of *a cat*. This type of words prediction is often domain specific associated with the preceding word as guidance to select an appropriate expression.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig4_HTML.jpg)

Fig. 2.4

Computerized axial tomography scanner (aka. *CAT scan*) (Tuchong [2022](#533412_1_En_2_Chapter.xhtml_CR20))

### 2.2.1 Basic NLP Terminology

Here is a list of common terminologies in NLP (Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12); Eisenstein [2019](#533412_1_En_2_Chapter.xhtml_CR7)):

*   *Sentence* is a unit of written language. It is a basic entity in a conversation or utterance.

*   *Utterance* is a unit of spoken language. Different from the concept of *sentence*, *utterance* is usually domain and culture specific which means it varies according to countries and even within country.

*   *Word Form* is an inflected form occurs in a corpus. It is another basic entity in a corpus.

*   *Types/Word Types* are distinct words in a corpus.

*   *Tokens* are generic entities or objects of a passage. It is different from word form as tokens can be meaningful words or symbols, punctuations, simple and distinct character(s).

*   *Stem* is a root form of words. *Stemming* is the process of reducing inflected, or derived words from their word stem.

*   *Lemma* is an abstract form shared by word forms in the same stem, part of speech, and word sense. *Lemmatization* is the process of grouping together the inflected forms of a word so that they can be analyzed as a single item which can be identified by the word’s lemma or dictionary form.

An example to demonstrate meaning representations between *lemma* and *stem* is shown in Fig. [2.5](#533412_1_En_2_Chapter.xhtml_Fig5). *Lemmatization* is the abstract form to generate a concept. It indicated that *stem* or *root word* can be a meaningful word, or meaningless, or a symbol such as *inform* or *comput* to formulate meaningful words such as *information*, *informative*, *computer,* or *computers*.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig5_HTML.png)

Fig. 2.5

Stemming vs. lemmatization

There are several corpora frequently used in NLP applications.

*Google* ([2022](#533412_1_En_2_Chapter.xhtml_CR10)) is the largest corpus as it contains words and texts from its search engine and the internet. It has over trillion English tokens with over million meaningful wordform types sufficient to generate sentences/utterances for daily use.

*Brown Corpus* (2022) is an important and well-known corpus because it is the first well-organized corpus in human history founded by Brown University from 1961 with continuous updates. At present, it has over 583 million tokens, 293,181 wordform types and words in foreign languages. It is one of the most comprehensive corpora for daily use, and a KB used in many N-grams, related NLP models and applications.

Further, there are many domain specific corpora such as *Wall Street Journal* is one of earliest corpora to discover knowledge from financial news, *Associated Press* focus on news and world events, *Hansard* is a prominent *Corpus of British Parliament speeches*, *Boston University Radio News* *corpus*, *NLTK Corpora Library* and others etc. (Bird et al. [2009](#533412_1_En_2_Chapter.xhtml_CR2); Eisenstein [2019](#533412_1_En_2_Chapter.xhtml_CR7); Pustejovsky and Stubbs [2012](#533412_1_En_2_Chapter.xhtml_CR14)).

Let us return to words prediction. A *language model* is a traditional word counting model to count and calculate conditional probability to predict the probability based on a word sequence, e.g. when applying to utterance *it is difficult to… that* with a sizeable corpus like *Brown Corpus*, the traditional word counting method may suggest either *say/tell/guess* based on occurrence frequency. This traditional language model terminology is applied to predictions and forecasts at advanced computer systems and research in specialized deep networks and models in AI. Although there has been a technology shift, statistical model is always the fundamental model in many cases (Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12); Eisenstein [2019](#533412_1_En_2_Chapter.xhtml_CR7)).

### 2.2.2 Language Modeling and Chain Rule

Conditional probability calculation is to study the definition of conditional probabilities and look for counts, given by![$$ P\left(A|B\right)=\frac{P\left(A\cap B\right)}{P(B)} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ1.png)(2.1)For example, to evaluate conditional probability: *The garden is so beautiful that* given by the word sequence “*The garden is so beautiful”* will be![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{that}|\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)&amp; =\frac{P\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\ \mathrm{that}\right)}{P\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)}\\ {}&amp; =\frac{\mathrm{Count}\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\ \mathrm{that}\right)}{\mathrm{Count}\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)}\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ2.png)(2.2)

Although the calculation is straightforward but if the corpus or text collection is moderate, this conditional probability (counts) will probably be zero.

Chain rules of probability is useful as an independent assumption to rectify this problem.

By rewriting the conditional probability equation ([2.1](#533412_1_En_2_Chapter.xhtml_Equ1)), it will be![$$ P\left(A\cap B\right)=P\left(A|B\right)P(B) $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ3.png)(2.3)For a sequence of events, *A*, *B*, *C* and *D*, the Chain Rule formulation will become![$$ P\left(A,B,C,D\right)=P(A)P\left(B|A\right)P\left(C|A,B\right)P\left(D|,A|,B|,C\right) $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ4.png)(2.4)In general:![$$ P\left({x}_1,{x}_2,{x}_3,\dots {x}_n\right)=P\left({x}_1\right)P\left({x}_2|{x}_1\right)P\left({x}_3|{x}_1,{x}_2\right)\dots P\left({x}_n|{x}_1\dots {x}_{n-1}\right) $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ5.png)(2.5)If word sequence from position 1 to *n* as ![$$ {w}_1^n $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_IEq1.png)  is defined, the Chain Rule applied to word sequence will become![$$ {\displaystyle \begin{array}{ll}P\left({w}_1^n\right)&amp; =P\left({w}_1\right)P\left({w}_2|{w}_1\right)P\left({w}_3|{w}_1^2\right)\dots P\left({w}_n|{w}_1^{n-1}\right)\\ {}&amp; =\prod \limits_{k=1}^nP\left({w}_k|{w}_1^{k-1}\right)\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ6.png)(2.6)So, the conditional probability for previous example will be![$$ {\displaystyle \begin{array}{l}P\left(\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\ \mathrm{that}\right)=P\left(\mathrm{the}\right)\ast P{\left(\mathrm{garden}|\mathrm{the}\right)}^{\ast}\\ {}\kern1.6em P\left(\mathrm{is}|\mathrm{the}\ \mathrm{garden}\right)\ast P\left(\mathrm{so}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\right)\ast P{\left(\mathrm{beautiful}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\right)}^{\ast}\\ {}\kern1.6em P\left(\mathrm{that}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\;\mathrm{so}\;\mathrm{beautiful}\right)\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ7.png)(2.7)

Note: Normally, <s> and </s> are used to denote the start and end of sentence/utterance for better formulation.

This method seems fair and easy to understand but poses two major problems. First, it is unlikely to gather the right statistics for prefixes which means that not knowing the starting point of the sentence. Second, the calculation for word sequence probability is mundane. If it is a long sentence, conditional probability at the end of this equation is complex to calculate.

Let us explore how genius *Markov Chain* is applied to solve this problem.

## 2.3 Markov Chain in N-Gram Model

Prof. Andrey Andrevevich Markov (1856–1922) is a renowned Russian mathematician and academician who made significant contribution to science studying the theory of probability. His primary contribution called *Markov chains* or *Markov process* had applied to biology, chemistry, computer science, and statistics (Ching et al. [2013](#533412_1_En_2_Chapter.xhtml_CR4)). *Markov chains theory* can be applied to speech recognitions, N-gram language model, internet ranking, information, and queueing theories (Eisenstein [2019](#533412_1_En_2_Chapter.xhtml_CR7)). There is a single dimension domain Markov chain modeling called *Hidden* *Markov Chain* in handwritten characters and human voice recognitions. This model has an important concept called *Markov Assumption* which assumes the entire prefix history is not necessary, in other words, an event does not depend on its whole history; it is only a fixed length nearby history is the essence of *Markov chain theory*.

*Markov chain* is a stochastic process to describe a sequence of possible events which the probability of each event depends only on the state attained in previous event. There are many kinds of *Markov chain* conventions. An important convention called *descriptive Markov chain* is shown in Fig. [2.6](#533412_1_En_2_Chapter.xhtml_Fig6). It revealed that an event of Markov chain can be a list of relationship of every single event. Another concept is that the previous state is important but not all previous sequences. Hence, this model can apply in thermodynamics, statistical mechanics, physics, chemistry, economy, finance, information theory, and NLP. A complete *Markov Chain* *event* is like a conversation in a sentence/utterance, each word is equivalent to an object in *Markov chain*. Although the whole chain of conditional probability can be calculated but the last event is the most important one.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig6_HTML.png)

Fig. 2.6

Markov chain model

By applying *Markov chain model*, the conditional probability for N-gram probability of a word sequence ![$$ {w}_1^n $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_IEq2.png)  will be approximated by (assuming a prefix of *N* words)![$$ P\left({w}_n|{w}_1^{n-1}\right)\approx P\left({w}_n|{w}_{n-N+1}^{n-1}\right) $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ8.png)(2.8)In general:![$$ P\left({w}_1^n\right)\approx \prod \limits_{k=1}^nP\left({w}_k|{w}_{k-1}\right) $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ9.png)(2.9)

In other words, the original complex conditional probability of a word sequence stated in Eq. ([2.6](#533412_1_En_2_Chapter.xhtml_Equ6)) can be easily evaluated by a sequence of bigram probability calculations.

Let us look at an N-gram example *The big white cat.* Unigram probability is *P*(cat). Bigram probability is the *P*(cat | white). Trigram probability is *P*(cat | big white) *= P*(white | big) ** P*(cat *|* white) and quadrigram probability is *P*(cat | the big white) *= P*(big | the) ** P*(white | big) ** P*(cat | white). All can be easily evaluated by simple sequence of bigram probability multiplications applying Eq. ([2.9](#533412_1_En_2_Chapter.xhtml_Equ9)).

However, it is cautious to note that the probability of a word formulation given fixed prefixes may not always appropriate in many cases. They may be verifiable events in real-time speeches as words uttered are often correlated to the previous but in cases with pragmatic or embedded meanings at both right and left contexts, there is no priori reason adhered to left contexts.

## 2.4 Live Example: The Adventures of Sherlock Holmes

N-gram probability calculation usually comes from a training *corpus* or *knowledge base (KB)* in two extremes. One is an overly narrow corpus and the other one is an overly general corpus. An overly narrow corpus is a restricted, specific corpus, can be domain specific on a particular knowledge with significant counts to be found during conditional probability counting. An overly general corpus cannot reflect a specific domain but counting can always be found. Hence, a balance between the two dimensions is required. Another consideration is a separate text corpus applied to evaluate in standard metrics called *held-out* test set, or *development* test set. Further, cross validations and results tested for statistical significance are also required.

Let us begin with a corpus came from *Project Gutenberg* website (Gutenberg [2022](#533412_1_En_2_Chapter.xhtml_CR11)) on *The Adventures of* *Sherlock Holmes* (Doyle [2019](#533412_1_En_2_Chapter.xhtml_CR5)), a famous literature by writer and physician Sir Arthur Canon Doyle (1859–1930). Gutenberg is a website consisting of primarily copyrights clearance, free access, and download western cultural tradition literatures available to public. This literature has 12 outstanding detective stories of *Sherlock Holmes* ranging from *A scandal in Bohemia* to *The Adventure of the Copper Beeches* with other statistics below. It is a domain specific corpus with comprehensive detective knowledge to form a meaningful KB and perform N-gram modeling in NLP.

*   No. of pages:424

*   No. of characters (exclude spaces):470,119

*   No. of words:110,087

*   No. of tokens:113,749

*   No. of sentences:6830

*   No. of word types (*V*):9886

N-gram modeling in this example is to analyze an influential quote of Sherlock Holmes: *I have no doubt that I …*. This quote does not occur often in other literatures but because it is a detective story, the character has unique aptitude for deducing hypotheses and notions to solve cases. Applying *Markov chain model* can avoid mundane conditional probability, the N-gram probability is given by![$$ {\displaystyle \begin{array}{l}P\left(\mathrm{I}\;\mathrm{have}\;\mathrm{no}\;\mathrm{doubt}\ \mathrm{that}\;\mathrm{I}\right)=P\left(\mathrm{I}|\mathrm{s}\right)\ast P\left(\mathrm{have}|\mathrm{I}\right)\ast P{\left(\mathrm{no}|\mathrm{hav}e\right)}^{\ast}\\ {}\kern2.5em P\left(\mathrm{doubt}|\mathrm{no}\right)\ast P\left(\mathrm{that}|\mathrm{doubt}\right)\ast P\left(\mathrm{I}|\mathrm{that}\right)\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ10.png)(2.10)Unigram checking on word counting for *I have no doubt* is necessary as basis to calculate the conditional probability for all bigrams as shown in Fig. [2.7](#533412_1_En_2_Chapter.xhtml_Fig7). So, given the unigram count of *I* is 2755, the bigram probability of *I have* applying Markov chain method will be 288/2755, which is 0.105 as shown in Fig. [2.8](#533412_1_En_2_Chapter.xhtml_Fig8). It is a list of all related bigram counts and probabilities for a given bigram such as *I have, I had, I am, I was, I knew, I hear, I don’t* up to *I should* which are common words found in many literatures. The probability also showed *I have* is the most frequent with 0.105 which means that *I have no doubt that* is quoted by the character regularly. The occurrence of *I think* is high and general phrases such as *I have*, *I had*.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig7_HTML.png)

Fig. 2.7

Unigram counts for words “*I have no doubt that”* from The Adventures of Sherlock Holmes

![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig8_HTML.png)

Fig. 2.8

Bigram grammar fragment from The Adventures of Sherlock Holmes

A bigram grammar fragments related to *I have no doubt that …* is shown in Fig. [2.9](#533412_1_En_2_Chapter.xhtml_Fig9) for the counting and probability occurrence frequency beginning with *<s>I , <s>I’d, <s>The, <s>It, I have, I had, I can, have no, have to, have been* to compare with several versions or combinations related to, *I have no doubt that* means to compare occurrence frequency of *I have* with *I had* or *I can,* which is similar to compare occurrence of *no doubt, no sign,* and *no harm* or *that I, that he, that she, that it*. It is noted that the occurrence of *I have no doubt that* is high and distinct in this literature.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig9_HTML.png)

Fig. 2.9

Bigram grammar fragment related to utterance *“I have no doubt that I”* from The Adventures of Sherlock Holmes

Counting all conditional bigram probabilities based on unigram count in Fig. [2.7](#533412_1_En_2_Chapter.xhtml_Fig7) showed *I have no doubt that* for *I* is at 0.138 which is very high, but it is interested to note that *no doubt* is even higher at 0.167 but again since it is a detective story with a restricted domain, *doubt that* is very high at 0.202 because the character always involves guesswork and frequent grammar usage. Further, the probability of bigram *that I* is much higher than other combination like *that he, that she,* and *that it*. The occurrence frequency in other literatures is much lower but because the character is a self-assured and intelligent expert, so he said *that I* is more often than *that he* or *that she.* That is the significance of a domain specific KB/corpus to check for N-gram probability.

So, let us look at some N-gram probabilities calculation, e.g. the probability of *P*(I have no doubt that I) given by Eq. ([2.10](#533412_1_En_2_Chapter.xhtml_Equ10)) :![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{I}\;\mathrm{have}\;\mathrm{no}\;\mathrm{doubt}\ \mathrm{that}\;\mathrm{I}\right)&amp; =0.138\times 0.105\times 0.040\times 0.167\times 0.202\times 0.129\\ {}&amp; =0.000002526\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equa.png)It is compared with *P*(I have no doubt that he):![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{I}\;\mathrm{have}\;\mathrm{no}\;\mathrm{doubt}\ \mathrm{that}\;\mathrm{he}\right)&amp; =0.138\times 0.105\times 0.040\times 0.167\times 0.202\times 0.079\\ {}&amp; =0.000001540\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equb.png)

This example test results led to several observations. It is noted that all these probabilities are limited in general. Conditional probability is limited in a long sentence and required for *Markov chain*. If applying traditional method on conditional probability with complex calculation, most of the time the probability is diminished. Further, the probability seems to capture both *syntactic facts* and *world knowledge*. Although *that I* or *that he* are often used in English grammar, the probability in this literature *that I* is more frequent. Hence, it is related to both *syntactic usage*, *common sense*, and *specific domain knowledge*. It depends on KB domains leading to diverse probability calculation results.

It is also noted that most of the conditional probabilities are limited because the multiplication of all probability calculation in a long sentence becomes diminished, so it is important to apply Markov chain and convert complex conditional probabilities into bigram probabilities. Although the occurrence of bigram is infrequent but still exists. Nevertheless, if it is not sizeable KB or corpus, most of the bigrams will be 0\. Hence, the selection for corpus KB or corpus is important. An effective N-gram is related to word counting, conditional probabilities calculation, and normalization.

Another observation is that it showed all these conditional probabilities are limited and underflows as mentioned. A method is to convert them into *natural log*. By applying *natural log* will become additions to calculate conditional probability with *Markov chain* operation.

*Maximum Likelihood Estimates* *(MLE)* is another principal method to calculate N-gram model. They are parameters of a model M from a training set T. It is the estimate that maximizes the likelihood of training set T given the model M. Suppose the word *language,* for example, occurred 380 times in a corpus with a million words, e.g. Brown corpus, the probability of a random word from other text forms with the same distribution will be *language*, which it will be 380/1,000,000 = 0.00038\. This may be a poor estimate for other corpora but this type of calculation is domain specific as mentioned meaning that the calculation varies according to different corpora.

Let us return to *The Adventures of* *Sherlock Holmes**’* famous quote *I have no doubt that* example*.* This time the counting and probability calculation of these words are tabulated as shown in Figs. [2.10](#533412_1_En_2_Chapter.xhtml_Fig10) and [2.11](#533412_1_En_2_Chapter.xhtml_Fig11), respectively. It showed that *I have* has the most occurrence frequency with 288, *that I* is the next with 228 occurrences, *no doubt* with surprising high 46 occurrences, *doubt that* is 17 followed by *that no* and *so on*. Another discovery is that most of the other combinations is 0\. It is intuitive because they are not grammatically or syntactically possible, e.g. *no I* or *I, I* and many are infrequent in English usage.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig10_HTML.png)

Fig. 2.10

Bigram counts for “*I have no doubt that I”* in The Adventures of Sherlock Holmes

![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig11_HTML.png)

Fig. 2.11

Bigram probability (normalized) for “*I have no doubt that I* ” in *The Adventures of* *Sherlock Holmes*

Bigram normalization is achieved by the division of each bigram counts by appropriate unigram counts for *w*[*n* − 1]. Here is the bigram normalization result for *I have no doubt that,* e.g. computing bigram probability of *no doubt* is the counting of *no doubt* which is *46* as shown in Fig. [2.10](#533412_1_En_2_Chapter.xhtml_Fig10) against the counting of *no* which is *276* as in Fig. [2.7](#533412_1_En_2_Chapter.xhtml_Fig7) which becomes *46/276 = 0.167*. In fact, such bigram probability *P*(no doubt) is much higher than *P*(I have) *= 0.105*, which is infrequent in other corpora because not many corpora have frequency of *no doubt* as compared with *I have* as *I have* is common in English usage. Since it is a detective literature and the character is an expert at his field, it is unsurprised to identify the occurrence frequency of *no doubt* is very high.

The overall bigram probability (normalized) findings are *I have* is *0.105*, *no doubt* is *0.167* the highest, *that I* is *0.129* as shown in Fig. [2.11](#533412_1_En_2_Chapter.xhtml_Fig11). This is special because the occurrence frequency of *I* is not high as compared with *I have. doubt that* is *0.202* which is very high, and others are mostly *0*. These findings showed that, first, all conditional probabilities are limited because of N-gram calculation characteristics comes from an extensive corpus. But it does not mean that there is no comparison. It can be compared if they are not *0*. Second, 0s are meaningful as most of these words’ combinations are neither syntactically nor grammatically incorrect. Third, these conditional probabilities and MLE are domain specific, which may not be the same in other situations.

## 2.5 Shannon’s Method in N-Gram Model

*Shannon’s method* (Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)) is another important topic in N-gram model. Prof. Claude Shannon (1916–2001) is a renowned American mathematician, electrical engineer, cryptographer, also known as the father of information theory and a major founder of contemporary cryptography. He wrote his famous thesis at age 21, a master’s degree student at MIT demonstrating Boolean algebra electrical applications to construct any logical numerical relationship with meaning. One of his most influential papers, *A mathematical theory of communications* (Shannon [1948](#533412_1_En_2_Chapter.xhtml_CR17)) published in 1948 had defined a mathematical notion by which information could be quantified and delivered reliably over imperfect communication channels like phone lines or wireless connections nowadays. His groundbreaking innovation had provided the tools for network communications and internet technologies. This method showed that assigning probabilities to sentences are well but less informative for language generation in NLP. However, it has a more interesting task to turn it around by applying N-gram and its probabilities to generate random sentences like human sentences by which the model is derived.

There are four steps of Shannon’s Method for *language generation* as shown in Fig. [2.12](#533412_1_En_2_Chapter.xhtml_Fig12):![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig12_HTML.png)

Fig. 2.12

Algorithm of Shannon’s method for language generation

An example of four N-gram texts generation methods from *The Complete Works of Shakespeare* by William Shakespeare (1564–1616) (Shakespeare [2021](#533412_1_En_2_Chapter.xhtml_CR16)) applying Shannon’s Method is shown in Fig. [2.13](#533412_1_En_2_Chapter.xhtml_Fig13).![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig13_HTML.png)

Fig. 2.13

Sentence generation using Shannon method from “The Complete Works of Shakespeare”

In summary:

*   *Unigram* results showed that the four random sentences are almost meaningless because it used a single word to calculate probability that is mostly without relations.

*   *Bigram* results showed that the four random sentences have little meanings because it used two words to calculate. It reflected its high occurrence probability frequency but not grammatically correct.

*   *Trigram* results showed that words relations are coherent because it used three words to calculate. It reflected the conditional probability ranking had improved grammar and meanings like human language.

*   *Quadrigram* results showed that the language of sentences is almost perfect per original sentences since it used four words co-relation to calculate, but its high occurrence conditional probability frequency are the words encountered with low-ranking options due to copious information to search. It may not be beneficial to text generation.

Although quadrigrams can provide realistic language, sentence/utterance but lack freedoms to generate new sentences. Hence, trigram is often a suitable option for language generation. Again, if corpus is not sizeable enough to accommodate tokens and words volume like this literature, trigram will be unable to provide the frequent words for N-gram may need to switch using bigram in this case. Hence, quadrigram is unsuitable for text generation because it will be too close to the original words or sentences.

Corpus used in this example is also domain specific from *The Complete Works of Shakespeare*. It consists of 884,647 tokens and 29,066 distinct words that are approximately 10 times more as compared with *The Adventures of* *Sherlock Holmes**.* It has approximately 300,000 bigram types out of all these tokens and the number of bigram combinations will be 844 million possible bigrams. In other words, less than 1% is used and other 99.96% of possible bigrams are never used. It makes sense because most of these random bigram generations are grammatic, syntactic, or even pragmatic meaningless, but pose a problem in N-gram calculations for text generation.

For illustration purposes on how domain knowledge affects N-gram generation, Fig. [2.14](#533412_1_En_2_Chapter.xhtml_Fig14) shows some sample sentences generated by Wall Street Journal (WSJ) articles as the corpus (Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)). It showed that trigram has the best performance in terms of sentence structure and meaningfulness on text generation.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig14_HTML.png)

Fig. 2.14

Sample sentence generation using Shannon method with Wall Street Journal articles

## 2.6 Language Model Evaluation and Smoothing Techniques

*Language Model Evaluation* *(LME)* (Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)) is a standard method to train parameters on a training set and to review model performance with new data constantly. That is often occurred in real world to learn how the models perform called *training data (training set)* on language model and see whether it works with unseen information called *test data (test set)*. A *test set* is a dataset completely different than the training set model but is drawn from the same source which is a specific domain. Then apply an evaluation metric, e.g. *perplexity* to determine language model effectiveness.

*Unknown words* are words unseen prior looking at test data regardless of how much training data is available. It can be managed by an open vocabulary task with steps below:

1.  1.

    Create an unknown word token <UNK>

2.  2.Train <UNK> probabilities

    1.  (a)

        Create a fix lexicon L, of size V from a dictionary or a subset of terms from the training set

    2.  (b)

        A subnet of terms from the training set

    3.  (c)

        At text normalization phase, any training word not in L changed o <UNK>

    4.  (d)

        Now can count that like a normal word

3.  3.Test

    1.  (a)

        Use <UNK> counts for any word not in training.

### 2.6.1 Perplexity

*Perplexity* *(PP)* is the probability of test set assigned by the language model, normalized by the number of words as given by![$$ \mathrm{PP}(W)=\sqrt[N]{\frac{1}{P\left({w}_1{w}_2\dots {w}_N\right)}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ11.png)(2.11)

By applying Chain rule, it will become

![$$ \mathrm{PP}(W)=\sqrt[N]{\prod \limits_{k=1}^N\frac{1}{P\left({w}_k|{w}_1{w}_2\dots {w}_{k-1}\right)}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ12.png)(2.12)

For bigrams, it will be given by

![$$ \mathrm{PP}(W)=\sqrt[N]{\prod \limits_{k=1}^N\frac{1}{P\left({w}_k|{w}_{k-1}\right)}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ13.png)(2.13)

In general, minimizing perplexity is the same as maximizing probability for model performance, which means the best language model is the one that can best predict an unseen test set with minimized perplexity rate.

An example of perplexity values for WSJ is shown in Fig. [2.15](#533412_1_En_2_Chapter.xhtml_Fig15) indicating that trigram with minimized perplexity has performed better than bigram and unigram supported this principle for text generation (Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)).![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig15_HTML.png)

Fig. 2.15

Perplexity values for WSJ from unigram to trigram

### 2.6.2 Extrinsic Evaluation Scheme

An *extrinsic evaluation* is a popular method for N-gram evaluation, its theory is straightforward as follows:

1.  1.

    Put model A into an application, e.g. a speech recognizer or even a QA chatbot;

2.  2.

    Evaluate application performance with model A;

3.  3.

    Put model B into the application and evaluate;

4.  4.

    Compare two models’ application performance.

The good thing about extrinsic evaluation is that it can perform exact testing at two models which is fair and objective, but it is time-consuming for system testing and implementations, i.e. take days to perform experiments if is a sophisticated system. So, a temporary solution is to use *intrinsic evaluation* with an approximation called perplexity to evaluate N-gram. It is easier to implement if the same system is used but perplexity is a poor approximation unless the test data looks identical to the training data. Hence, it is generally useful in pilot experiments.

### 2.6.3 Zero Counts Problems

Next step is to manage *zero counts problems*. Let us return to *The Adventures of* *Sherlock Holmes* example, this literature had produced 109,139 bigram types over 100 million of possible bigrams as recalled, so there is approximately 99.89% of possible bigrams never seen that have zero entries in the bigram table. In other words, most of these 0s conditional probability are bigrams that required to manage especially in different NLP applications like text generation and speech recognition.

There is a brief synopsis in such zero-count dilemma. Some of these 0s are truly zeros which means that cannot or should not occur because it will not make grammatical or syntactic sense, however, some are only rare events which means they occurred infrequently, i.e. with an extensive training corpus.

Further, *Zipf’s law* (Saichev et al. [2010](#533412_1_En_2_Chapter.xhtml_CR15)) stated that, a long tail phenomenon is rare events occurred in a very high frequency, and large events numbers occurred in a low frequency constantly. These are two extremes which means some popular words always occurred in a high frequency, and most are bigrams in low frequency. Hence, it is clear to collect statistics on high frequency events and may have to wait for a long time until a rare event occurs, e.g. a bigram to take a count on this low occurrence frequency event. In other words, high occurrence frequency events always dominate the whole corpus. This phenomenon is essential because it always occurs in website statistics or website counting. These high frequency websites and N-grams are usually the top 100 and others with limited visit counts and occurrence, so the estimate results are sparse as there are neither counts nor rare events that required to estimate the likelihood of unseen or 0 count N-grams.

### 2.6.4 Smoothing Techniques

Every N-gram training matrix is sparse even with large corpora because of *Zipf’s law* phenomenon. The solution is to use likelihood estimation for figures on unseen N-grams or *0 count* N-grams to judge the rest of corpus accommodated with these phantom/shadow N-grams. It will affect the rest of corpus.

Let us assume that an N-gram is used, all the words are known and seen beforehand. When assigning a probability to a sequence where one of these components is 0, the initial process is to search for a low N-gram order and *backoff* from a bigram to unigram and replace 0 with something else, or a value with several methods to resolve zero count problems based on this concept; these collective methods are called *smoothing techniques*.

This section explores four commonly used *smoothing techniques*: (1) *Laplace (Add-one) Smoothing*, (2) *Add-k Smoothing*, (3) *Backoff and Interpolation Smoothing,* and (4) *Good Turing Smoothing* (Chen and Goodman [1999](#533412_1_En_2_Chapter.xhtml_CR3); Eisenstein [2019](#533412_1_En_2_Chapter.xhtml_CR7); Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)).

### 2.6.5 Laplace (Add-One) Smoothing

*Laplace (Add-one) Smoothing* (Chen and Goodman [1999](#533412_1_En_2_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)) logic is to consider all zero counts are rare events and add 1 into them. These rare events are neither occurred nor sampled during corpus training.

For unigram:

1.  1.

    Add 1 to every single word (type) count.

2.  2.

    Normalize *N token/(N (tokens) + V (types)).*

3.  3.

    Smooth count ![$$ {c}_i^{\ast } $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_IEq3.png)  (adjusted for additions to *N*) given by

![$$ {c}_i^{\ast }=\left({c}_i+1\right)\frac{N}{N+V} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ14.png)(2.14)

1.  4.

    Normalize *N* to obtain a new unigram probability *p*^∗given by

![$$ {p}^{\ast }=\frac{ci+1}{N+V} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ15.png)(2.15)For bigram:

1.  1.

    Add 1 into every bigram *c*(*w*[*n* − 1]*w*[*n*]) + 1.

2.  2.

    Increase unigram count by vocabulary size *c*(*w*[*n* − 1]) + *V*.

Figure [2.16](#533412_1_En_2_Chapter.xhtml_Fig16) showed a bigram count with and without Laplace Method for previous example *I have no doubt that I* from *The Adventures of* *Sherlock Holmes*. It indicated that all 0s become 1 so that *no I* becomes 1, others like *I have* will come from 288 to 289, the calculation is simple but effective.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig16_HTML.png)

Fig. 2.16

Bigram counts with and without Laplace method

For bigram probability calculation is given by![$$ P\left({w}_n|{w}_{n-1}\right)=\frac{C\left({w}_{n-1}{w}_n\right)}{C\Big({w}_{n-1\Big)}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ16.png)(2.16)So, the bigram probability with *Laplace method* will be given by![$$ {P}_{\mathrm{Lap}}\left({w}_n|{w}_{n-1}\right)=\frac{C\left({w}_{n-1}{w}_n\right)+1}{\sum_w\left(C\left({w}_{n-1}w\right)+1\right)}=\frac{C\left({w}_{n-1}{w}_n\right)+1}{C\left({w}_{n-1}\right)+V} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ17.png)(2.17)Figure [2.17](#533412_1_En_2_Chapter.xhtml_Fig17) shows the bigram probabilities with and without *Laplace Method* for previous example *I have no doubt that I* from *The Adventures of* *Sherlock Holmes*.![](images/533412_1_En_2_Chapter/533412_1_En_2_Fig17_HTML.png)

Fig. 2.17

Bigram probabilities with and without laplace method

Note: The bigram probability is calculated by the division of unigram originally but now it will be the division by *the count of unigram + total number of word type (V)* which is equal to 9886 e.g. *P(have | I) = 288/2755 = 0.105.* Applying Laplace method, it becomes *289/(2755 + 9886) = 0.023*. It showed that all zero cases will become 1 which is simple for text generation, but the problem is, some probabilities have changed notably such as *I have* from *0.105* to *0.023*, and *no doubt* has the highest change from *0.1667* to only *0.00463.*

Although it is adequate to assign a number to all zero events but the one with high frequency becomes insignificant because of copious word types in corpus base, indicating that the performance of *Laplace Add-one smoothing* may not be effective in many cases and required to look for alternatives.

### 2.6.6 Add-k Smoothing

*Add-k Smoothing* (Chen and Goodman [1999](#533412_1_En_2_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_1_En_2_Chapter.xhtml_CR12)) logic is to assume that each N-gram is seen in *k* times, but the occurrence is too rare to be observed. These zeros are rare events that are less than 1 and unnoticeable meaning that there is a line between 0 and 1, it can be 0.1, 0.01, 0.2 or even smaller; so a non-integer count is added instead of 1 to each count, e.g. 0.05, 0.1, 0.2, typically, 0 < *k* < 1 provided that *k* must be a small number less than 1 in practical applications. It is because if *k* is too large, it will cause similar problem occurred in *Laplace method*.

By using the same logical as *Add-1 method*, *Add-k Smoothing* is given by![$$ {P}_{\mathrm{Add}-k}^{\ast}\left({w}_n|{w}_{n-1}\right)=\frac{C\left({w}_{n-1}{w}_n\right)+k}{C\left({w}_n\right)+ kV} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ18.png)(2.18)where 0 < *k* < 1.

It is adequate to compare with *Laplace method* is that the whole *V* is not used if *V* is very large such as 9886 in *The Adventure of* *Sherlock Holmes*. When the event is, say 0.05, means that it will be even smaller, but the new number will not be too small. Although *add-k* is useful for many tasks including text classification and generation, but not for all language modeling, generating counts with poor variance and often inappropriate discounts (Gale and Church [1994](#533412_1_En_2_Chapter.xhtml_CR8)). Another add-*k* model consideration is to select an appropriate *k* number through trial and error but that will lead to problems in practical applications. Nevertheless, *Add-k smoothing* usually provides a better and viable solution as compared with Add-1 method.

### 2.6.7 Backoff and Interpolation Smoothing

*Backoff and Interpolation (B&I) Smoothing* (Chen and Goodman [1999](#533412_1_En_2_Chapter.xhtml_CR3); Suyanto [2020](#533412_1_En_2_Chapter.xhtml_CR19)) logic is to look for a lower dimension N-gram if there is no example of a particular N-gram. If *N* − 1 gram has insufficient number count (or does not exist), then will switch to *N* − 2 gram and so on. Although it is not the perfect option but at least it can produce some viable counting for words prediction. That is to estimate a probability with a bigram instead of trigram if there is none to be found. Furthermore, it can look up to unigram if no bigram either. This is a kind of *backoff method* and by *interpolation*, can always weight and combine with quadrigram, trigram, bigram, and unigram probabilities counts, e.g. when calculating trigram probability with unigram, bigram, and trigram, each weighted by some *λ* values. Note the sum of all *λ*s must be 1 given by these equations:![$$ {\displaystyle \begin{array}{ll}{P}_{B\&amp;I}\left({w}_n|{w}_{n-2}{w}_{n-1}\right)&amp; ={\lambda}_1P\left({w}_n\right)\\ {}&amp; +{\lambda}_2P\left({w}_n|{w}_{n-1}\right)\\ {}&amp; +{\lambda}_3P\left({w}_n|{w}_{n-2}{w}_{n-1}\right)\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ19.png)(2.19)For a sophisticated version of linear interpolation, each *λ* value can be calculated by conditioning on the context which means it can be done by using conditional probabilities as well. In this way, if a particular bigram has accurate numbers, it can assume that the trigrams numbers are based on this bigram, which will be a robust method to implement given by the following equation:![$$ {\displaystyle \begin{array}{ll}{P}_{B\&amp;I}\left({w}_n|{w}_{n-2}{w}_{n-1}\right)&amp; ={\lambda}_1\left({w}_{n-2:n-1}\right)P\left({w}_n\right)\\ {}&amp; +{\lambda}_2\left({w}_{n-2:n-1}\right)P\left({w}_n|{w}_{n-1}\right)\\ {}&amp; +{\lambda}_3\left({w}_{n-2:n-1}\right)P\left({w}_n|{w}_{n-2}{w}_{n-1}\right)\end{array}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ20.png)(2.20)

It is noted that by comparing with previous Eq. ([2.19](#533412_1_En_2_Chapter.xhtml_Equ19)), this equation also considers conditional probability in all N-gram levels. Hence, both simple interpolation and conditional interpolation methods are learnt from a *held-out* *corpus*. A *held-out corpus* is an additional training corpus to set hyperparameters like *λ* values by choosing *λ* values that can maximize the likelihood of held-out corpus. By adjusting N-gram probabilities and search for *λ* value is to provide the highest probability of *held-out set*. In fact, there are numerous approaches to find this optimal set of *λ*, a simple way is applying EM algorithm which is an interactive learning algorithm to converge locally optimal *λ*.

### 2.6.8 Good Turing Smoothing

*Good Turing (GT) Smoothing* (Chen and Goodman [1999](#533412_1_En_2_Chapter.xhtml_CR3); Gale and Sampson [1995](#533412_1_En_2_Chapter.xhtml_CR9)) logic is to use the total frequency of events that occurred only once to estimate how much mass shift to unseen events, e.g. using a bag of green color beans to estimate the probability of an unseen red color bean.

This technique uses the frequency of N-grams occurrence to reallocate probability distribution in two criteria, e.g. N-gram statistics of *The Adventures of* *Sherlock Holmes* in Fig. [2.17](#533412_1_En_2_Chapter.xhtml_Fig17). It showed that the probability of *have doubt* = 0 without smoothing, so by using bigrams frequency that occurred once, i.e. probability of *I doubt* to represent the total number of bigrams for unknown bigrams given by![$$ {P}_{\mathrm{unknown}}\left({w}_i|{w}_{i-1}\right)=\frac{\mathrm{Count}\ \mathrm{of}\ \mathrm{bigrams}\ \mathrm{that}\ \mathrm{appeared}\ \mathrm{once}}{\mathrm{Count}\ \mathrm{of}\ \mathrm{total}\ \mathrm{bigrams}} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ21.png)(2.21)

It is an intuitive method because it only considers conditional probability of bigrams that occurred once to represent unknown probabilities instead of adding 1 to them. In other words, the conditional probability of unknown bigram of word will be the count for bigram that occurred once over the count of total bigrams.

For known bigrams such as *no doubt*, the frequency of bigrams that occurred more than one of the current bigram frequency *N*[*c*+1], frequency of bigrams that occurred the same as the current bigram frequency *N*[*c*], and the total number of bigram *N* are given by![$$ {P}_{\mathrm{known}}\left({w}_i|{w}_{i-1}\right)=\frac{c^{\ast }}{N} $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equc.png)![$$ \mathrm{where}\;{c}^{\ast }=\left(c+1\right)\ast \frac{N_{c+1}}{N_c}\;\mathrm{and}\;c=\mathrm{count}\ \mathrm{of}\ \mathrm{input}\ \mathrm{bigram}. $$](images/533412_1_En_2_Chapter/533412_1_En_2_Chapter_TeX_Equ22.png)(2.22)

Exercise: Try to calculate these probabilities from data provided by Fig. [2.17](#533412_1_En_2_Chapter.xhtml_Fig17).

Exercises

1.  2.1

    What is *Language Model (LM)*? Discuss the roles and importance of language model in NLP.

2.  2.2

    What is N-gram? Discuss and explain the importance of N-gram in NLP and text analysis.

3.  2.3

    State the *Chain Rule* and explain how it works for the formulation of N-gram probabilities. Use trigram as example to illustrate.

4.  2.4

    What is a *Markov Chain*? State and explain how it works for the formulation of N-gram probabilities.

5.  2.5

    Use *The Adventures of* *Sherlock Holmes* as corpus, calculate N-gram probability for sentence “*I don’t believe in that*” with *Markov Chain* and evaluate all related bigram probabilities.

6.  2.6

    Repeat Exercise 2.5 by using another famous literature *Little Women* by Louisa May Alcott (1832–1888) *(*Alcott [2017](#533412_1_En_2_Chapter.xhtml_CR1)*)* to calculate N-gram probability of sentence “*I don’t believe in that*” and compare with results in 2.5\. What is (are) the finding(s)?

7.  2.7

    Use *Shannon’s text generation* scheme on *The Adventures of* *Sherlock Holmes* as corpus, generate sample sentences like Fig. [2.14](#533412_1_En_2_Chapter.xhtml_Fig14) using unigram, bigram, trigram, and quadrigram text generation methods.

8.  2.8

    Repeat Exercise 2.7 using literature *Little Women (*Alcott [2017](#533412_1_En_2_Chapter.xhtml_CR1)*)* to generate corresponding sample sentences and compare with results in 2.7. What is (are) the finding(s)?

9.  2.9

    What is *Perplexity* *(PP)* in N-gram model evaluation? Use *The Adventures of* *Sherlock Holmes* as corpus with sample test set, evaluate PP values from unigram to trigram and compare with Fig. [2.15](#533412_1_En_2_Chapter.xhtml_Fig15). What is (are) the finding(s)?

10.  2.10

    Use *Little Women (*Alcott [2017](#533412_1_En_2_Chapter.xhtml_CR1)*)* as corpus and some sample test set. Compare the performance of *Add-1 smoothing* against Add-*k* (*k* = 0.5). Which one is better? Why?

11.  2.11

    What is *Backoff and Interpolation (B&I) method* in N-gram smoothing? Repeat 2.10 using *B&I smoothing method* with *λ*[1] = 0.4, *λ*[2] = 0.3 *and λ*[3] = 0.3\. Compare the performance with results obtained in 2.10.

12.  2.12

    What is *Good Turing (GT) Smoothing* in N-gram smoothing? Repeat Exercise 2.10 using *GT Smoothing* and compare performance results obtained in 2.10 and 2.11\. Which one is better? Why?

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_3](https://doi.org/10.1007/978-981-99-1999-4_3)

# 3. Part-of-Speech (POS) Tagging

Raymond S. T. Lee^([1](#533412_1_En_3_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 3.1 What Is Part-of-Speech (POS)?

*Part-of-Speech* (*PoS* or *POS*) is a category of words normally in lexical terms that have similar grammatic behaviors or properties (Bender [2013](#533412_1_En_3_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_1_En_3_Chapter.xhtml_CR15)). These are words assigned to the same POS exhibited in syntactic or functional behaviors and roles in grammatic structure sentence, e.g. English verbs and nouns. They have close morphological sometimes that can undergo inflection for similar properties and semantic behaviors. To explore how POS works, it is necessary to understand the concept of *inflection*.

*Inflection* can be considered as the process of word formation in which items are added to the baseform of a word to convey grammatical meanings. The word *inflection* comes from Latin word *inflectere* which means *to bend,* e.g. (1) inflection *-s* of *cats* signifies the noun is plural, (2) the same *-s* inflection of *gets* signifies the subject is a third-person singular, e.g. [3.1] *He gets the book*, and (3) inflection of *-ed* often signifies past tense, e.g. *arrive → arrived*, *close → closed* etc. Thus, *inflections* are to express grammatical types such as persons, quantities, and tenses. There are several types of POS to define inflection characteristics.

### 3.1.1 Nine Major POS in English Language

Every word in English sentences fall into nine major POS types. They are (1) adjectives, (2) verbs, (3) pronouns, (4) conjunctions, (5) prepositions, (6) articles (determiners), (7) adverbs, (8) nouns, and (9) interjections as shown in Fig. [3.1](#533412_1_En_3_Chapter.xhtml_Fig1). Some linguists include only first eight as major POS and leave interjections as an individual category.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig1_HTML.png)

Fig. 3.1

Major POS in English language

POS is important to study:

1.  1.

    Word classes categorization and usage in linguistics

2.  2.

    Grammars in English usage

3.  3.

    Word functions categorization in NLP and

4.  4.

    POS tagging

## 3.2 POS Tagging

### 3.2.1 What Is POS Tagging in Linguistics?

*Part-of-Speech* *Tagging* (Khanam [2022](#533412_1_En_3_Chapter.xhtml_CR16); Sree and Thottempudi [2011](#533412_1_En_3_Chapter.xhtml_CR22)), also called *POS tagging*, *POST,* or *grammatical tagging* is the operation of labelling a word in a text, or corpus according to a particular POS based on definition and contexts in linguistics. A simplified format is usually learnt by students to identify word types such as adjectives, adverbs, nouns, verbs, etc. Grammars vary in foreign languages leading to several POS tagging categorization.

### 3.2.2 What Is POS Tagging in NLP?

Tagging is a kind of classification process that may be defined as automatic description assignment to words or tokens in NLP (Eisenstein [2019](#533412_1_En_3_Chapter.xhtml_CR12)). They are called *POS tags* or *tags* to represent one of the POS, semantic information in a sentence/utterance. Some words may have different meanings and roles in POS, e.g. *book* can be used as a noun or *booking a table* as a verb.

In NLP, POS tagging is the operation of converting a sentence/utterance to forms, or list of words and list of tuples, where each tuple has a word or tag form to signify noun, verb, adjective, pronoun, conjunction, and their subcategories. Figure [3.2](#533412_1_En_3_Chapter.xhtml_Fig2) shows how tagging is applied to sample sentence/utterance: [3.2] *She sells seashells on the seashore.*![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig2_HTML.png)

Fig. 3.2

POS example for utterance “*She sells seashells on the seashore”*

Machine learning and rule-based models can produce POS tags in NLP. They generally fall into (1) Rule-based POS tagging, (2) Stochastic POS tagging, and (3) Hybrid POS tagging using advanced technology like Transformation-based tagging (Jurafsky et al. [1999](#533412_1_En_3_Chapter.xhtml_CR15); Khanam [2022](#533412_1_En_3_Chapter.xhtml_CR16); Pustejovsky and Stubbs [2012](#533412_1_En_3_Chapter.xhtml_CR21)). We will study how they work with NLTK and spaCy technologies at workshops in Part II. First, let us look at some realistic POS databanks.

### 3.2.3 POS Tags Used in the PENN Treebank Project

*PENN Treebank* is a frequently used POS tag databank provided by the PENN Treebank corpus (Marcus et al. [1993](#533412_1_En_3_Chapter.xhtml_CR18)). It is an English corpus marked by a TreeTagger tool developed by Prof. Helmut Schmid at University of Stuttgart in Germany. It classifies 9 major POS into subclasses that has a total of 45 POS tags with punctuation and examples as shown in Fig. [3.3](#533412_1_En_3_Chapter.xhtml_Fig3), its English Penn Treebank (PTB) corpus has a comprehensive section of Wall Street Journal (WSJ) articles to be used on sequential labelling models’ evaluation as well as characters and word levels language modelling.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig3_HTML.png)

Fig. 3.3

Penn Treebank POS Tags (with punctuation)

A POS tagging table for sentence [3.3] *David has purchased a new laptop from Apple store* in Fig. [3.4](#533412_1_En_3_Chapter.xhtml_Fig4) showed that *Apple* is a proper noun because it can be differentiated by capital letter A as a product brand name.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig4_HTML.png)

Fig. 3.4

Penn Treebank POS tags of sample sentence “*David has purchased a new laptop from Apple store*”

### 3.2.4 Why Do We Care About POS in NLP?

POS is a fundamental concept to understand proper use of language, e.g. English. Without this, we cannot differentiate usages or roles of different words in a sentence whether it is a noun, verb, adjective, and determiners. The major concerns include:

1.  1.

    Pronunciation often differs from the same word with different roles, e.g. [3.4] *Here are the students’* *records* vs. [3.5] *The teacher* *records* *his lecture*.

2.  2.

    Prediction of the following word, e.g. (a) *they* should use *will* instead of shall, (b) word after *to* is not past tense. It is natural in grammar rules as compared with N-gram solely relied on counting words relationship.

3.  3.

    Stemming is within a restricted tagset, e.g. *comput* for *computer*.

4.  4.

    Syntactic parsing base and then meaning extraction, e.g. [3.6] *Better get going or you will be late.*

5.  5.

    Machine translation for the same word with different POS classes most likely has different translation in other languages, e.g. translation from English to French.

    (E) book + N → (F) acheter + N (Buy a book → Achète un livre)

    (E) book + VB → (F) réserver + VB (Book a room → Réserver une chambre)

A proper POS tagging can provide correct translation between foreign languages. Further, it is to stress different accents and avoid confusion of the same word (word type) with different POS in a sentence/utterance. There are three types:

1.  1.

    Noun vs. Verb confusion, e.g. *ABstract (noun)* vs. *abstRACT (verb)*

2.  2.

    Adjective vs. Verb confusion, e.g. *PERfect (adjective)* vs. *perFECT (verb)*

3.  3.

    Adjective vs. Noun confusion, e.g. *miNUTE (adjective)* vs. *MInute (noun)*

Figure [3.5](#533412_1_En_3_Chapter.xhtml_Fig5) shows some common examples of English words from CELEX online dictionary with different stress accents and meanings often occurred when dealing with noisy channels to differentiate every word’s role in a sentence/utterance. They can be solved by applying statistical probabilistic N-gram method or stochastic techniques and corpora to facts analysis. Nevertheless, POS tagging is the initial step for resolution.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig5_HTML.png)

Fig. 3.5

Common example of same English word with different stress accents

## 3.3 Major Components in NLU

*Natural Language Understanding* *(NLU)* (Allen [1994](#533412_1_En_3_Chapter.xhtml_CR2); Mitkov [2005](#533412_1_En_3_Chapter.xhtml_CR19)) is a critical component in various NLP applications including text summarization, sentiment analysis, information retrievals to Q&A Chatbot systems. It composes of five basic modules: (1) morphology, (2) POS tagging, (3) syntax, (4) semantics, and (5) discourse integration as shown in Fig. [3.6](#533412_1_En_3_Chapter.xhtml_Fig6).![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig6_HTML.png)

Fig. 3.6

Major components in NLU

*Morphology* is the understandings of shapes and patterns for every word of a sentence/utterance.

*POS tagging* is key process to provide functions and categories of words.

*Syntax* is syntactic analysis to understand the syntactic role and usage of every word or word pattern.

*Semantics* is an analysis to understand semantic meaning of a sentence/utterance and its overall meaning.

*Discourse* *integration* is to understand the relationship between different sentences and its contents.

### 3.3.1 Computational Linguistics and POS

*Computational linguistics* *(CL)* (Bender [2013](#533412_1_En_3_Chapter.xhtml_CR3); Clark et al. [2012](#533412_1_En_3_Chapter.xhtml_CR7); Mitkov [2005](#533412_1_En_3_Chapter.xhtml_CR19)) can be considered as the understanding of written or spoken language from computational and scientific perspective. It focuses on building artifacts to process and analyze language. Language is like a mirror of mind to reflect of what humans think. A computational interpretation of language provides a new insight to how human thinks and intelligence works.

As human language is natural and the most polytropic means of communication either person-to-person or person-to-machine, linguistically enabled computer systems provide a new era of NLP applications. There are two major issues to address in computational linguistics: (1) linguistic itself refers to facts about language and (2) algorithmic refers to effective computational procedures dealing with these facts.

The major goals of computational linguists include:

1.  1.

    Construction of grammatical and semantic frameworks/models for languages characterization,

2.  2.

    Realization of learning models for the exploration of both structural and distributional properties of language, and

3.  3.

    Exploration of neuroscience and cognitive oriented computational models of how language processing and learning works in our brains.

Thus, POS and POS tagging can be considered as the fundamental process in computational linguistics to understand and model human languages.

### 3.3.2 POS and Semantic Meaning

The elementary level of language *semantics* (Goddard [1998](#533412_1_En_3_Chapter.xhtml_CR13)) is to describe actual meaning of *word forms*. For example, a *noun* may be a category of words for people, locations, and things. *Adjective* may be the category of words for properties of nouns.

Consider: [3.7] *green book* in which *green* is an *adjective* while *book* is a *noun*.

In fact, the word *book* can have two meanings: (1) description of word *book* from dictionary, (2) noun in a sentence which is an object. For the word *green*, it has an in-depth interpretation of (1) an adjective to describe the book in green color and (2) semantic meaning to describe the book in green.

Now consider: [3.8] *book worm*???

      [3.9] *This green is very smoothing???*

Here the word *book* has the same spelling and pronunciation as [3.8] but it becomes an adjective instead of a noun because of the *semantic meaning* of *book worm*. In [3.9], *green* becomes a noun instead of an adjective because of semantic meaning consideration in the whole sentence/utterance. So, POS of every word/word pattern can be varied when considering the role in overall semantic meaning of sentence/utterance.

### 3.3.3 Morphological and Syntactic Definition of POS

Based on morphological well-defined grammatic rules’ structure, when there is an adjective that can fill in the blank, e.g. [3.10] *It’s so _____*, it can be *difficult, expensive, small* etc. This rules’ structure gives shape to appropriate POS tag for description, e.g. when a noun is a word that can be labelled as plural means it can be defined in either singular or plural form with *s*, or the other way round which is a two-way process. Thus, when a tagger tags a word with *s*, it gives hints that the word may contain *s* or a noun in plural, e.g. cat or cats.

Conversely, when there is a noun that can fill in the blank, e.g. [3.11] *the _____ is so pretty*, it can be *decoration*, *house*, *painting* etc. and conscious of not using a proper noun, e.g. the *Tesla*.

Consider the following situations, what is the POS for word *purple*:

*   [3.12] *It’s so purple.*

*   [3.13] *Both purples should be okay for the room.*

*   [3.14] *The purple is a bit odd for the white carpet.*

In [3.12] purple is an adjective. However, in [3.13] is a particular noun in plural forms. Same notion for purple in [3.14] is also an indifferent noun to classify as a group against uncountable objects in purple.

## 3.4 9 Key POS in English

There are nine key POS in English: (1) pronoun, (2) verb, (3) adjective, (4) interjection, (5) noun, (6) adverb, (7) conjunction, (8) preposition, and (9) article as shown in Fig. [3.7](#533412_1_En_3_Chapter.xhtml_Fig7). Some linguists consider interjections as separate POS category to express strong feeling or emotion in a single word or a phrase, e.g. [3.15] *Hooray! It’s the last day of school*. It is distinct compared with other POS.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig7_HTML.png)

Fig. 3.7

Nine major POS in English language with description

### 3.4.1 English Word Classes

There are two types of English *word classes*: (1) *closed-class* and (2) *open-class*. Both classes are important to understand proper sentences in different languages.

*Closed-class* words are also known as *functional/grammar words*. They are *closed* since new words are seldom created in the class. For example, *conjunctions*, *determiners*, *pronouns**,* and *prepositions* are *closed-class*. Conversely, new items are added to *open classes* regularly. As *closed-class* words are usually used with a particular grammatical structure, it cannot be interpreted in isolation, e.g. [3.16] *the style of this painting*, both *the* and *this* have no special meaning as compared with *painting* that has a specific meaning in usual knowledge.

*Open-class* words are also known as *lexical/content words*. They are *open* since the meaning of an *open-class* word to be found in dictionary so the meaning can be interpreted in isolation. For example, *noun*, *verb*, *adjective*, and *adverbs* are *open-class* that made up of the entire subclass of words. These connective words are restrictive and used frequently to describe different *scenarios* or *meanings* about spatial positions of two object nouns, e.g. [3.17] *The cat sits by/under/above the piano*. Further, there are new types of *open-class* objects created from scratch or combination of existing word according to contemporary times, e.g. *fax, telex, internet, iPhone, hub, bitcoin*, *metaverse,* etc.

### 3.4.2 What Is a Preposition?

*Preposition* *(PP)* is POS with a word (group of words) being used before a noun, pronoun, or a noun phrase to indicate direction, location, spatial relationships, time; or to describe an object; or information to the recipient. There are approximately 80–100 prepositions in English to generate functional sentences/utterances.

This information can include where something takes place, e.g. [3.18] *before dinner*, or general descriptive information e.g. [3.19] *the girl with ponytail*. The target of preposition is the noun that followed the preposition. It is also the ending point for each preposition phrase. For instance, [3.20] *to the supermarket*. The word *to* is a preposition and *supermarket* is the target of preposition, and [3.21] *over the rainbow*, the word *over* is the preposition and *rainbow* is the target of preposition. A list of top 40 preposition from CELEX online dictionary (CELEX [2022](#533412_1_En_3_Chapter.xhtml_CR6)) of COBUILD 16-million-word corpus is shown in Fig. [3.8](#533412_1_En_3_Chapter.xhtml_Fig8). It showed *of, in, for, to* and *with* are the top five prepositions to correlate with ideas and additional information of a sentence/utterance.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig8_HTML.png)

Fig. 3.8

TOP 40 commonly used prepositions extracted from CELEX online dictionary

### 3.4.3 What Is a Conjunction?

*Conjunction* *(CONJ or CNJ)* is POS to connect words, clauses, or phrases that are known as *conjuncts*. This definition may sometime overlap with other POS so that the constitute of a conjunction must be defined for each foreign language. For instance, a word in English may have several senses and meanings. It can be considered as either a conjunction or preposition highly dependable on syntax of the sentence/utterance, e.g. *after* is a preposition in [3.22] *Jane left after the show* but is a conjunction in [3.23] *Jane left after she finished her homework*.

*Co-ordinating conjunction* allows joining words, clauses, or phrases of equal grammatic rank in a sentence/utterance. Common coordinating conjunctions are *and, but, for, nor* or *yet* which include logical meaning at times.

*Subordinating* *conjunctions* join independent and dependent clauses. A subordinating conjunction can present a *causation* relationship, or some kinds of relationship between different words, clauses, or phrases. Common subordinating conjunctions are *as, although, because, since, though, while,* and *whereas*. In many situations, a conjunction is a non-inflected grammatical item, it may or may not link up the items being conjoined, e.g. [3.24] *the book is so difficult that is hard for children to read*, *that* is to describe about the book to connect two ideas and [3.25] *this painting is very beautiful but is expensive*. In this case *but* is to explain an initial idea to correlate with second idea. A list of top 50 commonly used coordinating and subordinating conjunctions from CELEX online dictionary is shown in Fig. [3.9](#533412_1_En_3_Chapter.xhtml_Fig9). It showed *and, that, or,* and *as* are used frequently to convey more than one concept at the same time or further explanation.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig9_HTML.png)

Fig. 3.9

TOP 50 commonly used conjunctions extracted from CELEX online dictionary

### 3.4.4 What Is a Pronoun?

*Pronoun* *(PRN or PN)* is POS that can be considered as a word (phrase) to serve as substitution for a noun or noun phrase. It is also called the pronoun’s *antecedent*. Pronouns are usually appeared as short words to replace a noun (noun phrase) for the construction of a sentence/utterance. Commonly used pronouns are *I*, *he, she, you, me, we, us, this, them, that*.

A pronoun can be served as a subject, direct (indirect) object, object of preposition and more to substitute any person, location, animal, or thing. It can replace a person’s name in a sentence/utterance, e.g. [3.26] *Jack is sick today, he cannot attend the evening seminar*. Pronoun is also a powerful tool to simplify the contents of a dialogue and conversation by replacing with simple token. A list of top 50 commonly used pronouns extracted from CELEX online dictionary is shown in Fig. [3.10](#533412_1_En_3_Chapter.xhtml_Fig10). It showed *it, I, he, you,* and *his* are used frequently.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig10_HTML.png)

Fig. 3.10

TOP 50 commonly used pronouns extracted from CELEX online dictionary

The truth is, without pronouns, nouns become repetitive and cumbersome in speech and writing. However, pronoun may cause ambiguity, e.g. [3.27] *Jack blamed Ivan for losing the car key, he felt sorry for that*. *He* normally refers to the first person which is *Jack* but make sense in pragmatic meaning for Ivan to *feel sorry* because *Jack* blamed him for the loss.

### 3.4.5 What Is a Verb?

*Verb* *(VB)* can be considered as a word syntax to conduct an action, process, occurrence, or state-of-being. In general, verbs are inflected to encode tense, aspect, mood, and voice in many languages, but are interchangeable with nouns of a word in some foreign languages. In English, a verb may also conform with gender, person, or numbers of arguments such as its subject or object.

English verbs have tenses consideration: (1) present tense to notify that an action is being carried out, (2) past tense to notify that an action has been completed, (3) future tense to notify that an action to be happened in future, and (4) future perfect tense to notify an action will be completed in future.

A *modal verb* is a category of verb that contextually indicates a modality such as ability, advice, capacity, likelihood, order, obligation, permission, request, or suggestion. It is usually accompanied by the base (infinitive form) of another word with semantic contents. Common modal verbs are *can, could, may, might, shall, should, will, would,* and *must*. A list of top 25 commonly used verbs from CELEX online dictionary is shown in Fig. [3.11](#533412_1_En_3_Chapter.xhtml_Fig11). It showed *can, will, may, would,* and *should* are used frequently. They also express significance in subsequent verb, e.g. verb following *can* and *will* must use present tense, not past tense.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig11_HTML.png)

Fig. 3.11

TOP 25 commonly used modal verbs extracted from CELEX online dictionary

## 3.5 Different Types of POS Tagset

### 3.5.1 What Is Tagset?

There are nine POS in English, pronoun, verb, adjective, interjection, noun, adverb, conjunction, preposition, and article learnt as students but there are clearly more subcategories that can be further divided. For example, in nouns, the plural, possessive, and singular forms can be distinguished and further classified.

A *Tagset* is a batch of POS tags (*POS tags or POST*) to indicate the part of speech and sometimes other grammatical categories such as case, tense for the classification of each word in a sentence/utterance.

*Brown Corpus* *Tagset* (Brown [2022](#533412_1_En_3_Chapter.xhtml_CR5)), *PENN Treebank Tagset* (Treebank [2022](#533412_1_En_3_Chapter.xhtml_CR23)), and *CLAWS* (CLAWS7 [2022](#533412_1_En_3_Chapter.xhtml_CR8)) are commonly used. *Brown Corpus* was the first well-organized corpus of English for NLP analysis developed by Profs Emeritus Henry Kučera (1925–2010) and W. Nelson Francis (1910–2002) at Brown University, USA in mid-1960s. It consists of over 1 million of English words which extracted from over 500 samples of randomly chosen publications. Each sample consists of over 2000 words with 87 tags defined (Brown [2022](#533412_1_En_3_Chapter.xhtml_CR5)).

The English *PENN Treebank* *Tagset* originated by English corpora is annotated with TreeTagger tool. PENN Treebank Tagset is developed by Prof. Helmud Schmid in the University of Stuttgart, Germany. It consists of 45 distinct tags (Abeillé [2003](#533412_1_En_3_Chapter.xhtml_CR1); Treebank [2022](#533412_1_En_3_Chapter.xhtml_CR23)).

English *CLAWS* *part-of-speech* *Tagset* *version 7*, also called *C7 Tagset* is available in English corpora annotated with tools using CLAWS (Constituent Likelihood Automatic Word-tagging System). C7 Tagset is developed by the University Centre for Computer Corpus Research on Language at Lancaster University. It bases on Hidden Markov model to determine the likelihood of sentences, sequences of words in anticipating each POS label. It consists of 146 distinct tags (CLAWS7 [2022](#533412_1_En_3_Chapter.xhtml_CR8)).

### 3.5.2 Ambiguous in POS Tags

It may wonder the necessity of tagset databank against dictionary to check out POS. A reason is that there are ambiguities in POS tags for many words:

1.  1.

    Noun-verb ambiguity

    For example: record: [3.28] *records the lecture* vs. [3.29] *play CD records.*

2.  2.

    Adjective-verb ambiguity

    For example: perfect: [3.30] *a perfect plan* vs. [3.31] *Jack perfects the invention*.

3.  3.

    Adjective-noun ambiguity

    For example: complex: [3.32] a complex case vs. [3.33] a shopping complex.

Figure [3.12](#533412_1_En_3_Chapter.xhtml_Fig12) shows an ambiguous analysis of words in Brown corpus (DeRose [1988](#533412_1_En_3_Chapter.xhtml_CR9)). One tag refers to a word tagged with single POS type, 2–7 tags refer to a word tagged with several POS types. For example, a 3 POS ambiguous tag for *green*: (a) [3.34] *colour green* (noun), (b) [3.35] *a green apple* (adjective) and (c) [3.36] *the roof was greening with leaves* (verb). A 7 POS ambiguous tag for *still:* (a) *[3.37] the still status* (adjective), (b) [3.38] *the still of the night* (noun), (c) [3.39] *it was still snowing* (adverb), and (d) [3.40] *Her quiet words stilled the animal* (verb) (Note: As an exercise, find out the other three POS tag usages for *still*). Overall speaking, there is a total of 10.4% ambiguous word types often used in language in which over 40% ambiguous words are easy to disambiguate.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig12_HTML.png)

Fig. 3.12

Ambiguous analysis of words in Brown corpus

### 3.5.3 POS Tagging Using Knowledge

There are four methods to acquire knowledge from POS tagging: (1) dictionary, (2) morphological rules, (3) N-gram frequencies, and (4) structural relationships combination.

*Dictionary* is the basic method for tag usage, but it may not be fully reliable because there are ambiguous words meaning that the same word can have more than single POS tagging in diverse scenarios.

*Morphological rules* are to identify well-known words shapes and patterns, e.g. the inflection *-ed* for *past tense*, verb + *-ing* for *continuous form*, *-tion* for *noun description*, *-ly* for *adjective*, and capitalization such as *New York* for *proper noun*.

*N-gram* *frequencies* checking, also called *next word prediction,* e.g. grammatic pattern *to ___*. When there is a *to*, if the next word is a *verb*, it must be in *present* and not *past tense*. If it is a *determiner*, the next word must be a *noun*.

*Structural relationships combination method* means to combine several methods to acquire tag information. e.g. [3.41] *She barely heard the foghorns* *knelling* *her demise* vs. [3.42] The hunter’s horn sounded the final knell. If there is no understanding on what knell means, there is an -ing pattern to indicate that is a verb in continuous tense, and final is an adjective description to indicate that knell is likely a noun.

## 3.6 Approaches for POS Tagging

There are three basic approaches of POS Tagging: (1) Rule-based, (2) Stochastic-based, and (3) Hybrid Tagging.

### 3.6.1 Rule-Based Approach POS Tagging

*Rule-based* is classical approach in linguistic (Sree and Thottempudi [2011](#533412_1_En_3_Chapter.xhtml_CR22)). The grammars knowledge learnt in primary schools are in fact grammatic rules which means that rule-based approach is the transfer of linguistic rule base usage into POS tagging.

It is a two stages process: (1) dictionary consists of all possible POS tags for basic concepts of words as abovementioned, (2) words with more than single tag ambiguity applied handwritten or grammatic rules to assign the correct tag(s) according to surrounding words. The obtained rule sets directly affect tagging results accuracy. The lexicon is used initially for basic segmentation and tagging of the corpus, listing all possible lexical properties of the object, and combine rule-base with contextual information to disambiguate and retain the only suitable lexical properties.

The rule generation can be achieved by (1) hand creation and (2) training from a corpus with machine learning. The advantages of hand creation are that it is more sensible and explainable to humans, but manual construction of rules is usually labor intensive. Also, if rules are described with too many details, the coverage of rules will be greatly reduced and difficult to adjust according to actual situation. Conversely, if rules are not based on contexts but rather on the lexical nature of rules, ambiguity may arise, i.e. If the preceding of a word is an article, then the word must be a noun.

For example, consider: [3.43] *a book*. *a* is an article as per possible tags that can assign directly, but *a book* can either be a noun or a verb. If consider *a book*, *a* is an article and follow rules above, *book* should be a *noun* because *article* is often followed by a *noun,* so a tag of *noun* is assigned to *book*. Word structures are often complex leading to more ambiguities and rules are required for differentiation.

### 3.6.2 Example of Rule-Based POS Tagging

Step 1: Assign each word with a list of possible tags based on a dictionary.

Step 2: Work out unknown and ambiguous words with two approaches: (1) rules that specify what (1) *to do*; and (2) *not to do*.

Figure [3.13](#533412_1_En_3_Chapter.xhtml_Fig13) shows a sample adverbial *that* rule (Jurafsky et al. [1999](#533412_1_En_3_Chapter.xhtml_CR15)):![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig13_HTML.png)

Fig. 3.13

Sample rule for adverbial “*that*” rule

It showed that:

*   The first two statements of this rule verify the word *that* is directly precedes a sentence/utterance’s final adjective, adverb, or quantifier.

*   For all other cases, the adverb reading is eliminated.

*   The last clause eliminates cases which are preceded by verbs like *consider* or *believe* which can take a noun and an adjective.

*   The logic behind is to avoid tagging the following instance of *that* as an adverb such as [3.44] *It isn’t that odd*.

*   The other rule is used to verify if the previous word is a verb which expects a complement (like *think* or *hope*), and if *that* is followed by the beginning of a noun phrase, and a finite verb such as [3.45] *I consider that a win* or more complex structure such as [3.46] *I hope that she is confident.*

*Stochastic-based approach* (Dermatas and Kokkinakis [1995](#533412_1_En_3_Chapter.xhtml_CR10)) is different from rule-based approach in which it is a supervised model using frequencies or probabilities of tags appeared in the training corpus to assign a tag to a new word. This tagging method depends on tag occurrence statistics, i.e. probability of the tags. Stochastic taggers are further categorized into two parts: (1) *word frequency* and (2) *tag sequence frequency* to determine a tag.

*Word frequency* is to identify the tag that has a notable occurrence of the word, e.g. based on the counting from a corpus, the word *list* occurs ten times in which six times as *noun* and four times as *verb*, and the word *cloud* will always be assigned as *noun* since it has a notable occurrence in the training corpus. Hence, a word frequency approach is not very reliable in certain scenario.

*Tag sequence frequency*, also called N-gram approach is assigned the best tag to a word evaluated by the probability of N previous words tags. Although it provides better outcomes than word frequency approach, it may be unable to provide accurate outcomes for some rare words and phrases.

*Stochastic POS tag model* allows features to be non-independent and allows for the addition of various granularities features. Hidden Markov Model (HMM) Tagger is a common stochastic-based approach, its Maximum Entropy Markov Model (MEMM) (Huang and Zhang [2009](#533412_1_En_3_Chapter.xhtml_CR14)) is a stochastic POS tagging model that determines an exponential algorithm for each state as the conditional probability of the next state given the current state, which has the advantages of a stochastic POS tagging model. However, it also suffers from label bias problems. Unlike MEMM model, the Conditional Random Field (CRF) model uses only one model as the joint probability of the entire label sequence given the observations sequence. Lafferty et al. ([2001](#533412_1_En_3_Chapter.xhtml_CR17)) verified that this model can effectively solve the tagging bias problems.

### 3.6.3 Example of Stochastic-Based POS Tagging

Let us use HMM Tagger as example. The rationale of HMM tagger is applying N-gram frequencies to determine the best tag for a given word, like the same concept to investigate N-gram with Markov Chain. Mathematically, all is needed to maximize the conditional probability. The conditional probability *w*[*i*] is tag *t*[*i*] in the context given *w*[*i*] by![$$ P\left({t}_i\mathrm{in}\ \mathrm{context}|{w}_i\right)=\frac{P\left({w}_i|{t}_i\mathrm{in}\ \mathrm{context}\right)P\left({t}_i\;\mathrm{in}\ \mathrm{context}\right)}{P\left({w}_i\right)} $$](images/533412_1_En_3_Chapter/533412_1_En_3_Chapter_TeX_Equ1.png)(3.1)In other words, given a sentence/utterance or word sequence, HMM taggers select tag sequence that maximizes the following formula given by![$$ P\left(\mathrm{word}|\mathrm{tag}\right)\ast P\left(\mathrm{tag}|\mathrm{previous}\;n\;\mathrm{tags}\right) $$](images/533412_1_En_3_Chapter/533412_1_En_3_Chapter_TeX_Equ2.png)(3.2)For bigram-HMM tagger, select tag *t*[*i*] for *w*[*i*], that is most probable given the previous tag *t*[*i*−1], and the current word *w*[*i*] in this equation by![$$ {t}_i={}_{j\kern2.33em }{}^{\mathrm{argmax}}P\left({t}_j|,{t}_{i-1}|,{w}_i\right) $$](images/533412_1_En_3_Chapter/533412_1_En_3_Chapter_TeX_Equ3.png)(3.3)By simplifying Markov assumptions, the previous equation is applied to give basic HMM equation for a single tag as follows:![$$ {t}_i={}_{j\kern2.33em }{}^{\mathrm{argmax}}P\left({t}_j|{t}_{i-1}\right)P\left({w}_i|{t}_j\right) $$](images/533412_1_En_3_Chapter/533412_1_En_3_Chapter_TeX_Equ4.png)(3.4)

### 3.6.4 Hybrid Approach for POS Tagging Using Brill Taggers

Hybrid approach is the integration of rule-based and stochastic with high-level methods including neural networks such as LSTM and other machine learning related methods often applied in NLP nowadays. Let us study an important hybrid approach for POS Tagging—Transformation-based tagging, also called Brill Taggers invented by Dr. Eric Brill in 1995 (Brill [1995](#533412_1_En_3_Chapter.xhtml_CR4)). It is a direct Transformation-Based Learning (TBL) implementation based on the integration of these two approaches.

#### 3.6.4.1 What Is Transformation-Based Learning?

There are five steps in TBL by comparison to analogue on oil painting with *layering-and-refinement* approach.

1.  1.

    Start with background *theme* such as sky or household background.

2.  2.

    Paint background first, e.g. if sky is the background scheme, paint clouds over it.

3.  3.

    Paint the *main theme* or *object* over the background, e.g. landscape, birds.

4.  4.

    Refine the *main theme* or *object* over background to make it more precise, e.g. paint landscape, add trees and animals layer-by-layer.

5.  5.

    Further refine *objects* or *main theme* until perfect, e.g. apply layering process or refinement for every single tree and animal (Fig. [3.14](#533412_1_En_3_Chapter.xhtml_Fig14)).

![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig14_HTML.jpg)

Fig. 3.14

Oil painting analog to Brill Tagger transformation technique (Tuchong [2022](#533412_1_En_3_Chapter.xhtml_CR24))

#### 3.6.4.2 Hybrid POS Tagging: Brill Tagger

*Brill Tagger* is a type of hybrid TBL. Hybrid refers to integrate *rule-based* and *stochastic-based* methods in a Brill’s algorithm.

Rule 1: Label each word of the tag that is mostly likely given on contextual information, e.g.![$$ \mathrm{Race}:P\left(\mathrm{NN}\;|\;\mathrm{race}\right)=0.98;\kern1.6em P\left(\mathrm{VB}\;|\;\mathrm{race}\right)=0.02 $$](images/533412_1_En_3_Chapter/533412_1_En_3_Chapter_TeX_Equa.png)

Rule 2: Apply transformation rule based on the context established.

Example:

*   *Race: change NN to VB when the previous tag is TO*.

*   [3.47] *Secretariat is expected to race tomorrow*. -- change tag *race* from NN to VB.

*   [3.48] *The race is already over*. -- no change, *race* remains as NN.

For [3.47] *race* has a higher probability of a *noun*, it will be treated as such by applying rule 1 initially. However, when there is a *verb* prior *to*, it should apply rule 2 to change into a *verb* instead of a *noun* according to grammatic rules.

For [3.48] *race* again has a high probability of a noun but due to grammatic rule is invalid, it remains as a *noun*. Thus, TBL is often applied to identify stochastic probabilities of tag frequencies for initial guesswork followed by grammatic rules for refinement.

#### 3.6.4.3 Learning Brill Tagger Transformations

There are three stages to learn *Brill tagger* transformations:

1.  1.

    Label every word with its best tag with stochastic method,

2.  2.

    Examine every possible transformation to select one with the most improved tagging, and

3.  3.

    Retag data according to tagging rules.

These three stages are repetitive until a stopping criterion with no more rules to apply. TBL output is an ordered list of transformations which constitute a POS tagging procedure to a new corpus. Sample rules of a Brill’s TBL model are shown in Fig. [3.15](#533412_1_En_3_Chapter.xhtml_Fig15) (Jurafsky et al. [1999](#533412_1_En_3_Chapter.xhtml_CR15)).![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig15_HTML.png)

Fig. 3.15

Sample rules used in Brill’s TBL scheme

There are many NLP applications applying Brill tagger’s model because TBL is a well integration of rule-based model to provide detailed refinement, and stochastic model to provide an efficient tagging solution. Further, it would be effortless to implement Brill’s models either in world or knowledge domains, e.g. medical knowledge domain that may have specific rules or terminologies for a corpus.

## 3.7 Taggers Evaluations

There are several considerations when POS taggers have implemented (Padro and Marquez [1998](#533412_1_En_3_Chapter.xhtml_CR20)):

1.  1.

    Evaluate algorithm adequacy

2.  2.

    Identify errors origin

3.  3.

    Repair and solve

A confusion matrix suggests that current taggers face with major problems:

1.  1.

    Noun-single or mass vs. proper noun-singular vs. adjective (NN vs. NNP vs. JJ). These are hard to distinguish as proper noun is crucial for information extraction, retrieval, and machine translation for different languages have diverse tagging algorithms or classification schemes.

2.  2.

    Adverb vs. adverb vs. preposition-sub-conjunction (RP vs. RB vs. IN). All of these can appear in satellite sequences following a verb immediately.

3.  3.

    Verb-base form vs. verb-past participle vs. adjective (VB vs. VBN vs. JJ). They are crucial to distinguish for partial parsing, i.e. participles to identify passives, and to label the edges of noun phrases correctly.

The confusion matrix from HMM error analysis of *The Adventures of Sherlock Holmes* (Doyle [2019](#533412_1_En_3_Chapter.xhtml_CR11)) is shown in Fig. [3.16](#533412_1_En_3_Chapter.xhtml_Fig16). For example, mis-tagging of (1) NN by JJ is 7.56%, (2) NNP by NN is 5.23%, and (3) JJ by NN is 4.35%. Hence, mistaking NN by JJ is occurred more often than JJ by NN in English texts but it may vary in other foreign languages.![](images/533412_1_En_3_Chapter/533412_1_En_3_Fig16_HTML.png)

Fig. 3.16

Confusion matrix from HMM of The Adventures of Sherlock Holmes

### 3.7.1 How Good Is an POS Tagging Algorithm?

A satisfied POS tagging algorithm depends on the maximum performance it can achieve. It must be realistic, naturally the higher the better but there are limitations. For instance, a POS Tagging system with over 90% accuracy should be considered satisfactory. But how to define satisfactory? E.g. (1) a speech dialogue system 97% assigns a correct meaning to user’s input is satisfactory because ambiguity often occurred in noisy backgrounds with incorrect pronunciations; or (2) an OCR system determines 97% words correctly is satisfactory. Hence, it depends on scenario, environment, complexity, domain problems, and applications to achieve.

Exercises

1.  3.1

    What is Part-of-Speech (POS)? How it is critical for NLP systems/applications implementation?

2.  3.2

    State and explain NINE basic types of POS in English Language. For each POS type, give an example for illustration.

3.  3.3

    What is POS Tagging in NLP? How is it important to NLP systems/applications implementation? Give two examples of NLP systems/applications for illustration.

4.  3.4

    State and explain THREE types of POS Tagging methods in NLP.

5.  3.5

    What is PENN Treebank tagset? Perform POS Tagging for the following sentences/utterance using PENN Treebank tagset.

    *[3.47]* *POS tagging* *is a very interesting topic*.

    *[3.48] It is not difficult to learn PENN Treebank tagset provided that we have sufficient examples*.

6.  3.6

    What is *Natural Language Understanding* *(NLU)*? State and explain FIVE major components of NLU in NLP.

7.  3.7

    Why *semantic meaning* is an important factor in POS tagging? Give two examples to support your answer.

8.  3.8

    What is *ambiguous* in POS tags? Give two examples word with three and four ambiguous of POS tags.

9.  3.9

    What is Rule-based approach in POS Tagging? Give an example of POS tagging rule to illustrate how it works.

10.  3.10

    What is Stochastic-based approach in POS Tagging? Give a live example to explain how *word frequency* and *tag sequences frequency* are applied for POS tagging.

11.  3.11

    State and explain Transformation-based Learning (TBL). Give a live example to support your answer.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_4](https://doi.org/10.1007/978-981-99-1999-4_4)

# 4. Syntax and Parsing

Raymond S. T. Lee^([1](#533412_1_En_4_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 4.1 Introduction and Motivation

This chapter will explore syntax analysis and introduce different types of constituents in English language followed by the main concept of context-free grammar (CFG) and CFG parsing. We will also study different major parsing techniques, including lexical and probabilistic parsing with live examples for illustration.

Linguistic and grammatical aspects are addressed in NLP to identify patterns that govern the creation of language sentences like English. They include the investigation of *Part-of-Speech* *(POS)* mentioned in Chap. [3](#533412_1_En_3_Chapter.xhtml) and *grammatic rules* to create sentences/utterances with *syntactic rules*. These syntactic rules relied on effective computational procedures such as rule-based, stochastic-based, techniques and machine learning to deal with language syntax (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Gorrell [2006](#533412_1_En_4_Chapter.xhtml_CR9)).

Another motivation is to study syntax and parsing methods or algorithms so that they can fall into an automatic system like forming a parser to understand syntactic structure during the construction process. Figure [4.1](#533412_1_En_4_Chapter.xhtml_Fig1) illustrates the relationship between grammar, syntax, and corresponding parse tree of a sentence/utterance with four tokens: *Tom pushed the car*. Syntax level analysis is to analyze structure and the relationship between tokens to create a parse tree accordingly.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig1_HTML.png)

Fig. 4.1

Grammar, syntax, and parse tree

## 4.2 Syntax Analysis

### 4.2.1 What Is Syntax

*Syntax* can be considered as the rules that manage group of words are combined to create phrases, clauses, and sentences/utterances in linguistics (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_1_En_4_Chapter.xhtml_CR4)). The term *syntax* come from Greek word *σύνταξη* meaning *arrange words togetherness*. *Syntax* provides a proper and organized way to form meaningful phrase or sentence. It is a vital tool in technical writing and sentence construction.

The fact is all native speakers learn proper syntax of their mother languages by nature. The complexity sentences by a writer or speaker create formal or informal level, or phrase and clauses presentation to audiences.

*Syntax* can be considered as the proper ordering of word tokens in written/spoken sentences/utterances so that computer systems can understand how to process these tokens without knowing the exact meaning from NLP perspective.

### 4.2.2 Syntactic Rules

POS in English often follows patterns orders in sentences and clauses (Khanam [2022](#533412_1_En_4_Chapter.xhtml_CR11); Jurafsky et al. [1999](#533412_1_En_4_Chapter.xhtml_CR12)). For instance, compound sentences are combined by conjunctions like *and, or, with* or multiple adjectives transformation of the same noun based on order(s) according to their classes, e.g. [4.1] *The big black dog*.

Syntactic rules also described to assist language parts make sense. For example, sentences/utterances in English usually begin with a subject followed by a *predicate* (i.e. a verb in the simplest form) and an object or a complement to show what’s acted upon, e.g. [4.2] *Jack chased the dog* is a typical sentence with a *subject-verb-object* pattern of syntactic rule in English. However, [4.3] *Jack quickly chased the dog at lush green field* contains adverbs and adjectives to take their places in front of the sentence transformation *(quickly chased, lush green field)* with informative description.

### 4.2.3 Common Syntactic Patterns

There are seven common syntactic patterns:

1.  1.

    Subject → Verb

    For example: [4.4] *The cat meowed.*

    This syntactic pattern is a standardized pattern containing only minimum subject and verb requirements. The topic always comes first in usual situation.

2.  2.

    Subject → Verb → Direct Object

    For example: [4.5] *The cat plays the ball.*

    When verb is transitive with a direct object, the direct object usually goes after the verb in this syntactic pattern.

3.  3.

    Subject → Verb → Subject Complement

    For example: [4.6] *The cat is playful.*

    Subject complement usually goes after the verb in this syntactic pattern. Linking verbs such as *be, is, like* or *seem* are usually used with subject complement.

4.  4.

    Subject → Verb → Adverbial Complement

    For example: [4.7] *The cat paced slowly.*

    Adverbial complement usually goes after the verb like previous case (3).

5.  5.

    Subject → Verb → Indirect Object → Direct Object

    For example: [4.8] *The cat gave me the ball.*

    This syntactic pattern contains direct and indirect objects. Direct object usually goes after indirect object and the indirect object usually goes right after verb. For example, [4.8] can be rephrased as [4.9] *The cat gave the ball to me*.

6.  6.

    Subject → Verb → Direct Object → Direct Complement

    For example: [4.10] *The cat made the ball dirty.*

    Object complement usually goes after direct object and the direct object is usually followed by verb in this syntactic pattern.

7.  7.

    Subject → Verb → Direct Object → Adverbial Complement

    For example: [4.11] *The cat perked its ears up.*

    *up* is the adverbial complement to describe how the cat behaves. Direct complement is replaced by adverbial complement like previous case (6).

### 4.2.4 Importance of Syntax and Parsing in NLP

There are five major components in NLU as recalled in Fig. [4.2](#533412_1_En_4_Chapter.xhtml_Fig2), *syntax and parsing* components have central roles to link up natural language with its syntactic structure prior understanding its semantic or embedded (discourse pragmatic) meanings in NLP (Allen [1994](#533412_1_En_4_Chapter.xhtml_CR2); Eisenstein [2019](#533412_1_En_4_Chapter.xhtml_CR7)). It is the first tier to analyze whether sentences/utterances make sense or not. In other words, if a sentence/utterance or dialog has syntactic error, *e.g. Jack buys* (buys what?), it will not make sense, let alone to study semantic meaning.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig2_HTML.png)

Fig. 4.2

Major components in NLU

Syntax and parsing are sole process beneficial to:

1.  1.

    Check grammar by word-processing applications such as Microsoft Word.

2.  2.

    Speech recognizer at human speech real-time syntactic level in noisy environment.

It has significance in high-level NLP applications such as machine translation and Q&A chatbot systems.

## 4.3 Types of Constituents in Sentences

### 4.3.1 What Is Constituent?

A *constituent* is considered as the linguistic component of a language (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_1_En_4_Chapter.xhtml_CR4)). For example, words or phrases that combine into a sentence/utterance are constituents. It can be a word, morpheme, clause, or phrase. Parsing is a kind of sentence analysis to identify the subject or predicate with different POS and parse sentences/utterances into corresponding constituents, e.g. There are several ways to describe the cat in Fig. [4.3](#533412_1_En_4_Chapter.xhtml_Fig3).

*   [4.12] *The milky cat with long tail (as a* *constituent* *of a clause) is meowing*.

![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig3_HTML.jpg)

Fig. 4.3

The milky cat with long tail is meowing (Tuchong [2022](#533412_1_En_4_Chapter.xhtml_CR13))

A single pronoun *it* to replace the identified constituent. This makes sense as it described the milky cat with long tail is meowing, *it is meowing*, or a name to the cat *Coco*, like:

*   [4.13] *Coco is meowing* or

*   [4.14] *Coco with long tail is meowing.*

which means a word or phrase form can be replaced by a simple token, or complex constituents with additional description:

*   [4.15] *The milky cat with long tail is meowing in the late afternoon.*

*   [4.16] *The milky cat with long tail is meowing the late afternoon while Jack is asleep*.

Constituents can also be a *time unit* with usage variations instead of an object unit in noun phrase (NP), they are syntactically acceptable, but some are not:

*   [4.17] *Jane wants to go to Greece* *late this winter.*

*   [4.18] *Late this winter* *Jane wants to go to Greece.*

*   [4.19] *Jane wants* *late this winter* *to go to Greece.*

It makes sense wherever the location of *late this winter* as it is a constituent describing a particular time in syntax, but there are syntactic errors as below:

*   [4.20] *Late* *Jane wants to go to Greece* *this winter.*

    – Cannot separate time unit into two parts.

*   [4.21] *Jane wants* *late* *to go to Greece* *this winter.*

    – Senseless meaning

*   [4.22] *The* *late this winter* *Jane wants to Greece.*

    – Incorrect syntactic pattern

### 4.3.2 Kinds of Constituents

Constituents exist in every sentence, phrase, and clause. Every sentence, in other words, is constructed by the combination of all these components into meaningful sentences/utterances (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_1_En_4_Chapter.xhtml_CR4)). The commonly used constituent types include: (1) *noun phrase*, (2) *verb phrase,* and 3) *preposition phrase*. For instance:

*   [4.23] *My cat Coco scratches the UPS courier on the table.*

    – These constituents are made up of noun phrase (*my cat Coco*), predicate and verb phrase *(scratches the UPS courier on the table)*.

### 4.3.3 Noun-Phrase (NP)

An NP consists of a noun and its modifiers. Modifiers that go before the noun such as adjectives, articles, participles, possessive nouns, or possessive pronouns; or go after the noun such as adjective clauses, participle phrases, or prepositional phrases. For example, in [4.23] *My cat Coco* is a NP consists of determiner (DT) *My* + noun (NN) *cat* + proper noun (NNP) *Coco*.

There are other NPs appear as objects of prepositions or objects of verbs:

*   [4.24] *The milky cat with long tail* *is meowing.*

*   [4.25] *Very few cats* *wore a collar.*

*   [4.26] *The long tail* *is brought to room.*

*   [4.27] *Many places* *hear meowing.*

*   [4.28] *A cat with a long tail and a collar* *is meowing.*

*   [4.29] *Jane* *saw so many cats in the room.*

### 4.3.4 Verb-Phrase (VP)

A *VerbPhrase* *(VP)* consists of a main verb followed by other linking verbs or modifiers that act as a sentence’s verb. Modifiers in VP are words that can change, adapt, limit, expand, or help to define a certain word in a sentence. They are usually auxiliary verbs such as *is, has, am, and are* that work with the main verb. A main verb in VP holds information about an event or activity being referred to, and auxiliary verbs add meaning by relating to time or aspect of the phrase.

There are nine common VP types:

1.  1.

    Singular main verb

    [4.30] *Jack catches a deer.*

2.  2.

    Auxiliary verb (to be) + main verb -ing form

    When the main verb is used in *-ing* form, e.g. *walking, talking*, it expresses a continuous aspect to show whether is in the past, present, or future.

    [4.31] *Jack is singing.*

3.  3.

    Auxiliary verb (have) + main verb (past participle form)

    When verb *to have* (i.e. have, has, had) and the main verb in past participle form.

    [4.32] *Jack has broken the vase.*

4.  4.

    Modal verb + main verb

    When a modal verb is combinedly used with a main verb, it includes things such as possibility, probability, ability, permission, and obligation. Examples of modal words include *must, shall, will, should, would, can, could, may, and might*.

    [4.33] *Jack will leave.*

5.  5.

    Auxiliary verb (have + been) + main verb (-ing form)

    When both continuous and perfect aspects are expressed, the continuous aspect comes from *-ing* verb and the perfect aspect comes from auxiliary verb *have been*.

    [4.34] *Jack has been washing the car.*

6.  6.

    Auxiliary verb (to be) + main verb (past participle form)

    When a verb *to be* is combined with main verb in past participle form to express a passive voice. The passive voice is used to indicate an action is happening to the subject of sentence than the subject performing the action.

    [4.35] *The lunch was served.*

7.  7.

    Negative and interrogative verb phrases

    VP gets separated when sentences have negative or interrogative nature.

    [4.36] *Jack is not answering the exam questions.*

8.  8.

    Emphasize verb phrases

    Use auxiliary verbs, e.g. *do, does, did* to emphasize a sentence.

    [4.37] *Jack did enjoy the vacation.*

9.  9.

    Composite VP

    When it consists of other VP or NP

    [4.38] *My cat Coco scratches the UPS courier on the table.*

    – *Scratch* is the main verb in VP to describe action/event happens to object *UPS courier*, *on the table* is auxiliary information to further explain the event. It still makes sense with/without it. It includes *scratch* VP + *UPS courier* NP + *on the table* PP.

### 4.3.5 Complexity on Simple Constituents

Single word constituents are POS studied in Chap. [3](#533412_1_En_3_Chapter.xhtml), types of single word constituent types depend on tagset sizes. There are other complex design decisions:

*   [4.39] *Jane bought the* *big red* *handbag* ☑ vs.

*   [4.40] *Jane bought the* *red big* *handbag* ☒

Although there are two POS correct syntactic meanings but incorrect syntax, e.g. *red* before *big*. There are also incomplete simple constituent types.

*   [4.41] *The cat with a long tail meowing a collar.* ☒

    – Does not make sense although NP is correct, *collar* is an incorrect description.

*   [4.42] *Jane imagined a cat with a long tail.* ☑

*   [4.43] *Jane decided to go.* ☑

    – Both make sense without further description in syntactic structure.

*   [4.44] *Jane decided a cat with a long tail.* ☒

    – Does not make sense again in syntactic correctness.

*   [4.45] *Jane decided a cat with a long tail should be her next pet.* ☑

    – Syntactic correct although the sentence structure is slightly complex.

*   [4.46] *Jane gave Lily some food.* ☑

    – Syntactic correct although most of the time it describes food.

*   [4.47] *Jane decided Lily some food.* ☒

    – Although syntactic structure is the same, but they have different designs to further describe food types and purposes.

### 4.3.6 Verb Phrase Subcategorization

There is universal pattern or structure to classify verbs in VPs. Subcategories represent the ability of lexical items (usually verbs) to recognize the existence and types of syntactic arguments they co-occur in linguistics (Brown and Miller [2020](#533412_1_En_4_Chapter.xhtml_CR4); Gorrell [2006](#533412_1_En_4_Chapter.xhtml_CR9)). Although traditional English grammar subcategorizes verbs into transitive and intransitive subcategories, modern English grammars distinguish over 100 subcategories. Subcategorization frames can be considered as a set of rules to generate syntactic structures out of the base form. There are five major frame rules as shown in Fig. [4.4](#533412_1_En_4_Chapter.xhtml_Fig4).

1.  1.

    VP with single verb as member

    [4.48] *He* *talks.* (VP → VB)

    [4.49] *I* *laugh.* (VP → VB)

2.  2.

    Verbal phrase requires a noun phrase (NP) as a specifier (VS)—intransitive verbs

    [4.50] *He* *finds a clue.* (VP → VB + NP)

    [4.51] *She* *sees Jack.* (VP → VB + NP)

3.  3.

    Verbal phrase requires a noun phrase (NP) as a specifier (VS) and a noun phrase (NP) as a complement (VC)—direct transitive verbs

    [4.52] *Please* *show me the map.* (VP → VB + NP + NP)

4.  4.

    Verbal phrase requires a noun phrase (NP) as a specifier (VS) and a prepositional phrase (PP) headed by *on* as a complement (VC)—indirect transitive verbs governing *on:*

    [4.53] *This ingredient can* *make six muffins depending on size.*

    (VP → VB + PP + NP)

5.  5.

    Verbal phrase requires a noun phrase (NP) as a specifier (VS), as a complement (VC), and a prepositional phrase headed by *to* as a complement (VC)—ditransitive verbs:

    [4.54] *Do you* *mean that I need to attend the exam?* (VP-VB + S)

![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig4_HTML.png)

Fig. 4.4

Examples of verbs with different frames of subcategorization in VP syntax

### 4.3.7 The Role of Lexicon in Parsing

A lexicon is the vocabulary of a language or branch of knowledge (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_1_En_4_Chapter.xhtml_CR4)), e.g. medical, computer science domain. It is a language’s inventory of lexemes in linguistics. The word lexicon derives from Greek word *λεξικόν* meaning *of or for words*.

Linguists believe that all human languages compose of two major components: (1) *lexicon* as the list of a language’s words and vocabulary and (2) *grammar* as the set of rules to allow words combinations into meaningful sentences.

Items within a lexicon are called *lexemes*, and groups of lexemes are called *lemmas*, often used to describe the size of a lexicon.

*Lexical analysis* is the process to understand what words mean, intuit contexts, and note the relationship of one word to others. It analyzes and converts the sequence of words into a list of lexical tokens. A program that performs such lexical analysis is called *tokenizer*, *lexer,* or *scanner*. A lexer is combined with a parser generally to analyze the syntax of sentences, texts, or dialogues.

The roles of lexicon in parsing are to:

1.  1.

    Treat as the starting point for POS tagging.

2.  2.

    Provide extra information such as subcategorization with frames and syntactic rules.

For verbs, lexicon refers to several types of subcategorizations such as *think* vs. *laugh.*

For adjectives:

*   [4.55] *Jack is angry with Sophia* vs. [4.56] *Jack is angry at Sophia*.

*   [4.57] *Jack is mad at Sophia* vs. [4.58] *Jack is mad with Sophia.* ☒

There are patterns and rules. Both are correct for [4.55] and [4.56] , but for the verb *mad*, [4.57] is correct while incorrect for [4.58] which means subcategorization is acceptable for some pattern but not only on syntax.

For nouns: [4.59] *Janet has a passion for classical music* vs. [4.60] *Janet has an interest in classical music*.

They have different patterns of syntactic rules.

### 4.3.8 Recursion in Grammar Rules

English sentences can be very large and complex in structure. A concise sentence usually consists of limited set of constituent types, i.e. NP, VP, and PP to recursion and construct grammar rules as follows:

*   S → NP VP [4.61] *My good friend Jack buys a flat.*

*   VP → V NP [4.62] *buys a flat.*

*   NP → NP PP [4.63] *My good friend.*

*   NP → NP S [4.64] *The boy who come early today won the game.*

*   PP → prep NP [4.65] *The cupcake with sprinkles is yours*.

## 4.4 Context-Free Grammar (CFG)

### 4.4.1 What Is Context-Free Language (CFL)?

Context-free language (CFL) is a superset of *Regular Language* *(RL)* generated by context-free grammar (CFG) which means every RL is a CFL but not all CFL is a RL (Eisenstein [2019](#533412_1_En_4_Chapter.xhtml_CR7); Jurafsky et al. [1999](#533412_1_En_4_Chapter.xhtml_CR12)). In short, CFL is:

1.  1.

    Recursively enumerable language as superset of language model

2.  2.

    Context-sensitive language, a subset of recursively enumerable language

3.  3.

    Subsets of context-sensitive language.

The four levels of human language are shown in Fig. [4.5](#533412_1_En_4_Chapter.xhtml_Fig5).![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig5_HTML.png)

Fig. 4.5

Level of languages

The set of all CFLs are identical to the set of languages accepted by pushdown automata, and RL is a CFL subset. An input language is accepted by a computational model if it runs through the model and ends in an acceptable final state, most arithmetic expressions generated by context-free grammar (CFG) is CFL.

CFL is closed in a specific operation if applying a CFL language operation on its results. These operations include union, concatenation, Kleene closure, substitution, prefix, cycle, reversal, quotient, union, intersection, difference with RL, and homomorphism. CFL and CFG have NLP and computer language designs in computer science and linguistics.

### 4.4.2 What Is Context-Free Grammar (CFG)?

CFG is to describe CFL as a set of recursive rules for generating string patterns, because the application of production rules in a grammar is context-independent, meaning they do not depend on other symbols with the rules (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_1_En_4_Chapter.xhtml_CR4)).

CFG is commonly applied in linguists and compiler design to describe programming languages and parsers that can be created automatically.

### 4.4.3 Major Components of CFG

CFG consists of four major components (Bender [2013](#533412_1_En_4_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_1_En_4_Chapter.xhtml_CR12)):

1.  1.

    A set of nonterminal symbols N are placeholders for patterns of terminal symbols created by nonterminal symbols. These symbols usually located at the LHS (left-hand-side) of production rules (P). The strings generated by CFG usually consist of symbols only from nonterminal symbols.

2.  2.

    A set of terminal symbols *Σ* (disjoint from N) are characters appear in strings generated by grammar. Terminal symbols usually located only at RHS (right-hand-side) of production rules (P).

3.  3.

    A set of production rules *P*: *A → α*,where *A* is a nonterminal symbol and *α* is a string of symbols from the infinite set of strings (*Σ* ∪ N).

4.  4.

    A designated start symbol *S* is a start symbol of the sentence/utterance.

*Σ* is a set of POS and N is the set of constituent types, i.e. NP, VP, and PP mentioned in Chap. [3](#533412_1_En_3_Chapter.xhtml) and previous section, respectively.

### 4.4.4 Derivations Using CFG

The standard formulation of CFG is given by

Assume *L*[G] generated by grammar G is a set of strings composed of terminal symbols which is generated from *S*:![$$ {L}_{\mathrm{G}}=\left\{w|w\;\mathrm{is}\ \mathrm{in}\kern0.62em {\varSigma}^{\ast}\kern0.62em \mathrm{and}\;S\Rightarrow w\right\} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ1.png)(4.1)Let *Σ* be the set of POS, so CFG in Eq. ([4.1](#533412_1_En_4_Chapter.xhtml_Equ1)) can create grammar like this:![$$ \mathrm{N}\kern0.62em \mathrm{V}\kern0.62em \det\;\mathrm{N} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ2.png)(4.2)The definition of CFG is given by![$$ {L}_{\mathrm{G}}=\left\{\begin{array}{l}s \mid w\;\mathrm{is}\ \mathrm{in}\;{\varSigma}^{\ast}\;\mathrm{and}\;S\Rightarrow w\;\mathrm{and}\;s\;\mathrm{can}\;\mathrm{be}\;\mathrm{derived}\ \mathrm{from}\;w\;\mathrm{by}\;\mathrm{substituting}\ \\ {}\mathrm{words}\ \mathrm{for}\;\mathrm{POS}\;\mathrm{as}\;\mathrm{licensed}\;\mathrm{by}\;\mathrm{the}\ \mathrm{lexicon}\end{array}\right\} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ3.png)(4.3)This definition can generate numerous productions like this format:![$$ \mathrm{S}\to \mathrm{NP}\;\mathrm{VP} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ4.png)(4.4)Equation ([4.4](#533412_1_En_4_Chapter.xhtml_Equ4)) is the most basic grammar rule where a sentence is generated from a NP and a VP that can be further decomposed recursively as shown in Fig. [4.6](#533412_1_En_4_Chapter.xhtml_Fig6).![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig6_HTML.png)

Fig. 4.6

CFG rules and corresponding parse tree for sentence [4.66] *Jane plays the piano*

It shows CFG rules and its corresponding parse tree for sentence/utterance [4.66] *Jane plays the piano*. There are four tokens in this sentence/utterance to form a well-defined syntactic structure generated by NP and VP. NP can be designated to a name pointed to token *Jane*, and for VP, is decomposed into verb or NP as shown in four production rules shown in the top left corner at Fig. [4.6](#533412_1_En_4_Chapter.xhtml_Fig6). In this case, verb is pointed to *plays,* NP can be decomposed into a determiner and a noun pointed to *the* and *piano,* respectively.

## 4.5 CFG Parsing

There are three CFG parsing levels: (1) morphological, (2) phonological, and (3) syntactic (Grune and Jacob [2007](#533412_1_En_4_Chapter.xhtml_CR10); Jurafsky et al. [1999](#533412_1_En_4_Chapter.xhtml_CR12)).

### 4.5.1 Morphological Parsing

*Morphological parsing* is the initial level to determine morphemes of a word being constructed. For example, a morphological parser can reveal that the word *mice* is the plural form of noun stem *mouse*, while *cats* is the plural form of noun stem *cat*. Given the string *cats* as input, the morphological parser will interpret *cats* as *cat* N PL. By using FSA (Finite State Automata), FST (Finite State Transducer), a morphological parser can produce an output with their stems and modifiers.

Originally, FST is generated by algorithmic parsing of word source such as a complete dictionary with modifier markups but can be realized by recurrent neural networks with training corpus upon advancement in machine learning and artificial neural networks.

### 4.5.2 Phonological Parsing

*Phonological parsing* is the second level using the sounds of a language, i.e. phonemes to process sentences/utterances (Wagner and Torgesen [1987](#533412_1_En_4_Chapter.xhtml_CR14)).

Phonological processing includes (1) awareness, (2) working memory, and (3) phonological retrieval. All three components are important to speech production and written language skills development. Hence, it is necessary to observe children’s spoken and written language development with phonological processing difficulties.

Phonological parsing is to interpret sounds into words and phrases to generate parser.

### 4.5.3 Syntactic Parsing

*Syntactic parsing* is the third level to identify relevant components and correct grammar of a sentence. Abstract meaning representation is assigned to define legal strings of a language like CFG without recognizing the structure.

Parsing algorithms are applied to analyze sentences/utterances within language and assign appropriate syntactic structures into them. Parse trees are useful to study grammar, semantic analysis, machine translation, speech recognition, Q&A chatbots in NLP.

### 4.5.4 Parsing as a Kind of Tree Searching

*Syntactic parsing* can be considered as search within a set of parse trees, its main purpose is to identify the right path and space through automation in an FSA system structure.

CFG is a process to determine the right parse tree among all possible options. If there is more than one possible parse tree, stochastic method (or other machine learning methods) will be applied to locate a probable one. In other words, it is a process to identify search space defined by grammatical rules so that their constraints can become inputs to perform automatic parsing and study grammars.

### 4.5.5 CFG for Fragment of English

English grammar and lexicon simplified domains are applied to reveal CFG rules in an example of musical instruments as shown in Fig. [4.7](#533412_1_En_4_Chapter.xhtml_Fig7). It consists of production rules from several categories S → NP VP, S → Aux NP VP, S → VP as well as production rules for NP, Nom, and VP with components Det, N, V, Prep, and PropN.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig7_HTML.png)

Fig. 4.7

A simplified example on English grammar and lexicon

### 4.5.6 Parse Tree for “Play the Piano” for Prior CFG

A parse tree of sentence/utterance [4.67] *play the piano* is shown in Fig. [4.8](#533412_1_En_4_Chapter.xhtml_Fig8)*.* It has three tokens *play—*Verb, *the—*Det, and *piano—*Noun to construct a parse tree from top node S to generate VP, VP to generate Verb and NP, and NP to decompose into Det Nom, and Nom to generate Noun.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig8_HTML.png)

Fig. 4.8

Parse tree for the simple sentence “Play the piano”

### 4.5.7 Top-Down Parser

There are (1) top-down and (2) bottom-up parser approaches to construct a parse tree. *Top-down parser* constructs from *rootnode* S down to *leavenodes* (words in the sentence/utterance). The first step is to identify all trees with root S, the next step is to expand all constituents in these trees based on the given production rules. The whole process is operated in level-by-level process until parse trees reach the leaves, i.e. POS tokens of the sentence/utterance. For candidate parse trees that cannot match the leave nodes, i.e. POS tokens are discarded and considered as failed parse tree(s). Figure [4.9](#533412_1_En_4_Chapter.xhtml_Fig9) shows first three-level construction all possible parse trees applying *Top-Down parser*.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig9_HTML.jpg)

Fig. 4.9

A three-level expansion of parse tree generation using top-down approach

It showed that the parse tree construction started from base level with S tag (root node). The second level has generated an additional layer with three possible production rules: S → NP & VP, S → Aux & NP & VP, and S → VP. The third level is complex because it has decomposed into three levels, S → NP & VP is the first variation to decompose into Det and Nom. NP is the second variation to decompose into PropN. It is noted that LHS is the expanded part for demonstration purpose, but both LHS and RHS are required expansion. S → Aux & NP & VP are the second variation where NP to decompose into Det & Nom, and a NP decompose into PropN. VP decomposition in the first four parse tree is not shown as they all failed to match the leave nodes except only the fifth case is correct to form a complete *play the piano* parse tree.

*Top-down approach* by CFG on terminals and nonterminals is shown in Fig. [4.10](#533412_1_En_4_Chapter.xhtml_Fig10). It showed rule 3 as the first one to apply and rule 2 for VP decomposed into V NP and V to decompose *play* and then NP to Det and Nom, rule 4 and rule 5 are Det points to *the*, and rule 6 Nom points to *an* and final rule points to end, and rule 7 points to *piano*. This will complete a top-down approach parsing with the fifth parse tree end-up as valid solution. Readers can base on these seven-step process to complete the construction of parse tree for the fifth case as an exercise.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig10_HTML.png)

Fig. 4.10

CFG rules and terminal/nonterminal nodes being used with top-down approach parsing

### 4.5.8 Bottom-Up Parser

*Bottom-up parser,* however, starts from token words of the sentences/utterances to construct parser tree upward by applying the same set of production rules and try to generate from right-hand-side (RHS) of the production rule in reverse order. In example [4.67] *play the piano* has two variations to start in which the word *play* can be considered either as a noun (N) or a verb (V). So, there are two options: one with the *play the piano* as N Det or as V Det N. Since this approach cannot indicate which one is the correct option so the parsing operation will continue to grow until they can reach the root node S, and if they cannot match the root node, the tree(s) will be discarded.

Figure [4.11](#533412_1_En_4_Chapter.xhtml_Fig11) shows the first three-level expansion of a parse tree using *bottom-up approach*. So, in this case *play the piano* has two variations either play is N or V. There are two parts one is *play* consider as N and other as V from base level. So, at second level is to further expand the line pointed to *play* and tried to expand N pointed to play into N in the first case. In second case is to further expand N pointed to Nom in second layer. In the third level, second case is further expanded into two options, one is Nom → V and the other is VP → V & NP, NP → Det & Nom, and further up to S → VP to complete the whole parsing, in which other two parse tree options endedup with invalid parsing as shown in Fig. [4.11](#533412_1_En_4_Chapter.xhtml_Fig11).![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig11_HTML.png)

Fig. 4.11

A three-level expansion of parse tree generation using bottom-up approach

Figure [4.12](#533412_1_En_4_Chapter.xhtml_Fig12) shows CFG rules for terminal and nonterminal nodes applying bottom-up approach parsing. Again, it consists of seven steps. Rule 1 is V pointed to *play*, rule 2 is Det pointed to *the*, rule 3 is N pointed to *piano*, rule 4 is Nom pointed to N, rule 5 is NP pointed to Det & Nom, rule 6 is VP pointed to NP, and rule 7 is S point to VP to complete the whole parse tree until it can finally match the root/source node S.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig12_HTML.png)

Fig. 4.12

CFG rules and terminal/nonterminal nodes being used with bottom-up approach parsing

### 4.5.9 Control of Parsing

Although both top-down and bottom-up parsing are straightforward, the control of parsing is still needed to consider (1) which node that need to expand first and (2) select grammatical rules sequence wisely to save time as most of the parse tree generation are dead-end and wastage of resources.

### 4.5.10 Pros and Cons of Top-Down vs. Bottom-Up Parsing

#### 4.5.10.1 Top-Down Parsing Approach

##### Pros

Since it starts from root/source node S, it can always generate a correct parse tree unless the sentence has a syntactic error. In other words, it never explores the parse that will not end up to root/source node S which means it will always find a solution.

##### Cons

This approach does not consider final word/token tags during parsing from the very beginning, it will waste a lot of time to generate tree(s) that may be totally unrelated to the correct result. *play* should parse as V instead of N as shown in Fig. [4.9](#533412_1_En_4_Chapter.xhtml_Fig9), this approach showed that all first fourth parts of parse tree using *play* as N are invalid and waste of time to parse tree generation.

#### 4.5.10.2 Bottom-Up Parsing Approach

##### Pros

Since it starts from sentence tokens/POS, it can always generate parse tree with all tokens/POS in the sentence considered and reduced time on rules unrelated to these tokens which means it can sort out problems occurred in top-down approach for all production rules without POS tags.

##### Cons

This approach may often end up with broken tree(s) that cannot match the root node S to complete parse tree as it starts from leave node instead of root/source node S. It makes sense because although there are many ways to match production rules, the variations of most parse trees are syntactic incorrect so they cannot match the root/source node S. All parse trees in Fig. [4.11](#533412_1_En_4_Chapter.xhtml_Fig11) showed that except the last one (also the correct one), others ended up with broken trees and failed to match the root/source node S again wasted time to parse tree generation.

Let us look at lexicalized and probabilistic parsing as alternative.

## 4.6 Lexical and Probabilistic Parsing

### 4.6.1 Why Using Probabilities in Parsing?

There are two reasons using probabilities parsing (Eisenstein [2019](#533412_1_En_4_Chapter.xhtml_CR7); Jurafsky et al. [1999](#533412_1_En_4_Chapter.xhtml_CR12)): (1) resolve ambiguity and (2) word prediction in voice recognition. For instance:

*   [4.68] *I saw Jane with the telescope.* (Jane with telescope or I use telescope to see Jane?)

*   [4.69] *I saw the Great Pyramid flying over Giza plateau* vs.

*   [4.70] *I saw UFO flying over Giza plateau*

Although both situations have pragmatic problems in which [4.69] is incorrect because Great Pyramid is an unmovable architecture. It can be solved using probabilities in parsing from a large corpus and knowledge base (KB) to identify the frequencies of a particular term or constituent is used correctly without pragmatical analysis.

For example, in voice recognition:

*   [4.71] *Jack has to go* vs.

*   [4.72] *Jack half to go* vs.

*   [4.73] *If way thought Jack wood go*

Note: when analyzing N-gram probabilities in Chapter [2](#533412_1_En_2_Chapter.xhtml) on N-gram Language Model, *I have*, *I should*, *I would* usage and bigram probabilities from *The Adventures of Sherlock Holmes*, they provided directions for one that is more probable and used frequently instead of understanding their exact semantic or pragmatic meanings. So, such probabilistic method can also be applied to parsing.

### 4.6.2 Semantics with Parsing

The following examples show how semantic meanings (Bunt et al. [2013](#533412_1_En_4_Chapter.xhtml_CR5); Goddard [1998](#533412_1_En_4_Chapter.xhtml_CR8)) affect/determine the validness of sentence/utterance in parsing:

*   [4.74] *Jack drew one card from a desk* [?] vs.

*   [4.75] *Jack drew one card from a deck.*

*   Note: *drew* → *deck* is clearly a semantic concern.

*   [4.76] *I saw the Great Pyramid flying over Giza plateau*. [?] vs.

*   [4.77] *I saw a UFO flying over Giza plateau*.

*   Note: movable vs. unmovable objects.

*   [4.78] *The workers dumped sacks into a pin*. [?] vs.

*   [4.79] *The workers dumped sacks into a bin*.

*   Note: *dump* looks for a locative complement.

*   [4.80] *Tom hit the ball with the pen*. [?] vs.

*   [4.81] *Tom hit the ball with the bat*.

*   Note: which object can use to hit the ball?

*   [4.82] *Visiting relatives can be boring*. [?] vs.

*   [4.83] *Visiting museums can be boring*.

Note: Visiting relatives are genuinely ambiguous. Visiting museums are evident as only animate bodies can visit. There is no need for abstraction with enough data, in other words, sufficient large corpus, databank, or dialogue databank can sort out ambiguity problems to work out correct syntax with semantic meaning in many cases.

There are two classical approaches to add semantics into parsing: (1) cascade systems to construct all parses and use semantics for rating tedious and complex; (2) do semantics incrementally.

A modern approach is to forget the meaning and only based on KB and corpus. If a corpus contains sufficient sentences and knowledge, facts about meaning emerge in the probability of observed sentences themselves. It is modern because constructing world models are harder than early researchers realized but there are huge text corpora to construct useful statistics. Here comes lexical and probabilistic approach of parsing.

### 4.6.3 What Is PCFG?

*A probabilistic* *context-free grammar* *(**PCFG**)* is a context-free grammar that associates each of its production rule with a probability. It creates the same set of parses for a test that traditional CFG performs but assigns a probability value to each parse. In other words, the probability of a parse generated by a PCFG is the product of probability’s rules.

The general format of PCFG production rule is given by![$$ A\to \beta \left[p\right] $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ5.png)(4.5)Another way to interpret it as:![$$ P\left(A\to \beta |A\right) $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ6.png)(4.6)

Note: the sum of all probabilities of rules with LHS A must be 1.

PCFG extends CFG like how Markov models extend regular grammars. Each production rule is assigned with a probability. The probability of a parse is the product of probabilities of productions used in that derivation. These probabilities can be regarded as parameters of the model, and for large NLP problems it is convenient to learn these parameters via machine learning methods. A probabilistic grammar’s validity is constrained by context of its training dataset.

An efficient PCFG design must weigh scalability, generality factors and issues such as grammar ambiguity must be resolved to improve system performance.

### 4.6.4 A Simple Example of PCFG

This section used sentences/utterances [4.84] *buy coffee from Starbucks* as example to illustrate how PCFG works. It has simple CFG rules and probabilities in a segment of an AI chatbot dialogue for food ordering at campus as shown in Fig. [4.13](#533412_1_En_4_Chapter.xhtml_Fig13).![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig13_HTML.png)

Fig. 4.13

Sample CFG rules and their probabilities in AI Chatbot dialogues (food ordering at campus)

The probability of each production rule type must sum up to 1 is one of the most important basic criteria of PCFG as shown. For instance, three production rules of S: S → NP VP (0.82), S → Aux NP VP (0.12) and S → VP (0.06) must sum-up to 1\. It is the same as other production rules for NP, Nom, VP, Det, N, V, Aux, Proper-N, and Pronoun. Of course, if the corpus is very large, some of these probability values will be very small, just like N-gram probability evaluation discussed in Chap. [2](#533412_1_En_2_Chapter.xhtml).

It can apply either top-down parser or bottom-up parser approach to generate parse tree with the following PCFG probability evaluation scheme:![$$ P(T)=\prod \limits_{n\in T}p\left(r(n)\right) $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ7.png)(4.7)where *p(r(n))* is the probability that rule *r* will be applied to expand the nonterminal *n*.

So, what required to achieve is

![$$ \hat{T}(S)={\displaystyle \begin{array}{c}\arg \max P(T)\\ {}T\in \tau (S)\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ8.png)(4.8)where *τ*(*S*) denotes the set of all possible parses for *S*.Figure [4.14](#533412_1_En_4_Chapter.xhtml_Fig14) depicts different meanings and two parse trees for utterances [4.85] *can you buy Starbucks coffee?* The first interpretation regards *Starbucks* and *coffee* are two standalone NPs with equal significance. The second interpretation is to combine *Starbucks* and *coffee* into a single NP constituent which is a brand name, in this case, *can you buy Starbucks coffee* can interpret to buy coffee or non-coffee items. Hence, parse tree probability calculation is also different.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig14_HTML.png)

Fig. 4.14

Two possible parse trees for utterance “Can you buy Starbucks coffee”?

Figure [4.15](#533412_1_En_4_Chapter.xhtml_Fig15) shows all CFG rules and associated probabilities of these two parse trees. So, PCFG probabilities for parse trees 1 and 2 are![$$ {\displaystyle \begin{array}{ll}P\left({\mathrm{PT}}_1\right)&amp; =0.12\times 0.36\times 0.06\times 0.06\times 0.37\times 0.72\times 0.43\times 0.36\times 0.41\times 0.63\times 0.75\\ {}&amp; =1.242\times {10}^{-6}\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equa.png)![$$ {\displaystyle \begin{array}{ll}P\left({\mathrm{PT}}_2\right)&amp; =0.12\times 0.36\times 0.36\times 0.06\times 0.05\times 0.72\times 0.43\times 0.36\times 0.41\times 0.63\times 0.75\\ {}&amp; =1.007\times {10}^{-6}\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equb.png)![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig15_HTML.png)

Fig. 4.15

CFG rules and associated probabilities for two possible parse trees PT1 vs. PT2

CFG probability algorithm parse tree 1 has a high probability. In other words, it is more possible the meaning is to buy coffee other than buy other things from Starbucks. It also shows an efficient solution to differentiate which parse tree is more probable, when there are ambiguities in two or more parse trees provided with sufficient lexical probabilities and corpus to calculate probabilities.

### 4.6.5 Using Probabilities for Language Modeling

*Probability parsing* can be considered as the integration of N-gram probability concept with parse tree formation. Since there are few grammar rules than word sequence for N-gram generation, applying this calculation method one can calculate results efficiently instead of N-gram frequencies regardless of syntactic meaning and rules.

Based on this method, the probability of *S* is the sum of probabilities of all possible parses given by![$$ P(S)=\sum \limits_{T\in \tau (S)}P(T) $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ9.png)(4.9)against N-gram probability calculation with Markov model.![$$ P(S)=P\left({w}_1\right)\ast P\left({w}_2|{w}_1\right)\ast P\left({w}_3|{w}_1{w}_2\right)\ast P\left({w}_4|{w}_1{w}_2{w}_3\right)\dots $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ10.png)(4.10)

### 4.6.6 Limitations for PCFG

In many situations, it is adequate to know that one rule is used more frequently than another, e.g.

[4.86] *Can you buy Starbucks coffee*? vs. [4.87] *Can you buy KFC coffee*?

But often it matters what the context is.

For example:![$$ {\displaystyle \begin{array}{ll}\mathrm{S}\to \mathrm{NP}\;\mathrm{VP}&amp; \\ {}\mathrm{NP}\to \mathrm{Pronoun}&amp; \left[0.80\right]\\ {}\mathrm{NP}\to \mathrm{LexNP}&amp; \left[0.20\right]\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ11.png)(4.11)For example, when NP is the subject, the probability of a pronoun may be higher at 0.91\. When NP is the direct object, the probability of a pronoun may be lower at 0.34 which means it depends on NP position in a sentence/utterance. In other words, the probabilities also often depend on lexical options as shown in the following examples:

*   [4.88] *I saw the Great Pyramid flying over Giza Plateau*. vs.

*   [4.89] *I saw a UFO flying over Giza Plateau*.

*   [4.90] *Farmer dumped sacks in the bin*. vs.

*   [4.91] *Farmer dumped sacks of apples*.

*   [4.92] *Jack hit the ball with the bag*. vs.

*   [4.93] *Jack hit the ball with the bat.*

*   [4.94] *Visiting relatives can be boring*. vs.

*   [4.95] *Visiting museums can be boring*.

*   [4.96] *There were boys in park and girls* vs.

*   [4.97] *There were boys in park and shops*.

For instance, there are two interpretations of utterances [4.98] *boys in park and girls* as shown in Fig. [4.16](#533412_1_En_4_Chapter.xhtml_Fig16) showing their syntax ambiguities.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig16_HTML.png)

Fig. 4.16

Two interpretations of the utterance “boys in park and girls”

Figure [4.16](#533412_1_En_4_Chapter.xhtml_Fig16) shows two possible parse trees for utterance [4.98]. The first is *boys in park* is a noun clause with conjunction NP *girls*. The second is *park and girls* belong to a single NP with boys as single NP. Although structures are different but the mathematization result for two parse trees is identical which means CFG probability calculation cannot differentiate which is better or popular. How to fix this problem?

### 4.6.7 The Fix: Lexicalized Parsing

The lexicon can be considered as an estimation of a knowledge base (KB) a possible solution to the above ambiguous problem.

Figure [4.17](#533412_1_En_4_Chapter.xhtml_Fig17) shows [4.90] applying lexical parsing as example. Each constituent is a *head word,* i.e. S using *dumped* as *Head word*. NP and VP are signified by *farmer* and the other signified by head word *dumped* at second tier. From *farmer* it comes up with NNS *farmer*. VP from *dumped* because will come up with VBD, NP and PP and VDB is signified by *dumped* as head word and NP is *sack* and PP is *into*. So *sack* further decomposes in NNS which points to *sacks*, for PP to further decomposes into to P and NP into *bin*. This will provide information to further decomposition by combining keywords. So, for NP *bin* it will further decompose into *the* and *the bin* as head words for DT and NN, respectively.![](images/533412_1_En_4_Chapter/533412_1_En_4_Fig17_HTML.png)

Fig. 4.17

Lexical tree for the utterance “workers dumped sacks into a bin”

By adding lexical items with production rules:![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{sacks}\right)\;\mathrm{PP}\;\left(\mathrm{into}\right)=8\times {10}^{-10} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ12.png)(4.12)![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{cats}\right)\;\mathrm{PP}\;\left(\mathrm{into}\right)=1\times {10}^{-10} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ13.png)(4.13)![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{stones}\right)\;\mathrm{PP}\;\left(\mathrm{into}\right)=2\times {10}^{-10} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ14.png)(4.14)![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{sacks}\right)\;\mathrm{PP}\;\left(\mathrm{above}\right)=1\times {10}^{-12} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ15.png)(4.15)with lower probabilities means infrequency appeared in the corpus.This determination method is more efficient as compared with N-gram probability calculation, sample sentences/utterances such as:

*   [4.99] *The farmer dumped sacks of apples into a bin.* vs.

*   [4.100] *The famer dumped sacks of peaches into a bin.* vs.

*   [4.101] *The farmer dumped all the sacks of apples into a bin*.

But there will be situations that many lexical probabilities comeup with 0 values like N-gram probability evaluation.

A short-cut by considering the following lexical rule as replacement instead of considering the whole lexical rule such as Eq. ([4.12](#533412_1_En_4_Chapter.xhtml_Equ12)) can sort out this problem:![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\mathrm{NP}\;\mathrm{PP}\kern0.62em p\left(r(n)\kern0.5em |\kern0.5em n,\kern0.5em h(n)\right) $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ16.png)(4.16)By doing so, lexical probability of certain nodes *n* with heads *h* is considered based on two conditions: (1) syntactic type of node *n* and (2) head of node’s mother *h*(*m*(*n*)), so lexical rule of Eq. ([4.16](#533412_1_En_4_Chapter.xhtml_Equ16)) is split into the following:![$$ {\displaystyle \begin{array}{l}\mathrm{Given}\;P\left(h(n)={\mathrm{word}}_i|,\kern0.5em n|,\kern0.5em h\left(m(n)\right)\right)\\ {}\mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{PP}\left(\mathrm{into}\right),p=p1\\ {}\mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{PP}\left(\mathrm{of}\right),p=p2\\ {}\mathrm{NP}\left(\mathrm{sacks}\right)\to \mathrm{PP}\left(\mathrm{of}\right),p=p3\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ17.png)(4.17)Now the original lexical probability Eq. ([4.7](#533412_1_En_4_Chapter.xhtml_Equ7)) becomes![$$ P(T)=\prod \limits_{n\in T}p\left(r(n)|,\kern0.5em n|,\kern0.5em h(n)\right)\ast p\left(h(n)|,\kern0.5em n|,\kern0.5em h\left(m(n)\right)\right) $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ18.png)(4.18)Using Brown corpus as example, the probability of:![$$ {\displaystyle \begin{array}{l}p\left(\mathrm{VP}\to \mathrm{VBD}\;\mathrm{NP}\;\mathrm{PP}|,\kern0.5em \mathrm{VP}|,\kern0.5em \mathrm{dumped}\right)=0.67\\ {}p\left(\mathrm{VP}\right)\to \mathrm{VBD}\;\mathrm{NP}\mid \mathrm{VP},\kern0.5em \mathrm{dumped}\Big)=0.0\\ {}p\left(\mathrm{into}|,\kern0.5em \mathrm{PP}|,\kern0.5em \mathrm{dumped}\right)=0.22\\ {}p\left(\mathrm{into}|,\kern0.5em \mathrm{PP}|,\kern0.5em \mathrm{sacks}\right)=0\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ19.png)(4.19)parse contribution of this part to the total scores for two candidates will be![$$ {\displaystyle \begin{array}{ll}\left[\mathrm{dumped}\ \mathrm{into}\right]\;0.67\times 0.22&amp; =0.147\\ {}\left[\mathrm{sacks}\ \mathrm{into}\right]0\times 0&amp; =0\end{array}} $$](images/533412_1_En_4_Chapter/533412_1_En_4_Chapter_TeX_Equ20.png)(4.20)So, we should consider *dumped into* instead of *sacks into* in this case.Exercises

1.  4.1

    What is syntax and parsing in linguistic? Discuss why they are important in NLP?

2.  4.2

    What is syntactic rule? State and explain SEVEN commonly used syntactic patterns in English language, with an example each to illustrate.

3.  4.3

    Answer (4.2) by applying to other language such as Chinese, French, or Spanish. What is (are) the different of the syntactic rules between these two languages with example to illustrate.

4.  4.4

    What are constituents in English language? State and explain three commonly used English constituents, with an example each to illustrate how it works.

5.  4.5

    What is context-free grammar (CFG)? State and explain the importance of CFG in NLP.

6.  4.6

    State and explain FOUR major CFG components in NLP. Use an example sentence/utterance to illustrate.

7.  4.7

    What are TWO major types of CFG parsing scheme? Use an example sentence/utterance [4.102] *Jack just brought an iPhone from Apple store* to illustrate how these parsers work.

8.  4.8

    What is PCFG in NLP parsing? Use same example [4.102] *Jack just brought an iPhone from Apple store* to illustrate how it works. Compare with parsers used in (4.7), which one is better?

9.  4.9

    What are the advantages and limitations of PCFG in NLP parsing? Use some sample sentences/utterances to support your answers.

10.  4.10

    What is lexical parsing in NLP parsing? Discuss and explain how it works by using sample sentence [4.102] *Jack just brought an iPhone from Apple store* for illustration.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_5](https://doi.org/10.1007/978-981-99-1999-4_5)

# 5. Meaning Representation

Raymond S. T. Lee^([1](#533412_1_En_5_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 5.1 Introduction

The understanding of sentences/utterances in terms of structure, grammar, and the relationship between words using N-gram models or simple syntactic rules has hitherto studied, but not on actual meaning of sentences or different words in a sentence. This chapter will explore how to interpret *meaning* and scientific/logical methods to process meaning called *meaning representation*. It is difficult to interpret advance NLP analysis which involves semantic meaning, pragmatic meaning, and discourse in subsequent chapters without it. Let us start with meaning representations that amalgamate knowledge linguistic forms of real-world to the world of linguistics.

## 5.2 What Is Meaning?

*Language* is prodigious in recognizing humans encode or decode world description from experiences to ideas and interpret others’ opinions. It is natural but difficult to utter word strings that match the world into expressions. A way to enrich this activity is to transform essences that wish to convey into meaningful words, clauses, phrases, or sentences/utterances by verbal or written forms for others to listen, understand, inference, and even respond.

*Meaning* is the message to convey by words, phrases, and sentences/utterances with context in linguistics. It is also called *lexical* or *semantic meanings*. Prof. W Tecumseh Fitch described semantics meaning in *The Evolution of Language* (Fitch 2010) as a branch of language study that consistently related with philosophy. This is because the study of semantic meaning raises many fundamental philosophical problems that needed to be solved and explained by philosophers.

A good dictionary provides meaning explanation of a single word in details and many dictionaries on concept/language translation. Nevertheless, the meanings of sentences/utterances are not simply the combination of individual word’s meaning, but usually appeared as phrasal words with specific meanings at pragmatic level, e.g. [5.1] *off the wagon*.

*Semantic meaning* is the study of meaning assignment to minimal meaning-bearing elements to form complex and meaningful ideas. Some basic word groups may be aggregated in content relationship called *thematic groups*, and lexical or semantic fields related to *common sense* or *world knowledge,* e.g. the concept of *doctor* in English constitutes the lexical semantic field in two senses: a medical doctor, or a person with PhD title. Once the meaning of a word (word group) is decrypted or analyzed, reaction is formed as response to the event it represents. Words and their meanings are significant informational cues to understand languages. Further, a person’s life experience and cultural difference are relevant to linguistic meaning development in communication process.

## 5.3 Meaning Representations

This chapter will adopt similar approach as per *syntax* and *morphology analysis* (Bender [2013](#533412_1_En_5_Chapter.xhtml_CR1)) to create linguistics inputs representations and capture their meanings. These linguistic representations are meanings characterization of sentences and state-of-affairs in real-world situation.

Unlike parse trees, these representations are not primarily descriptions of input structure, but is a kind of representation of how humans *understand, mean* anything such as actions, events, and objects, etc. and try to *make sense* of it in our environment—*the meaning of everything*.

There are five types of meaning representation: (1) *categories*, (2) *events*, (3) *time*, (4) *aspect*, and (5) *beliefs, desires*, and *intentions*.

1.  1.

    *Categories* refer to specific objects and entities, e.g. *company names*, *locations*, *objects*.

2.  2.

    *Events* refer to actions or phenomena experienced, e.g. *eating lunch, watching a movie*. They are relevant to verbs or verb phases expressed in POS.

3.  3.

    *Time* refers to exact or reference moment, e.g. *9:30 am, next week, 2023*.

4.  4.*Aspects* refer to:

    1.  (a)

        *Stative—*to state facts.

        For example: [5.2] *Jane knows how to run*.

    2.  (b)

        *Activity—*to describe action.

        For example: [5.3] *Jane is running*.

    3.  (c)

        *Accomplishment—*to describe completed action without ending terms.

        For example: [5.4] *Jane booked the room*.

    4.  (d)

        *Achievement—*to describe terminated action.

        For example: [5.5] *Jane found the book*.

5.  5.

    *Beliefs, desire, and intention* refer to principles such as:

    [5.6] *I think what you are saying is totally correct.*

    [5.7] *Jane wants to know why she failed in the test*.

    [5.8] *I believe everything happens for a reason*.

These principles are complex as they involve several thoughts in philosophy. Nevertheless, it is important to devise suitable, logical, and computational representations in NLP to facilitate *semantic processing* and present ideas in sentences/utterances.

## 5.4 Semantic Processing

*Semantic processing* (Bender and Lascarides [2019](#533412_1_En_5_Chapter.xhtml_CR2); Best et al. [2000](#533412_1_En_5_Chapter.xhtml_CR3); Goddard [1998](#533412_1_En_5_Chapter.xhtml_CR13)) undertakes meaning representation to encode and interpret meanings. These representations allow to:

1.  1.

    *Reason* relations with the environment

    For example: [5.9] *Is Jack inside the classroom*?

2.  2.

    *Answer questions* based on contents

    For example: [5.10] *Who got the highest grade in the test*?

3.  3.

    *Perform inference* based on knowledge and determine the verity of unknown fact(s), thing(s), or event(s),

    For example: [5.11] *If Jack is in the classroom, and Mary is sitting next to him, then Mary is also in the classroom*.

Semantic processing applied to typical applications includes Q&A chatbot systems, it is necessary to understand meanings, i.e. the ability to answer questions about context or discourse with knowledge, literal or even embedded meanings for implementation. The following shows live examples in our AI Tutor chatbot (Cui et al. [2020](#533412_1_En_5_Chapter.xhtml_CR7)) which involve different degrees of semantic processing:

*   [5.12] *What is the meaning of NLP*?

*   – Basic level of semantic processing for the meaning of certain concept.

*   [5.13] *How does N-gram model work*?

*   – Requires understandings on facts and meanings to respond.

*   [5.14] *Is Turing Test still exist*?

*   – Involves high-level query and inference from previous knowledge.

*   [5.15] *Why do we need to study self-awareness in AI*?

*   – Involves high-level information such as world knowledge or common sense aside AI terminology knowledge base to respond.

*   [5.16] *Should I study AI*?

*   – Involves the highest-level information about user’s common sense and world knowledge aside AI concepts learnt by the book.

## 5.5 Common Meaning Representation

There are four common methods of meaning representation scheme: (1) First-Order Predicate Calculus (FOPC), (2) Semantic Networks (semantic net), (3) Conceptual Dependency Diagram (CDD), and (4) Frame-based Representation. A sample sentence [5.17] Jack drives a Mercedes is used to illustrate how they perform.

### 5.5.1 First-Order Predicate Calculus (FOPC)

*First-Order Predicate Logic* (FOPL) (Dijkstra and Scholten [1989](#533412_1_En_5_Chapter.xhtml_CR8); Goldrei [2005](#533412_1_En_5_Chapter.xhtml_CR14)) is also known as *predicate logic*, or *first-order predicate calculus*. It is a robust language representation scheme to express the relationship between information objects as *predicates*. For example, FOPC meaning for [5.17] is given by![$$ {\displaystyle \begin{array}{l}\exists x,y\ \mathrm{Driving}(x)\wedge \mathrm{Driver}\left( Jack,x\right)\wedge \mathrm{DriveThing}\left(y,x\right)\\ {}\kern0.75em \wedge \mathrm{CarBrand}\left(\mathrm{Mercedes},y\right)\end{array}} $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ1.png)(5.1)

This FOPC formulation consists of four predicate calculus segments (*predicates*) in logical terms.

### 5.5.2 Semantic Networks

*Semantic networks* (*semantic nets*) (Jackson [2019](#533412_1_En_5_Chapter.xhtml_CR15); Sowa [1991](#533412_1_En_5_Chapter.xhtml_CR21)) are knowledge representation technique used for *propositional information*. They convey knowledge meanings in a two-dimensional representation. A *semantic net* can be represented as a labelled directed graph. The logic behind is that a *concept meaning* is connected to other *concepts* and can be represented as a graph. The information in *semantic net* is characterized as a set of *concept nodes* to link up with each other by set of labelled arcs which characterized the relationship as illustrated in Fig. [5.1](#533412_1_En_5_Chapter.xhtml_Fig1) for example sentence [5.17]*.*![](images/533412_1_En_5_Chapter/533412_1_En_5_Fig1_HTML.png)

Fig. 5.1

Semantic net for example sentence [5.17]

*Driving* is the core concept connected to two *nodes (concepts)*: *Driver* and *DriveThing* which links to *Jack* as the *driver* and *Mercedes* as *drivething* respectively.

### 5.5.3 Conceptual Dependency Diagram (CDD)

*Conceptual Dependency* *Diagram* *(CDD)* is a theory to describe how to represent the *meaning* of sentences/utterances to draw *inferences*. It has been argued that CDD representation is independent of the language in which sentences are stated originally.

Schank ([1972](#533412_1_En_5_Chapter.xhtml_CR20)) proposed Conceptual Dependency (CD) theory as a part of a natural language comprehension project. Sentences/utterances applying CD can translate and express basic concepts as a small set of *semantic primitives*, which can be integrated to represent complex meanings—*conceptualizations*. Figure [5.2](#533412_1_En_5_Chapter.xhtml_Fig2) shows a CD diagram for example sentence [5.17].![](images/533412_1_En_5_Chapter/533412_1_En_5_Fig2_HTML.png)

Fig. 5.2

Conceptual dependency diagram for example sentence [5.17]

*Mercedes* and *Jack* are two concepts linkup by main concept *Drive-by* using CD representation.

### 5.5.4 Frame-Based Representation

*Frame-based systems* use *frames* and *notions* as basic components to characterize domain knowledge introduced by Prof. Marvin Minsky in his remarkable work *A framework for representing knowledge* published in 1975 (Minsky [1975](#533412_1_En_5_Chapter.xhtml_CR17)).

A *frame* is a knowledge configuration to characterize a *concept* such as *a car* or *driving a car* attached to certain definitional and descriptive information. There are several constructed knowledge representation systems based on the original model. The vital successor of frame-based representation schemes are *description logs* that encode the declarative part of *frames* using *semantic logics*. Most of these semantic logics are components in first-order logic that related to feature logics. A frame-based representation for [5.17] is shown in Fig. [5.3](#533412_1_En_5_Chapter.xhtml_Fig3).![](images/533412_1_En_5_Chapter/533412_1_En_5_Fig3_HTML.png)

Fig. 5.3

Frame-based diagram for example sentence [5.17]

The frame-based representation is also invariance to language(s) being used like other meaning representation model.

In summary, these meaning representations indicated that the linguistics meaning for [5.17] describes certain *state-of-affairs* happened in a real-world. Different meaning representation models are just different ways to represent the same scenario. For example, FOPC is a kind of mathematical and logical representation of meanings, while semantic nets are graphical representation of such meaning in the form of *directed graphs*.

## 5.6 Requirements for Meaning Representation

There are three factors to fulfill a meaning representation (Bunt [2013](#533412_1_En_5_Chapter.xhtml_CR5); Butler [2015](#533412_1_En_5_Chapter.xhtml_CR6); Potts [1994](#533412_1_En_5_Chapter.xhtml_CR19)): (1) Verifiability, (2) Ambiguity, and (3) Vagueness considerations.

### 5.6.1 Verifiability

*Verifiability* is to determine sentence/utterance is literally *meaningful* (it expresses a proposition) if and only if it is either analytic or empirically verifiable, which means that it must provide ways for comparison of meaning representations to facts against knowledge base, world knowledge, or common sense such as:

*   For example: [5.18] *Does Jack drive a Mercedes*?

A verifiable meaning representation asserts to *prove* the correctness of this statement with comparison, matching, or inferencing operations.

The answer is *yes* according to statement [5.17].

### 5.6.2 Ambiguity

*Ambiguity* is a word, statement, or phrase that consists of more than one meaning. Ambiguous words or phrases can cause confusion, misunderstanding, or even humor situations.

*   For example: [5.19] *Jack rode a horse in brown outfit*.

This clause may drive readers to wonder that the horse wore brown outfit instead of the rider. Likewise, same words with different meanings induce ambiguity, e.g. *Jack took off his gun at the bank.* It is diverting to confuse the meaning of *bank* refers to a building or the land alongside of a river or lake. *Context meaning* is important to resolve ambiguity.

### 5.6.3 Vagueness

*Vagueness* is to describe borderline cases, e.g. *tall* is a vague term in the sense that a person who is 1.6 m in height is neither *tall* nor *shor*t since there is no amount of conceptual analysis or empirical investigation can settle whether a 1.6 m person is tall or not without any frame of reference. Here is another live example:

*   [5.20] *He lives somewhere in the south of US*.

*   – is also vague as to the meaning of location.

*Ambiguity* and *vagueness* are two varieties of uncertainty which are often discussed together but are distinct in essential features and significances in semantic theory. *Ambiguity* involves uncertainty about mapping between representation levels which have more than a single meaning with different structural characteristics, while *vagueness* involves uncertainly about the actual meaning of terms. Hence, a good meaning representation system should resolve *vagueness* and avoid *ambiguity*.

### 5.6.4 Canonical Forms

#### 5.6.4.1 What Is Canonical Form?

A *canonical form* refers to entities of resources which can be determined in more than one way, and one of them can be considered as a favorable *canonical* (*standard) form*.

The *canonical form* of a mathematical entity is a standard way of determining that quantity in mathematical expression. For example, the canonical form of a positive integer in decimal form is a *number sequence* which is not started from zero. It is a class of entity in which an equivalence relation is defined. For example, a *Row Echelon Form (REF)* and *Jordan Normal Form* are typical canonical forms for matrices interpretation in *Linear Algebra*.

There are many methods to represent canonical form of the same entity in computer science. For instance: (1) *computer algebra* represents mathematical objects and (2) *path* concept in a *hierarchical file system*, where a single file can be referenced in several ways.

#### 5.6.4.2 Canonical Form in Meaning Representation

*Canonical form* of meaning representation in NLP refers to the phenomena of a single sentence/utterance can be assigned with multiple *meanings* leading to same meaning representation. For example:

*   [5.21] *Jack eats KitKat*.

*   [5.22] *KitKat, Jack likes to eat*.

*   [5.23] *What Jack eats is KitKat?*

*   [5.24] *It’s KitKat at that Jack eats*.

All these sentences/utterances have similar meanings with minor variations in *tones* and *thematic* issues.

FOPC, semantic net, conceptional dependency diagram, and frame-based representation are good elaborations of how canonical form performs and store such representations in a knowledge base.

#### 5.6.4.3 Canonical Forms: Pros and Cons

##### Advantages

1.  1.

    Simplify reasoning and storage operations.

2.  2.

    Needless to generate inference rules for all different variations with same meaning.

##### Disadvantages

Nevertheless, it may complicate semantic analysis for sentences/utterances with similar meanings, but each has variance in phonemes or high-level semantic meanings like examples [5.21–5.24].

## 5.7 Inference

### 5.7.1 What Is Inference?

*Inference* (Blackburn and Bos [2005](#533412_1_En_5_Chapter.xhtml_CR4)) is divided into *deduction* and *induction* with origin dated back to Ancient Greece from Aristotle 300s BCE. *Deduction* refers to use available information to guess or draw conclusion about facts such as legendary *Sherlock Holmes*’ deductive reasoning methods (Doyle [2019](#533412_1_En_5_Chapter.xhtml_CR9)). Examples of inference by deduction reasoning:

*   [5.25] *Jack is a pilot; he travels a lot*.

*   [5.26] *Jane’s hair is totally soaked; it might be raining outside*.

*   [5.27] *Mary has been very busy at work and may not be able to come for gathering this evening*.

*Induction* is inference from evidence to a universal conclusion. An important fact is that the conclusions may be correct or incorrect.

Examples of inference by inductive reasoning:

*   [5.28] *The sun rose in the morning every day for the past 30 years. The sun rises every day (in human history)*.

*   [5.29] *The first two kids I met at my new school were kind to me. The students at this school are kind*.

*   [5.30] *Our teacher allows us to pick a piece of object out of a box. The first four students got candies. The box must be full of candies*.

An inference is valid in general if it is conformed to sound evidence(s) and the conclusion follows logically from related premises.

### 5.7.2 Example of Inferencing with FOPC

Inferencing with FOPC is to come up with valid conclusions which leaned on inputs meaning representation and knowledge base. For example:

*   [5.31] *Does Jack eat KitKat*?

It consists of two FOPC statements:![$$ \mathrm{Thing}\left(\mathrm{KitKat}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ2.png)(5.2)![$$ \mathrm{Eat}\ \left(\mathrm{Jack},x\right)\wedge \mathrm{Thing}(x) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ3.png)(5.3)

Given the above two FOPC statements are true, it can infer the saying [5.31] as *yes* by using inductive or deductive reasoning.

## 5.8 Fillmore’s Theory of Universal Cases

*Case grammar* (Fillmore [2020](#533412_1_En_5_Chapter.xhtml_CR12); Mazarweh [2010](#533412_1_En_5_Chapter.xhtml_CR16)) is a linguistic system which focuses on the association between *number of subjects*, *objects, or valence,* etc. of a verb and grammatic context used in linguistic analysis. This theory is proposed by American linguistic Prof. Charles J. Fillmore (1929–2014) in his remarkable work *The Case for Case* in semantic analysis published in 1968, also known as *Fillmore’s Theory* *of Universal Cases* (Fillmore [1968](#533412_1_En_5_Chapter.xhtml_CR11)). He believed that there are only a restricted number of *semantic roles*, called *case roles* appeared in every sentence/utterance being constructed with the *verb*.

### 5.8.1 What Is Fillmore’s Theory of Universal Cases?

*The* *Fillmore’s Theory* *of Universal Cases* (Fillmore [2020](#533412_1_En_5_Chapter.xhtml_CR12); Mazarweh [2010](#533412_1_En_5_Chapter.xhtml_CR16)) analyzes fundamental syntactic structure of sentences/utterances by exploring the association of *semantic roles* such as: *agent, benefactor, location, object*, *or instrument,* etc. which are required by the verb in sentence/utterance. For instance, the verb *pay* consists of semantic roles such as *agent (A)*, *beneficiary (B), and object (O)* for sentence construction. For example:

*   [5.32] *Jane (A) pays cash (O) to Jack (B)*.

According to *Fillmore’s Case Theory*, each verb needs a certain number of *case roles* to form a *case-frame*. Thus, *case-frame* determines the vital aspects of semantic valency of verbs, adjectives, and nouns. *Case-frames* are conformed to certain limitations such as a particular *case role* can appear only once per sentence. There are *mandatory* and *optional cases*. *Mandatory cases* cannot be deleted; otherwise, it will produce ungrammatical sentences. For example:

*   [5.33] *This form is used to provide you*.

This sentence/utterance makes no sense without an additional role that explain *provide you to* or *with* what matter or notion. One possible solution is:

*   [5.34] *This form is used to provide you* *with the necessary information.*

The association between nouns and their structures contains both syntactic and semantic importance. The syntactic positional relationship between forms in a sentence varies from language to language, so grammarians can observe, examine semantic values in these nouns, and provide information to consider case role in a specific language.

One of the major tasks of semantic analysis in *Fillmore’s Theory* is to offer a possible mapping between syntactic constituents of a parsed clause and their semantic roles associated with the verb. The term case role is widely used for purely semantic relations, including theta and thematic roles. The *theta role (θ-role)* refers to a formal device for representing syntactic argument structure required syntactically by a particular verb. For instance:

*   [5.35] *Jack gives the toy to Ben*.

Statement [5.35] shows the verb *give* has three arguments, whereas *Jack* is determined as the external *theta role* of *agent*, *toy* is determined as the *theme role*, and to Ben is determined as the *goal role*.

*Thematic role*, also called *semantic role*, refers to case role that a noun phase (NP) may deploy with respect to *action* or *state* used by the *main verb*. For example:

*   [5.36] *Jack gets a prize*.

Statement [5.36] shows *Jack* is the *agent* as he is *doer* to *get*, the *prize* is the *object* being received, so it is a *patient*.

### 5.8.2 Major Case Roles in Fillmore’s Theory

There are six major roles in *Fillmore’s Theory*:

1.  1.

    *Agent—*doer of action, attributes intention.

2.  2.

    *Experiencer—*doer of action without intention.

3.  3.

    *Theme—*thing that undergoes change or being acted upon with.

4.  4.

    *Instrument—*tool being used to perform the action.

5.  5.

    *Beneficiary—*person or thing for which the action being acted on or performed to.

6.  6.

    *To/At/From Loc/Poss/Time—*to possess thing(s), place, location, or time.

For examples:

*   [5.37] *Jack cut the meat with a knife*.

*   [5.38] *The meat was cut by Jack*.

*   [5.39] *The meat was cut with a knife*.

*   [5.40] *A knife cut the meat*.

*   [5.41] *The meat is cut*.

*   [5.42] *Jack lent Jane the CD*.

*   [5.43] *Jack lent the CD to Jane*.

These examples can conclude that:

1.  1.

    *Agent—Jack* is the *doer* revealed in [5.37, 5.38, 5.42, and 5.43] that performs the *action*.

2.  2.

    *Theme—meat* and *CD* are *things (objects)* being acted upon or undergoing change as revealed in [5.38–5.43] accordingly.

3.  3.

    *Instrument—knife* is the *tool* to complete an action as revealed in [5.37, 5.39, and 5.40].

4.  4.

    *To-Poss—Jane* is the one that *possesses the CD* as revealed in [5.42 and 5.43] driven by Jack the giver.

*Syntactic choices* intuition is largely a reflection of underlying semantic relationships which means that identical meanings can descend to articles, e.g. [5.37] can also be presented in [5.38–5.39], or simplified versions presented in [5.40–5.41]. *Syntax* can have several syntactic options but are related to same meanings in semantic meanings. *Semantic analysis* is a major task to offer a suitable linkage between constituent of a *parsed clause* and associated semantic roles related to the *main verb*.

### 5.8.3 Complications in Case Roles

There are four types of complications in case roles analysis:

1.  1.

    Syntactic constituents’ ability to indicate semantic roles in several cases, e.g. subject position: *agent* vs. *instrument* vs. *theme*

    [5.44] *Jack cut the fish*.

    [5.45] *The knife cut the fish*.

    [5.46] *The fish is cut*.

2.  2.

    Syntactic expression options availability, e.g. *agent* and *theme* in different configurations such as:

    [5.47] *Jack cut the fish*.

    [5.48] *It was the fish that Jack cut*.

    [5.49] *The fish was cut by Jack*.

3.  3.

    Prepositional ambiguity not always introduces the same role, e.g. proposition *by* may indicate either *agent* or *instrument* such as:

    [5.50] *The meat was cut by Jack*.

    [5.51] *The meat was cut by a knife*.

4.  4.

    Role options in a sentence:

    [5.52] *Jack cut the fish with a knife*.

    [5.53] *The fish was cut by Jack*.

    [5.54] *The fish was cut with a knife*.

    [5.55] *A knife cut the fish*.

    [5.56] *The fish was cut*.

It seems that *semantic roles* act like a *musical conductor* in an orchestra with old syntactic constituents and left them out at times, but it is not as bad as it seems. There are regularities to consider sets of rules which is the beauty of human languages to describe the same idea in different styles and configurations.

There are possible rules in case role, such as:

![$$ \boxed{\begin{array}{l}\mathrm{If}\kern0.5em \exists \kern0.5em \mathrm{Agent},\mathrm{it}\ \mathrm{becomes}\ \mathrm{Subject}\\ {}\kern3.75em \mathrm{Else}\ \mathrm{if}\kern0.5em \exists \kern0.5em \mathrm{Instrument}\ \mathrm{it}\ \mathrm{becomes}\ \mathrm{Subject}\\ {}\kern4.75em \mathrm{Else}\ \mathrm{if}\kern0.5em \exists \kern0.5em \mathrm{Theme}\ \mathrm{it}\ \mathrm{becomes}\ \mathrm{Subject}\\ {}\ \mathrm{Agent}\ \mathrm{preposition}\ \mathrm{is}\ \mathrm{BY}\\ {}\mathrm{Instrument}\ \mathrm{preposition}\ \mathrm{is}\ \mathrm{BY}\ \mathrm{if}\ \mathrm{no}\ \mathrm{agent},\mathrm{else}\ \mathrm{WITH}\end{array}} $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ4.png)(5.4)Note that:

1.  1.

    They are general rules, some verbs may have exception.

2.  2.

    Every syntactic constituent can only fill-in one case at a time.

3.  3.

    No case role can appear twice in the same rule.

4.  4.

    Only NPs of same case role can be co-joined in the rule.

#### 5.8.3.1 Selectional Restrictions

*Selectional restrictions* are methods to restrict types of certain roles to be used for semantic consideration. For instance:

1.  1.

    *Agents* must be *animate,* i.e. a living thing such as a person, *Jack*.

2.  2.

    *Instruments* must be *inanimate objects,* i.e. non-living things such as *rock*.

3.  3.

    *Themes* are types that may be *dependent on verbs,* e.g. *window* relates to the verb *break*.

Such constraints can be applied to the following examples to check whether they make sense or not:

*   [5.57] *Someone* *assassinated* *the President* vs.

*   [5.58] *The spider* *assassinated* *the fly*. ☒

Nevertheless, additional rules can be deployed to state that *assassinate* has *intentional* or *political killing* such that [5.58] may be incorrect. In fact, such method is usually applied for semantic analysis to be discussed in Chap. [6](#533412_1_En_6_Chapter.xhtml).

## 5.9 First-Order Predicate Calculus

### 5.9.1 FOPC Representation Scheme

*First-Order Predicate Calculus (**FOPC**)* (Dijkstra and Scholten [1989](#533412_1_En_5_Chapter.xhtml_CR8); Goldrei [2005](#533412_1_En_5_Chapter.xhtml_CR14)) can be used as a framework to derive semantic representation of a sentence/utterance. Although it is imperfect, it is still the most straightforward mechanism to interpret meanings as other alternatives are finite and complex for implementation. In most cases, they become notational variants in which the quintessential parts are the same regardless of variant to select.

FOPC supports:

1.  1.

    *Reasoning* in *truth* conditions analysis to respond *yes* or *no* questions.

2.  2.

    *Variables* in general cases through variable binding at responses and storage.

3.  3.

    *Inference* to respond beyond knowledge base storage on new knowledge.

This choice is neither arbitrary, nor determined by practical application. FOPC reflects natural languages semantics as it was designed by humans.

### 5.9.2 Major Elements of FOPC

FOPC consists of four major elements: (1) terms, (2) predicates, (3) connectives, and (4) quantifiers.

1.  1.

    **Terms**

    Terms are objects names with three representations: (a) constants, (b) functions, and (c) variables.

    *Constants* refer to specific object described in sentence/utterance, e.g. Jack, IBM.

    *Functions* refer to concepts expressed as genitives such as brand name, location, e.g. *Brandname(Mercedes)*, *LocationOf(KFC)* can be regarded as single-argument predicate.

    *Variables* refer to objects without reference which object is referred to, like variables *x*, *y and z* used in a mathematical equation *x* + *y* = *z*(e. g. *a*, *b*, *c*, *x*, *y*, *z*, etc.). They are frequently used in FOPC for query and inferencing operations.

2.  2.

    **Predicates**

    *Predicates* (Epstein [2012](#533412_1_En_5_Chapter.xhtml_CR10)) refer to a predicate notion in traditional grammar traces back to *Aristotelian logic* (Parry and Hacker [1991](#533412_1_En_5_Chapter.xhtml_CR18)). A *predicate* is regarded as the property of a subject has or is characterized by. It can be considered as the expression of fact to the relations that link up some fixed number of objects in a specific domain, e.g. *he talks*, *she cries*, *Jack plays football,* etc. *Predicates* are often represented with capital letters like *Buy* or *Play* in FOPC and combine with object-names to form a proposition, e.g. *Drive(Mercedes)*, *Drive(Mercedes, Jack)*, *Drive(Mercedes, x)*, *Drive(Mercedes, Jack, UIC, Starbucks)*, *Drive(car, x, org, dest),* etc.

3.  3.

    **Connectives**

    *Connectives* refer to proposition combinations. *Conjunctions* (*and* as in English, written as *&* or Λ), *disjunctions* (*or* as in English, written V), and *implications* (as *if-then* in English, written → or ⊃). *Negation* (as *not* in English, written ¬ or ~ ) is also regarded a *connective*, even though it operates on a single proposition.

4.  4.

    **Quantifiers**

    *Quantifiers* refer to generalizations. There are two major kinds of quantifiers: *universal* (as *all* in English, written ∀) and existential (as *some* in English, written ∃). The term *first-order* in FOPC means that this logic only uses quantifiers to generalize *objects*, but never onto *predicates*.

A FOPC *Context-Free Grammar* (CFG) specification is shown in Fig. [5.4](#533412_1_En_5_Chapter.xhtml_Fig4).![](images/533412_1_En_5_Chapter/533412_1_En_5_Fig4_HTML.png)

Fig. 5.4

Context-free grammar (CFG) specification of FOPC

### 5.9.3 Predicate-Argument Structure of FOPC

The *semantics* of human languages usually exhibit certain *predicate-argument* structure by *variables,* e.g. indefinites in generic cases and inferencing. It also uses *quantifiers,* e.g. *every*, *some* to create FOPC flexibility for sentence structures and partial compositional semantics e.g. *sort of*.

*Predicate-argument* structure refers to *actions, events,* and *relations* that can be determined and represented by *predicates* and *arguments*. Languages exhibit certain division-of-labor in which words/constituents are served as predicates and arguments, e.g. *predicates* to manifest *verb*, and *arguments* to manifest *different cases of the verb*.

*Predicates* are primarily *verbs (V), verb phrases (VPs), prepositions, adjectives, sentences/utterances* and sometimes can be *nouns* and even *noun phrases (NPs).* For instance:

*   [5.59] *Helen cries*.

*   [5.60] *Helen speaks to Mary*.

*   [5.61] *Helen speaks loudly*.

*   [5.62] *Helen speaks loudly in the classroom*.

*Arguments* are primarily nouns, nominals, and noun phrases (NPs), but can be other constituents which rely upon the actual context of sentence/utterance. For instance:

*   [5.63] *Jack goes to the bank* vs.

*   [5.64] *He goes to the bank*.

The following shows an FOPC formulation example:

*   [5.65] *Jack gave a pen to Jane*.

![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ5.png)(5.5)

Note that the corresponding FOPC formulation ([5.5](#533412_1_En_5_Chapter.xhtml_Equ5)) is precisely in Fillmore’s case role theory that *gives* conveys a three-argument predicate: (1) *Agent* which is *Jack* as the *giver*; (2) *Possess* which is *Jane* as the *recipient,* and (3) *Theme* which is the *pen* as the *direct object*.

It can have other configurations to describe the same predicate logic for example:![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Pen},\mathrm{Jane}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ6.png)(5.6)![$$ \mathrm{Gave}\left(\mathrm{John},\mathrm{Pen},\mathrm{Jane}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ7.png)(5.7)Here are some complex cases with additional constituents:

*   [5.66] *Jack gave Jane a pen for Susan*.

![$$ \mathrm{Giving}\ \left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen},\mathrm{Susan}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ8.png)(5.8)

*   [5.67] *Jack gave Jane a pen for Susan on Monday*.

![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen},\mathrm{Susan},\mathrm{Monday}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ9.png)(5.9)

*   [5.68] *Jack gave Jane a pen for Susan in class on Monday*.

![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen},\mathrm{Susan},\mathrm{in}\ \mathrm{class},\mathrm{Monday}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ10.png)(5.10)

Note that all these predicates should be treated individually as their arguments have different overall meanings.

### 5.9.4 Meaning Representation Problems in FOPC

A *predicate* that represents a *verb* meaning, e.g. *give* has the same argument numbers present as its syntactic categorization frame. It is still difficult to (1) determine the correct *role* numbers for an event, (2) manifest facts about case role(s) associated with the event, and (3) ensure correct inference(s) is/are derived from meaning representation.

According to above considerations, the FOPC formulation stated in Eq. ([5.5](#533412_1_En_5_Chapter.xhtml_Equ5)) is not as useful as it seems, it would be preferable if *roles* or *cases* are separated and flexible when deciding the whole FOPC statement like this:![$$ \exists x,y\ \mathrm{Borrowing}(x)\wedge \mathrm{Borrow}\mathrm{er}\left(\mathrm{Jack},x\right)\wedge \mathrm{Borrow}\mathrm{ed}\left(y,x\right)\wedge \mathrm{Borrow}\_\mathrm{to}\left(\mathrm{Jane},x\right)\wedge \mathrm{Isa}\left(y,\mathrm{Pen}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ11.png)(5.11)

Note: Corresponding to Fillmore’s case role theory, *Borrower = Agent*, *Borrowed = Theme*, *Borrow_to = To-Poss.*

Although the notion of predicate relation becomes more complicated, it allows more flexibility for sentence/utterance construction.

It may further generalize Eq. ([5.11](#533412_1_En_5_Chapter.xhtml_Equ11)) into the following formulation:![$$ \exists x,y,z\ \mathrm{Borrowing}(x)\wedge \mathrm{Borrow}\mathrm{er}\left(w,x\right)\wedge \mathrm{Borrow}\mathrm{ed}\left(y,x\right)\wedge \mathrm{Borrow}\_\mathrm{to}\left(z,x\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ12.png)(5.12)

By doing so, it can generate other complicated clauses by applying different predicates combinations. The semantics of NPs and PPS in a sentence plug into slots provided by the template can allow flexibility to variable arguments number associated with an event (predicate).

This event has many roles to cement input with specific category (e.g. pen) for categories and instances declaration. For example:![$$ \mathrm{Isa}\left(\mathrm{MobyDick},\mathrm{Novel}\right),\mathrm{AKO}\left(\mathrm{Novel},\mathrm{Literature}\right) $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ13.png)(5.13)

Note: Just like *Isa()* to serve as predicate *Is a*, *AKO()* is a useful predicate to serve as the meaning *a kind of*. In fact, FOPC materializes events so that they can be quantified, related to other events and objects through a defined set of relationships, and logical connections between closely related instances without meaning assumptions.

### 5.9.5 Inferencing Using FOPC

*Inference* is an important process in FOPC which has the capability to *validate* or *prove* whether a proposition is *true* or *false* from a knowledge base. *Modus Ponens* is a fundamental inferencing method used in FOPC.

*Modus Ponens (MP)* is a mode of reasoning from a hypothetical proposition. If the *antecedent* is *true*, then the *consequent* should be also *true*. In other words, MP is a kind of *deductive reasoning* in the form of: *P implies Q, i.e. If P is true, then Q must also be true*. Its rule may be written in sequent notation as:![](images/533412_1_En_5_Chapter/533412_1_En_5_Equ14_HTML.png)(5.14)where *P*, *Q*, and *P* → *Q* are statements or propositions in a formal language and ├ is a metalogical symbol, meaning that *Q* is a syntactic consequence of *P* and *P* → *Q* in a logical system. MP rule justification in a classical two-valued logic is given by a *truth table* as shown in Fig. [5.5](#533412_1_En_5_Chapter.xhtml_Fig5).![](images/533412_1_En_5_Chapter/533412_1_En_5_Fig5_HTML.png)

Fig. 5.5

Truth table of Modus Pones in 2-valued logic

The following example uses a *Tesla car* to demonstrate how FOPC works in *logic inference*. It has three statements to process:![$$ \boxed{\begin{array}{l}\mathrm{ElectricCar}\ \left(\mathrm{Tesla}\right)\\ {}\underset{\_}{\forall x\ \mathrm{ElectricCar}\ (x)\to \mathrm{Fuel}\left(x,\mathrm{Electricity}\right)\ }\\ {}\kern1.75em \mathrm{Fuel}\left(\mathrm{Tesla},\mathrm{Electricity}\right)\end{array}} $$](images/533412_1_En_5_Chapter/533412_1_En_5_Chapter_TeX_Equ15.png)(5.15)

Note: First statement says *Tesla* is an *electric car*, second statement says for all electric cars *x*, if a car is an electric car, the fuel being used must be electricity.

The above predicate *Electric Car (Tesla)* matches the *antecedent* of the rule, so based on simple MP deduction to conclude that *Fuel(Tesla, Electricity)* is a *True* statement.

In fact, MP can be applied in *Forward* and *Backward Reasoning* modes.

*Forward Reasoning (FR)*, also called *normal mode* is used in normal situation by adding all facts into a KB to invoke all applicable implication rules to examine clause correctness or new knowledge addition.

*Backward Reasoning (BR)* is MP operates in reverse mode to prove specific proposition or called *query* in computer science. That is, to examine if the query formula is true by its presence in KB, or without negative implication or facts on return query results.

Exercises

1.  5.1

    What is *meaning representation*? Explain why *meaning representation* is important in NLP. Give one or two live examples to support your answer.

2.  5.2

    State and explain FIVE major categories of *meaning representation*. For each, give one live example to support your answer.

3.  5.3

    State and explain FOUR common types of meaning representation in NLP. For each type, use the following sample sentence/utterance [5.70] [5.69] *Jack buys a new flat in London* to illustrate how they work for meaning representation.

4.  5.4

    What are the THREE basic requirements for meaning representation. For each requirement, give two live examples to support your answer.

5.  5.5

    What is Canonical Form? How canonical form is applied to meaning representation. For sample sentence/utterance [5.70] [5.69] *Jack buys a new flat in London*, give five variations of this sentence and work out the canonical form in the forms of FOPC and Semantic Net.

6.  5.6

    What is Inference? Explain why inference is vital to NLP and the implementation of NLP applications such as Q&A chatbot.

7.  5.7

    What is Fillmore’s Theory of universal cases? State and explain SIX major case roles of Fillmore’s Theory in meaning representation. Use a live example for illustration.

8.  5.8

    What is the complication of Fillmore’s Theory in meaning representation by using several live examples, explain how it can be solved.

9.  5.9

    What are FOUR basic components of First-Order Predicate Calculus (FOPC)? State and explain their roles and function in FOPC formulation.

10.  5.10

    What is Modus Ponens (MP) in inferencing? In addition to MP, state and explain other possible inferencing methods that can be applied to FOPC in meaning representation.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_6](https://doi.org/10.1007/978-981-99-1999-4_6)

# 6. Semantic Analysis

Raymond S. T. Lee^([1](#533412_1_En_6_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 6.1 Introduction

### 6.1.1 What Is Semantic Analysis?

*Semantic analysis* (Cruse [2011](#533412_1_En_6_Chapter.xhtml_CR8); Goddard [1998](#533412_1_En_6_Chapter.xhtml_CR12); Kroeger [2019](#533412_1_En_6_Chapter.xhtml_CR15)) can be considered as the process of identifying meanings from texts and utterances by analyzing grammatic structures relationships between words, tokens of written texts, or verbal communications in NLP.

Semantic analysis tools can assist organizations to extract meaningful information from unstructured data automatically such as emails, conversations, and customers feedbacks. There are many ways ranging from complete ad-hoc domain-oriented techniques to some theoretical but impractical methods. It is a sophisticated task for a machine to perform interpretation due to complexity and subjectivity involved in human languages. Semantic analysis on natural language captures text meaning with contexts, sentences, and grammar logical structures (Bender and Lascarides [2019](#533412_1_En_6_Chapter.xhtml_CR5); Butler [2015](#533412_1_En_6_Chapter.xhtml_CR6)).

Semantic analysis is a process to transform linguistic inputs to meaning representation and stamina for machine learning tools like text analysis, search engines, and chatbots. From computer science perspective, semantics can be considered as group of words, phrases, or clauses that provide concern specific context to language, or clues to word meanings and relationships. For instance, a successful semantic analysis will base on quantity methods such as word frequency and context on location to generate cognitive connection between the clause *giant panda is a portly folivore found in China* and its semantic meaning instead of just the name (*panda*) it stands for.

### 6.1.2 The Importance of Semantic Analysis in NLP

*Semantic analysis* (Goddard [1998](#533412_1_En_6_Chapter.xhtml_CR12); Sowa [1991](#533412_1_En_6_Chapter.xhtml_CR25)) is important to conscious of knowledge relevance and information about *meaning,* e.g., *giant panda* characteristics, comparisons with other panda species, evolution history, related news, and information.

It ensures that the contents are relevant to the understanding of (1) user, (2) contents, and (3) context presence in NLP. The problem with establishing relationships between contents and context is that most data-driven technology cannot comprehend contextual message of the sentence (phrase or clause) it conveys. If the understandings on context and user’s behavior have deep semantic level, it can produce contents relevance and resonant experience.

There are many automatic classification systems today with purely *bag of words* approach to identify relevant features and determine documents meanings. Few uses *correlation* and *collocation* to account for words that have several meanings based on context. Nevertheless, none uses full semantic analysis for words meanings. But this is very much needed to interpret a document correctness because language, especially English language is ambiguous. English nouns have an average of five to eight synonyms, e.g. *run* has more than 100 common meanings like *running towards the finish line*, *run to a meeting*, *run a company*, *the machine is running, tears ran down her face*, *ran for president*, *run him a couple thousand dollars,* etc. If a bag of words is used as features, the software will never be able to distinct between important facts and irrelevant information leading to imprecise classification results and ambiguities.

### 6.1.3 How Human Is Good in Semantic Analysis?

Humans extract abstract ideas and notions like breathing without awareness. Use the meaning of *apple* as example, when discussing about the concept of *apple* is referred to *fruit* consume regularly. But now, a majority is referred to brand name *Apple* that dominates mobile phones and computers industry. In other words, humans are competent to extract context surrounding *words, phrases, objects, scenarios* and compare information with *prior experience,* *common sense*, and *world knowledge* to construct overall *meanings* in a text or conversation. These analyses outputs will be used to predict outcome with incredible accuracy, but algorithms and computers capacity upgrades had modified habitual practices to fit in with machine learning and NLP allowing machine-driven semantic analysis becomes reality. Such machine learning based semantic analysis schemes can help to reveal the meanings in online messages and conversations, determine answers to questions without manually extracting relevant information from large volumes of unstructured data. The truth is semantic analysis aims to *make sense of everything* from words to languages in daily life.

## 6.2 Lexical Vs Compositional Semantic Analysis

### 6.2.1 What Is Lexical Semantic Analysis?

*Lexical semantic analysis* (Cruse [1986](#533412_1_En_6_Chapter.xhtml_CR9)) is a subfield of linguistic semantics to study word’s compositionality, grammar, structure mechanisms, and the relationships between word senses and their usages.

The analytical unit in *lexical semantics* is called *lexical unit*, which includes not only words, but also partial words, affixes (subunits), compound words, and phrases, collectively referred to *lexical terms*. *Lexical units* are catalogue of words called *lexicon* of a language. *Lexical semantics* can be interpreted as the relationship between *lexical terms*, *sentence/utterance syntax* and *its meaning*.

*Lexical semantics* analyzes the meaning of lexical items that correlate with language or syntax structure. They classify and decompose lexical terms and tokens; examine the similarities and differences in lexical semantic structure across languages; review correlation between sentence’s lexical and syntactic meaning with its semantic meaning.

*Lexical relation* in lexical semantic involves the analysis of meaning or words relevance in lexical level that include homonymy, polysemy, metonymy, synonyms, antonyms, hyponymy, and hypernymy to be studied in word sense and relation section.

### 6.2.2 What Is Compositional Semantic Analysis?

*Compositionality* is a notion in philosophy of language: If the meaning of each complex expression *E* in the sentence/utterance depends not only on the meaning of a single word, but also on syntactic structure and the arrangement of different words, then sentence/utterance can be considered as *compositional* in linguistic perspective.

The meaning of a sentence/utterance in a compositional language relies only on the meaning of words that construct sentence/utterance and how those group of words are syntactically linkup to each other. Thus, composition semantics is to investigate the meaning of sentence/utterance with its syntactic structure instead of individual word. The logic behind is words conduct the overall sentence/utterance meaning but not the combination of their own meaning. For example:

*   [6.1] *Andrew likes Jane => likes (Andrew, Jane)* vs

*   [6.2] *Jane likes Andrew => likes (Jane, Andrew)*

Although individual meaning of every single word in these sentences/utterances is the same but due to different words arrangement, their meanings and predicate logics can be different.

*Compositional semantics* is to study the meaning of complex language units such as sentences, paragraphs, or documents. It is vital to transform the information represented by language units into a formal representation which consists of (1) symbolic and (2) vectorial representations.

*Symbolic representations* are meanings expressed as a logical formula by inferential mechanisms, or graph-based representations expressed by graphical transformation.

*Vectorial representation* are methods based on *distributional semantics* such as word embeddings to represent meaning as word vectors in multi-dimensional space.

At present, only *vectorial representations* are applied in large-scale as it is difficult to guarantee large sets of logical propositions consistency based on textual input to problematic inferential mechanisms. There is neither a consensus on suitable graph-based representations such as semantic nets to express linguistic entities meaning, nor proper operations apply to these representations.

## 6.3 Word Senses and Relations

### 6.3.1 What Is Word Sense?

*Word sense* is a crucial concept to interpret meaning of words in linguistics. For instance, there are over 20 different word senses of the word *bank* in a dictionary, each has a distinct notion based on context and syntactic structure of the word being used, such as:

1.  1.

    Financial organizations that accept deposits and use funds for lending operations (Noun).

    [6.3] *Jack goes to the bank and withdraws some money*.

2.  2.

    Inventory or stock that keeps for emergencies (Noun).

    [6.4] *Jack goes to the food bank to acquire some food*.

3.  3.

    A container with an opening on top to store money (Noun).

    [6.5] *His coin bank was empty*.

4.  4.

    A sloping land besides a slope or body of water (Noun).

    [6.6] *Jack stands beside the bank of a river (Noun)*.

5.  5.

    A long plie or ridge (Noun).

    [6.7] *Jack digs a bank of earth*.

6.  6.

    Enclose with a bank (Verb).

    [6.8] *bank roads*

7.  7.

    Cover with ashes to control the flames (Verb).

    [6.9] *Bank a fire*

8.  8.

    Tip laterally (Verb).

    [6.10] *The pilot had to bank the aircraft*.

9.  9.

    A fighter maneuvers the aircraft to tip laterally (Noun).

    [6.11] *F19 fighter went into a steep bank*.

10.  10.

    Similar Objects Are Arranged in a Row (Noun).

    [6.12] *He operated a bank of switches*.

### 6.3.2 Types of Lexical Semantics

There are six types of commonly used lexical semantics: (1) homonymy, (2) polysemy, (3) metonymy, (4) synonyms, (5) antonyms, (6) hyponymy and hypernymy.

#### 6.3.2.1 Homonymy

*Homophones* are words that are spelled and pronounced the same but have different meanings. The word *homonym* comes from prefix *homo-* stands for *same* and suffix *-nym* stands for *name*.

Example 1: bank[1]: financial institution vs bank[2]: slopping land:

[6.13] *He went to the bank and withdrew some cash*.

[6.14] *He was standing at the bank of the lake in the forest*.

Example 2: bat[1]: a sporting club for ball hitting vs bat[2]: a kind of flying mammal:

[6.15] *He handles his bat skillfully during the game*.

[6.16] *Bats live the longest as compared with other species of similar size.*

Example 3: play[1]: light-hearted recreational activity for amusement vs

play[2]: the activity of doing something in an agreed succession.

[6.17] *This Shakespeare play is excellent*.

[6.18] *It is still my play*.

There are two related concepts with *homonymy*: (1) *homographs* are usually defined as words that have the same spelling with different pronunciations and (2) *homophones* are words that share same pronunciation regardless of spellings as examples above. Further, *homographs* are words with same spellings and *heterographs* are words that share same pronunciation but different spellings, e.g. *chart vs chat,* peace vs piece, right vs write, etc.

*Homonymy* often causes problems in the following NLP applications:

1.  1.

    information retrieval confusion e.g., *cat scan.*

2.  2.

    machine translation confuses foreign languages’ meanings:

e.g. bank[1]—Financial institution, bank (English) → la banque (French)

[6.19] *He goes to the bank and withdraws some cash*. (English)

[6.20] *Il va à la banque et retire de l’argent*. (French)

e.g. bank[2]—sloping land, bank (English) → la rive (French)

[6.21] *He lived by the bank of the lake*. (English)

[6.22] *Il habitait au bord du lac*. (French)

1.  3.

    text-to-speech confusion

e.g., *bass* (string instrument) vs *bass* (fish)

#### 6.3.2.2 Polysemy

*Polysemy* are words with same spellings but different in meanings and context. The difference between *homonymy* and *polysemy* is delicate and subjective.

e.g., bank

[6.23] *The bank was built in 1866*. (financial building)

[6.24] *He withdrew some money from the bank early this morning*. (financial organization)

In fact, many commonly words are polysemy with multiple contexts and meanings in different sentence situations.

e.g., *get* is a commonly used word that has at least three distinct meanings.

[6.25] *I get an apple from the basket*. (have something)

[6.26] *I get it*. (understand)

[6.27] *She gets thinner*. (reach or cause to a specified state or condition)

#### 6.3.2.3 Metonymy

*Metonymy* is a kind of *figure-of-speech* in which one word or phrase is replaced by another association.

*It* is also a rhetorical strategy to describe the periphery of nucleus indirectly, as in describing someone’s outfit to individual’s characteristics. It is regarded as a systematic relationship between senses, or systematic polysemy, e.g. *college*, *hospital*, and *museum* can all stand for building with semantic relationship between that building and an institution.

*Metonymy* and *metaphor* have fundamental differences in functions. *Metonymy* is about referring a method of designation or component identification or symbolic linkage with association, e.g., *crown* for monarchy or *royalty*. *Metaphor* is about understanding and interpretation in contract. It is a means to understand or explain a phenomenon by another description. For instance:

[6.28] *Her business rises like phoenix*.

#### 6.3.2.4 Zeugma Test

*Zeugma* is the usage of a word(s) that makes sense in one way but not the other. Examples of *zeugma* that caused conflicts in semantics:

[6.29] *Wage neither war nor peace*.

*   There is a term to *wage war* but literally incorrect to say to *wage peace*.

[6.30] *He watched the brightness of lightning and the pounding of thunderstorm*.

*   He can only *watch lightning* but not *thunder*.

The *zeugma test* in semantic analysis consists of using a putatively ambiguous expression in a sentence in which several of its putative meanings are crowded together, whether it make sense or not. Let us use the word *serve* as example:

*   [6.31] *Which United Airlines flights serve dinner*?

*   [6.32] *Does Jack serve the Army*?

*   [6.33] *Do United Airlines flights serve dinner and the Army*?

It showed that there are two difference senses of *serve* though [6.33] may sound odd.

#### 6.3.2.5 Synonyms

*Synonyms* are words with same meaning in some or all contexts. They usually appear in language in different contexts, such as formal and informal language, daily conversations, and business correspondence. Synonyms have modest meaning when used, although they have the same meaning, e.g., *create/make*, *start/begin*, *big/huge*, *attempt/try*, *house/mansion*, *pretty/beauty,* etc. *Synonyms* have two l*exemes* if they are interchangeable in all cases and retain the same meaning.

However, there are very few *truths* synonymy in the real-world situation as to whether two words are truly *synonyms*. The logic behind is if they are different words then they must mean something else or have some context differences in usage and cannot be the same in all situations. In many cases, two words are not exactly interchangeable when they appear, even though many aspects of the meaning are the same. These words are used and mean differently due to concepts of politeness, slang, register, and genre etc.

e.g., *large vs big* (are they *exactly* the same?)

[6.34] *This building is very big* vs

[6.35] *This building is very large*.

[6.36] *Janet is her big sister* vs

[6.37] *Janet is her large sister*.

Although both words have same meanings in the description of *size*, the word *big* has an additional notion of older in terms of *seniority* description.

#### 6.3.2.6 Antonyms

*Antonyms* is the word sense between words with opposite context meanings. It has the notion in which other sense relations do not occupy synonym regardless of human tendency to categorize experience in dichotomous contrast is not easily judged.

However, the notion of antonyms is immeasurable. Humans understand the concept of *opposite* from childhood, encounter them in daily life, and even use *antonyms* as a kind of cognitive method to organize notions, concepts, and experiences, e.g. *big vs small, dark vs bright, hot vs cold, in vs out,* etc. Antonyms can also use to interpret binary, scale, or position *opposition* such as *long vs short, fast vs slow and up vs down,* etc.

#### 6.3.2.7 Hyponymy and Hypernymy

*Hyponym* is a word sense of another word if the first word sense is specific, denoting a subclass of the other sense in linguistics, e.g. *truck* is a hyponym of *vehicle*, *mango* is a hyponym of *fruit,* and *chair* is a hyponym of *furniture*; or conversely *hypernym/superordinate* (hyper is super), e.g. *vehicle* is a hypernym of *truck*, *fruit* is a hypernym of *mango*, *furniture* is hypernym of *chair*.

It is interesting to know that hyponymy is not only limited to nouns but it can also be found in verbs, e.g. *gaze*, *glimpse,* or *stare* are all regarded to specific moment of *seeing*.

*Hyponymy* and *hypernymy* relationship between word sense and relation are regarded as the relationship between class and subclass concepts in *object-oriented programming* from computer science perspective, e.g. the class of *vehicle* have three subclasses: *car, lorry,* and *bus*, while the class of *fruit* can have numerous subclasses such as *apple, orange,* and *mango*; or in reverse manner, the concept *vehicle* is the superclass of *car,* and the concept *fruit* is the superclass of *mango*.

Furthermore, words have *hyponyms* of same broader term are hypernym known as *co-hyponyms,* e.g. *daisy* and *rose* and broader term of *flower* called *hyponymy* or *inclusion*, which has the same situation for word sense relation of *co-hypernymy*.

*Hyponymy* has (1) *extensional*, (2), *entailment*, (3) *transitive,* and (4) *IS-A hierarchy* characteristics:

1.  1.

    *Extensional* is the class represented by the parent extension, including the class represented by hyponym, e.g. the relations between vehicle and truck.

2.  2.

    *Entailment* is a hyponym sense A of sense B if A entails B.

3.  3.

    *Transitive means if* A entails B and B entails C, then A entails C, e.g. *truck, vehicle*, *transport* where *truck* is a hyponymy of *vehicle*, *vehicle* is a hyponymy of *transpor*t, so *truck* is a hyponymy of *transport*.

4.  4.

    *IS-A hierarchy* where *A IS-A B (or A IsA B)*, and *B subsumes A* in object-oriented programming (OOP).

#### 6.3.2.8 Hyponyms and Instances

*Hyponyms* has notions of *instance* and *class*. In linguistics, an *instance* can be considered as proper noun with unique entity, e.g. *New York* is an instance of *city*; *USA* is an instance of *country*. It is regarded as the relationship between *class vs object* in object programming.

In short, *class* is the notion of things and objects, whereas *object* is the instance of class, e.g. *person* is a *class* concept to describe an individual person while *Jack* is an *object*, which is an *instance* of that *class* concept.

A simple test: the relationship between *car* and *Tesla*, are they *class-object* relationship or *class-subclass* relationship?

## 6.4 Word Sense Disambiguation

### 6.4.1 What Is Word Sense Disambiguation (WSD)?

*Word sense* *disambiguation (WSD)* (Agirre and Edmonds [2007](#533412_1_En_6_Chapter.xhtml_CR1)) is a well-known challenge in computational linguistics that involves the identification for *correct semantic meaning* of words used in sentences/utterances. WSD is the ability to determine which meaning of a word is activated when a word is used in a specific context of NLP*.*

*Lexical ambiguity* is one of the initial problems that any NLP system may encounter. In summary, POS tagging is applied to resolve *syntactic ambiguity,* while WSD is applied to resolve *semantic ambiguity*. However, it is always difficult to resolve semantic than syntactic ambiguity. Consider distinct sense for the word *bass* examples:

*   [6.38] *Jane hates to hear the bass sound*.

*   [6.39] *Jack is eating fried bass*.

It has completely different word sense in which [6.38] represents a musical instrument and [6.39] represents a type of fish. So, by using WSD the two sentences can be interpreted like this:

*   [6.40] *Jane hates to hear the bass/instrument sound*.

*   [6.41] *Jack is eating fried bass/fish*.

### 6.4.2 Difficulties in Word Sense Disambiguation

There are five major concerns in WSD: (1) difference meaning across dictionaries, (2) POS tagging, (3) inter-judge variance, (4) pragmatic (discourse), and (5) senses discreteness.

1.  1.

    **Meaning across dictionaries**

    A problem with WSD is senses decision as dictionaries and thesauri offer several words divisions into senses. Many WSD research are commonly used WordNet (WordNet [2022a](#533412_1_En_6_Chapter.xhtml_CR27)) as the reference word sense corpus for English. It can be considered as a comprehensive lexicon that composes of word concepts and their semantic relations with other concepts (e.g., synonyms). For example, the concept of *car* is interpreted as *{car, auto, automobile, machine, motorcar}*. BabelNet ([2022](#533412_1_En_6_Chapter.xhtml_CR4)) is a recent multilingual encyclopedic dictionary with multilingual WSD.

2.  2.

    **POS Tagging**

    WSD and POS tagging involve disambiguation or tagging with words. However, algorithms used for one tend not to work well for the other, mainly because a word's POS is primarily determined by adjacent one to three words versus word sense determined by more distant words in many cases. For example, the success rate of POS tagging algorithms is around 96% versus 75% in WSD with supervised learning current research and findings (Agirre and Edmonds [2007](#533412_1_En_6_Chapter.xhtml_CR1)).

3.  3.

    **Inter-judge variance**

    WSD system test results on a task are usually compared to ones by humans. While it is easy to attribute POS to texts, it is difficult in training to mark word senses. Since human performance serves as the standard, it is an upper limit for computer performance. However, humans fared much better at coarse-grained discrimination than at fine-grained discrimination and is the reason for research of the former put to the test in recent WSD evaluation exercises.

4.  4.

    **Pragmatic** **(Discourse)**

    *Pragmatic* and *discours*e are complex problems in NLP. Many AI researchers believe that one cannot analyze meanings of words without some form of sensible *ontology analysis* and *world knowledge* at a pragmatic level. Also*,* *common sense* is sometimes required to distinguish words such as pronouns in anaphors or cataphors of the text.

5.  5.

    **Senses discreteness**

    The *notion* of word sense is sometimes unpredictable and controversial. Most can agree on semantic interpretation at the level of *coarse-grained* *homographs* but going down to *fine-grained polysemy* can lead to disagreement. For example, Senseval-2 (Preiss [2006](#533412_1_En_6_Chapter.xhtml_CR21)) uses fine-grained sensory distinctions, with only 85% of the annotated words that can agree with. Word meanings are infinitely variable, in principle dependent on context, and cannot be easily broken down into distinct or separate sub-meanings.

### 6.4.3 Method for Word Sense Disambiguation

Commonly used WSD methods include: (1) knowledge base, (2) supervised learning, (3) semi-supervised, and (4) unsupervised learning methods for WSD (Agirre and Edmonds [2007](#533412_1_En_6_Chapter.xhtml_CR1); Preiss [2006](#533412_1_En_6_Chapter.xhtml_CR21)).

1.  1.

    *Knowledge-based* *(KB)* is a method mainly based on dictionaries, thesauri, and lexical knowledge databases. They do not need corpus evidence for disambiguation. The Lesk method (Lesk [1986](#533412_1_En_6_Chapter.xhtml_CR16)) is a pioneering dictionary-based method introduced by Prof. Michael Lesk in 1986\. The Lesk definition and its algorithm aim to measure the overlap between the meaning definitions of all words in a context. Kilgarriff and Rosenzweig ([2000](#533412_1_En_6_Chapter.xhtml_CR14)) simplified the Lesk definition to measure the overlap between meaning definition of a word and current context, meaning the correctness of identifying one word at a time, the current context being the set of words in surrounding sentence/utterance or paragraph (Ayetiran and Agbele [2016](#533412_1_En_6_Chapter.xhtml_CR3)).

2.  2.

    *Supervised learning* *(SL)* methods are standard machine learning techniques that use semantically annotated corpora to train disambiguation. These methods assume that context alone can provide sufficient evidence to clarify meaning, so verbal knowledge and reasoning are considered unnecessary. A context is interpreted as a set of word features that contains information about surrounding words. Support vector machines (SVM) and memory-based learning are commonly used SL methods for WSD. However, they are usually computationally intensive and require large manually labeled corpora to produce satisfactory results.

3.  3.

    Since many WSD problems lack training corpora, *semi-supervised methods* are applied to both labeled and unlabeled data, which require only amount of annotated text and a large amount of plain unannotated text as well as bootstrapping from starting data. The bootstrapping method starts with a small amount of starting data for each word, either with manually labeled training examples, or with a small set of triggering decision rules. The seed value is intended to train an initial classifier with some supervised method. This classifier is then used on the unlabeled portion of corpus to extract a larger training set with the safest classification. This process is repeated to train each new classifier until the entire corpus is exhausted or the maximum number of iterations is reached. Other semi-supervised techniques use large unlabeled corpora to provide co-occurrence information to complement labeled corpus perspectives to help supervised models adapt to different domains.

4.  4.

    *Unsupervised Learning (UL)* methods assume that similar meanings appear in similar contexts, that is why *perceptions* can be induced from texts by clustering word occurrences using a similarity measure of context. This task is called *word sense induction* or *discrimination*. UL methods can overcome knowledge acquisition bottlenecks due to their independence from manual work. Although the performance is lower than other methods abovementioned, fair comparison is hard as the induced senses should link up to a known word senses dictionary.

## 6.5 WordNet and Online Thesauri

### 6.5.1 What Is WordNet?

*WordNet* (WordNet [2022a](#533412_1_En_6_Chapter.xhtml_CR27)) is a lexical corpus of words with over 200 languages with adjectives, adverbs, nouns, and verbs grouped into a set of synonyms where each word in WordNet has a distinct concept. It is organized by concepts and meanings against a dictionary in alphabets. Since traditional dictionaries were created by humans, a lexical resource is required for computers effecting WordNet is applicable in NLP. It is available for public access and free download with statistical information as shown in Fig. [6.1](#533412_1_En_6_Chapter.xhtml_Fig1).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig1_HTML.png)

Fig. 6.1

WordNet basic statistical information

WordNet’s structure is vital tool for computational linguistics and NLP implementations. It resembles a thesaurus and group words by meanings. However, they have basic differences: (a) WordNet indicates *word senses* in addition to *word forms*. As a result, words that are found near one another in network are semantically related or even synonym with each other, (b) WordNet encodes semantic relations among words, whereas words in a thesaurus does not follow a distinct pattern other than the similarity in surface meaning.

### 6.5.2 What Is Synsets?

*WordNet* can be considered as a network of words connected by lexical and semantic relations. Nouns, verbs, adjectives, and adverbs are combined into a group of cognitive synonyms called *synsets* with each expresses a specific concept. *Synsets* are associated with conceptual semantics and lexical relationships such as hyponyms and antonyms. WordNet contains over 117,000 *synsets*. Each of these *synset* is associated with other in a small number of conceptual relationships.

A synset contains a short definition called a *gloss*, and one or more short sentences describing how members of synset are used in most contexts. Word forms with many different meanings are represented in different synsets. This is the form of each form-meaning pair in WordNet. Each synonym group is a synset within a WordNet term, and synonyms that are part of a synset are lexical variants of that concept. Figure [6.2](#533412_1_En_6_Chapter.xhtml_Fig2) shows a synset tree for synset concept *book* and all concept relationships with all other related synsets. Meaningful related words and concepts in the generated network can be browsed from WordNet browser (WordNet [2022b](#533412_1_En_6_Chapter.xhtml_CR28)).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig2_HTML.png)

Fig. 6.2

The synsets concept of *book* in WordNet

### 6.5.3 Knowledge Structure of WordNet

A WordNet structure is concepts of words relationship in a WordNet network to arrange same concepts in similar interchange contexts in Fig. [6.3](#533412_1_En_6_Chapter.xhtml_Fig3). These words are unordered sets grouped into synsets and linked with small conceptual relations. An example of synsets structure *benefit* arrayed synonyms *profit* with definitions and examples as shown in Fig. [6.4](#533412_1_En_6_Chapter.xhtml_Fig4). Benefit(profit) is defined as an advantage or profit gain from something, e.g. *He receives benefits of computers trade*.![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig3_HTML.png)

Fig. 6.3

Basic knowledge structure of WordNet

![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig4_HTML.png)

Fig. 6.4

An example of knowledge structure of synset *benefit*

### 6.5.4 What Are Major Lexical Relations Captured in WordNet?

*Super-subordinate* relation, also called *hypernymy, hyponymy,* or *IS-A relation* is a frequently used relation among synsets. It links generic synsets such as {*furniture, piece_of_furniture*} to sub-concepts like {*chair*} and {*armchair*}. Thus, WordNet indicates that synset *furniture* consists of synset *chair*, which in turn includes synset *armchair*; conversely, synsets like *chair* or *armchair* make up the synset *furniture*. In fact, the synset tree goes up to *root node* {*entity*}.

As said, such hyponym relation is transitive in nature, e.g. if an *armchair* is a kind of *chair* and if a *chair* is a kind of *furniture*, then an *armchair* is a kind of *furniture*. WordNet distinguishes between types (general nouns) and instances (specific people, countries, and geographic entities), e.g. *book* is a type of *publication*, *Abraham Lincoln* is an instance of *President.* Instances are always denoted as *leaves (terminal nodes*) in synset tree hierarchies.

Major lexical relations include:

*   *Synonymy*: words with similar meaning

*   *Polysemy*: words with more than single sense

*   *Hyponymy**/**Hypernymy*: *IS-A* relation between words

*   *Meronymy/Holonymy*: *part-whole* relation between words

*   *Antonymy*: opposite meanings between words

*   *Troponymy*: applicable for verbs, e.g. whisper is toponym of speak.

Figure [6.5](#533412_1_En_6_Chapter.xhtml_Fig5) shows the major lexical relations capture in WordNet with examples.![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig5_HTML.png)

Fig. 6.5

Major lexical relations captured in WordNet with examples

### 6.5.5 Applications of WordNet and Thesauri?

*WordNet* and *Thesauri* applications include information extraction, information retrieval, question answering, medical informatics, and machine translation. WordNet has another common usage to determine words similarity with algorithms proposed, including to measure the distance(s) among words in WordNet synset graphs (trees), e.g. counting the number of edges among synsets. Intuitive words or synonyms are close to meaning. Many WordNet-based world similarity algorithms are implemented in a Perl package called WordNet::Similarity and a Python package using NLTK and SpaCy will be explored in the second part of NLP workshops.

## 6.6 Other Online Thesauri: MeSH

### 6.6.1 What Is MeSH?

*Medical Subject* *Thesaurus**, aka.* *MeSH* (MeSH [2022](#533412_1_En_6_Chapter.xhtml_CR19)) is a hierarchically organized vocabulary for indexing, cataloging, and searching biomedical and health-related information created by U.S. National Library of Medicine (NLM). MeSH contains subject headings that appear in MEDLINE/PubMed, NLM catalog, and other NLM databases. It consists of 177,000 entries, 26,142 biomedical titles and continues to soar as the literature expands. 2020 edition contains more than 25,000 subject headings, 4,400 approximately more since its launch in 1960. These headings are organized into an 11-level hierarchy with 83 subheadings. MeSH can be freely used via US NLM’s online MeSH browser (MeSH [2022](#533412_1_En_6_Chapter.xhtml_CR19)). MeSH headings are organized in a knowledge tree with 16 major branches:

A. Anatomy, B. Organisms, C. Diseases, D. Chemicals and Drugs, E. Analytical Diagnostics and Therapeutic Techniques and Equipment, F. Psychiatry and Psychology, G. Phenomena and Processes, H. Disciplines and Occupations, I. Anthropology, Education, Sociology and Social Phenomena, J. Technology, Industry, Agriculture, K. Humanities, L. Information Science, M. Named Groups, N. Health Care, V. Publication Characteristics and Z. Geographicals.

MeSH glossary contains several entry terms intended to be synonyms for canonical title terms in addition to hierarchical set of canonical terms.

### 6.6.2 Uses of the MeSH Ontology

MeSH ontology usage includes:

1.  1.

    synonyms as entry terms, e.g. *sucrose and saccharose*

2.  2.

    hypernyms from hierarchy, e.g. *sucrose is a glycosyl glycoside*

3.  3.

    index in MEDLINE/PubMED databases such as bibliographic database NLM contains 20 million journal articles with 10–20 MeSH terms manually assigned to each article.

## 6.7 Word Similarity and Thesaurus Methods

## 6.8 Introduction

A *synonym* can be considered as a binary relationship between two synonyms or non-synonyms. *Similarity* or distance is a looser measure when two words share more semantic features with each other. *Similarity* is a relationship between sensations, e.g. *bank* is usually not similar to *slope*, but in some cases, they may have the same meaning, e.g. *bank*[*1*] is similar to *fund*[*3*], and *bank*[*2*] is similar to *slope*[*5*], in which the similarity can be calculated by word sense relationship in a sentence.

Word similarity is important because a good measure can be used in information retrieval, question answering, machine translation, natural language generation, language modeling, automatic paper scoring, and even plagiarism detection.

The difference between *word similarity* and *word relation* is that similar words are almost synonyms, e.g. *car, bicycle* are similar in concept but not a kind of *Is-A* relation, whereas related words can be related in any way, e.g. *car, gasoline* are highly related but not similar in semantic meaning.

There are two types of similarity algorithms: (1) *Thesaurus**-based algorithms* and (2) *Distributional algorithms*. *Thesaurus-based algorithms* are designed to examine adjacent words in a hypernym hierarchy with similar annotations or definitions. *Distribution algorithms* are designed to examine words with similar *distributional contexts*.

### 6.8.1 Path-based Similarity

*Path-based similarity* aims to examine two concepts in general. Two concepts are similar if they are in the vicinity of thesaurus hierarchy. Synset tree (graph), the distance (path) between two synset nodes can provide a good indication of semantic similarity between two concepts. This evaluation method is known as *path-based similarity* measurement. Figure [6.6](#533412_1_En_6_Chapter.xhtml_Fig6) depicts an example of path-based similarity for concept *car*. Note that all concepts have path value 1 point to themselves.![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig6_HTML.png)

Fig. 6.6

Path-based similarity for concept related to *car*

For example:

*pathlen(car, car) = 1*

*pathlen(car, automotive) = 2*

*pathlen(car, truck) = 3*

*pathlen(car, minibike) = 5*

*pathlen(car, transport) = 5*

*pathlen(car, artifact) = 7*

*pathlen(care, tableware) = 10*

*pathlen(car, fork) = 12*

In general:![$$ {\displaystyle \begin{array}{l}\mathrm{pathlen}\left({c}_1,{c}_2\right)=1+\mathrm{nos}.\mathrm{of}\ \mathrm{edges}\ \mathrm{in}\ \mathrm{the}\ \mathrm{shortest}\ \mathrm{path}\;\mathrm{at}\;\mathrm{hypernym}\ \mathrm{graph}\ \\ {}\mathrm{between}\ \mathrm{sense}\ \mathrm{nodes}\;c1\ and\ c2.\end{array}} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ1.png)(6.1)where pathlen(*c*[*1*], *c*[*2*]) ranges from 0 to 1.The path-based similarity simpath(*c*[*1*], *c*[*2*]) of two nodes (concepts) is given by![$$ \mathrm{simpath}\left({c}_1,{c}_2\right)=\frac{1}{\mathrm{pathlen}\left({c}_1,{c}_2\right)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ2.png)(6.2)![$$ \mathrm{wordsim}\;\left({w}_1,{w}_2\right)=\max\;\left(\mathrm{simpath}\left({c}_1,{c}_2\right)\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equa.png)![$$ \forall {c}_1\in \mathrm{senses}\ \left({w}_1\right),{c}_2\in \mathrm{senses}\ \left({w}_2\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ3.png)(6.3)

Using *car* concept as example:

*simpath(car, car) = 1/1 = 1.0*

*simpath(car, automotive) = 1/2 = 0.50*

*simpath(car, truck) = 1/3 = 0.33*

*simpath(car, minibike) = 1/5 = 0.20*

*simpath(car, transport) = 1/5 = 0.20*

*simpath(car, artifact) = 1/7 = 0.14*

*simpath(car, tableware) = 1/10 = 0.10*

*pathlen(car, fork) = 1/12 = 0.08*

### 6.8.2 Problems with Path-based Similarity

Let us assume every link denotes a uniform distance. It seems that *car* to *minibike* is closer than *car* to *transport* because higher synsets are more *abstract* in synset tree, e.g. *object* is abstract than *artifact*, *transport* is abstract than *vehicle,* etc.

Despite *simpath(car, minibike)* and *simpath(car, transport)* have identical values, their *semantic relationship* between each other is different, naturally synsets in other branch of the synset tree are less related in concept, e.g. *car* vs *tableware* or even *fork*.

Thus, it is suggested to have a metric that can represent the cost of each edge independently, so that words associated with abstract nodes should have less similarity scores.

### 6.8.3 Information Content Similarity

The *Information Content Similarity* metric uses information content to assess semantic similarity in taxonomy which was first proposed by Prof. Philip Resnik, whose distinguished work *Using information content to evaluate sematic similarity in taxonomy* published in 1995 (Resnik [1995](#533412_1_En_6_Chapter.xhtml_CR22)).

Let us define *P(c)* as the probability of a random word in corpus for an instance of concept *c.* There is a unique random variable ranging from words formally associated with each concept in the hierarchy. For a given concept, each observed noun is either a member of the concept with probability *P(c)* or is not a member of the concept with probability *1-P(c)*. All words are members of the root node entity, i.e. *P(root)=1*, lower nodes in the hierarchy have lower probability.

Information content similarity is generally determined by counting against the corpus. When applying to *car* concept example, each instance of *car* counts toward frequency of *automotive, wheeled vehicle, vehicle,* etc. So given *word(c)* is the collection of all words that are children of node *c*, the probability of information content similarity *P(c)* in a corpus is given by Eq. ([6.4](#533412_1_En_6_Chapter.xhtml_Equ4)):![$$ P(c)=\frac{\sum_{w\in \mathrm{words}(c)}\ \mathrm{count}(w)}{N} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ4.png)(6.4)

Thus, (1) words(transport) *=* {transport, wheeled vehicle, automotive, car, truck, motorcycle, minibike} and (2) words(automotive) *=* {car, truck}.

A synset tree of car associated with *P*(*c*) up to transport level in each corpus is shown in Fig. [6.7](#533412_1_En_6_Chapter.xhtml_Fig7).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig7_HTML.png)

Fig. 6.7

Synset tree of “*car*” with associated *P(c)* (up to *transport* level in the corpus)

Information content (IC) is given by![$$ IC(c)=-\log\;P(c) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ5.png)(6.5)where the lowest common subsume (LCS) is given by![$$ \mathrm{LCS}\left({c}_1,{c}_2\right)=\mathrm{the}\ \mathrm{lowest}\ \mathrm{common}\ \mathrm{subsumer} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ6.png)(6.6)i.e. the lower node in hierarchy that subsumes (is a hypernym of) both *c*[1] and *c*[2] is ready to apply *information content* as a similarity metric.

### 6.8.4 The Resnik Method

*Resnik Method* (Resnik [1995](#533412_1_En_6_Chapter.xhtml_CR22), [1999](#533412_1_En_6_Chapter.xhtml_CR23)) refers to the similarity between two words that are in the vicinity of their common information. It is defined to measure the most informative common information contents, i.e. (lowest) subsumer (MIS/LCS) of two nodes, given by![$$ {\mathrm{sim}}_{\mathrm{resnik}}\;\left({c}_1,{c}_2\right)=-\log\;P\left(\mathrm{LCS}\left({C}_1,{C}_2\right)\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ7.png)(6.7)

### 6.8.5 The Dekang Lin Method

*Dekang Lin method* was proposed by Prof. Dekang Lin with his work *Information-Theoretic Definition of Similarity* at ICML in 1998 (Lin [1998](#533412_1_En_6_Chapter.xhtml_CR17)). It determines the similarity between concepts A and B is not only what they have in common but also the differences between them. It concerns with (1) *commonality* and (2) *difference*. *Commonality*, denoted by *IC(*common*(A,B))* means A and B are more in common that has more *similarity*. *Difference*, denoted by *IC(*description*(A,B) − IC(*common*(A,B))* means more differences between A and B that has less *similarity*.

*Similarity* theorem is similarity between A and B measured by the ratio between amount of information required to state commonality of A and B, the information required to describe what *A* and *B* are given by![$$ \mathrm{simLin}\left(A,B\right)\hbox{--} \log\;P\left(\mathrm{common}\left(A,B\right)\right)/\log\;P\left(\mathrm{description}\;\left(A,B\right)\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ8.png)(6.8)He further modified *Resnik method* demonstrating that information in common is twice the LCS information content given by:![$$ \mathrm{SimLin}\left({c}_1,{c}_2\right)=\frac{2x\log P\left(\mathrm{LCS}\left({c}_1,{c}_2\right)\right)}{\log P\left({c}_1\right)+\log P\left({c}_2\right)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ9.png)(6.9)Using *car* concept as example:![$$ {\displaystyle \begin{array}{l}\mathrm{SimLin}\left(\mathrm{car},\mathrm{minibike}\right)=\frac{2x\log P\left(w\mathrm{heeled}\ \mathrm{vehicle}\right)}{\log P\left(\mathrm{car}\right)+\log P\left(\mathrm{minibike}\right)}\\ {}\kern5.52em =\frac{2x\log P(0.102)}{\log P(0.00872)+\log P(0.000537)}=0.372\end{array}} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equb.png)![$$ \mathrm{SimLin}\left(\mathrm{car},\mathrm{truck}\right)=\frac{2x\log P\left(\mathrm{automotive}\right)}{\log P\left(\mathrm{car}\right)+\log P\left(\mathrm{truck}\right)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equc.png)![$$ =\frac{2x\log P(0.0172)}{\log P(0.00872)+\log P(0.00117)}=0.707 $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equd.png)

This calculation showed that *car* is related to *truck* than *minibike* at hierarchy tree in Fig. [6.10](#533412_1_En_6_Chapter.xhtml_Fig10).

### 6.8.6 The (Extended) Lesk Algorithm

*The (extended)* *Lesk Algorithm* uses a thesaurus-based to measure glosses which contain similar words for concept similarity. For instance, *drawing paper* is a type of paper for *drafting, including the art of transferring designs from specially prepared paper to a glass, wood, or even metal surface*.

For all n-word phrases which appear in two glosses:

1.  1.

    Add a score of *n*²

2.  2.

    *Paper* and specially prepared for 1 + 2² = 5

3.  3.

    Evaluate the overlaps for other relations which define glosses of hypernyms and hyponyms

The extended Lesk for similarity (sim[*e*Lesk]) is given by![$$ {\mathrm{sim}}_{e\mathrm{Lesk}}\left({c}_1,{c}_2\right)=\sum \limits_{r,q\in RELS} overlap\left( gloss\left(r\left({c}_1\right)\right),\kern0.5em gloss\left(q\left({c}_2\right)\right)\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ10.png)(6.10)

## 6.9 Distributed Similarity

### 6.9.1 Distributional Models of Meaning

*Distributional models* of meaning can be considered as a kind of *vector space models* of meaning. Prof. Zellig Harris (1909–1992) claimed that *oculist and eye-doctor… occur in almost the same environments…* (Harris [1954](#533412_1_En_6_Chapter.xhtml_CR13)) which means A & B is *synonym* if *A and B have almost identical environment*s. Sir John R Firth (1890–1960) also stated that *you shall know a word by the company it keeps!* (Firth [1957](#533412_1_En_6_Chapter.xhtml_CR11)):

*   [6.41] *A bottle of Baileys is on the table*.

*   [6.42] *Many coffee drinkers like Baileys*.

*   [6.43] *Baileys will make you drunk*.

*   [6.44] *We make Baileys out of Irish whiskey and cream*.

Humans can guess *Baileys* from context words is an *alcoholic coffee beverage flavored with cream and Irish whiskey*. This means that two words are *semantically similar* if they are similar in context of the word being used for algorithm interpretation.

### 6.9.2 Word Vectors

*Word vector* is a vector of *weights*. In a simple *1-of-N* encoding every element in the vector is associated with a word in vocabulary. Word encoding is vector where the corresponding element is set to one, and other elements are zero.

Given a target word *w*, assume there is a binary feature *f*[*i*] for each *N* words in lexicon *v*[*i*], the word vector is given by:![$$ W=\left({f}_1,{f}_2,{f}_3,\dots {f}_N\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ11.png)(6.11)Apply to above *Baileys’* example, if *w = Baileys*, *f*[*1*] *= coffee*, *f*[*2*] *= whiskey*, *f*[*3*] *= beer*, *f*[*4*] *= cream*,…![$$ w=\left(1,1,0,1,\dots \right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ12.png)(6.12)

### 6.9.3 Term-Document Matrix

Text data is denoted as a matrix in this method. The rows represent sentences from the data to be analyzed and columns represent words of the matrix. Each cell is the counting of term *t* in a document *d:tf*[*t,d*], and each document is a counter vector in **ℕͮ** .

Figure [6.8](#533412_1_En_6_Chapter.xhtml_Fig8) shows a *term-document matrix* to investigate the relationships of four important words: *battle*, *soldier*, *fool,* and *trick* from six famous literatures: *As you like it, Henry V, Julius Caesar,* and *Twelfth Night* extracted from *The Complete Works of Shakespeare* by William Shakespeare (1564–1616) (Shakespeare [2021](#533412_1_En_6_Chapter.xhtml_CR24)), *The Adventures of Sherlock Holmes* (Doyle [2019](#533412_1_En_6_Chapter.xhtml_CR10)), and *Moby Dick* by Herman Melville (1819–1891) (Melville [2012](#533412_1_En_6_Chapter.xhtml_CR18)).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig8_HTML.png)

Fig. 6.8

Term-document matrix of 6 famous English literature

It showed that:

1.  1.

    two documents *Julius Caesar* and *Henry V* are similar if their term-document vectors are similar as in Fig. [6.9](#533412_1_En_6_Chapter.xhtml_Fig9).

![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig9_HTML.png)

Fig. 6.9

Term-document matrix comparison by document vectors

1.  2.

    each word is a count vector in **ℕ**^D as a row, Fig. [6.10](#533412_1_En_6_Chapter.xhtml_Fig10) shows row vector for the word *fool* across these six documents.

![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig10_HTML.png)

Fig. 6.10

Illustration of count vector for six documents domain

1.  3.

    two words are semantically similar if their word vectors are similar, e.g. *fool* and *trick*. It makes sense because they are related to each other *semantically* as compared with *battle* and *soldier*, as shown in Fig. [6.11](#533412_1_En_6_Chapter.xhtml_Fig11).

![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig11_HTML.png)

Fig. 6.11

Sample of two similar word by vector comparison across six documents

A term-context matrix can be formed using smaller context, e.g. *a set of 10 successive words from a paragraph or search engine*. A word is now defined by a vector over the number of context words, which can be an entire document, literature, or a list of words in a search engine, etc.

There is an argument as to whether raw counts can be used. *tf-idf (term frequency and inverse document frequency)* are commonly used in place of raw term counts for *term-document matrix* whereas *Positive Point-wise Mutual Information* *(**PPMI**)* method for *term-context matrix,* respectively.

### 6.9.4 Point-wise Mutual Information (PMI)

Point-wise Mutual Information (PMI) is to evaluate whether events x and y co-occur more than if they are independent given by![$$ PMI\left(X,Y\right)={\log}_2\frac{P\left(x,y\right)}{P(x)(y)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ13.png)(6.13)For word similarity measurement application, Church and Hanks ([1990](#533412_1_En_6_Chapter.xhtml_CR7)) proposed PMI between two words given by![$$ PMI\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)={\log}_2\frac{P\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)}{P\left({\mathrm{word}}_1\right)P\left({\mathrm{word}}_2\right)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ14.png)(6.14)

Niwa and Nitta ([1994](#533412_1_En_6_Chapter.xhtml_CR20)) proposed Positive PMI (or PPMI) by replacing all PMI values less than zero into zero values, which is now commonly used in PMI calculations for document similarity comparison.

### 6.9.5 Example of Computing PPMI on a Term-Context Matrix

Given matrix *F* with *C* columns (contexts), *W* rows (words) and *f*[*ij*] is the number of times *w*[i] occurs in context c[j], Positive PMI(PPMI) between *word*[*1*] and *word*[*2*] is given by:![$$ \mathrm{PPMI}\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)=\max \left({\log}_2\frac{P\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)}{P\left({\mathrm{word}}_1\right)P\left({\mathrm{word}}_2\right)},0\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ15.png)(6.15)where:![$$ \left\{\begin{array}{c} PMI\left(W,C\right),\kern0.5em if\ PMI\left(W,C\right)&gt;0\\ {}\kern4.75em 0,\kern0.75em if\ PMI\left(W,C\right)&lt;0\end{array}\right. $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ16.png)(6.16)![$$ p\left(W,C\right)=\frac{f_{ij}}{\sum_{i=1}^W\kern0.24em {\sum}_{j=1}^C\;{f}_{ij}},p\left({W}_i\right)=\frac{\sum_{j=1}^C\;{f}_{ij}}{N},\kern0.62em p\left({C}_j\right)=\frac{\sum_{i=1}^W\;{f}_{ij}}{N} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ17.png)(6.17)in which: *p(W, C)* is the probability of considering *target word W* and *context word C* together. *p(W)* and *p(C)* is the probability of occurring *target word W* and *context word C*, if they are independent *f*[*ij*] is the number of times *W*[*i*] occurs in context *C*[*j*].Let us use the previous document term matrix of six English literatures as example to calculate word and context of total counts and probabilities as shown in Figs. [6.12](#533412_1_En_6_Chapter.xhtml_Fig12) and [6.13](#533412_1_En_6_Chapter.xhtml_Fig13).![$$ P\left(W=\mathrm{fool},C=\mathrm{As}\;\mathrm{You}\;\mathrm{Like}\;\mathrm{It}\right)=37/225=0.164 $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Eque.png)![$$ P\left(W=\mathrm{fool}\right)=111/225=0.493 $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equf.png)![$$ P\left(C=\mathrm{As}\;\mathrm{You}\;\mathrm{Like}\;\mathrm{It}\right)=41/225=0.182 $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equg.png)![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig12_HTML.png)

Fig. 6.12

Term-context matrix of six contexts with word and context total counts

![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig13_HTML.png)

Fig. 6.13

Term-context matrix of six contexts with word and context total probabilities

Let us calculate PMI score for the word *fool* co-occurred with context from C1 = As You Like It based on the above information from Fig. [6.13](#533412_1_En_6_Chapter.xhtml_Fig13).

Using ![$$ \mathrm{PMI}\left(W,C\right)=\log \frac{p\left(W,C\right)}{p(W)p(C)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_IEq1.png) ![$$ PMI\left(\mathrm{fool},C1\right)=\log \frac{0.164}{0.493\ast 0.182}=0.604 $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ18.png)(6.18)Similarly, the rest of PMI values for this term-context matrix are calculated as follows in Fig. [6.14](#533412_1_En_6_Chapter.xhtml_Fig14):![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig14_HTML.png)

Fig. 6.14

Term-context matrix of six contexts with PPMI values

Note that: ![$$ \mathrm{PPMI}\left(W,C\right)=\left\{\begin{array}{c}\mathrm{PMI}\left(W,C\right),\mathrm{if}\kern0.24em \mathrm{PMI}\left(W,C\right)&gt;0\\ {}0, if\kern0.24em \mathrm{PMI}\left(W,C\right)&lt;0\end{array}\right\} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_IEq2.png)  from ([6.16](#533412_1_En_6_Chapter.xhtml_Equ16))

### 6.9.6 Weighing PMI Techniques

It is noted that PMI is biased toward infrequent events from above matrix such as rare words have high PMI values. There are two possible methods to improve PMI values: (1) apply add-k smoothing, e.g. *add-1* *Smoothing* and (2) assign rare words with higher probabilities.

### 6.9.7 K-Smoothing in PMI Computation

Since PMI is usually biased with infrequent events, K-smoothing method can be solution. For example, apply *add 2* *Smoothing* (i.e., set *k* = 2) in every cell of co-occurrence matrix as in Fig. [6.15](#533412_1_En_6_Chapter.xhtml_Fig15) and see how it works.![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig15_HTML.png)

Fig. 6.15

Term-context matrix of six contexts with word and context total count with Add-2 Smoothing

The corresponding probabilities matrix after Add-2 Smoothing is shown in Fig. [6.16](#533412_1_En_6_Chapter.xhtml_Fig16).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig16_HTML.png)

Fig. 6.16

Term-context matrix of six contexts with word and context total prob. with Add-2 Smoothing

The Term-context matrix with PPMI values after applying *Add-2* *Smoothing* is shown in Fig. [6.17](#533412_1_En_6_Chapter.xhtml_Fig17).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig17_HTML.png)

Fig. 6.17

Term-context matrix of six contexts with PPMI values with Add-2 smoothing

It may have certain improvement in PPMI values giving the rate context words theoretically.

However, there were not many improvements in this case.

Another method to achieve is by raising context probabilities to a certain factor α, say 0.8.![$$ PPM{I}_{\alpha}\left(w,c\right)=\max \left(\log \frac{P\left(w,c\right)}{P(w){P}_{\alpha }(c)},0\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ19.png)(6.19)where: ![$$ {P}_{\alpha }(c)=\frac{\mathrm{count}{(c)}^{\alpha }}{\sum_c\ \mathrm{count}{(c)}^{\alpha }} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_IEq3.png) For example: say *P(a) = 0.95* and *P(b) = 0.05*:![$$ {P}_{\alpha }(a)=\frac{0.95^{0.8}}{0.95^{0.8}+{0.05}^{0.8}}=0.913,{P}_{\alpha }(b)=\frac{0.05^{0.8}}{0.95^{0.8}+{0.05}^{0.8}}=0.083\. $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ20.png)(6.20)Results using *α* = 0.8 and 0.9 are shown in Figs. [6.18](#533412_1_En_6_Chapter.xhtml_Fig18) and [6.19](#533412_1_En_6_Chapter.xhtml_Fig19), respectively.![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig18_HTML.png)

Fig. 6.18

Term-context matrix of six contexts with PPMI values with *α* = 0.80

![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig19_HTML.png)

Fig. 6.19

Term-context matrix of six contexts with PPMI values with *α* = 0.90

### 6.9.8 Context and Word Similarity Measurement

When applying context and world similarity measurement against context and word vector, remember that cosine for computing similarity is given by![$$ \cos \left(\overrightarrow{v},\overrightarrow{w}\right)=\frac{\overrightarrow{v}\cdotp \overrightarrow{w}}{\left|\overrightarrow{v}\right|\left|\overrightarrow{w}\right|}=\frac{\sum_{i=1}^N\;{v}_i{w}_i}{\sqrt{\sum_{i=1}^N\;{v_i}^2}\sqrt{\sum_{i=1}^N\;{w_i}^2}} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ21.png)(6.21)where *v*[*i*] is PPMI value for *word v* in *context i*; *w*[*i*] is PPMI value for *word w* in *context I*, *cos(v,w)* is the cosine similarity of *v* and *w*.*Context* and *word similarity* measurement of six literatures is shown in Fig. [6.20](#533412_1_En_6_Chapter.xhtml_Fig20).![](images/533412_1_En_6_Chapter/533412_1_En_6_Fig20_HTML.png)

Fig. 6.20

Context and Word Similarity from six sample literature

For context comparison, cosine similarity measurement is performed *between C1 As You Like It* and other five literatures, in which *cosine (C1, C2)* have the highest *0.453* as compared with others ranging from *0.044 (C3:Julius Caesar)* and *0.157 (C6:Moby Dick)*. It showed that it makes sense as the context of *As You Like It* has theme similarity with *Twelfth Night* than other literatures.

For word comparison, comparison is performed at *W4: trick* with three other words across six literatures, in which cosine *W4:trick, W3:fool* have the highest similarities among other two words *W1:battle* and *W2:Solder* which in fact they are related in meanings and English usage.

It also showed other possible similarity measurements include *Jaccard, Dice*, and *JS*s methods given by![$$ {\mathrm{sim}}_{\mathrm{Jaccard}}\left(\overrightarrow{v},\overrightarrow{w}\right)=\frac{\sum_{i=1}^N\kern0.24em \min \left({v}_i,{w}_i\right)}{\sum_{i=1}^N\kern0.24em \max \left({v}_i,{w}_i\right)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ22.png)(6.22)![$$ {\mathrm{sim}}_{\mathrm{Dice}}\left(\overrightarrow{v},\overrightarrow{w}\right)=\frac{2x{\sum}_{i=1}^N\min \left({v}_i,\kern0.62em {w}_i\right)}{\sum_{i=1}^N\left({v}_i+{w}_i\right)} $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equ23.png)(6.23)![$$ {\mathrm{sim}}_{\mathrm{JS}}\left(\overrightarrow{v}\parallel \overrightarrow{w}\right)=D\left(\overrightarrow{v\;}\;|\kern0.24em \frac{\overrightarrow{v}+\overrightarrow{w}}{2}\right)+D\left(\overrightarrow{w\;}\;|\kern0.24em \frac{\overrightarrow{v}+\overrightarrow{w}}{2}\right) $$](images/533412_1_En_6_Chapter/533412_1_En_6_Chapter_TeX_Equh.png)

### 6.9.9 Evaluating Similarity

Like N-grams, similarity methods have (1) intrinsic and (2) extrinsic evaluation schemes. Intrinsic evaluation refers to the correlation between similarity scores of algorithms and human words. Extrinsic evaluation, also called task-based or end-to-end evaluation, refers to detect misspellings, word sense disambiguation (WSD), and use in grading essays or TOEFL multiple choice vocabulary tests.

Exercises

1.  6.1

    What is semantic analysis? State and explain the importance of semantic analysis in NLP. Give 2 live examples for illustration.

2.  6.2

    State and explain how humans are good in semantic analysis. Give 2 daily life examples to support your answers.

3.  6.3

    What is the difference between lexical vs compositional semantic analysis? Each of them gives 2 examples to support your answers.

4.  6.4

    What is word sense in linguistic? State and explain any 5 basic types of lexical semantics and their word senses. For each of them, give 2 examples for illustration.

5.  6.5

    What is Zeugma is linguistic and why is important in NLP? Give 2 live example to illustrate how Zeugma Test for testing semantic correctness of sentences/utterances.

6.  6.6

    What are the major concerns and difficulties encountered in word sense disambiguation (WSD). Give one example for each concern to support your answers.

7.  6.7

    State and explain FOUR major methods to tackle word sense disambiguation (WSD). Which one(s) is(are) commonly used in NLP application nowadays to tackle WSD? Why?

8.  6.8

    What is Synsets in WordNet framework? Give 2 examples on how it works to support your answers.

9.  6.9

    What is Path-based Similarity in Semantic Analysis? Use *book* as the basic synset to construct a synset tree like Fig. [6.9](#533412_1_En_6_Chapter.xhtml_Fig9) and calculate all the related Path-based Similarity between different concepts related to *book*.

10.  6.10

    Based on the synset tree created in question 6.9, calculate the similarity values by using: (1) Resnik Method and (2) Dekang Lin Method and compare them with the ones calculated in 6.9.

11.  6.11

    What is distributed similarity? State and explain methods used for distributed similarity measurement.

12.  6.12

    Use four famous literatures: (1) Moby Dick (Melville [2012](#533412_1_En_6_Chapter.xhtml_CR18)), (2) Little Women by Louisa Mary Alcott (1832–1888) (Alcott [2017](#533412_1_En_6_Chapter.xhtml_CR2)), (3) The Adventures of Sherlock Holmes (Doyle [2019](#533412_1_En_6_Chapter.xhtml_CR10)), and (4) War and Peace by Leo Tolstoy (1828–1910) (Tolstoy [2019](#533412_1_En_6_Chapter.xhtml_CR26)) as context documents, and select ANY 4 words (wisely) to illustrate how term-context matrix, PMI and PPMI for document and word similarity measurement in semantic analysis.

13.  6.13

    Repeat question 6.12 by using K-smoothing method for PMI/PPMI calculations (with *k* = 1 and 2) and different values of α and compare them with results found in 6.12\. Explain why it can/cannot be improved.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_7](https://doi.org/10.1007/978-981-99-1999-4_7)

# 7. Pragmatic Analysis and Discourse

Raymond S. T. Lee^([1](#533412_1_En_7_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 7.1 Introduction

*Pragmatics* and *discourse* *analysis* (Bender and Lascarides [2019](#533412_1_En_7_Chapter.xhtml_CR3); Cruse [2011](#533412_1_En_7_Chapter.xhtml_CR5); Goddard [1998](#533412_1_En_7_Chapter.xhtml_CR7); Kroeger [2019](#533412_1_En_7_Chapter.xhtml_CR16)) refer to the study of language in context meaning of sentences/utterances unlike word layers, syntax, grammatic relationship, semantic and meaning presentations learnt in previous chapters.

*Pragmatics analysis* focuses on *context meaning*. Discourse analysis studies social context in written and spoken language. They consist of structured, coherent, and cohesive sets of sentences/utterances to reflect what constitutes an utterance versus a set of unrelated sentences and how the text is related.

There are two types of discourse in daily life: (1) *monologu*e and (2) *dialogue*. A *monologue* is a one way communication between a *speaker (writer)* and an *audience (reader)*, e.g. read or write a book, watch a TV show or a play, listen to a speech, attend a presentation, or a lecture depends on the deposition of dialogue. *Dialogue* refers to participation in turn to speaker and hearer. It has a two-way or multiple ways of communications.

There are also two types of dialogue: (1) *human-to-human*, e.g. daily conversations, group discussions, and (2) (a) *human-to-computer interaction* (HCI), e.g. conversational agent, chatbot in NLP, and (b) *computer-to-computer interaction* (CCI), e.g. cross machines verbal communication in smart city and intelligent transportation system, multi-agent based bargain and negotiation systems, etc.

## 7.2 Discourse Phenomena

There are many discourse phenomena solved by humans naturally, but some like conference resolution required a lot of effort by machine to solve.

### 7.2.1 Coreference Resolution

*Coreference* *resolution* (Bender and Lascarides [2019](#533412_1_En_7_Chapter.xhtml_CR3); Goddard [1998](#533412_1_En_7_Chapter.xhtml_CR7)) is a task to identify all linguistics expressions, also known as *mentions* which correspond to real-word entity described in the text. These mentions are assembled and replaced by correct pronouns and noun phrases. It is simple by humans but always mistaken by machines. For example:

*   [7.1] *Jack saw Andrew in the examination hall. He looked nervous.*

*   [7.2] *Jack saw the student in the examination hall. He looked nervous.*

Human and machine will likely consider the first subject mentioned in foregoing sentence/utterance as reference to pronoun of the following sentence. For instance, *He* in [7.1] will refer to *Jack*. However, coreference resolution by human perspective in [7.2] will consider *He* may not refer to *Jack* but *the student* as it is natural and logical to relate *student* with examination.

Example below is more obvious:

*   [7.3] *Jane talked to Amy about her examination result. She looked worry.*

*   [7.4] *Jane talked to Amy about her examination result. She felt sorry about it.*

*She* in [7.3] should refer probably to *Amy* is worried as she participated the examination instead of *Jane*.

*She* in [7.4] should probably refer to *Jane* instead of *Amy* participated the examination but *Jane* is more likely to *feel sorry* as empathy to *Amy*.

Humans can discern the above naturally by context and common sense or world knowledge but confound computers to develop judgement.

### 7.2.2 Why Is it Important?

Let us look at some standard situations prior to complex coreference resolution cases:

*   [7.5] *Jack gives Ian 1,000 dollars. He is generous.* (original sentence)

*   [7.6] *Jack gives Ian 1,000 dollars. Jack is generous*. (with coreference resolution)

or compact cases handled by computer satisfactorily:

*   [7.7] *“I voted for Jack as he is more aligned to my values”, Ian said* (original sentence)

*   [7.8] *“Ian voted for Jack as Jack is more aligned to Ian’s values”, Ian said* (with coreference resolution)

From The Adventures of Sherlock Holmes (Doyle [2019](#533412_1_En_7_Chapter.xhtml_CR6)):

*   [7.9] *I was seized with a keen desire to see Holmes again, and to know how was employing his extraordinary powers.* (original sentence)

*   [7.10] *Watson was seized with a keen desire to see Holmes again, and to know how Holmes was employing Holmes’ extraordinary powers* (with coreference resolution)

or more challenging sentences of famous discourse from *A Scandal in Bohemia*:

*   [7.11] *To Sherlock Holmes, she is always “ the woman”. I have seldom heard him mention her under any other name.* (original sentence)

*   [7.12] *To Sherlock Holmes, Irene Adler is always “the woman”. Watson has seldom heard Holmes mention Irene Adler under any other name.* (with coreference resolution)

[7.11] is more challenging as the reference name *Irene Adler* for *she* did not occur, but after two sentences, there is no emotion akin to affection for *Irene Adler*.

This phenomenon is called *cataphor* to acquire meaning from a subsequent word or phrase in linguistics.

The subsequent phrase (or word group) is called *antecedent* or a referent against anaphora, a rhetorical term for a phrase (or word group) repetition at the start of consecutive sentences/utterances used in many English sentences’ construction, i.e. [7.5], [7.7], [7.9] are reference terms mentioned repetitively prior pronouns replacement.

Coreference resolution is a versatile tool applied in many NLP applications including text understanding and analysis, information retrieval and extraction, text summarization, machine translation, and even sentiment analysis. It is a great way to obtain unambiguous sentences comprehensible by computers.

### 7.2.3 Coherence and Coreference

#### 7.2.3.1 What Is Coherence?

In linguistics, *coherence* (Bender and Lascarides [2019](#533412_1_En_7_Chapter.xhtml_CR3); Goddard [1998](#533412_1_En_7_Chapter.xhtml_CR7)) refers to meaning relationships between individual units, which can be sentences (discourses) or textual statements. Texts appear to have logical and semantical consistency for reader or hearer due to these relations.

*Coherence-oriented* text analysis is primarily concerned with the construction and configuration of meaning in a text, that is, how various components are connected to make the text meaningful to recipient as a random sequence of disjointed phrases and clauses.

In other words, if a text has coherence, its parts are well-connected and head for the same direction. Without coherence, a discussion or utterance may neither make sense nor follow by audience. It has both verbal and written languages significance.

Here are some coherence examples:

*   [7.13] *History* *reveals that* *humans* *have come a long way from birth.* *They* *have invented many* *new technologies* *that improve the standard of living. However,* *technologies* *that are supposed to provide us a better world are sometimes end up to disaster, such as the invention of* *nuclear weapons, environmental pollution, and the extinction of some animal species.*

In [7.13], coherence terms *History→ humans→ They→ technologies→ nuclear weapons* with repetitive terms and concepts provide a stream of ideas flow and knowledge for hearer or reader to understand the message conveyed in this passage.

#### 7.2.3.2 What Is Coreference?

*Coreference* (*co-reference*) appears when two (or group of) terms refer to the same person or thing with a unified reference to achieve linguistic coherence. For example:

*   [7.14] *Jack said Helen would arrive soon, and she did.*

*   *– Helen* and *she* refer to the same person.

Conference is not always trivial to determine, e.g.

*   [7.15] *Jack said he would join the term* vs

*   [7.16] *Jack told Ian to come, he smiled*.

When comparing [7.15] vs [7.16], [7.15] is trivial as there is only a subject (noun) that *he* can refer to (i.e. *Jack*), while *he* in [7.16] can refer to either *Jack* or *Ian*.

Determining coreference expressions are important in many NLP applications such as information retrieval and extraction, text summarization and dialogues understanding in Q&A chatbot systems.

### 7.2.4 Importance of Coreference Relations

To understand the meaning of a coreference relationship, let us look at how to extract key information or summarize the following text:

*   [7.17] *XYZ bank is continuing to struggle with severe financial problems. According to finance news report, their CEO Charles Smith will announce to step-down at the press conference tomorrow morning*.

The texts in [7.17] are coherent with well-structured coreference in a typical news article. Coherence concept terms are also used to extract information:

*   [XYZ bank] → [financial problem] → [CEO] → [Charles Smith] → [step down] → [press conference] → [tomorrow morning]

A reasonable text summary may be:

*   [7.18] *The CEO of XYZ bank Charles Smith will announce his step-down at tomorrow morning’s press conference*.

This example shows the coherent relationships between text segments, where the first sentence provides context weights of the second sentence.

Remarks: A well-structured text summarization/information extraction case will and should match with *Fillmore’s Case Roles Theory* with well-defined: agent, patient, location, time, purpose, beneficiary, possessor, instrument etc., in other words, a well coherence text message and utterance regards the first sentence as the *opening* of a speech followed by *elaboration* of an open statement in coreference relation with a *thematic relation* like watching a movie or a TV show.

Further to elaboration and thematic relation, *coreference relation* has another type called *inference-type*. It regards first sentence/utterance as *claims* followed by *explanation* of claims sentence. For inference argument, the first sentence is the *effect* followed by *cause(s)* of the following sentences:

*   [7.19] *Jack keeps Ian’s car key. He was drunk last night*. (coherence) vs

*   [7.20] *Jack keeps Ian’s car key. He wants to see movie tonight*. (without coherence)

Coherence occurred in [7.19] as the first statement has relevance to the second statement with pragmatic meaning, whereas the second statement is *probably* an explanation, or a *cause* of the event where *Jack* keeps *Ian’s* car key because *Ian* was drunk by common sense/world knowledge. Thus, *He* should be *Ian* instead of *Jack* by inference.

While two statements in [7.20] have neither coherence nor logic *cause–effect* relationship between them, it is difficult to judge whether *He* in the second statement should refer to *Jack* or *Ian*. Thus, *Jack* regards as the subject and the referent *He* in usage of English although it may be incorrect.

### 7.2.5 Entity-Based Coherence

Let’s look at the following examples:

*   [7.21] *Helen went to the superstore to buy a cello*.

*   [7.22] *She had frequented the store for a long time*.

*   [7.23] *She was delighted to buy the cello finally*.

*   [7.24] *She just discovered that the store is closed*.

*   [7.25] *It was the store Helen had frequented for a long time*.

*   [7.26] *She was delighted to buy that cello*.

*   [7.27] *The music generated by it is beautiful.*

*   [7.28] *It was closed when Helen arrived*.

Entity-based coherence models measure coherence to track salient central entities across utterances. *Centralization theory* (Grosz et al. [1995](#533412_1_En_7_Chapter.xhtml_CR8)) is a remarkable entity-based coherence theory for tracking whether entities (the so-called *Central Entity*, CE) are prominent at each point in a discourse model. For examples from [7.21] to [7.23] are *Helen* who will be the reference for *she* in these statements naturally. While CE in [7.25] is shifted from *the superstore* to *cello* in [7.26] and [7.27], CE is shifted back to *the store* in [7.28] to make it more complex.

## 7.3 Discourse Segmentation

### 7.3.1 What Is Discourse Segmentation?

*Discourse segmentation* is the task of determining the smallest non-overlapping discourse units, known as *elementary discourse units (EDUs),* which can be further categorized into (1) sentence segmentation and (2) sentence-level discourse segmentation.

The main purpose of discourse segmentation is to divide a text document (set of utterances) into a list of subtopics. This is often a higher-level simplification structure of a discourse. For example, an academic article is usually segmented into *abstract, introduction, methodology, implementation, results, discussion*, *conclusion,* etc. to comprehend.

There are (1) *unsupervised* and (2) *supervised* *discourse* *segmentation* methods. The applications of automatic discourse segmentation include (1) information extraction or retrieval and (2) text summarization on each segment separately.

### 7.3.2 Unsupervised Discourse Segmentation

*Unsupervised* *discourse* *segmentation* is a class usually presented as a linear segmentation of raw data and segmentation into multiple paragraph subtopics. *Unsupervised* means that the task is not given training data as examples to understand linear segmentation task. These examples involve splitting the text into multi-paragraph units to represent paragraphs of the original text. These algorithms rely on cohesion, which can be defined as the linguistic means of linking units of text together.

*Cohesion**-based approach* involves dividing text into subtopics, where sentences or paragraphs cohere to each other and reveal the relationship between two or more words in two units like synonyms.

*Cohesion* is the linking of text units based on linguistic means. Lexical cohesion is the use of similar words to link units of text with the same word, synonym or hypernym. For instance:

*   [7.29] *Yesterday was Jane’s birthday. Betty and Mary went to buy a present from the gift shop. Mary intended to buy a purse. “Don’t do that.”, mentioned Betty. “Jane already got one. She will ask you to return it.”*

Non-lexical cohesion approach using anaphora.

*   [7.30] *Peel, core and slice* *peaches* *and* *pineapples, then place* *these fruits* *in the skillet.*

Unsupervised discourse segmentation was proposed by Prof. Marti Hearst in his classical works on TextTiling in early 1990.

### 7.3.3 Hearst’s TextTiling Method

*Hearst’s TextTiling* (Hearst [1997](#533412_1_En_7_Chapter.xhtml_CR10)) is a typical discourse segmentation algorithm to subdivide explanatory text into multiple paragraphs or automatically grouped subtopic segments representing in the original text.

Hearst’s TextTiling method is a typical unsupervised method that no training dataset and prior knowledge base are required. Hearst’s original work used articles from *Stargazers*, a science magazine with *TextTiling method* to characterize article text messages into subtopics.

For example, consider a 21-paragraph science news article extracted from the magazine with a topic focused on reports of life on Earth and other plants, its contents are characterized into the following subtopic discussions (Hearst [1997](#533412_1_En_7_Chapter.xhtml_CR10)):

*   [Para 1–3] *Introduction – the search of life in space*

*   [Para 4–5] *The moon’s chemical composition*

*   [Para 6–8] *How early earth-moon proximity shaped the moon*

*   [Para 9–12] *How the moon helped life evolve on earth*

*   [Para 13] *Improbability of the earth-moon system*

*   [Para 14–16] *Binary/trinary star systems make life unlikely*

*   [Para 17–18] *The low probability of nonbinary/trinary systems*

*   [Para 19–20] *Properties of earth’s sun that facilitate life*

*   [Para 21] *Summary*

*TextTiling* is a technique to divide a full-length text document into coherent multi-paragraph units that correspond to a series of subtopic paragraphs as shown in example above. The algorithm assumes that during a subtopic discussion, a set of words is used, and subtopics changed significant parts of vocabulary accordingly.

The distribution of terms extracted from Stargazer text is assigned with a single-digit frequency for each sentence number, with spaces for zero frequencies (Hearst [1997](#533412_1_En_7_Chapter.xhtml_CR10)) as shown in Fig. [7.1](#533412_1_En_7_Chapter.xhtml_Fig1). It revealed that terms:

1.  1.

    occurred frequently throughout the text such as *moon* and *planet* are often indicative of main topic(s) of the text,

2.  2.

    less common but evenly distributed, such as *scientists* and *form* are both generic to create a subtopic title,

3.  3.

    like *space* and *star* occurred more frequent from sentences 5 to 20 and 60 to 90, while term *life* to *planet* occurred more frequent from sentences 58 to 78 which may create two distinct clusters of subtopic discussion, and

4.  4.

    like *life* to *species* have similar phenomena occurred to create a natural cluster between sentences 35 and 55 and conform with human judgement as subtopic discussion of *How the moon helped life evolve on earth*.

![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig1_HTML.png)

Fig. 7.1

Distribution of selected terms in Stargazer text (blanks mean zero frequency)

These results suggested that the logic behind sentences or paragraphs in subtopics are consistent with each other but not with paragraphs in adjacent topics.

### 7.3.4 TextTiling Algorithm

*TextTiling algorithm* (Hearst [1997](#533412_1_En_7_Chapter.xhtml_CR10)) for discourse segmentation and subtopic structure characterization using term repetition consists of three processes: (1) *tokenization*, (2) *lexical score determination,* and (3) *boundary identification*.

*Tokenization* includes converting words to lowercase, removing stop-words and root-words, and converting words into pseudo-sentences with the same length such as 15 words.

*Lexical score determination* includes calculating lexical cohesion scores for each gap between pseudo-sentences. This lexical cohesion score represents words similarity. For instance, take 10 pseudo-sentences each before and after *gap*, followed by the computation of cosine similarity between word vectors which is given by![$$ {\mathrm{sim}}_{\mathrm{cosine}}\left(\overrightarrow{b},\overrightarrow{a}\right)=\frac{\overrightarrow{b}\cdot \overrightarrow{a}}{\left|\overrightarrow{b}\;\right|\left|\overrightarrow{a}\right|}=\frac{\sum_{i=1}^N\kern0.24em {b}_i\times {a}_i}{\sqrt{\sum_{i=1}^N\;{b}_i^2}\sqrt{\sum_{i=1}^N\kern0.24em {a}_i^2}} $$](images/533412_1_En_7_Chapter/533412_1_En_7_Chapter_TeX_Equ1.png)(7.1)*Boundary identification* involves assigning a boundary distance to identify a new segment. Similarity is first created, and the depth value of similarity valley (*a*-*b*) + (*c*-*b*) is calculated as shown in Fig. [7.2](#533412_1_En_7_Chapter.xhtml_Fig2), then performed segmentation if the depth score value is greater than the threshold as shown in Fig. [7.3](#533412_1_En_7_Chapter.xhtml_Fig3).![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig2_HTML.png)

Fig. 7.2

Lexical score determination with similarity valleys

![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig3_HTML.png)

Fig. 7.3

Boundary identification with discourse segments

### 7.3.5 Supervised Discourse Segmentation

It is relatively easy to collect bounded training data using *supervised* *discourse* *segmentation* such as news reports from TV shows, paragraph segmentation in text or dialogue to find paragraphs in speech recognition output.

Several classifiers can be used to achieve supervised segmentation, one is called *feature set* which is a superset for unsupervised segmentation with often domain-specific utterance tokens and keywords.

Supervised discourse segmentation is also a model. It is (1) a classification task that uses one of the supervised classifier methods, such as SVM, Naïve Bayer, maximum entropy, etc. to distinguish whether sentence boundaries have paragraph boundaries, or (2) a sequence labeling task to label sentences with or without paragraph borders. It uses cohesive features including word overlap, word cosine similarity, anaphora, and additional features such as discourse markers or keywords.

Discourse tokens or keywords/phrases indicate discourse structure, e.g. *good evening, join our broadcast news now*, *or join the company at the beginning/end of the segment,* etc. They can be manual codes or automatically determined by feature selection.

However, measuring *precision*, *recall*, and *F-measure* are not always good evaluation ideas as they are insensitive to near misses. Pevzner and Hearst ([2002](#533412_1_En_7_Chapter.xhtml_CR21)) proposed a good and effective evaluation metric for text segmentation called *WindowDiff* method.

## 7.4 Discourse Coherence

### 7.4.1 What Makes a Text Coherent?

A *text coherent* refers to the application of:

1.  1.

    A coherent relationship between a subfield of discourse called *rhetorical structure* and a whole theory called *Rhetorical Structure Theory* (RST). It is a text organization theory that describes the relationships exist between parts of a text. It was proposed by Mann and Thompson ([1988](#533412_1_En_7_Chapter.xhtml_CR19)) in their remarkable paper *Rhetorical structure theory: toward a functional theory of text organization*, published in 1988\. The theory was developed as part of research on computer-aided text generation in text summarization and applications used by NLP researchers.

2.  2.

    The ordering of subsections of discourse called *discourse topic structure*. It is the key to discourse cohesion and embodies the essence of discourse analysis. It has been extensively adopted by past decades and become a key component in text analysis. Linearly segmenting text into appropriate topic structures can reveal valuable information such as the overall topic structure of the text, which can be used for text analysis tasks such as text summarization, information retrieval, and discourse analysis.

3.  3.

    A *Referring Expression* *(RE)* is any noun phrase or a substitute for a noun phrase whose function in spoken, signed, or written text is to single out a single person, place, object or group of people, places, objects, etc.

### 7.4.2 What Is Coherence Relation?

*Coherence relation* refers to discourse properties that make each discourse meaningful (or have appropriate meaning) in the context. It refers to common denominator to identify possible connections between utterances in a series of statements or discourses about the same topic.

These sense relations in discourse analysis named *Coherence Relations* by Prof. Jerry R. Hobbs in his works *Coherence and* *Coreference* published by *Cognitive Science* in 1979 (Hobbs [1979](#533412_1_En_7_Chapter.xhtml_CR11)) had further developed by other linguistics including Sanders et al. ([1992](#533412_1_En_7_Chapter.xhtml_CR22)) and Kehler ([2002](#533412_1_En_7_Chapter.xhtml_CR14)) into a well-defined theory.

These meaning relationships, called *propositional relations* defined by Mann and Thompson ([1986](#533412_1_En_7_Chapter.xhtml_CR20)), are encoded in text recognized by the reader trying to understand the text and its components, and to see why the speaker or author added the sentence. Coherent relationships are sometimes referred to as types of thematic development such as the narrative of a movie or TV show involving *cause-and-effect* story type in sense relations development.

### 7.4.3 Types of Coherence Relations

There are five major types of coherence relations (1) *parallel*, (2) *elaboration*, (3) *cause-and-effect*, (4) *contrast,* and (5) *occasion*.

1.  1.

    *Parallel* infers *p*(*a*[1], *a*[2], …) from the assertion of *S*[0] and *p*(*b*[1], *b*[2]…) from the assertion of *S*[1], where *a*[*i*] and *b*[*i*] are similar for all *i*.

    [7.31] *Rich man wants more power. Poor man wants more food.*

    They are frequently used in describing two sense relations with similar situation (meaning) but different in object, reference, and scenario.

2.  2.

    *Elaboration* infers the same proposition *P* from the assertions of *S*[0] and *S*[1].

    [7.32] *Dorothy was from Kansas. She lived in the great Kansas prairies.*

    [7.33] *Nicolas Telsa was a genius. He invented over hundreds of things in his life.*

    They are frequently used in discourse construction, the successive sentences/utterances are further elaboration of the previous one.

3.  3.

    *Cause-and-effect* are *S*[0] and *S*[1] if *S*[1] infers *S*[0], i.e. *S*[1] → *S*[0]

    [7.34] *Jack cannot afford to buy the car. He lost his job.*

    [7.35] *Nicolas Tesla invented over hundreds of things in his life. He was a genius.*

    *Cause-and-effect* discourse relation can refer to animate or inanimate subjects in [7.35] which is the reverse of elaboration statement [7.33] but do not always occur.

4.  4.

    *Contrast* in *S*[0] and *S*[1] if *P*[0] and *P*[1] infer from *S*[0] and *S*[1] with one pair of elements that are contrast with each other, where other elements are similar in context.

    [7.36] *Hope for the best. Prepare for the worst.*

    [7.37] *Jack is meticulous while Bob is sloppy.*

    Contrast coherence relations can exist within a sentence, or in successive sentences/utterances. It often refers to two subjects, or events with contrast sense relations.

5.  5.

    *Occasion* is the alteration of state that can infer from the assertion of *S*[0], where final state can infer from *S*[1], or the alteration of state can infer from the assertion of *S*[1], whose initial state can infer from *S*[0].

    [7.38] *Jane put the books into a schoolbag, she left the classroom with Helen.*

    [7.39] *Jack failed in the exam. He started to work hard.*

    State change invokes new action.

### 7.4.4 Hierarchical Structure of Discourse Coherence

Discourse coherence can also be revealed by the hierarchy between coherent relations. For example:

*   [7.40] *Jack went to town to buy a toy*.

*   [7.41] *He took a bus to the shopping mall*.

*   [7.42] *He needed to buy a toy for his child*.

*   [7.43] *It is Jane’s birthday*.

*   [7.44] *He also wanted to buy some books for weekend reading*.

A hierarchical structure of discourse coherence is shown in Fig. [7.4](#533412_1_En_7_Chapter.xhtml_Fig4). [7.40]–[7.44] can be organized in a hierarchy tree structure, e.g. *Occasion* consists of two expressions, one is expression e[1] (statement [7.40]) and the other is an explanatory clause which in turn consists of expression e[2] (statement [7.41]) and a parallel clause which consists of two entities, one is explanatory expression e[3] and the other is expression e[5] (statement [7.44]), e[3] is further divided into statements [7.42] and [7.43], respectively.![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig4_HTML.png)

Fig. 7.4

Hierarchical structures in discourse coherence

### 7.4.5 Types of Referring Expressions

*Referring expression* *(RE)* is a surrogate for any noun phrase or noun phrase whose function in utterance is to identify some discrete objects. There are five frequently used REs in discourse coherence: (1) *indefinite noun phrases*, (2) *definite noun phrases*, (3) *pronouns*, (4) *demonstratives,* and (5) *names*.

1.  1.

    *Indefinite noun phrases* introduce entities into context that are new to listener, e.g., *a policeman, some apples, a new iPad,* etc.

    [7.45] *I go to the electronic store to buy a new notebook computer.*

2.  2.

    *Definite noun phrases* refer to entities recognizable by listener such as abovementioned, combination of beliefs about the world, e.g., *a furry white cat, the cat,* etc.

    [7.46] *Don’t look at the sun directly with bare eyes, it will hurt yourself.*

3.  3.

    *Pronouns* are another form of definite designation, usually with stronger restrictions than standard designation, e.g., s/*he, it*, *they,* etc.

    [7.47] *I go to the electronic store to buy a new notebook computer. This computer is rather light and fast*.

4.  4.

    *Demonstratives* are pronouns that can act alone or as determiners, e.g. *this, that.*

    [7.48] *That book seems to be very interesting and worth buying it*.

5.  5.

    *Names* are common methods to refer people, organizations, and locations.

    [7.49] *I bought lunch at KFC today.*

### 7.4.6 Features for Filtering Potential Referents

There are four common features to filter potential references in discourse coherence: (1) *number agreement*, (2) *person agreement*, (3) *gender agreement,* and (4) *binding theory constraints*.

1.  1.

    *Number agreement* are pronouns and references must agree in number, e.g., *single or plural*.

    [7.50] *The children are playing in the park. They look happy*.

2.  2.

    *Person agreement* refers to the first, second, or third person.

    [7.51] *Jane and Helen got up early. They needed to take an exam this morning.*

3.  3.

    *Gender agreement* refers to male, female, or non-person, e.g. *he, she, or it*.

    [7.52] *Jack looked tired. He didn’t sleep last night.*

4.  4.

    *Binding theory constraints* refer to constraints imposed by syntactic relations between denotative expressions and possible preceding noun phrases in the same sentence.

    [7.53] *Jane purchased herself an iPad*. (*herself* should be *Jane*)

    [7.54] *Jane purchased her an iPad*. (*her* may not be *Jane*)

    [7.55] *She claimed that she purchased Mary a iPad*. (*She* and *she* may not be *Mary*)

### 7.4.7 Preferences in Pronoun Interpretation

There are six types of preferences in pronoun interpretation: (1) recency, (2) grammatical role, (3) repeated mention, (4) parallelism, (5) verb semantics, and (6) selected restrictions.

*Recency* refers to entities from recent utterances:

*   [7.56] *Tim went to see a doctor at the clinic. He felt sick. It might be influenza.*

*Grammatical role* is to emphasize the hierarchy of entities according to grammatical position of the terms that represent them, e.g. subject, object, etc.

*   [7.57] *Jane went to Starbucks to meet Jackie. She ordered a hot mocha*. (*She* should be *Jane*)

*   [7.58] *Jane discussed with Jackie about her exam results. She felt so nervous about it.* (*She* should be *Jackie* instead of *Jane*)

*   [7.59] *Jane discussed with Jackie about her exam results. She felt so sorry about it*. (*She* should be *Jane* instead of *Jackie*)

*Repeated mention* refers to mentioning about the same thing.

*   [7.60] *Jane went to supermarket to buy some food. It turned out it was closed*.

*Parallelism* refers to subject-to-subject or object-to-object kind of expression:

*   [7.61] *Mary went with Jane to Starbucks. Ian went with her to the bookstore afterwards.* (*her* should probably be *Jane* instead of *Mary*)

*Verb semantics* are *verbs that seem to emphasize one of their argument positions:*

*   [7.62] *Jane warned Mary. She might fail the test*.

*   [7.63] *Jane blamed Mary. She lost the watch*.

In [7.62] *She* should be *Mary* as *Mary* is the one being warned about failing the test. For [7.63] *She* should be *Jane* who suffered. It is a pragmatic phenomenon because it involves common sense by word meaning *blamed* to understand correct coreference in the second statement.

*Selectional restrictions* refer to another semantic knowledge playing a role:

*   [7.64] *Mary lost her iPhone in the shopping mall after carrying it the whole afternoon*.

Note that [7.64] involves high-level semantic or common sense understanding of *it* can mean iPhone or shopping mall but it has been carried for the whole afternoon, so it cannot be an unmovable object except iPhone.

## 7.5 Algorithms for Coreference Resolution

### 7.5.1 Introduction

*Coreference* *resolution* (CR) is the task of finding all linguistic expressions (called mentions) in any text involving real-world entities. After finding these mentions and grouping them, they can be resolved by replacing pronouns with noun phrases.

There are three fundamental algorithms for conference resolution: (1) Hobbs algorithm, (2) Centering algorithm, and (3) Log-linear model.

### 7.5.2 Hobbs Algorithm

#### 7.5.2.1 What Is Hobbs Algorithm?

Hobbs algorithm was one of the early approaches to pronoun resolution proposed by Prof. Jerry R. Hobbs in 1978 (Hobbs [1978](#533412_1_En_7_Chapter.xhtml_CR12)) and further consolidated as well-known algorithm for coreference resolution in his remarkable work *Coherence and Coreferences* published in Cognitive Science 1979 (Hobbs [1979](#533412_1_En_7_Chapter.xhtml_CR11)).

He original work proposed two CR algorithms, a simple algorithm based purely on grammar, and a complex algorithm that incorporated semantics into parsing methods (Hobbs [1978](#533412_1_En_7_Chapter.xhtml_CR12), [1979](#533412_1_En_7_Chapter.xhtml_CR11)).

Unlike other algorithms, Hobbs' algorithm does not turn to a discourse model for parsing because its parse tree and grammar rules are the only information used in pronoun parsing. Let us look at how it works.

#### 7.5.2.2 Hobbs’ Algorithm

Hobbs’ algorithm assumes a parse tree where each NP node has an N type node below it as the parent of a lexical object. It operates as follows:

1.  1.

    Start with the node of noun phrase (NP) that directly dominates the pronoun.

2.  2.

    Go up tree to the first NP or sentence (S) node visited, denote this node as X, and name the path being applied to reach it as p.

3.  3.

    Visit all branches under node X to the left of path p, breadth-first, from left to right, taking any NP node found as an antecedent, there is an NP or S-node between it and X.

4.  4.

    If node X is the highest S-node in sentence, visit the surface parse trees of previous sentences in the text with the most recent first, each tree is then visited in a left-to-right and breadth-first manner. When an NP node is encountered, it is recommended as an antecedent. If X is not the first S-node in the set, go to step 5.

5.  5.

    Climb up from node X to the first NP or S-node encountered, denote this new node as X and name the path as p.

6.  6.

    If X is an NP vertex, and if the path p to X does not pass through a nominal vertex immediately dominated by X, then denote X as an antecedent.

7.  7.

    Visit all branches under node X to the left of path p, breadth-first manner, from left to right, denoting each NP node encountered as an antecedent.

8.  8.

    If X is an S-node, visit all branches of node X to the right of path p from left to right and breadth-first manner, but do not visit below any NP or S being encountered as the antecedent.

9.  9.

    Return to Step 4.

#### 7.5.2.3 Example of Using Hobbs’ Algorithm

Statement [7.65] is a classic example stated in Hobbs’ original paper (Hobbs [1978](#533412_1_En_7_Chapter.xhtml_CR12)) to demonstrate how Hobbs’ algorithm works as shown in Fig. [7.5](#533412_1_En_7_Chapter.xhtml_Fig5).

*   [7.65] *The castle in Camelot remained the residence of the king until 536 when he moved it to London*.

![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig5_HTML.png)

Fig 7.5

Parse Tree for statement [7.65]

Example—What does *it* stand for?

1.  1.

    Start with node NP[1], step 2 climbs up to node S[1].

2.  2.

    Step 3 searches the left part of S[1]’s tree but fails to locate any eligible NP node.

3.  3.

    Step 4 fails to apply.

4.  4.

    Step 5 climbs up to NP[2] which step 6 proposes 536 as antecedent of *it*.

5.  5.The algorithm can be further improved by applying simple selectional constraints, such as

    *   *Date can’t move*;

    *   *Places can’t move*;

    *   *Large or fixed objects can’t move*.

6.  6.

    After NP[2] is rejected, steps 7 and 8 turn up nothing, and control is returned to step 4 which fails to apply.

7.  7.

    Step 5 climbs up to S[2] which step 6 fails to apply.

8.  8.

    In step 7, the breadth-first search recommends that NP[3] *the castle* is rejected by the constraint number 3.

9.  9.

    The algorithm continues to visit NP[4] where it correctly recommends *the residence* as antecedent.

Exercise: How to check coreference resolution of *he* as *the king*?

#### 7.5.2.4 Performance of Hobbs’ Algorithm

In the original work, Hobbs manually analyzed 100 consecutive examples from three different texts, assuming correct parsing was available, and the algorithm was 72.7% correct (Hobbs [1978](#533412_1_En_7_Chapter.xhtml_CR12)); which is quite impressive for such simple algorithm. If the algorithm is integrated with syntactic constraints when resolving pronouns as shown in Fig. [7.5](#533412_1_En_7_Chapter.xhtml_Fig5), the performance can be even higher.

However, Hobbs’ algorithm experiences two major problems.

1.  1.

    When looking for the antecedent of a pronoun within a sentence, it goes sequentially further up the tree to the left of pronoun, such an error is looked for in the previous sentence.

2.  2.

    This algorithm does not assume a discourse segmentation structure and may revert to arbitrarily far of the text to find an antecedent.

Nevertheless, as he concluded in his original paper, naïve-based approach on co-reference resolution did provide a high baseline and works in many usual situations in discourse analysis, and still being used as a benchmark in related CR research nowadays (Cornish [2009](#533412_1_En_7_Chapter.xhtml_CR4); Kehler et al. [2008](#533412_1_En_7_Chapter.xhtml_CR15); Lata et al. [2022](#533412_1_En_7_Chapter.xhtml_CR17); Wolna et al. [2022](#533412_1_En_7_Chapter.xhtml_CR25)).

### 7.5.3 Centering Algorithm

*Centering Theory* *(CT)* was proposed by Profs Barbara J. Grosz and Candace L. Sidner in their distinguished work *Attention, Intentions, and the Structure of Dis-Course*, as part of its main theory of discourse analysis (Grosz and Sidner [1986](#533412_1_En_7_Chapter.xhtml_CR9)). It is a theory of discourse structure that models the interrelationships between foci or centers as the choice of reference terms and the perceived coherence of discourse.

The basic idea is:

1.  1.

    a discourse has a focus, or center,

2.  2.

    the center typically remains the same for a few sentences, then shifts to a new object,

3.  3.

    the center of a sentence is typically pronominalized,

4.  4.

    once a center is determined, there is a strong inclination for subsequent pronouns to continue referring to it.

In centering algorithm, utterances from a discourse have a *backward-looking center* (*C*[*b*]) and a set of *forward-looking centers* (*C*[*f*]). The C[f] set of an utterance *U*[0] is the set of utterance units elicited by that utterance. *C*[*f*] set is ranked by discourse emphasis, the most accepted ranking is by grammatical role. The highest-ranked element in this list is called the *preferred center* (*C*[*p*]), which represents the highest-ranked element among previous utterances found in the current utterance and serves as a link between these utterances. Any sudden shifts in the topic of utterances are reflected in changes in *C*[*b*] between utterances.

#### 7.5.3.1 What Is Centering Algorithm?

Centering algorithm (Grosz and Sidner [1986](#533412_1_En_7_Chapter.xhtml_CR9); Tetreault [2001](#533412_1_En_7_Chapter.xhtml_CR23)) consists of three parts: (1) initial settings, (2) constraints, (3) rules and algorithm.

#### 7.5.3.2 Part I: Initial Setting

*   Let *U*[*n*], *U*[*n*+1] be 2 successive utterances.

*   Backward-looking center of *U*[*n*], written as *C*[*b*](*U*[*n*]), denotes focus after *U*[*n*] is interpreted.

*   Forward-looking centers of *U*[*n*], written as *C*[*f*](*U*[*n*]), forms ordered list of entities in *U*[*n*] that can serve as *C*[*b*](*U*[*n*+1]).

*   *C*[*b*](*U*[*n*+1]) is the highest-ranking element of *C*[*f*](*U*[*n*]) mentioned in *U*[*n*+1].

*   Order of entities in *C*[*f*](*U*[*n*]): in which subject > existential predicate nominal > object > indirect object > demarcated adverbial PP.

*   Let *C*[*p*](*U*[*n*+1]) be the highest-ranked forward-looking center.

#### 7.5.3.3 Part II: Constraints

For each utterance *U*[*i*] (*i* = …*m*) in a discourse segment *D*:

*   There is precisely one *C*[*b*].

*   Every element of *C*[*f*]-list for *U*[*i*] must be realized in *U*[*i*].

*   The center, *C*[*b*] (*U*[*i*], *D*) is the highest-ranked element of *C*[*f*] (*U*[*i*-1], *D*) realized by *U*[*i*].

#### 7.5.3.4 Part III: Rules and Algorithm

For each utterance *U*[*i*] (*i* = …*m*) in a discourse segment *D*:

*   Rule 1: If some elements of *C*[*f*] (*U*[*i*-1], *D*) is realized as a pronoun in *U*[*i*], then so is *C*[*b*] (*U*[*i*], *D*).

*   Rule 2: Transition states, defined as follows, are ordered such that the sequence of *Continue* is preferred over the sequence of *Retains*, which are preferred over *Smooth-Shift* and then *Rough-Shift*.

The relationship between *C*[*b*] and *C*[*p*] of two utterances determines coherence between words. Centering theory ranks the coherence of adjacent utterances with transitions determined by:

1.  1.

    *C*[*b*] is the same from *U*[*n*-1] to *U*[*n*] or not

2.  2.

    this entity coincides with *C*[*p*] of *U*[*n*] or not

Figure [7.6](#533412_1_En_7_Chapter.xhtml_Fig6) shows the criteria for each transition in centering algorithm.![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig6_HTML.png)

Fig. 7.6

The criteria for each transition in Centering Algorithm

The algorithm based on these rules and conditions is defined as follows:

1.  1.

    Create all possible *C*[*b*] – *C*[*f*] combinations.

2.  2.

    Filter these combinations by constraints and centering rules.

3.  3.

    Rank remaining combinations by transitions.

#### 7.5.3.5 Example of Centering Algorithm

*   *U*[1]: *Jane heard some beautiful music at the CD store.*

*   *U*[2]: *Jane played it to Mary.*

*   *U*[3]: *She bought it.*

By applying grammatical role hierarchy to construct C[f]. So, for U[1] will have:

*   *C*[*f*](*U*[1]): *{Jane, music, CD store}*

*   *C*[*p*](*U*[1]): *Jane*

*   *C*[*b*](*U*[1]): *Undefined*

*U*2 has two pronouns: *She* and *it*. *She* is compatible (in syntax) with *Jane*, while *it* is compatible with either *music* or *CD store*.

Since *Jane* is the highest *C*[*f*](*U*[1]) ranked member, *C*[*b*](*U*[2]) should be referred to *Jane* by comparing result transitions for every possible referent of *it*.

If *it* is assumed to *music*, the result will be:

*   *C*[*f*](*U*[2]): *{Jane, music, Mary}*

*   *C*[*p*](*U*[2]): *Jane*

*   *C*[*b*](*U*[2]): *Jane*

Result: *Continue* (since *C*[*p*](*U*[2]) = *C*[*b*](*U*[2]) and *C*[*b*](*U*[1]) is *undefined*).

Conversely, if *it* is assumed to *CD store*, the result will be:

*   *C*[*f*](*U*[2]): *{Jane, CD store, Mary}*

*   *C*[*p*](*U*[2]): *Jane*

*   *C*[*b*](*U*[2]): *Jane*

Result: *Continue* (since *C*[*p*](*U*[2]) = *C*[*b*](*U*[2]) and *C*[*b*](*U*[1]) is *undefined*)

As both are *Continue*, it will be set referring to *music* instead of *CD store*.

Next, let us look at *U*[3].

For U[3], *She* is compatible with either *Jane* or *Mary*, while *it* is compatible with *music*. So, if *she* refers to *Jane*, i.e., *C*[*b*](*U*[3]) = *Jane,* the result will be:

*   *C*[*f*](*U*[3]): *{Mary, music}*

*   *C*[*p*](*U*[3]): *Mary*

*   *C*[*b*](*U*[3]): *Mary*

Result: *Smooth-Shift* (since *C*[*p*](*U*[3]) = *C*[*b*](*U*[3]) but *C*[*b*](*U*[3])≠ *C*[*b*](*U*[2])).

Since *Continue* is preferred to *Smooth-shift* using Rule 2, *Jane* should be assigned as the referent, so Centering algorithm works in this situation.

#### 7.5.3.6 Performance of Centering Algorithm

Clearly, centering algorithm implicitly accounts for grammatical roles, recency, and repeated-mention preference in pronoun interpretation.

However, the grammatical role hierarchy affects emphasis indirectly because the final conversion type specifically determines the final reference assignment. Confusion can arise if the former lead to a high-level transformation in this case, where a referent in a low-level grammatical role prefers a referent in a high-level role. For instance:

*   *U*[1]: *Jane opened a new music store in the city.*

*   *U*[2]: *Mary entered the store and looked at some CDs.*

*   *U*[3]: *She finally bought some.*

In this example, common sense indicates that *She* in U[3] should refer to *Mary* instead of *Jane*. However, by applying Centering algorithm in this case, it will assign *she* to *Jane* incorrectly because *C*[*b*](*U*[2]) = *Jane* becomes *Continue* while *Mary* becomes a *Smooth-shift*. While if applying Hobbs’ algorithm, *Mary* will still be assigned as the referent.

Obviously, such situation occurs usually depended on situation and thematic scenario. As Prof. Marilyn A. Walker in her study *A corpus-based evaluation of centering and pronoun resolution* (Walker [1989](#533412_1_En_7_Chapter.xhtml_CR24)) compared a version of Centering to Hobbs on 281 examples from three genres of text in 1989 with 77.6% and 81.8% accuracy, respectively.

### 7.5.4 Machine Learning Method

#### 7.5.4.1 What is Machine Learning Method?

*Machine learning (ML)* method is a simple supervised machine learning by either using stochastic or AI approach. It trains classifier by using manual labelled corpus markers: (1) positive samples are antecedents marked with each pronoun and (2) negative (derived) samples are pairing pronouns with non-antecedent NPs.

In a typical supervised ML scenario, ML system trains on a set of features and produces a pro-antecedent pair to predict *1* if they co-refer and 0 otherwise. A typical example by applying *Log-Linear model* for pronominal anaphora resolution is introduced with the following features:

*   Strict number [*true or false*]

*   Compatible number [*true or false*]

*   Strict gender [*true or false*]

*   Compatible gender [*true or false*]

*   Sentence distance [*0, 1, 2, 3, …*] from pronoun

*   Hobbs’ distance [*0, 1, 2, 3, …*] (non-groups)

*   Grammatical role [*subject, object, PP*] (taken by potential antecedent)

*   Linguistic form [*definite, indefinite and proper pronouns*]

Example for Pronominal Anaphora Resolution:

*   *U*[1]: *Jack saw a beautiful Mercedes GLB300 at a used car dealership*.

*   *U*[2]: *He showed it to Jim*.

*   *U*[3]: *He bought it*.

A table of feature vector values for sentence U[2] is shown in Fig. [7.7](#533412_1_En_7_Chapter.xhtml_Fig7).![](images/533412_1_En_7_Chapter/533412_1_En_7_Fig7_HTML.png)

Fig 7.7

Table of feature vector values for sentence *U*[*2*]*: He showed it to Jim*

#### 7.5.4.2 Performance of Log-Linear Model

A *Log-Linear model* trains on vectors and filters out pleonastic *it* as in *it is raining*. It results in weights for each and the combination of features. Most of the time it is rigid, harder and must decide if any two noun phrases co-refer.

New features can be added to improve model performance such as:

*   Anaphor edits distance

*   Antecedent edits distance

*   Alias [*true or false*] (based on the named entity tagger)

*   Appositive [*true or false*]

*   Linguistic form [*proper, definite, indefinite, pronoun*]

#### 7.5.4.3 Other Advanced Machine Learning Models

Big data and AI offer advancement for current machine learning models CR research focus on Convolutional Neural Networks (CNN) (Auliarachman and Purwarianti [2019](#533412_1_En_7_Chapter.xhtml_CR2)), Recurrent Neural Networks (RNN) (Afsharizadeh et al. [2021](#533412_1_En_7_Chapter.xhtml_CR1)), Long-short Term Memory Networks (LSTM) (Li et al. [2021](#533412_1_En_7_Chapter.xhtml_CR18)), Transformers and BERT Models (Joshi et al. [2019](#533412_1_En_7_Chapter.xhtml_CR13)).

## 7.6 Evaluation

From performance perspective, commonly used methods emphasis on coreference chains evaluation as forming a set of facts *A*, *B*, and *C* are assigned with *A*, *B*, and *C* classes. They consist of two data types: (1) reference/true chain is correct or true coreference chain occurred in an entity and (2) hypothesis chain/class is assigned with the entity by a coreference algorithm.

For instance, *Precision* of the system can be evaluated according to:![$$ \frac{\mathrm{weighted}\;\mathrm{sum}\;\mathrm{of}\ \mathrm{correct}\ \mathrm{elments}\ \mathrm{in}\ \mathrm{hypothesis}\ \mathrm{chain}}{\mathrm{Number}\ \mathrm{of}\ \mathrm{elements}\ \mathrm{in}\ \mathrm{hypothesis}\ \mathrm{chain}} $$](images/533412_1_En_7_Chapter/533412_1_En_7_Chapter_TeX_Equ2.png)(7.2)and *Recall* can be evaluated according to:![$$ \frac{\mathrm{Number}\ \mathrm{of}\ \mathrm{correct}\ \mathrm{elements}\ \mathrm{in}\ \mathrm{hypothesis}\ \mathrm{chain}}{\mathrm{Number}\ \mathrm{of}\ \mathrm{elements}\ \mathrm{in}\ \mathrm{reference}\ \mathrm{chain}} $$](images/533412_1_En_7_Chapter/533412_1_En_7_Chapter_TeX_Equ3.png)(7.3)

Like previous chapters on N-gram and Semantic Analysis, CR model evaluation can be achieved by using: (1) intrinsic (using prototype and model itself) vs (2) extrinsic (task-based, end-to-end) evaluation schemes.

Exercises

1.  7.1

    What is *pragmatic analysis* and *discourse* in linguistics? Discuss their roles and importance in NLP.

2.  7.2

    What is the difference between *pragmatic analysis* and *semantic analysis* in terms of their functions and roles in NLU (*Natural Language Understanding*)?

3.  7.3

    What is *coreference resolution* in linguistics? Why it is important in NLP? Use two live examples as illustration to support your answer.

4.  7.4

    State and explain the differences between the concept of *coherence* vs *coreference* in *pragmatic analysis*. Give two live examples to support your answer.

5.  7.5

    What is *discourse* *segmentation*? State and explain why it is vital to *pragmatic analysis* and the implementation of NLP application such *Q&A chatbot*. Give two examples to support your answer.

6.  7.6

    State and explain *Hearst’s TextTiling* technique on *discourse* *segmentation*. How can it be further improved by using nowadays’ AI and machine learning technology?

7.  7.7

    What is *coherence* *relation*? State and explain five basic types of *coherence relations*. For each type, give a live example for illustration.

8.  7.8

    What is *referencing expression* in *pragmatic analysis*? State and explain five basic types of *referencing expressions*. For each type, please provide a live example for illustration.

9.  7.9

    State and explain *Hobbs’ algorithm* for coreference resolution. Use a sample sentence/utterance (other than the one given in the book) to illustrate how it works.

10.  7.10

    State and explain the pros and cons of *Hobbs’ algorithms* for *coreference resolution*. Use live example(s) to support your answer.

11.  7.11

    State and explain *Centering algorithm* for coreference resolution. Use a sample sentence/utterance (other than the one given in the book) to illustrate how it works.

12.  7.12

    Compare pros and cons between *Hobbs’ algorithm* vs *Centering algorithm*. Use live example(s) to support your answer.

13.  7.13

    What is *machine learning*? State and explain how *machine learning* can be used for coreference resolution. Use live example(s) to support your answer.

14.  7.14

    Name any three types of *machine learning* models for *coreference resolution*. State and explain how they work.

15.  7.15

    Name any two types of evaluation method/metrics for *coreference resolution* model in *pragmatic analysis*. State and explain how they work.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_8](https://doi.org/10.1007/978-981-99-1999-4_8)

# 8. Transfer Learning and Transformer Technology

Raymond S. T. Lee^([1](#533412_1_En_8_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 8.1 What Is Transfer Learning?

Transfer learning focuses in solving a problem from acquired knowledge and applying such knowledge to solve another related problem(s) (Pan and Yang [2009](#533412_1_En_8_Chapter.xhtml_CR8); Weiss et al. [2016](#533412_1_En_8_Chapter.xhtml_CR13); Zhuang et al. [2020](#533412_1_En_8_Chapter.xhtml_CR16)). It is like two students learn to play guitar. One has musical knowledge and the other has not. It is natural for the one to transfer background knowledge to the learning process. Every task has its isolated datasets and trained model in traditional ML, whereas learning a new task in TL relies on previous learned tasks to acquire knowledge with larger datasets as shown in Fig. [8.1](#533412_1_En_8_Chapter.xhtml_Fig1).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig1_HTML.png)

Fig. 8.1

Traditional machine learning vs transfer learning

## 8.2 Motivation of Transfer Learning

Traditional ML datasets and trained model parameters cannot reuse. They involve enormous, rare, inaccessible, time-consuming, and costly training process in NLP tasks and computer vision. For example, if a task is text sentiment reviews predictions on laptops, there are large amounts of labeled data, target data, and training data from these reviews.

Traditional ML can work well on correlated domains, but when there are large amounts of target data like food reviews, the inference results will be unsatisfactory due to domains differences. Nevertheless, these domains are correlated in some sense to bear same domain reviews as language characteristics and terminology expressions, which makes TL possible to apply in a high-level approach on prediction task. This approach enables source domains to become a target domain and determine its sub-domains correlations as shown in Fig. [8.2](#533412_1_En_8_Chapter.xhtml_Fig2).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig2_HTML.png)

Fig. 8.2

Transfer learning

TL has been implemented to several machine learning applications such as image and text sentiment classifications.

### 8.2.1 Categories of Transfer Learning

Domain is to be assigned with a definition by feature space *X* and marginal probability distribution *P*(*X*) where *X* = {*x*[1], *x*[2], *x*[3], …, *x*[*n*]} ∈ *X*.

If a feature space *X* and distribution *P*(*X*) between two domains are different, they are different domains.

If a task is defined by a label space *Y* with a predictive function *f*(⋅), *f*(⋅) is represented by a conditional probability distribution given by ([8.1](#533412_1_En_8_Chapter.xhtml_Equ1))![$$ f\left({x}_i\right)=P\left({y}_i|{x}_i\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ1.png)(8.1)

If a function *f*(⋅) and label space *Y* between two tasks are different, they are different tasks.

Now TL can give a new representation by above definitions that have *D*[*s*] as source domain and *T*[*s*] as source learning task. *D*[*t*] represents target domain and *T*[*t*] represents target learning task. Given two domains are unidentical or has two different tasks, TL aim is to improve the results *P*(*Y*[*t*]| *X*[*t*]) of *D*[*t*] when *T*[*s*] and *D*[*s*] knowledge can be obtained.

There are two types of TL (1) heterogeneous and (2) homogeneous as shown in Fig. [8.3](#533412_1_En_8_Chapter.xhtml_Fig3).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig3_HTML.png)

Fig. 8.3

Two categories of transfer learning

Heterogeneous Transfer Learning

When source feature space and feature space are different which means that *Y*[*t*] ≠ *Y*[*s*] and/or *X*[*t*] ≠ *X*[*s*]. Under the condition of same domain distributions, the strategy of resolution is to adjust feature space smaller and transform it to homogeneous so that the differences between marginal or conditional of source and target domains will be reduced.

Homogeneous Transfer Learning

When there are conditions *X*[*t*] = *X*[*s*] and *Y*[*t*] = *Y*[*s*], the difference of two domains lies on data distributions. Three strategies are commonly used to tackle homogenous TL problems: (1) reduction the differences of *P*(*X*[*t*]) ≠ *P*(*X*[*s*]), (2) reduction the differences of *P*(*Y*[*t*]| *X*[*t*]) ≠ *P*(*Y*[*s*]| *X*[*s*]), and (3) the combination of strategies (1) and (2).

## 8.3 Solutions of Transfer Learning

There are four methods to solve problems produced by homogeneous and heterogeneous TL: (1) instance-based, (2) feature-based, (3) parameter-based, and (4) relational-based.

1.  1.

    Instance-based

    This method reweights samples from source domains and uses them as target domain data to bridge the gap of marginal distribution differences which works best when conditional distributions of two tasks are equal.

2.  2.

    Feature-based

    This method works for both heterogeneous and homogeneous TL problems. For homogeneous types is to bridge the gap between conditional and marginal distributions of target and source domains. For heterogeneous types is to reduce the differences between source and target features spaces. It has two approaches (a) asymmetric and (b) symmetric.

    1.  (a)

        Asymmetric feature transformation aims to modify the source domain and reduce the gap between source and target instances by transforming one of the source and target domains to the other as shown in Fig. [8.4](#533412_1_En_8_Chapter.xhtml_Fig4). It can be applied when *Y*[*s*] and *Y*[*t*] are identical.

    2.  (b)

        Symmetric feature transformation aims to transform source and target domains into their shared feature space, starting from the idea of discovering meaningful structures between domains. The feature space they share is usually low-dimensional. The purpose of this approach is to reduce the marginal distribution distance between destination and source. The difference between symmetric and symmetric feature transformation is shown in Fig. [8.5](#533412_1_En_8_Chapter.xhtml_Fig5).

![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig4_HTML.png)

Fig. 8.4

Asymmetric feature transformation

![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig5_HTML.png)

Fig. 8.5

Symmetric feature transformation (left) and asymmetric feature transformation (right)

1.  3.

    Parameter-based

    This method transfers learnt knowledge by sharing parameters common to the models of source and target learners. It applies to the idea that two related tasks have similarity in model structure. The trained model is transferred from source domain to target domain with parameters. This approach has a huge advantage because the parameters are usually trained from randomly initialized parameters as training process can be time-consuming for models trained from the beginning. This approach can train more than one model on the source data and combine parameters learnt from all models to improve results of the target learner. It is often used in deep learning applications as shown in Fig. [8.6](#533412_1_En_8_Chapter.xhtml_Fig6).

![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig6_HTML.png)

Fig. 8.6

Parameter-based methods

1.  4.

    Relational-based

    This method transfers learnt knowledge by sharing its learnt relations between different samples parts of source and target domains as shown in Fig. [8.7](#533412_1_En_8_Chapter.xhtml_Fig7). Food and movie domains are a related domain example. Although the reviews texts are different, sentence structures are similar. It aims to transfer learnt relations of different review sentences parts from these domains to improve text sentiment analysis results.

![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig7_HTML.png)

Fig. 8.7

Relational-based approaches: an example of learning sentence structure of food reviews to help with movie reviews’ sentiment analysis

## 8.4 Recurrent Neural Network (RNN)

### 8.4.1 What Is RNN?

*Recurrent neural network (**RNN**)* is a class of artificial neural networks (ANNs) to consider time series or sequential data as input and use them prior inputs to produce current input and output (Cho et al. [2014](#533412_1_En_8_Chapter.xhtml_CR1); Sherstinsky [2020](#533412_1_En_8_Chapter.xhtml_CR9); Yin et al. [2017](#533412_1_En_8_Chapter.xhtml_CR14)). RNN has *memory* which means its output is influenced by prior elements of the sequence against traditional Feedforward Neural Network (FNN) with independent inputs and outputs as shown in Fig. [8.8](#533412_1_En_8_Chapter.xhtml_Fig8).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig8_HTML.png)

Fig. 8.8

Recurrent neural network(left) vs. feedforward neural network(right)

### 8.4.2 Motivation of RNN

There are many learning tasks required: sequential data processing which includes speech recognition, image captioning, and synced sequence in video classification. Sentiment analysis and machine translation model outputs are sequences, but tasks inputs are time or space related that cannot be modeled by traditional neural networks to assume that test and training data are independent.

For example, a language translation task aims to translate a phrase *feel under the weather* means *unwell*. This phrase makes sense only when it is expressed in that specific order. Thus, the positions of each word in sentence must be considered when model predicts the next word.

There are five major categories of RNN architecture corresponding to different tasks: (1) simple one to one model for image classification task, (2) one to many for image captioning tasks, (3) many to one model for sentiment analysis tasks, (4) many to many models for machine translation, and (5) complex many to many models for video classification tasks as shown in Fig. [8.9](#533412_1_En_8_Chapter.xhtml_Fig9).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig9_HTML.png)

Fig. 8.9

5 major types of RNNs

### 8.4.3 RNN Architecture

RNN is like standard neural networks consists of input, hidden, and output layers as shown in Fig. [8.10](#533412_1_En_8_Chapter.xhtml_Fig10).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig10_HTML.png)

Fig. 8.10

Basic architecture of RNN

An unfolded RNN architecture is narrated by *x*[*t*] as the input at time step *t*, *s*[*t*] stores the values of hidden units/states at time *t* and *o*[*t*] is the output of network at time-step *t*. *U* are weights of inputs, *Ws* are weights of hidden units, *V* is bias as shown in Fig. [8.11](#533412_1_En_8_Chapter.xhtml_Fig11).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig11_HTML.png)

Fig. 8.11

Unfolded RNN architecture

with the activation function *f*, the hidden states *s*[*t*] is calculated by equation:![$$ {s}_t=f\left(U{x}_t+W{s}_{t-1}\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ2.png)(8.2)the output of each recurrent layer *o*[*t*] is calculated by equation:![$$ {o}_t= softmax\left(V{s}_t\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ3.png)(8.3)

The hidden states *s*[*t*] are considered as network memory units which consists of hidden states from several former layers. Each layer’s output is only related to hidden states of the current layer. A significant difference between RNN and traditional neural networks is that weights and bias *U*, *W*, and *V* are shared among layers.

There will be an output at each step of the network but unnecessary. For instance, if inference is applied for sentiment expressed by a sentence, only an output is required when the last word is input, and none after each word for input. The key to RNNs is the hidden layer to capture sequence information.

For RNN feedforward process, if the number of time steps is *k*, then hidden unit values and output will be computed after *k* + 1 time steps. For backward process, RNN applies an algorithm called backpropagation through time (BPTT).

RNN topologies range from partly to fully recurrent. Partly recurrent is a layered network with distinct output and input layers where recurrence is limited to the hidden layer. Fully recurrent neural network (FRNN) connects all neurons’ outputs to inputs as shown in Fig. [8.12](#533412_1_En_8_Chapter.xhtml_Fig12).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig12_HTML.png)

Fig. 8.12

A simple recurrent neural network right (left) and fully connected recurrent neural network (right)

### 8.4.4 Long Short-Term Memory (LSTM) Network

#### 8.4.4.1 What Is LSTM?

Long short-term memory (LSTM) network (Staudemeyer and Morris [2019](#533412_1_En_8_Chapter.xhtml_CR11); Yu et al. [2019](#533412_1_En_8_Chapter.xhtml_CR15)) is a type of RNN with special hidden layers to deal with gradient explosion and disappearance problems during long sequence training process proposed by Hochreiter and Schmidhuber ([1997](#533412_1_En_8_Chapter.xhtml_CR6)). LSTM has better performance with training longer sequences against Naïve RNNs.

Structure frameworks of LSTM and naïve RNN are shown in Fig. [8.13](#533412_1_En_8_Chapter.xhtml_Fig13).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig13_HTML.png)

Fig. 8.13

Standard RNNs (left) and LSTM (right)

LSTM has two hidden layers as RNN where a memory cell in the layer is to replace hidden node. RNN has only one transfer state *h*^(*t*) as compared with RNN. There are two transfer states, *c*^(*t*) (cell state) and *h*^(*t*) (hidden state) in LSTM. RNN’s *h*^(*t*) corresponds to LSTM’s *c*^(*t*). *c*^(*t*) passed down information among them, output *c*^(*t*) is produced by adding *c*^(*t-1*) passed from state and values of previous step. RNN’s *h*^(*t*) has larger difference among nodes usually.

#### 8.4.4.2 LSTM Architecture

*x*^(*t*)*and h*^(*t* − 1) are concatenated inputs from the state of previous step to train with activations for four states as shown in Fig. [8.14](#533412_1_En_8_Chapter.xhtml_Fig14).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig14_HTML.png)

Fig. 8.14

Four states of LSTM

***z*** is input calculated by multiplying the concatenate vector with weights ***w*** and converted into values *0-1* through activation function *tanh*. **z**^(**f**)[,]**z**^(**i**)[,]**z**^(**o**) are calculated by multiplying the concatenate vector with corresponding weights and converting to values *0-1* by a sigmoid function σ to generate gate states. ***z***^(***f***) represents forget gate, ***z***^(***i***) represents input gate, ***z***^(***o***) represents output gate. A memory cell of LSTM calculation is shown in Fig. [8.15](#533412_1_En_8_Chapter.xhtml_Fig15).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig15_HTML.png)

Fig. 8.15

Calculations in memory cell of LSTM

Memory cells ***c***^(***t***)[***,***]***h***^(***t***)[***,***]***y***^(***t***) are calculated by gate states as equations below: (⨁ is matrix addition, ⊙ is Hadamard Product)![$$ {\displaystyle \begin{array}{l}{c}^t={z}^f\odot {c}^{t-1}+{z}^1\odot z\\ {}{h}^t={z}^o\odot \tanh \left({c}^t\right)\\ {}{y}^t=\sigma \left({W}^{\hbox{'}}\ {h}^t\right)\end{array}} $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ4.png)(8.4)

LSTM has: (1) forget, (2) memory select, and (3) output stages.

1.  1.

    Forget stage

    This stage retains important information passed in by previous node ***c***^(***t***‐***1***) (the previous cell state) and discards unimportant ones. The calculated **z**^(**f**) is used as a forget gate to control what type of ***c***^(***t***‐***1***) information should be retained or discarded.

2.  2.

    Memory select stage

    This stage *remembers* input ***x***^(***t***) selectively to record important information. ***z*** refers to present input. ***z***^(***i***) is the input gate to control gating signals.

3.  3.

    Output stage

    This stage determines what is considered as ***h***^(***t***) (the current state) to be passed down to the next layer. ***z***^(***o***) is output gate to control this process prior ***c***^(***t***) is scaled from memory select stage (convert through a *tanh* function).

Each layer output ***y***^(***t***) is calculated by multiplying weights with ***h***^(***t***) and converted the product through an activation function like RNN, the cell state ***c***^(***t***) is passed to next layer at the end of each layer.

### 8.4.5 Gate Recurrent Unit (GRU)

#### 8.4.5.1 What Is GRU?

Gate Recurrent Unit (GRU) can be considered as a kind of RNN like LSTM but to manage backpropagation gradients problems (Chung et al. [2014](#533412_1_En_8_Chapter.xhtml_CR2); Dey and Salem [2017](#533412_1_En_8_Chapter.xhtml_CR5)). GRU proposed in 2014 and LSTM proposed in 1997 had similar performances in many cases but the former is often exercised due to simple calculation with comparable results than the latter.

GRU’s input and output structures are like RNN. There are inputs ***x***^(***t***) and ***h***^(***t***‐***1***) to contain relevant information of the prior node. Current outputs ***y***^(***t***) and ***h***^(***t***) are calculated by combining ***x***^(***t***) and ***h***^(***t***‐***1***). A GRU architecture is shown in Fig. [8.16](#533412_1_En_8_Chapter.xhtml_Fig16).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig16_HTML.png)

Fig. 8.16

General architecture of GRU

#### 8.4.5.2 GRU Inner Architecture

***r*** is reset gate and ***z*** is update gate. They are concatenated with input ***x***^(***t***) and hidden state ***h***^(***t***‐***1***) from the prior node and multiply results with weights as shown in Fig. [8.17](#533412_1_En_8_Chapter.xhtml_Fig17).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig17_HTML.png)

Fig. 8.17

Reset and update gates of GRU

When a gate control signal is available, apply ***r*** reset gate to obtain data ***h***^(***t***‐***1***) ***= h***^(***t***‐***1***)***er*** after reset, ***h***^(***t***‐***1***) are concatenated with ***x***^(***t***) and apply a tanh function to generate data that lies within range (−1, 1) as shown in Fig. [8.18](#533412_1_En_8_Chapter.xhtml_Fig18).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig18_HTML.png)

Fig. 8.18

Computation of **h**

At this point, ***h***^(***′***) contains current input ***x***^(***t***), its selection memory stage is like LSTM.

Finally, update memory stage is the most critical step where forget and remember steps are performed simultaneously. The gate **z** obtained earlier is applied as:![$$ {h}_t=\left(1-z\right)\odot {h}_{t-1}+z\odot {h}^{\prime } $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ5.png)(8.5)where ***z*** (gate signal) is within range 0–1\. If it is close to 1 or 0, it signifies more data is remained or forgotten, respectively.

(*1*‐*z*) ⊙ *h*^(*t*‐*1*) represents to forget the original hidden state selectively. (1−*z*) is considered as a forget gate to forget ***h***^(***t***‐***1***) unimportant information.

***z*** ⊙ ***h***^′ represents ***h***^′ memory selective information of present node. Like (*1*‐*z*), it will forget **h**^(**′**) unimportant information or is considered as selective ***h***^′ information.

***h***^(***t***) ***=*** (***1***‐***z***) ⊙ ***h***^(***t***‐***1***) ***+ z*** ⊙ ***h***^′ is the calculation to forget ***h***^(***t***‐***1***) information from passed down and add information from the current node.

It is noted that forget ***z*** and select *(1-z)* factors are linked, which means it will forget the passed in information selectively. When weights *(**z**)* are forgotten, it will apply weights in ***h***^′ to configurate *(1-z)* at a constant state.

GRU’s input and output structures are like RNN, its internal concept is like LSTM. GRU has one less internal gate as compared with LSTM and fewer parameters but can achieve comparable satisfactory results with reduced time and computational resources. A GRU computation module is shown in Fig. [8.19](#533412_1_En_8_Chapter.xhtml_Fig19).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig19_HTML.png)

Fig. 8.19

Computation module of GRU

### 8.4.6 Bidirectional Recurrent Neural Networks (BRNNs)

#### 8.4.6.1 What Is BRNN?

Bidirectional Recurrent Neural Network (BRNN) is a type with RNN layers in two directions (Singh et al. [2016](#533412_1_En_8_Chapter.xhtml_CR10)). It links with previous and subsequent information outputs to perform inference against both RNN and LSTM to possess information from previous one. For example, in text summarization, it is insufficient to consider the information from previous content, sometimes it also requires subsequent text information for words prediction of a sentence. BRNN is proposed to deal with these circumstances.

BRNN consists of two RNNs superimposed on top of each other. The output is mutually generated by two RNNs states. A BRNN structure is shown in Fig. [8.20](#533412_1_En_8_Chapter.xhtml_Fig20).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig20_HTML.png)

Fig. 8.20

Structure of BRNN

BRNN training process is as follows:

1.  1.

    begin forward propagation from time step *1* to time step *T* to calculate hidden layer’s output and save at each time step,

2.  2.

    proceed from time step *T* to time step *t* to calculate backward hidden layer output and save at each time step,

3.  3.

    obtain each moment final output according to forward and backward hidden layers after calculating all input moments from both forward and backward directions.

## 8.5 Transformer Technology

### 8.5.1 What Is Transformer?

*Transformer* is a network based on attention mechanism without recurrent and convolution units (Vaswani et al. [2017](#533412_1_En_8_Chapter.xhtml_CR12)). Transformer and LSTM have different training processes. LSTM is serial and iterative; it cannot proceed until the word before is processed against transformer is parallel which means that all words are trained simultaneously to improve computational efficiency. A transformer system structure is shown in Fig. [8.21](#533412_1_En_8_Chapter.xhtml_Fig21).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig21_HTML.png)

Fig. 8.21

Transformer architecture

### 8.5.2 Transformer Architecture

A transformer model has two parts (1) encoder and (2) decoder. Language sequence extracts as input, encoder maps it into a hidden layer, and decoder maps the hidden layer inversely to a sequence as output.

#### 8.5.2.1 Encoder

There are six identical encoder layers in the transformer with two sublayers: (1) self-attention and (2) feedforward in each encoder layer. Self-attention layer is the first sublayer to exercise attention mechanism, and a simple fully connected feedforward network is the second sublayer. There follows a residual connection and layer normalization from each of the sublayers. An encoder layer architecture is shown in Fig. [8.22](#533412_1_En_8_Chapter.xhtml_Fig22).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig22_HTML.png)

Fig. 8.22

Architecture of an encoder layer

#### 8.5.2.2 Decoder

There are 6 identical encoder layers in the transformer. In addition to identical two sublayers as each encoding layer, a third sublayer is added to the decoder to perform multi-head attention, taking the output of last encoder layer as input. Residual connections and layer normalization are used sequentially for all sublayers, which is the same as the encoder. The decoder's self-awareness is modified by the mask to ensure that inference of the position can only use information from a known position, or in other words, its previous position.

### 8.5.3 Deep Into Encoder

#### 8.5.3.1 Positional Encoding

Since transformer has no iterative process, each word’s position information must be provided to ensure that it can recognize the position relationship in language. Linear transformation of *sin* and *cos* functions is applied to provide model position information as equation:![$$ \mathrm{PE}\left(\mathrm{pos},2i\right)=\sin \left(\mathrm{pos}/10,{000}^{2i/{d}_{\mathrm{model}}}\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equa.png)![$$ \mathrm{PE}\left(\mathrm{pos},2i+1\right)=\cos \left(\mathrm{pos}/10,{000}^{2i/{d}_{\mathrm{model}}}\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ6.png)(8.6)where *pos* represents to a word’s position in a sentence, *i* represents to word vector’s dimension number, *d*[model] represents to embedded dimension’s value. There is a set of formulas such as sets of 0, 1, or 2, 3 processed with the above sum function, respectively. As the dimension number increases, the periodic changes moderately to generate a texture containing position information.

#### 8.5.3.2 Self-Attention Mechanism

For input sentence, the word vector of each word is obtained through word embedding, and the position vector of all words is obtained in same dimensions through positional encoding that can be added directly to obtain the true vector representation. *i*th word’s vector is written as *x*[*i*], *X* is input matrix combined by all word vectors. *i*th row refers to *i*th word vector.

*W*[*Q*], *W*[*K*], *W*[*V*] are matrices defined to perform three linear transformations with ***X*** to generate three matrices *Q* (queries), *K* (keys), and *V* (values), respectively.![$$ \mathrm{Q}=X\cdot {W}_{\mathrm{Q}} $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equb.png)![$$ K=X\cdot {W}_K $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equc.png)![$$ V=X\cdot {W}_V $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ7.png)(8.7)Attention mechanism computation can be described as:![$$ \mathrm{Attention}\left(Q,K,V\right)=\mathrm{softmax}\left(\frac{Q{K}^T}{\sqrt{d_k}}\right)V $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ8.png)(8.8)

The dot products are calculated by multiplying query *Q* by keys *K*, dividing the result by ![$$ \sqrt{d_k} $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_IEq1.png) , and applying a softmax function to obtain value scores *V*.

#### 8.5.3.3 Multi-Head Attention

The previously defined set of *Q*, *K*, *V* allows a word that uses the information of related words. Multiple *Q*, *K*, *V* defined groups can enable a word to represent sub-spaces at different positions with identical calculation process, except that the matrix of linear transformation has changed from one group (*W*[*Q*], *W*[*K*], *W*[*V*]) to multiple groups ![$$ \left({\mathrm{W}}_{\mathrm{Q}}^0,{\mathrm{W}}_{\mathrm{K}}^0,{\mathrm{W}}_{\mathrm{V}}^0\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_IEq2.png) , ![$$ \left({\mathrm{W}}_{\mathrm{Q}}^1,{\mathrm{W}}_{\mathrm{K}}^1,{\mathrm{W}}_{\mathrm{V}}^1\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_IEq3.png) ... as equation:![$$ \mathrm{MultiHead}\;\left(Q,K,V\right)=\mathrm{Concat}\;\left(\mathrm{head}1,\dots, \mathrm{head}\ h\right)\cdot WO $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equd.png)where![$$ head\;i= Attention\left(X{W}_Q^i,X{W}_K^i,X{W}_V^i\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ9.png)(8.9)where *W*[*O*] is the weights of concatenated results.Adding input with a sublayer (self-attention layer, for example) to generate residual connections as equation:![$$ {X}_{\mathrm{attention}}={X}_{\mathrm{embedding}}+\mathrm{Attention}\;\left(Q,K,V\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ10.png)(8.10)

#### 8.5.3.4 Layer Normalization of Attention Sublayer

Layer normalization is to standardize the distribution of hidden layers independently to improve convergence and training processes effectively.![$$ {X}_{\mathrm{attention}}=\mathrm{LayerNorm}\left({X}_{\mathrm{attention}}\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ11.png)(8.11)

#### 8.5.3.5 Feedforward Layer

It is a two-layer linear map with an activation function, i.e. *ReLU*.![$$ {X}_{\mathrm{hidden}}=\mathrm{Linear}\left( ReLU\left(\mathrm{Linear}\;\left({X}_{\mathrm{attention}}\right)\right)\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Eque.png)followed by residual connection and layer normalization scheme:![$$ {X}_{\mathrm{hidden}}={X}_{\mathrm{attention}}+{X}_{\mathrm{hidden}} $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equf.png)![$$ {X}_{\mathrm{hidden}}=\mathrm{LayerNorm}\left({X}_{\mathrm{hidden}}\right) $$](images/533412_1_En_8_Chapter/533412_1_En_8_Chapter_TeX_Equ12.png)(8.12)

## 8.6 BERT

### 8.6.1 What Is BERT?

BERT is a pre-trained model of language representation called Bidirectional Encoder Representation from Transformers (Devlin et al. [2018](#533412_1_En_8_Chapter.xhtml_CR4)). It uses MLM (masked language model) to generate deep bidirectional linguistic representation instead of traditional one-direction model or concatenate two one-direction models to pre-train language.

### 8.6.2 Architecture of BERT

BERT models are pre-trained either by left-to-right or right-to-left language models previously, this unidirectional property restricts model structure to obtain unidirectional context information only and propensity for representation. BERT adopted MLM in pre-training stage and a bidirectional transformer with deep layers to build the entire model, the representation generated integrates both left and right content information. A BERT system architecture is shown in Fig. [8.23](#533412_1_En_8_Chapter.xhtml_Fig23).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig23_HTML.png)

Fig. 8.23

System architecture of BERT

### 8.6.3 Training of BERT

BERT has two training process steps: (1) pre-training and (2) fine-tuning.

#### 8.6.3.1 Pre-training BERT

BERT is not constrained by a one-way language model because it randomly replaces tokens in each training sequence with mask tokens ([MASK]) with 15% probability to predict the original word at position [MASK]. [MASK] does not appear in fine-tuning of downstream tasks, leading to differences in pre-training and fine-tuning stages, because the pre-training objective improves language representation, being sensitive to [MASK] and to other insensitive tokens. BERT applies the following strategies:

First, in each training sequence, a token position is randomly selected for prediction with a probability of 15%. If *i*th token is selected, it will be replaced by one of the following tokens:

1.  1.

    80% is [MASK]. For instance, the cat is **adorable** → the cat is **[MASK].**

2.  2.

    10% is a random token. For instance, the cat is **adorable** → the cat is ginger.

3.  3.

    10% is the original token (no change). For instance, his cat is **adorable** → his cat is adorable.

Second, apply *T*[*i*] corresponding to the position, predict the original token through full connection, then apply softmax to output the probability of each token, and finally apply cross-entropy to evaluate loss.

This method causes BERT sensitive to [MASK] and all tokens to extract representative information.

#### 8.6.3.2 Next Sentence Prediction (NSP)

There are tasks such as question answering and natural language reasoning to understand the relationship between two sentences. Sentence-level representations cannot be captured directly, as MLM tasks tend to extract token-level representations. BERT applies NSP pre-training task to let the model understands the relationships between sentences and predict whether they are connected.

For every training sample, select Set A and B from corpus to create a sample, where Set A is 50% of Set B (labeled “IsNext”), and Set B is 50% random. Next, training examples are put into BERT model to generate binary classification predictions.

#### 8.6.3.3 Fine-tuning BERT

It is necessary to add an additional output layer to fine-tune downstream tasks for satisfactory performance. It does not require task-specific structural modification in this process.

## 8.7 Other Related Transformer Technology

### 8.7.1 Transformer-XL

#### 8.7.1.1 Motivation

Transformers are widely used as a feature extractor in NLP but required to set a fixed length input sequence, i.e. the default length for BERT is 512\. If text sequence length is shorter than fixed length, it must be solved by padding. If text sequence length exceeds fixed length, it can be divided into multiple segments. Each segment is processed at training separately as shown in Fig. [8.24](#533412_1_En_8_Chapter.xhtml_Fig24).![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig24_HTML.png)

Fig. 8.24

Segment training of standard transformer

Nevertheless, there are two problems: (1) segments are trained independently, the largest dependency between different tokens depends on the segment length; (2) segments are separated according to a fixed length without sentences’ natural boundaries consideration to produce semantically incomplete segments. Thus, transformer-XL (Dai et al. [2019](#533412_1_En_8_Chapter.xhtml_CR3)) is proposed.

#### 8.7.1.2 Transformer-XL technology

1.  1.

    **Segment-level recurrence:** When processing the current segment, Transformer-XL caches and applies hidden vector sequence to all layers from previous segment. These sequences only participate in forward calculation without backpropagation called segment-level recurrence. Figure [8.25](#533412_1_En_8_Chapter.xhtml_Fig25) shows the segment training of Transformer-XL.

![](images/533412_1_En_8_Chapter/533412_1_En_8_Fig25_HTML.png)

Fig. 8.25

Segment training of transformer-XL

1.  2.

    **Relative position encodings**: Each token has an embedding position to represent positions relationship in standard transformer. This embedding position encoding is either generated by sin/cos function or learning, but it is impractical in Transformer-XL because positional relationship of different segments is unidentified if the same positional code is added to each segment. Transformer-XL applies relative position encoding instead of absolute position encoding, so when calculating the hidden vector of current position, it considers tokens’ relative position relationships to calculate attention score.

### 8.7.2 ALBERT

BERT model has many parameters, but it is limited by GPU/TPU memory size as model size increases. Google proposed *A Lite BERT (**ALBERT**)* to solve this problem (Lan et al. [2019](#533412_1_En_8_Chapter.xhtml_CR7)). ALBERT applies two techniques to reduce parameters and improve NSP pre-training task, which include:

1.  1.

    parameter sharing—apply same weights to all 12-layers,

2.  2.

    factorize embeddings—shorten initial embeddings to 128 features,

3.  3.

    pretrain by LAMB optimizer—replace ADAM Optimizer,

4.  4.

    Sentence Order Prediction (SOP)—replace BERT’s Next Sentence Prediction (NSP) task,

5.  5.

    N-gram masking—modify Masked Language Model (MLM) task to mask out words’ N-grams instead of single words.

Exercises

1.  8.1.

    What is Transfer Learning (TL)? Compare the major differences between Transfer Learning (TL) and traditional Machine Learning (ML) in AI.

2.  8.2.

    Describe and explain how Transfer Learning (TL) can be applied to NLP. Give two NLP applications as examples to support your answer.

3.  8.3.

    Compare the major differences between Heterogeneous vs. Homogeneous Transfer Learning. Give two NLP applications/systems as examples for illustration.

4.  8.4.

    What is Recurrent Neural Network (RNN)? State and explain why RNN is important for the building of NLP applications. Give 2 NLP applications as example to support your answer.

5.  8.5.

    State and explain FIVE major categories of Recurrent Neural Networks (RNN). For each type, give a live example for illustration.

6.  8.6.

    What is LSTM network? State and explain how it works by using NLP application such as Text Summarization.

7.  8.7.

    What is Gate Recurrent Unit (GRU)? Use an NLP application as example, state and explain the major differences between GRU and standard RNN.

8.  8.8.

    State and explain the key functions and architecture of Transformer technology. Use NLP application as example, state briefly how it works.

9.  8.9.

    What is BERT model? Use NLP application such as Q&A chatbot as example, state and explain briefly how it works.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_9](https://doi.org/10.1007/978-981-99-1999-4_9)

# 9. Major NLP Applications

Raymond S. T. Lee^([1](#533412_1_En_9_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 9.1 Introduction

This chapter will study three major NLP applications: (1) Information Retrieval Systems (IR), (2) Text Summarization Systems (TS), and (3) Question-&-Answering Chatbot System (QA Chatbot).

Information retrieval is the process of obtaining the required information from large-scale unstructured data relative to traditional structured database records from texts, images, audios, and videos. Information retrieval systems are not only common search engines but also recommendation systems like e-commerce sites, question and answer, or interactive systems.

Text Summarization is the process of diminishing a set of data computationally, creating a subset or summary to represent relevant information for NLP tasks such as text classification, question answering, legal texts, news summarization, and headlines generation.

Question-Answer (QA) system represents human–machine interaction system with human natural language is the communication medium. It is a task-oriented system to deal with objectives or answer specific questions through dialogues with sentiment analysis.

## 9.2 Information Retrieval Systems

### 9.2.1 Introduction to IR Systems

NLP used AI techniques like N-gram, rule-based approaches, Word2vec to retrieve information but encountered computational limitations to process large amount of corpus information, define text and model frameworks for domain specifics, GPU clusters, and induce high costs to maintain rule sets due to standard modifications.

Corpora cater for IR in open machine-readable standard format had grown exponentially due to pre-trained models’ technological advancements. IR models for generic language that combines generic terms with domain-specific terms, e.g. *lease* can be a place or a leasehold, its objectives can be organized by abstract, formal, or colloquial language in a large narrative component based on document type to improve retrieval results.

Text or document classification and clustering in IR research focuses on two aspects: 1) text representation and 2) clustering algorithms. Text representation is to convert unstructured text into a computer-processable data format. During text representation process, it is necessary to extract and mining textual information. Semantic similarity computation is the link between text modelling and representation with application on potential information text layer. Clustering algorithms are to extract semantic information to facilitate similarity calculation for text classification and clustering effectiveness.

### 9.2.2 Vector Space Model in IR

Vector Space Model (Salton et al. [1975](#533412_1_En_9_Chapter.xhtml_CR67)) was a leading IR method from 1960 to 1970\. Queries and retrieved documents are represented as vectors with dimensionality related to word list size in this model. A retrieved document D can be represented as a vector of lexical items: *D*[*i*] = (*d*[1], *d*[2], , , , *d*[*n*] ), where *d*[*i*] is the weight of a *i*th lexical item in *D*[*i*]. Query Q is expressed as a lexical item vector: *Q* = (*q*[1], *q*[2], , , , *q*[*n*] ), where *q*[*i*] is the weight of *i*th lexical item in query term. The relevance is determined by computing the distance between lexical item vectors of the retrieved document and query based on this representation. Although it cannot prove cosine relevance is superior to other similarity methods, but it achieved satisfactory performance according to search engines evaluation results. Cosine similarity for angle between retrieved document and query calculation is expressed as:![$$ \mathrm{sim}\left({D}_i,Q\right)=\frac{\overrightarrow{d_i}\cdot \overrightarrow{q}}{\left|\overrightarrow{d_i}\right|\times \left|\overrightarrow{q}\right|}=\frac{\sum_{j=1}^n{d}_{ij}\cdot {q}_j}{\sqrt{\sum_{j=1}^n{d}_{ij}^2\cdot {\sum}_{j=1}^n{q}_j^2}} $$](images/533412_1_En_9_Chapter/533412_1_En_9_Chapter_TeX_Equ1.png)(9.1)

Equation ([9.1](#533412_1_En_9_Chapter.xhtml_Equ1)) is the weights for dot or inner product of all word terms in query matching documents. There are many words item weights for vector space models. Most of the weighting methods are based on TF (Term-Frequency) variation. Inverted document frequency (IDF) (Aizawa [2003](#533412_1_En_9_Chapter.xhtml_CR4)) represents the number of term occurrences in retrieved document and reveals lexical term significance in the entire document dataset. A lexical item is insignificant with high occurrence frequency in multiple retrieved documents.

There are other text representations methods in addition to vector space model, e.g. phrase or concept representations. Although phrase representation can improve semantic contents, the reduced statistical quality of feature vector becomes sparse and difficult to extract statistical properties applying machine learning algorithms. Figures [9.1](#533412_1_En_9_Chapter.xhtml_Fig1) and [9.2](#533412_1_En_9_Chapter.xhtml_Fig2) show a text is encoded by Sentence Transformers (Reimers and Gurevych [2019](#533412_1_En_9_Chapter.xhtml_CR62)) to demonstrate and compute cosine similarity between embeddings. It uses a pre-trained model to encode two sentences and outperform other pre-train model like BERT (Vaswani et al. [2017](#533412_1_En_9_Chapter.xhtml_CR71)).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig1_HTML.png)

Fig. 9.1

Sentence transformers frame

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig2_HTML.png)

Fig. 9.2

BERT frame

It is natural to identify the combination with the highest cosine similarity score. By doing so, an intense ranking scheme is used as shown in Fig. [9.3](#533412_1_En_9_Chapter.xhtml_Fig3) to identify the highest scoring pair with a secondary complexity. However, it may not work for long lists of sentences.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig3_HTML.png)

Fig. 9.3

The singer example of vector space model

A chunking concept to divide corpus into smaller parts is shown in Figs. [9.4](#533412_1_En_9_Chapter.xhtml_Fig4) and [9.5](#533412_1_En_9_Chapter.xhtml_Fig5). For example, parse 1000 sentences at a time to search the rest (all other sentences) of corpus or search a list of 20k sentences to divide into 20 × 1000 sentences. Each query is compared with 0–10k sentences first and 10k–20k sentences to reduce memory storage. The increases of these two values intensified speed and memory storage, then identified pair with the highest similarity to extract top K scores for each query as opposed to extract and sort scores for all *n*² pairs.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig4_HTML.png)

Fig. 9.4

Multiple examples of vector space model

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig5_HTML.png)

Fig. 9.5

Chunk multiple examples of vector space model

Such method is faster than brute force methods due to fewer samples. In practical industrial scenarios, more attention is paid to the speed of pre-trained models, encoding methods, and data retrieval. For example, two-tower model (Yang et al. [2020](#533412_1_En_9_Chapter.xhtml_CR78)) and Wide&Deep model (Cheng et al. [2016](#533412_1_En_9_Chapter.xhtml_CR15)) are shown in Figs. [9.6](#533412_1_En_9_Chapter.xhtml_Fig6) and [9.7](#533412_1_En_9_Chapter.xhtml_Fig7).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig6_HTML.png)

Fig. 9.6

Two-tower model (Yang et al. [2020](#533412_1_En_9_Chapter.xhtml_CR78))

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig7_HTML.png)

Fig. 9.7

Wide&Deep model (Cheng et al. [2016](#533412_1_En_9_Chapter.xhtml_CR15))

### 9.2.3 Term Distribution Models in IR

Probabilistic Ranking Principle (PRP) models were firstly proposed by Croft and Harper in 1979 (Croft and Harper [1979](#533412_1_En_9_Chapter.xhtml_CR22)) to compute query relevance degrees and retrieval. PRP regards IR as a process of statistical inference, where an IR system predicts query relevance from retrieved documents and sorts in descending order based on predicted relevance scores. This approach is like Bayesian model machine learning. A PRP model combines relevant feedback information with IDF and estimate each item’s probabilities to optimize search engine retrieval performance. However, it is a difficult task to estimate each probability accurately in practical applications. Okapi BM25 (Whissell and Clarke [2011](#533412_1_En_9_Chapter.xhtml_CR75)) retrieval model had solved the difficulties encountered by PRP model with satisfactory performance in TREC retrieval experiments and commercial search engines. Many IR researchers had modifications based on BM25 model resulting in many variations, the most common form is as follows:![$$ {\displaystyle \begin{array}{c}\mathrm{sim}\left(Q,D\right)=\sum \limits_{q\in Q}\log \frac{\left({r}_i+0.5\right)/\left(R-{r}_i+0.5\right)}{\left({n}_i-{r}_i+0.5\right)/\left(N-{n}_i-R+{r}_i+0.5\right)}\\ {}\cdot \frac{\left({k}_1+1\right){f}_i}{K+{f}_i}\cdot \frac{\left({k}_2+1\right)q{f}_i}{k_2+q{f}_i}\end{array}} $$](images/533412_1_En_9_Chapter/533412_1_En_9_Chapter_TeX_Equ2.png)(9.2)There are two approaches to consider which is the best BM25 method:

1.  1.

    BM25 + Word2Vec embedding across all documents.

2.  2.

    BM25 + BERT + Word2Vec embedding for each top-k documents, select the most similar sentence embedding across top-k paragraphs.

Word2vec (Church [2017](#533412_1_En_9_Chapter.xhtml_CR19)) is about word occurrences proportions in relations holding in general over large text corpora and combine vectors of similar words into a vector space called distributional hypothesis. Word2vec embeddings are to compare query with sentence embeddings to select the one with higher cosine similarity.

Transformer-based neural network models are popular NLP research areas on enhanced parallelized processing capabilities. BERT is among one that uses Transformer-based deep bidirectional encoders to learn contextual semantic relationships between lexical items and performed satisfactory in many NLP tasks.

It began to retrieve document with the most relevant documents followed by paragraphs and extract sentences from selected paragraphs. BERT embeddings are used to compare query with paragraphs and select the one with higher cosine similarity. Once relevant paragraphs are available, select sentence with answer by comparing sentence embeddings based on Word2Vec embeddings trained on the whole dataset, then average word embeddings in the paragraph with BM25 score calculation are shown in Fig. [9.8](#533412_1_En_9_Chapter.xhtml_Fig8).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig8_HTML.png)

Fig. 9.8

Sample code for Word2vec embeddings with BM25 score calculation

Common words queries occurred rarely in documents with a higher number of occurrences produce sparse distribution. Contrarily, there will be similar scores at many documents if common words with same frequency occurred across documents. Documents distribution with scores and codes are shown in Figs. [9.9](#533412_1_En_9_Chapter.xhtml_Fig9) and [9.10](#533412_1_En_9_Chapter.xhtml_Fig10).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig9_HTML.png)

Fig. 9.9

Documents distribution with scores and codes

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig10_HTML.png)

Fig. 9.10

BM25 results

Since word2vec relies heavily on each occurrence frequency, thus, it may produce satisfactory performance on specific queries while the same for BERT on general queries.

The results of two selected queries showed that query (Sentence 1) achieved satisfactory performance on specific/rare terminology, while second query (Sentence 2) achieved satisfactory performance on normal terminology. They depend on words specification level in the query. For queries which have specific/rare terminology performed satisfactorily with the most similar sentences across all documents. For queries which have general terms, e.g. age, human, climate performed satisfactorily with the most relevant documents instead of embeddings comparison across all of them. Thus, it is reasonable to compare each time the results of two approaches and select the appropriate one based on words distribution for each query.

### 9.2.4 Latent Semantic Indexing in IR

Term Distribution Models in IR is a rapid and effective model. It uses topics to express implicit semantics of a document as index to replace incomplete, unreliable search terms by reliable indicants based on two assumptions:

1.  1.

    Words have common topics in document.

2.  2.

    Words not in document less likely to be related.

Topic is filtered out by keywords in the Doc. Thus, *P* = (*ω*/*Doc*) probability distribution table is introduced: the statistics of word frequency (frequency) in the document, i.e. the law of large numbers.![$$ P\left(\omega |{\mathrm{Topic}}_D\right)\approx P\left(\omega |D\right)= tf\left(\omega, D\right)/ len(D) $$](images/533412_1_En_9_Chapter/533412_1_En_9_Chapter_TeX_Equ3.png)(9.3)

*Topic* is regarded as a language model, and *P* = (*ω*/*Doc*) is the probability of word generation in this language model so the word not only occur in topic, but has probability generated.

There are two methods of sorting according to statistical language model when query *Q* is given, which are (1) *Query-likelihood* and (2) *Document-likelihood* methods.

#### 9.2.4.1 Query-Likelihood

Determine *M*[*D*], corresponding to each Doc, user’s Query is denoted as *Q* = (*q*[1], *q*[2], , , , *q*[*n*] ). Query probability will be generated under the *language model* of each document that can be calculated as follows (Zhuang and Zuccon [2021](#533412_1_En_9_Chapter.xhtml_CR82)):![$$ P\left({q}_1\dots {q}_k\;|{M}_D\right)=\prod \limits_{i=1}^kP\left({q}_i|{M}_D\right) $$](images/533412_1_En_9_Chapter/533412_1_En_9_Chapter_TeX_Equ4.png)(9.4)

Search results are obtained by sorting all computed results. However, this method calculates the probability for each Doc independently from other Docs, and the relevant documents are not utilized.

#### 9.2.4.2 Document-Likelihood

Determine each Query corresponding *M*[*Q*]. Calculate the probability that any given document will be generated under the query’s *language model* (Zhuang and Zuccon [2021](#533412_1_En_9_Chapter.xhtml_CR82)):![$$ P\left(D|{M}_Q\right)=\prod \limits_{\omega \in D}P\left(\omega |{M}_Q\right) $$](images/533412_1_En_9_Chapter/533412_1_En_9_Chapter_TeX_Equ5.png)(9.5)

The object of one-mode factor analysis traditionally is a matrix composed of identical object-pair types of relationships. An example is a document–document matrix. The matrix elements may be evaluated for similarity between documents manually. This symmetric square matrix is decomposed into two matrices by eigen-analysis. The decomposed matrix is composed of linearly independent factors. Many of the factors are tiny that can be ignored usually producing an original matrix approximation.

Two-mode factor analysis object is a matrix consisting of object–pair relationships. This matrix can be decomposed into term–term, document–document, and term–document matrices using singular value decomposition (SVD) (Aharon et al. [2006](#533412_1_En_9_Chapter.xhtml_CR3)). SVD reconstructs spatial response to the main patterns association between data by ignoring less significant effects. Thus, a term which does not occur in a document may be immediately adjacent to that document in semantic space based on identified association patterns. The information located in semantic space has a role in semantic index. SVD model test and lean with results in Latent Semantic Indexing in IR is shown in Fig. [9.11](#533412_1_En_9_Chapter.xhtml_Fig11).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig11_HTML.png)

Fig. 9.11

SVD frame

Singular-value decomposition and corresponding validation results are shown in Figs. [9.12](#533412_1_En_9_Chapter.xhtml_Fig12) and [9.13](#533412_1_En_9_Chapter.xhtml_Fig13).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig12_HTML.png)

Fig. 9.12

Example of singular-value decomposition

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig13_HTML.png)

Fig. 9.13

Validation results

### 9.2.5 Discourse Segmentation in IR

Document contents combine with articulated parts such as paragraphs exalt automatic documents segmentation according to meanings using machine learning methods to compare two adjacent sentences similarity in turn and generate segmentation point with the lowest similarity. This unsupervised method is called TextTiling (Hearst [1997](#533412_1_En_9_Chapter.xhtml_CR43)) as shown in Fig. [9.14](#533412_1_En_9_Chapter.xhtml_Fig14). Further, supervised learning methods can also be used such as classifiers constructions (Florian [2002](#533412_1_En_9_Chapter.xhtml_CR31)) or sequence models (Keneshloo et al. [2019](#533412_1_En_9_Chapter.xhtml_CR45)) to detect segmentation point.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig14_HTML.png)

Fig. 9.14

Examples of discourse segmentation

Rhetorical Structure Theory (RST) framework (Taboada and Mann [2006](#533412_1_En_9_Chapter.xhtml_CR70)) is a commonly used framework for parsing discourse as shown in Fig. [9.15](#533412_1_En_9_Chapter.xhtml_Fig15). RST common relations in English are conjunction, justify, concession, elaboration, etc. as shown in Figs. [9.16](#533412_1_En_9_Chapter.xhtml_Fig16) and [9.17](#533412_1_En_9_Chapter.xhtml_Fig17).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig15_HTML.png)

Fig. 9.15

Example of rhetorical structure theory

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig16_HTML.png)

Fig. 9.16

Examples of relations

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig17_HTML.png)

Fig. 9.17

Attention map

There are two approaches to identify relationships: (1) rule-based on iconic words such as *but, so, for example*, and (2) machine learning with commonly features such as bag of words (Zhang et al. [2010](#533412_1_En_9_Chapter.xhtml_CR80)), Discourse markers (Fraser [1999](#533412_1_En_9_Chapter.xhtml_CR32)), Starting/ending N-grams (Robertson and Willett [1998](#533412_1_En_9_Chapter.xhtml_CR63)), Location in the text (Rothkopf [1971](#533412_1_En_9_Chapter.xhtml_CR64)), Syntax features (Sadler and Spencer [2001](#533412_1_En_9_Chapter.xhtml_CR65)), Lexical and distributional similarities (Weeds et al. [2004](#533412_1_En_9_Chapter.xhtml_CR73)).

Discourse segmentation task is a significant evaluation indicator for NLP development directions. From the application perspective, discourse segmentation can assist users rely on intelligence to improve productivity, its technology core value can convert semi-structured and unstructured data to specific description structured in turn to support substantial downstream applications.

## 9.3 Text Summarization Systems

### 9.3.1 Introduction to Text Summarization Systems

#### 9.3.1.1 Motivation

There is excess information from copious sources to obtain the latest information daily. Although automatic and accurate summarization systems can assist users to simplify, identify, and understand key information in the shortest possible time but they remain challenging as new words and complex text structure documents are available constantly.

#### 9.3.1.2 Task Definition

Text summarization process generates text (document or document) summaries by rewriting and summarizing long text into short form (Mahalakshmi and Fatima [2022](#533412_1_En_9_Chapter.xhtml_CR50)). It refers to extract or refine text or text set key points through technologies to display original text or text set main contents or general idea. Text generation task is an information compression technique, whereas a summarization process is considered as a function where input is a document or documents, and output is an input texts summary. Hence, input and output are quintessential types to classify summary tasks.

#### 9.3.1.3 Basic Approach

Summarization approaches are mainly divided into *extractive* and *abstractive* (Chen and Zhuge [2018](#533412_1_En_9_Chapter.xhtml_CR13)).

Extractive methods select important phrases from input text, combine them to form a summary like a copy and paste process. Many traditional text summarization methods use *Extractive Text Summary* *(ETS)* because it is simple to generate sentences without grammatical errors but cannot reflect exact sentences meanings. They are inflexible to use novel expressions, words, or connectors outside text descriptions.

*Abstractive Text Summary* *(ATS)* methods use language generation methods to re-organize contents, generate new words, and conclude the implied information as compared with ETS. They paraphrase text meanings composed of new words with original words summary (Agrawal [2020](#533412_1_En_9_Chapter.xhtml_CR2)) and mimic human understanding to develop contents which may not contain in actual document text (Malki et al. [2020](#533412_1_En_9_Chapter.xhtml_CR51)).

#### 9.3.1.4 Task Goals

Summarization task objectives are to assist users to understand raw text within a short period as shown in Fig. [9.18](#533412_1_En_9_Chapter.xhtml_Fig18).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig18_HTML.png)

Fig. 9.18

Summarization tasks objectives

#### 9.3.1.5 Task Sub-processes

Summarization tasks are divided into the following modules as shown in Fig. [9.19](#533412_1_En_9_Chapter.xhtml_Fig19).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig19_HTML.png)

Fig. 9.19

Summarization tasks sub-processes

Input document or documents are first combined and preprocessed from continuous text form to split sentences. The sentences will be encoded into vectors form data to fit into a matrix for similarity scores calculation to obtain sentence rankings, followed by a summary with the highest possibility according to the ranking list.

### 9.3.2 Text Summarization Datasets

Text summarization datasets commonly used include DUC (DUC [2022](#533412_1_En_9_Chapter.xhtml_CR25)), New York Times (NYT [2022](#533412_1_En_9_Chapter.xhtml_CR56)), CNN/Daily Mail (CNN-DailyMail [2022](#533412_1_En_9_Chapter.xhtml_CR20)), Gigaword (Gigaword [2022](#533412_1_En_9_Chapter.xhtml_CR35)), and LCSTS datasets (LCSTS [2022](#533412_1_En_9_Chapter.xhtml_CR48)).

DUC datasets (DUC [2022](#533412_1_En_9_Chapter.xhtml_CR25)) are the most fundamental text summarization datasets developed and used for testing purposes only. They consist of 500 news articles, each with four human-written summaries.

NYT datasets (NYT [2022](#533412_1_En_9_Chapter.xhtml_CR56)) contain articles published in New York Times between 1996 and 2007 with abstracts compiled by experts. The abstract datasets are sometimes incomplete and sporadic short sentences with average of 40 words.

CNN/Daily Mail datasets (CNN-DailyMail [2022](#533412_1_En_9_Chapter.xhtml_CR20)) are widely used multi-sentence summary datasets often trained by generative summary system. They have (a) anonymized version to include entity names and (b) non-anonymized version to replace entities with specific indexes.

Gigaword datasets (Gigaword [2022](#533412_1_En_9_Chapter.xhtml_CR35)) are abstracts comprising of the first sentence and article title with heuristic rules of approximately 4-million articles.

LCSTS datasets (LCSTS [2022](#533412_1_En_9_Chapter.xhtml_CR48)) are Chinese short texts abstract datasets constructed by Weibo ([2022](#533412_1_En_9_Chapter.xhtml_CR74)).

### 9.3.3 Types of Summarization Systems

Text summarization task for input documents can be divided into two types:

1.  1.

    Single document summarization considers each input is one document.

2.  2.

    Multiple document summarization considers input has several documents.

Text summarization task viewpoint can be divided into three classes:

1.  1.

    Query-focused summarization adds viewpoint to query.

2.  2.

    Generic summarization is generic.

3.  3.

    Update summarization is a special type which sets *difference* (update) viewpoint.

Summarization systems based on contents can be divided into four types:

1.  1.

    Indicative summarization describes contexts without revealing details especially the endings, it contains partial information only.

2.  2.

    Informative summarization contains all information in a document or documents.

3.  3.

    Keyword Summarization reveals output generation is sporadic text which contains phrases or words of input documents.

4.  4.

    Headline Summarization is usually single line summary

These summarization systems can be divided according to summary languages such as Arabic (Elsaid et al. [2022](#533412_1_En_9_Chapter.xhtml_CR27)), Chinese (Yang et al. [2012](#533412_1_En_9_Chapter.xhtml_CR77)), English and Spanish summarization systems, etc.

### 9.3.4 Query-Focused Vs Generic Summarization Systems

Text summarization can be query-focused or generic. Summary associative with query shows document contents is relative to initial search query. A query-related summary generation is a process of retrieving query-related sentences/paragraphs from a document that has a strong similarity to text retrieval process. Hence, abstracts relevant searches are often undertaken by extending traditional IR techniques with many text abstracts in the literature fall into this category. A general summary, however, provides an overall sense of the document’s contents. A proper general summary should cover main topics and minimize redundancy. Since there are no queries or topics to feed into summarization process, it is difficult to develop a high-quality general summarization method for evaluation (Gong and Liu [2001](#533412_1_En_9_Chapter.xhtml_CR36)).

#### 9.3.4.1 Query-Focused Summarization Systems

*Query-Focused Summarization (QFS)* is primarily addressed using extractive methods to produce text lacks coherence. QFS methods can overcome these limitations and improve incoherent texts availability. A Relevance Sensitive Abstractive QFS (RSA-QFS) framework (Baumel et al. [2018](#533412_1_En_9_Chapter.xhtml_CR8)) is shown in Fig. [9.20](#533412_1_En_9_Chapter.xhtml_Fig20).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig20_HTML.png)

Fig. 9.20

RSA-QFS framework

This model assumes that a trained abstractive model includes reusable language knowledge to accomplish QFS tasks. Methods of enhancing this pre-trained single document abstraction model with explicit modelling of query dependencies are studied to improve multiple input documents operating ability and adjust generated abstractions lengths accordingly.

Further, a sequence-to-sequence (seq2seq) architecture is applied to obtain sum via an iterative extraction or abstraction pairs process: identify relevant content batches from multiple documents and abstract into a coherent text segments sequence.

QFS task includes two stages as shown in Fig. [9.21](#533412_1_En_9_Chapter.xhtml_Fig21):

1.  1.

    a relevance model to determine passages relevance to input query from source documents and

2.  2.

    a generic summarization method to combine relevant passages into a coherent summary

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig21_HTML.png)

Fig. 9.21

Two stages of QFS

Query-related text summarization are practical for answering questions such as whether a whole or partial document has relevance to a user’s query. Query-related summaries do not provide an overall sense of the document’s content, they have query bias and unsuitable for content summaries to answer questions such as document category, key points, text summary, etc.

#### 9.3.4.2 Generic Summarization Systems

A proper generic summarization should cover main topics as many as possible and minimize redundancy leading to fractious system generation and evaluation. It often lacks consensus on summary output and performance judgments without query provisions and topics to summary task.

Typical generic summarization ranking models and selected sentences are based on relevance similarity values and other semantic analysis (Gong and Liu [2001](#533412_1_En_9_Chapter.xhtml_CR36)).

### 9.3.5 Single and Multiple Document Summarization

Single document extraction in journalism has developed to multi-document extraction since 1990\. A variety of news articles, such as Google News (Google [2022](#533412_1_En_9_Chapter.xhtml_CR37)), Columbia News Blaster (Columbia [2022](#533412_1_En_9_Chapter.xhtml_CR21)), and News Essence (NewsInEssence [2022](#533412_1_En_9_Chapter.xhtml_CR55)) are inspired by multi-document summaries. The reason is that individual documents always produce contradictory results through overlapping information from multiple documents (Alami et al. [2015](#533412_1_En_9_Chapter.xhtml_CR5)) which may affect the performance of summarization results.

Single document summarization research method gradually faded in past decades (Svore et al. [2007](#533412_1_En_9_Chapter.xhtml_CR69)) as mainstream research focused on multi-document summarization which could reduce text size, gather ideas, compare documents, maintain syntactic and semantic relationships (Pervin and Haque [2013](#533412_1_En_9_Chapter.xhtml_CR59)).

#### 9.3.5.1 Single Document Summarization

*Single document summarization’s* challenge is to identify or generate informative sentences significance of the document because it often has inconsistent and intermittent information.

Salient features like sentence placement are early research (Baxendale [1958](#533412_1_En_9_Chapter.xhtml_CR10)) where 200 paragraphs selected and identified paragraphs have topic sentences at the beginning and end of paragraphs with 85% and 7%, respectively.

A corpus with around 400 technical documents research focusing on word frequency and word position, and cue words and skeleton were proposed in 1969 (Edmundson [1969](#533412_1_En_9_Chapter.xhtml_CR26)). Results showed that extracted summary to actual summary accuracy rate was about 44%.

Further, lexical indicators (Rath et al. [1961](#533412_1_En_9_Chapter.xhtml_CR61)), cohesion (Hasan [1984](#533412_1_En_9_Chapter.xhtml_CR42)) and semantic relationships (Halliday and Hasan [1976](#533412_1_En_9_Chapter.xhtml_CR40)), algebraic method such as naïve-bayes classifier processed features like uppercase words, lengths, words position (Kupiec et al. [1995](#533412_1_En_9_Chapter.xhtml_CR46)), symbolic word knowledge (Hovy and Lin [1999](#533412_1_En_9_Chapter.xhtml_CR44)), human abstraction concept (Jing [2000](#533412_1_En_9_Chapter.xhtml_CR39)) are research areas applied in this field.

#### 9.3.5.2 Multiple Document Summarization

*Multiple document summarization* similarity measures and extractive techniques are comparable to single document summarization.

It used clustering to identify common themes (Erkan and Radev [2004](#533412_1_En_9_Chapter.xhtml_CR28)), composite sentences from clusters (Barzilay et al. [1999](#533412_1_En_9_Chapter.xhtml_CR9)), maximal marginal relevance (MMR) (Carbonell and Goldstein [1998](#533412_1_En_9_Chapter.xhtml_CR12)), and concatenated to multilingual environment (Evans [2005](#533412_1_En_9_Chapter.xhtml_CR29)).

Further, TFI X IDFI techniques (Salton [1989](#533412_1_En_9_Chapter.xhtml_CR66)), TF/IDF (Fukumoto [2004](#533412_1_En_9_Chapter.xhtml_CR33)), word hierarchical technique for frequent terms (You et al. [2009](#533412_1_En_9_Chapter.xhtml_CR79)), graph-based methods (Mani and Bloedorn [1997](#533412_1_En_9_Chapter.xhtml_CR52); Wan [2008](#533412_1_En_9_Chapter.xhtml_CR72)), sentence co-relation method (Hariharan et al. [2013](#533412_1_En_9_Chapter.xhtml_CR41)), logical closeness (Zhu and Zhao [2012](#533412_1_En_9_Chapter.xhtml_CR83)), and query-oriented approach (Agarwal et al. [2011](#533412_1_En_9_Chapter.xhtml_CR1)) are well-developed.

### 9.3.6 Contemporary Text Summarization Systems

#### 9.3.6.1 Contemporary Extractive Text Summarization (ETS) System

Text summarization research methods aim to (Dong [2018](#533412_1_En_9_Chapter.xhtml_CR24)):

1.  1.

    acquire important sentences.

2.  2.

    predict sentence option according to ranking sentences.

The extractive summarization for proper sentences selection from original source text are required to:

1.  1.

    include logical and consistent summary information from original text.

2.  2.

    reduce similar and unimportant sentences information redundancy.

Lead 3 is a commonly used and effective method to extract the first three sentences as topic titles of an article. When dealing with important sentences, document equivalence to document topic and relevant sentences position characteristics are considered. Topic modelling, frequency-based models LSA and Bayesian are methods applied (Farsi et al. [2021](#533412_1_En_9_Chapter.xhtml_CR30)).

Extractive summarization produces incoherent summaries compared with manual ones, its shortcomings include unresolved anaphora, unreadable sentence order, lacks textual cohesion to extract salient information from long sentences. When the system focuses on a sentence, it extracts the entire sentence (Nallapati et al. [2017](#533412_1_En_9_Chapter.xhtml_CR54)).

#### 9.3.6.2 Graph-Based Method

Graph-based ranking algorithms are successfully used in citation analysis, link social networks’ structure analysis and the World Wide Web.

They generate graphs from input document and summary by considering the relationships between nodes (units of text) (Chi and Hu [2021](#533412_1_En_9_Chapter.xhtml_CR16)). TextRank (Mihalcea and Tarau [2004](#533412_1_En_9_Chapter.xhtml_CR53)) is a typical graph-based approach that has developed many models. A summarization of TextRank system to extract keywords from a sample text and graph is shown in Figs. [9.22](#533412_1_En_9_Chapter.xhtml_Fig22) and [9.23](#533412_1_En_9_Chapter.xhtml_Fig23).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig22_HTML.png)

Fig. 9.22

Sample text

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig23_HTML.png)

Fig. 9.23

Sample graph for key phrase extraction in TextRank

This kind of system is based on PageRank algorithm (Langville and Meyer [2006](#533412_1_En_9_Chapter.xhtml_CR47)) applied by Google’s search engine, its algorithm principle is *linked pages are good, and even better if they come from multiple linked pages*. Links between pages are represented by matrices like circular tables. This matrix can be converted to a transition probability matrix divided by the sum of links per page, and the page will be moved by page viewer following a feature matrix in Fig. [9.24](#533412_1_En_9_Chapter.xhtml_Fig24).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig24_HTML.png)

Fig. 9.24

PageRank algorithm process

TextRank processes words and sentences as pages in PageRank, its algorithm defines *text units* and adds them as nodes in a graph with *relations* are defined between text units and added as edges in the graph. Generally, the weights of edges are set by similarity or score values.

Then, PageRank algorithm is used to solve the graph. There are other similar systems such as LexRank (Erkan and Radev [2004](#533412_1_En_9_Chapter.xhtml_CR28)) to consider sentences as nodes and similarity as relations or weights, i.e. IDF-modified cosine similarity to calculate similarity.

#### 9.3.6.3 Feature-Based Method

Feature-based model extracts sentences features and evaluates their significances. There are many representative studies that include Luhn’s Algorithm (Luhn [1958](#533412_1_En_9_Chapter.xhtml_CR49)), TextTeaser and SummaRuNNer (Nallapati et al. [2017](#533412_1_En_9_Chapter.xhtml_CR54)).

Luhn’s Algorithm is used to evaluate input words significance calculated by frequency. TextTeaser is an automatic feature-based summarization algorithm. SummaRuNNer is implemented by deep neural networks (DNN) structure as shown in Fig. [9.25](#533412_1_En_9_Chapter.xhtml_Fig25).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig25_HTML.png)

Fig. 9.25

Network structure of SummaRuNNer

SummaRuNNer generates sentence feature (vector) by two layers bidirectional Gate Recurrent Unit—Recurrent Neural Network (GRU-RNN) from word embedding vectors. The lowest level classifies each sentence word level, while the highest level classifies sentence level. Double arrows indicate two-way RNN. The top layer numbered with 1s and 0s is a classification layer based on sigmoid activation to determine whether each sentence is a summary. Each sentence decision depends on substantial sentence contents, sentences to document relevance, sentences to cumulative summary representation originality, and other positional characteristics.

#### 9.3.6.4 Topic Based Method

Topic-based model considers document’s topic features and input sentences scores according to topic types contained as major topic would obtain a high rate when scoring sentences.

Latent Semantic Analysis (LSA) is based on Singular Value Decomposition (SVD) to detect topics (Ozsoy et al. [2011](#533412_1_En_9_Chapter.xhtml_CR58)). An LSA based sentence selection process is shown in Fig. [9.26](#533412_1_En_9_Chapter.xhtml_Fig26) by topics represented by eigenvectors or principal axes with corresponding scores.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig26_HTML.png)

Fig. 9.26

LSA based sentence selection sample

#### 9.3.6.5 Grammar-Based Method

Grammar-based model parses text and constructs a syntax structure, selects, or reorders the substructure. A representation framework is shown in Fig. [9.27](#533412_1_En_9_Chapter.xhtml_Fig27).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig27_HTML.png)

Fig. 9.27

Grammar-based method sample network (Ozsoy et al. [2011](#533412_1_En_9_Chapter.xhtml_CR58))

Grammar pattern can produce significant paraphrases based on grammatical structures. The above example in Fig. [9.28](#533412_1_En_9_Chapter.xhtml_Fig28) showed how paraphrase extraction and replacement can be achieved by using such method. Analyzing grammatical structure feature is useful for semantic phrases reconstruction.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig28_HTML.png)

Fig. 9.28

Network framework of point generator baseline model

#### 9.3.6.6 Contemporary Abstractive Text Summarization (ATS) System

Abstractive summarization often generates summary that maintains original intent completed by humans.

This process can generate words that are not in original input representations but to facilitate summaries characteristics and fluency. However, it is complex to generate coherent phrases and connectors.

Abstractive summarization systems applying deep learning methods, Reinforcement Learning (RL), Transfer Learning (TL) and Pre-Trained Language Models (PTLMs) had developed rapidly (Alomari et al. [2022](#533412_1_En_9_Chapter.xhtml_CR6)) in recent years. These models use rules-based frameworks to consider significant events and summaries. Tree methods are ontology-related methods for abstractions (Jain et al. [2020](#533412_1_En_9_Chapter.xhtml_CR38)).

#### 9.3.6.7 Aided Summarization Method

This method combines automatic computer model or algorithm to provide significant document information for human decision.

Machine translation model to text summarization was proposed (Banko et al. [2000](#533412_1_En_9_Chapter.xhtml_CR7)) applying encoder–decoder framework as neural network model mainstream and used in abstractive summarization systems (Chopra et al. [2016](#533412_1_En_9_Chapter.xhtml_CR17)).

#### 9.3.6.8 Contemporary Combined Text Summarization System

*Pointer-Generator Networks* (See et al. [2017](#533412_1_En_9_Chapter.xhtml_CR68)) is a frequently used baseline network. It focuses on keywords and sentences with Attention technique (Vaswani et al. [2017](#533412_1_En_9_Chapter.xhtml_CR71)), to lever generator and pointer network according to calculated probability. Vocabulary and attention with different weights distribution are then combined. A baseline pointer-generator network framework is depicted in Fig. [9.28](#533412_1_En_9_Chapter.xhtml_Fig28).

It noted that article tokens are fed into an encoder layer, which is a single-layer bidirectional LSTM with encoder hidden states provided. Decoder consists of a single-layer unidirectional LSTM, processes word embedding of previous words on each step and output decoder state with attention distribution.

## 9.4 Question-and-Answering Systems

### 9.4.1 QA System and AI

QA system is a remarkable way to mimic human-to-human interaction through state-of-the-art technology development. Different from other classification or prediction problems, a QA system is a cross discipline in traditional linguistic including computer science for computational linguistic with statistics, pattern recognition, data mining, machine learning, deep learning methods for a well-trained communication system. It has a critical role for autoresponder, personal assistant, sentiment chatbot nowadays.

QA system is a popular research topic in NLP which contains one of the open-domain common sense or special domain knowledge as a qualified conversation partner. Dialogue realization relies on automatic speech recognition (ASR), natural language understanding (NLU), dialogue management (DM), natural language generation (NLG), speech synthesis (SS). A QA system flowchart is shown in Fig. [9.29](#533412_1_En_9_Chapter.xhtml_Fig29).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig29_HTML.png)

Fig. 9.29

Flowchart of a typical QA system

It is an integral part of system acumen. Dialogue Management is the communication policy or dialogue strategy applied to large corpus for content organization. After transferring natural language to computer language in sequence-sequence data with character, word, or sentence level in Natural Language Understanding (NLU), machine intelligence selects suitable contents for language generation. Backend technology with generated candidate answers is combined and reranked for optimization response in Natural Language Generation (NLG). Apart from text aspect, ASR and TTS are procedures that resemble machine by human voice recognition and generation.

QA system research is divided into two categories: (1) pattern matching with rule-based and (2) language generated-based on information retrieval and neural network. However, the backend equipped more than one method to generate meaningful communication and provide meaningful feedbacks. A QA system in a chatbot includes an open-domain focus on (1) common sense/world knowledge and (2) task-oriented for special domain knowledge databases that resemble expert system involving in-depth knowledge base to support appropriate responses.

First rule-based human–computer interaction as in Fig. [9.30](#533412_1_En_9_Chapter.xhtml_Fig30) pattern recognition system challenged the Turing test in 1950s, reaching a milestone where humans could not recognize whether the opposite was a machine or human. After a long period of data collection, database used for dialogue pattern matching is large enough to rank appropriate feedbacks and give the highest scoring answers, which is a process of selection from a database of human answers regardless of the machine. After decades of development, search engines and data crawlers have supported sources for building knowledge bases, including information retrieval, enabling search engines to retrieve relevant and up-to-date data for structured processing to form answers from QA systems. The advent of AI era enhanced QA systems mainstream can focus on cognitive science than big data feeds of neural networks on systems generations. Gradually, traditional QA system is replaced by AI machine communication as rule-based matching recurrent neural network training to realize large knowledge base to support the AI brain to imitate human reasoning called Natural Language Understanding (NLU).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig30_HTML.png)

Fig. 9.30

Human and machine interaction via QA system

The main source of knowledge base in a typical QA system comes from: (1) human–human dialogue collection with handcraft is the answer from human language in linguistic and meaning where database consist of pairs dialogues. Without any imitation or learning ability, this first version rule-based QA system relies on pattern matching to measure the distance between proposed question and Question-Answer pattern stored pair in database. For example, Artificial Intelligence Markup Language (AIML) can answer most of daily or even professional dialogues based on large and classified handcraft database without intelligence; (2) building database focus on search engine for Information Retrieval-based knowledge base. The feature of IR-based QA system is the combination of knowledge building from up-to-date knowledge bases. An IR-based QA system uses domain knowledge such as expert system to extract and generate knowledge. The procedure of unstructured data extraction and reorganization depends on Natural Language Understanding (NLU) for reasoning. Natural Language generation (NLG) includes knowledge engineering analysis for reasoning and rerank candidates’ answers optimization.

The latest database used big data for data-driven model to realize machine intelligence. When neural network had provided with sufficient data, sequence-to-sequence model like Recurrent Neural Network and its related Long-Short-Term Memory naturally model as in Fig. [9.31](#533412_1_En_9_Chapter.xhtml_Fig31) skilled in sequential data processing (Cho et al. [2014](#533412_1_En_9_Chapter.xhtml_CR18)). A neural network model is considered as the black box producing learning ability with accuracy but cannot comprehend by humans. Prior preprocessing data was fed to neural model, they required to transform data format from natural word to vector for data training (Mikolov et al. [2013](#533412_1_En_9_Chapter.xhtml_CR57)). Tokenization has three levels: (1) character, (2) word, and (3) sentence. The input format decides output outcomes in encoder–decoder framework. Recurrent Neural Network generated words may not be meaningful in English dictionary because the character level training lacked enough corpus for a well-trained model. Further, transfer learning with enormous data pre-trained Transformer model required to select the intended decoder for training target. For example, Dialogue GPT from OpenAI focuses on formatted dialogue training to generate responses.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig31_HTML.png)

Fig. 9.31

LSTM structure

Neural Network system transformed natural language to word vectors for mathematical computation to acquire response in NLP. Neural Network can generate own natural language as compared with traditional techniques.

Traditional Recurrent Neural Network (RNN) of seq2seq language model response generation performed lesser than big data-oriented transfer learning such as Google’s BERT and Open AI’s GPT.

Pre-trained unsupervised learning language model achieved satisfactory performance in fine-tuning with small dataset than traditional ones, their performances attributed to self-attention mechanism (Vaswani et al. [2017](#533412_1_En_9_Chapter.xhtml_CR71)) and identified relations in sequences with fluent and syntactic response for task execution based on GPT with fine-tuned model (Wolf et al. [2018](#533412_1_En_9_Chapter.xhtml_CR76)).

#### 9.4.1.1 Rule-based QA Systems

*Rule-based QA systems* were proposed at the same time as Turing test in 1950s. However, original QA systems only followed rules set by humans without self-improvement capabilities like machine learning, number of dialogue pairs is stored in database prior the system provided a concrete answer. The simplest but most efficient way to measure similarity of two groups is the cosine distance of two vectors. It is undeniable that rule-based systems have collected huge dialogue corpora over decades, giving system confidence when relying on new problems with high vector similarity. To date, mature rule-based systems are quintessential for all commercial QA systems, as the accumulation of corpora can avoid meaningless responses that compensate for insufficient domain knowledge with appropriate and specific human feedbacks.

#### 9.4.1.2 Information Retrieval (IR)-based QA Systems

The knowledge base for IR is unstructured data source using data mining methods obtained by websites, wordnet which are different from the paired dialogue. Question-Answer System (KBQA system) is a significant branch of IR-based QA system knowledge base, its usage depends on knowledge base size of unstructured data for storage. That is related to knowledge base construction to extract purposeful knowledge from mass data. There are two methods (1) property and (2) relations to process natural language. Property refers to the definition or concept of one thing in English–English dictionary to explain another concept. Relations refer to the relationship between two entities, where a Name Entity Recognition (NER) and idea from Ontology with Subject–Predicate–Object (SPO) triple must be used to extract relation. KBQA extension is ontology or knowledge graph (KG) in research. When entities are linked, the knowledge for one entity can be extracted according to questions during Natural Language Understanding (NLU). A typical KBQA with domain knowledge about ontology is shown in Fig. [9.32](#533412_1_En_9_Chapter.xhtml_Fig32), its fundamental question is about who and what correspond to name and relations entities (Cui et al. [2020](#533412_1_En_9_Chapter.xhtml_CR23)).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig32_HTML.png)

Fig. 9.32

KBQA system demo

#### 9.4.1.3 Neural Network-Based QA Systems

Neural Network structure in a QA generated-based system is considered as machine brain imitated by human. Encoder–Decoder framework is a sequence-to-sequence model like RNN that has natural memory recalling priority and context with attention mechanism. Dialogue system has identical requirements to represent dialogue history and avoid meaningless responses to improve users’ experiences.

Deep learning models such as TensorFlow and Pytorch, RNN is easy to implement for text generation as language model. Google proposed masked language model to generate language representation called Bidirectional Encoder Representation from Transformer (BERT), focusing on encoder part trained by magnitude unlabeled data in 2017\. Neural network feeds data for training according to network advantages due to different NLP tasks in long sentences. BERT can solve such problem because it deals with 11 common NLP tasks initially. Language model pre-trained by magnitude data is used to understand common knowledge in NLP. Fine-tuned should be applied to training specific NLP tasks based on fundamental ability (Vaswani et al. [2017](#533412_1_En_9_Chapter.xhtml_CR71)).

Open AI released another Transformer framework with unsupervised learning for pre-trained model directing decoder scheme based on GPT, Open AI GPT-2, and GPT-3 (Brown et al. [2020](#533412_1_En_9_Chapter.xhtml_CR11)). GPT with masked self-attention focuses on known text so that the word preceding is predicated as different from BERT context self-attention. GPT-3 can do inference and synonym replacement in addition to normal function for bilingual translation, text generation, and Question-Answer. It seems that BERT can handle more NLP tasks than GPT, but GPT text generation prowess for pre-trained model is widely used in many commercial QA systems and text summarization.

### 9.4.2 Overview of Industrial QA Systems

An industrial QA system contains automatic dialogue system assembling chatbot internal technologies. They have several backend composited control system responses to equip with necessary knowledge. Meanwhile, QA system evaluation is proposed during the training period for language model performance (Chen et al. [2017](#533412_1_En_9_Chapter.xhtml_CR14)) and on system design sufficient for both languages generations.

Since Encoder–Decoder framework proposed as an end-to-end system and a sequential language model, RNN is a popular generated-based model in commercial and academics. However, its applications are mainly focused on casual scenarios at open domain without proposed question details. Thus, the response from a generated-based QA system is appropriate in pairs but lack contents due to the data-driven model considered basic linguistic and excluded facts from knowledge base which are identical to traditional dialogue system with meaningless answers. A knowledge grounded neural conversation model (Ghazvininejad et al. [2018](#533412_1_En_9_Chapter.xhtml_CR34)) is proposed based on sequence-to-sequence RNN model and combined dialogue history with facts related to current contexts as shown in Fig. [9.33](#533412_1_En_9_Chapter.xhtml_Fig33).![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig33_HTML.png)

Fig. 9.33

Architecture of knowledge grounded model

Microsoft extended its industrial conversation system to achieve useful conversational applications on knowledge grounded with conversation history and external facts in 2018\. It has significant progress in real situations according to conversation history in Dialog-Encoder, word, and contextually relevant facts in Facts Encoder to responses as compared with baseline seq2seq model.

The data-driven model of QA system divided source data into conversation data and non-conversational text which means the conversation pairs are used to training system in linguistic; however, non-conversational text is the knowledge base to be filled including real-world information related to system target usage.

The performance of versatility and scalability in open domain with external information knowledge combined with textual and structured data of QA system is shown in Fig. [9.34](#533412_1_En_9_Chapter.xhtml_Fig34). Datasets like Wikipedia, IMDB, TripAdvisor are used to generate conversation with real-world information and included a recommendation system function.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig34_HTML.png)

Fig. 9.34

Response from conversation model knowledge grounded (Ghazvininejad et al. [2018](#533412_1_En_9_Chapter.xhtml_CR34))

After fact-based encoder, the response from this system becomes more meaningful with related information and logical content. Based on this model, 23 million open domains Twitter conversations and 1.1 million Foursquare tips are used to achieve a significant improvement over the previous seq2seq model, and different from the traditional content filling which add the predefined content and fill the space in sentences.

It is well known that industrial QA systems are not limited to one model, many models have been assembled into a language model for end-to-end dialogue. In this architecture, the dialogue encoder is independent of fact encoder in the system, but it is complementary to fact encoder when applied because facts require information from dialogue history, especially to match context-dependent information bands. There is intentional information as part of the response. From implementation perspective, multi-task learning is used to handle factual, non-factual, and autoencoder tasks depending on intended work of the system. Multi-task learning can separate two encoders independently while training the model, and after training on dialogue dataset, the factual encoder part uses information retrieval (IR) to expand knowledge base for more meaningful answers. In a way, a fact encoder is like a memory network, which uses a store of relevant facts relevant to a particular problem. Once the query contains a specific entity in the sentence, the sentence has been assigned a specific name entity, the name entity recognizes (NER) by matching keywords or linked entities, or even named entities and calculates its weight on input and dialogue history to generate a response. The original storage network model uses a bag of words, but in this model the encoder directly converts input set to a vector unlike storage network model.

Since the system is a fully neural-based data-driven model, they created an end-to-end RNN system using a traditional seq2seq model, including long short-term memory (LSTM) and Gate Recurrent Unit (GRU) model. For ensemble structures such as two-class RNNs, constructing a simple GRU is usually faster than LSTM model. The implementation of GRU means that the system does not have Transformer’s attention mechanism or other invariants for neural network computation.

#### 9.4.2.1 AliMe QA System

AliMe is a module of Taobao app commercial QA product. The answer consists of information retrieval (IR) and sequence-to-sequence-based generation models (Qiu et al. [2017](#533412_1_En_9_Chapter.xhtml_CR60)). The system reorders candidate’s response and uses attention mechanism with context to select the best feedback to users. Using AliMe to replace online human customer service for most known questions became a trend since it released the first version. AliMe is a typical customer service QA system in e-commerce industry that answers millions of questions automatically per day. According to a survey of daily questions suggested by Taobao app users on shopping problems, statistical data revealed that except most are business questions, 5% of the remaining questions are chitchat. The 5% questions on genuine demands motivate AliMe to add a common sense open domain chat function. It has satisfactory performance as both IR and generation-based system since the pre-trained seq2seq model is used twice for response generation and reranked with attention to a set of responses from information retrieval with knowledge originate based and seq2seq previously generated. Figure [9.35](#533412_1_En_9_Chapter.xhtml_Fig35) shows the Seq2Seq model with attention learning.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig35_HTML.png)

Fig. 9.35

Seq2Seq model with attention

Since AliMe has two parts in generation that use different formats to obtain information as abovementioned. IR-based models use a natural language word matching knowledge base, Seq2seq generative model, and a scoring model to re-score output responses as they are generated is word embeddings with vectors. The IR-based dataset consists of 9,164,834 QA pairs conversations by real customers from business domain. Researchers used an inverted index to match these 9 million conversations with input sentences containing the same words and used BM25 to measure the similarity between input sentences and the selected questions to obtain answers to the most similar questions as answers to input questions. Traditional IR-based systems avoid problems where the system cannot answer common sense type questions.

Microsoft used GRU to reduce computational power and response time span as well as AliMe selected RNN GRU to improve response efficiency. During optimization, beam search in decoder assisted to identify the highest conditional probability to obtain optimizer response sentence within parameters. The performance showed that *IR+generation+rerank* approach by seq2seq model and mean probability scoring function evaluation obtained the highest score as compared with other methods.

#### 9.4.2.2 Xiao Ice QA System

Xiao Ice (Zhou et al. [2020](#533412_1_En_9_Chapter.xhtml_CR81)) is an AI companion sentient chatbot with more than 660 million users worldwide which takes Intelligent Quotient (IQ) and Emotional Quotient (EQ) in system design as shown in Fig. [9.37](#533412_1_En_9_Chapter.xhtml_Fig37). It focused on chitchat compared with other commonly used QA systems. According to Conversation-turns Per Session (CPS) evaluation score, its grade is 23 higher than most chatbots. Figure [9.36](#533412_1_En_9_Chapter.xhtml_Fig36) shows a system architecture of Xiao Ice.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig36_HTML.png)

Fig. 9.36

Xiao Ice system architecture

Xiao Ice exists on 11 social media platforms including WeChat, Tencent QQ, Weibo, and Facebook as an industrial application. It has equipped with two-way text-to-speech voice and can process text, images, voice, and video clips for message-based conversations. Also, its core chat function can distinguish common or specific domain topic chat types so that it can change topics easily and automatically provide users with deeper domain knowledge. A dialog manager is like an NLP general pipeline with dialog management to path conversation states such as core chat contents for open or special domains to process data from different sources are tractable. The Global State Tracker is a vector of Xiao Ice's responses to analyze text strings for entities and empathy. It is vacant and gradually filled with rounds of conversations. Dialogue strategies are primarily designed for long-term users, based on their feedbacks to enhance interactions engagement, optimize personality with two or three levels achievements. A trigger mechanism is to change topic when the chatbot repeats or answers information that are always valid, or when a user's feedback is mundane within three words. Once the user's input has a predefined format, a skill selection part is activated to process different input. For example, images can be categorized into different task-oriented scenarios. If an image is food related, the user will be taken to a restaurant display, like a task completion by personal assistants in advising weather information or making reservations, etc.

Xiao Ice has a few knowledge graphs in the data layer as its original datasets come from popular forums such as Instagram in English or Douban in Chinese. These datasets are categorized as multiple topics with a small knowledge base as possible answers. It also follows the rules of updating knowledge base through machine learning when new topics emerge. It is noted that not all new entities or topics are collected unless the entity is contextually relevant, or a topic has higher popularity or freshness in the news for rankings. User's personal interests can be adjusted individually.

However, with so many features that can include the core part Empathetic Computing as an add-on, it is not a mandatory part of a full chatbot, but a functional and compelling feature to compete with the industry. The core of Xiao Ice is a RNN language model that creates open and special domain knowledge. Figures [9.37](#533412_1_En_9_Chapter.xhtml_Fig37) and [9.38](#533412_1_En_9_Chapter.xhtml_Fig38) show an RNN-based neural response generator with examples of inconsistent responses generated by seq2seq model in Xiao Ice QA system, respectively.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig37_HTML.png)

Fig. 9.37

RNN-based neural response generator

![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig38_HTML.png)

Fig. 9.38

Examples of inconsistent responses generated using a seq2seq model

In general, response generation in AliMe uses seq2seq model to generate natural language and rerank the optimizer for user’s answer, whereas Xiao Ice also has a candidate generator and candidate ranking list. For the generator, one is a sequential model trained by a pair of datasets learning the dialog format, the other is querying the knowledge graph to obtain entities for related information stored in knowledge base. Candidate ranking includes semantic computation and Xiao Ice personality for answer optimization with information retrieval, neural model, and knowledge graph selection.

#### 9.4.2.3 TransferTransfo Conversational Agents

A QA system consisted of traditional and current mainstream methods, the above systems used Seq2Seq model responsible for both language model and candidate response optimizer. Since neural network is a data-driven model, its performance relies on huge amount of big data. Transformer is a model architecture forgone recurrence but entrusted in attention mechanism entirely to draw global dependencies between input and output based on attention mechanism.

Open AI GPT-2 transfer learning architecture has an outstanding feature to include decoder part layers advantages for response generation. The masked self-attention implemented on GPT-2 can generate the next word based on acquired information, understand the known text, predict, or use experience to fill up the blank for next word to match with the whole article meaning.

GPT-2 fine-tune 40G pure text to learn natural language semantics, syntax with target usage and suitable dataset scalability for specific NLP tasks. TransferTransfo (Wolf et al. [2018](#533412_1_En_9_Chapter.xhtml_CR76)) is a GBP-2 variant using persona-chat dataset to fine-tune the original model, its generated utterance changes from long text to dialogue format. TransferTransfo prototype is a pre-trained model on document-level continuous sequence and paragraphs with a wide range of information. After that, fine-tune strengthen input representation and use a multi-task learning scheme for adjustments. Every input token included word and position embedding during input representation.

For Transfer Learning system dialogue example as in Fig. [9.39](#533412_1_En_9_Chapter.xhtml_Fig39), personal-chat datasets in real-world can define users’ backgrounds and their interests as topics during communications. The contexts contained are meaningful conversation that can reveal empirical improvements in discriminative language understanding tasks. Thus, Transformer is an evolutional system to imitate human behavior and promote neural network model.![](images/533412_1_En_9_Chapter/533412_1_En_9_Fig39_HTML.png)

Fig. 9.39

Example dialog from PERSONA-CHAT dataset

Exercises

1.  9.1.

    What is Information Retrieval (IR) in NLP? State and explain why IR is vital for the implementation of NLP applications. Give two NLP applications to illustrate.

2.  9.2.

    In terms of implementation technology of Information Retrieval (IR) systems, what are the major difference between traditional and latest IR systems. Give one IR system implementation example to support your answer.

3.  9.3.

    What is Discourse Segmentation? State and explain why Discourse Segmentation is critical for the implementation of Information Retrieval (IR) systems.

4.  9.4.

    What is Text Summarization (TS) in NLP? State and explain the relationship and differences between TS system and IR (Information Retrieval) systems.

5.  9.5.

    What are two basic approaches of Text Summarization (TS)? Give live examples of TS systems to discuss how they work by using these two approaches.

6.  9.6.

    What are the major differences between Single vs Multiple documentation summarization systems? State and explain briefly the related technologies being used in these TS systems.

7.  9.7.

    What are the major characteristics of contemporary Text Summarization (TS) systems as compared with traditional TS systems in the past century? Give live example(s) to support your answer.

8.  9.8.

    What is a QA system in NLP? State and explain why QA system is critical to NLP. Give two live examples to support your answer.

9.  9.9.

    Choose any two industrial used QA systems and compare their pros and cons in terms of functionality and system performance.

10.  9.10.

    What is Transformer technology? State and explain how it can be used for the implementation of QA system. Use a live example to support your answer.

# Part IINatural Language Processing Workshops with Python Implementation in 14 Hours

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_10](https://doi.org/10.1007/978-981-99-1999-4_10)

# 10. Workshop#1 Basics of Natural Language Toolkit (Hour 1–2)

Raymond S. T. Lee^([1](#533412_1_En_10_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 10.1 Introduction

Part 2 of this book will provide seven Python programming workshops on how each NLP core component operates and integrates with Python-based NLP tools including NLTK, spaCy, BERT, and Transformer Technology to construct a Q&A chatbot.

Workshop 1 will explore NLP basics including:

1.  1.

    Concepts and installation procedures

2.  2.

    Text processing function with examples using NLTK

3.  3.

    Text analysis lexical dispersion plot in Python

4.  4.

    Tokenization in text analysis

5.  5.

    Statistical tools for text analysis

## 10.2 What Is Natural Language Toolkit (NLTK)?

NLTK (Natural Language Toolkit 2022) is one of the earliest Python-based NLP development tool invented by Prof. Steven Bird and Dr. Edward Loper in the Department of Computer and Information Science of University of Pennsylvania with their classical book Natural Language Processing with Python published by O'Reilly Media Inc. in 2009 (Bird et al. [2009](#533412_1_En_10_Chapter.xhtml_CR4)). There are over 30 universities in USA and 25 countries using NLTK for NLP related courses until present. This book is considered as bible for anyone who wishes to learn and implement NLP applications using Python.

NLTK offers user-oriented interfaces with over 50 corpora and lexical resources such as WordNet, a large lexical database of English. Nouns, verbs, adjectives, and adverbs are grouped into sets of cognitive synonyms (synsets); each expresses a distinct concept which is an important lexical database in NLP developed by Princeton University since 1980.

Other lexical databases and corpora are Penn Treebank Corpus, Open Multilingual Wordnet, Problem Report Corpus, and Lin’s Dependency Thesaurus.

NLTK contains statistical-based text processing libraries of five fundamental NLP enabling technologies and basic semantic reasoning tools including (Albrecht et al. [2020](#533412_1_En_10_Chapter.xhtml_CR1); Antic [2021](#533412_1_En_10_Chapter.xhtml_CR2); Arumugam and Shanmugamani [2018](#533412_1_En_10_Chapter.xhtml_CR3); Hardeniya et al. [2016](#533412_1_En_10_Chapter.xhtml_CR7); Kedia and Rasu [2020](#533412_1_En_10_Chapter.xhtml_CR9); Perkins [2014](#533412_1_En_10_Chapter.xhtml_CR11)):

*   Word tokenization

*   Stemming

*   POS tagging

*   Text classification

*   Semantic analysis

## 10.3 A Simple Text Tokenization Example Using NLTK

Let us look at NLTK text tokenization using Jupyter Notebook (Jupyter [2022](#533412_1_En_10_Chapter.xhtml_CR8); Wintjen and Vlahutin [2020](#533412_1_En_10_Chapter.xhtml_CR12)) as below:

| In[1] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figa_HTML.gif) | *# Import* *NLTK* *package***import** nltk |

| In[2] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figb_HTML.gif) | *# Create a sample utterance 1 (utt1)*utt1 = "At every weekend, early in the morning. I drive my car to the car center for car washing. Like clock-work." |

| In[3] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figc_HTML.gif) | *# Display utt1*utt1 |
| Out[3] | 'At every weekend, early in the morning. I drive my car to the car center for car washing. Like clock-work.' |

| In[4] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figd_HTML.gif) | *# Create utterance tokens (utokens)*utokens = nltk.word_tokenize(utt1) |

| In[5] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Fige_HTML.gif) | *# Display utokens*utokens |
| Out[5] | ['At', 'every', 'weekend', ',', 'early', 'in', 'the', 'morning', '.', 'I', 'drive', 'my', 'car', 'to', 'the', 'car', 'center', 'for', 'car', 'washing', '.', 'Like', 'clock-work', ''] |

## 10.4 How to Install NLTK?

**Step 1 Install Python 3.X**

**Step 2 Install** **NLTK**

2.1 Start CMD or other command line tool

2.2 Type *pip install nltk*

Figure [10.1](#533412_1_En_10_Chapter.xhtml_Fig1) shows a screenshot of NLTK installation process.![](images/533412_1_En_10_Chapter/533412_1_En_10_Fig1_HTML.png)

Fig. 10.1

Screenshot of NLTK installation process

**Step 3 Install** **NLTK** **Data**

Once NLTK is installed into Python, download NLTK data.

3.1 Run Python

3.2 Type the following to activate a NLTK downloader

import nltk

nltk.download()

Note: *nltk.downloader()* will invoke NLTK downloader automatically, a separate window-based downloading module for users to download four NLP databanks into their Python machines. They include (1) Collection libraries, (2) Corpora, (3) Modules, and (4) other NLP packages. Figures [10.2](#533412_1_En_10_Chapter.xhtml_Fig2), [10.3](#533412_1_En_10_Chapter.xhtml_Fig3), and [10.4](#533412_1_En_10_Chapter.xhtml_Fig4) show screenshots of NTLK downloader for Collection, Corpora, and NTLK models installations.![](images/533412_1_En_10_Chapter/533412_1_En_10_Fig2_HTML.png)

Fig. 10.2

Screenshot of NTLK downloader of Collection library

![](images/533412_1_En_10_Chapter/533412_1_En_10_Fig3_HTML.png)

Fig. 10.3

Screenshot of NTLK downloader of Corpora library

![](images/533412_1_En_10_Chapter/533412_1_En_10_Fig4_HTML.png)

Fig. 10.4

Screenshot of NTLK downloader of NLTK models

## 10.5 Why Using Python for NLP?

Python toolkit and packages overtook C, C++, Java especially in data science, AI, and NLP software development since 2000 (Albrecht et al. [2020](#533412_1_En_10_Chapter.xhtml_CR1); Kedia and Rasu [2020](#533412_1_En_10_Chapter.xhtml_CR9)). There are several reasons to drive the changes because:

*   it is a generic language without specific area unlike other language such as Java and JavaScript specifically designed for web applications and websites developments.

*   it is easier to learn and user-friendly compared with C and C++ especially for non-computer science students and scientists.

*   its lists and list-processing data types provide an ideal environment for NLP modelling and text analysis.

A Python program performs tokenization task to process text as shown below:

| In[6] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figf_HTML.gif) | *# Define utterance 2 (utt2)*utt2 = "Hello world. How are you?" |

| In[7] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figg_HTML.gif) | *# Using split() method to split it into word tokens*utt2.split() |
| Out[7] | ['Hello', 'world.', 'How', 'are', 'you?'] |

| In[8] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figh_HTML.gif) | *# Check the no of word tokens*nwords = len(utt2.split())print ("'Hello world. How are you?' contains ",nwords," words.") |
| Out[8] | 'Hello world. How are you?' contains 5 words. |

Python codes perform word number counts from literature *Alice’s Adventures in Wonderland* by Lewis Carroll (1832–1898) as below:

| In[9] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figi_HTML.gif) | *# Define method to count the number of word tokens in text file (cwords)***def** cwords(literature):**try**:with open(literature, encoding='utf-8') as f_lit:c_lit = f_lit.read()**excep**t FileNotFoundError:err = "Sorry, the literature " + literature + " does not exist."print(err)**else**:w_lit = c_lit.split()nwords = len(w_lit)print("The literature " + literature + " contains " + str(nwords) + " words.")literature = 'alice.txt'cwords(literature) |
| Out[9] | The literature alice.txt contains 29465 words |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figj_HTML.gif) | This workshop has extracted four famous literatures from Project Gutenberg ([2022](#533412_1_En_10_Chapter.xhtml_CR6)): 1\. *Alice’s Adventures in Wonderland* by Lewis Carroll (1832–1898) (alice.txt) 2\. *Little Women* by Louisa May Alcott (1832–1888) (little_women.txt) 3\. *Moby Dick* by Herman Melville (1819–1891) (moby_dick.txt) 4\. *The Adventures of* *Sherlock Holmes* by Sir Arthur Conan Doyle (1859–1930) (Adventures_Holmes.txt) |

| In[10] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figk_HTML.gif) | cwords('Adventures_Holmes.txt') |
| Out[10] | The literature Adventures_Holmes.txt contains 107411 words. |

## 10.6 NLTK with Basic Text Processing in NLP

NLTK are Python tools and methods to learn and practice starting from basic text processing in NLP. They include:

*   Text processing as lists of words

*   Statistics on text processing

*   Simple text analysis

NLTK provides 9 different types of text documents from classic literatures, Bible texts, famous public speeches, news, and articles with personal corpus for text processing. Let us start and load these text documents.

| In[11] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figl_HTML.gif) | *# Let's load some sample books from the nltk databank***import** nltk**from** nltk.book **import** * |
| Out[11] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figm_HTML.gif) |

| In[12] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Fign_HTML.gif) | *# Display the list of sample books*texts() |
| Out[12] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figo_HTML.gif) |

| In[13] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figp_HTML.gif) | *# Check text1*text1 |
| Out[13] | <Text: Moby Dick by Herman Melville 1851> |

| In[14] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figq_HTML.gif) | *# To know more about text1, check this*text1? |
| In[15] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figr_HTML.gif) | *# Import word_tokenize as wtoken***from** nltk.tokenize **import** word_tokenize*# Open Adventures_Holmes.txt and performs tokenization*fholmes = open("Adventures_Holmes.txt","r",encoding="utf-8").read()wtokens = word_tokenize(fholmes)tholmes=nltk.text.Text(wtokens) |

## 10.7 Simple Text Analysis with NLTK

*Text analysis* is to study a particular word or phrase occurred in a text document such as literature or public speeches. NLTK has a *"concordance()"* function different from ordinary search function. It does not only indicate occurrence but also reveal neighboring words and phrases. Let us try texts examples from *The Adventures of* *Sherlock Holmes* (Doyle [2019](#533412_1_En_10_Chapter.xhtml_CR5))

| In[16] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figs_HTML.gif) | *# Check concordance of word "Sherlock "*tholmes.concordance("Sherlock") |
| Out[16] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figt_HTML.gif) |
| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figu_HTML.gif) | The above example shows all *Sherlock* occurrences indicating that *Sherlock* is a special word linked with surname *Holmes* in text document |

Let us look at word usage of *extreme* from the same literature:

| In[17] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figv_HTML.gif) | *# Check concordance of word "extreme"*tholmes.concordance("extreme") |
| Out[17] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figw_HTML.gif) |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figx_HTML.gif) | *Concordance* techniques are means to learn grammars, words, or phrases called Use of English, also called Learn by Examples. In this example, we learnt how to use the word *extreme* in various situations and scenarios. |

| In[18] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figy_HTML.gif) | tholmes.similar("extreme") |
| Out[18] | dense gathering |

| In[19] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figz_HTML.gif) | *# Check concordance of word "extreme" in text2*text2.concordance("extreme") |
| Out[19] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figaa_HTML.gif) |

| In[20] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figab_HTML.gif) | *# Check similar word "extreme" in text2**text2.similar("extreme")* |
| Out[20] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figac_HTML.gif) |

| In[21] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figad_HTML.gif) | *# Check concordance word "extreme" in text4*text4.concordance ("extreme") |
| Out[21] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figae_HTML.gif) |
| In[22] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figaf_HTML.gif) | *# Check similar word "extreme" in text4*text4.similar("extreme") |
| Out[22] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figag_HTML.gif) |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figah_HTML.gif) | It showed that word usage of *extreme* varies by authors and text types, e.g. it has different styles in *The Adventures of* *Sherlock Holmes* as compared with usage in *Sense and Sensibility* by Jane Austin (1775–1817) which is more vivid but has standard and fixed usage in *Inaugural Address* *Corpus*. |

The *common_contexts()* method is to examine contexts shared by two or more words. *The Adventures of* *Sherlock Holmes* is used with common contexts of two words *extreme* and *huge*.

First, call common contexts() function from object *tholmes*.

| In[23] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figai_HTML.gif) | *# Check common contexts on tholmes*tholmes.common_contexts(["extreme","huge"]) |
| Out[23] | No common contexts were found |

which means after analyzing *extreme* and *huge* in *The Adventures of* *Sherlock Holmes*, no common context meaning can be found.

Call *concordance()* function of these two words and check against the extracted patterns as shown below:

| In[24] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figaj_HTML.gif) | *# Check concordance word "extreme" in tholmes*tholmes.concordance("extreme") |
| Out[24] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figak_HTML.gif) |

| In[25] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figal_HTML.gif) | *# Check concordance word "huge" in tholmes*tholmes.concordance("huge") |
| Out[25] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figam_HTML.gif) |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figan_HTML.gif) | Can you see how important it is in 1\. NLP? 2\. Use of English and technical writing? |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figao_HTML.gif) | **Workshop 1.1 Simple** **Text Processing** **using** **NLTK** 1\. Try to use concordance(), similar(), and common_contexts() functions to look for two more frequently used words usage. 2\. Compare their usages from four sources: *Moby Dick, Sense and Sensibility, Inaugural Address* *Corpus**, and Wall Street Journal*. 3\. Are there any pattern(s)? 4\. What are their differences in Use of English? |

## 10.8 Text Analysis Using Lexical Dispersion Plot

Text analysis was learnt to study word patterns and common contexts in previous workshop.

*Dispersion* *Plot* in Python NLTK is to identify occurrence frequencies of keywords from the whole document.

### 10.8.1 What Is a Lexical Dispersion Plot?

*Dispersion* is quantification of each point deviation from the mean value in basic statistics.

NLTK *Dispersion* *Plot* produces a plot showing words distribution throughout the text. *Lexical dispersion* is used to indicate homogeneity of words (word tokens) occurred in the corpus (text document) achieved by the dispersion_plot() in NLTK.

To start, let us use NLTK book object to call function *dispersion_plot()*.

Note: requires pylab installation prior this function.

The following example uses text1 to verify basic information about *dispersion_plot()*.

| In[26] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figap_HTML.gif) | text1.dispersion_plot**?** |

### 10.8.2 Lexical Dispersion Plot Over Context Using Sense and Sensibility

Are there any lexical patterns for positive words such as *good, happy*, and *strong* versus negative words such as *bad, sad,* or *weak* in literature?

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figaq_HTML.gif) | **Workshop 1.2 Lexical** **Dispersion** **Plot** **over Context using Sense and Sensibility**Use dispersion_plot to plot *Lexical Dispersion Plot* keywords: *good, happy, strong, bad, sad,* and *weak* from *Sense and Sensibility*. 1\. Study any lexical pattern between positive and negative keywords. 2\. Check these patterns against *Moby Dick* to see if this pattern occurs and explain. 3\. Choose two other sentiment keywords to see if this pattern remains valid. |

| In[27] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figar_HTML.gif) | text2.dispersion_plot(["good", "happy", "strong", "bad", "sad", "weak"]) |
| Out[27] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figas_HTML.gif) |

### 10.8.3 Lexical Dispersion Plot Over Time Using Inaugural Address Corpus

Lexical usage is to analyze word pattern changes in written English over time. The Inaugural Address Corpus addressed by US presidents of past 220 years is a text document in NLTK book library to study lexical dispersion plot patterns changes on keywords *war, peace, freedom,* and *united* for this workshop.

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figat_HTML.gif) | **Workshop 1.3 Lexical** **Dispersion** **Plot** **over Time using Inaugural Address** **Corpus** 1\. Use dispersion_plot to invoke Lexical Dispersion Plot for *Inaugural Address* *Corpus*. 2\. Study and explain lexical pattern changes for keywords *America*, *citizens*, *democracy*, *freedom*, *war*, *peace*, *equal*, *united*. 3\. Choose any two meaningful keywords and check for lexical pattern changes. |

| In[28] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figau_HTML.gif) | text4.dispersion_plot(["America" ,"citizens" ,"democracy", "freedom", "war", "peace", "equal", "united"]) |
| Out[28] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figav_HTML.gif) |

## 10.9 Tokenization in NLP with NLTK

### 10.9.1 What Is Tokenization in NLP?

A *token* can be words, part of a word, characters, numbers, punctuations, or symbols. It is a principal constituent and complex NLP task due to every language has own grammatical constructions to generate grammatic and syntactic rules.

Tokenization is an NLP process of dividing sentences/utterances from a text, document, or speeches into chunks called *tokens*. By using tokenization, a vocabulary from a document or corpus can be formed. Tokenization for sentence/utterances *Jane lent $100 to Peter early this morning* is shown in Fig. [10.5](#533412_1_En_10_Chapter.xhtml_Fig5).![](images/533412_1_En_10_Chapter/533412_1_En_10_Fig5_HTML.png)

Fig. 10.5

Tokenization example of a sample utterance “*Jane lent $100 to Peter early this morning*”

NLTK provides flexibility to tokenize any string of text using *tokenize()* function as shown below:

| In[29] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figaw_HTML.gif) | *# Create utterance 3 (utt3) and performs tokenization*utt3 = 'Jane lent $100 to Peter early this morning.'wtokens = nltk.word_tokenize(utt3)wtokens |
| Out[29] | ['Jane', 'lent', '$', '100', 'to', 'Peter', 'early', 'this', 'morning', '.'] |

### 10.9.2 Different Between Tokenize() vs Split()

Python provides *split()* function to split a sentence of text into words as recalled in Sect. [10.1](#533412_1_En_10_Chapter.xhtml_Sec1) Let us see how it works with Tokenize() function.

| In[30] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figax_HTML.gif) | *# Use split() to perform word tokenization*words = utt3.split()words |
| Out[30] | ['Jane', 'lent', '$100', 'to', 'Peter', 'early', 'this', 'morning.'] |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figay_HTML.gif) | Why are they different?How is it important in 1\. NLP? 2\. Meanings? |
| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figaz_HTML.gif) | **Workshop 1.4** **Tokenization** **on The Adventures of** **Sherlock Holmes** **with** **NLTK** 1\. Read Adventures_Holmes.txt text file. 2\. Save contents into a string object "holmes_doc". 3\. Use split() to cut it into list object "holmes". 4\. Count total number of words in the document. 5\. Tokenize document using NLTK tokenize() function. 6\. Count total number of tokens. 7\. Compare the two figures.(The file open part is provided to start with.) |
| In[31] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figba_HTML.gif) | *# Workshop 10.4 Solution***with** open('Adventures_Holmes.txt', encoding='utf-8') **as** f_lit:dholmes = f_lit.read()# Count number of words in the literature |
| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbb_HTML.gif) | NLTK provides a simple way to count total number of tokens in a Text Document using len() in NLTK package.Try len(tholmes) will notice: |

| In[32] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbc_HTML.gif) | len(tholmes) |
| Out[32] | 128366 |

### 10.9.3 Count Distinct Tokens

Text analysis is to study distinct words, or vocabulary occurred in a text document.

When text document is tokenized as token objects, Python can group them easily into a set of distinct object using Set() method.

Set() in Python is to extract distinct objects of any types from a list of objects with repeated instances.

Try the following using *The Adventures of* *Sherlock Holmes* will notice:

| In[33] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbd_HTML.gif) | tholmes**?** |

| In[34] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbe_HTML.gif) | set(tholmes) |
| Out[34] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbf_HTML.gif) |

| In[35] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbg_HTML.gif) | len(set(tholmes)) |
| Out[35] | 10048 |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbh_HTML.gif) | This example showed that *The Adventures of* *Sherlock Holmes* contains 128,366 tokens, i.e. words and punctuations, and 10,048 distinct tokens, or types. Try other literatures and see vocabulary can be learnt from these great literatures. |

The following example shows how to sort distinct tokens using sorted() function.

| In[36] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbi_HTML.gif) | sorted(set(tholmes) |
| Out[36] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbj_HTML.gif) |

Since books are tokenized in NLTK as a list book object, contents can be accessed by using list indexing method as below:

| In[37] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbk_HTML.gif) | # Access the First 20 tokenstholmes[1:20] |
| Out[37] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbl_HTML.gif) |

| In[38] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbm_HTML.gif) | # Access the MIDDLE contenttholmes[100:150] |
| Out[38] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbn_HTML.gif) |

| In[39] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbo_HTML.gif) | # Access from the ENDtholmes[-20:] |
| Out[39] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbp_HTML.gif) |

### 10.9.4 Lexical Diversity

#### 10.9.4.1 Token Usage Frequency (Lexical Diversity)

Token usage frequency, also called *Lexical Diversity* is to divide the total number of tokens by total number of token types as shown:

| In[40] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbq_HTML.gif) | len(text1)/len(set(text1)) |
| Out[40] | 13.502044830977896 |

| In[41] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbr_HTML.gif) | len(text2)/len(set(text2)) |
| Out[41] | 20.719449729255086 |

| In[42] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbs_HTML.gif) | len(text3)/len(set(text3)) |
| Out[42] | 16.050197203298673 |

| In[43] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbt_HTML.gif) | len(text4)/len(set(text4)) |
| Out[43] | 15.251970074812968 |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbu_HTML.gif) | Python codes above analyze token usage frequency of four literatures: *Moby Dick, Sense and Sensibility, Book of Genesis, and Inaugural Address* *Corpus**.* It has usage frequency range from 13.5 to 20.7\. What are the implications? |

#### 10.9.4.2 Word Usage Frequency

There are many commonly used words in English. The following example shows the pattern of word usage frequency for *the* from above literatures.

| In[44] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbv_HTML.gif) | text1.count('the') |
| Out[44] | 13721 |

| In[45] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbw_HTML.gif) | text1.count('the')/len(text1)*100 |
| Out[45] | 5.260736372733581 |

| In[46] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbx_HTML.gif) | text2.count('the')/len(text2)*100 |
| Out[46] | 2.7271571452788606 |

| In[47] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figby_HTML.gif) | text3.count('the')/len(text3)*100 |
| Out[47] | 5.386024483960325 |

| In[48] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figbz_HTML.gif) | text4.count('the')/len(text4)*100 |
| Out[48] | 6.2491416014283745 |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figca_HTML.gif) |  1\. Are there any patterns found from these literatures? 2\. Use other words *of*, *a*, *I* to study if there exists other pattern(s). |

## 10.10 Basic Statistical Tools in NLTK

### 10.10.1 Frequency Distribution: FreqDist()

Text analysis is a NTLK tool that can tokenize a string or a book of text document.

Frequency Distribution—*FreqDist()* is an initial built-in method in NLTK to analyze frequency distribution of every token type in a text document.

*Inaugural Address* *Corpus* is used as an example to show how it works.

| In[49] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcb_HTML.gif) | text4 |
| Out[49] | <Text: Inaugural Address Corpus> |

| In[50] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcc_HTML.gif) | FreqDist? |

| In[51] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcd_HTML.gif) | fd4 = FreqDist(text4) |

| In[52] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figce_HTML.gif) | fd4 |
| Out[52] | FreqDist({'the': 9555, ',': 7275, 'of': 7169, 'and': 5226, '.': 5011, 'to': 4477, 'in': 2604, 'a': 2229, 'our': 2062, 'that': 1769, ...}) |

#### 10.10.1.1 FreqDist() as Dictionary Object

It is noted that *FreqDist()* will return *key-value* pairs from *Dictionary* object to reflect the *Key* that store *Token Type* name and the *Value* which are corresponding frequency of occurrence in a text. Since *FreqDist()* returns a *Dictionary* object, *keys()* can be used to return the list of all *Token Types* as shown below.

| In[53] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcf_HTML.gif) | token4 = fd4.keys()token4 |
| Out[53] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcg_HTML.gif) |

#### 10.10.1.2 Access FreqDist of Any Token Type

Use list item access method to obtain frequency distribution of any token types. FD value of token type for *the* is shown below.

| In[54] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figch_HTML.gif) | fd4['the'] |
| Out[54] | 9555 |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figci_HTML.gif) |  1\. What are five common word types (token types without punctuations) in any text document? 2\. Use FreqDist() to verify. |

#### 10.10.1.3 Frequency Distribution Plot from NLTK

NLTK is a useful tool to study the top frequency distribution token types for any document using plot() function with FreqDist() method. FreqDist.plot() can also plot the top XX frequently used token types in a text document.

1.  1.

    Use fd3 to study *FreqDist.plot()* documentation using *fd3.plot().*

2.  2.

    Plot top 30 frequently used token types from the *Book of Genesis* (Non-Cumulative mode).

3.  3.

    Do the same plot with *Cumulative* mode.

| In[55] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcj_HTML.gif) | fd4.plot**?** |

| In[56] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figck_HTML.gif) | fd4.plot (30,cumulative=False) |
| Out[56] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcl_HTML.gif) |

| In[57] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcm_HTML.gif) | fd4.plot (30,cumulative=True) |
| Out[57] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcn_HTML.gif) |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figco_HTML.gif) | **Workshop 1.5 Frequency Distribution Analysis on Classics Literatures** 1\. What are top 5 frequently used word types in the *Book of Genesis* (ignore punctuations)? 2\. Will it be the same with other great literatures? 3\. Verify against (*1) Moby Dick, (2) Sense and Sensibility, and (3) Inaugural Address* *Corpus* to see if they have the same patterns. Why or why not? 4\. Why the study of common word types is also important in cryptography? |

### 10.10.2 Rare Words: Hapax

Hapaxes are words that occur only once in a body of work whether it is a publication or an entire language.

Ancient texts are full of hapaxes. For instance, in Shakespeare's *Love's Labour's Lost* contains hapax *honorificabilitudinitatibus* which means able to achieve honors.

NLTK provides method hapaxes() under FreqDist object to list out all word types that occurred once in text document.

Try FreqDist() with *The Adventures of* *Sherlock Holmes* and see how useful it is.

| In[58] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcp_HTML.gif) | tholmes |
| Out[58] | <Text: The Adventures of Sherlock Holmes by Arthur Conan...> |

| In[59] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcq_HTML.gif) | fd = FreqDist(tholmes) |

| In[60] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcr_HTML.gif) | hap = fd.hapaxes()hap[1:50] |
| Out[60] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcs_HTML.gif) |

| ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figct_HTML.gif) | **Workshop 1.6 Learn Vocabulary using** **Hapaxes**Hapaxes are useful for us to learn vocabulary contain more than 12 characters. The following example uses hapaxes() with Python in-line function to implement [w for w in hap1 if len(w) > 12]: 1\. Create the Python script and extract vocabulary contain more than 12 characters from *Moby Dick*. 2\. Select five meaningful vocabularies with their meanings. 3\. Check with *The Adventures of* *Sherlock Holmes* to learn another five vocabularies.(Python script to generate vocabulary with over 12 characters are given.) |

| In[61] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcu_HTML.gif) | *# Workshop 10.6 Solutions*voc12 = [w **for** w **in** hap **if** len(w) > 12]voc12 |
| Out[61] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcv_HTML.gif) |

### 10.10.3 Collocations

#### 10.10.3.1 What Are Collocations?

A *collocation* is a work grouping for a set of words usually appeared together to convey semantic meanings. The word *collocation* is originated from Latin word meaning place together and was first introduced by Prof. John R Firth (1890–1960) with his famous quote “You shall know a word by the company it keeps.”

There are many cases in English where strong collocations are word pairings always appear together such as *make* and *do,* e.g. You make a cup of coffee, but you do your work.

Collocations are frequently used in business settings when nouns are combined with verbs or adjectives, e.g. set up an appointment, conduct a meeting, set the price etc.

#### 10.10.3.2 Collocations in NLTK

NLTK also provides a build-in method to handle collocations using NLTK method—*collocations().*

The following example is to generate collocations lists from *Moby Dick, Sense and Sensibility*, *Book of Genesis,* and *Inaugural Address* *Corpus*.

Let us look at some extracted collocation terms:

| In[62] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcw_HTML.gif) | text1.collocations() |
| Out[62] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcx_HTML.gif) |

| In[63] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcy_HTML.gif) | text2.collocations() |
| Out[63] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figcz_HTML.gif) |

| In[64] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figda_HTML.gif) | text3.collocations() |
| Out[64] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figdb_HTML.gif) |

| In[65] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figdc_HTML.gif) | text4.collocations() |
| Out[65] | ![](images/533412_1_En_10_Chapter/533412_1_En_10_Figdd_HTML.gif) |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_11](https://doi.org/10.1007/978-981-99-1999-4_11)

# 11. Workshop#2 N-grams in NLTK and Tokenization in SpaCy (Hour 3–4)

Raymond S. T. Lee^([1](#533412_1_En_11_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 11.1 Introduction

Workshop 2 consists of two parts:

Part 1 will introduce N-gram language model using NLTK in Python and N-grams class to generate N-gram statistics on any sentence, text objects, whole document, literature to provide a foundation technique for text analysis, parsing and semantic analysis in subsequent workshops.

Part 2 will introduce spaCy, the second important NLP Python implementation tools not only for teaching and learning (like NLTK) but also widely used for NLP applications including text summarization, information extraction, and Q&A chatbot. It is a critical mass to integrate with Transformer Technology in subsequent workshops.

## 11.2 What Is N-Gram?

N-gram is an algorithm based on statistical language model (Bird et al. [2009](#533412_1_En_11_Chapter.xhtml_CR4); Perkins [2014](#533412_1_En_11_Chapter.xhtml_CR11); Arumugam and Shanmugamani [2018](#533412_1_En_11_Chapter.xhtml_CR3)), its basic idea is that contents such as phonemes, syllables, letters, words, or base pairs in texts are operated by a sliding window of size N to form a byte fragments sequence of length N (Sidorov [2019](#533412_1_En_11_Chapter.xhtml_CR13)).

N can be 1, 2, or other positive integer, although usually large N is not considered because they rarely occur.

Each byte fragment is called a gram, and the frequency of all grams is counted and filtered according to a pre-set threshold to form a list of key grams, which is the text’s vector feature space, and each kind of gram in the list is a feature vector dimension.

## 11.3 Applications of N-Grams in NLP

N-gram models are widely used (Albrecht et al. [2020](#533412_1_En_11_Chapter.xhtml_CR1); Arumugam and Shanmugamani [2018](#533412_1_En_11_Chapter.xhtml_CR3); Hardeniya et al. [2016](#533412_1_En_11_Chapter.xhtml_CR7); Kedia and Rasu [2020](#533412_1_En_11_Chapter.xhtml_CR9)) in:

*   Speech recognition where phonemes and sequences of phonemes are modeled using a N-gram distribution.

*   Parsing on words are modeled so that each N-gram is composed of N words. For language identification, sequences of characters/graphemes (e.g. letters of the alphabet) are modeled for different languages.

*   Auto sentences completion

*   Auto spell-check

*   Semantic analysis

## 11.4 Generation of N-Grams in NLTK

NLTK (NLTK [2022](#533412_1_En_11_Chapter.xhtml_CR10); Bird et al. [2009](#533412_1_En_11_Chapter.xhtml_CR4); Perkins [2014](#533412_1_En_11_Chapter.xhtml_CR11)) offers useful tools in NLP processing.

*Ngrams()* function in NLTK facilitates N-gram operation.

Python code uses N-grams in NLTK to generate N-grams for any text string. Try it and study how it works.

The following example is the first sentence of *A Scandal in Bohemia* from *The Adventures of* *Sherlock Holmes* (Doyle [2019](#533412_1_En_11_Chapter.xhtml_CR5)): *To Sherlock Holmes she is always “The Woman.” I have seldom heard him mention her under any other name,* demonstrating how N-gram generator works in NLTK.

| In[1] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figa_HTML.gif) | **import** nltk**from** nltk **import** ngramssentence = input( "Enter the sentence: " )n = int(input( "Enter the value of n: " ))n_grams = ngrams(sentence.split(), n)**for** grams **in** n_grams:print(grams) |
| Out[1] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figb_HTML.gif) |

Here are the Bigrams. Let us try Trigrams N=3.

| In[2] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figc_HTML.gif) | **import** nltk**from** nltk **import** ngramssentence = input( "Enter the sentence: " )n = int(input( "Enter the value of n: " ))n_grams = ngrams(sentence.split(), n)**for** grams **in** n_grams:print(grams) |
| Out[2] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figd_HTML.gif) |

How about Quadrigram N=4? Let us use the same sentence.

| In[3] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Fige_HTML.gif) | **import** nltk**from** nltk **import** ngramssentence = input( "Enter the sentence: " )n = int(input( "Enter the value of n: " ))n_grams = ngrams(sentence.split(), n)**for** grams **in** n_grams:print(grams) |
| Out[3] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figf_HTML.gif) |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figg_HTML.gif) | NLTK offers an easy solution to generate N-gram of any N-number which are useful in N-gram probability calculations and text analysis |
| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figh_HTML.gif) | **Workshop 2.1 N-Grams on The Adventures of** **Sherlock Holmes** 1\. Read Adventures_Holmes.txt text file. 2\. Save contents into a string object "holmes_doc". 3\. Extract favorite paragraph from "holmes_doc" into "holmes_para". 4\. Use above Python code to generate N-grams for N=3, N=4, and N=5. |

## 11.5 Generation of N-Grams Statistics

Once N-grams are generated, the next step is to calculate term frequency (TF) of each N-grams from a document to list out top items.

NLTK-based Python codes extend previous example to create N-grams statistics to list out top 10 N-grams.

Let us try first two sentences of *A Scandal in Bohemia* from *The Adventures of* *Sherlock Holmes*.

| In[4] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figi_HTML.gif) | sentence |
| Out[4] | 'To Sherlock Holmes she is always "The Woman". I have seldom heard him mention her under any other name.' |

Import RE package to do some simple text preprocessing:

| In[5] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figj_HTML.gif) | **import** re, string*# get rid of all the XML markup*sentence = re.sub ('<.*>' , ' ', sentence)*# get rid of punctuation (except periods!)*punctuationNoPeriod = "[" + re.sub("\.","",string.punctuation) + "]"sentence = re.sub(punctuationNoPeriod, "", sentence)*# first get individual words*tokenized = sentence.split()*# and get a list of all the bi-grams*Bigrams = ngrams(tokenized, 2) |

Review N-grams to see how they work:

| In[6] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figk_HTML.gif) | ngrams**?** |

To generate N-gram statistics, first import "collections" class and invoke Counter() method over Bigrams to perform N-gram statistics analysis.

| In[7] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figl_HTML.gif) | **import** collections*# get the frequency of each bigram in our corpus*BigramFreq = collections.Counter(Bigrams)*# what are the ten most popular ngrams in this corpus?*BigramFreq.most_common(10) |
| Out[7] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figm_HTML.gif) |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Fign_HTML.gif) | It is noted that top 10 bigram frequency are all with count 1.This is because the sample sentence is short and does not contain any bigram(s) with a frequent bigram statistic. To sort out this problem, let us try a longer text. The following example uses the whole first paragraph of *A Scandal in Bohemia* from *The Adventures of* *Sherlock Holmes* and see whether it has a preferable result. |

The first paragraph looks like this:

| In[8] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figo_HTML.gif) | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figp_HTML.gif) |

Let us review this first paragraph:

| In[9] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figq_HTML.gif) | first_para |

Use Python script to remove punctuation marks and tokenize the first_para object:

| In[10] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figr_HTML.gif) | **import** re, string*# get rid of all the XML markup*first_para = re.sub ('<.*>' , ' ', first_para)*# get rid of punctuation (except periods!)*punctuationNoPeriod = "[" + re.sub("\.","",string.punctuation) + "]"first_para = re.sub(punctuationNoPeriod, "", first_para)*# first get individual words*tokenized = first_para.split()*# and get a list of all the bi-grams*Bigrams = ngrams(tokenized, 2) |

Use Counter() method of Collections class to calculate Bigram statistics of first_para:

| In[11] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figs_HTML.gif) | **import** collections*# get the frequency of each bigram in our corpus*BigramFreq = collections.Counter(Bigrams)*# what are the ten most popular ngrams in this corpus?*BigramFreq.most_common(10) |
| Out[11] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figt_HTML.gif) |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figu_HTML.gif) | The results are satisfactory. It is noted that bigram *in a* has the most occurrence frequency, i.e. three times while four other bigrams: *Irene Adler*, *and that*, *for the*, *his own* have occurred twice each within the paragraph. Bigram *in a*, *and that* and *for the* are frequently used English phrases which occurred in almost every text document. How about *To Sherlock* and *Irene Adler*? There are two N-gram types frequently used in N-gram Language Model studied in Chap. [2](#533412_1_En_2_Chapter.xhtml). One is the frequently used N-gram phrase in English like *in a*, *and that* and *for that* in our case. These bigrams are common phrases in other documents and literature writings. Another is domain-specific N-grams. These types are only frequently used in specific domain, documents, and genre of literatures. Hence, *To Sherlock* and *Irene Adler* are frequently used related to this story only and not in other situations. |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figv_HTML.gif) | **Workshop 2.2 N-grams Statistics on The Adventures of** **Sherlock Holmes** 1\. Read Adventures_Holmes.txt text file. 2\. Save contents into a string object "holmes_doc". 3\. Generate a more representative N-gram statistic using the whole holmes_doc. 4\. Generate top 10 N-grams summary for N=3, N=4, and N=5. 5\. Review results and comments on pattern(s) found. |

Bigram analysis is required to examine which bigrams are commonly used not only on single paragraph but also for the whole document or literature. Remember in Workshop 1 NLTK has a built-in list of tokenized sample literatures in nltk.book. Let us refer them first by using the nltk.book import statement.

| In[12] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figw_HTML.gif) | *# Let's load some sample books from the nltk databank***import** nltk**from** nltk.book **import *** |
| Out[12] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figx_HTML.gif) |

Check with text1 to see what they are:

| In[13] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figy_HTML.gif) | text1 |
| Out[13] | <Text: Moby Dick by Herman Melville 1851> |

or download using nltk.corpus.gutenberg.words() from Project Gutenberg of copyright clearance classic literature (Gutenberg [2022](#533412_1_En_11_Chapter.xhtml_CR6)). Let us use this method to download *Moby Dick* (Melville [2006](#533412_1_En_11_Chapter.xhtml_CR8)).

| In[14] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figz_HTML.gif) | **import** nltk.corpus**from** nltk.text **import** Textmoby = Text(nltk.corpus.gutenberg.words( 'melville-moby_dick.txt' )) |

| In[15] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figaa_HTML.gif) | moby |
| Out[15] | <Text: Moby Dick by Herman Melville 1851> |

Review the first 50 elements of *Moby Dick* text object to see whether they are tokenized.

| In[16] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figab_HTML.gif) | moby [1:50] |
| Out[16] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figac_HTML.gif) |

Use *Collections* class and *ngrams()* method for Bigram statistics to identify top 20 most frequently bigrams occurred for the entire *Moby Dick* literature.

| In[17] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figad_HTML.gif) | **import** collections*# and get a list of all the bi-grams*Bigrams = ngrams(moby, 2)*# get the frequency of each bigram in our corpus*BigramFreq = collections.Counter(Bigrams)*# what are the 20 most popular ngrams in this corpus?*BigramFreq.most_common(20) |
| Out[17] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figae_HTML.gif) |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figaf_HTML.gif) | **Workshop 2.3 N-grams Statistics with removal of unnecessary punctuations**The results are average and unsatisfactory. It is noted that *and*, *of the*, *s* and *in the* are top 4 bigrams occurred in the entire Moby Dick literature. It is average since these bigrams are common English usage but original bigram statistics in simple sentences required to remove all punctuations by: 1\. List out all punctuations required to remove. 2\. Revise above Python script to remove these punctuation symbol from the token list. 3\. Generate a top 20 Bigram summary for *Moby Dick* without punctuations. 4\. Use sample method to generate (cleaned) Bigram statistics from *Moby Dick, Adventures of* *Sherlock Holmes**, Sense and Sensibility, Book of Genesis, Inaugural Address Corpus, and Wall Street Journal*. 5\. Verify results and comments of any pattern(s) found. 6\. Try the same analysis for Trigram (N=3) and Quadrigram (N=4) to find any pattern(s). |

## 11.6 spaCy in NLP

### 11.6.1 What Is spaCy?

SpaCy ([2022](#533412_1_En_11_Chapter.xhtml_CR12)) is a free, open-source library for advanced NLP written in Python and Cython programming languages.

The library is published under MIT license developed by Dr. Matthew Honnibal and Dr. Ines Montani, founders of software company Explosion.

SpaCy is designed specifically for production use and build NLP applications to process large volumes of text (Altinok [2021](#533412_1_En_11_Chapter.xhtml_CR2); Srinivasa-Desikan [2018](#533412_1_En_11_Chapter.xhtml_CR14); Vasiliev [2020](#533412_1_En_11_Chapter.xhtml_CR15)) different from NLTK focused on teaching and learning perspective.

It also provides workflow pipelines for machine learning and deep learning tools that can integrate with common platforms such as PyTorch, MXNet, and TensorFlow with its machine learning library called *Thinc*. spaCy provides recurrent neural models such as convolution neural networks (CNN) by adopting Thinc for NLP implementation such as Dependency Parsing (DP), NER (Named Entity Recognition), POS Tagging, and Text Classification and other advanced NLP applications such as Natural Language Understanding (NLU) systems, Information Retrieval (IR), Information Extraction (IE) systems, and Question-and-Answer Chatbot systems.

A spaCy system architecture is shown in Fig. [11.1](#533412_1_En_11_Chapter.xhtml_Fig1), its major features support:

*   NLP-based statistical models for over 19 commonly used languages,

*   tokenization tools implementation for over 60 international languages,

*   NLP pipeline components include NER, POS Tagging, DP, Text Classification, and Chatbot implementation,

*   integration with common Python platforms such as TensorFlow, PyTorch and other high-level frameworks,

*   integration with the latest Transformer and BERT technologies,

*   user-friendly modular system packaging, evaluation, and deployment tools.

![](images/533412_1_En_11_Chapter/533412_1_En_11_Fig1_HTML.png)

Fig. 11.1

System architecture of spaCy

## 11.7 How to Install spaCy?

SpaCy can be installed in MacOS/OSX, MS Windows, and Linux platforms (SpaCy [2022](#533412_1_En_11_Chapter.xhtml_CR12)) as per other Python-based development tools like NLTK.

spaCy.io provides a one-stop-process for users to select own spaCy (1) language(s) as trained pipelines, (2) optimal target in system efficiency vs accuracy for NLP applications development based on a large dataset and lexical database, and (3) download appropriate APIs and modules to maximize efficiency under CPU and GPU hardware configuration. Figure [11.2](#533412_1_En_11_Chapter.xhtml_Fig2) shows a Windows-based PIP download environment using CUDA 11.3 GPU in English as trained pipelines and target for speed efficiency over accuracy.![](images/533412_1_En_11_Chapter/533412_1_En_11_Fig2_HTML.png)

Fig. 11.2

Screenshot of spaCy configuration selection

## 11.8 Tokenization using spaCy

Tokenization is an operation in NLP. spaCy provides an easy-to-use scheme to tokenize any text document into sentences like NLTK and further tokenize sentences into words.

This section uses *Adventures_Holmes.txt* as example to demonstrate tokenization in spaCy.

### 11.8.1 Step 1: Import spaCy Module

| In[18] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figag_HTML.gif) | **import** spacy |

### 11.8.2 Step 2: Load spaCy Module "en_core_web_sm".

Use en_core_web_md-3.2.0 package for English pipeline optimized for CPU in the current platform with components including: tok2vec, tagger, parser, senter, ner, attribute_ruler, lemmatizer.

| In[19] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figah_HTML.gif) | nlp = spacy.load( "en_core_web_sm" ) |

### 11.8.3 Step 3: Open and Read Text File "Adventures_Holmes.txt" Into file_handler "fholmes"

Note: Since text file already exists, skip try-except module to save programming steps.

| In[20] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figai_HTML.gif) | fholmes = open( "Adventures_Holmes.txt", "r", encoding="utf-8") |

### 11.8.4 Step 4: Read Adventures of Sherlock Holmes

Use read() method to read whole text document as a complex string object "holmes".

| In[21] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figaj_HTML.gif) | holmes = fholmes.read()holmes |
| Out[21] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figak_HTML.gif) |

### 11.8.5 Step 5: Replace All Newline Symbols

Replace all newline characters "\n" into space characters.

| In[22] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figal_HTML.gif) | holmes = holmes.replace( "\n", " " ) |

### 11.8.6 Step 6: Simple Counting

Review total number of characters in *The Adventures of* *Sherlock Holmes* and examine the result document.

| In[23] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figam_HTML.gif) | len (holmes) |
| Out[23] | 580632 |

| In[24] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figan_HTML.gif) | holmes |
| Out[24] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figao_HTML.gif) |

### 11.8.7 Step 7: Invoke nlp() Method in spaCy

SpaCy nlp() method is an important Text Processing Pipeline to initialize nlp object (English in our case) for NLP processing such as tokenization. It will convert any text string object into a nlp object.

Study nlp() docstring to see how it works.

| In[25] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figap_HTML.gif) | nlp**?** |

| In[26] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figaq_HTML.gif) | holmes_doc = nlp(holmes) |

| In[27] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figar_HTML.gif) | holmes_doc |
| Out[27] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figas_HTML.gif) |

### 11.8.8 Step 8: Convert Text Document Into Sentence Object

SpaCy is practical for text document tokenization to convert text document object into (1) sentence objects and (2) tokens.

This example uses *for-in* statement to convert the whole Sherlock Holmes document into holmes_sentences.

| In[28] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figat_HTML.gif) | holmes_sentences = [sentence.text **for** sentence **in** holmes_doc.sents]holmes_sentences |
| Out[28] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figau_HTML.gif) |

Examine the structure of spaCy sentences and see what can be found.

| In[29] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figav_HTML.gif) | holmes_sentences? |

Study the numbers of sentences contained in *The Adventures of* *Sherlock Holmes*.

| In[30] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figaw_HTML.gif) | len (holmes_sentences) |
| Out[30] | 6830 |

List out sentence numbers 50th to 59th to review.

| In[31] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figax_HTML.gif) | holmes_sentences[50:60] |
| Out[31] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figay_HTML.gif) |

### 11.8.9 Step 9: Directly Tokenize Text Document

Tokenize text document into word tokens by using “token” object in spaCy instead of text document object extraction into sentence list object. Study how it operates.

| In[32] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figaz_HTML.gif) | holmes_words = [token.text **for** token **in** holmes_doc]holmes_words [130:180] |
| Out[32] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figba_HTML.gif) |

| In[33] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbb_HTML.gif) | holmes_words**?** |

| In[34] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbc_HTML.gif) | len (holmes_words) |
| Out[34] | 133749 |

| In[35] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbd_HTML.gif) | nltk_homles_tokens = nltk.word_tokenize(holmes) |

| In[36] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbe_HTML.gif) | nltk_homles_tokens [104:153] |
| Out[36] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbf_HTML.gif) |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbg_HTML.gif) | According to extracted tokens, they seem to be identical. 1\. Are they 100% identical? 2\. What is/are the difference(s)? 3\. Which one is better? |

| ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbh_HTML.gif) | **Workshop 2.4 SpaCy or** **NLTK****: Which one is Faster?**In many applications, especially in AI and NLP application, *speed* (i.e. efficiency) is one of the most important consideration because: 1\. Many AI and NLP applications involve a huge data/database/databank for system training with huge population size, e.g. Lexical database of English and Chinese. So, whether an NLP engine/application is fast enough in every NLP operation such as tokenization, tagging and POS tagging, and parsing is an important factor. 2\. In many AI-based related NLP application such as Deep Learning for real-time Information Extraction, it involves tedious network training and learning process, how efficient of every NLP operation is a critical process to decide whether NLP application can be used in real-world scenario.This workshop studies how efficient NLTK vs spaCy in terms of text document Tokenization.To achieve this, integrate Python codes of NTLK/spaCy document tokenization with Timer object - time. 1\. Implement tokenization codes in NTLK and spaCy to time tokenization time by using time object, the following codes can be used as reference. 2\. Examine time taken for Tokenization process of "Adventures_Holmes.txt" using NTLK vs spaCy methods. 3\. Which one is faster? or are they similar? Why? 4\. How about Document->Text efficiency? Compare NTLK vs spaCy on Doc->Text efficiency.Hint: Like spaCy, NLTK can also implement Document->Text by two simple codes:nltk_tokenizer = nltk.data.load("tokenizers/punkt/english.pickle")nltk_sentences = tokenizer.tokenize(holmes) # holmes is the text document string object |

| In[37] | ![](images/533412_1_En_11_Chapter/533412_1_En_11_Figbi_HTML.gif) | *# Sample code for Efficiency Performance of the NLP Engine***import** nltk # or spacy**import** timestart = time.time()*#**# YOUR NTLK or* *spaCy* *Tokenization* *codes**#*print( "Time taken: %s s" % (time.time() - start)) |
| Out[37] | 0.0s |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_12](https://doi.org/10.1007/978-981-99-1999-4_12)

# 12. Workshop#3 POS Tagging Using NLTK (Hour 5–6)

Raymond S. T. Lee^([1](#533412_1_En_12_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 12.1 Introduction

In Chap. [3](#533412_1_En_3_Chapter.xhtml), we studied basic concepts and theories related to Part-of-Speech (POS) and various POS tagging techniques. This workshop will explore how to implement POS tagging by using NLTK starting from a simple recap on tokenization techniques and two fundamental processes in word-level progressing: stemming and stop-word removal, which will introduce two types of stemming techniques: Porter Stemmer and Snowball Stemmer that can be integrated with WordCloud commonly used in data visualization followed by the main theme of this workshop with the introduction of PENN Treebank Tagset and to create your own POS tagger.

## 12.2 A Revisit on Tokenization with NLTK

Text sentences are divided into subunits first and map into vectors in most NLP tasks. These vectors are fed into a model to encode where output is sent to a downstream task for results. NLTK (NLTK [2022](#533412_1_En_12_Chapter.xhtml_CR9)) provides methods to divide text into subunits as tokenizers. Twitter sample corpus is extracted from NLTK to perform tokenization (Hardeniya et al. [2016](#533412_1_En_12_Chapter.xhtml_CR7); Kedia and Rasu [2020](#533412_1_En_12_Chapter.xhtml_CR8); Perkins [2014](#533412_1_En_12_Chapter.xhtml_CR10)) in procedures below (Albrecht et al. [2020](#533412_1_En_12_Chapter.xhtml_CR1); Antic [2021](#533412_1_En_12_Chapter.xhtml_CR2); Bird et al. [2009](#533412_1_En_12_Chapter.xhtml_CR4)):

1.  1.

    Import NLTK package.

2.  2.

    Import Twitter sample data.

3.  3.

    List out fields.

4.  4.

    Get Twitter string list.

5.  5.

    List out first 15 Twitters.

6.  6.

    Tokenize twitter.

Let us start with the import of NLTK package and download Twitter samples provided by NLTK platform.

| In[1] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figa_HTML.gif) | *# Import* *NLTK***import** nltk*# Download twitter_samples**# nltk.download('twitter_samples')* |

Import twitter samples dataset as *twtr* and check file id using *fileids()* method:

| In[2] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figb_HTML.gif) | *# Import twitter samples from NTLK corpus (twtr)***from** nltk.corpus **import** twitter_samples **as** twtr |

| In[3] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figc_HTML.gif) | *# Display Field IDs*twtr.fileids() |
| Out[3] | ['negative_tweets.json','positive_tweets.json', 'tweets.20150430-23406.json'] |

Review first 5 Twitter messages:

| In[4] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figd_HTML.gif) | *# Assign sample twitters (stwtr)*stwtr = twtr.strings('tweets.20150430-223406.json') |

| In[5] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Fige_HTML.gif) | *# Display the first 5 sample twitters*stwtr[:5] |
| Out[5] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figf_HTML.gif) |

Import word_tokenize method from NLTK, name as *w_tok* to perform tokenization on fifth Twitter message:

| In[6] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figg_HTML.gif) | *# Import* *NLTK* *word tokenizer*from nltk.tokenize import word_tokenize as w_tok |

| In[7] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figh_HTML.gif) | *# tokenize stwtr[4]*w_tok(stwtr[4]) |
| Out[7] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figi_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figj_HTML.gif) | NLTK offers tokenization for punctuation and spaces *wordpunct_tokenize*. Let us use the fifth Twitter message to see how it works |

| In[8] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figk_HTML.gif) | **from** nltk.tokenize **import** wordpunct_tokenize **as** wp_tokwp_tok(stwtr[4]) |
| Out[8] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figl_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figm_HTML.gif) | It can also tokenize words between hyphens and other punctuations. Further, NLTK’s regular expression (RegEx) tokenizer can build custom tokenizers: |

| In[9] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Fign_HTML.gif) | *# Import the RegEx tokenizer*from nltk import regexp_tokenize as rx_tokrx_pattern1 = '\w+'rx_tok(stwtr[4],rx_pattern1) |
| Out[9] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figo_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figp_HTML.gif) | A simple regular expression filtered out words with alphanumeric characters only, but not punctuations in previous code. Another regular expression can detect and filter out both words containing alphanumeric characters and punctuation marks in the following code: |

| In[10] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figq_HTML.gif) | *# Create Rx pattern2 and perform the RX tokenize again*rx_pattern2 = '\w+&#124;[!,\-,]'rx_tok(stwtr[4],rx_pattern2) |
| Out[10] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figr_HTML.gif) |

## 12.3 Stemming Using NLTK

After tokenization has sentences divided into words, stemming is a procedure to unify words and extract the root, base form of each word, e.g. stemming of word *compute* is shown in Fig. [12.1](#533412_1_En_12_Chapter.xhtml_Fig1).![](images/533412_1_En_12_Chapter/533412_1_En_12_Fig1_HTML.png)

Fig. 12.1

Stemming of compute

### 12.3.1 What Is Stemming?

Stemming usually removes prefixes or suffixes such as *-er*, -*ion*, -*ization* from words to extract the base or root form of a word, e.g. computers, computation, and computerization. Although these words spell differently but shared identical concept related to compute, so compute is the stem of these words.

### 12.3.2 Why Stemming?

There is needless to extract every single word in a document but only concept or notion they represent such as information extraction and topic summarization in NLP applications. It can save computational capacity and preserve overall meaning of the passage. Stemming technique is to extract the overall meaning or words’ base form instead of distinct words.

Let us look at how to perform stemming on text data.

### 12.3.3 How to Perform Stemming?

NLTK provides practical solution to implement stemming without sophisticated programming. Let us try two commonly used methods: (1) Porter Stemmer and (2) Snowball Stemmer in NLP.

### 12.3.4 Porter Stemmer

*Porter Stemmer* is the earliest stemming technique used in 1980s. Its key procedure is to remove words common endings and parse into generic forms. This method is simple and used in many NLP applications effectively.

Import Porter Stemmer from NLTK library:

| In[11] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figs_HTML.gif) | *# Import PorterStemmer as p_stem***from** nltk.stem.porter **import** PorterStemmer **as** p_stem |

Try to stem words like *computer*.

| In[12] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figt_HTML.gif) | p_stem().stem("computer") |
| Out[12] | 'comput' |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figu_HTML.gif) | *PorterStemmer* simply removes suffix *-er* when processing *computer* to acquire *compute* which is incorrect. Hence this stemmer is basic |

Next, try to stem *dogs* to see what happens.

| In[13] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figv_HTML.gif) | p_stem().stem("dogs") |
| Out[13] | 'dog' |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figw_HTML.gif) | For the above code, *dogs* are converted from plural to singular, remove suffix *-s* and convert to *dog* |

Let us try more, say *traditional*.

| In[14] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figx_HTML.gif) | p_stem().stem("traditional") |
| Out[14] | 'tradit' |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figy_HTML.gif) | Stemmer may output an invalid word when dealing with special words, e.g. tradit is acquired if suffix *-ional* is removed. *tradit* is not a word in English, it is a root form. |

Let us work on words in plural form. There are 26 words extracted from a to z in plural form to perform PorterStemming:

| In[15] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figz_HTML.gif) | *# Define some plural words*w_plu = ['apes','bags','computers','dogs','egos','frescoes','generous','hats','igloos','jungles', 'kites','learners','mice','natives','openings','photos','queries','rats','scenes', 'trees','utensils','veins','wells','xylophones','yoyos','zens'] |

| In[16] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figaa_HTML.gif) | **from** nltk.stem.porter **import** PorterStemmer **as** p_stemw_sgl = [p_stem().stem(wplu) **for** wplu **in** w_plu]print(' '.join(w_sgl)) |
| Out[16] | ape bag comput dog ego fresco gener hat igloo jungl kite learner mice nativ open photo queri rat scene tree utensil vein well xylophon yoyo zen |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figab_HTML.gif) | Porter Stemming will remove suffixes *-s* or *-es* to extract root form, that may result in single form such as *apes*, *bags*, *dogs*, etc. But in some cases, it will generate non-English words such as *gener*, *jungl,* and *queri* |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figac_HTML.gif) | **Workshop 3.1 Try to stem a paragraph from The Adventures of Sherlock Holmes**1\. Read Adventures_Holmes.txt *text file from The Adventures of Sherlock Holmes* (Doyle [2019](#533412_1_En_12_Chapter.xhtml_CR5); Gutenberg [2022](#533412_1_En_12_Chapter.xhtml_CR6))2\. Save contents into a string object "holmes_doc"3\. Extract a paragraph and tokenize it4\. Use Porter Stemming and output a list of stemmed words. |

### 12.3.5 Snowball Stemmer

*Snowball Stemmer* provides improvement in stemming results as compared with Porter Stemmer and provides multi-language stemming solution. One can check languages using languages() method. Import from NLTK package to invoke Snowball Stemmer:

| In[17] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figad_HTML.gif) | *# Import* *Snowball Stemmer* *as s_stem***from** nltk.stem.snowball **import** SnowballStemmer **as** s_stem |

Review what languages Snowball stemmer can support:

| In[18] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figae_HTML.gif) | *# Display the s_stem language set*print(s_stem.languages) |
| Out[18] | ('arabic', 'danish', 'dutch', 'english', 'finnish', 'french', 'german', 'hungarian', 'italian', 'norwegian', 'porter', 'portuguese', 'romanian', 'russian', 'spanish', 'swedish') |

Snowball Stemmer provides a variety of solutions in commonly used languages from Arabic to Swedish.

| In[19] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figaf_HTML.gif) | *# Import* *Snowball Stemmer* *as s_stem and assign to English language***from** nltk.stem.snowball **import** SnowballStemmer **as** s_stems_stem_ENG = s_stem(language="english") |

Use same list of plural words (w_plu) to check how it works in Snowball Stemmer for comparison:

| In[20] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figag_HTML.gif) | *# Display the list of plural words*w_plu |
| Out[20] | ['apes', 'bags', 'computers', 'dogs', 'egos', 'frescoes', 'generous', 'hats','igloos', 'jungles', 'kites', 'learners', 'mice', 'natives', 'openings', 'photos','queries', 'rats', 'scenes', 'trees', 'utensils', 'veins', 'wells', 'xylophones','yoyos', 'zens'] |

| In[21] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figah_HTML.gif) | *# Apply* *Snowball Stemmer* *onto the plural words*sgls = [s_stem_ENG.stem(wplu) for wplu in w_plu]print(' '.join(sgls)) |
| Out[21] | ape bag comput dog ego fresco generous hat igloo jungl kite learner mice nativ open photo queri rat scene tree utensil vein well xylophon yoyo zen |

Try to compare with previous stemmer. What are the differences?

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figai_HTML.gif) | 1\. Snowball Stemmer achieved similar results as Porter Stemmer in most cases except in *generously* where Snowball Stemmer came up with a meaningful root form *generous* instead of *gener* in Porter Stemmer2\. Try some plural words to compare performance between Porter Stemmer vs Snowball Stemmer |

## 12.4 Stop-Words Removal with NLTK

### 12.4.1 What Are Stop-Words?

There are input words and utterances to filter out impractical stop-words in NLP preprocessing such as: *a*, *is*, *the*, *of*, etc.

NLTK already provides a built-in stop-words package for this function. Let us see how it works.

### 12.4.2 NLTK Stop-Words List

Import stopwords module and call stopwords.words() method to list out all stop-words in English.

| In[22] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figaj_HTML.gif) | *# Import* *NLTK* *stop-words as wstops*from nltk.corpus import stopwords as wstopsprint(wstops.words('english')) |
| Out[22] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figak_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figal_HTML.gif) | 1\. Stop-words corpus size is not large2\. All stop-words are commonly used in many documents. They effect storage and system efficiency in NLP applications if they are not removed3\. This stop-word corpus is incomplete and subjective. There may be words considered as stop-words not included in this databank |

Use *stopwords.fileids()* function to review how many languages library of stop-words NLTK contains.

| In[23] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figam_HTML.gif) | *# Import* *NLTK* *stop-words as wstops and display the FILE_IDs***from** nltk.corpus **import** stopwords **as** wstopsprint(wstops.fileids()) |
| Out[23] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figan_HTML.gif) |

### 12.4.3 Try Some Texts

The above list shows all stop-words. Let us use a simple utterance:

| In[24] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figao_HTML.gif) | *# Import* *NLTK* *stop-words as wstops***from** nltk.corpus **import** stopwords **as** wstopswstops_ENG = wstops.words('english')utterance = "Try to test for the stop word remove function to see how it works."utterance_clean =[w for w in utterance.split()if w not in wstops_ENG] |

Review results:

| In[25] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figap_HTML.gif) | # Display the cleaned utteranceutterance_clean |
| Out[25] | ['We', 'look', 'words', 'removed', 'text', 'following', 'code'] |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figaq_HTML.gif) | 1\. All commonly used stop-words such as *to*, *for*, *the*, *it,* are removed as shown in the example2\. It has little effect to overall meaning of the utterance3\. It requires same computational time and effort |

The following example uses *Hamlet* from *The Complete Works of Shakespeare* to demonstrate how stop-words are removed from text processing in NLP.

| In[26] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figar_HTML.gif) | *# Import the Gutenberg library from* *NLTK***from** nltk.corpus **import** gutenberg **as** gubhamlet = gub.words('shakespeare-hamlet.txt')hamlet_clean = [w **for** w **in** hamlet **if** w **not in** wstops_ENG] |

| In[27] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figas_HTML.gif) | len(hamlet_clean)*100.0/len(hamlet) |
| Out[27] | 69.26124197002142 |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figat_HTML.gif) | This classic literature contains deactivated words. Nevertheless, these stop-words are unmeaningful in many NLP tasks that may affect results, so most of them are removed during preprocessing |

### 12.4.4 Create Your Own Stop-Words

Stop-word corpus can extract a list of string that can add any stop-words with simple *append()* function, but it is advisable to create a new stop-word library object name to begin.

#### 12.4.4.1 Step 1: Create Own Stop-Word Library List

| In[28] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figau_HTML.gif) | My_sws = wstops.words('english') |

#### 12.4.4.2 Step 2: Check Object Type and Will See It Has a Simple List

| In[29] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figav_HTML.gif) | My_sws**?** |

#### 12.4.4.3 Step 3: Study Stop-Word List

| In[30] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figaw_HTML.gif) | My_sws |
| Out[30] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figax_HTML.gif) |

#### 12.4.4.4 Step 4: Add New Stop-Word "sampleSW" Using Append()

| In[31] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figay_HTML.gif) | My_sws.append(‘sampleSW’)My_sws[160:] |
| Out[31] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figaz_HTML.gif) |

Try this to see how it works.

| In[32] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figba_HTML.gif) | *# Import word_tokenize as w_tok***from** nltk.tokenize **import** word_tokenize **as** w_tok*# Create the sample utterance*utterance = "This is a sample utterance which consits of eg as stop word sampleSW."*# Tokenize the utterance*utt_toks = w_tok(utterance)*# Stop word removal*utt_nosw = [w **for** w **in** utt_toks **if no**t w **in** My_sws]*# Display utterance without My stopwords*print(utt_nosw) |
| Out[32] | ['This', 'sample', 'utterance', 'consits', 'eg', 'stop', 'word', '.'] |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbb_HTML.gif) | **Workshop 3.2 Stop-word Filtering on The Adventures of Sherlock Holmes**Use stop-word filtering technique for *The Adventures of Sherlock Holmes*:1\. Read Adventures_Holmes.txt text file2\. Save contents into a string object "holmes_doc"3\. Use stop-word technique just learnt to tokenize holmes_doc4\. Generate a list of word tokens with stop-words removed5\. Check any 3 possible stop-words to add into own stop-word list6\. Regenerate a new token list with additional stop-word removed |

## 12.5 Text Analysis with NLTK

When text data has been processed and tokenized, basic analysis are required to calculate words or tokens, their distribution and usage frequency in NLP tasks. This allows understanding of main contents and topics accuracy in the document. Import a sample webtext (Firefox.txt) from NLTK library.

| In[33] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbc_HTML.gif) | *# Import webtext as wbtxt***from** nltk.corpus **import** webtext **as** wbtxt*# Create sample webtext*wbtxt_s = wbtxt.sents('firefox.txt')wbtxt_w = wbtxt.words('firefox.txt')*# Display total nos of webtext sentences in firefox.txt*len(wbtxt_s) |
| Out[33] | 1138 |

Review the number of words as well.

| In[34] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbd_HTML.gif) | *# Display total nos of webtext words in firefox.txt*len(wbtxt_w) |
| Out[34] | 102,457 |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbe_HTML.gif) | FireFox.txt contains sample texts extracted from Firefox discussion forum to serve as useful dataset for basic text-level analysis in NLP |

It can also obtain vocabulary size by passing through a set as shown in the following code:

| In[35] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbf_HTML.gif) | *# Define vocabulary object (vocab)*vocab = set(wbtxt_w)*# Display the size of Vocab*len(vocab) |
| Out[35] | 8296 |

*nltk.FreqDist()* function is used to generate words frequency distribution occurred in the whole text as shown:

| In[36] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbg_HTML.gif) | *# Define Frequency Distribution object*fdist = nltk.FreqDist(wbtxt_w) |

| In[37] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbh_HTML.gif) | sorted(fdist, key=fdist.__getitem__,reverse=**True**)[0:30] |
| Out[37] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbi_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbj_HTML.gif) | The above code generates top 30 frequently used words and punctuations in the whole text. *in*, *to* and *the* are top 3 on the list like other literatures as Firefox.txt text is the collection of users’ discussion messages and contents about Firefox browser like conversations |

To exclude stop-words such as *the,* and *not*, use the following code to see f words frequency distribution longer than 3.

| In[38] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbk_HTML.gif) | *# Import Matplotlib pyplot object***import** matplotlib.pyplot **as** pypltpyplt.figure(figsize=(20, 8))lwords = dict([(k,v) **for** k,v **in** fdist.items() **if** len(k)>3])fdist = nltk.FreqDist(lwords)fdist.plot(50,cumulative=**False**) |
| Out[38] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbl_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbm_HTML.gif) | Exclude stop-words such as *the*, *and*, *is and* create a tuple dictionary to record words frequency. Visualize and transform them into a NLTK frequency distribution graph based on this dictionary as shown above |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbn_HTML.gif) | **Workshop 3.3** **Text Analysis** **on The Adventures of Sherlock Holmes**1\. Read Adventures_Holmes.txt text file2\. Save contents into a string object "holmes_doc"3\. Use stop-word technique from tokenize holmes_doc4\. Generate a word tokens list with stop-words removed5\. Use the technique learnt to plot first 30 frequently occurred words from this literature6\. Identify any special pattern related to word distribution. If no, try first 50 ranking words |

## 12.6 Integration with WordCloud

See Fig. [12.2](#533412_1_En_12_Chapter.xhtml_Fig2).![](images/533412_1_En_12_Chapter/533412_1_En_12_Fig2_HTML.png)

Fig. 12.2

A sample WordCloud

### 12.6.1 What Is WordCloud?

Wordcloud, also known as tag cloud, is a data visualization method commonly used in many web statistics and data analysis scenarios. It is a graphical representation of all words and keywords in sizes and colors. A word has the largest and bold in word cloud means it occurs frequently in the text (dataset).

To generate frequency distribution of all words occurred in a text document, the most natural way is to generate statistics in a WordCloud.

Python provides a built-in WordCloud package "WordCloud".

It can obtain an intuitive visualization of words used in the text from the frequency distribution.

Install wordcloud package first using the *pip install* command:

pip install wordcloud.

Once Wordcloud package is installed, import wordcloud package using import command and invoke the frequency generator with *generate_from frequencies() method*:

| In[39] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbo_HTML.gif) | *# Import* *WordCloud* *as wCloud***from** wordcloud **import** WordCloud **as** wCloud |

| In[40] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbp_HTML.gif) | wcld = wCloud().generate_from_frequencies(fdist) |

| In[41] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbq_HTML.gif) | **Import** matplotlib.pyplot **as** pypltpyplt.figure(figsize=(20, 8))pyplt.imshow(wcld, interpolation="bilinear")pyplt.axis("off")pyplt.show() |
| Out[41] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbr_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbs_HTML.gif) | **Workshop 3.4** **WordCloud** **for The Adventures of Sherlock Holmes**1\. Read Adventures_Holmes.txt text file2\. Save contents into a string object "holmes_doc"3\. Use stop-word technique from tokenize holmes_doc4\. Generate word tokens list with stop-words removed5\. Extract top 100 frequently words occurred from this literature6\. Generate Wordcloud for this literature |

## 12.7 POS Tagging with NLTK

The earlier part of this workshop had studied several NLP preprocessing tasks: tokenization, stemming, stop-word removal, word distribution in text corpus and data visualization using WordCloud. This section will explore POS tagging in NLTK.

### 12.7.1 What Is POS Tagging?

Part-of-Speech (POS) refers to words categorization process in a sentence/utterance into specific syntactic or grammatical functions.

There are 9 major POS in English: Nouns, Pronouns, Adjectives, Verbs, Prepositions, Adverbs, Determiners, interjection, and Conjunctions. POS tagging is to assign POS tags into each word token in the sentence/utterance.

NTLK supports commonly used tagset such as PENN Treebank (Treebank [2022](#533412_1_En_12_Chapter.xhtml_CR13)) and Brown corpus. It allows to create own tags used for specific NLP applications.

### 12.7.2 Universal POS Tagset

A tagset consists of 12 universal POS categories which is constructed to facilitate future requirements for unsupervised induction of syntactic structure. When is combined with original treebank data, this universal tagset and mapping produce a dataset consisting of common POS in 22 languages (Albrecht et al. [2020](#533412_1_En_12_Chapter.xhtml_CR1); Antic [2021](#533412_1_En_12_Chapter.xhtml_CR2); Bird et al. [2009](#533412_1_En_12_Chapter.xhtml_CR4)).

Figure [12.3](#533412_1_En_12_Chapter.xhtml_Fig3) shows a table of universal POS tagset in English.![](images/533412_1_En_12_Chapter/533412_1_En_12_Fig3_HTML.png)

Fig. 12.3

Table of Universal POS Tagset in English

### 12.7.3 PENN Treebank Tagset (English and Chinese)

English Penn Treebank Tagset is used with English corpora developed by Prof. Helmut Schmid in TC project at the Institute for Computational Linguistics of the University of Stuttgart (TreeBank [2022](#533412_1_En_12_Chapter.xhtml_CR13)). Figure [12.4](#533412_1_En_12_Chapter.xhtml_Fig4) shows an original 45 used Penn Treebank Tagset.![](images/533412_1_En_12_Chapter/533412_1_En_12_Fig4_HTML.png)

Fig. 12.4

Original 45 used Penn Treebank Tagset

A recent version of this English POS Tagset can be found at Sketchengine.eu (Sketchengine [2022a](#533412_1_En_12_Chapter.xhtml_CR11)) and Chinese POS Tagset (Sketchengine [2022b](#533412_1_En_12_Chapter.xhtml_CR12)).

NLTK provides direct mapping from tagged corpus such as Brown Corpus (NLTK [2022](#533412_1_En_12_Chapter.xhtml_CR9)) to universal tags for implementation, e.g. tags VBD (for past tense verb) and VB (for base form verb) map to VERB only in universal tagset.

| In[42] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbt_HTML.gif) | *# Import Brown Corpus as bwn***from** nltk.corpus **import** brown **as** bwn |

| In[43] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbu_HTML.gif) | bwn.tagged_words()[0:40] |
| Out[43] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbv_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbw_HTML.gif) | *Fulton* is tagged as NP-TL in example code above, a *proper noun (NP)* appears in a title (TL) context in Brown corpus that mapped to *noun* in universal tagset. These subcategories are to be considered instead of generalized universal tags in NLP application |

### 12.7.4 Applications of POS Tagging

POS tagging is commonly used in many NLP applications ranging from Information Extraction (IE), Named Entity Recognition (NER) to Sentiment Analysis and Question-&-Answering systems.

Try the following and see how it works:

| In[44] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbx_HTML.gif) | *## Import word_tokenize and pos_tag as w_tok and p_tag***from** nltk.tokenize **import** word_tokenize **as** w_tok**from** nltk **import** pos_tag **as** p_tag*# Create and tokenizer two sample utterances utt1 and utt2*utt1 = w_tok("Give me a call")utt2 = w_tok("Call me later") |

Review these two utterances’ POS tags:

| In[45] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figby_HTML.gif) | p_tag(utt1, tagset="universal" ) |
| Out[45] | [('Give', 'VERB'), ('me', 'PRON'), ('a', 'DET'), ('call', 'NOUN')] |

| In[46] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figbz_HTML.gif) | p_tag(utt2, tagset="universal" ) |
| Out[46] | [('Call', 'VERB'), ('me', 'PRON'), ('later', 'ADV')] |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figca_HTML.gif) | 1\. The word *call* is a noun in text 1 and a verb in text 22\. POS tagging is used to identify a person, a place, or a location, based on the tags in NER3\. NLTK also provides a classifier to identify such entities in text as shown in the following code: |

| In[47] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcb_HTML.gif) | utt_untag = w_tok("My dad was born in South America")utt_untag |
| Out[47] | ['My', 'dad', 'was', 'born', 'in', 'South', 'America'] |

| In[48] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcc_HTML.gif) | utt_tagged = p_tag(utt_untag)utt_tagged |
| Out[48] | [('My', 'PRP$'), ('dad', 'NN'), ('was', 'VBD'), ('born', 'VBN'),('in', 'IN'), ('South', 'NNP'), ('America', 'NNP')] |

| In[49] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcd_HTML.gif) | *# Import svgling package***import** svgling*# Import* *NLTK**.ne_chunk as chunk***from** nltk **import** ne_chunk **as** chunk*# Display POS Tags chunk*chunk(utt_tagged) |
| Out[49] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figce_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcf_HTML.gif) | NLTK chunk() function is applied to NER to identify the chunker South America as a geopolitical entity (GPE) in this example. So far, there are examples using NLTK’s built-in taggers. Next section will look at how to develop own POS tagger |

| In[50] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcg_HTML.gif) | *# Try another example*utt_tok = w_tok("Can you please buy me Haagen-Dazs Icecream? It's $30.8.")print("Tokens are: ", utt_tok) |
| Out[50] | Tokens are: ['Can', 'you', 'please', 'buy', 'me', 'Haagen-Dazs', 'Icecream', '?', 'It', "'s", '$', '30.8', '.'] |

| In[51] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figch_HTML.gif) | utt_tagged = p_tag(utt_tok)chunk(utt_tagged) |
| Out[51] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figci_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcj_HTML.gif) | 1\. The system treats '$', '30.8', and '.' as separate tokens in this example. It is crucial because contractions have their own semantic meanings and own POS leading to the ensuing part of NLTK library POS tagger2\. POS tagger in NLTK library outputs specific tags for certain words3\. However, it makes a mistake in this example. Where is it?4\. Compare POS Tagging for the following sentence to identify problem. Explain |

| In[52] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figck_HTML.gif) | *# Try one more example*utt_tok = w_tok("Can you please buy me New-Zealand Icecream? It's $30.8.")print("Tokens are: ", utt_tok)utt_tagged = nltk.pos_tag(utt_tok)chunk(utt_tagged) |
| Out[52] | Tokens are: ['Can', 'you', 'please', 'buy', 'me', 'New-Zealand', 'Icecream', '?', 'It', "'s", '$', '30.8', '.']![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcl_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcm_HTML.gif) | **Workshop 3.5** **POS Tagging** **on** ***The Adventures of Sherlock Holmes***1\. Read Adventures_Holmes.txt text file2\. Save contents into a string object "holmes_doc"3\. Extract three typical sentences from three stories of this literature4\. Use POS Tagging to these sentences5\. Use ne_chunk function to display POS tagging tree for these three sentences6\. Compare POS Tags among these example sentences and examine on how they work |

## 12.8 Create Own POS Tagger with NLTK

This section will create own POS tagger using NLTK’s tagged set corpora and sklearn Random Forest machine learning model.

The following example demonstrates a classification task to predict POS tag for a word in a sentence using NLTK treebank dataset for POS tagging, and extract word prefixes, suffixes, previous and neighboring words as features for system training.

Import all necessary Python packages as below:

| In[53] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcn_HTML.gif) | *# Import all necessary Python packages***import** nltk**import** numpy **as** np**from** nltk **import** word_tokenize **as** w_tok**import** matplotlib.pyplot **as** pyplt%matplotlib inline**from** sklearn.feature_extraction **import** DictVectorizer **as** DVect**from** sklearn.model_selection **import** train_test_split **as** tt_split**from** sklearn.ensemble **import** RandomForestClassifier **as** RFClassifier**from** sklearn.metrics **import** accuracy_score **as** a_score**from** sklearn.metrics **import** confusion_matrix **as** c_matrix |

| In[54] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figco_HTML.gif) | *# Define the ufeatures() class***def** ufeatures(utt, idx):ftdist = {}ftdist['word'] = utt[idx]ftdist['dist_from_first'] = idx - 0ftdist['dist_from_last'] = len(utt) - idxftdist['capitalized'] = utt[idx][0].upper() == utt[idx][0]ftdist['prefix1'] = utt[idx][0]ftdist['prefix2'] = utt[idx][:2]ftdist['prefix3'] = utt[idx][:3]ftdist['suffix1'] = utt[idx][-1]ftdist['suffix2'] = utt[idx][-2:]ftdist['suffix3'] = utt[idx][-3:]ftdist['prev_word'] = '' **if** idx==0 **else** utt[idx-1]ftdist['next_word'] = '' **if** idx==(len(utt)-1) **else** utt[idx+1]ftdist['numeric'] = utt[idx].isdigit()**return** ftdist |

| In[55] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcp_HTML.gif) | *# Define the Retreive Untagged Utterance (RUutterance) class***def** RUutterance(utt_tagged):[utt,t] = zip(*utt_tagged)**return** list(utt) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcq_HTML.gif) | Function *ufeatures()* converts input text into a dict object of features, whereas each utterance is passed with corresponding index of current token word which features are extracted. Let us use treebank tagged utterances with universal tags to label and train data: |

| In[56] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcr_HTML.gif) | utt_tagged = nltk.corpus.treebank.tagged_sents(tagset='universal') |

| In[57] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcs_HTML.gif) | utt_tagged |
| Out[57] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figct_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcu_HTML.gif) | 1\. In this example, universal tags are used for simplicity2\. Of course, one can also use fine-gained treebank POS Tags for implementation3\. Once do so, can now extract the features for each tagged utterance in corpus with training labelsUse following code to extract the features: |

| In[58] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcv_HTML.gif) | *# Define Extract Feature class (exfeatures)***def** exfeatures(utt_tag):utt, tag = [], []**for** ut **in** utt_tag:**for** idx **in** range(len(ut)):utt.append(ufeatures(RUutterance(ut), idx))tag.append(ut[idx][1])**return** utt, tag |

| In[59] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcw_HTML.gif) | X,y = exfeatures(utt_tagged) |

This example uses DVect to convert feature-value dictionary into training vectors.

If the number of possible values for suffix3 feature is 40, there will be 40 features in output. Use following code to DVect:

| In[60] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcx_HTML.gif) | *# Define sample size*nsize = 10000*# Invoke Dict Vectorizer*dvect = DVect(sparse=**False**)Xtran = dvect.fit_transform(X[0:nsize])ysap = y[0:nsize] |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcy_HTML.gif) | This example has a sample size of 10,000 utterances in which 80% of the dataset is used for training and other 20% is used for testing. RF (Random Forecast) Classifier is used as POS tagger model as shown: |

| In[61] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figcz_HTML.gif) | Xtrain,Xtest,ytrain,ytest = tt_split(Xtran, ysap, test_size=0.2, random_state=123) |

| In[62] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figda_HTML.gif) | rfclassifier = RFClassifier(n_jobs=4)rfclassifier.fit(Xtrain,ytrain) |
| Out[62] | RandomForestClassifier(n_jobs=4) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdb_HTML.gif) | After system training, can perform POS tagger validation by using some sample utterances. But before passing to *ptag_predict()* method, extract features are required by *ufeatures()* method as shown: |

| In[63] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdc_HTML.gif) | *# Define the POS Tags Predictor class (ptag_predict)***def** ptag_predict(utt):utt_tagged = []fts = [ufeatures(utt, idx) **for** idx **in** range(len(utt))]fts = dvect.transform(fts)tgs = rfclassifier.predict(fts)**return** zip(utt, tgs) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdd_HTML.gif) | Convert utterance into corresponding features with *ufeatures()* method. The features dictionary extracted from this method is vectorized using previously trained *dvect*: |

| In[64] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figde_HTML.gif) | *# Test with a sample utterance (utt3)*utt3 = "It is an example for POS tagger"**for** utt_tagged **in** ptag_predict(utt3.split()):print(utt_tagged) |
| Out[64] | ('It', 'PRON') ('is', 'VERB') ('an', 'DET') ('example', 'NOUN')('for', 'ADP') ('POS', 'NOUN') ('tagger', 'NOUN') |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdf_HTML.gif) | Use a sample utterance “utt3” and invoke ptag_predict() method to output tags for each word token inside utt3 and review for accuracy afterwards |

| In[65] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdg_HTML.gif) | predict = rfclassifier.predict(Xtest) |

| In[66] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdh_HTML.gif) | a_score(ytest,predict) |
| Out[66] | 0.9355 |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdi_HTML.gif) | The overall a_score has approximately 93.6% accuracy rate and satisfactory. Next, let us look at confusion matrix (c-mat) to check how well can POS tagger perform |

| In[67] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdj_HTML.gif) | c_mat = c_matrix(ytest,predict) |

| In[68] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdk_HTML.gif) | pyplt.figure(figsize=(10,10))pyplt.xticks(np.arange(len(rfclassifier.classes_)),rfclassifier.classes_)pyplt.yticks(np.arange(len(rfclassifier.classes_)),rfclassifier.classes_)pyplt.imshow(c_mat, cmap=pyplt.cm.Blues)pyplt.colorbar() |
| Out[68] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdl_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdm_HTML.gif) | Use classes from RF classifier as x and y labels to create a c-mat (confusion matrix). These labels are POS tags used for system training. The plot that follows shows a pictorial representation of confusion matrix |

Use classes from random forest classifier as x and y labels in the code for plotting confusion matrix.

It looks like the tagger performs relatively well for nouns, verbs, and determiners in sentences reflected in dark regions of the plot. Let us look at some top features of the model from following code:

| In[69] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdn_HTML.gif) | flist = zip(dvect.get_feature_names_out(),rfclassifier.feature_importances_)sfeatures = sorted(flist,key=lambda x: x[1], reverse=**True**)print(sfeatures[0:20]) |
| Out[69] | ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdo_HTML.gif) |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdp_HTML.gif) | 1\. The RF feature importance is stored in Python feature_importances list. Some of the suffix features have higher importance scores than others2\. For instances, words ending with *-ed* are usually verbs in past tense which make sense in many situations, and punctuations like commas may affect POS tagging performance in some situations |

| ![](images/533412_1_En_12_Chapter/533412_1_En_12_Figdq_HTML.gif) | **Workshop 3.6 Revisit** **POS Tagging** **on The Adventures of Sherlock Holmes with Additional Tagger**1\. Read Adventures_Holmes.txt text file2\. Save contents into a string object "holmes_doc"3\. Extract three typical sentences from three stories of this literature4\. Use method learnt to create own POS taggers. What are new POS tags to add or use?5\. Try new POS taggers for these three typical sentences and compare results with previous workshop |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_13](https://doi.org/10.1007/978-981-99-1999-4_13)

# 13. Workshop#4 Semantic Analysis and Word Vectors Using spaCy (Hour 7–8)

Raymond S. T. Lee^([1](#533412_1_En_13_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 13.1 Introduction

In Chaps. [5](#533412_1_En_5_Chapter.xhtml) and [6](#533412_1_En_6_Chapter.xhtml), we studied the basic concepts and theories related to meaning representation and semantic analysis. This workshop will explore how to use spaCy technology to perform semantic analysis starting from a revisit on word vectors concept, implement and pre-train them followed by the study of similarity method and other advanced semantic analysis.

## 13.2 What Are Word Vectors?

*Word vectors* (Albrecht et al. [2020](#533412_1_En_13_Chapter.xhtml_CR1); Bird et al. [2009](#533412_1_En_13_Chapter.xhtml_CR4); Hardeniya et al. [2016](#533412_1_En_13_Chapter.xhtml_CR8); Kedia and Rasu [2020](#533412_1_En_13_Chapter.xhtml_CR9); NLTK [2022](#533412_1_En_13_Chapter.xhtml_CR10)) are practical tools in NLP.

A word vector is a dense representation of a word. Word vectors are important for semantic similarity applications like similarity calculations between words, phrases, sentences, and documents, e.g. they provide information about synonymity, semantic analogies at word level.

Word vectors are produced by algorithms to reflect similar words appear in similar contexts. This paradigm captures target word meaning by collecting information from surrounding words which is called distributional semantics.

They are accompanied by associative semantic similarity methods including word vector computations such as distance, analogy calculations, and visualization to solve NLP problems.

In this workshop, we are going to cover the following main topics (Altinok [2021](#533412_1_En_13_Chapter.xhtml_CR2); Arumugam and Shanmugamani [2018](#533412_1_En_13_Chapter.xhtml_CR3); Perkins [2014](#533412_1_En_13_Chapter.xhtml_CR11); spaCy [2022](#533412_1_En_13_Chapter.xhtml_CR12); Srinivasa-Desikan [2018](#533412_1_En_13_Chapter.xhtml_CR13); Vasiliev [2020](#533412_1_En_13_Chapter.xhtml_CR17)):

*   Understanding word vectors.

*   Using spaCy’s pre-trained vectors.

*   Advanced semantic similarity methods.

## 13.3 Understanding Word Vectors

Word vectors, or word2vec are important quantity units in statistical methods to represent text in statistical NLP algorithms. There are several ways of text vectorization to provide words semantic representation.

### 13.3.1 Example: A Simple Word Vector

Let us look at a basic way to assign words vectors:

*   Assign an index value to each word in vocabulary and encode this value into a sparse vector.

*   Consider *tennis* as vocabulary and assign an index to each word according to vocabulary order as in Fig. [13.1](#533412_1_En_13_Chapter.xhtml_Fig1):

![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig1_HTML.png)

Fig. 13.1

A basic word vector example consists of 9 words

Vocabulary word vector will be 0, except for word corresponding index value position as in Fig. [13.2](#533412_1_En_13_Chapter.xhtml_Fig2):![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig2_HTML.png)

Fig. 13.2

Word vectors corresponding index value consists of 9 words

Since each row corresponds to one word, a sentence represents a matrix, e.g. *I play tennis today* is represented by matrix as in Fig. [13.3](#533412_1_En_13_Chapter.xhtml_Fig3):![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig3_HTML.png)

Fig. 13.3

Word vector matrix for *I play tennis today*

Vectors length is equal to word numbers in vocabulary as shown above. Each dimension is apportioned to one word explicitly. When applying this encoding vectorization to text, each word is replaced by its vector and the sentence is transformed into a (*N*, *V*) matrix, where *N* is words number in sentence and *V* is vocabulary size.

This text representation is easy to compute, debug, and interpret. It looks good so far but there are potential problems:

*   Vectors are sparse. Each vector contains many 0 s but has one 1. If words have similar meanings, they can group to share dimensions, this vector will deplete space. Also, numerical algorithms do not accept high dimension and sparse vectors in general.

*   A sizeable vocabulary is comparable to high dimensions vectors that are impractical for memory storage and computation.

*   Similar words do not assign with similar vectors resulting in unmeaningful vectors, e.g. *cheese, topping, salami,* and *pizza* have related meanings but have unrelated vectors. These vectors depend on corresponding word’s index and assign randomly in vocabulary, indicating that one-hot encoded vectors are incapable to capture semantic relationships and against word vectors’ purpose to answer preceding list concerns.

## 13.4 A Taste of Word Vectors

A word vector is a fixed-size, dense, and real-valued vector. It is a learnt representation of text where semantic similar words correspond to similar vectors and a solution to preceding problems.

![](images/533412_1_En_13_Chapter/533412_1_En_13_Figa_HTML.png)

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figb_HTML.gif) | This is a 50-dimensional vector for word *the,* these dimensions have floating points: 1. What do dimensions represent? 2. These individual dimensions do not have inherent meanings typically but instead they represent vector space locations, and the distance between these vectors indicates the similarity of corresponding words’ meanings 3. Hence, a word’s meaning is distributed across dimensions 4. This type of word’s meaning representation is called distributional semantics |

Use word vector visualizer for TensorFlow from (TensorFlow [2022](#533412_1_En_13_Chapter.xhtml_CR16)) Google which offers word vectors for 10,000 words. Each vector is 200-dimensional and projected into three dimensions for visualization. Let us look at the representation of *tennis* as in Fig. [13.4](#533412_1_En_13_Chapter.xhtml_Fig4):

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figc_HTML.gif) | *tennis* is semantically grouped with other sports, i.e. hockey, basketball, chess, etc. Words in proximity are calculated by their cosine distances as shown in Fig. [13.5](#533412_1_En_13_Chapter.xhtml_Fig5) |

![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig4_HTML.png)

Fig. 13.4

Vector representation of *tennis* and semantic similar words

![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig5_HTML.png)

Fig. 13.5

*tennis* proximity words in three-dimensional space

Word vectors are trained on a large corpus such as Wikipedia which included to learn proper nouns representations, e.g. *Alice* is a proper noun represented by vector as in Fig. [13.6](#533412_1_En_13_Chapter.xhtml_Fig6):![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig6_HTML.png)

Fig. 13.6

Vector representation of *alice*

It showed that all vocabulary input words are in lower cases to avoid multiple representations of the same word. *Alice* and *Bob* are person names to be listed. In addition, *lewis* and *carroll* have relevance to *Alice* because *of the famous literature Alice’s Adventures in Wonderland* written by *Lewis Carroll*. Further, it also showed syntactic category of all neighboring words are nouns but not verbs.

Word vectors can capture synonyms, antonyms, and semantic categories such as animals, places, plants, names, and abstract concepts.

## 13.5 Analogies and Vector Operations

Word vectors capture semantics, support vector addition, subtraction, and analogies. A word analogy is a semantic relationship between a pair of words. There are many relationship types such as synonymity, anonymity, and whole-part relation. Some example pairs are (*King—man*, *Queen—woman*), (*airplane—air*, *ship—sea*), (*fish—sea*, *bird—air*), (*branch—tree*, *arm—human*), (*forward—backward*, *absent—present*) etc.

For example, gender mapping represents *Queen* and *King* as *Queen—Woman + Man = King*. If *woman* is subtracted by *Queen* and add *Man* instead to obtain *King*. Then, this analogy interprets queen is attributed to king as woman is attributed to man. Embeddings can generate analogies such as gender, tense, and capital city as shown in Fig. [13.7](#533412_1_En_13_Chapter.xhtml_Fig7):![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig7_HTML.jpg)

Fig. 13.7

Analogies created by word vectors

## 13.6 How to Create Word Vectors?

There are many ways to produce and pre-trained word vectors:

1.  1.

    word2vec is a name of statistical algorithm created by Google to produce word vectors. Word vectors are trained with a neural network architecture to process windows of words and predicts each word vector depending on surrounding words. These pre-trained word vectors can be downloaded from Synthetic ([2022](#533412_1_En_13_Chapter.xhtml_CR15)).

2.  2.

    Glove vectors are invented by Stanford NLP group. This method depends on singular value decomposition used in word co-occurrences matrix. The pre-trained vectors are available at nlp.stanford.edu (Stanford [2022](#533412_1_En_13_Chapter.xhtml_CR14)).

3.  3.

    fastText (FastText [2022](#533412_1_En_13_Chapter.xhtml_CR6)) was created by Facebook Research like word2vec. word2vec predicts words based on their surrounding context, while fastText predicts subwords i.e. character N-grams. For example, the word *chair* generates the following subwords:

![](images/533412_1_En_13_Chapter/533412_1_En_13_Figd_HTML.png)

## 13.7 spaCy Pre-trained Word Vectors

Word vectors are part of many spaCy language models. For instance, en_core_web_md model ships with 300-dimensional vectors for 20,000 words, while en_core_web_lg model ships with 300-dimensional vectors with a 685,000 words vocabulary.

Typically, small models (names end with sm) do not include any word vectors but context-sensitive tensors. Semantic similarity calculations can perform but results will not be accurate as word vector computations.

A word’s vector is via token.vector method. Let us look at this method using code query word vector for *banana*:

| In[1] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Fige_HTML.gif) | *# Import* *spaCy* *and load the en_core_web_md model***import** spacynlp = spacy.load("en_core_web_md")*# Create a sample utterance (utt1)*utt1 = nlp("I ate a banana.") |

| In[2] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figf_HTML.gif) | **import** en_core_web_mdnlp = en_core_web_md.load() |

Use the following script to show Word Vector for *banana*:

| In[3] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figg_HTML.gif) | utt1[3].vector |
| Out[3] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figh_HTML.gif) |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figi_HTML.gif) | In this example, *token.vector* returns a NumPy ndarray.Use the following command to call NumPy methods for result. |

| In[4] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figj_HTML.gif) | type(utt1[3].vector) |
| Out[4] | numpy.ndarray |

| In[5] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figk_HTML.gif) | utt1[3].vector.shape |
| Out[5] | (300,) |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figl_HTML.gif) | Query Python type of word vector in this code segment. Then, invoke shape() method of NumPy array on the vector |

Doc and Span objects also have vectors. A sentence vector or a span is the average of words’ vectors. Run following code and view results:

| In[6] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figm_HTML.gif) | *# Create second utterance (utt2)*utt2 = nlp("I like a banana,")utt2.vectorutt2[1:3].vector |
| Out[6] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Fign_HTML.gif) |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figo_HTML.gif) | Only words in model’s vocabulary have vectors, words not in vocabulary are called out-of-vocabulary (OOV) words. token.is_oov and token.has_vector are two methods to query whether a token is in the model’s vocabulary and has a word vector |

| In[7] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figp_HTML.gif) | *# Create the utterance 3*utt3 = nlp("You went there afskfsd.") |

| In[8] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figq_HTML.gif) | **for** token **in** utt3:print( "Token is: ",token, "OOV: ", token.is_oov, "Token has vector:" , token.has_vector) |
| Out[8] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figr_HTML.gif) |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figs_HTML.gif) | This is basically how to use spaCy’s pre-trained word vectors. Next, discover how to invoke spaCy’s semantic similarity method on Doc, Span, and Token objects |

## 13.8 Similarity Method in Semantic Analysis

Every container type object has a similarity method that allows to calculate semantic similarity of other container objects by comparing word vectors in spaCy. Semantic similarity between two container objects is different container types. For instance, a Token object to a Doc object and a Doc object to a Span object.

The following example computes two Span objects similarity:

| In[9] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figt_HTML.gif) | *# Create utt4 and utt5 and measure the similarity*utt4 = nlp("I visited England.")utt5 = nlp("I went to London.")utt4[1:3].similarity(utt5[1:4]) |
| Out[9] | 0.6539691090583801 |

Compare two Token objects, London and England:

| In[10] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figu_HTML.gif) | utt4[2] |
| Out[10] | England |

| In[11] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figv_HTML.gif) | utt4[2].similarity(utt5[3]) |
| Out[11] | 0.7389127612113953 |

The sentence’s similarity is computed by calling similarity() on Doc objects:

| In[12] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figw_HTML.gif) | utt4.similarity(utt5) |
| Out[12] | 0.8771558796234277 |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figx_HTML.gif) | 1\. The preceding code segment calculates semantic similarity between two sentences *I visited England* and *I went to London*2\. Similarity score is high enough to consider both sentences are similar (similarity degree ranges from 0 to 1, 0 represents unrelated and 1 represents identical) |

*similarity()* method returns 1 compare an object to itself unsurprisingly:

| In[13] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figy_HTML.gif) | utt4.similarity(utt4) |
| Out[13] | 1.0 |

Judge the distance with numbers is complex but review vectors on paper can understand how vocabulary word groups are formed.

Code snippet below visualizes a vocabulary of two graphical semantic classes. The first word class is for animals and the second class is for food.

| In[14] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figz_HTML.gif) | **import** matplotlib.pyplot **as** plt**from** sklearn.decomposition **import** PCA**import** numpy **as** np**import** spacynlp = spacy.load( "en_core_web_md" )vocab = nlp( "cat dog tiger elephant bird monkey lion cheetah burger pizza food cheese wine salad noodles macaroni fruit vegetable" )words = [word.text for word in vocab] |

Create Word Vector vecs:

| In[15] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figaa_HTML.gif) | vecs = np.vstack([word.vector **for** word **in** vocab **if** word.has_vector]) |

Use PCA (principal component analysis) similarity analysis and plot similarity results with plt class.

| In[16] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figab_HTML.gif) | pca = PCA(n_components=2)vecs_transformed = pca.fit_transform(vecs)plt.figure(figsize=(20,15))plt.scatter(vecs_transformed[:,0], vecs_transformed[:,1])**for** word, coord **in** zip(words, vecs_transformed):x,y = coordplt.text(x,y,word, size=15)plt.show() |
| Out[16] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figac_HTML.gif) |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figad_HTML.gif) | 1\. Import matplotlib library to create a graph.2\. Next two imports are for vectors calculation.3\. Import spaCy and create a nlp object.4\. Create a Doc object from vocabulary.5\. Stack word vectors vertically by calling np.vstack.6\. Project vectors into a two-dimensional space for visualization since they are 300-dimensional. Extract two principal components via principal component analysis (PCA) for projection.7\. Create a scatter plot for rest of the code to deal with matplotlib function calls. |

It showed that spaCy word vectors can visualize two semantic classes that are grouped. The distance between animals is reduced and uniformly distributed, while food class formed groups within the group.

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figae_HTML.gif) | **Workshop 4.1 Word Vector Analysis on The Adventures of Sherlock Holmes**In this workshop, we have just learnt how to use spaCy to produce word vector to compare the similarity of two text objects/document. Try to use *The Adventures of Sherlock Holmes* (Doyle [2019](#533412_1_En_13_Chapter.xhtml_CR5); Gutenberg [2022](#533412_1_En_13_Chapter.xhtml_CR7)) to select two "presentative" texts from this detective story:1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc".3\. Plot Semantic Graphs for these two texts.4\. Perform Similarity text for these two documents. See what are found. |

## 13.9 Advanced Semantic Similarity Methods with spaCy

It has learnt that spaCy’s similarity method can calculate semantic similarity to obtain scores but there are advanced semantic similarity methods to calculate words, phrases, and sentences similarity.

### 13.9.1 Understanding Semantic Similarity

It is necessary to identify example characteristics when collecting data or text data (any sort of data), i.e. calculate two text similarity scores. Semantic similarity is a metric to define the distance between texts based on semantics texts.

A mathematics is basically a distance function. Every metric induces a topology on vector space. Word vectors are vectors that can be used to calculate the distance between them as a similarity score.

There are two commonly used distance functions: (1) Euclidian distance and (2) cosine distance.

### 13.9.2 Euclidian Distance

Euclidian distance counts on vector magnitude and disregards orientation. If a vector is drawn from an origin, let us call it a *dog* vector to another point, call a *cat* vector and subtract one vector from and other, the distance represents the magnitude of vectors is shown in Fig. [13.8](#533412_1_En_13_Chapter.xhtml_Fig8).![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig8_HTML.png)

Fig. 13.8

Euclidian distance between two vectors: *dog* and *cat*

If two or more semantically similar words (*canine, terrier*) to *dog* and make it a text of three words, i.e. *dog canine terrier*. Obviously, the *dog* vector will now grow in magnitude, possibly in the same direction. This time, the distance will be much bigger due to geometry, although the semantics of first piece of text (now *dog canine terrier*) remain the same.

This is the main drawback of using Euclidian distance for semantic similarity as the orientation of two vectors in the space is not considered. Figure [13.9](#533412_1_En_13_Chapter.xhtml_Fig9) illustrates the distance between *dog* and *cat*, and the distance between *dog canine terrier* and *cat*.![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig9_HTML.png)

Fig. 13.9

Distance between *dog* and *cat*, as well as the distance between *dog canine terrier* and *cat*

How can we fix this problem? There is another way of calculating similarity called cosine similarity to address this problem.

### 13.9.3 Cosine Distance and Cosine Similarity

Contrary to Euclidian distance, cosine distance is more concerned with the orientation of two vectors in the space. The cosine similarity of two vectors is basically the cosine of angle created by these two vectors. Figure [13.10](#533412_1_En_13_Chapter.xhtml_Fig10) shows the angle between *dog* and *cat* vectors:![](images/533412_1_En_13_Chapter/533412_1_En_13_Fig10_HTML.png)

Fig. 13.10

The angle between *dog* and *cat* vectors. Here, the semantic similarity is calculated by cos(θ)

The maximum similarity score that is allowed by cosine similarity is 1\. This is obtained when the angle between two vectors is 0 degree (hence, the vectors coincide). The similarity between two vectors is 0 when the angle between them is 90 degrees.

Cosine similarity provides scalability when vectors grow in magnitude. If one of the input vectors is expanded as in Fig. [13.10](#533412_1_En_13_Chapter.xhtml_Fig10), the angle between them remains the same and so as the cosine similarity score.

Note that here is to calculate semantic similarity score and not distance. The highest possible value is 1 when vectors coincide, while the lowest score is 0 when two vectors are perpendicular. The cosine distance is 1 – cos(*θ*) which is a distance function.

spaCy uses cosine similarity to calculate semantic similarity. Hence, calling the similarity method helps to perform cosine similarity calculations.

So far, we have learnt to calculate similarity scores, but still have not discovered words meaning. Obviously, not all words in a sentence have the same impact on the semantics of sentence. The similarity method will only calculate the semantic similarity score, but the right keywords are required for calculation results comparison.

Consider the following text snippet:

![](images/533412_1_En_13_Chapter/533412_1_En_13_Figaf_HTML.png)

If is interested in finding the biggest mammals on the planet, the phrases *biggest mammals* and *in the world* will be keywords. By comparing these phrases with the search phrases *largest mammals* and *on the planet* should give a high similarity score. But if is interested in finding out about places in the world, *California* will be keyword. *California* is semantically like word *geography* and more suitably, the entity type is a geographical noun.

Since we have learnt how to calculate similarity score, the next section will learn about where to look for the meaning. It will cover a case study on text categorization before improving task results via key phrase extraction with similarity score calculations.

### 13.9.4 Categorizing Text with Semantic Similarity

Determining two sentences’ semantic similarity can categorize texts into predefined categories or spot only the relevant texts. This case study will filter users’ comments in an e-commerce website related to the word *perfume*. Suppose to evaluate the following comments:

![](images/533412_1_En_13_Chapter/533412_1_En_13_Figag_HTML.png)

Here, it is noted that only the second sentence is related. This is because it contains the word *fragrance* and adjectives describing scents. To understand which sentences are related, can try several comparison strategies.

To start, compare *perfume* to each sentence. Recall that spaCy generates a word vector for a sentence by averaging the word vector of its tokens. The following code snippet compares preceding sentences to *perfume* search key:

| In[17] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figah_HTML.gif) | utt6 = nlp( "I purchased a science fiction book last week. I loved everything related to this fragrance: light, floral and feminine... I purchased a bottle of wine. " )key = nlp( "perfume" )**for** utt **in** utt6.sents:print(utt.similarity(key)) |
| Out[17] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figai_HTML.gif) |

The following steps are performed:

Create a Doc object with three preceding sentences. For each sentence, calculate similarity score with *perfume* and print the score by invoking similarity() method on the sentence. The degree of similarity between *perfume* and the first sentence is minute, indicating that this sentence is irrelevant to the search key. The second sentence looks relevant which means that semantic similarity is correctly identified.

How about the third sentence? The script identified that the third sentence is relevant somehow, most probably because it includes the word *bottle* and perfumes are sold in bottles. The word *bottle* appears in similar contexts with the word *perfume*. For this reason, the similarity score of this sentence and search key is not small enough; also, the scores of second and third sentences are not distant enough to make the second sentence significant.

In practice, long texts such as web documents can be dealt with but averaging over them diminish the importance of keywords.

Let us look at how to identify key phrases in a sentence to improve performance.

### 13.9.5 Extracting Key Phrases

Semantic categorization is more effectively to extract important word phrases and compare them to the search key. Instead of comparing the key to different parts of speech, we can compare the key to noun phrases. Noun phrases are subjects, direct objects, and indirect objects of sentences that convey high percentages of sentences semantics.

For example, in sentence *Blue whales live in California*, focuses will likely be on *blue whales, whales, California,* or *whales in California*.

Similarly, in the preceding sentence about *perfume*, the focused is to pick out *fragrance* the noun. Different semantic tasks may need other context words such as verbs to decide what the sentence is about, but for semantic similarity, noun phrases convey significant weights.

What is a noun phrase? A noun phrase (NP) is a group of words that consist of a noun and its modifiers. Modifiers are usually pronouns, adjectives, and determiners. The following phrases are noun phrases:

![](images/533412_1_En_13_Chapter/533412_1_En_13_Figaj_HTML.png)spaCy extracts noun phases by parsing the output of dependency parser. It can identify noun phrases of a sentence by using doc.noun_chunks method:

| In[18] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figak_HTML.gif) | utt7 = nlp( "My beautiful and cute dog jumped over the fence" ) |

| In[19] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figal_HTML.gif) | utt7.noun_chunks |
| Out[19] | <generator at 0x1932f2de900> |

| In[20] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figam_HTML.gif) | list(utt7.noun_chunks) |
| Out[20] | [My beautiful and cute dog, the fence] |

Let us modify the preceding code snippet. Instead of comparing the search key perfume to the entire sentence, this time will only compare it with sentence’s noun chunks:

| In[21] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figan_HTML.gif) | **for** utt **in** utt7.sents:nchunks = [nchunk.text **for** nchunk **in** utt.noun_chunks]nchunk_utt = nlp(" ".join(nchunks))print(nchunk_utt.similarity(key)) |
| Out[21] | 0.27409999728254997 |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figao_HTML.gif) | The following is performed for the preceding code:1\. Iterate over sentences2\. Extract noun chunks and store them in a Python list for each sentence3\. Join noun chunks in the list into a Python string and convert it into a Doc object4\. Compare this Doc object of noun chunks to search key *perfume* to determine semantic similarity scores |

If these scores are compared with previous scores, it is noted that that the first sentence remains irrelevant, so its score decreased marginally but the second sentence’s score increased significantly. Also, the second and third sentences scores are distant from each other to reflect that second sentence is the most related sentence.

### 13.9.6 Extracting and Comparing Named Entities

In some cases, it can focus to extract proper nouns instead of every noun. Hence, it is required to extract named entities. Let us compare the following paragraphs:

![](images/533412_1_En_13_Chapter/533412_1_En_13_Figap_HTML.png)

The codes should be able to recognize that first two paragraphs are about large technology companies and their products, whereas the third paragraph is about a geographic location.

Comparing all noun phrases in these sentences may not be helpful because many of them such as volume are irrelevant to categorization. The topics of these paragraphs are determined by phrases within them, that is, *Google Search, Google, Microsoft Bing, Microsoft, Windows, Dead Sea, Jordan Valley,* and *Israel*. spaCy can identify these entities:

| In[22] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figaq_HTML.gif) | utt8 = nlp( "Google Search, often referred as Google, is the most popular search engine nowadays. It answers a huge volume of queries every day." )utt9 = nlp( "Microsoft Bing is another popular search engine. Microsoft is known by its star product Microsoft Windows, a popular operating system sold over the world." )utt10 = nlp( "The Dead Sea is the lowest lake in the world, located in the Jordan Valley of Israel. It is also the saltiest lake in the world." ) |

| In[23] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figar_HTML.gif) | utt8.ents |
| Out[23] | (Google Search, Google, every day) |

| In[24] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figas_HTML.gif) | utt9.ents |
| Out[24] | (Microsoft Bing, Microsoft, Microsoft Windows) |

| In[25] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figat_HTML.gif) | utt10.ents |
| Out[25] | (the Jordan Valley, Israel) |

Since words are extracted for comparison, let’s calculate similarity scores:

| In[26] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figau_HTML.gif) | ents1 = [ent.text **for** ent **in** utt8.ents]ents2 = [ent.text **for** ent **in** utt9.ents]ents3 = [ent.text **for** ent **in** utt10.ents]ents1 = nlp(" ".join(ents1))ents2 = nlp(" ".join(ents2))ents3 = nlp(" ".join(ents3)) |

| In[27] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figav_HTML.gif) | ents1.similarity(ents2) |
| Out[27] | 0.5394545341415748 |

| In[28] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figaw_HTML.gif) | ents1.similarity(ents3) |
| Out[28] | 0.48605042335384385 |
| In[29] | ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figax_HTML.gif) | ents2.similarity(ents3) |
| Out[29] | 0.39674953175052086 |

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figay_HTML.gif) | These figures revealed that the highest level of similarity exists between first and second paragraphs, which are both about large tech companies. The third paragraph is unlike other paragraphs. How can this calculation be obtained by using word vectors only? It is probably because words *Google* and *Microsoft* often appear together in news and other social media text corpora, hence producing similar word vectors |

This is the conclusion of advanced semantic similarity methods section with different ways to combine word vectors with linguistic features such as key phrases and named entities.

| ![](images/533412_1_En_13_Chapter/533412_1_En_13_Figaz_HTML.gif) | **Workshop 4.2 Further** **Semantic Analysis** **on The Adventures of Sherlock Holmes**It has learnt to further improve semantic Analysis results on document similarity comparison by extracting (1) key phrases; (2) and comparing names entities. Try to use these techniques on *The Adventures of Sherlock Holmes*:1\. Extract three "representative texts" from this novel2\. Perform key phrases extraction to improve the similarity rate as compared with Workshop 4.1 results3\. Extract and compare name entities to identify significant name entities from this literature to further improve semantic analysis performance4\. Remember to plot semantic diagram to show how these entities and keywords are related5\. Discuss and explain what are found |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_14](https://doi.org/10.1007/978-981-99-1999-4_14)

# 14. Workshop#5 Sentiment Analysis and Text Classification with LSTM Using spaCy (Hour 9–10)

Raymond S. T. Lee^([1](#533412_1_En_14_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 14.1 Introduction

NLTK and spaCy are two major NLP Python implementation tools for basic text processing, N-gram modeling, POS tagging, and semantic analysis introduced in last four workshops. Workshop 5 will explore how to position these NLP implementation techniques into two important NLP applications: text classification and sentiment analysis. TensorFlow and Kera are two vital components to implement Long-Short Term Memory networks (LSTM networks), a commonly used Recurrent Neural Networks (RNN) on machine learning especially in NLP applications.

This workshop will:

1.  1.

    study text classification concepts in NLP and how spaCy NLP pipeline works on text classifier training.

2.  2.

    use movie reviews as a problem domain to demonstrate how to implement sentiment analysis with spaCy.

3.  3.

    introduce Artificial Neural Networks (ANN) concepts, TensorFlow, and Kera technologies.

4.  4.

    introduce sequential modeling scheme with LSTM technology using movie reviews domain as example to integrate these technologies for text classification and movie sentiment analysis.

## 14.2 Text Classification with spaCy and LSTM Technology

Text classification is a vital component in sentiment analysis application.

*TextCategorizer* is a spaCy’s text classifier component applied in dataset for sentiment analysis to perform text classification with two vital Python frameworks: (1) TensorFlow Keras API and (2) spaCy technology.

Sequential data modelling with LSTM technology is used to process text for machine learning tasks with Keras’s text preprocessing module and implement a neural network with tf.keras.

This workshop will cover the following key topics:

*   Basic concept and knowledge of text classification.

*   Model training of spaCy text classifier.

*   Sentiment Analysis with spaCy.

*   Sequential modeling with LSTM Technology.

## 14.3 Technical Requirements

Codes for training spaCy text classifier and sentiment analysis are spaCy v3.0 compatible. Text classification with spaCy and Keras requires Python libraries as follows:

*   TensorFlow (version 2.3 or above)

*   NumPy

*   pandas

*   Matplotlib

If these packages are not installed into PC/notebook, use *pip install xxx* command.

## 14.4 Text Classification in a Nutshell

### 14.4.1 What Is Text Classification?

Text Classification (Albrecht et al. [2020](#533412_1_En_14_Chapter.xhtml_CR2); Bird et al. [2009](#533412_1_En_14_Chapter.xhtml_CR5); George [2022](#533412_1_En_14_Chapter.xhtml_CR8); Sarkar [2019](#533412_1_En_14_Chapter.xhtml_CR18); Siahaan and Sianipar [2022](#533412_1_En_14_Chapter.xhtml_CR19); Srinivasa-Desikan [2018](#533412_1_En_14_Chapter.xhtml_CR20)) is the task of assigning a set of predefined labels to text.

They are classified by manual tagging, but machine learning techniques are applied progressively to train classification system with known examples, or train samples to classify unseen cases. It is a fundamental task of NLP (Perkins [2014](#533412_1_En_14_Chapter.xhtml_CR15); Sarkar [2019](#533412_1_En_14_Chapter.xhtml_CR18)) using various machine learning method such as LSTM technology (Arumugam and Shanmugamani [2018](#533412_1_En_14_Chapter.xhtml_CR4); Géron [2019](#533412_1_En_14_Chapter.xhtml_CR9); Kedia and Rasu [2020](#533412_1_En_14_Chapter.xhtml_CR12)).

Text classification types are (Agarwal [2020](#533412_1_En_14_Chapter.xhtml_CR1); George [2022](#533412_1_En_14_Chapter.xhtml_CR8); Pozzi et al. [2016](#533412_1_En_14_Chapter.xhtml_CR16)):

*   Language detection is the first step of many NLP systems, i.e. machine translation.

*   Topic generation and detection are the process of summarization, or classification of a batch of sentences, paragraphs, or texts into certain Topic of Interest (TOI) or topic titles, e.g. customers’ email request refund or complaints about products or services.

*   Sentiment analysis to classify or analyze users’ responses, comments, and messages on a particular topic attribute to positive, neutral, or negative sentiments. It is an essential task in e-commerce and social media platforms.

Text classifiers can emphasize on overall text sentiments, text language detection, and words levels, i.e. verbs. A text classifier of a customer service automation system is shown in Fig. [14.1](#533412_1_En_14_Chapter.xhtml_Fig1).![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig1_HTML.png)

Fig. 14.1

Example of top detection for customer complaint in CSAS (Customer Service Automation System)

### 14.4.2 Text Classification as AI Applications

Text classification is considered as Supervised Learning (SL) task in AI which means that the classifier can predict class label of a text based on sample input text-class label pairs. It must require sufficient input (text)-output (classified labels) pairs databank for network training, testing, and validation. Hence, a labeled dataset is a list of text-label pairs required to train a text classifier. An example dataset of five training sentences with sentiment labels is shown in Fig. [14.2](#533412_1_En_14_Chapter.xhtml_Fig2).![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig2_HTML.png)

Fig. 14.2

Sample input texts and their corresponding output class labels

When a classifier encounters a new text which is not in the training text, it predicts a class label of this unseen text based on examples during training phase to induce a text classifier output is always a class label.

Text classification can also be divided into (1) binary, (2) multi-class, and (3) multi-label categories:

1.  1.

    Binary text classification refers to categorize text with two classes.

2.  2.

    Multi-class text classification refers to categorize texts with more than two classes. Each class is mutually exclusive where one text is associated with single class, e.g. rating customer reviews are represented by 1–5 stars category single class label.

3.  3.

    Multi-label text classification system is to generalize its multi-class counterpart assigned to each example text e.g. *toxic, severe toxic, insult, threat, obscenity* levels of negative sentiment. What are Labels in Text Classification?

Labels are class names for output. A class label can be categorical (string) or numerical (a number).

Text classification has the following class labels:

*   Sentiment analysis has positive and negative class labels abbreviated by pos and neg where 0 represents negative sentiment and 1 represents positive sentiment. Binary class labels are popular as well.

*   The identical numeric representation applies to binary classification problems, i.e. use 0–1 for class labels.

*   Class labeled with a meaningful name for multi-class and multi-label problems, e.g. movie genre classifier has labels *action, scifi, weekend, Sunday movie,* etc. Numbers are labels for a five-class classification problem, i.e. 1–5.

## 14.5 Text Classifier with spaCy NLP Pipeline

*TextCategorizer* (*tCategorizer*) is spaCy’s text classifier component (Altinok [2021](#533412_1_En_14_Chapter.xhtml_CR3); SpaCy [2022](#533412_1_En_14_Chapter.xhtml_CR17); Vasiliev [2020](#533412_1_En_14_Chapter.xhtml_CR22)). It required class labels and examples in NLP pipeline to perform training procedure as shown in Fig. [14.3](#533412_1_En_14_Chapter.xhtml_Fig3).![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig3_HTML.png)

Fig. 14.3

*TextCategorizer* in the spaCy NLP pipeline

*TextCategorizer* provides user-friendly and end-to-end approaches to train classifier so that it does not need to deal with neural network architecture directly.

### 14.5.1 TextCategorizer Class

Import spaCy and load nlp component from "en_core_web_md":

| In[1] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figa_HTML.gif) | *# Load and import spacy package***import** spacy*# Load the en_core_web_md module*nlp = spacy.load( "en_core_web_md" ) |

Import *TextCategorizer* from spaCy pipeline components:

| In[2] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figb_HTML.gif) | # Import the Single Text Categorizer Model**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL |

*TextCategorizer* consists of (1) single-label and (2) multi-label classifiers.

A multi-label classifier can predict more than single class. A single-label classifier predicts a single class for each example and classes are mutually exclusive.

The preceding import line imports single-label classifier, and the following code imports multi-label classifier:

| In[3] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figc_HTML.gif) | *# Import the Multiple Text Categorizer Model***from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODEL |

There are two parameters (1) a threshold value and (2) a model name (either Single or Multi depends on classification task) required for a *TextCategorizer* component configuration.

*TextCategorizer* generates a probability for each class and a class is assigned to text if the probability of this class is higher than the threshold value.

A traditional threshold value for text classification is 0.5; however, if prediction is required for a higher confidence, it can adjust threshold to 0.6–0.8.

A single-label *TextCategorizer* (*tCategorizer*) component is added to nlp pipeline as follows:

| In[4] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figd_HTML.gif) | *# Import the Single Text Categorizer Model**# Define the model parameters: threshold and model***from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODELconfig = {"threshold": 0.5,"model": DEFAULT_SINGLE_TEXTCAT_MODEL} |

| In[5] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Fige_HTML.gif) | *# Define the Text Categorizer object (tCategorizer)*tCategorizer = nlp.add_pipe("textcat", config=config) |

Let us look at Textcategorizer object (tCategorizer):

| In[6] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figf_HTML.gif) | tCategorizer |
| Out[6] | <spacy.pipeline.textcat.*TextCategorizer* at 0x1bf406cedc0> |

Add a multi-label component to nlp pipeline:

| In[7] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figg_HTML.gif) | *# Import the Multiple Text Categorizer Model**# Define the model parameters: threshold and model***from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODELconfig = {"threshold": 0.5,"model": DEFAULT_MULTI_TEXTCAT_MODEL} |

| In[8] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figh_HTML.gif) | tCategorizer = nlp.add_pipe( "textcat_multilabel" , config=config) |

| In[9] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figi_HTML.gif) | tCategorizer |
| Out[9] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figj_HTML.gif) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figk_HTML.gif) | Add a *TextCategorizer* pipeline component to nlp pipeline object at the last line of each preceding code blocks. The newly created *TextCategorizer* component is captured by textcat variable and set for training |

### 14.5.2 Formatting Training Data for the TextCategorizer

Let us prepare a customer sentiment dataset for binary text classification.

The label (category) will be called sentiment to obtain two possible values, 0 and 1 corresponding to negative and positive sentiments.

There are six examples from IMDB with three each of positive and negative as below:

| In[10] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figl_HTML.gif) | movie_comment1 = [("This movie is perfect and worth watching. ",{"cats": {"Positive Sentiment": 1}}),("This movie is great, the performance of Al Pacino is brilliant.", {"cats": {"Positive Sentiment": 1}}),("A very good and funny movie. It should be the best this year!", {"cats": {"Positive Sentiment": 1}}),("This movie is so bad that I really want to leave after the first hour watching.", {"cats": {"Positive Sentiment": 0}}),("Even free I won't see this movie again. Totally failure!", {"cats": {"Positive Sentiment": 0}}),("I think it is the worst movie I saw so far this year.", {"cats": {"Positive Sentiment": 0}})]] |

Check on any movie comment1 element:

| In[11] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figm_HTML.gif) | movie_comment1 [1] |
| Out[11] | ('This movie is great, the performance of Al Pacino is brilliant.',{'cats': {'Positive Sentiment': 1}}) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Fign_HTML.gif) | • Each training example (movie_coment1) is a tuple object consists of a text and a nested dictionary• The dictionary contains a class category in a format recognized by spaCy• The *cats* field means categories• Include class category sentiment and its value. The value should always be a floating-point number |

The code will introduce a class category selected for *TextCategorizer* component.

| In[12] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figo_HTML.gif) | **import** random**import** spacy**from** spacy.training **import** Example**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figp_HTML.gif) | • Import a built-in library random to shuffle dataset• Import spaCy as usual, then import *Example* to prepare training samples in spaCy format• Import *TextCategorizer* model in final statement |

Initialize pipeline and *TextCategorizer* component.

When a new *TextCategorizer* component *tCategorizer* is created, use calling *add_label* method to introduce category sentiment to *TextCategorizer* component with examples.

The following code adds label to *TextCategorizer* component and initialize *TextCategorizer* model’s weights with training samples:

| In[13] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figq_HTML.gif) | **import** random**import** spacy**from** spacy.training **import** Example**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL*# Load the* *spaCy* *NLP model*nlp = spacy.load('en_core_web_md')*# Set the threshold and model*config = {"threshold": 0.5,"model": DEFAULT_SINGLE_TEXTCAT_MODEL}# Define TextCategorizer object (tCategorizer)tCategorizer = nlp.add_pipe("textcat", config=config) |

Let us look at pipe_names:

| In[14] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figr_HTML.gif) | nlp.pipe_names |
| Out[14] | ['tok2vec', 'tagger', 'parser', 'attribute_ruler', 'lemmatizer','ner', 'textcat'] |

When a new *TextCategorizer* component textcat is created, use calling *add_label* method to introduce label sentiment to the *TextCategorizer* component and initialize this component with examples.

The following code adds label to *TextCategorizer* component and initializes *TextCategorizer* model’s weights with training samples (*movie_comment_exp*):

| In[15] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figs_HTML.gif) | *# Create the two sentiment categories*tCategorizer.add_label("Positive Sentiment")tCategorizer.add_label("Negative Sentiment")*# Create the movie comment samples*movie_comment_exp = [Example.from_dict(nlp.make_doc(comments), category) **for** comments,category **in** movie_comment1]tCategorizer.initialize(**lambda**: movie_comment_exp, nlp=nlp) |

Let us look at movie_comment_exp:

| In[16] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figt_HTML.gif) | movie_comment_exp |
| Out[16] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figu_HTML.gif) |

### 14.5.3 System Training

Training loop is all set to be defined.

First, disable other pipe components to allow only textcat can be trained.

Second, create an optimizer object by calling *resume_training* to keep the weights of existing statistical models.

Examine each epoch training example one by one and update the weights of textcat. Examine data for 20 epochs.

Try the whole program with training loop:

| In[17] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figv_HTML.gif) | movie_comment1 |
| Out[17] | [('This movie is perfect and worth watching. ',{'cats': {'Positive Sentiment': 1}}),('This movie is great, the performance of Al Pacino is brilliant.',{'cats': {'Positive Sentiment': 1}}),('A very good and funny movie. It should be the best this year!',{'cats': {'Positive Sentiment': 1}}),('This movie is so bad that I really want to leave after the first hour watching.',{'cats': {'Positive Sentiment': 0}}),("Even free I won't see this movie again. Totally failure!",{'cats': {'Positive Sentiment': 0}}),('I think it is the worst movie I saw so far this year.',{'cats': {'Positive Sentiment': 0}})] |

| In[18] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figw_HTML.gif) | *# Full implementation of the Movie Sentiment Analysis System***import** random**import** spacyfrom spacy.training **import** Example**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL*# Load the* *spaCy* *NLP model*nlp = spacy.load('en_core_web_md')*# Set the threshold and model*config = {"threshold": 0.5,"model": DEFAULT_SINGLE_TEXTCAT_MODEL}*# Create the* *TextCategorizer* *object (tCategorizer)*tCategorizer = nlp.add_pipe("textcat", config=config)*# Add the two movie sentiment categories*tCategorizer.add_label("Positive Sentiment")tCategorizer.add_label("Negative Sentiment")*# Create the movie sample comments*movie_comment_exp = [Example.from_dict(nlp.make_doc(comments), category) for comments,category in movie_comment1]tCategorizer.initialize(lambda: movie_comment_exp, nlp=nlp)*# Set the training epochs and loss values*epochs=20losses = {}*# Main program loop***with** nlp.select_pipes(enable="textcat"):optimizer = nlp.resume_training()**for** i **in** range(epochs):random.shuffle(movie_comment1)**for** comments, category **in** movie_comment1:mdoc = nlp.make_doc(comments)exp = Example.from_dict(mdoc, category)nlp.update([exp], sgd=optimizer, losses=losses)print("Epoch #",i, "Losses: ",losses) |
| Out[18] | Epoch # 0 Losses: {'textcat': 1.5183179080486298}Epoch # 1 Losses: {'textcat': 2.7817106544971466}Epoch # 2 Losses: {'textcat': 3.5506987050175667}Epoch # 3 Losses: {'textcat': 3.8420143127441406}Epoch # 4 Losses: {'textcat': 3.9003750435076654}Epoch # 5 Losses: {'textcat': 3.9074860664550215}Epoch # 6 Losses: {'textcat': 3.908426207563025}Epoch # 7 Losses: {'textcat': 3.908603171435061}Epoch # 8 Losses: {'textcat': 3.9086502377413126}Epoch # 9 Losses: {'textcat': 3.908672676368724}Epoch # 10 Losses: {'textcat': 3.9086846519847427}Epoch # 11 Losses: {'textcat': 3.908692961549093}Epoch # 12 Losses: {'textcat': 3.9086987949742706}Epoch # 13 Losses: {'textcat': 3.9087034759107553}Epoch # 14 Losses: {'textcat': 3.908707513363254}Epoch # 15 Losses: {'textcat': 3.90871090364098}Epoch # 16 Losses: {'textcat': 3.9087138364217537}Epoch # 17 Losses: {'textcat': 3.9087164432144874}Epoch # 18 Losses: {'textcat': 3.9087187692100116}Epoch # 19 Losses: {'textcat': 3.908720835553922} |

### 14.5.4 System Testing

Let us test a new textcategorizer component, doc.cats property holds the class labels:

| In[19] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figx_HTML.gif) | *# Test 1: This movie sucks*test1 = nlp("This movie sucks and the worst I ever saw.")test1.cats |
| Out[19] | {'Positive Sentiment': 0.05381184443831444,'Negative Sentiment': 0.9461881518363953} |

| In[20] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figy_HTML.gif) | *# Test 2: I'll watch it again, how amazing.*test2 = nlp("This movie really very great!")test2.cats |
| Out[20] | {'Positive Sentiment': 0.8159973621368408,'Negative Sentiment': 0.1840025931596756} |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figz_HTML.gif) | The small dataset trained spaCy text classifier successfully for a binary text classification problem to perform correct sentiment analysis. Now, let us perform multi-label classification |

### 14.5.5 Training TextCategorizer for Multi-Label Classification

Multi-label classification means the classifier can predict more than single label for an example text. Naturally, the classes are not mutually exclusive.

Provide training samples with at least more than 2 categories to train a multiple labelled classifier.

Construct a small training set to train spaCy‘s *TextCategorizer* for multi-label classification. This time will form a set of movie reviews, where the multi-category is:

*   ACTION.

*   SCIFI.

*   WEEKEND.

Here is a small sample dataset (*movie_comment2*):

| In[21] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figaa_HTML.gif) | movie_comment2 = [("This movie is great for weekend watching.", {"cats": {"WEEKEND": **True**}}),("This a 100% action movie, I enjoy it.", {"cats": {"ACTION": **True**}}),("Avatar is the best Scifi movie I ever seen!" , {"cats": {"SCIFI": **Tru**e}}),("Such a good Scifi movie to watch during the weekend!", {"cats": {"WEEKEND": **True**, "SCIFI": **True**}}),("Matrix a great Scifi movie with a lot of action. Pure action, great!", {"cats": {"SCIFI": **True**, "ACTION": **True**}})] |

Check dataset first:

| In[22] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figab_HTML.gif) | movie_comment2 |
| Out[22] | [('This movie is great for weekend watching.', {'cats': {'WEEKEND': True}}),('This a 100% action movie, I enjoy it.', {'cats': {'ACTION': True}}),('Avatar is the best Scifi movie I ever seen!', {'cats': {'SCIFI': True}}),('Such a good Scifi movie to watch during the weekend!',{'cats': {'WEEKEND': True, 'SCIFI': True}}),('Matrix a great Scifi movie with a lot of action. Pure action, great!',{'cats': {'SCIFI': True, 'ACTION': True}})] |

| In[23] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figac_HTML.gif) | movie_comment2[1] |
| Out[23] | ('This a 100% action movie, I enjoy it.', {'cats': {'ACTION': True}}) |

Provide examples with a single label, such as first example (the first sentence of *movie_comment2*, the second line of preceding code block), and examples with more than single label, such as fourth example of *movie_comment2*.

Import after the training set is formed.

| In[24] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figad_HTML.gif) | **import** random**import** spacy**from** spacy.training **import** Example**from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODEL*# Load* *spaCy* *NLP model*nlp = spacy.load( 'en_core_web_md' ) |

Note that the last line has different code than previous section. Import multi-label model instead of single-label model.

Next, add multi-label classifier component to nlp pipeline.

Also note that pipeline component name is textcat_multilabel as compared with previous section’s textcat:

| In[25] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figae_HTML.gif) | *# Set the threshold and model*config = {"threshold": 0.5,"model": DEFAULT_MULTI_TEXTCAT_MODEL}*# Create the* *TextCategorizer* *object (tCategorizer)*tCategorizer = nlp.add_pipe( "textcat_multilabel" , config=config) |

Add categories to *TextCategorizer* component and initialize model like previous text classifier section.

Add three labels instead of one:

| In[26] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figaf_HTML.gif) | *# Create the categorizer object with 3 categories*categories = ["SCIFI", "ACTION", "WEEKEND"]*# Using For Loop to add the 3 categories***for** category **in** categories:tCategorizer.add_label(category)*# Create the movie comment sample for training*movie_comment_exp = [Example.from_dict(nlp.make_doc(comments), category) **for** comments,category **in** movie_comment2]*# Initializer the tCategorizer*tCategorizer.initialize(**lambda**: movie_comment_exp, nlp=nlp) |

Training loop is all set to be defined.

Code functions are like previous section’s code, the only difference is component name *textcat_multilabel* in the first line:

| In[27] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figag_HTML.gif) | *# Set the training epochs and loss values*epochs=20losses = {}*# Main Loop of the program***with** nlp.select_pipes(enable="textcat_multilabel"):optimizer = nlp.resume_training()**for** i **in** range(epochs):random.shuffle(movie_comment2)**for** comments, category in movie_comment2:mdoc = nlp.make_doc(comments)exp = Example.from_dict(mdoc, category)nlp.update([exp], sgd=optimizer, losses=losses)print(losses) |
| Out[27] | {'textcat_multilabel': 6.85278207868123e-06}{'textcat_multilabel': 1.3591816482971808e-05}{'textcat_multilabel': 2.003331736943892e-05}{'textcat_multilabel': 2.6209833507095937e-05}{'textcat_multilabel': 3.211208475306648e-05}{'textcat_multilabel': 3.780755992011109e-05}{'textcat_multilabel': 4.3277938615915446e-05}{'textcat_multilabel': 4.857392603696553e-05}{'textcat_multilabel': 5.372697206951216e-05}{'textcat_multilabel': 5.867910277856936e-05}{'textcat_multilabel': 6.350277087108225e-05}{'textcat_multilabel': 6.81268817857017e-05}{'textcat_multilabel': 7.271952523524305e-05}{'textcat_multilabel': 7.709734516936351e-05}{'textcat_multilabel': 8.136703193883932e-05}{'textcat_multilabel': 8.552625510560574e-05}{'textcat_multilabel': 8.953699784797209e-05}{'textcat_multilabel': 9.34374557175488e-05}{'textcat_multilabel': 9.724928190735227e-05}{'textcat_multilabel': 0.00010092528287941605} |

The output should look like output of previous section but use multiple category for system training. Let’s test the new multi-label classifier:

| In[28] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figah_HTML.gif) | test3 = nlp("Definitely in my weekend scifi movie night list")test3.cats |
| Out[28] | {'SCIFI': 0.9995421171188354,'ACTION': 0.5897207260131836,'WEEKEND': 0.9992324113845825} |

| In[29] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figai_HTML.gif) | test4 = nlp("Go to watch action scifi movie this weekend.")test4.cats |
| Out[29] | {'SCIFI': 0.994023859500885,'ACTION': 0.9914324283599854,'WEEKEND': 0.9998989105224609} |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figaj_HTML.gif) | Although sample size is small, but the multiple textcategorizer can classify two IMDB user comments correctly into three categories: SCIFI, ACTION, and WEEKEND. Note that over thousands of IMDB user comments are required to perform a satisfactory sentiment analysis in real situations |

This section has learnt how to train a spaCy‘s *TextCategorizer* component for binary and multilabel text classifications.

Now, *TextCategorizer* will be trained on a real-world dataset for a sentiment analysis using IMDB user comments dataset.

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figak_HTML.gif) | **Workshop 5.1** **Movie comments** **from** **IMDB****.com**Movie comments is a significant classification in social media. This workshop constructs a simple movie comment classification with millions of user comments from IMDB.com, the world biggest movie social media platform.1\. Try to collect 900 comments with 300 *Good*, 300 *Average* and 300 *Bad* comments to train system. Make sure they make sense or system won’t function2\. Construct a Multi-label Classification System to create three movie comments: *Good, Average* or *Bad*3\. Train system with at least 100 epochs4\. Use 10 examples to test and see whether it works |

## 14.6 Sentiment Analysis with spaCy

### 14.6.1 IMDB Large Movie Review Dataset

This section will work on a real-world dataset using IMDB Large Movie Reviews Dataset from Kaggle ([2022](#533412_1_En_14_Chapter.xhtml_CR11)).

The original *imdb_sup.csv* dataset has 50,000 rows. They need to down-size and select first 5000 records into datafile imdb_5000.csv to speed up training. This movie reviews dataset consists of movie reviews, reviews sizes, IMDB Ratings (1–10), and Sentiment Ratings (0 or 1).

The dataset can be downloaded from workshop directory namely: imdb_sup.csv (complete dataset) or imdb_5000.csv (5000 records).

### 14.6.2 Explore the Dataset

Let us have some understanding from dataset prior sentiment analysis.

1.  1.

    First, import to read and visualize dataset:

| In[30] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figal_HTML.gif) | **import** pandas **as** pd**import** matplotlib.pyplot **as** plt**%**matplotlib inline |

1.  2.

    Read imdb_5000.csv datafile into a pandas DataFrame (mcommentDF) and output the shape of DataFrame:

| In[31] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figam_HTML.gif) | mcommentDF=pd.read_csv( 'imdb_5000.csv' ) |

| In[32] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figan_HTML.gif) | mcommentDF.shape |
| Out[32] | (5000, 3) |

Note: This IMDB movie reviews dataset contains 5000 records, each record has 3 fields attributes: Review, Rating, and Sentiment

1.  3.

    Examine rows and columns of dataset by printing the first few rows using head() method:

| In[33] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figao_HTML.gif) | mcommentDF.head() |
| Out[33] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figap_HTML.gif) |

1.  4.

    Use Review and Sentiment columns only in this workshop. Hence, drop other columns that won't use, and call dropna() method to drop the rows with missing values:

| In[34] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figaq_HTML.gif) | mcommentDF_clean = mcommentDF[[ 'Review', 'Sentiment' ]].dropna() |

| In[35] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figar_HTML.gif) | mcommentDF_clean.head() |
| Out[35] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figas_HTML.gif) |

1.  5.

    Let us look at how review scores are distributed:

| In[36] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figat_HTML.gif) | axplot=mcommentDF.Rating.value_counts().plot(kind='bar', colormap="Paired")plt.show() |
| Out[36] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figau_HTML.gif) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figav_HTML.gif) | 1\. Users prefer to give high rating, i.e. 8 or above, and 10 is the highest as shown2\. It is better to select sample set with even distribution to balance sample data rating3\. Check system performance first. If it is not as good as predicted, can use fine-tune sampling method to improve system performance |

Here use the sentiments already labeled.

1.  6.

    Plot ratings distribution:

| In[37] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figaw_HTML.gif) | axplot=mcommentDF.Sentiment.value_counts().plot (kind= 'bar', colormap="Paired")plt.show() |
| Out[37] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figax_HTML.gif) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figay_HTML.gif) | Note that rating distribution has better results than the previous one, it has higher number of positive reviews, but negative reviews are also significant as shown |

After the dataset is processed, it can be reduced to a two-column dataset with negative and positive ratings. So, call *mcommentDF.head()* again and the following result is obtained:

| In[38] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figaz_HTML.gif) | mcommentDF.head() |
| Out[38] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figba_HTML.gif) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbb_HTML.gif) | Complete dataset exploration and display review scores with class categories distribution. The dataset is ready to be processed. Drop unused columns and convert review scores to binary class labels. Let us begin with the training procedure |

### 14.6.3 Training the TextClassfier

Use multi-label classifier to train a binary text classifier this time.

1.  1.

    Import spaCy classes as follows:

| In[39] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbc_HTML.gif) | **import** spacy**import** random**from** spacy.training **import** Example**from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODEL |

1.  2.

    Create a pipeline object nlp, define classifier configuration, and add TextCategorizer component to nlp with the following configuration:

| In[40] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbd_HTML.gif) | *# Load the* *spaCy* *NLP model*nlp = spacy.load( "en_core_web_md" )*# Set the threshold and model*config = {"threshold": 0.5,"model": DEFAULT_MULTI_TEXTCAT_MODEL}*# Create the* *TextCategorizer* *object (tCategorizer)*tCategorizer = nlp.add_pipe("textcat_multilabel", config=config) |

1.  3.

    When TextCategorizer object is available, create movie comment sample object as a list and load all user comments and categories into it.

| In[41] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbe_HTML.gif) | *# Create the* *IMDB* *movie comment sample object*movie_comment_exp = []*# Load all the* *IMDB* *user comments and categories***for** idx, rw **in** mcommentDF.iterrows():comments = rw["Review"]rating = rw["Sentiment"]category = {"POS": **True**, "NEG": **False**} **if** rating == 1 **else** {"NEG": **True**, "POS": **False**}movie_comment_exp.append(Example.from_dict(nlp.make_doc(comments), {"cats": category})) |

1.  4.

    Let us check *movie_comment_exp*:

| In[42] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbf_HTML.gif) | movie_comment_exp[0] |
| Out[42] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbg_HTML.gif) |

1.  5.

    Use POS and NEG labels for positive and negative sentiment respectively. Introduce these labels to the new component and initialize it with examples.

| In[43] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbh_HTML.gif) | *# Add the two sentiment categories into tCategorizer*tCategorizer.add_label("POS")tCategorizer.add_label("NEG")tCategorizer.initialize(**lambda**: movie_comment_exp, nlp=nlp) |

| In[44] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbi_HTML.gif) | tCategorizer |
| Out[44] | <spacy.pipeline.textcat_multilabel.MultiLabel_*TextCategorizer* at 0x2626f9c4ee0> |

1.  6.

    Define training loop by examining the training set for two epochs but can examine further if necessary. The following code snippet will train the new text categorizer component:

| In[45] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbj_HTML.gif) | *# Set the training epochs to 2 to save time*epochs = 2*# Main program loop***with** nlp.select_pipes(enable="textcat_multilabel"):optimizer = nlp.resume_training()**for** i **in** range(epochs):random.shuffle(movie_comment_exp)**for** exp **in** movie_comment_exp:nlp.update([exp], sgd=optimizer) |

1.  7.

    Test how text classifier component works for two example sentences:

| In[46] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbk_HTML.gif) | test5 = nlp("This is the best movie that I have ever watched") |

| In[47] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbl_HTML.gif) | test5.cats |
| Out[47] | {'POS': 0.9857660531997681, 'NEG': 0.018266398459672928} |

| In[48] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbm_HTML.gif) | test6 = nlp("This movie is so bad") |

| In[49] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbn_HTML.gif) | test6.cats |
| Out[49] | {'POS': 0.1364014744758606, 'NEG': 0.8908849358558655} |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbo_HTML.gif) | Note both NEG and POS labels appeared in prediction results because it used multi-label classifier. The results are satisfactory, but it can improve if the numbers for training epochs are increased. The first sentence has a high positive probability output, and the second sentence has predicted as negative with a high probability |

SpaCy’s text classifier component training is completed.

The next section will explore Kera, a popular deep leaning library and how to write Keras code for text classification with another machine learning library—TensorFlow‘s Keras API.

## 14.7 Artificial Neural Network in a Nutshell

This workshop section will learn how to incorporate spaCy technology with ANN (Artificial Neural Networks) technology using TensorFlow and its Keras package (Géron [2019](#533412_1_En_14_Chapter.xhtml_CR9); Kedia and Rasu [2020](#533412_1_En_14_Chapter.xhtml_CR12); TensorFlow [2022](#533412_1_En_14_Chapter.xhtml_CR21)).

A typical ANN has:

1.  1.

    Input layer consists of input neurons, or nodes.

2.  2.

    Hidden layer consists of hidden neurons, or nodes.

3.  3.

    Output layer consists of output neurons, or nodes

ANN will learn knowledge by its network weights update through network training with sufficient sample inputs and target outputs pairs. The network can predict or match unseen inputs to corresponding output result after it had sufficient training to a predefined accuracy. A typical ANN architecture is shown in Fig. [14.4](#533412_1_En_14_Chapter.xhtml_Fig4).![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig4_HTML.png)

Fig. 14.4

System architecture of ANN

## 14.8 An Overview of TensorFlow and Keras

TensorFlow (Géron [2019](#533412_1_En_14_Chapter.xhtml_CR9); TensorFlow [2022](#533412_1_En_14_Chapter.xhtml_CR21)) is a popular Python tool widely used for machine learning. It has huge community support and great documentation available at TensorFlow official site (TensorFlow [2022](#533412_1_En_14_Chapter.xhtml_CR21)), while Keras is a Python based deep learning tool that can be integrated with Python platforms such as TensorFlow, Theano, and CNTK.

TensorFlow 1 was disagreeable to symbolic graph computations and other low-level computations, but TensorFlow 2 initiated great changes in machine learning methods allowing developers to use Keras with TensorFlow’s low-level methods. Keras is popular in R&D because it supports rapid prototyping and user-friendly API to neural network architectures (Kedia and Rasu [2020](#533412_1_En_14_Chapter.xhtml_CR12); Srinivasa-Desikan [2018](#533412_1_En_14_Chapter.xhtml_CR20)).

Neural networks are commonly used for computer vision and NLP tasks including object detection, image classification, scene understanding, text classification, POS tagging, text summarization, and natural language generation.

TensorFlow 2 will be used to study the details of a neural network architecture for text classification with tf.keras implementation throughout this section.

## 14.9 Sequential Modeling with LSTM Technology

Long-Short Term Memory network (LSTM network) is one of the significant recurrent networks used in various machine learning applications such as NLP applications nowadays (Ekman [2021](#533412_1_En_14_Chapter.xhtml_CR6); Korstanje [2021](#533412_1_En_14_Chapter.xhtml_CR14)).

RNNs are special neural networks that can process sequential data in steps.

All inputs and outputs are independent but not for text data in neural networks. Every word’s presence depends on neighboring words, e.g. a word is predicted by considering all preceding predicted words and stored the past sequence token of words within a LTSM cell in a machine translation task. A LSTM is showed in Fig. [14.5](#533412_1_En_14_Chapter.xhtml_Fig5).![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig5_HTML.png)

Fig. 14.5

RNN with LSTM technology

An LSTM cell is moderately complex than an RNN cell, but computation logic is identical. A diagram of a LSTM cell is shown in Fig. [14.6](#533412_1_En_14_Chapter.xhtml_Fig6). Note that input and output steps are identical to RNN counterparts:![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig6_HTML.png)

Fig. 14.6

Architecture of LSTM cell

Keras has extensive support for RNN variations GRU, LSTM, and simple API for training RNNs. RNN variations are crucial for NLP tasks as language data’s nature is sequential, i.e. text is a sequence of words, speech is a sequence of sounds, and so on.

Since the type of statistical model has identified in the design, it can transform a sequence of words into a word IDs sequence and build vocabulary with Keras preprocessing module simultaneously.

## 14.10 Keras Tokenizer in NLP

Text is a sequence of words or characters data. A sentence can be fed by a tokens sequence. Hence, tokens are to be vectorized first by the following steps:

1.  1.

    Tokenize each utterance and turn these utterances into a sequence of tokens.

2.  2.

    Build a vocabulary from set of tokens presented in step 1\. These are tokens to be recognized by neural network design.

3.  3.

    Create a vocabulary and assign ID to each token.

4.  4.

    Map token vectors with corresponding token IDs.

Let us look at a short example of a corpus for three sentences:

| In[50] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbp_HTML.gif) | testD = [ "I am going to buy a gift for Christmas tomorrow morning.","Yesterday my mom cooked a wonderful meal.","Jack promised he would remember to turn off the lights." ] |

| In[51] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbq_HTML.gif) | testD |
| Out[51] | ['I am going to buy a gift for Christmas tomorrow morning.','Yesterday my mom cooked a wonderful meal.','Jack promised he would remember to turn off the lights.'] |

Let us tokenize words into utterances:

| In[52] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbr_HTML.gif) | **import** spacy*# Load the NLP model*nlp = spacy.load("en_core_web_md")*# Create the utterances object*utterances = [[token.text **for** token **in** nlp(utterance)] **for** utterance **in** testD]**for** utterance **in** utterances:utterance |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbs_HTML.gif) | All tokens of doc object generated by calling nlp(sentence) are iterated in the preceding code. Note that punctuation marks have not filtered as this filtering depends on the task, e.g. punctuation marks such as ‘!’, Correlate to the result in sentiment analysis, they are preserved in this example |

Build vocabulary and token sequences into token-ID sequences using *Tokenizer* as shown:

| In[53] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbt_HTML.gif) | ***# Import Tokenizer*****from** tensorflow.keras.preprocessing.text **import** Tokenizer*# Create tokenizer object (ktoken)*ktoken = Tokenizer(lower=True) |

| In[54] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbu_HTML.gif) | ktoken.fit_on_texts(testD)ktoken |
| Out[54] | <keras_preprocessing.text.Tokenizer at 0x2322f3ae970> |

| In[55] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbv_HTML.gif) | ktoken.word_index |
| Out[55] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbw_HTML.gif) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbx_HTML.gif) | The following are performed in the above codes:1\. Import Tokenizer from Keras text preprocessing module2\. Create a tokenizer object (*ktoken*) with parameter lower=True, which means tokenizer should lower all words for vocabulary formation3\. Call *ktoken.fit_on_texts* on data to form vocabulary. *fit_on_text* work on a tokens sequence; input should always be a list of tokens4\. Examine vocabulary by printing *ktoken.word_index*. *Word_index* is a dictionary where keys are vocabulary tokens and values are token-IDs |

Call *ktoken.texts_to_sequences()* method to retrieve a token ID.

Notice that the input to this method should always be a list, even if single token is fed.

Feed one-word input as a list (notice list brackets) in the following code segment:

| In[56] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figby_HTML.gif) | ktoken.texts_to_sequences(["Christmas"]) |
| Out[56] | [[9]] |

| In[57] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figbz_HTML.gif) | ktoken.texts_to_sequences(["cooked", "meal"]) |
| Out[57] | [[15], [18]] |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figca_HTML.gif) | 1\. Note token-IDs start from 1 and not 0\. 0 is a reserved value, which means a padding value with specific meaning2\. Keras cannot process utterances of different lengths, hence need to pad all utterances3\. Pad each sentence of dataset to a maximum length by adding padding utterances either at the start or end of utterances4\. Keras inserts 0 for the padding which means it is a padding value without a token |

Let us understand how padding works with a simple example.

| In[58] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcb_HTML.gif) | # Import the pad_sequences package**from** tensorflow.keras.preprocessing.sequence **import** pad_sequences*# Create the utterance sequences*seq_utterance = [[7], [8,1], [9,11,12,14]]*# Define Maximum Length (MLEN)*MLEN=4*# Pad the utterance sequences.*pad_sequences(seq_utterance, MLEN, padding="post") |
| Out[58] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcc_HTML.gif) |

| In[59] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcd_HTML.gif) | pad_sequences(seq_utterance, MLEN, padding="pre") |
| Out[59] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figce_HTML.gif) |

Call pad_sequences on this sequences list and every sequence is padded with zeros so that its length reaches MAX_LEN = 4 which is the length of the longest sequence. Then pad sequences from the right or left with *post* and *pre* options. Sentences with post option were padded in the preceding code, hence the sentences were padded from the right.

When these sequences are organized, the complete text preprocessing steps are as follows:

| In[60] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcf_HTML.gif) | *# Import the Tokenizer and pad sequences package***from** tensorflow.keras.preprocessing.text **import** Tokenizer**from** tensorflow.keras.preprocessing.sequence **import** pad_sequences*# Create the token object*ktoken = Tokenizer(lower=**True**)ktoken.fit_on_texts(testD)*# Create the sequence utterance object*sutterance = ktoken.texts_to_sequences(testD)MLEN=7*# Pad the utterance sequences*pseq_utterance = pad_sequences(sutterance, MLEN, padding="post")pseq_utterance |
| Out[60] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcg_HTML.gif) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figch_HTML.gif) | Transform utterances into a token-IDs sequence for tokens vectorization so that utterances will be ready to feed into neural network |

### 14.10.1 Embedding Words

Tokens can be transformed into token vectors. Embedding tokens into vectors occurred via a lookup embedding table. Each row holds a token vector indexed by token-IDs, hence the flow of obtaining a token vector is as follows:

1.  1.

    token->token-ID: A token-ID is assigned with each token with Keras’ Tokenizer in previous section. Tokenizer holds all vocabularies and maps each vocabulary token to an ID.

2.  2.

    token-ID->token vector: A token-ID is an integer that can be used as an index to embed table's rows. Each token-ID corresponds to one row and when a token vector is required, first obtain its token-ID and lookup in the embedding table rows with this token-ID.

A sample of embedding words into token vectors is shown in Fig. [14.7](#533412_1_En_14_Chapter.xhtml_Fig7).![](images/533412_1_En_14_Chapter/533412_1_En_14_Fig7_HTML.png)

Fig. 14.7

A sample of embedding words into token vectors

Remember when a list of utterances began in the previous section:

1.  1.

    Each utterance is divided into tokens and built a vocabulary with Keras’ Tokenizer.

2.  2.

    The Tokenizer object held a token index with a token->token-ID mapping.

3.  3.

    When a token-ID is obtained, lookup to embedding table rows with this token-ID to acquire a token vector.

4.  4.

    This token vector is fed to neural network.

There are several steps to transform sentences into vectors as training a neural network is complex.

A LSTM neural network architecture can be designed to perform model training after these preliminary steps.

## 14.11 Movie Sentiment Analysis with LTSM Using Keras and spaCy

This section will demonstrate the design of LSTM-based RNN text classifier for sentiment analysis with steps below:

1.  1.

    Data retrieve and preprocessing.

2.  2.

    Tokenize review utterances with padding.

3.  3.

    Create utterances pad sequence and put into Input Layer.

4.  4.

    Vectorize each token and verified by token-ID in Embedding Layer.

5.  5.

    Input token vectors into LSTM.

6.  6.

    Train LSTM network.

Let us start by recalling the dataset again.

### 14.11.1 Step 1: Dataset

IMDB movie reviews identical dataset from sentiment analysis with spaCy section will be used. They had already processed with *pandas* and condensed into two columns with binary labels.

Reload reviews table and perform data preprocessing as done in previous section to ensure the data is up to date:

| In[61] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figci_HTML.gif) | **import** pandas **as** pd**import** matplotlib.pyplot **as** plt**%**matplotlib inline*# Create the movie comment DataFrame and display the statistics*mcommentDF=pd.read_csv('imdb_5000.csv')mcommentDF = mcommentDF[['Review','Sentiment']].dropna()axplot=mcommentDF.Sentiment.value_counts().plot(kind='bar', colormap="Paired")plt.show() |
| Out[61] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcj_HTML.gif) |

Here is how *mcommentDF* dataset should look:

| In[62] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figck_HTML.gif) | mcommentDF.head() |
| Out[62] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcl_HTML.gif) |

Next, extract review text and review label from each dataset row and add them into Python lists:

| In[63] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcm_HTML.gif) | # Import spaCy**import** spacy# Load the spaCy NLP modelnlp = spacy.load("en_core_web_md") |

| In[64] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcn_HTML.gif) | *# Create movie comment sample and categories objects*movie_comment_exp = []categories = []*# Perform Tokenization***for** idx, rw **in** mcommentDF.iterrows():comments = rw["Review"]rating = rw["Sentiment"]categories.append(rating)mtoks = [token.text **for** token **in** nlp(comments)]movie_comment_exp.append(mtoks) |

| In[65] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figco_HTML.gif) | movie_comment_exp[0] |
| Out[65] | ['*', '*', 'Possible', 'Spoilers', '*', '*'] |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcp_HTML.gif) | Note that a list of words to *movie_comment_exp* has added, hence each element of this list is a list of tokens. Next, invoke Keras' Tokenizer on this tokens list to build vocabulary |

### 14.11.2 Step 2: Data and Vocabulary Preparation

Since the dataset had already processed, tokenize dataset sentences and build a vocabulary.

1.  1.

    Import necessary Python packages.

| In[66] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcq_HTML.gif) | # Import Tokenizer, pad_sequences**from** tensorflow.keras.preprocessing.text **import** Tokenizer**from** tensorflow.keras.preprocessing.sequence **import** pad_sequences**import** numpy **as** np |

1.  2.

    Feed ktoken into token list and convert them into IDs by calling texts_to_sequences:

| In[67] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcr_HTML.gif) | *# Create ktoken and perform tokenization*ktoken = Tokenizer(lower=**True**)ktoken.fit_on_texts(movie_comment_exp)*# Create utterance sequences object*seq_utterance = ktoken.texts_to_sequences(movie_comment_exp) |

1.  3.

    Pad short utterance sequences to a maximum length of 50\. This will truncate long reviews to 50 words:

| In[68] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcs_HTML.gif) | *# Set the max length to 50*MLEN = 50*# Create pad utterance sequence object*ps_utterance = pad_sequences(seq_utterance, MLEN, padding="post") |

1.  4.

    Convert this list of reviews and labels to numpy arrays:

| In[69] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figct_HTML.gif) | *# Convert the ps_utterance into numpy arrays*ps_utterance = np.array(ps_utterance)*# Create the category list (catlist)*catlist = np.array(categories) |

| In[70] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcu_HTML.gif) | catlist = catlist.reshape(catlist.shape[0] , 1) |

| In[71] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcv_HTML.gif) | catlist.shape |
| Out[71] | (5000, 1) |

All basic preparation works are completed at present to create a LSTM network and input data.

Load TensorFlow Keras related modules:

| In[72] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcw_HTML.gif) | *# Import the* *LSTM* *model and the optimizers***from** tensorflow.keras.models **import** Model**from** tensorflow.keras.layers **import** Input, LSTM, Dense, Embedding**from** tensorflow.keras **import** optimizers |

### 14.11.3 Step 3: Implement the Input Layer

| In[73] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcx_HTML.gif) | utterance_input = Input(shape=(**None**,)) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcy_HTML.gif) | Do not confuse ***None*** as input shape. Here, *None* means that dimension can be any scalar number. So, use this expression when Keras infers the input shape |

### 14.11.4 Step 4: Implement the Embedding Layer

Create an Embedding Layer as follows:

| In[74] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figcz_HTML.gif) | *# Create the Embedding_Layer*embedding = Embedding(input_dim = len(ktoken.word_index)+1,output_dim = 100)(utterance_input) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figda_HTML.gif) | 1\. When defining embedding layer, input dimension should always be tokens number in the vocabulary (+1 because the indices start from 1 and not 0\. Index 0 is reserved for padding value)2\. Here, 100 is selected as the output shape, hence token vectors for vocabulary tokens will be 100-dimensional. Popular numbers for token vector dimensions are 50, 100, and 200 depending on task complexity |

### 14.11.5 Step 5: Implement the LSTM Layer

Create LSTM_Layer:

| In[75] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdb_HTML.gif) | *# Create the* *LSTM**_Layer*LSTM_layer = LSTM(units=256)(embedding) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdc_HTML.gif) | Here, *units* = 256 is the dimension of hidden state. LSTM output shape and hidden state shape are identical due to LSTM architecture. |

### 14.11.6 Step 6: Implement the Output Layer

When a 256-dimensional vector from LSTM layer has obtained, it will be condensed into a 1-dimensional vector (possible values of this vector are 0 and 1, which are class labels):

| In[76] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdd_HTML.gif) | *# Create the Output Layer*outlayer = Dense(1, activation="sigmoid")(LSTM_layer) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figde_HTML.gif) | A sigmoid function is an S-shaped function used as an activation function to map its input to a [0-1] range in output layer. It is commonly used in many neural networks |

### 14.11.7 Step 7: System Compilation

After the model has defined, it required to compile with an optimizer, a loss function, and an evaluation metric:

| In[77] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdf_HTML.gif) | *# Create the* *IMDB* *User Review* *LSTM* *Model (imdb_mdl)*imdb_mdl = Model(inputs=[utterance_input],outputs=[outlayer]) |

Let us look at an *imdb_mdl* model setup:

| In[78] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdg_HTML.gif) | imdb_mdl.summary() |
| Out[78] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdh_HTML.gif) |

Next, invoke model compilation:

| In[79] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdi_HTML.gif) | imdb_mdl.compile(optimizer="adam", loss="binary_crossentropy", metrics=["accuracy"]) |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdj_HTML.gif) | 1\. Use ADAM (adaptive moment estimation) as optimizer for LSTM training for imdb_mdl LSTM model2\. Use binary cross-entropy as loss function3\. A list of supported performance metrics can be found in Keras official site (Keras [2022](#533412_1_En_14_Chapter.xhtml_CR13)) |

### 14.11.8 Step 8: Model Fitting and Experiment Evaluation

Feed *imdb_mdl* model to data with 5 epochs to reduce time:

| In[80] | ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdk_HTML.gif) | *# Model fitting by using 5 epochs*imdb_mdl.fit(x=ps_utterance,y=catlist,batch_size=64,epochs=5,validation_split=0.3) |
| Out[80] | Epoch 1/555/55 [=====] - 30s 528ms/step - loss: 0.6062 - accuracy: 0.6591 - val_loss: 0.5078 - val_accuracy: 0.7427Epoch 2/555/55 [=====] - 28s 501ms/step - loss: 0.2577 - accuracy: 0.9054 - val_loss: 0.4609 - val_accuracy: 0.7893Epoch 3/555/55 [=====] - 26s 465ms/step - loss: 0.0940 - accuracy: 0.9737 - val_loss: 0.8353 - val_accuracy: 0.7580Epoch 4/555/55 [=====] - 24s 432ms/step - loss: 0.0357 - accuracy: 0.9911 - val_loss: 0.9209 - val_accuracy: 0.7633Epoch 5/555/55 [=====] - 24s 438ms/step - loss: 0.0314 - accuracy: 0.9917 - val_loss: 0.5480 - val_accuracy: 0.7793<keras.callbacks.History at 0x26289a53f10> |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdl_HTML.gif) | 1\. x is a list of *ps_utterance* for network training and y is the list of categories (catlist). The epochs parameter is set to 5 to process 5 passes over the data2\. Data has processed 5 times in parameter batch_size = 64 means a batch of 64 training utterances are fed into the memory at a time due to memory limitations3\. The *validation_split* = 0.3 means 70% of dataset are used for training and 30% are used for system validation4\. An experiment validation accuracy rate 0.7793 is acceptable for a basic LSTM network training for 5 epochs only |

| ![](images/533412_1_En_14_Chapter/533412_1_En_14_Figdm_HTML.gif) | **Workshop 5.2 Further Exploration of** **LSTM** **model on Movie Sentiment Analysis**1\. Follow Workshop 14.1 logic and use rating (0–10) field of IMDB movie reviews dataset to reconstruct a LSTM for sentiment analysis into 3 categories: Positive, Neutral and Negative2\. Verify training performance3\. Experiment with the code further by placing dropout layers at different locations such as after embedding layer or, after LSTM layer4\. Try different values for embedding dimensions such as 50, 150, and 200 to observe change in accuracy5\. Experiment with different values instead of 256 at LSTM layer's hidden dimension. Try different parameters for each to perform simulations and see whether the best configuration can be found |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_15](https://doi.org/10.1007/978-981-99-1999-4_15)

# 15. Workshop#6 Transformers with spaCy and TensorFlow (Hour 11–12)

Raymond S. T. Lee^([1](#533412_1_En_15_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 15.1 Introduction

In Chap. [8](#533412_1_En_8_Chapter.xhtml), the basic concept about Transfer Learning, its motivation and related background knowledge such as Recurrent Neural Networks (RNN) with Transformer Technology and BERT model are introduced.

This workshop will learn about the latest topic Transformers in NLP, how to use them with TensorFlow and spaCy. First, we will learn about Transformers and Transfer learning. Second, we will learn about a commonly used Transformer architecture—Bidirectional Encoder Representations from Transformers (BERT) as well as to how BERT Tokenizer and WordPiece algorithms work.

Further, we will learn how to start with pre-trained transformer models of HuggingFace library (HuggingFace [2022](#533412_1_En_15_Chapter.xhtml_CR11)) and practice to fine-tune HuggingFace Transformers with TensorFlow and Keras (TensorFlow [2022](#533412_1_En_15_Chapter.xhtml_CR21); Keras [2022](#533412_1_En_15_Chapter.xhtml_CR14)) followed by how spaCy v3.0 (spaCy [2022](#533412_1_En_15_Chapter.xhtml_CR18)) integrates transformer models as pre-trained pipelines. These techniques and tools will be used in the last workshop for building a Q&A chatbot.

Hence, this workshop will cover the following topics:

*   Transformers and Transfer Learning.

*   Understanding BERT.

*   Transformers and TensorFlow.

*   Transformers and spaCy.

## 15.2 Technical Requirements

Transformers, TensorFlow and spaCy (TensorFlow [2022](#533412_1_En_15_Chapter.xhtml_CR21); spaCy [2022](#533412_1_En_15_Chapter.xhtml_CR18)) are to be installed in own PC/notebook computer.

All source codes for this workshop can be downloaded from GitHub archive on NLPWorkshop6 (NLPWorkshop6 [2022](#533412_1_En_15_Chapter.xhtml_CR16)).

Use pip install commands to install the following packages:

*   pip install spacy.

*   pip install TensorFlow (note: version 2.2 or above).

*   pip install transformers.

## 15.3 Transformers and Transfer Learning in a Nutshell

Transformers in NLP is an innovative idea which aims to solve sequential modelling tasks and targets problems introduced by Long-Short-Term-Memory (LSTM) architecture (Ekman [2021](#533412_1_En_15_Chapter.xhtml_CR6); Korstanje [2021](#533412_1_En_15_Chapter.xhtml_CR15)).

It is a contemporary machine learning concept and architecture introduced by Vaswani et al. ([2017](#533412_1_En_15_Chapter.xhtml_CR23)) in research paper *Attention Is All You Need*. It explained that “The Transformer is the first transduction model relying entirely on self-attention to compute representations of its input and output without using sequence-aligned RNNs or convolution.”

Transduction in this context means transforming input words to output words by transforming input words and sentences into vectors. A transformer is trained on a large corpus such as Wiki or news. These vectors will be used to convey information regarding word semantics, sentence structures, and sentence semantics for downstream tasks.

Word vectors like Glove and FastText are already trained on Wikipedia corpus that can be used in semantic similarity calculations, hence, Transfer Learning means to import knowledge from pre-trained word vectors or pre-trained statistical models.

Transformers offer many pre-trained models to perform NLP tasks such as text classification, text summarization, question answering, machine translation, and natural language generation in over 100 languages. It aims to make state-of-the-art NLP accessible to everyone (Bansal [2021](#533412_1_En_15_Chapter.xhtml_CR4); Rothman [2022](#533412_1_En_15_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_1_En_15_Chapter.xhtml_CR22); Yıldırım and Asgari-Chenaghlu [2021](#533412_1_En_15_Chapter.xhtml_CR24)).

A list of Transformer models provided by HuggingFace ( [2022](#533412_1_En_15_Chapter.xhtml_CR11)) is shown in Fig. [15.1](#533412_1_En_15_Chapter.xhtml_Fig1). Each model is named with a combination of architecture names such as BERT or DistilBert, possibly a language code, i.e. en, de, multilingual, which is located at the left side of the figure, and information regarding whether the model is cased or uncased i.e. distinguish between uppercase and lowercase characters.![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig1_HTML.png)

Fig. 15.1

Sample Input Texts and their corresponding Output Class Labels

Task names are also listed at the left-hand side. Each model is labeled with a task name such as text classification or machine translation for Q&A chatbot.

## 15.4 Why Transformers?

Let us review text classification with spaCy in LSTM architecture.

LSTMs work for modelling text effectively, but there are shortcomings:

*   LSTM architecture has difficulties in learning long texts sometimes. Statistical dependencies in a long text have problems represented by LSTM because it can fail to recall words processed earlier as time steps progress.

*   LSTMs are sequential which means that a single word can process at each time step but is impossible to parallelizing learning process causing bottleneck.

Transformers address these problems by not using recurrent layers at all, their architecture is different from LSTM architecture (Bansal [2021](#533412_1_En_15_Chapter.xhtml_CR4); Rothman [2022](#533412_1_En_15_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_1_En_15_Chapter.xhtml_CR22); Yıldırım and Asgari-Chenaghlu [2021](#533412_1_En_15_Chapter.xhtml_CR24)). A Transformer architecture has an input encoder block at the left, called Encoder, and an output decoder at the right called Decoder as shown in Fig. [15.2](#533412_1_En_15_Chapter.xhtml_Fig2).![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig2_HTML.png)

Fig. 15.2

Transformer architecture

The architecture is catered for a machine translation task, input is a sequence of words from source language, and output is a sequence of words in target language. Encoder generates a vector representation of input words and passes them to decoder where the word vector transfer is represented by an arrow from encoder block to decoder block direction. Decoder extracts input word vectors, transforms output words into word vectors, and generates the probability of each output word.

There are feedforward layers, which are dense layers in encoder and decoder blocks used for text classification with spaCy. The innovative transformers can place in a Multi-Head Attention block to create a dense representation for each word with self-attention mechanism. This mechanism relates each word in input sentence to other words in the input sentence. Word embedding is calculated by taking a weighted average of other words’ embeddings, and each word significance can be calculated in input sentence to enable the architecture focus on each input word sequentially.

A self-attention mechanism of how input words at the left-hand side attend input word *it* at the right-hand side is shown in Fig. [15.3](#533412_1_En_15_Chapter.xhtml_Fig3). Dark colors represented relevance, phrase *the animal* are related to *it* than other words in the sentence. This signified transformer can resolve many semantic dependencies in a sentence and used in different tasks such as text classification and machine translation since they have several architectures depending on tasks. BERT is a popular architecture to be used.![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig3_HTML.png)

Fig. 15.3

Illustration of the self-attention mechanism

## 15.5 An Overview of BERT Technology

### 15.5.1 What Is BERT?

BERT is introduced in a Google’s original research paper published by Devlin et al. ([2019](#533412_1_En_15_Chapter.xhtml_CR5)), the complete Google BERT model can be downloaded from Google’s GitHub archive (GoogleBert [2022](#533412_1_En_15_Chapter.xhtml_CR9)).

It has the following output features (Bansal [2021](#533412_1_En_15_Chapter.xhtml_CR4); Rothman [2022](#533412_1_En_15_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_1_En_15_Chapter.xhtml_CR22); Yıldırım and Asgari-Chenaghlu [2021](#533412_1_En_15_Chapter.xhtml_CR24)):

*   Bidirectional: Each input sentence text data training is processed from left to right and from right to left.

*   Encoder: An encoder encodes input sentence.

*   Representations: A representation is a word vector.

*   Transformers: A transformer-based architecture.

BERT is a trained transformer encoder stack. The input is a sentence, and the output is a sequence of word vectors. Word vectors are contextual which means that a word vector is assigned to a word based on input sentence. In short, BERT outputs contextual word representations as shown in Fig. [15.4](#533412_1_En_15_Chapter.xhtml_Fig4).![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig4_HTML.png)

Fig. 15.4

Word vector for the word “bank”

It is noted that word *bank* has different meanings in these two sentences, word vectors are the same because Glove and FastText are static. Each word has only one vector and vectors are saved to a file after training. Then, these pre-trained vectors can be downloaded to our application. BERT word vectors are dynamic on the contrary. It can generate different word vectors for the same word depending on input sentence. Word vectors generated by BERT are shown in Fig. [15.5](#533412_1_En_15_Chapter.xhtml_Fig5) against the counterpart shown in Fig. [15.4](#533412_1_En_15_Chapter.xhtml_Fig4):![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig5_HTML.png)

Fig. 15.5

Two distinct word vectors generated by BERT for the same word *bank* in two different contexts

### 15.5.2 BERT Architecture

BERT is a transformer encoder stack, which means several encoder layers are stacked on top of each other. The first layer initializes word vectors randomly, and then each encoder layer transforms output of the previous encoder layer. Figure [15.6](#533412_1_En_15_Chapter.xhtml_Fig6) illustrates two BERT model sizes: BERT Base and BERT Large.![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig6_HTML.png)

Fig. 15.6

BERT Base and Large architectures (having 12 and 24 encoder layers, respectively)

BERT Base and BERT Large have 12 and 24 encoder layers to generate word vectors sizes of 768 and 1024 comparatively.

BERT outputs word vectors for each input word. A high-level overview of BERT inputs and outputs is illustrated in Fig. [15.7](#533412_1_En_15_Chapter.xhtml_Fig7). It showed that BERT input should be in a special format to include special tokens such as CLS.![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig7_HTML.png)

Fig. 15.7

BERT model input word and output word vectors

### 15.5.3 BERT Input Format

After learning BERT basic architecture, let us look at how to generate output vectors using BERT.

BERT input format can represent a single sentence and a pair of sentences in a single sequence of tokens (for tasks such as question answering and semantic similarity, we input two sentences to the model).

BERT works with a special tokens class and a special tokenization algorithm called WordPiece.

There are several types of special tokens [CLS], [SEP], and [PAD]:

*   [CLS] is the first special token type for every input sequence. This token is a quantity of input sentence for classification tasks but disregard non-classification tasks.

*   [SEP] is a sentence separator. If the input is a single sentence, this token will be placed at the end of sentence, i.e. [CLS] sentence [SEP], or to separate two sentences, i.e. [CLS] sentence1 [SEP] sentence2 [SEP].

*   [PAD] is a special token for padding. The padding values can generate sentences from dataset with equal length. BERT receives sentences with fixed length only, hence, padding short sentences is required prior feeding to BERT. The tokens maximum length can feed to BERT is 512.

It was learnt that a sentence can feed to Keras model one word at a time, input sentences can be tokenized into words using spaCy tokenizer, but BERT works differently as it uses WordPiece tokenization. A *word piece* is literally a piece of a word.

WordPiece algorithm breaks down words into several subwords, its logic behind is to break down complex/long tokens into tokens, e.g. the word *playing* is tokenized as play + ##ing. A ## character is placed before every word piece to indicate that this token is not a word from language’s vocabulary but is a word piece.

Let us look at some examples:

| playing play, ##ingplayed play, ##edgoing go, ##ingvocabulary = [play, go, ##ing, ##ed] |

It can concise language vocabulary as WordPiece groups common subwords.

WordPiece tokenization can divide rare/unseen words into their subwords.

After input sentence is tokenized and special tokens are added, each token is converted to its ID and feed token-ID sequences to BERT.

An input sentence transformed into BERT input format is illustrated in Fig. [15.8](#533412_1_En_15_Chapter.xhtml_Fig8).![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig8_HTML.png)

Fig. 15.8

Transforming an input sentence into BERT input format

BERT Tokenizer has several methods to perform above tasks but it has an encoding method that combines these steps into a single step.

### 15.5.4 How to Train BERT?

BERT originators stated that “We then train a large model (12-layers to 24-layers Transformer) on a large corpus (Wikipedia + BookCorpus) for a long time (1 M update steps), and that is BERT” in Google Research’s BERT GitHub repository (GoogleBert [2022](#533412_1_En_15_Chapter.xhtml_CR9)).

BERT is trained by masked language model (MLM) and next sentence prediction (NSP).

Language modelling is the task of predicting the next token given the sequence of previous tokens. For example, given the sequence of words *Yesterday I visited*, a language model can predict the next token as one of the tokens *church*, *hospital*, *school*, and so on.

MLM is different. A percentage of tokens are masked randomly to replace a [MASK] token and presume MLM predicts the masked words.

BERT’s masked language model is implemented as follows:

1.  1.

    select 15 input tokens randomly.

2.  2.

    80% of selected tokens are replaced by [MASK].

3.  3.

    10% of selected tokens are replaced by another token from vocabulary.

4.  4.

    10% remain unchanged.

A training sentence to LMM example is as follows:

![](images/533412_1_En_15_Chapter/533412_1_En_15_Figa_HTML.png)

NSP is the task of predicting the next sentence given by an input sentence. There are two sentences fed to BERT and presume BERT predicts sentences order if second sentence is followed by first sentence.

An input of two sentences separated by a [SEP] token to NSP example is as follows:

![](images/533412_1_En_15_Chapter/533412_1_En_15_Figb_HTML.png)

It showed that second sentence can follow first sentence, hence, the predicted label is IsNext.

Here is another example:

![](images/533412_1_En_15_Chapter/533412_1_En_15_Figc_HTML.png)

This example showed that the pair of sentences generate a *NotNext* label without contextual or semantical relevance.

## 15.6 Transformers with TensorFlow

Pre-trained transformer models are provided to program developers in open sources by many organizations including Google (GoogleBert [2022](#533412_1_En_15_Chapter.xhtml_CR9)), Facebook (Facebook-transformer [2022](#533412_1_En_15_Chapter.xhtml_CR7)), and HuggingFace (HuggingFace_transformer [2022](#533412_1_En_15_Chapter.xhtml_CR12)).

HuggingFace is an AI company focuses on NLP apportioned to open source.

These pre-trained models and agreeable interfaces can integrate transformers into Python code, as interfaces are compatible with either PyTorch or TensorFlow or both. HuggingFace‘s pre-trained transformers and their TensorFlow interface to transformer models will be used in this workshop.

### 15.6.1 HuggingFace Transformers

This section will explore HuggingFace‘s pre-trained models, TensorFlow interface and its conventions. HuggingFace offers several models as in Fig. [15.1](#533412_1_En_15_Chapter.xhtml_Fig1). Each model is dedicated to a task such as text classification, question answering, and sequence-to-sequence modelling.

A HuggingFace documentation of a distilbert-base-uncased-distilled-squad model is shown in Fig. [15.9](#533412_1_En_15_Chapter.xhtml_Fig9). A Question-Answering task tag is assigned to the upper-left corner in the documentation followed by supporting deep learning libraries PyTorch, TensorFlow, TFLite, TFSavedModel, training dataset, e.g. squad, model language, e.g. en for English; the license and base model’s name, e.g. DistilBERT.![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig9_HTML.png)

Fig. 15.9

Documentation of the distilbert-base-uncased-distilled-squad model

Some models are trained with similar algorithms that belong to identical model family. For example, the DistilBERT family has many models such as distilbert-base-uncased and distilbert-multilingual-cased. Each model name includes information such as casing to distinguish uppercase/lowercase or model language such as en, de, or multilingual.

HuggingFace documentation provides information about each model family with individual model’s API in detail. Lists of available models and BERT model architecture variations are shown in Fig. [15.10](#533412_1_En_15_Chapter.xhtml_Fig10).![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig10_HTML.png)

Fig. 15.10

Lists of the available models (left-hand side) and BERT model variations (right-hand side)

BERT model has many tasks variations such as text classification, question answering, and next sentence prediction.

Each of these models is obtained by placing extra layers atop of BERT output as these outputs are a sequence of word vectors for each word of input sentences.

For example, a BERTForSequenceClassification model is obtained by placing a dense layer atop of BERT word vectors.

### 15.6.2 Using the BERT Tokenizer

BERT uses WordPiece algorithm for tokenization to ensure that each input word is divided into subwords.

Let us look at how to prepare input data with HuggingFace library.

| In[1] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figd_HTML.gif) | *# Import transformer package***from** transformers **import** BertTokenizer*# Create bert_tokenizer and sample utterance (utt1) and tokens (tok1)*btokenizer = BertTokenizer.from_pretrained('bert-base-uncased')utt1 = "He lived characteristically idle and romantic."utt1 = "[CLS] " + utt1 + " [SEP]"tok1 = btokenizer.tokenize(utt1) |

| In[2] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Fige_HTML.gif) | *# Display bert tokens*tok1 |
| Out[2] | ['[CLS]', 'he', 'lived', 'characteristic', '##ally', 'idle', 'and', 'romantic','.', '[SEP]'] |

| In[3] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figf_HTML.gif) | *# Convert bert tokens to ids (id1)*id1 = btokenizer.convert_tokens_to_ids(tok1)id1 |
| Out[3] | [101, 2002, 2973, 8281, 3973, 18373, 1998, 6298, 1012, 102] |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figg_HTML.gif) | 1. Import BertTokenizer. Note that different models have different tokenizers, e.g. XLNet model’s tokenizer is called XLNetTokenizer.2. Call from_pretrained method on tokenizer object and provide model’s name. Needless to download pre-trained bert-base-uncased (or model) as this method downloads model by itself.3. Call tokenize method. It tokenizes sentence by dividing all words into subwords.4. Print tokens to examine subwords. The words *he*, *lived*, *idle*, that exist in Tokenizer’s vocabulary are to be remained. *Characteristically* is a rare word does not exist in Tokenizer’s vocabulary. Thus, tokenizer splits this word into subwords *characteristic* and *##ally*. Notice that *##ally* starts with characters *##* to emphasize that this is a piece of word.5. Call convert_tokens_to_ids. |

Since [CLS] and [SEP] tokens must add to the beginning and end of input sentence, it required to add them manually for the preceding code, but these preprocessing steps can perform in a single step.

BERT provides a method called encode that can:

*   add CLS and SEP tokens to input sentence

*   tokenize sentence by dividing tokens into subwords

*   converts tokens to their token-IDs

Call encode method on input sentence directly as follows:

| In[4] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figh_HTML.gif) | **from** transformers **import** BertTokenizerbtokenizer = BertTokenizer.from_pretrained('bert-base-uncased')utt2 = "He lived characteristically idle and romantic."id2 = btokenizer.encode(utt2)print(id2) |
| Out[4] | [101, 2002, 2973, 8281, 3973, 18373, 1998, 6298, 1012, 102] |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figi_HTML.gif) | This code segment outputs token-IDs in a single step instead of step-by-step. The result is a Python list. |

Since all input sentences in a dataset must have equal length because BERT cannot process variable-length sentences, padding the longest sentence from dataset into short sentences is required using the parameter "padding='longest'".

Writeup conversion codes are also required if a TensorFlow tensor is used instead of a plain list. HuggingFace library provides *encode_plus* to combine all these steps into single method as follows:

| In[5] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figj_HTML.gif) | **from** transformers **import** BertTokenizerbtokenizer = BertTokenizer.from_pretrained('bert-base-uncased')utt3 = "He lived characteristically idle and romantic."encoded = btokenizer.encode_plus(text=utt3,add_special_tokens=**True**,padding='longest',return_tensors="tf")id3 = encoded["input_ids"]print(id3) |
| Out[5] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figk_HTML.gif) |

Call *encode_plus* to input sentence directly. It is padded to a length of 10 including special tokens [CLS] and [SEP]. The output is a direct TensorFlow tensor with token-IDs.

Verify parameter list of *encode_plus()* by:

| In[6] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figl_HTML.gif) | btokenizer.encode_plus**?** |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figm_HTML.gif) | BERT Tokenizer provides several methods on input sentences. Data preparation is not straightforward, but practice makes perfect. Try out code examples with own text. |

It is ready to process transformed input sentences to BERT model and obtain BERT word vectors.

### 15.6.3 Word Vectors in BERT

This section will examine BERT model output as they are a sequence of word vectors assigned by one vector per input word. BERT has a special output format. Let’ us look at the code first.

| In[7] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Fign_HTML.gif) | **from** transformers **import** BertTokenizer, TFBertModelbtokenizer = BertTokenizer.from_pretrained('bert-base-uncased')bmodel = TFBertModel.from_pretrained("bert-base-uncased")utt4 = "He was idle."encoded = btokenizer.encode_plus(text=utt4,add_special_tokens=**True**,padding='longest',max_length=10,return_attention_mask=**True**,return_tensors="tf")id4 = encoded["input_ids"]outputs = bmodel(id4) |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figo_HTML.gif) | • Import TFBertModel• Initialize out BERT model with a bert-base-uncased pre-trained model• Transform input sentence to BERT input format with encode_plus, and capture result tf.tensor in the input variable• Feed sentence to BERT model and capture output with the output’s variables |

BERT model output is a tuple of two elements. Let us print the shapes of output pair:

| In[8] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figp_HTML.gif) | print(outputs[0].shape) |
| Out[8] | (1, 6, 768) |

| In[9] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figq_HTML.gif) | print(outputs[1].shape) |
| Out[9] | (1, 768) |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figr_HTML.gif) | 1. Shape, i.e. batch size, sequence length, hidden size is the first element of output. A batch size is the numbers of sentences that can feed to model instantly. When one sentence is fed, the batch size is 1\. Sequence length is 10 because sentence is fed max_length = 10 to the tokenizer and padded to length of 10\. Hidden_size is a BERT parameter. BERT architecture has 768 hidden layers size to produce word vectors with 768 dimensions. Hence, the first output element contains 768-dimensional vectors per word means it contains 10 words × 768-dimensional vectors2. The second output is only one vector of 768-dimension. This vector is the word embedding of [CLS] token. Since [CLS] token is an aggregate of the whole sentence, this token embedding is regarded as embeddings pooled version of all words in the sentence. The shape of output tuple is always the batch size, hidden_size. It is to collect [CLS] token’s embedding per input sentence basically |

When BERT embeddings are extracted, they can be used to train text classification model with TensorFlow and tf.keras.

## 15.7 Revisit Text Classification Using BERT

Some of the codes will be used from previous workshop, but this time the code is shorter because the embedding and LSTM layers will be replaced by BERT to train a binary text classifier and tf.keras.

This section will use an email log dataset *emails.csv* for spam mail classification found in NLP Workshop6 GitHub repository (NLPWorkshop6 [2022](#533412_1_En_15_Chapter.xhtml_CR16)).

### 15.7.1 Data Preparation

Before Text Classification model using BERT is created, let us prepare the data first just like being learnt in the previous workshop:

#### 15.7.1.1 Import Related Modules

| In[10] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figs_HTML.gif) | **import** pandas **as** pd**import** numpy **as** np**import** tensorflow**from** tensorflow.keras.layers **import** Dense, Input**from** tensorflow.keras.models **import** Model |

#### 15.7.1.2 Read emails.csv Datafile

| In[11] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figt_HTML.gif) | emails=pd.read_csv("emails.csv",encoding='ISO-8859-1')emails.head() |
| Out[11] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figu_HTML.gif) |

#### 15.7.1.3 Use dropna() to Remove Record with Missing Contents

| In[12] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figv_HTML.gif) | emails=emails.dropna()emails=emails.reset_index(drop=**True**)emails.columns = ['text','label']emails.head() |
| Out[12] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figw_HTML.gif) |

### 15.7.2 Start the BERT Model Construction

#### 15.7.2.1 Import BERT Models and Tokenizer

| In[13] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figx_HTML.gif) | **from** transformers **import** BertTokenizer, TFBertModel, BertConfig, TFBertForSequenceClassificationbert_tokenizer = BertTokenizer.from_pretrained("bert-base-uncased")bmodel = TFBertModel.from_pretrained("bert-base-uncased") |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figy_HTML.gif) | 1. Import BertTokenizer and BERT model, TFBertModel2. Initialize both tokenizer and BERT model with a pre-trained bert-base-uncased model. Note that model’s name starts with TF as names of all HuggingFace pre-trained models for TensorFlow start with TF. Please pay attention to this when using other transformer models |

#### 15.7.2.2 Process Input Data with BertTokenizer

| In[14] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figz_HTML.gif) | emails.head() |
| Out[14] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figaa_HTML.gif) |

#### 15.7.2.3 Double Check Databank to See Whether Data Has

| In[15] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figab_HTML.gif) | messages=emails['text']labels=emails['label']len(messages),len(labels) |
| Out[15] | (5728, 5728) |

#### 15.7.2.4 Use BERT Tokenizer

| In[16] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figac_HTML.gif) | input_ids=[]attention_masks=[]**for** msg **in** messages:bert_inp=bert_tokenizer.encode_plus(msg,add_special_tokens = **True**, max_length =64,pad_to_max_length = **True**, return_attention_mask = **True**)input_ids.append(bert_inp['input_ids'])attention_masks.append(bert_inp['attention_mask'])input_ids=np.asarray(input_ids)attention_masks=np.array(attention_masks)labels=np.array(labels) |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figad_HTML.gif) | This code segment will generate token-IDs for each input sentence of the dataset and append to a list. They are list of class labels consist of 0 and 1 s. convert python lists, input_ids, label to numpy arrays and feed them to Keras model |

#### 15.7.2.5 Define Keras Model Using the Following Lines

| In[17] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figae_HTML.gif) | inputs = Input(shape=(64,), dtype="int32")bert = bmodel(inputs)bert = bert[1]outputs = Dense(units=1, activation="sigmoid")(bert)model = Model(inputs, outputs)adam = tensorflow.keras.optimizers.Adam (learning_rate=2e-5,epsilon=1e-08)model.compile(loss="binary_crossentropy", metrics=["accuracy"], optimizer=adam) |

#### 15.7.2.6 Perform Model Fitting and Use 1 Epoch to Save Time

| In[18] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figaf_HTML.gif) | model.fit**?** |

| In[19] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figag_HTML.gif) | history=model.fit(input_ids,labels,batch_size=1,epochs=1) |
| Out[19] | 5728/5728 [==============================] - 8675s 2s/step - loss: 0.0950 - accuracy: 0.9663 |

#### 15.7.2.7 Review Model Summary

| In[20] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figah_HTML.gif) | bmodel.summary() |
| Out[20] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figai_HTML.gif) |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figaj_HTML.gif) | A BERT-based text classifier using less than 10 lines of code is to:1. Define input layer to inputs sentences to model. The shape is 64 because each input sentence has 64 tokens in length. Pad each sentence to 64 tokens when encode_plus method is called2. Feed input sentences to BERT model3. Extract second output of BERT output at the third line. Since BERT model’s output is a tuple, the first element of output tuple is a sequence of word vectors, and the second element is a single vector that represents the whole sentence called pooled output vector. bert[1] extracts pooled output vector which is a vector of shape (1, 768)4. Squash pooled output vector to a vector of shape 1 by a sigmoid function which is the class label5. Define Keras model with inputs and outputs6. Compile model7. Fit Keras model |

BERT model accepts one line only but can transfer enormous knowledge of Wiki corpus to model. This model obtains an accuracy of 0.96 at the end of the training. A single epoch is usually fitted to the model due to BERT overfits a moderate size corpus.

The rest of the code handles compiling and fitting Keras model as BERT has a huge memory requirement as can be seen by RAM requirements of Google Research’s GitHub archive (GoogleBert-Memory [2022](#533412_1_En_15_Chapter.xhtml_CR10)).

The training code operates for about an hour in local machine, where bigger datasets require more time even for one epoch.

This section will learn how to train a Keras model with BERT from scratch.

## 15.8 Transformer Pipeline Technology

HuggingFace Transformers library provide pipelines to assist program developers and benefit from transformer code immediately without custom training. A pipeline is a combination of a tokenizer and a pre-trained model.

HuggingFace provides models for various NLP tasks, its HuggingFace pipelines offer:

*   Sentiment analysis (Agarwal [2020](#533412_1_En_15_Chapter.xhtml_CR1); Siahaan and Sianipar [2022](#533412_1_En_15_Chapter.xhtml_CR20))

*   Question answering (Rothman [2022](#533412_1_En_15_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_1_En_15_Chapter.xhtml_CR22))

*   Text summarization (Albrecht et al. [2020](#533412_1_En_15_Chapter.xhtml_CR2); Kedia and Rasu [2020](#533412_1_En_15_Chapter.xhtml_CR13))

*   Translation (Arumugam and Shanmugamani [2018](#533412_1_En_15_Chapter.xhtml_CR3); Géron [2019](#533412_1_En_15_Chapter.xhtml_CR8))

This section will explore pipelines for sentiment analysis and question answering.

### 15.8.1 Transformer Pipeline for Sentiment Analysis

Let us start examples on sentiment analysis:

| In[21] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figak_HTML.gif) | from transformers import pipelinenlp = pipeline("sentiment-analysis")utt5 = "I hate I am being a worker in the desert."utt6 = "I like you who are beautiful and kind."result1 = nlp(utt5)result2 = nlp(utt6) |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figal_HTML.gif) | The following steps are taken in the preceding code snippet: 1. Import pipeline function from transformers’ library. This function creates pipeline objects with task name given as a parameter. Hence, a sentiment analysis pipeline object nlp is created by calling this function on the second line 2. Define two example sentences with negative and positive sentiments. Then feed these sentences to the pipeline object nlp. |

Check outputs:

| In[22] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figam_HTML.gif) | result1 |
| Out[22] | [{'label': 'NEGATIVE', 'score': 0.9276903867721558}] |

| In[23] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figan_HTML.gif) | result2 |
| Out[23] | [{'label': 'POSITIVE', 'score': 0.9998767375946045}] |

### 15.8.2 Transformer Pipeline for QA System

Next, we will perform on question answering. Let us see the code:

| In[24] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figao_HTML.gif) | **from** transformers **import** pipelinenlp = pipeline("question-answering")res = nlp({'question': 'What is the name of this book ?','context': "I'll publish my new book Natural Language Processing soon."})print(res) |
| Out[24] | {'score': 0.9857430458068848, 'start': 25, 'end': 52, 'answer': 'Natural Language Processing'} |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figap_HTML.gif) | Again, import pipeline function to create a pipeline object nlp. A context which has identical background information for the model is required for question-answering tasks to the model • Request the model about this book’s name after giving information of *this new publication will be available soon* • The answer is *natural language processing*, as expected • Try your own examples as simple exercise |

HuggingFace transformers studies are completed. Let us move on to final section to see what spaCy offers on transformers.

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figaq_HTML.gif) | **Workshop 6.1 revisit sentiment analysis using** **Transformer** **technology** 1. Use either previous workshop databank or another to import databank for sentiment analysis 2. Try to implement sentiment analysis using previous and Transformer technology learnt in this workshop 3. Compare performances and analysis (bonus) |

## 15.9 Transformer and spaCy

SpaCy v3.0 had released new features and components. It has integrated transformers into spaCy NLP pipeline to introduce one more pipeline component called Transformer. This component allows users to use all HuggingFace models with spaCy pipelines. A spaCy NLP pipeline without transformers is illustrated in Fig. [15.11](#533412_1_En_15_Chapter.xhtml_Fig11).![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig11_HTML.png)

Fig. 15.11

Vector-based spaCy pipeline components

With the release of v3.0, v2 style spaCy models are still supported and transformer-based models introduced. A transformer-based pipeline component looks like the following as illustrated in Fig. [15.12](#533412_1_En_15_Chapter.xhtml_Fig12):![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig12_HTML.png)

Fig. 15.12

Transformed-based spaCy pipeline components

Transformer-based models and v2 style models are listed under Models page of the documentation (spaCy-model [2022](#533412_1_En_15_Chapter.xhtml_CR19)) in English model for each supported language. Transformer-based models have various sizes and pipeline components like v2 style models. Also, each model has corpus and genre information like v2 style models. An example of an English transformer-based language model from Models page is shown in Fig. [15.13](#533412_1_En_15_Chapter.xhtml_Fig13).![](images/533412_1_En_15_Chapter/533412_1_En_15_Fig13_HTML.png)

Fig. 15.13

spaCy English transformer-based language models

It showed that the first pipeline component is a transformer that generates word representations and deals with WordPiece algorithm to tokenize words into subwords. Word vectors are fed to the rest of the pipeline.

Downloading, loading, and using transformer-based models are identical to v2 style models.

English has two pre-trained transformer-based models, en_core_web_trf and en_core_web_lg currently. Let us start by downloading the en_core_web_trf model:

![](images/533412_1_En_15_Chapter/533412_1_En_15_Figar_HTML.png)Import spaCy module and transformer-based model:

| In[25] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figas_HTML.gif) | **import** spacy**import** torch**import** spacy_transformersnlp = spacy.load("en_core_web_trf") |

After loading model and initializing pipeline, use this model the same way as in v2 style models:

| In[26] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figat_HTML.gif) | utt7 = nlp("I visited my friend Betty at her house.")utt7.ents |
| Out[26] | (Betty,) |

| In[27] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figau_HTML.gif) | **for** word **in** utt7:print(word.pos_, word.lemma_) |
| Out[27] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figav_HTML.gif) |

These features related to the transformer component can be accessed by _*.trf_data* which contain word pieces, input ids, and vectors generated by the transformer.

Let us examine the features one by one:

| In[28] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figaw_HTML.gif) | utt8 = nlp("It went there unwillingly.") |

| In[29] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figax_HTML.gif) | utt8._.trf_data.wordpieces |
| Out[29] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figay_HTML.gif) |

There are five elements: word pieces, input IDs, attention masks, lengths, and token type IDs in the preceding output.

Word pieces are subwords generated by WordPiece algorithm. The word pieces of this sentence are as follows:

![](images/533412_1_En_15_Chapter/533412_1_En_15_Figaz_HTML.png)

The first and last tokens are special tokens used at the beginning and end of the sentence. The word *unwillingly* is divided into three subwords—*unw*, *ill*, and *ingly*. A G character is used to mark word boundaries. Tokens without G are subwords, such as *ill* and *ingly* in the preceding word piece list, except first word in the sentence marked by <'s'>.

Input IDs have identical meanings which are subword IDs assigned by the transformer’s tokenizer.

The attention mask is a list of 0 s and 1 s for pointing the transformer to tokens it should notice. 0 corresponds to PAD tokens, while all other tokens should have a corresponding 1.

Lengths refer to the length of sentence after dividing into subwords. Here is 9 but notice that len(doc) outputs is 5, while spaCy always operates on linguistic words.

*token_type_ids* are used by transformer tokenizers to mark sentence boundaries of two sentences input tasks such as question and answering. Since there is only one text provided, this feature is inapplicable.

Token vectors are generated by transformer, doc._.trf_data.tensors which contain transformer output, a sequence of word vectors per word, and the pooled output vector. Please refer to Obtaining BERT word vectors section if necessary.

| In[30] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figba_HTML.gif) | utt8._.trf_data.tensors[0].shape |
| Out[30] | (1, 9, 768) |

| In[31] | ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figbb_HTML.gif) | utt8._.trf_data.tensors[1].shape |
| Out[31] | (1, 768) |

| ![](images/533412_1_En_15_Chapter/533412_1_En_15_Figbc_HTML.gif) | The first element of tuple is the vectors for tokens. Each vector is 768-dimensional, hence 9 words produce 9 x 768-dimensional vectors. The second element of tuple is the pooled output vector which is an aggregate representation for input sentence, and the shape is 1 x 768 |

spaCy provides user-friendly API and packaging for complicated models such as transformers. Transformer integration is a validation of using spaCy for NLP.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024R. S. T. LeeNatural Language Processing[https://doi.org/10.1007/978-981-99-1999-4_16](https://doi.org/10.1007/978-981-99-1999-4_16)

# 16. Workshop#7 Building Chatbot with TensorFlow and Transformer Technology (Hour 13–14)

Raymond S. T. Lee^([1](#533412_1_En_16_Chapter.xhtml_Aff2)  )(1)United International College, Beijing Normal University-Hong Kong Baptist University, Zhuhai, China

## 16.1 Introduction

In previous 6 NLP workshops, we studied NLP implementation tools and techniques ranging from tokenization, N-gram generation to semantic and sentiment analysis with various key NLP Python enabling technologies: NLTK, spaCy, TensorFlow, and contemporary Transformer Technology. This final workshop will explore how to integrate them for the design and implementation of a live domain-based chatbot system on a movie domain.

This workshop will explore:

1.  1.

    Technical requirements for chatbot system.

2.  2.

    Knowledge domain—the Cornell Large Movie Conversation Dataset is a well-known conversation dataset with over 200,000 movie dialogs of 10,000+ movie characters (Cornell [2022](#533412_1_En_16_Chapter.xhtml_CR6); Cornell_Movie_Corpus [2022](#533412_1_En_16_Chapter.xhtml_CR7))

3.  3.

    A step-by-step Movie Chatbot system implementation which involves movie dialog preprocessing, model construction, attention learning, system integration with spaCy, TensorFlow, Keras and Transformer Technology, an important tool in NLP system implementation (Bansal [2021](#533412_1_En_16_Chapter.xhtml_CR4); Devlin et al. [2019](#533412_1_En_16_Chapter.xhtml_CR8); Géron [2019](#533412_1_En_16_Chapter.xhtml_CR14); Rothman [2022](#533412_1_En_16_Chapter.xhtml_CR26); Tunstall et al. [2022](#533412_1_En_16_Chapter.xhtml_CR32); Yıldırım and Asgari-Chenaghlu [2021](#533412_1_En_16_Chapter.xhtml_CR35)).

4.  4.

    Evaluation metrics with live chat examples.

## 16.2 Technical Requirements

Transformers, Tensorflow, and spaCy and Python modules include numpy and scikit-learn that are to be installed in machine.

Use pip install commands to:

*   pip install spacy

*   pip install tensorflow (note: version 2.2 or above)

*   pip install transformers

*   pip install scikit-learn

*   pip install numpy

The data files used in this workshop can be found in DATA sub-directory of NLPWorkshop7 directory of JupyterHub Server (NLPWorkshop7 [2022](#533412_1_En_16_Chapter.xhtml_CR24)).

## 16.3 AI Chatbot in a Nutshell

### 16.3.1 What Is a Chatbot?

Conversational artificial intelligence (conversational AI) is a field of machine learning that aims to create technology and enables users to have text or speech-based interactions with machines. Chatbots, virtual assistants, and voice assistants are typical conversational AI products (Batish [2018](#533412_1_En_16_Chapter.xhtml_CR5); Freed [2021](#533412_1_En_16_Chapter.xhtml_CR13); Janarthanam [2017](#533412_1_En_16_Chapter.xhtml_CR18); Raj [2018](#533412_1_En_16_Chapter.xhtml_CR25)).

A chatbot is a software application designed to make conversations with humans.

Chatbots are widely used in human resources, marketing and sales, banking, healthcare, and non-commercial areas such as personal conversations. They include:

*   Amazon Alexa is a voice-based virtual assistant to perform tasks per user requests or inquiries, i.e. play music, podcasts, set alarms, read audiobooks, provide real-time weather, traffic, and other information. Alexa Home can connect smart home devices to oversee premises and electrical appliances.

*   Facebook Messenger and Telegram instant messaging services provide interfaces and API documentations (Facebook [2022](#533412_1_En_16_Chapter.xhtml_CR12); Telegram [2022](#533412_1_En_16_Chapter.xhtml_CR29)) for developers to connect bots.

*   Google Assistant provides real-time weather, flight, traffic information, send and receive text messages, email services, device information, set alarms and integrate with smart home devices, etc. available on Google Maps, Google Search, and standalone Android and iOS applications.

*   IKEA provides customer service chatbot called Anna, AccuWeather, and FAQ chatbots.

*   Sephora has virtual make-up artist and customer service chatbots at Facebook messenger.

*   Siri integrates with iPhone, iPad, iPod, and macOS to initiate, answer calls, send, receive text messages and WhatsApp messages at iPhone.

Other virtual assistants include AllGenie, Bixby, Celia, Cortana, Duer, and Xiaowei.

### 16.3.2 What Is a Wake Word in Chatbot?

A wake word is the gateway between user and user’s digital assistant/Chatbot. Voice assistants such as Alexa and Siri are powered by AI with word detection abilities to queries response and commands.

Common wake words include Hey, Google, Alexa, and Hey Siri.

Today’s wake word performance and speech recognition are operated by machine learning or AI with cloud processing.

Sensory’s wake word and phrase recognition engines use deep neural networks to provide an embedded or on-device wake word and phrase recognition engine (Fig. [16.1](#533412_1_En_16_Chapter.xhtml_Fig1)).![](images/533412_1_En_16_Chapter/533412_1_En_16_Fig1_HTML.png)

Fig. 16.1

Wake word to invoke Chatbot (Tuchong [2022](#533412_1_En_16_Chapter.xhtml_CR31))

#### 16.3.2.1 Tailor-Made Wake Word

Wake words like Alexa, Siri, and Google are associated with highly valued and technical products experiences, other companies had created tailor-made wake word and uniqueness to their products, i.e. Hi Toyota had opened a doorway to voice user interface to strengthen the relationship between customers and the brand.

#### 16.3.2.2 Why Embedded Word Detection?

Wake word technology has been used in cases beyond mobile applications. Some battery powered devices like Bluetooth headphones, smart watches, cameras, and emergency alert devices.

Chatbot allow users to utter commands naturally. Queries like *what time is it?* or *how many steps have I taken?* are phrases examples that a chatbot can process zero latency with high accuracy.

Wake word technology can integrate with voice recognition applications like touch screen food ordering, voice-control microwaves, or user identification settings at televisions or vehicles.

### 16.3.3 NLP Components in a Chatbot

A typical chatbot consists of major components:

1.  1.

    Speech-to-text converts user speech into text. The input is a wav/mp3 file and the output is a text file containing user’s utterance.

2.  2.

    Conversational NLU performs intent recognition and entity extraction on user’s utterance text. The output is the user’s intent with a list of entities. Resolving references in the current to previous utterances is processed by this component.

3.  3.

    Dialog manager retains conversation memory to generate a meaningful and coherent chat. This component is regarded as dialog memory in conversational state hitherto entities and intents appeared. Hence, the input is the previous dialog state for current user to parse intent and entities to a new dialog state output.

4.  4.

    Answer generator gives all inputs from previous stages to generate answers to user’s utterance.

5.  5.

    Text-to-speech generates a speech file (WAV or mp3) from system’s answers

Each of these components is trained and evaluated separately, e.g. speech-to-text training is performed by speech files and corresponding transcriptions on an annotated speech corpus.

## 16.4 Building Movie Chatbot by Using TensorFlow and Transformer Technology

This workshop will integrate the learnt technologies including: TensorFlow (Bansal [2021](#533412_1_En_16_Chapter.xhtml_CR4); Ekman [2021](#533412_1_En_16_Chapter.xhtml_CR11); TensorFlow [2022](#533412_1_En_16_Chapter.xhtml_CR30)), Keras (Géron [2019](#533412_1_En_16_Chapter.xhtml_CR14); Keras [2022a](#533412_1_En_16_Chapter.xhtml_CR20)), Transformer technology with Attention Learning Scheme (Ekman [2021](#533412_1_En_16_Chapter.xhtml_CR11); Kedia and Rasu [2020](#533412_1_En_16_Chapter.xhtml_CR19); Rothman [2022](#533412_1_En_16_Chapter.xhtml_CR26); Tunstall et al. [2022](#533412_1_En_16_Chapter.xhtml_CR32); Vaswani et al. [2017](#533412_1_En_16_Chapter.xhtml_CR33); Yıldırım and Asgari-Chenaghlu [2021](#533412_1_En_16_Chapter.xhtml_CR35)) to build a live domain-based chatbot system. The Cornell Large Movie Dialog Corpus (Cornell [2022](#533412_1_En_16_Chapter.xhtml_CR6)) will be used as conversation dataset for system training. The movie dataset can be downloaded either from Cornell databank ([2022](#533412_1_En_16_Chapter.xhtml_CR6)) or Kaggle’s Cornell Movie Corpus archive ([2022](#533412_1_En_16_Chapter.xhtml_CR7)).

Use pip install command to invoke TensorFlow package and install its dataset:

| In[1] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figa_HTML.gif) | **import** tensorflow **as** tflowtflow.random.set_seed(1234)*# !pip install tensorflow-datasets==1.2.0***import** tensorflow_datasets as tflowDS**import** re**import** matplotlib.pyplot **as** pyplt |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figb_HTML.gif) | 1\. Install and import TensorFlow-datasets in addition to TensorFlow package. Please use pip install command as script if not installed already2\. Use *random.set_seed()* method to set all random seeds required to replicate TensorFlow codes |

### 16.4.1 The Chatbot Dataset

The Cornell Movie Dialogs corpus is used in this project. This dataset, movie_conversations.txt contains lists of conversation IDs and movie_lines.txt associative conversation ID. It has generated 220,579 conversations and 10,292 movie characters amongst movies.

### 16.4.2 Movie Dialog Preprocessing

The maximum numbers of conversations (MAX_CONV) and the maximum length of utterance (MLEN) are set for 50,000 and 40 for system training, respectively.

Preprocessing data procedure (PP) involves the following steps:

1.  1.

    Obtain 50,000 movie dialog pairs from dataset.

2.  2.

    PP each utterance by special and control characters removal.

3.  3.

    Construct tokenizer.

4.  4.

    Tokenize each utterance.

5.  5.

    Cap the max utterance length to MLEN.

6.  6.

    Filter and pad utterances.

| In[2] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figc_HTML.gif) | *# Set the maximum number of training conversation*MAX_CONV = 50000*# Preprocess all utterances***def** pp_utterance+(utterance):utterance = utterance.lower().strip()*# Add a space to the following special characters*utterance = re.sub(r"([?.!,])", r" \1 ", utterance)*# Delete extrac spaces*utterance = re.sub(r'[" "]+', " ", utterance)*# Other than below characters, the other character replace by spaces*utterance = re.sub(r"[^a-zA-Z?.,!]+", " ", utterance)utterance = utterance.strip()**return** utterance**def** get_dialogs():*# Create the dialog object (dlogs)*id2dlogs = {}*# Open the movie_lines text file***with** open('data/movie_lines.txt', encoding = 'utf-8', errors = 'ignore') **as** f_dlogs:dlogs = f_dlogs.readlines()**for** dlog **in** dlogs:sections = dlog.replace('\n', '').split(' +++$+++ ')id2dlogs[sections[0]] = sections[4]query, ans = [], []**with** open('data/movie_conversations.txt',encoding = 'utf-8', errors = 'ignore') **as** f_conv:convs = f_conv.readlines()**for** conv **in** convs:sections = conv.replace('\n', '').split(' +++$+++ ')*# Create movie conservation object m_conv as a list*m_conv = [conv[1:-1] **for** conv **in** sections[3][1:-1].split(', ')]**for** i **in** range(len(m_conv) - 1):query.append(pp_utterance(id2dlogs[m_conv[i]]))ans.append(pp_utterance(id2dlogs[m_conv[i + 1]]))**if** len(query) >= MAX_CONV:**return** query, ans**return** query, ansqueries, responses = get_dialogs() |

Select query 13 and verify response:

| In[3] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figd_HTML.gif) | print('Query 13: {}'.format(queries[13]))print('Response 13: {}'.format(responses[13])) |
| Out[3] | Query 13: that s because it s such a nice one .Response 13: forget french . |

Select query 100 and verify response:

| In[4] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Fige_HTML.gif) | print('Query 100: {}'.format(queries[100]))print('Response 100: {}'.format(responses[100])) |
| Out[4] | Query 100: you set me up .Response 100: i just wanted |

Verify queries (responses) size to see whether it situates within MAX_CONV:

| In[5] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figf_HTML.gif) | len(queries) |
| Out[5] | 50000 |

| In[6] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figg_HTML.gif) | Len(responses) |
| Out[6] | 50000 |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figh_HTML.gif) | 1\. After max 50,000 movie conversations had obtained to perform basic preprocessing, it is sufficient for model training2\. Perform tokenization procedure to add START and END tokens using commands below |

### 16.4.3 Tokenization of Movie Conversation

| In[7] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figi_HTML.gif) | *# Define the Movie Token object*m_token = tflowDS.deprecated.text.SubwordTextEncoder.build_from_corpus(queries + responses, target_vocab_size = 2**13)*# Define the Start and End tokens*START_TOKEN, END_TOKEN = [m_token.vocab_size], [m_token.vocab_size + 1]*# Define the size of Vocab (SVCAB)*SVCAB = m_token.vocab_size + 2 |

Verify movie token lists for conv 13 and 100:

| In[8] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figj_HTML.gif) | print('The movie token of conv 13: {}'.format(m_token.encode(queries[13]))) |
| Out[8] | The movie token of conv 13: [15, 8, 151, 12, 8, 354, 10, 347, 188, 1] |

| In[9] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figk_HTML.gif) | print('The movie token of conv 100: {}'.format(m_token.encode(queries[100]))) |
| Out[9] | The movie token of conv 100: [5, 539, 36, 119, 1] |

### 16.4.4 Filtering and Padding Process

Cap utterance max length (MLEN) to 40, perform filtering and padding:

| In[10] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figl_HTML.gif) | *# Set the maximum length of each utterance MLEN to 40*MLEN = 40*# Performs the filtering and padding of each utterance***def** filter_pad (qq, aa):m_token_qq, m_token_aa = [], []**for** (utterance1, utterance2) **in** zip(qq, aa):utterance1 = START_TOKEN + m_token.encode(utterance1) + END_TOKENutterance2 = START_TOKEN + m_token.encode(utterance2) + END_TOKEN**if** len(utterance1) <= MLEN **and** len(utterance2) <= MLEN:m_token_qq.append(utterance1)m_token_aa.append(utterance2)*# pad tokenized sentences*m_token_qq = tflow.keras.preprocessing.sequence.pad_sequences(m_token_qq, maxlen=MLEN, padding = 'post')m_token_aa = tflow.keras.preprocessing.sequence.pad_sequences(m_token_aa, maxlen=MLEN, padding = 'post')**return** m_token_qq, m_token_aaqueries, responses = filter_pad (queries, responses) |

Review the size of movie vocab (SVCAB) and total number of conversation (conv):

| In[11] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figm_HTML.gif) | print('Size of vocab: {}'.format(SVCAB))print('Total number of conv: {}'.format(len(queries))) |
| Out[11] | Size of vocab: 8333Total number of conv: 44095 |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Fign_HTML.gif) | 1\. Note that the total number of conversations after filtering and padding process is 44,095 which is less than previous max conv size 50,000 as some conversations are filtered out2\. SVCAB size is around 8000 which makes sense as the total numbers of conversation are around 44,000 lines, the number of vocabulary used is between 5000 and 10,000 |

### 16.4.5 Creation of TensorFlow Movie Dataset Object (mDS)

TensorFlow dataset object is created by using Dataset.from_tensor_slices() method of TensorFlow Data class as below:

| In[12] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figo_HTML.gif) | tflow.data.Dataset.from_tensor_slices**?** |

| In[13] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figp_HTML.gif) | *# Define the Batch and Buffer size*sBatch = 64sBuffer = 20000*# Create mDS object from* *TensorFlow* *class*mDS = tflow.data.Dataset.from_tensor_slices(({'inNodes':queries, 'decNodes':responses[:, :-1]},{'outNodes':responses[:, 1:]}))mDS = mDS.cache()mDS = mDS.shuffle(sBuffer)mDS = mDS.batch(sBatch)mDS = mDS.prefetch(tflow.data.experimental.AUTOTUNE) |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figq_HTML.gif) | 1\. Create a TensorFlow Dataset object first to define Batch and Buffer size2\. Define three layers of Transformer Model: a. Input node layer (inNodes) – Queries b. Decoder input node layer (decNodes) – Responses c. Output node layer (outNodes) - Responses3\. Define prefetch scheme—AUTOTUNE in our project |

### 16.4.6 Calculate Attention Learning Weights

The main concept of Transformer Technology is Attention Learning technique, which aimed at network capability to focus *attention* to various parts of training sequence during recurrent network learning. AI chatbot corresponds to *self-attention* learning on movie dialogs, in which the network has attention ability to different positions of dialog token sequences to compute utterances representation. A system architecture of Attention Learning model with Transformer Technology is shown in Fig. [16.2](#533412_1_En_16_Chapter.xhtml_Fig2). Implement Attention Equation to calculate the attention weight is given by![$$ \mathrm{Attention}\left(Q,K,V\right)= soft{\max}_k\left(\frac{Q{K}^T}{\sqrt{d_k}}\right) $$](images/533412_1_En_16_Chapter/533412_1_En_16_Chapter_TeX_Equ1.png)(16.1)![](images/533412_1_En_16_Chapter/533412_1_En_16_Fig2_HTML.png)

Fig. 16.2

Attention Learning with Transformer Technology

Attention Equation is a typical scaled-dot-product attention function in transformer object Query (*Q*), *K* (Key), and *V* (Value) Value and Python implementation is given below:

| In[14] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figr_HTML.gif) | *# Calculate the Attention Weight, Query (q), Key(k), Value(v), Mask(m)***def** calc_attention(q, k, v, m):qk = tflow.matmul(q, k, transpose_b = **True**)dep = tflow.cast(tflow.shape(k)[-1], tflow.float32)mlogs = qk / tflow.math.sqrt(dep)*# Use the masking for padding***if** m **is not None**:mlogs += (m * -1e9)*# Apply softmax on the final axis of the utterance sequence*att_wts = tflow.nn.softmax(mlogs, axis = -1)*# Apply matmul() operation*out_wts = tflow.matmul(att_wts, v)return out_wts |

### 16.4.7 Multi-Head-Attention (MHAttention)

Multi-Head-Attention (MHAttention) consists of the following steps:

1.  1.

    Construct linear layers.

2.  2.

    Perform head-splitting.

3.  3.

    Calculate attention weights.

4.  4.

    Combine heads.

5.  5.

    Condense layers

MHAttention is implemented as follows:

| In[15] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figs_HTML.gif) | **class** MHAttention(tflow.keras.layers.Layer):**def** __init__(self, dm, nhd, name="MHAttention"):super(MHAttention, self).__init__(name=name)self.nhd = nhdself.dm = dmassert dm **%** self.nhd == 0self.dep = dm **//** self.nhdself.qdes = tflow.keras.layers.Dense(units=dm)self.kdes = tflow.keras.layers.Dense(units=dm)self.vdes = tflow.keras.layers.Dense(units=dm)self.des = tflow.keras.layers.Dense(units=dm)**def** sheads(self, inNodes, bsize):inNodes = tflow.reshape(inNodes, shape=(bsize, -1, self.nhd, self.dep))**return** tflow.transpose(inNodes, perm=[0, 2, 1, 3])**def** call(self, inNodes):q, k, v, m = inNodes['q'], inNodes['k'], inNodes['v'], inNodes['m']bsize = tflow.shape(q)[0]*# 1\. Construct Linear-layers*q = self.qdes(q)k = self.kdes(k)v = self.vdes(v)*# 2\. Perform Head-splitting*q = self.sheads(q, bsize)k = self.sheads(k, bsize)v = self.sheads(v, bsize)*# 3\. Calculate Attention Weights*sattention = calc_attention(q, k, v, m)sattention = tflow.transpose(sattention, perm=[0, 2, 1, 3])*# 4\. Head Combining*cattention = tflow.reshape(sattention,(bsize, -1, self.dm))*# 5\. Layer Condensation*outNodes = self.des(cattention)return outNodes |

### 16.4.8 System Implementation

#### 16.4.8.1 Step 1. Implement Masking

Implement (1) Padding Mask and (2) Look_ahead Mask to mask token sequences.

| In[16] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figt_HTML.gif) | # Generate Padding Mask (gen_pmask)**def** gen_pmask(p):pmask = tflow.cast(tflow.math.equal(p, 0), tflow.float32)**return** pmask[:, tflow.newaxis, tflow.newaxis, :] |

| In[17] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figu_HTML.gif) | *# Generate Look_Ahead Mask (gen_lamask)***def** gen_lamask(x):slen = tflow.shape(x)[1]lamask = 1- tflow.linalg.band_part(tflow.ones((slen, slen)), -1, 0)pmask = gen_pmask(x)**return** tflow.maximum(lamask, pmask) |

Review *lamask* with a sample matrix:

| In[18] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figv_HTML.gif) | print(gen_lamask(tflow.constant([[1, 2, 0, 4, 5]]))) |
| Out[18] | tf.Tensor([[[[0\. 1\. 1\. 1\. 1.][0\. 0\. 1\. 1\. 1.][0\. 0\. 1\. 1\. 1.][0\. 0\. 1\. 0\. 1.][0\. 0\. 1\. 0\. 0.]]]], shape=(1, 1, 5, 5), dtype=float32) |

#### 16.4.8.2 Step 2. Implement Positional Encoding

The main function of positional encoding is to provide model with information about the relative position of word tokens within utterance for attention learning given by the following formula:![$$ {\displaystyle \begin{array}{c}{\mathrm{PE}}_{\left(\mathrm{pos},2i\right)}=\sin \left(\mathrm{pos}/{10000}^{2i/{d}_{\mathrm{model}}}\right)\\ {}{\mathrm{PE}}_{\left(\mathrm{pos},2i+1\right)}=\cos \left(\mathrm{pos}/{10000}^{2i/{d}_{\mathrm{model}}}\right)\end{array}} $$](images/533412_1_En_16_Chapter/533412_1_En_16_Chapter_TeX_Equ2.png)(16.2)

| In[19] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figw_HTML.gif) | *# Implementation of Positional Encoding Class (PEncoding)***class** PEncoding(tflow.keras.layers.Layer):**def** __init__(self, pos, dm):super(PEncoding, self).__init__()self.pencode = self.pencods(pos, dm)**def** gdeg(self, pos, i, dm):deg = 1 / tflow.pow(10000,(2 * (i // 2)) / tflow.cast(dm, tflow.float32))**return** pos * deg**def** pencods(self, pos, dm):deg_rads = self.gdeg(pos = tflow.range(pos, dtype=tflow.float32)[:, tflow.newaxis], i=tflow.range(dm, dtype=tflow.float32)[tflow.newaxis, :], dm = dm)m_sin = tflow.math.sin(deg_rads[:, 1::2])m_cos = tflow.math.cos(deg_rads[:, 1::2])pencode = tflow.concat([m_sin, m_cos], axis = -1)pencode = pencode[tflow.newaxis, ...]**return** tflow.cast(pencode, tflow.float32)**def** call(self, inNodes):**return** inNodes + self.pencode[:, :tflow.shape(inNodes)[1], :] |

Try to plot *PositionalEncoding* diagram:

| In[20] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figx_HTML.gif) | *# Create PositionalEncoding Sample*pencoding_sample = PEncoding(50, 512)pyplt.pcolormesh(pencoding_sample.pencode.numpy()[0], cmap = 'RdBu')pyplt.xlabel('Depth')pyplt.xlim((0, 512))pyplt.ylabel('Position')pyplt.colorbar()pyplt.show() |

| Out[20] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figy_HTML.gif) |

#### 16.4.8.3 Step 3. Implement Encoder Layer

Encoder Layer (enclayer) implementation involves:

1.  1.

    Create MHAttention object.

2.  2.

    Two dense layers.

Details as shown below:

| In[21] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figz_HTML.gif) | *# Implementation of Encoder Layer (enclayer)***def** enclayer(i, dm, nhd, drop, name="enclayer"):inNodes = tflow.keras.Input(shape=(None, dm), name="inNodes")pmask = tflow.keras.Input(shape=(1, 1, None), name="pmask")att = MHAttention(dm, nhd, name="att")({'q': inNodes,'k': inNodes,'v': inNodes,'m': pmask})att = tflow.keras.layers.Dropout(rate=drop)(att)att = tflow.keras.layers.LayerNormalization(epsilon=1e-6)(inNodes + att)outNodes = tflow.keras.layers.Dense(units=i, activation="relu")(att)outNodes = tflow.keras.layers.Dense(units=dm)(outNodes)outNodes = tflow.keras.layers.Dropout(rate=drop)(outNodes)outNodes = tflow.keras.layers.LayerNormalization(epsilon=1e-6)(att + outNodes)**return** tflow.keras.Model(inputs=[inNodes, pmask], outputs=outNodes, name=name) |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figaa_HTML.gif) | 1\. An Attention Learning object is defined and used at Encoder Layer implementation class2\. *relu* function is used as default setting for Encoder Layer Activation Function. Current research includes the modification (or change) of activation function for system enhancement |

Try to display a sample Encoder Layer using Keras plot model():

| In[22] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figab_HTML.gif) | *# Create a sample Encoder Layer and display object diagram*enclayer_sample = enclayer(i = 512, dm = 128, nhd = 4, drop = 0.3, name = "enclayer_sample")tflow.keras.utils.plot_model(enclayer_sample, to_file = 'enclayer.png', show_shapes = **True**) |
| Out[22] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figac_HTML.gif) |

#### 16.4.8.4 Step 4. Implement Encoder

Encoder implementation involves the following processes:

1.  1.

    Embed inputs.

2.  2.

    Perform positional encoding scheme.

3.  3.

    Encode Num Layers

| In[23] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figad_HTML.gif) | *# Implementation of Encoder Class (encoder)***def** encoder(svcab,nlayers,x,dm,nhd,drop,name="encoder"):inNodes = tflow.keras.Input(shape=(**None**,), name="inNodes")pmask = tflow.keras.Input(shape=(1, 1, **None**), name="pmask")embeddings = tflow.keras.layers.Embedding(svcab, dm)(inNodes)embeddings *= tflow.math.sqrt(tflow.cast(dm, tflow.float32))embeddings = PEncoding(svcab, dm)(embeddings)outNodes = tflow.keras.layers.Dropout(rate=drop)(embeddings)**for** i **in** range(nlayers):outNodes = enclayer(i=x,dm=dm,nhd=nhd,drop=drop,name="enclayer_{}".format(i),)([outNodes, pmask])**return** tflow.keras.Model(inputs=[inNodes, pmask], outputs=outNodes, name=name) |

Display a sample Encoder using Keras Plot model:

| In[24] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figae_HTML.gif) | *# Create a sample Encoder Sample and display object diagram*encoder_sample = encoder(svcab = 8192,nlayers = 2,x = 512,dm = 128,nhd = 4,drop = 0.3,name = "encoder_sample")tflow.keras.utils.plot_model(encoder_sample, to_file='encoder_sample.png', show_shapes = **True**) |
| Out[24] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figaf_HTML.gif) |

#### 16.4.8.5 Step 5. Implement Decoder Layer

Decoder Layer implementation involves the following steps:

1.  1.

    MHAttention.

2.  2.

    2 Dense Decoder Layers with dropout.

| In[25] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figag_HTML.gif) | *# Implementation of Decoder Layer (declayer)***def** declayer(i, dm, nhd, drop, name = "declayer"):inNodes = tflow.keras.Input(shape=(None, dm), name ="inNodes")encouts = tflow.keras.Input(shape=(None, dm), name="encouts")lamask = tflow.keras.Input(shape=(1, None, None), name = "lamask")pmask = tflow.keras.Input(shape=(1, 1, None), name = "pmask")att1 = MHAttention(dm, nhd, name="att1")(inNodes={'q':inNodes,'k':inNodes,'v':inNodes,'m':lamask})att1 = tflow.keras.layers.LayerNormalization(epsilon=1e-6)(att1 + inNodes)att2 = MHAttention(dm,nhd, name = "att2")(inNodes={'q':att1,'k':encouts,'v':encouts,'m':pmask})att2 = tflow.keras.layers.Dropout(rate=drop)(att2)att2 = tflow.keras.layers.LayerNormalization(epsilon = 1e-6)(att2 + att1)outNodes = tflow.keras.layers.Dense(units=i, activation="relu")(att2)outNodes = tflow.keras.layers.Dense(units=dm)(outNodes)outNodes = tflow.keras.layers.Dropout(rate=drop)(outNodes)outNodes = tflow.keras.layers.LayerNormalization(epsilon=1e-6)(outNodes + att2)**return** tflow.keras.Model(inputs=[inNodes, encouts, lamask, pmask],outputs = outNodes,name = name) |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figah_HTML.gif) | 1\. Encoder Layer implements single Attention Learning object, and Decoder Layer implements two Attention Learning objects att1 and att2 according to Transformer Learning model2\. Again, *relu* function is used as Activation Function. It can modify or adopt different Activation Function to improve network performance as studied in Sect. [16.1](#533412_1_En_16_Chapter.xhtml_Sec1) |

Display sample Decoder Layer using Keras *plot_model()*:

| In[26] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figai_HTML.gif) | *# Create a decoder layer sample and show object association diagram*declayer_sample = declayer(i = 512, dm = 128, nhd = 4, drop = 0.3, name = "declayer_sample")tflow.keras.utils.plot_model(declayer_sample, to_file='declayer_sample.png', show_shapes=True) |
| Out[26] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figaj_HTML.gif) |

#### 16.4.8.6 Step 6. Implement Decoder

Decoder implementation involves the following processes:

1.  1.

    Embed network outputs.

2.  2.

    Look ahead and pad masking.

3.  3.

    Positional encoding scheme.

4.  4.

    Perform N-decoder layers.

| In[27] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figak_HTML.gif) | *# Implementation of Decoder class (decoder)***def** decoder(svcab,nlayers,x,dm,nhd,drop,name='decoder'):inNodes = tflow.keras.Input(shape=(**None**,), name="inNodes")encouts = tflow.keras.Input(shape=(**None**, dm), name="encouts")lamask = tflow.keras.Input(shape=(1, **None**, **None**), name="lamask")pmask = tflow.keras.Input(shape=(1, 1, **None**), name="pmask")embeddings = tflow.keras.layers.Embedding(svcab, dm)(inNodes)embeddings *= tflow.math.sqrt(tflow.cast(dm, tflow.float32))embeddings = PEncoding(svcab, dm)(embeddings)outNodes = tflow.keras.layers.Dropout(rate=drop)(embeddings)**for** i **in** range(nlayers):outNodes = declayer(i = x,dm=dm,nhd=nhd,drop=drop,name = 'declayer_{}'.format(i),)(inputs=[outNodes, encouts, lamask, pmask])**return** tflow.keras.Model(inputs=[inNodes, encouts, lamask, pmask],outputs = outNodes,name = name) |

Display sample Decoder using Keras Plot_model:

| In[28] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figal_HTML.gif) | *# Create a decoder sample and show object association diagram*decoder_sample = decoder(svcab=8192,nlayers=2,x = 512,dm = 128,nhd = 4,drop = 0.3,name = "decoder_sample")tflow.keras.utils.plot_model(decoder_sample, to_file='decoder_sample.png', show_shapes = **True**) |
| Out[28] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figam_HTML.gif) |

#### 16.4.8.7 Step 7. Implement Transformer

Transformer involves implementing Encoder, Decoder, and the final Linear Layer.

Transformer Decoder output is input to Linear Layer as a Recurrent Neural Network (RNN) and output model is returned.

| In[29] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figan_HTML.gif) | *# Implementation of* *Transformer* *Class***def** transformer(svcab, nlayers, x, dm, nhd, drop, name="transformer"):queries = tflow.keras.Input(shape=(**None**,), name="inNodes")dec_queries = tflow.keras.Input(shape=(**None**,), name="decNodes")enc_pmask = tflow.keras.layers.Lambda(gen_pmask, output_shape=(1, 1, **None**),name="enc_pmask")(queries)*# Perform Look Ahead Masking for Decoder Input for the Att1*lamask = tflow.keras.layers.Lambda(gen_lamask,output_shape=(1, **None**, **None**),name = "lamask")(dec_queries)*# Perform Padding Masking for Encoder Output for the Att2*dec_pmask = tflow.keras.layers.Lambda(gen_pmask,output_shape=(1, 1, **None**),name="dec_pmask")(queries)encouts = encoder(svcab=svcab,nlayers = nlayers,x = x,dm = dm,nhd = nhd,drop = drop,)(inputs = [queries, enc_pmask])decouts = decoder(svcab=svcab,nlayers = nlayers,x = x,dm = dm,nhd = nhd,drop=drop,)(inputs=[dec_queries, encouts, lamask, dec_pmask])responses = tflow.keras.layers.Dense(units=svcab, name="outNodes")(decouts)**return** tflow.keras.Model(inputs=[queries, dec_queries], outputs=responses, name=name) |

Display sample transformer object using Keras Plot_model:

| In[30] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figao_HTML.gif) | *# Create a transformer sample and display object diagram*transformer_sample = transformer(svcab=8192, nlayers=4, x=512,dm=128, nhd = 4, drop=0.3, name="transformer_sample")tflow.keras.utils.plot_model(transformer_sample, to_file="transformer_sample.png", show_shapes=**True**) |
| Out[30] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figap_HTML.gif) |

#### 16.4.8.8 Step 8. Model Training

Parameters for nLayers, dm, and units (x) had reduced to speed up training process.

| In[31] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figaq_HTML.gif) | *# Create* *Transformer* *Model*tflow.keras.backend.clear_session()model = transformer(svcab = SVCAB,nlayers=2,x=512,dm=256,nhd=8,drop=0.1) |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figar_HTML.gif) | 1\. A Movie Chatbot Transformer Model consists of two layers with 512 units, data-model size 256, head number 8 and dropout rate 0.1 according to Transformer Model as in Fig. [16.2](#533412_1_En_16_Chapter.xhtml_Fig2)2\. It is recommended to modify these parameter settings to improve network performance as discussed in Sect. [16.1](#533412_1_En_16_Chapter.xhtml_Sec1) |

#### 16.4.8.9 Step 9. Implement Model Evaluation Function

A loss function is implemented for system evaluation. It is important to apply a padding mask when calculating the loss since target sequences are padded.

| In[32] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figas_HTML.gif) | *# Implementation of Evaluation Function (Loss Function)***def** Eval_function(xtrue, xpred):xtrue = tflow.reshape(xtrue, shape=(-1, MLEN - 1))loss_val = tflow.keras.losses.SparseCategoricalCrossentropy(from_logits= **True**, reduction="none")(xtrue, xpred)mask_val = tflow.cast(tflow.not_equal(xtrue, 0), tflow.float32)loss_val = tflow.multiply(loss_val, mask_val)**return** tflow.reduce_mean(loss_val) |

#### 16.4.8.10 Step 10\. Implement Customized Learning Rate

Adam_Optimizer with customized learning rate is used with formula below:![$$ {I}_{\mathrm{rate}}={d}_{\mathrm{model}}^{-5}\ast \min \left( step\_ nu{m}^{-0.5}, step\_ nu m\ast warmup\_ step{s}^{-1.5}\right) $$](images/533412_1_En_16_Chapter/533412_1_En_16_Chapter_TeX_Equ3.png)(16.3)

| In[33] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figat_HTML.gif) | *# Implementation of Customized Learning Rate***class** CLearning(tflow.keras.optimizers.schedules.LearningRateSchedule):**def** __init__(self, dm, warmup_steps=4000):super(CLearning, self).__init__()self.dm = dmself.dm = tflow.cast(self.dm, tflow.float32)self.warmup_steps = warmup_steps**def** __call__(self, step):*# arg1 = tflow.math.rsqrt(step)*arg1 = tflow.math.rsqrt(tflow.cast(step, tflow.float32))arg2 = tflow.cast(step, tflow.float32) * (tflow.cast(self.warmup_steps, tflow.float32)**-1.5)**return** tflow.math.rsqrt(self.dm) * tflow.math.minimum(arg1, arg2) |

Plot customized Learning Rate:

| In[34] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figau_HTML.gif) | *# Create customized learning rate object and display performance*CLearning_sample = CLearning(dm=128)pyplt.plot(CLearning_sample(tflow.range(200000, dtype=tflow.float32)))pyplt.ylabel("Learning Rate")pyplt.xlabel("Train Step") |
| Out[34] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figav_HTML.gif) |

#### 16.4.8.11 Step 11\. Compile Chatbot Model

| In[35] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figaw_HTML.gif) | *# Compile Movie Chatbot Model**# Set the Customized Learning Rate*cLRate = CLearning(256)*# Set Adam Optimizers*optimizer = tflow.keras.optimizers.Adam(learning_rate=cLRate, beta_1=0.9, beta_2=0.98, epsilon=1e-9)*# Implement Accuracy Evaluation Scheme*def accuracy(xtrue, xpred):xtrue = tflow.reshape(xtrue, shape=(-1, MLEN - 1))return tflow.keras.metrics.sparse_categorical_accuracy(xtrue, xpred)*# Compile Chatbot Model*model.compile(optimizer=optimizer, loss=Eval_function, metrics=[accuracy]) |

#### 16.4.8.12 Step 12\. System Training (Model Fitting)

Train Chatbot transformer model by calling *model.fit()* for 20 epochs to save time.

| In[36] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figax_HTML.gif) | EPOCHS = 20model.fit(mDS, epochs = EPOCHS) |
| Out[36] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figay_HTML.gif) |

#### 16.4.8.13 Step 13\. System Evaluation and Live Chatting

System evaluation and live chatting implementation involve following steps:

1.  1.

    Create Mining() method by performing data preprocessing of all utterances.

2.  2.

    Perform tokenization of utterances and padded with START and END tokens.

3.  3.

    Perform LookAhead and Padding Masks.

4.  4.

    Construct Transformer model with Attention Learning.

5.  5.

    Implement chatting() method by decoder scheme.

6.  6.

    Combine chatted word sequences to decoder input.

7.  7.

    Use Transformer Model for system to predict responses based on previous training epochs.

| In[37] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figaz_HTML.gif) | *# Implementation of Movie Chatting class - mchat*def mchat(utterance):*# Utterance Preprocessing and add START AND END TOKENS*utterance = pp_utterance(utterance)utterance = tflow.expand_dims(START_TOKEN + m_token.encode(utterance) + END_TOKEN, axis = 0)*# Create response object*response = tflow.expand_dims(START_TOKEN, 0)**for** i **in** range(MLEN):chatting = model(inputs = [utterance, response], training = **False**)*# Choose last_word from token sequence*chatting = chatting[:, -1:, :]chatted_id = tflow.cast(tflow.argmax(chatting, axis=-1), tflow.int32)*# Return with chattedID with ENDTOKEN***if** tflow.equal(chatted_id, END_TOKEN[0]):**break***# Combine CHATTEDID with utterance response*response = tflow.concat([response, chatted_id], axis=-1)return tflow.squeeze(response, axis = 0)*# Implementation of main class for Movie Chatting - mchatting*def mchatting(utterance):mchatting = mchat(utterance)chatted_utterance = m_token.decode([i **for** i **in** mchatting **if** i < m_token.vocab_size])print('Query: {}'.format(utterance))print('Response: {}'.format(chatted_utterance))**return** chatted_utterance |

Try some movie conversations to see whether it works:

| In[38] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figba_HTML.gif) | output = mchatting("Where have you been?") |
| Out[38] | Query: Where have you been?Response: i m going to get my father . |

| In[39] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbb_HTML.gif) | output = mchatting("It's a trap") |
| Out[39] | Query: It's a trapResponse: i don t know what to do . it s just that way . |

| In[40] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbc_HTML.gif) | output = mchatting("Do you need help?") |
| Out[40] | Query: Do you need help?Response: no . |

| In[41] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbd_HTML.gif) | output = mchatting("What do you think?") |
| Out[41] | Query: What do you think?Response: i don t know . i don t know . i m not sure . i just had to see what i m saying . |

| In[42] | ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbe_HTML.gif) | output = mchatting("Are you happy?") |
| Out[42] | Query: Are you happy?Response: no . but you re not . you re not sure ? |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbf_HTML.gif) | 1\. Training showed that epochs 1–20 are rather slow but increased in accuracy and decreased in loss rate2\. Two chatbots experiments with one used 2 epochs and the other used 20 epochs. Results showed that performance on 20 epochs has satisfactory performance than the one with 2 epochs3\. Increase epochs, say up to 50 epochs to review whether accuracy has continuous improvement. It is natural to require more time unless there are sufficient GPUs |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbg_HTML.gif) | **Workshop 7.1 Fine-tune Chatbot Model**TensorFlow and Transformer Technology are used to develop a domain-based Chatbot systemThere are rooms to fine-tune model performance like any AI model. It can be conducted by: 1. Dataset Level  – Enhance preprocessing process  – Improve data record selection scheme, e.g. sample size, utterance max length, etc. 2. Network Model Level  – Fine-tune system parameters, e.g. Learning Rate and Method, etc.  – Fine-tune Transformer Model by modifying Attention Function etc. Compare performances (MUST) and analysis (bonus)Fine-tune Movie Chatbot model and compare with original version |

| ![](images/533412_1_En_16_Chapter/533412_1_En_16_Figbh_HTML.gif) | **Workshop 7.2 Mini Project - Build a Semantic-Level AI Chatbot System**Extend Character-level and Word-level NLU to a Semantic-Level NLU 1. Modify codes of AI Chatbot learnt in this section to implement a Semantic-level AI Chatbot system 2. Compare system performance of this revised system with previous Character-level and Word-level AI Chatbot system |

## 16.5 Related Works

This workshop had integrated all NLP related implementation techniques including TensorFlow and Keras with Transformer Technology to design an AI-based NLP application chatbot system. It is a step-by-step implementation consisting of data preprocessing, model construction, system training, testing evaluation process; and Attention Learning and Transformer Technology with TensorFlow and Keras implementation platform easily applied to other chatbot domain and interactive QA systems using Cornell Large Movie dataset with over 200,000 movie conversations with 10,000+ movie characters.

Nevertheless, it is only the dawn of journey. There are regular new R&D prevalence and usage in NLP applications. Below are lists of renowned domains and resources related to chatbot systems for reference.Datasets for Chatbot Systems:

*   Taskmaster from Google Research (GoogleResearch [2022a](#533412_1_En_16_Chapter.xhtml_CR16)).

*   Simulated Dialogue dataset from Google Research (GoogleResearch [2022b](#533412_1_En_16_Chapter.xhtml_CR17)).

*   Dialog Challenge dataset from Microsoft (MicrosoftDialog [2022](#533412_1_En_16_Chapter.xhtml_CR23)).

*   Dialog State Tracking Challenge dataset (DSTC [2022](#533412_1_En_16_Chapter.xhtml_CR10)).

Keras Modules and Optimizer:

*   Keras layers (Keras [2022a](#533412_1_En_16_Chapter.xhtml_CR20)).

*   Keras optimizers (Keras [2022b](#533412_1_En_16_Chapter.xhtml_CR21)).

*   An overview of optimizers (Ruder [2022](#533412_1_En_16_Chapter.xhtml_CR27)).

*   Adam optimizer (Adam [2022](#533412_1_En_16_Chapter.xhtml_CR1)).

Famous Chatbot System:

*   Amazon Alexa developer blog (Alexa [2022](#533412_1_En_16_Chapter.xhtml_CR2)).

*   Apple Siri Developer (AppleSiri [2022](#533412_1_En_16_Chapter.xhtml_CR3)).

*   Duer from Baidu (Duer [2022](#533412_1_En_16_Chapter.xhtml_CR9)).

*   Google Assistant (GoogleAssistant [2022](#533412_1_En_16_Chapter.xhtml_CR15)).

*   Microsoft Cortana Developer (MicrosoftCortana [2022](#533412_1_En_16_Chapter.xhtml_CR22)).

*   Samsung Bixby Developer (SamsungBixby [2022](#533412_1_En_16_Chapter.xhtml_CR28)).

*   Xiaowei from Tencent (Xiaowei [2022](#533412_1_En_16_Chapter.xhtml_CR34)).

IndexAAbstractive Text Summary (ATS)[212](#533412_1_En_9_Chapter.xhtml_PB212)Add-*k* smoothingAdjectives[43](#533412_1_En_3_Chapter.xhtml_PB43), [44](#533412_1_En_3_Chapter.xhtml_PB44)Adverbs[43](#533412_1_En_3_Chapter.xhtml_PB43), [44](#533412_1_En_3_Chapter.xhtml_PB44), [51](#533412_1_En_3_Chapter.xhtml_PB51)AI Tutor[3](#533412_1_En_1_Chapter.xhtml_PB3), [4](#533412_1_En_1_Chapter.xhtml_PB4), [15](#533412_1_En_1_Chapter.xhtml_PB15)Alexa[402](#533412_1_En_16_Chapter.xhtml_PB402), [403](#533412_1_En_16_Chapter.xhtml_PB403), 431AliMe QA System[231](#533412_1_En_9_Chapter.xhtml_PB231)–[232](#533412_1_En_9_Chapter.xhtml_PB232)A Lite BERT (ALBERT)[195](#533412_1_En_8_Chapter.xhtml_PB195)AllGenie[402](#533412_1_En_16_Chapter.xhtml_PB402)Anaphora[151](#533412_1_En_7_Chapter.xhtml_PB151), [155](#533412_1_En_7_Chapter.xhtml_PB155), [158](#533412_1_En_7_Chapter.xhtml_PB158), [169](#533412_1_En_7_Chapter.xhtml_PB169)Antecedent[151](#533412_1_En_7_Chapter.xhtml_PB151), [164](#533412_1_En_7_Chapter.xhtml_PB164)–[166](#533412_1_En_7_Chapter.xhtml_PB166), [169](#533412_1_En_7_Chapter.xhtml_PB169), [170](#533412_1_En_7_Chapter.xhtml_PB170)Antonyms[121](#533412_1_En_6_Chapter.xhtml_PB121)–[122](#533412_1_En_6_Chapter.xhtml_PB122)Artificial Intelligence Markup (AIML)[226](#533412_1_En_9_Chapter.xhtml_PB226)Artificial neural networks (ANNs)[180](#533412_1_En_8_Chapter.xhtml_PB180), [335](#533412_1_En_14_Chapter.xhtml_PB335), 357Attention equation410Augmented translation network (ATN)[9](#533412_1_En_1_Chapter.xhtml_PB9)BBackoff and Interpolation (B&I)[39](#533412_1_En_2_Chapter.xhtml_PB39)BASEBALL system[8](#533412_1_En_1_Chapter.xhtml_PB8)Bidirectional[373](#533412_1_En_15_Chapter.xhtml_PB373), [377](#533412_1_En_15_Chapter.xhtml_PB377)Bidirectional Encoder Representation from Transformer (BERT)[192](#533412_1_En_8_Chapter.xhtml_PB192)–[196](#533412_1_En_8_Chapter.xhtml_PB196), [201](#533412_1_En_9_Chapter.xhtml_PB201), [204](#533412_1_En_9_Chapter.xhtml_PB204), [206](#533412_1_En_9_Chapter.xhtml_PB206), [227](#533412_1_En_9_Chapter.xhtml_PB227), 228, [243](#533412_1_En_10_Chapter.xhtml_PB243), [373](#533412_1_En_15_Chapter.xhtml_PB373), [374](#533412_1_En_15_Chapter.xhtml_PB374), [377](#533412_1_En_15_Chapter.xhtml_PB377)–[392](#533412_1_En_15_Chapter.xhtml_PB392), 397Bidirectional Recurrent Neural Network (BRNN)[186](#533412_1_En_8_Chapter.xhtml_PB186)–[188](#533412_1_En_8_Chapter.xhtml_PB188)Bigrams[21](#533412_1_En_2_Chapter.xhtml_PB21), [27](#533412_1_En_2_Chapter.xhtml_PB27)–[32](#533412_1_En_2_Chapter.xhtml_PB32), [37](#533412_1_En_2_Chapter.xhtml_PB37), [38](#533412_1_En_2_Chapter.xhtml_PB38), 269, 271–273, 275Bixby[402](#533412_1_En_16_Chapter.xhtml_PB402), 431Bottom-up parser[82](#533412_1_En_4_Chapter.xhtml_PB82)–[84](#533412_1_En_4_Chapter.xhtml_PB84)Brill, E.[61](#533412_1_En_3_Chapter.xhtml_PB61)Brill Taggers[61](#533412_1_En_3_Chapter.xhtml_PB61)–[63](#533412_1_En_3_Chapter.xhtml_PB63)Brown Corpus[22](#533412_1_En_2_Chapter.xhtml_PB22), [24](#533412_1_En_2_Chapter.xhtml_PB24), [56](#533412_1_En_3_Chapter.xhtml_PB56)CCanonical form[101](#533412_1_En_5_Chapter.xhtml_PB101), [102](#533412_1_En_5_Chapter.xhtml_PB102), [112](#533412_1_En_5_Chapter.xhtml_PB112)Carroll, L.[247](#533412_1_En_10_Chapter.xhtml_PB247)Case roles analysis[106](#533412_1_En_5_Chapter.xhtml_PB106)Cataphor[151](#533412_1_En_7_Chapter.xhtml_PB151)CELEX[47](#533412_1_En_3_Chapter.xhtml_PB47), [51](#533412_1_En_3_Chapter.xhtml_PB51)–[56](#533412_1_En_3_Chapter.xhtml_PB56)Centering algorithm[166](#533412_1_En_7_Chapter.xhtml_PB166)–[169](#533412_1_En_7_Chapter.xhtml_PB169)Centering theory (CT)[166](#533412_1_En_7_Chapter.xhtml_PB166)–[169](#533412_1_En_7_Chapter.xhtml_PB169)CFG parsing[67](#533412_1_En_4_Chapter.xhtml_PB67), [79](#533412_1_En_4_Chapter.xhtml_PB79), [93](#533412_1_En_4_Chapter.xhtml_PB93)Chain rule[24](#533412_1_En_2_Chapter.xhtml_PB24)–[25](#533412_1_En_2_Chapter.xhtml_PB25), [40](#533412_1_En_2_Chapter.xhtml_PB40)Chatbots[3](#533412_1_En_1_Chapter.xhtml_PB3), [4](#533412_1_En_1_Chapter.xhtml_PB4), [9](#533412_1_En_1_Chapter.xhtml_PB9), [10](#533412_1_En_1_Chapter.xhtml_PB10), [14](#533412_1_En_1_Chapter.xhtml_PB14), [401](#533412_1_En_16_Chapter.xhtml_PB401), [402](#533412_1_En_16_Chapter.xhtml_PB402), [404](#533412_1_En_16_Chapter.xhtml_PB404), 410, 430Chomsky, N.[8](#533412_1_En_1_Chapter.xhtml_PB8)COBUILD[51](#533412_1_En_3_Chapter.xhtml_PB51)Coherence[151](#533412_1_En_7_Chapter.xhtml_PB151)–[154](#533412_1_En_7_Chapter.xhtml_PB154), [159](#533412_1_En_7_Chapter.xhtml_PB159)–[162](#533412_1_En_7_Chapter.xhtml_PB162), [167](#533412_1_En_7_Chapter.xhtml_PB167), [171](#533412_1_En_7_Chapter.xhtml_PB171)Coherence relation[159](#533412_1_En_7_Chapter.xhtml_PB159)Cohesion[154](#533412_1_En_7_Chapter.xhtml_PB154)Collocation263–264Common sense[116](#533412_1_En_6_Chapter.xhtml_PB116), [124](#533412_1_En_6_Chapter.xhtml_PB124)world knowledge[21](#533412_1_En_2_Chapter.xhtml_PB21), [29](#533412_1_En_2_Chapter.xhtml_PB29)Compositional semantic analysis[117](#533412_1_En_6_Chapter.xhtml_PB117)–[118](#533412_1_En_6_Chapter.xhtml_PB118), [145](#533412_1_En_6_Chapter.xhtml_PB145)Compositional semantics[118](#533412_1_En_6_Chapter.xhtml_PB118)Computational linguistics (CL)[5](#533412_1_En_1_Chapter.xhtml_PB5), [10](#533412_1_En_1_Chapter.xhtml_PB10), [48](#533412_1_En_3_Chapter.xhtml_PB48)Computational linguists[49](#533412_1_En_3_Chapter.xhtml_PB49)Computer-to-computer interaction (CCI)[149](#533412_1_En_7_Chapter.xhtml_PB149)Conceptual dependency (CD)[99](#533412_1_En_5_Chapter.xhtml_PB99)Conceptual dependency diagram (CDD)[98](#533412_1_En_5_Chapter.xhtml_PB98), [99](#533412_1_En_5_Chapter.xhtml_PB99)Conjunctions[43](#533412_1_En_3_Chapter.xhtml_PB43), [51](#533412_1_En_3_Chapter.xhtml_PB51)–[54](#533412_1_En_3_Chapter.xhtml_PB54)Connectives[108](#533412_1_En_5_Chapter.xhtml_PB108)Constituent[70](#533412_1_En_4_Chapter.xhtml_PB70)–[74](#533412_1_En_4_Chapter.xhtml_PB74), [76](#533412_1_En_4_Chapter.xhtml_PB76), [77](#533412_1_En_4_Chapter.xhtml_PB77), [85](#533412_1_En_4_Chapter.xhtml_PB85), [88](#533412_1_En_4_Chapter.xhtml_PB88), [91](#533412_1_En_4_Chapter.xhtml_PB91)Constituent Likelihood Automatic Word-tagging System (CLAWS)[56](#533412_1_En_3_Chapter.xhtml_PB56)Context-free grammar (CFG)[67](#533412_1_En_4_Chapter.xhtml_PB67), [76](#533412_1_En_4_Chapter.xhtml_PB76), [77](#533412_1_En_4_Chapter.xhtml_PB77), [87](#533412_1_En_4_Chapter.xhtml_PB87), [93](#533412_1_En_4_Chapter.xhtml_PB93)Context-free language (CFL)[76](#533412_1_En_4_Chapter.xhtml_PB76)–[77](#533412_1_En_4_Chapter.xhtml_PB77)Conversational artificial intelligence[402](#533412_1_En_16_Chapter.xhtml_PB402)Convolutional neural networks (CNNs)[170](#533412_1_En_7_Chapter.xhtml_PB170)Coordinating conjunctions[52](#533412_1_En_3_Chapter.xhtml_PB52)Coreference[150](#533412_1_En_7_Chapter.xhtml_PB150)–[153](#533412_1_En_7_Chapter.xhtml_PB153), [159](#533412_1_En_7_Chapter.xhtml_PB159), [163](#533412_1_En_7_Chapter.xhtml_PB163)–[170](#533412_1_En_7_Chapter.xhtml_PB170)Coreference resolution[150](#533412_1_En_7_Chapter.xhtml_PB150), [151](#533412_1_En_7_Chapter.xhtml_PB151), [163](#533412_1_En_7_Chapter.xhtml_PB163)Cornell Large Movie Conversation Dataset[401](#533412_1_En_16_Chapter.xhtml_PB401)Cornell Movie Corpus archive[404](#533412_1_En_16_Chapter.xhtml_PB404), [405](#533412_1_En_16_Chapter.xhtml_PB405)Corpus[19](#533412_1_En_2_Chapter.xhtml_PB19), [21](#533412_1_En_2_Chapter.xhtml_PB21)–[25](#533412_1_En_2_Chapter.xhtml_PB25), [27](#533412_1_En_2_Chapter.xhtml_PB27), [29](#533412_1_En_2_Chapter.xhtml_PB29)–[31](#533412_1_En_2_Chapter.xhtml_PB31), [33](#533412_1_En_2_Chapter.xhtml_PB33), [36](#533412_1_En_2_Chapter.xhtml_PB36), [38](#533412_1_En_2_Chapter.xhtml_PB38)–[41](#533412_1_En_2_Chapter.xhtml_PB41), [44](#533412_1_En_3_Chapter.xhtml_PB44), [45](#533412_1_En_3_Chapter.xhtml_PB45), [51](#533412_1_En_3_Chapter.xhtml_PB51), [56](#533412_1_En_3_Chapter.xhtml_PB56), [57](#533412_1_En_3_Chapter.xhtml_PB57), [59](#533412_1_En_3_Chapter.xhtml_PB59), [60](#533412_1_En_3_Chapter.xhtml_PB60), [63](#533412_1_En_3_Chapter.xhtml_PB63), [244](#533412_1_En_10_Chapter.xhtml_PB244), 251, 252, 254–255, 259, 262, 264Cortana[402](#533412_1_En_16_Chapter.xhtml_PB402), 431Cosine similarity327–328DDecoder[188](#533412_1_En_8_Chapter.xhtml_PB188)Deep learning[10](#533412_1_En_1_Chapter.xhtml_PB10)DeepQA[9](#533412_1_En_1_Chapter.xhtml_PB9)Dekang Lin method[135](#533412_1_En_6_Chapter.xhtml_PB135)Determiners[43](#533412_1_En_3_Chapter.xhtml_PB43), [46](#533412_1_En_3_Chapter.xhtml_PB46), [51](#533412_1_En_3_Chapter.xhtml_PB51)Discourse[48](#533412_1_En_3_Chapter.xhtml_PB48), [95](#533412_1_En_5_Chapter.xhtml_PB95), [97](#533412_1_En_5_Chapter.xhtml_PB97), [123](#533412_1_En_6_Chapter.xhtml_PB123), [124](#533412_1_En_6_Chapter.xhtml_PB124), [149](#533412_1_En_7_Chapter.xhtml_PB149), [151](#533412_1_En_7_Chapter.xhtml_PB151), [154](#533412_1_En_7_Chapter.xhtml_PB154), [155](#533412_1_En_7_Chapter.xhtml_PB155), [158](#533412_1_En_7_Chapter.xhtml_PB158)–[162](#533412_1_En_7_Chapter.xhtml_PB162), [164](#533412_1_En_7_Chapter.xhtml_PB164), [166](#533412_1_En_7_Chapter.xhtml_PB166), [167](#533412_1_En_7_Chapter.xhtml_PB167), [171](#533412_1_En_7_Chapter.xhtml_PB171)Discourse markers[211](#533412_1_En_9_Chapter.xhtml_PB211)Discourse segmentation[154](#533412_1_En_7_Chapter.xhtml_PB154), [208](#533412_1_En_9_Chapter.xhtml_PB208)–[212](#533412_1_En_9_Chapter.xhtml_PB212), [235](#533412_1_En_9_Chapter.xhtml_PB235)Dispersion253–255Distributional models[137](#533412_1_En_6_Chapter.xhtml_PB137)Document-likelihood[207](#533412_1_En_9_Chapter.xhtml_PB207), [208](#533412_1_En_9_Chapter.xhtml_PB208)Duer[402](#533412_1_En_16_Chapter.xhtml_PB402), 431EEmbedding words363–364Encoder[188](#533412_1_En_8_Chapter.xhtml_PB188)–[192](#533412_1_En_8_Chapter.xhtml_PB192), [373](#533412_1_En_15_Chapter.xhtml_PB373), [375](#533412_1_En_15_Chapter.xhtml_PB375)–[377](#533412_1_En_15_Chapter.xhtml_PB377)Extractive Text Summary (ETS)[212](#533412_1_En_9_Chapter.xhtml_PB212)Extrinsic evaluation[35](#533412_1_En_2_Chapter.xhtml_PB35)FFastText[320](#533412_1_En_13_Chapter.xhtml_PB320)Feature-based model[219](#533412_1_En_9_Chapter.xhtml_PB219)Feedforward neural network (FNN)[180](#533412_1_En_8_Chapter.xhtml_PB180)*Fillmore’s Case Roles Theory*Fillmore’s theory[103](#533412_1_En_5_Chapter.xhtml_PB103)–[107](#533412_1_En_5_Chapter.xhtml_PB107), [112](#533412_1_En_5_Chapter.xhtml_PB112)First-order predicate calculus (FOPC)[98](#533412_1_En_5_Chapter.xhtml_PB98), [100](#533412_1_En_5_Chapter.xhtml_PB100), [102](#533412_1_En_5_Chapter.xhtml_PB102), [103](#533412_1_En_5_Chapter.xhtml_PB103), [107](#533412_1_En_5_Chapter.xhtml_PB107)–[113](#533412_1_En_5_Chapter.xhtml_PB113)Frame-based representation[98](#533412_1_En_5_Chapter.xhtml_PB98)–[100](#533412_1_En_5_Chapter.xhtml_PB100)GGate recurrent unit (GRU)[185](#533412_1_En_8_Chapter.xhtml_PB185)–[187](#533412_1_En_8_Chapter.xhtml_PB187), [196](#533412_1_En_8_Chapter.xhtml_PB196)Generic summarization systems[217](#533412_1_En_9_Chapter.xhtml_PB217)Glove vectors[320](#533412_1_En_13_Chapter.xhtml_PB320)Good Turing (GT) Smoothing[36](#533412_1_En_2_Chapter.xhtml_PB36), [40](#533412_1_En_2_Chapter.xhtml_PB40)GPT[226](#533412_1_En_9_Chapter.xhtml_PB226)–228, [235](#533412_1_En_9_Chapter.xhtml_PB235)Grammar-based method[221](#533412_1_En_9_Chapter.xhtml_PB221)–[223](#533412_1_En_9_Chapter.xhtml_PB223)HHapaxes262, 263Hearst’s TextTiling[155](#533412_1_En_7_Chapter.xhtml_PB155)–[157](#533412_1_En_7_Chapter.xhtml_PB157), [171](#533412_1_En_7_Chapter.xhtml_PB171)Heterogeneous transfer learning[177](#533412_1_En_8_Chapter.xhtml_PB177)HMM Tagger[60](#533412_1_En_3_Chapter.xhtml_PB60)Hobbs algorithm[163](#533412_1_En_7_Chapter.xhtml_PB163)–[166](#533412_1_En_7_Chapter.xhtml_PB166)Hobbs, J.R.[159](#533412_1_En_7_Chapter.xhtml_PB159), [163](#533412_1_En_7_Chapter.xhtml_PB163)Homogeneous transfer learning[177](#533412_1_En_8_Chapter.xhtml_PB177)Homographs[119](#533412_1_En_6_Chapter.xhtml_PB119), [124](#533412_1_En_6_Chapter.xhtml_PB124)Homonymy[119](#533412_1_En_6_Chapter.xhtml_PB119)–[120](#533412_1_En_6_Chapter.xhtml_PB120)Homophones[119](#533412_1_En_6_Chapter.xhtml_PB119)Hopfield, J.[9](#533412_1_En_1_Chapter.xhtml_PB9)Hopfield Network[9](#533412_1_En_1_Chapter.xhtml_PB9)HuggingFace[373](#533412_1_En_15_Chapter.xhtml_PB373), [382](#533412_1_En_15_Chapter.xhtml_PB382)–[385](#533412_1_En_15_Chapter.xhtml_PB385), [390](#533412_1_En_15_Chapter.xhtml_PB390), [393](#533412_1_En_15_Chapter.xhtml_PB393), [394](#533412_1_En_15_Chapter.xhtml_PB394)Human–computer interaction (HCI)[10](#533412_1_En_1_Chapter.xhtml_PB10)Human language ambiguity7–[8](#533412_1_En_1_Chapter.xhtml_PB8)Human-to-computer interaction (HCI)[149](#533412_1_En_7_Chapter.xhtml_PB149)Hybrid POS tagging[45](#533412_1_En_3_Chapter.xhtml_PB45)Hypernymy[122](#533412_1_En_6_Chapter.xhtml_PB122), [129](#533412_1_En_6_Chapter.xhtml_PB129)Hyponymy[122](#533412_1_En_6_Chapter.xhtml_PB122), [129](#533412_1_En_6_Chapter.xhtml_PB129)IIMDB340, 350–352, 355, 365, 369, 371Inference[102](#533412_1_En_5_Chapter.xhtml_PB102)–[103](#533412_1_En_5_Chapter.xhtml_PB103), [111](#533412_1_En_5_Chapter.xhtml_PB111), [112](#533412_1_En_5_Chapter.xhtml_PB112)Inflection[43](#533412_1_En_3_Chapter.xhtml_PB43), [58](#533412_1_En_3_Chapter.xhtml_PB58)Information content similarity[134](#533412_1_En_6_Chapter.xhtml_PB134)–[135](#533412_1_En_6_Chapter.xhtml_PB135)Information extraction (IE)[15](#533412_1_En_1_Chapter.xhtml_PB15), 276, 283Information retrieval (IR)[15](#533412_1_En_1_Chapter.xhtml_PB15), [199](#533412_1_En_9_Chapter.xhtml_PB199)–[212](#533412_1_En_9_Chapter.xhtml_PB212), [226](#533412_1_En_9_Chapter.xhtml_PB226)–228, [235](#533412_1_En_9_Chapter.xhtml_PB235), 276Interjections[43](#533412_1_En_3_Chapter.xhtml_PB43), [50](#533412_1_En_3_Chapter.xhtml_PB50)Inverted document frequency (IDF)[200](#533412_1_En_9_Chapter.xhtml_PB200)JJupyter Notebook[244](#533412_1_En_10_Chapter.xhtml_PB244)KKaggle351KBQA[227](#533412_1_En_9_Chapter.xhtml_PB227), 228Keras[336](#533412_1_En_14_Chapter.xhtml_PB336), 357–371, [401](#533412_1_En_16_Chapter.xhtml_PB401), [404](#533412_1_En_16_Chapter.xhtml_PB404), 415, 418, 420, 422, 424, 430, 431Knowledge acquisition and inferencing (KAI)[11](#533412_1_En_1_Chapter.xhtml_PB11)Knowledge-based (KB)[125](#533412_1_En_6_Chapter.xhtml_PB125)LLanguage detection[336](#533412_1_En_14_Chapter.xhtml_PB336)Language model[21](#533412_1_En_2_Chapter.xhtml_PB21), [24](#533412_1_En_2_Chapter.xhtml_PB24), [26](#533412_1_En_2_Chapter.xhtml_PB26), [34](#533412_1_En_2_Chapter.xhtml_PB34), [40](#533412_1_En_2_Chapter.xhtml_PB40)Language model evaluation (LME)[34](#533412_1_En_2_Chapter.xhtml_PB34)–[40](#533412_1_En_2_Chapter.xhtml_PB40)Language modeling[24](#533412_1_En_2_Chapter.xhtml_PB24)–[25](#533412_1_En_2_Chapter.xhtml_PB25)Laplace (Add-one) Smoothing[36](#533412_1_En_2_Chapter.xhtml_PB36)–[38](#533412_1_En_2_Chapter.xhtml_PB38)Large Movie Reviews Dataset351Latent Semantic Analysis (LSA)[221](#533412_1_En_9_Chapter.xhtml_PB221)Latent Semantic Indexing[207](#533412_1_En_9_Chapter.xhtml_PB207)–[208](#533412_1_En_9_Chapter.xhtml_PB208)Lemma[23](#533412_1_En_2_Chapter.xhtml_PB23)Lesk Algorithm[136](#533412_1_En_6_Chapter.xhtml_PB136)Lexical ambiguity7, [123](#533412_1_En_6_Chapter.xhtml_PB123)Lexical analysis[75](#533412_1_En_4_Chapter.xhtml_PB75)Lexical dispersion plot253–255Lexical diversity258–259Lexicalized parsing[91](#533412_1_En_4_Chapter.xhtml_PB91)–[93](#533412_1_En_4_Chapter.xhtml_PB93)Lexical probability[92](#533412_1_En_4_Chapter.xhtml_PB92), [93](#533412_1_En_4_Chapter.xhtml_PB93)Lexical semantic analysis[117](#533412_1_En_6_Chapter.xhtml_PB117)Lexical semantics[117](#533412_1_En_6_Chapter.xhtml_PB117), [119](#533412_1_En_6_Chapter.xhtml_PB119), [145](#533412_1_En_6_Chapter.xhtml_PB145)Lexicology[6](#533412_1_En_1_Chapter.xhtml_PB6)Lexicon[75](#533412_1_En_4_Chapter.xhtml_PB75), [78](#533412_1_En_4_Chapter.xhtml_PB78), [80](#533412_1_En_4_Chapter.xhtml_PB80), [91](#533412_1_En_4_Chapter.xhtml_PB91)Linguistic levels[6](#533412_1_En_1_Chapter.xhtml_PB6), 7Log-linear model[170](#533412_1_En_7_Chapter.xhtml_PB170)Long short-term memory (LSTM)[10](#533412_1_En_1_Chapter.xhtml_PB10), [170](#533412_1_En_7_Chapter.xhtml_PB170), [183](#533412_1_En_8_Chapter.xhtml_PB183)–[186](#533412_1_En_8_Chapter.xhtml_PB186), [188](#533412_1_En_8_Chapter.xhtml_PB188), [196](#533412_1_En_8_Chapter.xhtml_PB196), [224](#533412_1_En_9_Chapter.xhtml_PB224), [226](#533412_1_En_9_Chapter.xhtml_PB226), [230](#533412_1_En_9_Chapter.xhtml_PB230), [335](#533412_1_En_14_Chapter.xhtml_PB335)–371, [374](#533412_1_En_15_Chapter.xhtml_PB374), [375](#533412_1_En_15_Chapter.xhtml_PB375), [388](#533412_1_En_15_Chapter.xhtml_PB388)Luhn’s Algorithm[219](#533412_1_En_9_Chapter.xhtml_PB219)MMachine learning (ML) method[169](#533412_1_En_7_Chapter.xhtml_PB169)–[170](#533412_1_En_7_Chapter.xhtml_PB170)Machine translation (MT)[8](#533412_1_En_1_Chapter.xhtml_PB8), [14](#533412_1_En_1_Chapter.xhtml_PB14), [19](#533412_1_En_2_Chapter.xhtml_PB19), [22](#533412_1_En_2_Chapter.xhtml_PB22)Markov chain[25](#533412_1_En_2_Chapter.xhtml_PB25)–[27](#533412_1_En_2_Chapter.xhtml_PB27), [40](#533412_1_En_2_Chapter.xhtml_PB40)Maximum entropy Markov model (MEMM)[60](#533412_1_En_3_Chapter.xhtml_PB60)Maximum likelihood estimates (MLE)[30](#533412_1_En_2_Chapter.xhtml_PB30)Meaning representations[95](#533412_1_En_5_Chapter.xhtml_PB95)–[98](#533412_1_En_5_Chapter.xhtml_PB98), [100](#533412_1_En_5_Chapter.xhtml_PB100)–[103](#533412_1_En_5_Chapter.xhtml_PB103), [110](#533412_1_En_5_Chapter.xhtml_PB110), [112](#533412_1_En_5_Chapter.xhtml_PB112), [113](#533412_1_En_5_Chapter.xhtml_PB113)MeSH[130](#533412_1_En_6_Chapter.xhtml_PB130)–[131](#533412_1_En_6_Chapter.xhtml_PB131)Metaphor[120](#533412_1_En_6_Chapter.xhtml_PB120)Metonymy[120](#533412_1_En_6_Chapter.xhtml_PB120)Minsky, M.[99](#533412_1_En_5_Chapter.xhtml_PB99)Modal verb[54](#533412_1_En_3_Chapter.xhtml_PB54)Morphological parsing[79](#533412_1_En_4_Chapter.xhtml_PB79)Morphology[6](#533412_1_En_1_Chapter.xhtml_PB6)Morphology analysis[96](#533412_1_En_5_Chapter.xhtml_PB96)Movie comments351Multi-head-attention (MHAttention)[191](#533412_1_En_8_Chapter.xhtml_PB191), [376](#533412_1_En_15_Chapter.xhtml_PB376), 411–412Multiple document summarization[217](#533412_1_En_9_Chapter.xhtml_PB217)–[224](#533412_1_En_9_Chapter.xhtml_PB224)NName entity recognition (NER)[227](#533412_1_En_9_Chapter.xhtml_PB227), 276Natural language generation (NLG)[11](#533412_1_En_1_Chapter.xhtml_PB11)Natural language processing[3](#533412_1_En_1_Chapter.xhtml_PB3)–16Natural language toolkit (NLTK)[243](#533412_1_En_10_Chapter.xhtml_PB243)–264, [267](#533412_1_En_11_Chapter.xhtml_PB267)–311, [401](#533412_1_En_16_Chapter.xhtml_PB401)Natural language understanding (NLU)[11](#533412_1_En_1_Chapter.xhtml_PB11)–[13](#533412_1_En_1_Chapter.xhtml_PB13), [48](#533412_1_En_3_Chapter.xhtml_PB48), [65](#533412_1_En_3_Chapter.xhtml_PB65), [70](#533412_1_En_4_Chapter.xhtml_PB70), 276Next sentence prediction (NSP)[193](#533412_1_En_8_Chapter.xhtml_PB193), [195](#533412_1_En_8_Chapter.xhtml_PB195)N-gram[21](#533412_1_En_2_Chapter.xhtml_PB21), [22](#533412_1_En_2_Chapter.xhtml_PB22), [26](#533412_1_En_2_Chapter.xhtml_PB26), [27](#533412_1_En_2_Chapter.xhtml_PB27), [29](#533412_1_En_2_Chapter.xhtml_PB29)–[33](#533412_1_En_2_Chapter.xhtml_PB33), [35](#533412_1_En_2_Chapter.xhtml_PB35), [36](#533412_1_En_2_Chapter.xhtml_PB36), [38](#533412_1_En_2_Chapter.xhtml_PB38)–[41](#533412_1_En_2_Chapter.xhtml_PB41), [46](#533412_1_En_3_Chapter.xhtml_PB46), [47](#533412_1_En_3_Chapter.xhtml_PB47), [58](#533412_1_En_3_Chapter.xhtml_PB58), [60](#533412_1_En_3_Chapter.xhtml_PB60), [86](#533412_1_En_4_Chapter.xhtml_PB86), [87](#533412_1_En_4_Chapter.xhtml_PB87), [90](#533412_1_En_4_Chapter.xhtml_PB90), [92](#533412_1_En_4_Chapter.xhtml_PB92), [211](#533412_1_En_9_Chapter.xhtml_PB211), [267](#533412_1_En_11_Chapter.xhtml_PB267), [268](#533412_1_En_11_Chapter.xhtml_PB268), 270, 271, 273Noun-phrase (NP)[72](#533412_1_En_4_Chapter.xhtml_PB72)Nouns[43](#533412_1_En_3_Chapter.xhtml_PB43), [44](#533412_1_En_3_Chapter.xhtml_PB44), [49](#533412_1_En_3_Chapter.xhtml_PB49), [51](#533412_1_En_3_Chapter.xhtml_PB51), [53](#533412_1_En_3_Chapter.xhtml_PB53), [56](#533412_1_En_3_Chapter.xhtml_PB56)PParsing[67](#533412_1_En_4_Chapter.xhtml_PB67)–[94](#533412_1_En_4_Chapter.xhtml_PB94), [268](#533412_1_En_11_Chapter.xhtml_PB268)Part-of-Speech (POS)[43](#533412_1_En_3_Chapter.xhtml_PB43)–[65](#533412_1_En_3_Chapter.xhtml_PB65), [67](#533412_1_En_4_Chapter.xhtml_PB67)Path-based similarity[132](#533412_1_En_6_Chapter.xhtml_PB132)–[134](#533412_1_En_6_Chapter.xhtml_PB134), [145](#533412_1_En_6_Chapter.xhtml_PB145)Penn Treebank (PTB)[45](#533412_1_En_3_Chapter.xhtml_PB45), [46](#533412_1_En_3_Chapter.xhtml_PB46)Perplexity (PP)[34](#533412_1_En_2_Chapter.xhtml_PB34)–[35](#533412_1_En_2_Chapter.xhtml_PB35), [41](#533412_1_En_2_Chapter.xhtml_PB41)Phonetics[6](#533412_1_En_1_Chapter.xhtml_PB6)Phonological parsing[79](#533412_1_En_4_Chapter.xhtml_PB79)Pointer-Generator Networks[224](#533412_1_En_9_Chapter.xhtml_PB224)Point-wise Mutual Information (PMI)[139](#533412_1_En_6_Chapter.xhtml_PB139)Polysemy[120](#533412_1_En_6_Chapter.xhtml_PB120), [129](#533412_1_En_6_Chapter.xhtml_PB129)Porter Stemmer[285](#533412_1_En_12_Chapter.xhtml_PB285), 289–292Positional encoding189–[190](#533412_1_En_8_Chapter.xhtml_PB190), 413, 416Positive Point-wise Mutual Information (PPMI)[140](#533412_1_En_6_Chapter.xhtml_PB140)–[142](#533412_1_En_6_Chapter.xhtml_PB142), [144](#533412_1_En_6_Chapter.xhtml_PB144)–[146](#533412_1_En_6_Chapter.xhtml_PB146)POS tagger[285](#533412_1_En_12_Chapter.xhtml_PB285), 304–306, 308–310POS tagging[44](#533412_1_En_3_Chapter.xhtml_PB44), [45](#533412_1_En_3_Chapter.xhtml_PB45), [47](#533412_1_En_3_Chapter.xhtml_PB47)–[49](#533412_1_En_3_Chapter.xhtml_PB49), [58](#533412_1_En_3_Chapter.xhtml_PB58), [60](#533412_1_En_3_Chapter.xhtml_PB60), [64](#533412_1_En_3_Chapter.xhtml_PB64), [65](#533412_1_En_3_Chapter.xhtml_PB65), [124](#533412_1_En_6_Chapter.xhtml_PB124), [244](#533412_1_En_10_Chapter.xhtml_PB244), [285](#533412_1_En_12_Chapter.xhtml_PB285)–311POS Tagset301, 302Pragmatic[124](#533412_1_En_6_Chapter.xhtml_PB124)Pragmatic ambiguity[8](#533412_1_En_1_Chapter.xhtml_PB8)Pragmatic analysis[12](#533412_1_En_1_Chapter.xhtml_PB12), [13](#533412_1_En_1_Chapter.xhtml_PB13), 16Pragmatic meaning[95](#533412_1_En_5_Chapter.xhtml_PB95)Pragmatics analysis[149](#533412_1_En_7_Chapter.xhtml_PB149)Predicates[108](#533412_1_En_5_Chapter.xhtml_PB108), [109](#533412_1_En_5_Chapter.xhtml_PB109)Prepositions[51](#533412_1_En_3_Chapter.xhtml_PB51)–[52](#533412_1_En_3_Chapter.xhtml_PB52)Probabilistic context-free grammar (PCFG)[87](#533412_1_En_4_Chapter.xhtml_PB87), [88](#533412_1_En_4_Chapter.xhtml_PB88), [90](#533412_1_En_4_Chapter.xhtml_PB90)–[91](#533412_1_En_4_Chapter.xhtml_PB91), [94](#533412_1_En_4_Chapter.xhtml_PB94)Probabilistic Ranking Principle (PRP)[202](#533412_1_En_9_Chapter.xhtml_PB202)–[207](#533412_1_En_9_Chapter.xhtml_PB207)Pronouns[43](#533412_1_En_3_Chapter.xhtml_PB43), [51](#533412_1_En_3_Chapter.xhtml_PB51), [53](#533412_1_En_3_Chapter.xhtml_PB53), [55](#533412_1_En_3_Chapter.xhtml_PB55)PTB Tagset[285](#533412_1_En_12_Chapter.xhtml_PB285), 302QQ&A chatbots[19](#533412_1_En_2_Chapter.xhtml_PB19)QA systems16, [224](#533412_1_En_9_Chapter.xhtml_PB224), [225](#533412_1_En_9_Chapter.xhtml_PB225), [227](#533412_1_En_9_Chapter.xhtml_PB227)–[229](#533412_1_En_9_Chapter.xhtml_PB229), [231](#533412_1_En_9_Chapter.xhtml_PB231), [233](#533412_1_En_9_Chapter.xhtml_PB233), [235](#533412_1_En_9_Chapter.xhtml_PB235)Quadrigram[22](#533412_1_En_2_Chapter.xhtml_PB22), [33](#533412_1_En_2_Chapter.xhtml_PB33), 269, 275Quantifiers[108](#533412_1_En_5_Chapter.xhtml_PB108)Query-focused summarization (QFS) systems[215](#533412_1_En_9_Chapter.xhtml_PB215)–[216](#533412_1_En_9_Chapter.xhtml_PB216)Query-likelihood[207](#533412_1_En_9_Chapter.xhtml_PB207)–[208](#533412_1_En_9_Chapter.xhtml_PB208)RRecurrent neural network (RNN)[170](#533412_1_En_7_Chapter.xhtml_PB170), [180](#533412_1_En_8_Chapter.xhtml_PB180)–[188](#533412_1_En_8_Chapter.xhtml_PB188), [196](#533412_1_En_8_Chapter.xhtml_PB196), [373](#533412_1_En_15_Chapter.xhtml_PB373)Referring expression (RE)[159](#533412_1_En_7_Chapter.xhtml_PB159), [161](#533412_1_En_7_Chapter.xhtml_PB161)Regular language (RL)[76](#533412_1_En_4_Chapter.xhtml_PB76)Resnik method[135](#533412_1_En_6_Chapter.xhtml_PB135), [145](#533412_1_En_6_Chapter.xhtml_PB145)Rhetorical structure theory (RST)[158](#533412_1_En_7_Chapter.xhtml_PB158), [209](#533412_1_En_9_Chapter.xhtml_PB209), [211](#533412_1_En_9_Chapter.xhtml_PB211)Rule-based POS tagging[45](#533412_1_En_3_Chapter.xhtml_PB45)Rule-based QA systems[227](#533412_1_En_9_Chapter.xhtml_PB227)SSelectional restrictions[107](#533412_1_En_5_Chapter.xhtml_PB107)Self-attention[190](#533412_1_En_8_Chapter.xhtml_PB190), 410Self-attention mechanism[227](#533412_1_En_9_Chapter.xhtml_PB227)Semantic ambiguity7Semantic analysis[12](#533412_1_En_1_Chapter.xhtml_PB12), [13](#533412_1_En_1_Chapter.xhtml_PB13), [244](#533412_1_En_10_Chapter.xhtml_PB244), [268](#533412_1_En_11_Chapter.xhtml_PB268), [313](#533412_1_En_13_Chapter.xhtml_PB313)–333Semantic categorization330Semantic level[6](#533412_1_En_1_Chapter.xhtml_PB6)Semantic meaning[95](#533412_1_En_5_Chapter.xhtml_PB95)Semantic networks[98](#533412_1_En_5_Chapter.xhtml_PB98)–[99](#533412_1_En_5_Chapter.xhtml_PB99)Semantic processing[97](#533412_1_En_5_Chapter.xhtml_PB97)Semantics[48](#533412_1_En_3_Chapter.xhtml_PB48), [95](#533412_1_En_5_Chapter.xhtml_PB95), [107](#533412_1_En_5_Chapter.xhtml_PB107), [108](#533412_1_En_5_Chapter.xhtml_PB108), [111](#533412_1_En_5_Chapter.xhtml_PB111)Semantic similarity[320](#533412_1_En_13_Chapter.xhtml_PB320), 323, 326–333Semi-supervised methods[125](#533412_1_En_6_Chapter.xhtml_PB125)Sentiment analysis[15](#533412_1_En_1_Chapter.xhtml_PB15), [337](#533412_1_En_14_Chapter.xhtml_PB337), [338](#533412_1_En_14_Chapter.xhtml_PB338), [401](#533412_1_En_16_Chapter.xhtml_PB401)Shakespeare, W.[31](#533412_1_En_2_Chapter.xhtml_PB31)Shannon’s method[31](#533412_1_En_2_Chapter.xhtml_PB31), [32](#533412_1_En_2_Chapter.xhtml_PB32)Sherlock Holmes[27](#533412_1_En_2_Chapter.xhtml_PB27)–[31](#533412_1_En_2_Chapter.xhtml_PB31), [33](#533412_1_En_2_Chapter.xhtml_PB33), [35](#533412_1_En_2_Chapter.xhtml_PB35), [37](#533412_1_En_2_Chapter.xhtml_PB37), [38](#533412_1_En_2_Chapter.xhtml_PB38), [40](#533412_1_En_2_Chapter.xhtml_PB40), [41](#533412_1_En_2_Chapter.xhtml_PB41), [247](#533412_1_En_10_Chapter.xhtml_PB247), 249, 251, 256, 257, 262, 263, [268](#533412_1_En_11_Chapter.xhtml_PB268), 270, 271, 275, 278–281Single and multiple document summarization[217](#533412_1_En_9_Chapter.xhtml_PB217)Smoothing[141](#533412_1_En_6_Chapter.xhtml_PB141)–[143](#533412_1_En_6_Chapter.xhtml_PB143)Smoothing techniques[36](#533412_1_En_2_Chapter.xhtml_PB36)Snowball Stemmer[285](#533412_1_En_12_Chapter.xhtml_PB285), 289, 291–292SpaCy[243](#533412_1_En_10_Chapter.xhtml_PB243), [267](#533412_1_En_11_Chapter.xhtml_PB267), 276–284, [313](#533412_1_En_13_Chapter.xhtml_PB313)–333, [335](#533412_1_En_14_Chapter.xhtml_PB335)–371, [373](#533412_1_En_15_Chapter.xhtml_PB373)–398, [401](#533412_1_En_16_Chapter.xhtml_PB401)Speech recognition[10](#533412_1_En_1_Chapter.xhtml_PB10), [12](#533412_1_En_1_Chapter.xhtml_PB12), [13](#533412_1_En_1_Chapter.xhtml_PB13), [268](#533412_1_En_11_Chapter.xhtml_PB268)Stem[23](#533412_1_En_2_Chapter.xhtml_PB23)Stemming[244](#533412_1_En_10_Chapter.xhtml_PB244), [285](#533412_1_En_12_Chapter.xhtml_PB285), 288, 289, 301Stochastic POS tagging[45](#533412_1_En_3_Chapter.xhtml_PB45)Stop-words292Subject–Predicate–Object (SPO)[227](#533412_1_En_9_Chapter.xhtml_PB227)SummaRuNNer[219](#533412_1_En_9_Chapter.xhtml_PB219), [221](#533412_1_En_9_Chapter.xhtml_PB221)Supervised discourse segmentation[158](#533412_1_En_7_Chapter.xhtml_PB158)Supervised learning (SL)[125](#533412_1_En_6_Chapter.xhtml_PB125)SVD model[208](#533412_1_En_9_Chapter.xhtml_PB208)Symbolic representations[118](#533412_1_En_6_Chapter.xhtml_PB118)Synonyms[121](#533412_1_En_6_Chapter.xhtml_PB121)Synsets[126](#533412_1_En_6_Chapter.xhtml_PB126), [145](#533412_1_En_6_Chapter.xhtml_PB145)Syntactic ambiguity7Syntactic levels[6](#533412_1_En_1_Chapter.xhtml_PB6)Syntactic parsing[79](#533412_1_En_4_Chapter.xhtml_PB79), [80](#533412_1_En_4_Chapter.xhtml_PB80)Syntactic rules[68](#533412_1_En_4_Chapter.xhtml_PB68)Syntax[48](#533412_1_En_3_Chapter.xhtml_PB48), [67](#533412_1_En_4_Chapter.xhtml_PB67)–[94](#533412_1_En_4_Chapter.xhtml_PB94)Syntax analysis[13](#533412_1_En_1_Chapter.xhtml_PB13), [67](#533412_1_En_4_Chapter.xhtml_PB67)TTaggers evaluations[63](#533412_1_En_3_Chapter.xhtml_PB63)–[64](#533412_1_En_3_Chapter.xhtml_PB64)Tagging[43](#533412_1_En_3_Chapter.xhtml_PB43)–[65](#533412_1_En_3_Chapter.xhtml_PB65), [335](#533412_1_En_14_Chapter.xhtml_PB335), [336](#533412_1_En_14_Chapter.xhtml_PB336), 358Tag sequence frequency[60](#533412_1_En_3_Chapter.xhtml_PB60)Tagset[56](#533412_1_En_3_Chapter.xhtml_PB56)–[58](#533412_1_En_3_Chapter.xhtml_PB58)Taskmaster430TensorFlow[316](#533412_1_En_13_Chapter.xhtml_PB316), [335](#533412_1_En_14_Chapter.xhtml_PB335), [336](#533412_1_En_14_Chapter.xhtml_PB336), 357, 358, 367, [373](#533412_1_En_15_Chapter.xhtml_PB373)–398, [401](#533412_1_En_16_Chapter.xhtml_PB401)–431Term-context matrix[139](#533412_1_En_6_Chapter.xhtml_PB139), [141](#533412_1_En_6_Chapter.xhtml_PB141), [145](#533412_1_En_6_Chapter.xhtml_PB145)Term Distribution Models[207](#533412_1_En_9_Chapter.xhtml_PB207)Term-document matrix[137](#533412_1_En_6_Chapter.xhtml_PB137)–[139](#533412_1_En_6_Chapter.xhtml_PB139)Term-frequency (TF)[200](#533412_1_En_9_Chapter.xhtml_PB200)Text analysis[243](#533412_1_En_10_Chapter.xhtml_PB243), 249, 253, 257, 259, 296–299TextCategorizer[335](#533412_1_En_14_Chapter.xhtml_PB335), [338](#533412_1_En_14_Chapter.xhtml_PB338)–343, 345, 347–351, 355, 356Text classification[244](#533412_1_En_10_Chapter.xhtml_PB244), [335](#533412_1_En_14_Chapter.xhtml_PB335)–371Text coherent[158](#533412_1_En_7_Chapter.xhtml_PB158)–[159](#533412_1_En_7_Chapter.xhtml_PB159)Text processing248–249, 252Text summarization (TS)[212](#533412_1_En_9_Chapter.xhtml_PB212)–[224](#533412_1_En_9_Chapter.xhtml_PB224), [235](#533412_1_En_9_Chapter.xhtml_PB235)TextTeaser[219](#533412_1_En_9_Chapter.xhtml_PB219)TextTiling[208](#533412_1_En_9_Chapter.xhtml_PB208)Thesaurus[130](#533412_1_En_6_Chapter.xhtml_PB130)–[132](#533412_1_En_6_Chapter.xhtml_PB132)TL system[235](#533412_1_En_9_Chapter.xhtml_PB235)Tokenization[243](#533412_1_En_10_Chapter.xhtml_PB243), [244](#533412_1_En_10_Chapter.xhtml_PB244), 255–259, [267](#533412_1_En_11_Chapter.xhtml_PB267)–288, 301Tokens[23](#533412_1_En_2_Chapter.xhtml_PB23)Top-down parser[80](#533412_1_En_4_Chapter.xhtml_PB80)–[82](#533412_1_En_4_Chapter.xhtml_PB82)Topic generation[336](#533412_1_En_14_Chapter.xhtml_PB336)Transfer learning (TL)[175](#533412_1_En_8_Chapter.xhtml_PB175)–[196](#533412_1_En_8_Chapter.xhtml_PB196)TransferTransfo Conversational Agents[234](#533412_1_En_9_Chapter.xhtml_PB234)–[235](#533412_1_En_9_Chapter.xhtml_PB235)Transformation-based learning (TBL)[61](#533412_1_En_3_Chapter.xhtml_PB61)–[62](#533412_1_En_3_Chapter.xhtml_PB62), [65](#533412_1_En_3_Chapter.xhtml_PB65)Transformers[170](#533412_1_En_7_Chapter.xhtml_PB170), [175](#533412_1_En_8_Chapter.xhtml_PB175)–[196](#533412_1_En_8_Chapter.xhtml_PB196), [243](#533412_1_En_10_Chapter.xhtml_PB243), [373](#533412_1_En_15_Chapter.xhtml_PB373)–398, [401](#533412_1_En_16_Chapter.xhtml_PB401)–431Trigrams[21](#533412_1_En_2_Chapter.xhtml_PB21), [27](#533412_1_En_2_Chapter.xhtml_PB27), [32](#533412_1_En_2_Chapter.xhtml_PB32), 269Turing, A.[5](#533412_1_En_1_Chapter.xhtml_PB5), [8](#533412_1_En_1_Chapter.xhtml_PB8)Turing Test[5](#533412_1_En_1_Chapter.xhtml_PB5)Two-tower model[202](#533412_1_En_9_Chapter.xhtml_PB202)UUnigram[21](#533412_1_En_2_Chapter.xhtml_PB21), [27](#533412_1_En_2_Chapter.xhtml_PB27), [28](#533412_1_En_2_Chapter.xhtml_PB28), [32](#533412_1_En_2_Chapter.xhtml_PB32)Unsupervised discourse segmentation[154](#533412_1_En_7_Chapter.xhtml_PB154)–[155](#533412_1_En_7_Chapter.xhtml_PB155)Utterance[23](#533412_1_En_2_Chapter.xhtml_PB23)VVagueness[100](#533412_1_En_5_Chapter.xhtml_PB100), [101](#533412_1_En_5_Chapter.xhtml_PB101)Vectorial representation[118](#533412_1_En_6_Chapter.xhtml_PB118)Vector space model[200](#533412_1_En_9_Chapter.xhtml_PB200)–[204](#533412_1_En_9_Chapter.xhtml_PB204)Verb-phrase (VP)[72](#533412_1_En_4_Chapter.xhtml_PB72)–[73](#533412_1_En_4_Chapter.xhtml_PB73)Verbs[43](#533412_1_En_3_Chapter.xhtml_PB43), [44](#533412_1_En_3_Chapter.xhtml_PB44), [47](#533412_1_En_3_Chapter.xhtml_PB47), [53](#533412_1_En_3_Chapter.xhtml_PB53)–[56](#533412_1_En_3_Chapter.xhtml_PB56), [59](#533412_1_En_3_Chapter.xhtml_PB59), [64](#533412_1_En_3_Chapter.xhtml_PB64)Verifiability[100](#533412_1_En_5_Chapter.xhtml_PB100)VP subcategorization[74](#533412_1_En_4_Chapter.xhtml_PB74)–[75](#533412_1_En_4_Chapter.xhtml_PB75)WWake word[403](#533412_1_En_16_Chapter.xhtml_PB403)Wide&Deep model[202](#533412_1_En_9_Chapter.xhtml_PB202), [205](#533412_1_En_9_Chapter.xhtml_PB205)WordCloud[285](#533412_1_En_12_Chapter.xhtml_PB285), 299–301Word form[23](#533412_1_En_2_Chapter.xhtml_PB23)Word frequency[60](#533412_1_En_3_Chapter.xhtml_PB60)WordNet[123](#533412_1_En_6_Chapter.xhtml_PB123), [126](#533412_1_En_6_Chapter.xhtml_PB126)–[130](#533412_1_En_6_Chapter.xhtml_PB130), [145](#533412_1_En_6_Chapter.xhtml_PB145)Word prediction[19](#533412_1_En_2_Chapter.xhtml_PB19), [20](#533412_1_En_2_Chapter.xhtml_PB20)Word sense[118](#533412_1_En_6_Chapter.xhtml_PB118), [123](#533412_1_En_6_Chapter.xhtml_PB123)Word sense disambiguation (WSD)[123](#533412_1_En_6_Chapter.xhtml_PB123)–[126](#533412_1_En_6_Chapter.xhtml_PB126), [145](#533412_1_En_6_Chapter.xhtml_PB145)Word tokenization[244](#533412_1_En_10_Chapter.xhtml_PB244)Word usage frequency259Word2vec[314](#533412_1_En_13_Chapter.xhtml_PB314), [320](#533412_1_En_13_Chapter.xhtml_PB320)Word vectors[137](#533412_1_En_6_Chapter.xhtml_PB137), [313](#533412_1_En_13_Chapter.xhtml_PB313), [314](#533412_1_En_13_Chapter.xhtml_PB314), 317–[320](#533412_1_En_13_Chapter.xhtml_PB320), 326World knowledge[116](#533412_1_En_6_Chapter.xhtml_PB116), [124](#533412_1_En_6_Chapter.xhtml_PB124)XXiao Ice QA System[232](#533412_1_En_9_Chapter.xhtml_PB232)–[234](#533412_1_En_9_Chapter.xhtml_PB234)Xiaowei[402](#533412_1_En_16_Chapter.xhtml_PB402), 431ZZeugma test[120](#533412_1_En_6_Chapter.xhtml_PB120)–[121](#533412_1_En_6_Chapter.xhtml_PB121), [145](#533412_1_En_6_Chapter.xhtml_PB145)Zipf’s law[36](#533412_1_En_2_Chapter.xhtml_PB36)