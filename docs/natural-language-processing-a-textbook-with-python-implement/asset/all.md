![](images/978-981-96-3208-4_CoverFigure.jpg)

Raymond LeeFaculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, ChinaISBN 978-981-96-3207-7e-ISBN 978-981-96-3208-4[https://doi.org/10.1007/978-981-96-3208-4](https://doi.org/10.1007/978-981-96-3208-4)

None

© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2024, 2025This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Singapore Pte Ltd.

The registered company address is: 152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

*This book is dedicated to all readers and students taking my undergraduate and postgraduate courses in natural language processing; your enthusiasm in seeking knowledge motivated me to write this book.*

Preface

## Motivation of This Book

Natural language processing (NLP) and its associated applications have flourished due to advancements in artificial intelligence (AI) over the past few decades. NLP applications include information retrieval (IR) systems, text summarization (TS) systems, question-and-answering (chatbot) systems, as well as recent developments in large language models (LLMs) and generative AI (GenAI). These topics are prevalent in both industry and academia, offering varied routines that significantly enhance a wide range of everyday services.

The objective of this book is to provide readers with foundational NLP concepts and knowledge through 14 h of step-by-step workshops. These workshops will guide participants in practicing various core Python-based NLP tools, including NLTK, spaCy, TensorFlow, Keras, transformer, and BERT technology, to build their own Python-based NLP applications.

## Organization and Structure of This Book

This book is structured into two main parts: Part I—Concepts and Technology, and Part II—Natural Language Processing Workshops with Python Implementation in 14 Hours. In Part I, the first ten chapters lay a solid foundation in natural language processing (NLP) concepts, exploring key topics such as N-gram language models, part-of-speech tagging, syntax analysis, semantic representations, and latest advancements in transfer learning and transformer technology. Each chapter builds on the preceding one, leading to an understanding of major NLP applications and the evolution of large language models and generative AI, while also addressing ethical considerations in AI.

Part II consists of seven practical workshops that provide hands-on experience with Python implementations relevant to the concepts discussed in the first part. Starting with an introduction to the Natural Language Toolkit (NLTK), the workshops guide readers through various NLP tasks such as N-gram modeling, sentiment analysis, and use of transformers like BERT. Each workshop offers step-by-step instructions, empowering readers to apply their knowledge in real-world scenarios, including the creation and deployment of a chatbot system. This structured approach balances foundational theory with practical application, making it suitable for learners eager to advance their skills in NLP.

## Major Enhancement in 2nd Edition

The second edition includes the following major updates:

1.  1.

    An overview of the development of BERT, transformer models, ChatGPT, and large language models (LLMs) from the 2000s to the present, covered in Sect. [1.​5](#533412_2_En_1_Chapter.xhtml_Sec5), “A Brief History of NLP,” in Chap. [1](#533412_2_En_1_Chapter.xhtml)

2.  2.

    A new chapter focusing on the latest advancements in NLP, specifically in LLMs and generative AI (GenAI), included in Chap. [10](#533412_2_En_10_Chapter.xhtml)

3.  3.

    Revised and updated NLP workshops (originally Chaps. 10, 11, 12, 13, 14, 15, and 16, now Chaps. [11](#533412_2_En_11_Chapter.xhtml), [12](#533412_2_En_12_Chapter.xhtml), [13](#533412_2_En_13_Chapter.xhtml), [14](#533412_2_En_14_Chapter.xhtml), [15](#533412_2_En_15_Chapter.xhtml), [16](#533412_2_En_16_Chapter.xhtml), and [17](#533412_2_En_17_Chapter.xhtml)) to align with the latest versions of Python-based NLP packages and tools

## Readers of This Book

This book serves as both an NLP textbook and a practical guide for NLP Python implementation, tailored for:

*   Undergraduates and postgraduates across various disciplines, including AI, computer science, IT, data science, and related fields

*   Lecturers and tutors teaching NLP or AI-related courses

*   NLP and AI scientists, as well as developers, who wish to learn the fundamental concepts of NLP and apply them through Python-based workshops

*   Readers interested in learning NLP concepts and practicing Python-based NLP techniques using tools such as NLTK, spaCy, TensorFlow, Keras, BERT, transformer technology, and latest developments in LLMs and GenAI

## How to Use This Book?

This book can be used as a textbook for undergraduate and postgraduate courses on natural language processing (NLP) and as a reference for general readers who want to learn key NLP technologies and implement NLP applications using contemporary tools such as NLTK, spaCy, TensorFlow, BERT, and transformer technology.

Part I (Chaps. [1](#533412_2_En_1_Chapter.xhtml), [2](#533412_2_En_2_Chapter.xhtml), [3](#533412_2_En_3_Chapter.xhtml), [4](#533412_2_En_4_Chapter.xhtml), [5](#533412_2_En_5_Chapter.xhtml), [6](#533412_2_En_6_Chapter.xhtml), [7](#533412_2_En_7_Chapter.xhtml), [8](#533412_2_En_8_Chapter.xhtml), [9](#533412_2_En_9_Chapter.xhtml), and [10](#533412_2_En_10_Chapter.xhtml)) covers the foundational concepts and key technologies in NLP, including the N-gram language model, part-of-speech tagging, syntax and parsing, meaning representation, semantic analysis, pragmatic analysis, transfer learning, and transformer technology. It also discusses major NLP applications and the latest developments in BERT, ChatGPT, large language models (LLMs), and generative AI (GenAI).

Part II (Chaps. [11](#533412_2_En_11_Chapter.xhtml), [12](#533412_2_En_12_Chapter.xhtml), [13](#533412_2_En_13_Chapter.xhtml), [14](#533412_2_En_14_Chapter.xhtml), [15](#533412_2_En_15_Chapter.xhtml), [16](#533412_2_En_16_Chapter.xhtml), and [17](#533412_2_En_17_Chapter.xhtml)) consists of materials for a 14-h, step-by-step Python-based NLP implementation spread across seven workshops.

For readers and AI scientists, this book serves as a reference for learning NLP and applying Python-based NLP tools and libraries, using the latest development tools and platforms.

For the seven NLP workshops in Part II (Chaps. [11](#533412_2_En_11_Chapter.xhtml), [12](#533412_2_En_12_Chapter.xhtml), [13](#533412_2_En_13_Chapter.xhtml), [14](#533412_2_En_14_Chapter.xhtml), [15](#533412_2_En_15_Chapter.xhtml), [16](#533412_2_En_16_Chapter.xhtml), and [17](#533412_2_En_17_Chapter.xhtml)), readers can download all Jupyter Notebook files and data from my NLP GitHub directory: https://github.com/raymondshtlee/nlp/. For any queries, please feel free to contact me via email at raymondshtlee@uic.edu.cn.

Raymond LeeZhuhai, ChinaAcknowledgments

April 2025

I would like to express my gratitude:

*   To my wife, Iris, for her patience, encouragement, and understanding at times spent on research and writing.

*   To Ms. Celine Cheng, executive editor of Springer Nature, and her professional editorial and book production team for their support, advice, and valuable comments.

*   To Prof. Zhi Chen, President of Beijing Normal-Hong Kong Baptist University (BNBU), for the provision of excellent environment for research, teaching, and writing this book.

*   To Prof. Jianxin Pan, Vice President (Research and Development) of BNBU, for his support for R&D of NLP and related AI projects.

*   To Prof. Terry Huajun Ye, Acting Dean of Faculty of Science and Technology of BNBU, and Prof. Weifeng Su, Head of Department of Computer Science of BNBU, for their continuous support for AI and NLP courses.

*   To research assistant Mr. Zihao Huang for the help of NLP workshop preparation. To research student Ms. Clarissa Shi and student helpers Ms. Siqi Liu, Mr. Yingjie Wang, and Ms. Jie Lie for their help with literature review on major NLP applications and transformer technology and Mr. Zhuohui Chen for help in bug fixing and version update for the workshop programs.

*   To Beijing Normal-Hong Kong Baptist University for the prominent support by the Guangdong Provincial Key Laboratory IRADS (2022B1212010006).

Raymond LeeAbbreviations

AI

Artificial intelligence

ASR

Automatic speech recognition

BERT

Bidirectional encoder representations from transformers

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

DT

Determiner

FOPC

First-order predicate calculus

GenAI

Generative artificial intelligence

GPT

Generative pre-trained transformer

GRU

Gate recurrent unit

HMM

Hidden Markov model

IE

Information extraction

IR

Information retrieval

LLM

Large language model

LSTM

Long short-term memory

MEMM

Maximum entropy Markov model

MeSH

Medical Subject Headings

ML

Machine learning

NER

Named entity recognition

NLP

Natural language processing

NLTK

Natural Language Toolkit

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

Point-wise mutual information

POS

Part of speech

POST

Part-of-speech tagging

PPMI

Positive point-wise mutual information

Q&A

Question and answering

RNN

Recurrent neural network

TBL

Transformation-based learning

VB

Verb

VP

Verb phrase

WSD

Word sense disambiguation

# Part IConcepts and Technology

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_1](https://doi.org/10.1007/978-981-96-3208-4_1)

# 1. Natural Language Processing

Raymond Lee^([1](#533412_2_En_1_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

*Consider this scenario: Late in the evening, Jack starts a mobile app and talks with* *AI Tutor* *Max.*

## 1.1 Introduction

There are many chatbots available today that enable humans to communicate with devices using natural language. Figure [1.1](#533412_2_En_1_Chapter.xhtml_Fig1) illustrates a dialogue between a student, who has returned to the dormitory after a full day of classes, and a mobile application called *AI Tutor 2.0* (Cui et al. [2020](#533412_2_En_1_Chapter.xhtml_CR5)), developed as part of our research on AI Tutor chatbots. The goal is to allow the user (Jack) not only to learn from reading books but also to engage in candid conversations with AI Tutor 2.0 (Max), which provides knowledge-based responses in natural language.![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig1_HTML.png)

A screenshot of a chat between Max and Jack discussing data mining and search engines. The conversation highlights three main topics: the limitation of search engines, the popularity of the Hidden Markov Model (HMM), and the definition of data mining. Max explains that search engines rank results based on similar query keywords, HMM is popular due to its reliability and ease of implementation, and data mining involves discovering patterns in large datasets using machine learning, statistics, and database systems. The chat is displayed on a phone interface with a text input field at the bottom.

Fig. 1.1

A snapshot of the AI Tutor chatbot

This differs from traditional chatbots that respond only to basic commands. Instead, it represents *human-computer interaction*, demonstrating how a student might converse with a tutor about subject knowledge in the physical world. The process is dynamic and involves two main components: (1) *World Knowledge*: This includes simple handshaking dialogues such as greetings and general discussions. Developing this is a complex task, as it requires knowledge and common sense to construct a functional chatbot capable of engaging in everyday dialogues; (2) *Domain Knowledge*: This refers to the technical expertise within a specific subject area. To achieve this, the chatbot must first learn from the author’s book, *AI in Daily Life* (Lee [2020](#533412_2_En_1_Chapter.xhtml_CR16)), which provides foundational knowledge on the subject. This knowledge is then organized into a *knowledge tree* or *ontology graph*. The goal is to create a new type of publication and interactive device, facilitating learning between humans and computers.

*Natural Language Processing (NLP)* intersects with various disciplines, including *linguistics*, *computational linguistics*, *statistical engineering*, *AI and machine learning*, *data mining*, and *voice processing and synthesis*. Over the past few decades, many innovative chatbots developed by NLP and AI scientists have become commercial products. This chapter will introduce the core technology and its components, with more detailed discussions of related technologies in the following chapters.

## 1.2 Human Language and Intelligence

There is an old saying: *Your actions define who you are*. It is because we never know what people think, the only method is to evaluate and judge their actions and behaviors.

NLP core technologies and methodologies arose from the famous *Turing Test* (Eisenstein [2019](#533412_2_En_1_Chapter.xhtml_CR7); Bender [2013](#533412_2_En_1_Chapter.xhtml_CR2); Turing [1936](#533412_2_En_1_Chapter.xhtml_CR31), [1950](#533412_2_En_1_Chapter.xhtml_CR32)) proposed by Sir Alan Turing (1912–1954) the in 1950s, the father of AI. Figure [1.2](#533412_2_En_1_Chapter.xhtml_Fig2) shows a human judge conversing with two individuals in two rooms. One is a human, the other is either a robot, a chatbot, or an NLP application. During a 20-min conversation, the judge can ask human/machine technical/non-technical questions and require a response to every question so that the judge can decide whether the respondent is a human or a machine. NLP in the *Turing Test* is to recognize, understand questions, and respond in human language. It remains a popular topic in AI today because we can’t see and judge people’s thinking to define intelligence. It is the ultimate challenge in AI.![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig2_HTML.png)

A person and a robot sit at separate desks, facing each other with computer screens in between. The person appears confused, indicated by a question mark above their head, while the robot seems thoughtful. Speech bubbles on both sides suggest a conversation. A digital barrier divides them, symbolizing communication between humans and artificial intelligence. The letters "AI" are visible in the background.

Fig. 1.2

Turing test (Tuchong [2020a](#533412_2_En_1_Chapter.xhtml_CR29))

Human language is a significant component of human behavior and civilization. Generally, it can be categorized into (1) written and (2) oral aspects. Written language undertakes to process, store, and pass human/natural language knowledge to the next generations. Oral or spoken language acts as a communication medium among individuals.

NLP has examined the basic effects on philosophy such as meaning and knowledge, psychology in word meanings, linguistics in phrase and sentence formation, and computational linguistics in language models. Hence, NLP is cross-disciplinary integration of disciplines such as philosophy in human language ontology models, psychological behavior between natural and human language, linguistics in mathematical and language models, computational linguistics in agents, and ontology trees technology as shown in Table [1.1](#533412_2_En_1_Chapter.xhtml_Tab1).Table 1.1

Various disciplines related to NLP

| Discipline | Problems to tackle with | Solutions and tools |
| --- | --- | --- |
| Philosophy | What is meaning and knowledge? | Ontology and epistemology |
| How do words and sentences acquire meaning? | Natural language argumentation using intuition |
| How can we relate ideas and concept into words and meanings | Mathematical models such as logic theory and model theory |
| Psychology | How can we identify the structure of sentences? | Psychological experiments to measure the performance |
| How the meaning of words can be identified? | Statistical analysis of observations |
| When does understanding take place? |   |
| Linguistics | How to form phrases and sentences with words? | Mathematical model of language structure |
| How can we represent the meaning of a sentence? | Logical model for the representation of language structure and patterns |
| Computational linguists and NLP | How to model different types of human languages? | Agent ontology and ontological tree modeling |
| How to model knowledge and meaning? | NLP techniques discussed in this chapter |
| How to use human language for human–machine direct communication? |   |

## 1.3 Linguistic Levels of Human Language

*Linguistic levels* (Hausser [2014](#533412_2_En_1_Chapter.xhtml_CR11)) are regarded as functional analyses of human written and spoken languages. There are six levels of linguistics analysis: (1) *phonetics*, (2) *phonology*, (3) *morphology*, (4) *syntax*, (5) *semantics*, and (6) *pragmatics (discourse)* classified in basic sound linguistics. These six levels of linguistics are shown in Fig. [1.3](#533412_2_En_1_Chapter.xhtml_Fig3).![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig3_HTML.png)

A colorful diagram illustrating the six levels of linguistics, arranged in concentric circles. From the center outward, the levels are: Phonetics (speech sounds), Phonology (phonemes), Morphology (words), Syntax (phrases and sentences), Semantics (literal meaning of phrases and sentences), and Pragmatics (meaning in context of discourse). Each level is labeled with its linguistic focus.

Fig. 1.3

Linguistic levels of human languages

The basic linguistic structure of spoken language includes *phonetics* and *phonology*. *Phonetics* refers to the physical aspects of sound, the study of the production and perception of sounds called *phones*. *Phonetics* governs the production of human speech often without preceding knowledge of spoken language, organizes sounds, and studies the *phonemes* of languages that can provide various meanings between words and phrases.

Direct language structure is related to morphological and *syntactic levels*. *Morphology* is the *form* and *word level* determined by grammar and syntax generally. It refers to the smallest form in linguistic analysis, consisting of sounds, to combine words with grammatical or lexical functions.

*Lexicology* is the study of vocabulary from a word form to a derived form. *Syntax* represents the primary level of clauses and sentences to organize the meaning of different words order, that is, addition and subtraction of spoken language, and deals with related sentence patterns and ambiguous analysis.

The advanced structure deals with actual language meaning at *semantic* and *pragmatic levels*. *Semantic level* is the domain of meaning that consists of *morphology* and *syntax* but is regarded as a level that requires one’s own learning to assign correct meaning promptly with vocabulary, terminology form, grammar, sentence, and discourse perspective. *Pragmatics* is the use of language in definitive settings. The meaning of *discourse* does not have to be the same as abstract form in actual use. It is largely based on the concept of speech acts and the contents of statements with intent and effect analysis of language performance.

## 1.4 Human Language Ambiguity

In many language models, cultural differences often produce identical utterances with more than a single meaning in conversation. *Ambiguity* is the capability to understand sentence structures in many ways. There are (1) *lexical*, (2) *syntactic*, (3) *semantic*, and (4) *pragmatics ambiguities* in NLP.

*Lexical ambiguity* arises from words where a word’s meaning depends on contextual utterance. For instance, the word *green* is normally a noun for color. But it can be an adjective or even a verb in different situations.

*Syntactic ambiguity* arises from sentences and is parsed differently, for example, *Jack watched Helen with a telescope*. It can be described as either Jack watched Helen by using a telescope or Jack watched Helen holding a telescope.

*Semantic ambiguity* arises from word meaning and can be misinterpreted, or a sentence has ambiguous words or phrases, for example, *The van hits the boar while it is moving*. It can be described as either *the van hits the boar while the van is moving*, or *the van hits the boar while the boar is moving*. It has more than a simple syntactic meaning and requires to work out the correct interpretation.

*Pragmatic ambiguity* arises from a statement and is not clearly defined when the context of a sentence provides multiple interpretations such as *I like that too*. It can describe what *I like that too*, *others like that too* but the description of *that* is uncertain.

NLP analyzes sentences ambiguity incessantly. If they can be identified earlier, it will be easier to define proper meanings.

## 1.5 A Brief History of NLP

There are several major NLP transformation stages in NLP history (Santilal [2020](#533412_2_En_1_Chapter.xhtml_CR25)).

### 1.5.1 First Stage: Machine Translation (Before the 1960s)

The concept of NLP was introduced in seventeenth century by philosopher and mathematician Gottfried Wilhelm Leibniz (1646–1716) and polymath René Descartes (1596–1650). Their studies of the relationships between *words* and *languages* formed the basis for language translation engine development (Santilal [2020](#533412_2_En_1_Chapter.xhtml_CR25)).

The first patent for an invention related to machine translation was filed by inventor and engineer Georges Artsrouni in 1933, but formal study and research was rendered by Sir Alan Turing from his remarkable article *Computing Machinery and Intelligence* published in 1950 (Turing [1936](#533412_2_En_1_Chapter.xhtml_CR31), [1950](#533412_2_En_1_Chapter.xhtml_CR32)) and his famous *Turing Test* officially used as an evaluation criterion for machine intelligence since NLP research and development were mainly focused on language translation at that time.

The first and second International Conference on Machine Translation held in 1952 and 1956 used basic *rule-based* and *stochastic* techniques. The 1954 Georgetown-IBM experiment engaged in wholly automatic machine translation of more than 60 Russian sentences into English and was over-optimistic that the whole machine translation problem could be solved within a few years. However, a breakthrough in NLP was achieved by Emeritus Professor Noam Chomsky on universal grammar for linguistics in 1957, but the ALPAC report published in 1966 revealed deficient progress for AI and machine translation in the past 10 years signifying the first winter of AI.

### 1.5.2 Second Stage: Early AI on NLP (1960s–1970s)

NLP’s major development was focused on how it can be used in different areas such as knowledge engineering called *agent ontology* (Climiano et al. [2014](#533412_2_En_1_Chapter.xhtml_CR8001)) to shape meaning representations following AI grew popular over time. The BASEBALL system (Green et al. [1961](#533412_2_En_1_Chapter.xhtml_CR10)) was a typical example of a Q&A-based domain expert system of human and computer interaction developed in the 1960s, but inputs were restrictive and language processing techniques remained in basic language processing.

In 1968, Professor Marvin Minsky (1927–2016) developed a more powerful NLP system. This advanced system used an AI-based question-answering inference engine between humans and computers to provide knowledge-based interpretations of questions and answers. Further, Professor William A. Woods proposed an *augmented translation network* *(ATN)* to represent natural language input in 1970\. During this period, many programmers started to transcribe codes in different AI languages to conceptualize natural language ontology knowledge of real-world structural information into human understanding mode status. Yet these expert systems were unable to meet expectations signified the second winter of AI.

### 1.5.3 Third Stage: Grammatical Logic on NLP (1970s–1980s)

NLP research turned to knowledge representation, programming logic, and reasoning in AI. This period was regarded as the grammatical logic phase of NLP in which powerful sentence processing techniques such as SRI’s core language engine and discourse representation theory emerged. These innovations introduced new pragmatic representations and discourse interpretation with practical resources and tools such as parsers and Q&A chatbots. Although R&D was hampered by computational power, the lexicon in 1980s aimed to expand NLP.

### 1.5.4 Fourth Stage: AI and Machine Learning (1980s–2000s)

The revolutionary success of the Hopfield Network in the field of machine learning proposed by Professor Emeritus John Hopfield activated a new era of NLP research using machine learning techniques as an alternative to complex rule-based and stochastic methods in the past decades.

Computational technology upgrades in computational power and memory complemented Chomsky’s theory of linguistics had augmented language processing from machine learning methods of corpus linguistics. This development stage was also known as NLP lexical, and corpus referred to grammar emergence in lexicalization method in the late 1980s, which signified the IBM DeepQA project led by Dr. David Ferrucci for their remarkable question-answering system developed in 2006.

### 1.5.5 Fifth Stage: Rise of BERT, Transformer, ChatGPT, and LLMs (2000s–Present)

NLP has significant advancements over the past two decades fueled by innovations in neural networks, especially deep learning architectures. The timeline of this evolution began in the early 2000s with the rise of *Recurrent Neural Networks (RNNs)*. RNNs were designed to handle sequential data by maintaining a hidden state that could “*remember*” past information. This allowed them to model temporal dependencies in tasks like speech recognition, translation, and text generation (Hochreiter and Schmidhuber [1997](#533412_2_En_1_Chapter.xhtml_CR13)). However, RNNs had limitations in retaining information across long sequences leading to performance degradation (Mikolov et al. [2010](#533412_2_En_1_Chapter.xhtml_CR20)).

To address this, *Long Short-Term Memory (LSTM)* networks were introduced as a specialized type of RNN. LSTMs incorporated a memory mechanism to retain information over longer periods, which significantly improved performance in tasks requiring long-range context such as machine translation and time-series prediction (Hochreiter and Schmidhuber [1997](#533412_2_En_1_Chapter.xhtml_CR13)). They were more effective than basic RNNs regardless of scalability and computational efficiency (LeCun et al. [2015](#533412_2_En_1_Chapter.xhtml_CR15)).

The real breakthrough in NLP came with the introduction of the *Transformer* architecture in 2017 outlined in the landmark paper “*Attention is All You Need*” (Vaswani et al. 2017). Transformers replaced the sequential processing of RNNs and LSTMs with a *self-attention mechanism* to weigh the importance of different words in a sentence relative to each other in a parallel fashion. This design not only improved the speed and accuracy but also paved the way for *Large Language Models (LLMs)* by enabling scalable architectures to handle vast amounts of text (Devlin et al. [2018](#533412_2_En_1_Chapter.xhtml_CR6)).

*BERT (Bidirectional Encoder Representations from Transformers)* developed by Google in 2018 took it further by introducing a *bidirectional* approach to understanding context. BERT read text in both directions simultaneously unlike previous models that processed text in one direction. This innovation allowed the model to achieve state-of-the-art results in tasks like question-answering, sentiment analysis, and natural language understanding (Devlin et al. [2018](#533412_2_En_1_Chapter.xhtml_CR6)).

*Generative Pre-trained Transformers (GPT)* by OpenAI was a major leap in NLP. This technological evolution has demonstrated significant model size scaling development for other robust LLMs. *GPT-1* released in 2018 had 117 million parameters focused on understanding unsupervised learning. *GPT-2* released in 2019 had 1.5 billion parameters that validated the large-scale unsupervised learning capability to generate coherent and contextually relevant text across a wide range of tasks (Radford et al. [2019](#533412_2_En_1_Chapter.xhtml_CR23)). However, it raised concerns about the potential for AI misuse to generate misinformation and deepfake text (Solaiman et al. [2019](#533412_2_En_1_Chapter.xhtml_CR27)).

*GPT-3* released in 2020 had 175 billion parameters and was 100 times more vigorous than *GPT-2* significantly increasing the size of the language model. This extension excelled in few-shot and zero-shot learning to perform tasks with minimal examples that have not been explicitly trained (Brown et al. [2020](#533412_2_En_1_Chapter.xhtml_CR4)). Its sheer size could mimic human-like reasoning and perform complex tasks such as programming, writing essays, and engaging in sophisticated dialogue (Floridi and Chiriatti [2020](#533412_2_En_1_Chapter.xhtml_CR8)).

OpenAI released *ChatGPT* based on *GPT-4* in 2023 was the next *LLM* evolution. While OpenAI did not disclose the precise parameters number, *GPT-4* advanced in coherence, reasoning, and factual accuracy realizing it a versatile tool for conversational AI, content generation, and real-time problem-solving (OpenAI [2023](#533412_2_En_1_Chapter.xhtml_CR21)).

The progression from *GPT-1* to *GPT-4* has demonstrated exponential growth in *parameters and computational power*, bringing AI closer to human-like language understanding and generation. Each *GPT* generation has expanded the boundaries of what AI models could achieve to challenge traditional notions of human intelligence (Marcus and Davis [2020](#533412_2_En_1_Chapter.xhtml_CR19)). LLMs continued to exert AI’s capability limits to perform tasks that were once considered uniquely human but raised important ethical and societal questions about usage and impact on the future (Bender et al. [2021](#533412_2_En_1_Chapter.xhtml_CR3)).

## 1.6 NLP and AI

NLP can be regarded as automatic or semi-automatic processing of human language (Eisenstein [2019](#533412_2_En_1_Chapter.xhtml_CR7)). It requires extensive knowledge of linguistics and logical theory in theoretical mathematics, also known as *computational linguistics*. It is a multidisciplinary study of epistemology, philosophy, psychology, cognitive science, and agent ontology.

NLP is an AI area in which computer machines can analyze and interpret human speech for human-computer interaction (HCI) to generate structural knowledge for information retrieval operations, text and automatic text summarization, sentiment and speech recognition analysis, data mining, deep learning, and machine translation agent ontologies at different levels of Q&A chatbots, as shown in Fig. [1.4](#533412_2_En_1_Chapter.xhtml_Fig4).![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig4_HTML.png)

A digital illustration depicting the concept of Natural Language Processing (NLP). A hand interacts with a central gear labeled "NLP Natural Language Processing," surrounded by interconnected gears displaying icons such as a chatbot, speech bubbles, a QR code, a human head with a brain, and a microchip. The background features abstract data visualizations and a world map, all in a blue color scheme, symbolizing technology and communication.

Fig. 1.4

NLP and AI (Tuchong [2020b](#533412_2_En_1_Chapter.xhtml_CR30))

## 1.7 Main Components of NLP

NLP consists of (1) *Natural Language Understanding* *(NLU)*, (2) *Knowledge Acquisition and Inferencing* *(KAI)*, (3) *Natural Language Generation* *(NLG)* components as shown in Fig. [1.5](#533412_2_En_1_Chapter.xhtml_Fig5).![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig5_HTML.png)

Diagram illustrating components of Natural Language Processing (NLP). Three blue rectangles with arrows pointing to a central circle labeled "NLP." The rectangles are labeled "Natural Language Understanding (NLU)," "Knowledge Acquisition & Inferencing (KAI)," and "Natural Language Generation (NLG)."

Fig. 1.5

NLP main components

NLU is a technique and method devised to understand the meanings of human-spoken languages by syntax, semantic, and pragmatic analyses.

KAI is a system to generate proper responses after spoken languages are fully recognized by NLU. It is an unresolved knowledge acquisition and inferencing problem in machine learning and AI by the conventional rule-based system due to the intricacies of natural language and conversation, that is, an *if-then-else* type of query-response used in expert systems. Most KAI systems strive to regulate knowledge domain at a specific industry for resolution, that is, customer service knowledge for insurance, medical, etc. Further, agent ontology has achieved a favorable outcome.

NLG includes *answer*, *response*, and *feedback* generation in human-machine dialogue. It is a multi-facet machine translation process that converts responses into text and sentences to perform text-to-speech synthesis from the target language and produce near-human speech responses.

## 1.8 Natural Language Understanding (NLU)

*Natural Language Understanding* *(NLU)* is a process of recognizing and understanding spoken language in four stages (Allen [1994](#533412_2_En_1_Chapter.xhtml_CR1)): (1) *speech recognition*, (2) *syntactic (syntax) analysis*, (3) *semantic analysis*, and (4) *pragmatic analysis* as shown in Fig. [1.6](#533412_2_En_1_Chapter.xhtml_Fig6).![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig6_HTML.png)

Flowchart illustrating the process of converting spoken language into a target meaning representation. It begins with "Spoken Language" depicted by a speaking silhouette, leading to "Speech Recognition." This is followed by "Syntax Analysis," which is informed by "Lexicon" and "Grammar." Next is "Semantic Analysis," influenced by "Semantic Rules," and then "Pragmatic Analysis," which incorporates "Contextual Information." The process concludes with "Target Meaning Representation."

Fig. 1.6

NLU systematic diagram

### 1.8.1 Speech Recognition

*Speech recognition* (Li et al. [2015](#533412_2_En_1_Chapter.xhtml_CR17)) is the first stage in NLU that performs p*honetic*, *phonological*, and *morphological* processing to analyze spoken language. The task involves breaking down the stems of spoken words called *utterances*, into distinct *tokens* representing paragraphs, sentences, and words in different parts. Current speech recognition models apply *spectrogram analysis* to extract distinct frequencies, for example, the word *uncanny* can be split into two-word tokens *un* and *canny*. Different languages have different spectrogram analyses.

### 1.8.2 Syntax Analysis

*Syntax analysis* (Sportier et al. [2013](#533412_2_En_1_Chapter.xhtml_CR28)) is the second stage of NLU direct response *speech recognition* to analyze the structural meaning of spoken sentences. This task has two purposes: (1) check syntax correctness of the sentence/utterance and (2) break down spoken sentences into syntactic structures to reflect syntactic relationship between words. For instance, the utterance *oranges to the boys* will be rejected by syntax parser because of syntactic errors.

### 1.8.3 Semantic Analysis

*Semantic analysis* (Goddard [1998](#533412_2_En_1_Chapter.xhtml_CR9)) is the third stage in NLU and corresponds to *syntax analysis*. This task is to extract the precise *meaning* of a sentence/utterance, or dictionary meanings defined by the text and reject meaningless, for example, semantic analyzer rejects word phrase like *hot snowflakes* despite correct syntactic words meaning but incorrect semantic meaning.

### 1.8.4 Pragmatic Analysis

*Pragmatic analysis* (Ibileye [2018](#533412_2_En_1_Chapter.xhtml_CR14)) is the fourth stage in NLU and stringent spoken language analysis involving high level or expert knowledge with common sense, for example, *will you crack open* the *door? I’m getting hot*. This sentence/utterance requires extra knowledge in the second clause to understand *crack* is to break in semantic meaning, but it should be interpreted as to open in pragmatic meaning.

## 1.9 Potential Applications of NLP

After years of R&D from machine translation and rule-based systems to data mining and deep networks, NLP technology has a wide range of applications in everyday activities such as *machine translation*, *information retrieval*, *sentiment analysis*, *information extraction*, and *question-answering* *chatbots* as in Fig. [1.7](#533412_2_En_1_Chapter.xhtml_Fig7).![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig7_HTML.png)

Illustration depicting five key areas of Natural Language Processing (NLP) in colorful speech bubbles. The areas include: Information Retrieval with a document search icon, Sentiment Analysis with thumbs up and down icons, Information Extraction with a network diagram, Machine Translation with language symbols, and Question Answering with a question mark and text. The central text reads "Natural Language Processing."

Fig. 1.7

Potential NLP applications

### 1.9.1 Machine Translation (MT)

*Machine translation* (Koehn, 2009; Scott [2018](#533412_2_En_1_Chapter.xhtml_CR26)) is the earliest application in NLP since 1950s. Although it is not difficult to translate one language to another yet there are dilemmas for (1) *naturalness* (or fluency) means different languages have different styles and usages and (2) *adequacy* (or accuracy) means different languages may present independent ideas in different languages. Experienced human translators address this trade-off in creative ways such as statistical methods, or *case-by-case rule-based systems* in the past but since there have been many ambiguous scenarios in language translation, the goal of machine translation R&D nowadays strive for several AI techniques applications for recurrent networks, or deep networks backbox systems to enhance machine learning capabilities.

### 1.9.2 Information Extraction (IE)

*Information extraction* (Hemdev [2011](#533412_2_En_1_Chapter.xhtml_CR12)) is an application task to extract key language information from texts or utterances automatically. It can be structural, semi-structural machine-readable documents or from users’ languages of NLP in most cases. The recent activities in complex formats such as audio, video, and even interactive dialogue can be extracted from multiple media. Hence, many commercial IE programs become domain-specific such as medical science, law or AI Tutor-specified AI knowledge in our case. By doing so, it is easier to set up an ontology graph and ontology knowledge base to contain all the retrieved information that can be referenced to these domain knowledge graphs to extract useful knowledge.

### 1.9.3 Information Retrieval (IR)

*Information retrieval* (Peters et al. [2012](#533412_2_En_1_Chapter.xhtml_CR22)) is an application for organizing, retrieving, storing, and evaluating information from documents, source repositories, especially textual information, and multimedia such as video and audio knowledge bases. It helps users to locate relevant documents without answering any questions explicitly. The user must request the IR system to retrieve the relevant output and respond in document form.

### 1.9.4 Sentiment Analysis

*Sentiment analysis* (Liu [2012](#533412_2_En_1_Chapter.xhtml_CR18)) is a kind of data mining system in NLP to analyze user sentiment toward products, people, and ideas from social media, forums, and online platforms. It is an important application for data extraction from messages, comments, and conversations published on these platforms and assigns a labeled sentiment classification as in Fig. [1.8](#533412_2_En_1_Chapter.xhtml_Fig8) to interpret natural language and utterances. *Deep networks* are ways to analyze large amounts of data. In Part 2, the NLP Implementation Workshop will explore how to implement sentiment analysis in detail using *Python spaCy* and *Transformer Technology*.![](images/533412_2_En_1_Chapter/533412_2_En_1_Fig8_HTML.png)

Illustration showing six emotions represented by facial expressions and colored arrows pointing to labeled text: disgust (green), sadness (blue), anger (red), joy (yellow), surprise (green), and fear (gray). Background features speech bubbles with abstract text, symbolizing communication or social media interactions.

Fig. 1.8

NLP on *sentiment analysis*

### 1.9.5 Question-Answering (Q&A) Chatbots

*Q&A systems* is the objective in NLP (Raj [2018](#533412_2_En_1_Chapter.xhtml_CR24)). A process flow is necessary to implement a Q&A chatbot. It includes voice recognition to convert into a list of tokens in sentences/utterances, syntactic grammatical analysis, semantic meaning analysis of whole sentences, and pragmatic analysis for embedded or complex meanings. When an enquirer’s utterance meaning is generated, it is necessary to search from knowledgebase for the most appropriate answer or response through inferencing either by a *rule-based system*, *statistical system,* or *deep network*, for example, *Google BERT system*. Once a response is available, reverse engineering is required to generate a natural voice from a verbal language called voice synthesis. Hence, the Q&A system in NLP is an important technology that can be applied to daily activities such as human-computer interaction in auto-driving, customer services support, and language skills improvement.

The final workshop will discuss how to integrate various Python NLP implementation tools including *NLTK, spaCy, TensorFlow Keras,* and *Transformer Technology* to implement a Q&A movies chatbot system.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_2](https://doi.org/10.1007/978-981-96-3208-4_2)

# 2. N-Gram Language Model

Raymond Lee^([1](#533412_2_En_2_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 2.1 Introduction

NLP entities like *word-to-word tokenization* using NTLK and spaCy technologies in Workshop 1 (Chap. [11](#533412_2_En_11_Chapter.xhtml)) analyzed words in insolation, but the relationship between words is important in NLP. This chapter will focus on *word sequences*, their modeling, and analyses.

In many NLP applications, there are noises and disruptions affecting incorrect word pronunciation regularly in applications like speech recognition, text classification, text generation, machine translation, Q&A chatbots, Q&A conversation machines, or agents being used in auto-driving.

Humans experience mental confusion about spelling errors as in Fig. [2.1](#533412_2_En_2_Chapter.xhtml_Fig1) often caused by pronunciations, typing speeds, and keystroke’s location. These errors can be corrected by looking up a dictionary, a spell checker, and grammar usage.![](images/533412_2_En_2_Chapter/533412_2_En_2_Fig1_HTML.png)

The image lists common spelling errors with corrections. The title is "Common Spelling Errors." It provides five examples: "calendar" instead of "calender," "definitely" instead of "definately," "tomorrow" instead of "tommorrow," "noticeable" instead of "noticable," and "convenient" instead of "convienient." Correct spellings are in blue, and incorrect ones are in red.

Fig. 2.1

Common spelling errors

*Word prediction* in a word sequence can provide automatic spell-check corrections, and its corresponding concept terminology can model words relationships, estimate occurrence frequency to generate new texts with classification, and apply in machine translation to correct errors.

*Probability* or *word counting* method can work on a large databank called a *corpus* (Pustejovsky and Stubbs [2012](#533412_2_En_2_Chapter.xhtml_CR14)), which can be the collection of text documents, literatures, public speeches, conversations, and other online comments or opinions.

Figure [2.2](#533412_2_En_2_Chapter.xhtml_Fig2) shows the text with spelling and grammatical errors highlighted in yellow and blue. This method can calculate the probability of word occurrence and provide alternatives with higher frequency probability, but it cannot always provide accurate options.![](images/533412_2_En_2_Chapter/533412_2_En_2_Fig2_HTML.png)

An illustration titled "Grammar Check" features an open book with a magnifying glass. Below, a paragraph describes a grammar tool, highlighting various spelling and grammatical errors in different colors. Errors include "use" instead of "used," "gramar" instead of "grammar," "english" instead of "English," and "their" instead of "there." The text emphasizes the tool's ability to identify and correct such mistakes, enhancing writing skills.

Fig. 2.2

Spelling and grammar checking tools

Figure [2.3](#533412_2_En_2_Chapter.xhtml_Fig3) illustrates a simple scenario of *next-**word prediction* in sample utterances *I like photography*, *I like science,* and *I love mathematics*. The probability of *I like* is *0.67 (2/3)* compared with *I love* is *0.33 (1/3)*, the probability of *like photography* and *like science* are similar at *0.5 (1/2)*. Assigning probability to scenarios, *I like photography* and *I like science* are both *0.67 × 0.5 = 0.335*, and *I love mathematics* is *0.33 × 1 = 0.33*.![](images/533412_2_En_2_Chapter/533412_2_En_2_Fig3_HTML.png)

A diagram with circles connected by arrows. The circle labeled "I" branches into "like" and "love." "Like" connects to "Photography" and "Science," each with a probability of 1/2\. "Love" connects to "Mathematics" with a probability of 1/1\. The connection from "I" to "like" is 2/3, and from "I" to "love" is 1/3.

Fig. 2.3

Next word prediction in simple utterances

When applying probability to language models, it must always note (1) domain-specific verity of keywords togetherness and terminology knowledge varies according to domains, for example, medical science, AI, etc., (2) syntactic knowledge attributes to syntax and lexical knowledge, (3) common sense or world knowledge attributes to the collection of habitual behaviors from past experiences, and (4) languages usage significance in high-level NLP.

When applying probability to word prediction in an utterance, there are words often proposed by *rank* and *frequency* to provide a sequential optimum estimation.

For example:

*   [2.1] I notice three children standing on the??? (ground, bench …).

*   [2.2] I just bought some oranges from the??? (supermarket, shop …)

*   [2.3] She stopped the car and then opened the??? (door, window …)

The structure of [2.3] is perplexed because the word counting method with a sizeable knowledge domain is adequate but *common sense*, *world knowledge* or specific *domain knowledge* are among the sources. It involves scenario syntactic knowledge that attributes to do something with the superior level at the scene such as descriptive knowledge to help the guesswork. Although it is plain and mundane to study preceding and word tracking, it is one the most useful techniques for word prediction. Let’s begin with some simple word-counting methods in NLP, the *N-gram* *language model*.

## 2.2 N-Gram Language Model

It was learned that the motivations for word prediction can apply to voice recognition, text generation, and Q&A chatbot. The *N-gram* *language model*, also called *N-gram model* or *N-gram* (Sidorov [2019](#533412_2_En_2_Chapter.xhtml_CR18); Liu et al. [2020](#533412_2_En_2_Chapter.xhtml_CR13)), is a fundamental method to formalize word prediction using probability calculation. An *N*-gram is a statistical model consisting of a word sequence in N number, commonly used N-grams include:

*   *Unigram* refers to a single word, that is, *N* = 1\. It is seldomly used in practice because it contains only one word in N-gram. However, it is important to serve as the base for higher-order N-gram probability normalization.

*   *Bigram* refers to a collection of two words, that is, *N* = 2\. For example: *I have, I do, he thinks, she knows, etc*. It is used in many applications because its occurrence frequency is high and easy to count.

*   *Trigram* refers to a collection of three words, that is, *N* = 3\. For example: *I noticed that, noticed three children, children standing on, standing on the*. It is useful because it contains more meaning and is not lengthy. Given a count knowledge of the first three words can easily guess the next word in a sequence. However, its occurrence frequency is low in a moderate corpus.

*   *Quadrigram* refers to a collection of four words, that is, *N* = 4\. For example: *I noticed that three, noticed that three children, three children standing on*. It is useful with literature or large corpus like Brown Corpus because of their extensive words’ combinations.

A sizeable N-gram can present more central knowledge but can pose a problem. If it is too large, it means that the probability and occurrence of a word sequence are infrequent and even 0 in terms of probability counts.

Corpus volume and other factors also affect performance. N-gram model training is based on an extensive *knowledgebase (KB)* or *databank* from specific domains such as public speeches, literature, and topic articles like news, finance, medical, science, or chat messages from social media platforms. Hence, a moderate N-gram is the balance by *frequency* and *proportions*.

The knowledge of counts acquired by a N-gram can assess to conditional probability of candidate words as the next word in a sequence, e.g., *It is not difficult. It is* a bigram which means to count the occurrence of *is* given that *it* has already been mentioned from a large corpus, or the conditional probability of *it is* given that *it* has already been mentioned or can be applied one by one to calculate the conditional probability of an entire words sequence. It is like words and sentences formation of day-to-day conversations which is a psychological interpretation in logical thinking. N-gram progresses in this orderly fashion.

It serves to rank the likelihood of a sequence consisting of various alternative hypotheses in a sentence/utterance for an application like automatic speech recognition (ASR), for example, *[2.4] The cinema staff told me that popcorn/amelcorn sales have doubled.* It is understood that it refers to *popcorn* and not *amelcorn* because the concept of *popcorn* is always attributed to conversations about cinema. Since the occurrence of *popcorn* in a sentence/utterance has a higher rank than *amelcorn*, it is natural to select *popcorn* as the best answer.

Another purpose is to assess the likelihood of a sentence/utterance for text generation or machine translation, for example, *[2.5] The doctor recommended a* *cat scan* *to the patient*. It may be difficult to understand what a *cat scan* is or how can a scan be related to a *cat* without any domain knowledge. Since the word “*doctor*” is attributed to the medical field, it is natural that by searching articles, literature, and websites about medical knowledge, we will learn that *cat scan* refers to a computer axial tomography scanner as shown in Fig. [2.4](#533412_2_En_2_Chapter.xhtml_Fig4), not a *cat*. This type of word prediction is usually domain-specific and works together with previous words as a guide to choosing an appropriate expression.![](images/533412_2_En_2_Chapter/533412_2_En_2_Fig4_HTML.jpg)

A medical technician prepares a patient for a CT scan. The patient is lying on a table, wearing a blue gown and a hair cover, while the technician adjusts a sheet. The CT scanner is a large, white machine with a circular opening.

Fig. 2.4

Computerized axial tomography scanner (aka. *CAT scan*) (Tuchong [2022](#533412_2_En_2_Chapter.xhtml_CR20))

### 2.2.1 Basic NLP Terminology

Here is a list of common terminologies in NLP (Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12); Eisenstein [2019](#533412_2_En_2_Chapter.xhtml_CR7)):

*   *Sentence* is a unit of written language. It is a basic entity in a conversation or utterance.

*   *Utterance* is a unit of spoken language. Different from the concept of *sentence*, *utterance* is usually domain and culture specific, which means it varies according to countries and even within country.

*   *Word Form* is an inflected form that occurs in a corpus. It is another basic entity in a corpus.

*   *Types/Word Types* are distinct words in a corpus.

*   *Tokens* are generic entities or objects of a passage. It is different from word form as tokens can be meaningful words or symbols, punctuations, or simple and distinct character(s).

*   *Stem* is a root form of words. *Stemming* is the process of reducing inflected, or derived words from their word stem.

*   *Lemma* is an abstract form shared by word forms in the same stem, part of speech, and word sense. *Lemmatization* is the process of grouping together the inflected forms of a word so that they can be analyzed as a single item, which can be identified by the word’s lemma or dictionary form.

An example to demonstrate meaning representations between *lemma* and *stem* is shown in Table [2.1](#533412_2_En_2_Chapter.xhtml_Tab1). *Lemmatization* is the abstract form to generate a concept. It indicated that *stem* or *root word* can be a meaningful word, or meaningless, or a symbol such as *inform* or *comput* to formulate meaningful words such as *information*, *informative*, *computer,* or *computers*.Table 2.1

Stemming vs. lemmatization

| Word | Stemming | Lemmatization |
| --- | --- | --- |
| information | inform | information |
| informative | inform | information |
| computers | comput | computer |
| feet | feet | foot |

There are several corpora frequently used in NLP applications.

Google ([2022](#533412_2_En_2_Chapter.xhtml_CR10)) is one of the largest corpora as it contains words and texts from its search engine and the internet. It has over trillion English tokens with over million meaningful wordform types sufficient to generate sentences/utterances for daily use.

*Brown Corpus* is an important and well-known corpus because it is the first well-organized corpus in human history founded by Brown University in 1961 with continuous updates. At present, it has over 583 million tokens, 293,181 wordform types and words in foreign languages. It is one of the most comprehensive corpora for daily use, and a KB used in many N-grams-related NLP models and applications.

The *Wall Street Journal* is one of the earliest domain-specific corpora to discover knowledge from financial news, the *Associated Press* focuses on news and international events, *Hansard* is a famous *corpus of British parliamentary speeches*; *Boston University Broadcast News Corpus*; *NLTK Corpus*, etc. (Bird et al. [2009](#533412_2_En_2_Chapter.xhtml_CR2); Eisenstein [2019](#533412_2_En_2_Chapter.xhtml_CR7); Pustejovsky and Stubbs [2012](#533412_2_En_2_Chapter.xhtml_CR14)).

A *language model* is a traditional word counting model to count and calculate conditional probability to predict the probability based on a word sequence, e.g., applying utterance *it is difficult to… that* with a sizeable corpus like *Brown Corpus.* This traditional word counting method may suggest either *say/tell/guess* based on occurrence frequency for predictions and forecasts at advanced computer systems and research in specialized deep networks and AI models. Although there has been a technology shift, a statistical model is always the fundamental model in many cases (Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12); Eisenstein [2019](#533412_2_En_2_Chapter.xhtml_CR7)).

### 2.2.2 Language Modeling and Chain Rule

Conditional probability calculation is to study the definition of conditional probabilities and look for counts, given by:![$$ P\left(A|B\right)=\frac{P\left(A\cap B\right)}{P(B)} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ1.png)(2.1)For example, to evaluate conditional probability: *The garden is so beautiful that* given by the word sequence “*The garden is so beautiful*” will be:![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{that}|\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\right)&amp; =\frac{P\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\ \mathrm{that}\right)}{P\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\right)}\\ {}&amp; =\frac{\mathrm{Count}\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\ \mathrm{that}\right)}{\mathrm{Count}\left(\mathrm{The}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\right)}\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ2.png)(2.2)

Although the calculation is straightforward but if the corpus or text collection is moderate, this conditional probability (counts) will probably be zero.

The *Chain Rule* of probability can be used as an independent hypothesis to correct this problem.

By rewriting the conditional probability equation ([2.1](#533412_2_En_2_Chapter.xhtml_Equ1)), it will be:![$$ P\left(A\cap B\right)=P\left(A|B\right)P(B) $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ3.png)(2.3)For a sequence of events, *A*, *B*, *C*, and *D*, the Chain Rule formulation will become:![$$ P\left(A,B,C,D\right)=P(A)P\left(B|A\right)P\left(C|A,B\right)P\left(D|,A|,B|,C\right) $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ4.png)(2.4)In general:![$$ P\left({x}_1,{x}_2,{x}_3,\dots {x}_n\right)=P\left({x}_1\right)P\left({x}_2|{x}_1\right)P\left({x}_3|{x}_1,{x}_2\right)\dots P\left({x}_n|{x}_1\dots {x}_{n-1}\right) $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ5.png)(2.5)If the sequence of words from position 1 to *n* is defined as ![$$ {w}_1^n $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_IEq1.png), then the *Chain Rule* applied to word sequences becomes:![$$ {\displaystyle \begin{array}{ll}P\left({w}_1^n\right)&amp; =P\left({w}_1\right)P\left({w}_2|{w}_1\right)P\left({w}_3|{w}_1^2\right)\dots P\left({w}_n|{w}_1^{n-1}\right)\\ {}&amp; =\prod \limits_{k=1}^nP\left({w}_k|{w}_1^{k-1}\right)\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ6.png)(2.6)So, the conditional probability for the previous example will be:![$$ {\displaystyle \begin{array}{l}P\left(\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\ \mathrm{that}\right)=P\left(\mathrm{the}\right)\ast P\left(\mathrm{garden}|\mathrm{the}\right)\\ {}\kern0.75em \ast P\left(\mathrm{is}|\mathrm{the}\ \mathrm{garden}\right)\ast P\left(\mathrm{so}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\right)\ast P\left(\mathrm{beautiful}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\right)\\ {}\kern0.75em \ast P\left(\mathrm{that}|\mathrm{the}\ \mathrm{garden}\ \mathrm{is}\ \mathrm{so}\ \mathrm{beautiful}\right)\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ7.png)(2.7)

Note: Normally, <s> and </s> are used to denote the start and end of a sentence/utterance for better formulation.

This approach seems fair and easy to understand, but there are two major problems. First, it is unlikely to collect correct prefix statistics, which means that the starting point of the sentence is unknown. Second, the calculation of word order probabilities is mundane. If the sentence is long, the conditional probability at the end of this equation is complicated to calculate.

Let’s explore how the genius *Markov Chain* is applied to solve this problem.

## 2.3 Markov Chain in N-Gram Model

Prof. Andrey Andrevevich Markov (1856–1922) was a renowned Russian mathematician and academician who made a significant contribution to science by studying the theory of probability, his primary contribution called *Markov chains* or *Markov process* had applied to biology, chemistry, computer science, and statistics (Ching et al. [2013](#533412_2_En_2_Chapter.xhtml_CR4)). *Markov chains theory* can be applied to speech recognitions, N-gram language model, internet ranking, information, and queueing theories (Eisenstein [2019](#533412_2_En_2_Chapter.xhtml_CR7)). There is a single-dimension domain *Markov chain* modeling called *Hidden* *Markov Chain* in handwritten characters and human voice recognitions. This model has an important concept called *Markov Assumption* which assumes the entire prefix history is not necessary, in other words, an event doesn’t depend on its whole history; it is only a fixed length nearby history is the essence of *Markov chain theory*.

*A Markov chain* is a stochastic process that describes a sequence of possible events where the probability of each event depends only on the state reached by the previous event. There are many kinds of *Markov chain* conventions. An important convention called *descriptive Markov chain* is shown in Fig. [2.5](#533412_2_En_2_Chapter.xhtml_Fig5). It revealed that an event of Markov chain can be a list of relationships of every single event. Another concept is that the previous state is important but not all previous sequences. Hence, this model can apply in thermodynamics, statistical mechanics, physics, chemistry, economy, finance, information theory and NLP. A complete *Markov Chain* *event* is like a conversation in a sentence/utterance, each word is equivalent to an object in *Markov chain*. Although the whole chain of conditional probability can be calculated, the last event is the most important one.![](images/533412_2_En_2_Chapter/533412_2_En_2_Fig5_HTML.png)

A graphical representation of a Markov chain with four states. The chain starts with a red circle, followed by three blue circles labeled x1, x2, and x3, each with arrows looping back to themselves and pointing to the next state. The sequence ends with a green circle. Below the diagram, the probability equation is shown: p(x1, x2, x3, ..., xn) = p(x1)p(x2|x1)p(x3|x2)...p(xn|xn-1).

Fig. 2.5

Markov chain model

By applying the *Markov chain model*, the conditional probability for N-gram probability of a word sequence ![$$ {w}_1^n $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_IEq1.png) will be approximated by (assuming a prefix of N words):![$$ P\left({w}_n|{w}_1^{n-1}\right)\approx P\left({w}_n|{w}_{n-N+1}^{n-1}\right) $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ8.png)(2.8)In general:![$$ P\left({w}_1^n\right)\approx \prod \limits_{k=1}^nP\left({w}_k|{w}_{k-1}\right) $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ9.png)(2.9)

In other words, the original complex conditional probability of a word sequence stated in ([2.6](#533412_2_En_2_Chapter.xhtml_Equ6)) can be easily evaluated by a sequence of bigram probability calculations.

Let’s look at an N-gram example *The big white cat.* Unigram probability is *P(cat)*. Bigram probability is the *P(cat | white)*. Trigram probability is *P(cat | big white) = P(white | big)*P(cat | white)* and quadrigram probability is *P(cat | the big white) = P(big | the)*P(white | big)*P(cat | white)*. All can be easily evaluated by a simple sequence of bigram probability multiplications applying ([2.9](#533412_2_En_2_Chapter.xhtml_Equ9)).

However, it is cautious to note that the probability of a word formulation given fixed prefixes may not always be appropriate in many cases. They may be verifiable events in real-time speeches as words uttered are often correlated to the previous but in cases with pragmatic or embedded meanings at both right and left contexts, there is no priori reason adhered to left contexts.

## 2.4 Example: The Adventures of Sherlock Holmes

N-gram probability calculation usually come from a training *corpus* or *knowledgebase (KB)* in two extremes. One is an overly narrow corpus, and the other one is an overly general corpus. An overly narrow corpus is a restricted, specific corpus, can be domain specific on a particular knowledge with significant counts to be found during conditional probability counting. An overly general corpus cannot reflect a specific domain but counting can always be found. Hence, a balance between the two dimensions is required. Another consideration is a separate text corpus applied to evaluate standard metrics called *held out* test set, or *development* test set. Further, cross-validations and results tested for statistical significance are also required.

Let’s begin with a corpus came frthe om *Project Gutenberg* website (Gutenberg [2022](#533412_2_En_2_Chapter.xhtml_CR11)) on *The Adventures of* *Sherlock Holmes* (Doyle [2019](#533412_2_En_2_Chapter.xhtml_CR5)), a famous literature by writer and physician Sir Arthur Conan Doyle (1859–1930). Gutenberg is a website consisting of primarily copyright clearance, free access, and download western cultural tradition literature available to the public. This literature has 12 outstanding detective stories of *Sherlock Holmes* ranging from *A Scandal in Bohemia* to *The Adventure of the Copper Beeches* with other statistics below. It is a domain-specific corpus with comprehensive detective knowledge to form a meaningful knowledge base to perform N-gram modeling in NLP.

| No. of pages | : | 424 |
| No. of characters (exclude spaces) | : | 470,119 |
| No. of words | : | 110,087 |
| No. of tokens | : | 113,749 |
| No. of sentences | : | 6830 |
| No. of word types (V) | : | 9886 |

N-gram modeling in this example is to analyze an influential quote of Sherlock Holmes: *I have no doubt that I* *…*. This quote does not occur often in other literature but because it is a detective story, the character has a unique aptitude for deducing hypotheses and notions to solve cases. Applying the *Markov chain model* can avoid mundane conditional probability, the N-gram probability is given by:![$$ {\displaystyle \begin{array}{l}P\left(\mathrm{I}\ \mathrm{have}\ \mathrm{no}\ \mathrm{doubt}\ \mathrm{that}\ \mathrm{I}\right)=P\left(I|\left\langle s\right\rangle \right)\ast P\left(\mathrm{have}\ |\ \mathrm{I}\right)\ast P\left(\mathrm{no}\ |\ \mathrm{have}\right)\\ {}\kern0.75em \ast P\left(\mathrm{doubt}\ |\ \mathrm{no}\right)\ast P\left(\mathrm{that}\ |\ \mathrm{doubt}\right)\ast P\left(\mathrm{I}\ |\ \mathrm{that}\right)\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ10.png)(2.10)Unigram checking on word counting for *I have no doubt* is necessary as a basis to calculate the conditional probability for all bigrams as shown in Table [2.2](#533412_2_En_2_Chapter.xhtml_Tab2). So, given the unigram count of *I* is 2755, the bigram probability of *I have* applying Markov chain method will be 288/2755, which is 0.105 as shown in Table [2.3](#533412_2_En_2_Chapter.xhtml_Tab3). It is a list of all related bigram counts and probabilities for a given bigram such as *I have, I had, I am, I was, I knew, I hear, I don’t* up to *I should* which are common words found in many literatures. The probability also showed *I have* is the most frequent with 0.105 which means that *I have no doubt that* is quoted by the character regularly. The occurrence of *I think* is high and general phrases such as *I have*, *I had*.Table 2.2

Unigram counts for words *“I have no doubt that*” from *The Adventures of* *Sherlock Holmes*

| I | have | no | doubt | that |
| 2755 | 867 | 276 | 84 | 1767 |

Table 2.3

Bigram grammar fragment from *The Adventures of* *Sherlock Holmes*

| Bigram with “I” (by counts) | Bigram with “I” (by probability) |
| --- | --- |
| I have | 288 | I observe | 8 | I have | 0.105 | I observe | 0.003 |
| I had | 161 | I deduce | 3 | I had | 0.058 | I deduce | 0.001 |
| I am | 159 | I can | 37 | I am | 0.058 | I can | 0.013 |
| I was | 147 | I can’t | 6 | I was | 0.053 | I can’t | 0.002 |
| I knew | 34 | I may | 23 | I knew | 0.012 | I may | 0.008 |
| I hear | 33 | I must | 32 | I hear | 0.012 | I must | 0.012 |
| I don’t | 14 | I could | 77 | I don’t | 0.005 | I could | 0.028 |
| I saw | 42 | I passed | 8 | I saw | 0.015 | I passed | 0.003 |
| I think | 72 | I take | 4 | I think | 0.026 | I take | 0.001 |
| I should | 90 | I see | 32 | I should | 0.033 | I merely | 0.012 |

A bigram grammar fragment related to *I have no doubt that …* is shown in Table [2.4](#533412_2_En_2_Chapter.xhtml_Tab4) for the counting and probability occurrence frequency beginning with *<s>I, <s>I’d, <s>The, <s>It, I have, I had, I can, have no, have to, have been* to compare with several versions or combinations related to, *I have no doubt that* means to compare occurrence frequency of *I have* with *I had* or *I can,* which is similar to compare the occurrence of *no doubt, no sign* and *no harm* or *that I, that he, that she, that it*. It is noted that the occurrence of *I have no doubt that* is high and distinct in this literature.Table 2.4

Bigram grammar fragment related to utterance “*I have no doubt that I*” from *The Adventures of* *Sherlock Holmes*

| Bigram related to “I have no doubt that I” (by counts) | Bigram related to “I have no doubt that I” (by probability) |
| --- | --- |
| <s>I | 883 | no doubt | 46 | <s>I | 0.138 | no doubt | 0.167 |
| <s>I’d | 4 | no sign | 9 | <s>I’d | 0.001 | no sign | 0.033 |
| <s>The | 164 | no harm | 4 | <s>The | 0.026 | no harm | 0.014 |
| <s>It | 229 | doubt that | 17 | <s>It | 0.036 | doubt that | 0.202 |
| I have | 288 | doubt as | 3 | I have | 0.105 | doubt as | 0.036 |
| I had | 161 | doubt upon | 2 | I had | 0.058 | doubt upon | 0.024 |
| I can | 37 | that I | 228 | I can | 0.013 | that I | 0.129 |
| have no | 35 | that he | 139 | have no | 0.040 | that he | 0.079 |
| have to | 12 | that she | 61 | have to | 0.014 | that she | 0.035 |
| have been | 122 | that it | 109 | have been | 0.141 | that it | 0.062 |

Counting all conditional bigram probabilities based on unigram count in Table [2.2](#533412_2_En_2_Chapter.xhtml_Tab2) showed *I have no doubt that* for *I* is at 0.138 which is very high, but it is interesting to note that *no doubt* is even higher at 0.167 but again since it is a detective story with a restricted domain, *doubt that* is very high at 0.202 because the character always involves guesswork and frequent grammar usage. Further, the probability of bigram *that I* is much higher than other combinations like *that he, that she* and *that it*. The occurrence frequency in other literature is much lower but because the character is a self-assured and intelligent expert, he said *that I* is more often than *that he* or *that she.* That is the significance of a domain-specific corpus to check for N-gram probability.

So, let’s look at some N-gram probabilities calculation, e.g., the probability of *P(I have no doubt that I)* given by Eq. [2.10](#533412_2_En_2_Chapter.xhtml_Equ10):![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{I}\kern0.5em \mathrm{have}\kern0.5em \mathrm{no}\kern0.5em \mathrm{doubt}\kern0.5em \mathrm{that}\kern0.5em \mathrm{I}\right)&amp; =0.138\times 0.105\times 0.040\times 0.167\times 0.202\times 0.129\\ {}&amp; =0.000002526\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equa.png)It is compared with *P(I have no doubt that he)*:![$$ {\displaystyle \begin{array}{ll}P\left(\mathrm{I}\kern0.5em \mathrm{have}\kern0.5em \mathrm{no}\kern0.5em \mathrm{doubt}\kern0.5em \mathrm{that}\kern0.5em \mathrm{he}\right)&amp; =0.138\times 0.105\times 0.040\times 0.167\times 0.202\times 0.079\\ {}&amp; =0.000001540\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equb.png)

This example test results led to several observations. It is noted that all these probabilities are limited in general. Conditional probability is limited in a long sentence and required for the *Markov chain*. If applying the traditional method on conditional probability with complex calculation, most of the time the probability is diminished. Further, the probability seems to capture both *syntactic facts* and *world knowledge*. Although *that I* or *that he* is often used in English grammar, the probability in this literature *that I* is more frequent. Hence, it is related to both *syntactic usage*, *common sense*, and *specific domain knowledge*. It depends on knowledge domains leading to diverse probability calculation results.

It is also noted that most of the conditional probabilities are limited because the multiplication of all probability calculations in a long sentence becomes diminished, so it is important to apply the Markov chain and convert complex conditional probabilities into bigram probabilities. Although the occurrence of bigram is infrequent but still exists. Nevertheless, if it is not a sizeable knowledge base or corpus, most of the bigrams will be 0\. Hence, the selection of a corpus knowledge base is important. An effective N-gram is related to word counting, conditional probabilities calculation, and normalization.

Another observation is that it showed all these conditional probabilities are limited and underflows as mentioned. A method is to convert them into *natural log*. Applying a *natural log* will become additions to calculate conditional probability with *Markov chain* operation.

*Maximum Likelihood Estimates* *(MLE)* is another principal method to calculate the N-gram model. They are parameters of a model M from a training set T. It is the estimate that maximizes the likelihood of training set T given the model M. Suppose the word *language* occurred 380 times in a corpus with a million words, for example, Brown corpus, the probability of a random word from other text forms with the same distribution will be *language*, which it will be 380/1,000,000 = 0.00038\. This may be a poor estimate for other corpora, but this type of calculation is domain specific as mentioned meaning that the calculation varies according to different corpora.

Let’s return to *The Adventures of* *Sherlock Holmes**’* famous quote *I have no doubt that* example*.* This time the counting and probability calculation of these words are tabulated as shown in Tables [2.5](#533412_2_En_2_Chapter.xhtml_Tab5) and [2.6](#533412_2_En_2_Chapter.xhtml_Tab6), respectively. It showed that *I have* has the most occurrence frequency with 288, *that I* is the next with 228 occurrences, *no doubt* with surprising high 46 occurrences, *doubt that* is 17 followed by *that no* and *so on*. Another discovery is that most of the other combinations is 0\. It is intuitive because they are not grammatically or syntactically possible, e.g., *no I* or *I I* and many are infrequent in English usage.Table 2.5

Bigram counts for “*I have no doubt that I*” in *The Adventures of* *Sherlock Holmes*

|   | I | have | no | doubt | that | I |
| --- | --- | --- | --- | --- | --- | --- |
| I | 0 | 288 | 0 | 1 | 0 | 0 |
| have | 5 | 0 | 35 | 0 | 2 | 5 |
| no | 0 | 0 | 0 | 46 | 0 | 0 |
| doubt | 0 | 0 | 0 | 0 | 17 | 0 |
| that | 228 | 1 | 10 | 0 | 7 | 228 |

Table 2.6

Bigram probability (normalized) for “*I have no doubt that I*” in *The Adventures of* *Sherlock Holmes*

|   | I | have | no | doubt | that | I |
| --- | --- | --- | --- | --- | --- | --- |
| I | 0.000 | 0.105 | 0.000 | 0.000 | 0.000 | 0.000 |
| have | 0.006 | 0.000 | 0.040 | 0.000 | 0.002 | 0.006 |
| no | 0.000 | 0.000 | 0.000 | 0.167 | 0.000 | 0.000 |
| doubt | 0.000 | 0.000 | 0.000 | 0.000 | 0.202 | 0.000 |
| that | 0.129 | 0.001 | 0.006 | 0.000 | 0.004 | 0.129 |

*Bigram* *normalization* is achieved by the division of each bigram counts by appropriate unigram counts for *w*[*n* − 1]. Here is the bigram normalization result for *I have no doubt that*, for example, computing bigram probability of *no doubt* is the counting of *no doubt* which is *46* as shown in Table [2.5](#533412_2_En_2_Chapter.xhtml_Tab5) against the counting of *no* which is *276* as in Table [2.2](#533412_2_En_2_Chapter.xhtml_Tab2) which becomes *46/276 = 0.167*. In fact, such bigram probability *P(no doubt)* is much higher than *P(I have) = 0.105*, which is infrequent in other corpora because not many corpora have a frequency of *no doubt* as compared with *I have* as *I have* is common in English usage. Since it is detective literature and the character is an expert in his field, it is unsurprised to identify the occurrence frequency of *no doubt* is very high.

The overall *bigram probability* (normalized) findings are: *I have* is *0.105*, *no doubt* is *0.167* the highest, *that I* is *0.129* as shown in Table [2.6](#533412_2_En_2_Chapter.xhtml_Tab6). This is special because the occurrence frequency of *I* is not high as compared with *I have. Doubt that* is *0.202* which is very high, and others are mostly *0*. These findings showed that, first, all conditional probabilities are limited because N-gram calculation characteristics come from an extensive corpus. But it doesn’t mean that there is no comparison. It can be compared if they are not *0*. Second, 0 s are meaningful as most of these words’ combinations are neither syntactically nor grammatically incorrect. Third, these conditional probabilities and MLE are domain specific, which may not be the same in other situations.

## 2.5 Shannon’s Method in N-Gram Model

*Shannon’s method* (Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)) is another important topic in N*-gram* model. Professor Claude Shannon (1916–2001) was a renowned American mathematician, electrical engineer, cryptographer, also known as the father of *information theory* and a major founder of contemporary *cryptography*. He wrote his famous thesis at age 21, a master’s degree student at MIT demonstrating Boolean algebra electrical applications to construct any logical numerical relationship with meaning. One of his most influential papers, *A mathematical theory of communications* (Shannon [1948](#533412_2_En_2_Chapter.xhtml_CR17)) published in 1948 had defined a mathematical notion by which information could be quantified and delivered reliably over imperfect communication channels like phone lines or wireless connections nowadays. His groundbreaking innovation had provided the tools for network communications and internet technologies. This method showed that assigning probabilities to sentences are well but less informative for language generation in NLP. However, it has a more interesting task to turn it around by applying N-gram and its probabilities to generate random sentences like human sentences by which the model is derived.

There are four steps of *Shannon’s Method* for *language generation* as shown in Table [2.7](#533412_2_En_2_Chapter.xhtml_Tab7):Table 2.7

Algorithm of Shannon’s method for language generation

| Shannon’s method on language generation |
| --- |
| 1\. Choose a random N-gram (<s>, w) according to its probability |
| 2\. Now choose a random N-gram (w, x) according to its probability |
| 3\. And so on until we choose </s> |
| 4\. Then string the words together into a sentence |

An example of four N-gram texts generation methods from *The Complete Works of Shakespeare* by William Shakespeare (1564–1616) (Shakespeare [2021](#533412_2_En_2_Chapter.xhtml_CR16)) applying Shannon’s Method is shown in Table [2.8](#533412_2_En_2_Chapter.xhtml_Tab8).Table 2.8

Sentence generation using the Shannon’s method from *The Complete Works of Shakespeare*

| N-gram | Generated sample sentences from *The Complete Works of Shakespeare* |
| --- | --- |
| Unigram | • To him swallowed confess hear both which of save on trail for are ay device and rote life have |
| • Every enter now severally so |
| • Hill he late speaks a more to leg less first you enter |
| • Are where exeunt and sighs have rise excellency took of sleep knave we near vile like |
| Bigram | • What means sir I confess she? |
| • Why dost stand forth thy canopy for sooth |
| • What we hath got so she I rest and sent to scold and nature bankrupt nor the first gentlemen? |
| • Ener Menenius if it so many good direction found thou art a strong upon command of fear not a liberal largess given away |
| Trigram | • Sweet prince Falstaff shall die |
| • This shall forbid it should be branded if renown made it empty |
| • Indeed the duke and had a very good friend |
| • Fly and will rid me these news of price |
| Quadri-gram | • King Henry I will go seek the traitor Gloucester |
| • Will you not tell me who I am? |
| • It cannot be but so |
| • Indeed the short and the long |

In summary:

*   *Unigram* results showed that the four random sentences are almost meaningless because they used a single word to calculate the probability mostly without relations.

*   *Bigram* results showed that the four random sentences have little meaning because they used two words to calculate. It reflected its high occurrence probability frequency but was not grammatically correct.

*   *Trigram* results showed that word relations are coherent because it used three words to calculate. It reflected the conditional probability ranking had improved grammar and meanings like human language.

*   *Quadrigram* results showed that the language of sentences is almost perfect per original sentences since it used four words co-relation to calculate, but its high occurrence conditional probability frequency are the words encountered with low-ranking options due to copious information to search. It may not be beneficial to text generation.

Although *quadrigrams* can provide realistic language, sentences/utterances lack freedoms to generate new sentences. Hence, *trigrams* are often a suitable option for language generation. Again, if corpus is not sizeable enough to accommodate tokens and words volume like this literature, trigram will be unable to provide the frequent words for N-gram may need to switch using bigram in this case. Hence, quadrigram is unsuitable for text generation because it will be too close to the osriginal words or sentences.

Corpus used in this example is also domain specific from *The Complete Works of Shakespeare*. It consists of 884,647 tokens and 29,066 distinct words that are approximately 10 times more as compared with *The Adventures of* *Sherlock Holmes**.* It has approximately 300,000 bigram types out of all these tokens and the number of bigram combinations will be 844 million possible bigrams. In other words, less than 1% is used and another 99.96% of possible bigrams are never used. It makes sense because most of these random bigram generations are grammatic, syntactic or even pragmatic meaningless, but pose a problem in N-gram calculations for text generation.

For illustration purposes on how domain knowledge affects N-gram generation, Table [2.9](#533412_2_En_2_Chapter.xhtml_Tab9) shows some sample sentences generated by Wall Street Journal (WSJ) articles as the corpus (Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)). It showed that trigram has the best performance in terms of sentence structure and meaningfulness on text generation.Table 2.9

Sample sentence generation using Shannon’s method with *Wall Street Journal* articles

| N-gram | Generated sample sentences from *Wall Street Journal* articles |
| --- | --- |
| Unigram | Months the my and issue of year foreign new exchange’s September were recession exchange new endorsed a acquire to six executes |
| Bigram | Last December through the way to preserve the Hudson corporation N. B. E. C. Taylor would seem to complete the major central planners one point five percent of U. S. E. has already old M. X. corporation of living on information such as more frequently fishing to keep her |
| Trigram | They also point to ninety nine point six billion dollars from two hundred four oh six three percent of the rates of interest stores as Mexico and Brazil on market conditions |
| Quadri-gram | Executives from some of the biggest U.S. news organizations check with a British economist last year at Washington’s exclusive Metropolitan Club to strategize with a mutual obsession of getting their industry out from under the thumb of Google and Facebook |

## 2.6 Language Model Evaluation and Smoothing Techniques

*Language Model Evaluation* *(LME)* (Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)) is a standard method to train parameters on a training set and to review model performance with new data constantly. That often occurred in real world to learn how the models perform called *training data (training set)* on language model and see whether it works with unseen information called *test data (test set)*. A *test set* is a data set completely different than the training set model but is drawn from the same source, which is a specific domain and applies an evaluation metric, for example, *perplexity* to determine language model effectiveness.

*Unknown words* are words unseen prior looking at test data regardless of how much training data is available. It can be managed by an open vocabulary task with steps below:

1.  1.

    Create an unknown word token <UNK>.

2.  2.Train <UNK> probabilities.

    1.  (a)

        create a fixed lexicon L, of size V from a dictionary or a subset of terms from the training set.

    2.  (b)

        a subnet of terms from the training set.

    3.  (c)

        at text normalization phase, any training word not in L changed o <UNK>.

    4.  (d)

        now can count that like a normal word.

3.  3.Test.

    1.  (a)

        use <UNK> counts for any word not in training.

### 2.6.1 Perplexity

*Perplexity* *(PP)* is the probability of the test set assigned by the language model, normalized by the number of words as given by:![$$ \mathrm{PP}(W)=\sqrt[N]{\frac{1}{P\left({w}_1{w}_2\dots {w}_N\right)}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ11.png)(2.11)

By applying the Chain rule, it will become:

![$$ \mathrm{PP}(W)=\sqrt[N]{\prod \limits_{k=1}^N\frac{1}{P\left({w}_k|{w}_1{w}_2\dots {w}_{k-1}\right)}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ12.png)(2.12)

For bigrams, it will be given by:

![$$ \mathrm{PP}(W)=\sqrt[N]{\prod \limits_{k=1}^N\frac{1}{P\left({w}_k|{w}_{k-1}\right)}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ13.png)(2.13)

In general, minimizing perplexity is the same as maximizing probability for model performance, which means the best language model is the one that can best predict an unseen test set with minimized perplexity rate.

An example of perplexity values for WSJ is shown in Table [2.10](#533412_2_En_2_Chapter.xhtml_Tab10) indicating that trigram with minimized perplexity has performed better than bigram and unigram supported this principle for text generation (Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)).Table 2.10

Perplexity values for WSJ from unigram to trigram

| N-gram order | Unigram | Bigram | Trigram |
| --- | --- | --- | --- |
| Perplexity | 962 | 170 | 109 |

### 2.6.2 Extrinsic Evaluation Scheme

An *extrinsic evaluation* is a popular method for N-gram evaluation, its theory is straightforward as follows:

1.  1.

    Put model A into an application, for example, a speech recognizer or even a QA chatbot.

2.  2.

    Evaluate application performance with model A.

3.  3.

    Put model B into the application and evaluate.

4.  4.

    Compare two models’ application performance.

The good thing about extrinsic evaluation is that it can perform exact testing at two models which is fair and objective, but it is time consuming for system testing and implementations, i.e., take days to perform experiments if is a sophisticated system. So, a temporary solution is to use *intrinsic evaluation* with an approximation called perplexity to evaluate N-gram. It is easier to implement if the same system is used but perplexity is a poor approximation unless the test data looks identical to the training data. Hence, it is generally useful in pilot experiments.

### 2.6.3 Zero Counts Problems

Next step is to manage *zero counts problems*. Let’s return to *The Adventures of* *Sherlock Holmes* example, this literature had produced 109,139 bigram types over 100 million possible bigrams as recalled, so there are approximately 99.89% of possible bigrams never seen that have zero entries in the bigram table. In other words, most of these zeros conditional probabilities are bigrams that need to be managed, especially in different NLP applications such as text generation and speech recognition.

There is a brief synopsis of such *zero-count dilemma*. Some of these zeros are truly zeros which means that can’t and shouldn’t occur because they won’t make grammatical or syntactic sense, on the other hand, some are only rare events which means they occurred infrequently, for example, with an extensive training corpus.

Further, *Zipf’s law* (Saichev et al. [2010](#533412_2_En_2_Chapter.xhtml_CR15)) states that a long tail phenomenon is a rare event that occurs in a very high frequency, and large events numbers occur in a low frequency constantly. These are two extremes, which means some popular words always occur in a high frequency, and most are bigrams in a low frequency. Hence, it is clear to collect statistics on high-frequency events and may have to wait for a long time until a rare event occurs, e.g., a bigram to take a count on this low occurrence frequency event. In other words, high occurrence frequency events always dominate the whole corpus. This phenomenon is essential because it always occurs in website statistics or website counting. These high-frequency websites and N-grams are usually the top 100 and others with limited visit counts and occurrence, so the estimate results are sparse as there are neither counts nor rare events that are required to estimate the likelihood of unseen or 0 count N-grams.

### 2.6.4 Smoothing Techniques

Every N-gram training matrix is sparse even with large corpora because of *Zipf’s law* phenomenon. The solution is to use likelihood estimation for figures on unseen N-grams or *0 count* N-grams to judge the rest of corpus accommodated with these phantom/shadow N-grams. It will affect the rest of the corpus.

Let’s assume that an N-gram is used, all the words are known and seen beforehand. When assigning a probability to a sequence where one of these components is 0, the initial process is to search for a low N-gram order and *back off* from a bigram to unigram and replace 0 with something else, or a value with several methods to resolve zero count problems based on this concept; these collective methods are called *smoothing techniques*.

This section explores four commonly used *smoothing techniques*: (1) *Laplace (Add-one) Smoothing*, (2) *Add-k Smoothing*, (3) *Backoff and Interpolation Smoot,hing* and (4) *Good Turing Smoothing* (Chen and Goodman [1999](#533412_2_En_2_Chapter.xhtml_CR3); Eisenstein [2019](#533412_2_En_2_Chapter.xhtml_CR7); Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)).

### 2.6.5 Laplace (Add-One) Smoothing

*Laplace (Add-one) Smoothing* (Chen and Goodman [1999](#533412_2_En_2_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)) logic is to consider all zero counts are rare events and add 1 into them. These rare events are neither occurred nor sampled during corpus training.

For unigram:

1.  1.

    Add 1 to every single word (type) count.

2.  2.

    Normalize *N token/(N (tokens) + V (types)).*

3.  3.Smooth count ![$$ {c}_i^{\ast } $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_IEq3.png) (adjusted for additions to N) given by:![$$ {c}_i^{\ast }=\left({c}_i+1\right)\frac{N}{N+V} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ14.png)(2.14)
4.  4.Normalize *N* to obtain a new unigram probability *p*^∗given by:![$$ {p}^{\ast }=\frac{c_i+1}{N+V} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ15.png)(2.15)

For bigram:

1.  1.

    Add 1 into every bigram *c*(*w*[*n* − 1]*w*[*n*]) + 1.

2.  2.

    Increase unigram count by vocabulary size *c*(*w*[*n* − 1]) + *V*.

Table [2.11](#533412_2_En_2_Chapter.xhtml_Tab11) shows a bigram count with and without Laplace Method for the previous example *I have no doubt that I* from *The Adventures of* *Sherlock Holmes*. It indicated that all zeros become 1 so that *no I* becomes 1, others like *I have* will come from 288 to 289, the calculation is simple but effective.Table 2.11

Bigram counts with and without Laplace method

| Original bigram table of “I have no doubt that I” | Bigram table of “I have no doubt that I” with Laplace method |
| --- | --- |
| (by bigram count) | (by bigram count) |
| --- | --- |
|   | I | have | no | doubt | that | I |   | I | have | no | doubt | that | I |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I | 0 | 288 | 0 | 1 | 0 | 0 | I | 1 | 289 | 1 | 2 | 1 | 1 |
| have | 5 | 0 | 35 | 0 | 2 | 5 | have | 6 | 1 | 36 | 1 | 3 | 6 |
| no | 0 | 0 | 0 | 46 | 0 | 0 | no | 1 | 1 | 1 | 47 | 1 | 1 |
| doubt | 0 | 0 | 0 | 0 | 17 | 0 | doubt | 1 | 1 | 1 | 1 | 18 | 1 |
| that | 228 | 1 | 10 | 0 | 7 | 228 | that | 229 | 2 | 11 | 1 | 8 | 229 |

For bigram probability calculation is given by:![$$ P\left({w}_n|{w}_{n-1}\right)=\frac{C\left({w}_{n-1}{w}_n\right)}{C\Big({w}_{n-1\Big)}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ16.png)(2.16)So, the bigram probability with the *Laplace method* will be given by:![$$ {P}_{\mathrm{Lap}}\left({w}_n|{w}_{n-1}\right)=\frac{C\left({w}_{n-1}{w}_n\right)+1}{\sum_w\left(C\left({w}_{n-1}w\right)+1\right)}=\frac{C\left({w}_{n-1}{w}_n\right)+1}{C\left({w}_{n-1}\right)+V} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ17.png)(2.17)Table [2.12](#533412_2_En_2_Chapter.xhtml_Tab12) shows the bigram probabilities with and without *Laplace Method* for the previous example *I have no doubt that I* from *The Adventures of* *Sherlock Holmes*.Table 2.12

Bigram probabilities with and without Laplace method

| Original bigram table of “I have no doubt that I” | Bigram table of “I have no doubt that I” with Laplace method |
| --- | --- |
| (by bigram probability) | (by bigram probability) |
| --- | --- |
|   | I | have | no | doubt | that | I |   | I | have | no | doubt | that | I |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I | 0.00000 | 0.10454 | 0.00000 | 0.00036 | 0.00000 | 0.00000 | I | 0.00008 | 0.02286 | 0.00008 | 0.00016 | 0.00008 | 0.00008 |
| have | 0.00577 | 0.00000 | 0.04037 | 0.00000 | 0.00231 | 0.00577 | have | 0.00056 | 0.00009 | 0.00335 | 0.00009 | 0.00028 | 0.00056 |
| no | 0.00000 | 0.00000 | 0.00000 | 0.16667 | 0.00000 | 0.00000 | no | 0.00010 | 0.00010 | 0.00010 | 0.00463 | 0.00010 | 0.00010 |
| doubt | 0.00000 | 0.00000 | 0.00000 | 0.00000 | 0.20238 | 0.00000 | doubt | 0.00010 | 0.00010 | 0.00010 | 0.00010 | 0.00181 | 0.00010 |
| that | 0.12903 | 0.00057 | 0.00566 | 0.00000 | 0.00396 | 0.12903 | that | 0.01965 | 0.00017 | 0.00094 | 0.00009 | 0.00069 | 0.01965 |

Note: The bigram probability is calculated by the division of unigram originally but now it will be the division by *the count of unigram + total number of word type (V)* which is equal to 9886, e.g., *P(have | I) = 288/2755 = 0.105.* Applying Laplace method, it becomes *289/(2755 + 9886) = 0.023*. It showed that all zero cases will become 1 which is simple for text generation, but the problem is, some probabilities have changed notably such as *I have* from *0.105* to *0.023*, and *no doubt* has the highest change from *0.1667* to only *0.00463.*

Although it is adequate to assign a number to all zero events but the one with high frequency becomes insignificant because of copious word types in corpus base, indicating that the performance of *Laplace Add-one smoothing* may not be effective in many cases and required to look for alternatives.

### 2.6.6 Add-*k* Smoothing

*Add-k Smoothing* (Chen and Goodman [1999](#533412_2_En_2_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_2_En_2_Chapter.xhtml_CR12)) logic is to assume that each N-gram is seen in *k* times, but the occurrence is rare. These zeros are rare events that are less than 1 and unnoticeable meaning that there is a line between 0 and 1, it can be 0.1, 0.01, 0.2 or even smaller; so, a non-integer count is added instead of 1 to each count, for example, 0.05, 0.1, 0.2, typically, 0 < *k* < 1 provided that *k* must be a small number less than 1 in practical applications. It is because if *k* is too large, it will cause similar problem occurred in *Laplace method*.

By using the same logical as *Add-1 method*, *Add-k Smoothing* is given by:![$$ {P}_{\mathrm{Add}-k}^{\ast}\left({w}_n|{w}_{n-1}\right)=\frac{C\left({w}_{n-1}{w}_n\right)+k}{C\left({w}_n\right)+ kV} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ18.png)(2.18)where 0 < *k* < 1

It is adequate to compare with the *Laplace method* in that the whole *V* is not used if *V* is very large such as 9886 in *The Adventure of* *Sherlock Holmes*. When the event is, say 0.05, means that it will be even smaller, but the new number won’t be too small. Aslthough *add-k* is useful for many tasks including text classification and generation, but not for all language modeling, generating counts with poor variance and often inappropriate discounts (Gale and Church [1994](#533412_2_En_2_Chapter.xhtml_CR8)). Another add-*k* model consideration is to select an appropriate *k* number through trial and error but that will lead to problems in practical applications. Nevertheless, *Add-k smoothing* usually provides a better and more viable solution as compared with the Add-1 method.

### 2.6.7 Backoff and Interpolation Smoothing

*Backoff and Interpolation (B&I) Smoothing* (Chen and Goodman [1999](#533412_2_En_2_Chapter.xhtml_CR3); Suyanto [2020](#533412_2_En_2_Chapter.xhtml_CR19)) logic is to look for a lower dimension N-gram if there is no example of a particular N-gram. If *N* − 1 gram has an insufficient number count (or doesn’t exist), then will switch to *N* − 2 gram, and so on. Although it is not the perfect option, at least it can produce some viable counting for word prediction. That is to estimate a probability with a bigram instead of a trigram if there is none to be found. Furthermore, it can look up to unigram if no bigram either. This is a kind of *backoff method* and by *interpolation*, can always weigh and combine with quadrigram, trigram, bigram, and unigram probabilities counts, for example, when calculating trigram probability with unigram, bigram, and trigram, each weighted by some *λ* values. Note the sum of all *λ*s must be 1 given by these equations:![$$ {\displaystyle \begin{array}{ll}{P}_{B\&amp;I}\left({w}_n|{w}_{n-2}{w}_{n-1}\right)&amp; ={\lambda}_1P\left({w}_n\right)\\ {}&amp; +{\lambda}_2P\left({w}_n|{w}_{n-1}\right)\\ {}&amp; +{\lambda}_3P\left({w}_n|{w}_{n-2}{w}_{n-1}\right)\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ19.png)(2.19)For a sophisticated version of linear interpolation, each *λ* value can be calculated by conditioning on the context which means it can be done by using conditional probabilities as well. In this way, if a particular bigram has accurate numbers, it can assume that the trigrams numbers are based on this bigram, which will be a robust method to implement given by the following equation:![$$ {\displaystyle \begin{array}{ll}{P}_{B\&amp;I}\left({w}_n|{w}_{n-2}{w}_{n-1}\right)&amp; ={\lambda}_1\left({w}_{n-2:n-1}\right)P\left({w}_n\right)\\ {}&amp; +{\lambda}_2\left({w}_{n-2:n-1}\right)P\left({w}_n|{w}_{n-1}\right)\\ {}&amp; +{\lambda}_3\left({w}_{n-2:n-1}\right)P\left({w}_n|{w}_{n-2}{w}_{n-1}\right)\end{array}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ20.png)(2.20)

It is noted that by comparing with the previous equation ([2.19](#533412_2_En_2_Chapter.xhtml_Equ19)), this equation also considers conditional probability in all N-gram levels. Hence, both simple interpolation and conditional interpolation methods are learned from a *held-out* *corpus*. A *held-out corpus* is an additional training corpus to set hyperparameters like *λ* values by choosing *λ* values that can maximize the likelihood of held-out corpus. By adjusting N-gram probabilities and search for *λ* value is to provide the highest probability of *held-out set*. In fact, there are numerous approaches to find this optimal set of *λ*, a simple way is applying EM algorithm which is an interactive learning algorithm to converge locally optimal *λ* (Jelinek and Mercer, [1980](#533412_2_En_2_Chapter.xhtml_CR120)).

### 2.6.8 Good Turing Smoothing

*Good Turing (GT) Smoothing* (Chen and Goodman [1999](#533412_2_En_2_Chapter.xhtml_CR3); Gale and Sampson [1995](#533412_2_En_2_Chapter.xhtml_CR9)) logic is to use the total frequency of events that occurred only once to estimate how much mass shift to unseen events, e.g., using a bag of green color beans to estimate the probability of an unseen red color bean.

This technique uses the frequency of N-gram occurrence to reallocate probability distribution in two criteria, for example, N-gram statistics of *The Adventures of* *Sherlock Holmes* in Table [2.12](#533412_2_En_2_Chapter.xhtml_Tab12). It showed that the probability of *have doubt* = 0 without smoothing, so by using bigrams frequency that occurred once, i.e., probability of *I doubt* to represent the total number of bigrams for unknown bigrams given by:![$$ {P}_{\mathrm{unknown}}\left({w}_i|{w}_{i-1}\right)=\frac{\mathrm{Count}\ \mathrm{of}\ \mathrm{bigrams}\ \mathrm{that}\ \mathrm{appeared}\ \mathrm{once}}{\mathrm{Count}\ \mathrm{of}\ \mathrm{total}\ \mathrm{bigrams}} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ21.png)(2.21)

It is an intuitive method because it only considers the conditional probability of bigrams that occurred once to represent unknown probabilities instead of adding 1 to them. In other words, the conditional probability of an unknown bigram of the word will be the count for the bigram that occurred once over the count of total bigrams.

For known bigrams such as *no doubt*, the frequency of bigrams that occurred more than one of the current bigram frequency *N*[*c*+1], frequency of bigrams that occurred the same as the current bigram frequency *N*[*c*], and the total number of bigram *N* are given by:![$$ {P}_{\mathrm{known}}\left({w}_i|{w}_{i-1}\right)=\frac{c^{\ast }}{N} $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equc.png)![$$ \mathrm{where}\ {c}^{\ast }=\left(c+1\right)\ast \frac{N_{c+1}}{N_c}\ \mathrm{and}\ c=\mathrm{count}\ \mathrm{of}\ \mathrm{input}\ \mathrm{bigram}. $$](images/533412_2_En_2_Chapter/533412_2_En_2_Chapter_TeX_Equ22.png)(2.22)

Exercise: Try to calculate these probabilities from data provided by Table [2.12](#533412_2_En_2_Chapter.xhtml_Tab12).

Exercises

1.  2.1.

    What is a *Language Model (LM)*? Discuss the roles and importance of language models in NLP.

2.  2.2.

    What is an N-gram? Discuss and explain the importance of N-gram in NLP and text analysis.

3.  2.3.

    State the *Chain Rule* and explain how it works for the formulation of N-gram probabilities. Use trigram as an example to illustrate.

4.  2.4.

    What is a *Markov Chain*? State and explain how it works for the formulation of N-gram probabilities.

5.  2.5.

    Use *The Adventures of* *Sherlock Holmes* as corpus, calculate N-gram probability the for sentence *“I don’t believe in that*” with *Markov Chain* and evaluate all related bigram probabilities.

6.  2.6.

    Repeat Exercise 2.5 by using another famous literature *Little Women* by Louisa May Alcott (1832–1888) *(*Alcott [2017](#533412_2_En_2_Chapter.xhtml_CR1)*)* to calculate N-gram probability of the sentence *“I don’t believe in that*” and compare it with results in 2.5\. What are the findings?

7.  2.7.

    Use *Shannon’s text generation* scheme on *The Adventures of* *Sherlock Holmes* as corpus, generate sample sentences like Table [2.9](#533412_2_En_2_Chapter.xhtml_Tab9) using unigram, bigram, trigram, and quadrigram text generation methods.

8.  2.8.

    Repeat Exercise 2.7 using the literature *Little Women (*Alcott [2017](#533412_2_En_2_Chapter.xhtml_CR1)*)* to generate corresponding sample sentences and compare them with results in 2.7\. What are the findings?

9.  2.9.

    What is *Perplexity* *(PP)* in N-gram model evaluation? Use *The Adventures of* *Sherlock Holmes* as corpus with sample test set, evaluate PP values from unigram to trigram, and compare it with Table [2.10](#533412_2_En_2_Chapter.xhtml_Tab10). What are the findings?

10.  2.10.

    Use *Little Women (*Alcott [2017](#533412_2_En_2_Chapter.xhtml_CR1)*)* as a corpus and some sample test sets. Compare the performance of *Add-1 smoothing* against Add-*k* (*k* = 0.5). Which one is better? Why?

11.  2.11.

    What is *Backoff and Interpolation (B&I) method* in N-gram smoothing? Repeat 2.10 using *B&I smoothing method* with *λ*[1] = 0.4, *λ*[2] = 0.3 *and λ*[3] = 0.3\. Compare the performance with results obtained in 2.10.

12.  2.12.

    What is *Good Turing (GT) Smoothing* in N-gram smoothing? Repeat Exercise 2.10 using *GT Smoothing* and compare performance results obtained in 2.10 and 2.11\. Which one is better? Why?

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_3](https://doi.org/10.1007/978-981-96-3208-4_3)

# 3. Part-of-Speech (POS) Tagging

Raymond Lee^([1](#533412_2_En_3_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 3.1 What Is Part of Speech (POS)?

*Part of Speech* (*PoS* or *POS*) is a category of words normally in lexical terms that have similar grammatic behaviors or properties (Bender [2013](#533412_2_En_3_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_2_En_3_Chapter.xhtml_CR15)). These are words assigned to the same POS exhibited in syntactic or functional behaviors and roles in grammatic structure sentences, for example, English *verbs* and *nouns*. They sometimes have similar morphology and can be *inflected* to produce similar properties and semantic behavior. To explore how POS works, it is important to understand the concept of *inflection*.

*Inflection* can be considered as the process of word formation in which items are added to the base form of a word to convey grammatical meanings. The word *inflection* comes from the Latin word *inflectere*, which means *to bend*, for example, (1) inflection *-s* of *cats* signifies the noun is plural, (2) the same *-s* inflection of *gets* signifies the subject is a third-person singular (e.g., [3.1] *He gets the book*), and (3) inflection of *-ed* often signifies past tense (e.g., *arrive → arrived*, *close → closed*, etc.). Thus, *inflections* are to express grammatical types such as persons, quantities, and tenses. There are several types of POS to define inflection characteristics.

### 3.1.1 Nine Major POS in the English Language

Every word in English sentences falls into nine major POS types. They are (1) *adjectives*, (2) *verbs*, (3) *pronouns*, (4) *conjunctions*, (5) *prepositions*, (6) *articles* (*determiners*), (7) *adverbs*, (8) *nouns*, and (9) *interjections* as shown in Fig. [3.1](#533412_2_En_3_Chapter.xhtml_Fig1). Some linguists include only first eight as major POS and leave *interjections* as an individual category.![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig1_HTML.png)

Diagram illustrating the parts of speech in English, centered around a blue circle labeled "Parts of Speech." Surrounding it are eight colored ovals representing different parts: "Nouns," "Adjectives," "Verbs," "Pronouns," "Conjunctions," "Prepositions," "Interjections," and "Adverbs." Each part is connected to the central circle, highlighting their relationship.

Fig. 3.1

Major POS in the English language

POS is important to study:

1.  1.

    Word class categorization and usage in linguistics

2.  2.

    Grammars in English usage

3.  3.

    Word functions categorization in NLP

4.  4.

    POS tagging

## 3.2 POS Tagging

### 3.2.1 What Is POS Tagging in Linguistics?

*Part-of-Speech* *Tagging* (Khanam [2022](#533412_2_En_3_Chapter.xhtml_CR16); Sree and Thottempudi [2011](#533412_2_En_3_Chapter.xhtml_CR22)), also called *POS tagging*, *POST,* or *grammatical tagging*, is the operation of labelling a word in a text, or corpus according to a particular POS based on definition and contexts in linguistics. A simplified format is usually learned by students to identify word types such as *adjectives**,* *adverbs**,* *nouns**,* *verbs*, etc. Grammars vary in foreign languages leading to several POS tagging categorizations.

### 3.2.2 What Is POS Tagging in NLP?

*Tagging* is a kind of classification process that may be defined as an automatic description assignment to words or tokens in NLP (Eisenstein [2019](#533412_2_En_3_Chapter.xhtml_CR12)). They are called *POS tags* or *tags* to represent one of the POS, semantic information in a sentence or utterance. Some words may have different meanings and roles in POS, for example, *book* can be used as a noun or *booking a table* as a verb.

In NLP, *POS tagging* is the operation of converting a sentence/utterance to forms, or a list of words and list of *tuples*, where each *tuple* has a word or tag form to signify *noun, verb, adjective, pronoun, conjunction*, and their subcategories. Figure [3.2](#533412_2_En_3_Chapter.xhtml_Fig2) shows how tagging is applied to sample sentence/utterance: [3.2] *She sells seashells on the seashore.*![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig2_HTML.png)

The image illustrates a sentence diagram with parts of speech tags. Each word in the sentence "She sells seashells on the seashore" is labeled with its corresponding part of speech: "She" is tagged as PRP (pronoun), "sells" as VBZ (verb, third person singular), "seashells" as NNS (plural noun), "on" as IN (preposition), "the" as DT (determiner), and "seashore" as NN (noun). Each tag is color-coded and connected to its word.

Fig. 3.2

POS example for utterance “*She sells seashells on the seashore”*

Machine learning and rule-based models can produce POS tags in NLP. They generally fall into (1) *Rule-based POS tagging*, (2) *Stochastic POS tagging*, and (3) *Hybrid POS tagging* using advanced technology like *Transformation-based tagging* (Jurafsky et al. [1999](#533412_2_En_3_Chapter.xhtml_CR15); Khanam [2022](#533412_2_En_3_Chapter.xhtml_CR16); Pustejovsky and Stubbs [2012](#533412_2_En_3_Chapter.xhtml_CR21)). We will study how they work with NLTK and spaCy technologies at workshops in Part II. First, let’s look at some realistic POS databanks.

### 3.2.3 POS Tags Used in the PENN Treebank Project

*PENN Treebank* is a frequently used POS tag databank provided by the *PENN Treebank* *corpus* (Marcus et al. [1993](#533412_2_En_3_Chapter.xhtml_CR18)). It is an English corpus marked by a *TreeTagger* tool developed by Professor Helmut Schmid at the University of Stuttgart in Germany. It classifies nine major POS into subclasses that have a total of 45 POS tags with punctuation and examples as shown in Table [3.1](#533412_2_En_3_Chapter.xhtml_Tab1), and its English *Penn Treebank* (PTB) corpus has a comprehensive section of *Wall Street Journal (WSJ)* articles to be used on sequential labeling models’ evaluation as well as characters and word levels language modeling.Table 3.1

Penn Treebank POS tags (with punctuation)

| No | POS tag | Description | Example | No | POS tag | Description | Example |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | CC | coordinating conjunction | and, but, or | 24 | SYM | Symbol | $ / [ = * |
| 2 | CD | cardinal number | 1, third | 25 | TO | infinitive ‘to’ | to |
| 3 | DT | determiner | a, the | 26 | UH | interjection | haha, oops |
| 4 | EX | existential there | there is | 27 | VB | verb—base form | drink |
| 5 | FW | foreign word | les | 28 | VBD | verb—past tense | drank |
| 6 | IN | preposition, sub-conj | in, of, by, like | 29 | VBG | verb—gerund | drinking |
| 7 | JJ | adjective | big, wide, green | 30 | VBN | verb—past participle | drunk |
| 8 | JJR | adjective, comparative | bigger, wider, greener | 31 | VBP | verb—non-3sg pres | drink |
| 9 | JJS | adjective, superlative | biggest, wildest, greenest | 32 | VBZ | verb—3sg pres | drinks |
| 10 | LS | list marker | 1), One, i | 33 | WDT | wh-determiner | which, that |
| 11 | MD | modal | can, could, shall, will | 34 | WP | wh-pronoun | who, what |
| 12 | NN | noun, singular or mass | table, shop | 35 | WP$ | possessive wh-pronoun | whose, those |
| 13 | NNS | noun plural | tables, shops | 36 | WRB | wh-abverb | where, when, how |
| 14 | NNP | proper noun, singular | Samsung | 37 | # | # | # |
| 15 | NNPS | proper noun, plural | Vikings | 38 | $ | $ | $ |
| 16 | PDT | predeterminer | all/both the students | 39 | “ | Left quotation | ‘ “ |
| 17 | POS | possessive ending | friend’s | 40 | ” | Right quotation | ’ ” |
| 18 | PP | personal pronoun | I, he, it, you | 41 | ( | Opening brackets | ( { |
| 19 | PPZ | possessive pronoun | my, his, your, one’s | 42 | ) | Closing brackets | ) } |
| 20 | RB | adverb | however, quickly, here | 43 | , | Comma | , |
| 21 | RBR | adverb, comparative | better, quicker | 44 | : | Sent-final punc | . ! ? |
| 22 | RBS | adverb, superlative | best, quickest | 45 | : | Mid-sentence punc | : ; … - |
| 23 | RP | particle | of, up (e.g. give up) |   |   |   |   |

A POS tagging table for sentence [3.3] *David has purchased a new laptop from Apple store* in Fig. [3.3](#533412_2_En_3_Chapter.xhtml_Fig3) showed that *Apple* is a proper noun because it can be differentiated by capital letter A as a product brand name.![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig3_HTML.png)

A sentence diagram showing the phrase "David has purchased a new laptop from Apple store." Each word is labeled with its part of speech: "David" (NNP), "has" (VBZ), "purchased" (VBN), "a" (DT), "new" (JJ), "laptop" (NN), "from" (IN), "Apple" (NNP), "store" (NN). The labels are color-coded for clarity.

Fig. 3.3

Penn Treebank POS tags of sample sentence “*David has purchased a new laptop from Apple store*”

### 3.2.4 Why Do We Care About POS in NLP?

POS is a fundamental concept to understand the proper use of language, for example, English. Without this, we cannot differentiate the usages or roles of different words in a sentence whether it is a *noun, verb, adjective,* and *determiner*. The major concerns include:

1.  1.

    Pronunciation often differs from the same word with different roles.

    For example [3.4] *Here are the students’* *records* versus [3.5] *The teacher* *records* *his lecture*.

2.  2.

    Prediction of the following word, for example, (a) *they* should use *will* instead of shall and (b) the word after *to* is not past tense. It is natural in grammar rules as compared with *N*-gram solely relied on counting words relationship.

3.  3.

    Stemming is within a restricted tag set, for example, *comput* for *computer*.

4.  4.

    Syntactic parsing base and then meaning extraction.

    For example [3.6] *Better get going or you will be late.*

5.  5.

    Machine translation for the same word with different POS classes most likely has a different translation in other languages, for example, translation from English to French.

    *(E) book + N* → *(F) acheter + N (Buy a book* → *Achète un livre)*

    *(E) book + VB* → *(F) réserver + VB (Book a room* → *Réserver une chambre)*

A proper POS tagging can provide correct translation between foreign languages. Further, it is to stress different accents and avoid confusion of the same word (word type) with different POS in a sentence/utterance. There are three types:-

1.  1.

    Noun vs verb confusion, for example, *ABstract (noun) vs. abstRACT (verb).*

2.  2.

    Adjective vs Verb confusion, for example, *PERfect (adjective) vs. perFECT (verb).*

3.  3.

    Adjective vs Noun confusion, for example, *miNUTE (adjective) vs MInute (noun).*

Table [3.2](#533412_2_En_3_Chapter.xhtml_Tab2) shows some examples of common English words from the CELEX online dictionary, which have different stresses and meanings to distinguish the role of each word in the sentence/utterance when dealing with noisy channels. These problems can be solved by applying statistical probability *N*-gram methods or stochastic techniques and corpus for fact analysis. Nevertheless, part-of-speech tagging is the first step to solve the problem.Table 3.2

Common example of same English word with different stress accents

| Noun | Verb | Noun | Verb | Noun | Verb |
| --- | --- | --- | --- | --- | --- |
| ABstract | abstRACT | ENvelope | enVELope | REBel | reBEL |
| ACcent | acCENT | EScort | esCORT | REcap | reCAP |
| ADdict | adDICT | EXploit | exPLOIT | REcall | reCALL |
| ADdress | adDRESS | EXport | exPORT | REcord | reCORD |
| ANnex | anNEX | EXtract | exTRACT | REfill | reFILL |
| ALly | alLY | FInance | fiNANCE | REfund | reFUND |
| ATtribute | atTRIBute | FRAgment | fragMENT | REfuse | refUSE |
| COMbat | comBAT | IMpact | imPACT | REject | reJECT |
| COMmune | comMUNE | IMprint | imPRINT | REplay | rePLAY |
| COMpact | comPACT | INcrease | inCREASE | SUBject | subJECT |
| COMpound | comPOUND | INsert | inSERT | SURvey | surVEY |
| COMpress | comPRESS | INsult | inSULT | SUSpect | susPECT |
| CONduct | conDUCT | MANdate | manDATE | TORment | torMENT |
| CONfines | conFINES | OBject | obJECT | TRANSfer | transFER |
| CONflict | conFLICT | OVERcharge | overCHARGE | TRANSplant | transPLANT |
| CONscript | conSCRIPT | OVERwork | overWORK | TRANSport | transPORT |
| CONsort | conSORT | PERmit | perMIT | UPset | upSET |
| CONtract | conTRACT | PERvert | perVERT |   |   |
| CONtrast | conTRAST | PREfix | preFIX | **Adjective** | **Verb** |
| CONverse | conVERSE | PREsent | preSENT | ABsent | abSENT |
| CONvert | conVERT | PROceeds | proCEEDS | FREquent | freQUENT |
| CONvict | conVICT | PROcess | proCESS | PERfect | perFECT |
| DEcrease | deCREASE | PROduce | proDUCE |   |   |
| DEsert | deSERT | PROgress | proGRESS | **Adjective** | **Noun** |
| DEtail | deTAIL | PROject | proJECT | inVALid | INvalid |
| DIScard | disCARD | PROtest | proTEST | miNUTE (my noot) | MInute (min it) |
| DIScharge | disCHARGE | RAMpage | ramPAGE | comPLEX | COMplex |

## 3.3 Major Components in NLU

*Natural Language Understanding* *(NLU)* (Allen [1994](#533412_2_En_3_Chapter.xhtml_CR2); Mitkov [2005](#533412_2_En_3_Chapter.xhtml_CR19)) is a critical component in various NLP applications including text summarization, sentiment analysis, information retrievals to Q&A chatbot systems. It composes of five basic modules: (1) *morphology*, (2) *POS tagging*, (3) *syntax*, (4) *semantics*, and (5) *discourse integration* as shown in Fig. [3.4](#533412_2_En_3_Chapter.xhtml_Fig4).

*   *Morphology* is the understandings of shapes and patterns for every word of a sentence/utterance.

*   *POS tagging* is key process to provide functions and categories of words.

*   *Syntax* is syntactic analysis to understand the syntactic role and usage of every word or word pattern.

*   *Semantics* is an analysis to understand semantic meaning of a sentence/utterance and its overall meaning.

*   *Discourse* *integration* is to understand the relationship between different sentences and its contents.

![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig4_HTML.png)

A flowchart illustrating the stages of natural language processing. The process begins with "Morphology," followed by "POS Tagging," "Syntax," "Semantics," and ends with "Discourse Integration." Each stage is connected by downward arrows, indicating the sequence of steps.

Fig. 3.4

Major components in NLU

### 3.3.1 Computational Linguistics and POS

*Computational linguistics (CL)* (Bender [2013](#533412_2_En_3_Chapter.xhtml_CR3); Clark et al. [2012](#533412_2_En_3_Chapter.xhtml_CR7); Mitkov [2005](#533412_2_En_3_Chapter.xhtml_CR19)) can be regarded as understanding written or spoken language from a computational and scientific perspective. It focuses on building *artifacts* that process and analyze language. Language is like a *mirror of the mind* that reflects *human thoughts*. Computational interpretations of language provide new insights into how human thinking and intelligence work.

As human language is natural and the most polytropic means of communication either person-to-person or person-to-machine, linguistically enabled computer systems provide a new era of NLP applications. There are two major issues to address in computational linguistics: (1) linguistic itself refers to facts about language and (2) algorithmic refers to effective computational procedures dealing with these facts.

The major goals of computational linguists include:

1.  1.

    Construction of grammatical and semantic frameworks/models for language characterization.

2.  2.

    Realization of learning models for the exploration of both structural and distributional properties of language, and,

3.  3.

    Exploration of neuroscience and cognitive-oriented computational models of how language processing and learning work in our brains.

Thus, POS and POS tagging can be considered as the fundamental process in computational linguistics to understand and model human languages.

### 3.3.2 POS and Semantic Meaning

The elementary level of language *semantics* (Goddard [1998](#533412_2_En_3_Chapter.xhtml_CR13)) is to describe actual meaning of *word forms*. For example, a *noun* may be a category of words for people, locations, and things. *Adjectives* may be the category of words for properties of nouns.

Consider: [3.7] *green book* in which *green* is an *adjective* while *book* is a *noun*.

In fact, the word *book* can have two meanings: (1) description of word *book* from the dictionary and (2) noun in a sentence, which is an object. For the word *green*, it has an in-depth interpretation of (1) an adjective to describe the book in green color and (2) a semantic meaning to describe the book in green.

Now consider: [3.8] *book worm*???

*   [3.9] *This green is very smoothing???*

Here the word *book* has the same spelling and pronunciation as [3.8] but it becomes an adjective instead of a noun because of the *semantic meaning* of *book worm*. In [3.9], *green* becomes a noun instead of an adjective because of semantic meaning consideration in the whole sentence/utterance. So, the POS of every word/word pattern can be varied when considering the role in the overall semantic meaning of a sentence/utterance.

### 3.3.3 Morphological and Syntactic Definition of POS

According to the structure of morphologically clear grammatical rules, when there is an adjective to fill in the blank, for example [3.10] *It’s so _____*, it can be *difficult, expensive, small*, etc. This rules’ structure gives shape to appropriate POS tags for description, for example, when a noun is a word that can be labeled as plural means, it can be defined in either singular or plural form with *s*, or the other way round which is a two-way process. Thus, when a tagger tags a word with *s*, it gives hints that the word may contain *s* or a noun in plural, for example, cat or cats.

On the other hand, when there is a noun that can fill in the blank. For example, [3.11] *the _____ is so pretty*, it can be *decoration*, *house*, *painting*, etc. and conscious of not using a proper noun, for example, the *Tesla*.

Consider the following situations, what is the POS for the word *purple*:

*   [3.12] *It’s so purple.*

*   [3.13] *Both purples should be okay for the room.*

*   [3.14] *The purple is a bit odd for the white carpet.*

In [3.12], it is an adjective. However, in [3.13] it is a particular noun in plural forms. In [3.14], it is also an indifferent noun to classify as a group against uncountable objects in purple.

## 3.4 Nine Key POS in English

There are nine key POS in English: (1) *pronoun*, (2) *verb*, (3) *adjective*, (4) *interjection*, (5) *noun*, (6) *adverb*, (7) *conjunction*, (8) *preposition*, and (9) *article* as shown in Fig. [3.5](#533412_2_En_3_Chapter.xhtml_Fig5). Some linguists consider *interjections* as separate POS category to express strong feeling or emotion in a single word or a phrase, for example, [3.15] *Hooray! It’s the last day of school*. It is distinct compared with other POS.![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig5_HTML.png)

The image is a colorful chart explaining eight parts of speech, each in a hexagon or circle with examples. ..1\. **Pronoun**: Described as replacing a noun, with an example sentence about Richard being on holiday..2\. **Verb**: Described as expressing action or state of being, with an example about singing a verse..3\. **Adjective**: Described as modifying nouns or pronouns, with an example about colorful crayons..4. **Adverb**: Described as modifying verbs, adjectives, or other adverbs, with an example about being forgetful..5\. **Interjection**: Described as expressing strong emotion, with an example about the last day of school..6\. **Noun**: Described as naming a person, place, thing, or idea, with an example about children in class..7\. **Conjunction**: Described as joining words or groups of words, with an example about going to sleep..8\. **Preposition**: Described as combining with a noun or pronoun to form a phrase, with an example about a pen on a table..9. **Article**: Described as special adjectives like "a," "an," and "the," with an example about winning a race.

Fig. 3.5

Nine major POS in the English language with description

### 3.4.1 English Word Classes

There are two types of English *word classes*: (1) *closed class* and (2) *open class*. Both classes are important to understand proper sentences in different languages.

*Closed-class* words are also known as *functional/grammar words*. They are *closed* since new words are seldom created in the class. For example, *conjunctions*, *determiners*, *pronouns**,* and *prepositions* are *closed class*. On the other hand, new items are added to *open classes* regularly. As *closed-class* words are usually used with a particular grammatical structure, it cannot be interpreted in isolation, for example, [3.16] *the style of this painting*, both *the* and *this* have no special meaning as compared with *painting* that has a specific meaning in usual knowledge.

*Open-class* words are also known as *lexical/content* words. They are *open* because the meaning of *open-class* words can be found in dictionaries and therefore their meaning can be interpreted individually. For example, *nouns*, *verbs*, *adjectives*, and *adverbs* are *open class* made up of the entire sub-class of words. These connective words are restrictive and used frequently to describe different *scenarios* or *meanings* about spatial positions of two object nouns, for example, [3.17] *The cat sits by/under/above the piano*. Further, there are new types of *open-class* objects created from scratch or a combination of the existing words according to contemporary times, for example, *fax, telex, internet, iPhone, hub, bitcoin*, *metaverse*, etc.

### 3.4.2 What Is a Preposition?

*Preposition* *(PP)* is POS with a word (group of words) being used before a noun, pronoun, or noun phrase to indicate direction, location, spatial relationships, time or to describe an object or information to the recipient. There are approximately 80–100 prepositions in English to generate functional sentences/utterances.

This information can include where something takes place, for example, [3.18] *before dinner*, or general descriptive information, for example, [3.19] *the girl with ponytail*. The target of the preposition is the noun that followed the preposition. It is also the ending point for each preposition phrase. For instance, [3.20] *to the supermarket*. The word *to* is a preposition and *supermarket* is the target of the preposition, and [3.21] *over the rainbow*, the word *over* is the preposition and *rainbow* is the target of the preposition. A list of the top 40 prepositions from the CELEX online dictionary (CELEX [2022](#533412_2_En_3_Chapter.xhtml_CR6)) of the COBUILD 16-million-word corpus is shown in Table [3.3](#533412_2_En_3_Chapter.xhtml_Tab3). It showed that *of, in, for, to,* and *with* are the top five prepositions to correlate with ideas and additional information of a sentence/utterance.Table 3.3

Top 40 commonly used prepositions extracted from the CELEX online dictionary

| Rank | PP | Freq. | Rank | PP | Freq. |
| --- | --- | --- | --- | --- | --- |
| 1 | of | 540,085 | 21 | above | 3056 |
| 2 | in | 331,235 | 22 | near | 2026 |
| 3 | for | 142,421 | 23 | off | 1695 |
| 4 | to | 125,691 | 24 | past | 1575 |
| 5 | with | 124,965 | 25 | worth | 1563 |
| 6 | on | 109,129 | 26 | toward | 1390 |
| 7 | at | 100,169 | 27 | plus | 750 |
| 8 | by | 77,794 | 28 | till | 686 |
| 9 | from | 74,843 | 29 | amongst | 525 |
| 10 | about | 38,428 | 30 | via | 351 |
| 11 | than | 20,210 | 31 | amid | 222 |
| 12 | over | 18,071 | 32 | underneath | 164 |
| 13 | through | 14,964 | 33 | versus | 113 |
| 14 | after | 13,670 | 34 | amidst | 67 |
| 15 | between | 13,275 | 35 | sans | 20 |
| 16 | under | 9525 | 36 | circa | 14 |
| 17 | per | 6515 | 37 | pace | 12 |
| 18 | among | 5090 | 38 | nigh | 9 |
| 19 | within | 5030 | 39 | re | 4 |
| 20 | towards | 4700 | 40 | mid | 3 |

### 3.4.3 What Is a Conjunction?

*Conjunction* *(CONJ or CNJ)* is POS to connect words, clauses, or phrases that are known as *conjuncts*. This definition may sometimes overlap with other POS so that the constitute of a conjunction must be defined for each foreign language. For instance, a word in English may have several senses and meanings. It can be considered as either a conjunction or preposition highly dependable on the syntax of the sentence/utterance, for example, *after* is a preposition in [3.22] *Jane left after the show* but is a conjunction in [3.23] *Jane left after she finished her homework*.

*Co-ordinating conjunction* allows joining words, clauses, or phrases of equal grammatic rank in a sentence/utterance. Common co-ordinating conjunctions are *and, but, for, nor,* or *yet* which include logical meaning at times.

*Subordinating* *conjunctions* join independent and dependent clauses to present a *causation* relationship, or some kind of relationship between different words, clauses, or phrases. Common subordinating conjunctions are *as, although, because, since, though, while,* and *whereas*. A conjunction is a non-inflected grammatical item in many situations as it may or may not link up the items being conjoined, for example, [3.24] *the book is so difficult that is hard for children to read*. *That* is to describe about the book to connect two ideas and [3.25] *this painting is very beautiful but is expensive*. In this case *but* is to explain an initial idea to correlate with second idea. A list of top 50 commonly used co-ordinating and subordinating conjunctions from the CELEX online dictionary is shown in Table [3.4](#533412_2_En_3_Chapter.xhtml_Tab4). It showed *and, that, or,* and *as* are used frequently to convey more than one concept at the same time or further explanation.Table 3.4

Top 50 commonly used conjunctions extracted from the CELEX online dictionary

| Rank | CONJ. | Freq. | Rank | CONJ. | Freq. |
| --- | --- | --- | --- | --- | --- |
| 1 | and | 514,946 | 26 | now | 1290 |
| 2 | that | 134,773 | 27 | neither | 1120 |
| 3 | but | 96,889 | 28 | whenever | 913 |
| 4 | or | 76,563 | 29 | whereas | 867 |
| 5 | as | 54,608 | 30 | except | 864 |
| 6 | if | 53,917 | 31 | till | 686 |
| 7 | when | 37,975 | 32 | provided | 594 |
| 8 | because | 23,626 | 33 | whilst | 351 |
| 9 | so | 12,933 | 34 | suppose | 281 |
| 10 | before | 10,720 | 35 | cos | 188 |
| 11 | though | 10,329 | 36 | supposing | 185 |
| 12 | than | 9511 | 37 | considering | 174 |
| 13 | while | 8144 | 38 | lest | 131 |
| 14 | after | 7042 | 39 | albeit | 104 |
| 15 | whether | 5978 | 40 | providing | 96 |
| 16 | for | 5935 | 41 | whereupon | 85 |
| 17 | although | 5424 | 42 | seeing | 63 |
| 18 | until | 5072 | 43 | directly | 26 |
| 19 | yet | 5040 | 44 | ere | 12 |
| 20 | since | 4843 | 45 | notwithstanding | 3 |
| 21 | where | 3952 | 46 | according as | 0 |
| 22 | nor | 3078 | 47 | as if | 0 |
| 23 | once | 2826 | 48 | as long as | 0 |
| 24 | unless | 2205 | 49 | as though | 0 |
| 25 | why | 1333 | 50 | both and | 0 |

### 3.4.4 What Is a Pronoun?

*Pronoun* *(PRN or PN)* is POS that can be considered as a word (phrase) to serve as a substitution for a noun or noun phrase. It is also called the pronoun’s *antecedent*. Pronouns usually appear as short words to replace a noun (noun phrase) for the construction of a sentence/utterance. Commonly used pronouns are *I*, *he, she, you, me, we, us, this, them, that*.

A pronoun can be used as a subject, direct (indirect) object, object of preposition and more to substitute any person, location, animal, or thing. It can replace a person’s name in a sentence/utterance, for example, [3.26] *Jack is sick today, he cannot attend the evening seminar*. Pronoun is also a powerful tool to simplify the contents of dialogue and conversation by replacing them with simple tokens. A list of the top 50 commonly used pronouns extracted from the CELEX online dictionary is shown in Table [3.5](#533412_2_En_3_Chapter.xhtml_Tab5). It showed *it, I, he, you,* and *his* are used frequently.Table 3.5

Top 50 commonly used pronouns extracted from the CELEX online dictionary

| Rank | PRN | Freq. | Rank | PRN | Freq. |
| --- | --- | --- | --- | --- | --- |
| 1 | it | 199,920 | 26 | our | 23,029 |
| 2 | I | 198,139 | 27 | these | 22,697 |
| 3 | he | 158,366 | 28 | any | 22,666 |
| 4 | you | 128,688 | 29 | more | 21,873 |
| 5 | his | 99,820 | 30 | many | 17,343 |
| 6 | they | 88,416 | 31 | such | 16,880 |
| 7 | this | 84,927 | 32 | those | 15,819 |
| 8 | that | 82,603 | 33 | own | 15,741 |
| 9 | she | 73,966 | 34 | us | 15,724 |
| 10 | her | 69,004 | 35 | how | 13,137 |
| 11 | we | 64,846 | 36 | another | 12,551 |
| 12 | all | 61,767 | 37 | where | 11,857 |
| 13 | which | 61,399 | 38 | same | 11,841 |
| 14 | their | 51,922 | 39 | something | 11,754 |
| 15 | what | 50,116 | 40 | each | 11,320 |
| 16 | my | 46,791 | 41 | both | 10,930 |
| 17 | him | 45,024 | 42 | last | 10,816 |
| 18 | me | 43,071 | 43 | every | 9788 |
| 19 | who | 42,881 | 44 | himself | 9113 |
| 20 | them | 42,099 | 45 | nothing | 9026 |
| 21 | no | 33,458 | 46 | when | 8336 |
| 22 | some | 32,863 | 47 | one | 7423 |
| 23 | other | 29,391 | 48 | much | 7237 |
| 24 | your | 28,923 | 49 | anything | 6937 |
| 25 | its | 27,783 | 50 | next | 6047 |

The truth is without pronouns, nouns become repetitive and cumbersome in speech and writing. However, the pronoun may cause ambiguity, for example, [3.27] *Jack blamed Ivan for losing the car key, he felt sorry for that*. *He* normally refers to the first person which is *Jack* but makes sense in pragmatic meaning for Ivan to *feel sorry* because *Jack* blamed him for the loss.

### 3.4.5 What Is a Verb?

*Verb* *(VB)* can be considered as a word syntax to conduct an action, process, occurrence, or state of being. In general, verbs are inflected to encode tense, aspect, mood, and voice in many languages, but are interchangeable with nouns of a word in some foreign languages. In English, a verb may also conform with gender, person, or number of arguments such as its subject or object.

English verbs have tenses consideration: (1) present tense to notify that an action is being carried out, (2) past tense to notify that an action has been completed, (3) future tense to notify that an action to be happened in future, and (4) future perfect tense to notify an action will be completed in future.

A *modal verb* is a category of verb that contextually indicates a modality such as ability, advice, capacity, likelihood, order, obligation, permission, request, or suggestion. It is usually accompanied by the base (infinitive form) of another word with semantic contents. Common modal verbs are *can, could, may, might, shall, should, will, would,* and *must*. A list of the top 25 commonly used verbs from the CELEX online dictionary is shown in Table [3.6](#533412_2_En_3_Chapter.xhtml_Tab6). It showed *can, will, may, would,* and *should* are used frequently. They also express significance in the subsequent verb, for example, verb following *can* and *will* must use present tense, not past tense.Table 3.6

Top 25 commonly used modal verbs extracted from the CELEX online dictionary

| Rank | VB | Freq. | Rank | VB | Freq. |
| --- | --- | --- | --- | --- | --- |
| 1 | can | 70,930 | 14 | won’t | 3100 |
| 2 | will | 69,206 | 15 | ’d | 2299 |
| 3 | may | 25,802 | 16 | ought | 1845 |
| 4 | would | 18,448 | 17 | will | 862 |
| 5 | should | 17,760 | 18 | shouldn’t | 858 |
| 6 | must | 16,520 | 19 | mustn’t | 332 |
| 7 | need | 9955 | 20 | ’ll | 175 |
| 8 | can’t | 6375 | 21 | needn’t | 148 |
| 9 | have | 6320 | 22 | mightn’t | 68 |
| 10 | might | 5580 | 23 | oughtn’t | 44 |
| 11 | couldn’t | 4265 | 24 | mayn’t | 3 |
| 12 | shall | 4118 | 25 | dare | 3 |
| 13 | wouldn’t | 3548 |   |   |   |

## 3.5 Different Types of POS Tagset

### 3.5.1 What Is Tagset?

There are nine POS in English—pronoun, verb, adjective, interjection, noun, adverb, conjunction, preposition, and article learnt as students but there are clearly more sub-categories that can be further divided. For example, in nouns, the plural, possessive, and singular forms can be distinguished and further classified.

A *Tagset* is a batch of POS tags (*POS tags or POST*) to indicate the part of speech and sometimes other grammatical categories such as case and tense for the classification of each word in a sentence/utterance.

*Brown Corpus* *Tagset* (Brown [2022](#533412_2_En_3_Chapter.xhtml_CR5)), *PENN Treebank Tagset* (Treebank [2022](#533412_2_En_3_Chapter.xhtml_CR23)), and *CLAWS* (CLAWS7 [2022](#533412_2_En_3_Chapter.xhtml_CR8)) are commonly used. *Brown Corpus* was the first well-organized corpus of English for NLP analysis developed by Profs Emeritus Henry Kučera (1925–2010) and W. Nelson Francis (1910–2002) at Brown University, United States, in mid-1960s. It consists of over one million English words extracted from over 500 samples of randomly chosen publications. Each sample consists of over 2000 words with 87 tags defined (Brown [2022](#533412_2_En_3_Chapter.xhtml_CR5)).

The English *PENN Treebank* *Tagset* originated by English corpora is annotated with the TreeTagger tool. PENN Treebank Tagset developed by Professor Helmud Schmid in the University of Stuttgart, Germany, consists of 45 distinct tags (Abeillé [2003](#533412_2_En_3_Chapter.xhtml_CR1); Treebank [2022](#533412_2_En_3_Chapter.xhtml_CR23)).

English *CLAWS* *part-of-speech* *Tagset* *version 7*, also called *C7 Tagset*, is available in English corpora annotated with tools using CLAWS (Constituent Likelihood Automatic Word-tagging System). C7 Tagset developed by the University Centre for Computer Corpus Research on Language at Lancaster University was based on the Hidden Markov model to determine the likelihood of sentences and sequences of words in anticipating each POS label. It consists of 146 distinct tags (CLAWS7 [2022](#533412_2_En_3_Chapter.xhtml_CR8)).

### 3.5.2 Ambiguous in POS Tags

It may be the necessity of tagset databank against the dictionary to check out POS. A reason is that there are ambiguities in POS tags for many words:

1.  1.

    Noun-verb ambiguity.

    For example, record: [3.28] *records the lecture* vs [3.29] *play CD records.*

2.  2.

    Adjective-verb ambiguity.

    For example, perfect: [3.30] *a perfect plan* vs [3.31] *Jack perfects the invention*.

3.  3.

    Adjective-noun ambiguity.

    For example, complex: [3.32] *a complex case* vs [3.33] *a shopping complex*.

Table [3.7](#533412_2_En_3_Chapter.xhtml_Tab7) shows an ambiguous analysis of words in *Brown* *corpus* (DeRose [1988](#533412_2_En_3_Chapter.xhtml_CR9)). One tag refers to a word tagged with a single POS type; 2–7 tags refer to a word tagged with several POS types. For example, a 3 POS ambiguous tag for *green*: (a) [3.34] *color green* (noun), (b) [3.35] *a green apple* (adjective), and (c) [3.36] *the roof was greening with leaves* (verb). A 7 POS ambiguous tag for *still:* (a) *[3.37] the still status* (adjective), (b) [3.38] *the still of the night* (noun), (c) [3.39] *it was still snowing* (adverb), and (d) [3.40] *Her quiet words stilled the animal* (verb). (Note: As an exercise, find out the other three POS tag usages for *still.*) Overall, there is a total of 10.4% ambiguous word types often used in language in which over 40% of ambiguous words are easy to disambiguate.Table 3.7

Ambiguous analysis of words in *Brown* *Corpus*

| **Unambiguous (1 tag)** | **35,340** |
| 2 tags | 3760 |
| 3 tags | 264 |
| 4 tags | 61 |
| 5 tags | 12 |
| 6 tags | 2 |
| 7 tags | 1 |
| **Ambiguous (2–7 tags)** | **4100** |
| **Ambiguous %** | **10.40%** |

### 3.5.3 POS Tagging Using Knowledge

There are four methods to acquire knowledge from POS tagging: (1) dictionary, (2) morphological rules, (3) *N*-gram frequencies, and (4) structural relationships combination.

*Dictionary* is the basic method for tag usage, but it may not be fully reliable because there are ambiguous words meaning that the same word can have more than a single POS tagging in diverse scenarios.

*Morphological rules* are to identify well-known word shapes and patterns, for example, the inflection *-ed* for *past tense*, verb + *-ing* for *continuous form*, *-tion* for *noun description*, *-ly* for *adjective*, and capitalization such as *New York* for *proper noun*.

*N-gram* *frequencies* checking, also called *next word prediction*, for example, grammatic pattern *to ___*. When there is a *to*, if the next word is a *verb*, it must be in *present* and not *past tense*. If it is a *determiner*, the next word must be a *noun*.

*Structural relationships combination method* means to combine several methods to acquire tag information, for example, [3.41] *She barely heard the foghorns* *knelling* *her demise* vs. [3.42] The hunter’s horn sounded the final knell. If there is no understanding on what knell means, there is an -ing pattern to indicate that is a verb in continuous tense, and final is an adjective description to indicate that knell is likely a noun.

## 3.6 Approaches for POS Tagging

There are three basic approaches to POS Tagging: (1) *Rule-based*, (2) *Stochastic-based*, and (3) *Hybrid Tagging*.

### 3.6.1 Rule-Based Approach POS Tagging

*The rule-based approach* is a classical approach in linguistics (Sree and Thottempudi [2011](#533412_2_En_3_Chapter.xhtml_CR22)). The grammar knowledge learnt in primary schools is in fact grammatic rules, which means that the rule-based approach is the transfer of linguistic rule base usage into POS tagging.

It is a two-stage process: (1) dictionary consists of all possible POS tags for basic concepts of words as abovementioned and (2) words with more than single tag ambiguity applied handwritten or grammatic rules to assign the correct tag(s) according to surrounding words. The obtained rule sets directly affect tagging results accuracy. The lexicon is used initially for basic segmentation and tagging of the corpus, listing all possible lexical properties of the object, and combining rule-base with contextual information to disambiguate and retain the only suitable lexical properties.

The rule generation can be achieved by (1) hand creation and (2) training from a corpus with machine learning. The advantages of hand creation are that it is sensible and explainable to humans, but manual construction of rules is usually labor intensive. Also, if rules are described with too many details, the coverage of rules will be greatly reduced and difficult to adjust according to the actual situation. On the other hand, if rules are not based on contexts but rather on the lexical nature of rules, ambiguity may arise, that is, if the preceding of a word is an article, then the word must be a noun.

For example, consider [3.43] *a book*. *a* is an article as per possible tags that can be assigned directly, but *a book* can either be a noun or a verb. If considered *a book*, *a* is an article and follows the rules above, *book* should be a *noun* because the *article* is often followed by a *noun,* so a tag of *noun* is assigned to *book*. Word structures are often complex leading to more ambiguities and rules are required for differentiation.

### 3.6.2 Example of Rule-Based POS Tagging

*   Step 1: Assign each word with a list of possible tags based on a dictionary.

*   Step 2: Work out unknown and ambiguous words with two approaches: rules that specify what (1) *to do* and (2) *not to do*.

Figure [3.6](#533412_2_En_3_Chapter.xhtml_Fig6) shows a sample adverbial *that* rule (Jurafsky et al. [1999](#533412_2_En_3_Chapter.xhtml_CR15)):![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig6_HTML.png)

The image illustrates a rule for using the adverbial "that" in sentences. It provides a conditional structure: if certain grammatical conditions are met, such as the presence of adjectives, adverbs, or quantifiers, and specific sentence limitations, then non-adverbial tags should be eliminated. Otherwise, the adverbial form should be removed. Examples include "It isn't that odd" versus "I consider that a win" and "I hope that she is confident." The background is blue with white text.

Fig. 3.6

Sample rule for adverbial “*that*” rule

It showed that:

*   The first two statements of this rule verify the word *that* directly precedes a sentence/utterance’s final adjective, adverb, or quantifier.

*   For all other cases, the adverb reading is eliminated.

*   The last clause eliminates cases that are preceded by verbs like *consider* or *believe* which can take a noun and an adjective.

*   The logic behind this is to avoid tagging the following instance of *that* as an adverb such as [3.44] *It isn’t that odd*.

*   The other rule is used to verify if the previous word is a verb that expects a complement (like *think* or *hope*), and if *that* is followed by the beginning of a noun phrase, and a finite verb such as [3.45] *I consider that a win* or more complex structure such as [3.46] *I hope that she is confident.*

*Stochastic-based approach* (Dermatas and Kokkinakis [1995](#533412_2_En_3_Chapter.xhtml_CR10)) is different from *the rule-based approach* in which it is a supervised model using frequencies or probabilities of tags that appeared in the training corpus to assign a tag to a new word. This tagging method depends on tag occurrence statistics, that is, probability of the tags. Stochastic taggers are further categorized into two parts: (1) *word frequency* and (2) *tag sequence frequency* to determine a tag.

*Word frequency* is to identify the tag that has a notable occurrence of the word, for example, based on the counting from a corpus, the word *list* occurs ten times in which six times as a *noun* and four times as a *verb*, and the word *cloud* will always be assigned as a *noun* since it has a notable occurrence in the training corpus. Hence, a word frequency approach is not very reliable in certain scenarios.

*Tag sequence frequency*, also called *N*-gram approach, is assigned the best tag to a word evaluated by the probability of *N* previous words tags. Although it provides better outcomes than word frequency approach, it may be unable to provide accurately for some rare words and phrases.

*Stochastic POS tag model* allows features to be non-independent and the addition of various granularities features. Hidden Markov Model (HMM) Tagger is a common stochastic-based approach, its Maximum Entropy Markov Model (MEMM) (Huang and Zhang [2009](#533412_2_En_3_Chapter.xhtml_CR14)) is a stochastic POS tagging model that determine an exponential algorithm for each state as the conditional probability of the next state given the current state, which has the advantages of a stochastic POS tagging model. However, it also suffers from label bias problems. Unlike MEMM model, the Conditional Random Field (CRF) model adopts only one model as the joint probability of the entire label sequence given the observations sequence. Lafferty et al. ([2001](#533412_2_En_3_Chapter.xhtml_CR17)) verified that this model can effectively solve the tagging bias problems.

### 3.6.3 Example of Stochastic-Based POS Tagging

Let’s use *HMM Tagger* as example. The rationale of the *HMM tagger* is applying *N*-gram frequencies to determine the best tag for a given word, like the same concept to investigate *N*-gram with *Markov Chain*. Mathematically, all is needed to maximize the conditional probability. The conditional probability *w*[*i*] is tag *t*[*i*] in the context given *w*[*i*] by![$$ P\left({t}_i\;\mathrm{in}\ \mathrm{context}|{w}_i\right)=\frac{P\left({w}_i|{t}_i\;\mathrm{in}\ \mathrm{context}\right)P\left({t}_i\;\mathrm{in}\ \mathrm{context}\right)}{P\left({w}_i\right)} $$](images/533412_2_En_3_Chapter/533412_2_En_3_Chapter_TeX_Equ1.png)(3.1)In other words, given a sentence/utterance or word sequence, HMM taggers select tag sequence that maximizes the following formula given by:![$$ P\left(\mathrm{word}|\mathrm{tag}\right)\ast P\left(\mathrm{tag}|\mathrm{previous}\;n\;\mathrm{tags}\right) $$](images/533412_2_En_3_Chapter/533412_2_En_3_Chapter_TeX_Equ2.png)(3.2)For bigram-HMM tagger, select tag *t*[*i*] for *w*[*i*], that is most probable given the previous tag *t*[*i*−1], and the current word *w*[*i*] in this equation by:![$$ {t}_i={}_{j\kern2.33em }{}^{\mathrm{argmax}}P\left({t}_j|,{t}_{i-1}|,{w}_i\right) $$](images/533412_2_En_3_Chapter/533412_2_En_3_Chapter_TeX_Equ3.png)(3.3)By simplifying Markov assumptions, the previous equation is applied to give a basic HMM equation for a single tag as follows:![$$ {t}_i={}_{j\kern2.33em }{}^{\mathrm{argmax}}P\left({t}_j|{t}_{i-1}\right)P\left({w}_i|{t}_j\right) $$](images/533412_2_En_3_Chapter/533412_2_En_3_Chapter_TeX_Equ4.png)(3.4)

### 3.6.4 Hybrid Approach for POS Tagging Using Brill’s Taggers

*Hybrid approach* is the integration of rule-based and stochastic with high-level methods including neural networks such as *LSTM* and other machine learning related methods often applied in NLP nowadays. Let’s study an important hybrid approach for POS Tagging—*Transformation-based tagging*, also called *Brill’s Taggers* invented by Dr. Eric Brill in 1995 (Brill [1995](#533412_2_En_3_Chapter.xhtml_CR4)). It is a direct *Transformation-Based Learning (TBL)* implementation based on the integration of these two approaches.

### 3.6.5 What Is Transformation-Based Learning?

There are five steps in TBL by comparison to analog of oil painting with a *layering-and-refinement* approach.

1.  1.

    Start with a background *theme* such as sky or household background.

2.  2.

    Paint the background first, for example, if sky is the background scheme, paint clouds over it.

3.  3.

    Paint the *main theme* or *object* over the background, for example, landscape, birds.

4.  4.

    Refine the *main theme* or *object* over the background to make it more precise, for example, paint a landscape, add trees and animals layer-by-layer.

5.  5.

    Further refine *objects* or the *main theme* until perfect, for example, apply a layering process or refinement for every single tree and animal (Fig. [3.7](#533412_2_En_3_Chapter.xhtml_Fig7)).

![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig7_HTML.jpg)

A woman in a blue sweater is painting sunflowers on a canvas placed on an easel. She holds a palette with various colors in one hand and a paintbrush in the other, against a yellow background.

Fig. 3.7

Oil painting analog to Brill’s Tagger transformation technique (Tuchong [2022](#533412_2_En_3_Chapter.xhtml_CR24))

### 3.6.6 Hybrid POS Tagging: Brill’s Tagger

*Brill’s Tagger* is a type of hybrid TBL. Hybrid refers to integrate *rule-based* and *stochastic-based* methods in Brill’s algorithm.

*   Rule 1: Label each word of the tag that is mostly likely given on contextual information, for example.![$$ \mathrm{Race}:P\left(\mathrm{NN}\;|\mathrm{race}\right)=0.98;\kern1.6em P\left(\mathrm{VB}\;|\mathrm{race}\right)=0.02 $$](images/533412_2_En_3_Chapter/533412_2_En_3_Chapter_TeX_Equa.png)
*   Rule 2: Apply the transformation rule based on the context established.

Example:

*   *Race: change NN to VB when the previous tag is TO*.

*   [3.47] *Secretariat is expected to race tomorrow*.—change tag *race* from NN to VB.

*   [3.48] *The race is already over*. —no change, *race* remains as NN.

For [3.47] *race* has a higher probability of a *noun*, it will be treated as such by applying rule 1 initially. However, when there is a *verb* prior *to*, it should apply rule 2 to change into a *verb* instead of a *noun* according to grammatical rules.

For [3.48] *race* again has a high probability of being a noun but due to the grammatical rule being invalid, it remains as a *noun*. Thus, TBL is often applied to identify stochastic probabilities of tag frequencies for initial guesswork followed by grammatic rules for refinement.

### 3.6.7 Learning Brill’s Tagger Transformations

There are three stages to learn *Brill’s tagger* transformations:

1.  1.

    Label every word with its best tag with the stochastic method,

2.  2.

    Examine every possible transformation to select one with the most improved tagging and,

3.  3.

    Retag data according to tagging rules.

These three stages are repetitive until a stopping criterion with no more rules to apply. TBL output is an ordered list of transformations that constitute a POS tagging procedure to a new corpus. The sample rules of Brill’s TBL model are shown in Fig. [3.8](#533412_2_En_3_Chapter.xhtml_Fig8) (Jurafsky et al. [1999](#533412_2_En_3_Chapter.xhtml_CR15)).![](images/533412_2_En_3_Chapter/533412_2_En_3_Fig8_HTML.png)

Text on a blue background lists conditions for tagging words as "z" or "w." It includes phrases like "The preceding (following) word is tagged z" and "The preceding word is tagged z and the following word is tagged w." The text explores different scenarios for tagging words based on their position relative to each other.

Fig. 3.8

Sample rules used in Brill’s TBL scheme

Many NLP applications have adopted the *Brill’s model* because it is a good combination of *rule-based models* (which provide detailed refinement) and *stochastic models* (which provide efficient tagging solutions). In addition, the *Brill’s model* can be easily implemented in both the *world domain* and the *knowledge domain* (such as medical knowledge domain), which may have specific rules or terminology for the corpus.

## 3.7 Taggers Evaluations

There are several considerations when *POS taggers* are implemented (Padro and Marquez [1998](#533412_2_En_3_Chapter.xhtml_CR20)):

1.  1.

    Evaluate algorithm adequacy.

2.  2.

    Identify error’s origin.

3.  3.

    Repair and solve.

A *confusion matrix* suggests that current taggers face major problems:

1.  1.

    Noun-single or mass vs. proper noun-singular vs. adjective (NN vs. NNP vs. JJ). These are hard to distinguish as proper nouns is crucial for information extraction, retrieval, and machine translation for different languages that have diverse tagging algorithms or classification schemes.

2.  2.

    Adverb vs. adverb vs. preposition-sub-conjunction (RP vs. RB vs. IN). All of these can appear in satellite sequences following a verb immediately.

3.  3.

    Verb-base form vs. verb-past participle vs. adjective (VB vs. VBN vs. JJ). They are crucial to distinguish for partial parsing, i.e., participles to identify passives and to label the edges of noun phrases correctly.

The confusion matrix from HMM error analysis of *The Adventures of Sherlock Holmes* (Doyle [2019](#533412_2_En_3_Chapter.xhtml_CR11)) is shown in Table [3.8](#533412_2_En_3_Chapter.xhtml_Tab8). For example, the mis-tagging of (1) NN by JJ is 7.56%, (2) NNP by NN is 5.23%, and (3) JJ by NN is 4.35%. Hence, mistaking NN by JJ occurred more often than JJ by NN in English texts but it may vary in other foreign languages.Table 3.8

Confusion matrix from HMM of *The Adventures of Sherlock Holmes*

|   | IN | JJ | NN | NNP | RB | VBD | VBN |
| --- | --- | --- | --- | --- | --- | --- | --- |
| IN |   | 0.18 |   |   | 0.56 |   |   |
| JJ | 0.32 |   | 4.35 | 3.21 | 2.25 | 0.31 | 2.54 |
| NN |   | 7.56 |   |   |   |   | 0.35 |
| NNP | 0.31 | 3.12 | 5.23 |   | 0.15 |   |   |
| RB | 2.45 | 3.21 | 0.43 |   |   |   |   |
| VBD |   | 0.56 | 0.52 |   |   |   | 4.31 |
| VBN |   | 3.21 |   |   |   | 2.12 |   |

### 3.7.1 How Good Is an POS Tagging Algorithm?

A satisfactory POS tagging algorithm depends on the maximum performance it can achieve. It must be realistic and of course the higher the better, but there are limits. For example, a *POS tagging system* has more than 90% accuracy should be considered satisfactory. But how can we define *satisfactory*? For example, (1) it is satisfactory for a voice dialogue system to give the correct meaning to user input 97% of the time, because ambiguity often occurs in noisy backgrounds and incorrect pronunciation or (2) it is satisfactory for an OCR system to correctly determine the word 97% of the time. So, it depends on the scenario, environment, complexity, domain problem, and application to be implemented.

Exercises

1.  3.1

    What is Part-of-Speech (POS)? How is it critical for NLP systems/applications implementation?

2.  3.2

    State and explain NINE basic types of POS in the English Language. For each POS type, give an example for illustration.

3.  3.3

    What is POS Tagging in NLP? How is it important to NLP systems/applications implementation? Give two examples of NLP systems/applications for illustration.

4.  3.4

    State and explain THREE types of POS Tagging methods in NLP.

5.  3.5

    What is PENN Treebank tagset? Perform POS Tagging for the following sentences/utterances using the PENN Treebank tagset.

    *[3.47]* *POS tagging* *is a very interesting topic*.

    *[3.48] It is not difficult to learn PENN Treebank tagset provided that we have sufficient examples*.

6.  3.6

    What is *Natural Language Understanding* *(NLU)*? State and explain FIVE major components of NLU in NLP.

7.  3.7

    Why *semantic meaning* is an important factor in POS tagging? Give two examples to support your answer.

8.  3.8

    What is *ambiguous* in POS tags? Give two examples of words with three and four ambiguous POS tags.

9.  3.9

    What is the rule-based approach in POS tagging? Give an example of the POS tagging rule to illustrate how it works.

10.  3.10

    What is a stochastic-based approach in POS tagging? Give an example to explain how *word frequency* and *tag sequence frequency* are applied for POS tagging.

11.  3.11

    State and explain transformation-based learning (TBL). Give an example to support your answer.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_4](https://doi.org/10.1007/978-981-96-3208-4_4)

# 4. Syntax and Parsing

Raymond Lee^([1](#533412_2_En_4_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 4.1 Introduction and Motivation

This chapter will explore *syntax analysis* and introduce different types of *constituents* in the English language followed by the main concept of *context-free grammar* *(CFG)* and *CFG parsing*. We will also study major parsing techniques including *lexical* and *probabilistic parsing* with examples.

Linguistic and grammatical aspects are addressed in NLP to identify patterns that govern the creation of language sentences like English. They include the investigation of *Part-of-Speech* *(POS)* mentioned in Chap. [3](#533412_2_En_3_Chapter.xhtml), and *grammatic rules* to create sentences or utterances with *syntactic rules*. These syntactic rules relied on effective computational procedures such as *rule-based*, *stochastic-based*, techniques and machine learning to deal with language syntax (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Gorrell [2006](#533412_2_En_4_Chapter.xhtml_CR9)).

Another motivation is to study syntax and parsing methods or algorithms so that they can fall into an automatic system like forming a parser to understand syntactic structure during the construction process. Figure [4.1](#533412_2_En_4_Chapter.xhtml_Fig1) illustrates the relationship between grammar, syntax, and the corresponding parse tree of a sentence/utterance with four tokens: *Tom pushed the car*. Syntax-level analysis is to analyze the structure and the relationship between tokens to create a parse tree accordingly.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig1_HTML.png)

The image is divided into two sections labeled "Grammar" and "Syntax" against a colorful gradient background. The "Grammar" section features a word cloud with terms like "nouns," "adjectives," "tenses," and "affirmative." The "Syntax" section displays a sentence structure tree diagram for "Tom pushed the car," breaking it down into "noun phrase" and "verb phrase," with further divisions into "noun," "verb," and "determiner."

Fig. 4.1

Grammar, syntax, and parse tree

## 4.2 Syntax Analysis

### 4.2.1 What Is Syntax

*Syntax* refers to the set of rules that govern how groups of words are combined to form phrases, clauses, and sentences or utterances in linguistics (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_2_En_4_Chapter.xhtml_CR4)). The term *syntax* is derived from the Greek word *σύνταξη*, which means *arrangement of words*.

*Syntax* provides a structured and organized way to create meaningful phrases and sentences. It is an essential tool in technical writing and sentence construction. The fact is all native speakers learn proper syntax from their mother languages by nature. The complex sentences by a writer or speaker create formal or informal level, or phrases and clauses presentation to audiences. *Syntax* can be defined as the correct arrangement of word tokens in written or spoken sentences and utterances, enabling computer systems to process these tokens without requiring an understanding of their precise meaning from an NLP perspective.

### 4.2.2 Syntactic Rules

POS in English often follows patterns order in sentences and clauses (Khanam [2022](#533412_2_En_4_Chapter.xhtml_CR11); Jurafsky et al. [1999](#533412_2_En_4_Chapter.xhtml_CR12)). For instance, *compound sentences* are combined by conjunctions like *and, or, with* or multiple adjectives transformation of the same noun based on order(s) according to their classes, for example, [4.1] *The big black dog*.

*Syntactic rules* also described to assist language parts make sense. For example, sentences/utterances in English usually begin with a subject followed by a *predicate* (i.e. a verb in the simplest form) and an object or a complement to show what’s acted upon, for example, [4.2] *Jack chased the dog* is a typical sentence with a *subject-verb-object* pattern of syntactic rule in English. However, [4.3] *Jack quickly chased the dog at lush green field* contains adverbs and adjectives to take their places in front of the sentence transformation *(quickly chased, lush green field)* with informative description.

### 4.2.3 Common Syntactic Patterns

There are seven common syntactic patterns:

1.  1.

    Subject → Verb

    For example, [4.4] *The cat meowed.*

    This *syntactic pattern* is a standardized pattern containing only minimum subject and verb requirements. The topic always comes first in usual situations.

2.  2.

    Subject → Verb → Direct Object.

    For example, [4.5] *The cat plays the ball.*

    When the verb is *transitive* with a *direct object*, the direct object usually goes after the verb in this syntactic pattern.

3.  3.

    Subject → Verb → Subject Complement.

    For example, [4.6] *The cat is playful.*

    *Subject complement* usually goes after the verb in this syntactic pattern. Linking verbs such as *be, is, like,* or *seem* are usually used with subject complement.

4.  4.

    Subject → Verb → Adverbial Complement.

    For example, [4.7] *The cat paced slowly.*

    *Adverbial complement* usually goes after the verb like the previous case (3).

5.  5.

    Subject → Verb → Indirect Object → Direct Object

    For example, [4.8] *The cat gave me the ball.*

    This *syntactic pattern* contains *direct* and *indirect objects*. The direct object usually goes after the indirect object and the indirect object usually goes right after the verb. For example, [4.8] can be rephrased as [4.9] *The cat gave the ball to me*.

6.  6.

    Subject → Verb → Direct Object → Direct Complement

    For example, [4.10] *The cat made the ball dirty.*

    *Object complement* usually goes after the direct object and the direct object is usually followed by a verb in this syntactic pattern.

7.  7.

    Subject → Verb → Direct Object → Adverbial Complement

    For example, [4.11] *The cat perked its ears up.*

    *up* is the *adverbial complement* to describe how the cat behaves. *Direct complement* is replaced by *adverbial complement* like in the previous case (6).

The main purpose of syntactic parsing is a study to formulate rules with POS tags to perform automatic, or semi-automatic *sentence parsing*.

### 4.2.4 Importance of Syntax and Parsing in NLP

There are five major components in *Natural Language Understanding (NLU)* as shown in Fig. [4.2](#533412_2_En_4_Chapter.xhtml_Fig2). Among these, the *syntax* and *parsing* components play central roles in linking natural language with its *syntactic structure* before understanding its *semantic* or *embedded (pragmatic) meanings* in NLP (Allen [1994](#533412_2_En_4_Chapter.xhtml_CR2); Eisenstein [2019](#533412_2_En_4_Chapter.xhtml_CR7)). These components form the first layer of analysis to determine whether sentences or utterances are logically sound. In other words, if a sentence or utterance contains a syntactic error, such as *Jack buys (buys what?),* it will be nonsensical, making it impossible to proceed to *semantic analysis*.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig2_HTML.png)

Flowchart depicting stages of natural language processing: Morphology, POS Tagging, Syntax, Semantics, and Discourse Integration, connected by arrows indicating progression.

Fig. 4.2

Major components in NLU

*Syntax* and *parsing* are sole processes beneficial to:

1.  1.

    Check grammar by word-processing applications such as Microsoft Word.

2.  2.

    Speech recognizer at human speech real-time syntactic level in noisy environment.

It has significance in high-level NLP applications such as machine translation and Q&A chatbot systems.

## 4.3 Types of Constituents in Sentences

### 4.3.1 What Is Constituent?

A *constituent* is considered as the linguistic component of a language (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_2_En_4_Chapter.xhtml_CR4)). For example, words or phrases that combine into a sentence or utterance are constituents. It can be a word, morpheme, clause, or phrase. *Parsing* is a kind of sentence analysis to identify the subject or predicate with different POS, and parse sentences/utterances into corresponding constituents e.g. There are several ways to describe the cat in Fig. [4.3](#533412_2_En_4_Chapter.xhtml_Fig3).

*   [4.12] *The milky cat with long tail (as a* *constituent* *of a clause) is meowing*.

![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig3_HTML.jpg)

A white cat sitting against a black background, winking with one eye and mouth open as if meowing or surprised.

Fig. 4.3

The milky cat with long tail is meowing (Tuchong [2022](#533412_2_En_4_Chapter.xhtml_CR13))

A single pronoun *it* to replace the identified constituent. This makes sense as it described the milky cat with long tail is meowing, *it is meowing*, or a name to the cat *Coco*, like:

*   [4.13] *Coco is meowing* or

*   [4.14] *Coco with long tail is meowing*

which means a word or phrase form can be replaced by a simple token, or complex constituents with additional description:

*   [4.15] *The milky cat with long tail is meowing in the late afternoon.*

*   [4.16] *The milky cat with long tail is meowing the late afternoon while Jack* is asleep.

Constituents can also be a *time unit* with usage variations instead of an object unit in noun phrase (NP), they are syntactically acceptable, but some are not:

*   [4.17] *Jane wants to go to Greece* *late this winter.*

*   [4.18] *Late this winter* *Jane wants to go to Greece.*

*   [4.19] *Jane wants* *late this winter* *to go to Greece.*

It makes sense wherever the location of *late this winter* as it is a constituent describing a particular time in syntax, but there are syntactic errors as below:

*   [4.20] *Late* *Jane wants to go to Greece* *this winter.*

*   – Cannot separate time unit into two parts.

*   [4.21] *Jane wants* *late* *to go to Greece* *this winter.*

*   – Senseless meaning

*   [4.22] *The* *late this winter* *Jane wants to Greece.*

*   – Incorrect syntactic pattern

### 4.3.2 Kinds of Constituents

Constituents are present in every sentence, phrase, and clause. In other words, each sentence is formed by combining these elements into meaningful constructions or utterances (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_2_En_4_Chapter.xhtml_CR4)). The commonly used constituent types include (1) *noun-phrase*, (2) *verb-phrase*, and (3) *preposition-phrase*. For instance:

*   [4.23] *My cat Coco scratches the UPS courier on the table.*

*   – These constituents are made up of noun phrase (*my cat Coco*), predicate, and verb phrase *(scratches the UPS courier on the table)*.

#### 4.3.2.1 Noun Phrase (NP)

A noun phrase (NP) consists of a noun and its modifiers. Modifiers that precede the noun include adjectives, articles, participles, possessive nouns, and possessive pronouns, while those that follow the noun include adjective clauses, participial phrases, and prepositional phrases. For example, in [4.23] *My cat Coco* is an NP consisting of determiner (DT) *My* + noun (NN) *cat* + proper noun (NNP) *Coco*.

There are other NPs appear as objects of prepositions or objects of verbs:

*   [4.24] *The milky cat with long tail* *is meowing.*

*   [4.25] *Very few cats* *wore a collar.*

*   [4.26] *The long tail* *is brought to room.*

*   [4.27] *Many places* *hear meowing.*

*   [4.28] *A cat with a long tail and a collar* *is meowing.*

*   [4.29] *Jane* *saw so many cats in the room.*

#### 4.3.2.2 Verb Phrase (VP)

A *Verb Phrase* *(VP)* consists of a main verb accompanied by linking verbs or modifiers that function as the verb of the sentence. Modifiers in a VP are words that can alter, specify, limit, or elaborate on the main verb. They typically include auxiliary verbs such as “is,” “has,” “am,” and “are,” which work in conjunction with the main verb. The main verb in a VP conveys information about the event or activity being discussed, while the auxiliary verbs provide additional meaning by indicating the tense or aspect of the phrase.

There are nine common VP types:

1.  1.

    Singular main verb.

    [4.30] *Jack catches a deer.*

2.  2.

    Auxiliary verb (to be) + main verb -ing form

    When the main verb is used in *-ing* form, e.g., *walking, talking*, it expresses a continuous aspect to show whether is in the past, present, or future.

    [4.31] *Jack is singing.*

3.  3.

    Auxiliary verb (have) + main verb (past participle form).

    When the verb *to have* (i.e., have, has, had) and the main verb in past participle form.

    [4.32] *Jack has broken the vase.*

4.  4.

    Modal verb + main verb.

    When a modal verb is combinedly used with a main verb, it includes things such as possibility, probability, ability, permission, and obligation. Examples of modal words include *must, shall, will, should, would, can, could, may and might*.

    [4.33] *Jack will leave.*

5.  5.

    Auxiliary verb (have + been) + main verb (-ing form).

    When both continuous and perfect aspects are expressed, the continuous aspect comes from *-ing* verb and the perfect aspect comes from the auxiliary verb *have been.*

    [4.34] *Jack has been washing the car.*

6.  6.

    Auxiliary verb (to be) + main verb (past participle form).

    When a verb *to be* is combined with the main verb in past participle form to express a passive voice. The passive voice is used to indicate an action is happening to the subject of a sentence than the subject performing the action.

    [4.35] *The lunch was served.*

7.  7.

    Negative and interrogative verb phrases.

    VP gets separated when sentences have a negative or interrogative nature.

    [4.36] *Jack is not answering the exam questions.*

8.  8.

    Emphasize verb phrases.

    Use auxiliary verbs, for example, *do, does, did* to emphasize a sentence.

    [4.37] *Jack did enjoy the vacation.*

9.  9.

    Composite VP.

    When it consists of other VP or NP.

    [4.38] *My cat Coco scratches the UPS courier on the table.*

     *– scratch* is the main verb in VP to describe an action/event that happens to object *UPS courier*, *on the table* is auxiliary information to further explain the event. It still makes sense with/without it. It includes *scratch* VP + *UPS courier* NP + *on the table* PP.

### 4.3.3 Complexity on Simple Constituents

Single-word constituents are parts of speech (POS) discussed in Chap. [3](#533412_2_En_3_Chapter.xhtml), where the types of single-word constituents vary based on tagset sizes. Additionally, there are several complex design considerations:

*   [4.39] *Jane bought the* *big red* *handbag* ☑ vs.

*   [4.40] *Jane bought the* *red big* *handbag* ☒

Although there are two parts of speech that can be syntactically correct, such as the placement of “red” before “big,” the arrangement can result in incorrect syntax. Additionally, there may be incomplete simple constituent types.

*   [4.41] *The cat with a long tail meowing a collar.* ☒

*   *–* Doesn’t make sense although NP is correct, *collar* is an incorrect description.

*   [4.42] *Jane imagined a cat with a long tail.* ☑

*   [4.43] *Jane decided to go.* ☑

*   *–* Both make sense without further description in syntactic structure.

*   [4.44] *Jane decided a cat with a long tail.* ☒

*   *–* Doesn’t make sense again in syntactic correctness.

*   [4.45] *Jane decided a cat with a long tail should be her next pet.* ☑

*   *–* Syntactic correct although the sentence structure is slightly complex.

*   [4.46] *Jane gave Lily some food.* ☑

*   *–* Syntactic correct although most of the time it describes food.

*   [4.47] *Jane decided Lily some food.* ☒

*   *–* Although the syntactic structure is the same, they have different designs to further describe food types and purposes.

### 4.3.4 Verb Phrase Subcategorization

There is a universal pattern or structure for classifying verbs in verb phrases (VPs). Subcategories reflect the ability of lexical items (typically verbs) to recognize the existence and types of syntactic arguments they can co-occur within linguistics (Brown and Miller [2020](#533412_2_En_4_Chapter.xhtml_CR4); Gorrell [2006](#533412_2_En_4_Chapter.xhtml_CR9)). While traditional English grammar classifies verbs into transitive and intransitive subcategories, modern English grammars identify more than 100 subcategories. Subcategorization frames can be viewed as a set of rules that generate syntactic structures from the base form. Five major frame rules are illustrated in Table [4.1](#533412_2_En_4_Chapter.xhtml_Tab1).

1.  1.

    VP with a single verb as member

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

    [4.53] *This ingredient can* *make six muffins depending on size*

    (VP → VB + PP + NP)

5.  5.

    Verbal phrase requires a noun phrase (NP) as a specifier (VS), as a complement (VC) and a prepositional phrase headed by *to* as a complement (VC)—ditransitive verbs:

    [4.54] *Do you* *mean that I need to attend the exam?* (VP-VB + S)

Table 4.1

Examples of verbs with different frames of subcategorization in VP syntax

| Frame rule | Description | Examples |
| --- | --- | --- |
| ϕ | VP with single verb as member | talk, sleep, eat, laugh, etc. |
| VS(NP) | The verbal phrase requires a noun phrase (NP) as a specifier (VS)—intransitive verbs | find, see, leave, get, etc. |
| VS(NP)VC(NP) | The verbal phrase requires a noun phrase (NP) as a specifier (VS) and a noun phrase (NP) as a complement (VC) (direct transitive verbs)—direct transitive verbs | show, make, read, write, etc. |
| VS(NP)VC(PH([on])) | The verbal phrase requires a noun phrase (NP) as a specifier (VS) and a prepositional phrase (PP) headed by “on” as a complement (VC)—indirect transitive verbs governing “on” | depend, insist, operate, suggest etc. |
| VS(NP)VC(NP)VC(PH([to])) | The verbal phrase requires a noun phrase as a specifier (VS), a noun phrase as a complement (VC), and a prepositional phrase headed by “to” as a complement (VC)—ditransitive verbs | give, mean, think, etc. |

### 4.3.5 The Role of Lexicon in Parsing

A *lexicon* is the vocabulary of a language or a specific field of knowledge, such as medicine or computer science (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_2_En_4_Chapter.xhtml_CR4)). It serves as an inventory of lexemes in linguistics. The term “lexicon” is derived from the Greek word *λεξικόν*, which means “of or for words.”

Linguists believe that all human languages are composed of two major components: (1) *lexicon* as the list of a language’s words and vocabulary and (2) *grammar* as the set of rules to allow word combinations into meaningful sentences.

Items within a lexicon are called *lexemes*, and groups of lexemes are called *lemmas*, often used to describe the size of a lexicon.

*Lexical analysis* is the process to understand what words mean, intuit contexts, and note the relationship of one word to others. It analyses and converts the sequence of words into a list of lexical tokens. A program that performs such lexical analysis is called *tokenizer*, *lexer,* or *scanner*. A lexer is combined with a parser generally to analyze the syntax of sentences, texts, or dialogues.

The roles of lexicon in parsing are to:

1.  1.

    Treat as the starting point for POS tagging.

2.  2.

    Provide extra information such as subcategorization with frames and syntactic rules.

For verbs, lexicon refers to several types of subcategorizations such as *think* versus *laugh.*

For adjectives:

*   [4.55] *Jack is angry with Sophia* vs. [4.56] *Jack is angry at Sophia*.

*   [4.57] *Jack is mad at Sophia* vs. [4.58] *Jack is mad with Sophia.* ☒

There are patterns and rules. Both are correct for [4.55] and [4.56], but for the verb *mad*, [4.57] is correct while incorrect for [4.58] which means subcategorization is acceptable for some pattern but not only on syntax.

For nouns: [4.59] *Janet has a passion for classical music* vs. [4.60] *Janet has an interest in classical music*.

They have different patterns of syntactic rules.

### 4.3.6 Recursion in Grammar Rules

English sentences can be structurally complex. A concise sentence typically consists of a limited set of constituent types, such as NP (Noun Phrase), VP (Verb Phrase), and PP (Prepositional Phrase), which can recursively combine to form more intricate structures according to specific grammatical rules.

*   S → NP VP [4.61] *My good friend Jack buys a flat.*

*   VP → V NP [4.62] *buys a flat.*

*   NP → NP PP [4.63] *My good friend.*

*   NP → NP S [4.64] *The boy who come early today won the game.*

*   PP → prep NP [4.65] *The cupcake with sprinkles is yours*.

## 4.4 Context-Free Grammar (CFG)

### 4.4.1 What Is Context Free Language (CFL)?

*Context-free language (CFL)* is a superset of *Regular Language* *(RL)* generated by *context-free grammar* *(CFG)* which means every RL is a CFL but not all CFL is a RL (Eisenstein [2019](#533412_2_En_4_Chapter.xhtml_CR7); Jurafsky et al. [1999](#533412_2_En_4_Chapter.xhtml_CR12)). In short, CFL is:

1.  1.

    Recursively enumerable language as a superset of language model.

2.  2.

    Context-sensitive language, a subset of recursively enumerable language.

3.  3.

    Subsets of context-sensitive language.

The four levels of human language are shown in Fig. [4.4](#533412_2_En_4_Chapter.xhtml_Fig4).![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig4_HTML.png)

A Venn diagram illustrating the hierarchy of formal languages in the Chomsky hierarchy. The smallest oval represents "regular" languages, enclosed by a larger oval for "context-free" languages. This is further enclosed by an oval for "context-sensitive" languages, and the largest oval represents "recursively enumerable" languages. Each category is nested within the next, showing the inclusion relationship among them.

Fig. 4.4

Level of languages

The set of all Context-Free Languages (CFLs) is identical to the set of languages accepted by pushdown automata, and regular languages (RL) form a subset of CFLs. An input language is accepted by a computational model if it passes through the model and ends in an acceptable final state. Most arithmetic expressions generated by a Context-Free Grammar (CFG) are CFLs.

A CFL is closed under specific operations, meaning that applying these operations to a CFL results in another CFL. These operations include *union, concatenation, Kleene closure, substitution, prefix, cycle, reversal, quotient, intersection*, *difference with RL, and homomorphism*. CFLs and CFGs play a significant role in both NLP and computer language design in computer science and linguistics.

### 4.4.2 What Is Context Free Grammar (CFG)?

CFG is to describe CFL as a set of *recursive rules* for generating string patterns, because the application of production rules in grammar is *context-independent*, meaning they do not depend on other symbols with the rules (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Brown and Miller [2020](#533412_2_En_4_Chapter.xhtml_CR4)).

CFG is commonly applied in linguists and compiler design to describe programming languages and parsers that can be created automatically.

### 4.4.3 Major Components of CFG

CFG consists of four major components (Bender [2013](#533412_2_En_4_Chapter.xhtml_CR3); Jurafsky et al. [1999](#533412_2_En_4_Chapter.xhtml_CR12)):

1.  1.

    A set of non-terminal symbols N are placeholders for patterns of terminal symbols created by nonterminal symbols. These symbols are usually located at the LHS (left-hand-side) of production rules (P). The strings generated by CFG usually consist of symbols only from nonterminal symbols.

2.  2.

    A set of terminal symbols *Σ* (disjoint from N) are characters appear in strings generated by grammar. Terminal symbols usually located only at RHS (right-hand-side) of production rules (P).

3.  3.

    A set of production rules *P*: *A → α*,where *A* is a non-terminal symbol and *α* is a string of symbols from the infinite set of strings (*Σ* ∪ N).

4.  4.

    The designated start symbol *S* is a start symbol of the sentence/utterance.

*Σ* is a set of POS and N is the set of constituent types, that is, NP, VP, and PP mentioned in Chap. [3](#533412_2_En_3_Chapter.xhtml) and previous section, respectively.

### 4.4.4 Derivations Using CFG

The standard formulation of CFG is given by:

Assume *L*[G] generated by grammar G is a set of strings composed of terminal symbols, which is generated from *S*:![$$ {L}_{\mathrm{G}}=\left\{w\;|\;w\;\mathrm{is}\ \mathrm{in}\;{\varSigma}^{\ast}\;\mathrm{and}\;S\Rightarrow w\right\} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ1.png)(4.1)Let *Σ* be the set of POS, so CFG in ([4.1](#533412_2_En_4_Chapter.xhtml_Equ1)) can create grammar like this:![$$ \mathrm{N}\;\mathrm{V}\;\det\;\mathrm{N} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ2.png)(4.2)The definition of CFG is given by:![$$ {L}_{\mathrm{G}}=\left\{\begin{array}{l}s \mid w\;\mathrm{is}\ \mathrm{in}\;{\varSigma}^{\ast}\;\mathrm{and}\;S\Rightarrow w\;\mathrm{and}\;s\;\mathrm{can}\;\mathrm{be}\;\mathrm{derived}\ \mathrm{from}\;w\;\mathrm{by}\;\\ {}\mathrm{substituting}\ \mathrm{words}\ \mathrm{for}\;\mathrm{POS}\;\mathrm{as}\;\mathrm{licensed}\;\mathrm{by}\;\mathrm{the}\ \mathrm{lexicon}\end{array}\right\} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ3.png)(4.3)Based on this definition can generate numerous productions like this format:![$$ \mathrm{S}\to \mathrm{NP}\;\mathrm{VP} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ4.png)(4.4)Equation [4.4](#533412_2_En_4_Chapter.xhtml_Equ4) is the most basic grammar rule where a sentence is generated from an NP and a VP that can be further decomposed recursively as shown in Fig. [4.5](#533412_2_En_4_Chapter.xhtml_Fig5).![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig5_HTML.png)

The image shows a context-free grammar (CFG) production rule and a parse tree. The CFG rules are: S → NP VP, NP → Name, NP → Det N, and VP → V NP. The parse tree illustrates the sentence "Jane plays the piano," breaking it down into its grammatical components: S (sentence) splits into NP (noun phrase) and VP (verb phrase). NP consists of "Name" which is "Jane." VP splits into V (verb) "plays" and another NP. This NP consists of Det (determiner) "the" and N (noun) "piano."

Fig. 4.5

CFG rules and corresponding parse tree for sentence [4.66] *Jane plays the piano*

It shows CFG rules and its corresponding parse tree for sentence/utterance [4.66] *Jane plays the piano*. There are four tokens in this sentence/utterance to form a well-defined syntactic structure generated by NP and VP. NP can be designated to a name pointed to token *Jane*, and for VP, is decomposed into a verb or NP as shown in four production rules shown in the top left corner of Fig. [4.5](#533412_2_En_4_Chapter.xhtml_Fig5). In this case, the verb is pointed to *plays,* NP can be decomposed into a determiner and a noun pointed to *the* and *piano*, respectively.

## 4.5 CFG Parsing

There are three CFG parsing levels: (1) morphological, (2) phonological, and (3) syntactic (Grune and Jacob [2007](#533412_2_En_4_Chapter.xhtml_CR10); Jurafsky et al. [1999](#533412_2_En_4_Chapter.xhtml_CR12)).

### 4.5.1 Morphological Parsing

*Morphological parsing* is the initial level to determine the morphemes of a word being constructed. For example, a morphological parser can reveal that the word *mice* is the plural form of the noun stem *mouse*, while *cats* are the plural form of the noun stem *cat*. Given the string *cats* as input, the morphological parser will interpret *cats* as *cat* N PL. By using FSA (Finite State Automata), FST (Finite State Transducer), a morphological parser can produce an output with their stems and modifiers.

Originally, FST was generated by algorithmic parsing of word sources such as a complete dictionary with modifier markups but can be realized by recurrent neural networks with training corpus upon advancement in machine learning and artificial neural networks.

### 4.5.2 Phonological Parsing

*Phonological parsing* is the second level using the sounds of a language, that is, phonemes to process sentences or utterances (Wagner and Torgesen [1987](#533412_2_En_4_Chapter.xhtml_CR14)).

Phonological processing includes (1) *awareness*, (2) *working memory*, and (3) *phonological retrieval*. All three components are important to speech production and written language skills development. Hence, it is necessary to observe children’s spoken and written language development with phonological processing difficulties.

Phonological parsing is to interpret sounds into words and phrases to generate parser.

### 4.5.3 Syntactic Parsing

*Syntactic parsing* is the third level to identify relevant components and correct grammar of a sentence. Abstract meaning representation is assigned to define legal strings of a language like CFG without recognizing the structure.

Parsing algorithms are applied to analyze sentences or utterances within language and assign appropriate syntactic structures into them. *Parse trees* are useful to study grammar, semantic analysis, machine translation, speech recognition, and Q&A chatbots in NLP.

### 4.5.4 Parsing as a Kind of Tree Searching

*Syntactic parsing* can be considered as search within a set of parse trees, its main purpose is to identify the right path and space through automation in an FSA system structure.

CFG is a process to determine the right parse tree among all possible options. If there is more than one possible *parse tree*, *stochastic method* (or other machine learning methods) will be applied to locate a probable one. In other words, it is a process to identify search space defined by grammatical rules so that their constraints can become inputs to perform automatic parsing and study grammar.

### 4.5.5 CFG for Fragment of English

English grammar and lexicon simplified domains are applied to reveal CFG rules in an example of musical instruments as shown in Table [4.2](#533412_2_En_4_Chapter.xhtml_Tab2). It consists of production rules from several categories S → NP VP, S → Aux NP VP, S → VP as well as production rules for NP, Nom, and VP with components Det, N, V, Prep, and PropN.Table 4.2

A simplified example on English grammar and lexicon

| S → NP VP | VP → V |
| S → Aux NP VP | Det → this &#124; that &#124; the &#124; a |
| S → VP | N → play &#124; piano &#124; guitar &#124; flute |
| NP → Det Nom | V → play &#124; include &#124; prefer |
| NP → PropN | Aux → does, do |
| Nom → N Nom | Prep → on &#124; from &#124; to |
| Nom → N | PropN → Germany &#124; Italy &#124; Yamaha |
| Nom → Nom PP |   |
| VP → V NP |   |

### 4.5.6 Parse Tree for “Play the Piano” for Prior CFG

A parse tree of sentence/utterance [4.67] *play the piano* is shown in Fig. [4.6](#533412_2_En_4_Chapter.xhtml_Fig6)*.* It has three tokens *play*—Verb, *the*—Det and *piano*—Noun to construct a parse tree from the top node S to generate VP, VP to generate Verb and NP, and NP to decompose into Det Nom, and Nom to generate Noun.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig6_HTML.png)

A syntactic tree diagram illustrating the sentence "Play the piano." The structure begins with "S" for sentence, branching into "VP" for verb phrase. "VP" splits into "Verb" with "Play" and "NP" for noun phrase. "NP" divides into "Det" for determiner with "the" and "Nom" for nominal. "Nom" further branches into "Noun" with "piano."

Fig. 4.6

Parse tree for the simple sentence “Play the piano”

### 4.5.7 Top-Down Parser

There are (1) *top-down* and (2) *bottom-up parser* approaches to construct a parse tree. *Top-down parser* constructs from *root-node S* down to *leave-nodes* (words in the sentence or utterance). The first step is to identify all trees with root S, the next step is to expand all constituents in these trees based on the given production rules. The whole process is operated level-by-level process until parse trees reach the leaves i.e. POS tokens of the sentence/utterance. For candidate parse trees that cannot match the leave nodes, that is, POS tokens are discarded and considered as failed parse tree(s). Figure [4.7](#533412_2_En_4_Chapter.xhtml_Fig7) shows the first three-level construction of all possible parse trees applying a *Top-Down parser*.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig7_HTML.png)

A syntactic tree diagram illustrating sentence structure across three levels. At the base level, a single "S" represents the sentence. The second level shows two branches: "NP" (noun phrase) and "VP" (verb phrase), and another with "Aux" (auxiliary), "NP," and "VP." The third level further breaks down these components: "NP" into "Det" (determiner) and "Nom" (nominal), "VP" into "V" (verb) and "NP," and "NP" into "PropN" (proper noun). The diagram highlights the hierarchical structure of sentence components.

Fig. 4.7

A three-level expansion of parse tree generation using a top-down approach

It showed that the parse tree construction started from the base level with S tag (root node). The second level has generated an additional layer with three possible production rules: S → NP & VP, S → Aux & NP & VP, and S → VP. The third level is complex because it has decomposed into three levels, S → NP & VP is the first variation to decompose into Det and Nom. NP is the second variation to decompose into PropN. It is noted that LHS is the expanded part for demonstration purposes, but both LHS and RHS require expansion. S → Aux & NP & VP are the second variation where NP decomposes into Det & Nom, and an NP decomposes into PropN. VP decomposition in the first four parse tree is not shown as they all failed to match the leave nodes except only the fifth case is correct to form a complete *play the piano* parse tree.

*The top-down approach* by CFG on terminals and non-terminals is shown in Table [4.3](#533412_2_En_4_Chapter.xhtml_Tab3). It showed rule 3 as the first one to apply and rule 2 for VP decomposed into V NP and V to decompose *play* and then NP to Det and Nom, rule 4 and rule 5 are Det points to *the*, and rule 6 Nom points to *an* and final rule points to end, and rule 7 points to *piano*. This will complete a top-down approach parsing with the fifth parse tree end-up as valid solution. Readers can apply these seven-step processes to complete the construction of parse tree for the fifth case as an exercise.Table 4.3

CFG rules and terminal/non-terminal nodes being used with top-down approach parsing

| S → NP VP | VP → V |
| S → Aux NP VP | Det → this &#124; that &#124; the (5) &#124; a |
| S → VP (1) | N → play &#124; piano (7) &#124; guitar &#124; flute |
| NP → Det Nom (4) | V → play (3) &#124; include &#124; prefer |
| NP → PropN | Aux → does, do |
| Nom → N Nom | Prep → on &#124; from &#124; to |
| Nom → N (6) | PropN → Germany &#124; Italy &#124; Yamaha |
| Nom → Nom PP |   |
| VP → V NP (2) |   |

### 4.5.8 Bottom-Up Parser

*Bottom-up parser* on the other hand starts from token words of the sentences/utterances to construct a parser tree upward by applying the same set of production rules and try to generate from right-hand-side (RHS) of the production rule in reverse order. In example [4.67] *play the piano* has two variations to start in which the word *play* can be considered either as a noun (N) or a verb (V). So, there are two options: one with the *play the piano* as N Det or as V Det N. Since this approach cannot indicate which one is the correct option so the parsing operation will continue to grow until they can reach the root node S, and if they cannot match the root node, the tree(s) will be discarded.

Figure [4.8](#533412_2_En_4_Chapter.xhtml_Fig8) shows the first three-level expansion of a parse tree using *bottom-up approach*. So, in this case *play the piano* has two variations either play is N or V. There are two parts one is *play* consider as N and other as V from base level. So, at second level is to further expand the line pointed to *play* and tried to expand N pointed to play into N in the first case. In second case is to further expand N pointed to Nom in second layer. In the third level, second case is further expanded into two options, one is Nom → V and the other is VP → V & NP, NP → Det & Nom, and further up to S → VP to complete the whole parsing, in which other two parse tree options ended-up with invalid parsing as shown in Fig. [4.8](#533412_2_En_4_Chapter.xhtml_Fig8).![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig8_HTML.png)

The image is a syntactic tree diagram illustrating the phrase "Play the piano" across three hierarchical levels: base, second, and third. At the base level, the words are simply listed: "Play the piano." The second level breaks down the phrase into parts of speech: "Play" as a verb, "the" as a determiner, and "piano" as a noun. The third level further categorizes these into nominal groups, with "Play" as a verb, and "the piano" as a noun phrase. On the right, a highlighted section shows a simplified structure with "S" for sentence and "VP" for verb phrase, connecting "Play" to "the piano."

Fig. 4.8

A three-level expansion of parse tree generation using bottom-up approach

Table [4.4](#533412_2_En_4_Chapter.xhtml_Tab4) shows CFG rules for terminal and non-terminal nodes applying bottom-up approach parsing. Again, it consists of seven steps. Rule 1 is V pointed to *play*, rule 2 is Det pointed to *the*, rule 3 is N pointed to *piano*, rule 4 is Nom pointed to N, rule 5 is NP pointed to Det & Nom, rule 6 is VP pointed to NP and rule 7 is S point to VP to complete the whole parse tree until it can finally match the root/source node S.Table 4.4

CFG rules and terminal/non-terminal nodes being used with bottom-up approach parsing

| S → NP VP | VP → V |
| S → Aux NP VP | Det → this &#124; that &#124; the (2) &#124; a |
| S → VP (7) | N → play &#124; piano (3) &#124; guitar &#124; flute |
| NP → Det Nom (5) | V → play (1) &#124; include &#124; prefer |
| NP → PropN | Aux → does, do |
| Nom → N Nom | Prep → on &#124; from &#124; to |
| Nom → N (4) | PropN → Germany &#124; Italy &#124; Yamaha |
| Nom → Nom PP |   |
| VP → V NP (6) |   |

### 4.5.9 Control of Parsing

Although both *top-down* and *bottom-up parsin*g are straightforward, the control of parsing is required to consider (1) which node to expand first and (2) select grammatical rules sequence wisely to save time as most of the parse tree generation are dead-end and wastage of resources.

### 4.5.10 Pros and Cons of Top-Down vs. Bottom-Up Parsing

#### 4.5.10.1 Top-Down Parsing Approach

##### Pros

Since it starts from root/source node S, it can always generate a correct parse tree unless the sentence has a syntactic error. In other words, it never explores the parse that won’t end up in root/source node S, which means it will always find a solution.

##### Cons

This approach doesn’t consider final word/token tags during parsing from the very beginning, it will waste a lot of time to generate tree(s) that may be totally unrelated to the correct result. *Play* should parse as V instead of N as shown in Fig. [4.7](#533412_2_En_4_Chapter.xhtml_Fig7), this approach showed that all first and fourth parts of the parse tree using *play* as N are invalid and a waste of time to parse tree generation.

#### 4.5.10.2 Bottom-Up Parsing Approach

##### Pros

Since it starts from sentence tokens/POS, it can always generate a parse tree with all tokens/POS in the sentence considered and reduced time on rules unrelated to these tokens which means it can sort out problems that occur in the top-down approach for all production rules without POS tags.

##### Cons

This approach may often end up with broken tree(s) that cannot match the root node S to complete parse tree as it starts from leave node instead of root/source node S. It makes sense because although there are many ways to match production rules, the variations of most parse trees are syntactic incorrect so they cannot match the root/source node S. All parse trees in Fig. [4.8](#533412_2_En_4_Chapter.xhtml_Fig8) showed that except the last one (also the correct one), others ended up with broken trees and failed to match the root/source node S again wasted time to parse tree generation.

Let’s look at lexicalized and probabilistic parsing as alternatives.

## 4.6 Lexical and Probabilistic Parsing

### 4.6.1 Why Using Probabilities in Parsing?

There are two reasons for using probabilities parsing (Eisenstein [2019](#533412_2_En_4_Chapter.xhtml_CR7); Jurafsky et al. [1999](#533412_2_En_4_Chapter.xhtml_CR12)): (1) resolve ambiguity and (2) word prediction in voice recognition. For instance:

*   [4.68] *I saw Jane with the telescope.* (Jane with telescope or I use telescope to see Jane?)

*   [4.69] *I saw the Great Pyramid flying over Giza plateau* vs.

*   [4.70] *I saw UFO flying over Giza plateau*

Although both situations have pragmatic problems in which [4.69] is incorrect because the Great Pyramid is an unmovable architecture. It can be solved using probabilities in parsing from a large corpus and knowledgebase (KB) to identify the frequencies of a particular term or constituent is used correctly without pragmatical analysis.

For example, in voice recognition:

*   [4.71] *Jack has to go* vs.

*   [4.72] *Jack half to go* vs.

*   [4.73] *If way thought Jack wood go*

Note: when analyzing N-gram probabilities in Chap. [2](#533412_2_En_2_Chapter.xhtml) on the N-gram Language Model, *I have*, *I should*, *I would* usage and bigram probabilities from *The Adventures of Sherlock Holmes*, they provided directions for one that is more probable and used frequently instead of understanding their exact semantic or pragmatic meanings. So, such a probabilistic method can also be applied to parsing.

### 4.6.2 Semantics with Parsing

The following examples show how semantic meanings (Bunt et al. [2013](#533412_2_En_4_Chapter.xhtml_CR5); Goddard [1998](#533412_2_En_4_Chapter.xhtml_CR8)) affect/determine the validness of sentence/utterance in parsing:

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

Note: Visiting relatives is genuinely ambiguous. Visiting museums is evident as only animate bodies can visit. There is no need for abstraction with enough data, in other words, sufficient large corpus, databank or dialogue databank can sort out ambiguity problems to work out correct syntax with semantic meaning in many cases.

There are two classical approaches to add semantics into parsing: (1) cascade systems to construct all parses and use semantics for rating tedious and complex; (2) do semantics incrementally.

A modern approach is to forget the meaning and only based on KB and corpus. If a corpus contains sufficient sentences and knowledge, facts about meaning emerge in the probability of observed sentences themselves. It is modern because constructing world models is harder than early researchers realized but there are huge text corpora to construct useful statistics. Here comes the lexical and probabilistic approach of parsing.

### 4.6.3 What Is PCFG?

*A probabilistic* *context-free grammar* *(**PCFG**)* is a context-free grammar that associates each of its production rules with a probability. It creates the same set of parses for a test that traditional CFG performs but assigns a probability value to each parse. In other words, the probability of a parse generated by a PCFG is the product of probability’s rules.

The general format of PCFG production rule is given by:![$$ A\to \beta \left[p\right] $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ5.png)(4.5)Another way to interpret it is.![$$ P\left(A\to \beta |A\right) $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ6.png)(4.6)

Note: the sum of all probabilities of rules with LHS A must be 1.

PCFG extends CFG like how Markov models extend regular grammars. Each production rule is assigned with probability. The probability of a parse is the product of probabilities of productions used in that derivation. These probabilities can be regarded as parameters of the model, and for large NLP problems, it is convenient to learn these parameters via machine learning methods. A probabilistic grammar’s validity is constrained by the context of its training dataset.

An efficient PCFG design must weigh scalability, generality factors and issues such as grammar ambiguity must be resolved to improve system performance.

### 4.6.4 A Simple Example of PCFG

This section used sentences/utterances [4.84] *buy coffee from Starbucks* as example to illustrate how PCFG works. It has simple CFG rules and probabilities in a segment of an AI chatbot dialogue for food ordering at campus as shown in Table [4.5](#533412_2_En_4_Chapter.xhtml_Tab5).Table 4.5

Sample CFG rules and their probabilities in AI chatbot dialogues (food ordering at campus)

| CFG rules [Prob] | CFG rules [Prob] |
| --- | --- |
| S → NP VP [0.82] | Det → a[0.12] &#124; that[0.03] &#124; the[0.75] &#124; this[0.10] |
| S → Aux NP VP [0.12] | N → coffee [0.75] |
| S → VP [0.06] | N → tea [0.13] |
| NP → Det Nom [0.21] | N → food [0.12] |
| NP → Proper-N [0.37] | V → buy [0.41] |
| NP → Nom [0.06] | V → pay [0.27] |
| NP → Pronoun [0.36] | V → order [0.32] |
| Nom → Noun [0.72] | Aux → do [0.31] |
| Nom → N Nom [0.23] | Aux → does [0.26] |
| Nom → Proper-N Nom [0.05] | Aux → can [0.43] |
| VP → V [0.58] | Proper-N → Starbucks [0.63] |
| VP → V NP [0.36] | Proper-N → KFC [0.37] |
| VP → V NP NP [0.06] | Pronoun → I[0.42]&#124;you[0.36]&#124; he[0.12]&#124;she[0.10] |

The probability of each production rule type must sum up to 1 is one of the most important basic criteria of PCFG as shown. For instance, three production rules of S: S → NP VP (0.82), S → Aux NP VP (0.12) and S → VP (0.06) must sum-up to 1\. It is the same as other production rules for NP, Nom, VP, Det, N, V, Aux, Proper-N, and Pronoun. Of course, if the corpus is very large, some of these probability values will be very small, just like N-gram probability evaluation discussed in Chap. [2](#533412_2_En_2_Chapter.xhtml).

It can apply either a top-down parser or bottom-up parser approach to generate a parse tree with the following PCFG probability evaluation scheme:![$$ P(T)=\prod \limits_{n\in T}p\left(r(n)\right) $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ7.png)(4.7)where *p(r(n))* is the probability that rule *r* will be applied to expand the nonterminal *n*.

So, what required to achieve is

![$$ \hat{T}(S)={\displaystyle \begin{array}{c}\arg \max P(T)\\ {}T\in \tau (S)\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ8.png)(4.8)where *τ*(*S*) denotes the set of all possible parses for *S*.Figure [4.9](#533412_2_En_4_Chapter.xhtml_Fig9) depicts different meanings and two parse trees for utterances [4.85] *can you buy Starbucks coffee?* The first interpretation regards *Starbucks* and *coffee* are two standalone NPs with equal significance. The second interpretation is to combine *Starbucks* and *coffee* into a single NP constituent which is a brand name, in this case, *can you buy Starbucks coffee* can interpret to buy coffee or non-coffee items. Hence, parse tree probability calculation is also different.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig9_HTML.png)

Two syntactic tree diagrams labeled PT1 and PT2 analyze the sentence "Can you buy Starbucks coffee?" Both diagrams break down the sentence into parts of speech. PT1 shows "Can" as auxiliary, "you" as pronoun, "buy" as verb, "Starbucks" as proper noun, and "coffee" as noun. PT2 has a similar structure but groups "Starbucks coffee" under a single noun phrase.

Fig. 4.9

Two possible parse trees for the utterance “Can you buy Starbucks coffee”?

Table [4.6](#533412_2_En_4_Chapter.xhtml_Tab6) shows all CFG rules and associated probabilities of these two parse trees. So, PCFG probabilities for parse trees 1 and 2 are![$$ {\displaystyle \begin{array}{ll}P\left({\mathrm{PT}}_1\right)&amp; ={0.12}^{\ast }{0.36}^{\ast }{0.06}^{\ast }{0.06}^{\ast }{0.37}^{\ast }{0.72}^{\ast }{0.43}^{\ast }{0.36}^{\ast }{0.41}^{\ast }{0.63}^{\ast }0.75\\ {}&amp; =1.242\times {10}^{-6}\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equa.png)![$$ {\displaystyle \begin{array}{ll}P\left({\mathrm{PT}}_2\right)&amp; ={0.12}^{\ast }{0.36}^{\ast }{0.36}^{\ast }{0.06}^{\ast }{0.05}^{\ast }{0.72}^{\ast }{0.43}^{\ast }{0.36}^{\ast }{0.41}^{\ast }{0.63}^{\ast }0.75\\ {}&amp; =1.007\times {10}^{-6}\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equb.png)Table 4.6

CFG rules and associated probabilities for two possible parse trees PT1 vs. PT2

| CFG rules for TP1 [Prob] | CFG rules for TP2 [Prob] |
| --- | --- |
| S → Aux NP VP [0.12] | S → Aux NP VP [0.12] |
| NP → Pronoun [0.36] | NP → Pronoun [0.36] |
| VP → V NP NP [0.06] | VP → V NP [0.36] |
| NP → Nom [0.06] | NP → Nom [0.06] |
| NP → Proper-N [0.37] | Nom → Proper-N Nom [0.05] |
| Nom → Noun [0.72] | Nom → Noun [0.72] |
| Aux → can [0.43] | Aux → can [0.43] |
| Pronoun → you [0.36] | Pronoun → you [0.36] |
| V → buy [0.41] | V → buy [0.41] |
| Proper-N → Starbucks [0.63] | Proper-N → Starbucks [0.63] |
| N → coffee [0.75] | N → coffee [0.75] |

CFG probability algorithm parse tree 1 has a high probability. In other words, it is more possible the meaning is to buy coffee rather than buy other things from Starbucks. It also shows an efficient solution to differentiate which parse tree is more probable, when there are ambiguities in two or more parse trees provided with sufficient lexical probabilities and a corpus to calculate probabilities.

### 4.6.5 Using Probabilities for Language Modelling

*Probability parsing* can be considered as the integration of the N-gram probability concept with parse tree formation. Since there are fewer grammar rules than word sequences for N-gram generation, applying this calculation method one can calculate results efficiently instead of N-gram frequencies regardless of syntactic meaning and rules.

Based on this method, the probability of *S* is the sum of probabilities of all possible parses given by:![$$ P(S)=\sum \limits_{T\in \tau (S)}P(T) $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ9.png)(4.9)against N-gram probability calculation with the Markov model.![$$ P(S)=P\left({w}_1\right)\ast P\left({w}_2|{w}_1\right)\ast P\left({w}_3|{w}_1{w}_2\right)\ast P\left({w}_4|{w}_1{w}_2{w}_3\right)\dots $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ10.png)(4.10)

### 4.6.6 Limitations for PCFG

In many situations, it is adequate to know that one rule is used more frequently than another e.g.

*   [4.86] *Can you buy Starbucks coffee*? versus [4.87] *Can you buy KFC coffee*?

But often it matters what the context is

For example:![$$ {\displaystyle \begin{array}{l}\mathrm{S}\to \mathrm{NP}\;\mathrm{VP}\\ {}\mathrm{NP}\to \mathrm{Pronoun}\kern1.6em \left[0.80\right]\\ {}\mathrm{NP}\to \mathrm{LexNP}\kern1.6em \left[0.20\right]\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ11.png)(4.11)For example, when NP is the subject, the probability of a pronoun may be higher at 0.91\. When NP is the direct object, the probability of a pronoun may be lower at 0.34 which means it depends on the NP position in a sentence/utterance. In other words, the probabilities also often depend on lexical options as shown in the following examples:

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

For instance, there are two interpretations of utterances [4.98] *boys in park and girls* as shown in Fig. [4.10](#533412_2_En_4_Chapter.xhtml_Fig10) showing their syntax ambiguities.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig10_HTML.png)

The image shows two syntactic tree diagrams labeled PT1 and PT2, illustrating different interpretations of the phrase "boys in park and girls." PT1 groups "boys in park" as a noun phrase (NP) with "and girls" as a separate NP, connected by a conjunction. PT2 groups "boys in" as a NP with "park and girls" as a prepositional phrase (PP) within the NP. The diagrams highlight the structural ambiguity in the phrase.

Fig. 4.10

Two interpretations of the utterance “boys in park and girls”

Figure [4.10](#533412_2_En_4_Chapter.xhtml_Fig10) shows two possible parse trees for utterance [4.98]. The first is *boys in park* is a noun clause with conjunction NP *girls*. The second is *park and girls* belong to a single NP with boys as single NP. Although structures are different but the mathematization result for two parse trees are identical which means CFG probability calculation can’t differentiate which is better or popular. How to fix this problem?

### 4.6.7 The Fix–Lexicalized Parsing

The lexicon can be considered as an estimation of a knowledgebase (KB) a possible solution to the above ambiguous problem.

Figure [4.11](#533412_2_En_4_Chapter.xhtml_Fig11) shows [4.90] applying lexical parsing as an example. Each constituent is a *head word* i.e. *S* using *dumped* as *Head word*. NP and VP are signified by *farmer* and the other signified by head word *dumped* at second tier. From *farmer* it comes up with NNS *farmer*. VP from *dumped* because will come up with VBD, NP, and PP, and VDB is signified by *dumped* as head word and NP is *sack* and PP is *into*. So, *sack* further decomposes in NNS which points to *sacks*, for PP to further decomposes into P and NP into *bin*. This will provide information to further decomposition by combining keywords. So, for the NP *bin* it will further decompose into *the* and *the bin* as head words for DT and NN respectively.![](images/533412_2_En_4_Chapter/533412_2_En_4_Fig11_HTML.png)

A syntactic tree diagram illustrating the sentence "The farmer dumped sacks into the bin." The structure breaks down as follows: the sentence (S) branches into a noun phrase (NP) "farmer" and a verb phrase (VP) "dumped sacks into the bin." The verb phrase further divides into the verb "dumped," a noun phrase (NP) "sacks," and a prepositional phrase (PP) "into the bin." The prepositional phrase splits into the preposition "into" and a noun phrase (NP) "the bin," which consists of the determiner "the" and the noun "bin."

Fig. 4.11

Lexical tree for the utterance “workers dumped sacks into a bin”

By adding lexical items with production rules:![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{sacks}\right)\;\mathrm{PP}\;\left(\mathrm{into}\right)=8\times {10}^{-10} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ12.png)(4.12)![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{cats}\right)\;\mathrm{PP}\;\left(\mathrm{into}\right)=1\times {10}^{-10} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ13.png)(4.13)![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{stones}\right)\;\mathrm{PP}\;\left(\mathrm{into}\right)=2\times {10}^{-10} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ14.png)(4.14)![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\left(\mathrm{dumped}\right)\;\mathrm{NP}\;\left(\mathrm{sacks}\right)\;\mathrm{PP}\;\left(\mathrm{above}\right)=1\times {10}^{-12} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ15.png)(4.15)with lower probabilities means infrequency appeared in the corpus.This determination method is more efficient as compared with N-gram probability calculation, sample sentences/utterances such as:

*   [4.99] *The farmer dumped sacks of apples into a bin.* vs.

*   [4.100] *The farmer dumped sacks of peaches into a bin.* vs.

*   [4.101] *The farmer dumped all the sacks of apples into a bin*.

But there will be situations that many lexical probabilities come-up with 0 values like N-gram probability evaluation.

A short-cut by considering the following lexical rule as replacement instead of considering the whole lexical rule such as ([4.12](#533412_2_En_4_Chapter.xhtml_Equ12)) can sort out this problem:![$$ \mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{VBD}\;\mathrm{NP}\;\mathrm{PP}\;p\left(r(n)|n,h(n)\right) $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ16.png)(4.16)By doing so, the lexical probability of certain nodes *n* with heads *h* is considered based on two conditions: (1) syntactic type of node *n* and (2) head of node’s mother *h*(*m*(*n*)), so lexical rule of ([4.16](#533412_2_En_4_Chapter.xhtml_Equ16)) is split into the following:![$$ {\displaystyle \begin{array}{l}\mathrm{Given}\;P\left(h(n)={\mathrm{word}}_i|,n|,h\left(m(n)\right)\right)\\ {}\mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{PP}\left(\mathrm{into}\right),\kern0.62em p=p1\\ {}\mathrm{VP}\left(\mathrm{dumped}\right)\to \mathrm{PP}\left(\mathrm{of}\right),\kern0.62em p=p2\\ {}\mathrm{NP}\left(\mathrm{sacks}\right)\to \mathrm{PP}\left(\mathrm{of}\right),\kern0.62em p=p3\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ17.png)(4.17)Now the original lexical probability ([4.7](#533412_2_En_4_Chapter.xhtml_Equ7)) becomes:![$$ P(T)=\prod \limits_{n\in T}p\left(r(n)|,n|,h(n)\right)\ast p\left(h(n)|,n|,h\left(m(n)\right)\right) $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ18.png)(4.18)Using Brown corpus as an example, the probability of:![$$ {\displaystyle \begin{array}{l}p\left(\mathrm{VP}\to \mathrm{VBD}\;\mathrm{NP}\;\mathrm{PP}|,\mathrm{VP}|,\mathrm{dumped}\right)=0.67\\ {}p\left(\mathrm{VP}\right)\to \mathrm{VBD}\;\mathrm{NP}\mid \mathrm{VP},\mathrm{dumped}\Big)=0.0\\ {}p\left(\mathrm{into}|,\mathrm{PP}|,\mathrm{dumped}\right)=0.22\\ {}p\left(\mathrm{into}|,\mathrm{PP}|,\mathrm{sacks}\right)=0\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ19.png)(4.19)parse contribution of this part to the total scores for two candidates will be:![$$ {\displaystyle \begin{array}{l}\left[\mathrm{dumped}\ \mathrm{into}\right]0.67\times 0.22=0.147\\ {}\left[\mathrm{sacks}\ \mathrm{into}\right]0\times 0=0\end{array}} $$](images/533412_2_En_4_Chapter/533412_2_En_4_Chapter_TeX_Equ20.png)(4.20)

So, we should consider *dumped into* instead of *sacks into* in this case.

Exercises

1.  4.1.

    What are the syntax and parsing in linguistics? Discuss why they are important in NLP.

2.  4.2.

    What is the syntactic rule? State and explain SEVEN commonly used syntactic patterns in English language, with an example each to illustrate.

3.  4.3.

    Answer ([4.2](#533412_2_En_4_Chapter.xhtml_Equ2)) by applying to other languages such as Chinese, French or Spanish. What is (are) the difference(s) of the syntactic rules between these two languages with examples to illustrate.

4.  4.4.

    What are constituents in the English language? State and explain three commonly used English constituents, with an example each to illustrate how it works.

5.  4.5.

    What is Context-Free Grammar (CFG)? State and explain the importance of CFG in NLP.

6.  4.6.

    State and explain FOUR major CFG components in NLP. Use an example sentence/utterance to illustrate.

7.  4.7.

    What are TWO major types of CFG parsing scheme? Use an example sentence/utterance [4.102] *Jack just brought an iPhone from Apple store* to illustrate how these parsers work.

8.  4.8.

    What is PCFG in NLP parsing? Use same example [4.102] *Jack just brought an iPhone from Apple store* to illustrate how it works. Compare with parsers used in ([4.7](#533412_2_En_4_Chapter.xhtml_Equ7)), which one is better?

9.  4.9.

    What are the advantages and limitations of PCFG in NLP parsing? Use some sample sentences/utterances to support your answers.

10.  4.10.

    What is lexical parsing in NLP parsing? Discuss and explain how it works by using sample sentence [4.102] *Jack just brought an iPhone from Apple store* for illustration.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_5](https://doi.org/10.1007/978-981-96-3208-4_5)

# 5. Meaning Representation

Raymond Lee^([1](#533412_2_En_5_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 5.1 Introduction

While the understanding of sentences and utterances in terms of structure, grammar, and the relationships between words by using *N-gram models* or simple *syntactic rules* has been extensively studied, the actual meaning of sentences or the meanings of individual words within a sentence have not been thoroughly explored. This chapter will focus on how to interpret *meaning*, introducing scientific and logical methods for processing meaning, known as *meaning representation*. Without this foundational understanding, it would be challenging to interpret advanced NLP analyses involving *semantic meaning*, *pragmatic meaning*, and *discourse* in the following chapters. We will begin by exploring *meaning representations*, which integrate linguistic knowledge of the real world with the world of linguistics.

## 5.2 What Is Meaning?

*Language* is prodigious in recognizing humans that encode or decode world description from experiences to ideas and interpret others’ opinions. It is natural but difficult to utter word strings that match the world into expressions. A way to enrich this activity is to transform essences that wish to convey into meaningful words, clauses, phrases, or sentences/utterances in verbal or written forms for others to listen, understand, inference, and even respond.

In linguistics, *meaning* refers to the message conveyed by words, phrases, and sentences or utterances within a given context. It is often referred to as lexical or semantic meaning. Professor W. Tecumseh Fitch described semantic meaning in *The Evolution of Language* (Fitch [2010](#533412_2_En_5_Chapter.xhtml_CR120)) as a branch of language study that is closely linked to philosophy. This connection exists because the study of semantic meaning raises numerous fundamental philosophical questions that demand resolution and explanation from philosophers.

A good dictionary provides meaning explanation of a single word in detail and many dictionaries on concept/language translation. Nevertheless, the meanings of sentences or utterances are not simply the combination of individual word’s meaning, but usually appeared as phrasal words with specific meanings at the pragmatic level, e.g., [5.1] *off the wagon*.

*Semantic meaning* is the study of meaning assignment to minimal meaning-bearing elements to form complex and meaningful ideas. Some basic word groups may be aggregated in content relationship called *thematic groups*, and lexical or semantic fields related to *common sense* or *world knowledge*, e.g., the concept of *doctor* in English constitutes the lexical-semantic field in two senses: a medical doctor, or a person with PhD title. Once the meaning of a word (word group) is decrypted or analyzed, a reaction is formed as a response to the event it represents. Words and their meanings are significant informational cues to understand languages. Further, a person’s life experience and cultural difference are relevant to linguistic meaning development in the communication process.

## 5.3 Meaning Representations

This chapter will adopt a similar approach to *syntax* and *morphology analysis* (Bender [2013](#533412_2_En_5_Chapter.xhtml_CR1)) to build linguistic input representations and capture their meaning. These linguistic representations are meaning representations of sentences and states of affairs in the real world.

Unlike parse trees, these representations are not primarily a description of the input structure, but a representation of how humans understand, represent anything (such as actions, events, objects, etc.), and try to understand it in our environment—*the meaning of everything*.

There are five types of meaning representation: (1) *categories*, (2) *events*, (3) *time*, (4) *aspect*, and (5) *beliefs, desires*, and *intentions*.

1.  1.

    *Categories* refer to specific objects and entities, e.g., *company names*, *locations*, *objects*.

2.  2.

    *Events* refer to actions or phenomena experienced, e.g., *eating lunch, watching a movie*. They are relevant to verbs or verb phrases (VPs) expressed in POS.

3.  3.

    *Time* refers to the exact or reference moment, e.g., *9:30 am, next week, 2025*.

4.  4.*Aspects* refer to.

    1.  (a)

        *Stative*—to state facts.

        For example, [5.2] *Jane knows how to run*.

    2.  (b)

        *Activity*—to describe action.

        For example, [5.3] *Jane is running*.

    3.  (c)

        *Accomplishment*—to describe completed action without ending terms.

        For example, [5.4] *Jane booked the room*.

    4.  (d)

        *Achievement*—to describe terminated action.

        For example, [5.5] *Jane found the book*.

5.  5.

    *Beliefs, desire, and intention* refer to principles such as:

    [5.6] *I think what you are saying is totally correct.*

    [5.7] *Jane wants to know why she failed in the test*.

    [5.8] *I believe everything happens for a reason*.

These principles are complex because they involve a variety of ideas in philosophy. However, it is important to design appropriate, logical, and computational representations in NLP to facilitate *semantic processing* and express ideas in sentences/utterances.

## 5.4 Semantic Processing

*Semantic processing* (Bender [2013](#533412_2_En_5_Chapter.xhtml_CR1); Best et al. [2000](#533412_2_En_5_Chapter.xhtml_CR3); Goddard [1998](#533412_2_En_5_Chapter.xhtml_CR13)) performs meaning representation to encode and interpret meaning. These representations allow the following:

1.  1.

    *Reason* relations with the environment.

    For example, [5.9] *Is Jack inside the classroom*?

2.  2.

    *Answer questions* based on contents.

    For example, [5.10] *Who got the highest grade in the test*?

3.  3.

    *Perform inference* based on knowledge and determine the verity of unknown fact(s), thing(s), or event(s).

    For example, [5.11] *If Jack is in the classroom, and Mary is sitting next to him, then Mary is also in the classroom*.

*Semantic processing* is applied in typical applications, including question-and-answer chatbot systems, where it is necessary to understand meaning, i.e., the ability to answer questions about the context or utterance with knowledge, literal meaning, or even embedded meaning. Examples from our AI Tutor chatbot (Cui et al. [2020](#533412_2_En_5_Chapter.xhtml_CR7)) are shown below, involving varying degrees of *semantic processing*:

*   [5.12] *What is the meaning of NLP*?

*   – Basic level of semantic processing for the meaning of certain concept.

*   [5.13] *How does N-gram model work*?

*   – Requires understanding of facts and meanings to respond.

*   [5.14] *Is the Turing test still exist*?

*   – Involves high-level query and inference from previous knowledge.

*   [5.15] *Why do we need to study self-awareness in AI*?

*   – Involves high-level information such as world knowledge or common sense aside from AI terminology knowledge base (KB) to respond.

*   [5.16] *Should I study AI*?

*   – Involves the highest level information about user’s common sense and world knowledge aside from AI concepts learnt by the book.

## 5.5 Common Meaning Representation

There are four common methods of meaning representation scheme: (1) *first-order predicate calculus* (*FOPC*); (2) *semantic networks* (*semantic net*), (3) *conceptual dependency* *diagram* (*CDD*), and (4) *frame-based representation*. A sample sentence [5.17] *Jack drives a Mercedes* is used to illustrate how they perform.

### 5.5.1 First-Order Predicate Calculus

*First-Order Predicate Logic* (FOPL) (Dijkstra and Scholten [1989](#533412_2_En_5_Chapter.xhtml_CR8); Goldrei [2005](#533412_2_En_5_Chapter.xhtml_CR14)) is also known as *predicate logic* or *FOPC*. It is a robust language representation scheme to express the relationship between information objects as *predicates*. For example, FOPC meaning for [5.17] is given by:![$$ {\displaystyle \begin{array}{l}\exists x,y\;\mathrm{Driving}(x)\wedge \mathrm{Driver}\left(\mathrm{Jack},x\right)\wedge \mathrm{DriveThing}\left(y,x\right)\\ {}\wedge \mathrm{CarBrand}\left(\mathrm{Mercedes},y\right)\end{array}} $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ1.png)(5.1)

This FOPC formulation consists of four predicate calculus segments (*predicates*) in logical terms.

### 5.5.2 Semantic Networks

*Semantic networks* (*semantic nets*) (Jackson [2019](#533412_2_En_5_Chapter.xhtml_CR15); Sowa [1991](#533412_2_En_5_Chapter.xhtml_CR21)) are knowledge representation techniques used for *propositional information*. They convey knowledge meanings in a two-dimensional representation. A *semantic net* can be represented as a labeled directed graph. The logic behind this is that a *concept meaning* is connected to other *concepts* and can be represented as a graph. The information in *semantic net* is characterized as a set of *concept nodes* to link up with each other by a set of labeled arcs which characterized the relationship as illustrated in Fig. [5.1](#533412_2_En_5_Chapter.xhtml_Fig1) for example sentence [5.17]*.*![](images/533412_2_En_5_Chapter/533412_2_En_5_Fig1_HTML.png)

Diagram illustrating a relationship hierarchy. The top node is labeled "Driving," branching into two nodes: "Driver" and "DriveThing." The "Driver" node points to "Jack," and the "DriveThing" node points to "Mercedes."

Fig. 5.1

Semantic net for example sentence [5.17]

*Driving* is the core concept connected to two *nodes (concepts)*: *Driver* and *DriveThing*, which links to *Jack* as the *Driver* and *Mercedes* as *DriveThing*, respectively.

### 5.5.3 Conceptual Dependency Diagram

*CDD* is a theory that describes how sentence/utterance meaning is represented for reasoning. It has been argued that CDD represents an independent representation of the language in which the sentence was originally stated.

Schank ([1972](#533412_2_En_5_Chapter.xhtml_CR20)) proposed conceptual dependency (CD) theory as a part of a natural language comprehension project. Sentences/utterances applying CD can translate and express basic concepts as a small set of *semantic primitives*, which can be integrated to represent complex meanings—*conceptualizations*. Figure [5.2](#533412_2_En_5_Chapter.xhtml_Fig2) shows a CD diagram for example sentence [5.17].![](images/533412_2_En_5_Chapter/533412_2_En_5_Fig2_HTML.png)

Diagram showing a green upward arrow labeled "Drive-by" pointing from "Jack" at the bottom to "Mercedes" at the top.

Fig. 5.2

Conceptual dependency diagram for example sentence [5.17]

*Mercedes* and *Jack* are two concepts linked up by the main concept *Drive-by* using CD representation.

### 5.5.4 Frame-Based Representation

*Frame-based systems* use *frames* and *notions* as basic components to characterize domain knowledge introduced by Prof. Marvin Minsky in his remarkable work *A framework for representing knowledge* published in 1975 (Minsky [1975](#533412_2_En_5_Chapter.xhtml_CR17)).

A *frame* is a knowledge configuration to characterize a *concept* such as *a car* or *driving a car* attached to certain definitional and descriptive information. There are several constructed knowledge representation systems based on the original model. The vital successor of frame-based representation schemes is *description logs* that encode the declarative part of *frames* using *semantic logics*. Most of these semantic logics are components in the first-order logic that are related to feature logics. A frame-based representation for [5.17] is shown in Fig. [5.3](#533412_2_En_5_Chapter.xhtml_Fig3).![](images/533412_2_En_5_Chapter/533412_2_En_5_Fig3_HTML.png)

Text displaying driving information: "Driving" is the heading, followed by "Driver: Jack" and "DriveThing: Mercedes."

Fig. 5.3

Frame-based diagram for example sentence [5.17]

The frame-based representation is also invariance to language(s) being used like other meaning representation models.

In summary, these meaning representations indicated that the linguistic meaning for [5.17] describes certain *state-of-affairs* happened in a real world. Different meaning representation models are just different ways to represent the same scenario. For example, FOPC is a kind of mathematical and logical representation of meanings, while semantic nets are graphical representation of such meaning in the form of *directed graphs*.

## 5.6 Requirements for Meaning Representation

There are three factors to fulfill a meaning representation (Bunt [2013](#533412_2_En_5_Chapter.xhtml_CR5); Butler [2015](#533412_2_En_5_Chapter.xhtml_CR6); Potts [1994](#533412_2_En_5_Chapter.xhtml_CR19)): (1) verifiability, (2) ambiguity, and (3) vagueness considerations.

### 5.6.1 Verifiability

*Verifiability* refers to determining whether a sentence/utterance has a literal meaning (it expresses a proposition) and whether it is analyzable or empirically verifiable, which means it must provide a link between the meaning representation and facts with the KB, world knowledge, or common-sense comparison methods:

For example, [5.18] *Does Jack drive a Mercedes*?

A verifiable meaning representation asserts to *prove* the correctness of this statement with comparison, matching or inferencing operations.

The answer is *yes* according to statement [5.17].

### 5.6.2 Ambiguity

*Ambiguity* is a word, statement, or phrase that consists of more than one meaning. Ambiguous words or phrases can cause confusion, misunderstanding, or even humor situations.

For example, [5.19] *Jack rode a horse in brown outfit*.

This clause may drive readers to wonder whether the horse wore a brown outfit instead of the rider. Likewise, the same words with different meanings induce ambiguity, e.g., *Jack took off his gun at the bank.* It is diverting to confuse the meaning of *bank* that refers to a building or the land alongside of a river or lake. *Context meaning* is important to resolve ambiguity.

### 5.6.3 Vagueness

*Vagueness* is to describe borderline cases, e.g., *tall* is a vague term in the sense that a person who is 1.6 m in height is neither *tall* nor *shor*t since there is no amount of conceptual analysis or empirical investigation can settle whether a 1.6-m person is tall or not without any frame of reference. Here is another example:

*   [5.20] *He lives somewhere in the south of US*,

which is also vague as to the meaning of location.

*Ambiguity* and *vagueness* are two varieties of uncertainty which are often discussed together but are distinct in essential features and significances in semantic theory. *Ambiguity* involves uncertainty about mapping between representation levels which have more than a single meaning with different structural characteristics, while *vagueness* involves uncertainty about the actual meaning of terms. Hence, a good meaning representation system should resolve *vagueness* and avoid *ambiguity*.

### 5.6.4 Canonical Forms

#### 5.6.4.1 What Is Canonical Form?

A *canonical form* refers to entities of resources which can be determined in more than one way, and one of them can be considered as a favorable *canonical* (*standard) form*.

The *canonical form* of a mathematical entity is a standard way of determining that quantity in mathematical expression. For example, the canonical form of a positive integer in decimal form is a *number sequence* that does not start from zero. It is a class of entity in which an equivalence relation is defined. For example, a *Row Echelon Form (REF)* and *Jordan Normal Form* are typical canonical forms for matrix interpretation in *Linear Algebra*.

There are many methods to represent the canonical form of the same entity in computer science, for instance, (1) *computer algebra*, which represents mathematical objects and (2) *path* concept in a *hierarchical file system*, where a single file can be referenced in several ways.

#### 5.6.4.2 Canonical Form in Meaning Representation

*The canonical form* of meaning representation in NLP refers to the phenomena of a single sentence/utterance that can be assigned with multiple *meanings* leading to the same meaning representation. For example:

*   [5.21] *Jack eats KitKat*.

*   [5.22] *KitKat, Jack likes to eat*.

*   [5.23] *What Jack eats is KitKat?*

*   [5.24] *It’s KitKat at that Jack eats*.

All these sentences/utterances have similar meanings with minor variations in *tones* and *thematic* issues.

FOPC, semantic net, CDD, and frame-based representation are good elaborations of how canonical form performs and stores such representations in a KB.

#### 5.6.4.3 Canonical Forms: Pros and Cons

##### Advantages

1.  1.

    Simplify reasoning and storage operations.

2.  2.

    Needless to generate inference rules for all different variations with the same meaning.

##### Disadvantages

Nevertheless, it may complicate semantic analysis for sentences/utterances with similar meanings, but each has variance in phonemes or high-level semantic meanings like examples [5.21–5.24].

## 5.7 Inference

### 5.7.1 What Is Inference?

*Inference* (Blackburn and Bos [2005](#533412_2_En_5_Chapter.xhtml_CR4)) is divided into *deduction* and *induction* with origin dated back to Ancient Greece from Aristotle, 300s BCE. *Deduction* refers to using available information to guess or draw conclusions about facts such as legendary *Sherlock Holmes*’ deductive reasoning methods (Doyle [2019](#533412_2_En_5_Chapter.xhtml_CR9)). Examples of inference by deduction reasoning are as follows:

*   [5.25] *Jack is a pilot; he travels a lot*.

*   [5.26] *Jane’s hair is totally soaked; it might be raining outside*.

*   [5.27] *Mary has been very busy at work and may not be able to come for a gathering this evening*.

*Induction* is inference from evidence to a universal conclusion. An important fact is that the conclusions may be correct or incorrect.

Examples of inference by inductive reasoning are as follows:

*   [5.28] *The sun rose in the morning every day for the past 30 years. The sun rises every day (in human history)*.

*   [5.29] *The first two kids I met at my new school were kind to me. The students at this school are kind*.

*   [5.30] *Our teacher allows us to pick a piece of object out of a box. The first four students got candies. The box must be full of candies*.

An inference is valid in general if it is conformed to sound evidence(s), and the conclusion follows logically from related premises.

### 5.7.2 Example of Inferencing with FOPC

Inferencing with FOPC is to come up with valid conclusions which leaned on inputs meaning representation and KB. For example:

*   [5.31] *Does Jack eat KitKat*?

It consists of two FOPC statements:![$$ \mathrm{Thing}\left(\mathrm{KitKat}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ2.png)(5.2)![$$ \mathrm{Eat}\;\left(\mathrm{Jack},x\right)\varLambda \mathrm{Thing}(x) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ3.png)(5.3)

Given the above two FOPC statements are true, it can infer the saying [5.31] as *yes* by using inductive or deductive reasoning.

## 5.8 Fillmore’s Theory of Universal Cases

*Case grammar* (Fillmore [2020](#533412_2_En_5_Chapter.xhtml_CR12); Mazarweh [2010](#533412_2_En_5_Chapter.xhtml_CR16)) is a linguistic system that focuses on the connection between the quantity such as the *subject, object, or valence* of a verb and the grammatical context used in language analysis. This theory was proposed by American linguistic professor Charles J. Fillmore (1929–2014) in his famous book *The Case for Case in Semantic Analysis* published in 1968, also known as *Fillmore’s Theory of Universal Cases* (Fillmore [1968](#533412_2_En_5_Chapter.xhtml_CR11)). He believed that only a limited number of *semantic roles*, called *case roles*, occur in every sentence/utterance constructed with verbs.

### 5.8.1 What Is Fillmore’s Theory of Universal Cases?

*The* *Fillmore’s Theory* *of Universal Cases* (Fillmore [2020](#533412_2_En_5_Chapter.xhtml_CR12); Mazarweh [2010](#533412_2_En_5_Chapter.xhtml_CR16)) analyzes the fundamental syntactic structure of sentences/utterances by exploring the association of *semantic roles* such as *agent, benefactor, location, object*, *or instrument*, which are required by the verb in sentence/utterance. For instance, the verb *pay* consists of semantic roles such as *agent (A)*, *beneficiary (B)*, *and object (O)* for sentence construction. For example:

*   [5.32] *Jane (A) pays cash (O) to Jack (B)*.

According to *Fillmore’s Case Theory*, each verb needs a certain number of *case roles* to form a *case-frame*. Thus, *case-frame* determines the vital aspects of semantic valency of verbs, adjectives, and nouns. *Case-frames* are conformed to certain limitations, i.e., a particular *case role* can appear only once per sentence. There are *mandatory* and *optional cases*. *Mandatory cases* cannot be deleted; otherwise, it will produce ungrammatical sentences. For example:

*   [5.33] *This form is used to provide you*.

This sentence/utterance makes no sense without an additional role that explains *provide you to* or *with* what matter or notion. One possible solution is as follows:

*   [5.34] *This form is used to provide you* *with the necessary information.*

The association between nouns and their structures contain both syntactic and semantic importance. The syntactic positional relationship between forms in a sentence varies from language to language, so grammarians can observe, examine semantic values in these nouns, and provide information to consider case role in a specific language.

One of the major tasks of semantic analysis in *Fillmore’s Theory* is to offer a possible mapping between syntactic constituents of a parsed clause and their semantic roles associated with the verb. The term case role is widely used for purely semantic relations, including theta and thematic roles. The *theta role (θ-role)* refers to a formal device for representing syntactic argument structure required syntactically by a particular verb. For instance:

*   [5.35] *Jack gives the toy to Ben*.

Statement [5.35] shows the verb *give* has three arguments, whereas *Jack* is determined as the external *theta role* of *agent*, *toy* is determined as the *theme role*, and *to Ben* is determined as the *goal role*.

*Thematic role*, also called *semantic role*, refers to case role that a noun phrase (NP) may deploy with respect to *action* or *state* used by the *main verb*. For example:

*   [5.36] *Jack gets a prize*.

Statement [5.36] shows *Jack* is the *agent* as he is *doer* to *get*, the *prize* is the *object* being received, so it is a *patient*.

### 5.8.2 Major Case Roles in Fillmore’s Theory

There are six major roles in *Fillmore’s Theory*:

1.  1.

    *Agent*—doer of action, attribute intention.

2.  2.

    *Experiencer*—doer of action without intention.

3.  3.

    Theme—thing that undergoes change or being acted upon with

4.  4.

    *Instrument*—tool being used to perform the action.

5.  5.

    *Beneficiary*—person or thing for which the action being acted on or performed to.

6.  6.

    *To/At/From Loc/Poss/Time*—to possess thing(s), place, location, or time.

For example:

*   [5.37] *Jack cut the meat with a knife*.

*   [5.38] *The meat was cut by Jack*.

*   [5.39] *The meat was cut with a knife*.

*   [5.40] *A knife cut the meat*.

*   [5.41] *The meat is cut*.

*   [5.42] *Jack lent Jane the CD*.

*   [5.43] *Jack lent the CD to Jane*.

These examples can conclude that:

1.  1.

    *Agent*—*Jack* is the *doer* revealed in [5.37, 5.38, 5.42 and 5.43] that performs the *action*.

2.  2.

    Theme—*meat* and *CD* are *things (objects)* being acted upon or undergoing change as revealed in [5.38–5.43] accordingly

3.  3.

    *Instrument*—*knife* is the *tool* to complete an action as revealed in [5.37, 5.39 and 5.40].

4.  4.

    *To-Poss*—*Jane* is the one that *possesses the CD* as revealed in [5.42 and 5.43] driven by Jack, the giver.

*Syntactic choices* intuition is largely a reflection of underlying semantic relationships, which means that identical meanings can descend to articles, e.g., [5.37] can also be presented in [5.38 and 5.39], or simplified versions can also be presented in [5.40 and 5.41]. *Syntax* can have several syntactic options that are related to same meanings in semantic meanings. *Semantic analysis* is a major task to offer a suitable linkage between constituent of a *parsed clause* and associated semantic roles related to the *main verb*.

### 5.8.3 Complications in Case Roles

There are four types of complications in case role analysis:

1.  1.

    Syntactic constituents’ ability to indicate semantic roles in several cases, e.g., subject position: *agent* vs. *instrument* vs. *theme*:

    [5.44] *Jack cut the fish*.

    [5.45] *The knife cut the fish*.

    [5.46] *The fish is cut*.

2.  2.

    Syntactic expression option availability, e.g., *agent* and *theme* in different configurations:

    [5.47] *Jack cut the fish*.

    [5.48] *It was the fish that Jack cut*.

    [5.49] *The fish was cut by Jack*.

3.  3.

    Prepositional ambiguity not always introduces the same role, e.g., proposition *by* may indicate either *agent* or *instrument*:

    [5.50] *The meat was cut by Jack*.

    [5.51] *The meat was cut by a knife*.

4.  4.

    Role options in a sentence:

    [5.52] *Jack cut the fish with a knife*.

    [5.53] *The fish was cut by Jack*.

    [5.54] *The fish was cut with a knife*.

    [5.55] *A knife cut the fish*.

    [5.56] *The fish was cut*.

It seems that *semantic roles* act like a *musical conductor* in an orchestra with old syntactic constituents and leave them out at times, but it isn’t as bad as it seems. There are regularities to consider sets of rules which are the beauty of human languages to describe the same idea in different styles and configurations.

There are possible rules in case role, such as:![$$ \boxed{\begin{array}{l}\mathrm{If}\kern0.5em \exists \kern0.5em \mathrm{Agent},\mathrm{it}\ \mathrm{becomes}\ \mathrm{Subject}\\ {}\kern2em \mathrm{Elseif}\kern0.5em \exists \kern0.5em \mathrm{Instrument}\ \mathrm{it}\ \mathrm{becomes}\ \mathrm{Subject}\\ {}\kern3.25em \mathrm{Elseif}\kern0.5em \exists \kern0.5em \mathrm{Theme}\ \mathrm{it}\ \mathrm{becomes}\ \mathrm{Subject}\\ {}\kern0.75em \mathrm{Agent}\ \mathrm{preposition}\ \mathrm{is}\ BY\\ {}\kern1em \mathrm{Instrument}\ \mathrm{preposition}\ \mathrm{is}\ BY\ \mathrm{if}\ \mathrm{no}\ \mathrm{agent},\mathrm{else}\ \mathrm{WITH}\kern0.75em \end{array}} $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ4.png)(5.4)Note that:

1.  1.

    They are general rules; some verbs may have exceptions.

2.  2.

    Every syntactic constituent can only fill-in one case at a time.

3.  3.

    No case role can appear twice in the same rule.

4.  4.

    Only NPs of the same case role can be cojoined in the rule.

#### 5.8.3.1 Selectional Restrictions

*Selectional restrictions* are methods to restrict types of certain roles to be used for semantic consideration. For instance:

1.  1.

    *Agents* must be *animate objects*, i.e., a living thing such as a person, *Jack*.

2.  2.

    *Instruments* must be *inanimate objects*, i.e., nonliving things such as *rock*.

3.  3.

    Themes are types that may be *dependent on verbs* e.g. *window* relates to the verb *break.*

Such constraints can be applied to the following examples to check whether they make sense or not:

*   [5.57] *Someone* *assassinated* *the President* vs

*   [5.58] *The spider* *assassinated* *the fly*. ☒

Nevertheless, additional rules can be deployed to state that *assassinate* has *intentional* or *political killing* such that [5.58] may be incorrect. In fact, such a method is usually applied for semantic analysis to be discussed in Chap. [6](#533412_2_En_6_Chapter.xhtml).

## 5.9 First-Order Predicate Calculus

### 5.9.1 FOPC Representation Scheme

*FOPC* (Dijkstra and Scholten [1989](#533412_2_En_5_Chapter.xhtml_CR8); Goldrei [2005](#533412_2_En_5_Chapter.xhtml_CR14)) can be used as a framework to derive semantic representation of a sentence/utterance. Although it is imperfect, it is still the most straightforward mechanism to interpret meanings as other alternatives are finite and complex for implementation. In most cases, they become notational variants in which the quintessential parts are the same regardless of the variant to select.

FOPC supports:

1.  1.

    *Reasoning* in *truth* condition analysis to respond *yes* or *no* questions.

2.  2.

    *Variables* in general cases through variable binding at responses and storage.

3.  3.

    *Inference* to respond beyond KB storage on new knowledge.

This choice is neither arbitrary nor determined by practical application. FOPC reflects natural language semantics as it was designed by humans.

### 5.9.2 Major Elements of FOPC

FOPC consists of four major elements: (1) terms, (2) predicates, (3) connectives, and (4) quantifiers.

1.  1.

    **Terms**

    Terms are object names with three representations: (a) constants, (b) functions, and (c) variables.

    *Constants* refer to the specific object described in sentence/utterance, e.g., Jack, IBM.

    *Functions* refer to concepts expressed as genitives such as brand name, location, e.g., *Brandname(Mercedes)*, *LocationOf(KFC)* can be regarded as single-argument predicate.

    *Variables* refer to objects without reference which object is referred to, like variables *x*, *y, and z* used in a mathematical equation *x + y = z* (e.g., *a, b, c, x, y, z*) They are frequently used in FOPC for query and inferencing operations.

2.  2.

    **Predicates**

    *Predicates* (Epstein [2012](#533412_2_En_5_Chapter.xhtml_CR10)) refer to a predicate notion in traditional grammar that traces back to *Aristotelian logic* (Parry and Hacker [1991](#533412_2_En_5_Chapter.xhtml_CR18)). A *predicate* is regarded as the property of a subject that has or is characterized by. It can be considered as the expression of fact to the relations that link up some fixed number of objects in a specific domain, e.g., *he talks*, *she cries*, *Jack plays football*, etc. *Predicates* are often represented with capital letters like *Buy* or *Play* in FOPC and combine with object names to form a proposition, e.g., *Drive(Mercedes)*, *Drive(Mercedes, Jack)*, *Drive(Mercedes, x)*, *Drive(Mercedes, Jack, UIC, Starbucks)*, *Drive(car, x, org, dest)*.

3.  3.

    **Connectives**

    *Connectives* refer to proposition combinations. *Conjunctions* (*and* as in English, written as *&* or Λ), *disjunctions* (*or* as in English, written as V), and *implications* (*if-then* as in English, written as → or ⊃). *Negation* (*not* as in English, written as ¬ or ~) is also regarded as a *connective*, even though it operates on a single proposition.

4.  4.

    **Quantifiers**

    *Quantifiers* refer to generalizations. There are two major kinds of quantifiers: *universal* (*all* as in English, written as ∀) and existential (*some* as in English, written as ∃). The term *first-order* in FOPC means that this logic only uses quantifiers to generalize *objects*, but never onto *predicates*.

    A FOPC *context-free grammar* (CFG) specification is shown in Fig. [5.4](#533412_2_En_5_Chapter.xhtml_Fig4).

![](images/533412_2_En_5_Chapter/533412_2_En_5_Fig4_HTML.png)

The image illustrates a formal grammar structure for logical formulas. It shows that a "Formula" can be an "AtomicFormula" or involve a connective, quantifier, negation, or parentheses. An "AtomicFormula" consists of a "Predicate" with terms. A "Term" can be a "Function," constant, or variable. Connectives include logical AND, OR, and implication. Quantifiers are universal and existential. Constants are examples like IBM and Tesla. Variables are x, y, z, and so on. Predicates include actions like Drive and Buy. Functions include LocationOf and Brandname.

Fig. 5.4

Context-free grammar (CFG) specification of FOPC

### 5.9.3 Predicate-Argument Structure of FOPC

The *semantics* of human languages usually exhibit certain *predicate-argument* structure by *variables*, e.g., indefinites in generic cases and inferencing. It also uses *quantifiers*, e.g., *every*, *some* to create FOPC flexibility for sentence structures and partial compositional semantics, e.g., *sort of*.

*Predicate-argument* structure refers to *actions, events,* and *relations* that can be determined and represented by *predicates* and *arguments*. Languages exhibit a certain *division-of-labor* in which words/constituents are served as *predicates* and *arguments*, e.g., *predicates* to manifest *verb*, and *arguments* to manifest *different cases of the verb*.

*Predicates* are primarily *verbs (V), VPs, prepositions, adjectives,* and *sentences/utterances*, and sometimes can be *nouns* and even *NPs.* For instance:

*   [5.59] *Helen cries*.

*   [5.60] *Helen speaks to Mary*.

*   [5.61] *Helen speaks loudly*.

*   [5.62] *Helen speaks loudly in the classroom*.

*Arguments* are primarily nouns, nominals, and NPs, but can be other constituents which rely upon the actual context of sentence/utterance. For instance:

*   [5.63] *Jack goes to the bank* vs.

*   [5.64] *He goes to the bank*.

The following shows an FOPC formulation example:

*   [5.65] *Jack gave a pen to Jane*.

![$$ \mathrm{Giving}\left(\mathrm{Jack},\kern0.5em \mathrm{Jane},\kern0.5em \mathrm{Pen}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ5.png)(5.5)

Note that the corresponding FOPC formulation ([5.5](#533412_2_En_5_Chapter.xhtml_Equ5)) is precisely in Fillmore’s case role theory that *give* conveys a three-argument predicate: (1) *Agent* which is *Jack* as the *giver*; (2) *Possess* which is *Jane* as the *recipient*; and (3) *Theme* which is the *pen* as the *direct object*.

It can have other configurations to describe the same predicate logic; for example:![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Pen},\mathrm{Jane}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ6.png)(5.6)![$$ \mathrm{Gave}\left(\mathrm{Jack},\mathrm{Pen},\mathrm{Jane}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ7.png)(5.7)Here are some complex cases with additional constituents:

*   [5.66] *Jack gave Jane a pen for Susan*.

![$$ \mathrm{Giving}\;\left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen},\mathrm{Susan}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ8.png)(5.8)

*   [5.67] *Jack gave Jane a pen for Susan on Monday*.

![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen},\mathrm{Susan},\mathrm{Monday}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ9.png)(5.9)

*   [5.68] *Jack gave Jane a pen for Susan in class on Monday*.

![$$ \mathrm{Giving}\left(\mathrm{Jack},\mathrm{Jane},\mathrm{Pen},\mathrm{Susan},\mathrm{in}\ \mathrm{class},\mathrm{Monday}\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ10.png)(5.10)

Note that all these predicates should be treated individually as their arguments have different overall meanings.

### 5.9.4 Meaning Representation Problems in FOPC

A *predicate* that represents a *verb* meaning, e.g., *give*, has the same argument numbers present as its syntactic categorization frame. It is still difficult to (1) determine the correct *role* numbers for an event, (2) manifest facts about case role(s) associated with the event, and (3) ensure correct inference(s) is/are derived from meaning representation.

According to the above considerations, the FOPC formulation stated in ([5.5](#533412_2_En_5_Chapter.xhtml_Equ5)) is not as useful as it seems it would be preferable if *roles* or *cases* are separated and flexible when deciding the whole FOPC statement like this:![$$ {\displaystyle \begin{array}{c}\exists x,\kern0.5em y\;\mathrm{Borrowing}(x)\wedge \mathrm{Borrow}\mathrm{er}\left(\mathrm{Jack},\kern0.5em x\right)\wedge \mathrm{Borrow}\mathrm{ed}\left(y,\kern0.5em x\right)\\ {}\wedge \mathrm{Borrow}\_\mathrm{to}\left(\mathrm{Jane},\kern0.5em x\right)\wedge \mathrm{Isa}\left(y,\kern0.5em \mathrm{Pen}\right)\end{array}} $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ11.png)(5.11)

Note: Corresponding to Fillmore’s case role theory, *Borrower = Agent*, *Borrowed = Theme*, *Borrow_to = To-Poss.*

Although the notion of predicate relation becomes complicated, it allows more flexibility for sentence/utterance construction.

It may further generalize ([5.11](#533412_2_En_5_Chapter.xhtml_Equ11)) into the following formulation:![$$ {\displaystyle \begin{array}{l}\exists x,\kern0.5em y,\kern0.5em z\;\mathrm{Borrowing}(x)\wedge \mathrm{Borrow}\mathrm{er}\left(w,\kern0.5em x\right)\\ {}\wedge \mathrm{Borrow}\mathrm{ed}\left(y,\kern0.5em x\right)\wedge \mathrm{Borrow}\_\mathrm{to}\left(z,\kern0.5em x\right)\end{array}} $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ12.png)(5.12)

By doing so, it can generate other complicated clauses by applying different predicate combinations. The semantics of NPs and PPS in a sentence plug into slots provided by the template which can allow flexibility to variable argument number associated with an event (predicate).

Event has many roles to cement input with specific category (e.g., pen) on categories and instances declaration. For example:![$$ \mathrm{Isa}\left(\mathrm{MobyDick},\mathrm{Novel},\mathrm{AKO}\;\left(\mathrm{Novel},\mathrm{Literature}\right)\right) $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ13.png)(5.13)

Note: Just like *Isa()* to serve as predicate *Is a*, *AKO()* is a useful predicate to serve as the meaning *a kind of*. In fact, FOPC materializes events so that they can be quantified, and related to other events and objects through a defined set of relationships, and logical connections between closely related instances without meaning assumptions.

### 5.9.5 Inferencing Using FOPC

*Inference* is an important process in FOPC which has the capability to *validate* or *prove* whether a proposition is *true* or *false* from a KB. *Modus Ponens* (MP) is a fundamental inferencing method used in FOPC.

*MP* is a mode of reasoning from a hypothetical proposition. If the *antecedent* is *true*, then the *consequent* should be also *true*. In other words, MP is a kind of *deductive reasoning* in the form of: *P implies Q*, i.e., *If P is true, then Q must also be true*. Its rule may be written in sequent notation as:![$$ P\to Q\kern1.6em \mathrm{or}\kern1.6em P\mid -Q $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ14.png)(5.14)where *P*, *Q*, and *P* → *Q* are statements or propositions in a formal language, and ├ is a metalogical symbol, meaning that *Q* is a syntactic consequence of *P* and *P* → *Q* in a logical system. MP rule justification in a classical two-valued logic is given by a *truth table* as shown in Table [5.1](#533412_2_En_5_Chapter.xhtml_Tab1)Table 5.1

Truth table of MP in two-valued logic

| P | Q | P → Q |
| --- | --- | --- |
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

The following example uses a *Tesla car* to demonstrate how FOPC works in *logic inference*. It has three statements to process:![$$ \boxed{\begin{array}{l}\mathrm{ElectricCar}\;\left(\mathrm{Tesla}\right)\\ {}\underline {\forall x\kern0.62em \mathrm{ElectricCar}(x)\to \mathrm{Fuel}\left(x,\mathrm{Electricity}\right)}\\ {}\kern3.33em \mathrm{Fuel}\left(\mathrm{Tesla},\mathrm{Electricity}\right)\end{array}} $$](images/533412_2_En_5_Chapter/533412_2_En_5_Chapter_TeX_Equ15.png)(5.15)

Note: The first statement says *Tesla* is an *electric car*, the second statement says for all electric cars *x*, if a car is an electric car, the fuel being used must be electricity.

The above predicate *ElectricCar (Tesla)* matches the *antecedent* of the rule, so based on simple MP deduction to conclude that *Fuel(Tesla, Electricity)* is a *True* statement.

In fact, MP can be applied in *Forward* and *Backward Reasoning* modes.

*Forward Reasoning (FR)*, also called *normal mode,* is used in normal situations by adding all facts into a KB to invoke all applicable implication rules to examine clause correctness or new knowledge addition.

*Backward Reasoning (BR)* is MP that operates in reverse mode to prove specific proposition or called *query* in computer science, i.e., to examine whether the query formula is true by its presence in KB, or without negative implication or facts on return query results.

Exercises

1.  5.1.

    What is *meaning representation*? Explain why *meaning representation* is important in NLP. Give one or two examples to support your answer.

2.  5.2.

    State and explain five major categories of *meaning representation*. Give an example to support your answer.

3.  5.3.

    State and explain four common types of meaning representation in NLP. For each type, use the following sample sentence/utterance [5.70] [5.69] *Jack buys a new flat in London* to illustrate how they work for meaning representation.

4.  5.4.

    What are the three basic requirements for meaning representation? Give two examples for each requirement to support your answer.

5.  5.5.

    What is canonical form? How canonical form is applied to meaning representation. For sample sentence/utterance [5.70] [5.69] *Jack buys a new flat in London*, give five variations of this sentence and work out the canonical form in the forms of FOPC and semantic net.

6.  5.6.

    What is inference? Explain why inference is vital to NLP and the implementation of NLP applications such as Q&A chatbot.

7.  5.7.

    What is Fillmore’s Theory of universal cases? State and explain six major case roles of Fillmore’s Theory in meaning representation. Use an example to illustrate.

8.  5.8.

    What is the complication of Fillmore’s Theory in meaning representation by using several examples? Explain how it can be solved.

9.  5.9.

    What are the four basic components of FOPC? State and explain their roles and function in FOPC formulation.

10.  5.10.

    What is MP in inferencing? In addition to MP, state and explain other possible inferencing methods that can be applied to FOPC in meaning representation.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_6](https://doi.org/10.1007/978-981-96-3208-4_6)

# 6. Semantic Analysis

Raymond Lee^([1](#533412_2_En_6_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 6.1 Introduction

### 6.1.1 What Is Semantic Analysis?

*Semantic analysis* (Cruse [2011](#533412_2_En_6_Chapter.xhtml_CR8); Goddard [1998](#533412_2_En_6_Chapter.xhtml_CR12); Kroeger [2019](#533412_2_En_6_Chapter.xhtml_CR15)) can be considered as the process of identifying meanings from texts and utterances by analyzing grammatical structure relationships between words, tokens of written texts, or verbal communications in NLP.

*Semantic analysis* *tools* can assist organizations to extract meaningful information from unstructured data automatically such as emails, conversations, and customers’ feedback. There are many ways ranging from complete ad-hoc domain-oriented techniques to some theoretical but impractical methods. It is a sophisticated task for a machine to perform interpretation due to complexity and subjectivity involved in human languages. Semantic analysis of natural language captures text meaning with contexts, sentences, and grammar logical structures (Bender and Lascarides [2019](#533412_2_En_6_Chapter.xhtml_CR5); Butler [2015](#533412_2_En_6_Chapter.xhtml_CR6)).

*Semantic analysis* is a process to transform linguistic inputs to meaning representation and stamina for machine-learning tools like text analysis, search engines, and chatbots. From the computer science perspective, semantics can be considered as a group of words, phrases, or clauses that provide concern-specific context to language, or clues to word meanings and relationships. For instance, a successful semantic analysis will base on quantity methods such as word frequency and context on location to generate cognitive connection between the clause *giant panda is a portly folivore found in China* and its semantic meaning instead of just the name *panda* it stands for.

### 6.1.2 The Importance of Semantic Analysis in NLP

*Semantic analysis* (Goddard [1998](#533412_2_En_6_Chapter.xhtml_CR12); Sowa [1991](#533412_2_En_6_Chapter.xhtml_CR25)) is important to conscious of knowledge relevance and information about *meaning*, e.g., *giant panda* characteristics, comparisons with other panda species, evolution history, related news and information.

It ensures that the contents are relevant to the understanding of (1) *user*, (2) *content*, and (3) *context* presence in NLP. The problem with establishing relationships between contents and context is that most data-driven technology cannot comprehend contextual message of the sentence (phrase or clause) it conveys. If the understanding of context and user’s behavior has a deep semantic level, it can produce content relevance and resonant experience.

There are many automatic classification systems today with a purely *bag-of-words* approach to identify relevant features and determine document meanings. Few use *correlation* and *collocation* to account for words that have several meanings based on the context. Nevertheless, none uses full semantic analysis for words’ meanings. But this is markedly required to interpret a document correctness because language, especially English language, is ambiguous. English nouns have an average of five to eight synonyms; e.g., *run* has more than 100 common meanings like *running toward the finish line*, *run to a meeting*, *run a company*, *the machine is running, tears ran down her face*, *ran for president*, *run him a couple thousand dollars,* etc. If a bag of words is used as features, the software will never be able to distinguish between important facts and irrelevant information leading to imprecise classification results and ambiguities.

### 6.1.3 How Human Is Good in Semantic Analysis?

Humans extract abstract ideas and notions like breathing without awareness. Take the meaning of *apple* as an example, when discussing the concept of *apple,* they referred to *fruit* consumed regularly. But now, a majority refer to the brand name *Apple* that dominates mobile phone and computer industry. In other words, humans are competent to extract context surrounding *words, phrases, objects, scenarios* and compare information with *prior experience,* *common sense*, and *world knowledge* to construct overall *meanings* in a text or conversation. These analyses outputs will be used to predict outcome with incredible accuracy, but algorithm and computer capacity upgrades had modified habitual practices to fit in with machine learning and NLP allowing machine-driven semantic analysis becomes reality. Such machine-learning-based semantic analysis schemes can assist in revealing the meanings in online messages and conversations and determine answers to questions without manually extracting relevant information from large volumes of unstructured data. The truth is semantic analysis aims to *make sense of everything* from words to languages in daily life.

## 6.2 Lexical vs. Compositional Semantic Analysis

### 6.2.1 What Is Lexical Semantic Analysis?

*Lexical semantic analysis* (Cruse [1986](#533412_2_En_6_Chapter.xhtml_CR9)) is a subfield of *linguistic semantics* to study word’s compositionality, grammar, structure mechanisms, and the relationships between *word senses* and their usages.

The analytical unit in *lexical semantics* is called *lexical unit*, which includes not only words, but also partial words, affixes (subunits), compound words, and phrases, collectively referred to as *lexical terms*. *Lexical units* are catalog of words called *lexicon* of a language. *Lexical semantics* can be interpreted as the relationship between *lexical terms*, *sentence/utterance syntax*, and *its meaning*.

*Lexical semantics* analyzes the meaning of lexical items in relation to language and syntactic structure. This field of study involves the following:

1.  1.

    Classifying and decomposing lexical terms and tokens.

2.  2.

    Examining the similarities and differences in lexical semantic structures across languages.

3.  3.

    Reviewing the correlation between a sentence's lexical and syntactic meaning with its semantic meaning.

*Lexical relation* in lexical semantic involves the analysis of meaning or word relevance in lexical level and includes homonymy, polysemy, metonymy, synonyms, antonyms, and hyponymy and hypernymy to be studied in word sense and relation section.

### 6.2.2 What Is Compositional Semantic Analysis?

*Compositionality* is a concept in the philosophy of language that posits the meaning of a complex expression in a sentence or utterance depends not only on the meanings of individual words but also on their syntactic structure and arrangement. From a linguistic perspective, a sentence or utterance can be considered compositional if its meaning arises from both the meaning of its constituent words and how those words are syntactically linked together.

In a compositional language, the meaning of a sentence or utterance is derived solely from the meanings of the words that comprise it and their syntactic relationships. Thus, compositional semantics focuses on investigating the meaning of a sentence or utterance as a whole, rather than analyzing the individual words in isolation. The underlying logic is that words collectively create the overall meaning of the sentence or utterance, rather than merely combining their individual meanings. For example:

*   [6.1] *Andrew likes Jane = > likes (Andrew, Jane)* vs.

*   [6.2] *Jane likes Andrew = > likes (Jane, Andrew)*

Although individual meaning of every single word in these sentences/utterances is the same due to different words’ arrangement, their meanings and predicate logics can be different.

*Compositional semantics* is to study the meaning of complex language units such as sentences, paragraphs, or documents. It is vital to transform the information represented by language units into a formal representation which consists of (1) symbolic and (2) vectorial representations.

*Symbolic representations* are meanings expressed as a logical formula by inferential mechanisms, or graph-based representations expressed by graphical transformation.

*Vectorial representations* are methods based on *distributional semantics* such as word embeddings to represent meaning as word vectors in multidimensional space.

Currently, only *vectorial representations* are widely used, as it is challenging to ensure the consistency of large sets of logical propositions based on textual input due to problematic inferential mechanisms. Moreover, there is no consensus on suitable graph-based representations, such as semantic networks, for expressing the meanings of linguistic entities, nor are there appropriate operations for applying these representations.

## 6.3 Word Senses and Relations

### 6.3.1 What Is Word Sense?

*Word sense* is a crucial concept for interpreting the meanings of words in linguistics. For example, the word “bank” can have over 20 different word senses in a dictionary, each with a distinct meaning depending on the context and syntactic structure in which it is used. Some of these senses include the following:

1.  1.

    Financial organizations that accept deposits and use funds for lending operations (noun).

    [6.3] *Jack goes to the bank and withdraws some money*.

2.  2.

    Inventory or stock that keeps for emergencies (noun).

    [6.4] *Jack goes to the food bank to acquire some food*.

3.  3.

    A container with an opening on top to store money (noun).

    [6.5] *His coin bank was empty*.

4.  4.

    A sloping land besides a slope or body of water (noun).

    [6.6] *Jack stands beside the bank of a river (noun)*.

5.  5.

    A long plie or ridge (noun).

    [6.7] *Jack digs a bank of earth*.

6.  6.

    Enclose with a bank (verb).

    [6.8] *bank roads*.

7.  7.

    Cover with ashes to control the flames (verb).

    [6.9] *Bank a fire*.

8.  8.

    Tip laterally (verb).

    [6.10] *The pilot had to bank the aircraft*.

9.  9.

    A fighter maneuvers the aircraft to tip laterally (noun).

    [6.11] *F19 fighter went into a steep bank*.

10.  10.

    Similar objects are arranged in a row (noun).

    [6.12] *He operated a bank of switches.*

### 6.3.2 Types of Lexical Semantics

There are six types of commonly used lexical semantics: (1) homonymy, (2) polysemy, (3) metonymy, (4) synonyms, (5) antonyms, and (6) hyponymy and hypernymy.

#### 6.3.2.1 Homonymy

*Homophones* are words that are spelled and pronounced the same but have different meanings. The word *homonym* comes from prefix *homo-* that stands for *same* and suffix *-nym* that stands for *name*.

*   Example 1: bank[1]: financial institution vs. bank[2]: slopping land:

*   [6.13] *He went to the bank and withdrew some cash*.

*   [6.14] *He was standing at the bank of the lake in the forest*.

*   Example 2: bat[1]: a sporting club for ball hitting vs. bat[2]: a kind of flying mammal:

*   [6.15] *He handles his bat skillfully during the game*.

*   [6.16] *Bats live the longest as compared with other species of similar size.*

*   Example 3: play[1]: light-hearted recreational activity for amusement vs. play[2]: the activity of doing something in an agreed succession:

*   [6.17] *This Shakespeare play is excellent*.

*   [6.18] *It is still my play*.

There are two related concepts with *homonymy*: (1) *homographs* are usually defined as words that have the same spelling with different pronunciations and (2) *homophones* are words that share same pronunciation regardless of spellings as examples above. Further, *homographs* are words with the same spellings, and *heterographs* are words that share the same pronunciation but different spellings, e.g., *chart vs. chat,* peace vs. piece, right vs. write.

*Homonymy* often causes problems in the following NLP applications:

1.  1.

    Information retrieval confusion, e.g., *cat scan.*

2.  2.

    Machine translation confuses foreign languages’ meanings:

    e.g., bank[1]—financial institution; bank (English) → la banque (French).

    [6.19] *He goes to the bank and withdraws some cash*. (English)

    [6.20] *Il va à la banque et retire de l’argent*. (French)

    e.g., bank[2]—sloping land, bank (English) → la rive (French)

    [6.21] *He lived by the bank of the lake*. (English)

    [6.22] *Il habitait au bord du lac*. (French)

3.  3.

    text-to-speech confusion:

    e.g., *bass* (string instrument) vs. *bass* (fish).

#### 6.3.2.2 Polysemy

*Polysemy* are words with the same spellings but different in meanings and context. The difference between *homonymy* and *polysemy* is delicate and subjective.

*   For example, bank

*   [6.23] *The bank was built in 1866*. (financial building)

*   [6.24] *He withdrew some money from the bank early this morning*. (financial organization)

In fact, many commonly used words are polysemy with multiple contexts and meanings in different sentence situations.

*   For example, *get* is a commonly used word that has at least three distinct meanings.

*   [6.25] *I get an apple from the basket*. (have something)

*   [6.26] *I get it*. (understand)

*   [6.27] *She gets thinner*. (reach or cause to a specified state or condition)

#### 6.3.2.3 Metonymy

*Metonymy* is a kind of *figure-of-speech* in which one word or phrase is replaced by another association.

*It* is also a rhetorical strategy to describe the periphery of nucleus indirectly, as in describing someone’s outfit to individual’s characteristics. It is regarded as a systematic relationship between senses, or systematic polysemy, e.g., *college*, *hospital,* and *museum* can all stand for building with semantic relationship between that building and an institution.

*Metonymy* and *metaphor* have fundamental differences in functions. *Metonymy* is about referring a method of designation or component identification or symbolic linkage with association, e.g., *crown* for monarchy or *royalty*. *Metaphor* is about understanding and interpretation in contract. It is a means to understand or explain a phenomenon by another description. For instance:

*   [6.28] *Her business rises like phoenix*.

#### 6.3.2.4 Zeugma Test

*Zeugma* is the usage of a word(s) that make(s) sense in one way but not the other. Examples of *zeugma* that caused conflicts in semantics:

*   [6.29] *Wage neither war nor peace*.

*   – There is a term to *wage war* but is literally incorrect to say to *wage peace*.

*   [6.30] *He watched the brightness of lightning and the pounding of thunderstorm*.

*   – He can only *watch lightning* but not *thunder*.

The *zeugma test* in semantic analysis consists of using a putatively ambiguous expression in a sentence in which several of its putative meanings are crowded together, whether it makes sense or not. Let’s use the word *serve* as example:

*   [6.31] *Which United Airlines flights serve dinner*?

*   [6.32] *Does Jack serve the Army*?

*   [6.33] *Do United Airlines flights serve dinner and the Army*?

It showed that there are two different senses of *serve* though [6.33] may sound odd.

#### 6.3.2.5 Synonyms

*Synonyms* are words with the same meaning in some or all contexts. They usually appear in language in different contexts, such as formal and informal language, daily conversations, and business correspondence. Synonyms have modest meaning when used, although they have the same meaning, e.g., *create/make*, *start/begin*, *big/huge*, *attempt/try*, *house/mansion*, *pretty/beauty*. *Synonyms* have two l*exemes* if they are interchangeable in all cases and retain the same meaning.

However, there are very few *truths* synonymy in the real-world situation as to whether two words are truly *synonyms*. The logic behind this is if they are different words, then they must mean something else or have some context differences in usage and cannot be the same in all situations. In many cases, two words are not exactly interchangeable when they appear, even though many aspects of the meaning are the same. These words are used and mean differently due to concepts of politeness, slang, register, genre, etc.

*   For example, *large vs. big* (are they *exactly* the same?)

*   [6.34] *This building is very big* vs.

*   [6.35] *This building is very large*.

*   [6.36] *Janet is her big sister* vs.

*   [6.37] *Janet is her large sister*.

Although both words have same meanings in the description of *size*, the word *big* has an additional notion of older in terms of *seniority* description.

#### 6.3.2.6 Antonyms

*Antonyms* are the word sense between words with opposite context meanings. It is a place which other sense relations do not occupy synonym regardless of human tendency to categorize experience in dichotomous contrast that is not easily judged.

However, the notion of antonyms is immeasurable. Humans understand the concept of *opposite* from childhood, encounter them in daily life, and even use *antonyms* as a kind of a cognitive method to organize notions, concepts, and experiences, e.g., *big vs. small, dark vs. bright, hot vs. cold, in vs. out*. Antonyms can also use to interpret binary, scale, or position *opposition* such as *long vs. short, fast vs. slow, and up vs. down*.

#### 6.3.2.7 Hyponymy and Hypernymy

*Hyponym* is a word sense of another word if the first word sense is specific, denoting a subclass of the other sense in linguistics, e.g., *truck* is a hyponym of *vehicle*, *mango* is a hyponym of *fruit,* and *chair* is a hyponym of *furniture*; or conversely *hypernym/superordinate* (hyper is super), e.g., *vehicle* is a hypernym of *truck*, *fruit* is a hypernym of *mango*, and *furniture* is hypernym of *chair*.

It is interesting to know that hyponymy is not only limited to nouns, but it can also be found in verbs, e.g., *gaze*, *glimpse,* and *stare* are all regarded to specific moment of *seeing*.

*Hyponymy* and *hypernymy* relationship between word sense and relation is regarded as the relationship between class and subclass concepts in *object-oriented programming* (OOP) from the computer science perspective, e.g., the class of *vehicle* has three subclasses: *car, lorry*, and *bus*, while the class of *fruit* can have numerous subclasses such as *apple, orange,* and *mango*; or in reverse manner, the concept *vehicle* is the superclass of *car,* and the concept *fruit* is the superclass of *mango*.

Further, words that have *hyponyms* of the same broader term are hypernym known as *co-hyponyms.* The semantic relationship between each of the more specific words, e.g., *daisy* and *rose*, and the broader term, e.g., *flower*, is called *hyponymy* or *inclusion*, which has the same situation for word sense relation of *co-hypernymy*.

*Hyponymy* has (1) *extensional*, (2) *entailment*, (3) *transitive*, and (4) *IS-A hierarchy* characteristics:

1.  1.

    *Extensional* is the class represented by the parent extension, including the class represented by hyponym, e.g., the relations between vehicle and truck.

2.  2.

    *Entailment* is a hyponym sense A of sense B if A entails B.

3.  3.

    *Transitive means if* A entails B and B entails C, then A entails C, e.g., *truck, vehicle*, *transport* where *truck* is a hyponymy of *vehicle* and *vehicle* is a hyponymy of *transpor*t, so *truck* is a hyponymy of *transport*.

4.  4.

    *IS-A hierarchy* where *A IS-A B (or A IsA B)*, and *B subsumes A* in OOP.

#### 6.3.2.8 Hyponyms and Instances

*Hyponyms* have notions of *instance* and *class*. In linguistics, an *instance* can be considered as a proper noun with a unique entity. For example, *New York* is an instance of *city*; *USA* is an instance of *country*. It is regarded as the relationship between *class vs. object* in object programming.

In short, *class* is the notion of things and objects, whereas *object* is the instance of class, e.g., *person* is a *class* concept to describe an individual person, while *Jack* is an *object*, which is an *instance* of that *class* concept.

A simple test: the relationship between *car* and *Tesla*, are they *class-object* relationship or *class-subclass* relationship?

## 6.4 Word Sense Disambiguation

### 6.4.1 What Is Word Sense Disambiguation (WSD)?

*Word sense* *disambiguation (WSD)* (Agirre and Edmonds [2007](#533412_2_En_6_Chapter.xhtml_CR1)) is a well-known challenge in computational linguistics that involves the identification for *correct semantic meaning* of words used in sentences/utterances. WSD is the ability to determine which meaning of a word is activated when a word is used in a specific context of NLP*.*

*Lexical ambiguity* is one of the initial problems that any NLP system may encounter. In summary, POS tagging is applied to resolve *syntactic ambiguity*, while WSD is applied to resolve *semantic ambiguity*. However, it is always difficult to resolve semantic rather than syntactic ambiguity. Consider distinct sense for the word *bass* examples:

*   [6.38] *Jane hates to hear the bass sound*.

*   [6.39] *Jack is eating fried bass*.

It has completely different word sense in which [6.38] represents a musical instrument and [6.39] represents a type of fish. So, by using WSD the two sentences can be interpreted as follows:

*   [6.40] *Jane hates to hear the bass/instrument sound*.

*   [6.41] *Jack is eating fried bass/fish*.

### 6.4.2 Difficulties in WSD

There are five major concerns in WSD: (1) difference meaning across dictionaries, (2) POS tagging, (3) inter-judge variance, (4) pragmatics (discourse), and (5) sense discreteness.

1.  1.

    Difference **meaning across dictionaries.**

    A problem with WSD is sense decision as dictionaries and thesauri offer several word divisions into senses. Many WSD research papers have commonly used WordNet (WordNet [2022a](#533412_2_En_6_Chapter.xhtml_CR27)) as the reference word sense corpus for English. It can be considered as a comprehensive lexicon that is composed of word concepts and their semantic relations with other concepts (e.g., synonyms). For example, the concept of *car* is interpreted as *{car, auto, automobile, machine, motorcar}*. BabelNet ([2022](#533412_2_En_6_Chapter.xhtml_CR4)) is a recent multilingual encyclopedic dictionary with multilingual WSD.

2.  2.

    **POS tagging**.

    WSD and POS tagging involve disambiguation or tagging with words. However, algorithms used for one tend not to work well for the other, mainly because a word’s POS is primarily determined by adjacent one to three words versus word sense determined by more distant words in many cases. For example, the success rate of POS tagging algorithms is around 96% versus 75% in WSD with supervised learning (SL) current research and findings (Agirre and Edmonds [2007](#533412_2_En_6_Chapter.xhtml_CR1)).

3.  3.

    **Inter-judge variance**.

    WSD system test results on a task are usually compared to ones by humans. While it is easy to attribute POS to texts, it is difficult in training to mark word senses. Since human performance serves as the standard, it is an upper limit for computer performance. However, humans fared much better at coarse-grained discrimination than at fine-grained discrimination and it is the reason for the research of the former to put the test in recent WSD evaluation exercises.

4.  4.

    **Pragmatics** **(discourse).**

    *Pragmatics* and *discours*e are complex problems in NLP. Many AI researchers believe that one cannot analyze meanings of words without some form of sensible *ontology analysis* and *world knowledge* at a pragmatic level. Also*,* *common sense* is sometimes required to distinguish words such as pronouns in anaphors or cataphors of the text.

5.  5.

    **Sense discreteness**.

    The *notion* of word sense is sometimes unpredictable and controversial. Most can agree on semantic interpretation at the level of *coarse-grained* *homographs*, but going down to *fine-grained polysemy* can lead to disagreement. For example, Senseval-2 (Preiss [2006](#533412_2_En_6_Chapter.xhtml_CR21)) uses fine-grained sensory distinctions, with only 85% of the annotated words that can agree with. Word meanings are infinitely variable, in principle are dependent on context, and cannot be easily broken down into distinct or separate submeanings.

### 6.4.3 Method for WSD

WSD commonly used methods include (1) knowledge base (KB), (2) SL, (3) semi-supervised learning, and (4) unsupervised learning (UL) (Agirre and Edmonds [2007](#533412_2_En_6_Chapter.xhtml_CR1); Preiss [2006](#533412_2_En_6_Chapter.xhtml_CR21)).

1.  1.

    *KB* is a method mainly based on dictionaries, thesauri, and lexical knowledge databases. They don’t need corpus evidence for disambiguation. The Lesk method (Lesk [1986](#533412_2_En_6_Chapter.xhtml_CR16)) is a pioneering dictionary-based method introduced by Prof. Michael Lesk in 1986\. The Lesk definition and its algorithm aim to measure the overlap between the meaning definitions of all words in a context. Kilgarriff and Rosenzweig ([2000](#533412_2_En_6_Chapter.xhtml_CR14)) simplified the Lesk definition to measure the overlap between meaning definition of a word and current context, meaning the correctness of identifying one word at a time, the current context being the set of words in surrounding sentence/utterance or paragraph (Ayetiran and Agbele [2016](#533412_2_En_6_Chapter.xhtml_CR3)).

2.  2.

    *SL* methods are standard machine-learning techniques applying semantically annotated corpora to train disambiguation. These methods assume that context alone can provide sufficient evidence to clarify meaning, so verbal knowledge and reasoning are considered unnecessary. A context is interpreted as a set of word features that contains information about surrounding words. Support Vector Machines (SVMs) and memory-based learning are commonly used SL methods for WSD. However, they are usually computationally intensive and require large manually labeled corpora to produce satisfactory results.

3.  3.

    Since many WSD problems lack training corpora, *semi-supervised methods* are applied on both labeled and unlabeled data, which require only amount of annotated text and a large amount of plain unannotated text, as well as bootstrapping from starting data. The bootstrapping method starts with a small amount of starting data for each word, either with manually labeled training examples or with a small set of triggering decision rules. The seed value is intended to train an initial classifier with some supervised method. This classifier is then applied on the unlabeled portion of corpus to extract a larger training set with the safest classification. This process is repeated to train each new classifier until the entire corpus is exhausted or the maximum number of iterations is reached. Other semi-supervised techniques apply large unlabeled corpora to provide co-occurrence information to complement labeled corpus perspectives to help supervised models adapt to different domains.

4.  4.

    *UL* methods assume that similar meanings appear in similar contexts, that is why *perceptions* can be induced from texts by clustering word occurrences using a similarity measure of context. This task is called *word sense induction* or *discrimination*. UL methods can overcome knowledge acquisition bottlenecks due to their independence from manual work. Although the performance is lower than other methods mentioned above, fair comparison is hard as the induced senses should link up to a known word sense dictionary.

## 6.5 WordNet and Online Thesauri

### 6.5.1 What Is WordNet?

*WordNet* (WordNet [2022a](#533412_2_En_6_Chapter.xhtml_CR27)) is a lexical corpus of words with over 200 languages with adjectives, adverbs, nouns, and verbs grouped into a set of synonyms where each word in WordNet has a distinct concept. It is organized by concepts and meanings against a dictionary in alphabets. Since traditional dictionaries were created by humans, a lexical resource is required for computers effecting WordNet that is applicable in NLP. It is available for public access and free download with statistical information as shown in Table [6.1](#533412_2_En_6_Chapter.xhtml_Tab1).Table 6.1

WordNet basic statistical information

| Category | Unique strings |
| --- | --- |
| Noun | 117,798 |
| Verb | 11,529 |
| Adjective | 22,479 |
| Adverb | 4481 |

WordNet’s structure is an integral tool for computational linguistics and NLP implementations. It resembles a thesaurus and group words by meanings. However, they have basic differences: (a) WordNet indicates *word senses* in addition to *word forms*. As a result, words that are found near one another in the network are semantically related or even synonym with each other. (b) WordNet encodes semantic relations among words, whereas words in a thesaurus do not follow a distinct pattern other than the similarity in surface meaning.

### 6.5.2 What Are Synsets?

*WordNet* can be considered as a network of words connected by lexical and semantic relations. Nouns, verbs, adjectives, and adverbs are combined into a group of cognitive synonyms called *synsets* with each expressing a specific concept. *Synsets* are associated with conceptual semantics and lexical relationships such as hyponyms and antonyms. WordNet contains over 117,000 *synsets*. Each of these *synsets* is associated with other in a small number of conceptual relationships.

A *synset* contains a short definition called a *gloss*, and one or more short sentences describing how members of synset are used in most contexts. Word forms with many different meanings are represented in different synsets. This is the form of each form-meaning pair in WordNet. Each synonym group is a synset within a WordNet term, and synonyms that are part of a synset are lexical variants of that concept. Figure [6.1](#533412_2_En_6_Chapter.xhtml_Fig1) shows a synset tree for the synset concept *book* and all concept relationships with all other related synsets. Meaningful related words and concepts in the generated network can be browsed from the WordNet browser (WordNet [2022b](#533412_2_En_6_Chapter.xhtml_CR28)).![](images/533412_2_En_6_Chapter/533412_2_En_6_Fig1_HTML.png)

A concept map centered around the word "book," displaying various related terms. Lines connect "book" to words like "publication," "account book," "record book," "Bible," and "Quran," indicating different contexts and meanings. Some branches further divide into terms like "ledger," "script," "volume," and "register," illustrating the diverse associations and uses of the word "book."

Fig. 6.1

Synset concept of *book* in WordNet

### 6.5.3 Knowledge Structure of WordNet

A WordNet structure is concepts of word relationship in a WordNet network to arrange same concepts in similar interchange contexts in Fig. [6.2](#533412_2_En_6_Chapter.xhtml_Fig2). These words are unordered sets grouped into synsets and linked with small conceptual relations. An example of synset structure *benefit* arrayed synonyms *profit* with definitions and examples as shown in Fig. [6.3](#533412_2_En_6_Chapter.xhtml_Fig3). Benefit(profit) is defined as an advantage or profit gain from something. For example, *He receives benefits of computers trade*.![](images/533412_2_En_6_Chapter/533412_2_En_6_Fig2_HTML.png)

A flowchart illustrating the relationship between synsets and synonyms within WordNet. The diagram consists of seven interconnected boxes labeled "synset," with arrows indicating the flow of information. The top row has three synset boxes connected sequentially. The middle row has two synset boxes connected, with a bidirectional arrow labeled "WordNet" linking the middle and top rows. The bottom row has two synset boxes leading to a final box labeled "synonyms."

Fig. 6.2

Basic knowledge structure of WordNet

![](images/533412_2_En_6_Chapter/533412_2_En_6_Fig3_HTML.png)

Flowchart illustrating the use of the `synsets` function for the word "benefit." The top box shows `arr = synsets('benefit')`. Arrows lead to three boxes labeled "profit," "revenue," and "yield," representing lemma names from `arr[0].lemma_names()`. Another arrow from "profit" points to a definition box: "an advantage or profit gained from something," linked to an example box: "he receives benefits of computers trade," representing `arr[0].definition()` and `arr[0].example()`.

Fig. 6.3

Example of knowledge structure of synset *benefit*

### 6.5.4 What Are Major Lexical Relations Captured in WordNet?

*Super-subordinate* relation, also called *hypernymy, hyponymy*, or *IS-A relation* is a frequently used relation among synsets. It links generic synsets such as {*furniture, piece_of_furniture*} to subconcepts like {*chair*} and {*armchair*}. Thus, WordNet indicates that synset *furniture* consists of synset *chair*, which in turn includes synset *armchair*; conversely, synsets like *chair* or *armchair* make up the synset *furniture*. In fact, the synset tree goes up to *root-node* {*entity*}.

As said, such hyponym relation is transitive in nature, e.g., if an *armchair* is a kind of *chair* and if a *chair* is a kind of *furniture*, then an *armchair* is a kind of *furniture*. WordNet distinguishes between types (general nouns) and instances (specific people, countries, and geographic entities), e.g., *book* is a type of *publication*, and *Abraham Lincoln* is an instance of *President.* Instances are always denoted as *leaves (terminal nodes*) in synset tree hierarchies.

Major lexical relations include the following:

*   *Synonymy*: words with similar meaning.

*   *Polysemy*: words with more than single sense.

*   *Hyponymy**/**Hypernymy*: *IS-A* relation between words.

*   *Meronymy/Holonymy*: *part-whole* relation between words.

*   *Antonymy*: opposite meanings between words.

*   *Troponymy*: applicable for verbs, e.g., whisper is troponym of speak.

Table [6.2](#533412_2_En_6_Chapter.xhtml_Tab2) shows the major lexical relation capture in WordNet with examples.Table 6.2

Major lexical relations captured in WordNet with examples

| Semantic relation | Syntactic category | Examples |
| --- | --- | --- |
| Synonymy (similar) | N, V, Aj, Av | pipe, tube rise, ascend sad, unhappy rapidly, speedily |
| Antonymy (opposite) | Aj, Av, (N, V) | wet, dry powerful, powerless friendly, unfriendly rapidly, slowly |
| Hyponymy (subordinate) | N | sugar maple, maple maple, tree tree, plant |
| Meronymy (part) | N | brim, hat gin, martini ship, fleet |
| Troponomy (manner) | V | march, walk whisper, speak |
| Entailment | V | drive, ride divorce, marry |

Note: N = Nouns, Adj = Adjectives, V = Verbs, Av = Adverbs

### 6.5.5 Applications of WordNet and Thesauri?

*WordNet* and *Thesauri* applications include information extraction, information retrieval, question answering, medical informatics, and machine translation. WordNet has another common usage to determine word similarity with algorithms proposed, including to measure the distance(s) among words in WordNet synset graphs (trees), e.g., counting the number of edges among synsets. Intuitive words or synonyms are close to meaning. Many WordNet-based world similarity algorithms are implemented in a Perl package called WordNet::Similarity and a Python package using NLTK and SpaCy will be explored in the second part of NLP workshops.

## 6.6 Other Online Thesauri: MeSH

### 6.6.1 What Is MeSH?

*Medical Subject* *Thesaurus**, aka.* *MeSH* (MeSH [2022](#533412_2_En_6_Chapter.xhtml_CR19)) is a hierarchically organized vocabulary for indexing, cataloging, and searching biomedical- and health-related information created by the US National Library of Medicine (NLM). *MeSH* contains subject headings that appear in MEDLINE/PubMed, NLM catalog, and other NLM databases. It consists of 177,000 entries and 26,142 biomedical titles, and continues to soar as the literature expands. The 2020 edition contains more than 25,000 subject headings, 4400 approximately more since its launch in 1960\. These headings are organized into an 11-level hierarchy with 83 subheadings. *MeSH* can be freely used via US NLM’s online *MeSH browser* (MeSH [2022](#533412_2_En_6_Chapter.xhtml_CR19)). *MeSH* headings are organized in a knowledge tree with 16 major branches:

A. Anatomy, B. Organisms, C. Diseases, D. Chemicals and Drugs, E. Analytical Diagnostics and Therapeutic Techniques and Equipment, F. Psychiatry and Psychology, G. Phenomena and Processes, H. Disciplines and Occupations, I. Anthropology, Education, Sociology and Social Phenomena, J. Technology, Industry, Agriculture, K. Humanities, L. Information Science, M. Named Groups, N. Health Care, V. Publication Characteristics, and Z. Geographicals.

*MeSH* *glossary* contains several entry terms intended to be synonyms for canonical title terms in addition to a hierarchical set of canonical terms.

### 6.6.2 Uses of the MeSH Ontology

*MeSH* *ontology* usage includes the following:

1.  1.

    Synonyms as entry terms, e.g., *sucrose and saccharose.*

2.  2.

    Hypernyms from hierarchy, e.g., *sucrose is a glycosyl glycoside.*

3.  3.

    Index in *MEDLINE/PubMed* databases such as bibliographic database NLM contains 20 million journal articles with 10–20 *MeSH* *terms* manually assigned to each article.

## 6.7 Word Similarity and Thesaurus Methods

### 6.7.1 Introduction

A *synonym* can be considered as a binary relationship between two *synonyms* or *non-synonyms*. *Similarity* or distance is a looser measure when two words share more semantic features with each other. *Similarity* is a relationship between sensations, e.g., *bank* is usually not like *slope*, but in some cases, they may have the same meaning, e.g., *bank*[*1*] is similar to *fund*[*3*], and *bank*[*2*] is similar to *slope*[*5*], in which the similarity can be calculated by word sense relationship in a sentence.

*Word similarity* is important because a good measure can be used in information retrieval, question answering, machine translation, natural language generation, language modeling, automatic paper scoring, and even plagiarism detection.

The difference between *word similarity* and *word relation* is that similar words are almost synonyms, e.g., *car, bicycle* are similar in concept but not a kind of *Is-A* relation, whereas related words can be related in any way, e.g., *car, gasoline* are highly related but not similar in semantic meaning.

There are two types of *similarity algorithms*: (1) *thesaurus**-based algorithms* and (2) *distributional algorithms*. *Thesaurus-based algorithms* are designed to examine adjacent words in a *hypernym hierarchy* with similar annotations or definitions. *Distribution algorithms* are designed to examine words with similar *distributional contexts*.

### 6.7.2 Path-Based Similarity

*Path-based similarity* aims to examine two concepts in general. The two concepts are similar if they are in the vicinity of thesaurus hierarchy. *Synset tree* (graph), the distance (path) between two synset nodes, can provide a good indication of semantic similarity between two concepts. This evaluation method is known as *path-based similarity* measurement. Figure [6.4](#533412_2_En_6_Chapter.xhtml_Fig4) shows an example of path-based similarity for the concept *car*. Note that all concepts have a path value of 1 point to themselves.![](images/533412_2_En_6_Chapter/533412_2_En_6_Fig4_HTML.png)

A hierarchical diagram illustrating the classification of objects. At the top is "object," branching into "artifact." "Artifact" splits into "instrumentality" and "article." "Instrumentality" leads to "transport," then "vehicle," and further to "wheeled vehicle," which divides into "automotive" and "motorcycle." "Automotive" branches into "car" and "truck," while "motorcycle" leads to "minibike." "Article" branches into "ware," then "tableware," and finally "cutlery," ending with "fork." Blue arrows with numbers indicate relationships between different nodes.

Fig. 6.4

Path-based similarity for a concept related to *car*

*   For example:

*   *pathlen(car, car) = 1*

*   *pathlen(car, automotive) = 2*

*   *pathlen(car, truck) = 3*

*   *pathlen(car, minibike) = 5*

*   *pathlen(car, transport) = 5*

*   *pathlen(car, artifact) = 7*

*   *pathlen(care, tableware) = 10*

*   *pathlen(car, fork) = 12*

In general:![$$ {\displaystyle \begin{array}{c}\mathrm{path}\mathrm{len}\left({c}_1,{c}_2\right)=1+\mathrm{nos}.\mathrm{of}\ \mathrm{edges}\ \mathrm{in}\ \mathrm{the}\ \mathrm{shortest}\ \\ {}\mathrm{path}\ \mathrm{at}\ \mathrm{hypernym}\ \mathrm{graph}\ \mathrm{between}\ \mathrm{sense}\ \mathrm{nodes}\ c1\ \mathrm{and}\ c2\end{array}} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ1.png)(6.1)where pathlen(*c*[1], *c*[2]) ranges from 0 to 1.The path-based similarity simpath(*c*[1]*,c*[2]) of two nodes (concepts) is given by:![$$ \mathrm{simpath}\left({c}_1,{c}_2\right)=\frac{1}{\mathrm{pathlen}\left({c}_1,{c}_2\right)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ2.png)(6.2)![$$ \mathrm{wordsim}\left({w}_1,{w}_2\right)=\max \left(\mathrm{simpath}\left({c}_1,{c}_2\right)\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equa.png)![$$ \forall {c}_1\in \mathrm{senses}\left({w}_1\right),\kern1.25em {c}_2\in \mathrm{senses}\left({w}_2\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ3.png)(6.3)

*   Using *car* concept as example:

*   *simpath(car, car) = 1/1 = 1.0.*

*   *simpath(car, automotive) = 1/2 = 0.50.*

*   *simpath(car, truck) = 1/3 = 0.33.*

*   *simpath(car, minibike) = 1/5 = 0.20.*

*   *simpath(car, transport) = 1/5 = 0.20.*

*   *simpath(car, artifact) = 1/7 = 0.14.*

*   *simpath(car, tableware) = 1/10 = 0.10.*

*   *pathlen(car, fork) = 1/12 = 0.08.*

### 6.7.3 Problems with Path-Based Similarity

Let’s assume every link denotes a uniform distance. It seems that *car* to *minibike* is closer than *car* to *transport* because higher synsets are more *abstract* in synset tree, e.g., *object* is abstract than *artifact*, *transport* is abstract than *vehicle*.

Although *simpath(car, minibike)* and *simpath(car, transport)* have identical values, their *semantic relationship* between each other is different; naturally, synsets in other branch of the synset tree are less related in concept, e.g., *car* vs. *tableware* or even *fork*.

Hence, it is suggested to have a metric that can represent the cost of each edge independently so that words associated with abstract nodes should have less similarity scores.

### 6.7.4 Information Content Similarity

The *information content similarity* metric uses information content (IC) to assess semantic similarity in taxonomy that was first proposed by Prof. Philip Resnik, whose distinguished work *Using information content to evaluate sematic similarity in taxonomy* was published in 1995 (Resnik [1995](#533412_2_En_6_Chapter.xhtml_CR22)).

Let’s define *P(c)* as the probability of a random word in corpus for an instance of concept *c.* There is a unique random variable ranging from words formally associated with each concept in the hierarchy. For a given concept, each observed noun is either a member of the concept with probability *P(c)* or is not a member of the concept with probability *1 − P(c)*. All words are members of the root node entity, i.e., *P(root) = 1*; lower nodes in the hierarchy have lower probability.

Information content similarity is generally determined by counting against the corpus. When applying to *car* concept example, each instance of *car* counts toward frequency of *automotive, wheeled vehicle, vehicle,* etc. So given *word(c)* is the collection of all words that are children of node *c*, the probability of information content similarity *P(c)* in a corpus is given by Eq. [6.4](#533412_2_En_6_Chapter.xhtml_Equ4):![$$ P(c)=\frac{\sum \limits_{w\in \mathrm{words}(c)}\mathrm{count}(w)}{N} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ4.png)(6.4)

Thus, (1) *words(transport) = {transport, wheeled vehicle, automotive, car, truck, motorcycle, minibike}* and (2) *words(automotive) = {car, truck}*.

A synset tree of *car* associated with *P*(*c*) up to transport level in each corpus is shown in Fig. [6.5](#533412_2_En_6_Chapter.xhtml_Fig5).![](images/533412_2_En_6_Chapter/533412_2_En_6_Fig5_HTML.png)

A hierarchical diagram illustrating the classification of transport types with associated probabilities. At the top is "transport" with a probability of 0.415, followed by "vehicle" at 0.225, and "wheeled vehicle" at 0.102\. This branches into "automotive" with a probability of 0.0172, leading to "car" at 0.00872 and "truck" at 0.00117\. Another branch is "motorcycle" with a probability of 0.00249, leading to "minibike" at 0.000537.

Fig. 6.5

Synset tree of “*car*” with associated *P(c)* (up to *transport* level in the corpus)

IC is given by:![$$ \mathrm{IC}(c)=-\log\ P(c) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ5.png)(6.5)where the lowest common subsume (LCS) is given by:![$$ \mathrm{LCS}\left({c}_1,{c}_2\right)=\mathrm{the}\ \mathrm{lowest}\ \mathrm{common}\ \mathrm{subsumer} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ6.png)(6.6)

That is, the lower node in hierarchy that *subsumes* (is a hypernym of) both *c*[1] and *c*[2] is ready to apply IC as a similarity metric.

### 6.7.5 The Resnik Method

*The* *Resnik method* (Resnik [1995](#533412_2_En_6_Chapter.xhtml_CR22), [1999](#533412_2_En_6_Chapter.xhtml_CR23)) refers to the similarity between two words that are in the vicinity of their common information. It is defined to measure the most informative common ICs, i.e., (lowest) *subsumer* (MIS/LCS) of two nodes, given by:![$$ {\mathrm{sim}}_{\mathrm{Resnik}}\left({c}_1,{c}_2\right)=-\log\ P\left(\mathrm{LCS}\left({C}_1,{C}_2\right)\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ7.png)(6.7)

### 6.7.6 The Dekang Lin Method

*The* *Dekang Lin method* was proposed by Prof. Dekang Lin with his work *Information-Theoretic Definition of Similarity* at ICML in 1998 (Lin [1998](#533412_2_En_6_Chapter.xhtml_CR17)). It determines not only the similarity between concepts A and B what they have in common but also the differences between them. It concerns (1) *commonality* and (2) *difference*. *Commonality*, denoted by *IC(common(A,B))*, means A and B are more in common that has more *similarity*. *Difference*, denoted by *IC(description(A,B) − IC(common(A,B))*, means more differences between A and B that has less *similarity*.

*Similarity* theorem is similarity between A and B measured by the ratio between amount of information required to state commonality of A and B, and the information required to describe what A and B are:![$$ \mathrm{simLin}\left(A,B\right)-\log\ P\left(\mathrm{common}\left(\mathrm{A},\mathrm{B}\right)\right)/\log\ P\left(\mathrm{description}\ \left(\mathrm{A},\mathrm{B}\right)\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ8.png)(6.8)He further modified the *Resnik method* demonstrating that information in common is twice the LCS IC given by:![$$ \mathrm{SimLin}\left({c}_1,{c}_2\right)=\frac{2x\log\ P\left(\mathrm{LCS}\left({c}_1,{c}_2\right)\right)}{\log\ P\left({c}_1\right)+\log\ P\left({c}_2\right)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ9.png)(6.9)Using *car* concept as example:![$$ {\displaystyle \begin{array}{c}\mathrm{SimLin}\left(\mathrm{car},\mathrm{minibike}\right)=\frac{2x\ \log\ P\left(\mathrm{wheeled}\ \mathrm{vehicle}\right)}{\log\ P\left(\mathrm{car}\right)+\log\ P\left(\mathrm{minibike}\right)}\\ {}=\frac{2x\ \log\ P(0.102)}{\log\ P(0.00872)+\log\ P(0.000537)}=0.372\end{array}} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equb.png)![$$ {\displaystyle \begin{array}{c}\mathrm{SimLin}\left(\mathrm{car},\mathrm{truck}\right)=\frac{2x\ \log\ P\left(\mathrm{automotive}\right)}{\log\ P\left(\mathrm{car}\right)+\log\ P\left(\mathrm{truck}\right)}\\ {}=\frac{2x\ \log\ P(0.0172)}{\log\ P(0.00872)+\log\ P(0.00117)}=0.707\end{array}} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equc.png)

This calculation showed that *car* is related to *truck* than *minibike* at *hierarchy tree* in Table [6.5](#533412_2_En_6_Chapter.xhtml_Tab5)

### 6.7.7 The (Extended) Lesk Algorithm

*The (extended)* *Lesk algorithm* uses a thesaurus-based algorithm to measure glosses which contain similar words for concept similarity. For instance, *drawing paper* is a type of paper for *drafting, including the art of transferring designs from specially prepared paper to a glass, wood, or even metal surface*.

For all *n*-word phrases which appear in two glosses:

1.  1.

    Add a score of *n*².

2.  2.

    *Paper* and specially prepare for 1 + 2² = 5.

3.  3.

    Evaluate the overlaps for other relations which define glosses of hypernyms and hyponyms.

The extended Lesk for similarity (sim[eLesk]) is given by:![$$ {\mathrm{sim}}_{\mathrm{eLesk}}\left({c}_1,{c}_2\right)=\sum \limits_{r,q\in \mathrm{RELS}}\mathrm{overlap}\left(\mathrm{gloss}\left(r\left({c}_1\right)\right),\mathrm{gloss}\left(q\left({c}_2\right)\right)\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ10.png)(6.10)

## 6.8 Distributed Similarity

### 6.8.1 Distributional Models of Meaning

*Distributional models* of meaning can be considered as a kind of *vector-space models* of meaning. Prof. Zellig Harris (1909–1992) claimed that *oculist and eye-doctor… occur in almost the same environments…* (Harris [1954](#533412_2_En_6_Chapter.xhtml_CR13)), which means A & B is *synonym* if *A and B have almost identical environment*s. Sir John R Firth (1890–1960) also stated that *you shall know a word by the company it keeps!* (Firth [1957](#533412_2_En_6_Chapter.xhtml_CR11)):

*   [6.41] *A bottle of Baileys is on the table*.

*   [6.42] *Many coffee drinkers like Baileys*.

*   [6.43] *Baileys will make you drunk*.

*   [6.44] *We make Baileys out of Irish whiskey and cream*.

Humans can guess *Baileys* from context words is an *alcoholic coffee beverage flavored with cream and Irish whiskey*. This means that two words are *semantically similar* if they are similar in the context of the word being used for algorithm interpretation.

### 6.8.2 Word Vectors

*Word vector* is a vector of *weights*. In a simple *1-of-N* encoding, every element in the vector is associated with a word in vocabulary. Word encoding is vector where the corresponding element is set to one, and other elements are zero.

Given a target word *w*, assume there is a binary feature *f*[*i*] for each *N* word in lexicon *v*[*i*], the word vector is given by:![$$ W=\left({f}_1,{f}_2,{f}_3,\dots {f}_N\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ11.png)(6.11)Apply to above *Baileys’* example, if *w = Baileys*, *f*[*1*] *= coffee*, *f*[*2*] *= whiskey*, *f*[*3*] *= beer*, *f*[*4*] *= cream*, …![$$ w=\left(1,1,0,1,\dots \right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ12.png)(6.12)

### 6.8.3 Term-Document Matrix

Text data is denoted as a matrix in this method. The rows represent sentences from the data to be analyzed, and columns represent words of the matrix. Each cell is the counting of term *t* in a document *d:tf*[*t,d*], and each document is a counter vector in **ℕͮ** .

Table [6.3](#533412_2_En_6_Chapter.xhtml_Tab3) shows a *term-document matrix* to investigate the relationships of four important words: *battle*, *soldier*, *fool,* and *trick* from six famous literatures: *As You Like It, Henry V, Julius Caesar,* and *Twelfth Night* extracted from *The Complete Works of Shakespeare* by William Shakespeare (1564–1616) (Shakespeare [2021](#533412_2_En_6_Chapter.xhtml_CR24)), *The Adventures of Sherlock Holmes* (Doyle [2019](#533412_2_En_6_Chapter.xhtml_CR10)) and *Moby Dick* by Herman Melville (1819–1891) (Melville [2012](#533412_2_En_6_Chapter.xhtml_CR18)).Table 6.3

Term-document matrix of six famous English literature

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 1 | 1 | 8 | 15 | 1 | 20 |
| soldier | 2 | 2 | 12 | 36 | 0 | 4 |
| fool | 37 | 58 | 1 | 5 | 3 | 7 |
| trick | 1 | 3 | 1 | 1 | 3 | 3 |

It showed that:

1.  1.

    Two documents *Julius Caesar* and *Henry V* are similar if their term-document vectors are similar as in Table [6.4](#533412_2_En_6_Chapter.xhtml_Tab4).

2.  2.

    Each word is a count vector in **ℕ**^D as a row. Table [6.5](#533412_2_En_6_Chapter.xhtml_Tab5) shows row vector for the word *fool* across these six documents.

3.  3.

    Two words are semantically similar if their word vectors are similar, e.g., *fool* and *trick*. It makes sense because they are related to each other *semantically* as compared to *battle* and *soldier* as shown in Table [6.6](#533412_2_En_6_Chapter.xhtml_Tab6).

Table 6.4

Term-document matrix comparison by document vectors

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 1 | 1 | 8 | 15 | 1 | 20 |
| soldier | 2 | 2 | 12 | 36 | 0 | 4 |
| fool | 37 | 58 | 1 | 5 | 3 | 7 |
| trick | 1 | 3 | 1 | 1 | 3 | 3 |

Table 6.5

Illustration of count vector for six document domain

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 1 | 1 | 8 | 15 | 1 | 20 |
| soldier | 2 | 2 | 12 | 36 | 0 | 4 |
| fool | 37 | 58 | 1 | 5 | 3 | 7 |
| trick | 1 | 3 | 1 | 1 | 3 | 3 |

Table 6.6

Sample of two similar words by vector comparison across six documents

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 1 | 1 | 8 | 15 | 1 | 20 |
| soldier | 2 | 2 | 12 | 36 | 0 | 4 |
| fool | 37 | 58 | 1 | 5 | 3 | 7 |
| trick | 1 | 3 | 1 | 1 | 3 | 3 |

A term-context matrix can be formed using smaller context, e.g., *a set of ten successive words from a paragraph or search engine*. A word is now defined by a vector over the number of context words, which can be an entire document, literature, or a list of words in a search engine, etc.

There is an argument as to whether raw counts can be used. *tf-idf (term-frequency and inverse document-frequency)* are commonly used in place of raw term counts for *term-document matrix*, whereas *Positive* *Pointwise Mutual Information* *(**PPMI**)* method is used in place of raw term counts for *term-context matrix*.

### 6.8.4 Pointwise Mutual Information

*Pointwise Mutual Information* *(PMI)* is to evaluate whether events *x* and *y* co-occur more if they are independent, which is given by:![$$ \mathrm{PMI}\left(X,Y\right)={\log}_2\frac{P\left(x,y\right)}{P(x)P(y)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ13.png)(6.13)For word similarity measurement application, Church and Hanks ([1990](#533412_2_En_6_Chapter.xhtml_CR7)) proposed PMI between two words which is given by:![$$ \mathrm{PMI}\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)={\log}_2\frac{P\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)}{P\left({\mathrm{word}}_1\right)P\left({\mathrm{word}}_2\right)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ14.png)(6.14)

Niwa and Nitta ([1994](#533412_2_En_6_Chapter.xhtml_CR20)) proposed *Positive PMI (or* *PPMI**)* by replacing all PMI values less than zero into zero values, which is now commonly used in PMI calculations for document similarity comparison.

### 6.8.5 Example of Computing PPMI on a Term-Context Matrix

Given matrix *F* with *C* columns (contexts) and *W* rows (words) and *f*[*ij*] is the number of times *w*[*i*] occurs in context *c*[*j*], *Positive PMI(**PPMI**)* between *word*[1] and *word*[2] is given by:![$$ \mathrm{PPMI}\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)=\max \left({\log}_2\frac{P\left({\mathrm{word}}_1,{\mathrm{word}}_2\right)}{P\left({\mathrm{word}}_1\right)P\left({\mathrm{word}}_2\right)},0\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ15.png)(6.15)where![$$ \Big\{{\displaystyle \begin{array}{c}\mathrm{PMI}\left(W,C\right),\kern0.5em \mathrm{if}\ \mathrm{PMI}\left(W,C\right)&gt;0\\ {}\kern4.5em 0,\kern0.75em \mathrm{if}\ \mathrm{PMI}\left(W,C\right)&lt;0\end{array}} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ16.png)(6.16)![$$ p\left(W,C\right)=\frac{f_{ij}}{\sum_{i=1}^W{\sum}_{j=1}^C{f}_{ij}},\kern1.25em p\left({W}_i\right)=\frac{\sum_{j=1}^C{f}_{ij}}{N},\kern0.875em p\left({C}_j\right)=\frac{\sum_{i=1}^W{f}_{ij}}{N} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ17.png)(6.17)in which

*   *p*(*W*, *C*) is the probability of considering *target word W* and *context word C* together.

*   *p*(*W*) and *p*(*C*) are the probability of occurring *target word W* and *context word C*, if they are independent, *f* [*ij*] is the number of times *W*[*i*] occurs in context *C*[*j*].

Let’s use the previous document term matrix of six English literatures as example to calculate word and context of total counts and probabilities as shown in Tables [6.7](#533412_2_En_6_Chapter.xhtml_Tab7) and [6.8](#533412_2_En_6_Chapter.xhtml_Tab8).![$$ P\left(W=\mathrm{fool},C=\mathrm{As}\ \mathrm{You}\ \mathrm{Like}\ \mathrm{It}\right)=37/225=0.164 $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equd.png)![$$ P\left(W=\mathrm{fool}\right)=111/225=0.493 $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Eque.png)![$$ P\left(C=\mathrm{As}\ \mathrm{You}\ \mathrm{Like}\ \mathrm{It}\right)=41/225=0.182 $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equf.png)Table 6.7

Term-context matrix of six contexts with word and context total counts

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick | Word |
| --- | --- | --- | --- | --- | --- | --- | --- |
| battle | 1 | 1 | 8 | 15 | 1 | 20 | 46 |
| soldier | 2 | 2 | 12 | 36 | 0 | 4 | 56 |
| fool | 37 | 58 | 1 | 5 | 3 | 7 | 111 |
| trick | 1 | 3 | 1 | 1 | 3 | 3 | 12 |
| Context | 41 | 64 | 22 | 57 | 7 | 34 | 225 |

Table 6.8

Term-context matrix of six contexts with word and context total probabilities

| Context | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick | Word |
| --- | --- | --- | --- | --- | --- | --- | --- |
| battle | 1 | 1 | 8 | 15 | 1 | 20 | 0.204 |
| soldier | 2 | 2 | 12 | 36 | 0 | 4 | 0.249 |
| fool | 37 | 58 | 1 | 5 | 3 | 7 | 0.493 |
| trick | 1 | 3 | 1 | 1 | 3 | 3 | 0.053 |
| Context | 0.182 | 0.284 | 0.098 | 0.253 | 0.031 | 0.151 | 1 |

Let’s calculate PMI score for the word *fool* co-occurred with context from *C*1 = As You Like It based on the above information from Table [6.8](#533412_2_En_6_Chapter.xhtml_Tab8).

Using ![$$ \mathrm{PMI}\left(W,C\right)=\log \frac{p\left(W,C\right)}{p(W)p(C)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_IEq1.png)![$$ \mathrm{PMI}\left(\mathrm{fool},C1\right)=\log \frac{0.164}{0.493\ast 0.182}=0.604 $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ18.png)(6.18)Similarly, the rest of PMI values for this term-context matrix are calculated as follows in Table [6.9](#533412_2_En_6_Chapter.xhtml_Tab9):Table 6.9

Term-context matrix of six contexts with PPMI values

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 0.000 | 0.000 | 0.576 | 0.252 | 0.000 | 1.057 |
| soldier | 0.000 | 0.000 | 0.785 | 0.931 | – | 0.000 |
| fool | 0.604 | 0.608 | 0.000 | 0.000 | 0.000 | 0.000 |
| trick | 0.000 | 0.000 | 0.000 | 0.000 | 2.084 | 0.503 |

Note that: ![$$ \mathrm{PPMI}\left(W,C\right)=\left\{\begin{array}{c}\mathrm{PMI}\left(W,C\right),\mathrm{if}\ \mathrm{PMI}\left(W,C\right)&gt;0\\ {}0,\mathrm{if}\ \mathrm{PMI}\left(W,C\right)&lt;0\end{array}\right\} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_IEq2.png) from ([6.16](#533412_2_En_6_Chapter.xhtml_Equ16)).

### 6.8.6 Weighing PMI Techniques

It is noted that PMI is biased toward infrequent events from above matrix, e.g., rare words have high PMI values. There are two possible methods to improve PMI values: (1) apply *add-k smoothing*, e.g., *add-1* *smoothing* and (2) assign rare words with higher probabilities.

### 6.8.7 Add-K Smoothing in PMI Computation

Since PMI is usually biased with infrequent events, add-K smoothing method can be solution. For example, apply *add-2* *smoothing* (i.e., set *k* = 2) in every cell of co-occurrence matrix as in Table [6.10](#533412_2_En_6_Chapter.xhtml_Tab10) and see how it works.Table 6.10

Term-context matrix of six contexts with word and context total count with add-2 smoothing

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick | Word |
| --- | --- | --- | --- | --- | --- | --- | --- |
| battle | 3 | 3 | 10 | 17 | 3 | 22 | 58 |
| soldier | 4 | 4 | 14 | 38 | 2 | 6 | 68 |
| fool | 39 | 60 | 3 | 7 | 5 | 9 | 123 |
| trick | 3 | 5 | 3 | 3 | 5 | 5 | 24 |
| Context | 49 | 72 | 30 | 65 | 15 | 42 | 273 |

The corresponding probability matrix after *add-2* *smoothing* is shown in Table [6.11](#533412_2_En_6_Chapter.xhtml_Tab11).Table 6.11

Term-context matrix of six contexts with word and context total prob. with add-2 smoothing

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick | Word |
| --- | --- | --- | --- | --- | --- | --- | --- |
| battle | 0.011 | 0.011 | 0.037 | 0.062 | 0.011 | 0.081 | 0.212 |
| soldier | 0.015 | 0.015 | 0.051 | 0.139 | 0.007 | 0.022 | 0.249 |
| fool | 0.143 | 0.220 | 0.011 | 0.026 | 0.018 | 0.033 | 0.451 |
| trick | 0.011 | 0.018 | 0.011 | 0.011 | 0.018 | 0.018 | 0.088 |
| Context | 0.179 | 0.264 | 0.110 | 0.238 | 0.055 | 0.154 | 1.000 |

The *term-context matrix* with PPMI values after applying *add-2* *smoothing* is shown in Table [6.12](#533412_2_En_6_Chapter.xhtml_Tab12).Table 6.12

Term-context matrix of six contexts with PPMI values with add-2 smoothing

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 0.000 | 0.000 | 0.450 | 0.208 | 0.000 | 0.902 |
| soldier | 0.000 | 0.000 | 0.628 | 0.853 | 0.000 | 0.000 |
| fool | 0.569 | 0.615 | 0.000 | 0.000 | 0.000 | 0.000 |
| trick | 0.000 | 0.000 | 0.129 | 0.000 | 1.333 | 0.303 |

It may have certain improvement in PPMI values giving the rate context words theoretically.

However, there were not many improvements in this case.

Another method to achieve this is by raising context probabilities to a certain factor *α*, say 0.8.![$$ {\mathrm{PPMI}}_{\alpha}\left(w,c\right)=\max \left(\log \frac{P\left(w,c\right)}{P(w){P}_{\alpha }(c)},0\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ19.png)(6.19)where ![$$ {P}_{\alpha }(c)=\frac{\mathrm{count}{(c)}^{\alpha }}{\sum_c\mathrm{count}{(c)}^{\alpha }} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_IEq3.png)For example: say *P(a) = 0.95* and *P(b) = 0.05*:![$$ {P}_{\alpha }(a)=\frac{0.95^{0.8}}{0.95^{0.8}+{0.05}^{0.8}}=0.913,\kern1.25em {P}_{\alpha }(b)=\frac{0.05^{0.8}}{0.95^{0.8}+{0.05}^{0.8}}=0.083\. $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ20.png)(6.20)Results using *α* = 0.8 and 0.9 are shown in Tables [6.13](#533412_2_En_6_Chapter.xhtml_Tab13) and [6.14](#533412_2_En_6_Chapter.xhtml_Tab14) respectively.Table 6.13

Term-context matrix of six contexts with PPMI values with *α* = 0.80

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 0.000 | 0.000 | 0.144 | 0.000 | 0.000 | 0.625 |
| soldier | 0.000 | 0.000 | 0.435 | 0.581 | – | 0.000 |
| fool | 0.369 | 0.373 | 0.000 | 0.000 | 0.000 | 0.000 |
| trick | 0.000 | 0.000 | 0.000 | 0.000 | 1.315 | 0.000 |

Table 6.14

Term-context matrix of six contexts with PPMI values with *α* = 0.90

|   | As You Like It | Twelfth Night | Julius Caesar | Henry V | Adv of Sherlock Holmes | Moby Dick |
| --- | --- | --- | --- | --- | --- | --- |
| battle | 0.000 | 0.000 | 0.460 | 0.137 | 0.000 | 0.941 |
| soldier | 0.000 | 0.000 | 0.711 | 0.858 | – | 0.000 |
| fool | 0.587 | 0.592 | 0.000 | 0.000 | 0.000 | 0.000 |
| trick | 0.000 | 0.000 | 0.000 | 0.000 | 1.798 | 0.217 |

### 6.8.8 Context and Word Similarity Measurement

When applying context and world similarity measurement against context and *word vector*, remember that cosine for computing similarity is given by:![$$ \cos \left(\overrightarrow{v},\overrightarrow{w}\right)=\frac{\overrightarrow{v}\cdotp \overrightarrow{w}}{\left|\overrightarrow{v}\Big\Vert \overrightarrow{w}\right|}=\frac{\sum_{i=1}^N{v}_i{w}_i}{\sqrt{\sum_{i=1}^N{v_i}^2}\sqrt{\sum_{i=1}^N{w_i}^2}} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ21.png)(6.21)where *v*[*i*] is PPMI value for *word v* in *context i*; *w*[*i*] is PPMI value for *word w* in *context I*; and cos(*v,w*) is the cosine similarity of *v* and *w*.*Context* and *word similarity* measurement of six literatures is shown in Table [6.15](#533412_2_En_6_Chapter.xhtml_Tab15).Table 6.15

Context and word similarity from six sample literatures

|   | C1:As You Like It | C2:Twelfth Night | C3:Julius Caesar | C:4Henry V | C5:Adv of Sherlock Holmes | C6:Moby Dick | Wx * Wx | W4 * Wx | Sim(W4, Wx) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W1:battle | 1 | 1 | 8 | 15 | 1 | 20 | 692 | 90 | 0.077 |
| W2:soldier | 2 | 2 | 12 | 36 | 0 | 4 | 1462 | 68 | 0.035 |
| W3:fool | 37 | 58 | 1 | 5 | 3 | 7 | 1511 | 247 | 0.124 |
| W4:trick | 1 | 3 | 1 | 1 | 3 | 3 | 24 |   |   |
| Cx * Cx | 1375 | 3378 | 210 | 1547 | 19 | 474 |   |   |   |
| C1 * Cx |   | 2154 | 70 | 273 | 115 | 290 |   |   |   |
| Sim(C1, Cx) |   | 0.453 | 0.044 | 0.093 | 0.082 | 0.157 |   |   |   |

For context comparison, cosine similarity measurement is performed *between C1 As You Like It* and other five literatures, in which *cosine (C1, C2)* have the highest *0.453* as compared to others ranging from *0.044 (C3:Julius Caesar)* to *0.157 (C6:Moby Dick)*. It showed that it makes sense as the context of *As You Like It* has theme similarity with *Twelfth Night* than other literatures.

For word comparison, comparison is performed at *W4: trick* with three other words across six literatures, in which cosine *W4:trick, W3:fool* have the highest similarities among other two words *W1:battle* and *W2:Solder* which in fact they are related in meanings and English usage.

It also showed other possible similarity measurements including *Jaccard, Dice*, and *JS*s methods given by:![$$ {\mathrm{sim}}_{\mathrm{Jaccard}}\left(\overrightarrow{v},\overrightarrow{w}\right)=\frac{\sum_{i=1}^N\min \left({v}_i,{w}_i\right)}{\sum_{i=1}^N\max \left({v}_i,{w}_i\right)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ22.png)(6.22)![$$ {\mathrm{sim}}_{\mathrm{Dice}}\left(\overrightarrow{v},\overrightarrow{w}\right)=\frac{2x{\sum}_{i=1}^N\min \left({v}_i,\kern0.5em {w}_i\right)}{\sum_{i=1}^N\left({v}_i+{w}_i\right)} $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ23.png)(6.23)![$$ {\mathrm{sim}}_{JS}\left(\overrightarrow{v}\ \Big\Vert \overrightarrow{w}\right)=D\left(\overrightarrow{v\ }|\frac{\overrightarrow{v}+\overrightarrow{w}}{2}\right)+D\left(\overrightarrow{w\ }|\frac{\overrightarrow{v}+\overrightarrow{w}}{2}\right) $$](images/533412_2_En_6_Chapter/533412_2_En_6_Chapter_TeX_Equ24.png)(6.24)

### 6.8.9 Evaluating Similarity

Like N-grams, similarity methods have (1) *intrinsic* and (2) *extrinsic evaluation schemes*. *Intrinsic evaluation* refers to the correlation between similarity scores of algorithms and human words. *Extrinsic evaluation*, also called *task-based* or *end-to-end evaluation*, refers to detect misspellings, *WSD*, and use in grading essays or TOEFL multiple-choice vocabulary tests.

Exercises

1.  6.1.

    What is semantic analysis? State and explain the importance of semantic analysis in NLP. Give two examples to illustrate.

2.  6.2.

    State and explain how humans are good in semantic analysis. Give two examples to support your answers.

3.  6.3.

    What is the difference between lexical vs. compositional semantic analysis? Give two examples for each to support your answers.

4.  6.4.

    What is word sense in linguistic? State and explain any five basic types of lexical semantics and their word senses. Give two examples for each to illustrate.

5.  6.5.

    What is zeugma is linguistic and why is important in NLP? Give two examples to illustrate how zeugma test is used for testing semantic correctness of sentences/utterances.

6.  6.6.

    What are the major concerns and difficulties encountered in WSD. Give an example for each concern to support your answers.

7.  6.7.

    State and explain four major methods to tackle WSD. Which one(s) is(are) commonly used in NLP application nowadays to tackle WSD? Why?

8.  6.8.

    What are synsets in WordNet framework? Give two examples on how it works to support your answers.

9.  6.9.

    What is path-based similarity in semantic analysis? Use *book* as the basic synset to construct a synset tree like Table [6.4](#533412_2_En_6_Chapter.xhtml_Tab4) and calculate all the related path-based similarity between different concepts related to *book*.

10.  6.10.

    Based on the synset tree created in question 6.9, calculate the similarity values by using: (1) the Resnik method and (2) the Dekang Lin method, and compare them with the ones calculated in 6.9.

11.  6.11.

    What is distributed similarity? State and explain methods used for distributed similarity measurement.

12.  6.12.

    Use four famous literatures: (1) Moby Dick (Melville [2012](#533412_2_En_6_Chapter.xhtml_CR18)), (2) Little Women by Louisa Mary Alcott (1832–1888) (Alcott [2017](#533412_2_En_6_Chapter.xhtml_CR2)), (3) The Adventures of Sherlock Holmes (Doyle [2019](#533412_2_En_6_Chapter.xhtml_CR10)), and (4) War and Peace by Leo Tolstoy (1828–1910) (Tolstoy [2019](#533412_2_En_6_Chapter.xhtml_CR26)) as context documents, and select any four words (wisely) to illustrate how term-context matrix, PMI, and PPMI are used for document and word similarity measurement in semantic analysis.

13.  6.13.

    Repeat question 6.12 by using the add-K smoothing method for PMI/PPMI calculations (with *k* = 1 and 2) and different values of *α* and compare them with results found in 6.12\. Explain why it can/cannot be improved.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_7](https://doi.org/10.1007/978-981-96-3208-4_7)

# 7. Pragmatic Analysis and Discourse

Raymond Lee^([1](#533412_2_En_7_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 7.1 Introduction

*Pragmatics and discourse analysis* (Bender and Lascarides [2019](#533412_2_En_7_Chapter.xhtml_CR3); Cruse [2011](#533412_2_En_7_Chapter.xhtml_CR5); Goddard [1998](#533412_2_En_7_Chapter.xhtml_CR7); Kroeger [2019](#533412_2_En_7_Chapter.xhtml_CR16)) focus on the study of language in its *contextual meaning*, distinguishing it from earlier discussions on word-level *semantics, syntax, grammatical relations, meaning representation*, and *semantic analysis*.

*Pragmatics analysis* focuses on *context meaning*. Discourse analysis studies social context in written and spoken language. They consist of structured, coherent, and cohesive sets of sentences or utterances to reflect what constitutes an utterance versus a set of unrelated sentences and how the text is related.

There are two types of *discourse* in daily life: (1) *monologu*e and (2) *dialogue*. A *monologue* is a one-way communication between a *speaker (writer)* and an *audience (reader)*, e.g., read or write a book, watch a TV show or a play, listen to a speech, attend a presentation or a lecture that depends on the deposition of dialogue. *Dialogue* refers to participation in turn to speaker and hearer. It has a two-way or multiple ways of communications.

There are also two types of *dialogue* (1) *human-to-human*, e.g., daily conversations, group discussions, and (2) (a) *human-to-computer interaction* (HCI), e.g., conversational agent, chatbot in NLP, and (b) *computer-to-computer interaction* (CCI), e.g., cross-machine verbal communication in smart city and intelligent transportation system, multi-agent-based bargain and negotiation systems.

## 7.2 Discourse Phenomena

There are many discourse phenomena that can be solved naturally by humans, but some like *coreference resolutions (CR)* require a lot of effort by machines to solve.

### 7.2.1 Coreference Resolution

*CR* (Bender and Lascarides [2019](#533412_2_En_7_Chapter.xhtml_CR3); Goddard [1998](#533412_2_En_7_Chapter.xhtml_CR7)) is the task of identifying all linguistic expressions, also known as *mentions*, that correspond to real-world entities described in a text. These mentions are assembled and replaced with the correct pronouns and noun phrases (NPs). It’s simple for humans, but machines make mistakes all the time. For example:

*   [7.1] *Jack saw Andrew in the examination hall. He looked nervous.*

*   [7.2] *Jack saw the student in the examination hall. He looked nervous.*

Humans and machine will likely consider the first subject mentioned in foregoing sentence or utterance as reference to pronoun of the following sentence. For instance, *He* in [7.1] will refer to *Jack*. However, coreference resolution from human perspective in [7.2] will consider *He* may not refer to *Jack* but *the student* as it is natural and logical to relate *student* with examination.

Example below is more obvious:

*   [7.3] *Jane talked to Amy about her examination result. She looked worried.*

*   [7.4] *Jane talked to Amy about her examination result. She felt sorry about it.*

*She* in [7.3] should refer probably to *Amy* who is worried as she participated in the examination instead of *Jane*.

*She* in [7.4] should probably refer to *Jane* instead of *Amy* participating in the examination but *Jane* is more likely to *feel sorry* as empathy to *Amy*.

Humans can discern the above naturally by context, common sense, or world knowledge but confound computers to develop judgment.

### 7.2.2 Why Is It Important?

Let’s look at some standard situations prior to complex coreference resolution cases:

*   [7.5] *Jack gives Ian 1000 dollars. He is generous.* (original sentence).

*   [7.6] *Jack gives Ian 1000 dollars. Jack is generous*. (with coreference resolution)

*   or compact cases handled by computer satisfactorily:

*   [7.7] *I voted for Jack as he is more aligned to my values*, *Ian said*. (original sentence).

*   [7.8] *Ian voted for Jack as Jack is more aligned to Ian’s values, Ian said*. (with coreference resolution)

From The Adventures of Sherlock Holmes (Doyle [2019](#533412_2_En_7_Chapter.xhtml_CR6)):

*   [7.9] *I was seized with a keen desire to see Holmes again, and to know how was employing his extraordinary powers.* (original sentence).

*   [7.10] *Watson was seized with a keen desire to see Holmes again, and to know how Holmes was employing Holmes’ extraordinary powers*. (with coreference resolution)

or more challenging sentences of famous discourse from *A Scandal in Bohemia*:

*   [7.11] *To Sherlock Holmes, she is always* “*the woman*.*” I have seldom heard him mention her under any other name.* (original sentence).

*   [7.12] *To Sherlock Holmes, Irene Adler is always “the woman*.*” Watson has seldom heard Holmes mention Irene Adler under any other name.* (with coreference resolution)

[7.11] is more challenging as the reference name *Irene Adler* for *she* did not occur, but after two sentences, there is no emotion akin to affection for *Irene Adler*.

This phenomenon is called *cataphor* to acquire meaning from a subsequent word or phrase in linguistics.

The subsequent phrase (or word group) is called *antecedent* or a referent against anaphora, a rhetorical term for a phrase (or word group) repetition at the start of consecutive sentences/utterances used in many English sentences’ construction; i.e., [7.5], [7.7], [7.9] are reference terms mentioned repetitively prior to pronoun replacement.

*CR* is a versatile tool suitable for many NLP applications, including *text understanding and analysis*, *information retrieval and extraction*, *text summarization, machine translation,* and even *sentiment analysis*. This is a great way to get unambiguous sentences that computers can understand.

### 7.2.3 Coherence and Coreference

#### 7.2.3.1 What Is Coherence?

In linguistics, *coherence* (Bender and Lascarides [2019](#533412_2_En_7_Chapter.xhtml_CR3); Goddard [1998](#533412_2_En_7_Chapter.xhtml_CR7)) refers to *meaning relationships* between individual units, which can be *sentences (discourses)* or *textual statements*. Texts appear to have logical and semantical consistency for reader or hearer due to these relations.

*Coherence-oriented* text analysis is primarily concerned with the construction and configuration of meaning in a text; that is, how various components are connected to make the text meaningful to recipient as a random sequence of disjointed phrases and clauses.

In other words, if a text has coherence, its parts are well connected and head for the same direction. Without coherence, a discussion or utterance may neither make sense nor be followed by the audience. It has both verbal and written language significance.

Here are some coherence examples:

*   [7.13] *History* *reveals that* *humans* *have come a long way from birth.* *They* *have invented many* *new technologies* *that improve the standard of living. However,* *technologies* *that are supposed to provide us a better world sometimes end-up to disaster, such as the invention of* *nuclear weapons, environmental pollution, and the extinction of some animal species.*

In [7.13], coherence terms *History → humans → They → technologies → nuclear weapons* with repetitive terms and concepts provide a stream of idea flow and knowledge for hearer or reader to understand the message conveyed in this passage.

#### 7.2.3.2 What Is Coreference?

*Coreference* (*coreference*) appears when two (or group of) terms refer to the same person or thing with a unified reference to achieve linguistic coherence. For example:

*   [7.14] *Jack said Helen would arrive soon, and she did.*

*   – *Helen* and *she* refer to the same person.

Conference is not always trivial to determine, e.g.:

*   [7.15] *Jack said he would join the term* vs.

*   [7.16] *Jack told Ian to come, he smiled*.

When comparing [7.15] vs. [7.16], [7.15] is trivial as there is only one subject (noun) that *he* can refer to (i.e., *Jack*), while *he* in [7.16] can refer to either *Jack* or *Ian*.

Determining *coreferential expressions* is important in many NLP applications, such as *information retrieval and extraction, text summarization,* and *conversation understanding* in *question-and-answer chatbot systems*.

### 7.2.4 Importance of Coreference Relations

To understand the meaning of a coreference relationship, let’s look at how to extract key information or summarize the following text:

*   [7.17] *XYZ bank is continuing to struggle with severe financial problems. According to the finance news report, their CEO Charles Smith will announce to step-down at the press conference tomorrow morning*.

The texts in [7.17] are coherent with well-structured coreference in a typical news article. Coherence concept terms are also used to extract information:

*   [XYZ bank] → [financial problem] → [CEO] → [Charles Smith] → [step down] → [press conference] → [tomorrow morning].

A reasonable text summary may be:

*   [7.18] *The CEO of XYZ bank Charles Smith will announce his step-down at tomorrow morning’s press conference*.

This example shows the coherent relationships between text segments, where the first sentence provides context weights of the second sentence.

Remarks: A well-structured text summarization/information extraction case will and should match with *Fillmore’s case role theory* with well-defined agent, patient, location, time, purpose, beneficiary, possessor, instrument, etc.; in other words, a well coherence text message and utterance regard the first sentence as the *opening* of a speech followed by *elaboration* of an open statement in coreference relation with a *thematic relation* like watching a movie or a TV show.

Further to elaboration and thematic relation, *coreference relation* has another type called *inference type*. It regards the first sentence/utterance as *claims* followed by *explanation* of claims sentence. For inference argument, the first sentence is the *effect* followed by *cause(s)* of the following sentences:

*   [7.19] *Jack keeps Ian’s car key. He was drunk last night*. (coherence) vs.

*   [7.20] *Jack keeps Ian’s car key. He wants to see a movie tonight*. (without coherence)

*Coherence* occurred in [7.19] as the first statement has relevance to the second statement with *pragmatic meaning*, whereas the second statement is *probably* an explanation, or a *cause* of the event where *Jack* keeps *Ian’s* car key because *Ian* was drunk by common sense/world knowledge. Thus, *He* should be *Ian* instead of *Jack* by inference.

While two statements in [7.20] have neither *coherence* nor logic *cause-effect* relationship between them, it is difficult to judge whether *He* in the second statement should refer to *Jack* or *Ian*. Thus, *Jack* regards as the subject and the referent *He* in usage of English although it may be incorrect.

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

*Entity-based* *coherence* *models* measure coherence to track salient central entities across utterances. *Centralization theory* (Grosz et al. [1995](#533412_2_En_7_Chapter.xhtml_CR8)) is a remarkable entity-based coherence theory for tracking whether entities (so-called *Central Entity*, CE) are prominent at each point in a discourse model. For cases from [7.21] to [7.23] is *Helen* who will be the reference for *she* in these statements naturally. While CE in [7.25] is shifted from *the superstore* to *cello* in [7.26] and [7.27], CE is shifted back to *the store* in [7.28] to make it more complex.

## 7.3 Discourse Segmentation

### 7.3.1 What Is Discourse Segmentation?

*Discourse segmentation* is the task of determining the smallest nonoverlapping discourse units, known as *elementary discourse units (EDUs),* which can be further categorized into (1) *sentence segmentation* and (2) *sentence-level discourse segmentation*. The main purpose of discourse segmentation is to divide a text document (set of utterances) into a list of subtopics. This is often a higher level simplification structure of a discourse. For example, an academic article is usually segmented into *abstract, introduction, methodology, implementation, results, discussion*, *conclusion*, etc., to comprehend.

There are (1) *unsupervised* and (2) *supervised* *discourse* *segmentation* methods. The applications of automatic discourse segmentation include (1) *information extraction or retrieval* and (2) *text summarization* on each segment separately.

### 7.3.2 Unsupervised Discourse Segmentation

*Unsupervised* *discourse* *segmentation* is a class usually presented as a linear segmentation of raw data and segmentation into multiple paragraph subtopics. *Unsupervised* means that the task is not given training data as examples to understand linear segmentation task. These examples involve splitting the text into multi-paragraph units to represent paragraphs of the original text. These algorithms rely on cohesion, which can be defined as the linguistic means of linking units of text together.

*Cohesion**-based approach* involves dividing text into subtopics, where sentences or paragraphs cohere to each other, and reveal the relationship between two or more words in two units like synonyms.

*Cohesion* is the linking of text units based on linguistic means. Lexical cohesion is the use of similar words to link units of text with the same word, synonym, or hypernym. For instance:

*   [7.29] *Yesterday was Jane’s birthday. Betty and Mary went to buy a present from the gift shop. Mary intended to buy a purse. “Don’t do that,” mentioned Betty. “Jane already got one. She will ask you to return it.”*

The non-lexical cohesion approach is the use of anaphora.

*   [7.30] *Peel, core and slice* *peaches* *and* *pineapples, then place* *these fruits* *in the skillet.*

Unsupervised discourse segmentation was proposed by Prof. Marti Hearst in her classical works on *TextTiling* in early 1990.

### 7.3.3 Hearst’s TextTiling Method

*Hearst’s TextTiling* (Hearst [1997](#533412_2_En_7_Chapter.xhtml_CR10)) is a typical *discourse* *segmentation algorithm* to subdivide explanatory text into multiple paragraphs or automatically grouped subtopic segments representing in the original text.

*Hearst’s TextTiling* method is a typical unsupervised method that no training dataset and prior knowledge base are required. Hearst’s original work used articles from *Stargazers*, a science magazine with a *TextTiling method* to characterize article text messages into subtopics.

For example, consider a 21-paragraph science news article extracted from the magazine with a topic focused on reports of life on Earth and other plants; its contents are characterized into the following subtopic discussions (Hearst [1997](#533412_2_En_7_Chapter.xhtml_CR10)):

*   [Para 1–3] *Introduction—the search of life in space*

*   [Para 4–5] *The moon’s chemical composition*

*   [Para 6–8] *How early earth-moon proximity shaped the moon*

*   [Para 9–12] *How the moon helped life evolve on earth*

*   [Para 13] *Improbability of the earth-moon system*

*   [Para 14–16] *Binary/trinary star systems make life unlikely*

*   [Para 17–18] *The low probability of nonbinary/trinary systems*

*   [Para 19–20] *Properties of earth’s sun that facilitate life*

*   [Para 21] *Summary*

*TextTiling* is a technique to divide a full-length text document into coherent multi-paragraph units that correspond to a series of subtopic paragraphs as shown in the example above. The algorithm assumes that during a subtopic discussion, a set of words is used, and subtopics change significant parts of vocabulary accordingly.

The distribution of terms extracted from the *Stargazers* text is assigned with a single-digit frequency for each sentence number, with spaces for zero frequencies (Hearst [1997](#533412_2_En_7_Chapter.xhtml_CR10)) as shown in Fig. [7.1](#533412_2_En_7_Chapter.xhtml_Fig1). It revealed that terms:

1.  1.

    Occurred frequently throughout the text; e.g., *moon* and *planet* are often indicative of main topic(s) of the text.

2.  2.

    Occurred less common but evenly distributed; e.g., *scientists* and *form* are both generic to create a subtopic title.

3.  3.

    Like *space* and *star* occurred more frequent from sentences 5 to 20 and 60 to 90, while term *life* to *planet* occurred more frequently from sentences 58 to 78 which may create two distinct clusters of subtopic discussion.

4.  4.

    Like *life* to *species* have similar phenomena occurred to create a natural cluster between sentences 35–55 and conform with human judgment as subtopic discussion of *How the moon helped life evolve on earth*.

![](images/533412_2_En_7_Chapter/533412_2_En_7_Fig1_HTML.png)

A chart displaying the frequency of specific words across sentences, numbered from 5 to 95\. Words like "form," "scientist," "space," "star," "binary," and "moon" are listed with numbers indicating their occurrence in each sentence. Notable clusters are highlighted in red boxes around the words "space," "star," and a group of words including "moon" and "life," showing concentrated occurrences. The chart provides a visual representation of word distribution across the sentences.

Fig. 7.1

Distribution of selected terms in the *Stargazers* text (blanks mean zero frequency)

These results suggested that the logic behind sentences or paragraphs in subtopics are consistent with each other but not with paragraphs in adjacent topics.

### 7.3.4 TextTiling Algorithm

*TextTiling algorithm* (Hearst [1997](#533412_2_En_7_Chapter.xhtml_CR10)) for discourse segmentation and subtopic structure characterization using term repetition consists of three processes: (1) *tokenization*, (2) *lexical score determination*, and (3) *boundary identification*.

*Tokenization* includes converting words to lowercase, removing stop words and root words, and converting words into pseudo-sentences with the same length such as 15 words.

*Lexical score determination* includes calculating lexical cohesion scores for each gap between pseudo-sentences. This lexical cohesion score represents word similarity. For instance, take ten pseudo-sentences each before and after *gap*, followed by the computation of cosine similarity between word vectors which is given by:![$$ {\mathrm{sim}}_{\mathrm{cosine}}\left(\overrightarrow{b},\overrightarrow{a}\right)=\frac{\overrightarrow{b}\cdotp \overrightarrow{a}}{\left|\overrightarrow{b}\;\right|\left|\overrightarrow{a}\right|}=\frac{\sum_{i=1}^N{b}_i\times {a}_i}{\sqrt{\sum_{i=1}^N{b}_i^2}\sqrt{\sum_{i=1}^N{a}_i^2}} $$](images/533412_2_En_7_Chapter/533412_2_En_7_Chapter_TeX_Equ1.png)(7.1)*Boundary identification* involves assigning a boundary distance to identify a new segment. Similarity is first created, and the depth value of *similarity valley* (*a* − *b*) + (*c* − *b*) is calculated as shown in Fig. [7.2](#533412_2_En_7_Chapter.xhtml_Fig2); then, *segmentation* is performed if the depth score value is greater than the threshold as shown in Fig. [7.3](#533412_2_En_7_Chapter.xhtml_Fig3).![](images/533412_2_En_7_Chapter/533412_2_En_7_Fig2_HTML.png)

Diagram illustrating "Similarity Valleys" with red arrows pointing upwards from blue squares. The arrows vary in height, creating a pattern of peaks and valleys. Labels "a," "b," and "c" indicate specific points, with blue lines connecting them to the text "Similarity Valleys" at the top.

Fig. 7.2

Lexical score determination with similarity valleys

![](images/533412_2_En_7_Chapter/533412_2_En_7_Fig3_HTML.png)

Diagram illustrating discourse segments with blue squares at the bottom representing segments. Red arrows point upwards from each square, indicating the flow of discourse. Blue arrows above the red arrows group multiple segments together, labeled "Discourse Segments" in red text.

Fig. 7.3

Boundary identification with discourse segments

### 7.3.5 Supervised Discourse Segmentation

It is relatively easy to collect bounded training data using *supervised* *discourse* *segmentation* such as news reports from TV shows, paragraph segmentation in text, or dialogue to find paragraphs in speech recognition output.

Several classifiers can be used to achieve *supervised segmentation*, one is called *feature set* which is a superset for unsupervised segmentation with often domain-specific utterance tokens and keywords.

*Supervised* *discourse* *segmentation* is also a model. It is (1) a classification task that uses one of the supervised classifier methods, such as *SVM, naïve Bayer,* and *maximum entropy* to distinguish whether sentence boundaries have paragraph boundaries, or (2) a sequence labeling task to label sentences with or without paragraph borders. It uses cohesive features including word overlap, word cosine similarity, anaphora, and additional features such as discourse markers or keywords.

Discourse tokens or keywords/phrases indicate discourse structure, e.g., *good evening, join our broadcast news now*, *or join the company at the beginning/end of the segment*. They can be manual codes or automatically determined by feature selection.

However, measuring *precision*, *recall*, and *F-measure* is not always good evaluation ideas as they are insensitive to near misses. Pevzner and Hearst ([2002](#533412_2_En_7_Chapter.xhtml_CR21)) proposed a good and effective evaluation metric for text segmentation called the *WindowDiff* method.

## 7.4 Discourse Coherence

### 7.4.1 What Makes a Text Coherent?

A *text coherent* refers to the application of:

1.  1.

    A coherent relationship between a subfield of discourse called *rhetorical structure* and a whole theory called *rhetorical structure theory* (RST). It is a text organization theory that describes the relationships that exist between parts of a text. It was proposed by Mann and Thompson ([1988](#533412_2_En_7_Chapter.xhtml_CR19)) in their remarkable paper *Rhetorical structure theory: toward a functional theory of text organization*, published in 1988\. The theory was developed as part of research on computer-aided text generation in text summarization and applications used by NLP researchers.

2.  2.

    The ordering of subsections of discourse called *discourse topic structure*. It is the key to discourse cohesion and embodies the essence of discourse analysis. It has been extensively adopted in the past decades and has become a key component in text analysis. Linearly segmenting text into appropriate topic structures can reveal valuable information such as the overall topic structure of the text, which can be used for text analysis tasks such as text summarization, information retrieval, and discourse analysis.

3.  3.

    A *Referring Expression* *(RE)* is any NP or a substitute for an NP whose function in spoken, and signed or written text is to single out a single person, place, object, or group of people, places, objects, etc.

### 7.4.2 What Is Coherence Relation?

*Coherence relation* refers to discourse properties that make each discourse meaningful (or have appropriate meaning) in the context. It refers to common denominator to identify possible connections between utterances in a series of statements or discourses about the same topic.

These sense relations in discourse analysis named *Coherence Relations* by Prof. Jerry R. Hobbs in his works *Coherence and* *Coreference* published by *Cognitive Science* in 1979 (Hobbs [1979](#533412_2_En_7_Chapter.xhtml_CR11)) had been further developed by other linguistics including Sanders et al. ([1992](#533412_2_En_7_Chapter.xhtml_CR22)) and Kehler ([2002](#533412_2_En_7_Chapter.xhtml_CR14)) into a well-defined theory.

These meaning relationships, called *propositional relations* defined by Mann and Thompson ([1986](#533412_2_En_7_Chapter.xhtml_CR20)), are encoded in text recognized by the reader trying to understand the text and its components, and to see why the speaker or author added the sentence. Coherent relationships are sometimes referred to as types of thematic development such as the narrative of a movie or TV show involving *cause-and-effect* story type in sense relations development.

### 7.4.3 Types of Coherence Relations

There are five major types of coherence relations: (1) *parallel*, (2) *elaboration*, (3) *cause-and-effect*, (4) *contrast*, and (5) *occasion*.

1.  1.

    *Parallel* infers *p*(*a*[1], *a*[2], …) from the assertion of *S*[0] and *p*(*b*[1], *b*[2]…) from the assertion of *S*[1], where *a*[*i*] and *b*[*i*] are similar for all *i*.

    [7.31] *Rich man wants more power. Poor man wants more food.*

    They are frequently used in describing two sense relations with similar situation (meaning) but different in object, reference, and scenario.

2.  2.

    *Elaboration* infers the same proposition *P* from the assertions of *S*[0] and *S*[1].

    [7.32] *Dorothy was from Kansas. She lived in the great Kansas prairies.*

    [7.33] *Nicola Tesla was a genius. He invented over hundreds of things in his life.*

    They are frequently used in discourse construction; the successive sentences/utterances are further elaboration of the previous one.

3.  3.

    *Cause-and-effect* are *S*[0] and *S*[1] if *S*[1] infers *S*[0], i.e., *S*[1] → *S*[0].

    [7.34] *Jack cannot afford to buy the car. He lost his job.*

    [7.35] *Nicola Tesla invented over hundreds of things in his life. He was a genius.*

    *Cause-and-effect* discourse relation that can refer to animate or inanimate subjects in [7.35] is the reverse of elaboration statement [7.33] but does not always occur.

4.  4.

    *Contrast* infers *S*[0] and *S*[1] if *P*[0] and *P*[1] infer from *S*[0] and *S*[1] with one pair of elements that are contrast with each other, where other elements are similar in context.

    [7.36] *Hope for the best. Prepare for the worst.*

    [7.37] *Jack is meticulous while Bob is sloppy.*

    Contrast coherence relations can exist within a sentence or in successive sentences/utterances. It often refers to two subjects, or events with contrast sense relations.

5.  5.

    *Occasion* is the alteration of state that can infer from the assertion of *S*[0], where final state can infer from *S*[1], or the alteration of state can infer from the assertion of *S*[1], whose initial state can infer from *S*[0].

    [7.38] *Jane put the books into a schoolbag, she left the classroom with Helen.*

    [7.39] *Jack failed the exam. He started to work hard.*

    State change invokes new action.

### 7.4.4 Hierarchical Structure of Discourse Coherence

Discourse coherence can also be revealed by the hierarchy between coherent relations. For example:

*   [7.40] *Jack went to town to buy a toy*.

*   [7.41] *He took a bus to the shopping mall*.

*   [7.42] *He needed to buy a toy for his child*.

*   [7.43] *It is Jane’s birthday*.

*   [7.44] *He also wanted to buy some books for weekend reading*.

A hierarchical structure of discourse coherence is shown in Fig. [7.4](#533412_2_En_7_Chapter.xhtml_Fig4). [7.40]–[7.44] can be organized in a hierarchy tree structure; e.g., *occasion* consists of two expressions, one is expression e[1] (statement [7.40]), and the other is an explanatory clause which in turn consists of expression e[2] (statement [7.41]) and a parallel clause which consists of two entities, one is explanatory expression e[3] and the other is expression e[5] (statement [7.44]); e[3] is further divided into statements [7.42] and [7.43], respectively.![](images/533412_2_En_7_Chapter/533412_2_En_7_Fig4_HTML.png)

A hierarchical tree diagram illustrating relationships between events. The top node is labeled "Occasion (e₁; e₂)" and branches into two nodes: "[7.40] (e₁)" and "Explanation (e₂)". The "Explanation (e₂)" node further branches into "[7.41] (e₂)" and "Parallel (e₃; e₅)". The "Parallel (e₃; e₅)" node splits into "Explanation (e₃)" and "[7.44] (e₅)". The "Explanation (e₃)" node divides into "[7.42] (e₃)" and "[7.43] (e₄)".

Fig. 7.4

Hierarchical structures in discourse coherence

### 7.4.5 Types of REs

*RE* is a surrogate for any NP or NP whose function in utterance is to identify some discrete objects. There are five frequently used REs in discourse coherence: (1) *indefinite NPs*, (2) *definite NPs*, (3) *pronouns*, (4) *demonstratives,* and (5) *names*.

1.  1.

    *Indefinite NPs* introduce entities into context that are new to listener, e.g., *a policeman, some apples, a new iPad*.

    [7.45] *I go to the electronic store to buy a new notebook computer.*

2.  2.

    *Definite NPs* refer to entities recognizable by listener such as abovementioned combination of beliefs about the world, e.g., *a furry white cat, and the cat*.

    [7.46] *Don’t look at the sun directly with bare eyes, it will hurt yourself.*

3.  3.

    *Pronouns* are another form of definite designation, usually with stronger restrictions than standard designation, e.g., s/*he, it*, *they*.

    [7.47] *I go to the electronic store to buy a new notebook computer. This computer is rather light and fast*.

4.  4.

    *Demonstratives* are pronouns that can act alone or as determiners, e.g., *this, that.*

    [7.48] *That book seems to be very interesting and worth buying it*.

5.  5.

    *Names* are common methods to refer to people, organizations, and locations.

    [7.49] *I bought lunch at KFC today.*

### 7.4.6 Features for Filtering Potential Referents

There are four common features to filter potential references in discourse coherence: (1) *number agreement*, (2) *person agreement*, (3) *gender agreement*, and (4) *binding theory constraints*.

1.  1.

    *Number agreement* refers to pronouns, and references must agree in number, e.g., *single or plural*.

    [7.50] *The children are playing in the park. They look happy*.

2.  2.

    *Person agreement* refers to the first, second, or third person.

    [7.51] *Jane and Helen got up early. They needed to take an exam this morning.*

3.  3.

    *Gender agreement* refers to male, female, or nonperson, e.g., *he, she or it*.

    [7.52] *Jack looked tired. He didn’t sleep last night.*

4.  4.

    *Binding theory constraints* refer to constraints imposed by syntactic relations between denotative expressions and possible preceding NPs in the same sentence.

    [7.53] *Jane purchased herself an iPad*. (*herself* should be *Jane*)

    [7.54] *Jane purchased her an iPad*. (*her* may not be *Jane*)

    [7.55] *She claimed that she purchased Mary an iPad*. (*She* and *she* may not be *Mary*)

### 7.4.7 Preferences in Pronoun Interpretation

There are six types of preferences in pronoun interpretation: (1) *recency*, (2) *grammatical role*, (3) *repeated mention*, (4) *parallelism*, (5) *verb semantics*, and (6) *selectional restrictions*.

1.  1.

    *Recency* refers to entities from recent utterances:

    [7.56] *Tim went to see a doctor at the clinic. He felt sick. It might be influenza.*

2.  2.

    *Grammatical role* is to emphasize the hierarchy of entities according to grammatical position of the terms that represent them, e.g., subject and object.

    [7.57] *Jane went to Starbucks to meet Jackie. She ordered a hot mocha*. (*She* should be *Jane*)

    [7.58] *Jane discussed with Jackie about her exam results. She felt so nervous about it.* (*She* should be *Jackie* instead of *Jane*)

    [7.59] *Jane discussed with Jackie about her exam results. She felt so sorry about it*. (*She* should be *Jane* instead of *Jackie*)

3.  3.

    *Repeated mention* refers to mentioning about the same thing.

    [7.60] *Jane went to supermarket to buy some food. It turned out it was closed*.

4.  4.

    *Parallelism* refers to subject-to-subject or object-to-object kind of expression:

    [7.61] *Mary went with Jane to Starbucks. Ian went with her to the bookstore afterward.* (*her* should probably be *Jane* instead of *Mary*)

5.  5.

    *Verb semantics* are *verbs seem to emphasize one of their argument positions:*

    [7.62] *Jane warned Mary. She might fail the test*.

    [7.63] *Jane blamed Mary. She lost the watch*.

    In [7.62], *She* should be *Mary* as *Mary* is the one being warned about failing the test. For [7.63], *She* should be *Jane* who suffered. It is a pragmatic phenomenon because it involves common sense by word meaning *blamed* to understand correct coreference in the second statement.

6.  6.

    *Selectional restrictions* refer to another semantic knowledge playing a role:

    [7.64] *Mary lost her iPhone in the shopping mall after carrying it the whole afternoon*.

Note that [7.64] involves high-level semantics or common sense understanding of *it* can mean iPhone or shopping mall but it has been carried for the whole afternoon, so it cannot be an unmovable object except iPhone.

## 7.5 Algorithms for Coreference Resolution

### 7.5.1 Introduction

*CR* is the task of finding all linguistic expressions (called mentions) in any text involving real-world entities. After finding these mentions and grouping them, they can be resolved by replacing pronouns with NPs.

There are three fundamental algorithms for conference resolution: (1) *Hobbs’ algorithm*, (2) *centering algorithm*, and (3) *log-linear model*.

### 7.5.2 Hobbs’ Algorithm

#### 7.5.2.1 What Is Hobbs’ Algorithm?

*Hobbs’ algorithm* was one of the early approaches to pronoun resolution proposed by Prof. Jerry R. Hobbs in 1978 (Hobbs [1978](#533412_2_En_7_Chapter.xhtml_CR12)) and further consolidated as well-known algorithm for coreference resolution in his remarkable work *Coherence and Coreference* published in Cognitive Science, 1979 (Hobbs [1979](#533412_2_En_7_Chapter.xhtml_CR11)).

The original work proposed two CR algorithms, a simple algorithm based purely on grammar, and a complex algorithm that incorporated semantics into parsing methods (Hobbs [1978](#533412_2_En_7_Chapter.xhtml_CR12), [1979](#533412_2_En_7_Chapter.xhtml_CR11)).

Unlike other algorithms, Hobbs’ algorithm does not turn to a discourse model for parsing because its parse tree and grammar rules are the only information used in pronoun parsing. Let’s look at how it works.

#### 7.5.2.2 Hobbs’ Algorithm

Hobbs’ algorithm assumes a parse tree where each NP node has an N-type node below it as the parent of a lexical object. It operates as follows:

1.  1.

    Start with the node of noun phrase (NP) that directly dominates the pronoun.

2.  2.

    Go up the tree to the first NP or sentence (S) node visited; denote this node as X and name the path being applied to reach it as p.

3.  3.

    Visit all branches under node X to the left of path p, breadth first, from left to right, taking any NP node found as an antecedent; there is an NP or S node between it and X.

4.  4.

    If node X is the highest S node in sentence, visit the surface parse trees of previous sentences in the text with the most recent first; each tree is then visited in a left-to-right and breadth-first manner. When an NP node is encountered, it is recommended as an antecedent. If X is not the first S node in the set, go to step 5.

5.  5.

    Climb up from node X to the first NP or S node encountered; denote this new node as X and name the path as p.

6.  6.

    If X is an NP vertex, and if the path p to X does not pass through a nominal vertex immediately dominated by X, then denote X as an antecedent.

7.  7.

    Visit all branches under node X to the left of path p, breadth-first manner, from left to right, denoting each NP node encountered as an antecedent.

8.  8.

    If X is an S node, visit all branches of node X to the right of path p from left-to-right and breadth-first manner, but do not visit below any NP or S being encountered as the antecedent.

9.  9.

    Return to step 4.

#### 7.5.2.3 Example of Using Hobbs’ Algorithm

Statement [7.65] is a classic paper (Hobbs [1978](#533412_2_En_7_Chapter.xhtml_CR12)) to demonstrate how Hobbs’ algorithm works as shown in Fig. [7.5](#533412_2_En_7_Chapter.xhtml_Fig5).![](images/533412_2_En_7_Chapter/533412_2_En_7_Fig5_HTML.png)

A syntactic tree diagram illustrating the sentence structure: "The castle in Camelot remained the residence of the king until 536 when he moved it to London." The tree breaks down the sentence into parts of speech, including noun phrases (NP), verb phrases (VP), prepositional phrases (PP), determiners (Det), and nouns (N). Each word or phrase is connected to its grammatical role, showing the hierarchical relationship between elements.

Fig. 7.5

Parse tree for statement [7.65]

[7.65] *The castle in Camelot remained the residence of the king until 536 when he moved it to London*.

Example—What does *it* stand for?

1.  1.

    Start with node NP[1], step 2 climbs up to node S[1].

2.  2.

    Step 3 searches the left part of S[1]’s tree but fails to locate any eligible NP node.

3.  3.

    Step 4 fails to apply.

4.  4.

    Step 5 climbs up to NP[2] which step 6 proposes 536 as antecedent of *it*.

5.  5.

    The algorithm can be further improved by applying simple selectional constraints, such as

    *Date can’t move.*

    *Places can’t move.*

    *Large or fixed objects can’t move.*

6.  6.

    After NP[2] is rejected, steps 7 and 8 turn up nothing, and control is returned to step 4 which fails to apply.

7.  7.

    Step 5 climbs up to S[2] which step 6 fails to apply.

8.  8.

    In step 7, the breadth-first search recommends the NP[3] where *the castle* is rejected by the constraint number 3.

9.  9.

    The algorithm continues to visit NP[4] where it correctly recommends *the residence* as antecedent.

Exercise: How to check coreference resolution of *he* as *the king*?

#### 7.5.2.4 Performance of Hobbs’ Algorithm

In the original work, Hobbs manually analyzed 100 consecutive examples from 3 different texts, assuming correct parsing was available, and the algorithm was 72.7% correct (Hobbs [1978](#533412_2_En_7_Chapter.xhtml_CR12)); which is quite impressive for such simple algorithm. If the algorithm is integrated with syntactic constraints when resolving pronouns as shown in Fig. [7.5](#533412_2_En_7_Chapter.xhtml_Fig5), the performance can be even higher.

However, Hobbs’ algorithm experiences two major problems.

1.  1.

    When looking for the antecedent of a pronoun within a sentence, it goes sequentially further up the tree to the left of pronoun such an error is looked for in the previous sentence.

2.  2.

    This algorithm does not assume a discourse segmentation structure and may revert to arbitrarily far of the text to find an antecedent.

Nevertheless, as he concluded in his original paper, naïve-based approach on coreference resolution did provide a high baseline and works in many usual situations in discourse analysis, and is still being used as a benchmark in related CR research nowadays (Cornish [2009](#533412_2_En_7_Chapter.xhtml_CR4); Kehler et al. [2008](#533412_2_En_7_Chapter.xhtml_CR15); Lata et al. [2022](#533412_2_En_7_Chapter.xhtml_CR17); Wolna et al. [2022](#533412_2_En_7_Chapter.xhtml_CR25)).

### 7.5.3 Centering Algorithm

*Centering theory* *(CT)* was proposed by Profs Barbara J. Grosz and Candace L. Sidner in their distinguished work *Attention, Intentions, and the Structure of Dis-Course*, as part of its main theory of discourse analysis (Grosz and Sidner [1986](#533412_2_En_7_Chapter.xhtml_CR9)). It is a theory of discourse structure that models the interrelationships between foci or centers as the choice of reference terms and the perceived coherence of discourse.

The basic idea is as follows:

1.  1.

    A discourse has a focus, or center.

2.  2.

    The center typically remains the same for a few sentences, then shifts to a new object.

3.  3.

    The center of a sentence is typically pronominalized.

4.  4.

    Once a center is determined, there is a strong inclination for subsequent pronouns to continue referring to it.

In centering algorithm, utterances from a discourse have a *backward-looking cent*er (C[b]) and a set of *forward-looking centers* (C[f]). The C[f] set of an utterance U[0] is the set of utterance units elicited by that utterance. C[f] set is ranked by discourse emphasis, the most accepted ranking is by grammatical role. The highest-ranked element in this list is called the *preferred center* (C[p]), which represents the highest-ranked element among previous utterances found in the current utterance and serves as a link between these utterances. Any sudden shifts in the topic of utterances are reflected in changes in C[b] between utterances.

#### 7.5.3.1 What Is Centering Algorithm?

Centering algorithm (Grosz and Sidner [1986](#533412_2_En_7_Chapter.xhtml_CR9); Tetreault [2001](#533412_2_En_7_Chapter.xhtml_CR23)) consists of three parts: (1) initial settings, (2) constraints, and (3) rules and algorithm.

#### 7.5.3.2 Part I: Initial Setting

*   Let U[n], U[n+1] be 2 successive utterances.

*   Backward-looking center of U[n], written as C[b](U[n]), denotes focus after U[n] is interpreted.

*   Forward-looking centers of U[n], written as C[f](U[n]), form an ordered list of entities in U[n] that can serve as C[b](U[n+1]).

*   C[b](U[n+1]) is the highest-ranking element of C[f](U[n]) mentioned in U[n+1].

*   Order of entities in C[f](U[n]): in which subject > existential predicate nominal > object > indirect object > demarcated adverbial PP.

*   Let C[p](U[n+1]) be the highest-ranked forward-looking center.

#### 7.5.3.3 Part II: Constraints

For each utterance U[i] (i = …m) in a discourse segment D:

*   There is precisely one C[b].

*   Every element of C[f]-list for U[i] must be realized in U[i].

*   The center, C[b] (U[i], D), is the highest-ranked element of C[f] (U[i-1], D) realized by U[i].

#### 7.5.3.4 Part III: Rules and Algorithm

For each utterance U[i] (i = …m) in a discourse segment D:

*   Rule 1: If some elements of C[f] (U[i−1], D) are realized as a pronoun in U[i], then so is C[b] (U[i], D).

*   Rule 2: Transition states, defined as follows, are ordered such that the sequence of *Continue* is preferred over the sequence of *Retains*, which are preferred over *Smooth-Shift* and then *Rough-Shift*.

The relationship between C[b] and C[p] of two utterances determines coherence between words. CT ranks the coherence of adjacent utterances with transitions determined by:

1.  1.

    C[b] is the same from U[n−1] to U[n] or not.

2.  2.

    This entity coincides with C[p] of U[n] or not.

Table [7.1](#533412_2_En_7_Chapter.xhtml_Tab1) shows the criteria for each transition in the centering algorithm.Table 7.1

Criteria for each transition in centering algorithm

|   | C[b](U[n+1]) = C[b](U[n]) or undefined C[b](U[n]) | C[b](U[n+1]) ≠ C[b](U[n]) |
| --- | --- | --- |
| C[b](U[n+1]) = C[p](U[n+1]) | Continue | Smooth-shift |
| C[b](U[n+1]) ≠ C[p](U[n+1]) | Retain | Rough-shift |

The algorithm based on these rules and conditions is defined as follows:

1.  1.

    Create all possible C[b]-C[f] combinations.

2.  2.

    Filter these combinations by constraints and centering rules.

3.  3.

    Rank remaining combinations by transitions.

#### 7.5.3.5 Example of Centering Algorithm

*   U[1]: *Jane heard some beautiful music at the CD store.*

*   U[2]: *Jane played it to Mary.*

*   U[3]: *She bought it.*

By applying grammatical role hierarchy to construct C[f]. So, for U[1] will have:

*   C[f](U[1]): *{Jane, music, CD store}.*

*   C[p](U[1]): *Jane.*

*   C[b](U[1]): *Undefined.*

U2 has two pronouns: *She* and *it*. *She* is compatible (in syntax) with *Jane*, while *it* is compatible with either *music* or *CD store*.

Since *Jane* is the highest C[f](U[1]) ranked member, C[b](U[2]) should be referred to *Jane* by comparing result transitions for every possible referent of *it*.

If *it* is assumed to *music*, the result will be:

*   C[f](U[2]): *{Jane, music, Mary}.*

*   C[p](U[2]): *Jane.*

*   C[b](U[2]): *Jane.*

Result: *Continue* (since C[p](U[2]) = C[b](U[2]) and C[b](U[1]) is *undefined*).

On the other hand, if *it* is assumed to *CD store*, the result will be:

*   C[f](U[2]): *{Jane, CD store, Mary}.*

*   C[p](U[2]): *Jane.*

*   C[b](U[2]): *Jane.*

Result: *Continue* (since C[p](U[2]) = C[b](U[2]) and C[b](U[1]) is *undefined*).

As both are *Continue*, it will be set referring to *music* instead of *CD store*.

Next, let’s look at U[3].

For U[3], *She* is compatible with either *Jane* or *Mary*, while *it* is compatible with *music*. So, if *she* refers to *Jane*, i.e., C[b](U[3]) = *Jane,* the result will be:

*   C[f](U[3]): *{Mary, music}.*

*   C[p](U[3]): *Mary.*

*   C[b](U[3]): *Mary.*

Result: *Smooth-Shift* (since C[p](U[3]) = C[b](U[3]) but C[b](U[3]) ≠ C[b](U[2])).

Since *Continue* is preferred to *Smooth-shift* using Rule 2, *Jane* should be assigned as the referent, so centering algorithm works in this situation.

#### 7.5.3.6 Performance of Centering Algorithm

Clearly, the *centering algorithm* implicitly accounts for grammatical roles, recency, and repeated-mention preference in pronoun interpretation.

However, the grammatical role hierarchy affects emphasis indirectly because the final conversion type specifically determines the final reference assignment. Confusion can arise if the former leads to a high-level transformation in this case, where a referent in a low-level grammatical role prefers a referent in a high-level role. For instance:

*   U[1]: *Jane opened a new music store in the city.*

*   U[2]: *Mary entered the store and looked at some CDs.*

*   U[3]: *She finally bought some.*

In this example, common sense indicates that *She* in U[3] should refer to *Mary* instead of *Jane*. However, by applying the c*entering algorithm* in this case, it will assign *she* to *Jane* incorrectly because C[b](U[2]) = *Jane* becomes *Continue* while *Mary* becomes a *Smooth-shift*. While applying Hobbs’ algorithm, *Mary* will still be assigned as the referent.

Obviously, such situation occurs usually depending on situation and thematic scenario, as Prof. Marilyn A. Walker in her work *“A corpus-based evaluation of centering and pronoun resolution”* (Walker [1989](#533412_2_En_7_Chapter.xhtml_CR24)) compared a version of centering to Hobbs on 281 examples from 3 genres of text in 1989 with 77.6% and 81.8% accuracy, respectively.

### 7.5.4 Machine-Learning Method

#### 7.5.4.1 What Is Machine-Learning Method?

*Machine-learning (ML)* method is a simple supervised ML by using either stochastic or AI approach. It trains classifier by using manual labeled corpus markers: (1) positive samples are antecedents marked with each pronoun and (2) negative (derived) samples are pairing pronouns with non-antecedent NPs.

In a typical supervised ML scenario, the ML system trains on a set of features and produces a pro-antecedent pair to predict *1* if they corefer and *0* otherwise. A typical example by applying the *log-linear model* for pronominal anaphora resolution is introduced with the following features:

*   Strict number [*true or false*].

*   Compatible number [*true or false*].

*   Strict gender [*true or false*].

*   Compatible gender [*true or false*].

*   Sentence distance [*0, 1, 2, 3, …*] from pronoun.

*   Hobbs’ distance [*0, 1, 2, 3, …*] (non-groups).

*   Grammatical role [*subject, object, PP*] (taken by potential antecedent).

*   Linguistic form [*definite, indefinite and proper pronouns*].

Example for *Pronominal Anaphora Resolution*:

*   U[1]: *Jack saw a beautiful Mercedes GLB300 at a used car dealership*.

*   U[2]: *He showed it to Jim*.

*   U[3]: *He bought it*.

A table of feature vector values for sentence U[2] is shown in Table [7.2](#533412_2_En_7_Chapter.xhtml_Tab2).Table 7.2

Table of feature vector values for sentence *U*[*2*]*: He showed it to Jim*

| Feature | He(U2) | it(U2) | Jim(U2) | Jack(U1) |
| --- | --- | --- | --- | --- |
| Strict number | 1 | 1 | 1 | 1 |
| Compatible number | 1 | 1 | 1 | 1 |
| Strict gender | 1 | 0 | 1 | 1 |
| Compatible gender | 1 | 0 | 1 | 1 |
| Sentence distance | 1 | 1 | 1 | 2 |
| Hobbs distance | 2 | 1 | 0 | 3 |
| Grammatical role | Subject | Subject | PP | Subject |
| Linguistic form | Pronoun | Pronoun | Proper | Proper |

#### 7.5.4.2 Performance of the Log-Linear Model

A l*og-linear model* trains on vectors and filters out pleonastic *it* as in *it is raining*. It results in weights for each and the combination of features. Most of the time, it is rigid and harder and must decide if any two NPs corefer.

New features can be added to improve model performance such as:

*   Anaphor edits distance.

*   Antecedent edits distance.

*   Alias [*true or false*] (based on the named entity tagger).

*   Appositive [*true or false*].

*   Linguistic form [*proper, definite, indefinite, pronoun*].

#### 7.5.4.3 Other Advanced ML Models

*Big data* and *AI* offer advancement for current ML models. CR research focuses on *convolutional neural networks* *(CNN)* (Auliarachman and Purwarianti [2019](#533412_2_En_7_Chapter.xhtml_CR2)), *recurrent neural networks* *(RNN)* (Afsharizadeh et al. [2021](#533412_2_En_7_Chapter.xhtml_CR1)), *long short-term memory networks* *(LSTM)* (Li et al. [2021](#533412_2_En_7_Chapter.xhtml_CR18)), *transformers*, and *BERT models* (Joshi et al. [2019](#533412_2_En_7_Chapter.xhtml_CR13)), which will be discussed in Chap. [9](#533412_2_En_9_Chapter.xhtml).

## 7.6 Evaluation

From performance perspective, commonly used methods emphasize on coreference chain evaluation as forming a set of facts A, B, and C that are assigned with A, B, and C classes. They consist of two data types: (1) reference/true chain is correct or true coreference chain occurred in an entity and (2) hypothesis chain/class is assigned with the entity by a coreference algorithm.

For instance, *precision* of the system can be evaluated according to:![$$ \frac{\mathrm{weighted}\;\mathrm{sum}\;\mathrm{of}\ \mathrm{correct}\ \mathrm{elments}\ \mathrm{in}\ \mathrm{hypothesis}\ \mathrm{chain}}{\mathrm{Number}\ \mathrm{of}\ \mathrm{elements}\ \mathrm{in}\ \mathrm{hypothesis}\ \mathrm{chain}} $$](images/533412_2_En_7_Chapter/533412_2_En_7_Chapter_TeX_Equ2.png)(7.2)and *recall* can be evaluated according to:![$$ \frac{\mathrm{Number}\ \mathrm{of}\ \mathrm{correct}\ \mathrm{elements}\ \mathrm{in}\ \mathrm{hypothesis}\ \mathrm{chain}}{\mathrm{Number}\ \mathrm{of}\ \mathrm{elements}\ \mathrm{in}\ \mathrm{reference}\ \mathrm{chain}} $$](images/533412_2_En_7_Chapter/533412_2_En_7_Chapter_TeX_Equ3.png)(7.3)

Like previous chapters on N-gram and semantic analysis, CR model evaluation can be achieved by using: (1) intrinsic (using prototype and model itself) vs. (2) extrinsic (task-based, end-to-end) evaluation schemes.

Exercises

1.  7.1.

    What is *pragmatic analysis* and *discourse* in linguistics? Discuss their roles and importance in NLP.

2.  7.2.

    What is the difference between *pragmatic analysis* and *semantic analysis* in terms of their functions and roles in *natural language understanding* (NLU)?

3.  7.3.

    What is *CR* in linguistics? Why it is important in NLP? Use two examples to illustrate and support your answer.

4.  7.4.

    State and explain the differences between the concept of *coherence* vs. *coreference* in *pragmatic analysis*. Give two examples to support your answer.

5.  7.5.

    What is *discourse* *segmentation*? State and explain why it is vital to *pragmatic analysis* and the implementation of NLP application such *Q&A chatbot*. Give two examples to support your answer.

6.  7.6.

    State and explain *Hearst’s TextTiling* technique on *discourse* *segmentation*. How can it be further improved by using nowadays’ AI and ML technology?

7.  7.7.

    What is *coherence* *relation*? State and explain five basic types of *coherence relations*. For each type, give an example to illustrate.

8.  7.8.

    What is *referencing expression* in *pragmatic analysis*? State and explain five basic types of *referencing expressions*. For each type, give an example to illustrate.

9.  7.9.

    State and explain *Hobbs’ algorithm* for coreference resolution. Use a sample sentence/utterance (other than the one given in the book) to illustrate how it works.

10.  7.10.

    State and explain the pros and cons of *Hobbs’ algorithms* for *CR*. Use example(s) to support your answer.

11.  7.11.

    State and explain *centering algorithm* for coreference resolution. Use a sample sentence/utterance (other than the one given in the book) to illustrate how it works.

12.  7.12.

    Compare pros and cons between *Hobbs’ algorithm* vs. *centering algorithm*. Use example(s) to support your answer.

13.  7.13.

    What is ML? State and explain how ML can be used for coreference resolution. Use example(s) to support your answer.

14.  7.14.

    Name any three types of ML models for *CR*. State and explain how they work.

15.  7.15.

    Name any two types of evaluation method/metrics for *CR* model in *pragmatic analysis*. State and explain how they work.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_8](https://doi.org/10.1007/978-981-96-3208-4_8)

# 8. Transfer Learning and Transformer Technology

Raymond Lee^([1](#533412_2_En_8_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 8.1 What Is Transfer Learning?

*Transfer learning (TL)* involves solving a problem by leveraging acquired knowledge and applying that knowledge to address another related problem (Pan and Yang [2009](#533412_2_En_8_Chapter.xhtml_CR8); Weiss et al. [2016](#533412_2_En_8_Chapter.xhtml_CR13); Zhuang et al. [2020](#533412_2_En_8_Chapter.xhtml_CR16)). It can be likened to two students learning to play the guitar, where one already has musical knowledge while the other does not. Naturally, the student with a background in music can apply that knowledge to the new learning process. In traditional *machine learning (ML)*, each task is associated with its own isolated dataset and trained model. In contrast, TL allows for the learning of a new task by building on the knowledge gained from previously learned tasks, often utilizing larger datasets, as illustrated in Fig. [8.1](#533412_2_En_8_Chapter.xhtml_Fig1).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig1_HTML.png)

Comparison of Traditional Machine Learning and Transfer Learning. On the left, Traditional ML involves isolated, single-task learning where knowledge is not retained. It shows Dataset 1 and Dataset 2 each leading to separate learning systems for Task 1 and Task 2\. On the right, Transfer Learning relies on previously learned tasks. Dataset 1 leads to a learning system for Task 1, which accumulates knowledge. This knowledge is then used by the learning system for Task 2, making the process faster and more accurate with less training data.

Fig. 8.1

Traditional machine learning vs. transfer learning

## 8.2 Motivation of TL

Traditional ML datasets and trained model parameters cannot be reused. They involve enormous, rare, inaccessible, time-consuming, and costly training processes in NLP tasks and computer vision. For example, if a task is text sentiment review predictions on laptops, there are large amounts of labeled data, target data, and training data from these reviews.

Traditional ML can work well on correlated domains, but when there are large amounts of target data like food reviews, the inference results will be unsatisfactory due to domain differences. Nevertheless, these domains are correlated in some sense to bear same domain reviews as language characteristics and terminology expressions, which makes TL possible to apply in a high-level approach to the prediction task. This approach enables source domains to become a target domain and determine its subdomain correlations as shown in Fig. [8.2](#533412_2_En_8_Chapter.xhtml_Fig2).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig2_HTML.png)

Diagram illustrating transfer learning in machine learning. On the left, a classification model is trained using a large dataset like ImageNet with source labels. This model transfers learned knowledge to the right side, where additional layers are added to an old model without output layers, using target data such as Grouper Sound data with target labels. The process involves using a large amount of data and labels to enhance model performance in a new domain.

Fig. 8.2

Transfer learning

TL has been implemented to several ML applications such as image and text sentiment classifications.

### 8.2.1 Categories of TL

The domain is to be assigned with a definition by feature space *X* and marginal probability distribution *P(X)* where *X = {x*[1]*, x*[2]*, x*[3]*, …, x*[*n*]*}* ∈ *X*.

If a feature space *X* and distribution *P(X)* between two domains are different, they are different domains.

If a task is defined by a label space *Y* with a predictive function *f*(·), *f*(·) is represented by a conditional probability distribution given by ([8.1](#533412_2_En_8_Chapter.xhtml_Equ1)):![$$ f\left({x}_i\right)=P\left({y}_i|{x}_i\right) $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ1.png)(8.1)

If a function *f*(·) and label space *Y* between two tasks are different, they are different tasks.

Now TL can give a new representation by above definitions that have *D*[*s*] as source domain and *T*[*s*] as source learning task. *D*[*t*] represents target domain, and *T*[*t*] represents target learning task. Given two domains are unidentical or have two different tasks, TL aim is to improve the results *P(Y*[*t*]*|X*[*t*]*)* of *D*[*t*] when *T*[*s*] and *D*[*s*] knowledge can be obtained. There are two types of TL: (1) *heterogeneous* and (2) *homogeneous* as shown in Fig. [8.3](#533412_2_En_8_Chapter.xhtml_Fig3).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig3_HTML.png)

The image illustrates the concepts of heterogeneous and homogeneous transfer learning. On the left, under "Heterogeneous Transfer Learning," two non-overlapping circles labeled "Xs" and "Xt" are shown, indicating that the source and target domains are different. On the right, under "Homogeneous Transfer Learning," two overlapping circles labeled "Xs" and "Xt" suggest that the source and target domains are similar.

Fig. 8.3

Two categories of transfer learning

*Heterogeneous TL**:* when source feature space and feature space are different which means that *Y*[*t*] *≠ Y*[*s*] and/or *X*[*t*] *≠ X*[*s*]. Under the condition of same domain distributions, the strategy of resolution is to adjust feature space smaller and transform it to homogeneous so that the differences between marginal or conditional of source, and target domains will be reduced.

*Homogeneous TL**:* when there are conditions *X*[*t*] *= X*[*s*] and *Y*[*t*] *= Y*[*s*], the difference between two domains lies in data distributions. Three strategies are commonly used to tackle homogeneous TL problems: (1) reduction in the differences of *P(X*[*t*]*) ≠ P(X*[*s*]*)*, (2) reduction in the differences of *P(Y*[*t*]*|X*[*t*]*) ≠ P(Y*[*s*]*|X*[*s*]*)*, and (3) the combination of strategies (1) and (2).

## 8.3 Solutions of TL

There are four methods to solve problems produced by homogeneous and heterogeneous TL: (1) *instance-based*, (2) *feature-based*, (3) *parameter-based*, and (4) *relational-based methods*.

### 8.3.1 Instance-Based Method

This method reweights samples from source domains and uses them as target domain data to bridge the gap of marginal distribution differences which works best when conditional distributions of two tasks are equal.

### 8.3.2 Feature-Based Method

This method works for both heterogeneous and homogeneous TL problems. For homogeneous types, it is to bridge the gap between conditional and marginal distributions of target and source domains. For heterogeneous types, it is to reduce the differences between source and target feature spaces. It has two approaches (a) asymmetric and (b) symmetric.

1.  (a)

    *Asymmetric feature transformation* aims to modify the source domain and reduce the gap between source and target instances by transforming one of the source and target domains to the other as shown in Fig. [8.4](#533412_2_En_8_Chapter.xhtml_Fig4). It can be applied when *Y*[*s*] and *Y*[*t*] are identical.

2.  (b)

    *Symmetric feature transformation* aims to transform source and target domains into their shared feature space, starting from the idea of discovering meaningful structures between domains. The feature space they share is usually low-dimensional. The purpose of this approach is to reduce the marginal distribution distance between destination and source. The difference between symmetric and asymmetric feature transformation is shown in Fig. [8.5](#533412_2_En_8_Chapter.xhtml_Fig5).

![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig4_HTML.png)

Diagram showing a transformation process. On the left, green squares and circles are mixed, with some blue squares and circles highlighted in red. A red arrow points to the right, indicating movement. On the right, the green shapes are separated, with blue shapes grouped together, showing organization and sorting.

Fig. 8.4

Asymmetric feature transformation

![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig5_HTML.png)

The image illustrates two types of transformations: symmetric and asymmetric. On the left, the symmetric transformation shows two ovals labeled "Xs" and "Xt" with arrows indicating transformations Φs and Φt, leading to a shared space. On the right, the asymmetric transformation depicts overlapping ovals "Xs" and "Xt" with an arrow showing transformation Φs applied to "Xs".

Fig. 8.5

Symmetric feature transformation (left) and asymmetric feature transformation (right)

### 8.3.3 Parameter-Based Method

This method transfers learned knowledge by sharing parameters common to the models of source and target learners. It applies to the idea that two related tasks have similarity in model structure. The trained model is transferred from source domain to target domain with parameters. This approach has a huge advantage because the parameters are usually trained from randomly initialized parameters as the training process can be time-consuming for models trained from the beginning. This approach can train more than one model on the source data and combine parameters learned from all models to improve results of the target learner. It is often used in deep learning applications as shown in Fig. [8.6](#533412_2_En_8_Chapter.xhtml_Fig6).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig6_HTML.png)

Diagram illustrating transfer learning between a source domain and a target domain. On the left, the source domain shows a neural network with random weights being trained to achieve learned weights on source samples. An arrow labeled "Transferring the learned structure (Weights of the network)" points to the target domain on the right. Here, the learned weights are fine-tuned on target samples through additional training. The process highlights the adaptation of a pre-trained model to a new task.

Fig. 8.6

Parameter-based methods

### 8.3.4 Relational-Based Method

This method transfers learned knowledge by sharing its learned relations between different sample parts of source and target domains as shown in Fig. [8.7](#533412_2_En_8_Chapter.xhtml_Fig7). Food and movie domains are a related domain example. Although the review texts are different, sentence structures are similar. It aims to transfer learned relations of different review sentence parts from these domains to improve text sentiment analysis results.![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig7_HTML.png)

The image consists of two parts. On the left, a table with two columns labeled "Domain" and "Reviews." The "Food" domain includes reviews: "The food is delicious," "I highly recommend this pasta," and "This is very amazing meal." The "Movie" domain includes reviews: "The movie is great," "I love this movie," and "Godfather was the most amazing movie." Bold words indicate topics, and italicized words indicate sentiment. On the right, two dependency tree structures are shown. The "Camera Domain" tree connects "The food is delicious" with nodes for "food," "is," and "delicious." The "Movie Domain" tree connects "The movie is great" with nodes for "movie," "is," and "great." The trees illustrate sentence structure.

Fig. 8.7

Relational-based approaches: an example of learning sentence structure of food reviews to help with movie reviews’ sentiment analysis

## 8.4 Recurrent Neural Network (RNN)

### 8.4.1 What Is RNN?

*Recurrent neural network (**RNN**)* is a class of artificial neural networks (ANNs) to consider time series or sequential data as input and use them as prior inputs to produce current input and output (Cho et al. [2014](#533412_2_En_8_Chapter.xhtml_CR1); Sherstinsky [2020](#533412_2_En_8_Chapter.xhtml_CR9); Yin et al. [2017](#533412_2_En_8_Chapter.xhtml_CR14)). The RNN has *memory* which means its output is influenced by prior elements of the sequence against traditional *feedforward neural network* *(FNN)* with independent inputs and outputs as shown in Fig. [8.8](#533412_2_En_8_Chapter.xhtml_Fig8).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig8_HTML.png)

Diagram comparing two neural network architectures. The left network has three blue input nodes connected to two green output nodes, with additional feedback loops on the output nodes. The right network also has three blue input nodes connected to two green output nodes, but without feedback loops. Both networks show interconnections between input and output nodes.

Fig. 8.8

Recurrent neural network (left) vs. feedforward neural network (right)

### 8.4.2 Motivation of the RNN

Many learning tasks require sequential data processing, including speech recognition, image captioning, and synchronized sequences in video classification. While sentiment analysis and machine translation generate sequence-based outputs, the inputs for these tasks are time- or space-dependent, which cannot be effectively modeled by traditional neural networks that assume test and training data are independent.

For example, a language translation task aims to translate a phrase that *feel under the weather* means *unwell*. This phrase makes sense only when it is expressed in that specific order. Thus, the positions of each word in sentence must be considered when model predicts the next word.

There are five major categories of RNN architecture corresponding to different tasks: (1) simple one-to-one model for image classification task, (2) one-to-many model for image captioning tasks, (3) many-to-one model for sentiment analysis tasks, (4) many-to-many models for machine translation, and (5) complex many-to-many models for video classification tasks as shown in Fig. [8.9](#533412_2_En_8_Chapter.xhtml_Fig9).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig9_HTML.png)

Diagram illustrating five types of relationships: "one to one" with a single blue rectangle pointing to a green rectangle; "one to many" with one blue rectangle pointing to multiple green rectangles; "many to one" with multiple blue rectangles pointing to a single green rectangle; and two "many to many" examples, each with multiple blue rectangles pointing to multiple green rectangles, which in turn point to multiple pink rectangles. Arrows indicate the direction of relationships.

Fig. 8.9

Five major types of RNNs

### 8.4.3 RNN Architecture

The RNN like standard neural networks consists of input, hidden, and output layers as shown in Fig. [8.10](#533412_2_En_8_Chapter.xhtml_Fig10).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig10_HTML.png)

Diagram of a neural network with three layers: input, hidden, and output. The input layer consists of five nodes connected to four nodes in the hidden layer. The hidden layer nodes are connected to three nodes in the output layer. Arrows indicate the direction of data flow between nodes. Labels identify each layer.

Fig. 8.10

Basic architecture of the RNN

An unfolded *RNN* *architecture* is narrated by *x*[*t*] as the input at time step *t*, *s*[*t*] stores the values of hidden units/states at time *t*, and *o*[*t*] is the output of the network at time step *t*. *U* are weights of inputs, *Ws* are weights of hidden units, and *V* is the bias as shown in Fig. [8.11](#533412_2_En_8_Chapter.xhtml_Fig11).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig11_HTML.png)

Diagram illustrating the unfolding of a recurrent neural network. On the left, a single recurrent unit is shown with inputs and outputs labeled as \(x\), \(s\), and \(o\), with weights \(U\), \(W\), and \(V\). An arrow labeled "Unfold" points to the right, where the network is expanded over three time steps: \(t-1\), \(t\), and \(t+1\). Each time step shows a circle representing the state \(s\) with inputs \(x\) and outputs \(o\), connected by arrows with weights \(U\), \(W\), and \(V\).

Fig. 8.11

Unfolded RNN architecture

With the activation function *f*, the hidden states *s*[*t*] are calculated by equation:![$$ {s}_t=f\left(U{x}_t+W{s}_{t-1}\right) $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ2.png)(8.2)The output of each recurrent layer *o*[*t*] is calculated by equation:![$$ {o}_t=\mathrm{softmax}\left(V{s}_t\right) $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ3.png)(8.3)

The hidden states *s*[*t*] are considered as network memory units which consist of hidden states from several former layers. Each layer’s output is only related to hidden states of the current layer. A significant difference between RNN and traditional neural networks is that weights and bias *U*, *W*, and *V* are shared among layers.

There will be an output at each step of the network but unnecessary. For instance, if inference is applied for sentiment expressed by a sentence, only an output is required when the last word is input, and none after each word for input. The key to RNNs is the hidden layer to capture sequence information.

For RNN feedforward process, if the number of time steps is *k*, then hidden unit values and output will be computed after *k +* 1 *time* steps. For backward process, the RNN applies an algorithm called *backpropagation through time (BPTT)*.

RNN topologies range from partly to fully recurrent. Partly recurrent is a layered network with distinct output and input layers where recurrence is limited to the hidden layer. Fully connected recurrent neural network (FRNN) connects all neurons’ outputs to inputs as shown in Fig. [8.12](#533412_2_En_8_Chapter.xhtml_Fig12).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig12_HTML.png)

The image shows two diagrams of neural network architectures. The left diagram features two input nodes labeled "In" at the bottom, connected to two hidden nodes with loops, and two output nodes labeled "Out" at the top. The right diagram is more complex, with four interconnected nodes, each having loops and connections to other nodes, illustrating a more intricate network structure.

Fig. 8.12

Simple recurrent neural network (left) and fully connected recurrent neural network (right)

### 8.4.4 Long Short-Term Memory (LSTM) Network

#### 8.4.4.1 What Is LSTM?

*Long short-term memory (**LSTM**) network* (Staudemeyer and Morris [2019](#533412_2_En_8_Chapter.xhtml_CR11); Yu et al. [2019](#533412_2_En_8_Chapter.xhtml_CR15)) is a type of the RNN with special hidden layers to deal with gradient explosion and disappearance problems during long sequence training process proposed by Hochreiter and Schmidhuber ([1997](#533412_2_En_8_Chapter.xhtml_CR6)). LSTM has better performance with training longer sequences against naïve RNNs.

LSTM and naïve RNN structure frameworks are shown in Fig. [8.13](#533412_2_En_8_Chapter.xhtml_Fig13).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig13_HTML.png)

The image compares two neural network architectures: Naïve and LSTM. On the left, the Naïve model shows inputs \(x^t\) and \(h^{t-1}\) leading to outputs \(h^t\) and \(y^t\). On the right, the LSTM model includes additional inputs and outputs: \(c^{t-1}\) and \(h^{t-1}\) leading to \(c^t\), \(h^t\), and \(y^t\), illustrating the LSTM's ability to maintain cell state across time steps.

Fig. 8.13

Standard RNNs (left) and LSTM (right)

LSTM has two hidden layers as the RNN where a memory cell in the layer is to replace the hidden node. The RNN has only one transfer state *h*^(*t*) as compared to the RNN. There are two transfer states, *c*^(*t*) (cell state) and *h*^(*t*) (hidden state), in LSTM. RNN’s *h*^(*t*) corresponds to LSTM’s *c*^(*t*). *c*^(*t*) passed down information among them, and output *c*^(*t*) is produced by adding *c*^(*t*−1) passed from state and values of the previous step. RNN’s *h*^(*t*) has larger difference among nodes usually.

#### 8.4.4.2 LSTM Architecture

*x*^(*t*) and *h*^(*t*−1) are concatenated inputs from the state of the previous step to train with activations for four states as shown in Fig. [8.14](#533412_2_En_8_Chapter.xhtml_Fig14).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig14_HTML.png)

Diagram illustrating a neural network architecture with four equations. The first equation shows \( z = \tanh(W \cdot [x^t, h^{t-1}]) \), where \( W \) is a blue matrix, \( x^t \) is an orange input, and \( h^{t-1} \) is a blue hidden state. The second equation is \( z^f = \sigma(W^f \cdot [x^t, h^{t-1}]) \), with \( W^f \) in green. The third equation is \( z^i = \sigma(W^i \cdot [x^t, h^{t-1}]) \), with \( W^i \) in green. The fourth equation is \( z^o = \sigma(W^o \cdot [x^t, h^{t-1}]) \), with \( W^o \) in blue. Each equation represents a different transformation in the network.

Fig. 8.14

Four states of LSTM

***z*** is input calculated by nated vector with weights ***w*** and converted into values *0–1* through activation function tanh. **z**^(**f**)[**,**] **z**^(**i**)[**,**] **z**^(**o**) are calculated by multiplying the concatenated vector with corresponding weights and converting to values *0–1* by a sigmoid function σ to generate gate states. ***z***^(***f***) represents the forget gate, ***z***^(***i***) represents the input gate, and ***z***^(***o***) represents output gate. A memory cell of LSTM calculation is shown in Fig. [8.15](#533412_2_En_8_Chapter.xhtml_Fig15).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig15_HTML.png)

Diagram of a Long Short-Term Memory (LSTM) cell. It shows the flow of information through various gates and operations. Inputs include previous cell state \(c^{t-1}\), previous hidden state \(h^{t-1}\), and current input \(x^t\). The forget gate \(z^f\), input gate \(z^i\), and output gate \(z^o\) are highlighted. The cell state \(c^t\) and hidden state \(h^t\) are updated through operations like addition and tanh activation. The output \(y^t\) is derived from the updated hidden state. Arrows indicate the direction of data flow.

Fig. 8.15

Calculations in memory cell of LSTM

Memory cells ***c***^(***t***)[***,***] ***h***^(***t***)[***,***] ***y***^(***t***) are calculated by gate states as equations below: (⊙ is the Hadamard product)![$$ {\displaystyle \begin{array}{l}{c}^t={z}^f\odot {c}^{t-1}+{z}^i\odot z\\ {}{h}^t={z}^0\odot \tanh \left({c}^t\right)\\ {}{y}^t=\sigma \left({W}^{\prime }{h}^t\right)\end{array}} $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ4.png)(8.4)LSTM has (1) forget, (2) memory select, and (3) output stages.

1.  1.

    **Forget stage**

    This stage retains important information passed in by previous node ***c***^(***t*****−1**) (the previous cell state) and discards unimportant ones. The calculated **z**^(**f**) is used as a forget gate to control what type of ***c***^(***t*****−1**) information should be retained or discarded.

2.  2.

    **Memory selection stage**

    This stage *remembers* input ***x***^(***t***) selectively to record important information. ***z*** refers to present input. ***z***^(***i***) is the input gate to control gating signals.

3.  3.

    **Output stage**

    This stage determines what is considered as ***h***^(***t***) (the current state) to be passed down to the next layer. ***z***^(***o***) is the output gate to control this process before ***c***^(***t***) is scaled from the memory select stage (convert through a tanh function).

Each layer output ***y***^(***t***) is calculated by multiplying weights with ***h***^(***t***) and converting the product through an activation function like the RNN; the cell state ***c***^(***t***) is passed to the next layer at the end of each layer.

### 8.4.5 Gate Recurrent Unit (GRU)

#### 8.4.5.1 What Is GRU?

*Gate Recurrent Unit* *(GRU)* can be considered as a kind of the RNN like LSTM but to manage backpropagation gradient problems (Chung et al. [2014](#533412_2_En_8_Chapter.xhtml_CR2); Dey and Salem [2017](#533412_2_En_8_Chapter.xhtml_CR5)). GRU proposed in 2014, and LSTM proposed in 1997 had similar performances in many cases, but the former is often exercised due to simple calculation with comparable results than the latter.

GRU’s input and output structures are like the RNN. There are inputs ***x***^(***t***) and ***h***^(***t*****−1**) to contain relevant information of the prior node. Current outputs ***y***^(***t***) and ***h***^(***t***) are calculated by combining ***x***^(***t***) and ***h***^(***t*****−1**). A GRU architecture is shown in Fig. [8.16](#533412_2_En_8_Chapter.xhtml_Fig16).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig16_HTML.png)

Diagram of a Gated Recurrent Unit (GRU) neural network component. The central blue box labeled "GRU" receives three inputs: "h superscript t-1" from the left, "x superscript t" from the bottom, and produces two outputs: "h superscript t" to the right and "y superscript t" upwards. The inputs and outputs are represented by arrows connecting green, orange, and red boxes.

Fig. 8.16

General architecture of the GRU

#### 8.4.5.2 GRU Inner Architecture

***r*** is the reset gate, and ***z*** is the update gate. They are concatenated with input ***x***^(***t***) and hidden state ***h***^(***t*****−1**) from the prior node and multiply results with weights as shown in Fig. [8.17](#533412_2_En_8_Chapter.xhtml_Fig17).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig17_HTML.png)

Diagram illustrating two equations in a neural network context. The first equation shows "r" equals the sigmoid function of the product of matrix "W^r" and inputs "x^t" and "h^(t-1)". The second equation shows "z" equals the sigmoid function of the product of matrix "W^z" and the same inputs. The components are color-coded: "r" and "W^r" in green, "z" and "W^z" in orange, "x^t" in yellow, and "h^(t-1)" in blue.

Fig. 8.17

Reset and update gates of GRU

When a gate control signal is available, apply ***r*** reset gate to obtain data ***h***^(***t*****−1**) ***= h***^(***t*****−1**) *⊙* ***r*** after reset, ***h***^(***t*****−1**) is concatenated with ***x***^(***t***) Apply a tanh function to generate data that lies within range (−1,1) as shown in Fig. [8.18](#533412_2_En_8_Chapter.xhtml_Fig18).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig18_HTML.png)

The image shows a mathematical equation used in neural networks: h' equals tanh of the product of W and the sum of x^t and h^(t-1). The components are color-coded: h' in green, W in blue, x^t in orange, and h^(t-1) in light blue.

Fig. 8.18

Computation of **h**

At this point, ***h***^(***′***) contains current input ***x***^(***t***); its selection memory stage is like LSTM.

Finally, update memory stage is the most critical step where forget and remember steps are performed simultaneously. The gate ***z*** obtained earlier is applied as:![$$ {h}_t=\left(1-z\right)\odot {h}_{t-1}+z\odot {h}^{\prime } $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ5.png)(8.5)where ***z*** (gate signal) is within the range 0~1. If it is close to 1 or 0, it signifies more data has remained or forgotten, respectively.

***(1*** *−* ***z)*** *⊙* ***h***^(***t*****−1**) represents the calculation to forget the original hidden state selectively. *(1 − z)* is considered as a forget gate to forget ***h***^(***t*****−1**) unimportant information.

***z*** *⊙* ***h***^(***′***) represents ***h***^(***′***) memory selective information of the present node. Like *(1 − z)*, it will forget **h**^(***′***) unimportant information or is considered as selective ***h***^(***′***) information**.**

***h***^(***t***) *=* ***(1*** *−* ***z)*** *⊙* ***h***^(***t*****−1**) ***+ z*** *⊙* ***h***^(***′***) is the calculation to forget ***h***^(***t*****−1**) information from passed down and add information from the current node.

It is noted that forget ***z*** and select *(1 − z)* factors are linked, which means it will forget the passed in information selectively. When weights *(**z**)* are forgotten, it will apply weights in ***h***^(***′***) to configurate *(1 − z)* at a constant state.

GRU’s input and output structures are like the RNN, and its internal concept is like LSTM. GRU has one less internal gate as compared to LSTM and fewer parameters but can achieve comparable satisfactory results with reduced time and computational resources. A GRU computation module is shown in Fig. [8.19](#533412_2_En_8_Chapter.xhtml_Fig19).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig19_HTML.png)

Diagram of a Gated Recurrent Unit (GRU) cell, illustrating the flow of data through various components. The previous hidden state \(h^{t-1}\) and current input \(x^t\) are processed through reset \(r\) and update \(z\) gates. The update gate influences the computation of the new hidden state \(h^t\) by combining with the candidate hidden state \(h'\). The output \(y^t\) is derived from the updated hidden state. Arrows indicate the direction of data flow, with operations like addition and multiplication shown.

Fig. 8.19

Computation module of GRU

### 8.4.6 Bidirectional Recurrent Neural Networks (BRNNs)

#### 8.4.6.1 What Is BRNN?

*Bidirectional* *Recurrent Neural Network* *(BRNN)* is a type with RNN layers in two directions (Singh et al. [2016](#533412_2_En_8_Chapter.xhtml_CR10)). It links with previous and subsequent information outputs to perform inference against both RNN and LSTM to possess information from the previous one. For example, in text summarization, it is insufficient to consider the information from the previous content; sometimes, it also requires subsequent text information for word prediction of a sentence. The BRNN is proposed to deal with these circumstances.

The BRNN consists of two RNNs superimposed on top of each other. The output is mutually generated by two RNN states. A BRNN structure is shown in Fig. [8.20](#533412_2_En_8_Chapter.xhtml_Fig20).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig20_HTML.png)

Diagram of a neural network architecture with four layers: Input, Forward, Backward, and Output. Arrows indicate connections between nodes, labeled with weights w1 to w6\. The Forward Layer connects to the Backward Layer, which then connects to the Output Layer. The Input Layer feeds into the Forward Layer.

Fig. 8.20

Structure of the BRNN

BRNN training process is as follows:

1.  1.

    Begin forward propagation from time step *1* to time step *T* to calculate hidden layer’s output and save at each time step.

2.  2.

    Proceed from time step *T* to time step *t* to calculate backward hidden layer output and save at each time step.

3.  3.

    Obtain each moment final output according to forward and backward hidden layers after calculating all input moments from both forward and backward directions.

## 8.5 Transformer Technology

### 8.5.1 What Is Transformer?

The *Transformer* is a network architecture based on the attention mechanism, without relying on recurrent or convolutional units (Vaswani et al. [2017](#533412_2_En_8_Chapter.xhtml_CR12)). Transformer and *LSTM* models differ in their training processes. LSTM models are serial and iterative, which means they cannot proceed to the next word until the previous one has been processed. In contrast, the Transformer processes all words in parallel, allowing for simultaneous processing, which enhances computational efficiency. The structure of a Transformer system is illustrated in Fig. [8.21](#533412_2_En_8_Chapter.xhtml_Fig21).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig21_HTML.png)

Diagram of a transformer model architecture with two main components: the encoder and decoder. The encoder consists of stacked layers, each with multi-head attention and feed-forward networks, both followed by add and normalization steps. The decoder includes similar layers but adds masked multi-head attention. Inputs undergo positional encoding and embedding before entering the encoder. The decoder processes shifted outputs similarly. The final output probabilities are generated through linear transformation and softmax. Arrows indicate data flow between components.

Fig. 8.21

Transformer architecture

### 8.5.2 Transformer Architecture

A transformer model has two parts: (1) *encoder* and (2) *decoder*. Language sequence extracts as input, encoder maps it into a hidden layer, and decoder maps the hidden layer inversely to a sequence as output.

#### 8.5.2.1 Encoder

There are six identical encoder layers in the transformer with two sublayers: (1) self-attention and (2) feedforward in each encoder layer. The self-attention layer is the first sublayer to exercise attention mechanism, and a simple fully connected feedforward network is the second sublayer. There follow a residual connection and layer normalization from each of the sublayers. An encoder layer architecture is shown in Fig. [8.22](#533412_2_En_8_Chapter.xhtml_Fig22).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig22_HTML.png)

Diagram of an encoder block in a transformer model. It shows the flow of data through components: positional encoding is added to input \(X_1\), followed by self-attention, producing \(Z_1\). This is added and normalized, then processed through a feed-forward network, resulting in \(Z_2\). The process repeats with another add and normalize step. Key components are labeled: "Add & Normalize," "Feed Forward," and "Self-Attention."

Fig. 8.22

Architecture of an encoder layer

#### 8.5.2.2 Decoder

There are six identical encoder layers in the transformer. In addition to identical two sublayers as each encoding layer, a third sublayer is added to the decoder to perform multi-head attention, taking the output of last encoder layer as input. Residual connections and layer normalization are used sequentially for all sublayers, which is the same as the encoder. The decoder’s self-awareness is modified by the mask to ensure that inference of the position can only use information from a known position, or in other words, its previous position.

### 8.5.3 Deep into Encoder

#### 8.5.3.1 Positional Encoding

Since transformer has no iterative process, each word’s position information must be provided to ensure that it can recognize the position relationship in language. Linear transformation of sin and cos functions is applied to provide model position information as equation:![$$ {\displaystyle \begin{array}{l}\mathrm{PE}\left(\mathrm{pos},2i\right)=\sin \left(\mathrm{pos}/10,{000}^{2i/{d}_{\mathrm{model}}}\right)\\ {}\mathrm{PE}\left(\mathrm{pos},2i+1\right)=\cos \left(\mathrm{pos}/10,{000}^{2i/{d}_{\mathrm{model}}}\right)\end{array}} $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ6.png)(8.6)where pos represents a word’s position in a sentence, *i* represents word vector’s dimension number, and *d*[model] represents embedded dimension’s value. There is a set of formulas such as sets of 0, 1, or 2, 3 processed with the above sum function, respectively. As the dimension number increases, the period changes moderately to generate a texture containing position information.

#### 8.5.3.2 Self-Attention Mechanism

For input sentence, the word vector of each word is obtained through word embedding, and the position vector of all words is obtained in same dimensions through positional encoding that can be added directly to obtain the true vector representation. *i*th word’s vector is written as ***x***[***i,***] *X* is the input matrix combined by all word vectors. *i*th row refers to the *i*th word vector.

*W*[*Q*]*, W*[*K*]*, W*[*V*] are matrices defined to perform three linear transformations with ***X*** to generate three matrices *Q* (queries), *K* (keys), and *V* (values), respectively.![$$ {\displaystyle \begin{array}{l}Q=X\cdotp {W}_Q\\ {}K=X\cdotp {W}_K\\ {}V=X\cdotp {W}_V\end{array}} $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ7.png)(8.7)Attention mechanism computation can be described as:![$$ \mathrm{Attention}\left(Q,K,V\right)=\mathrm{softmax}\left(\frac{Q{K}^T}{\sqrt{d_k}}\right)V $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ8.png)(8.8)

The dot products are calculated by multiplying query *Q* by keys *K*, dividing the result by ![$$ \sqrt{d_k}, $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq1.png) and applying a softmax function to obtain value scores *V*.

#### 8.5.3.3 Multi-head Attention

The previously defined set of *Q*, *K*, *V* allows a word to use the information of related words. Multiple *Q*, *K*, *V* defined groups can enable a word to represent subspaces at different positions with identical calculation process, except that the matrix of linear transformation has changed from one group (*W*[*Q*]*, W*[*K*]*, W*[*V*] ) to multiple groups (![$$ {W}_Q^0 $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq2.png), ![$$ {W}_K^0 $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq3.png), ![$$ {W}_V^0 $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq4.png)), (![$$ {W}_Q^1 $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq5.png), ![$$ {W}_K^1 $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq6.png), ![$$ {W}_V^1 $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_IEq7.png)) ... as equation:![$$ {\displaystyle \begin{array}{l}\mathrm{MultiHead}\left(Q,K,V\right)=\mathrm{Concat}\left(\mathrm{head}1,\dots, \mathrm{head}h\ \right)\cdotp WO\\ {}\mathrm{where}\ \mathrm{head}i=\mathrm{Attention}\left(X{W}_Q^i,X{W}_K^i,X{W}_V^i\right)\end{array}} $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ9.png)(8.9)where *W*[*O*] is the weights of concatenated results.Adding input with a sublayer (self-attention layer for example) to generate residual connections as equation:![$$ {X}_{\mathrm{attention}}={X}_{\mathrm{embedding}}+\mathrm{Attention}\left(Q,K,V\right) $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ10.png)(8.10)

#### 8.5.3.4 Layer Normalization of Attention Sublayer

Layer normalization is to standardize the distribution of hidden layers independently to improve convergence and training processes effectively.![$$ {X}_{\mathrm{attention}}=\mathrm{LayerNorm}\left({X}_{\mathrm{attention}}\right) $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ11.png)(8.11)

#### 8.5.3.5 Feedforward Layer

It is a two-layer linear map with an activation function, i.e., ReLU.![$$ {X}_{\mathrm{hidden}}=\mathrm{Linear}\left(\mathrm{ReLU}\left(\mathrm{Linear}\ \left({X}_{\mathrm{attention}}\right)\right)\right) $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equa.png)followed by residual connection and layer normalization scheme:![$$ {\displaystyle \begin{array}{l}{X}_{\mathrm{hidden}}={X}_{\mathrm{attention}}+{X}_{\mathrm{hidden}}\\ {}{X}_{\mathrm{hidden}}=\mathrm{LayerNorm}\left({X}_{\mathrm{hidden}}\right)\end{array}} $$](images/533412_2_En_8_Chapter/533412_2_En_8_Chapter_TeX_Equ12.png)(8.12)

## 8.6 BERT

### 8.6.1 What Is BERT?

BERT is a pretrained model of language representation called *Bidirectional* *Encoder* *Representation from Transformers* (Devlin et al. [2018](#533412_2_En_8_Chapter.xhtml_CR4)). It uses masked language model (MLM) to generate deep bidirectional linguistic representation instead of the traditional one-direction model or concatenated two one-direction models to pretrain language.

### 8.6.2 Architecture of BERT

BERT models are pretrained either by left-to-right or right-to-left language models previously; this unidirectional property restricts model structure to obtain unidirectional context information only and propensity for representation. BERT adopted MLM in pretraining stage and a bidirectional transformer with deep layers to build the entire model; the representation generated integrates both left and right content information. A BERT system architecture is shown in Fig. [8.23](#533412_2_En_8_Chapter.xhtml_Fig23).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig23_HTML.png)

Diagram illustrating the BERT model's pre-training and fine-tuning processes. On the left, the pre-training phase shows tasks like Next Sentence Prediction (NSP) and Masked Language Model (Mask LM) using unlabeled sentence pairs. On the right, the fine-tuning phase includes tasks such as MNLI, NER, and SQuAD, focusing on question-answer pairs. Both phases depict the BERT architecture with input tokens and embeddings.

Fig. 8.23

System architecture of BERT

### 8.6.3 Training of BERT

BERT has two training process steps: (1) *pretraining* and (2) *fine-tuning*.

#### 8.6.3.1 Pretraining BERT

BERT is not constrained by a one-way language model because it randomly replaces tokens in each training sequence with mask tokens ([MASK]) with 15% probability to predict the original word at position [MASK]. [MASK] do not appear in fine-tuning of downstream tasks, leading to differences in pretraining and fine-tuning stages, because the pretraining objective improves language representation, being sensitive to [MASK] and to other insensitive tokens. BERT applies the following strategies:

First, in each training sequence, a token position is randomly selected for prediction with a probability of 15%. If *i*th token is selected, it will be replaced by one of the following tokens:

1.  1.

    80% is [MASK]. For instance, *the cat is adorable* → *the cat is [MASK]***.**

2.  2.

    10% is a random token. For instance, *the cat is adorable* → *the cat is ginger*.

3.  3.

    10% is the original token (no change). For instance, *his cat is adorable* → *his cat is adorable*.

Second, apply *T*[*i*] corresponding to the position, predict the original token through full connection, then apply softmax to output the probability of each token, and finally apply cross-entropy to evaluate loss.

This method causes BERT sensitive to *[MASK]* and all tokens to extract representative information.

#### 8.6.3.2 Next Sentence Prediction (NSP)

There are tasks such as question answering and natural language reasoning to understand the relationship between two sentences. Sentence-level representations cannot be captured directly, as MLM tasks tend to extract token-level representations. BERT applies NSP pretraining task to let the model understand the relationships between sentences and predict whether they are connected.

For every training sample, select Set A and B from corpus to create a sample, where Set A is 50% of Set B (labeled “IsNext”), and Set B is 50% random. Next, training examples are put into the BERT model to generate binary classification predictions.

#### 8.6.3.3 Fine-Tuning BERT

It is necessary to add an additional output layer to fine-tune downstream tasks for satisfactory performance. It does not require task-specific structural modification in this process.

## 8.7 Other Related Transformer Technology

### 8.7.1 Transformer-XL

#### 8.7.1.1 Motivation

Transformers are widely used as a feature extractor in NLP but required to set a fixed length input sequence, i.e., the default length for BERT is 512\. If text sequence length is shorter than fixed length, it must be solved by padding. If text sequence length exceeds fixed length, it can be divided into multiple segments. Each segment is processed at training separately as shown in Fig. [8.24](#533412_2_En_8_Chapter.xhtml_Fig24).![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig24_HTML.png)

Diagram illustrating a neural network model's training and evaluation phases. The training phase shows two segments with interconnected nodes, labeled Segment 1 and Segment 2, transitioning to a limited context setup. The evaluation phase mirrors this with a similar limited context configuration. Nodes are color-coded, with arrows indicating the flow of information.

Fig. 8.24

Segment training of standard transformer

Nevertheless, there are two problems: (1) segments are trained independently, the largest dependency between different tokens depends on the segment length; (2) segments are separated according to a fixed length without sentences’ natural boundary consideration to produce semantically incomplete segments. Thus, transformer-XL (Dai et al. [2019](#533412_2_En_8_Chapter.xhtml_CR3)) is proposed.

#### 8.7.1.2 Transformer-XL Technology

1.  1.

    **Segment-level recurrence:** When processing the current segment, Transformer-XL caches and applies hidden vector sequence to all layers from the previous segment. These sequences only participate in forward calculation without backpropagation called segment-level recurrence. Figure [8.25](#533412_2_En_8_Chapter.xhtml_Fig25) shows the segment training of Transformer-XL.

2.  2.

    **Relative position encodings:** Each token has an embedding position to represent position relationship in standard transformer. This embedding position encoding is either generated by sin/cos function or learning, but it is impractical in Transformer-XL because positional relationship of different segments is unidentified if the same positional code is added to each segment. Transformer-XL applies relative position encoding instead of absolute position encoding, so when calculating the hidden vector of current position, it considers tokens’ relative position relationships to calculate attention score.

![](images/533412_2_En_8_Chapter/533412_2_En_8_Fig25_HTML.png)

Diagram illustrating a neural network process divided into Training and Evaluation Phases. The Training Phase shows two segments: "Fixed (No Grad)" and "New Segment," with nodes connected by green lines. The Evaluation Phase includes "Extended Context," where connections expand further. The image highlights the progression and structure of neural network training and evaluation.

Fig. 8.25

Segment training of Transformer-XL

### 8.7.2 ALBERT

BERT model has many parameters, but it is limited by GPU/TPU memory size as model size increases. Google proposed *A Lite BERT (**ALBERT**)* to solve this problem (Lan et al. [2019](#533412_2_En_8_Chapter.xhtml_CR7)). ALBERT applies two techniques to reduce parameters and improve NSP pretraining task, which include:

1.  1.

    Parameter sharing—apply same weights to all 12 layers.

2.  2.

    Factorize embeddings—shorten initial embeddings to 128 features.

3.  3.

    Pretrain by LAMB Optimizer—replace ADAM Optimizer.

4.  4.

    Sentence order prediction (SOP)—replace BERT’s next sentence prediction (NSP) task.

5.  5.

    N-gram masking—modify MLM task to mask out words’ N-grams instead of single words.

Exercises

1.  8.1.

    What is TL? Compare the major differences between TL and traditional ML in AI.

2.  8.2.

    Describe and explain how TL can be applied to NLP. Give two NLP applications as examples to support your answer.

3.  8.3.

    Compare the major differences between heterogeneous vs. homogeneous TL. Give two NLP applications/systems as examples to illustrate.

4.  8.4.

    What is RNN? State and explain why RNN is important for the building of NLP applications. Give two NLP applications as examples to support your answer.

5.  8.5.

    State and explain five major categories of RNNs. For each type, give an example to illustrate.

6.  8.6.

    What is the LSTM network? State and explain how it works by using NLP applications such as text summarization.

7.  8.7.

    What is GRU? Using an NLP application as examples, state and explain the major differences between the GRU and standard RNN.

8.  8.8.

    State and explain the key functions and architecture of Transformer technology. Using NLP application as examples, state briefly how it works.

9.  8.9.

    What is the BERT model? Using NLP application such as Q&A chatbot as examples, state and explain briefly how it works.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_9](https://doi.org/10.1007/978-981-96-3208-4_9)

# 9. Major NLP Applications

Raymond Lee^([1](#533412_2_En_9_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 9.1 Introduction

This chapter will study three major NLP applications: (1) *Information Retrieval Systems* (*IR*), (2) *TS,* and (3) *Question-&-Answering Chatbot System* (*QA Chatbot*).

*IR* is the process of obtaining the required information from large-scale unstructured data relative to traditional structured database records from texts, images, audios, and videos. IR systems are not only common search engines but recommendation systems like e-commerce sites, question and answer, or interactive systems.

*Text Summarization* is the process of diminishing a set of data computationally, creating a subset or summary to represent relevant information for NLP tasks such as text classification, question-answering, legal texts, news summarization, and headlines generation.

*QA system* represents human-machine interaction system with human natural language is the communication medium. It is a task-oriented system to deal with objectives or answer specific questions through dialogues with sentiment analysis.

## 9.2 Information Retrieval Systems

### 9.2.1 Introduction to IR Systems

NLP employs AI techniques such as *N-grams*, *rule-based approaches*, and *Word2Vec* to retrieve information but faces computational limitations when processing large volumes of corpus data. Challenges include defining text and model frameworks for domain-specific applications, utilizing GPU clusters, and incurring high costs to maintain rule sets due to standard modifications.

Corpora that support *IR* in open, machine-readable formats have grown exponentially due to advancements in pre-trained models. IR models designed for generic language combine general terms with domain-specific terms; for example, “lease” can refer to a place or a leasehold. The objectives can be organized by abstract, formal, or colloquial language within a large narrative component, depending on the document type, to enhance retrieval results.

In IR research, text or document classification and clustering focus on two key aspects: (1) *text representation* and (2) *clustering algorithms*. Text representation involves converting unstructured text into a computer-processable data format. This process necessitates extracting and mining textual information. Semantic similarity computation serves as the link between text modeling and representation, with applications for potential information layers in the text. Clustering algorithms are used to extract semantic information, facilitating similarity calculations for effective text classification and clustering.

### 9.2.2 Vector Space Model in IR

*Vector Space Model* (Salton et al. [1975](#533412_2_En_9_Chapter.xhtml_CR67)) was a leading IR method from 1960 to 1970\. Queries and retrieved documents are represented as vectors with dimensionality related to word list size in this model. A retrieved document *D* can be represented as a vector of lexical items: *D*[*i*] = (*d*[1], *d*[2], …, *d*[*n*] ), where *d*[*i*], is the weight of a *i*th lexical item in *D*[*i*]. Query *Q* is expressed as a lexical item vector: *Q* = (*q*[1], *q*[2], …, *q*[*n*] ) where *q*[*i*], is the weight of *i*th lexical item in query term. The relevance is determined by computing the distance between lexical item vectors of the retrieved document and query based on this representation. Although it cannot prove cosine relevance is superior to other similarity methods, it achieved satisfactory performance according to search engines evaluation results. Cosine similarity for angle between retrieved document and query calculation is expressed as![$$ \mathrm{sim}\left({D}_i,\kern0.5em Q\right)=\frac{\overset{\rightharpoonup }{d_i}\kern0.5em \cdotp \kern0.5em \overset{\rightharpoonup }{q}}{\left|\overset{\rightharpoonup }{d_i}\right|\times \left|\overset{\rightharpoonup }{q}\right|}=\frac{\sum_{j=1}^n{d}_{ij}\kern0.5em \cdotp \kern0.5em {q}_j}{\sqrt{\sum_{j=1}^n{d}_{ij}^2\kern0.5em \cdotp \kern0.5em {\sum}_{j=1}^n{q}_j^2}} $$](images/533412_2_En_9_Chapter/533412_2_En_9_Chapter_TeX_Equ1.png)(9.1)

Equation [9.1](#533412_2_En_9_Chapter.xhtml_Equ1) is the weights for dot or inner product of all word terms in query matching documents. There are many words item weights for vector space models. Most of the weighting methods are based on *Term-Frequency* (*TF*) variation. *Inverted document frequency* (*IDF*) (Aizawa [2003](#533412_2_En_9_Chapter.xhtml_CR4)) represents the number of term occurrences in retrieved document and reveals lexical term significance in the entire document data set. A lexical item is insignificant with high occurrence frequency in multiple retrieved documents.

There are other text representation methods in addition to vector space model, e.g., phrase or concept representations. Although phrase representation can improve semantic contents, the reduced statistical quality of feature vector become sparse and difficult to extract statistical properties applying machine learning algorithms. Figures [9.1](#533412_2_En_9_Chapter.xhtml_Fig1) and [9.2](#533412_2_En_9_Chapter.xhtml_Fig2) show a text encoded by Sentence Transformers (Reimers and Gurevych [2019](#533412_2_En_9_Chapter.xhtml_CR62)) to demonstrate and compute cosine similarity between embeddings. It uses a pre-trained model to encode two sentences and outperform other pre-train model like BERT (Vaswani et al. [2017](#533412_2_En_9_Chapter.xhtml_CR71)).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig1_HTML.png)

Diagram comparing two sentence similarity models using BERT. On the left, sentences A and B are processed through BERT and pooling layers to produce vectors u and v. These vectors, along with their difference, are input into a softmax classifier. On the right, the same process generates vectors u and v, which are then compared using cosine similarity, yielding a score between -1 and 1.

Fig. 9.1

Sentence transformers frame

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig2_HTML.png)

Diagram illustrating the BERT model's pre-training and fine-tuning processes. On the left, pre-training involves tasks like Next Sentence Prediction (NSP) and Masked Language Model (Mask LM) using unlabeled sentence pairs. The right side shows fine-tuning for tasks such as MNLI, NER, and SQuAD, focusing on question-answer pairs. Both processes use token embeddings, segment embeddings, and position embeddings within the BERT architecture.

Fig. 9.2

BERT frame

It is natural to identify the combination with the highest cosine similarity score. By doing so, an intense ranking scheme is used as shown in Fig. [9.3](#533412_2_En_9_Chapter.xhtml_Fig3) to identify the highest scoring pair with a secondary complexity. However, it may not work for long lists of sentences.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig3_HTML.png)

Python code snippet demonstrating the use of the SentenceTransformer library to compute cosine similarities between two lists of sentences. The code imports necessary modules, defines two lists of sentences, and computes embeddings for each list. It then calculates cosine similarities between corresponding sentences. The output shows sentence pairs with their similarity scores. Progress bars indicate the computation status, with scores of 0.2838, -0.0327, and 0.8939 for each pair.

Fig. 9.3

The singer example of vector space model

A chunking concept to divide corpus into smaller parts is shown in Figs. [9.4](#533412_2_En_9_Chapter.xhtml_Fig4) and [9.5](#533412_2_En_9_Chapter.xhtml_Fig5). For example, parse 1000 sentences at a time to search the rest (all other sentences) of the corpus or search a list of 20k sentences to divide into 20 × 1000 sentences. Each query is compared with 0–10k sentences first, and 10k–20k sentences to reduce memory storage. The increases of these two values intensified speed and memory storage and then identified the pair with the highest similarity to extract top-K scores for each query as opposed to extract and sort scores for all *n*² pairs.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig4_HTML.png)

A Python script using the SentenceTransformer library to compute cosine similarity scores between sentences. The code imports necessary modules, defines a list of sentences, and calculates embeddings. It then computes cosine similarities and identifies sentence pairs with the highest similarity scores. The output shows the top sentence pairs with their scores, such as "The new movie is awesome" and "The new movie is so great" with a score of 0.8939\. The execution time and batch processing details are displayed at the bottom.

Fig. 9.4

Multiple examples of vector space model

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig5_HTML.png)

A Python code snippet demonstrates the use of the SentenceTransformer model for paraphrase mining. The code imports necessary libraries, defines a list of sentences, and applies the model to find paraphrases. The output shows pairs of sentences with their similarity scores. Example pairs include "The new movie is awesome" and "The new movie is so great" with a high score of 0.8939, indicating strong similarity. The execution time is also displayed.

Fig. 9.5

Chunk multiple examples of vector space model

Such method is faster than brute force methods due to fewer samples. In practical industrial scenarios, more attention is paid to the speed of pre-trained models, encoding methods, and data retrieval. For example, *two-tower model* (Yang et al. [2020](#533412_2_En_9_Chapter.xhtml_CR78)), *Wide&Deep model* (Cheng et al. [2016](#533412_2_En_9_Chapter.xhtml_CR15)), etc. are shown in Figs. [9.6](#533412_2_En_9_Chapter.xhtml_Fig6) and [9.7](#533412_2_En_9_Chapter.xhtml_Fig7).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig6_HTML.png)

Diagram illustrating a similarity function model. The model consists of two encoders: a query encoder labeled "f" and a document encoder labeled "g." Both encoders process inputs such as text, social, and location data. The query encoder processes "Query Q," which includes searcher and context information, while the document encoder processes "Document D." The outputs from both encoders are fed into a similarity function, which calculates a similarity score denoted as S(Q,D).

Fig. 9.6

Two-tower model (Yang et al. [2020](#533412_2_En_9_Chapter.xhtml_CR78))

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig7_HTML.png)

Diagram comparing three types of machine learning models: Wide Models, Wide & Deep Models, and Deep Models. Wide Models consist of a single layer of input features connected directly to output units. Wide & Deep Models combine sparse features with dense embeddings, passing through hidden layers to output units. Deep Models focus on dense embeddings with multiple hidden layers leading to output units. Labels include "Sparse Features," "Dense Embeddings," "Hidden Layers," and "Output Units."

Fig. 9.7

Wide&Deep model (Cheng et al. [2016](#533412_2_En_9_Chapter.xhtml_CR15))

### 9.2.3 Term Distribution Models in IR

*Probabilistic Ranking Principle* (*PRP*) models firstly proposed by Croft and Harper in [1979](#533412_2_En_9_Chapter.xhtml_CR22) (Croft and Harper [1979](#533412_2_En_9_Chapter.xhtml_CR22)) to compute query relevance degrees and retrieval. PRP regards IR as a process of statistical inference, where an IR system predicts query relevance from retrieved documents and sorts in descending order based on predicted relevance scores. This approach is like Bayesian model machine learning. A PRP model combines relevant feedback information with IDF and estimates each item’s probabilities to optimize search engine retrieval performance. However, it is a difficult task to estimate each probability accurately in practical applications. Okapi BM25 (Whissell and Clarke [2011](#533412_2_En_9_Chapter.xhtml_CR75)) retrieval model had solved the difficulties encountered by the PRP model with satisfactory performance in TREC retrieval experiments and commercial search engines. Many IR researchers had modifications based on the BM25 model resulting in many variations, the most common form is as follows:![$$ \mathrm{sim}\left(Q,\kern0.5em D\right)=\sum \limits_{q\in Q}\log \frac{\left({r}_i+0.5\right)/\left(R-{r}_i+0.5\right)}{\left({n}_i-{r}_i+0.5\right)/\left(N-{n}_i-R+{r}_i+0.5\right)}\kern0.5em \cdot \kern0.5em \frac{\left({k}_1+1\right){f}_i}{K+{f}_i}\kern0.5em \cdot \kern0.5em \frac{\left({k}_2+1\right)q{f}_i}{k_2+q{f}_i} $$](images/533412_2_En_9_Chapter/533412_2_En_9_Chapter_TeX_Equ2.png)(9.2)There are two approaches to consider which is the best BM25 method:

1.  1.

    BM25 + Word2Vec embedding across all documents.

2.  2.

    BM25 + BERT + Word2Vec embedding for each top-k documents, select the most similar sentence embedding across top-k paragraphs.

Word2vec (Church [2017](#533412_2_En_9_Chapter.xhtml_CR19)) is about word occurrences proportions in relations holding in general over large text corpora and combines vectors of similar words into a vector space called distributional hypothesis. Word2vec embeddings are to compare query with sentence embeddings to select the one with higher cosine similarity.

Transformer-based neural network models are popular NLP research areas on enhanced parallelized processing capabilities. BERT is among those that use transformer-based deep bidirectional encoders to learn contextual semantic relationships between lexical items and performed satisfactory in many NLP tasks.

It began to retrieve documents with the most relevant document followed by paragraphs and extract sentences from selected paragraphs. BERT embeddings are used to compare query with paragraphs and select the one with higher cosine similarity. Once relevant paragraphs are available, select sentence with answer by comparing sentence embeddings based on Word2Vec embeddings trained on the whole dataset, then average word embeddings in the paragraph with BM25 score calculation as shown in Fig. [9.8](#533412_2_En_9_Chapter.xhtml_Fig8).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig8_HTML.png)

Python code snippet for analyzing and plotting COVID-19 document scores using BM25 ranking. The code imports necessary functions, filters COVID-19 related documents, and calculates BM25 scores for two queries. It then plots histograms of these scores, with the first plot titled "Incubation period" and the second "Prevalence of asymptomatic shedding and transmission." The x-axis is labeled "Scores" and the y-axis "Number of documents." The code also includes a note about downloading NLTK stopwords.

Fig. 9.8

Sample code for Word2vec embeddings with BM25 score calculation

Common word queries occurred rarely in documents with a higher number of occurrences produce sparse distribution. Contrarily, there will be similar scores at many documents if common words with same frequency occurred across documents. Documents distribution with scores and codes are shown in Figs. [9.9](#533412_2_En_9_Chapter.xhtml_Fig9) and [9.10](#533412_2_En_9_Chapter.xhtml_Fig10).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig9_HTML.png)

Two bar charts comparing document scores. The left chart, titled "Incubation period," shows a high concentration of documents with scores between 0 and 5, peaking at over 8000 documents. The right chart, titled "Prevalence of asymptomatic shedding and transmission," displays a similar pattern with scores mostly between 0 and 10, peaking at around 2000 documents. Both charts use green bars and have "Number of documents" on the y-axis and "Scores" on the x-axis.

Fig. 9.9

Documents distribution with scores and codes

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig10_HTML.png)

The image contains three sentences with associated numerical values. Sentence 1, with a value of 0.6235944271030706, discusses the similarity in incubation period distributions for MERS, noting minimal differences in mean values and 95th percentiles. Sentence 2, with a value of 0.6043460033864764, highlights the variability in estimated mean incubation periods for SARS, with some values differing from those for 2019-nCoV. Sentence 3, with a value of 0.5978659753048406, suggests that previous studies on MERS or SARS incubation periods do not need adaptation for shorter or longer periods.

Fig. 9.10

BM25 results

Since *word2vec* relies heavily on each occurrence frequency, thus, it may produce satisfactory performance on specific queries while the same for BERT on general queries.

The results of two selected queries showed that query (Sentence 1) achieved satisfactory performance on specific/rare terminology while the second query (Sentence 2) achieved satisfactory performance on normal terminology. They depend on words specification level in the query. Queries have specific/rare terminology performed satisfactorily with the most similar sentences across all documents. Queries have general terms, e.g., age, human, and climate performed satisfactorily with the most relevant documents instead of embeddings comparison across all of them. Thus, it is reasonable to compare each time the results of two approaches and select the appropriate one based on words distribution for each query.

### 9.2.4 Latent Semantic Indexing in IR

*Term Distribution Models* in IR is a rapid and effective model. It uses topics to express the implicit semantics of a document as index to replace incomplete, unreliable search terms with reliable indicants based on two assumptions:

1.  1.

    Words have common topics in document.

2.  2.

    Words not in document less likely to be related

Topic is filtered out by keywords in the Doc. Thus, *P* = (*ω*/Doc) probability distribution table is introduced: the statistics of word frequency (frequency) in the document, i.e., the law of large numbers.![$$ P\left(w|{\mathrm{Topic}}_D\right)\approx P\left(w\;|D\right)= tf\left(w,D\right)/\mathrm{len}(D) $$](images/533412_2_En_9_Chapter/533412_2_En_9_Chapter_TeX_Equ3.png)(9.3)

*Topic* is regarded as a language model, and *P* = (*ω*/Doc) is the probability of word generation in this language model so the word not only occur in topic, but has probability generated.

There are two sorting methods according to statistical language model when query *Q* is given, which are (1) *Query-likelihood* and (2) *Document-likelihood* methods.

#### 9.2.4.1 Query-Likelihood

Determine *M*[*D*], corresponding to each Doc, user’s Query is denoted as *Q* = (*q*[1], *q*[2], …, *q*[*n*] ). Query probability will be generated under the *language model* of each document can be calculated as follows (Zhuang and Zuccon [2021](#533412_2_En_9_Chapter.xhtml_CR82)):![$$ P\left({q}_1\dots {q}_k|{M}_D\right)=\prod \limits_{i=1}^kP\left({q}_i|{M}_D\right) $$](images/533412_2_En_9_Chapter/533412_2_En_9_Chapter_TeX_Equ4.png)(9.4)

Search results are obtained by sorting all computed results. However, this method calculates the probability for each Doc independently from other Docs, and the relevant documents are not utilized.

#### 9.2.4.2 Document-Likelihood

Determine each Query corresponding *M*[*Q*]. Calculate the probability that any given document will be generated under the query’s *language model* (Zhuang and Zuccon [2021](#533412_2_En_9_Chapter.xhtml_CR82)):![$$ P\left(D|{M}_Q\right)=\prod \limits_{w\in D}P\left(w|{M}_D\right) $$](images/533412_2_En_9_Chapter/533412_2_En_9_Chapter_TeX_Equ5.png)(9.5)

The object of one-mode factor analysis traditionally is a matrix composed of identical object-pair types of relationships. An example is a document-document matrix. The matrix elements may be evaluated for similarity between documents manually. This symmetric square matrix is decomposed into two matrices by eigen-analysis. The decomposed matrix is composed of linearly independent factors. Many of the factors are tiny that can be ignored usually producing an original matrix approximation.

Two-mode factor analysis object is a matrix consisting of object-pair relationships. This matrix can be decomposed into term-term, document-document, and term-document matrices using singular-value decomposition (SVD) (Aharon et al. [2006](#533412_2_En_9_Chapter.xhtml_CR3)). SVD reconstructs spatial response to the main patterns association between data by ignoring less significant effects. Thus, a term that does not occur in a document may be immediately adjacent to that document in semantic space based on identified association patterns. The information location in semantic space has a role in semantic index. SVD model test and lean with results in Latent Semantic Indexing in IR is shown in Fig. [9.11](#533412_2_En_9_Chapter.xhtml_Fig11).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig11_HTML.png)

The image illustrates two scenarios of matrix decomposition using singular value decomposition (SVD). The top equation shows a matrix \(A_{m \times n}\) where \(m < n\), decomposed into \(U_{m \times m}\), \(\Sigma_{m \times n}\), and \(V^T_{n \times n}\). The bottom equation depicts a matrix \(A_{m \times n}\) where \(m > n\), decomposed into \(U_{m \times m}\), \(\Sigma_{m \times n}\), and \(V^T_{n \times n}\). Each component is represented by colored rectangles, indicating their respective dimensions.

Fig. 9.11

SVD frame

SVD and corresponding validation results are shown in Figs. [9.12](#533412_2_En_9_Chapter.xhtml_Fig12) and [9.13](#533412_2_En_9_Chapter.xhtml_Fig13).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig12_HTML.png)

Python code snippet demonstrating the use of NumPy and Matplotlib to perform Singular Value Decomposition (SVD) on a matrix. The code imports necessary libraries, defines a list of words, and creates a matrix `X` representing word associations. SVD is applied to `X`, and a loop iterates over the words, printing and plotting them using Matplotlib. The plot limits are set to -1 to 1 on both axes, and the plot is displayed.

Fig. 9.12

Example of SVD

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig13_HTML.png)

A scatter plot visualizing word embeddings with words like "like," "enjoy," "learning," "flying," "deep," "NLP," and "I" positioned at various coordinates. The plot ranges from -1 to 1 on both axes, with "like" at the top and "I" near the bottom. The words are clustered around the center, indicating their semantic relationships.

Fig. 9.13

Validation results

### 9.2.5 Discourse Segmentation in IR

Document contents combine with articulated parts such as paragraphs exalt automatic documents segmentation according to meanings using machine learning methods to compare two adjacent sentences similarity in turn, and generate segmentation point with the lowest similarity. This unsupervised method is called *Text Tiling* (Hearst [1997](#533412_2_En_9_Chapter.xhtml_CR43)) as shown in Fig. [9.14](#533412_2_En_9_Chapter.xhtml_Fig14). Further, supervised learning methods can also be used such as classifiers constructions (Florian [2002](#533412_2_En_9_Chapter.xhtml_CR31)) or sequence models (Keneshloo et al. [2019](#533412_2_En_9_Chapter.xhtml_CR45)) to detect segmentation point.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig14_HTML.png)

The image shows a series of calculations and a narrative about a man's journey involving walking, waiting for a tram, and using a bike. On the left, calculations labeled "d" and "sim" show numerical differences and similarities, such as "d=0.7-0.9=0.2" and "sim: 0.9". On the right, a story describes the man's actions, with key words highlighted: "He walked 15 minutes to the tram stop," "tram," "home," "bike," "tire," and "garage." The bottom includes a formula: "depth(gap_i) = (sim_{i-1} - sim_i) + (sim_{i+1} - sim_i)."

Fig. 9.14

Examples of discourse segmentation

*Rhetorical Structure Theory* (*RST*) framework (Taboada and Mann [2006](#533412_2_En_9_Chapter.xhtml_CR70)) is a commonly used framework for parsing discourse as shown in Fig. [9.15](#533412_2_En_9_Chapter.xhtml_Fig15). RST common relations in English are conjunction, justify, concession, elaboration, etc. as shown in Figs. [9.16](#533412_2_En_9_Chapter.xhtml_Fig16) and [9.17](#533412_2_En_9_Chapter.xhtml_Fig17).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig15_HTML.png)

Flowchart illustrating a discussion on the potential harm of a material. It begins with a concern about health or environmental harm, labeled "1-3" in green. An elaboration follows, stating "Although it is toxic to certain animals," leading to a concession, "evidence is lacking that it has any serious long-term effect on human beings," labeled "2-3" in green. The terms "Elaboration" and "Concession" are highlighted in red.

Fig. 9.15

Example of rhetorical structure theory

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig16_HTML.png)

A diagram illustrating the structure of a movie review with hierarchical relationships. The top level is labeled "Concession" connecting to "1H." Below, "Justify" links "1A" with a conjunction at "1D," branching into "Elaboration" for "1B" and "1C," and another "Justify" for "1E" and "1F," which connects to "1G" under "Conjunction." The review text includes positive comments about the movie's potential, scenery, and acting, but concludes negatively, calling it "nothing more than hidden rip-offs."

Fig. 9.16

Examples of relations

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig17_HTML.png)

A dependency parse tree diagram with a sentence: "When they did, his commanders didn't have the initiative to do more than block a couple of roads." The word "initiative" is highlighted. Arrows indicate syntactic relationships: "ROOT" points to "have," "punct" links commas, and "dobj" connects "have" to "initiative." Below, a matrix of numerical values in varying shades of green represents data points associated with each word, with notable values like 17.4 under "did" and 20.8 under "initiative."

Fig. 9.17

Attention map

There are two approaches to identify relationships: (1) *rule-based* on iconic words such as *but, so, for example,* and (2) *machine learning* with commonly features such as *bag of words* (*BoW*) (Zhang et al. [2010](#533412_2_En_9_Chapter.xhtml_CR80)), *Discourse markers* (Fraser [1999](#533412_2_En_9_Chapter.xhtml_CR32)), *Starting/ending* *N-grams* (Robertson and Willett [1998](#533412_2_En_9_Chapter.xhtml_CR63)), Location in the text (Rothkopf [1971](#533412_2_En_9_Chapter.xhtml_CR64)), *Syntax features* (Sadler and Spencer [2001](#533412_2_En_9_Chapter.xhtml_CR65)), *Lexical and distributional similarities* (Weeds et al. [2004](#533412_2_En_9_Chapter.xhtml_CR73)).

*Discourse segmentation* task is a significant evaluation indicator for NLP development directions. From application perspective, discourse segmentation can assist users rely on intelligence to improve productivity, its technology core value can convert semi-structured and unstructured data to specific description structured in turn to support substantial downstream applications.

## 9.3 Text Summarization Systems

### 9.3.1 Introduction to Text Summarization Systems

#### 9.3.1.1 Motivation

There is excess information from copious sources to obtain the latest information daily. Although automatic and accurate summarization systems can assist users in simplifying, identifying, and understanding key information quickly, the process remains laborious. This is due to the constant emergence of new words and complex text structures in documents.

#### 9.3.1.2 Task Definition

*Text summarization* process generates text (document or document) summaries by rewriting and summarizing long text into short form (Mahalakshmi and Fatima [2022](#533412_2_En_9_Chapter.xhtml_CR50)). It refers to extract or refine text or text set key points through technologies to display original text or text set main contents or general idea. Text generation task is an information compression technique whereas a summarization process is considered as a function where input is a document or documents, and output is an input texts summary. Hence, input and output are quintessential types to classify summary tasks.

#### 9.3.1.3 Basic Approach

Summarization approaches are mainly divided into *extractive* and *abstractive* (Chen and Zhuge [2018](#533412_2_En_9_Chapter.xhtml_CR13)).

*Extractive methods* select important phrases from input text and combine them to form a summary like a copy and paste process. Many traditional text summarization methods use *Extractive Text Summary* (*ETS*) because it is simple to generate sentences without grammatical errors but cannot reflect exact sentences meanings. They are inflexible to apply novel expressions, words, or connectors outside text descriptions.

*Abstractive Text Summary* (*ATS*) methods apply language generation methods to re-organize contents, generate new words, and conclude the implied information as compared with ETS. They paraphrase text meanings composed of new words with original words summary (Agrawal [2020](#533412_2_En_9_Chapter.xhtml_CR2)), and mimic human understanding to develop contents which may not be contained in actual document text (Malki et al. [2020](#533412_2_En_9_Chapter.xhtml_CR51)).

#### 9.3.1.4 Task Goals

Summarization task objectives are to assist users to understand raw text within a short period as shown in Fig. [9.18](#533412_2_En_9_Chapter.xhtml_Fig18).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig18_HTML.png)

Diagram illustrating the benefits of summarization. The central pink box labeled "Summarization" connects to six surrounding boxes. On the left: "Highlight Central Theme," "Easy to Implement," and "Decision Making." On the right: "Compress Large Information," "Active Reading," and "Save Time." Each box represents a key advantage of using summarization techniques.

Fig. 9.18

Summarization tasks objectives

#### 9.3.1.5 Task Sub-processes

Summarization tasks are divided into the following modules as shown in Fig. [9.19](#533412_2_En_9_Chapter.xhtml_Fig19).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig19_HTML.png)

Flowchart illustrating a text summarization process. It starts with "Multiple Documents" combined into "Text," which is split into "Sentences" and converted to "Vectors." These vectors form a "Similarity Matrix" to calculate "Similarity Scores." Sentences are ranked, leading to a "Summary."

Fig. 9.19

Summarization tasks sub-processes

Input document or documents are first combined and preprocessed from continuous text form to split sentences. The sentences will be encoded into vectors form data to fit into a matrix for similarity scores calculation to obtain sentence rankings, followed by a summary with the highest possibility according to the ranking list.

### 9.3.2 Text Summarization Datasets

*Text summarization datasets* commonly used include DUC ([2022](#533412_2_En_9_Chapter.xhtml_CR25)), New York Times (NYT [2022](#533412_2_En_9_Chapter.xhtml_CR56)), CNN/Daily Mail (CNN-DailyMail [2022](#533412_2_En_9_Chapter.xhtml_CR20)), Gigaword ([2022](#533412_2_En_9_Chapter.xhtml_CR35)), and LCSTS datasets (LCSTS [2022](#533412_2_En_9_Chapter.xhtml_CR48)).

*DUC datasets* (DUC [2022](#533412_2_En_9_Chapter.xhtml_CR25)) are the most fundamental text summarization datasets developed and used for testing purposes only. They consist of 500 news articles, each with 4 human-written summaries.

*NYT datasets* (NYT [2022](#533412_2_En_9_Chapter.xhtml_CR56)) contain articles published in the New York Times between 1996 and 2007 with abstracts compiled by experts. The abstract datasets are sometimes incomplete and sporadic short sentences with an average of 40 words.

*CNN/Daily Mail datasets* (CNN-DailyMail [2022](#533412_2_En_9_Chapter.xhtml_CR20)) are widely used multi-sentence summary datasets often trained by generative summary system. They have (a) anonymized version to include entity names and (b) non-anonymized version to replace entities with specific indexes.

*Gigaword datasets* (Gigaword [2022](#533412_2_En_9_Chapter.xhtml_CR35)) are abstracts comprising the first sentence and article title with heuristic rules of approximately four million articles.

*LCSTS datasets* (LCSTS [2022](#533412_2_En_9_Chapter.xhtml_CR48)) are Chinese short texts abstract datasets constructed by Sina Weibo ([2022](#533412_2_En_9_Chapter.xhtml_CR74)).

### 9.3.3 Types of Summarization Systems

Text summarization task for input documents can be divided into two types:

1.  1.

    Single document summarization considers each input as one document.

2.  2.

    Multiple document summarization considers input has several documents

Text summarization task viewpoint can be divided into three classes:

1.  1.

    Query-focused summarization adds viewpoint to query.

2.  2.

    Generic summarization is generic.

3.  3.

    Update summarization is a special type which sets *difference* (update) viewpoint

Summarization systems based on contents can be divided into four types:

1.  1.

    Indicative Summarization describes contexts without revealing details especially the endings, it contains partial information only.

2.  2.

    Informative Summarization contains all information in a document or documents.

3.  3.

    Keyword Summarization reveals output generation is sporadic text which contains phrases or words of input documents.

4.  4.

    Headline Summarization is usually a single line summary.

These summarization systems can be divided according to summary languages such as Arabic (Elsaid et al. [2022](#533412_2_En_9_Chapter.xhtml_CR27)), Chinese (Yang et al. [2012](#533412_2_En_9_Chapter.xhtml_CR77)), English and Spanish summarization systems, etc.

### 9.3.4 Query-focused vs. Generic Summarization Systems

*Text summarization* can be *query-focused* or *generic*. Summary associated with query shows that document contents are relative to initial search query. A query-related summary generation is a process of retrieving query-related sentences/paragraphs from a document that has a strong similarity to text retrieval process. Hence, abstracts relevant searches are often undertaken by extending traditional IR techniques with many text abstracts in the literature fall into this category. A general summary, on the other hand, provides an overall sense of the document’s contents. A proper general summary should cover the main topics and minimize redundancy. Since there are no queries or topics to feed into summarization process, it is difficult to develop a high-quality general summarization method for evaluation (Gong and Liu [2001](#533412_2_En_9_Chapter.xhtml_CR36)).

#### 9.3.4.1 Query-Focused Summarization Systems

*Query-focused Summarization* (*QFS*) is primarily addressed using extractive methods to produce text that lacks coherence. QFS applied abstractive methods can overcome these limitations and improve incoherent texts availability. A *Relevance Sensitive Abstractive QFS* (*RSA-QFS*) framework (Baumel et al. [2018](#533412_2_En_9_Chapter.xhtml_CR8)) is shown in Fig. [9.20](#533412_2_En_9_Chapter.xhtml_Fig20).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig20_HTML.png)

Diagram illustrating a neural network architecture with an attention mechanism. On the left, an encoder processes input vectors \(e_0, e_1, \ldots, e_n\) into a relevance vector. This vector, along with context \(C_t\), feeds into an attention module. The recurrent neural network (RNN) decoder receives the attention output, generating predictions \(out_t\). On the right, the attention mechanism involves multiplying input vectors, applying a SoftMax function, and using hyperbolic tangent functions (\(tanh\)) to compute weighted sums, influencing the decoder's state \(s_t\) and context \(C_t\).

Fig. 9.20

RSA-QFS framework

This model assumes that a trained abstractive model includes reusable language knowledge to accomplish QFS tasks. Methods of enhancing this pre-trained single document abstraction model with explicit modeling of query dependencies are studied to improve multiple input documents operating ability and adjust generated abstractions lengths accordingly.

Further, a *sequence-to-sequence* (*seq2seq*) architecture is applied to obtain sum via an iterative extraction or abstraction pairs process: identify relevant content batches from multiple documents and abstract into a coherent text segments sequence.

QFS task includes two stages as shown in Fig. [9.21](#533412_2_En_9_Chapter.xhtml_Fig21):

1.  1.

    A relevance model to determine passages relevance to input query from source documents and

2.  2.

    A generic summarization method to combine relevant passages into a coherent summary

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig21_HTML.png)

Flowchart illustrating a document summarization process. It begins with a "Document Set" leading to "Relevant Passages" through a "Retrieve" step, influenced by a "Query." The "Relevant Passages" undergo "Generic Summarization" to produce a "Summary."

Fig. 9.21

Two stages of QFS

*Query-related text summarization* is practical for answering questions such as whether a whole or partial document has relevance to a user’s query. Query-related summaries do not provide an overall sense of the document’s content; they have query bias and are unsuitable for content summaries to answer questions such as document category, key points, and text summary.

#### 9.3.4.2 Generic Summarization Systems

A proper generic summarization should cover main topics as many as possible and minimize redundancy leading to fractious system generation and evaluation. It often lacks consensus on summary output and performance judgments without query provisions and topics to summary task.

Typical generic summarization ranking models and selected sentences are based on relevance similarity values and other semantic analyses (Gong and Liu [2001](#533412_2_En_9_Chapter.xhtml_CR36)).

### 9.3.5 Single and Multiple Document Summarization

Single document extraction in journalism has developed to *multi-document extraction* since 1990\. A variety of news articles, such as *Google News* (Google [2022](#533412_2_En_9_Chapter.xhtml_CR37)), *Columbia News Blaster* (Columbia [2022](#533412_2_En_9_Chapter.xhtml_CR21)), and *News Essence* (NewsInEssence [2022](#533412_2_En_9_Chapter.xhtml_CR55)) are inspired by multi-document summaries. The reason is that individual documents always produce contradictory results through overlapping information from multiple documents (Alami et al. [2015](#533412_2_En_9_Chapter.xhtml_CR5)) may affect the performance of summarization results.

Single document summarization research method gradually faded in past decades (Svore et al. [2007](#533412_2_En_9_Chapter.xhtml_CR69)) as mainstream research focused on multi-document summarization which could reduce text size, gather ideas, compare documents, and maintain syntactic and semantic relationships (Pervin and Haque [2013](#533412_2_En_9_Chapter.xhtml_CR59)).

#### 9.3.5.1 Single Document Summarization

*Single document summarization’s* challenge is to identify or generate informative sentences significance of the document because it often has inconsistent and intermittent information.

Salient features like sentence placement are early research (Baxendale [1958](#533412_2_En_9_Chapter.xhtml_CR10)) where 200 paragraphs selected and identified paragraphs have topic sentences at the beginning and end of paragraphs with 85% and 7%, respectively.

A single document structure and a corpus with around 400 technical documents research focusing on word frequency and word position, and cue words and skeleton were proposed in 1969 (Edmundson [1969](#533412_2_En_9_Chapter.xhtml_CR26)). Results showed that extracted summary to actual summary accuracy rate was about 44%.

Further, lexical indicators (Rath et al. [1961](#533412_2_En_9_Chapter.xhtml_CR61)), cohesion (Hasan [1984](#533412_2_En_9_Chapter.xhtml_CR42)), semantic relationships (Halliday and Hasan [1976](#533412_2_En_9_Chapter.xhtml_CR40)), and algebraic methods such as naïve-Bayes classifier processed features like uppercase words, lengths, words position (Kupiec et al. [1995](#533412_2_En_9_Chapter.xhtml_CR46)), symbolic word knowledge (Hovy and Lin [1999](#533412_2_En_9_Chapter.xhtml_CR44)), and human abstraction concept (Jing [2000](#533412_2_En_9_Chapter.xhtml_CR39)) are research areas in this field.

#### 9.3.5.2 Multiple Document Summarization

*Multiple document summarization* similarity measures and extractive techniques are comparable to single document summarization.

It used clustering to identify common themes (Erkan and Radev [2004](#533412_2_En_9_Chapter.xhtml_CR28)), composite sentences from clusters (Barzilay et al. [1999](#533412_2_En_9_Chapter.xhtml_CR9)), maximal marginal relevance (MMR) (Carbonell and Goldstein [1998](#533412_2_En_9_Chapter.xhtml_CR12)) and concatenated to multilingual environment (Evans [2005](#533412_2_En_9_Chapter.xhtml_CR29)).

Further, TFI X IDFI techniques (Salton [1989](#533412_2_En_9_Chapter.xhtml_CR66)), TF/IDF (Fukumoto [2004](#533412_2_En_9_Chapter.xhtml_CR33)), word hierarchical technique for frequent terms (You et al. [2009](#533412_2_En_9_Chapter.xhtml_CR79)), graph-based methods (Mani and Bloedorn [1997](#533412_2_En_9_Chapter.xhtml_CR52); Wan [2008](#533412_2_En_9_Chapter.xhtml_CR72)), sentence co-relation method (Hariharan et al. [2013](#533412_2_En_9_Chapter.xhtml_CR41)), logical closeness (Zhu and Zhao [2012](#533412_2_En_9_Chapter.xhtml_CR83)) and query-oriented approach (Agarwal et al. [2011](#533412_2_En_9_Chapter.xhtml_CR1)) are well developed.

### 9.3.6 Contemporary Text Summarization Systems

#### 9.3.6.1 Contemporary Extractive Text Summarization (ETS) System

Text summarization research methods aim to (Dong [2018](#533412_2_En_9_Chapter.xhtml_CR24)):

1.  1.

    Acquire important sentences.

2.  2.

    Predict sentence option according to ranking sentences.

The extractive summarization for proper sentences selection from original source text is required to:

1.  1.

    Include logical and consistent summary information from original text.

2.  2.

    Reduce similar and unimportant sentences information redundancy.

Lead 3 is a commonly used and effective method to extract the first three sentences as topic titles of an article. When dealing with important sentences, document equivalence to document topic and relevant sentences position characteristics are considered. Topic modeling, frequency-based models LSA, and Bayesian are methods applied (Farsi et al. [2021](#533412_2_En_9_Chapter.xhtml_CR30)).

Extractive summarization produces incoherent summaries compared with manual ones, its shortcomings include unresolved anaphora, unreadable sentence order, lacks textual cohesion to extract salient information from long sentences. When the system focuses on a sentence, it extracts the entire sentence (Nallapati et al. [2017](#533412_2_En_9_Chapter.xhtml_CR54)).

#### 9.3.6.2 Graph-Based Method

Graph-based ranking algorithms are successfully used in citation analysis, link social networks’ structure analysis, and the World Wide Web.

They generate graphs from input document and summary by considering the relationships between nodes (units of text) (Chi and Hu [2021](#533412_2_En_9_Chapter.xhtml_CR16)). TextRank (Mihalcea and Tarau [2004](#533412_2_En_9_Chapter.xhtml_CR53)) is a typical graph-based approach that has developed many models. A summarization of TextRank system to extract keywords from a sample text and graph is shown in Figs. [9.22](#533412_2_En_9_Chapter.xhtml_Fig22) and [9.23](#533412_2_En_9_Chapter.xhtml_Fig23).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig22_HTML.png)

Text discussing the compatibility of linear constraints over natural numbers, focusing on linear Diophantine equations, strict and nonstrict inequations. It mentions criteria for compatibility, upper bounds for minimal solutions, and algorithms for constructing minimal generating sets for various systems. These criteria and algorithms aid in solving different system types and mixed systems.

Fig. 9.22

Sample text

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig23_HTML.png)

A flowchart illustrating the relationships between concepts related to linear constraints and equations. Key terms include systems, compatibility, types, linear, diophantine, constraints, equations, strict and nonstrict inequations, solutions, algorithms, construction, minimal, and sets. The chart shows connections between these terms, such as "linear" leading to "system" and "constraints," and "solutions" leading to "sets." Below the chart, a comparison box lists keywords assigned by TextRank and human annotators. TextRank includes "linear constraints," "linear diophantine equations," "natural numbers," "nonstrict inequations," "strict inequations," and "upper bounds." Human annotators include similar terms with the addition of "minimal generating sets" and "set of natural numbers."

Fig. 9.23

Sample graph for key phrase extraction in TextRank

This kind of system is based on PageRank algorithm (Langville and Meyer [2006](#533412_2_En_9_Chapter.xhtml_CR47)) applied by Google’s search engine, its algorithm principle is *linked pages are good, and even better if they come from multiple linked pages*. Links between pages are represented by matrices like circular tables. This matrix can be converted to a transition probability matrix divided by the sum of links per page, and the page will be moved by the page viewer following a feature matrix in Fig. [9.24](#533412_2_En_9_Chapter.xhtml_Fig24).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig24_HTML.png)

Diagram illustrating the PageRank algorithm process. It starts with a list of pages and their links, forming a transition matrix. This matrix is converted into a transition probability matrix, labeled as M. The matrix is multiplied by the page surfer state vector, labeled as P, showing iterative convergence where MP equals P as time approaches infinity. The solution involves solving the eigenvalue problem and repeating transitions until convergence. An equation describes the probability of random page clicks, with a damping factor usually set to 0.85.

Fig. 9.24

Page Rank algorithm process

TextRank processes words and sentences as pages in PageRank, its algorithm defines *text units* and adds them as nodes in a graph with *relations* are defined between text units and added as edges in the graph. Generally, the weights of edges are set by similarity or score values.

Then, PageRank algorithm is used to solve the graph. There are other similar systems such as LexRank (Erkan and Radev [2004](#533412_2_En_9_Chapter.xhtml_CR28)) to consider sentences as nodes and similarity as relations or weights, i.e., IDF-modified cosine similarity to calculate similarity.

#### 9.3.6.3 Feature-Based Method

Feature-based model extracts sentences feature and evaluates their significances. There are many representative studies including Luhn’s Algorithm (Luhn [1958](#533412_2_En_9_Chapter.xhtml_CR49)), *TextTeaser**,* and *SummaRuNNer* (Nallapati et al. [2017](#533412_2_En_9_Chapter.xhtml_CR54)).

Luhn’s Algorithm is used to evaluate input words significance calculated by frequency. TextTeaser is an automatic feature-based summarization algorithm. *SummaRuNNer* is implemented by *Deep Neural Networks* (*DNN*) structure as shown in Fig. [9.25](#533412_2_En_9_Chapter.xhtml_Fig25).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig25_HTML.png)

Diagram of a neural network architecture for text classification. It consists of three main layers: input, word, and sentence layers. Each sentence is processed through these layers, represented by blue and green rectangles. The classification layer at the top, marked with diamonds labeled "1" and "0," determines the output. "Doc Rep" on the left connects to the sentence layer, indicating document representation integration. Arrows show data flow between layers and components.

Fig. 9.25

Network structure of SummaRuNNer

SummaRuNNer generates sentence feature (vector) by two layers bidirectional *Gate Recurrent Unit-Recurrent Neural Network* (*GRU-RNN*) from word embedding vectors. The lowest level classifies each sentence word level, while the highest level classifies sentence level. Double arrows indicate two-way RNN. The top layer numbered with 1s and 0s is a classification layer based on sigmoid activation to determine whether each sentence is a summary. Each sentence decision depends on substantial sentence contents, sentences to document relevance, sentences to cumulative summary representation originality, and other positional characteristics.

#### 9.3.6.4 Topic-Based Method

Topic-based model considers document’s topic features and input sentences’ scores according to topic types contained as a major topic would obtain a high rate when scoring sentences.

*Latent Semantic Analysis* (*LSA*) is based on *SVD* to detect topics (Ozsoy et al. [2011](#533412_2_En_9_Chapter.xhtml_CR58)). An LSA-based sentence selection process is shown in Fig. [9.26](#533412_2_En_9_Chapter.xhtml_Fig26) by topics represented by eigenvectors or principal axes with corresponding scores.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig26_HTML.png)

Scatter plot showing five sentences positioned based on their relevance to two topics, Topic1 and Topic2\. Sentences are labeled from Sentence1 to Sentence5\. A table on the right lists the sentences with their respective relevance scores: Sent1 is 0.9 for Topic1 and 0.25 for Topic2; Sent2 is 0.7 for both topics; Sent3 is 0.45 for Topic1 and 0.4 for Topic2; Sent4 is 0.3 for Topic1 and 0.6 for Topic2; Sent5 is 0.4 for Topic1 and 0.9 for Topic2\. Highlighted scores indicate higher relevance.

Fig. 9.26

LSA-based sentence selection sample

#### 9.3.6.5 Grammar-Based Method

Grammar-based model parses text and constructs a syntax structure, selects, or reorders the substructure. A representation framework is shown in Fig. [9.27](#533412_2_En_9_Chapter.xhtml_Fig27).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig27_HTML.png)

The image shows a syntactic parse tree diagram with three main sections. The first section represents the noun phrase "ABC dissident Jack Norman Smith," detailing its structure with parts of speech tags. The second section illustrates a prepositional phrase "in the disputed territory of GHI Island," showing the hierarchical relationship between words. The third section depicts the noun phrase "the extradition of XYZ leader Jones in DFG's extradition," highlighting the grammatical connections. Dotted lines indicate dependencies between related words across the sections.

Fig. 9.27

Grammar-based method sample network (Ozsoy et al. [2011](#533412_2_En_9_Chapter.xhtml_CR58))

Grammar pattern can produce significant paraphrases based on grammatical structures. The above example in Fig. [9.27](#533412_2_En_9_Chapter.xhtml_Fig27) showed how paraphrase extraction and replacement can be achieved by using such method. Analyzing grammatical structure feature is useful for semantic phrases reconstruction.

#### 9.3.6.6 Contemporary Abstractive Text Summarization (ATS) System

Abstractive summarization often generates summary that maintains original intent completed by humans.

This process can generate words that are not in original input representations but to facilitate summaries characteristics and fluency. However, it is complex to generate coherent phrases and connectors.

Abstractive summarization systems applying deep learning methods, Reinforcement Learning (RL), Transfer Learning (TL), and Pre-Trained Language Models (PTLMs) had developed rapidly (Alomari et al. [2022](#533412_2_En_9_Chapter.xhtml_CR6)) in recent years. These models use rules-based frameworks to consider significant events and summaries. Tree methods are ontology-related methods for abstractions (Jain et al. [2020](#533412_2_En_9_Chapter.xhtml_CR38)).

#### 9.3.6.7 Aided Summarization Method

This method combines automatic computer model or algorithm to provide significant document information for human decision.

Machine translation model to text summarization was proposed (Banko et al. [2000](#533412_2_En_9_Chapter.xhtml_CR7)) applying encoder-decoder framework as neural network model mainstream and used in abstractive summarization systems (Chopra et al. [2016](#533412_2_En_9_Chapter.xhtml_CR17)).

#### 9.3.6.8 Contemporary Combined Text Summarization System

*Pointer-Generator Networks* (See et al. [2017](#533412_2_En_9_Chapter.xhtml_CR68)) is a frequently used baseline network. It focuses on keywords and sentences with *Attention technique* (Vaswani et al. [2017](#533412_2_En_9_Chapter.xhtml_CR71)), to lever generator and pointer network according to calculated probability. Vocabulary and attention with different weights distribution are then combined. A baseline pointer-generator network framework is depicted in Fig. [9.28](#533412_2_En_9_Chapter.xhtml_Fig28).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig28_HTML.png)

Diagram illustrating a sequence-to-sequence model with attention mechanism. The source text "Germany emerge victorious in 2-0 win against Argentina on Saturday" is processed through encoder hidden states, shown as red blocks. Attention distribution is visualized with blue bars, highlighting the focus on specific words. The context vector is derived from this distribution. The decoder hidden states, shown as yellow blocks, generate a partial summary starting with "<START> Germany". Vocabulary distribution is depicted with a green bar graph, emphasizing the word "beat".

Fig. 9.28

Network framework of point generator baseline model

It noted that article tokens are fed into an encoder layer, which is a single-layer bidirectional long short-term memory (LSTM) with encoder hidden states provided. Decoder consists of a single-layer unidirectional LSTM, processes word embedding of previous words on each step and output decoder state with attention distribution.

## 9.4 Question-and-Answering Systems

### 9.4.1 QA System and AI

A QA system is an impressive way to emulate human-to-human interaction through cutting-edge technological advancements. Unlike other classification or prediction tasks, a QA system is interdisciplinary, merging traditional linguistics with computer science, computational linguistics, statistics, pattern recognition, data mining, machine learning, and deep learning methods to create an effective communication system. It plays a vital role in applications such as autoresponders, personal assistants, and sentiment chatbots today.

QA systems are a popular research topic in NLP and typically incorporate open domain common sense knowledge or specialized domain knowledge to function as qualified conversation partners. Dialogue realization depends on several components, including automatic speech recognition (ASR), NLU, dialogue management (DM), NLG, and speech synthesis (SS). A flowchart illustrating the components of a QA system is shown in Fig. [9.29](#533412_2_En_9_Chapter.xhtml_Fig29).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig29_HTML.png)

Flowchart illustrating the process of a speech-based system. It includes five sequential stages: Automatic Speech Recognition (ASR), Natural Language Understanding (NLU), Dialogue Management (DM), Natural Language Generation (NLG), and Text To Speech (TTS). Each stage is represented by a blue rectangle with white text, connected by arrows indicating the flow of information.

Fig. 9.29

Flowchart of a typical QA system

It is an integral part of system acumen. *DM* is the communication policy or dialogue strategy applied to large corpus for content organization. After transferring natural language to computer language in sequence-sequence data with character, word, or sentence level in NLU, machine intelligence selects suitable contents for language generation. Back-end technology with generated candidate answers is combined and re-ranked for optimization response in NLG. Apart from text aspect, ASR and TTS are procedures that resemble machine by human voice recognition and generation.

QA system research is divided into two categories: (1) pattern matching with rule-based and (2) language generated-based on IR and neural network. However, the back-end is equipped with more than one method to generate meaningful communication and provide meaningful feedback. A QA system in a chatbot includes an open domain focus on (1) common sense/world knowledge and (2) task-oriented for special domain knowledge databases resemble expert system involving in-depth knowledge base to support appropriate responses.

First rule-based human-computer interaction as in Fig. [9.30](#533412_2_En_9_Chapter.xhtml_Fig30) pattern recognition system challenged the Turing test in 1950s, reaching a milestone where humans could not recognize whether the opposite was a machine or human. After a long period of data collection, database used for dialogue pattern matching is large enough to rank appropriate feedbacks and give the highest scoring answers, which is a process of selection from a database of human answers regardless of the machine. After decades of development, search engines and data crawlers have supported sources for building knowledge bases, including IR, enabling search engines to retrieve relevant and up-to-date data for structured processing to form answers from QA systems. The advent of AI era enhanced QA systems mainstream can focus on cognitive science than big data feeds of neural networks on systems generations. Gradually, traditional QA system is replaced by AI machine communication as rule-based matching RNN training to realize large knowledge base to support the AI brain to imitate human reasoning called NLU.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig30_HTML.png)

A hand holding a smartphone displaying a chat interface. The screen shows a conversation between a robot avatar and a person with glasses and red hair. Green and blue speech bubbles indicate messages being exchanged between the two.

Fig. 9.30

Human and machine interaction via QA system

The main source of knowledge base in a typical QA system comes from: (1) human-human dialogue collection with handcraft is the answer from human language in linguistic and meaning where database consist of pairs dialogues. Without any imitation or learning ability, this first version rule-based QA system relies on pattern matching to measure the distance between proposed question and question-answer pattern stored pair in database. For example, artificial intelligence markup language (AIML) can answer most of daily or even professional dialogues based on large and classified handcraft database without intelligence; (2) building database focus on search engine for IR-based knowledge base. The feature of IR-based QA system is the combination of knowledge building from up-to-date knowledge bases. An IR-based QA system uses domain knowledge such as expert system to extract and generate knowledge. The procedure of unstructured data extraction and reorganization depends on NLU for reasoning. NLG includes knowledge engineering analysis for reasoning and rerank candidates’ answers optimization.

The latest database used big data for data-driven model to realize machine intelligence. When neural network had fed with sufficient data, sequence-to-sequence model like RNN and its related *Long-Short-Term Memory* naturally model as in Fig. [9.31](#533412_2_En_9_Chapter.xhtml_Fig31) skilled in sequential data processing (Cho et al. [2014](#533412_2_En_9_Chapter.xhtml_CR18)). A neural network model is considered as the black box producing learning ability with accuracy but cannot be comprehended by humans. Prior to preprocessing data was fed to neural model, and they were required to transform data format from natural word to vector for data training (Mikolov et al. [2013](#533412_2_En_9_Chapter.xhtml_CR57)). Tokenization has three levels: (1) character, (2) word, and (3) sentence. The input format decides output outcomes in encoder-decoder framework. RNN generated words may not be meaningful in the English dictionary because the character level training lacked enough corpus for a well-trained model. Further, TL with enormous data pre-trained Transformer model required to select the intended decoder for training target. For example, Dialogue GPT from OpenAI focuses on formatted dialogue training to generate responses.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig31_HTML.png)

Diagram of a Long Short-Term Memory (LSTM) cell, illustrating the flow of data. The cell includes input \(x_t\), gates \(i_t\), \(f_t\), \(o_t\), and cell state \(c_t\). Arrows indicate data flow through activation functions \(\sigma\) and operations like addition \(\oplus\) and multiplication \(\otimes\). The output is \(h_t\).

Fig. 9.31

LSTM structure

Neural network system transformed natural language to word vectors for mathematical computation to acquire response in NLP. Neural network can generate their own natural language as compared with traditional techniques.

Traditional *RNN* of seq2seq language model response generation performed lesser than big data-oriented TL such as Google’s BERT and Open AI’s GPT.

Pre-trained unsupervised learning language model achieved satisfactory performance in fine-tuning with small dataset than traditional ones, their performances were attributed to self-attention mechanism (Vaswani et al. [2017](#533412_2_En_9_Chapter.xhtml_CR71)) and identified relations in sequences with fluent and syntactic response for task execution based on GPT with fine-tuned model (Wolf et al. [2018](#533412_2_En_9_Chapter.xhtml_CR76)).

#### 9.4.1.1 Rule-Based QA Systems

*Rule-based QA systems* were proposed at the same time as Turing test in 1950s. However, original QA systems only followed rules set by humans without self-improvement capabilities like machine learning; number of dialogue pairs is stored in database prior to the system provided a concrete answer. The simplest but most efficient way to measure similarity of two groups is the cosine distance of two vectors. It is undeniable that rule-based systems have collected huge dialogue corpora over decades, giving system confidence when relying on new problems with high vector similarity. To date, mature rule-based systems are quintessential for all commercial QA systems, as the accumulation of corpora can avoid meaningless responses that compensate for insufficient domain knowledge with appropriate and specific human feedback.

#### 9.4.1.2 Information Retrieval (IR)-Based QA Systems

The knowledge base for *IR* is typically an unstructured data source, obtained through data mining methods from websites, WordNet, and other sources, which differ from paired dialogue systems. The Question-Answering System based on Knowledge Base (KBQA) is a significant branch of IR-based QA systems. Its effectiveness depends on the size of the unstructured data knowledge base used for storage. This is closely related to the process of knowledge base construction, which aims to extract useful knowledge from large datasets. There are two primary methods for processing natural language: (1) property-based and (2) relation-based methods. Property refers to the definition or concept of one thing in an English-English dictionary, used to explain another concept.

Relations refers to the relationship between two entities, where a *Name Entity Recognition* (*NER*) and idea from Ontology with *Subject-Predicate-Object* (*SPO*) *triple* must be used to extract relation. KBQA extension is ontology or *knowledge graph* (*KG*) in research. When entities are linked, the knowledge for one entity can be extracted according to questions during *Natural Language Understanding* (*NLU*). A typical KBQA with domain knowledge about ontology is shown in Fig. [9.32](#533412_2_En_9_Chapter.xhtml_Fig32), its fundamental question is about who and what corresponds to name and relations entities (Cui et al. [2020](#533412_2_En_9_Chapter.xhtml_CR23)).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig32_HTML.png)

A chat window displays a conversation between a user and an AI named Christopher. The user asks about the definition of knowledge and the meaning of ontology. Christopher responds that knowledge is a meaningful resource for understanding the world and an important philosophical topic. Ontology is described as a set of representational primitives for modeling knowledge or discourse, a system of categories for existence, and a model for knowledge representation. On the right, there is an image of a humanoid robot head with visible mechanical components and a glowing circular element near the ear.

Fig. 9.32

KBQA system demo

#### 9.4.1.3 Neural Network-Based QA Systems

Neural Network structure in a QA-generated-based system is considered as machine brain imitated by human. Encoder-Decoder framework is a sequence-to-sequence model like RNN has natural memory recalling priority and context with an attention mechanism. Dialogue system has identical requirements to represent dialogue history and avoid meaningless responses to improve users’ experiences.

Deep learning frameworks such as *TensorFlow* and *Pytorch, RNN* is easy to implement for text generation as language model. Google proposed masked language model to generate language representation called *BERT*), focusing on encoder part trained by magnitude unlabeled data in 2017\. Neural network feeds data for training according to network advantages due to different NLP tasks in long sentences. BERT can solve such problem because it deals with 11 common NLP tasks initially. Language model pre-trained by magnitude data to understand common knowledge in NLP. Fine-tuned should be applied to training specific NLP tasks based on fundamental ability (Vaswani et al. [2017](#533412_2_En_9_Chapter.xhtml_CR71)).

Open AI released another Transformer framework with unsupervised learning for pre-trained model directing decoder scheme based on GPT, Open AI GPT-2, and GPT-3 (Brown et al. [2020](#533412_2_En_9_Chapter.xhtml_CR11)). GPT with masked self-attention focuses on known text so that the word preceding is predicated as different from BERT context self-attention. GPT-3 can do inference and synonym replacement in addition to normal function for bilingual translation, text generation, and question-answer. It seems that BERT can handle more NLP tasks than GPT, but GPT text generation prowess for pre-trained model is widely used in many commercial QA systems and text summarization.

### 9.4.2 Overview of Industrial QA Systems

An industrial QA system contains an automatic dialogue system assembling chatbot internal technologies. They have several back-end composited control system responses to equip them with the necessary knowledge. Meanwhile, QA system evaluation is proposed during the training period for language model performance (Chen et al. [2017](#533412_2_En_9_Chapter.xhtml_CR14)) and on system design sufficient for both language generations.

Since the encoder-decoder framework is proposed as an end-to-end system and a sequential language model, RNN is a popular generated-based model in commercial and academics. However, its applications are mainly focused on casual scenarios at open domain without proposed question details. Thus, the response from a generated-based QA system is appropriate in pairs but lacks contents due to the data-driven model considered basic linguistic and excluded facts from knowledge base which are identical to traditional dialogue system with meaningless answers. A knowledge-grounded neural conversation model (Ghazvininejad et al. [2018](#533412_2_En_9_Chapter.xhtml_CR34)) is proposed based on the sequence-to-sequence RNN model and combined dialogue history with facts related to current contexts as shown in Fig. [9.33](#533412_2_En_9_Chapter.xhtml_Fig33).![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig33_HTML.png)

Flowchart illustrating a conversation system. The conversation history includes "Going to Kusakabe tonight." This is processed by a dialog encoder and a facts encoder, which also receives input from "World Facts." The encoders combine information to produce contextually relevant facts, such as "Consistently the best omakase" and "Amazing sushi tasting." The decoder generates the response, "Try omakase, the best in town."

Fig. 9.33

Architecture of knowledge-grounded model

Microsoft extended its industrial conversation system to achieve useful conversational applications on knowledge grounded with conversation history and external facts in 2018\. It has significant progress in real situations according to conversation history in Dialog-Encoder, word, and contextually relevant facts in Facts Encoder to responses as compared with baseline seq2seq model.

The data-driven model of QA system divided source data into conversation data and non-conversational text which means the conversation pairs are used to training system in linguistic, on the other hand, non-conversational text is the knowledge base to be filled including real-world information related to system target usage.

The performance of versatility and scalability in open domain with external information knowledge combined with textual and structured data of QA system is shown in Table [9.1](#533412_2_En_9_Chapter.xhtml_Tab1). Datasets like Wikipedia, IMDB, and TripAdvisor are used to generate conversation with real-world information and include a recommendation system function.Table 9.1

Response from conversation model knowledge grounded (Ghazvininejad et al. [2018](#533412_2_En_9_Chapter.xhtml_CR34))

| **A: Looking forward to trying** *@pizzalibretto* **tonight! my expectations are high** |
| **B: Get** *the rocco salad***. Can you eat** *calamari***?** |
| **A: Anyone in** *Chi* **have a** *dentist office* **they recommend? I’m never going back to /.../ and would love a reco!** |
| **B: Really looved** *Ora* **in** *Wicker Park* |
| **A: I’m at** *California Academy of Sciences* |
| **B: Make sure you catch** *the show* **at** *the Planetarium***. Tickets are usually limited** |
| **A: I’m at** *New Wave Cafe* |
| **B: Try to get to** *Dmitri’s* **for dinner. Their** *pan fried scallops* **and** *shrimp scampi* **are to die for** |
| **A: I just bought: [...]** *4.3-in. portable GPS navigator* **for my wife, shh, don’t tell her** |
| **B: I heard this brand** *loses battery power* |

After fact-based encoder, the response from this system becomes more meaningful with related information and logical content. Based on this framework, 23 million open domains Twitter conversations and 1.1 million Foursquare tips are used to achieve a significant improvement over the previous seq2seq model, and different from the traditional content filling which add the predefined content and fill the space in sentences.

It is well known that industrial QA systems are not limited to one model, many models have been assembled into a language model for end-to-end dialogue. In this architecture, the dialogue encoder is independent of fact encoder in the system, but it is complementary to fact encoder when applied because facts require information from dialogue history, especially to match context-dependent information bands. There is intentional information as part of the response. From implementation perspective, multi-task learning is used to handle factual, non-factual, and autoencoder tasks depending on the intended work of the system. Multi-task learning can separate two encoders independently while training the model, and after training on the dialogue dataset, the factual encoder part uses IR to expand knowledge base for more meaningful answers. In a way, a fact encoder is like a memory network, which uses a store of relevant facts relevant to a particular problem. Once the query contains a specific entity in the sentence, the sentence has been assigned a specific name entity, the name entity recognizes (NER) by matching keywords or linked entities, or even named entities and calculates its weight on input and dialogue history to generate a response. The original storage network model uses a BoW, but in this model, the encoder directly converts input set to a vector unlike storage network model.

Since the system is a fully neural-based data-driven model, they created an end-to-end RNN system using a traditional seq2seq model, including (LSTM) and Gate Recurrent Unit (GRU) model. For ensemble structures such as two-class RNNs, constructing a simple GRU is usually faster than LSTM model. The implementation of GRU means that the system does not have Transformer’s attention mechanism or other invariants for neural network computation.

#### 9.4.2.1 AliMe QA System

*AliMe* is a module of Taobao app commercial QA product. The answer consists of IR and sequence-to-sequence-based generation models (Qiu et al. [2017](#533412_2_En_9_Chapter.xhtml_CR60)). The system reorders candidate’s response and uses attention mechanism with context to select the best feedback to users. Using *AliMe* to replace online human customer service for most known questions become a trend since it released the first version. *AliMe* is a typical customer service QA system in e-commerce industry that answers millions of questions automatically per day. According to a survey of daily questions suggested by Taobao app users on shopping problems, statistical data revealed that except most are business questions, 5% of the remaining questions are chitchat. The 5% questions on genuine demands motivate *AliMe* to add a common sense open-domain chat function. It has satisfactory performance as both IR and generation-based system since the pre-trained seq2seq model is used twice for response generation and re-ranked with attention to a set of responses from IR with knowledge originate based and seq2seq previously generated. Figure [9.34](#533412_2_En_9_Chapter.xhtml_Fig34) shows the Seq2Seq model with attention learning.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig34_HTML.png)

Diagram illustrating a sequence-to-sequence model with attention mechanism for translation. The model processes input words in Chinese, such as "不好意思" (Sorry) and "刚有事" ((I) have been busy), through hidden states h1 to h4\. An alignment model generates attention weights α3,1 to α3,4, which contribute to context vector c3\. This vector aids in decoding output words in Chinese, like "亲" (Hey) and "没事的" (that's OK), through states s1 to s4\. The process includes an end-of-sequence token <EOS>. The diagram highlights the attention mechanism's role in translating the phrase "没事的."

Fig. 9.34

Seq2Seq model with attention

Since *AliMe* has two parts in generation that use different formats to obtain information as abovementioned. IR-based models use a natural language word matching knowledge base, Seq2seq generative model, and a scoring model to re-score output responses as they are generated is word embeddings with vectors. The IR-based dataset consists of 9,164,834 QA pairs conversations by real customers from business domain. Researchers used an inverted index to match these nine million conversations with input sentences containing the same words and used BM25 to measure the similarity between input sentences and the selected questions to obtain answers to the most similar questions as answers to input questions. Traditional IR-based systems avoid problems where the system cannot answer common sense-type questions.

Microsoft used GRU to reduce computational power and response time span as well as AliMe selected RNN GRU to improve response efficiency. During optimization, beam search in decoder assisted to identify the highest conditional probability to obtain optimizer response sentence within parameters. The performance showed that *IR + generation + rerank* approach by seq2seq model and mean probability scoring function evaluation obtained the highest score as compared with other methods.

#### 9.4.2.2 Xiao Ice QA System

*Xiao Ice* (Zhou et al. [2020](#533412_2_En_9_Chapter.xhtml_CR81)) is an AI companion sentient chatbot with more than 660 million users worldwide, which takes intelligent quotient (IQ) and emotional quotient (EQ) in system design as shown in Fig. [9.36](#533412_2_En_9_Chapter.xhtml_Fig36). It focused on chitchat compared with other commonly used QA systems. According to conversation-turns per session (CPS) evaluation score, its grade is 23 higher than most chatbots. Figure [9.35](#533412_2_En_9_Chapter.xhtml_Fig35) shows a system architecture of Xiao Ice.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig35_HTML.png)

Diagram illustrating a conversational AI architecture with three layers. The User Experience Layer includes platforms like Weibo, Tencent, WeChat, Meipai, Line, and Facebook Messenger, supporting full duplex voice and message-based conversations. The Conversation Engine Layer features Core Chat with General and Domain Chat, Skills such as Task Completion, Deep Engagement, Image Commenting, and Content Creation, and Empathetic Computing focusing on user understanding and social skills. The Dialogue Manager includes a Global State Tracker and Dialogue Policy. The Data Layer comprises Xiaolce and User Profiles, Paired and Unpaired Datasets, Topic Index, and Knowledge Graphs.

Fig. 9.35

Xiao Ice system architecture

Xiao Ice exists on 11 social media platforms including WeChat, Tencent QQ, Weibo, and Facebook as an industrial application. It has equipped with two-way text-to-speech voice and can process text, images, voice, and video clips for message-based conversations. Also, its core chat function can distinguish common or specific domain topic chat types so that it can change topics easily and automatically provide users with deeper domain knowledge. A dialogue manager is like an NLP general pipeline with dialogue management to path conversation states such as core chat contents for open or special domains to process data from different sources that are tractable. The Global State Tracker is a vector of Xiao Ice’s responses to analyze text strings for entities and empathy. It is vacant and gradually filled with rounds of conversations. Dialogue strategies are primarily designed for long-term users, based on their feedbacks to enhance interactions engagement, optimize personality with two or three levels of achievements. A trigger mechanism is to change a topic when the chatbot repeats or answers information that are always valid, or when a user’s feedback is mundane within three words. Once the user’s input has a predefined format, a skill selection part is activated to process different inputs. For example, images can be categorized into different task-oriented scenarios. If an image is food related, the user will be taken to a restaurant display, like a task completion by personal assistants in advising weather information or making reservations, etc.

Xiao Ice has a few KGs in the data layer as its original datasets come from popular forums such as Instagram in English or Douban in Chinese. These datasets are categorized as multiple topics with a small knowledge base as possible answers. It also follows the rules of updating the knowledge base through machine learning when new topics emerge. It is noted that not all new entities or topics are collected unless the entity is contextually relevant, or a topic has higher popularity or freshness in the news for rankings. User’s personal interests can be adjusted individually.

However, with so many features that can include the core part Empathetic Computing as an add-on, it is not a mandatory part of a full chatbot, but a functional and compelling feature to compete with the industry. The core of Xiao Ice is an RNN language model that creates open and special domain knowledge. Figures [9.36](#533412_2_En_9_Chapter.xhtml_Fig36) and [9.37](#533412_2_En_9_Chapter.xhtml_Fig37) show an RNN-based neural response generator with examples of inconsistent responses generated by seq2seq model in Xiao Ice QA system, respectively.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig36_HTML.png)

Diagram illustrating a neural network model for natural language processing. The model consists of a Source RNN and a Target RNN. The Source RNN processes the input sentence "You like Ashin that much EOS," while the Target RNN generates the output "Why not? EOS." Two tables provide contextual information: the left table describes the input with attributes like topic (music, Ashin), intent (request), sentiment (sad), and more. The right table describes the output with attributes like topic (music, Ashin), intent (inform), sentiment (happy), and more. Arrows indicate connections between the RNNs and the tables, highlighting the transformation of input to output.

Fig. 9.36

RNN-based neural response generator

![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig37_HTML.png)

Two dialogues between a human and AI chatbots. On the left, the human asks the S2S-Bot its age, receiving responses of "16" and "18." On the right, the human asks Xiaolce the same question, receiving consistent answers of "18," with Xiaolce humorously stating a wish to remain 18 forever.

Fig. 9.37

Examples of inconsistent responses generated using a seq2seq model

In general, response generation in AliMe uses seq2seq model to generate natural language and rerank the optimizer for user’s answer whereas Xiao Ice also has a candidate generator and candidate ranking list. For the generator, one is a sequential model trained by a pair of datasets learning the dialogue format, the other is querying the knowledge graph to obtain entities for related information stored in knowledge base. Candidate ranking includes semantic computation and Xiao Ice personality for answer optimization with IR, neural model, and KG selection.

#### 9.4.2.3 TransferTransfo Conversational Agents

A QA system consisted of traditional and current mainstream methods, the above systems used Seq2Seq model responsible for both language model and candidate response optimizer. Since neural network is a data-driven model, its performance relies on huge amount of big data. Transformer is a model architecture forgone recurrence but entrusted in attention mechanism entirely to draw global dependencies between input and output based on attention mechanism.

Open AI GPT-2 TL architecture has an outstanding feature to include decoder part layers advantages for response generation. The masked self-attention implemented on GPT-2 can generate the next word based on acquired information, understand the known text, predict, or use experience to fill up the blank for next word to match with the whole article meaning.

GPT-2 fine-tune 40G pure text to learn natural language semantics, syntax with target usage, and suitable dataset scalability for specific NLP tasks. TransferTransfo (Wolf et al. [2018](#533412_2_En_9_Chapter.xhtml_CR76)) is a GBP-2 variant using persona-chat dataset to fine-tune the original model, its generated utterance changes from long text to dialogue format. TransferTransfo prototype is a pre-trained model on document-level continuous sequence and paragraphs with a wide range of information. After that, fine-tune strengthen input representation and use a multi-task learning scheme for adjustments. Every input token included word and position embedding during input representation.

For TL system dialogue example as in Fig. [9.38](#533412_2_En_9_Chapter.xhtml_Fig38), personal-chat datasets in the real world can define users’ backgrounds and their interests as topics during communications. The contexts contained are meaningful conversation that can reveal empirical improvements in discriminative language understanding tasks. Thus, Transformer is an evolutional system to imitate human behavior and promote neural network model.![](images/533412_2_En_9_Chapter/533412_2_En_9_Fig38_HTML.png)

A text-based image shows two personas and a conversation between them. Persona 1 enjoys skiing, dislikes Mexican food, and likes eating Cheetos. Persona 2 is an artist with four children, recently got a cat, and loves watching "Game of Thrones." The conversation includes greetings, discussing children, snacks like Cheetos, and TV preferences. Persona 2 mentions watching "Game of Thrones" and painting, while Persona 1 does not watch much TV.

Fig. 9.38

Example dialogue from PERSONA-CHAT dataset

Exercises

1.  9.1.

    What is IR in NLP? State and explain why IR is vital for the implementation of NLP applications. Give two NLP applications to illustrate.

2.  9.2.

    In terms of implementation technology of IR systems, what are the major difference between traditional and latest IR systems. Give one IR system implementation example to support your answer.

3.  9.3.

    What is Discourse Segmentation? State and explain why Discourse Segmentation is critical for the implementation of IR systems.

4.  9.4.

    What is Text Summarization (TS) in NLP? State and explain the relationship and differences between TS system and IR systems.

5.  9.5.

    What are two basic approaches of Text Summarization (TS)? Give examples of TS systems to discuss how they work by using these two approaches.

6.  9.6.

    What are the major differences between Single vs. Multiple documentation summarization systems? State and explain briefly the related technologies being used in these TS systems.

7.  9.7.

    What are the major characteristics of contemporary Text Summarization (TS) systems as compared with traditional TS systems in the past century? Give example(s) to support your answer.

8.  9.8.

    What is a QA system in NLP? State and explain why QA system is critical to NLP. Give two examples to support your answer.

9.  9.9.

    Choose any two industrial used QA systems and compare their pros and cons in terms of functionality and system performance.

10.  9.10.

    What is Transformer technology? State and explain how it can be used for the implementation of QA system. Give an example to support your answer.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_10](https://doi.org/10.1007/978-981-96-3208-4_10)

# 10. Large Language Models (LLMs) and Generative Artificial Intelligence (GenAI)

Raymond Lee^([1](#533412_2_En_10_Chapter.xhtml_Aff2) [ ](#533412_2_En_10_Chapter.xhtml_ContactOfAuthor2))(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, ChinaRaymond LeeEmail: [raymondshtlee@uic.edu.cn](mailto:raymondshtlee@uic.edu.cn)

## 10.1 Introduction to LLM and GenAI

### 10.1.1 What Is a Large Language Model (LLM)?

*Large Language Models (LLMs)* are innovative machine learning models designed to learn from textual data, understand language patterns such as grammar, syntax, context, semantics; and process by models’ sophisticated architectures to generate relevant coherent and contextual text; translate languages; summarize content and answer questions in NLP.

They are derived from advancements in neural networks, with the Transformer architecture now dominating the field, having surpassed recurrent neural networks (RNNs) and long short-term memory (LSTM) networks. However, RNNs have limitations to process long text sequences and often incur *vanishing gradients* problems to capture long-term dependencies in language (Choi et al. [2017](#533412_2_En_10_Chapter.xhtml_CR13)).

The *Transformer model* proposed by Vaswani et al. ([2017](#533412_2_En_10_Chapter.xhtml_CR49)) has revolutionized language models’ training and deployment techniques. Transformers use *self-attention mechanisms* to weigh the importance of different words in a sentence regardless of their positions to overcome RNNs’ and LSTMs’ limitations. This breakthrough has guided the subsequent foundational models’ innovations such as *BERT* and *Generative Pretrained Transformers (GPT)* in the LLM domain (Devlin et al. [2019](#533412_2_En_10_Chapter.xhtml_CR18)).

For example, *Generative Pretrained Transformer 3 (GPT-3)* by *OpenAI* (OpenAI [2024](#533412_2_En_10_Chapter.xhtml_CR41)) was proposed by Brown et al. ([2020](#533412_2_En_10_Chapter.xhtml_CR8)). It generates human-like text ranging from essays composition to code snippets creation with over 175 billion parameters to capture intricate linguistic nuances than lesser models’ endeavors. Other prominent LLMs such as BERT were proposed by Devlin et al. ([2019](#533412_2_En_10_Chapter.xhtml_CR18)) for language understanding rather than generation, and its deep bidirectional training has achieved exceptional results including question answering and sentence prediction tasks on various NLP benchmarks.

LLMs’ generalization abilities can be fine-tuned with minimal additional data once trained, making them versatile and applicable to a wide range of tasks across industries. Pretrained models such as BERT (BERT [2024](#533412_2_En_10_Chapter.xhtml_CR5)) and GPT (ChatGPT [2024](#533412_2_En_10_Chapter.xhtml_CR11)) have significantly reduced the computational cost and development time for language-based AI systems to become central in today’s AI ecosystem (Kocijan and Djuric [2020](#533412_2_En_10_Chapter.xhtml_CR31)).

Figure [10.1](#533412_2_En_10_Chapter.xhtml_Fig1) shows a timeline of LLM evolution from *RNNs, LSTM networks, Transformers, BERT, and GPT to ChatGPT*.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig1_HTML.png)

Graph titled "Timeline of LLM Evolution" showing the development of language models from 2010 to 2023\. Key milestones include RNNs in 2010, LSTM in 2014, Attention Mechanism in 2015, Transformers in 2017, BERT in 2018, GPT-2 in 2019, GPT-3 in 2020, ChatGPT (GPT-3.5) in 2022, and ChatGPT-4 in 2023\. The graph indicates a progressive increase in model complexity and capability over time.

Fig. 10.1

Timeline for the evolution of LLMs (2010–2024)

### 10.1.2 Understanding Generative Artificial Intelligence (GenAI)

*GenAI* refers to AI systems that can generate new content regardless of text, images, music, or other forms of media based on the learnt patterns from vast datasets. Unlike traditional AI systems perform classification, regression, or decision-making tasks based on given data, GenAI systems can create original outputs that resemble human-generated content.

*Generative Adversarial Network (GAN)* proposed by Goodfellow et al. ([2014](#533412_2_En_10_Chapter.xhtml_CR101)) is a foundational technique that underpinned many GenAI systems. It consists of two neural networks (1) a generator to create new data instances and (2) a discriminator to evaluate them against real-world data. This adversarial process complemented the generator to learn and create realistic new content outputs progressively (Creswell et al. [2018](#533412_2_En_10_Chapter.xhtml_CR15)). Figure [10.2](#533412_2_En_10_Chapter.xhtml_Fig2) shows a GAN schematic diagram for image generation.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig2_HTML.png)

Diagram illustrating a Generative Adversarial Network (GAN) process. On the left, a "Training Set" of real-world images, including a dog, feeds into the system. Below, "Noise" inputs into a "Generator" to create a fake image resembling the dog. Both real and generated images are evaluated by a "Discriminator," which outputs a green light for "Real" and a red light for "Fake." Arrows indicate the flow of data between components.

Fig. 10.2

GAN for image generation

In NLP, GenAI manifests language models to generate human-like text. GPT-3 is a prime example of how GenAI produces coherent text that can engage in conversations, write stories, or even simulate different personas (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)). It relies on vast amounts of training data and robust neural networks to generate content in alignment with human linguistic and cognitive patterns.

Generative AI (GenAI) extends beyond text generation. The *DALL·E* system developed by OpenAI, is a model that generates detailed images from textual descriptions by determining the intersection between vision and language. Similarly, tools like StyleGAN are used to generate highly realistic human faces, artworks, and other types of media, showcasing the creative potentiality of GenAI (Elgammal et al. [2017](#533412_2_En_10_Chapter.xhtml_CR19)).

### 10.1.3 The Intersection of LLM and GenAI

The convergence of LLMs and GenAI represents a fascinating area in modern AI, as LLMs provide the necessary linguistic and contextual understanding for generative models, enabling them to train on massive datasets and produce human-like text (Liu and Lapata [2019](#533412_2_En_10_Chapter.xhtml_CR33)). These models serve as the foundation of many GenAI systems, particularly in natural language generation (NLG). GPT-3, for example, has demonstrated remarkable potential to interpret complex texts and summarize them to generate highly coherent and contextually relevant responses. This dual capability reflects the synergy between LLMs and GenAI (Yang et al. [2019](#533412_2_En_10_Chapter.xhtml_CR50)).

Multimodal models represent another area of intersection to combine textual, visual, and auditory data. *Contrastive Language–Image Pretraining (CLIP)* by OpenAI in addition to DALL·E, further emphasizes the growing intersection between language and vision. CLIP enables language models to interpret and generate visual content based on textual descriptions, highlighting the potential of language models can extend beyond text-based tasks into vision (Lu and Tzu [2020](#533412_2_En_10_Chapter.xhtml_CR35)).

### 10.1.4 The Importance of LLMs in Modern AI

LLMs capabilities to generate coherent text, interpret complex language structures, and integrate contextual information are imperative to many modern AI-powered systems by their widespread applications, transformative impacts, and potentiality.

1.  1.

    *Applications Across Industries:* LLMs can automate complex tasks required by human expertise previously. In healthcare, LLMs are adopted to analyze medical texts, summarize patient records, and assist in drug discovery (Choi et al. [2017](#533412_2_En_10_Chapter.xhtml_CR13)). In finance, they support sentiment analysis, fraud detection, and report automation. In legal, they support contract analysis and documents research for rapid summarization and interpretation. These applications have underscored the LLMs’ significance to enhance productivity and decision-making across different domains (Raghavan et al. [2020](#533412_2_En_10_Chapter.xhtml_CR44)).

2.  2.

    *Conversational AI and Customer Service*: Conversational AI systems such as chatbots and virtual assistants are visible LLMs applications. They adopt LLMs to understand, generate human-like responses in real-time conversations, and provide personalized assistance to users. *Siri, Alexa,* and *Google Assistant* are examples to interact with users in natural language (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)).

3.  3.

    *Enhancing Creativity and Content Generation*: LLMs have driven a surge of AI-enhanced creativity. In media and entertainment industries, *OpenAI’s GPT* models are adopted to generate articles, scripts, and stories by writers, marketers, and content creators to brainstorm ideas, generate drafts, and create engaging content (Ghazvinian et al. [2021](#533412_2_En_10_Chapter.xhtml_CR22)).

4.  4.

    *Multilingual and Cross-Cultural Communication*: LLMs have advanced in machine translation for accurate and nuanced translations between languages (Zhang and Chai [2020](#533412_2_En_10_Chapter.xhtml_CR51)). *Google Translate* and *Microsoft Translator* adopted LLMs to interpret and translate text in real time to remove language barriers. This has profound implications for business, diplomacy, education, and tourism.

5.  5.

    *The Future of Human-Machine Interaction*: LLMs have the potentiality of transforming human-machine interaction. As they become sophisticated, they enable machines to engage in deeper, meaningful conversations with humans (Summerville et al. [2018](#533412_2_En_10_Chapter.xhtml_CR47)). This can lead to intuitive interfaces interaction development for AI systems accessible and user-friendly.

LLMs are not without challenges. The computational training cost and models deployment require vast amounts of data and processing power (Khan et al. [2021](#533412_2_En_10_Chapter.xhtml_CR29)). They can also sometimes generate biased or harmful content and reflect them in the training data. Hence, ongoing research is focused on ethical and societal implications improvements (Blasi et al. [2021](#533412_2_En_10_Chapter.xhtml_CR6)).

## 10.2 Foundations of LLMs

### 10.2.1 Neural Network Architectures

*Neural networks* are the foundation of machine learning and NLP in LLMs development to mimic the cognitive functions of the human brain. *Artificial neural networks (ANNs)* have layers of nodes (neurons), where each node in a layer is connected to nodes in the subsequent layer. These neural networks aim to process and interpret input data such as text, images, or sounds through multiple abstraction stages.

*Multi-Layer Perceptron (MLP)* is one of the earliest neural networks restrained by capturing temporal dependencies in data for language tasks. *RNNs* have extended loops advancement in the network to handle data sequences for NLP tasks such as text generation, translation, and sentiment analysis to understand context over time. However, they contend with learning long-term dependencies due to vanishing or exploding gradients and limited scalability for large-scale language modeling tasks (Hochreiter and Schmidhuber [1997](#533412_2_En_10_Chapter.xhtml_CR26)).

To address these issues, *LSTM networks* and *Gated Recurrent Units (GRUs)* are developed. LSTMs introduced memory cells to store information over longer time spans, promoting the models’ capabilities to retain and adopt contextual information from an earlier sequence (Hochreiter and Schmidhuber [1997](#533412_2_En_10_Chapter.xhtml_CR26)). GRUs simplified LSTM by merging certain gates, making them computationally efficient while maintaining performance (Cho et al. [2014](#533412_2_En_10_Chapter.xhtml_CR12)). These architectures have formulated modern language models’ progression to exercise sequential data but are still restrained by scalability and parallelization.

*Convolutional Neural Networks (CNNs)* primarily used in computer vision tasks have accessed to NLP through sentence classification and character-level modeling applications. CNNs extracted hierarchical features from input data to capture local dependencies and promote efficiency (Kim [2014](#533412_2_En_10_Chapter.xhtml_CR30)). However, their fixed-size receptive fields have insufficient long-term dependencies recognition in text.

Despite the contributions of RNNs, LSTMs, GRUs, and CNNs, none of these architectures can prove ideal in handling large-scale sequential data or learning global dependencies across long sequences that are crucial for machine translation, summarization, and text generation tasks leading to the attention mechanisms and the Transformer architecture development.

### 10.2.2 Attention Mechanisms

*Attention mechanisms* have revolutionized NLP by allowing models to selectively focus on relevant parts of the input sequence when making predictions. They weigh the importance of different input tokens dynamically and process longer texts without disregarding earlier parts of the sequence to solve the limitations of earlier neural network models.

The seminal paper by Bahdanau et al. ([2014](#533412_2_En_10_Chapter.xhtml_CR2)) proposed the *attention* concept in machine translation. The encoder, in traditional *sequence-to-sequence models*, processes the input sequence into a fixed-size representation, and the decoder generates the output sequence. It compels the entire input sequence to a fixed-size vector in dealing with long sentences complications, allowing the decoder “*attends*” to different parts of the input sequence at each step during the decoding process to assign different weights on each input token. This dynamic approach has significantly improved machine translation and other NLP tasks.

It computes a weighted sum of all input vectors (hidden states), where these weights represent the importance of each token relative to others in the sequence. These weights are determined by a scoring function such as dot-product or additive attention to assess the similarity between the current decoder state and each encoder state (Luong et al. [2015](#533412_2_En_10_Chapter.xhtml_CR37)). This method allowed models to capture more global information in the sequence, adapt dynamically based on the context, mitigate the vanishing gradient problem, and handle long-range dependencies.

*Self-attention* is a variant of attention mechanisms to expand NLP models’ capabilities. Unlike traditional attention mechanisms that required separate encoder and decoder layers, self-attention allowed each token in the sequence attends to every other token in the same sequence. This concept is crucial for building models that can parallelize computation to process long sequences (Vaswani et al. [2017](#533412_2_En_10_Chapter.xhtml_CR49)).

### 10.2.3 The Transformer Architecture

The *Transformer architecture* proposed by Vaswani et al. ([2017](#533412_2_En_10_Chapter.xhtml_CR49)) has signified a fundamental shift in LLMs design by building upon the self-attention concept and discarded RNNs’ sequential processing nature for fully parallelizable training and inference. This shift is crucial for scaling up language models to handle larger datasets and longer sequences to models’ creation capable of human-like text generation. Figure [10.3](#533412_2_En_10_Chapter.xhtml_Fig3) shows the original Transformer architecture.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig3_HTML.png)

Diagram of a transformer model architecture. On the left, the encoder consists of layers with multi-head attention and feed-forward networks, each followed by add and norm operations. Positional encoding is applied to input embeddings. On the right, the decoder includes masked multi-head attention, multi-head attention, and feed-forward layers, also with add and norm operations. Positional encoding is applied to output embeddings. The decoder outputs probabilities through linear and softmax layers. Arrows indicate data flow between components.

Fig. 10.3

Transformer architecture

The Transformer’s core component is a *multi-head self-attention mechanism* focusing on different parts of the input sequence simultaneously. Each attention head processes a different sequence representation to capture diverse aspects of the information. The outputs of all attention heads are then concatenated and traversed in a feed-forward network to generate the final output (Vaswani et al. [2017](#533412_2_En_10_Chapter.xhtml_CR49)). This architecture can learn both local and global dependencies in text for translation, summarization, and text generation tasks.

It has other key components. The *position encoding* compensates for the lack of sequential structure as self-attention is order-agnostic. They inject information about the tokens order into the model to understand the relative position of words in a sentence (Vaswani et al. [2017](#533412_2_En_10_Chapter.xhtml_CR49)). The residual connections and layer normalization improve training stability and large models’ performance without vanishing gradient problem (He et al. [2016](#533412_2_En_10_Chapter.xhtml_CR25)).

It also uses its attention’s stacked layers and feed-forward networks for hierarchical learning representations. This layered structure can capture abstract features rigorously as the data traverse the network to its robust language modeling capabilities.

The Transformer architecture has led to widespread adoption in NLP and beyond with variations and improvements over the years. It is the foundation for successful LLMs such as BERT, GPT, and T5 are the new benchmarks in various language tasks.

### 10.2.4 Scaling Up: From BERT to GPT

The *Transformer architecture* has inspired researchers to explore the potentiality of scaling up language models to new heights. *BERT* and *GPT* are two landmark models to represent different approaches for language tasks.

BERT is a Transformer-based model proposed by Devlin et al. ([2018](#533412_2_En_10_Chapter.xhtml_CR16)) to understand the contextual relationships between words in a sentence. Unlike previous models that processed text either from left to right or right to left, BERT proposed bidirectional training to learn from both directions simultaneously. This approach allowed BERT to capture abundant contextual information and improve performance on a wide range of NLP tasks such as question answering and sentence classification (Devlin et al. [2018](#533412_2_En_10_Chapter.xhtml_CR16)).

BERT’s training process consists of two major steps: pretraining and fine-tuning. During pretraining, the model is trained on a large corpus using two unsupervised tasks—masked language modeling (MLM) and next sentence prediction (NSP). In MLM, random words in a sentence are masked, and the model is tasked with predicting the missing words. NSP, on the other hand, trains the model to understand relationships between sentences. Once pretrained, BERT can be fine-tuned on specific downstream tasks using relatively small task-specific datasets making it highly versatile and efficient.

GPT is another proposed by Radford et al. ([2021](#533412_2_En_10_Chapter.xhtml_CR43)). It took a different approach by focusing on generative tasks. GPT is a unidirectional model that processed text from left to right effective for language generation tasks such as text completion, story generation, and dialogue systems. Unlike BERT, GPT is trained by an auto-regressive approach to predict the next word in a sequence based on the previous words. This generative capability has become the foundation for GPT-2 and GPT-3 models to demonstrate remarkable coherent and contextually text generation (Radford et al. [2021](#533412_2_En_10_Chapter.xhtml_CR43)).

As researchers scaled up the size of GPT models, they discovered that larger models not only improve performance on language tasks but also exhibit emergent capabilities that are absent in smaller models. GPT-3, with its 175 billion parameters, is one of the largest language models to perform a wide range of tasks with little to no task-specific training (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)). This phenomenon, known as few-shot learning, allows GPT-3 to generalize across tasks and generate human-like text with impressive fluency.

The scaling of language models from BERT to GPT-3 has uplifted the boundaries of what was possible with AI and NLP. As these models continued to grow, they raised important questions about the ethical implications of large-scale language generation such as the potentiality of generating misinformation, reinforcing biases, and the environmental impact of training massive models (Bender et al. [2021](#533412_2_En_10_Chapter.xhtml_CR4)).

## 10.3 Key Players in the LLM Landscape

### 10.3.1 ChatGPT by OpenAI (Current Version: GPT-4)

The *GPT* (ChatGPT [2024](#533412_2_En_10_Chapter.xhtml_CR11)) series by *OpenAI* (OpenAI [2024](#533412_2_En_10_Chapter.xhtml_CR41)) represented a breakthrough in LLMs and NLP. These models are designed to generate human-like text by leveraging a Transformer-based architecture and vast datasets. Each generation from GPT-1 to recent GPT-4 has demonstrated increasing complexity, performance, and applicability levels.

#### 10.3.1.1 Evolution of GPT Models

*GPT models* have evolved from *GPT-1 (117 M parameters)*, *GPT-2 (1.5B parameters)*, and *GPT-3 (175B parameters)* to *GPT-4*, with each iteration has improved in size, performance, and training strategies. They pretrained on a diverse corpus of internet data including articles, books, websites, and other content available for public, and fine-tuned for specific tasks to optimize accuracy.

#### 10.3.1.2 System Architecture

The *GPT series’ core system* architecture is based on the Transformer model by Vaswani et al. ([2017](#533412_2_En_10_Chapter.xhtml_CR49)). It consists of an encoder-decoder mechanism, though GPT used only the decoder part to focus on language generation tasks. The main components of *GPT’s architecture* include:

1.  1.

    *Multi-Head Attention Mechanism*: This allowed the model to focus on different parts of a sentence simultaneously and improve its understanding of linguistic patterns, contexts, and relationships within the input text.

2.  2.

    *Layer Normalization and Residual Connections*: These techniques stabilized the training process to ensure that the gradient can traverse the network smoothly and reduce vanishing or exploding gradients problems in deeper layers.

3.  3.

    *Feed-Forward Neural Networks:* Each transformer block contains a feed-forward neural network (FFN) that processed the output of the multi-head attention to capture nonlinear dependencies.

4.  4.

    *Positional Encoding:* Since transformers lack inherent sequence awareness, GPT is incorporated with positional encodings to understand word order within input sequences.

#### 10.3.1.3 Applications and Usage

*GPT models* undergo a *two-stage training process: pretraining and fine-tuning*. It learnt language representations from a large corpus by predicting the next token in a sequence to pre-train the model and fine-tune it with task-specific datasets to specialize in targeted applications such as answering questions, summarizing text, or generating creative content.

The GPT series have revolutionized NLP for seamless interaction through chatbots, translation, creative writing, and more. However, bias mitigation, computational costs, and responsible deployment are areas for research and development.

### 10.3.2 Pathways Language Model (PaLM) by Google DeepMind (Current Version: PaLM 2)

The *Pathways Language Model (PaLM)* by *Google DeepMind* (Google [2024](#533412_2_En_10_Chapter.xhtml_CR23)) is a next-generation LLM. It is built on *Google’s Pathways framework* to demonstrate exceptional performance across various tasks such as reasoning, natural language understanding, translation, question answering, and code generation. *PaLM* emphasized on scale and efficiency leveraging billions of parameters to overcome earlier models’ limitations.

*PaLM* is introduced as a large-scale multitask learning solution to improve energy efficiency, its Pathways framework enabled a single model to process multiple tasks simultaneously instead of being restrained by a narrow domain. The model incorporated sparsity and dense training techniques to focus on scaling and balance between performance and resources consumption.

It is trained on a massive, multilingual corpus containing diverse sources from books, Wikipedia, online articles, and code repositories to handle complex linguistic nuances across languages and specialized domains including programming.

#### 10.3.2.1 System Architecture

*PaLM’s* architecture is built on the *Transformer model* but with *Pathways* approach extension. The main components include:

1.  1.

    *Sparse Activation Mechanism*: Unlike dense models where all neurons are activated for every input, *PaLM* uses sparsity through *Mixture of Experts (MoE)* layers. These layers selectively activate only a subset of neurons to scale billions of parameters without increasing computational costs.

2.  2.

    *Multitask Pathways Framework:* The Pathways architecture allowed to route data dynamically through network’s specific parts based on the task at hand so that the model is adaptive to perform diverse tasks such as text generation, summarization, and translation efficiently.

3.  3.

    *Multi-Head Attention and Positional Encoding:* Like other Transformer models, PaLM used *multi-head self-attention* to understand the relationships between tokens in a sequence. Positional encodings provided the model to track word order and context for accurate text generation.

4.  4.

    *Layer Normalization and Residual Connections:* These features maintain the model’s stability during training to facilitate convergence in large networks with many layers.

#### 10.3.2.2 Applications and Usage

*PaLM* training involves *supervised and self-supervised learning* on massive datasets to generalize across languages, domains, and tasks, its *Pathways* framework allowed the model to scale for high-stakes applications like medical diagnosis, complex coding problems, and advanced conversational agents.

*PaLM* has progressed scalable, multitask AI and aligned with *Google DeepMind’s* vision to create efficient, versatile models for broad ranges of real-world solutions. However, challenges related to bias, interpretability, and ethical deployment remain ongoing research.

### 10.3.3 Large Language Model Meta AI (LLaMA) by Meta (Current Version: LLaMA 2)

The *Large Language Model Meta AI (LLaMA)* (LLaMa [2024](#533412_2_En_10_Chapter.xhtml_CR34)) developed by Meta (Meta [2024](#533412_2_En_10_Chapter.xhtml_CR39)) is an advanced LLM to provide efficient and scalable natural language processing capabilities.

*LLaMA* has flexible parameter sizes ranging from 7B to 65B for task requirements and resources. One of its motivations is to develop a model that can match or exceed performance like *GPT-3’s* with lower computational overheads cost. Meta encourages open research and analysis in NLP and AI ethics by making the models accessible for non-commercial use.

#### 10.3.3.1 System Architecture

*LLaMA’s* architecture is based on the *Transformer model* by Vaswani et al. ([2017](#533412_2_En_10_Chapter.xhtml_CR49)) but incorporated several optimizations for training efficiency. *LLaMA* models focus on architectural efficiency showing that larger datasets and well-tuned training strategies can be achieved with fewer parameters. The main components include:

1.  1.

    *Tokenization and Positional Encoding*: It uses *Byte pair encoding (BPE)* to split input text into tokens, improve the handling of diverse languages, and Positional Encoding to recognize word order within input sequences.

2.  2.

    *Multi-Head Self-Attention Mechanism:* This core Transformer component captures the relationships across words and phrases within a context window essential for coherent and contextually appropriate text generation.

3.  3.

    *Layer Normalization and Residual Connections:* These architectural features stabilize training to ensure the model’s deep layers maintain effective in large networks.

4.  4.

    *Training on Diverse Datasets:* The model is pretrained on a diverse corpus including books, research articles, and open-source web content for generalization across multiple languages and domains.

#### 10.3.3.2 Applications and Usage

*Meta* designed *LLaMA* model for *efficiency and accessibility* by leveraging data quality with better pretraining strategies than model size increment excessively, making it viable to operate on modest hardware, and foster research in fine-tuning, transfer learning, and multilingual NLP.

*LLaMA* represented an upsurge in *scalable, efficient, and open-access AI*. However, like LLMs, it also has bias, misuse of information, and responsible deployment challenges in real-world applications.

### 10.3.4 Claude by Anthropic (Current Version: Claude 2)

*Claude* (Claude [2024](#533412_2_En_10_Chapter.xhtml_CR14)), developed by *Anthropic* (Anthropic [2024](#533412_2_En_10_Chapter.xhtml_CR1)) is an LLM designed for *safety, alignment, and usability.* The model is named after Prof. Claude Shannon (1916–2001), a pioneer in information theory. *Claude* represents *Anthropic’s* commitment to prioritize *ethical considerations* in its AI systems design.

*Claude* is built to perform a variety of NLP tasks including conversational AI, text summarization, translation, question answering, and content generation. What distinguished *Claude* from other models is its emphasis on *alignment with human intent* through reinforcement learning from human feedback (RLHF). *Anthropic* leverages *Constitutional AI* is an innovative approach where the model can learn and adhere to safety and fairness principles without constant human supervision to minimize harmful behaviors and improve performance.

#### 10.3.4.1 System Architecture

*Claude* is based on a *Transformer architecture* like other LLMs but incorporates unique enhancements to reflect Anthropic’s focuses. The main components include:

1.  1.

    *Transformer Layers with Self-Attention:* Claude uses *multi-head self-attention mechanisms* to process text sequences on modeling complex relationships within the language and generate coherent responses.

2.  2.

    *Constitutional AI Framework:* This approach embeds ethical constraints into the model’s learning process. *Claude* is trained using a set of guiding principles (a “*constitution*”) to evaluate and correct responses without extensive post-deployment modification.

3.  3.

    *RLHF: Claude* undergoes fine-tuning through human feedback are in alignment with user intent to avoid toxic or biased content generation, making it reliable for tasks where safety is critical, i.e., customer service or education.

4.  4.

    *Layer Normalization and Residual Connections:* These are standard components in *Transformer models* to maintain stability during training for smoother gradients and performance consistency across deeper networks.

#### 10.3.4.2 Applications and Usage

*Claude* is trained on large-scale, multi-domain datasets like other LLMs, but emphasis on filtering harmful or biased content, its architecture is optimized for safety and adaptability, making it suitable for applications in business, education, and public discourse. Claude exemplifies a forward-thinking approach to responsible LLM design and prioritizes ethical principles in high-quality generative AI systems development.

### 10.3.5 ERNIE 3.0 Titan by Baidu

*ERNIE 3.0 Titan* (Ernie [2024](#533412_2_En_10_Chapter.xhtml_CR20)) developed by *Baidu* (Baidu [2024](#533412_2_En_10_Chapter.xhtml_CR3)) is a flagship LLM in *natural language understanding, generation, and machine translation*. It is one of the largest models in China boasting *260 billion parameters* competitive with other global LLMs such as *GPT-4*. It attempts to progress pretraining techniques and *knowledge graphs* integration.

*ERNIE 3.0 Titan* is designed to outperform traditional language models by combining auto-regressive and auto-encoding architectures to capture the structure and meaning of language. It uses *multilingual capabilities* in English and Chinese benchmarks to provide applications in education, finance, and customer service industries.

#### 10.3.5.1 System Architecture

*ERNIE 3.0 Titan’s* architecture is based on the *Transformer framework* with several innovations to improve performance and efficiency. The main components include:

1.  1.

    *Hybrid Model Design*: Unlike many LLMs that follow either an auto-regressive (like GPT) or auto-encoding (like BERT) architecture, ERNIE 3.0 Titan combines both approaches. This enables it to handle a broader range of tasks, including generation and understanding tasks.

2.  2.

    *Knowledge-Enhanced Pretraining*: One of its defining features is the integration of knowledge graphs, which provide structural information to enhance semantic understanding. This is particularly useful for tasks like machine translation and question answering.

3.  3.

    *Layer Normalization and Residual Connections*: Like other Transformer-based models, ERNIE 3.0 Titan uses layer normalization and residual connections to stabilize training and facilitate gradient propagation across multiple layers.

4.  4.

    *Parallel Training*: The model adopts progressive distributed training techniques across multiple GPUs, allowing it to scale effectively without sacrificing speed or accuracy.

#### 10.3.5.2 Applications and Usage

*ERNIE 3.0 Titan* is optimized for tasks such as text summarization, machine translation, *knowledge-based question answering, and chatbots*. It has *multilingual environments* to provide solutions in a variety of services including search engines, virtual assistants, and enterprise AI platforms. It is a dynamic tool for business and research applications beyond traditional NLP tasks in domains that require sophisticated reasoning and multilingual understanding.

## 10.4 Applications of LLMs in GenAI

*GenAI* has significant advancements due to LLMs development and deployment. This section will explore its key LLMs applications to creative writing, content generation, language translation, conversational AI, chatbots, and text summarization.

### 10.4.1 Creative Writing and Content Generation

*Creative writing* and content generation are some of the prominent LLMs applications in GenAI, i.e., GPT-3 and its successors have demonstrated remarkable proficiency in producing high-quality creative text ranging from poetry, short stories to full-length novels. These models have been trained on vast corpora to understand diverse genres and styles for creative output (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)). Figure [10.4](#533412_2_En_10_Chapter.xhtml_Fig4) shows a mind map automatically generated by *ChatGPT-4o* on how LLMs are used on content generation.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig4_HTML.png)

A hand-drawn diagram illustrating the process of assisted content creation. At the center is a large circle labeled "Assisted Content Creation," with arrows connecting to various surrounding nodes. Key nodes include "User Processing," "Content Processing," "Large Language Models," "Content Generation," and "User Feedback." Each node branches out to smaller sub-nodes, depicting a flow of information and processes. The diagram includes text and symbols representing different stages and components of content creation, such as "Final Output" and "Optimization." The overall theme emphasizes the interconnectedness of user input, language models, and content generation.

Fig. 10.4

Mind map of how LLMs used for content generation

LLMs facilitate the content creation process by providing writers with prompts, completing sentences, or drafting the entire text sections. Authors and content creators can use these models to overcome writer’s block, brainstorm new ideas, or generate large content volumes rapidly. For instance, OpenAI’s GPT-3 has been used to co-author blog posts and even screenplays. This text generation capability adheres to various tones and themes for LLMs facilitation in diverse creative industries (Ghazvinian et al. [2021](#533412_2_En_10_Chapter.xhtml_CR22)).

It also expands avenues for interactive storytelling, where users can collaborate with AI to co-create stories in real time, making the creative process a dynamic engagement by responding to user input and progressing the narrative. However, challenges persist to maintain narrative coherence over extended text, and the generated content is aligned with ethical standards (Bender et al. [2021](#533412_2_En_10_Chapter.xhtml_CR4)).

LLMs are used for automated content creation areas such as digital marketing where personalized product descriptions and advertisements are generated based on customers’ preferences. These applications streamline content production, reduce costs, and improve efficiency in content-rich industries (Khan et al. [2021](#533412_2_En_10_Chapter.xhtml_CR29)).

### 10.4.2 Language Translation

*Language translation* has been revolutionized by LLMs to translate text between numerous languages with high accuracy and fluency. Traditional machine translation models relied on rule-based systems or statistical models often resulted in rigid and unnatural translations. LLMs, on the other hand, leverage their vast training data and attention mechanisms to produce translations that are contextually appropriate and grammatically sound (Vaswani et al. [2017](#533412_2_En_10_Chapter.xhtml_CR49)).

Transformer-based models, i.e., *Google’s BERT* and *OpenAI’s GPT* are breakthroughs in this domain using attention mechanisms to focus on relevant parts of the input text when generating translations to capture the nuances of language including idiomatic expressions, cultural references, and subtle shifts in tone often missed by earlier systems (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)).

LLMs allow multilingual models to perform translation tasks across a wide range of languages without the separation of each language pair. This has significant implications for global communication and information access. For example, Google Translate is benefited by these models to provide users with higher translations accuracy across diverse languages. Additionally, LLMs facilitate real-time translation like video conferencing and cross-border customer service to remove language barriers in global business and collaboration (Khan et al. [2021](#533412_2_En_10_Chapter.xhtml_CR29)).

However, challenges persist to languages translation with limited available training data. Efforts are being made to train LLMs on multilingual datasets to include underrepresented languages, but progress is still required for equitable access to high-quality machine translation across all linguistic communities (Vaswani et al. [2017](#533412_2_En_10_Chapter.xhtml_CR49)).

Figure [10.5](#533412_2_En_10_Chapter.xhtml_Fig5) shows the performance comparison of LLM-based models in translating different languages to earlier models, i.e., statistical and neural network models.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig5_HTML.png)

Bar chart titled "Accuracy Comparison of Translation Models" showing accuracy percentages for five language pairs: English-Spanish, English-French, English-German, English-Chinese, and English-Arabic. Each pair has three bars representing different models: Statistical (blue), Neural (green), and LLM-based (orange). LLM-based models consistently show the highest accuracy across all pairs, followed by Neural models, with Statistical models having the lowest accuracy.

Fig. 10.5

Performance comparison of LLM-based models in translating different languages to earlier models such as statistical and neural network models

### 10.4.3 Conversational AI and Chatbots

*Conversational AI* powered by LLMs has transformed to natural, coherent, and contextually aware interactions between humans and machines in recent years. LLMs such as GPT-3, Google’s LaMDA, and Facebook’s BlenderBot have set new standards for chatbot capabilities for deeper understanding and more fluid conversations (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)).

LLM-powered chatbots in customer service have become indispensable tools to handle a wide range of queries, troubleshoot issues, and provide information in real time. These chatbots use LLMs to understand the intent behind user messages for more personalized and accurate responses compared to rule-based chatbots. They also allow systems to engage in follow-up questions, handle ambiguous queries, and maintain context over long interactions (Summerville et al. [2018](#533412_2_En_10_Chapter.xhtml_CR47)).

The versatility of LLMs in conversational AI extends beyond customer service. These models are now used at Siri and Google Assistant, therapy bots, and even as companion’s applications. Conversational agent’s LLMs in therapy and well-being contexts offer emotional support by empathetic responses, mindfulness practices, or motivational dialogue (Bender et al. [2021](#533412_2_En_10_Chapter.xhtml_CR4)).

Despite these advancements, ethical concerns persist. The possibility that the models can generate bias or inappropriate responses is a significant issue as they learn from large datasets that may contain such content. To ensure transparency, fairness, and safety in conversational AI is a critical challenge for developers must address moving forward (Ghazvinian et al. [2021](#533412_2_En_10_Chapter.xhtml_CR22)).

Figure [10.6](#533412_2_En_10_Chapter.xhtml_Fig6) shows a mind map automatically generated by ChatGPT-4.0, illustrating a typical conversational AI model including input text, LLM processing, and response generation.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig6_HTML.png)

Diagram titled "Conversational Language Model" illustrating the components and flow of a language model system. Central to the image is a large "AI" symbol, surrounded by interconnected elements labeled "Large Language Models," "Neural Network," "Input," "Output," and "Hidden Layers." Various icons and symbols represent processes like speech, text input, and chat layers. The layout suggests a complex network of interactions, emphasizing the role of AI in processing and generating language.

Fig. 10.6

A typical conversational AI model, showing input text, LLM processing, and response generation

### 10.4.4 Text Summarization and Content Curation

*Text summarization* is another domain where LLMs have proven to be highly effective. LLMs enable users to quickly digest information by condensing lengthy documents, articles, or reports into concise summaries without sacrificing important content. The ability to generate both extractive (selecting key sentences from the text) and abstractive (creating new sentences that summarize the content) summaries makes LLMs particularly robust in this application (Liu and Lapata [2019](#533412_2_En_10_Chapter.xhtml_CR33)). Figure [10.7](#533412_2_En_10_Chapter.xhtml_Fig7) shows a mind map automatically generated by ChatGPT-4.0 on the visual representation of text summarization using LLMs.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig7_HTML.png)

Diagram illustrating the process of large language models (LLMs) transforming original text into summarized output. The flow begins with "Original Text" linked to an "AI" node, then to a brain-like structure labeled "Large Language Models." The process continues through a central hub, labeled "LLM," which connects to a document icon representing "Large Sentence Structures." The final output is shown as binary code under "Summarized Output." Various arrows and labels indicate the flow and processing stages.

Fig. 10.7

A visual representation of text summarization using LLMs

Text summarization tools powered by LLMs in the news and media industries facilitate editors and journalists by providing summaries of long articles, news briefs, or even scientific papers instantaneously. They enhance productivity by automating the initial steps on content curation and summarization for professionals to focus on in-depth analysis and reporting (Raghavan et al. [2020](#533412_2_En_10_Chapter.xhtml_CR44)).

Content curation is closely related to text summarization as LLMs are to filter and organize vast amounts of information. Platforms that aggregate news or research data use LLMs to automatically curate relevant articles, reports, or posts based on user’s preferences. This capability also exists in recommendation systems which suggests that content is based on past behavior or stated interests to improve user engagement and personalization (Zhang and Chai [2020](#533412_2_En_10_Chapter.xhtml_CR51)).

The challenge on text summarization is to ensure that the generated summaries can accurately reflect the original text’s meaning on complex or technical documents. While LLMs can handle general summarization tasks well, domain-specific content may require additional training or fine-tuning for accuracy (Khan et al. [2021](#533412_2_En_10_Chapter.xhtml_CR29)).

## 10.5 Ethical Considerations and Challenges

The advent of LLMs and GenAI has revolutionized various industries, but the rapid proliferation of these technologies also raised substantial ethical challenges. This section delves into the key ethical issues including bias detection and mitigation, privacy and data security, the spread of misinformation, and the establishment of ethical guidelines for responsible LLM deployment.

### 10.5.1 Detecting and Mitigating Bias

LLMs train on vast datasets from a multitude of sources across the Internet often including biased, discriminatory, or harmful content leading to LLMs can inadvertently generate outputs to reflect bias and ethical concerns.

#### 10.5.1.1 Origins of Bias in LLMs

The bias in LLMs can arise at multiple stages including data collection, algorithmic design, and human oversight. *Data collection* is often the original source. LLMs are trained on data scraped from the Internet including social media posts, news articles, and blogs, many of which may contain gender, racial, and cultural biases (Bender et al. [2021](#533412_2_En_10_Chapter.xhtml_CR4)). For instance, if a model is trained on a dataset that overrepresents a particular viewpoint, it may marginalize the perspectives of other viewpoints leading to biased outputs.

*Algorithmic bias* is another critical issue. Even if the training data is relatively balanced, the design of machine learning algorithms can skew results. For instance, the use of certain optimization techniques can reinforce existing biases in the data to prioritize popular or majority viewpoints (Buolamwini and Gebru [2018](#533412_2_En_10_Chapter.xhtml_CR9)). *Human oversight* during fine-tuning and LLMs development may intensify the potentiality of unintentional bias especially if the team lacks diversity.

#### 10.5.1.2 Mitigation Strategies

*Mitigating bias* in LLMs is a multi-faceted endeavor. It begins with conscientious curation of training data. Companies such as *OpenAI* and *Google* have incorporated more diverse datasets to balance different viewpoints with filters to exclude explicitly harmful or biased content (Solaiman et al. [2019](#533412_2_En_10_Chapter.xhtml_CR46)).

Another approach involves algorithmic fairness techniques such as adversarial training, where a secondary model is used to detect and correct biased outputs from the primary model (Zhao et al. [2019](#533412_2_En_10_Chapter.xhtml_CR102)). Post-processing techniques include debiasing can also modify or flag biased outputs after generation.

Human-in-the-loop systems are increasingly used to mitigate bias where human experts review and adjust outputs for fairness, accuracy, and inclusiveness. Despite these efforts, mitigating bias persists particularly given the subjective nature of fairness across different cultures and societies.

### 10.5.2 Privacy and Data Security

LLMs raise significant privacy and data security concerns about how they collect, store, and use data. Since these models are trained on vast data amounts including personal information from public and sometimes private sources, questions about consent, ownership, and security naturally arise.

#### 10.5.2.1 Data Collection and Consent

LLMs have fundamental issues in the ways they collect data. *GPT-4* and *BERT* models are trained on publicly available data from the internet, but much of this information are not explicitly provided for training AI models (Hoffmann et al. [2022](#533412_2_En_10_Chapter.xhtml_CR27)). Users whose data information is included in these datasets often have no knowledge of them being used without consent.

The regulatory frameworks such as the *General Data Protection Regulation (GDPR)* in Europe mandate that individuals have control over their personal data and how they are used. LLMs’ deployment, particularly when training datasets with personal information must navigate to these regulations accordingly. However, data anonymity to comply with privacy laws is often insufficient as LLMs can sometimes “*memorize*” specific pieces of information and unintentionally reproduce sensitive data during inference (Carlini et al. [2021](#533412_2_En_10_Chapter.xhtml_CR10)).

#### 10.5.2.2 Data Security Risks

LLMs pose *security risks* especially when integrated into platforms that have access to sensitive data such as customer service bots or healthcare applications. These models can be targets by adversarial attacks designed to manipulate outputs or extract confidential information (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)).

*Model inversion attacks* are an example where an attacker uses the model’s output to reverse-engineer sensitive data for training. Data protection measures for systems that use LLMs include encryption and regular audits are critical. Organizations that deploy LLMs must also use privacy-preserving techniques like differential privacy which adds noise to the data to prevent individual data points distinguishable (Dwork [2008](#533412_2_En_10_Chapter.xhtml_CR17)).

### 10.5.3 The Spread of Misinformation

The spread of misinformation is one of the most pressing ethical challenges associated with LLMs. Since these models generate text based on patterns learnt from data, they can produce convincing yet factually incorrect or misleading information. This poses significant risks, particularly when LLMs are used in high-stakes domains such as journalism, politics, and healthcare.

#### 10.5.3.1 Challenges of Verifying Information

Unlike humans, LLMs lack an inherent understanding of truth or facts. For example, GPT-3 has been shown to generate plausible-sounding medical advice that could be harmful if followed without proper verification (Marcus and Davis [2020](#533412_2_En_10_Chapter.xhtml_CR38)). Additionally, LLMs can generate content at scale, which may inadvertently contribute to the proliferation of fake news, conspiracy theories, and propaganda (Zellers et al. [2019](#533412_2_En_10_Chapter.xhtml_CR491)).

Verifying information generated by LLMs is particularly challenging because they do not provide sources for their outputs. This “*black-box*” nature makes it difficult for users to assess whether the information is trustworthy, thereby increasing the risk of misinformation.

#### 10.5.3.2 Combating Misinformation

Addressing misinformation generated by LLMs requires both technological and regulatory solutions. Researchers are developing models that can cite sources and distinguish between factual and opinion-based content. For instance, Google’s T5 model is designed to improve factuality in text generation (Raffel et al. [2020](#533412_2_En_10_Chapter.xhtml_CR103)). Fact-checking systems integrated with LLMs can also flag or correct misleading outputs in real time.

Additionally, governments and organizations are exploring policies to hold AI developers accountable for the spread of misinformation. These measures include imposing fines on platforms that allow unchecked AI-generated misinformation to disseminate and developing transparency standards for AI-generated content. Transparency initiatives would require LLM-generated content to be clearly labeled, allowing users to scrutinize the information more effectively.

### 10.5.4 Ethical Guidelines for LLM Deployment

*Ethical guidelines* for deployment are critical as LLMs become increasingly integrated into the society. They should address the abovementioned ethical challenges to ensure that LLMs are developed for benefits and minimize harm.

#### 10.5.4.1 Principles of Responsible AI

There are several organizations including the European Union and major tech companies such as Google and Microsoft have published ethical principles for AI. These principles typically include guidelines for *fairness, transparency, accountability*, and *human oversight* (Floridi and Cowls [2019](#533412_2_En_10_Chapter.xhtml_CR21)). A central principle is to ensure that LLMs are designed to respect human rights including *privacy, freedom from discrimination, and access to reliable information*.

#### 10.5.4.2 Human Oversight and Accountability

*Human oversight* is critical in LLM deployment particularly in sensitive domains such as healthcare, law, and education. Human experts are involved to review, control LLMs outputs to mitigate bias, misinformation, and privacy violations risks (Whittlestone et al. [2019](#533412_2_En_10_Chapter.xhtml_CR490)). The *human-in-the-loop (HITL)* systems principle ensures that LLMs serve as tools for human decision-making rather than autonomous systems that operate without oversight.

*Accountability* is another key aspect of ethical LLM deployment. Developers and organizations that deploy LLMs should be held accountable for usage consequences. This includes establishing clear reporting and addressing harms measures caused by LLMs and providing users with recourse when AI-generated content leads to negative outcomes (Jobin et al. [2019](#533412_2_En_10_Chapter.xhtml_CR28)).

#### 10.5.4.3 Transparency and Explainability

*Transparency in AI* refers to making LLMs’ processes, data, and decision-making mechanisms clear and understandable to users. This is particularly important where outputs affect human rights such as legal judgments or medical advice. However, one of the trials is that they are often opaque, meaning users cannot easily trace how a particular output is generated (Lipton [2018](#533412_2_En_10_Chapter.xhtml_CR32)).

LLMs’ explainability is an emerging research focus on making AI systems interpretable. Techniques such as attention mechanisms highlight which parts of the input data are influential in generating a particular output is promising to improve transparency. However, it remains a conundrum due to their complex architecture.

Hence, detect and mitigate bias, safeguard privacy and data security, withstand misinformation, and establish ethical guidelines for deployment are necessary plus ongoing research, regulation, and public discourse will be critical to navigate these challenges effectively.

## 10.6 Future Outlook and Research

LLMs and GenAI have been instrumental in driving a wide range of applications in recent years. As AI continues to evolve, it brings with immense possibilities and significant challenges. This section explores the current trends in LLMs and GenAI, the creative potential of AI, the ethical considerations of LLMs along with key research and development.

### 10.6.1 Current Trends in LLMs and GenAI

LLMs and GenAI advancements have led to transformative applications across various industries. However, it is equally important to examine the underlying trends driving this progress.

#### 10.6.1.1 Multimodal Models

*Multimodal models* are designed to integrate text, images, audio, video, and progress beyond just textual data. Projects such as OpenAI’s GPT-4 and Google’s Pathways exemplify how LLMs are evolving to handle a broader range of inputs and outputs (Ramesh et al. [2021](#533412_2_En_10_Chapter.xhtml_CR45)). These capabilities allow LLMs to tackle complex real-world problems such as generating images from text prompts or interpreting visual and audio cues with written language.

#### 10.6.1.2 Increasing Model Sizes and Capabilities

LLMs have advanced significantly from GPT-2 with 1.5 billion parameters to GPT-4 with hundreds of billions of parameters. However, this rapid growth raises sustainability concerns due to the high energy consumption and environmental impact of training these models (Patterson et al. [2021](#533412_2_En_10_Chapter.xhtml_CR42)). The current research is focused on improving efficiency in terms of computation and energy usage.

#### 10.6.1.3 Specialized LLMs for Domain-Specific Applications

*Specialized LLMs* are domain-specific models that can be fine-tuned for industries such as medicine, law, or finance. For example, *BioGPT* is designed to process biomedical data (Luo et al. [2022](#533412_2_En_10_Chapter.xhtml_CR36)), demonstrating how LLMs can be tailored to solve specialized tasks in expert fields more efficiently.

#### 10.6.1.4 Few-Shot and Zero-Shot Learning

*Few-shot* and *zero-shot learning* refer to LLMs’ capabilities to perform tasks with minimal or no task-specific data. These have advanced significantly in recent models with profound implications for AI’s flexibility and adaptability (Brown et al. [2020](#533412_2_En_10_Chapter.xhtml_CR8)). These models no longer require massive datasets for every new task; instead, they generalize learning across various tasks and reduce the cost and time to deploy AI in new applications. Figure [10.8](#533412_2_En_10_Chapter.xhtml_Fig8) illustrates the relationship between LLM model sizes (e.g., parameter count) and performance across various tasks.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig8_HTML.png)

The line graph titled "Relationship Between LLM Model Size and Performance on Various Tasks" shows performance scores for GPT-2, GPT-3, and GPT-4 models across four tasks: text completion, text summarization, language translation, and conversational AI. Performance improves with model size. Text completion and summarization have similar trends, while language translation and conversational AI show distinct patterns. Performance scores range from 55% to 95%.

Fig. 10.8

A graph showing the relationship between LLM model size (e.g., parameter count) and their performance on various tasks

### 10.6.2 The Future of Creativity in AI

Generative AI has exceeded traditional creativity notions to produce content ranging from visual art, poetry, and music, to even full-length novels. AI’s creativity will likely expand in the future, but it raises opportunities and existential questions about the nature of human creativity.

#### 10.6.2.1 Collaborative Creativity

*Collaborative creativity* has become one of the most promising AI’s creative arena. *OpenAI’s DALL·E, DeepMind’s AlphaFold*, and *AI music generators* have already demonstrated that AI can serve as a creative partner rather than merely a tool (Ramesh et al. [2021](#533412_2_En_10_Chapter.xhtml_CR45)). It is plausible that writers, artists, and musicians will regularly co-create with AI to augment their work beyond simple automation in the future. This could democratize access to creative expression for individuals to produce high-quality creative work without traditional artistic training.

#### 10.6.2.2 The Blurring Line Between Human and Machine Creativity

Since AI is increasingly proficient in generating human-like content, the distinction between human-created and AI-generated works may become blurred. AI-generated content has entered the mainstream of digital art and design. The rise of *NFTs (Non-Fungible Tokens)* has AI-generated artwork sold for millions of dollars, further complicates the discussion about what constitutes authentic creativity (Bommasani et al. [2021](#533412_2_En_10_Chapter.xhtml_CR7)).

#### 10.6.2.3 Challenges of Authorship and Ownership

Authorship and intellectual property are a critical issue with AI-driven creativity. If a machine generates a piece of art or music, who owns it? The current legal frameworks are not well equipped to handle these complexities leading to new conundrums for copyright laws. Future discussions around creativity in AI will need to establish clear guidelines on how to attribute authorship and handle intellectual property when humans and machines work together (Floridi and Cowls [2019](#533412_2_En_10_Chapter.xhtml_CR21)).

### 10.6.3 The Role of LLMs in AI Ethics

LLMs thrive in AI are inclined to be the spotlight for AI ethics discussions on b*ias, misinformation, privacy,* and *accountability*.

#### 10.6.3.1 Addressing Bias in LLMs

LLMs train on large datasets derived from internet sources often have incorporated racial, gender, ideological biases, and among others in their training data. The current research and development are actively working to mitigate these biases by filtering data, training ethical AI, and implementing *bias detection tools* (Metzinger [2022](#533412_2_En_10_Chapter.xhtml_CR40)). However, eliminating bias entirely seems to be elusive. Future research will need to focus on creating more transparent and explainable models for continuous monitoring and corrections.

#### 10.6.3.2 AI in Decision-Making

LLMs are increasingly involved in decision-making process, whether through chatbots in customer service or algorithms to assess loan applications or job candidates. These raise ethical questions about accountability. Who is responsible if an LLM makes a biased or erroneous decision? There is also an over-reliance risk on these systems potentially leading to decisions that may not align with human values. Establishing ethical guidelines and regulatory frameworks that govern LLMs deployment in decision-making roles will be a critical step for the future (Floridi and Cowls [2019](#533412_2_En_10_Chapter.xhtml_CR21)).

#### 10.6.3.3 Combating Misinformation

LLMs’ capabilities to generate convincing and coherent text can have malicious effects of spreading misinformation and creating fake news. There are concerns about how generative models can be misused to create deepfakes or misleading articles indistinguishable from legitimate content. Withstanding misinformation is an acute ethical issue that will require model transparency advancements and stronger detection systems to flag misleading content (Thoppilan et al. [2021](#533412_2_En_10_Chapter.xhtml_CR48)).

#### 10.6.3.4 Privacy

LLMs operate on vast amounts of sensitive personal data present significant ethical concerns. Future LLMs will need to adopt more stringent data privacy measures, potentially incorporating decentralized training methods that do not depend on large and centralized datasets vulnerable to data breaches (Metzinger [2022](#533412_2_En_10_Chapter.xhtml_CR40)).

### 10.6.4 The Path Forward: Research and Development

Explore model interpretability, efficiency, ethical frameworks, and new applications are some of the key research and development to shape the future of LLMs and GenAI.

#### 10.6.4.1 Model Interpretability and Explainability

*Dynamic LLMs* can generate complex outputs for interpretability and explainability improvements. The current research on LLMs is more transparent for users to interpret the formation of a particular output (Gunning and Aha [2019](#533412_2_En_10_Chapter.xhtml_CR24)) in addition to developing models that can offer insights into decision-making processes without performance concession.

#### 10.6.4.2 Energy Efficiency

*Training LLMs* are highly resource-intensive and energy-efficient initiatives. A competent models’ development and sustainable AI practices implementation are prime focuses for future research. These include greater efficiency algorithms optimization, lesser specialized models, and computational power to sustain high performance (Patterson et al. [2021](#533412_2_En_10_Chapter.xhtml_CR42)).

Figures [10.9](#533412_2_En_10_Chapter.xhtml_Fig9) and [10.10](#533412_2_En_10_Chapter.xhtml_Fig10) show the energy consumption and carbon footprint of GPT-3 and GPT-4 with environmental impact reduction strategies. They indicated that GPT-4 consumed energy at 4560 *megawatt-hours (MWh)*, nearly four times more than GPT-3’s at 1287 MWh resulting in 2100 tons carbon footprint compared to GPT-3’s 552 tons. This intensified the environmental costs of dynamic models’ development.![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig9_HTML.png)

Bar chart titled "Energy Consumption and Carbon Footprint of GPT-3 and GPT-4." It compares energy consumption and carbon footprint for two models. GPT-3 shows lower energy consumption and carbon footprint than GPT-4\. Energy consumption is depicted in blue bars, and carbon footprint in orange bars. GPT-4 has significantly higher values in both categories.

Fig. 10.9

Energy consumption and carbon footprint of GPT3 vs. GPT4

![](images/533412_2_En_10_Chapter/533412_2_En_10_Fig10_HTML.png)

Bar chart titled "Strategies for Reducing Energy Consumption and Carbon Footprint" showing four strategies with their percentage reductions. "Use of Renewable Energy" achieves the highest reduction at 40%, followed by "Efficient Algorithms" at 30%, "Model Compression" at 25%, and "Data Pruning" at 20%. The x-axis represents percentage reduction.

Fig. 10.10

Strategies for reducing energy consumption and carbon footprint

To mitigate this impact, several strategies offer substantial reductions. The most effective solution is to use renewable energy which can cut emissions by 40%. This approach directly undertakes carbon footprint consumption during training. Other techniques include optimizing *model efficiency* by *efficient algorithms* (30% reduction), *data pruning* (20% reduction), and *model compression* (25% reduction). They streamline processes and reduce the computational workload without performance concession.

Dynamic models such as *GPT-4* deliver remarkable advancements, but carbon footprint must be addressed. Hence, renewable energy, algorithmic efficiency, and model optimization are the combined strategies for continual innovation and sustainability.

#### 10.6.4.3 Exploring New Applications

The swift versatility of LLMs means that new applications constantly emerged. Healthcare, education, and entertainment are among industries that can benefit considerably. For example, in healthcare it can be used for accurate diagnostics and personalized medicine. In education, they can offer tailor-made learning experiences, and in entertainment, they can produce *AI-generated movies*, *video games*, and *virtual worlds*. The potential is vast, and research is an integral part to open new opportunities (Bommasani et al. [2021](#533412_2_En_10_Chapter.xhtml_CR7)).

Exercises

1.  10.1.

    What are LLMs? How do they differ from traditional NLP models?

2.  10.2.

    Explain the significance of the Transformer architecture in LLMs development. How did it improve on RNNs and LSTM networks?

3.  10.3.

    Describe the key components of GANs. How can they contribute to Generative AI success in producing realistic content?

4.  10.4.

    What are the main applications of LLMs in creative writing and content generation? How can LLMs assist to overcome writer’s block and enhance creativity?

5.  10.5.

    How can LLMs handle language translation tasks? Discuss how attention mechanisms contribute to translation accuracy and fluency.

6.  10.6.

    Explain LLMs’ role in conversational AI and chatbots. What advantages do they provide compared to traditional rule-based systems?

7.  10.7.

    What are the primary ethical concerns associated with the deployment of LLMs in real-world applications? Discuss bias, privacy, and misinformation challenges.

8.  10.8.

    How can bias arise in LLMs during data collection and training? What strategies can be used to detect and mitigate bias in these models?

9.  10.9.

    Discuss LLMs’ impact of spreading misinformation. What measures can be taken to ensure the AI-generated content accuracy and trustworthiness?

10.  10.10.

    What are “few-shot” and “zero-shot” learning? How can they make LLMs adaptable to new tasks with minimal training data?

11.  10.11.

    Describe the importance of text summarization in LLMs. How can these models balance extractive and abstractive summarization techniques?

12.  10.12.

    What are the privacy and data security risks posed by LLMs, especially when they access sensitive data? How can organizations mitigate these risks?

13.  10.13.

    Explain the concept of multimodal models LLMs and Generative AI. How can they integrate text, images, and other forms of media to generate content?

14.  10.14.

    How can LLMs role in human-machine interaction contribute to intuitive AI systems development? What challenges remain in this domain?

15.  10.15.

    What are the potential future research directions for LLMs and Generative AI? Discuss trends such as increasing model size, energy efficiency, and ethical AI frameworks.

# Part IINatural Language Processing Workshops with Python Implementation in 14 Hours

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_11](https://doi.org/10.1007/978-981-96-3208-4_11)

# 11. Workshop#1: Basics of Natural Language Toolkit (Hour 1–2)

Raymond Lee^([1](#533412_2_En_11_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 11.1 Introduction

Part II of this book will provide seven Python programming workshops on how each NLP core component operates and integrates with Python-based NLP tools including NLTK, spaCy, BERT and Transformer Technology to construct a Q&A chatbot.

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

**Note:** To ensure all NLP-based Python tools compatibility for all workshops can run smoothly, please check the list of requirements shown in Table [11.1](#533412_2_En_11_Chapter.xhtml_Tab1).Table 11.1

Requirement list for all NLP workshops

| #python 3.11.9 (Release Date: 2.4.2024) with all latest version test in Sep 2024.#Workshop 1tensorflow==2.17.0nltk==3.9.1#Workshop 2# spacy model (sm) offline package already existed in zipspacy==3.4.4#Workshop 3matplotlib==3.9.2wordcloud==1.9.3svgling==0.5.0svgwrite==1.4.3scikit-learn==1.5.1#Workshop 4# spacy model (md) offline package can be found as zip file in the file folder#Workshop 5pandas==2.2.2#Workshop 6#spacy model (trf) offline package can be found as zip file in the file foldertransformers==4.44.2tf-keras==2.17.0torch==2.4.1torchvision==0.19.1spacy-transformers==1.3.5#Workshop 7keras=3.3.3transformers==4.44.2tensorflow==2.17.0tensorflow_datasets==4.9.6pydot==3.0.1graphviz==0.20.3pydot-ng==2.0.0 |

In this workshop, all demonstrations use Python 3.11.9 as the running environment. It is highly recommended to create an independent virtual environment for these workshops in the book. The command for setting up a virtual environment with any version of pre-installed Anaconda is:

conda create -n your_virtual_environment_name python=3.11Please ensure the following Python packages are installed before starting the workshop:

*   python (demo version 3.11.9)

*   tensorflow (demo version 2.17.0)

*   nltk (demo version 3.9.1)

If these packages are not installed on PC/laptop, use *pip install xxx* command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_11_Chapter.xhtml_CR10)).

## 11.2 What Is Natural Language Toolkit (NLTK)?

NLTK (Natural Language Toolkit [2024](#533412_2_En_11_Chapter.xhtml_CR11)) is one of the earliest Python-based NLP development tools invented by Prof. Steven Bird and Dr. Edward Loper in the Department of Computer and Information Science of the University of Pennsylvania with their classical book Natural Language Processing with Python published by O’Reilly Media Inc. in 2009 (Bird et al. [2009](#533412_2_En_11_Chapter.xhtml_CR4)). There are over 30 universities in the US and 25 countries using NLTK for NLP-related courses until present. This book is considered as bible for anyone who wishes to learn and implement NLP applications using Python.

NLTK offers user-oriented interfaces with over 50 corpora and lexical resources such as WordNet ([2024](#533412_2_En_11_Chapter.xhtml_CR14)), a large lexical database of English. Nouns, verbs, adjectives, and adverbs are grouped into sets of cognitive synonyms (synsets); each expresses a distinct concept which is an important lexical database in NLP developed by Princeton University since 1980.

Other lexical databases and corpora are Penn Treebank Corpus, Open Multilingual Wordnet, Problem Report Corpus, and Lin’s Dependency Thesaurus.

NLTK contains statistical-based text processing libraries of five fundamental NLP enabling technologies and basic semantic reasoning tools including (Albrecht et al. [2020](#533412_2_En_11_Chapter.xhtml_CR1); Antic [2021](#533412_2_En_11_Chapter.xhtml_CR2); Arumugam and Shanmugamani [2018](#533412_2_En_11_Chapter.xhtml_CR3); Hardeniya et al. [2016](#533412_2_En_11_Chapter.xhtml_CR7); Kedia and Rasu [2020](#533412_2_En_11_Chapter.xhtml_CR9); Perkins [2014](#533412_2_En_11_Chapter.xhtml_CR12)):

*   Word tokenization.

*   Stemming.

*   POS tagging.

*   Text classification.

*   Semantic analysis.

## 11.3 A Simple Text Tokenization Example Using NLTK

Let’s look at NLTK text tokenization using Jupyter Notebook (Jupyter [2024](#533412_2_En_11_Chapter.xhtml_CR8); Wintjen and Vlahutin [2020](#533412_2_En_11_Chapter.xhtml_CR13)) as below:

| [1] | *# Import* *NLTK* *package***import** nltk |

| [2] | *# Create a sample utterance 1 (utt1)*utt1 = "At every weekend, early in the morning. I drive my car to the car center for car washing. Like clock-work." |

| [3] | *# Display utt1*utt1 |
|   | 'At every weekend, early in the morning. I drive my car to the car center for car washing. Like clock-work.' |

| [4] | *# Create utterance tokens (utokens)*utokens = nltk.word_tokenize(utt1) |

| [5] | *# Display utokens*utokens |
|   | ['At', 'every', 'weekend', ',', 'early', 'in', 'the', 'morning', '.', 'I', 'drive', 'my', 'car', 'to', 'the', 'car', 'center', 'for', 'car', 'washing', '.', 'Like', 'clock-work', '.'] |

## 11.4 How to Install NLTK?

*   **Step 1 Install Python 3.11.9**

*   **Step 2 Install** **NLTK**

    *   2.1 Start CMD or other command line tool

    *   2.2 Type *pip install nltk*

    Figure [11.1](#533412_2_En_11_Chapter.xhtml_Fig1) shows a screenshot of NLTK installation process.

*   **Step 3 Install** **NLTK** **Data**

    Once NLTK is installed into Python, download NLTK data.

    *   3.1 Run Python

    *   3.2 Type the following to activate an NLTK downloader

        *   *import nltk*

        *   *nltk.download()*

![](images/533412_2_En_11_Chapter/533412_2_En_11_Fig1_HTML.png)

Command prompt window showing the installation process of the Python package "nltk" version 3.9.1 using pip. It displays downloading and installing various dependencies like "regex" and "joblib." Some packages are already satisfied. A warning indicates that the script "nltk.exe" is not on the PATH. Notices at the bottom suggest upgrading pip from version 24.0.0 to 24.2.

Fig. 11.1

Screenshot of NLTK installation process

Note: *nltk.downloader()* will invoke NLTK downloader automatically, a separate window-based downloading module for users to download four NLP databanks into their Python machines. They include (1) Collection libraries, (2) Corpora, (3) Modules, and (4) other NLP packages. Figures [11.2](#533412_2_En_11_Chapter.xhtml_Fig2), [11.3](#533412_2_En_11_Chapter.xhtml_Fig3) and [11.4](#533412_2_En_11_Chapter.xhtml_Fig4) show screenshots of the NTLK downloader for Collection, Corpora, and NTLK models installations.![](images/533412_2_En_11_Chapter/533412_2_En_11_Fig2_HTML.png)

The image shows the NLTK Downloader interface with a list of data packages. The interface has tabs labeled "Collections," "Corpora," "Models," and "All Packages." The table lists identifiers such as "all," "all-corpora," and "third-party," with corresponding names like "All packages" and "Third-party data packages." The "Size" column shows "n/a" for all entries, and the "Status" column indicates "partial" or "not installed." The bottom section displays the server index URL and download directory path.

Fig. 11.2

Screenshot of NTLK downloader of collection library

![](images/533412_2_En_11_Chapter/533412_2_En_11_Fig3_HTML.png)

The image shows the NLTK Downloader interface with a list of corpora available for download. The interface has columns labeled "Identifier," "Name," "Size," and "Status." Various corpora are listed, such as "Australian Broadcasting Corporation 2006" and "Brown Corpus," with their sizes and installation statuses indicated as "installed." The background is green, and there are menu options at the top for "File," "View," "Help," and buttons for "Collections," "Corpora," "Models," and "All Packages." At the bottom, there is a server index URL and a download directory path.

Fig. 11.3

Screenshot of NTLK downloader of Corpora library

![](images/533412_2_En_11_Chapter/533412_2_En_11_Fig4_HTML.png)

A screenshot of the NLTK Downloader interface displaying a list of language processing models. The interface includes columns for Identifier, Name, Size, and Status. Each row lists a model, such as "averaged_perceptron_tagger" with a size of 2.4 MB, marked as "installed." The background is green, indicating successful installation. The bottom section shows the server index URL and the download directory path.

Fig. 11.4

Screenshot of NTLK downloader of NLTK models

## 11.5 Why Using Python for NLP?

Python toolkit and packages overtook C, C++, Java especially in data science, AI, and NLP software development since 2000 (Albrecht et al. [2020](#533412_2_En_11_Chapter.xhtml_CR1); Kedia and Rasu [2020](#533412_2_En_11_Chapter.xhtml_CR9)). There are several reasons to drive the changes because:

1.  1.

    It is a generic language without a specific area unlike other languages such as Java and JavaScript specifically designed for web applications and website development.

2.  2.

    It is easier to learn and user-friendly compared with C and C++ especially for non-computer science students and scientists.

3.  3.

    Its lists and list-processing datatypes provide an ideal environment for NLP modeling and text analysis.

A Python program performs a tokenization task to process text as shown below:

| [6] | *# Define utterance 2 (utt2)*utt2 = "Hello world. How are you?" |

| [7] | *# Using split() method to split it into word tokens*utt2.split() |
|   | ['Hello', 'world.', 'How', 'are', 'you?'] |

| [8] | *# Check the no of word tokens*nwords = len(utt2.split())print ("'Hello world. How are you?' contains ",nwords," words.") |
|   | 'Hello world. How are you?' contains 5 words. |

Python codes perform word number counts from literature *Alice’s Adventures in Wonderland* by Lewis Carroll (1832–1898) as below:

| [9] | *# Define method to count the number of word tokens in text file (cwords)***def** cwords(literature): **try**:  with open(literature, encoding='utf-8') as f_lit:   c_lit = f_lit.read() **excep**t FileNotFoundError:  err = "Sorry, the literature " + literature + " does not exist."  print(err) **else**:  w_lit = c_lit.split()  nwords = len(w_lit)  print("The literature " + literature + " contains " + str(nwords) + " words.")literature = 'alice.txt'cwords(literature) |
|   | The literature alice.txt contains 29465 words |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | This workshop has extracted four famous literatures from Project Gutenberg (Gutenberg [2024](#533412_2_En_11_Chapter.xhtml_CR6)):1\. *Alice’s Adventures in Wonderland* by Lewis Carroll (1832–1898) (alice.txt)2\. *Little Women* by Louisa May Alcott (1832–1888) (little_women.txt)3\. *Moby Dick* by Herman Melville (1819–1891) (moby_dick.txt)4\. *The Adventures of* *Sherlock Holmes* by Sir Arthur Conan Doyle (1859–1930) (Adventures_Holmes.txt) |

| [10] | cwords('Adventures_Holmes.txt') |
|   | The literature Adventures_Holmes.txt contains 107411 words. |

## 11.6 NLTK with Basic Text Processing in NLP

NLTK are Python tools and methods to learn and practice starting from basic text processing in NLP. They include:

*   Text processing as lists of words.

*   Statistics on text processing.

*   Simple text analysis.

NLTK provides 9 different types of text documents from classic literatures, Bible texts, famous public speeches, news, and articles with personal corpus for text processing. Let’s start and load these text documents.

| [11] | *# Let's load some sample books from the nltk databank***import** nltk**from** nltk.book **import** * |
|   | *** Introductory Examples for the NLTK Book ***Loading text1, …, text9 and sent1, …, sent9Type the name of the text or sentence to view it.Type: 'texts()' or 'sents()' to list the materials.text1: Moby Dick by Herman Melville 1851text2: Sense and Sensibility by Jane Austen 1811text3: The Book of Genesistext4: Inaugural Address Corpustext5: Chat Corpustext6: Monty Python and the Holy Grailtext7: Wall Street Journaltext8: Personals Corpustext9: The Man Who Was Thursday by G. K. Chesterton 1908 |

| [12] | *# Display the list of sample books*texts() |
|   | text1: Moby Dick by Herman Melville 1851text2: Sense and Sensibility by Jane Austen 1811text3: The Book of Genesistext4: Inaugural Address Corpustext5: Chat Corpustext6: Monty Python and the Holy Grailtext7: Wall Street Journaltext8: Personals Corpustext9: The Man Who Was Thursday by G. K. Chesterton 1908 |

| [13] | *# Check text1*text1 |
|   | <Text: Moby Dick by Herman Melville 1851> |

| [14] | *# To know more about text1, check this*text1? |
| [15] | *# Import word_tokenize as wtoken***from** nltk.tokenize **import** word_tokenize*# Open Adventures_Holmes.txt and performs tokenization*fholmes = open("Adventures_Holmes.txt","r",encoding="utf-8").read()wtokens = word_tokenize(fholmes)tholmes=nltk.text.Text(wtokens) |

## 11.7 Simple Text Analysis with NLTK

*Text analysis* is used to study a particular word or phrase that occurs in a text document such as literature or public speeches. NLTK has a *“concordance()”* function different from the ordinary search function. It does not only indicate occurrence but also reveal neighboring words and phrases. Let’s try text examples from *The Adventures of* *Sherlock Holmes* (Doyle [2019](#533412_2_En_11_Chapter.xhtml_CR5)).

| [16] | *# Check concordance of word "Sherlock "*tholmes.concordance("Sherlock") |
|   | Displaying 25 of 98 matches:The Adventures of Sherlock Holmes by Arthur Conan Doyle Contees I . A SCANDAL IN BOHEMIA I . To Sherlock Holmes she is always _the_ woman.ust such as I had pictured it from Sherlock Holmes ’ succinct description , bussing said : “ Good-night , Mister Sherlock Holmes. ” There were several peopllly got it ! ” he cried , grasping Sherlock Holmes by either shoulder and lookstepped from the brougham . “ Mr . Sherlock Holmes , I believe ? ” said she .ss for the Continent. ” “ What ! ” Sherlock Holmes staggered back , white with, the letter was superscribed to “ Sherlock Holmes , Esq . To be left till calnd ran in this way : “ MY DEAR MR. SHERLOCK HOLMES , —You really did it very wof interest to the celebrated Mr. Sherlock Holmes . Then I , rather imprudentpossess ; and I remain , dear Mr. Sherlock Holmes , “ Very truly yours , “ IRia , and how the best plans of Mr. Sherlock Holmes were beaten by a woman ’ sI had called upon my friend , Mr. Sherlock Holmes , one day in the autumn ofand discontent upon his features . Sherlock Holmes ’ quick eye took in my occut as I have been telling you , Mr. Sherlock Holmes , ” said Jabez Wilson , mope of this obliging youth ? ” asked Sherlock Holmes . “ His name is Vincent SpaIS DISSOLVED . October 9 , 1890\. ” Sherlock Holmes and I surveyed this curt and client carried on his business . Sherlock Holmes stopped in front of it withown stupidity in my dealings with Sherlock Holmes . Here I had heard what he” “ I think you will find , ” said Sherlock Holmes , “ that you will play forand I will follow in the second. ” Sherlock Holmes was not very communicativejump , and I ’ ll swing for it ! ” Sherlock Holmes had sprung out and seized tIDENTITY “ My dear fellow , ” said Sherlock Holmes as we sat on either side ofant-man behind a tiny pilot boat . Sherlock Holmes welcomed her with the easynsult me in such a hurry ? ” asked Sherlock Holmes , with his finger-tips toge |
| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figb_HTML.gif)A glowing incandescent light bulb with a visible filament, emitting a bright yellow light. The bulb has a metallic screw base. | The above example shows all *Sherlock* occurrences indicating that *Sherlock* is a special word linked with the surname *Holmes* in the text document |

Let’s look at the word usage of *extreme* from the same literature:

| [17] | *# Check concordance of word "extreme"*tholmes.concordance("extreme") |
|   | Displaying 9 of 9 matches:may trust with a matter of the most extreme importance . If not , I should muchng red head , and the expression of extreme chagrin and discontent upon his featernately asserted itself , and his extreme exactness and astuteness representee swing of his nature took him from extreme languor to devouring energy ; and ,olice reports realism pushed to its extreme limits , and yet the result is , itof an English provincial town . His extreme love of solitude in England suggestion , and that in his haste and the extreme darkness he missed his path and walfor my coming at midnight , and his extreme anxiety lest I should tell anyone olike one who has been driven to the extreme limits of his reason . Then , sudde |
| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | *Concordance* techniques are means to learn grammars, words or phrases called Use of English, also called Learn by Examples. In this example, we learnt how to use the word *extreme* in various situations and scenarios. |

| [18] | tholmes.similar("extreme") |
|   | dense gathering |

| [19] | *# Check concordance of word "extreme" in text2*text2.concordance("extreme") |
|   | Displaying 4 of 4 matches:n another day or two perhaps ; this extreme mildness can hardly last longer --ng her that he was kept away by the extreme affection for herself , which he coof his brother , and lamenting the extreme GAUCHERIE which he really believedy which had been leading her to the extreme of languid indolence and selfish re |

| [20] | *# Check similar word "extreme" in text2*text2.similar("extreme") |
|   | family centre good opinion life death loss house society childrenattachment wishes interest goodness heart comfort cheerfulnessexistence marriage son |

| [21] | *# Check concordance word "extreme" in text4*text4.concordance ("extreme") |
|   | Displaying 3 of 3 matches:vigilance no Administration by any extreme of wickedness or folly can very serent , and communication between the extreme limits of the country made easier tthe politics of petty bickering and extreme partisanship they plainly deplore . |

| [22] | *# Check similar word "extreme" in text4*text4.similar("extreme") |
|   | one other just hope motives act people agency system right form losslength knowledge science portion quarter narrowest requisite member |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | It shows that word usage of *extreme* varies by authors and text types, e.g., it has different styles in *The Adventures of* *Sherlock Holmes* as compared with usage in *Sense and Sensibility* by Jane Austin (1775–1817) which is more vivid but has standard and fixed usage in *Inaugural Address* *Corpus*. |

The *common_contexts()* method is to examine contexts shared by two or more words. *The Adventures of* *Sherlock Holmes* is used with common contexts of two words *extreme* and *huge*.

First, call common contexts() function from object *tholmes*.

| [23] | *# Check common contexts on tholmes*tholmes.common_contexts(["extreme","huge"]) |
|   | No common contexts were found |

which means after analyzing *extreme* and *huge* in *The Adventures of* *Sherlock Holmes*, no common context meaning can be found.

Call *concordance()* function of these two words and check against the extracted patterns as shown below:

| [24] | *# Check concordance word "extreme" in tholmes*tholmes.concordance("extreme") |
|   | Displaying 9 of 9 matches:may trust with a matter of the most extreme importance . If not , I should muchng red head , and the expression of extreme chagrin and discontent upon his featernately asserted itself , and his extreme exactness and astuteness representee swing of his nature took him from extreme languor to devouring energy ; and ,olice reports realism pushed to its extreme limits , and yet the result is , itof an English provincial town . His extreme love of solitude in England suggestion , and that in his haste and the extreme darkness he missed his path and walfor my coming at midnight , and his extreme anxiety lest I should tell anyone olike one who has been driven to the extreme limits of his reason . Then , sudde |

| [25] | *# Check concordance word "huge" in tholmes*tholmes.concordance("huge") |
|   | Displaying 11 of 11 matches:used and refreshed his memory with a huge pinch of snuff . “ Pray continue youafter opening a third door , into a huge vault or cellar , which was piled aled . All will come well . There is a huge error which it may take some littlea small , office-like room , with a huge ledger upon the table , and a telephen suddenly dashed open , and that a huge man had framed himself in the apertu, and bent it into a curve with his huge brown hands . “ See that you keep yor. Grimesby Roylott drive past , his huge form looming up beside the little fiside and lay listless , watching the huge crest and monogram upon the envelope, ” said I ruefully , pointing to a huge bundle in the corner . “ I have hadth hanging jowl , black muzzle , and huge projecting bones . It walked slowlyr hurrying behind us . There was the huge famished brute , its black muzzle bu |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Fige_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Can you see how important it is in1\. NLP?2\. Use of English and technical writing? |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figf_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by eight chairs arranged in a circle, symbolizing a collaborative meeting. The word "WORKSHOP" is displayed below in bold letters. | **Workshop 1.1 Simple** **Text Processing** **using** **NLTK**1\. Try to use concordance(), similar(), and common_contexts() functions to look for two more frequently used words usage.2\. Compare their usages from four sources: *Moby Dick, Sense and Sensibility, Inaugural Address* *Corpus**, and Wall Street Journal*.3\. Are there any pattern(s)?4\. What are their differences in the Use of English? |

## 11.8 Text Analysis Using Lexical Dispersion Plot

Text analysis was learnt to study word patterns and common contexts in the previous workshop.

*Dispersion* *Plot* in Python NLTK is to identify occurrence frequencies of keywords from the whole document.

### 11.8.1 What Is a Lexical Dispersion Plot?

*Dispersion* is the quantification of each point deviation from the mean value in basic statistics.

NLTK *Dispersion* *Plot* produces a plot showing words distribution throughout the text. *Lexical dispersion* is used to indicate homogeneity of words (word tokens) that occurred in the corpus (text document) achieved by the dispersion_plot() in NLTK.

To start, let’s use NLTK book object to call function *dispersion_plot()*.

Note: requires pylab installation prior to this function.

The following example uses text1 to verify basic information about *dispersion_plot()*.

| [26] | text1.dispersion_plot**?** |
|   | **Signature:** text1**.**dispersion_plot**(**words**)****Docstring:**Produce a plot showing the distribution of the words through the text.Requires pylab to be installed.:param words: The words to be plotted:type words: list(str):seealso: nltk.draw.dispersion_plot()**File:**  d:\anaconda3\envs\py311nlp\lib\site-packages\nltk\text.py**Type:**  method |

### 11.8.2 Lexical Dispersion Plot over Context Using Sense and Sensibility

Are there any lexical patterns for positive words such as *good, happy*, and *strong* versus negative words such as *bad, sad,* or *weak* in literature?

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figg_HTML.gif)Icon depicting a workshop setting, featuring a central figure in a suit surrounded by eight chairs arranged in a circle. The word "WORKSHOP" is displayed below the image in bold letters. The design is in blue and white. | **Workshop 1.2 Lexical** **Dispersion** **Plot** **over Context using Sense and Sensibility**Use dispersion_plot to plot *Lexical Dispersion Plot* keywords: *good, happy, strong, bad, sad,* and *weak* from *Sense and Sensibility*.1\. Study any lexical pattern between positive and negative keywords.2\. Check these patterns against *Moby Dick* to see if this pattern occurs and explain.3\. Choose two other sentiment keywords to see if this pattern remains valid. |

| [27] | text2.dispersion_plot(["good", "happy", "strong", "bad", "sad", "weak"]) |
|   | ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figh_HTML.gif)A lexical dispersion plot titled "Lexical Dispersion Plot" shows the frequency and distribution of six words: "good," "happy," "strong," "bad," "sad," and "weak" across a text with a word offset ranging from 0 to 140,000\. The word "good" appears frequently throughout the text, while "happy" is also common but less frequent. "Strong" and "bad" appear sporadically, and "sad" and "weak" are the least frequent. The plot uses blue vertical lines to indicate occurrences. |

### 11.8.3 Lexical Dispersion Plot Over Time Using Inaugural Address Corpus

Lexical usage is to analyze word pattern changes in written English over time. The Inaugural Address Corpus addressed by US presidents of the past 220 years is a text document in NLTK book library to study lexical dispersion plot patterns changes on keywords *war, peace, freedom,* and *united* for this workshop.

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figi_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, symbolizing a meeting or collaborative environment. The word "WORKSHOP" is written below in bold letters. | **Workshop 1.3 Lexical** **Dispersion** **Plot** **over Time using Inaugural Address** **Corpus**1\. Use dispersion_plot to invoke Lexical Dispersion Plot for *Inaugural Address* *Corpus*.2\. Study and explain lexical pattern changes for keywords *America*, *citizens*, *democracy*, *freedom*, *war*, *peace*, *equal*, *united*.3\. Choose any two meaningful keywords and check for lexical pattern changes. |

| [28] | text4.dispersion_plot(["America" ,"citizens" ,"democracy", "freedom", "war", "peace", "equal", "united"]) |
|   | ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figj_HTML.gif)A lexical dispersion plot showing the frequency and distribution of the words "America," "citizens," "democracy," "freedom," "war," "peace," "equal," and "united" across a text. The x-axis represents the word offset from 0 to 160,000, while the y-axis lists the words. Each blue mark indicates the occurrence of a word at a specific point in the text, with "America" and "peace" showing higher frequency and distribution throughout. |

## 11.9 Tokenization in NLP with NLTK

### 11.9.1 What Is Tokenization in NLP?

A *token* can be words, part of a word, characters, numbers, punctuations, or symbols. It is a principal constituent and complex NLP task due to every language has its own grammatical constructions to generate grammatic and syntactic rules.

Tokenization is an NLP process of dividing sentences/utterances from a text, document, or speech into chunks called *tokens*. By using tokenization, vocabulary from a document or corpus can be formed. Tokenization for sentence/utterances *Jane lent $100 to Peter early this morning* is shown in Fig. [11.5](#533412_2_En_11_Chapter.xhtml_Fig5).![](images/533412_2_En_11_Chapter/533412_2_En_11_Fig5_HTML.png)

The image illustrates the process of tokenization. A sentence, "Jane lent $100 to Peter early this morning," is shown at the top. Below, the sentence is broken into individual tokens: "Jane," "lent," "$," "100," "to," "Peter," "early," "this," "morning," and a period. An arrow labeled "Tokenization" points from the sentence to the tokens.

Fig. 11.5

Tokenization example of a sample utterance “*Jane lent $100 to Peter early this morning*”

NLTK provides flexibility to tokenize any string of text using *tokenize()* function as shown below:

| [29] | *# Create utterance 3 (utt3) and performs tokenization*utt3 = 'Jane lent $100 to Peter early this morning.'wtokens = nltk.word_tokenize(utt3)wtokens |
|   | ['Jane', 'lent', '$', '100', 'to', 'Peter', 'early', 'this', 'morning', '.'] |

### 11.9.2 Different Between Tokenize() vs Split()

Python provides *split()* function to split a sentence of text into words as recalled in Sect. [11.1](#533412_2_En_11_Chapter.xhtml_Sec1). Let’s see how it works with Tokenize() function.

| [30] | *# Use split() to perform word tokenization*words = utt3.split()words |
|   | ['Jane', 'lent', '$100', 'to', 'Peter', 'early', 'this', 'morning.'] |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figk_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | Why are they different?How is it important in1\. NLP?2\. Meanings? |
| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figl_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by eight chairs arranged in a circle, symbolizing a collaborative meeting. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 1.4** **Tokenization** **on The Adventures of** **Sherlock Holmes** **with** **NLTK**1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc".3\. Use split() to cut it into list object "holmes".4\. Count total number of words in the document.5\. Tokenize document using NLTK tokenize() function.6\. Count total number of tokens.7\. Compare the two figures.(The file open part is provided to start with.) |

| [31] | *# Workshop 1.4 Solution***with** open('Adventures_Holmes.txt', encoding='utf-8') **as** f_lit:  dholmes = f_lit.read()  # Count number of words in the literature… |
| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figm_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | NLTK provides a simple way to count total number of tokens in a Text Document using len() in NLTK package.Try len(tholmes) will notice: |

| [32] | len(tholmes) |
|   | 128367 |

### 11.9.3 Count Distinct Tokens

Text analysis is to study distinct words or vocabulary that occurs in a text document.

When text document is tokenized as token objects, Python can group them easily into a set of distinct objects using Set() method.

Set() in Python is to extract distinct objects of any type from a list of objects with repeated instances.

Try the following using *The Adventures of* *Sherlock Holmes* will notice:

| [33] | tholmes**?** |
|   | **Type:**  Text**String form:**  <Text: The Adventures of Sherlock Holmes by Arthur Conan…>**Length:**  128367**File:**  d:\anaconda3\envs\py311nlp\lib\site-packages\nltk\text.py**Docstring:**A wrapper around a sequence of simple (string) tokens, which isintended to support initial exploration of texts (via theinteractive console). Its methods perform a variety of analyseson the text's contexts (e.g., counting, concordancing, collocationdiscovery), and display the results. If you wish to write aprogram which makes use of these analyses, then you should bypassthe ''Text'' class, and use the appropriate analysis function orclass directly instead.A ''Text'' is typically initialized from a given document orcorpus. E.g.:>>> import nltk.corpus>>> from nltk.text import Text>>> moby = Text(nltk.corpus.gutenberg.words('melville-moby_dick.txt'))**Init docstring:**Create a Text object.:param tokens: The source text.:type tokens: sequence of str |

| [34] | set(tholmes) |
|   | {'madness', 'thirty-nine', 'inches', 'fuss', 'dense', 'exchange', 'swim', 'alive.','geese.', 'straw', 'whipcord', 'ill-kempt', 'ungrateful', 'law', 'distorted','chemical', 'autumn', 'landscape', 'discontent', 'Atkinson', 'acts', 'snakish','start', 'words.', 'brothers', 'handle', 'green-room', 'ruffians', 's—your', 'trip','briefly', 'ladies.', 'tragedy', 'Spaulding', 'tailing', 'bearded', 'when', …} |

| [35] | len(set(tholmes)) |
|   | 10047 |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Fign_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | This example shows that *The Adventures of* *Sherlock Holmes* contains 128,366 tokens i.e. words and punctuations, and 10,048 distinct tokens, or types. Try other literatures and see vocabulary can be learnt from these great literatures. |

The following example shows how to sort distinct tokens using sorted() function.

| [36] | sorted(set(tholmes) |
|   | ['!', '$', '%', '&', "'", "''", "'AS-IS", "'s", '(', ')', '*', ',', '-', '--', '-the-wisp','.', '1', '1,100', '1.A', '1.B', '1.C', '1.D', '1.E', '1.E.1', '1.E.2', '1.E.3', '1.E.4','1.E.5', '1.E.6', '1.E.7', '1.E.8', '1.E.9', '1.F', '1.F.1', '1.F.2', '1.F.3', '1.F.4','1.F.5', '1.F.6', '10', '100', '1000', '10_s_', '10_s_.', '10th', '117', …] |

Since books are tokenized in NLTK as a list book object, contents can be accessed by using list indexing method as below:

| [37] | # Access the First 20 tokenstholmes[1:20] |
|   | ['Adventures', 'of', 'Sherlock', 'Holmes', 'by', 'Arthur', 'Conan', 'Doyle','Contents', 'I', '.', 'A', 'Scandal', 'in', 'Bohemia', 'II', '.', 'The', 'Red-Headed'] |

| [38] | # Access the MIDDLE contenttholmes[100:150] |
|   | ['IN', 'BOHEMIA', 'I', '.', 'To', 'Sherlock', 'Holmes', 'she', 'is', 'always','_the_', 'woman', '.', 'I', 'have', 'seldom', 'heard', 'him', 'mention', 'her','under', 'any', 'other', 'name', '.', 'In', 'his', 'eyes', 'she', 'eclipses', 'and','predominates', 'the', 'whole', 'of', 'her', 'sex', '.', 'It', 'was', 'not', 'that','he', 'felt', 'any', 'emotion', 'akin', 'to', 'love', 'for'] |

| [39] | # Aceess from the ENDtholmes[-20:] |
|   | ['the', 'main', 'PG', 'search', 'facility', ':', '[www.​gutenberg.​org](http://www.gutenberg.org)' , 'This','website', 'includes', 'information', 'about', 'Project', 'Gutenberg-tm', ',','including', 'how', 'to', 'make', 'donations', 'to', 'the', 'Project', 'Gutenberg','Literary', 'Archive', 'Foundation', ',', 'how', 'to', 'help', 'produce', 'our','new', 'eBooks'] |

### 11.9.4 Lexical Diversity

#### 11.9.4.1 Token Usage Frequency (Lexical Diversity)

Token usage frequency, also called *Lexical Diversity* is to divide the total number of tokens by total number of token types as shown:

| [40] | len(text1)/len(set(text1)) |
|   | 13.502044830977896 |

| [41] | len(text2)/len(set(text2)) |
|   | 20.719449729255086 |

| [42] | len(text3)/len(set(text3)) |
|   | 16.050197203298673 |

| [43] | len(text4)/len(set(text4)) |
|   | 15.251970074812968 |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figo_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Python codes above analyze token usage frequency of four literatures: *Moby Dick, Sense and Sensibility, Book of Genesis, and Inaugural Address* *Corpus**.* It has usage frequency range from 13.5 to 20.7\. What are the implications? |

#### 11.9.4.2 Word Usage Frequency

There are many commonly used words in English. The following example shows the pattern of word usage frequency for *the* from above literatures.

| [44] | text1.count('the') |
|   | 13721 |

| [45] | text1.count('the')/len(text1)*100 |
|   | 5.260736372733581 |

| [46] | text2.count('the')/len(text2)*100 |
|   | 2.7271571452788606 |

| [47] | text3.count('the')/len(text3)*100 |
|   | 5.386024483960325 |

| [48] | text4.count('the')/len(text4)*100 |
|   | 6.2491416014283745 |
| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figp_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. Are there any patterns found from these literatures?2\. Use other words *of*, *a*, *I* to study if there exists other pattern(s). |

## 11.10 Basic Statistical Tools in NLTK

### 11.10.1 Frequency Distribution—FreqDist()

Text analysis is an NTLK tool that can tokenize a string or a book of text document.

Frequency Distribution—*FreqDist()* is an initial built-in method in NLTK to analyze the frequency distribution of every token type in a text document.

*Inaugural Address* *Corpus* is used as an example to show how it works.

| [49] | text4 |
|   | <Text: Inaugural Address Corpus> |

| [50] | FreqDist? |
|   | **Init signature:** FreqDist**(**samples**=None)****Docstring:**A frequency distribution for the outcomes of an experiment. Afrequency distribution records the number of times each outcome ofan experiment has occurred. For example, a frequency distributioncould be used to record the frequency of each word type in adocument. Formally, a frequency distribution can be defined as afunction mapping from each sample to the number of times thatsample occurred as an outcome.… |

| [51] | fd4 = FreqDist(text4) |

| [52] | fd4 |
|   | FreqDist({'the': 9555, ',': 7275, 'of': 7169, 'and': 5226, '.': 5011, 'to': 4477, 'in': 2604, 'a': 2229, 'our': 2062, 'that': 1769, …}) |

#### 11.10.1.1 FreqDist() as Dictionary Object

It is noted that *FreqDist()* will return *key-value* pairs from *Dictionary* object to reflect the *Key* that store *Token Type* name and the *Value* which are corresponding frequency of occurrence in a text. Since *FreqDist()* returns a *Dictionary* object, *keys()* can be used to return the list of all *Token Types* as shown below.

| [53] | token4 = fd4.keys()token4 |
|   | dict_keys(['Fellow', '-', 'Citizens', 'of', 'the', 'Senate', 'and', 'House', 'Representatives', ':', 'Among', 'vicissitudes', 'incident', 'to', 'life', 'no', 'event', 'could', 'have', 'filled', 'me', 'with', 'greater', 'anxieties', 'than', 'that', 'which', 'notification', 'was', 'transmitted', 'by', 'your', 'order', ',', 'received', 'on', '14th', 'day', 'present', 'month', '.', 'On', 'one', 'hand', 'I', 'summoned', 'my', 'Country', 'whose', 'voice', 'can', 'never', 'hear', 'but', 'veneration', 'love', 'from', 'a', 'retreat', 'had', 'chosen', 'fondest', 'predilection', 'in', 'flattering', 'hopes', 'an', 'immutable', 'decision', 'as', 'asylum', 'declining', 'years', '--', 'rendered', 'every', 'more', 'necessary', 'well', 'dear', 'addition', 'habit', 'inclination', 'frequent', 'interruptions', 'health', 'gradual', 'waste', 'committed', 'it', 'time', 'other', 'magnitude', 'difficulty', 'trust', 'country', 'called', 'being', 'sufficient', 'awaken', 'wisest', 'most', 'experienced', 'her', …]) |

#### 11.10.1.2 Access FreqDist of Any Token Type

Use list item access method to obtain frequency distribution of any token type. FD value of token type for *the* is shown below.

| [54] | fd4['the'] |
|   | 9555 |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figq_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. What are the five common word types (token types without punctuation) in any text document?2\. Use FreqDist() to verify. |

#### 11.10.1.3 Frequency Distribution Plot from NLTK

NLTK is a useful tool to study the top frequency distribution token types for any document using plot() function with FreqDist() method. FreqDist.plot() can also plot the top XX frequently used token types in a text document.

Use fd3 to study *FreqDist.plot()* documentation using *fd3.plot().*

Plot top 30 frequently used token types from the *Book of Genesis* (Non-Cumulative mode).

## 11.11 Do the Same Plot with *Cumulative* Mode

| [55] | fd4.plot**?** |
|   | Signature:fd4.plot(  *args,  title='',  cumulative=False,  percents=False,  show=False,  **kwargs,)Docstring:Plot samples from the frequency distributiondisplaying the most frequent sample first. If an integerparameter is supplied, stop after this many samples have beenplotted. For a cumulative plot, specify cumulative=True. Additional''**kwargs'' are passed to matplotlib's plot function.(Requires Matplotlib to be installed.)**…** |

| [56] | fd4.plot (30,cumulative=False) |
|   | ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figr_HTML.gif)A line graph showing the frequency of common words in a text sample. The x-axis lists words such as "the," "of," "and," "to," and "in," while the y-axis represents their counts, ranging from 0 to 10,000\. The graph shows a steep decline from "the" with the highest count, followed by a gradual decrease in frequency for subsequent words. |

| [57] | fd4.plot (30,cumulative=True) |
|   | ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figs_HTML.gif)A line graph showing cumulative counts of word samples. The x-axis lists common words like "the," "of," "and," "to," and others, while the y-axis represents cumulative counts ranging from 10,000 to 60,000\. The line starts steeply and gradually flattens, indicating a rapid initial increase in word frequency that slows over time. |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figt_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by eight chairs arranged in a circle, symbolizing a collaborative meeting. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 1.5 Frequency Distribution Analysis on Classics Literatures**1\. What are the top 5 frequently used word types in the *Book of Genesis* (ignore punctuations)?2\. Will it be the same with other great literatures?3\. Verify against (*1) Moby Dick, (2) Sense and Sensibility, and (3) Inaugural Address* *Corpus* to see if they have the same patterns. Why or why not?4\. Why the study of common word types is also important in cryptography? |

### 11.11.1 Rare Words—Hapax

Hapaxes are words that occur only once in a body of work whether it is a publication or an entire language.

Ancient texts are full of hapaxes. For instance, in Shakespeare’s *Love’s Labour’s Lost* contains hapax *honorificabilitudinitatibus* which means able to achieve honors.

NLTK provides method hapaxes() under FreqDist object to list out all word types that occurred once in text document.

Try FreqDist() with *The Adventures of* *Sherlock Holmes* and see how useful it is.

| [58] | tholmes |
|   | <Text: The Adventures of Sherlock Holmes by Arthur Conan…> |

| [59] | fd = FreqDist(tholmes) |

| [60] | hap = fd.hapaxes()hap[1:50] |
|   | ['Adventures', 'Conan', 'Doyle', 'Contents', 'Red-Headed', 'Case', 'Identity','Mystery', 'Orange', 'Pips', 'Twisted', 'Lip', 'Blue', 'Carbuncle', 'Speckled','Band', 'Engineer', 'Thumb', 'Noble', 'Bachelor', 'SCANDAL', 'BOHEMIA','eclipses', 'predominates', 'sex', 'emotions', 'abhorrent', 'balanced', 'softer','passions', 'gibe', 'observer—excellent', 'intrusions', 'finely', 'temperament', 'distracting', 'mental', 'Grit', 'sensitive', 'instrument', 'high-power', 'lenses','disturbing', 'dubious', 'home-centred', 'establishment', 'absorb', 'loathed','alternating'] |

| ![](images/533412_2_En_11_Chapter/533412_2_En_11_Figu_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, symbolizing a meeting or collaborative environment. The word "WORKSHOP" is written below in bold letters. | **Workshop 1.6 Learn Vocabulary using** **Hapaxes**Hapaxes are helpful to learn vocabulary containing more than 12 characters. The following example uses hapaxes() with Python in-line function to implement [w for w in hap1 if len(w) > 12]:1\. Run Python script and extract vocabulary containing more than 12 characters from *Moby Dick*.2\. Select five meaningful vocabularies with their meanings.3\. Check with *The Adventures of* *Sherlock Holmes* to learn another five vocabularies.(Python script to generate vocabulary with over 12 characters is given.) |

| [61] | *# Workshop 1.6 Solutions*voc12 = [w **for** w **in** hap **if** len(w) > 12]voc12 |
|   | ['observer—excellent', 'establishment', 'well-remembered', 'boot-slitting','Peculiar—that', 'Eglonitz—here', 'German-speaking', 'glass-factories','authoritative', 'double-breasted', 'Cassel-Felstein', 'staff-commander','Contralto—hum', 'indiscretion.', 'reproachfully', 'Saxe-Meningen','drunken-looking', 'side-whiskered', 'half-and-half', 'moustached—evidently', 'expostulating', 'arrangements.', 'co-operation.', 'unpleasantness','self-lighting', 'simple-minded', 'Nonconformist', 'ill—gentlemen', …] |

### 11.11.2 Collocations

#### 11.11.2.1 What Are Collocations?

A *collocation* is a work grouping for a set of words usually appeared together to convey semantic meanings. The word *collocation* is originated from the Latin word meaning place together and was first introduced by Prof. John R Firth (1890–1960) with his famous quote “You shall know a word by the company it keeps.”

There are many collocations cases in English where strong collocations are word pairings always appear together such as *make* and *do,* e.g., You make a cup of coffee, but you do your work.

Collocations are frequently used in business settings when nouns are combined with verbs or adjectives, e.g., setup an appointment, conduct a meeting, set the price, etc.

#### 11.11.2.2 Collocations in NLTK

NLTK also provides a build-in method to handle collocations using NLTK method—*collocations().*

The following example is to generate collocations lists from *Moby Dick, Sense and Sensibility*, *Book of Genesis,* and *Inaugural Address* *Corpus*.

Let’s look at some extracted collocation terms:

| [62] | text1.collocations() |
|   | Sperm Whale; Moby Dick; White Whale; old man; Captain Ahab; spermwhale; Right Whale; Captain Peleg; New Bedford; Cape Horn; cried Ahab;years ago; lower jaw; never mind; Father Mapple; cried Stubb; chiefmate; white whale; ivory leg; one hand |

| [63] | text2.collocations() |
|   | Colonel Brandon; Sir John; Lady Middleton; Miss Dashwood; every thing;thousand pounds; dare say; Miss Steeles; said Elinor; Miss Steele;every body; John Dashwood; great deal; Harley Street; Berkeley Street;Miss Dashwoods; young man; Combe Magna; every day; next morning |

| [64] | text3.collocations() |
|   | said unto; pray thee; thou shalt; thou hast; thy seed; years old;spake unto; thou art; LORD God; every living; God hath; begat sons;7 years; shalt thou; little ones; living creature; creeping thing;savoury meat; 30 years; every beast |

| [65] | text4.collocations() |
|   | United States; fellow citizens; years ago; 4 years; FederalGovernment; General Government; American people; Vice President; Godbless; Chief Justice; one another; fellow Americans; Old World;Almighty God; Fellow citizens; Chief Magistrate; every citizen; Indiantribes; public debt; foreign nations |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_12](https://doi.org/10.1007/978-981-96-3208-4_12)

# 12. Workshop#2: N-Grams Modeling with Natural Language Toolkit (Hour 3–4)

Raymond Lee^([1](#533412_2_En_12_Chapter.xhtml_Aff2) [ ](#533412_2_En_12_Chapter.xhtml_ContactOfAuthor2))(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, ChinaRaymond LeeEmail: [raymondshtlee@uic.edu.cn](mailto:raymondshtlee@uic.edu.cn)

## 12.1 Introduction

Workshop 2 consists of two parts:

Part I will introduce N-gram language model using NLTK in Python and N-grams class to generate N-gram statistics on any sentence, text objects, whole document, literature to provide a foundation technique for text analysis, parsing, and semantic analysis in subsequent workshops.

Part II will introduce spaCy, the second important NLP Python implementation tools not only for teaching and learning (like NLTK), but widely used for NLP applications including text summarization, information extraction, and Q&A chatbot. It is a critical mass to integrate with Transformer technology in subsequent workshops.

Please ensure that the following Python packages are installed before starting the workshop:

*   Python (demo version 3.11.9)

*   tensorflow (demo version 2.17.0)

*   NLTK (demo version 3.9.1)

*   spacy (demo version 3.4.4)

If these packages are not installed on PC/laptop, use pip install xxx command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_12_Chapter.xhtml_CR10)).

## 12.2 What Is N-Gram?

N-gram is an algorithm based on a statistical language model (Bird et al. [2009](#533412_2_En_12_Chapter.xhtml_CR4); Perkins [2014](#533412_2_En_12_Chapter.xhtml_CR12); Arumugam and Shanmugamani [2018](#533412_2_En_12_Chapter.xhtml_CR3)), its basic idea is that contents such as phonemes, syllables, letters, words, or base pairs in texts are operated by a sliding window of size N to form a byte fragments sequence of length N (Sidorov [2019](#533412_2_En_12_Chapter.xhtml_CR14)).

N can be 1, 2, or another positive integer, although usually large N is not considered because they rarely occur.

Each byte fragment is called a gram, and the frequency of all grams is counted and filtered according to a pre-set threshold to form a list of key grams, which is the text’s vector feature space, and each kind of gram in the list is a feature vector dimension.

## 12.3 Applications of N-Grams in NLP

N-gram models are widely used (Albrecht et al. [2020](#533412_2_En_12_Chapter.xhtml_CR1); Arumugam and Shanmugamani [2018](#533412_2_En_12_Chapter.xhtml_CR3); Hardeniya et al. [2016](#533412_2_En_12_Chapter.xhtml_CR7); Kedia and Rasu [2020](#533412_2_En_12_Chapter.xhtml_CR9)) in:

*   Speech recognition where phonemes and sequences of phonemes are modeled using an N-gram distribution.

*   Parsing on words is modeled so that each N-gram is composed of N words. For language identification, sequences of characters/graphemes (e.g., letters of the alphabet) are modeled for different languages.

*   Auto sentences completion.

*   Auto spell-check.

*   Semantic analysis.

## 12.4 Generation of N-Grams in NLTK

NLTK (NLTK [2024](#533412_2_En_12_Chapter.xhtml_CR11); Bird et al. [2009](#533412_2_En_12_Chapter.xhtml_CR4); Perkins [2014](#533412_2_En_12_Chapter.xhtml_CR12)) offers useful tools in NLP processing.

*Ngrams()* function in NLTK facilitates N-gram operation.

Python code uses N-grams in NLTK to generate N-grams for any text string. Try it and study how it works.

The following example is the first sentence of *A Scandal in Bohemia* from *The Adventures of* *Sherlock Holmes* (Doyle [2019](#533412_2_En_12_Chapter.xhtml_CR5)): *To Sherlock Holmes she is always The Woman. I have seldom heard him mention her under any other name.* Demonstrating how N-gram generator works in NLTK.

| [1] | **import** nltk**from** nltk **import** ngramssentence = input( "Enter the sentence: " )n = int(input( "Enter the value of n: " ))n_grams = ngrams(sentence.split(), n)**for** grams **in** n_grams:  print(grams) |
|   | Enter the sentence: To Sherlock Holmes she is always "The Woman". I have seldom heard him mention her under any other name.Enter the value of n: 2('To', 'Sherlock')('Sherlock', 'Holmes')('Holmes', 'she')('she', 'is')('is', 'always')('always', '"The')('"The', 'Woman".')('Woman".', 'I')('I', 'have')('have', 'seldom')('seldom', 'heard')('heard', 'him')('him', 'mention')('mention', 'her')('her', 'under')('under', 'any')('any', 'other')('other', 'name.') |

Here are the Bigrams. Let’s try Trigrams N = 3.

| [2] | **import** nltk**from** nltk **import** ngramssentence = input( "Enter the sentence: " )n = int(input( "Enter the value of n: " ))n_grams = ngrams(sentence.split(), n)**for** grams **in** n_grams:  print(grams) |
|   | Enter the sentence: To Sherlock Holmes she is always "The Woman". I have seldom heard him mention her under any other name.Enter the value of n: 3('To', 'Sherlock', 'Holmes')('Sherlock', 'Holmes', 'she')('Holmes', 'she', 'is')('she', 'is', 'always')('is', 'always', '"The')('always', '"The', 'Woman".')('"The', 'Woman".', 'I')('Woman".', 'I', 'have')('I', 'have', 'seldom')('have', 'seldom', 'heard')('seldom', 'heard', 'him')('heard', 'him', 'mention')('him', 'mention', 'her')('mention', 'her', 'under')('her', 'under', 'any')('under', 'any', 'other')('any', 'other', 'name.') |

How about Quadrigram N = 4? Let’s use the same sentence.

| [3] | **import** nltk**from** nltk **import** ngramssentence = input( "Enter the sentence: " )n = int(input( "Enter the value of n: " ))n_grams = ngrams(sentence.split(), n)**for** grams **in** n_grams:  print(grams) |
|   | Enter the sentence: To Sherlock Holmes she is always "The Woman". I have seldom heard him mention her under any other name.Enter the value of n: 4('To', 'Sherlock', 'Holmes', 'she')('Sherlock', 'Holmes', 'she', 'is')('Holmes', 'she', 'is', 'always')('she', 'is', 'always', '"The')('is', 'always', '"The', 'Woman".')('always', '"The', 'Woman".', 'I')('"The', 'Woman".', 'I', 'have')('Woman".', 'I', 'have', 'seldom')('I', 'have', 'seldom', 'heard')('have', 'seldom', 'heard', 'him')('seldom', 'heard', 'him', 'mention')('heard', 'him', 'mention', 'her')('him', 'mention', 'her', 'under')('mention', 'her', 'under', 'any')('her', 'under', 'any', 'other')('under', 'any', 'other', 'name.') |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | NLTK offers an easy solution to generate N-gram of any N-number which are useful in N-gram probability calculations and text analysis |
| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figb_HTML.gif)An icon depicting a workshop setting, featuring a central figure in a suit surrounded by eight chairs arranged in a circle. The image is predominantly blue and white, with the word "WORKSHOP" written below. | **Workshop 2.1 N-Grams on The Adventures of** **Sherlock Holmes**1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Extract favorite paragraph from "holmes_doc" into "holmes_para."4\. Use above Python code to generate N-grams for N=3, N=4 and N=5. |

## 12.5 Generation of N-Grams Statistics

Once N-grams are generated, the next step is to calculate the term frequency (TF) of each N-gram from a document to list out top items.

NLTK-based Python codes extend previous example to create N-grams statistics to list out top 10 N-grams.

Let’s try first two sentences of *A Scandal in Bohemia* from *The Adventures of* *Sherlock Holmes*.

| [4] | sentence |
|   | 'To Sherlock Holmes she is always "The Woman". I have seldom heard him mention her under any other name.' |

Import RE package to do some simple text pre-processing:

| [5] | **import** re, string*# get rid of all the XML markup*sentence = re.sub ('<.*>', ' ', sentence)*# get rid of punctuation (except periods!)*punctuationNoPeriod = "[" + re.sub("\.","",string.punctuation) + "]"sentence = re.sub(punctuationNoPeriod, "", sentence)*# first get individual words*tokenized = sentence.split()*# and get a list of all the bi-grams*Bigrams = ngrams(tokenized, 2) |

Review N-grams to see how they work:

| [6] | ngrams**?** |
|   | **Signature:** ngrams**(**sequence**,** n**, ****kwargs**)****Docstring:**Return the ngrams generated from a sequence of items, as an iterator.For example:  >>> from nltk.util import ngrams  >>> list(ngrams([1,2,3,4,5], 3))  [(1, 2, 3), (2, 3, 4), (3, 4, 5)]Wrap with list for a list version of this function. Set pad_leftor pad_right to true in order to get additional ngrams:  >>> list(ngrams([1,2,3,4,5], 2, pad_right=True))  [(1, 2), (2, 3), (3, 4), (4, 5), (5, None)]  >>> list(ngrams([1,2,3,4,5], 2, pad_right=True, right_pad_symbol='</s>'))  [(1, 2), (2, 3), (3, 4), (4, 5), (5, '</s>')]  >>> list(ngrams([1,2,3,4,5], 2, pad_left=True, left_pad_symbol='<s>'))  [('<s>', 1), (1, 2), (2, 3), (3, 4), (4, 5)]  >>> list(ngrams([1,2,3,4,5], 2, pad_left=True, pad_right=True, left_pad_symbol='<s>', right_pad_symbol='</s>'))  [('<s>', 1), (1, 2), (2, 3), (3, 4), (4, 5), (5, '</s>')]… |

To generate N-gram statistics, first import “collections” class and invoke Counter() method over Bigrams.

| [7] | **import** collections*# get the frequency of each bigram in our corpus*BigramFreq = collections.Counter(Bigrams)*# what are the ten most popular ngrams in this corpus?*BigramFreq.most_common(10) |
|   | [(('To', 'Sherlock'), 1),(('Sherlock', 'Holmes'), 1),(('Holmes', 'she'), 1),(('she', 'is'), 1),(('is', 'always'), 1),(('always', 'The'), 1),(('The', 'Woman'), 1),(('Woman', 'I'), 1),(('I', 'have'), 1),(('have', 'seldom'), 1)] |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | It is noted that the top 10 bigram frequency are all with count 1.This is because the sample sentence is short and doesn’t contain any bigram(s) with a frequent bigram statistic. To sort out this problem, let's try a longer text. The following example uses the whole first paragraph of *A Scandal in Bohemia* from *The Adventures of* *Sherlock Holmes* and see whether it has a preferable result. |

The first paragraph looks like this:

| [8] | first_para = "To Sherlock Holmes she is always the woman I have seldom heard him mention her under any other name In his eyes she eclipses and predominates the whole of her sex It was not that he felt any emotion akin to love for Irene Adler All emotions and that one particularlywere abhorrent to his cold precise but admirably balanced mind He was I take it the most perfect reasoning and observing machine that the world has seen but as a lover he would have placed himself in a false position He never spoke of the softer passions save with a gibe and a sneer They were admirable things for the observer—excellent for drawing the veil from men’s motives and actions But for the trained reasoner to admit such intrusions into his own delicate and finely adjusted temperament was to introduce a distracting factor which might throw a doubt upon all his mental results Grit in a sensitive instrument or a crack in one of his own highpower lenses would not be more disturbing than a strong emotion in a nature such as his And yet there was but one woman to him and that woman was the late Irene Adler of dubious and questionable memory." |

Let’s review this first paragraph:

| [9] | first_para |
|   | 'To Sherlock Holmes she is always the woman I have seldom heard him mention her under any other name In his eyes she eclipses and predominates the whole of her sex It was not that he felt any emotion akin to love for Irene Adler All emotions and that one particularlywere abhorrent to his cold precise but admirably balanced mind He was I take it the most perfect reasoning and observing machine that the world has seen but as a lover he would have placed himself in a false position He never spoke of the softer passions save with a gibe and a sneer They were admirable things for the observer—excellent for drawing the veil from men’s motives and actions But for the trained reasoner to admit such intrusions into his own delicate and finely adjusted temperament was to introduce a distracting factor which might throw a doubt upon all his mental results Grit in a sensitive instrument or a crack in one of his own highpower lenses would not be more disturbing than a strong emotion in a nature such as his And yet there was but one woman to him and that woman was the late Irene Adler of dubious and questionable memory.' |

Use Python script to remove punctuation marks and tokenize the first_para object:

| [10] | **import** re, string*# get rid of all the XML markup*first_para = re.sub ('<.*>', ' ', first_para)*# get rid of punctuation (except periods!)*punctuationNoPeriod = "[" + re.sub("\.","",string.punctuation) + "]"first_para = re.sub(punctuationNoPeriod, "", first_para)*# first get individual words*tokenized = first_para.split()*# and get a list of all the bi-grams*Bigrams = ngrams(tokenized, 2) |

Use Counter() method of collections class to calculate bigram statistics of first_para:

| [11] | **import** collections*# get the frequency of each bigram in our corpus*BigramFreq = collections.Counter(Bigrams)*# what are the ten most popular ngrams in this corpus?*BigramFreq.most_common(10) |
|   | [(('in', 'a'), 3),(('Irene', 'Adler'), 2),(('and', 'that'), 2),(('for', 'the'), 2),(('his', 'own'), 2),(('To', 'Sherlock'), 1),(('Sherlock', 'Holmes'), 1),(('Holmes', 'she'), 1),(('she', 'is'), 1),(('is', 'always'), 1)] |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright, warm light. | The results are satisfactory. It is noted that bigram *in a* has the most occurrence frequency, i.e., three times while four other bigrams: *Irene Adler*, *and that*, *for the*, *his own* have occurred twice each within the paragraph. Bigram *in a*, *and that* and *for the* are frequently used English phrases which occurred in almost every text document. How about *to Sherlock* and *Irene Adler*? There are two N-gram types frequently used in N-gram language model studied in Chap. [2](#533412_2_En_2_Chapter.xhtml). One is the frequently used N-gram phrase in English like *in a*, *and that* and *for that* in our case. These bigrams are common phrases in other documents and literature writings. Another is domain-specific N-grams. These types are only frequently used in specific domain, documents, and genre of literatures. Hence, *to Sherlock* and *Irene Adler* are frequently used related to this story only and not in other situations |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Fige_HTML.gif)Icon depicting a workshop setting, featuring a central figure in a suit surrounded by a circle of chairs, symbolizing a meeting or collaborative environment. The word "WORKSHOP" is written below the image. | **Workshop 2.2 N-grams Statistics on The Adventures of** **Sherlock Holmes**1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Generate a representative N-gram statistic using the whole holmes_doc.4\. Generate a top 10 N-grams summary for N=3, N=4 and N=5.5\. Review results and comments on pattern(s) found. |

Bigram analysis is required to examine which bigrams are commonly used not only in a single paragraph but for the whole document or literature. Remember in Workshop 1 NLTK has a built-in list of tokenized sample literatures in nltk.book. Let’s refer to them first by using the nltk.book import statement.

| [12] | *# Let's load some sample books from the nltk databank***import** nltk**from** nltk.book **import *** |
|   | *** Introductory Examples for the NLTK Book ***Loading text1, …, text9 and sent1, …, sent9Type the name of the text or sentence to view it.Type: 'texts()' or 'sents()' to list the materials.text1: Moby Dick by Herman Melville 1851text2: Sense and Sensibility by Jane Austen 1811text3: The Book of Genesistext4: Inaugural Address Corpustext5: Chat Corpustext6: Monty Python and the Holy Grailtext7: Wall Street Journaltext8: Personals Corpustext9: The Man Who Was Thursday by G. K. Chesterton 1908 |

Check with text1 to see what they are:

| [13] | text1 |
|   | <Text: Moby Dick by Herman Melville 1851> |

or download using nltk.corpus.gutenberg.words() from Project Gutenberg of copyright clearance classic literature (Gutenberg [2024](#533412_2_En_12_Chapter.xhtml_CR6)). Let’s use this method to download *Moby Dick* (Melville [2006](#533412_2_En_12_Chapter.xhtml_CR8)).

| [14] | **import** nltk.corpus**from** nltk.text **import** Textmoby = Text(nltk.corpus.gutenberg.words( 'melville-moby_dick.txt' )) |

| [15] | moby |
|   | <Text: Moby Dick by Herman Melville 1851> |

Review the first 50 elements of *Moby Dick* text object to see whether they are tokenized.

| [16] | moby [1:50] |
|   | ['Moby', 'Dick', 'by', 'Herman', 'Melville', '1851', ']', 'ETYMOLOGY', '.', '(','Supplied', 'by', 'a', 'Late', 'Consumptive', 'Usher', 'to', 'a', 'Grammar', 'School',')', 'The', 'pale', 'Usher', '--', 'threadbare', 'in', 'coat', ',', 'heart', ',', 'body', ',', 'and','brain', ';', 'I', 'see', 'him', 'now', '.', 'He', 'was', 'ever', 'dusting', 'his', 'old', 'lexicons', 'and'] |

Use *collections* class and *ngrams()* method for bigram statistics to identify the top 20 most frequently bigrams occurred for the entire *Moby Dick* literature.

| [17] | **import** collections*# and get a list of all the bi-grams*Bigrams = ngrams(moby, 2)*# get the frequency of each bigram in our corpus*BigramFreq = collections.Counter(Bigrams)*# what are the 20 most popular ngrams in this corpus?*BigramFreq.most_common(20) |
|   | [((',', 'and'), 2607),(('of', 'the'), 1847),(("'", 's'), 1737),(('in', 'the'), 1120),((',', 'the'), 908),((';', 'and'), 853),(('to', 'the'), 712),(('.', 'But'), 596),((',', 'that'), 584),(('.', '"'), 557),((',', 'as'), 523),((',', 'I'), 461),((',', 'he'), 446),(('from', 'the'), 428),((',', 'in'), 402),(('of', 'his'), 371),(('the', 'whale'), 369),(('.', 'The'), 369),(('and', 'the'), 357),((';', 'but'), 340)] |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figf_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by eight chairs arranged in a circle, symbolizing a collaborative meeting. The word "WORKSHOP" is written below in bold letters. | **Workshop 2.3 N-grams Statistics with removal of unnecessary punctuations**The results are average and unsatisfactory. It is noted that *and*, *of the*, *s* and *in the* are the top 4 bigrams occurred in the entire Moby Dick literature. It is average since these bigrams are common English usage but original bigram statistics in simple sentences required to remove all punctuations by:1\. List out all punctuations required to remove.2\. Revise the above Python script to remove these punctuation symbols from the token list.3\. Generate a top 20 bigram summary for *Moby Dick* without punctuations.4\. Use sample method to generate (cleaned) bigram statistics from *Moby Dick, Adventures of* *Sherlock Holmes**, Sense and Sensibility, Book of Genesis, Inaugural Address Corpus, and Wall Street Journal*.5\. Verify results and comments of any pattern(s) found.6\. Try the same analysis for Trigram (N=3) and Quadrigram (N=4) to find any pattern(s). |

## 12.6 spaCy in NLP

### 12.6.1 What Is spaCy?

SpaCy (spaCy [2024](#533412_2_En_12_Chapter.xhtml_CR13)) is a free, open-source library for advanced NLP written in Python and Cython programming languages.

The library is published under an MIT license developed by Dr. Matthew Honnibal and Dr. Ines Montani, founders of the software company Explosion.

SpaCy is designed specifically for production use and build NLP applications to process large volumes of text (Altinok [2021](#533412_2_En_12_Chapter.xhtml_CR2); Srinivasa-Desikan [2018](#533412_2_En_12_Chapter.xhtml_CR15); Vasiliev [2020](#533412_2_En_12_Chapter.xhtml_CR16)) different from NLTK focused on teaching and learning perspective.

It also provides workflow pipelines for machine learning and deep learning tools that can integrate with common platforms such as PyTorch, MXNet, and TensorFlow with its machine learning library called *Thinc*. spaCy provides recurrent neural models such as convolution neural networks (CNN) by adopting Thinc for NLP implementation such as dependency parsing (DP), named entity recognition (NER), POS tagging and text classification, and other advanced NLP applications such as natural language understanding (NLU) systems, information retrieval (IR), information extraction (IE) systems, and question-and-answer chatbot systems.

A spaCy system architecture is shown in Fig. [12.1](#533412_2_En_12_Chapter.xhtml_Fig1), its major features support:

*   NLP-based statistical models for over 19 commonly used languages.

*   tokenization tools implementation for over 60 international languages.

*   NLP pipeline components include NER, POS Tagging, DP, text classification, and chatbot implementation.

*   integration with common Python platforms such as TensorFlow, PyTorch, and other high-level frameworks.

*   integration with the latest Transformer and BERT technologies.

*   user-friendly modular system packaging, evaluation, and deployment tools.

![](images/533412_2_En_12_Chapter/533412_2_En_12_Fig1_HTML.png)

Flowchart illustrating a machine learning project workflow. It starts with "Project Templates" from GitHub, which are cloned into a "Local Project" using spaCy. "Assets & Data" are added, followed by running the project. Outputs, labeled as "Training Results," are generated. These outputs can be pushed to or pulled from "Remote Storage." The final step is deploying to "Production," symbolized by a rocket icon.

Fig. 12.1

System architecture of spaCy

## 12.7 How to Install spaCy?

SpaCy can be installed in MacOS/OSX, MS Windows, and Linux platforms (spaCy [2024](#533412_2_En_12_Chapter.xhtml_CR13)) as per other Python-based development tools like NLTK.

spaCy.io provides a one-stop-process for users to select their own spaCy (1) language(s) as trained pipelines, (2) optimal target in system efficiency vs. accuracy for NLP applications development based a large dataset and lexical database, and (3) download appropriate APIs and modules to maximize efficiency under CPU and GPU hardware configuration. Figure [12.2](#533412_2_En_12_Chapter.xhtml_Fig2) shows a Windows-based PIP download environment using CUDA 11.3 GPU in English as trained pipelines and target for speed efficiency over accuracy.![](images/533412_2_En_12_Chapter/533412_2_En_12_Fig2_HTML.png)

The image shows a configuration interface for setting up a software environment. Options include selecting the operating system (macOS/OSX, Windows, Linux), platform (x86, ARM/M1), package manager (pip, conda, from source), and hardware (CPU, GPU with CUDA 11.3). Configuration options include virtual environment and model training. Language options for trained pipelines include Catalan, Chinese, Dutch, English, and others, with English selected. The pipeline can be optimized for efficiency or accuracy, with efficiency selected. Below the interface, command-line instructions are provided for installing Python packages using pip and downloading a language model with spaCy.

Fig. 12.2

Screenshot of spaCy configuration selection

## 12.8 Tokenization Using spaCy

Tokenization is an operation in NLP. spaCy provides an easy-to-use scheme to tokenize any text document into sentences like NLTK, and further tokenize sentences into words.

This section uses *Adventures_Holmes.txt* as example to demonstrate tokenization in spaCy.

*   **Step 1: Import** **spaCy** **module**

*   **Step 2: Load** **spaCy** **module "en_core_web_sm"**

| [18] | **import** spacy |

Use en_core_web_md-3.2.0 package for English pipeline optimized for CPU in the current platform with components include: tok2vec, tagger, parser, senter, ner, attribute_ruler, lemmatizer.

| [19] | nlp = spacy.load( "en_core_web_sm" ) |

*   **Step 3: Open and read text file "Adventures_Holmes.txt" into file_handler "fholmes"**

Note: Since text file already exists, skip the try-except module to save programming steps

| [20] | fholmes = open( "Adventures_Holmes.txt", "r", encoding="utf-8") |

*   **Step 4: Read Adventures of** **Sherlock Holmes**

Use read() method to read whole text document as a complex string object "holmes."

| [21] | holmes = fholmes.read()holmes |
|   | '\ufeffThe Adventures of Sherlock Holmes\n\nby Arthur Conan Doyle\n\n\nContents\n\n I. A Scandal in Bohemia\n II. The Red-Headed League\n III. A Case of Identity\n IV. The Boscombe Valley Mystery\n V. The Five Orange Pips\n VI. The Man with the Twisted Lip\n VII. The Adventure of the Blue Carbuncle\n VIII. The Adventure of the Speckled Band\n IX. The Adventure of the Engineer’s Thumb\n X. The Adventure of the Noble Bachelor\n XI. The Adventure of the Beryl Coronet\n XII. The Adventure of the Copper Beeches\n\n\n\n\nI. A SCANDAL IN BOHEMIA\n\n\nI.\n\nTo Sherlock Holmes she is always _the_ woman. I have seldom heard him\nmention her under any other name. In his eyes she eclipses and\npredominates the whole of her sex. It was not that he felt any emotion\nakin to love for Irene Adler. All emotions, and that one particularly,\nwere abhorrent to his cold, precise but admirably balanced mind. He\nwas, I take it, the most perfect reasoning and observing machine that\nthe world has seen, but as a lover he would have placed himself in a\nfalse position. … |

*   **Step 5: Replace all newline symbols**

Replace all newline characters "\n" into space characters.

| [22] | holmes = holmes.replace( "\n", " " ) |

*   **Step 6: Simple counting**

Review total number of characters in *The Adventures of* *Sherlock Holmes* and examine the result document.

| [23] | len (holmes) |
|   | 580632 |

| [24] | holmes |
|   | '\ufeffThe Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal in Bohemia II. The Red-Headed League III. A Case of Identity IV. The Boscombe Valley Mystery V. The Five Orange Pips VI. The Man with the Twisted Lip VII. The Adventure of the Blue Carbuncle VIII. The Adventure of the Speckled Band IX. The Adventure of the Engineer’s Thumb X. The Adventure of the Noble Bachelor XI. The Adventure of the Beryl Coronet XII. The Adventure of the Copper Beeches I. A SCANDAL IN BOHEMIA I. To Sherlock Holmes she is always _the_ woman. I have seldom heard him mention her under any other name. In his eyes she eclipses and predominates the whole of her sex. It was not that he felt any emotion akin to love for Irene Adler. All emotions, and that one particularly, were abhorrent to his cold, precise but admirably balanced mind. He was, I take it, the most perfect reasoning and observing machine that the world has seen, but as a lover he would have placed himself in a false position. … |

*   **Step 7: Invoke nlp() method in** **spaCy**

SpaCy nlp() method is an important Text Processing Pipeline to initialize nlp object (English in our case) for NLP processing such as tokenization. It will convert any text string object into an NLP object.

Study nlp() docstring to see how it works.

| [25] | nlp**?** |
|   | **Signature:**nlp**(**  text**:** Union**[**str**,** spacy**.**tokens**.**doc**.**Doc**],**  ***,**  disable**:** Iterable**[**str**] = [],**  component_cfg**:** Optional**[**Dict**[**str**,** Dict**[**str**,** Any**]]] = None,****) ->** spacy**.**tokens**.**doc**.**Doc**Type:** English**String form:** <spacy.lang.en.English object at 0x000001A70F4CCDD0>**File:** d:\anaconda3\envs\py311nlp\lib\site-packages\spacy\lang\en\__init__.py**Docstring:** <no docstring>**Class docstring:**A text-processing pipeline. Usually you'll load this once per process,and pass the instance around your application.… |

| [26] | holmes_doc = nlp(holmes) |

| [27] | holmes_doc |
|   | The Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal in Bohemia II. The Red-Headed League III. A Case of Identity IV. The Boscombe Valley Mystery V. The Five Orange Pips VI. The Man with the Twisted Lip VII. The Adventure of the Blue Carbuncle VIII. The Adventure of the Speckled Band IX. The Adventure of the Engineer’s Thumb X. The Adventure of the Noble Bachelor XI. The Adventure of the Beryl Coronet XII. The Adventure of the Copper Beeches I. A SCANDAL IN BOHEMIA I. To Sherlock Holmes she is always _the_ woman. I have seldom heard him mention her under any other name. In his eyes she eclipses and predominates the whole of her sex. It was not that he felt any emotion akin to love for Irene Adler. All emotions, and that one particularly, were abhorrent to his cold, precise but admirably balanced mind. He was, I take it, the most perfect reasoning and observing machine that the world has seen, but as a lover he would have placed himself in a false position. He never spoke of the softer passions, save with a gibe and a sneer. They were admirable things for the observer—excellent for drawing the veil from men’s motives and actions. But for the trained reasoner to admit such intrusions into his own delicate and finely adjusted temperament was to introduce a distracting factor which might throw a doubt upon all his mental results. Grit in a sensitive instrument, or a crack in one of his own high-power lenses, would not be more disturbing than a strong emotion in a nature such as his. And yet there was but one woman to him, and that woman was the late Irene Adler, of dubious and questionable memory.**…** |

*   **Step 8: Convert text document into sentence object**

SpaCy is practical for text document tokenization to convert text document object into (1) sentence objects and (2) tokens.

This example uses *for-in* statement to convert the whole Sherlock Holmes document into holmes_sentences.

| [28] | holmes_sentences = [sentence.text **for** sentence **in** holmes_doc.sents]holmes_sentences |
|   | ['\ufeffThe Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal in Bohemia II. ','The Red-Headed League III. ','A Case of Identity IV. ','The Boscombe Valley Mystery V. The Five Orange Pips VI. ','The Man with the Twisted Lip VII. ','The Adventure of the Blue Carbuncle VIII. ','The Adventure of the Speckled Band IX. ','The Adventure of the Engineer’s Thumb X. The Adventure of the Noble Bachelor XI. ','The Adventure of the Beryl Coronet XII. ','The Adventure of the Copper Beeches I. A SCANDAL IN BOHEMIA I. To Sherlock Holmes','she is always _the_ woman.', … |

Examine the structure of spaCy sentences and see what can be found.

| [29] | holmes_sentences? |
|   | **Type:** list**String form:** ['\ufeffThe Adventures of Sherlock Holmes by Arthur Conan Doyle Contents I. A Scandal <…> oduce our new eBooks, and how to subscribe to our email newsletter to hear about new eBooks.']**Length:** 6625**Docstring:**Built-in mutable sequence.If no argument is given, the constructor creates a new empty list.The argument must be an iterable if specified.Check how many sentences Adventures of Sherlock Holmes contains. |

Study the number of sentences contained in *The Adventures of* *Sherlock Holmes*.

| [30] | len (holmes_sentences) |
|   | 6625 |

List out sentence numbers 50th–59th to review.

| [31] | holmes_sentences[50:60] |
|   | ['“My dear Holmes,” said I, “this is too much.','You would certainly have been burned, had you lived a few centuries ago.','It is true that I had a country walk on Thursday and came home in a dreadful mess, but as I have changed my clothes I can’t imagine how you deduce it.','As to Mary Jane, she is incorrigible, and my wife has given her notice, but there, again, I fail to see how you work it out.” ','He chuckled to himself and rubbed his long, nervous hands together. ','“It is simplicity itself,” said he; “my eyes tell me that on the inside of your left shoe, just where the firelight strikes it, the leather is scored by six almost parallel cuts.','Obviously they have been caused by someone who has very carelessly scraped round the edges of the sole in order to remove crusted mud from it.','Hence, you see, my double deduction that you had been out in vile weather, and that you had a particularly malignant boot-slitting specimen of the London slavey.','As to your practice, if a gentleman walks into my rooms smelling of iodoform, with a black mark of nitrate of silver upon his right forefinger, and a bulge on the right side of his top-hat to show where he has secreted his stethoscope, I must be dull, indeed, if I do not pronounce him to be an active member of the medical profession.” ','I could not help laughing at the ease with which he explained his process of deduction.'] |

*   **Step 9: Directly tokenize text document**

Tokenize text document into word tokens by using “token” object in spaCy instead of text document object extraction into sentence list object. Study how it operates.

| [32] | holmes_words = [token.text **for** token **in** holmes_doc]holmes_words [130:180] |
|   | ['To', 'Sherlock', 'Holmes', 'she', 'is', 'always', '_', 'the', '_', 'woman', '.', 'I','have', 'seldom', 'heard', 'him', 'mention', 'her', 'under', 'any', 'other', 'name','.', 'In', 'his', 'eyes', 'she', 'eclipses', 'and', 'predominates', 'the', 'whole', 'of','her', 'sex', '.', 'It', 'was', 'not', 'that', 'he', 'felt', 'any', 'emotion', 'akin', 'to','love', 'for', 'Irene', 'Adler'] |

| [33] | holmes_words**?** |
|   | Type: listString form: ['\ufeffThe', 'Adventures', 'of', 'Sherlock', 'Holmes', ' ', 'by', 'Arthur', 'Conan', 'Doyle', '<…> ubscribe', 'to', 'our', 'email', 'newsletter', 'to', 'hear', 'about', 'new', 'eBooks', '.', ' ']Length: 133749Docstring:Built-in mutable sequence.If no argument is given, the constructor creates a new empty list.The argument must be an iterable if specified. |

| [34] | len (holmes_words) |
|   | 133749 |

| [35] | nltk_homles_tokens = nltk.word_tokenize(holmes) |

| [36] | nltk_homles_tokens [104:153] |
|   | ['To', 'Sherlock', 'Holmes', 'she', 'is', 'always', '_the_', 'woman', '.', 'I', 'have','seldom', 'heard', 'him', 'mention', 'her', 'under', 'any', 'other', 'name', '.', 'In','his', 'eyes', 'she', 'eclipses', 'and', 'predominates', 'the', 'whole', 'of', 'her', 'sex','.', 'It', 'was', 'not', 'that', 'he', 'felt', 'any', 'emotion', 'akin', 'to', 'love', 'for', 'Irene','Adler', '.'] |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figg_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a warm light. | According to the extracted tokens, they seem to be identical1\. Are they 100% identical?2\. What is/are the difference(s)?3\. Which one is better? |

| ![](images/533412_2_En_12_Chapter/533412_2_En_12_Figh_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, symbolizing a group meeting or discussion. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 2.4 SpaCy or** **NLTK** **- Which one is Faster?**In many applications, especially in AI and NLP applications, *speed* (i.e., efficiency) is one of the most important considerations because:1\. Many AI and NLP applications involve a huge data/database/databank for system training with a huge population size, e.g., Lexical database of English and Chinese. So, whether an NLP engine/application is fast enough in every NLP operation such as tokenization, tagging, POS tagging, and parsing is an important factor.2\. In many AI-based related NLP applications such as Deep Learning for real-time information extraction, it involves tedious network training and learning process, how efficient of every NLP operation is a critical process to decide whether NLP application can be used in real-world scenario.This workshop studies how efficient NLTK vs. spaCy in terms of text document Tokenization.To achieve this, integrate Python codes of NTLK/spaCy document tokenization with Timer object-time.1\. Implement tokenization codes in NTLK and spaCy to time tokenization time by using a time object, the following codes can be used as reference.2\. Examine time taken for Tokenization process of "Adventures_Holmes.txt" using NTLK vs. spaCy methods.3\. Which one is faster? or are they similar? Why?4\. How about Document→Text efficiency? Compare NTLK vs. spaCy on Doc→Text efficiency.Hint: Like spaCy, NLTK can also implement Document→Text by two simple codes:nltk_tokenizer = nltk.data.load("tokenizers/punkt/english.pickle")nltk_sentences = tokenizer.tokenize(holmes) # holmes is the text document string object |

| [37] | *# Sample code for Efficiency Performance of the NLP Engine***import** nltk # or spacy**import** timestart = time.time()*#**# YOUR NTLK or* *spaCy* *Tokenization* *codes**#*print( "Time taken: %s s" % (time.time() - start)) |
|   | Time taken: 0.0 s |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_13](https://doi.org/10.1007/978-981-96-3208-4_13)

# 13. Workshop#3: Part-of-Speech Tagging Using Natural Language Toolkit (Hour 5–6)

Raymond Lee^([1](#533412_2_En_13_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 13.1 Introduction

In Chap. [3](#533412_2_En_3_Chapter.xhtml), we studied basic concepts and theories related to Part-of-Speech (POS) and various POS tagging techniques. This workshop will explore how to implement POS tagging using NLTK by starting from a simple recap on tokenization techniques and two fundamental processes in word-level progressing: stemming and stop-word removal. There are two types of stemming techniques: Porter Stemmer and Snowball Stemmer that can be integrated with WordCloud commonly used in data visualization followed by the main theme of this workshop, and introduce PENN Treebank Tagset to create your own POS tagger.

Please ensure that the following Python packages are installed before starting the workshop:

*   Python (demo version 3.11.9)

*   NLTK (demo version 3.9.1)

*   matplotlib (demo version 3.9.2)

*   WordCloud (demo version 1.9.3)

*   svgling (demo version 0.5.0)

*   svgwrite (demo version 1.4.3)

*   scikit-learn (demo version 1.5.1)

*   spacy (demo version 3.4.4)

If these packages are not installed on PC/laptop, use pip install xxx command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_13_Chapter.xhtml_CR10)).

## 13.2 A Revisit on Tokenization with NLTK

Text sentences are divided into subunits first and map into vectors in most NLP tasks. These vectors are fed into a model to encode where output is sent to a downstream task for results. NLTK ([2024](#533412_2_En_13_Chapter.xhtml_CR9)) provides methods to divide text into subunits as tokenizers. Twitter sample corpus is extracted from NLTK to perform tokenization (Hardeniya et al. [2016](#533412_2_En_13_Chapter.xhtml_CR7); Kedia and Rasu [2020](#533412_2_En_13_Chapter.xhtml_CR8); Perkins [2014](#533412_2_En_13_Chapter.xhtml_CR11)) in procedures below (Albrechit et al. [2020](#533412_2_En_13_Chapter.xhtml_CR1); Antic [2021](#533412_2_En_13_Chapter.xhtml_CR2), Bird et al. [2009](#533412_2_En_13_Chapter.xhtml_CR4)):

1.  1.

    Import NLTK package

2.  2.

    Import twitter sample data

3.  3.

    List out fields

4.  4.

    Get Twitter string list

5.  5.

    List out first 15 Twitters

6.  6.

    Tokenize the twitter

Let’s start with the import of NLTK package and download twitter samples provided by NLTK platform.

| [1] | *# Import* *NLTK***import** nltk*# Download twitter_samples**# nltk.download('twitter_samples')* |

Import twitter samples dataset as *twtr* and check file id using *fileids()* method:

| [2] | *# Import twitter samples from NTLK corpus (twtr)***from** nltk.corpus **import** twitter_samples **as** twtr |

| [3] | *# Display Field IDs*twtr.fileids() |
|   | ['negative_tweets.json','positive_tweets.json', 'tweets.20150430-23406.json'] |

Review first 5 twitter messages:

| [4] | *# Assign sample twitters (stwtr)*stwtr = twtr.strings('tweets.20150430-223406.json') |

| [5] | *# Display the first 5 sample twitters*stwtr[:5] |
|   | ['RT @KirkKus: Indirect cost of the UK being in the EU is estimated to be costing Britain £170 billion per year! #BetterOffOut #UKIP','VIDEO: Sturgeon on post-election deals [http://​t.​co/​BTJwrpbmOY](http://t.co/BTJwrpbmOY)','RT @LabourEoin: The economy was growing 3 times faster on the day David Cameron became Prime Minister than it is today.. #BBCqt [http://​t.​co](http://t.co)…','RT @GregLauder: the UKIP east lothian candidate looks about 16 and still has an msn addy [http://​t.​co/​7eIU0c5Fm1](http://t.co/7eIU0c5Fm1)',"RT @thesundaypeople: UKIP's housing spokesman rakes in £800k in housing benefit from migrants. [http://​t.​co/​GVwb9Rcb4w](http://t.co/GVwb9Rcb4w) [http://​t.​co/​c1AZxcLh…](http://t.co/c1AZxcLh%25E2%2580%25A6)"] |

Import word_tokenize method from NLTK, name as *w_tok* to perform tokenization on 5th twitter message:

| [6] | *# Import* *NLTK* *word tokenizer*from nltk.tokenize import word_tokenize as w_tok |

| [7] | *# tokenize stwtr[4]*w_tok(stwtr[4]) |
|   | ['RT', '@', 'thesundaypeople', ':', 'UKIP', "'s", 'housing', 'spokesman', 'rakes','in', '£800k', 'in', 'housing', 'benefit', 'from', 'migrants', '.', 'http', ':', //t.co/GVwb9Rcb4w', 'http', ':', '//t.co/c1AZxcLh…'] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | NLTK offers tokenization for punctuation and spaces *wordpunct_tokenize*. Let’s use the 5th twitter message to see how it works. |

| [8] | **from** nltk.tokenize **import** wordpunct_tokenize **as** wp_tokwp_tok(stwtr[4]) |
|   | ['RT', '@', 'thesundaypeople', ':', 'UKIP', "'", 's', 'housing', 'spokesman', 'rakes','in', '£', '800k', 'in', 'housing', 'benefit', 'from', 'migrants', '.', 'http', '://', 't', '.','co', '/', 'GVwb9Rcb4w', 'http', '://', 't', '.', 'co', '/', 'c1AZxcLh', '…'] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figb_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | It can also tokenize words between hyphens and other punctuations. Further, NLTK‘s regular expression (RegEx) tokenizer can build custom tokenizers: |

| [9] | *# Import the RegEx tokenizer*from nltk import regexp_tokenize as rx_tokrx_pattern1 = '\w+'rx_tok(stwtr[4],rx_pattern1) |
|   | ['RT', 'thesundaypeople', 'UKIP', 's', 'housing', 'spokesman', 'rakes', 'in', '800k','in', 'housing', 'benefit', 'from', 'migrants', 'http', 't', 'co', 'GVwb9Rcb4w','http', 't', 'co', 'c1AZxcLh'] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, representing the concept of an idea or innovation. The bulb is lit, emitting a bright light. | A simple regular expression filtered out words with alphanumeric characters only, but not punctuations in previous code. Another regular expression can detect and filter out both words containing alphanumeric characters and punctuation marks in the following code: |

| [10] | *# Create Rx pattern2 and perform the RX tokenize again*rx_pattern2 = '\w+&#124;[!,\-,]'rx_tok(stwtr[4],rx_pattern2) |
|   | ['RT', 'thesundaypeople', 'UKIP', 's', 'housing', 'spokesman', 'rakes', 'in', '800k','in', 'housing', 'benefit', 'from', 'migrants', 'http', 't', 'co', 'GVwb9Rcb4w', 'http', 't', 'co', 'c1AZxcLh'] |

## 13.3 Stemming Using NLTK

After tokenization has sentences divided into words, stemming is a procedure to unify words and extract the root, base form of each word, e.g., stemming of word *compute* is shown in Fig. [13.1](#533412_2_En_13_Chapter.xhtml_Fig1).![](images/533412_2_En_13_Chapter/533412_2_En_13_Fig1_HTML.png)

Diagram illustrating a stemmer algorithm process. Three blue circles labeled "Computing," "Computerize," and "Computer" have arrows pointing to a green square labeled "Stemmer Algorithm." An arrow from the green square points to a green rectangle labeled "Compute." The diagram shows how different word forms are reduced to a common base form using the algorithm.

Fig. 13.1

Stemming of Compute

### 13.3.1 What Is Stemming?

Stemming usually removes prefixes or suffixes such as *-er*, *-ion*, *-ization* from words to extract the base or root form of a word, e.g., computers, computation, and computerization. Although these words are spelled differently but share identical concepts related to compute, so compute is the stem of these words.

### 13.3.2 Why Stemming?

It is needless to extract every single word in a document but only the concept or notion they represent such as information extraction and topic summarization in NLP applications. It can save computational capacity and preserve the overall meaning of the passage. The stemming technique is to extract the overall meaning or words’ base form instead of distinct words.

Let’s look at how to perform stemming on text data.

### 13.3.3 How to Perform Stemming?

NLTK provides a practical solution to implement stemming without sophisticated programming. Let’s try two commonly used methods (1) Porter Stemmer and (2) Snowball Stemmer in NLP.

#### 13.3.3.1 Porter Stemmer

*Porter Stemmer* is the earliest stemming technique used in 1980s, its key procedure is to remove words common endings and parse into generic forms. This method is simple and used in many NLP applications effectively.

Import Porter Stemmer from NLTK library:

| [11] | *# Import PorterStemmer as p_stem***from** nltk.stem.porter **import** PorterStemmer **as** p_stem |

Try to stem words like *computer*.

| [12] | p_stem().stem("computer") |
|   | 'comput' |
| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, representing an idea or innovation. The bulb has a metallic screw base. | *PorterStemmer* simply removes suffix *-er* when processing *computer* to acquire *compute* which is incorrect. Hence this stemmer is basic. |

Next, try to stem *dogs* to see what happens.

| [13] | p_stem().stem("dogs") |
|   | 'dog' |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Fige_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is illuminated, suggesting brightness and creativity. | For the above code, *dogs* are converted from plural to singular, remove suffix *-s* and convert to *dog* |

Let’s try more, say *traditional*.

| [14] | p_stem().stem("traditional") |
|   | 'tradit' |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figf_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Stemmer may output an invalid word when dealing with special words, e.g., tradit is acquired if suffix *-ional* is removed. *Tradit* is not a word in English, it is a root form. |

Let’s work on words in plural form. There are 26 words extracted from a to z in plural form to perform PorterStemming:

| [15] | *# Define some plural words*w_plu = ['apes','bags','computers','dogs','egos','frescoes','generous','hats','igloos','jungles', 'kites','learners','mice','natives','openings','photos','queries','rats','scenes', 'trees','utensils','veins','wells','xylophones','yoyos','zens'] |

| [16] | **from** nltk.stem.porter **import** PorterStemmer **as** p_stemw_sgl = [p_stem().stem(wplu) **for** wplu **in** w_plu]print(' '.join(w_sgl)) |
|   | ape bag comput dog ego fresco gener hat igloo jungl kite learner mice nativ open photo queri rat scene tree utensil vein well xylophon yoyo zen |
| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figg_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, casting a bright light. | Porter stemming will remove suffixes *-s* or *-es* to extract root form, that may result in single form such as *apes*, *bags*, *dogs*, etc. but in some cases, it will generate non-English words such as *gener*, *jungl* and *queri*. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figh_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, suggesting a meeting or collaborative environment. The word "WORKSHOP" is written below in bold letters. The design is primarily blue and white. | **Workshop 3.1 Try to stem a paragraph from The Adventures of Sherlock Holmes**1\. Read Adventures_Holmes.txt *text file from The Adventures of Sherlock Holmes* (Doyle [2019](#533412_2_En_13_Chapter.xhtml_CR5); Gutenberg [2024](#533412_2_En_13_Chapter.xhtml_CR6)).2\. Save contents into a string object "holmes_doc."3\. Extract a paragraph and tokenize it.4\. Use porter stemming and output a list of stemmed words. |

#### 13.3.3.2 Snowball Stemmer

*Snowball Stemmer* provides improvement in stemming results as compared with Porter Stemmer and provides multi-language stemming solution. One can check languages using languages() method. Import from NLTK package to invoke Snowball Stemmer:

| [17] | *# Import* *Snowball Stemmer* *as s_stem***from** nltk.stem.snowball **import** SnowballStemmer **as** s_stem |

Review what languages Snowball Stemmer can support:

| [18] | *# Display the s_stem language set*print(s_stem.languages) |
|   | ('arabic', 'danish', 'dutch', 'english', 'finnish', 'french', 'german', 'hungarian', 'italian', 'norwegian', 'porter', 'portuguese', 'romanian', 'russian', 'spanish', 'swedish') |

Snowball Stemmer provides a variety of solutions in commonly used languages from Arabic to Swedish.

| [19] | *# Import* *Snowball Stemmer* *as s_stem and assign to English language***from** nltk.stem.snowball **import** SnowballStemmer **as** s_stems_stem_ENG = s_stem(language="english") |

Use same list of plural words (w_plu) to check how it works in Snowball Stemmer for comparison:

| [20] | *# Display the list of plural words*w_plu |
|   | ['apes', 'bags', 'computers', 'dogs', 'egos', 'frescoes', 'generous', 'hats','igloos', 'jungles', 'kites', 'learners', 'mice', 'natives', 'openings', 'photos','queries', 'rats', 'scenes', 'trees', 'utensils', 'veins', 'wells', 'xylophones','yoyos', 'zens'] |

| [21] | *# Apply* *Snowball Stemmer* *onto the plural words*sgls = [s_stem_ENG.stem(wplu) for wplu in w_plu]print(' '.join(sgls)) |
|   | Ape bag comput dog ego fresco generous hat igloo jungl kite learner mice nativ open photo queri rat scene tree utensil vein well xylophon yoyo zen |

Try to compare with previous stemmer. What are the differences?

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figi_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. Snowball Stemmer achieved similar results as porter Stemmer in most cases except in *generously* where snowball stemmer came up with a meaningful root form *generous* instead of *gener* in porter stemmer.2\. Try some plural words to compare performance between porter Stemmer vs snowball stemmer. |

## 13.4 Stop-Words Removal with NLTK

### 13.4.1 What Are Stop-Words?

There are input words and utterances to filter out impractical stop-words in NLP preprocessing such as *a*, *is*, *the*, *of*, etc.

NLTK already provides a built-in stop-words package for this function. Let’s see how it works.

### 13.4.2 NLTK Stop-Words List

Import stop-words module and call stopwords.words() method to list out all stop-words in English.

| [22] | *# Import* *NLTK* *stop-words as wstops*from nltk.corpus import stopwords as wstopsprint(wstops.words('english')) |
|   | ['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're", "you've", "you'll", "you'd", 'your', 'yours', 'yourself', 'yourselves', 'he', 'him', 'his', 'himself', 'she', "she's", 'her', 'hers', 'herself', 'it', "it's", 'its', 'itself', 'they', 'them', 'their', 'theirs', 'themselves', 'what', 'which', 'who', 'whom', 'this', 'that', "that'll", 'these', 'those', 'am', 'is', 'are', 'was', 'were', 'be', 'been', 'being', 'have', 'has', 'had', 'having', 'do', 'does', 'did', 'doing', 'a', 'an', 'the', 'and', 'but', 'if', 'or', 'because', 'as', 'until', 'while', 'of', 'at', 'by', 'for', 'with', 'about', 'against', 'between', 'into', 'through', 'during', 'before', 'after', 'above', 'below', 'to', 'from', 'up', 'down', 'in', 'out', 'on', 'off', 'over', 'under', 'again', 'further', 'then', 'once', 'here', 'there', 'when', 'where', 'why', 'how', 'all', 'any', 'both', 'each', 'few', 'more', 'most', 'other', 'some', 'such', 'no', 'nor', 'not', 'only', 'own', 'same', 'so', 'than', 'too', 'very', 's', 't', 'can', 'will', 'just', 'don', "don't", 'should', "should've", 'now', 'd', 'll', 'm', 'o', 're', 've', 'y', 'ain', 'aren', "aren't", 'couldn', "couldn't", 'didn', "didn't", 'doesn', "doesn't", 'hadn', "hadn't", 'hasn', "hasn't", 'haven', "haven't", 'isn', "isn't", 'ma', 'mightn', "mightn't", 'mustn', "mustn't", 'needn', "needn't", 'shan', "shan't", 'shouldn', "shouldn't", 'wasn', "wasn't", 'weren', "weren't", 'won', "won't", 'wouldn', "wouldn't"] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figj_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | 1\. Stop-words corpus size is not large.2\. All stop-words are commonly used in many documents. They affect storage and system efficiency in NLP applications if they are not removed.3\. This stop-word corpus is incomplete and subjective. There may be words considered as stop-words not included in this databank. |

Use *stopwords.fileids()* function to review how many languages library of stop-words NLTK contains.

| [23] | *# Import* *NLTK* *stop-words as wstops and display the FILE_IDs***from** nltk.corpus **import** stopwords **as** wstopsprint(wstops.fileids()) |
|   | ['arabic', 'azerbaijani', 'basque', 'bengali', 'catalan', 'chinese', 'danish', 'dutch', 'english', 'finnish', 'french', 'german', 'greek', 'hebrew', 'hinglish', 'hungarian', 'indonesian', 'italian', 'kazakh', 'nepali', 'norwegian', 'portuguese', 'romanian', 'russian', 'slovene', 'spanish', 'swedish', 'tajik', 'turkish'] |

### 13.4.3 Try Some Texts

The above list shows all stop-words. Let’s use a simple utterance:

| [24] | *# Import* *NLTK* *stop-words as wstops***from** nltk.corpus **import** stopwords **as** wstopswstops_ENG = wstops.words('english')utterance = "Try to test for the stop word remove function to see how it works."utterance_clean =[w for w in utterance.split()if w not in wstops_ENG] |

Review results:

| [25] | # Display the cleaned utteranceutterance_clean |
|   | ['Try', 'test', 'stop', 'word', 'remove', 'function', 'see', 'works.'] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figk_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | 1\. All commonly used stop-words such as *to*, *for*, *the*, *it,* are removed as shown in the example.2\. It has little effect on the overall meaning of the utterance.3\. It requires the same computational time and effort. |

The following example uses *Hamlet* from *The Complete Works of Shakespeare* to demonstrate how stop-words are removed from text processing in NLP.

| [26] | *# Import the Gutenberg library from* *NLTK***from** nltk.corpus **import** gutenberg **as** gubhamlet = gub.words('shakespeare-hamlet.txt')hamlet_clean = [w **for** w **in** hamlet **if** w **not in** wstops_ENG] |

| [27] | len(hamlet_clean)*100.0/len(hamlet) |
|   | 69.26124197002142 |
| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figl_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. There is no text or linked content in the image. | This classic literature contains deactivated words. Nevertheless, these stop-words are unmeaningful in many NLP tasks that may affect results, so most of them are removed during preprocessing |

### 13.4.4 Create your Own Stop-Words

Stop-word corpus can extract a list of strings that can add any stop-words with simple *append()* function, but it is advisable to create a new stop-word library object name to begin.

*   **Step 1: Create own stop-word library list.**

*   **Step 2: Check object type and just see it has a simple list**

| [28] | My_sws = wstops.words('english') |

| [29] | My_sws**?** |
|   | **Type:** list**String form:** ['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're", "you've", "you'll" <…> houldn', "shouldn't", 'wasn', "wasn't", 'weren', "weren't", 'won', "won't", 'wouldn', "wouldn't"]**Length:** 179**Docstring:**Built-in mutable sequence.If no argument is given, the constructor creates a new empty list.The argument must be an iterable if specified. |

*   **Step 3: Study stop-word list**

*   **Step 4: Add new stop-word "sampleSW" using append()**

| [30] | My_sws |
|   | ['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're", "you've","you'll", "you'd", 'your', 'yours', 'yourself', 'yourselves', 'he', 'him', 'his', 'himself', 'she', "she's", 'her', 'hers', 'herself', 'it', "it's", 'its', 'itself', 'they', 'them','their', 'theirs', 'themselves', 'what', 'which', 'who', 'whom', … |

| [31] | My_sws.append('sampleSW')My_sws[160:] |
|   | ['ma', 'mightn', "mightn't", 'mustn', "mustn't", 'needn', "needn't", 'shan',"shan't", 'shouldn', "shouldn't", 'wasn', "wasn't", 'weren', "weren't", 'won',"won't", 'wouldn', "wouldn't", 'sampleSW'] |

Try this to see how it works.

| [32] | *# Import word_tokenize as w_tok***from** nltk.tokenize **import** word_tokenize **as** w_tok*# Create the sample utterance*utterance = "This is a sample utterance which consits of eg as stop word sampleSW."*# Tokenize the utterance*utt_toks = w_tok(utterance)*# Stop word removal*utt_nosw = [w **for** w **in** utt_toks **if no**t w **in** My_sws]*# Display utterance without My stopwords*print(utt_nosw) |
|   | ['This', 'sample', 'utterance', 'consits', 'eg', 'stop', 'word', '.'] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figm_HTML.gif)Icon depicting a workshop setting, featuring a central figure in a suit surrounded by eight chairs arranged in a circle. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 3.2 Stop-word Filtering on The Adventures of Sherlock Holmes**Use stop-word filtering technique for *The Adventures of Sherlock Holmes*:1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Use stop-word technique just learnt to tokenize holmes_doc.4\. Generate a list of word tokens with stop-words removed.5\. Check any 3 possible stop-words to add into own stop-word list.6\. Regenerate a new token list with additional stop-word removed. |

## 13.5 Text Analysis with NLTK

When text data has been processed and tokenized, basic analysis is required to calculate words or tokens, their distribution and usage frequency in NLP tasks. This allows understanding of main contents and topics accuracy in the document. Import a sample web text (Firefox.txt) from NLTK library.

| [33] | *# Import webtext as wbtxt***from** nltk.corpus **import** webtext **as** wbtxt*# Create sample webtext*wbtxt_s = wbtxt.sents('firefox.txt')wbtxt_w = wbtxt.words('firefox.txt')*# Display total nos of webtext sentences in firefox.txt*len(wbtxt_s) |
|   | 1144 |

Review the number of words as well.

| [34] | *# Display total nos of webtext words in firefox.txt*len(wbtxt_w) |
|   | 102457 |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Fign_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | FireFox.Txt contains sample texts extracted from the Firefox discussion forum to serve as a useful dataset for basic text-level analysis in NLP. |

It can also obtain vocabulary size by passing through a set as shown in the following code:

| [35] | *# Define vocabulary object (vocab)*vocab = set(wbtxt_w)*# Display the size of Vocab*len(vocab) |
|   | 8296 |

*nltk.FreqDist()* function is used to generate words frequency distribution occurred in the whole text as shown:

| [36] | *# Define Frequency Distribution object*fdist = nltk.FreqDist(wbtxt_w) |

| [37] | sorted(fdist, key=fdist.__getitem__,reverse=**True**)[0:30] |
|   | ['.', 'in', 'to', '"', 'the', "'", 'not', '-', 'when', 'on', 'a', 'is', 't', 'and', 'of', '(', 'page','for', 'with', ')', 'window', 'Firefox', 'does', 'from', 'open', ':', 'menu', 'should','bar', 'tab'] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figo_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | The above code generates the top 30 frequently used words and punctuations in the whole text. *In*, *to* and *the* are top 3 on the list like other literatures as Firefox.Txt text is the collection of users’ discussion messages and contents about Firefox browser like conversations. |

To exclude stop-words such as *the,* and *not*, use the following code to see f words frequency distribution longer than 3.

| [38] | *# Import Matplotlib pyplot object***import** matplotlib.pyplot **as** pypltpyplt.figure(figsize=(20, 8))lwords = dict([(k,v) **for** k,v **in** fdist.items() **if** len(k)>3])fdist = nltk.FreqDist(lwords)fdist.plot(50,cumulative=**False**) |
|   | ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figp_HTML.gif)A line graph showing the distribution of counts across various samples. The x-axis is labeled "Samples" and includes names like "john," "jane," and "mary." The y-axis is labeled "Counts," ranging from 0 to 1200\. The line starts high at "john" with over 1200 counts and gradually decreases across the samples, indicating a downward trend. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figq_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Exclude stop-words such as *the*, *and*, *is*, *and* create a tuple dictionary to record words frequency. Visualize and transform them into an NLTK frequency distribution graph based on this dictionary as shown above |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figr_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by eight chairs arranged in a circle, symbolizing a group discussion or meeting. The word "WORKSHOP" is written below the image in bold letters. The design is in blue and white. | **Workshop 3.3** **Text Analysis** **on The Adventures of Sherlock Holmes**1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Use stop-word technique from tokenize holmes_doc.4\. Generate a word tokens list with stop-words removed.5\. Use the technique learnt to plot the first 30 frequently occurred words from this literature.6\. Identify any special pattern related to word distribution. If not, try the first 50 ranking words. |

## 13.6 Integration with WordCloud

### 13.6.1 What Is WordCloud?

Wordcloud, also known as tag cloud, is a data visualization method commonly used in many web statistics and data analysis scenarios. It is a graphical representation of all words and keywords in sizes and colors. A word has the largest and bold in word cloud means it occurs frequently in the text (dataset), as illustrated in Fig. [13.2](#533412_2_En_13_Chapter.xhtml_Fig2).![](images/533412_2_En_13_Chapter/533412_2_En_13_Fig2_HTML.png)

Word cloud centered around "artificial intelligence" in large, bold text. Surrounding words include "technology," "communication," "cyberspace," "robot," "data," "cyborg," "mind," and "future," reflecting themes related to AI and digital innovation. The words vary in size and color, indicating their relevance and frequency.

Fig. 13.2

A sample WordCloud (Tuchong [2024](#533412_2_En_13_Chapter.xhtml_CR15))

To generate frequency distribution of all words that occur in a text document, the most natural way is to generate statistics in a WordCloud.

Python provides a built-in WordCloud package "WordCloud."

It can obtain an intuitive visualization of words used in the text from the frequency distribution.

Install WordCloud package first using the *pip install* command:*pip install WordCloud*Once WordCloud package is installed, import WordCloud package using import command and invoke the frequency generator with *generate_from frequencies() method*:

| [39] | *# Import* *WordCloud* *as wCloud***from** wordcloud **import** WordCloud **as** wCloud |

| [40] | wcld = wCloud().generate_from_frequencies(fdist) |

| [41] | **Import** matplotlib.pyplot **as** pypltpyplt.figure(figsize=(20, 8))pyplt.imshow(wcld, interpolation="bilinear")pyplt.axis("off")pyplt.show() |
|   | ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figs_HTML.gif)A word cloud featuring terms related to web browsing and browser functionality. Prominent words include "Firefox," "page," "window," "open," "menu," "when," "does," "with," and "should." Smaller words include "bookmark," "crash," "dialog," "tabs," and "download," indicating common topics or issues associated with browser use. The words vary in size and color, with larger words representing more frequent mentions. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figt_HTML.gif)Icon depicting a workshop setting with a central figure in a suit surrounded by eight chairs, arranged in a circular pattern. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 3.4** **WordCloud** **for The Adventures of Sherlock Holmes**1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Use stop-word technique from tokenize holmes_doc.4\. Generate word tokens list with stop-words removed.5\. Extract the top 100 frequent words that occurred from this literature.6\. Generate WordCloud for this literature. |

## 13.7 POS Tagging with NLTK

The earlier part of this workshop had studied several NLP preprocessing tasks: tokenization, stemming, stop-word removal, word distribution in text corpus, and data visualization using WordCloud. This section will explore POS tagging in NLTK.

### 13.7.1 What Is POS Tagging?

POS refers to the process of classifying words in a sentence/utterance into specific syntactic or grammatical functions.

There are nine major POS in English: Nouns, Pronouns, Adjectives, Verbs, Prepositions, Adverbs, Determiners, Conjunctions and Interjections. POS tagging is to assign POS tags into each word token in the sentence/utterance.

NTLK supports commonly used tagset such as PENN Treebank (Treebank [2024](#533412_2_En_13_Chapter.xhtml_CR14)) and Brown Corpus to create own tags used for specific NLP applications.

### 13.7.2 Universal POS Tagset

A tagset consists of 12 universal POS categories and is constructed to facilitate future requirements for unsupervised induction of syntactic structure. When combined with original treebank data, this universal tagset and mapping produce a dataset consisting of common POS in 22 languages (Albrechit et al. [2020](#533412_2_En_13_Chapter.xhtml_CR1); Antic [2021](#533412_2_En_13_Chapter.xhtml_CR2), Bird et al. [2009](#533412_2_En_13_Chapter.xhtml_CR4)).

Table [13.1](#533412_2_En_13_Chapter.xhtml_Tab1) shows a table of universal POS tagset in English.Table 13.1

Table of Universal POS Tagset in English

| Tag | Meaning | English Examples |
| --- | --- | --- |
| ADJ | adjective | *new, good, high, special, big, local* |
| ADP | adposition | *on, of, at, with, by, into, under* |
| ADV | adverb | *really, already, still, early, now* |
| CONJ | conjunction | *and, or, but, if, while, although* |
| DET | determiner, *article* | *the, a, some, most, every, no, which* |
| NOUN | noun | *year, home, costs, time, Africa* |
| NUM | numeral | *twenty-four, fourth, 1991, 14:24* |
| PRT | particle | *at, on, out, over, per, that, up, with* |
| PRON | pronoun | *he, their, her, its, my, I, us* |
| VERB | verb | *is, say, told, given, playing, would* |
| . | punctuation marks | *. , ; !* |
| x | other | *ersatz, esprit, dunno, qr8, university* |

### 13.7.3 PENN Treebank Tagset (English & Chinese)

English PENN Treebank Tagset is used with English corpora developed by Prof. Helmut Schmid in TC project at the Institute for Computational Linguistics of the University of Stuttgart (TreeBank [2024](#533412_2_En_13_Chapter.xhtml_CR14)). Table [13.2](#533412_2_En_13_Chapter.xhtml_Tab2) shows an original 45 used PENN Treebank Tagset.Table 13.2

Original 45 used PENN Treebank Tagset

| No | POS Tag | Description | Example | No | POS Tag | Description | Example |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | CC | coordinating conjunction | and, but, or | 24 | SYM | Symbol | $ / [ = * |
| 2 | CD | cardinal number | 1, third | 25 | TO | infinitive ‘to’ | to |
| 3 | DT | determiner | a, the | 26 | UH | interjection | haha, oops |
| 4 | EX | existential there | there is | 27 | VB | verb - base form | drink |
| 5 | FW | foreign word | les | 28 | VBD | verb - past tense | drank |
| 6 | IN | preposition, sub-conj | in, of, by, like | 29 | VBG | verb - gerund | drinking |
| 7 | JJ | adjective | big, wide, green | 30 | VBN | verb - past participle | drunk |
| 8 | JJR | adjective, comparative | bigger, wider, greener | 31 | VBP | verb - non-3sg pres | drink |
| 9 | JJS | adjective, superlative | biggest, wildest, greenest | 32 | VBZ | verb - 3sg pres | drinks |
| 10 | LS | list marker | 1), One, i | 33 | WDT | wh-determiner | which, that |
| 11 | MD | modal | can, could, shall, will | 34 | WP | wh-pronoun | who, what |
| 12 | NN | noun, singular or mass | table, shop | 35 | WP$ | possessive wh-pronoun | whose, those |
| 13 | NNS | noun plural | tables, shops | 36 | WRB | wh-abverb | where, when, how |
| 14 | NNP | proper noun, singular | Samsung | 37 | # | # | # |
| 15 | NNPS | proper noun, plural | Vikings | 38 | $ | $ | $ |
| 16 | PDT | predeterminer | all/both the students | 39 | " | Left quotation | ‘ “ |
| 17 | POS | possessive ending | friend’s | 40 | `` | right quotation | ‘ “ |
| 18 | PP | personal pronoun | I, he, it, you | 41 | ( | Opening brackets | ( { |
| 19 | PPZ | possessive pronoun | my, his, your, one's | 42 | ) | Closing brackets | ) } |
| 20 | RB | adverb | however, quickly, here | 43 | , | Comma | , |
| 21 | RBR | adverb, comparative | better, quicker | 44 | : | Sent-final punc | . ! ? |
| 22 | RBS | adverb, superlative | best, quickest | 45 | : | Mid-sentence punc | : ; … - |
| 23 | RP | particle | of, up (e.g. give up) |   |   |   |   |

A recent version of this English POS Tagset can be found at Sketchengine.eu (Sketchengine [2024a](#533412_2_En_13_Chapter.xhtml_CR12)), and Chinese POS Tagset (Sketchengine [2024b](#533412_2_En_13_Chapter.xhtml_CR13)).

NLTK provides direct mapping from tagged corpus such as Brown Corpus (NLTK [2024](#533412_2_En_13_Chapter.xhtml_CR9)) to universal tags for implementation, e.g., tags VBD (for past tense verb) and VB (for base form verb) map to VERB only in universal tag set.

| [42] | *# Import Brown Corpus as bwn***from** nltk.corpus **import** brown **as** bwn |

| [43] | bwn.tagged_words()[0:30] |
|   | [('The', 'AT'), ('Fulton', 'NP-TL'), ('County', 'NN-TL'), ('Grand', 'JJ-TL'),('Jury', 'NN-TL'), ('said', 'VBD'), ('Friday', 'NR'), ('an', 'AT'),('investigation', 'NN'), ('of', 'IN'), ("Atlanta's", 'NP$'), ('recent', 'JJ'),('primary', 'NN'), ('election', 'NN'), ('produced', 'VBD'), ('``', '``'),('no', 'AT'), ('evidence', 'NN'), ("''", "''"), ('that', 'CS'), ('any', 'DTI'),('irregularities', 'NNS'), ('took', 'VBD'), ('place', 'NN'), ('.', '.'), ('The', 'AT'),('jury', 'NN'), ('further', 'RBR'), ('said', 'VBD'), ('in', 'IN')] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figu_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | *Fulton* is tagged as NP-TL in example code above, a *proper noun (NP)* appears in a title (TL) context in Brown corpus that mapped to *noun* in universal tag set. These sub-categories are to be considered instead of generalized universal tags in NLP application |

### 13.7.4 Applications of POS Tagging

POS tagging is commonly used in many NLP applications ranging from IE and NER to sentiment analysis and question-&-answering systems.

Try the following and see how it works:

| [44] | *# Import word_tokenize and pos_tag as w_tok and p_tag***from** nltk.tokenize **import** word_tokenize **as** w_tok**from** nltk **import** pos_tag **as** p_tag*# Create and tokenizer two sample utterances utt1 and utt2*utt1 = w_tok("Give me a call")utt2 = w_tok("Call me later") |

Review these two utterances’ POS tags:

| [45] | p_tag(utt1, tagset="universal" ) |
|   | [('Give', 'VERB'), ('me', 'PRON'), ('a', 'DET'), ('call', 'NOUN')] |

| [46] | p_tag(utt2, tagset="universal" ) |
|   | [('Call', 'VERB'), ('me', 'PRON'), ('later', 'ADV')] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figv_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. The word *call* is a noun in text 1 and a verb in text 2.2\. POS tagging is used to identify a person, a place, or a location, based on the tags in NER.3\. NLTK also provides a classifier to identify such entities in text as shown in the following code: |

| [47] | utt_untag = w_tok("My dad was born in South America")utt_untag |
|   | ['My', 'dad', 'was', 'born', 'in', 'South', 'America'] |

| [48] | utt_tagged = p_tag(utt_untag)utt_tagged |
|   | [('My', 'PRP$'),('dad', 'NN'),('was', 'VBD'),('born', 'VBN'),('in', 'IN'),('South', 'NNP'),('America', 'NNP')] |

| [49] | *# Import svgling package***import** svgling*# Import* *NLTK**.ne_chunk as chunk***from** nltk **import** ne_chunk **as** chunk*# Display POS Tags chunk*chunk(utt_tagged) |
|   | ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figw_HTML.gif)A syntactic tree diagram representing the sentence "My dad was born in South America." The structure shows "S" as the root, branching into "My" (PRP$), "dad" (NN), "was" (VBD), "born" (VBN), "in" (IN), and "GPE" for "South America," which further branches into "South" (NNP) and "America" (NNP). |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figx_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | NLTK chunk() function is applied to NER to identify the chunker South America as a geopolitical entity (GPE) in this example. So far, there are examples using NLTK’s built-in taggers. The next section will look at how to develop own POS tagger |

| [50] | *# Try another example*utt_tok = w_tok("Can you please buy me Haagen-Dazs Icecream? It's $30.8.")print("Tokens are: ", utt_tok) |
|   | Tokens are: ['Can', 'you', 'please', 'buy', 'me', 'Haagen-Dazs', 'Icecream', '?', 'It', "'s", '$', '30.8', '.'] |

| [51] | utt_tagged = p_tag(utt_tok)chunk(utt_tagged) |
|   | ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figy_HTML.gif)A syntactic tree diagram illustrates the sentence "Can you please buy me Haagen-Dazs Icecream? It's $30.8." Each word is labeled with its part of speech: "Can" (MD), "you" (PRP), "please" (VB), "buy" (VB), "me" (PRP), "Haagen-Dazs" (JJ), "Icecream" (NNP), "?" (.), "It" (PRP), "'s" (VBZ), "$" (S), "30.8" (CD), and "." (.). The structure shows the hierarchical relationship between words, with "S" at the top representing the sentence. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figz_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | 1\. The system treats '$', '30.8', and '.' as separate tokens in this example. It is crucial because contractions have their own semantic meanings and own POS leading to the ensuing part of NLTK library POS tagger.2\. POS tagger in NLTK library outputs specific tags for certain words.3\. However, it makes a mistake in this example. Where is it?4\. Compare POS Tagging for the following sentence to identify problem. Explain. |

| [52] | *# Try one more example*utt_tok = w_tok("Can you please buy me New-Zealand Icecream? It's $30.8.")print("Tokens are: ", utt_tok)utt_tagged = nltk.pos_tag(utt_tok)chunk(utt_tagged) |
|   | Tokens are: ['Can', 'you', 'please', 'buy', 'me', 'New-Zealand', 'Icecream', '?', 'It', "'s", '$', '30.8', '.']![](images/533412_2_En_13_Chapter/533412_2_En_13_Figaa_HTML.gif)A syntactic tree diagram illustrating the sentence "Can you please buy me New-Zealand Icecream? It's $30.8." Each word is labeled with its part of speech: "Can" (MD), "you" (PRP), "please" (VB), "buy" (VB), "me" (PRP), "New-Zealand" (NNP), "Icecream" (NNP), "?" (.), "It" (PRP), "'s" (VBZ), "$" (S), "30.8" (CD), and "." (.). The structure shows the hierarchical relationships between the words in the sentence. |
| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figab_HTML.gif)Icon depicting a workshop setting with a central figure in a suit surrounded by eight chairs in a circular arrangement, symbolizing a meeting or collaborative session. The word "WORKSHOP" is written below in bold letters. | **Workshop 3.5** **POS Tagging** **on** ***The Adventures of Sherlock Holmes***1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Extract three typical sentences from three stories of this literature.4\. Use POS Tagging to these sentences.5\. Use ne_chunk function to display POS tagging tree for these three sentences.6\. Compare POS Tags among these example sentences and examine on how they work. |

## 13.8 Create Own POS Tagger with NLTK

This section will create own POS tagger using NLTK’s tagged set corpora and sklearn Random Forest machine learning model.

The following example demonstrates a classification task to predict POS tag for a word in a sentence using NLTK treebank dataset for POS tagging, and extract word prefixes, suffixes, previous and neighboring words as features for system training.

Import all necessary Python packages as below:

| [53] | *# Import all necessary Python packages***import** nltk**import** numpy **as** np**from** nltk **import** word_tokenize **as** w_tok**import** matplotlib.pyplot **as** pyplt%matplotlib inline**from** sklearn.feature_extraction **import** DictVectorizer **as** DVect**from** sklearn.model_selection **import** train_test_split **as** tt_split**from** sklearn.ensemble **import** RandomForestClassifier **as** RFClassifier**from** sklearn.metrics **import** accuracy_score **as** a_score**from** sklearn.metrics **import** confusion_matrix **as** c_matrix |

| [54] | *# Define the ufeatures() class***def** ufeatures(utt, idx):  ftdist = {}  ftdist['word'] = utt[idx]  ftdist['dist_from_first'] = idx - 0  ftdist['dist_from_last'] = len(utt) - idx  ftdist['capitalized'] = utt[idx][0].upper() == utt[idx][0]  ftdist['prefix1'] = utt[idx][0]  ftdist['prefix2'] = utt[idx][:2]  ftdist['prefix3'] = utt[idx][:3]  ftdist['suffix1'] = utt[idx][-1]  ftdist['suffix2'] = utt[idx][-2:]  ftdist['suffix3'] = utt[idx][-3:]  ftdist['prev_word'] = '' **if** idx==0 **else** utt[idx-1]  ftdist['next_word'] = '' **if** idx==(len(utt)-1) **else** utt[idx+1]  ftdist['numeric'] = utt[idx].isdigit()  **return** ftdist |

| [55] | *# Define the Retreive Untagged Utterance (RUutterance) class***def** RUutterance(utt_tagged):  [utt,t] = zip(*utt_tagged)  **return** list(utt) |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figac_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Function *ufeatures()* converts input text into a dict object of features, whereas each utterance is passed with corresponding index of current token word from which features are extracted. Let’s use treebank tagged utterances with universal tags to label and train data: |

| [56] | utt_tagged = nltk.corpus.treebank.tagged_sents(tagset='universal') |

| [57] | utt_tagged |
|   | [[('Pierre', 'NOUN'), ('Vinken', 'NOUN'), (',', '.'), ('61', 'NUM'), ('years', 'NOUN'), ('old', 'ADJ'), (',', '.'), ('will', 'VERB'), ('join', 'VERB'), ('the', 'DET'), ('board', 'NOUN'), ('as', 'ADP'), ('a', 'DET'), ('nonexecutive', 'ADJ'), ('director', 'NOUN'), ('Nov.', 'NOUN'), ('29', 'NUM'), ('.', '.')], [('Mr.', 'NOUN'), ('Vinken', 'NOUN'), ('is', 'VERB'), ('chairman', 'NOUN'), ('of', 'ADP'), ('Elsevier', 'NOUN'), ('N.V.', 'NOUN'), (',', '.'), ('the', 'DET'), ('Dutch', 'NOUN'), ('publishing', 'VERB'), ('group', 'NOUN'), ('.', '.')], …] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figad_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base and is set against a plain white background. | 1\. In this example, universal tags are used for simplicity.2\. Of course, one can also use fine-grained treebank POS tags for implementation.3\. Once do so, can now extract the features for each tagged utterance in corpus with training labels.Use the following code to extract the features: |

| [58] | *# Define Extract Feature class (exfeatures)***def** exfeatures(utt_tag):  utt, tag = [], []  **for** ut **in** utt_tag:    **for** idx **in** range(len(ut)):      utt.append(ufeatures(RUutterance(ut), idx))      tag.append(ut[idx][1])  **return** utt, tag |

| [59] | X,y = exfeatures(utt_tagged) |

This example uses DVect to convert feature-value dictionary into training vectors.

If the number of possible values for suffix3 feature is 40, there will be 40 features in output. Use following code to DVect:

| [60] | *# Define sample size*nsize = 10000*# Invoke Dict Vectorizer*dvect = DVect(sparse=**False**)Xtran = dvect.fit_transform(X[0:nsize])ysap = y[0:nsize] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figae_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base and is lit, emitting a bright light. | This example has a sample size of 10,000 utterances which 80% of the dataset is used for training and the other 20% is used for testing. Random forecast (RF) classifier is used as POS tagger model as shown: |

| [61] | Xtrain,Xtest,ytrain,ytest = tt_split(Xtran, ysap, test_size=0.2,random_state=123) |

| [62] | rfclassifier = RFClassifier(n_jobs=4)rfclassifier.fit(Xtrain,ytrain) |
|   | ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figaf_HTML.gif)A screenshot of a code snippet showing the use of a RandomForestClassifier in a programming environment. The text includes "RandomForestClassifier" with a parameter "n_jobs=4" indicating parallel processing with four jobs. The background is light blue with icons for additional information. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figag_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | After system training, can perform POS Tagger validation by using some sample utterances. But before passing to *ptag_predict()* method, extract features are required by *ufeatures()* method as shown: |

| [63] | *# Define the POS Tags Predictor class (ptag_predict)***def** ptag_predict(utt):  utt_tagged = []  fts = [ufeatures(utt, idx) **for** idx **in** range(len(utt))]  fts = dvect.transform(fts)  tgs = rfclassifier.predict(fts)  **return** zip(utt, tgs) |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figah_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | Convert utterance into corresponding features with *ufeatures()* method. The features dictionary extracted from this method is vectorized using previously trained *dvect*: |

| [64] | *# Test with a sample utterance (utt3)*utt3 = "It is an example for POS tagger"**for** utt_tagged **in** ptag_predict(utt3.split()):  print(utt_tagged) |
|   | ('It', 'PRON')('is', 'VERB')('an', 'DET')('example', 'NOUN')('for', 'ADP')('POS', 'NOUN')('tagger', 'NOUN') |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figai_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. | Use a sample utterance “utt3” and invoke ptag_predict() method to output tags for each word token inside utt3 and review for accuracy afterward. |

| [65] | predict = rfclassifier.predict(Xtest) |

| [66] | a_score(ytest,predict) |
|   | 0.9365 |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figaj_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | The overall a_score has approximately 93.6% accuracy rate and satisfactory. Next, let’s look at confusion matrix (c-mat) to check how well can POS tagger perform |

| [67] | c_mat = c_matrix(ytest,predict) |

| [68] | pyplt.figure(figsize=(10,10))pyplt.xticks(np.arange(len(rfclassifier.classes_)),rfclassifier.classes_)pyplt.yticks(np.arange(len(rfclassifier.classes_)),rfclassifier.classes_)pyplt.imshow(c_mat, cmap=pyplt.cm.Blues)pyplt.colorbar() |
|   | ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figak_HTML.gif)A heatmap displaying a confusion matrix for parts of speech tagging. The matrix is a 10x10 grid with labels on both axes: ADJ, ADP, ADV, CONJ, DET, NOUN, NUM, PRON, PRT, VERB, and X. The diagonal from top left to bottom right shows varying shades of blue, indicating the frequency of correct predictions, with NOUN having the darkest shade, suggesting the highest accuracy. A color bar on the right ranges from light blue at 0 to dark blue at 600, representing the frequency scale. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figal_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Use classes from RF classifier as x and y labels to create a c-mat (confusion matrix). These labels are POS tags used for system training. The plot that follows shows a pictorial representation of the confusion matrix |

Use classes from Random Forest classifier as x and y labels in the code for plotting confusion matrix.

It looks like the tagger performs relatively well for nouns, verbs, and determiners in sentences reflected in dark regions of the plot. Let’s look at some top features of the model from the following code:

| [69] | flist = zip(dvect.get_feature_names_out(),rfclassifier.feature_importances_)sfeatures = sorted(flist,key=lambda x: x[1], reverse=**True**)print(sfeatures[0:20]) |
|   | [('prefix1=*', 0.018027666774656427), ('capitalized', 0.014560536843271387), ('dist_from_last', 0.013067122358738224), ('prefix2=th', 0.011508009921371423), ('suffix2=he', 0.010995137232578216), ('prefix2=,', 0.010843292840402313), ('suffix2=ed', 0.01065544048464163), ('prefix1=.', 0.010442335119192925), ('suffix1=d', 0.010042966512875777), ('dist_from_first', 0.010020085126011984), ('word=the', 0.009518771614554129), ('numeric', 0.008902146191801517), ('prefix1=t', 0.008316132993197207), ('suffix1=s', 0.008264535100812235), ('word=,', 0.00802534859280316), ('suffix3=,', 0.007825258495661055), ('prefix3=the', 0.007328831604325926), ('prefix2=.', 0.007323771203933977), ('suffix3=the', 0.006992438126037274), ('prefix1=,', 0.006974723571575362)] |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figam_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a warm glow. | 1\. The RF feature importance is stored in the python feature_importances list. Some of the suffix features have higher importance scores than others.2\. For instances, words ending with *-ed* are usually verbs in past tense which make sense in many situations, and punctuations like commas may affect POS tagging performance in some situations. |

| ![](images/533412_2_En_13_Chapter/533412_2_En_13_Figan_HTML.gif)Icon depicting a workshop setting, featuring a central figure in a suit surrounded by eight chairs arranged in a circle. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 3.6 Revisit** **POS Tagging** **on The Adventures of Sherlock Holmes with Additional Tagger**1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Extract three typical sentences from three stories of this literature.4\. Use method learnt to create own POS taggers. What are the new POS tags to add or use?5\. Try new POS taggers for these three typical sentences and compare results with previous workshop. |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_14](https://doi.org/10.1007/978-981-96-3208-4_14)

# 14. Workshop#4 Semantic Analysis and Word Vectors Using spaCy (Hour 7–8)

Raymond Lee^([1](#533412_2_En_14_Chapter.xhtml_Aff2) [ ](#533412_2_En_14_Chapter.xhtml_ContactOfAuthor2))(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, ChinaRaymond LeeEmail: [raymondshtlee@uic.edu.cn](mailto:raymondshtlee@uic.edu.cn)

## 14.1 Introduction

In Chaps. [5](#533412_2_En_5_Chapter.xhtml) and [6](#533412_2_En_6_Chapter.xhtml), we studied the basic concepts and theories related to meaning representation and semantic analysis. This workshop will explore how to use spaCy technology to perform semantic analysis starting from a revisit on word vectors concept, implement and pretrain them followed by the study of similarity method and other advanced semantic analysis.

Please ensure that the following Python packages are installed before starting the workshop:

*   Python (demo version 3.11.9)

*   NLTK (demo version 3.9.1)

*   matplotlib (demo version 3.9.2)

*   scikit-learn (demo version 1.5.1)

*   spacy (demo version 3.4.4)

If these packages are not installed on PC/laptop, use pip install xxx command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_14_Chapter.xhtml_CR11)).

## 14.2 What Are Word Vectors?

*Word vectors* (Albrecht et al. [2020](#533412_2_En_14_Chapter.xhtml_CR1); Bird et al. [2009](#533412_2_En_14_Chapter.xhtml_CR4); Hardeniya et al. [2016](#533412_2_En_14_Chapter.xhtml_CR8); Kedia and Rasu [2020](#533412_2_En_14_Chapter.xhtml_CR9); NLTK [2024](#533412_2_En_14_Chapter.xhtml_CR10)) are practical tools in NLP.

A word vector is a dense representation of a word. Word vectors are important for semantic similarity applications like similarity calculations between words, phrases, sentences, and documents, e.g., they provide information about synonymity, semantic analogies at word level.

Word vectors are produced by algorithms to reflect similar words that appear in similar contexts. This paradigm captures target word meaning by collecting information from surrounding words is called distributional semantics.

They are accompanied by associative semantic similarity methods including word vector computations such as distance, analogy calculations, and visualization to solve NLP problems.

This workshop will cover the following topics (Altinok [2021](#533412_2_En_14_Chapter.xhtml_CR2); Arumugam and Shanmugamani [2018](#533412_2_En_14_Chapter.xhtml_CR3); Perkins [2014](#533412_2_En_14_Chapter.xhtml_CR12); spaCy [2024](#533412_2_En_14_Chapter.xhtml_CR13); Srinivasa-Desikan [2018](#533412_2_En_14_Chapter.xhtml_CR14); Vasilev [2020](#533412_2_En_14_Chapter.xhtml_CR18)):

*   Understanding word vectors

*   Using spaCy’s pretrained vectors

*   Advanced semantic similarity methods

## 14.3 Understanding Word Vectors

Word vectors, or word2vec are important quantity units in statistical methods to represent text in statistical NLP algorithms. There are several ways of text vectorization to provide words semantic representation.

### 14.3.1 Example: A Simple Word Vector

Let’s look at a basic way to assign words vectors:

*   Assign an index value to each word in vocabulary and encode this value into a sparse vector.

*   Consider *tennis* as vocabulary and assign an index to each word according to vocabulary order as in Table [14.1](#533412_2_En_14_Chapter.xhtml_Tab1).

Table 14.1

A basic word vector example consists of nine words

| 1 | a |
| 2 | go |
| 3 | I |
| 4 | tennis |
| 5 | play |
| 6 | outside |
| 7 | hot |
| 8 | swim |
| 9 | rest |

Vocabulary word vector will be 0, except for word corresponding index value position as in Table [14.2](#533412_2_En_14_Chapter.xhtml_Tab2).Table 14.2

Word Vectors corresponding index value consists of nine words

| word |   |   |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| a | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| go | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| I | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| tennis | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| play | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| outside | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| hot | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| swim | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| today | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |

Since each row corresponds to one word, a sentence represents a matrix, e.g., *I play tennis today* is represented by a matrix as in Table [14.3](#533412_2_En_14_Chapter.xhtml_Tab3).Table 14.3

Word Vector matrix for *I play tennis today*

| word |   |   |   |   |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| play | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| tennis | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| today | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |

Vectors length is equal to word numbers in vocabulary as shown above. Each dimension is apportioned to one word explicitly. When applying this encoding vectorization to text, each word is replaced by its vector, and the sentence is transformed into a (N, V) matrix, where N is words number in sentence and V is vocabulary size.

This text representation is easy to compute, debug, and interpret. It looks good so far but there are potential problems:

*   Vectors are sparse. Each vector contains many 0 s but has one 1. If words have similar meanings and can group to share dimensions, this vector will deplete space. Also, numerical algorithms don’t accept high dimension and sparse vectors in general.

*   A sizeable vocabulary is comparable to high dimensions vectors are impractical for memory storage and computation.

*   Similar words do not assign with similar vectors resulting unmeaningful vectors, e.g., *cheese, topping, salami,* and *pizza* have related meanings but have unrelated vectors. These vectors depend on corresponding word’s index and assign randomly in vocabulary, indicating that one-hot encoded vectors are incapable to capture semantic relationships and against word vectors’ purpose to answer preceding list concerns.

## 14.4 A Taste of Word Vectors

A word vector is a fixed-size, dense, and real-valued vector. It is a learnt representation of text where semantic similar words correspond to similar vectors and a solution to preceding problems.

the 0.418 0.24968 -0.41242 0.1217 0.34527 -0.044457 -0.49688 -0.17862 -0.00066023 -0.6566 0.27843 -0.14767 -0.55677 0.14658 -0.0095095 0.011658 0.10204 -0.12792 -0.8443 -0.12181 -0.016801 -0.33279 -0.1552 -0.23131 -0.19181 -1.8823 -0.76746 0.099051 -0.42125 -0.19526 4.0071 -0.18594 -0.52287 -0.31681 0.00059213 0.0074449 0.17778 -0.15897 0.012041 -0.054223 -0.29871 -0.15749 -0.34758 -0.045637 -0.44251 0.18785 0.0027849 -0.18411 -0.11514 -0.78581

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | This is a 50-dimensional vector for word *the,* these dimensions have floating points1\. What do dimensions represent?2\. These individual dimensions don’t have inherent meanings typically but instead they represent vector space locations, and the distance between these vectors indicates the similarity of corresponding words’ meanings.3\. Hence, a word’s meaning is distributed across dimensions.4\. This type of word’s meaning representation is called distributional semantics. |

Use word vector visualizer for TensorFlow from (TensorFlow [2024](#533412_2_En_14_Chapter.xhtml_CR17)) Google offers word vectors for 10,000 words. Each vector is 200-dimensional and projected into three dimensions for visualization. Let’s look at the representation of *tennis* as in Fig. [14.4](#533412_2_En_14_Chapter.xhtml_Fig1).

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figb_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | *tennis* is semantically grouped with other sports i.e. hockey, basketball, chess etc. Words in proximity are calculated by their cosine distances as shown in Fig. [14.5](#533412_2_En_14_Chapter.xhtml_Fig2) |

![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig1_HTML.png)

A scatter plot visualizing the relationship between various sports-related terms. The word "tennis" is prominently displayed in bold, surrounded by related terms like "wimbledon," "championships," "rugby," and "football." The plot includes clusters of words such as "basketball," "baseball," "golf," and "swimming," indicating their contextual proximity. The background consists of numerous small, light gray dots, with some words highlighted in orange, suggesting a focus on sports and related activities.

Fig. 14.4

Vector representation of *tennis* and semantic similar words

![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig2_HTML.png)

A search interface displays results for the term "tennis" based on word similarity. The search is set to find 100 neighbors using cosine distance. The list of nearest points includes sports and related terms such as hockey, basketball, doubles, chess, soccer, and Wimbledon, with similarity scores ranging from 0.467 to 0.598.

Fig. 14.5

*tennis* proximity words in three-dimensional space

Word vectors are trained on a large corpus such as Wikipedia which included to learn proper nouns representations, e.g., *Alice* is a proper noun represented by vector as in Fig. [14.6](#533412_2_En_14_Chapter.xhtml_Fig3).![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig3_HTML.png)

A scatter plot visualizing a cluster of words, with "alice" prominently highlighted in pink at the center. Surrounding words include "dodo," "cowboy," "presley," "elvis," and "illustrations," each marked with yellow dots. The background consists of numerous smaller gray dots, indicating a dense distribution of data points. The plot features intersecting colored lines in the top right corner.

Fig. 14.6

Vector representation of *alice*

It showed that all vocabulary input words are in lower cases to avoid multiple representations of the same word. *Alice* and *Bob* are person names to be listed. In addition, *lewis* and *carroll* have relevance to *Alice* because *of the famous literature Alice’s Adventures in Wonderland* written by *Lewis Carroll*. Further, it also showed syntactic category of all neighboring words are nouns but not verbs.

Word vectors can capture synonyms, antonyms, and semantic categories such as animals, places, plants, names, and abstract concepts.

## 14.5 Analogies and Vector Operations

Word vectors capture semantics, support vector addition, subtraction, and analogies. A word analogy is a semantic relationship between a pair of words. There are many relationship types such as synonymity, anonymity, and whole-part relation. Some example pairs are (*King—man*, *Queen—woman*), (*airplane—air*, *ship - sea*), (*fish—sea*, *bird - air*), (*branch—tree*, *arm—human*), (*forward—backward*, *absent—present*), etc.

For example, gender mapping represents *Queen* and *King* as *Queen—Woman + Man = King*. If *woman* is subtracted by *Queen* and add *Man* instead to obtain *King*. Then, this analogy interprets queen is attributed to king as woman is attributed to man. Embeddings can generate analogies such as gender, tense, and capital city as shown in Fig. [14.7](#533412_2_En_14_Chapter.xhtml_Fig4).![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig4_HTML.png)

The image consists of three 3D vector diagrams illustrating relationships between words. The first diagram, labeled "Male-Female," shows vectors connecting "king" to "queen," "uncle" to "aunt," and "man" to "woman." The second diagram, labeled "Verb Tense," depicts vectors from "walking" to "walked" and "swimming" to "swam." The third diagram, labeled "Country-Capital," includes vectors from "Spain" to "Madrid," "Germany" to "Berlin," "Canada" to "Ottawa," and "Japan" to "Tokyo." Each diagram demonstrates a consistent transformation pattern between related word pairs.

Fig. 14.7

Analogies created by word vectors

## 14.6 How to Create Word Vectors?

There are many ways to produce and pretrained word vectors:

1.  1.

    word2vec is a name of statistical algorithm created by Google to produce word vectors. Word vectors are trained with a neural network architecture to process windows of words and predict each word vector depending on surrounding words. These pretrained word vectors can be downloaded from Synthetic ([2024](#533412_2_En_14_Chapter.xhtml_CR16)).

2.  2.

    Glove vectors are invented by Stanford NLP group. This method depends on singular value decomposition used in word co-occurrences matrix. The pretrained vectors are available at nlp.stanford.edu (Stanford [2024](#533412_2_En_14_Chapter.xhtml_CR15)).

3.  3.

    fastText (FastText [2024](#533412_2_En_14_Chapter.xhtml_CR6)) was created by Facebook Research like word2vec. word2vec predicts words based on their surrounding context, while fastText predicts subwords, i.e., character N-grams. For example, the word *chair* generates the following subwords:

ch, ha, ai, ir, cha, hai, air

## 14.7 spaCy Pretrained Word Vectors

Word vectors are part of many spaCy language models. For instance, en_core_web_md model ships with 300-dimensional vectors for 20,000 words, while en_core_web_lg model ships with 300-dimensional vectors with a 685,000 words vocabulary.

Typically, small models (names end with sm) do not include any word vectors but context-sensitive tensors. Semantic similarity calculations can perform but results will not be as accurate as word vector computations.

A word’s vector is via token.vector method. Let’s look at this method using code query word vector for *banana*:

| [1] | *# Import* *spaCy* *and load the en_core_web_md model***import** spacynlp = spacy.load("en_core_web_md")*# Create a sample utterance (utt1)*utt1 = nlp("I ate a banana.") |

| [2] | **import** en_core_web_mdnlp = en_core_web_md.load() |

Use the following script to show Word Vector for *banana*:

| [3] | utt1[3].vector |
|   | array([ 0.20778, −2.4151, 0.36605, 2.0139, −0.23752, −3.1952,   −0.2952, 1.2272, −3.4129, −0.54969, 0.32634, −1.0813,  0.55626, 1.5195, 0.97797, −3.1816, −0.37207, −0.86093,  2.1509, −4.0845, 0.035405, 3.5702, −0.79413, −1.7025,   −1.6371, −3.198, −1.9387, 0.91166, 0.85409, 1.8039,   −1.103, −2.5274, 1.6365, −0.82082, 1.0278, −1.705,  1.5511, −0.95633, −1.4702, −1.865, −0.19324, −0.49123,  2.2361, 2.2119, 3.6654, 1.7943, −0.20601, 1.5483,   −1.3964, −0.50819, 2.1288, −2.332, 1.3539, −2.1917,  …   −1.354, 2.6261, 1.9156, −1.5651, 1.8315, −1.4257,   −1.6861, −0.51953, 1.7635, −0.50722, 1.388, −1.1012 ],  dtype=float32) |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | In this example, *token.vector* returns a NumPy ndarray.Use the following command to call NumPy methods for result. |

| [4] | type(utt1[3].vector) |
|   | numpy.ndarray |

| [5] | utt1[3].vector.shape |
|   | (300,) |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base and is lit, emitting a bright light. | Query Python type of word vector in this code segment. Then, invoke shape() method of NumPy array on the vector. |

Doc and Span object also have vectors. A sentence vector or a span is the average of words’ vectors. Run the following code and see results:

| [6] | *# Create second utterance (utt2)*utt2 = nlp("I like a banana,")utt2.vectorutt2[1:3].vector |
|   | array([ −5.84815, 3.9533, −4.2019, 1.851645,  4.2339, −3.74201, 2.1273, 6.0418997,  2.7598, 0.40665, 11.029249, 2.792575,  −5.2807, −0.47160006, 2.38658, 2.2019,  4.65584, 0.33210003, 0.76987505, 0.72405005,  1.9154, 2.24705, −0.748515, −1.29685,  1.0118049, −5.3013496, −5.97755, −1.618835,  −0.23785007, −2.2115, −0.61186, −3.56615,  ….  −1.32008, −4.63445, −2.8069, 1.747215,  7.172359, −2.6399, 1.54486, −1.320575,  −5.26095, 5.7922, −5.7227497, −0.20825005,  0.47510207, 2.4512, −1.01646, 4.55843,  1.4716, 4.96085, −4.954, 1.50534 ],  dtype=float32) |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Fige_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Only words in model’s vocabulary have vectors, words that are not in vocabulary are called out-of-vocabulary (OOV) words. token.is_oov and token.has_vector are two methods to query whether a token is in the model’s vocabulary and has a word vector: |

| [7] | *# Create the utterance 3*utt3 = nlp("You went there afskfsd.") |

| [8] | **for** token **in** utt3:  print( "Token is: ",token, "OOV: ", token.is_oov, "Token has vector:", token.has_vector) |
|   | Token is: You OOV: False Token has vector: TrueToken is: went OOV: False Token has vector: TrueToken is: there OOV: False Token has vector: TrueToken is: afskfsd OOV: True Token has vector: FalseToken is: OOV: False Token has vector: True |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figf_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | This is basically how to use spaCy’s pretrained word vectors. Next, discover how to invoke spaCy’s semantic similarity method on Doc, Span, and Token objects. |

## 14.8 Similarity Method in Semantic Analysis

Every container type object has a similarity method to calculate the semantic similarity of other container objects by comparing word vectors in spaCy. Semantic similarity between two container objects is different container types. For instance, a Token object to a Doc object and a Doc object to a Span object.

The following example computes two Span objects similarity:

| [9] | *# Create utt4 and utt5 and measure the similarity*utt4 = nlp("I visited England.")utt5 = nlp("I went to London.")utt4[1:3].similarity(utt5[1:4]) |
|   | 0.45464012026786804 |

Compare two Token objects, London and England:

| [10] | utt4[2] |
|   | England |

| [11] | utt4[2].similarity(utt5[3]) |
|   | 0.6339874267578125 |

The sentence’s similarity is computed by calling similarity() on Doc objects:

| [12] | utt4.similarity(utt5) |
|   | 0.8206949942253569 |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figg_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. The preceding code segment calculates semantic similarity between two sentences *I visited England* and *I went to London*.2\. Similarity score is high enough to consider both sentences are similar (similarity degree ranges from 0 to 1, 0 represents unrelated and 1 represents identical). |

*similarity()* method returns 1 compare an object to itself unsurprisingly:

| [13] | utt4.similarity(utt4) |
|   | 1.0 |

Judge the distance with numbers is complex but review vectors on paper can understand how vocabulary word groups are formed.

Code snippet below visualizes a vocabulary of two graphical semantic classes. The first word class is for animals and the second class is for food.

| [14] | **import** matplotlib.pyplot **as** plt**from** sklearn.decomposition **import** PCA**import** numpy **as** np**import** spacynlp = spacy.load( "en_core_web_md" )vocab = nlp( "cat dog tiger elephant bird monkey lion cheetah burger pizza food cheese wine salad noodles macaroni fruit vegetable" )words = [word.text for word in vocab] |

Create Word Vector vecs:

| [15] | vecs = np.vstack([word.vector **for** word **in** vocab **if** word.has_vector]) |

Use principal component analysis (PCA) similarity analysis and plot similarity results with plt class.

| [16] | pca = PCA(n_components=2)vecs_transformed = pca.fit_transform(vecs)plt.figure(figsize=(20,15))plt.scatter(vecs_transformed[:,0], vecs_transformed[:,1])**for** word, coord **in** zip(words, vecs_transformed):  x,y = coord  plt.text(x,y,word, size=15)plt.show() |
|   | ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figh_HTML.gif)A scatter plot displaying two clusters of words. The left cluster includes animal names like "elephant," "cheetah," "monkey," "tiger," "cat," "dog," and "bird." The right cluster features food-related terms such as "fruit," "wine," "vegetable," "food," "cheese," "salad," "macaroni," "burger," "pizza," and "noodles." The plot illustrates a separation between animals and food items. |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figi_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | 1\. Import matplotlib library to create a graph.2\. Next two imports are for vectors calculation.3\. Import spaCy and create a nlp object.4\. Create a Doc object from vocabulary.5\. Stack word vectors vertically by calling np.vstack.6\. Project vectors into a two-dimensional space for visualization since they are 300-dimensional. Extract two principal components via PCA for projection.7\. Create a scatter plot for rest of the code to deal with matplotlib function calls. |

It shows that spaCy word vectors can visualize two semantic classes are grouped. The distance between animals is reduced and uniformly distributed, while food class formed groups within the group.

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figj_HTML.gif)Icon depicting a workshop setting with a central figure in a suit surrounded by eight chairs, arranged in a circular pattern. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 4.1 Word Vector Analysis on The Adventures of Sherlock Holmes**In this workshop, we have just learnt how to use spaCy to produce word vector to compare the similarity of two text objects/document. Try to use *The Adventures of Sherlock Holmes* (Doyle [2019](#533412_2_En_14_Chapter.xhtml_CR5); Gutenberg [2024](#533412_2_En_14_Chapter.xhtml_CR7)) to select two "presentative" texts from this detective story:1\. Read Adventures_Holmes.txt text file.2\. Save contents into a string object "holmes_doc."3\. Plot Semantic Graphs for these two texts.4\. Perform Similarity text for these two documents. See what can be found. |

## 14.9 Advanced Semantic Similarity Methods with spaCy

It has learnt that spaCy‘s similarity method can calculate semantic similarity to obtain scores but there are advanced semantic similarity methods to calculate words, phrases, and sentences similarity.

### 14.9.1 Understanding Semantic Similarity

It is necessary to identify examples characteristics when collecting data or text data (any sort of data), i.e., calculate two text similarity scores. Semantic similarity is a metric to define the distance between texts based on semantics texts.

Metrics in mathematics are basically distance functions. Each metric produces a topology on the vector space. Word vectors are vectors that can be used to calculate the distance between them as a similarity score.

There are two commonly used distance functions (1) Euclidian distance and (2) cosine distance.

### 14.9.2 Euclidean Distance

Euclidian distance counts on vector magnitude and disregards orientation. If a vector is drawn from an origin, let’s call it a *dog* vector to another point, call a *cat* vector and subtract one vector from and other, the distance represents the magnitude of vectors is shown in Fig. [14.8](#533412_2_En_14_Chapter.xhtml_Fig5).![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig5_HTML.png)

A graph with two labeled points, "dog" and "cat," connected by a line. The graph includes a mathematical formula for Euclidean distance, represented as the square root of the sum of squared differences between corresponding coordinates. The axes are unmarked.

Fig. 14.8

Euclidian distance between two vectors: *dog* and *cat*

If two more semantically similar words (*canine, terrier*) to *dog* and make it a text of three words, i.e., *dog canine terrier*. Obviously, the *dog* vector will now grow in magnitude, possibly in the same direction. This time, the distance will be much bigger due to geometry, although the semantics of first piece of text (now *dog canine terrier*) remain the same.

This is the main drawback of using Euclidian distance for semantic similarity as the orientation of two vectors in the space is not considered. Figure [14.9](#533412_2_En_14_Chapter.xhtml_Fig6) illustrates the distance between *dog* and *cat*, and the distance between *dog canine terrier* and *cat*.![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig6_HTML.png)

A diagram with three labeled points connected by arrows, forming a triangle. The points are labeled "dog," "dog canine terrier," and "cat." The distance between "dog" and "cat" is marked as "dist 1," and the distance between "dog canine terrier" and "cat" is marked as "dist 2." Arrows indicate directionality between the points.

Fig. 14.9

Distance between *dog* and *cat*, as well as the distance between *dog canine terrier* and *cat*

How can we fix this problem? There’s another way of calculating similarity called cosine similarity to address this problem.

### 14.9.3 Cosine Distance and Cosine Similarity

Contrary to Euclidian distance, cosine distance is more concerned with the orientation of two vectors in the space. The cosine similarity of two vectors is basically the cosine angle created by these two vectors. Figure [14.10](#533412_2_En_14_Chapter.xhtml_Fig7) shows the angle between *dog* and *cat* vectors.![](images/533412_2_En_14_Chapter/533412_2_En_14_Fig7_HTML.png)

A diagram with two vectors originating from the same point on a coordinate plane. One vector points towards a labeled dot "dog," and the other points towards a labeled dot "cat." The angle between the two vectors is marked as theta (θ).

Fig. 14.10

The angle between *dog* and *cat* vectors. Here, the semantic similarity is calculated by cos(θ)

The maximum similarity score that’s allowed by cosine similarity is 1\. This is obtained when the angle between two vectors is 0 degree (hence, the vectors coincide). The similarity between two vectors is 0 when the angle between them is 90 degrees.

Cosine similarity provides scalability when vectors grow in magnitude. If one of the input vectors is expanded as in Fig. [14.10](#533412_2_En_14_Chapter.xhtml_Fig7), the angle between them remains the same and so is the cosine similarity score.

Note that here is to calculate semantic similarity score and not distance. The highest possible value is 1 when vectors coincide, while the lowest score is 0 when two vectors are perpendicular. The cosine distance is 1—cos(θ) which is a distance function.

spaCy uses cosine similarity to calculate semantic similarity. Hence, calling the similarity method helps to perform cosine similarity calculations.

So far, we’ve learnt to calculate similarity scores, but still haven’t discovered words meaning. Obviously, not all words in a sentence have the same impact on the semantics of sentence. The similarity method will only calculate the semantic similarity score, but the right keywords are required for calculation results comparison.

Consider the following text snippet:

Blue whales are the biggest mammals in the world. They’re observed in California coast during spring.

If interested in finding the biggest mammals on the planet, the phrases *biggest mammals* and *in the world* will be keywords. Comparing these phrases with the search phrases *largest mammals* and *on the planet* should give a high similarity score. But if is interested in finding out about places in the world, *California* will be a keyword. *California* is semantically like word *geography* and more suitably, the entity type is a geographical noun.

Since we have learnt how to calculate similarity score, the next section will learn about where to look for the meaning. It will cover a case study on text categorization before improving task results via key phrase extraction with similarity score calculations.

### 14.9.4 Categorizing Text with Semantic Similarity

Determining two sentences’ semantic similarity can categorize texts into predefined categories or spot only the relevant texts. This case study will filter users’ comments in an e-commerce website related to the word *perfume*. Suppose to evaluate the following comments:

I purchased a science fiction book last week.

I loved everything related to this fragrance: Light, floral and feminine …

I purchased a bottle of wine.

Here, it is noted that only the second sentence is related. This is because it contains the word *fragrance* and adjectives describing scents. To understand which sentences are related, can try several comparison strategies.

To start, compare *perfume* to each sentence. Recall that spaCy generates a word vector for a sentence by averaging the word vector of its tokens. The following code snippet compares preceding sentences to *perfume* search key:

| [17] | utt6 = nlp( "I purchased a science fiction book last week. I loved everything related to this fragrance: light, floral and feminine… I purchased a bottle of wine. " )key = nlp( "perfume" )**for** utt **in** utt6.sents:  print(utt.similarity(key)) |
|   | 0.29503374331008610.42923214452435770.4216416633742172 |

The following steps are performed:

Create a Doc object with three preceding sentences. For each sentence, calculate similarity score with *perfume* and print the score by invoking similarity() method on the sentence. The degree of similarity between *perfume* and the first sentence is minute, indicating that this sentence is irrelevant to the search key. The second sentence looks relevant which means that semantic similarity is correctly identified.

How about the third sentence? The script identified that the third sentence is relevant somehow, most probably because it includes the word *bottle,* and perfumes are sold in bottles. The word *bottle* appears in similar contexts with the word *perfume*. For this reason, the similarity score of this sentence and search key is not small enough; also, the scores of second and third sentences are not distant enough to make the second sentence significant.

In practice, long texts such as web documents can be dealt with but averaging over them diminishes the importance of keywords.

Let’s look at how to identify key phrases in a sentence to improve performance.

### 14.9.5 Extracting Key Phrases

Semantic categorization is effective to extract important words phrases and compare them to the search key. Instead of comparing the key to different parts of speech, we can compare the key to noun phrases. Noun phrases are subjects, direct objects, and indirect objects of sentences that convey high percentages of sentences semantics.

For example, in sentence *Blue whales live in California*, focuses will likely be on *blue whales, whales, California,* or *whales in California*.

Similarly, in the preceding sentence about *perfume*, the focus is to pick out *fragrance as* the noun. Different semantic tasks may need other context words such as verbs to decide what the sentence is about, but for semantic similarity, noun phrases convey significant weights.

What is a noun phrase? A noun phrase (NP) is a group of words that consist of a noun and its modifiers. Modifiers are usually pronouns, adjectives, and determiners. The following phrases are noun phrases:

A dog

My dog

My beautiful dog

A beautiful dog

A beautiful and happy dog

My happy and cute dog

spaCy extracts noun phases by parsing the output of the dependency parser. It can identify noun phrases of a sentence by using doc.noun_chunks method:

| [18] | utt7 = nlp( "My beautiful and cute dog jumped over the fence" ) |

| [19] | utt7.noun_chunks |
|   | <generator at 0x1be166595a0> |

| [20] | list(utt7.noun_chunks) |
|   | [My beautiful and cute dog, the fence] |

Let’s modify the preceding code snippet. Instead of comparing the search key perfume to the entire sentence, this time will only compare it with sentence’s noun chunks:

| [21] | **for** utt **in** utt7.sents:  nchunks = [nchunk.text **for** nchunk **in** utt.noun_chunks]  nchunk_utt = nlp(" ".join(nchunks))  print(nchunk_utt.similarity(key)) |
|   | 0.28984869889342174 |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figk_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | The following is performed for the preceding code:1\. Iterate over sentences.2\. Extract noun chunks and store them in a python list for each sentence.3\. Join noun chunks in the list into a python string and convert it into a doc object.4\. Compare this doc object of noun chunks to search key *perfume* to determine semantic similarity scores. |

If these scores are compared with previous scores, it is noted that the first sentence remains irrelevant, so its score decreased marginally but the second sentence’s score increased significantly. Also, the second and third sentences scores are distant from each other to reflect that second sentence is the most related sentence.

### 14.9.6 Extracting and Comparing Named Entities

In some cases, it can focus on extracting proper nouns instead of every noun. Hence, it is required to extract named entities. Let’s compare the following paragraphs:

![](images/533412_2_En_14_Chapter/533412_2_En_14_Figl_HTML.png)

Text image displaying three paragraphs. The first paragraph describes Google Search as the most popular search engine, handling a large volume of queries daily. The second paragraph discusses Microsoft Bing as another popular search engine and mentions Microsoft Windows as a widely sold operating system. The third paragraph highlights the Dead Sea as the lowest and saltiest lake in the world, located in the Jordan Valley of Israel.

The codes should be able to recognize that first two paragraphs are about large technology companies and their products whereas the third paragraph is about a geographic location.

Comparing all noun phrases in these sentences may not be helpful because many of them such as volume are irrelevant to categorization. The topics of these paragraphs are determined by phrases within them, that is, *Google Search, Google, Microsoft Bing, Microsoft, Windows, Dead Sea, Jordan Valley,* and *Israel*. spaCy can identify these entities:

| [22] | utt8 = nlp( "Google Search, often referred as Google, is the most popular search engine nowadays. It answers a huge volume of queries every day." )utt9 = nlp( "Microsoft Bing is another popular search engine. Microsoft is known by its star product Microsoft Windows, a popular operating system sold over the world." )utt10 = nlp( "The Dead Sea is the lowest lake in the world, located in the Jordan Valley of Israel. It is also the saltiest lake in the world." ) |

| [23] | utt8.ents |
|   | (Google Search, Google, every day) |

| [24] | utt9.ents |
|   | (Microsoft Bing, Microsoft, Microsoft Windows) |

| [25] | utt10.ents |
|   | (The Dead Sea, the Jordan Valley, Israel) |

Since words are extracted for comparison, let’s calculate similarity scores:

| [26] | ents1 = [ent.text **for** ent **in** utt8.ents]ents2 = [ent.text **for** ent **in** utt9.ents]ents3 = [ent.text **for** ent **in** utt10.ents]ents1 = nlp(" ".join(ents1))ents2 = nlp(" ".join(ents2))ents3 = nlp(" ".join(ents3)) |

| [27] | ents1.similarity(ents2) |
|   | 0.5618316156902609 |

| [28] | ents1.similarity(ents3) |
|   | 0.12924407611214866 |

| [29] | ents2.similarity(ents3) |
|   | 0.11911278371814159 |

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Figm_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | These figures revealed that the highest level of similarity exists between first and second paragraphs, which are both about large tech companies. The third paragraph is unlike other paragraphs. How can this calculation be obtained by using word vectors only? It is probably because words *Google* and *Microsoft* often appear together in news and other social media text corpora, hence producing similar word vectors |

This is the conclusion of advanced semantic similarity methods section with different ways to combine word vectors with linguistic features such as key phrases and named entities.

| ![](images/533412_2_En_14_Chapter/533412_2_En_14_Fign_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, symbolizing a meeting or collaborative environment. The word "WORKSHOP" is written below the icon in bold letters. | **Workshop 4.2 Further** **Semantic Analysis** **on The Adventures of Sherlock Holmes**It has learnt to further improve Semantic Analysis results on document similarity comparison by extracting (1) key phrases; (2) and comparing names entities. Try to use these techniques on *The Adventures of Sherlock Holmes*:1\. Extract three "representative texts" from this novel.2\. Perform key phrases extraction to improve the similarity rate as compared with Workshop 4.1 results.3\. Extract and compare name entities to identify significant name entities from this literature to further improve semantic analysis performance.4\. Remember to plot semantic diagram to show how these entities and keywords are related.5\. Discuss and explain what can be found. |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_15](https://doi.org/10.1007/978-981-96-3208-4_15)

# 15. Workshop#5: Sentiment Analysis and Text Classification (Hour 9–10)

Raymond Lee^([1](#533412_2_En_15_Chapter.xhtml_Aff2) [ ](#533412_2_En_15_Chapter.xhtml_ContactOfAuthor2))(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, ChinaRaymond LeeEmail: [raymondshtlee@uic.edu.cn](mailto:raymondshtlee@uic.edu.cn)

## 15.1 Introduction

NLTK and spaCy are two major NLP Python implementation tools for basic text processing, N-gram modeling, POS tagging, and semantic analysis introduced in the last four workshops. Workshop 5 will explore how to position these NLP implementation techniques into two important NLP applications: text classification and sentiment analysis. TensorFlow and Kera are two vital components to implement LSTM, a commonly used RNN on machine learning, especially in NLP applications.

This workshop will:

1.  1.

    Study text classification concepts in NLP and how spaCy NLP pipeline works on text classifier training.

2.  2.

    Use movie reviews as a problem domain to demonstrate how to implement sentiment analysis with spaCy.

3.  3.

    Introduce Artificial Neural Networks (ANN) concepts, TensorFlow, and Kera technologies.

4.  4.

    Introduce sequential modeling scheme with LSTM technology using movie reviews domain as example to integrate these technologies for text classification and movie sentiment analysis.

## 15.2 Text Classification with spaCy and LSTM Technology

Text classification is a vital component in sentiment analysis application.

*TextCategorizer* is a spaCy‘s text classifier component applied in dataset for sentiment analysis to perform text classification with two vital Python frameworks (1) TensorFlow Keras API and (2) spaCy technology.

Neural networks basics, sequential data modeling with LSTM technology to process text for machine learning tasks with Keras‘s text preprocessing module and implement a neural network with tf.keras.

This workshop will cover the following topics:

*   Basic concept and knowledge of text classification

*   Model training of spaCy text classifier

*   Sentiment Analysis with spaCy

*   Sequential modeling with LSTM Technology

## 15.3 Technical Requirements

Please ensure that the following Python packages are installed before starting the workshop:

*   Python (demo version 3.11.9)

*   spacy (demo version 3.4.4)

*   keras (demo version 3.5.0)

*   tensorflow (demo version 2.17.0)

*   numPy (demo version 1.26.4)

*   pandas (demo version 2.2.2)

*   matplotlib (demo version 3.9.2)

If these packages are not installed on PC/laptop, use pip install xxx command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_15_Chapter.xhtml_CR15)).

## 15.4 Text Classification in a Nutshell

### 15.4.1 What Is Text Classification?

Text Classification (Albrecht et al. [2020](#533412_2_En_15_Chapter.xhtml_CR2); Bird et al. [2009](#533412_2_En_15_Chapter.xhtml_CR5); George [2022](#533412_2_En_15_Chapter.xhtml_CR8); Sarkar [2019](#533412_2_En_15_Chapter.xhtml_CR19); Siahaan and Sianipar [2022](#533412_2_En_15_Chapter.xhtml_CR20); Srinivasa-Desikan [2018](#533412_2_En_15_Chapter.xhtml_CR21)) is the task of assigning a set of predefined labels to text.

They are classified by manual tagging, but machine learning techniques are applied progressively to train classification system with known examples, or train samples to classify unseen cases. It is a fundamental task of NLP (Perkins [2014](#533412_2_En_15_Chapter.xhtml_CR16), Sarkar [2019](#533412_2_En_15_Chapter.xhtml_CR19)) using various machine learning method such as LSTM technology (Arumugam and Shanmugamani [2018](#533412_2_En_15_Chapter.xhtml_CR4); Géron [2019](#533412_2_En_15_Chapter.xhtml_CR9); Kedia and Rasu [2020](#533412_2_En_15_Chapter.xhtml_CR12)).

Text classification types are (Agarwal [2020](#533412_2_En_15_Chapter.xhtml_CR1); George [2022](#533412_2_En_15_Chapter.xhtml_CR8); Pozzi et al. [2016](#533412_2_En_15_Chapter.xhtml_CR17)):

*   Language detection is the first step of many NLP systems, i.e., machine translation.

*   Topic generation and detection are the process of summarization, or classification of a batch of sentences, paragraphs, or texts into certain topic of interest (TOI) or topic titles, e.g., customers’ email request refund or complaints about products or services.

*   Sentiment analysis to classify or analyze users’ responses, comments, and messages on a particular topic attribute to positive, neutral, or negative sentiments. It is an essential task in e-commerce and social media platforms.

Text classifiers can emphasize overall text sentiments, text language detection, and words levels, i.e., verbs. A text classifier of a customer service automation system is shown in Fig. [15.1](#533412_2_En_15_Chapter.xhtml_Fig1).![](images/533412_2_En_15_Chapter/533412_2_En_15_Fig1_HTML.png)

A flowchart illustrating a customer service process. On the left, a blue cloud labeled "My parcel didn't arrive" represents a customer message. An arrow points to a black rectangle labeled "Classifier," which processes the message. Another arrow leads to the right, showing two possible categories: "lost-item refund" and "Return-item track-parcel."

Fig. 15.1

Example of top detection for customer complaint in customer service automation system (CSAS)

### 15.4.2 Text Classification as AI Applications

Text classification is considered as supervised-learning (SL) task in AI which means that the classifier can predict the class label of a text based on sample input text-class label pairs. It must require sufficient input (text)-output (classified labels) pairs databank for network training, testing, and validation. Hence, a labeled dataset is a list of text-label pairs required to train a text classifier. An example dataset of five training sentences with sentiment labels is shown in Table [15.1](#533412_2_En_15_Chapter.xhtml_Tab1).Table 15.1

Sample input texts and their corresponding output class labels

| This TV has brought me so much joy. | Pos |
| This is the best soccer game I have ever seen. | Pos |
| This dress is so ordinary not worth this expensive selling price. | Neg |
| Mom makes the best dinners. | Pos |
| Shut up, you can't talk to me like that. | Neg |

When a classifier encounters a new text not in the training text, it predicts a class label of this unseen text based on examples during the training phase to induce a text classifier output is always a class label.

Text classification can also be divided into (1) binary, (2) multi-class, and (3) multi-label categories:

1.  1.

    Binary text classification refers to categorizing text into two classes.

2.  2.

    Multi-class text classification refers to categorizing texts with more than two classes. Each class is mutually exclusive where one text is associated with a single class, e.g., rating customer reviews are represented by a 1–5 stars category single class label.

3.  3.

    Multi-label text classification system is to generalize its multi-class counterpart assigned to each example text, e.g., *toxic, severe toxic, insult, threat, obscenity* levels of negative sentiment. What are Labels in Text Classification?

Labels are class names for output. A class label can be categorical (string) or numerical (a number).

Text classification has the following class labels:

*   Sentiment analysis has positive and negative class labels abbreviated by pos and neg where 0 represents negative sentiment and 1 represents positive sentiment. Binary class labels are popular as well.

*   The identical numeric representation applies to binary classification problems, i.e., use 0–1 for class labels.

*   Class labeled with a meaningful name for multi-class and multi-label problems, e.g., movie genre classifier has labels *action, scifi, weekend, Sunday movie,* etc. Numbers are labels for a five-class classification problem, i.e., 1–5.

## 15.5 Text Classifier with spaCy NLP Pipeline

*TextCategorizer* (*tCategorizer*) is spaCy‘s text classifier component (Altinok [2021](#533412_2_En_15_Chapter.xhtml_CR3); SpaCy [2024](#533412_2_En_15_Chapter.xhtml_CR18); Vasiliev [2020](#533412_2_En_15_Chapter.xhtml_CR23)). It required class labels and examples in NLP pipeline to perform training procedure as shown in Fig. [15.2](#533412_2_En_15_Chapter.xhtml_Fig2).![](images/533412_2_En_15_Chapter/533412_2_En_15_Fig2_HTML.png)

A table with five rows, each containing a statement and its sentiment classification. The statements are: "This TV has brought me so much joy" (Positive), "This is the best soccer game I have ever seen" (Positive), "This dress is so ordinary not worth this expensive selling price" (Negative), "Mom makes the best dinners" (Positive), and "Shut up, you can't talk to me like that" (Negative).

Fig. 15.2

*TextCategorizer* in the spaCy NLP pipeline

*TextCategorizer* provides user-friendly and end-to-end approaches to train classifier so that it does not need to deal with neural network architecture directly.

### 15.5.1 TextCategorizer Class

Import spaCy and load nlp component from "en_core_web_md":

| [1] | *# Load and import spacy package***import** spacy*# Load the en_core_web_md module*nlp = spacy.load( "en_core_web_md" ) |

Import *TextCategorizer* from spaCy pipeline components:

| [2] | # Import the Single Text Categorizer Model**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL |

*TextCategorizer* consists of (1) single-label and (2) multi-label classifiers.

A multi-label classifier can predict more than a single class. A single-label classifier predicts an individual class for each example and classes are mutually exclusive.

The preceding import line imports single-label classifier, and the following code imports multi-label classifier:

| [3] | *# Import the Multiple Text Categorizer Model***from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODEL |

There are two parameters (1) a threshold value and (2) a model name (either Single or Multi depends on classification task) required for a *TextCategorizer* component configuration.

*TextCategorizer* generates a probability for each class and a class is assigned to text if the probability of this class is higher than the threshold value.

A traditional threshold value for text classification is 0.5, however, if prediction is required for a higher confidence, it can adjust threshold to 0.6–0.8.

A single-label *TextCategorizer* (*tCategorizer*) component is added to nlp pipeline as follows:

| [4] | *# Import the Single Text Categorizer Model**# Define the model parameters: threshold and model***from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODELconfig = {  "threshold": 0.5,  "model": DEFAULT_SINGLE_TEXTCAT_MODEL} |

| [5] | *# Define the Text Categorizer object (tCategorizer)*tCategorizer = nlp.add_pipe("textcat", config=config) |

Let’s look at Text Categorizer object (tCategorizer):

| [6] | tCategorizer |
|   | <spacy.pipeline.textcat.TextCategorizer at 0x278850c0830> |

Add a multilabel component to nlp pipeline:

| [7] | *# Import the Multiple Text Categorizer Model**# Define the model parameters: threshold and model***from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODELconfig = {  "threshold": 0.5,  "model": DEFAULT_MULTI_TEXTCAT_MODEL} |

| [8] | tCategorizer = nlp.add_pipe( "textcat_multilabel", config=config) |

| [9] | tCategorizer |
|   | <spacy.pipeline.textcat_multilabel.MultiLabel_TextCategorizer at 0x278850c26f0> |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | Add a *TextCategorizer* pipeline component to nlp pipeline object at the last line of each preceding code blocks. The newly created *TextCategorizer* component is captured by textcat variable and set for training |

### 15.5.2 Formatting Training Data for the TextCategorizer

Let’s prepare a customer sentiment dataset for binary text classification.

The label (category) will be called sentiment to obtain two possible values, 0 and 1 corresponding to negative and positive sentiments.

There are six examples from IMDB with three each of positive and negative as below:

| [10] | movie_comment1 = [  ("This movie is perfect and worth watching. ",{"cats": {"Positive Sentiment": 1}}),  ("This movie is great, the performance of Al Pacino is brilliant.", {"cats": {"Positive Sentiment": 1}}),  ("A very good and funny movie. It should be the best this year!", {"cats": {"Positive Sentiment": 1}}),  ("This movie is so bad that I really want to leave after the first hour watching.", {"cats": {"Positive Sentiment": 0}}),  ("Even free I won't see this movie again. Totally failure!",{"cats": {"Positive Sentiment": 0}}),  ("I think it is the worst movie I saw so far this year.",{"cats": {"Positive Sentiment": 0}})]] |

Check on any movie comment1 element:

| [11] | movie_comment1 [1] |
|   | ('This movie is great, the performance of Al Pacino is brilliant.',{'cats': {'Positive Sentiment': 1}}) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figb_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a warm light. | • Each training example (movie_coment1) is a tuple object consists of a text and a nested dictionary.• The dictionary contains a class category in a format recognized by spaCy.• The *cats* field means categories.• Include class category sentiment and its value. The value should always be a floating-point number. |

The code will introduce a class category selected for *TextCategorizer* component.

| [12] | **import** random**import** spacy**from** spacy.training **import** Example**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | • Import a built-in library random to shuffle dataset.• Import spaCy as usual, then import *example* to prepare training samples in spaCy format.• Import *TextCategorizer* model in the final statement. |

Initialize pipeline and *TextCategorizer* component.

When a new *TextCategorizer* component *tCategorizer* is created, use calling *add_label* method to introduce category sentiment to *TextCategorizer* component with examples.

The following code adds label to *TextCategorizer* component and initializes *TextCategorizer* model’s weights with training samples:

| [13] | **import** random**import** spacy**from** spacy.training **import** Example**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL*# Load the* *spaCy* *NLP model*nlp = spacy.load('en_core_web_md')*# Set the threshold and model*config = {  "threshold": 0.5,  "model": DEFAULT_SINGLE_TEXTCAT_MODEL}# Define TextCategorizer object (tCategorizer)tCategorizer = nlp.add_pipe("textcat", config=config) |

Let’s look at pipe_names:

| [14] | nlp.pipe_names |
|   | ['tok2vec','tagger','parser','attribute_ruler','lemmatizer','ner','textcat'] |

When a new *TextCategorizer* component textcat is created, use calling *add_label* method to introduce label sentiment to the *TextCategorizer* component and initialize this component with examples.

The following code adds a label to *TextCategorizer* component and initializes *TextCategorizer* model’s weights with training samples (*movie_comment_exp*):

| [15] | *# Create the two sentiment categories*tCategorizer.add_label("Positive Sentiment")tCategorizer.add_label("Negative Sentiment")*# Create the movie comment samples*movie_comment_exp = [Example.from_dict(nlp.make_doc(comments), category) **for** comments,category **in** movie_comment1]tCategorizer.initialize(**lambda**: movie_comment_exp, nlp=nlp) |

Let’s look at movie_comment_exp:

| [16] | movie_comment_exp |
|   | [{'doc_annotation': {'cats': {'Positive Sentiment': 1}, 'entities': ['O', 'O', 'O', 'O', 'O', 'O', 'O', 'O'], 'spans': {}, 'links': {}}, 'token_annotation': {'ORTH': ['This', 'movie', 'is', 'perfect', 'and', 'worth', 'watching', '.'], 'SPACY': [True, True, True, True, True, True, False, True], 'TAG': ['', '', '', '', '', '', '', ''], 'LEMMA': ['', '', '', '', '', '', '', ''], 'POS': ['', '', '', '', '', '', '', ''], 'MORPH': ['', '', '', '', '', '', '', ''], 'HEAD': [0, 1, 2, 3, 4, 5, 6, 7], 'DEP': ['', '', '', '', '', '', '', ''], 'SENT_START': [1, 0, 0, 0, 0, 0, 0, 0]}},{'doc_annotation': {'cats': {'Positive Sentiment': 1}, 'entities': ['O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O'], 'spans': {}, 'links': {}}, 'token_annotation': {'ORTH': ['This', 'movie', 'is', 'great', ',', 'the', 'performance', 'of', 'Al', 'Pacino', 'is', 'brilliant', '.'], 'SPACY': [True, True, True, False, True, True, True, True, True, True, True, False, False], 'TAG': ['', '', '', '', '', '', '', '', '', '', '', '', ''], 'LEMMA': ['', '', '', '', '', '', '', '', '', '', '', '', ''], 'POS': ['', '', '', '', '', '', '', '', '', '', '', '', ''], 'MORPH': ['', '', '', '', '', '', '', '', '', '', '', '', ''], 'HEAD': [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12], 'DEP': ['', '', '', '', '', '', '', '', '', '', '', '', ''], 'SENT_START': [1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]}},{'doc_annotation': {'cats': {'Positive Sentiment': 1}, 'entities': ['O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O', 'O'], 'spans': {}, 'links': {}}, 'token_annotation': {'ORTH': ['A', 'very', 'good', 'and', 'funny', 'movie', '.', 'It', 'should', … |

### 15.5.3 System Training

Training loop is all set to be defined.

First, disable other pipe components to allow only textcat to be trained.

Second, create an optimizer object by calling *resume_training* to keep the weights of existing statistical models.

Examine each epoch training example one by one and update the weights of textcat. Examine data for 20 epochs.

Try the whole program with training loop:

| [17] | movie_comment1 |
|   | [('This movie is perfect and worth watching. ',{'cats': {'Positive Sentiment': 1}}),('This movie is great, the performance of Al Pacino is brilliant.',{'cats': {'Positive Sentiment': 1}}),('A very good and funny movie. It should be the best this year!',{'cats': {'Positive Sentiment': 1}}),('This movie is so bad that I really want to leave after the first hour watching.',{'cats': {'Positive Sentiment': 0}}),("Even free I won't see this movie again. Totally failure!",{'cats': {'Positive Sentiment': 0}}),('I think it is the worst movie I saw so far this year.',{'cats': {'Positive Sentiment': 0}})] |

| [18] | *# Full implementation of the Movie Sentiment Analysis System***import** random**import** spacyfrom spacy.training **import** Example**from** spacy.pipeline.textcat **import** DEFAULT_SINGLE_TEXTCAT_MODEL*# Load the* *spaCy* *NLP model*nlp = spacy.load('en_core_web_md')*# Set the threshold and model*config = {  "threshold": 0.5,  "model": DEFAULT_SINGLE_TEXTCAT_MODEL}*# Create the* *TextCategorizer* *object (tCategorizer)*tCategorizer = nlp.add_pipe("textcat", config=config)*# Add the two movie sentiment categories*tCategorizer.add_label("Positive Sentiment")tCategorizer.add_label("Negative Sentiment")*# Create the movie sample comments*movie_comment_exp = [Example.from_dict(nlp.make_doc(comments), category) for comments,category in movie_comment1]tCategorizer.initialize(lambda: movie_comment_exp, nlp=nlp)*# Set the training epochs and loss values*epochs=20losses = {}*# Main program loop***with** nlp.select_pipes(enable="textcat"):  optimizer = nlp.resume_training()  **for** i **in** range(epochs):    random.shuffle(movie_comment1)    **for** comments, category **in** movie_comment1:      mdoc = nlp.make_doc(comments)      exp = Example.from_dict(mdoc, category)      nlp.update([exp], sgd=optimizer, losses=losses)    print("Epoch #",i, "Losses: ",losses) |
|   | Epoch # 0 Losses: {'textcat': 1.4457833915948868}Epoch # 1 Losses: {'textcat': 2.6075984984636307}Epoch # 2 Losses: {'textcat': 3.502597125247121}Epoch # 3 Losses: {'textcat': 4.506776508176699}Epoch # 4 Losses: {'textcat': 5.337087038293248}Epoch # 5 Losses: {'textcat': 6.35534223607101}Epoch # 6 Losses: {'textcat': 7.171283801217214}Epoch # 7 Losses: {'textcat': 8.18715655813412}Epoch # 8 Losses: {'textcat': 8.992988994691586}Epoch # 9 Losses: {'textcat': 10.04922488262389}Epoch # 10 Losses: {'textcat': 10.843044139094673}Epoch # 11 Losses: {'textcat': 11.831995705193918}Epoch # 12 Losses: {'textcat': 12.701028650988377}Epoch # 13 Losses: {'textcat': 13.476843157594317}Epoch # 14 Losses: {'textcat': 14.474409362490363}Epoch # 15 Losses: {'textcat': 15.255843693623234}Epoch # 16 Losses: {'textcat': 16.088656657451878}Epoch # 17 Losses: {'textcat': 16.996663642346313}Epoch # 18 Losses: {'textcat': 17.76832411575554}Epoch # 19 Losses: {'textcat': 18.6191813947854} |

### 15.5.4 System Testing

Let’s test a new text categorizer component, doc.cats property holds the class labels:

| [19] | *# Test 1: This movie sucks*test1 = nlp("This movie sucks and the worst I ever saw.")test1.cats |
|   | {'Positive Sentiment': 0.8156227469444275,'Negative Sentiment': 0.18437722325325012} |

| [20] | *# Test 2: I'll watch it again, how amazing.*test2 = nlp("This movie really very great!")test2.cats |
|   | {'Positive Sentiment': 0.8716222047805786,'Negative Sentiment': 0.1283777952194214} |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | The small dataset trained spaCy text classifier successfully for a binary text classification problem to perform correct sentiment analysis. Now, let’s perform multi-label classification |

### 15.5.5 Training TextCategorizer for Multi-Label Classification

Multi-label classification means the classifier can predict more than single-label for an example text. Naturally, the classes are not mutually exclusive.

Provide training samples with at least more than two categories to train a multiple labeled classifier.

Construct a small training set to train spaCy‘s *TextCategorizer* for multi-label classification. This time will form a set of movie reviews, where the multi-category is:

*   ACTION

*   SCIFI

*   WEEKEND

Here is a small sample dataset (*movie_comment2*):

| [21] | movie_comment2 = [  ("This movie is great for weekend watching.",{"cats": {"WEEKEND": True}}),  ("This a 100% action movie, I enjoy it.",{"cats": {"ACTION": True}}),  ("Avatar is the best Scifi movie I ever seen!",{"cats": {"SCIFI": True}}),  ("Such a good Scifi movie to watch during the weekend!",{"cats": {"WEEKEND": True, "SCIFI": True}}),  ("Matrix a great Scifi movie with a lot of action. Pure action, great!", {"cats": {"SCIFI": True, "ACTION": True}})] |

Check dataset first:

| [22] | movie_comment2 |
|   | [('This movie is great for weekend watching.', {'cats': {'WEEKEND': True}}),('This a 100% action movie, I enjoy it.', {'cats': {'ACTION': True}}),('Avatar is the best Scifi movie I ever seen!', {'cats': {'SCIFI': True}}),('Such a good Scifi movie to watch during the weekend!',{'cats': {'WEEKEND': True, 'SCIFI': True}}),('Matrix a great Scifi movie with a lot of action. Pure action, great!',{'cats': {'SCIFI': True, 'ACTION': True}})] |

| [23] | movie_comment2[1] |
|   | ('This a 100% action movie, I enjoy it.', {'cats': {'ACTION': True}}) |

Provide examples with a single-label, such as first example (the first sentence of *movie_comment2*, the second line of preceding code block), and examples with more than single-label, such as fourth example of *movie_comment2*.

Import after the training set is formed.

| [24] | **import** random**import** spacy**from** spacy.training **import** Example**from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODEL*# Load* *spaCy* *NLP model*nlp = spacy.load( 'en_core_web_md' ) |

Note that the last line has different code than the previous section. Import multi-label model instead of single-label model.

Next, add multi-label classifier component to nlp pipeline.

Also note that pipeline component name is textcat_multilabel as compared with previous section’s textcat:

| [25] | *# Set the threshold and model*config = {  "threshold": 0.5,  "model": DEFAULT_MULTI_TEXTCAT_MODEL}*# Create the* *TextCategorizer* *object (tCategorizer)*tCategorizer = nlp.add_pipe( "textcat_multilabel", config=config) |

Add categories to *TextCategorizer* component and initialize model like previous text classifier section.

Add three labels instead of one:

| [26] | *# Create the categorizer object with 3 categories*categories = ["SCIFI", "ACTION", "WEEKEND"]*# Using For Loop to add the 3 categories***for** category **in** categories:  tCategorizer.add_label(category)*# Create the movie comment sample for training*movie_comment_exp = [Example.from_dict(nlp.make_doc(comments), category) **for** comments,category **in** movie_comment2]*# Initializer the tCategorizer*tCategorizer.initialize(**lambda**: movie_comment_exp, nlp=nlp) |

Training loop is all set to be defined.

Code functions are like previous section’s code, the only difference is component name *textcat_multilabel* in the first line:

| [27] | *# Set the training epochs and loss values*epochs=20losses = {}*# Main Loop of the program***with** nlp.select_pipes(enable="textcat_multilabel"):  optimizer = nlp.resume_training()  **for** i **in** range(epochs):    random.shuffle(movie_comment2)    **for** comments, category in movie_comment2:      mdoc = nlp.make_doc(comments)      exp = Example.from_dict(mdoc, category)      nlp.update([exp], sgd=optimizer, losses=losses)    print(losses) |
|   | {'textcat_multilabel': 0.6435152161866426}{'textcat_multilabel': 0.6444572633295138}{'textcat_multilabel': 0.644508911859063}{'textcat_multilabel': 0.6445386177332972}{'textcat_multilabel': 0.6445531247200567}{'textcat_multilabel': 0.6445633990291366}{'textcat_multilabel': 0.6445710929335524}{'textcat_multilabel': 0.6445779604009196}{'textcat_multilabel': 0.6445835611851201}{'textcat_multilabel': 0.644588678256226}{'textcat_multilabel': 0.6445934303342438}{'textcat_multilabel': 0.6445977886109024}{'textcat_multilabel': 0.6446017611581358}{'textcat_multilabel': 0.644605454090792}{'textcat_multilabel': 0.6446089753232687}{'textcat_multilabel': 0.6446123319626418}{'textcat_multilabel': 0.6446155674397027}{'textcat_multilabel': 0.6446186350310477}{'textcat_multilabel': 0.6446215542191567}{'textcat_multilabel': 0.644624413417668 |

The output should look like the output of the previous section but use multiple categories for system training. Let’s test the new multi-label classifier:

| [28] | test3 = nlp("Definitely in my weekend scifi movie night list")test3.cats |
|   | {'SCIFI': 0.9721231460571289,'ACTION': 0.6180852055549622,'WEEKEND': 0.9213110208511353} |

| [29] | test4 = nlp("Go to watch action scifi movie this weekend.")test4.cats |
|   | {'SCIFI': 0.9883644580841064,'ACTION': 0.9022844433784485,'WEEKEND': 0.9972347617149353} |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Fige_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | Although sample size is small, the multiple text categorizer can classify two IMDB user comments correctly into three categories: SCIFI, ACTION, and WEEKEND. Note that over thousands of IMDB, user comments are required to perform satisfactory sentiment analysis in real situations |

This section has learnt how to train a spaCy’s *TextCategorizer* component for binary and multi-label text classifications.

Now, *TextCategorizer* will be trained on a real-world dataset for a sentiment analysis using IMDB user comments dataset.

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figf_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by eight chairs arranged in a circle, symbolizing a group meeting or collaborative session. The word "WORKSHOP" is written below in bold letters. | **Workshop 5.1** **Movie comments** **from IMDB.com**Movie comments is a significant classification in social media. This workshop constructs a simple movie comment classification with millions of user comments from IMDB.com, the world biggest movie social media platform1\. Try to collect 900 comments with 300 *Good*, 300 *Average,* and 300 *Bad* comments to train the system. Make sure they make sense or the system won’t function.2\. Construct a Multi-label Classification System to create three movie comments: *Good, average,* or *bad*.3\. Train system with at least 100 epochs.4\. Use 10 examples to test and see whether it works. |

## 15.6 Sentiment Analysis with spaCy

### 15.6.1 IMDB Large Movie Review Dataset

This section will work on a real-world dataset using IMDB ([2024](#533412_2_En_15_Chapter.xhtml_CR10)) Large Movie Reviews Dataset from Kaggle ([2024](#533412_2_En_15_Chapter.xhtml_CR11)).

The original *imdb_sup.csv* dataset has 50,000 rows. They need to down-size and select the first 5000 records into datafile imdb_5000.csv to speed up training. This movie reviews dataset consists of movie reviews, reviews sizes, IMDB Ratings (1–10), and Sentiment Ratings (0 or 1).

The dataset can be downloaded from workshop directory namely: imdb_sup.csv (complete dataset) or imdb_5000.csv (5000 records).

### 15.6.2 Explore the Dataset

Let’s have some understanding from dataset prior to sentiment analysis.

1.  1.

    First, import to read and visualize dataset:

| [30] | **import** pandas **as** pd**import** matplotlib.pyplot **as** plt**%**matplotlib inline |

1.  2.

    Read *imdb_5000.*csv datafile into a pandas DataFrame (*mcommentDF*) and output the shape of DataFrame:

| [31] | mcommentDF=pd.read_csv( 'imdb_5000.csv' ) |

| [32] | mcommentDF.shape |
|   | (5000, 3) |

Note: This IMDB movie reviews dataset contains 5000 records, each record has three fields’ attributes: *Review*, *Rating,* and *Sentiment*

1.  3.

    Examine rows and columns of dataset by printing the first few rows using *head()* method:

| [33] | mcommentDF.head() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figg_HTML.gif)A table displaying five movie reviews with corresponding ratings and sentiment scores. The reviews include comments like "Possible Spoilers" and "Read the book, forget the movie!" Ratings range from 1 to 2, and all sentiment scores are 0, indicating negative feedback. |

1.  4.

    Use *Review* and *Sentiment* columns only in this workshop. Hence, drop other columns that won't use, and call *dropna()* method to drop the rows with missing values:

| [34] | mcommentDF_clean = mcommentDF[[ 'Review', 'Sentiment' ]].dropna() |

| [35] | mcommentDF_clean.head() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figh_HTML.gif)A table displaying five movie reviews, each with a sentiment score of 0, indicating negative feedback. The reviews include warnings about spoilers, criticism of the movie compared to the book, and dissatisfaction with the script and filmmakers. |

1.  5.

    Let’s look at how review scores are distributed:

| [36] | axplot=mcommentDF.Rating.value_counts().plot(kind='bar', colormap="Paired")plt.show() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figi_HTML.gif)Bar chart displaying ratings from 1 to 10 on the x-axis and frequency on the y-axis. Rating 10 has the highest frequency at 1400, followed by rating 1 at 1000\. Ratings 8 and 9 have moderate frequencies around 500, while ratings 3, 4, 2, and 7 have lower frequencies, each under 500. |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figj_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. Users prefer to give a high rating, i.e., 8 or above, and 10 is the highest as shown.2\. It is better to select a sample set with an even distribution to balance sample data rating.3\. Check system performance first. If it is not as good as predicted, can use fine-tune sampling method to improve system performance. |

Here use the sentiments already labeled.

1.  6.

    Plot ratings distribution:

| [37] | axplot=mcommentDF.Sentiment.value_counts().plot (kind= 'bar', colormap="Paired")plt.show() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figk_HTML.gif)Bar chart displaying sentiment analysis results. The x-axis represents sentiment categories, with "1" indicating positive sentiment and "0" indicating negative sentiment. The y-axis shows the frequency of occurrences. The positive sentiment bar reaches just above 2500, while the negative sentiment bar is slightly above 2000, indicating more positive sentiments than negative. |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figl_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | Note that rating distribution has better results than the previous one, it has higher number of positive reviews, but negative reviews is also significant as shown |

After the dataset is processed, it can be reduced to a two-column dataset with negative and positive ratings. So, call *mcommentDF.head()* again and the following result is obtained:

| [38] | mcommentDF.head() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figm_HTML.gif)A table displaying five movie reviews with corresponding ratings and sentiment scores. The reviews include comments like "**Possible Spoilers**" and "Read the book, forget the movie!" Ratings range from 1 to 2, and all sentiment scores are 0, indicating negative feedback. |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Fign_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Complete dataset exploration and display review scores with class categories distribution. The dataset is ready to be processed. Drop unused columns and convert review scores to binary class labels. Let’s begin with the training procedure |

### 15.6.3 Training the TextClassfier

Use a multi-label classifier to train a binary text classifier this time.

1.  1.

    Import spaCy classes as follows:

| [39] | **import** spacy**import** random**from** spacy.training **import** Example**from** spacy.pipeline.textcat_multilabel **import** DEFAULT_MULTI_TEXTCAT_MODEL |

1.  2.

    Create a pipeline object nlp, define classifier configuration, and add *TextCategorizer* component to nlp with the following configuration:

| [40] | *# Load the* *spaCy* *NLP model*nlp = spacy.load( "en_core_web_md" )*# Set the threshold and model*config = {  "threshold": 0.5,  "model": DEFAULT_MULTI_TEXTCAT_MODEL}*# Create the* *TextCategorizer* *object (tCategorizer)*tCategorizer = nlp.add_pipe("textcat_multilabel", config=config) |

1.  3.

    When TextCategorizer object is available, create movie comment sample object as a list and load all user comments and categories into it.

| [41] | *# Create the* *IMDB* *movie comment sample object*movie_comment_exp = []*# Load all the* *IMDB* *user comments and categories***for** idx, rw **in** mcommentDF.iterrows():  comments = rw["Review"]  rating = rw["Sentiment"]  category = {"POS": **True**, "NEG": **False**} **if** rating == 1 **else**{"NEG": **True**, "POS": **False**}  movie_comment_exp.append(Example.from_dict(nlp.make_doc(comments), {"cats": category})) |

1.  4.

    Let’s check *movie_comment_exp*:

| [42] | movie_comment_exp[0] |
|   | {'doc_annotation': {'cats': {'NEG': True, 'POS': False}, 'entities': ['O', 'O', 'O', 'O', 'O', 'O'], 'spans': {}, 'links': {}}, 'token_annotation': {'ORTH': ['*', '*', 'Possible', 'Spoilers', '*', '*'], 'SPACY': [False, False, True, False, False, False], 'TAG': ['', '', '', '', '', ''], 'LEMMA': ['', '', '', '', '', ''], 'POS': ['', '', '', '', '', ''], 'MORPH': ['', '', '', '', '', ''], 'HEAD': [0, 1, 2, 3, 4, 5], 'DEP': ['', '', '', '', '', ''], 'SENT_START': [1, 0, 0, 0, 0, 0]}} |

1.  5.

    Use POS and NEG labels for positive and negative sentiment respectively. Introduce these labels to the new component and initialize it with examples.

| [43] | *# Add the two sentiment categories into tCategorizer*tCategorizer.add_label("POS")tCategorizer.add_label("NEG")tCategorizer.initialize(**lambda**: movie_comment_exp, nlp=nlp) |

| [44] | tCategorizer |
|   | <spacy.pipeline.textcat_multilabel.MultiLabel_TextCategorizer at 0x2791f978d70> |

1.  6.

    Define training loop by examining the training set for two epochs but can examine further if necessary. The following code snippet will train the new text categorizer component:

| [45] | *# Set the training epochs to 2 to save time*epochs = 2*# Main program loop***with** nlp.select_pipes(enable="textcat_multilabel"):  optimizer = nlp.resume_training()  **for** i **in** range(epochs):    random.shuffle(movie_comment_exp)    **for** exp **in** movie_comment_exp:      nlp.update([exp], sgd=optimizer) |

1.  7.

    Test how text classifier component works for two example sentences:

| [46] | test5 = nlp("This is the best movie that I have ever watched") |

| [47] | test5.cats |
|   | {'POS': 0.9747582674026489, 'NEG': 0.017647745087742805} |

| [48] | test6 = nlp("This movie is so bad") |

| [49] | test6.cats |
|   | {'POS': 0.11307813227176666, 'NEG': 0.8834090828895569} |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figo_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | Note both NEG and POS labels appeared in prediction results because it used a multi-label classifier. The results are satisfactory, but it can improve if the numbers for training epochs are increased. The first sentence has a high positive probability output, and the second sentence has predicted as negative with a high probability |

SpaCy’s text classifier component training is completed.

The next section will explore Kera, a popular deep leaning library, and how to write Keras code for text classification with another machine learning library—TensorFlow‘s Keras API.

## 15.7 Artificial Neural Network in a Nutshell

This workshop section will learn how to incorporate spaCy technology with ANN technology using TensorFlow and its Keras package (Géron [2019](#533412_2_En_15_Chapter.xhtml_CR9); Kedia and Rasu [2020](#533412_2_En_15_Chapter.xhtml_CR12); TensorFlow [2024](#533412_2_En_15_Chapter.xhtml_CR22)).

A typical ANN has:

1.  1.

    Input layer consists of input neurons, or nodes

2.  2.

    Hidden layer consists of hidden neurons, or nodes

3.  3.

    Output layer consists of output neurons, or nodes

ANN will learn knowledge by its network weights update through network training with sufficient sample inputs and target outputs pairs. The network can predict or match unseen inputs to corresponding output result after it had sufficient training to a predefined accuracy. A typical ANN architecture is shown in Fig. [15.3](#533412_2_En_15_Chapter.xhtml_Fig3).![](images/533412_2_En_15_Chapter/533412_2_En_15_Fig3_HTML.png)

Diagram of a neural network with two input nodes on the left, three hidden layers each containing three nodes, and one output node on the right. Arrows indicate the flow of information from inputs through the network to the output.

Fig. 15.3

System architecture of ANN

## 15.8 An Overview of TensorFlow and Keras

TensorFlow (Géron [2019](#533412_2_En_15_Chapter.xhtml_CR9); TensorFlow [2024](#533412_2_En_15_Chapter.xhtml_CR22)) is a popular Python tool widely used for machine learning. It has huge community support and great documentation available at TensorFlow official site (TensorFlow [2024](#533412_2_En_15_Chapter.xhtml_CR22)), while Keras ([2024](#533412_2_En_15_Chapter.xhtml_CR11)) is a Python-based deep learning tool that can be integrated with Python platforms such as TensorFlow, Theano, and CNTK.

TensorFlow 1 was disagreeable to symbolic graph computations and other low-level computations, but TensorFlow 2 initiated great changes in machine learning methods allowing developers to use Keras‘with TensorFlow’s low-level methods. Keras is popular in R&D because it supports rapid prototyping and user-friendly API to neural network architectures (Kedia and Rasu [2020](#533412_2_En_15_Chapter.xhtml_CR12); Srinivasa-Desikan [2018](#533412_2_En_15_Chapter.xhtml_CR21)).

Neural networks are commonly used for computer vision and NLP tasks including object detection, image classification, scene understanding, text classification, POS tagging, text summarization, and natural language generation.

TensorFlow 2 will be used to study the details of a neural network architecture for text classification with tf.keras implementation throughout this section.

## 15.9 Sequential Modeling with LSTM Technology

LSTM is one of the significant recurrent networks used in various machine learning applications such as NLP applications nowadays (Ekman [2021](#533412_2_En_15_Chapter.xhtml_CR6); Korstanje [2021](#533412_2_En_15_Chapter.xhtml_CR14)).

RNNs are special neural networks that can process sequential data in steps.

All inputs and outputs are independent but not for text data in neural networks. Every word’s presence depends on neighboring words, e.g., a word is predicted by considering all preceding predicted words and stored the past sequence token of words within an LTSM cell in a machine translation task. An LSTM is showed in Fig. [15.4](#533412_2_En_15_Chapter.xhtml_Fig4).![](images/533412_2_En_15_Chapter/533412_2_En_15_Fig4_HTML.png)

Diagram illustrating a recurrent neural network (RNN) structure. On the left, a single block labeled "A" with arrows looping back to itself, indicating recurrence, processes input \(x_t\) and outputs \(h_t\). On the right, the unfolded RNN shows a sequence of blocks labeled "A" connected in series. Each block processes inputs \(x_0, x_1, x_2, \ldots, x_t\) and outputs \(h_0, h_1, h_2, \ldots, h_t\), demonstrating the flow of information through time steps.

Fig. 15.4

RNN with LSTM technology

An LSTM cell is moderately complex than an RNN cell, but computation logic is identical. A diagram of an LSTM cell is shown in Fig. [15.5](#533412_2_En_15_Chapter.xhtml_Fig5). Note that input and output steps are identical to RNN counterparts:![](images/533412_2_En_15_Chapter/533412_2_En_15_Fig5_HTML.png)

Diagram of a Long Short-Term Memory (LSTM) cell, showing the flow of information. The cell includes input \(x_t\), previous hidden state \(h_{t-1}\), and outputs \(h_t\) and \(h_{t+1}\). Inside the cell, operations include multiplication, addition, and activation functions like sigmoid (\(\sigma\)) and hyperbolic tangent (\(tanh\)). The diagram illustrates how data is processed through gates to update and output the hidden state.

Fig. 15.5

Architecture of LSTM cell

Keras has extensive support for RNN variations GRU, LSTM and simple API for training RNNs. RNN variations are crucial for NLP tasks as language data’s nature is sequential, i.e., text is a sequence of words, speech is a sequence of sounds, and so on.

Since the type of statistical model has been identified in the design, it can transform a sequence of words into a word IDs sequence and build vocabulary with Keras preprocessing module simultaneously.

## 15.10 Keras Tokenizer in NLP

Text is a sequence of words or characters data. A sentence can be fed by a tokens sequence. Hence, tokens are to be vectorized first by the following steps:

1.  1.

    Tokenize each utterance and turn these utterances into a sequence of tokens.

2.  2.

    Build a vocabulary from set of tokens presented in Step 1\. These are tokens to be recognized by neural network design.

3.  3.

    Create a vocabulary and assign ID to each token.

4.  4.

    Map token vectors with corresponding token-IDs.

Let’s look at a short example of a corpus for three sentences:

| [50] | testD = [ "I am going to buy a gift for Christmas tomorrow morning.","Yesterday my mom cooked a wonderful meal.","Jack promised he would remember to turn off the lights." ] |

| [51] | testD |
|   | ['I am going to buy a gift for Christmas tomorrow morning.','Yesterday my mom cooked a wonderful meal.','Jack promised he would remember to turn off the lights.'] |

Let’s tokenize words into utterances:

| [52] | **import** spacy*# Load the NLP model*nlp = spacy.load("en_core_web_md")*# Create the utterances object*utterances = [[token.text **for** token **in** nlp(utterance)] **for** utterance **in** testD]**for** utterance **in** utterances:  utterance |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figp_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | All tokens of Doc object generated by calling nlp(sentence) are iterated in the preceding code. Note that punctuation marks have not been filtered as this filtering depends on the task, e.g., punctuation marks such as '!', correlate to the result in sentiment analysis, they are preserved in this example |

Build vocabulary and token sequences into token-ID sequences using *Tokenizer* as shown:

| [53] | ***# Import Tokenizer*****from** tensorflow.keras.preprocessing.text **import** Tokenizer*# Create tokenizer object (ktoken)*ktoken = Tokenizer(lower=True) |

| [54] | ktoken.fit_on_texts(testD)ktoken |
|   | <keras.src.legacy.preprocessing.text.Tokenizer at 0x278fbd58c90> |

| [55] | ktoken.word_index |
|   | {'to': 1, 'i': 2, 'am': 3, 'going': 4, 'buy': 5, 'some': 6, 'gift': 7, 'for': 8, 'christmas': 9, 'tomorrow': 10, 'morning': 11, 'yesterday': 12, 'my': 13, 'mom': 14,'cooked': 15, 'a': 16, 'wonderful': 17, 'meal': 18, 'john': 19, 'promised': 20,'he': 21, 'would': 22, 'remember': 23, 'turn': 24, 'off': 25, 'the': 26, 'lights': 27} |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figq_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | The following are performed in the above codes:1\. Import tokenizer from Keras text preprocessing module.2\. Create a tokenizer object (*ktoken*) with parameter lower = true, which means tokenizer should lower all words for vocabulary formation.3\. Call *ktoken.fit_on_texts* on data to form vocabulary. *fit_on_text* work on a tokens sequence; input should always be a list of tokens.4\. Examine vocabulary by printing *ktoken.word_index*. *Word_index* is a dictionary where keys are vocabulary tokens and values are token-IDs. |

Call *ktoken.texts_to_sequences()* method to retrieve a token-ID.

Notice that the input to this method should always be a list, even if a single token is fed.

Feed one-word input as a list (notice list brackets) in the following code segment:

| [56] | ktoken.texts_to_sequences(["Christmas"]) |
|   | [[9]] |

| [57] | ktoken.texts_to_sequences(["cooked", "meal"]) |
|   | [[15], [18]] |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figr_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. Note token-IDs start from 1 and not 0\. 0 is a reserved value, which means a padding value with specific meaning.2\. Keras cannot process utterances of different lengths, hence need to pad all utterances.3\. Pad each sentence of dataset to a maximum length by adding padding utterances either at the start or end of utterances.4\. Keras inserts 0 for the padding which means it’s a padding value without a token. |

Let’s understand how padding works with a simple example.

| [58] | # Import the pad_sequences package**from** tensorflow.keras.preprocessing.sequence **import** pad_sequences*# Create the utterance sequences*seq_utterance = [[7], [8,1], [9,11,12,14]]*# Define Maximum Length (MLEN)*MLEN=4*# Pad the utterance sequences.*pad_sequences(seq_utterance, MLEN, padding="post") |
|   | array([[ 7, 0, 0, 0],  [ 8, 1, 0, 0],  [ 9, 11, 12, 14]]) |

| [59] | pad_sequences(seq_utterance, MLEN, padding="pre") |
|   | array([[ 0, 0, 0, 7],  [ 0, 0, 8, 1],  [ 9, 11, 12, 14]]) |

Call pad_sequences on this sequences list and every sequence is padded with zeros so that its length reaches MAX_LEN = 4 which is the length of the longest sequence. Then pad sequences from the right or left with *post* and *pre* options. Sentences with post option are padded in the preceding code, hence the sentences are padded from the right.

When these sequences are organized, the complete text preprocessing steps are as follows:

| [60] | *# Import the Tokenizer and pad sequences package***from** tensorflow.keras.preprocessing.text **import** Tokenizer**from** tensorflow.keras.preprocessing.sequence **import** pad_sequences*# Create the token object*ktoken = Tokenizer(lower=**True**)ktoken.fit_on_texts(testD)*# Create the sequence utterance object*sutterance = ktoken.texts_to_sequences(testD)MLEN=7*# Pad the utterance sequences*pseq_utterance = pad_sequences(sutterance, MLEN, padding="post")pseq_utterance |
|   | array([[ 5, 6, 7, 8, 9, 10, 11],  [12, 13, 14, 15, 16, 17, 18],  [22, 23, 1, 24, 25, 26, 27]]) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figs_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Transform utterances into a token-IDs sequence for tokens vectorization so that utterances will be ready to feed into neural network |

### 15.10.1 Embedding Words

Tokens can be transformed into token vectors. Embedding tokens into vectors occurred via a lookup embedding table. Each row holds a token vector indexed by token-IDs, hence the flow of obtaining a token vector is as follows:

1.  1.

    token->token-ID: A token-ID is assigned with each token with Keras‘Tokenizer in previous section. Tokenizer holds all vocabularies and maps each vocabulary token to an ID.

2.  2.

    token-ID->token vector: A token-ID is an integer that can be used as an index to embed table’s rows. Each token-ID corresponds to one row and when a token vector is required, first obtain its token-ID and lookup in the embedding table rows with this token-ID.

A sample of embedding words into token vectors is shown in Fig. [15.6](#533412_2_En_15_Chapter.xhtml_Fig6).![](images/533412_2_En_15_Chapter/533412_2_En_15_Fig6_HTML.png)

Diagram illustrating the process of converting a token to a token-vector using an embedding table. The word "food" is assigned a Token-ID of 11, which corresponds to row 11 in the embedding table. This row is then used to generate the token-vector for "food."

Fig. 15.6

A sample of embedding words into token vectors

Remember when a list of utterances began in the previous section:

1.  1.

    Each utterance is divided into tokens and built a vocabulary with Keras‘Tokenizer.

2.  2.

    The Tokenizer object held a token index with a token->token-ID mapping.

3.  3.

    When a token-ID is obtained, lookup to embedding table rows with this token-ID to acquire a token vector.

4.  4.

    This token vector is fed to neural network.

There are several steps to transform sentences into vectors as training a neural network is complex.

An LSTM neural network architecture can be designed to perform model training after these preliminary steps.

## 15.11 Movie Sentiment Analysis with LTSM Using Keras and spaCy

This section will demonstrate the design of LSTM-based RNN text classifier for sentiment analysis with steps below:

1.  1.

    Data retrieval and preprocessing.

2.  2.

    Tokenize review utterances with padding.

3.  3.

    Create utterances pad sequence and put it into input layer.

4.  4.

    Vectorize each token and verify by token-ID in embedding layer.

5.  5.

    Input token vectors into LSTM.

6.  6.

    Train LSTM network.

Let’s start by recalling the dataset again.

*   **Step 1: Dataset**

IMDB movie reviews identical dataset from sentiment analysis with spaCy section will be used. They had already been processed with *pandas* and condensed into two columns with binary labels.

Reload reviews table and perform data preprocessing as done in previous section to ensure the data is up to date:

| [61] | **import** pandas **as** pd**import** matplotlib.pyplot **as** plt**%**matplotlib inline*# Create the movie comment DataFrame and display the statistics*mcommentDF=pd.read_csv('imdb_5000.csv')mcommentDF = mcommentDF[['Review','Sentiment']].dropna()axplot=mcommentDF.Sentiment.value_counts().plot(kind='bar', colormap="Paired")plt.show() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figt_HTML.gif)Bar chart showing sentiment analysis results with two bars. The first bar, labeled "1," represents positive sentiment with a height of approximately 2600\. The second bar, labeled "0," represents negative sentiment with a height of around 2100\. The y-axis ranges from 0 to 3000, and the x-axis is labeled "Sentiment." |

Here is how *mcommentDF* dataset should look:

| [62] | mcommentDF.head() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figu_HTML.gif)A table displaying five movie reviews, each with a sentiment score of 0, indicating negative feedback. The reviews include comments like "**Possible Spoilers**," "Read the book, forget the movie!" and "What a script, what a story, what a mess!" Each review is paired with a sentiment score in a separate column. |

Next, extract review text and review label from each dataset row and add them into Python lists:

| [63] | # Import spaCy**import** spacy# Load the spaCy NLP modelnlp = spacy.load("en_core_web_md") |

| [64] | *# Create movie comment sample and categories objects*movie_comment_exp = []categories = []*# Perform Tokenization***for** idx, rw **in** mcommentDF.iterrows():  comments = rw["Review"]  rating = rw["Sentiment"]  categories.append(rating)  mtoks = [token.text **for** token **in** nlp(comments)]  movie_comment_exp.append(mtoks) |

| [65] | movie_comment_exp[0] |
|   | ['*', '*', 'Possible', 'Spoilers', '*', '*'] |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figv_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | Note that a list of words to *movie_comment_exp* has been added, hence each element of this list is a list of tokens. Next, invoke Keras‘tokenizer on this tokens list to build vocabulary |

*   **Step 2: Data and vocabulary preparation**

Since the dataset had already been processed, tokenize dataset sentences and build a vocabulary.

1.  1.

    Import necessary Python packages.

| [66] | # Import Tokenizer, pad_sequences**from** tensorflow.keras.preprocessing.text **import** Tokenizer**from** tensorflow.keras.preprocessing.sequence **import** pad_sequences**import** numpy **as** np |

1.  2.

    Feed *ktoken* into token list and convert them into IDs by calling *texts_to_sequences*:

| [67] | *# Create ktoken and perform tokenization*ktoken = Tokenizer(lower=**True**)ktoken.fit_on_texts(movie_comment_exp)*# Create utterance sequences object*seq_utterance = ktoken.texts_to_sequences(movie_comment_exp) |

1.  3.

    Pad short utterance sequences to a maximum length of 50\. This will truncate long reviews to 50 words:

| [68] | *# Set the max length to 50*MLEN = 50*# Create pad utterance sequence object*ps_utterance = pad_sequences(seq_utterance, MLEN, padding="post") |

1.  4.

    Convert this list of reviews and labels to numpy arrays:

| [69] | *# Convert the ps_utterance into numpy arrays*ps_utterance = np.array(ps_utterance)*# Create the category list (catlist)*catlist = np.array(categories) |

| [70] | catlist = catlist.reshape(catlist.shape[0], 1) |

| [71] | catlist.shape |
|   | (5000, 1) |

All basic preparation works are completed at present to create an LSTM network and input data.

Load TensorFlow Keras related modules:

| [72] | *# Import the* *LSTM* *model and the optimizers***from** tensorflow.keras.models **import** Model**from** tensorflow.keras.layers **import** Input, LSTM, Dense, Embedding**from** tensorflow.keras **import** optimizers |

*   **Step 3: Implement the Input Layer**

| [73] | utterance_input = Input(shape=(**None**,)) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figw_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. | Don’t confuse ***None*** as input shape. Here, *None* means that the dimension can be any scalar number. So, use this expression when Keras infers the input shape |

*   **Step 4: Implement the Embedding Layer**

Create an Embedding Layer as follows:

| [74] | *# Create the Embedding_Layer*embedding = Embedding(input_dim = len(ktoken.word_index)+1, output_dim = 100)(utterance_input) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figx_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. When defining embedding layer, input dimension should always be tokens number in the vocabulary (+1 because the indices start from 1 and not 0\. Index 0 is reserved for padding value).2\. Here, 100 is selected as the output shape, hence token vectors for vocabulary tokens will be 100-dimensional. Popular numbers for token vector dimensions are 50, 100, and 200 depending on task complexity. |

### 15.11.1 Step 5: Implement the LSTM Layer

Create LSTM_Layer:

| [75] | *# Create the* *LSTM**_Layer*LSTM_layer = LSTM(units=256)(embedding) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figy_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | Here, *units* = 256 is the dimension of hidden state. LSTM output shape and hidden state shape are identical due to LSTM architecture. |

### 15.11.2 Step 6: Implement the Output Layer

When a 256-dimensional vector from LSTM layer has obtained, it will be condensed into a 1-dimensional vector (possible values of this vector are 0 and 1, which are class labels):

| [76] | *# Create the Output Layer*outlayer = Dense(1, activation="sigmoid")(LSTM_layer) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figz_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a warm light. | A sigmoid function is an S-shaped function used as an activation function to map its input to a [0–1] range in output layer. It is commonly used in many neural networks |

### 15.11.3 Step 7: System Compilation

After the model has defined, it is required to compile with an optimizer, a loss function, and an evaluation metric:

| [77] | *# Create the* *IMDB* *User Review* *LSTM* *Model (imdb_mdl)*imdb_mdl = Model(inputs=[utterance_input],outputs=[outlayer]) |

Let’s look at an *imdb_mdl* model setup:

| [78] | imdb_mdl.summary() |
|   | ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figaa_HTML.gif)A table displaying the architecture of a functional model with four layers. The layers include an input layer with an unspecified output shape and zero parameters, an embedding layer with an output shape of (None, None, 100) and 1,874,400 parameters, an LSTM layer with an output shape of (None, 256) and 365,568 parameters, and a dense layer with an output shape of (None, 1) and 257 parameters. The total number of parameters is 2,240,225, all of which are trainable, with no non-trainable parameters. |

Next, invoke model compilation:

| [79] | imdb_mdl.compile(optimizer="adam", loss="binary_crossentropy", metrics=["accuracy"]) |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figab_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. Use adaptive moment estimation (ADAM) as optimizer for LSTM training for imdb_mdl LSTM model.2\. Use binary cross-entropy as loss function.3\. A list of supported performance metrics can be found in Keras official site (Keras [2024](#533412_2_En_15_Chapter.xhtml_CR13)). |

*   **Step 8: Model Fitting and Experiment Evaluation**

Feed *imdb_mdl* model to data with 5 epochs to reduce time:

| [80] | *# Model fitting by using 5 epochs*imdb_mdl.fit(x=ps_utterance,   y=catlist,   batch_size=64,   epochs=5,   validation_split=0.3) |
|   | Epoch 1/5**55/55** _______________________**5s** 63ms/step - accuracy: 0.5956 - loss: 0.6616 - val_accuracy: 0.7520 - val_loss: 0.5091Epoch 2/5**55/55** _______________________ **3s** 60ms/step - accuracy: 0.8932 - loss: 0.2779 - val_accuracy: 0.7907 - val_loss: 0.4508Epoch 3/5**55/55**_______________________ **3s** 60ms/step - accuracy: 0.9634 - loss: 0.1304 - val_accuracy: 0.7953 - val_loss: 0.4469Epoch 4/5**55/55** _______________________ **3s** 61ms/step - accuracy: 0.9791 - loss: 0.0845 - val_accuracy: 0.7587 - val_loss: 0.7780Epoch 5/5**55/55**_______________________**3s** 61ms/step - accuracy: 0.9955 - loss: 0.0204 - val_accuracy: 0.7507 - val_loss: 0.9288[51]:<keras.src.callbacks.history.History at 0x1e7345f4690> |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figac_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. x is a list of *ps_utterance* for network training and y is the list of categories (catlist). The epochs parameter is set to 5 to process 5 passes over the data,2\. Data has been processed 5 times in parameter batch_size = 64 means a batch of 64 training utterances are fed into the memory at a time due to memory limitations.3\. The *validation_split* = 0.3 means 70% of the dataset is used for training and 30% is used for system validation.4\. An experiment validation accuracy rate of 0.7793 is acceptable for a basic LSTM network training for 5 epochs only. |

| ![](images/533412_2_En_15_Chapter/533412_2_En_15_Figad_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, symbolizing a meeting or collaborative environment. The word "WORKSHOP" is displayed below the icon. | **Workshop 5.2 Further Exploration of** **LSTM** **model on Movie Sentiment Analysis**1\. Follow Workshop 15.1 logic and use rating (0–10) field of IMDB movie reviews dataset to reconstruct an LSTM for sentiment analysis into three categories: Positive, neutral, and negative.2\. Verify training performance.3\. Experiment with the code further by placing dropout layers at different locations such as after embedding layer or, after LSTM layer.4\. Try different values for embedding dimensions such as 50, 150, and 200 to observe change in accuracy.5\. Experiment with different values instead of 256 at LSTM layer’s hidden dimension. Try different parameters for each to perform simulations and see whether the best configuration can be found. |

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_16](https://doi.org/10.1007/978-981-96-3208-4_16)

# 16. Workshop#6 Transformers with spaCy and TensorFlow (Hour 11–12)

Raymond Lee^([1](#533412_2_En_16_Chapter.xhtml_Aff2) [ ](#533412_2_En_16_Chapter.xhtml_ContactOfAuthor2))(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, ChinaRaymond LeeEmail: [raymondshtlee@uic.edu.cn](mailto:raymondshtlee@uic.edu.cn)

## 16.1 Introduction

In Chap. [8](#533412_2_En_8_Chapter.xhtml), the basic concept about transfer learning, its motivation, and related background knowledge such as *RNN* with *Transformer* *Technology* and *BERT* *model* are introduced.

This workshop will learn about the latest topic *Transformers* in NLP, and how to use them with TensorFlow and spaCy. First, will learn about Transformers and Transfer learning. Second, will learn about a commonly used Transformer architecture—Bidirectional *Encoder* *Representations from Transformers (**BERT**)* as well as how BERT Tokenizer and WordPiece algorithms work.

Further, will learn how to start with pre-trained transformer models of HuggingFace library (HuggingFace [2024](#533412_2_En_16_Chapter.xhtml_CR11)) and practice to fine-tune HuggingFace Transformers with TensorFlow and Keras (TensorFlow [2024](#533412_2_En_16_Chapter.xhtml_CR21); Keras [2024](#533412_2_En_16_Chapter.xhtml_CR14)) followed by how spaCy v3.0 (spaCy [2024](#533412_2_En_16_Chapter.xhtml_CR18)) integrates transformer models as pre-trained pipelines. These techniques and tools will be used in the last workshop for building a Q&A chatbot.

Hence, this workshop will cover the following topics:

*   Transformers and Transfer Learning

*   Understanding BERT

*   Transformers and TensorFlow

*   Transformers and spaCy

## 16.2 Technical Requirements

In this workshop, Transformers, TensorFlow, and spaCy (TensorFlow [2024](#533412_2_En_16_Chapter.xhtml_CR21); spaCy [2024](#533412_2_En_16_Chapter.xhtml_CR18)) are to be installed in own PC/notebook computer. Please ensure that the following Python packages are installed before starting the workshop:

*   Python (demo version 3.11.9)

*   spacy (demo version 3.4.4)

*   keras (demo version 3.3.3)

*   transformers (demo version 4.44.2)

*   tensorflow (demo version 2.17.0)

*   tf-keras (demo version 2.17.0)

*   torch (demo version 2.4.1)

*   torchvision (demo version 0.19.1)

*   spacy-transformers (demo version 1.3.5)

*   numPy (demo version 1.26.4)

*   pandas (demo version 2.2.2)

*   matplotlib (demo version 3.9.2)

If these packages are not installed on PC/laptop, use pip install xxx command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_16_Chapter.xhtml_CR16)).

## 16.3 Transformers and Transfer Learning in a Nutshell

Transformer in NLP is an innovative idea which aims to solve sequential modeling tasks and target problems introduced by Long-Short-Term-Memory (LSTM) architecture (Ekman [2021](#533412_2_En_16_Chapter.xhtml_CR6); Korstanje [2021](#533412_2_En_16_Chapter.xhtml_CR15)).

It is a contemporary machine learning concept and architecture introduced by Vaswani et al. ([2017](#533412_2_En_16_Chapter.xhtml_CR23)) in a research paper *Attention Is All You Need*. It explained that “The Transformer is the first transduction model relying entirely on self-attention to compute representations of its input and output without using sequence-aligned RNNs or convolution.”

Transduction in this context means transforming input words to output words by transforming input words and sentences into vectors. A transformer is trained on a large corpus such as Wiki or news. These vectors will be used to convey information regarding word semantics, sentence structures, and sentence semantics for downstream tasks.

Word vectors like Glove and FastText are already trained on Wikipedia corpus that can be used in semantic similarity calculations, hence, Transfer Learning means to import knowledge from pre-trained word vectors or pre-trained statistical models.

Transformers offer many pre-trained models to perform NLP tasks such as text classification, text summarization, question answering, machine translation, and natural language generation in over 100 languages. It aims to make state-of-the-art NLP accessible to everyone (Bansal [2021](#533412_2_En_16_Chapter.xhtml_CR4); Rothman [2022](#533412_2_En_16_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_2_En_16_Chapter.xhtml_CR22); Yıldırım and Asgari-Chenaghlu [2021](#533412_2_En_16_Chapter.xhtml_CR24)).

A list of Transformer models provided by HuggingFace ([2024](#533412_2_En_16_Chapter.xhtml_CR11)) is shown in Fig. [16.1](#533412_2_En_16_Chapter.xhtml_Fig1). Each model is named with a combination of architecture names such as BERT or DistilBert, possibly a language code, i.e., en, de, multilingual, which is located at the left side of the figure, and information regarding whether the model is cased or uncased, i.e., distinguish between uppercase and lowercase characters.![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig1_HTML.png)

Hugging Face interface displaying various machine learning tasks, libraries, datasets, languages, and models. Tasks include Fill-Mask, Question Answering, and Summarization. Libraries shown are PyTorch and TensorFlow. Datasets include common_voice and wikipedia. Languages supported are English, Spanish, and more. Models listed are distilbert-base-uncased, roberta-large, and others, with details like update dates and usage statistics. The search bar is visible for models, datasets, and users.

Fig. 16.1

Sample Input Texts and their corresponding Output Class Labels

Task names are also listed on the left-hand side. Each model is labeled with a task name such as text classification or machine translation for the Q&A chatbot.

## 16.4 Why Transformers?

Let’s review text classification with spaCy in LSTM architecture.

LSTMs work for modeling text effectively, but there are shortcomings:

*   LSTM architecture has difficulties in learning long texts sometimes. Statistical dependencies in a long text have problems represented by LSTM because it can fail to recall words processed earlier as time steps progress.

*   LSTMs are sequential which means that a single word can process at each time step but is impossible to parallelize learning process causing bottleneck.

Transformers address these problems by not using recurrent layers at all; their architecture is different from LSTM architecture (Bansal [2021](#533412_2_En_16_Chapter.xhtml_CR4); Rothman [2022](#533412_2_En_16_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_2_En_16_Chapter.xhtml_CR22); Yıldırım and Asgari-Chenaghlu [2021](#533412_2_En_16_Chapter.xhtml_CR24)). A Transformer architecture has an input encoder block at the left, called encoder, and an output decoder at the right, called decoder as shown in Fig. [16.2](#533412_2_En_16_Chapter.xhtml_Fig2).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig2_HTML.png)

Diagram of a transformer model architecture showing the encoder and decoder stacks. The encoder consists of layers with "Multi-Head Attention" and "Feed Forward" blocks, each followed by "Add & Norm" operations. The decoder includes similar layers with an additional "Masked Multi-Head Attention" block. Both encoder and decoder use "Positional Encoding" added to their respective embeddings. The decoder outputs probabilities through a "Linear" layer followed by "Softmax." Inputs and outputs are labeled, with arrows indicating data flow.

Fig. 16.2

Transformer architecture

The architecture is catered for a machine translation task, input is a sequence of words from source language, and output is a sequence of words in the target language. Encoder generates a vector representation of input words and passes them to decoder where the word vector transfer is represented by an arrow from encoder block to decoder block direction. The decoder extracts input word vectors, transforms output words into word vectors, and generates the probability of each output word.

There are feedforward layers, which are dense layers in encoder and decoder blocks used for text classification with spaCy. The innovative transformers can place in a Multi-Head Attention block to create a dense representation for each word with self-attention mechanism. This mechanism relates each word in input sentence to other words in the input sentence. Word embedding is calculated by taking a weighted average of other words’ embeddings, and each word significance can be calculated in input sentence to enable the architecture focus on each input word sequentially.

A self-attention mechanism of how input words at the left-hand side attend input word *it* at the right-hand side is shown in Fig. [16.3](#533412_2_En_16_Chapter.xhtml_Fig3). Dark colors represented relevance, phrase *the animal* are related to *it* than other words in the sentence. This signified transformer can resolve many semantic dependencies in a sentence and is used in different tasks such as text classification and machine translation since they have several architectures depending on tasks. BERT is a popular architecture to be used.![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig3_HTML.png)

A visualization of attention weights in a neural network model, showing connections between words in the sentence "The animal didn't cross the street because it was too tired." The diagram highlights the word "it" with lines indicating its relationship to other words in the sentence. The interface includes options for selecting layers and attention types.

Fig. 16.3

Illustration of the self-attention mechanism

## 16.5 An Overview of BERT Technology

### 16.5.1 What Is BERT?

BERT is introduced in a Google’s original research paper published by Devlin et al. ([2019](#533412_2_En_16_Chapter.xhtml_CR5)), the complete Google BERT model can be downloaded from Google’s GitHub archive (GoogleBert [2024](#533412_2_En_16_Chapter.xhtml_CR9)).

It has the following output features (Bansal [2021](#533412_2_En_16_Chapter.xhtml_CR4); Rothman [2022](#533412_2_En_16_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_2_En_16_Chapter.xhtml_CR22); Yıldırım and Asgari-Chenaghlu [2021](#533412_2_En_16_Chapter.xhtml_CR24)):

*   Bidirectional: Each input sentence text data training is processed from left to right and from right to left.

*   Encoder: An encoder encodes input sentence.

*   Representations: A representation is a word vector.

*   Transformers: A transformer-based architecture.

BERT is a trained transformer encoder stack. The input is a sentence, and the output is a sequence of word vectors. Word vectors are contextual which means that a word vector is assigned to a word based on an input sentence. In short, BERT outputs contextual word representations as shown in Fig. [16.4](#533412_2_En_16_Chapter.xhtml_Fig4).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig4_HTML.png)

Diagram illustrating word sense disambiguation for the word "bank." Two arrows diverge from a vector representation, labeled with numbers [0.1, -0.4, 0.8, ...]. One arrow points to "open a bank account," and the other to "sit on a bank," showing different meanings based on context.

Fig. 16.4

Word vector for the word “bank”

It is noted that word *bank* has different meanings in these two sentences, word vectors are the same because Glove and FastText are static. Each word has only one vector and vectors are saved to a file after training. Then, these pre-trained vectors can be downloaded to our application. BERT word vectors are dynamic on the contrary. It can generate different word vectors for the same word depending on input sentence. Word vectors generated by BERT are shown in Fig. [16.5](#533412_2_En_16_Chapter.xhtml_Fig5) against the counterpart shown in Fig. [16.4](#533412_2_En_16_Chapter.xhtml_Fig4).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig5_HTML.png)

The image shows two phrases with corresponding vectors. The phrase "open a bank account" points downward to the vector [0.9, -0.4, 0.1, ...]. The phrase "sit on a bank" points downward to the vector [1.6, 0.7, -0.1, ...]. This illustrates different contexts for the word "bank" with associated numerical representations.

Fig. 16.5

Two distinct word vectors generated by BERT for the same word *bank* in two different contexts

### 16.5.2 BERT Architecture

BERT is a transformer encoder stack, which means several encoder layers are stacked on top of each other. The first layer initializes word vectors randomly, and then each encoder layer transforms output of the previous encoder layer. Figure [16.6](#533412_2_En_16_Chapter.xhtml_Fig6) illustrates two BERT model sizes: BERT Base and BERT Large.![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig6_HTML.png)

Diagram comparing BERT Base and BERT Large models. BERT Base has 12 encoder layers, while BERT Large has 24 encoder layers. Each model is represented by a vertical stack of boxes labeled "ENCODER," indicating the number of layers. The BERT Base stack is shorter, reflecting fewer layers compared to the taller BERT Large stack.

Fig. 16.6

BERT Base and Large architectures (having 12 and 24 encoder layers respectively)

BERT Base and BERT Large have 12 and 24 encoder layers to generate word vectors sizes of 768 and 1024 comparatively.

BERT outputs word vectors for each input word. A high-level overview of BERT inputs and outputs is illustrated in Fig. [16.7](#533412_2_En_16_Chapter.xhtml_Fig7). It showed that BERT input should be in a special format to include special tokens such as CLS.![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig7_HTML.png)

Diagram of a transformer model with three encoder layers labeled 1, 2, and 12\. Each layer is connected to input tokens represented by boxes. The tokens are labeled "CLS," "Prime," "Minister," and "Johnson," with arrows pointing from each token to the encoder layers, indicating data flow.

Fig. 16.7

BERT model input word and output word vectors

### 16.5.3 BERT Input Format

After learning BERT basic architecture, let’s look at how to generate output vectors using BERT.

BERT input format can represent a single sentence and a pair of sentences in a single sequence of tokens (for tasks such as question answering and semantic similarity, we input two sentences to the model).

BERT works with a special tokens class and a special tokenization algorithm called WordPiece.

There are several types of special tokens [CLS], [SEP], and [PAD]:

*   [CLS] is the first special token type for every input sequence. This token is a quantity of input sentences for classification tasks but disregard non-classification tasks.

*   [SEP] is a sentence separator. If the input is a single sentence, this token will be placed at the end of sentence, i.e., [CLS] sentence [SEP], or to separate two sentences, i.e., [CLS] sentence1 [SEP] sentence2 [SEP].

*   [PAD] is a special token for padding. The padding values can generate sentences from dataset with equal length. BERT receives sentences with fixed length only, hence, padding short sentences is required prior feeding to BERT. The tokens maximum length can feed to BERT is 512.

It was learnt that a sentence can feed to Keras model one word at a time, input sentences can be tokenized into words using spaCy tokenizer, but BERT works differently as it uses WordPiece tokenization. A *word piece* is literally a piece of a word.

WordPiece algorithm breaks down words into several subwords, its logic behind is to break down complex/long tokens into tokens, e.g., the word *playing* is tokenized as play + ##ing. A ## character is placed before every word piece to indicate that this token is not a word from language’s vocabulary but is a word piece.

Let’s look at some examples:

playing play, ##ing

played play, ##ed

going go, ##ing

vocabulary = [play,go, ##ing, ##ed]

It can concise language vocabulary as WordPiece groups common subwords.

WordPiece tokenization can divide rare/unseen words into their subwords.

After input sentence is tokenized and special tokens are added, each token is converted to its ID and feed token ID sequences to BERT.

An input sentence transformed into BERT input format is illustrated in Fig. [16.8](#533412_2_En_16_Chapter.xhtml_Fig8).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig8_HTML.png)

Flowchart illustrating the tokenization process in natural language processing. The process starts with the phrase "characteristically confident," which is broken into tokens: "characteristic," "##ally," and "confident." Special tokens "CLS" and "SEP" are added, forming a sequence: "CLS," "characteristic," "##ally," "confident," "SEP." These tokens are then replaced with their corresponding IDs: 101, 7987, 2716, 9588, 102\. Arrows indicate the progression through each step, with labels "break words into tokens," "add special tokens," and "replace tokens with their IDs."

Fig. 16.8

Transforming an input sentence into BERT input format

BERT Tokenizer has several methods to perform above tasks, but it has an encoding method that combines these steps into a single step.

### 16.5.4 How to Train BERT?

BERT originators stated that “We then train a large model (12-layers to 24-layers Transformer) on a large corpus (Wikipedia + BookCorpus) for a long time (1 M update steps), and that’s BERT.” in Google Research’s BERT GitHub repository (GoogleBert [2024](#533412_2_En_16_Chapter.xhtml_CR9)).

BERT is trained by masked language model (MLM) and NSP.

Language modeling is the task of predicting the next token given the sequence of previous tokens. For example, given the sequence of words *Yesterday I visited*, a language model can predict the next token as one of the tokens *church*, *hospital*, *school*, and so on.

MLM is different. A percentage of tokens are masked randomly to replace a [MASK] token and presume MLM predicts the masked words.

BERT’s MLM is implemented as follows:

1.  1.

    Select 15 input tokens randomly.

2.  2.

    About 80% of selected tokens are replaced by [MASK].

3.  3.

    About 10% of selected tokens are replaced by another token from vocabulary.

4.  4.

    About 10% remain unchanged.

A training sentence to LMM example is as follows:

[CLS] Yesterday I [MASK] my friend at [MASK] house [SEP]

NSP is the task of predicting the next sentence given by an input sentence. There are two sentences fed to BERT and presume BERT predicts sentences order if second sentence is followed by first sentence.

An input of two sentences separated by a [SEP] token to NSP example is as follows:

[CLS] A man robbed a [MASK] yesterday [MASK] 8 o'clock [SEP] He [MASK] the bank with 6 million dollars [SEP]

Label = IsNext

It showed that the second sentence can follow the first sentence; hence, the predicted label is IsNext.

Here is another example:

[CLS] Rabbits like to [MASK] carrots and [MASK] leaves [SEP] [MASK] Schwarzenegger is elected as the governor of [MASK] [SEP]

Label= NotNext

This example showed that the pair of sentences generate a *NotNext* label without contextual or semantical relevance.

## 16.6 Transformers with TensorFlow

Pre-trained transformer models are provided to program developers in open sources by many organizations including Google (GoogleBert [2024](#533412_2_En_16_Chapter.xhtml_CR9)), Facebook (Facebook-transformer [2024](#533412_2_En_16_Chapter.xhtml_CR7)), and HuggingFace (HuggingFace-transformer [2024](#533412_2_En_16_Chapter.xhtml_CR12)).

HuggingFace is an AI company that focuses on NLP apportioned to open source.

These pre-trained models and agreeable interfaces can integrate transformers into Python code, as interfaces are compatible with either PyTorch or TensorFlow or both. HuggingFace‘s pre-trained transformers and their TensorFlow interface to transformer models will be used in this workshop.

### 16.6.1 HuggingFace Transformers

This section will explore HuggingFace‘s pre-trained models, TensorFlow interface, and its conventions. HuggingFace offers several models as in Fig. [16.1](#533412_2_En_16_Chapter.xhtml_Fig1). Each model is dedicated to tasks such as text classification, question answering, and sequence-to-sequence modeling.

A HuggingFace documentation of a distilbert-base-uncased-distilled-squad model is shown in Fig. [16.9](#533412_2_En_16_Chapter.xhtml_Fig9). A Question Answering task tag is assigned to the upper left corner in the documentation followed by supporting deep learning libraries PyTorch, TensorFlow, TFLite, TFSavedModel, training dataset, e.g., squad, model language, e.g., en for English; the license and base model’s name, e.g., DistilBERT.![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig9_HTML.png)

The image shows a webpage from Hugging Face featuring the "distilbert-base-uncased-distilled-squad" model. It includes tags for Question Answering, PyTorch, TensorFlow, TF Lite, TF SavedModel, squad, en, apache-2.0, and distilbert. The model card section describes it as a fine-tuned checkpoint of DistilBERT-base-uncased, achieving an F1 score of 86.9 on the dev set, compared to 88.5 for the bert-base-uncased version.

Fig. 16.9

Documentation of the distilbert-base-uncased-distilled-squad model

Some models are trained with similar algorithms that belong to an identical model family. For example, the DistilBERT family has many models such as distilbert-base-uncased and distilbert-multilingual-cased. Each model name includes information such as casing to distinguish uppercase/lowercase or model language such as en, de, or multilingual.

HuggingFace documentation provides information about each model family with individual model’s API in detail. Lists of available models and BERT model architecture variations are shown in Fig. [16.10](#533412_2_En_16_Chapter.xhtml_Fig10).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig10_HTML.png)

A blue interface displays a list of AI models on the left, including ALBERT, Auto Classes, BART, BARThez, BERT, Bertweet, BertGeneration, and BigBird. The BERT model is expanded, showing options on the right such as Overview, BertConfig, BertTokenizer, BertTokenizerFast, Bert specific outputs, BertModel, BertForPreTraining, BertModelLMHeadModel, BertForMaskedLM, BertForNextSentencePrediction, and BertForSequenceClassification.

Fig. 16.10

Lists of the available models (left-hand side) and BERT model variations (right-hand side)

BERT model has many task variations such as text classification, question answering, and NSP.

Each of these models is obtained by placing extra layers atop of BERT output as these outputs are a sequence of word vectors for each word of input sentences.

For example, a BERTForSequenceClassification model is obtained by placing a dense layer atop of BERT word vectors.

### 16.6.2 Using the BERT Tokenizer

BERT uses the WordPiece algorithm for tokenization to ensure that each input word is divided into subwords.

Let’s look at how to prepare input data with HuggingFace library.

| [1] | *# Import transformer package***from** transformers **import** BertTokenizer*# Create bert_tokenizer and sample utterance (utt1) and tokens (tok1)*btokenizer = BertTokenizer.from_pretrained('bert-base-uncased')utt1 = "He lived characteristically idle and romantic."utt1 = "[CLS] " + utt1 + " [SEP]"tok1 = btokenizer.tokenize(utt1) |

| [2] | *# Display bert tokens*tok1 |
|   | ['[CLS]','he','lived','characteristic','##ally','idle','and','romantic','.','[SEP]'] |

| [3] | *# Convert bert tokens to ids (id1)*id1 = btokenizer.convert_tokens_to_ids(tok1)id1 |
|   | [101, 2002, 2973, 8281, 3973, 18,373, 1998, 6298, 1012, 102] |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. Import BertTokenizer. Note that different models have different tokenizers, e.g., XLNet model’s tokenizer is called XLNetTokenizer.2\. Call from_pretrained method on tokenizer object and provide model’s name. Needless to download pre-trained bert-base-uncased (or model) as this method downloads model by itself.3\. Call tokenize method. It tokenizes sentences by dividing all words into subwords.4\. Print tokens to examine subwords. The words *he*, *lived*, *idle*, exist in Tokenizer’s vocabulary are to be remained. *Characteristically* is a rare word that does not exist in Tokenizer’s vocabulary. Thus, tokenizer splits this word into subwords *characteristic* and *##ally*. Notice that *##ally* starts with characters *##* to emphasize that this is a piece of word.5\. Call convert_tokens_to_ids. |

Since [CLS] and [SEP] tokens must add to the beginning and end of input sentence, it is required to add them manually for the preceding code, but these preprocessing steps can perform in a single step.

BERT provides a method called encode that can:

*   add CLS and SEP tokens to input sentence

*   tokenize sentence by dividing tokens into subwords

*   converts tokens to their token IDs

Call encode method on input sentence directly as follows:

| [4] | **from** transformers **import** BertTokenizerbtokenizer = BertTokenizer.from_pretrained('bert-base-uncased')utt2 = "He lived characteristically idle and romantic."id2 = btokenizer.encode(utt2)print(id2) |
|   | [101, 2002, 2973, 8281, 3973, 18,373, 1998, 6298, 1012, 102] |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figb_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | This code segment outputs token IDs in a single step instead of step-by-step. The result is a python list |

Since all input sentences in a dataset must have equal length because BERT cannot process variable-length sentences, padding the longest sentence from dataset into short sentences is required using the parameter "padding='longest'".

Writeup conversion codes are also required if a TensorFlow tensor is used instead of a plain list. HuggingFace library provides *encode_plus* to combine all these steps into the single method as follows:

| [5] | **from** transformers **import** BertTokenizerbtokenizer = BertTokenizer.from_pretrained('bert-base-uncased')utt3 = "He lived characteristically idle and romantic."encoded = btokenizer.encode_plus(  text=utt3,  add_special_tokens=**True**,  padding='longest',  return_tensors="tf")id3 = encoded["input_ids"]print(id3) |
|   | tf.Tensor([[ 101 2002 2973 8281 3973 18373 1998 6298 1012 102]], shape=(1, 10), dtype=int32) |

Call *encode_plus* to input sentence directly. It is padded to a length of 10 including special tokens [CLS] and [SEP]. The output is a direct TensorFlow tensor with token IDs.

Verify parameter list of *encode_plus()* by:

| [6] | btokenizer.encode_plus**?** |
|   | **Signature:**btokenizer**.**encode_plus**(**  text**:** Union**[**str**,** List**[**str**],** List**[**int**]],**  text_pair**:** Union**[**str**,** List**[**str**],** List**[**int**],** NoneType**] = None,**  add_special_tokens**:** bool **= True,**  padding**:** Union**[**bool**,** str**,** transformers**.**utils**.**generic**.**PaddingStrategy**] = False,**  truncation**:** Union**[**bool**,** str**,** transformers**.**tokenization_utils_base**.**TruncationStrategy**] = None,**  max_length**:** Optional**[**int**] = None,**  stride**:** int **= 0,**  is_split_into_words**:** bool **= False,**  pad_to_multiple_of**:** Optional**[**int**] = None,**  return_tensors**:** Union**[**str**,** transformers**.**utils**.**generic**.**TensorType**,** NoneType**] = None,**  return_token_type_ids**:** Optional**[**bool**] = None,**  return_attention_mask**:** Optional**[**bool**] = None,**  return_overflowing_tokens**:** bool **= False,**  return_special_tokens_mask**:** bool **= False,**  return_offsets_mapping**:** bool **= False,**  return_length**:** bool **= False,**  verbose**:** bool **= True,**  ******kwargs**,****) ->** transformers**.**tokenization_utils_base**.**BatchEncoding… |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | BERT tokenizer provides several methods on input sentences. Data preparation is not straightforward, but practice makes perfect. Try out code examples with own text |

It is ready to process transformed input sentences to BERT model and obtain BERT word vectors.

### 16.6.3 Word Vectors in BERT

This section will examine BERT model output as they are a sequence of word vectors assigned by one vector per input word. BERT has a special output format. Let’s look at the code first.

| [7] | **from** transformers **import** BertTokenizer, TFBertModelbtokenizer = BertTokenizer.from_pretrained('bert-base-uncased')bmodel = TFBertModel.from_pretrained("bert-base-uncased")utt4 = "He was idle."encoded = btokenizer.encode_plus(  text=utt4,  add_special_tokens=**True**,  padding='longest',  max_length=10,  return_attention_mask=**True**,  return_tensors="tf")id4 = encoded["input_ids"]outputs = bmodel(id4) |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is illuminated against a white background. | • Import TFBertModel.• Initialize BERT model with a BERT-base-uncased pre-trained model.• Transform input sentence to BERT input format with encode_plus, and capture result tf.Tensor in the input variable.• Feed sentence to BERT model and capture output with the output’s variables. |

BERT model output is a tuple of two elements. Let’s print the shapes of output pair:

| [8] | print(outputs[0].shape) |
|   | (1, 6, 768) |

| [9] | print(outputs[1].shape) |
|   | (1, 768) |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Fige_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. Shape, i.e., batch size, sequence length, and hidden size is the first element of output. A batch size is the number of sentences that can feed to model instantly. When one sentence is fed, the batch size is 1\. The sequence length is 10 because sentence is fed max_length=10 to the tokenizer and padded to length of 10\. hidden_size is a BERT parameter. BERT architecture has 768 hidden layers size to produce word vectors with 768 dimensions. Hence, the first output element contains 768-dimensional vectors per word means it contains 10 words x 768-dimensional vectors.2\. The second output is only one vector of 768-dimension. This vector is the word embedding of [CLS] token. Since [CLS] token is an aggregate of the whole sentence, this token embedding is regarded as embeddings pooled version of all words in the sentence. The shape of output tuple is always the batch size, hidden_size. It is to collect [CLS] token's embedding per input sentence basically. |

When BERT embeddings are extracted, they can be used to train text classification model with TensorFlow and tf.keras.

## 16.7 Revisit Text Classification Using BERT

Some of the codes will be used from the previous workshop, but this time the code is shorter because the embedding and LSTM layers will be replaced by BERT to train a binary text classifier and tf.keras.

This section will use an email log dataset *emails.csv* for spam mail classification found in the NLP Workshop6 GitHub repository (NLPGitHub [2024](#533412_2_En_16_Chapter.xhtml_CR16)).

### 16.7.1 Data Preparation

Before Text Classification model using BERT is created, let’s prepare the data first just like being learnt in the previous workshop:

1.  1.

    Import related modules:

| [10] | **import** pandas **as** pd**import** numpy **as** np**import** tensorflow**from** tensorflow.keras.layers **import** Dense, Input**from** tensorflow.keras.models **import** Model |

1.  2.

    Read eamils.csv datafile.

| [11] | emails=pd.read_csv("emails.csv",encoding='ISO-8859-1')emails.head() |
|   | ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figf_HTML.gif)A table displaying email subjects and their spam classification. Each row includes a subject line and a spam indicator, with all entries marked as spam. Examples include "Subject: naturally irresistible your corporate" and "Subject: the stock trading gunslinger fanny." The spam column consistently shows the number 1, indicating spam status. |

1.  3.

    Use dropna() to remove records with missing contents.

| [12] | emails=emails.dropna()emails=emails.reset_index(drop=**True**)emails.columns = ['text','label']emails.head() |
|   | ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figg_HTML.gif)A table displaying email subjects and their corresponding labels. Each row includes a subject line, such as "naturally irresistible your corporate," and a label marked as "1." The table suggests categorization or classification of email content, possibly indicating spam or promotional messages. |

### 16.7.2 Start the BERT Model Construction

1.  4.

    Import BERT models and tokenizer:

| [13] | **from** transformers **import** BertTokenizer, TFBertModel, BertConfig, TFBertForSequenceClassificationbert_tokenizer = BertTokenizer.from_pretrained("bert-base-uncased")bmodel = TFBertModel.from_pretrained("bert-base-uncased") |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figh_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. Import BertTokenizer and BERT model, TFBertModel.2\. Initialize both tokenizer and BERT model with a pre-trained bert-base-uncased model. Note that model’s name starts with TF as names of all HuggingFace pre-trained models for TensorFlow start with TF. Please pay attention to this when using other transformer models. |

1.  5.

    Process input data with BertTokenizer:

| [14] | emails.head() |
|   | ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figi_HTML.gif)A table displaying email subjects and their corresponding labels. Each row contains a subject line, such as "naturally irresistible your corporate," and a label, all marked as "1." The table suggests categorization of emails, possibly indicating spam detection. |

1.  6.

    Double check databank to see whether data has:

| [15] | messages=emails['text']labels=emails['label']len(messages),len(labels) |
|   | (5728, 5728) |

1.  7.

    Use BERT Tokenizer:

| [16] | input_ids = []attention_masks = []for msg in messages:  bert_inp = bert_tokenizer.encode_plus(    msg,    add_special_tokens=True,    max_length=64,    padding='max_length',    truncation=True,max_length    return_attention_mask=True  )  input_ids.append(bert_inp['input_ids'])  attention_masks.append(bert_inp['attention_mask'])input_ids = np.asarray(input_ids)attention_masks = np.array(attention_masks)labels = np.array(labels) |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figj_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | Note: This snippet will generate token IDs for each input sentence of the dataset and append them to a list. Tags are a list of category labels, consisting of 0 and 1\. We then convert the python lists, input_ids, and labels into numpy arrays to feed them to the Keras model |

1.  8.

    Define Keras model using the following lines:

| [17] | # Custom BERT Layer to handle input/output properlyclass BertLayer(Layer):  def __init__(self, bert_model):    super(BertLayer, self).__init__()    self.bert_model = bert_model  def call(self, inputs):    input_ids, attention_mask = inputs    return self.bert_model(input_ids=input_ids, attention_mask=attention_mask)[1] # Pooled output (CLS token)# Define the model architectureinput_ids_layer = Input(shape=(64,), dtype=tf.int32, name="input_ids")attention_mask_layer = Input(shape=(64,), dtype=tf.int32, name="attention_mask")# Pass inputs to the custom BERT layerbert_outputs = BertLayer(bmodel)([input_ids_layer, attention_mask_layer])# Add a classification layeroutputs = Dense(units=1, activation="sigmoid")(bert_outputs)# Create the modelmodel = Model(inputs=[input_ids_layer, attention_mask_layer], outputs=outputs)# Compile the modeladam = tf.keras.optimizers.Adam(learning_rate=2e-5, epsilon=1e-08)model.compile(loss="binary_crossentropy", metrics=["accuracy"], optimizer=adam) |

1.  9.

    Perform model fitting and use 1 epoch to save time:

| [18] | # Summary of the modelmodel.summary()# Train the modelmodel.fit([input_ids, attention_masks], labels, epochs=1, batch_size=1) |
|   | ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figk_HTML.gif)A table displays the architecture of a functional model with four layers: "input_ids" and "attention_mask" as InputLayers with output shapes of (None, 64), "bert_layer" as BertLayer with an output shape of (None, 768), and "dense" as Dense with an output shape of (None, 1). The "bert_layer" connects to "input_ids" and "attention_mask," while "dense" connects to "bert_layer." The model has a total of 769 parameters, all trainable. Below the table, training metrics show 5728 steps, 223 seconds per step, accuracy of 0.7612, and loss of 0.5341. |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figl_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | A BERT-based text classifier using less than 10 lines of code is to:1\. Define input layer to input sentences to model. The shape is 64 because each input sentence has 64 tokens in length. Pad each sentence to 64 tokens when encode_plus method is called.2\. Feed input sentences to BERT model.3\. Extract second output of BERT output at the third line. Since BERT model’s output is a tuple, the first element of output tuple is a sequence of word vectors, and the second element is a single vector that represents the whole sentence called pooled output vector. Bert[1] extracts pooled output vector which is a vector of shape (1, 768).4\. Squash pooled output vector to a vector of shape 1 by a sigmoid function which is the class label.5\. Define Keras model with inputs and outputs.6\. Compile model.7\. Fit Keras model. |

BERT model accepts one line only but can transfer enormous knowledge of Wiki corpus to model. This model obtains an accuracy of 0.96 at the end of the training. A single epoch is usually fitted to the model due to BERT overfits a moderate size corpus.

The rest of the code handles compiling and fitting Keras model as BERT has a huge memory requirement as can be seen by RAM requirements of Google Research’s GitHub archive (GoogleBert-Memory, [2024](#533412_2_En_16_Chapter.xhtml_CR10)).

The training code operates for about an hour on a local machine, where bigger datasets require more time even for one epoch.

This section will learn how to train a Keras model with BERT from scratch.

## 16.8 Transformer Pipeline Technology

HuggingFace Transformers library provides pipelines to assist program developers and benefit from transformer code immediately without custom training. A pipeline is a combination of a tokenizer and a pre-trained model.

HuggingFace provides models for various NLP tasks, its HuggingFace pipelines offer:

*   Sentiment analysis (Agarwal [2020](#533412_2_En_16_Chapter.xhtml_CR1); Siahaan and Sianipar [2022](#533412_2_En_16_Chapter.xhtml_CR20)).

*   Question answering (Rothman [2022](#533412_2_En_16_Chapter.xhtml_CR17); Tunstall et al. [2022](#533412_2_En_16_Chapter.xhtml_CR22)).

*   Text summarization (Albrecht et al. [2020](#533412_2_En_16_Chapter.xhtml_CR2); Kedia and Rasu [2020](#533412_2_En_16_Chapter.xhtml_CR13)).

*   Translation (Arumugam and Shanmugamani [2018](#533412_2_En_16_Chapter.xhtml_CR3); Géron [2019](#533412_2_En_16_Chapter.xhtml_CR8)).

This section will explore pipelines for sentiment analysis and question answering.

### 16.8.1 Transformer Pipeline for Sentiment Analysis

Let’s start examples on sentiment analysis:

| [19] | from transformers import pipelinenlp = pipeline("sentiment-analysis")utt5 = "I hate I am being a worker in the desert."utt6 = "I like you who are beautiful and kind."result1 = nlp(utt5)result2 = nlp(utt6) |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figm_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | The following steps are taken in the preceding code snippet:1\. Import pipeline function from transformers’ library. This function creates pipeline objects with task name given as a parameter. Hence, a sentiment analysis pipeline object nlp is created by calling this function on the second line.2\. Define two example sentences with negative and positive sentiments. Then feed these sentences to the pipeline object nlp. |

Check outputs:

| [20] | result1 |
|   | [{'label': 'NEGATIVE', 'score': 0.9276903867721558}] |

| [21] | result2 |
|   | [{'label': 'POSITIVE', 'score': 0.9998767375946045}] |

### 16.8.2 Transformer Pipeline for QA System

Next, will perform a question answering. Let’s see the code:

| [22] | **from** transformers **import** pipelinenlp = pipeline("question-answering")res = nlp({  'question': 'What is the name of this book ?',  'context': "I'll publish my new book Natural Language Processing soon."})print(res) |
|   | {'score': 0.9857430458068848, 'start': 25, 'end': 52, 'answer': 'Natural Language Processing'} |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Fign_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base and is set against a plain white background. | Again, import pipeline function to create a pipeline object nlp. A context which has identical background information for the model is required for question-answering tasks to the model• Request the model about this book’s name after giving information of *this new publication will be available soon*.• The answer is *natural language processing*, as expected.• Try your own examples as simple exercise. |

HuggingFace transformers studies are completed. Let’s move on to the final section to see what spaCy offers on transformers.

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figo_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circle of chairs, suggesting a meeting or collaborative environment. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 6.1 Revisit Sentiment Analysis using** **Transformer** **Technology**1\. Use either previous workshop databank or another to import databank for sentiment analysis.2\. Try to implement sentiment analysis using previous and Transformer technology learnt in this workshop.3\. Compare performances and analysis (bonus). |

## 16.9 Transformer and spaCy

SpaCy v3.0 had released new features and components. It has integrated transformers into spaCy NLP pipeline to introduce one more pipeline component called Transformer. This component allows users to use all HuggingFace models with spaCy pipelines. A spaCy NLP pipeline without transformers is illustrated in Fig. [16.11](#533412_2_En_16_Chapter.xhtml_Fig11).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig11_HTML.png)

Flowchart illustrating a natural language processing (NLP) pipeline. It starts with "Text" on the left, followed by a series of processes: "tokenizer," "tagger," "parser," "ner" (named entity recognition), and additional steps, leading to "Doc" on the right. Each step is represented by an arrow, indicating the sequential processing of text data.

Fig. 16.11

Vector-based spaCy pipeline components

A transformer-based pipeline component is illustrated in Fig. [16.12](#533412_2_En_16_Chapter.xhtml_Fig12).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig12_HTML.png)

A flowchart illustrating a text processing pipeline. The process starts with "Text" and proceeds through several stages: "transformer," "ner" (named entity recognition), "textcat" (text categorization), and others, before resulting in "Doc." Arrows indicate the direction of data flow.

Fig. 16.12

Transformed-based spaCy pipeline components

Transformer-based models and v2 style models are listed under Models page of the documentation (spaCy-model [2024](#533412_2_En_16_Chapter.xhtml_CR19)) in English model for each supported language. Transformer-based models have various sizes and pipeline components like v2 style models. Also, each model has corpus and genre information like v2 style models. An example of an English transformer-based language model from Models page is shown in Fig. [16.13](#533412_2_En_16_Chapter.xhtml_Fig13).![](images/533412_2_En_16_Chapter/533412_2_En_16_Fig13_HTML.png)

The image shows details of the "en_core_web_trf" English transformer pipeline based on roberta-base. It includes components like transformer, tagger, parser, NER, attribute ruler, and lemmatizer. The language is English, type covers vocabulary, syntax, entities, and vectors, and the genre is written text such as blogs, news, and comments. The size is 438 MB. The pipeline and components are listed similarly, with no vectors present. Sources are from OntoNotes 5, authored by Explosion, and licensed under MIT.

Fig. 16.13

spaCy English transformer-based language models

It showed that the first pipeline component is a transformer that generates word representations and deals with WordPiece algorithm to tokenize words into subwords. Word vectors are fed to the rest of the pipeline.

Downloading, loading, and using transformer-based models are identical to v2 style models.

English has two pre-trained transformer-based models, en_core_web_trf and en_core_web_lg currently. Let’s start by downloading the en_core_web_trf model:

python3 -m spacy download en_core_web_trfImport spaCy module and transformer-based model:

| [23] | **import** spacy**import** torch**import** spacy_transformersnlp = spacy.load("en_core_web_trf") |

After loading model and initializing pipeline, use this model the same way as in v2 style models:

| [24] | utt7 = nlp("I visited my friend Betty at her house.")utt7.ents |
|   | (Betty,) |

| [25] | **for** word **in** utt7:  print(word.pos_, word.lemma_) |
|   | PRON IVERB visitPRON myNOUN friendPROPN BettyADP atPRON herNOUN housePUNCT . |

These features related to the transformer component can be accessed by *._trf_data.trf_data* which contain word pieces, input ids, and vectors generated by the transformer.

Let’s examine the features one by one:

| [26] | utt8 = nlp("It went there unwillingly.") |

| [27] | utt8._.trf_data.wordpieces |
|   | WordpieceBatch(strings=[['<s>', 'It', 'Ġwent', 'Ġthere', 'Ġunw', 'ill', 'ingly', '.', '</s>']], input_ids=array([[ 0, 243, 439, 89, 10963, 1873, 7790, 4, 2]]), attention_mask=array([[1., 1., 1., 1., 1., 1., 1., 1., 1.]], dtype=float32), lengths=[9], token_type_ids=None) |

There are five elements: word pieces, input IDs, attention masks, lengths, and token type IDs in the preceding output.

Word pieces are subwords generated by WordPiece algorithm. The word pieces of this sentence are as follows:

<s>ItGwentGthereGunwIllingly.</s>

The first and last tokens are special tokens used at the beginning and end of the sentence. The word *unwillingly* is divided into three subwords—*unw*, *ill*, and *ingly*. A G character is used to mark word boundaries. Tokens without G are subwords, such as *ill* and *ingly* in the preceding word piece list, except first word in the sentence marked by <‘s’ > .

Input IDs have identical meanings which are subword IDs assigned by the transformer’s tokenizer.

The attention mask is a list of 0 s and 1 s for pointing the transformer to tokens it should notice. 0 corresponds to PAD tokens, while all other tokens should have a corresponding 1.

Lengths refer to the length of sentence after dividing it into subwords. Here is 9 but notice that len(doc) outputs is 5, while spaCy always operates on linguistic words.

*token_type_ids* are used by transformer tokenizers to mark sentence boundaries of two sentences input tasks such as question and answering. Since there is only one text provided, this feature is inapplicable.

Token vectors are generated by transformer, doc._.trf_data.tensors which contain transformer output, a sequence of word vectors per word, and the pooled output vector. Please refer to Obtaining BERT word vectors section if necessary.

| [28] | utt8._.trf_data.tensors[0].shape |
|   | (1, 9, 768) |

| [29] | utt8._.trf_data.tensors[1].shape |
|   | (1, 768) |

| ![](images/533412_2_En_16_Chapter/533412_2_En_16_Figp_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | The first element of tuple is the vectors for tokens. Each vector is 768-dimensional; hence 9 words produce 9 × 768-dimensional vectors. The second element of tuple is the pooled output vector which is an aggregate representation for input sentence, and the shape is 1 × 768 |

spaCy provides user-friendly API and packaging for complicated models such as transformers. Transformer integration is a validation of using spaCy for NLP.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2025R. LeeNatural Language Processing [https://doi.org/10.1007/978-981-96-3208-4_17](https://doi.org/10.1007/978-981-96-3208-4_17)

# 17. Workshop#7 Building Chatbot with TensorFlow and Transformer Technology (Hour 13–14)

Raymond Lee^([1](#533412_2_En_17_Chapter.xhtml_Aff2)  )(1)Faculty of Science and Technology, Beijing Normal-Hong Kong Baptist University, Zhuhai, China

## 17.1 Introduction

In the previous 6 NLP workshops, we studied NLP implementation tools and techniques ranging from tokenization, N-gram generation to semantic and sentiment analysis with various key NLP Python enabling technologies: NLTK, spaCy, TensorFlow and contemporary Transformer Technology. This final workshop will explore how to integrate them for the design and implementation of a domain-based chatbot system on a movie domain.

This workshop will explore:

1.  1.

    Technical requirements for chatbot system.

2.  2.

    Knowledge domain—the Cornell Large Movie Conversation Dataset is a well-known conversation dataset with over 200,000 movie dialogues of 10,000+ movie characters (Cornell [2024](#533412_2_En_17_Chapter.xhtml_CR6); Cornell_Movie_Corpus [2024](#533412_2_En_17_Chapter.xhtml_CR7)).

3.  3.

    A step-by-step Movie Chatbot system implementation which involve movie dialogue preprocessing, model construction, attention learning, system integration with spaCy, TensorFlow, Keras and Transformer Technology, an important tool in NLP system implementation (Bansal [2021](#533412_2_En_17_Chapter.xhtml_CR4); Devlin et al. [2019](#533412_2_En_17_Chapter.xhtml_CR8); Géron [2019](#533412_2_En_17_Chapter.xhtml_CR14); Rothman [2022](#533412_2_En_17_Chapter.xhtml_CR26); Tunstall et al. [2022](#533412_2_En_17_Chapter.xhtml_CR32); Yıldırım and Asgari-Chenaghlu [2021](#533412_2_En_17_Chapter.xhtml_CR35)).

4.  4.

    Evaluation metrics with real-time chat examples.

## 17.2 Technical Requirements

In this workshop, transformers, TensorFlow, and spaCy (TensorFlow [2024](#533412_2_En_17_Chapter.xhtml_CR30); spaCy [2024](#533412_2_En_17_Chapter.xhtml_CR280)) are to be installed in PC/notebook computer. Please ensure that the following Python packages are installed before starting the workshop:

*   Python (demo version 3.11.9)

*   spacy (demo version 3.4.4)

*   keras (demo version 3.3.3)

*   transformers (demo version 4.44.2)

*   tensorflow (demo version 2.17.0)

*   tensorflow_datasets (demo version 4.9.6)

*   tf-keras (demo version 2.17.0)

*   numPy (demo version 1.26.4)

*   pandas (demo version 2.2.2)

*   matplotlib (demo version 3.9.2)

*   pydot (demo version 3.0.1)

*   graphviz (demo version 0.20.3)

*   pydot-ng (demo version 2.0.0)

If these packages are not installed on PC/laptop, use pip install xxx command. The detailed requirements list and Python package version used in this workshop can be found in the requirements.txt file stored in the NLP GitHub repository (NLPGitHub [2024](#533412_2_En_17_Chapter.xhtml_CR24)).

## 17.3 AI Chatbot in a Nutshell

### 17.3.1 What Is a Chatbot?

Conversational artificial intelligence (conversational AI) is a field of machine learning that aims to create technology and enables users to have text or speech-based interactions with machines. Chatbots, virtual assistants, and voice assistants are typical conversational AI products (Batish [2018](#533412_2_En_17_Chapter.xhtml_CR5); Freed [2021](#533412_2_En_17_Chapter.xhtml_CR13); Janarthanam [2017](#533412_2_En_17_Chapter.xhtml_CR18); Raj [2018](#533412_2_En_17_Chapter.xhtml_CR25)).

A chatbot is a software application designed to make conversations with humans.

Chatbots are widely used in human resources, marketing and sales, banking, healthcare, and non-commercial areas such as personal conversations. They include:

*   Amazon Alexa is a voice-based virtual assistant to perform tasks per user re-quests or inquiries, i.e., play music, podcasts, set alarms, read audiobooks, provide real-time weather, traffic, other information, etc. Alexa Home can connect smart home devices to oversee premises, electrical appliances, etc.

*   Facebook Messenger and Telegram instant messaging services provide interfaces and API documentations (Facebook [2024](#533412_2_En_17_Chapter.xhtml_CR12), Telegram [2024](#533412_2_En_17_Chapter.xhtml_CR29)) for developers to connect bots.

*   Google Assistant provides real-time weather, flight, traffic information, send and receive text messages, email services, device information, set alarms, and integrate with smart home devices, etc. available on Google Maps, Google Search, and standalone Android and iOS applications.

*   IKEA provides customer service chatbot called Anna, AccuWeather, and FAQ chatbots.

*   Sephora has virtual make-up artist and customer service chatbots at Facebook messenger.

*   Siri integrates with iPhone, iPad, iPod, and macOS to initiate, answer calls, send, receive text messages and WhatsApp messages on iPhone.

Other virtual assistants include AllGenie, Bixby, Celia, Cortana, Duer, and Xiaowei.

### 17.3.2 What Is a Wake Word in Chatbot?

A wake word is the gateway between user and user’s digital assistant/Chatbot. Voice assistants such as Alexa and Siri are powered by AI with word detection abilities to queries response and commands, as illustrated in Fig. [17.1](#533412_2_En_17_Chapter.xhtml_Fig1).![](images/533412_2_En_17_Chapter/533412_2_En_17_Fig1_HTML.png)

A person holds a smartphone displaying a digital interface with a small, friendly robot hologram. The robot appears to be interacting with the user, shown by a speech bubble with three dots. The background includes various digital icons and graphs, suggesting themes of technology, artificial intelligence, and communication.

Fig. 17.1

Wake word to invoke Chatbot (Tuchong [2024](#533412_2_En_17_Chapter.xhtml_CR31))

Common wake words include Hey, Google, Alexa, and Hey Siri.

Today’s wake word performance and speech recognition are operated by machine learning or AI with cloud processing.

Sensory’s wake word and phrase recognition engines use deep neural networks to provide an embedded or on-device wake word and phrase recognition engine.

#### 17.3.2.1 Tailor-Made Wake Word

Wake words like Alexa, Siri, and Google are associated with highly valued and technical products experiences, other companies had created tailor-made wake word and uniqueness to their products, i.e., Hi Toyota had opened a doorway to voice user interface to strengthen the relationship between customers and the brand.

#### 17.3.2.2 Why Embedded Word Detection?

Wake word technology has been used in cases beyond mobile applications. Some battery powered devices like Bluetooth headphones, smart watches, cameras, and emergency alert devices.

Chatbot allow users to utter commands naturally. Queries like *what time is it?* or *how many steps have I taken?* are phrases examples that a chatbot can process zero latency with high accuracy.

Wake word technology can integrate with voice recognition applications like touch screen food ordering, voice-control microwaves, or user identification settings at televisions or vehicles.

### 17.3.3 NLP Components in a Chatbot

A typical chatbot consists of major components:

1.  1.

    Speech-to-text converts user speech into text. The input is a wav/mp3 file, and the output is a text file containing user’s utterance.

2.  2.

    Conversational NLU performs intent recognition and entity extraction on user’s utterance text. The output is the user’s intent with a list of entities. Resolving references in the current to previous utterances is processed by this component.

3.  3.

    Dialogue manager retains conversation memory to generate a meaningful and coherent chat. This component is regarded as dialogue memory in conversational state hitherto entities and intents appeared. Hence, the input is the previous dialogue state for the current user to parse intent and entities to a new dialogue state output.

4.  4.

    Answer generator gives all inputs from previous stages to generate answers to user’s utterance.

5.  5.

    Text-to-speech generates a speech file (WAV or mp3) from system’s answers.

Each of these components is trained and evaluated separately, e.g., speech-to-text training is performed by speech files and corresponding transcriptions on an annotated speech corpus.

## 17.4 Building Movie Chatbot by Using TensorFlow and Transformer Technology

This workshop will integrate the learnt technologies including: TensorFlow (Bansal [2021](#533412_2_En_17_Chapter.xhtml_CR4); Ekman [2021](#533412_2_En_17_Chapter.xhtml_CR11); TensorFlow [2024](#533412_2_En_17_Chapter.xhtml_CR30)), Keras (Géron [2019](#533412_2_En_17_Chapter.xhtml_CR14); Keras [2024a](#533412_2_En_17_Chapter.xhtml_CR20)), Transformer technology with Attention Learning Scheme (Ekman [2021](#533412_2_En_17_Chapter.xhtml_CR11); Kedia and Rasu [2020](#533412_2_En_17_Chapter.xhtml_CR19); Rothman [2022](#533412_2_En_17_Chapter.xhtml_CR26); Tunstall et al. [2022](#533412_2_En_17_Chapter.xhtml_CR32); Vaswani et al. [2017](#533412_2_En_17_Chapter.xhtml_CR33); Yıldırım and Asgari-Chenaghlu [2021](#533412_2_En_17_Chapter.xhtml_CR35)) to build a domain-based chatbot system. The Cornell Large Movie Dialog Corpus (Cornell [2024](#533412_2_En_17_Chapter.xhtml_CR6)) will be used as conversation dataset for system training. The movie dataset can be downloaded from either Cornell databank ([2024](#533412_2_En_17_Chapter.xhtml_CR6)) or Kaggle’s Cornell Movie Corpus archive ([2024](#533412_2_En_17_Chapter.xhtml_CR6)).

Use pip install command to invoke TensorFlow package and install its dataset:

| [1] | **import** tensorflow **as** tflowtflow.random.set_seed(1234)*# !pip install tensorflow-datasets==1.2.0***import** tensorflow_datasets as tflowDS**import** re**import** matplotlib.pyplot **as** pyplt |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figa_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. Install and import tensorflow-datasets in addition to TensorFlow package. Please use pip install command as script if not installed already.2\. Use *random.set_seed()* method to set all random seeds required to replicate TensorFlow codes. |

### 17.4.1 The Chatbot Dataset

The Cornell Movie Dialogues corpus is used in this project. This dataset, movie_conversations.txt contains lists of conversation IDs and movie_lines.txt associative conversation ID. It has generated 220,579 conversations and 10,292 movie characters among movies.

### 17.4.2 Movie Dialogue Preprocessing

The maximum numbers of conversations (MAX_CONV) and the maximum length of utterance (MLEN) are set for 50,000 and 40 for system training respectively.

Preprocessing data procedure (PP) involves the following steps:

1.  1.

    Obtain 50,000 movie dialogue pairs from dataset.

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

| [2] | *# Set the maximum number of training conversation*MAX_CONV = 50000*# Preprocess all utterances***def** pp_utterance(utterance):  utterance = utterance.lower().strip()  *# Add a space to the following special characters*  utterance = re.sub(r"([?.!,])", r" \1 ", utterance)  *# Delete extrac spaces*  utterance = re.sub(r'[" "]+', " ", utterance)  *# Other than below characters, the other character replace by spaces*  utterance = re.sub(r"[^a-zA-Z?.,!]+", " ", utterance)  utterance = utterance.strip()  **return** utterance**def** get_dialogs():  *# Create the dialog object (dlogs)*  id2dlogs = {}  *# Open the movie_lines text file*  **with** open('data/movie_lines.txt', encoding = 'utf-8', errors = 'ignore') **as** f_dlogs:    dlogs = f_dlogs.readlines()  **for** dlog **in** dlogs:    sections = dlog.replace('\n', '').split(' +++$+++ ')    id2dlogs[sections[0]] = sections[4]  query, ans = [], []  **with** open('data/movie_conversations.txt',      encoding = 'utf-8', errors = 'ignore') **as** f_conv:    convs = f_conv.readlines()  **for** conv **in** convs:    sections = conv.replace('\n', '').split(' +++$+++ ')  *# Create movie conservation object m_conv as a list*  m_conv = [conv[1:-1] **for** conv **in** sections[3][1:-1].split(', ')]  **for** i **in** range(len(m_conv) - 1):    query.append(pp_utterance(id2dlogs[m_conv[i]]))    ans.append(pp_utterance(id2dlogs[m_conv[i + 1]]))    **if** len(query) >= MAX_CONV:    **return** query, ans  **return** query, ansqueries, responses = get_dialogs() |

Select query 13 and verify response:

| [3] | print('Query 13: {}'.format(queries[13]))print('Response 13: {}'.format(responses[13])) |
|   | Query 13: that s because it s such a nice one.Response 13: forget french. |

Select query 100 and verify response:

| [4] | print('Query 100: {}'.format(queries[100]))print('Response 100: {}'.format(responses[100])) |
|   | Query 100: you set me up.Response 100: i just wanted |

Verify queries (responses) size to see whether it situates within MAX_CONV:

| [5] | len(queries) |
|   | 50000 |

| [6] | Len(responses) |
|   | 50000 |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figb_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | 1\. After max 50,000 movie conversations had obtained to perform basic preprocessing, it is sufficient for model training.2\. Perform tokenization procedure to add START and END tokens using commands below. |

### 17.4.3 Tokenization of Movie Conversation

| [7] | *# Define the Movie Token object*m_token =tflowDS.deprecated.text.SubwordTextEncoder.build_from_corpus(queries + responses, target_vocab_size = 2**13)*# Define the Start and End tokens*START_TOKEN, END_TOKEN =[m_token.vocab_size], [m_token.vocab_size + 1]*# Define the size of Vocab (SVCAB)*SVCAB = m_token.vocab_size + 2 |

Verify movie token lists for conv 13 and 100:

| [8] | print('The movie token of conv 13: {}'.format(m_token.encode(queries[13]))) |
|   | The movie token of conv 13: [15, 8, 151, 12, 8, 354, 10, 347, 188, 1] |

| [9] | print('The movie token of conv 100: {}'.format(m_token.encode(queries[100]))) |
|   | The movie token of conv 100: [5, 539, 36, 119, 1] |

### 17.4.4 Filtering and Padding Process

Cap utterance max length (MLEN) to 40, perform filtering and padding:

| [10] | *# Set the maximum length of each utterance MLEN to 40*MLEN = 40*# Performs the filtering and padding of each utterance***def** filter_pad (qq, aa):  m_token_qq, m_token_aa = [], []  **for** (utterance1, utterance2) **in** zip(qq, aa):    utterance1 = START_TOKEN + m_token.encode(utterance1) + END_TOKEN    utterance2 = START_TOKEN + m_token.encode(utterance2) + END_TOKEN    **if** len(utterance1) <= MLEN **and** len(utterance2) <= MLEN:    m_token_qq.append(utterance1)    m_token_aa.append(utterance2)  *# pad tokenized sentences*  m_token_qq = tflow.keras.preprocessing.sequence.pad_sequences(m_token_qq, maxlen=MLEN, padding = 'post')  m_token_aa = tflow.keras.preprocessing.sequence.pad_sequences(m_token_aa, maxlen=MLEN, padding = 'post')  **return** m_token_qq, m_token_aaqueries, responses = filter_pad (queries, responses) |

Review the size of movie vocab (SVCAB) and total number of conversation (conv):

| [11] | print('Size of vocab: {}'.format(SVCAB))print('Total number of conv: {}'.format(len(queries))) |
|   | Size of vocab: 8333Total number of conv: 44095 |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figc_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, casting a bright light. | 1\. Note that the total number of conversations after the filtering and padding process is 44,095 which is less than the previous max conv size of 50,000 as some conversations are filtered out.2\. SVCAB size is around 8000 which makes sense as the total numbers of conversation is around 44,000 lines, and the number of vocabulary used is between 5000 and 10,000. |

### 17.4.5 Creation of TensorFlow Movie Dataset Object (mDS)

TensorFlow dataset object is created by using Dataset.from_tensor_slices() method of TensorFlow Data class as below:

| [12] | tflow.data.Dataset.from_tensor_slices**?** |

| [13] | *# Define the Batch and Buffer size*sBatch = 64sBuffer = 20000*# Create mDS object from* *TensorFlow* *class*mDS = tflow.data.Dataset.from_tensor_slices(({'inNodes':queries,'decNodes':responses[:, :-1]},{'outNodes':responses[:, 1:]}))mDS = mDS.cache()mDS = mDS.shuffle(sBuffer)mDS = mDS.batch(sBatch)mDS = mDS.prefetch(tflow.data.experimental.AUTOTUNE) |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figd_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | 1\. Create a TensorFlow dataset object first to define batch and buffer size2\. Define three layers of Transformer model:a. input node layer (inNodes)—Queriesb. decoder input node layer (decNodes)—Responsesc. output node layer (outNodes)—Responses3\. Define prefetch scheme—AUTOTUNE in our project. |

### 17.4.6 Calculate Attention Learning Weights

The main concept of transformer technology is the Attention Learning technique, which aimed at network capability to focus *attention* to various parts of the training sequence during recurrent network learning. AI chatbot corresponds to *self-attention* learning on movie dialogs, in which the network has attention ability to different positions of dialogue token sequences to compute utterances representation. A system architecture of the Attention Learning model with Transformer technology is illustrated in Fig. [17.2](#533412_2_En_17_Chapter.xhtml_Fig2). Implement Attention Equation to calculate the attention weight is given by:![$$ Attention\left(Q,K,V\right)= softmax\left(\frac{Q{K}^T}{\sqrt{d_k}}\right) $$](images/533412_2_En_17_Chapter/533412_2_En_17_Chapter_TeX_Equ1.png)(17.1)![](images/533412_2_En_17_Chapter/533412_2_En_17_Fig2_HTML.png)

Diagram of a sequence-to-sequence model using GRU units. The encoder consists of a series of green GRU blocks processing inputs X1 to Xn, producing an encoder state. The decoder, with purple GRU blocks, generates predictions Y1 to Yn using the encoder state. Arrows indicate data flow between units.

Fig. 17.2

Attention learning with transformer technology

Attention Equation is a typical scaled-dot-product attention function in transformer object Query (Q), K (Key), and V (Value) Value and Python implementation is given below:

| [14] | *# Calculate the Attention Weight, Query (q), Key(k), Value(v), Mask(m)***def** calc_attention(q, k, v, m):  qk = tflow.matmul(q, k, transpose_b = **True**)  dep = tflow.cast(tflow.shape(k)[-1], tflow.float32)  mlogs = qk / tflow.math.sqrt(dep)  *# Use the masking for padding*  **if** m **is not None**:    mlogs += (m * -1e9)  *# Apply softmax on the final axis of the utterance sequence*  att_wts = tflow.nn.softmax(mlogs, axis = -1)  *# Apply matmul() operation*  out_wts = tflow.matmul(att_wts, v)  return out_wts |

### 17.4.7 Multi-Head-Attention (MHAttention)

Multi-Head-Attention (MHAttention) consists of the following steps:

1.  1.

    Construct linear layers

2.  2.

    Perform head-splitting

3.  3.

    Calculate attention weights

4.  4.

    Combine heads

5.  5.

    Condense layers

MHAttention is implemented as follows:

| [15] | **class** MHAttention(tflow.keras.layers.Layer):**def**__init__(self, dm, nhd, name="MHAttention"):  super(MHAttention, self).__init__(name=name)  self.nhd = nhd  self.dm = dm  assert dm **%** self.nhd == 0  self.dep = dm **//** self.nhd  self.qdes = tflow.keras.layers.Dense(units=dm)  self.kdes = tflow.keras.layers.Dense(units=dm)  self.vdes = tflow.keras.layers.Dense(units=dm)  self.des = tflow.keras.layers.Dense(units=dm)**def** sheads(self, inNodes, bsize):  inNodes = tflow.reshape(    inNodes, shape=(bsize, -1, self.nhd, self.dep))  **return** tflow.transpose(inNodes, perm=[0, 2, 1, 3])**def** call(self, inNodes):  q, k, v, m = inNodes['q'], inNodes['k'], inNodes['v'], inNodes['m']  bsize = tflow.shape(q)[0]  *# 1\. Construct Linear-layers*  q = self.qdes(q)  k = self.kdes(k)  v = self.vdes(v)  *# 2\. Perform Head-splitting*  q = self.sheads(q, bsize)  k = self.sheads(k, bsize)  v = self.sheads(v, bsize)  *# 3\. Calculate Attention Weights*  sattention = calc_attention(q, k, v, m)  sattention = tflow.transpose(sattention, perm=[0, 2, 1, 3])  *# 4\. Head Combining*  cattention = tflow.reshape(sattention,    (bsize, -1, self.dm))  *# 5\. Layer Condensation*  outNodes = self.des(cattention)  return outNodes |

### 17.4.8 System Implementation

*   **Step 1\. Implement Masking**

Implement (1) Padding Mask and (2) Look_ahead Mask to mask token sequences.

| [16] | # Generate Padding Mask (gen_pmask)**def** gen_pmask(p):  pmask = tflow.cast(tflow.math.equal(p, 0), tflow.float32)  **return** pmask[:, tflow.newaxis, tflow.newaxis, :] |

| [17] | *# Generate Look_Ahead Mask (gen_lamask)***def** gen_lamask(x):  slen = tflow.shape(x)[1]  lamask = 1- tflow.linalg.band_part(tflow.ones((slen, slen)), -1, 0)  pmask = gen_pmask(x)  **return** tflow.maximum(lamask, pmask) |

Review *lamask* with a sample matrix:

| [18] | print(gen_lamask(tflow.constant([[1, 2, 0, 4, 5]]))) |
|   | tf.Tensor([[[[0\. 1\. 1\. 1\. 1.]  [0\. 0\. 1\. 1\. 1.]  [0\. 0\. 1\. 1\. 1.]  [0\. 0\. 1\. 0\. 1.]  [0\. 0\. 1\. 0\. 0.]]]], shape=(1, 1, 5, 5), dtype=float32) |

*   **Step 2\. Implement Positional Encoding**

The main function of positional encoding is to provide model with information about the relative position of word tokens within utterance for attention learning given by the following formula:

![$$ {\displaystyle \begin{array}{c}P{E}_{\left( pos,2i\right)}=\sin \left( pos/{10000}^{2i/{d}_{model}}\right)\\ {}P{E}_{\left( pos,2i+1\right)}=\cos \left( pos/{10000}^{2i/{d}_{model}}\right)\end{array}} $$](images/533412_2_En_17_Chapter/533412_2_En_17_Chapter_TeX_Equ2.png)(17.2)

| [19] | *# Implementation of Positional Encoding Class (PEncoding)***class** PEncoding(tflow.keras.layers.Layer):  **def** __init__(self, pos, dm):    super(PEncoding, self).__init__()    self.pencode = self.pencods(pos, dm)  **def** gdeg(self, pos, i, dm):    deg = 1 / tflow.pow(10000,(2 * (i // 2)) /tflow.cast(dm, tflow.float32))    **return** pos * deg  **def** pencods(self, pos, dm):    deg_rads = self.gdeg(pos = tflow.range(pos, dtype=tflow.float32)[:, tflow.newaxis], i=tflow.range(dm, dtype=tflow.float32)[tflow.newaxis, :], dm = dm)    m_sin = tflow.math.sin(deg_rads[:, 1::2])    m_cos = tflow.math.cos(deg_rads[:, 1::2])    pencode = tflow.concat([m_sin, m_cos], axis = -1)    pencode = pencode[tflow.newaxis,…]    **return** tflow.cast(pencode, tflow.float32)  **def** call(self, inNodes):    # Convert SparseTensor to DenseTensor if necessary    if isinstance(inNodes, tflow.sparse.SparseTensor):    inNodes = tflow.sparse.to_dense(inNodes)    # Add positional encoding to input nodes    **return** inNodes + self.pencode[:, :tflow.shape(inNodes)[1], :] |

Try to plot *PositionalEncoding* diagram:

| [20] | *# Create PositionalEncoding Sample*pencoding_sample = PEncoding(50, 512)pyplt.pcolormesh(pencoding_sample.pencode.numpy()[0], cmap = 'RdBu')pyplt.xlabel('Depth')pyplt.xlim((0, 512))pyplt.ylabel('Position')pyplt.colorbar()pyplt.show() |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Fige_HTML.gif)A heatmap graph showing variations in color from red to blue, representing values from -1 to 1\. The x-axis is labeled "Depth" ranging from 0 to 500, and the y-axis is labeled "Position" ranging from 0 to 50\. The left side of the graph shows a gradient from light blue to dark blue, while the right side transitions from red to blue, indicating changes in data values across different depths and positions. |

*   **Step 3\. Implement Encoder Layer**

Encoder Layer (enclayer) implementation involves:

1.  1

    Create MHAttention object

2.  2

    Two dense layers

Details as shown below:

| [21] | *# Implementation of Encoder Layer (enclayer)***def** enclayer(i, dm, nhd, drop, name="enclayer"):inNodes = tflow.keras.Input(shape=(None, dm), name="inNodes")pmask = tflow.keras.Input(shape=(1, 1, None), name="pmask")att = MHAttention(  dm, nhd, name="att")({    'q': inNodes,    'k': inNodes,    'v': inNodes,    'm': pmask  })att = tflow.keras.layers.Dropout(rate=drop)(att)att = tflow.keras.layers.LayerNormalization(  epsilon=1e-6)(inNodes + att)outNodes = tflow.keras.layers.Dense(units=i, activation="relu")(att)outNodes = tflow.keras.layers.Dense(units=dm)(outNodes)outNodes = tflow.keras.layers.Dropout(rate=drop)(outNodes)outNodes = tflow.keras.layers.LayerNormalization(  epsilon=1e-6)(att + outNodes)**return** tflow.keras.Model(  inputs=[inNodes, pmask], outputs=outNodes, name=name) |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figf_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic base and is lit, emitting a bright light. | 1\. An attention learning object is defined and used at encoder layer implementation class.2\. *relu* function is used as default setting for encoder layer activation function. Current research includes the modification (or change) of activation function for system enhancement. |

Try to display a sample encoder layer using Keras plot model():

| [22] | *# Create a sample Encoder Layer and display object diagram*enclayer_sample = enclayer(i = 512, dm = 128, nhd = 4, drop = 0.3, name = "enclayer_sample")tflow.keras.utils.plot_model(enclayer_sample, to_file = 'enclayer.png', show_shapes = **True**) |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figg_HTML.gif)A flowchart diagram of a neural network architecture. It begins with two InputLayer components, each with different output shapes. The flow continues through MHAattention, Dropout, LayerNormalization, and multiple Dense layers, with varying input and output shapes. The sequence includes additional Dropout, Add, and LayerNormalization layers, maintaining consistent output shapes. The diagram includes an email address, "Lee Raymond (csstlee@outlook.com)," and text in another language. |

*   **Step 4\. Implement Encoder**

Encoder implementation involves the following processes:

1.  1.

    Embed inputs

2.  2.

    Perform positional encoding scheme

3.  3.

    Encode Num Layers

| [23] | *# Implementation of Encoder Class (encoder)***def** encoder(svcab,    nlayers,    x,    dm,    nhd,    drop,    name="encoder"):inNodes = tflow.keras.Input(shape=(**None**,), name="inNodes")pmask = tflow.keras.Input(shape=(1, 1, **None**), name="pmask")embeddings = tflow.keras.layers.Embedding(svcab, dm)(inNodes)embeddings *= tflow.math.sqrt(tflow.cast(dm, tflow.float32))embeddings = PEncoding(svcab, dm)(embeddings)outNodes = tflow.keras.layers.Dropout(rate=drop)(embeddings)**for** i **in** range(nlayers):  outNodes = enclayer(    i=x,    dm=dm,    nhd=nhd,    drop=drop,    name="enclayer_{}".format(i),  )([outNodes, pmask])**return** tflow.keras.Model(  inputs=[inNodes, pmask], outputs=outNodes, name=name) |

Display a sample encoder using Keras plot model:

| [24] | *# Create a sample Encoder Sample and display object diagram*encoder_sample = encoder(svcab = 8192,    nlayers = 2,    x = 512,    dm = 128,    nhd = 4,    drop = 0.3,    name = "encoder_sample")tflow.keras.utils.plot_model(encoder_sample, to_file='encoder_sample.png', show_shapes = **True**) |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figh_HTML.gif)Diagram of a neural network model architecture with layers and shapes. The sequence starts with an InputLayer, followed by Embedding, Multiply, PEncoding, and Dropout layers, each transforming input shapes of (None, None) or (None, None, 128) to output shapes of (None, None, 128). A secondary InputLayer with an output shape of (None, 1, 1, None) merges with the main path at a Functional layer. The final output shape is (None, None, 128). |

*   **Step 5\. Implement Decoder Layer**

Decoder Layer implementation involves the following steps:

1.  1.

    MHAttention

2.  2.

    2 Dense Decoder Layers with dropout

| [25] | *# Implementation of Decoder Layer (declayer)***def** declayer(i, dm, nhd, drop, name = "declayer"):  inNodes = tflow.keras.Input(shape=(None, dm), name ="inNodes")  encouts = tflow.keras.Input(shape=(None, dm), name="encouts")  lamask = tflow.keras.Input(shape=(1, None, None), name = "lamask")  pmask = tflow.keras.Input(shape=(1, 1, None), name = "pmask")  att1 = MHAttention(dm, nhd, name="att1")(inNodes={'q':inNodes,      'k':inNodes,      'v':inNodes,      'm':lamask})  att1 = tflow.keras.layers.LayerNormalization(epsilon=1e-6)(att1 + inNodes)  att2 = MHAttention(dm,nhd, name = "att2")(inNodes={'q':att1,      'k':encouts,      'v':encouts,      'm':pmask})  att2 = tflow.keras.layers.Dropout(rate=drop)(att2)  att2 = tflow.keras.layers.LayerNormalization(epsilon = 1e-6)(att2 + att1)  outNodes = tflow.keras.layers.Dense(units=i, activation="relu")(att2)  outNodes = tflow.keras.layers.Dense(units=dm)(outNodes)  outNodes = tflow.keras.layers.Dropout(rate=drop)(outNodes)  outNodes = tflow.keras.layers.LayerNormalization(epsilon=1e-6)(outNodes + att2)  **return** tflow.keras.Model(inputs=[inNodes, encouts, lamask, pmask],    outputs = outNodes,    name = name) |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figi_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb is lit, emitting a bright light. | 1\. Encoder layer implements single attention learning object, and decoder layer implements two attention learning objects att1 and att2 according to transformer learning model.2\. Again, *relu* function is used as activation function. It can modify or adopt different activation function to improve network performance as studied in Sect. [17.1](#533412_2_En_17_Chapter.xhtml_Sec1). |

Display sample decoder layer using Keras *plot_model()*:

| [26] | *# Create a decoder layer sample and show object association diagram*declayer_sample = declayer(i = 512, dm = 128, nhd = 4, drop = 0.3,name = "declayer_sample")tflow.keras.utils.plot_model(declayer_sample, to_file='declayer_sample.png', show_shapes=True) |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figj_HTML.gif)Flowchart of a neural network model architecture. It begins with two InputLayer components, each with an output shape of (None, None, 128) and (None, 1, None). These feed into an MHAttention layer, followed by an Add layer. The output shape remains (None, None, 128). The flow continues through LayerNormalization, Dense layers with output shapes of (None, None, 512) and (None, None, 128), and a Dropout layer. The process repeats with another Add and LayerNormalization, maintaining the output shape of (None, None, 128). The name "Lee Raymond" and email "csstlee@outlook.com" are displayed in the middle of the chart. |

*   **Step 6\. Implement Decoder**

Decoder implementation involves the following processes:

1.  1.

    Embed network outputs

2.  2.

    Look ahead and pad masking

3.  3.

    Positional encoding scheme

4.  4.

    Perform N-decoder layers

| [27] | *# Implementation of Decoder class (decoder)***def** decoder(svcab,    nlayers,    x,    dm,    nhd,    drop,    name='decoder'):  inNodes = tflow.keras.Input(shape=(**None**,), name="inNodes")  encouts = tflow.keras.Input(shape=(**None**, dm), name="encouts")  lamask = tflow.keras.Input(shape=(1, **None**, **None**), name="lamask")  pmask = tflow.keras.Input(shape=(1, 1, **None**), name="pmask")  embeddings = tflow.keras.layers.Embedding(svcab, dm)(inNodes)  embeddings *= tflow.math.sqrt(tflow.cast(dm, tflow.float32))  embeddings = PEncoding(svcab, dm)(embeddings)  outNodes = tflow.keras.layers.Dropout(rate=drop)(embeddings)  **for** i **in** range(nlayers):    outNodes = declayer(i = x,      dm=dm,      nhd=nhd,      drop=drop,      name = 'declayer_{}'.format(i),)(inputs=[outNodes, encouts, lamask, pmask])    **return** tflow.keras.Model(inputs=[inNodes, encouts, lamask, pmask],      outputs = outNodes,      name = name) |

Display sample decoder using Keras plot_model:

| [28] | *# Create a decoder sample and show object association diagram*decoder_sample = decoder(svcab=8192,    nlayers=2,    x = 512,    dm = 128,    nhd = 4,    drop = 0.3,    name = "decoder_sample")tflow.keras.utils.plot_model(decoder_sample,to_file='decoder_sample.png', show_shapes = **True**) |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figk_HTML.gif)A flowchart diagram of a neural network model architecture. It begins with an "InputLayer" with an output shape of (None, None). This is followed by an "Embedding" layer, which changes the shape to (None, None, 128). The next layers are "Multiply" and "PEncoding," both maintaining the shape (None, None, 128). A "Dropout" layer follows, with the same shape. The diagram then splits into three "InputLayer" branches with varying shapes, leading to a "Functional" layer with an output shape of (None, None, 128). |

*   **Step 7\. Implement** **Transformer**

Transformer involves implementing encoder, decoder, and the final linear layer.

Transformer decoder output is input to linear layer as a recurrent neural network (RNN) and output model is returned.

| [29] | *# Implementation of* *Transformer* *Class***def** transformer(svcab, nlayers, x, dm, nhd, drop, name="transformer"):  queries = tflow.keras.Input(shape=(**None**,), name="inNodes")  dec_queries = tflow.keras.Input(shape=(**None**,), name="decNodes")  enc_pmask = tflow.keras.layers.Lambda(  gen_pmask, output_shape=(1, 1, **None**),  name="enc_pmask")(queries)  *# Perform Look Ahead Masking for Decoder Input for the Att1*  lamask = tflow.keras.layers.Lambda(gen_lamask,      output_shape=(1, **None**, **None**),      name = "lamask")(dec_queries)  *# Perform Padding Masking for Encoder Output for the Att2*  dec_pmask = tflow.keras.layers.Lambda(gen_pmask,      output_shape=(1, 1, **None**),      name="dec_pmask")(queries)  encouts = encoder(svcab=svcab,    nlayers = nlayers,    x = x,    dm = dm,    nhd = nhd,    drop = drop,)(inputs = [queries, enc_pmask])  decouts = decoder(svcab=svcab,    nlayers = nlayers,    x = x,    dm = dm,    nhd = nhd,    drop=drop,)(inputs=[dec_queries, encouts, lamask, dec_pmask])  responses =tflow.keras.layers.Dense(units=svcab, name="outNodes")(decouts)  **return** tflow.keras.Model(inputs=[queries, dec_queries],outputs=responses, name=name) |

Display sample transformer object using Keras plot_model:

| [30] | *# Create a transformer sample and display object diagram*transformer_sample = transformer(svcab=8192, nlayers=4, x=512,  dm=128, nhd = 4, drop=0.3, name="transformer_sample")tflow.keras.utils.plot_model(transformer_sample,to_file="transformer_sample.png", show_shapes=**True**) |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figl_HTML.gif)Diagram of a neural network model architecture. It starts with two InputLayer components, each with an output shape of (None, None). These feed into two Lambda layers, each with an input shape of (None, None) and an output shape of (None, 1, None). The outputs of the Lambda layers are combined into a Functional layer with an input shape of [(None, None), (None, 1, 1, None)] and an output shape of (None, None, 128). This is followed by another Functional layer with an input shape of [(None, None, 128), (None, 1, 1, None)] and an output shape of (None, None, 128). Finally, a Dense layer outputs a shape of (None, None, 8192). |

*   **Step 8\. Model Training**

Parameters for nLayers, dm and units (x) had reduced to speed up training process.

| [31] | *# Create* *Transformer* *Model*tflow.keras.backend.clear_session()model = transformer(svcab = SVCAB,      nlayers=2,      x=512,      dm=256,      nhd=8,      drop=0.1) |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figm_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. A movie Chatbot Transformer model consists of two layers with 512 units, data-model size 256, head number 8, and dropout rate 0.1 according to transformer model as in Fig. [17.2](#533412_2_En_17_Chapter.xhtml_Fig2).2\. It is recommended to modify these parameter settings to improve network performance as discussed in Sect. [17.1](#533412_2_En_17_Chapter.xhtml_Sec1). |

*   **Step 9\. Implement Model Evaluation Function**

A loss function is implemented for system evaluation. It is important to use a padding mask when calculating the loss since target sequences are padded.

| [32] | *# Implementation of Evaluation Function (Loss Function)***def** Eval_function(xtrue, xpred):  # Reshape xtrue  xtrue = tflow.reshape(xtrue, shape=(-1, MLEN - 1))  # Compute sparse categorical crossentropy loss  loss_val = tflow.keras.losses.SparseCategoricalCrossentropy(    from_logits=True, reduction="none")(xtrue, xpred)  # Mask padding values (assuming 0 is the padding value)  mask_val = tflow.cast(tflow.not_equal(xtrue, 0), tflow.float32)  loss_val = tflow.multiply(loss_val, mask_val)  return tflow.reduce_mean(loss_val) |

*   **Step 10\. Implement Customized Learning Rate**

Adam_Optimizer with a customized learning rate is used with the formula below:![$$ {I}_{\mathrm{rate}}={d}_{\mathrm{model}}^{-5}\ast \min \left(\mathrm{step}\_{\mathrm{num}}^{-0.5},\mathrm{step}\_\mathrm{num}\ast \mathrm{warmup}\_{\mathrm{steps}}^{-1.5}\right) $$](images/533412_2_En_17_Chapter/533412_2_En_17_Chapter_TeX_Equ3.png)(17.3)

| [33] | *# Implementation of Customized Learning Rate***class** CLearning(tflow.keras.optimizers.schedules.LearningRateSchedule):  **def** __init__(self, dm, warmup_steps=4000):    super(CLearning, self).__init__()    self.dm = dm    self.dm = tflow.cast(self.dm, tflow.float32)    self.warmup_steps = warmup_steps  **def** __call__(self, step):  *# arg1 = tflow.math.rsqrt(step)*    arg1 = tflow.math.rsqrt(tflow.cast(step, tflow.float32))    arg2 = tflow.cast(step, tflow.float32) * (tflow.cast(self.warmup_steps, tflow.float32)**-1.5)    **return** tflow.math.rsqrt(self.dm) * tflow.math.minimum(arg1, arg2) |

Plot customized learning rate:

| [34] | *# Create customized learning rate object and display performance*CLearning_sample = CLearning(dm=128)pyplt.plot(CLearning_sample(tflow.range(200000, dtype=tflow.float32)))pyplt.ylabel("Learning Rate")pyplt.xlabel("Train Step") |
|   | ![](images/533412_2_En_17_Chapter/533412_2_En_17_Fign_HTML.gif)A line graph showing the learning rate decreasing over train steps. The x-axis represents train steps ranging from 0 to 200,000, and the y-axis represents the learning rate from 0.0000 to 0.0014\. The curve starts high and sharply declines, then gradually flattens as train steps increase. |

*   **Step 11\. Compile Chatbot Model**

*   **Step 12\. System Training (Model Fitting)**

| [35] | *# Compile Movie Chatbot Model**# Set the Customized Learning Rate*cLRate = CLearning(256)*# Set Adam Optimizers*optimizer = tflow.keras.optimizers.Adam(learning_rate=cLRate, beta_1=0.9, beta_2=0.98, epsilon=1e-9)*# Implement Accuracy Evaluation Scheme*def accuracy(xtrue, xpred):  xtrue = tflow.reshape(xtrue, shape=(-1, MLEN - 1))  xpred = xpred[:, :tflow.shape(xtrue)[1], :] # Slice to match time steps  return tflow.keras.metrics.sparse_categorical_accuracy(xtrue, xpred)*# Compile Chatbot Model*model.compile(optimizer=optimizer, loss=Eval_function,metrics=[accuracy]) |

Train Chatbot transformer model by calling *model.fit()* for 20 epochs to save time.

| [36] | EPOCHS = 20model.fit(mDS, epochs = EPOCHS) |
|   | Epoch 1/20**689/689** ___ **211s** 299ms/step - accuracy: 0.0240 - loss: 2.5178Epoch 2/20**689/689** ___ **249s** 361ms/step - accuracy: 0.0765 - loss: 1.5446Epoch 3/20**689/689** ___ **257s** 373ms/step - accuracy: 0.0857 - loss: 1.4137Epoch 4/20**689/689** ___ **255s** 371ms/step - accuracy: 0.0903 - loss: 1.3390Epoch 5/20**689/689** ___ **161s** 233ms/step - accuracy: 0.0951 - loss: 1.2668Epoch 6/20**689/689** ___ **162s** 235ms/step - accuracy: 0.0986 - loss: 1.2131Epoch 7/20**689/689** ___ **161s** 234ms/step - accuracy: 0.1031 - loss: 1.1636Epoch 8/20**689/689** ___ **162s** 235ms/step - accuracy: 0.1088 - loss: 1.0969Epoch 9/20**689/689** ___ **179s** 260ms/step - accuracy: 0.1148 - loss: 1.0374Epoch 10/20**689/689** ___ **180s** 261ms/step - accuracy: 0.1202 - loss: 0.9825Epoch 11/20**689/689** ___ **178s** 258ms/step - accuracy: 0.1268 - loss: 0.9476Epoch 12/20**689/689** ___ **176s** 256ms/step - accuracy: 0.1326 - loss: 0.9058Epoch 13/20**689/689** ___ **177s** 257ms/step - accuracy: 0.1381 - loss: 0.8731Epoch 14/20**689/689** ___ **177s** 256ms/step - accuracy: 0.1428 - loss: 0.8378Epoch 15/20**689/689** ___ **176s** 256ms/step - accuracy: 0.1476 - loss: 0.8064Epoch 16/20**689/689** ___ **182s** 264ms/step - accuracy: 0.1522 - loss: 0.7809Epoch 17/20**689/689** ___ **179s** 260ms/step - accuracy: 0.1556 - loss: 0.7551Epoch 18/20**689/689** ___ **175s** 254ms/step - accuracy: 0.1609 - loss: 0.7331Epoch 19/20**689/689** ___ **174s** 253ms/step - accuracy: 0.1644 - loss: 0.7117Epoch 20/20**689/689** ___ **175s** 254ms/step - accuracy: 0.1663 - loss: 0.6878[36]: <keras.src.callbacks.history.History at 0x22eeb101b50> |

*   **Step 13\. System Evaluation and Live Chatting**

System evaluation and live chatting implementation involve the following steps:

1.  1.

    Create Mining() method by performing data preprocessing of all utterances.

2.  2.

    Perform tokenization of utterances and padded with START and END tokens.

3.  3.

    Perform LookAhead and Padding Masks.

4.  4.

    Construct Transformer model with attention learning.

5.  5.

    Implement chatting() method by decoder scheme.

6.  6.

    Combine chatted word sequences to decoder input.

7.  7.

    Use transformer model for system to predict responses based on previous training epochs.

| [37] | *# Implementation of Movie Chatting class - mchat*def mchat(utterance):  *# Utterance Preprocessing and add START AND END TOKENS*  utterance = pp_utterance(utterance)  utterance = tflow.expand_dims(START_TOKEN +m_token.encode(utterance) + END_TOKEN, axis = 0)  *# Create response object*  response = tflow.expand_dims(START_TOKEN, 0)  **for** i **in** range(MLEN):    chatting = model(inputs = [utterance, response], training = **False**)  *# Choose last_word from token sequence*  chatting = chatting[:, -1:, :]  chatted_id = tflow.cast(tflow.argmax(chatting, axis=-1), tflow.int32)  *# Return with chattedID with ENDTOKEN*  **if** tflow.equal(chatted_id, END_TOKEN[0]):    **break**  *# Combine CHATTEDID with utterance response*  response = tflow.concat([response, chatted_id], axis=-1)  return tflow.squeeze(response, axis = 0)*# Implementation of main class for Movie Chatting - mchatting*def mchatting(utterance):  mchatting = mchat(utterance)  chatted_utterance =m_token.decode([i **for** i **in** mchatting **if** i < m_token.vocab_size])  print('Query: {}'.format(utterance))  print('Response: {}'.format(chatted_utterance))  **return** chatted_utterance |

Try some movie conversations to see whether it works:

| [38] | output = mchatting("Where have you been?") |
|   | Query: Where have you been?Response: i m going to see you. |

| [39] | output = mchatting("It's a trap") |
|   | Query: It’s a trapResponse: you re not going anywhere ! |

| [40] | output = mchatting("Do you need help?") |
|   | Query: Do you need help?Response: i don t know. |

| [41] | output = mchatting("What do you think?") |
|   | Query: What do you think?Response: i don t know. i don t know. i m not sure. i just had to see what i m saying. |

| [42] | output = mchatting("Are you happy?") |
|   | Query: Are you happy?Response: yes. i m very happy. |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figo_HTML.gif)A glowing yellow light bulb with a visible filament, symbolizing an idea or innovation. The bulb has a metallic screw base. | 1\. Training showed that epochs 1–20 are rather slow but increased in accuracy and decreased in loss rate.2\. Two chatbots experiments with one used 2 epochs and the other used 20 epochs. Results showed that performance on 20 epochs has satisfactory performance than the one with 2 epochs.3\. Increase epochs, say, up to 50 epochs to review whether accuracy has continuous improvement. It is natural to require more time unless there are sufficient GPUs. |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figp_HTML.gif)Icon depicting a workshop setting, featuring a central figure in a suit surrounded by eight chairs arranged in a circle. The word "WORKSHOP" is written below in bold letters. The design is in blue and white. | **Workshop 7.1 Fine-tune Chatbot Model**TensorFlow and Transformer technology are used to develop a domain-based Chatbot systemThere are rooms to fine-tune model performance like any AI model. It can be conducted by:1\. Dataset Level- Enhance preprocessing process.- Improve data record selection scheme, e.g., sample size, utterance MLEN, etc.2\. Network Model Level- Fine-tune system parameters, e.g., learning rate and method, etc.- Fine-tune Transformer Model by modifying Attention Function, etc. Compare performances (MUST) and analysis (bonus).Fine-tune Movie Chatbot model and compare with the original version |

| ![](images/533412_2_En_17_Chapter/533412_2_En_17_Figq_HTML.gif)Icon depicting a workshop setting. A central figure in a suit is surrounded by a circular arrangement of chairs, symbolizing a group meeting or discussion. The word "WORKSHOP" is written below in bold letters. The design is primarily blue and white. | **Workshop 7.2 Mini Project - Build a Semantic-Level AI Chatbot System**Extend character-level and word-level NLU to a semantic-level NLU1\. Modify codes of AI Chatbot learnt in this section to implement a semantic-level AI Chatbot system.2\. Compare system performance of this revised system with previous character-level and word-level AI Chatbot system. |

## 17.5 Related Works

This workshop had integrated all NLP related implementation techniques including TensorFlow and Keras with Transformer Technology to design an AI-based NLP application chatbot system. It is a step-by-step implementation consisting of data preprocessing, model construction, system training, testing evaluation process; and Attention Learning and Transformer Technology with TensorFlow and Keras implementation platform easily applied to other chatbot domain and interactive QA systems using Cornell Large Movie dataset with over 200,000 movie conversations with 10,000+ movie characters.

Nevertheless, it is only the dawn of the journey. There are regular new R&D prevalence and usage in NLP applications. Below are lists of renowned domains and resources related to chatbot systems for reference.Datasets for Chatbot Systems

*   Taskmaster from Google Research (Google Research [2024a](#533412_2_En_17_Chapter.xhtml_CR16)).

*   Simulated Dialogue dataset from Google Research (GoogleResearch [2024b](#533412_2_En_17_Chapter.xhtml_CR17)).

*   Dialogue Challenge dataset from Microsoft (MicrosoftDialog [2024](#533412_2_En_17_Chapter.xhtml_CR23)).

*   Dialogue State Tracking Challenge dataset (DSTC [2024](#533412_2_En_17_Chapter.xhtml_CR10)).

Keras Modules and Optimizer

*   Keras layers (Keras [2024a](#533412_2_En_17_Chapter.xhtml_CR20)).

*   Keras optimizers (Keras [2024b](#533412_2_En_17_Chapter.xhtml_CR21)).

*   An overview of optimizers (Ruder [2024](#533412_2_En_17_Chapter.xhtml_CR27)).

*   Adam optimizer (Adam [2024](#533412_2_En_17_Chapter.xhtml_CR1)).

Famous Chatbot System

*   Amazon Alexa developer blog (Alexa [2024](#533412_2_En_17_Chapter.xhtml_CR2)).

*   Apple Siri Developer (AppleSiri [2024](#533412_2_En_17_Chapter.xhtml_CR3)).

*   Duer from Baidu (Duer [2024](#533412_2_En_17_Chapter.xhtml_CR9)).

*   Google Assistant (GoogleAssistant [2024](#533412_2_En_17_Chapter.xhtml_CR15)).

*   Microsoft Cortana Developer (MicrosoftCortana [2024](#533412_2_En_17_Chapter.xhtml_CR22)).

*   Samsung Bixby Developer (SamsungBixby [2024](#533412_2_En_17_Chapter.xhtml_CR28)).

*   Xiaowei from Tencent (Xiaowei [2024](#533412_2_En_17_Chapter.xhtml_CR34)).

IndexA*Abstractive Text Summary* (*ATS*)[213](#533412_2_En_9_Chapter.xhtml_PB213)*Add-k Smoothing*[36](#533412_2_En_2_Chapter.xhtml_PB36), [38](#533412_2_En_2_Chapter.xhtml_PB38)Adjectives[45](#533412_2_En_3_Chapter.xhtml_PB45), [46](#533412_2_En_3_Chapter.xhtml_PB46)Adverbs[45](#533412_2_En_3_Chapter.xhtml_PB45), [46](#533412_2_En_3_Chapter.xhtml_PB46), [53](#533412_2_En_3_Chapter.xhtml_PB53)AI Tutor[3](#533412_2_En_1_Chapter.xhtml_PB3), [4](#533412_2_En_1_Chapter.xhtml_PB4), [15](#533412_2_En_1_Chapter.xhtml_PB15)Alexa[442](#533412_2_En_17_Chapter.xhtml_PB442)–[444](#533412_2_En_17_Chapter.xhtml_PB444), [470](#533412_2_En_17_Chapter.xhtml_PB470)AliMe QA System[231](#533412_2_En_9_Chapter.xhtml_PB231)–[232](#533412_2_En_9_Chapter.xhtml_PB232)A Lite BERT (ALBERT)[195](#533412_2_En_8_Chapter.xhtml_PB195)–[196](#533412_2_En_8_Chapter.xhtml_PB196)AllGenie[443](#533412_2_En_17_Chapter.xhtml_PB443)Anaphora[153](#533412_2_En_7_Chapter.xhtml_PB153), [156](#533412_2_En_7_Chapter.xhtml_PB156), [159](#533412_2_En_7_Chapter.xhtml_PB159), [170](#533412_2_En_7_Chapter.xhtml_PB170)*Antecedent*[153](#533412_2_En_7_Chapter.xhtml_PB153), [165](#533412_2_En_7_Chapter.xhtml_PB165), [166](#533412_2_En_7_Chapter.xhtml_PB166), [170](#533412_2_En_7_Chapter.xhtml_PB170)Antonyms[125](#533412_2_En_6_Chapter.xhtml_PB125)–[126](#533412_2_En_6_Chapter.xhtml_PB126)Artificial intelligence markup language (AIML)[226](#533412_2_En_9_Chapter.xhtml_PB226)Artificial neural networks (ANNs)[180](#533412_2_En_8_Chapter.xhtml_PB180), [375](#533412_2_En_15_Chapter.xhtml_PB375), [396](#533412_2_En_15_Chapter.xhtml_PB396)Attention Equation[450](#533412_2_En_17_Chapter.xhtml_PB450)*Augmented translation network* (*ATN*)[9](#533412_2_En_1_Chapter.xhtml_PB9)B*Backoff and Interpolation* (*B&I*) *Smoothing*[40](#533412_2_En_2_Chapter.xhtml_PB40)BASEBALL system[8](#533412_2_En_1_Chapter.xhtml_PB8)Bidirectional[411](#533412_2_En_16_Chapter.xhtml_PB411), [416](#533412_2_En_16_Chapter.xhtml_PB416)Bidirectional Encoder Representations from Transformers (BERT)[192](#533412_2_En_8_Chapter.xhtml_PB192)–[196](#533412_2_En_8_Chapter.xhtml_PB196), [201](#533412_2_En_9_Chapter.xhtml_PB201), [202](#533412_2_En_9_Chapter.xhtml_PB202), 205, 227–[229](#533412_2_En_9_Chapter.xhtml_PB229), [277](#533412_2_En_11_Chapter.xhtml_PB277), [411](#533412_2_En_16_Chapter.xhtml_PB411), [413](#533412_2_En_16_Chapter.xhtml_PB413), [416](#533412_2_En_16_Chapter.xhtml_PB416)–[432](#533412_2_En_16_Chapter.xhtml_PB432), [437](#533412_2_En_16_Chapter.xhtml_PB437)Bidirectional Recurrent Neural Networks (BRNNs)[187](#533412_2_En_8_Chapter.xhtml_PB187)Bigrams[21](#533412_2_En_2_Chapter.xhtml_PB21), [27](#533412_2_En_2_Chapter.xhtml_PB27), [29](#533412_2_En_2_Chapter.xhtml_PB29)–[31](#533412_2_En_2_Chapter.xhtml_PB31), [33](#533412_2_En_2_Chapter.xhtml_PB33), [37](#533412_2_En_2_Chapter.xhtml_PB37), [39](#533412_2_En_2_Chapter.xhtml_PB39), [305](#533412_2_En_12_Chapter.xhtml_PB305), [307](#533412_2_En_12_Chapter.xhtml_PB307)–[310](#533412_2_En_12_Chapter.xhtml_PB310), [312](#533412_2_En_12_Chapter.xhtml_PB312)Bixby[443](#533412_2_En_17_Chapter.xhtml_PB443), [470](#533412_2_En_17_Chapter.xhtml_PB470)Bottom-up parser[85](#533412_2_En_4_Chapter.xhtml_PB85)–[86](#533412_2_En_4_Chapter.xhtml_PB86)Brill, E.[63](#533412_2_En_3_Chapter.xhtml_PB63)Brill’s Taggers[63](#533412_2_En_3_Chapter.xhtml_PB63)Brown Corpus[22](#533412_2_En_2_Chapter.xhtml_PB22), [24](#533412_2_En_2_Chapter.xhtml_PB24), [58](#533412_2_En_3_Chapter.xhtml_PB58)CCanonical form[105](#533412_2_En_5_Chapter.xhtml_PB105), [106](#533412_2_En_5_Chapter.xhtml_PB106), [116](#533412_2_En_5_Chapter.xhtml_PB116)Carroll, L.[282](#533412_2_En_11_Chapter.xhtml_PB282), [283](#533412_2_En_11_Chapter.xhtml_PB283)Case role analysis[110](#533412_2_En_5_Chapter.xhtml_PB110)Cataphor[153](#533412_2_En_7_Chapter.xhtml_PB153)CELEX[54](#533412_2_En_3_Chapter.xhtml_PB54)–[58](#533412_2_En_3_Chapter.xhtml_PB58)Centering algorithm[167](#533412_2_En_7_Chapter.xhtml_PB167)–[170](#533412_2_En_7_Chapter.xhtml_PB170)Centering theory (CT)[167](#533412_2_En_7_Chapter.xhtml_PB167)Central entity (CE)[155](#533412_2_En_7_Chapter.xhtml_PB155)CFG parsing[69](#533412_2_En_4_Chapter.xhtml_PB69), [81](#533412_2_En_4_Chapter.xhtml_PB81), [96](#533412_2_En_4_Chapter.xhtml_PB96)Chain Rule[24](#533412_2_En_2_Chapter.xhtml_PB24)–[25](#533412_2_En_2_Chapter.xhtml_PB25), [41](#533412_2_En_2_Chapter.xhtml_PB41)Chatbots[9](#533412_2_En_1_Chapter.xhtml_PB9), [11](#533412_2_En_1_Chapter.xhtml_PB11), [14](#533412_2_En_1_Chapter.xhtml_PB14), [441](#533412_2_En_17_Chapter.xhtml_PB441)–[445](#533412_2_En_17_Chapter.xhtml_PB445), [450](#533412_2_En_17_Chapter.xhtml_PB450), [470](#533412_2_En_17_Chapter.xhtml_PB470)Chomsky, N.[8](#533412_2_En_1_Chapter.xhtml_PB8)COBUILD[54](#533412_2_En_3_Chapter.xhtml_PB54)Coherence[153](#533412_2_En_7_Chapter.xhtml_PB153)–[155](#533412_2_En_7_Chapter.xhtml_PB155), [161](#533412_2_En_7_Chapter.xhtml_PB161)–[163](#533412_2_En_7_Chapter.xhtml_PB163), [167](#533412_2_En_7_Chapter.xhtml_PB167), [168](#533412_2_En_7_Chapter.xhtml_PB168), [172](#533412_2_En_7_Chapter.xhtml_PB172)Coherence relation[160](#533412_2_En_7_Chapter.xhtml_PB160)Cohesion[156](#533412_2_En_7_Chapter.xhtml_PB156)Collocations[300](#533412_2_En_11_Chapter.xhtml_PB300)–302Common sense[120](#533412_2_En_6_Chapter.xhtml_PB120), [128](#533412_2_En_6_Chapter.xhtml_PB128)world knowledge[21](#533412_2_En_2_Chapter.xhtml_PB21), [30](#533412_2_En_2_Chapter.xhtml_PB30)Compositional semantic analysis[121](#533412_2_En_6_Chapter.xhtml_PB121)–[122](#533412_2_En_6_Chapter.xhtml_PB122), [148](#533412_2_En_6_Chapter.xhtml_PB148)Compositional semantics[122](#533412_2_En_6_Chapter.xhtml_PB122)Computational linguistics (CL)[5](#533412_2_En_1_Chapter.xhtml_PB5), [11](#533412_2_En_1_Chapter.xhtml_PB11)Computational linguists[51](#533412_2_En_3_Chapter.xhtml_PB51)Computer-to-computer interaction (CCI)[151](#533412_2_En_7_Chapter.xhtml_PB151)Conceptual dependency[102](#533412_2_En_5_Chapter.xhtml_PB102)–[103](#533412_2_En_5_Chapter.xhtml_PB103)Conceptual dependency diagram (CDD)[102](#533412_2_En_5_Chapter.xhtml_PB102)–[103](#533412_2_En_5_Chapter.xhtml_PB103)Conjunctions[45](#533412_2_En_3_Chapter.xhtml_PB45), [53](#533412_2_En_3_Chapter.xhtml_PB53)–[56](#533412_2_En_3_Chapter.xhtml_PB56)Connectives[112](#533412_2_En_5_Chapter.xhtml_PB112)Constituent[72](#533412_2_En_4_Chapter.xhtml_PB72)–[74](#533412_2_En_4_Chapter.xhtml_PB74), [80](#533412_2_En_4_Chapter.xhtml_PB80), [88](#533412_2_En_4_Chapter.xhtml_PB88), [91](#533412_2_En_4_Chapter.xhtml_PB91), [93](#533412_2_En_4_Chapter.xhtml_PB93)Constituent Likelihood Automatic Word-tagging System (CLAWS)[58](#533412_2_En_3_Chapter.xhtml_PB58)Context free grammar (CFG)[69](#533412_2_En_4_Chapter.xhtml_PB69), [79](#533412_2_En_4_Chapter.xhtml_PB79), [89](#533412_2_En_4_Chapter.xhtml_PB89), [96](#533412_2_En_4_Chapter.xhtml_PB96)Context free language (CFL)[79](#533412_2_En_4_Chapter.xhtml_PB79)Conversational artificial intelligence[442](#533412_2_En_17_Chapter.xhtml_PB442)Convolutional neural networks (CNNs)[171](#533412_2_En_7_Chapter.xhtml_PB171)Coreference[152](#533412_2_En_7_Chapter.xhtml_PB152)–[155](#533412_2_En_7_Chapter.xhtml_PB155), [160](#533412_2_En_7_Chapter.xhtml_PB160), [164](#533412_2_En_7_Chapter.xhtml_PB164)–[171](#533412_2_En_7_Chapter.xhtml_PB171)Coreference resolution (CR)[164](#533412_2_En_7_Chapter.xhtml_PB164)Cornell Large Movie Conversation Dataset[441](#533412_2_En_17_Chapter.xhtml_PB441)Cornell Movie Corpus archive[445](#533412_2_En_17_Chapter.xhtml_PB445)Cornell Movie Dialogs corpus[445](#533412_2_En_17_Chapter.xhtml_PB445)Corpus[19](#533412_2_En_2_Chapter.xhtml_PB19), [22](#533412_2_En_2_Chapter.xhtml_PB22)–[25](#533412_2_En_2_Chapter.xhtml_PB25), [27](#533412_2_En_2_Chapter.xhtml_PB27), [29](#533412_2_En_2_Chapter.xhtml_PB29)–[31](#533412_2_En_2_Chapter.xhtml_PB31), [33](#533412_2_En_2_Chapter.xhtml_PB33), [34](#533412_2_En_2_Chapter.xhtml_PB34), [36](#533412_2_En_2_Chapter.xhtml_PB36)–[38](#533412_2_En_2_Chapter.xhtml_PB38), [40](#533412_2_En_2_Chapter.xhtml_PB40), [42](#533412_2_En_2_Chapter.xhtml_PB42), [46](#533412_2_En_3_Chapter.xhtml_PB46), 47, [54](#533412_2_En_3_Chapter.xhtml_PB54), [58](#533412_2_En_3_Chapter.xhtml_PB58)–[62](#533412_2_En_3_Chapter.xhtml_PB62), [64](#533412_2_En_3_Chapter.xhtml_PB64), [279](#533412_2_En_11_Chapter.xhtml_PB279), [287](#533412_2_En_11_Chapter.xhtml_PB287), [288](#533412_2_En_11_Chapter.xhtml_PB288), [290](#533412_2_En_11_Chapter.xhtml_PB290), [295](#533412_2_En_11_Chapter.xhtml_PB295), [296](#533412_2_En_11_Chapter.xhtml_PB296), [299](#533412_2_En_11_Chapter.xhtml_PB299), [301](#533412_2_En_11_Chapter.xhtml_PB301)Cortana[443](#533412_2_En_17_Chapter.xhtml_PB443), [470](#533412_2_En_17_Chapter.xhtml_PB470)Cosine similarity[368](#533412_2_En_14_Chapter.xhtml_PB368)–[369](#533412_2_En_14_Chapter.xhtml_PB369)DDecoder[189](#533412_2_En_8_Chapter.xhtml_PB189)–[190](#533412_2_En_8_Chapter.xhtml_PB190)Deep learning[11](#533412_2_En_1_Chapter.xhtml_PB11)DeepQA[9](#533412_2_En_1_Chapter.xhtml_PB9)*Dekang Lin method*[138](#533412_2_En_6_Chapter.xhtml_PB138)Determiners[45](#533412_2_En_3_Chapter.xhtml_PB45), 49, [53](#533412_2_En_3_Chapter.xhtml_PB53)Discourse[51](#533412_2_En_3_Chapter.xhtml_PB51), [127](#533412_2_En_6_Chapter.xhtml_PB127), [128](#533412_2_En_6_Chapter.xhtml_PB128), [151](#533412_2_En_7_Chapter.xhtml_PB151), [153](#533412_2_En_7_Chapter.xhtml_PB153), [155](#533412_2_En_7_Chapter.xhtml_PB155)–[164](#533412_2_En_7_Chapter.xhtml_PB164), [166](#533412_2_En_7_Chapter.xhtml_PB166)–[168](#533412_2_En_7_Chapter.xhtml_PB168), [172](#533412_2_En_7_Chapter.xhtml_PB172)Discourse markers[210](#533412_2_En_9_Chapter.xhtml_PB210)Discourse segmentation[156](#533412_2_En_7_Chapter.xhtml_PB156), [209](#533412_2_En_9_Chapter.xhtml_PB209)–[210](#533412_2_En_9_Chapter.xhtml_PB210), [235](#533412_2_En_9_Chapter.xhtml_PB235)Dispersion[288](#533412_2_En_11_Chapter.xhtml_PB288)–[290](#533412_2_En_11_Chapter.xhtml_PB290)Distributional models[140](#533412_2_En_6_Chapter.xhtml_PB140)Document-likelihood[207](#533412_2_En_9_Chapter.xhtml_PB207)–[209](#533412_2_En_9_Chapter.xhtml_PB209)Duer[443](#533412_2_En_17_Chapter.xhtml_PB443), [470](#533412_2_En_17_Chapter.xhtml_PB470)EEmbedding words[401](#533412_2_En_15_Chapter.xhtml_PB401)–[402](#533412_2_En_15_Chapter.xhtml_PB402)Encoder[189](#533412_2_En_8_Chapter.xhtml_PB189)–[192](#533412_2_En_8_Chapter.xhtml_PB192), [411](#533412_2_En_16_Chapter.xhtml_PB411), [414](#533412_2_En_16_Chapter.xhtml_PB414), [416](#533412_2_En_16_Chapter.xhtml_PB416)*Extractive Text Summary* (*ETS*)[213](#533412_2_En_9_Chapter.xhtml_PB213)Extrinsic evaluation[35](#533412_2_En_2_Chapter.xhtml_PB35)FFastText[360](#533412_2_En_14_Chapter.xhtml_PB360)Feature-based model[221](#533412_2_En_9_Chapter.xhtml_PB221)Feedforward neural network (FNN)[180](#533412_2_En_8_Chapter.xhtml_PB180)Fillmore’s case roles theory[155](#533412_2_En_7_Chapter.xhtml_PB155)*Fillmore’s Theory*[107](#533412_2_En_5_Chapter.xhtml_PB107)–[111](#533412_2_En_5_Chapter.xhtml_PB111), [117](#533412_2_En_5_Chapter.xhtml_PB117)First-order predicate calculus (FOPC)[102](#533412_2_En_5_Chapter.xhtml_PB102), [104](#533412_2_En_5_Chapter.xhtml_PB104), [106](#533412_2_En_5_Chapter.xhtml_PB106), [107](#533412_2_En_5_Chapter.xhtml_PB107), [111](#533412_2_En_5_Chapter.xhtml_PB111)–[117](#533412_2_En_5_Chapter.xhtml_PB117)Frame-based representation[102](#533412_2_En_5_Chapter.xhtml_PB102)–[104](#533412_2_En_5_Chapter.xhtml_PB104)GGate Recurrent Unit (GRU)[185](#533412_2_En_8_Chapter.xhtml_PB185)–[187](#533412_2_En_8_Chapter.xhtml_PB187), [196](#533412_2_En_8_Chapter.xhtml_PB196)Generative Pre-trained Transformers (GPT)227, [229](#533412_2_En_9_Chapter.xhtml_PB229), [234](#533412_2_En_9_Chapter.xhtml_PB234), [235](#533412_2_En_9_Chapter.xhtml_PB235)Generic Summarization systems[217](#533412_2_En_9_Chapter.xhtml_PB217)Glove vectors[360](#533412_2_En_14_Chapter.xhtml_PB360)Good Turing (GT) Smoothing[36](#533412_2_En_2_Chapter.xhtml_PB36), [41](#533412_2_En_2_Chapter.xhtml_PB41)–[42](#533412_2_En_2_Chapter.xhtml_PB42)Grammar-based method[222](#533412_2_En_9_Chapter.xhtml_PB222)HHapaxes[299](#533412_2_En_11_Chapter.xhtml_PB299), [300](#533412_2_En_11_Chapter.xhtml_PB300)Hearst’s TextTiling[157](#533412_2_En_7_Chapter.xhtml_PB157), [172](#533412_2_En_7_Chapter.xhtml_PB172)Heterogeneous transfer learning[177](#533412_2_En_8_Chapter.xhtml_PB177)HMM tagger[62](#533412_2_En_3_Chapter.xhtml_PB62)Hobbs algorithm[164](#533412_2_En_7_Chapter.xhtml_PB164)–[166](#533412_2_En_7_Chapter.xhtml_PB166)Hobbs, J.R.[160](#533412_2_En_7_Chapter.xhtml_PB160), [164](#533412_2_En_7_Chapter.xhtml_PB164)Hopfield, J.[9](#533412_2_En_1_Chapter.xhtml_PB9)Homogeneous transfer learning[177](#533412_2_En_8_Chapter.xhtml_PB177)Homographs[123](#533412_2_En_6_Chapter.xhtml_PB123), [128](#533412_2_En_6_Chapter.xhtml_PB128)Homonymy[123](#533412_2_En_6_Chapter.xhtml_PB123)–[124](#533412_2_En_6_Chapter.xhtml_PB124)Homophones[123](#533412_2_En_6_Chapter.xhtml_PB123)Hopfield Network[9](#533412_2_En_1_Chapter.xhtml_PB9)HuggingFace[411](#533412_2_En_16_Chapter.xhtml_PB411), [413](#533412_2_En_16_Chapter.xhtml_PB413), [421](#533412_2_En_16_Chapter.xhtml_PB421)–[423](#533412_2_En_16_Chapter.xhtml_PB423), [425](#533412_2_En_16_Chapter.xhtml_PB425), [430](#533412_2_En_16_Chapter.xhtml_PB430), [432](#533412_2_En_16_Chapter.xhtml_PB432)–[434](#533412_2_En_16_Chapter.xhtml_PB434)Human Language Ambiguity[7](#533412_2_En_1_Chapter.xhtml_PB7)–[8](#533412_2_En_1_Chapter.xhtml_PB8)Human-to-computer interaction (HCI)[11](#533412_2_En_1_Chapter.xhtml_PB11), [151](#533412_2_En_7_Chapter.xhtml_PB151)Hybrid POS tagging47Hypernymy[126](#533412_2_En_6_Chapter.xhtml_PB126), [132](#533412_2_En_6_Chapter.xhtml_PB132)Hyponymy[126](#533412_2_En_6_Chapter.xhtml_PB126), [132](#533412_2_En_6_Chapter.xhtml_PB132)IIMDB[380](#533412_2_En_15_Chapter.xhtml_PB380), [389](#533412_2_En_15_Chapter.xhtml_PB389), [390](#533412_2_En_15_Chapter.xhtml_PB390), [394](#533412_2_En_15_Chapter.xhtml_PB394), [402](#533412_2_En_15_Chapter.xhtml_PB402), [407](#533412_2_En_15_Chapter.xhtml_PB407), [409](#533412_2_En_15_Chapter.xhtml_PB409)Inference[106](#533412_2_En_5_Chapter.xhtml_PB106)–[107](#533412_2_En_5_Chapter.xhtml_PB107), [115](#533412_2_En_5_Chapter.xhtml_PB115), [116](#533412_2_En_5_Chapter.xhtml_PB116)Inflection[45](#533412_2_En_3_Chapter.xhtml_PB45), [60](#533412_2_En_3_Chapter.xhtml_PB60)Information content similarity[137](#533412_2_En_6_Chapter.xhtml_PB137)–[138](#533412_2_En_6_Chapter.xhtml_PB138)Information extraction[15](#533412_2_En_1_Chapter.xhtml_PB15), [313](#533412_2_En_12_Chapter.xhtml_PB313), 320Information retrieval (IR)[15](#533412_2_En_1_Chapter.xhtml_PB15), [199](#533412_2_En_9_Chapter.xhtml_PB199)–[210](#533412_2_En_9_Chapter.xhtml_PB210), [226](#533412_2_En_9_Chapter.xhtml_PB226), [228](#533412_2_En_9_Chapter.xhtml_PB228), [235](#533412_2_En_9_Chapter.xhtml_PB235), [313](#533412_2_En_12_Chapter.xhtml_PB313)Interjections[45](#533412_2_En_3_Chapter.xhtml_PB45), [53](#533412_2_En_3_Chapter.xhtml_PB53)Inverted document frequency (IDF)[200](#533412_2_En_9_Chapter.xhtml_PB200)JJupyter Notebook[279](#533412_2_En_11_Chapter.xhtml_PB279)KKaggle[389](#533412_2_En_15_Chapter.xhtml_PB389)Keras[375](#533412_2_En_15_Chapter.xhtml_PB375), [376](#533412_2_En_15_Chapter.xhtml_PB376), [395](#533412_2_En_15_Chapter.xhtml_PB395)–[409](#533412_2_En_15_Chapter.xhtml_PB409), [441](#533412_2_En_17_Chapter.xhtml_PB441), [445](#533412_2_En_17_Chapter.xhtml_PB445), [455](#533412_2_En_17_Chapter.xhtml_PB455), [457](#533412_2_En_17_Chapter.xhtml_PB457), [459](#533412_2_En_17_Chapter.xhtml_PB459), [461](#533412_2_En_17_Chapter.xhtml_PB461), [463](#533412_2_En_17_Chapter.xhtml_PB463), [470](#533412_2_En_17_Chapter.xhtml_PB470)Knowledge-based (KB)[128](#533412_2_En_6_Chapter.xhtml_PB128)Knowledge acquisition and inferencing (KAI)[12](#533412_2_En_1_Chapter.xhtml_PB12)LLanguage detection[377](#533412_2_En_15_Chapter.xhtml_PB377)Language model[21](#533412_2_En_2_Chapter.xhtml_PB21), [24](#533412_2_En_2_Chapter.xhtml_PB24), [26](#533412_2_En_2_Chapter.xhtml_PB26), [34](#533412_2_En_2_Chapter.xhtml_PB34), [35](#533412_2_En_2_Chapter.xhtml_PB35), [41](#533412_2_En_2_Chapter.xhtml_PB41)Language Model Evaluation (LME)[34](#533412_2_En_2_Chapter.xhtml_PB34)–[42](#533412_2_En_2_Chapter.xhtml_PB42)Language Modelling[24](#533412_2_En_2_Chapter.xhtml_PB24)–[25](#533412_2_En_2_Chapter.xhtml_PB25)Laplace (Add-one) Smoothing[36](#533412_2_En_2_Chapter.xhtml_PB36)–[38](#533412_2_En_2_Chapter.xhtml_PB38)Large Movie Reviews Dataset[389](#533412_2_En_15_Chapter.xhtml_PB389)Latent Semantic Analysis (LSA)[221](#533412_2_En_9_Chapter.xhtml_PB221)Latent Semantic Indexing[207](#533412_2_En_9_Chapter.xhtml_PB207)–[209](#533412_2_En_9_Chapter.xhtml_PB209)Lemma[23](#533412_2_En_2_Chapter.xhtml_PB23)Lesk algorithm[139](#533412_2_En_6_Chapter.xhtml_PB139)–[140](#533412_2_En_6_Chapter.xhtml_PB140)Lexical ambiguity[7](#533412_2_En_1_Chapter.xhtml_PB7), [127](#533412_2_En_6_Chapter.xhtml_PB127)Lexical analysis[78](#533412_2_En_4_Chapter.xhtml_PB78)Lexical dispersion plot[288](#533412_2_En_11_Chapter.xhtml_PB288)–[290](#533412_2_En_11_Chapter.xhtml_PB290)Lexical diversity[294](#533412_2_En_11_Chapter.xhtml_PB294)–[296](#533412_2_En_11_Chapter.xhtml_PB296)Lexicalized Parsing[93](#533412_2_En_4_Chapter.xhtml_PB93)–[96](#533412_2_En_4_Chapter.xhtml_PB96)Lexical probability[95](#533412_2_En_4_Chapter.xhtml_PB95)Lexical semantic analysis[121](#533412_2_En_6_Chapter.xhtml_PB121)Lexical semantics[121](#533412_2_En_6_Chapter.xhtml_PB121), [123](#533412_2_En_6_Chapter.xhtml_PB123), [148](#533412_2_En_6_Chapter.xhtml_PB148)Lexicology[6](#533412_2_En_1_Chapter.xhtml_PB6)Lexicon[77](#533412_2_En_4_Chapter.xhtml_PB77), [78](#533412_2_En_4_Chapter.xhtml_PB78), [83](#533412_2_En_4_Chapter.xhtml_PB83), [93](#533412_2_En_4_Chapter.xhtml_PB93)Linguistic levels[6](#533412_2_En_1_Chapter.xhtml_PB6), [7](#533412_2_En_1_Chapter.xhtml_PB7)Log-linear model[171](#533412_2_En_7_Chapter.xhtml_PB171)Long-Short Term Memory (LSTM)[182](#533412_2_En_8_Chapter.xhtml_PB182)–[187](#533412_2_En_8_Chapter.xhtml_PB187), [196](#533412_2_En_8_Chapter.xhtml_PB196), [224](#533412_2_En_9_Chapter.xhtml_PB224), 227, [231](#533412_2_En_9_Chapter.xhtml_PB231), [375](#533412_2_En_15_Chapter.xhtml_PB375)–[376](#533412_2_En_15_Chapter.xhtml_PB376), [397](#533412_2_En_15_Chapter.xhtml_PB397)–[398](#533412_2_En_15_Chapter.xhtml_PB398), [402](#533412_2_En_15_Chapter.xhtml_PB402), [405](#533412_2_En_15_Chapter.xhtml_PB405)–[409](#533412_2_En_15_Chapter.xhtml_PB409), [412](#533412_2_En_16_Chapter.xhtml_PB412)–[414](#533412_2_En_16_Chapter.xhtml_PB414), [428](#533412_2_En_16_Chapter.xhtml_PB428)LSTM networks[171](#533412_2_En_7_Chapter.xhtml_PB171)Luhn’s Algorithm[221](#533412_2_En_9_Chapter.xhtml_PB221)MMachine learning method[170](#533412_2_En_7_Chapter.xhtml_PB170)–[171](#533412_2_En_7_Chapter.xhtml_PB171)Machine translation[8](#533412_2_En_1_Chapter.xhtml_PB8), [14](#533412_2_En_1_Chapter.xhtml_PB14)–[15](#533412_2_En_1_Chapter.xhtml_PB15), [19](#533412_2_En_2_Chapter.xhtml_PB19), [22](#533412_2_En_2_Chapter.xhtml_PB22)Markov chain[25](#533412_2_En_2_Chapter.xhtml_PB25)–[27](#533412_2_En_2_Chapter.xhtml_PB27), [41](#533412_2_En_2_Chapter.xhtml_PB41), [42](#533412_2_En_2_Chapter.xhtml_PB42)Maximum Entropy Markov Model (MEMM)[62](#533412_2_En_3_Chapter.xhtml_PB62)Maximum likelihood estimates[30](#533412_2_En_2_Chapter.xhtml_PB30)Meaning representation[100](#533412_2_En_5_Chapter.xhtml_PB100), [102](#533412_2_En_5_Chapter.xhtml_PB102), [104](#533412_2_En_5_Chapter.xhtml_PB104)–[107](#533412_2_En_5_Chapter.xhtml_PB107), [114](#533412_2_En_5_Chapter.xhtml_PB114), [116](#533412_2_En_5_Chapter.xhtml_PB116), [117](#533412_2_En_5_Chapter.xhtml_PB117)MeSH[133](#533412_2_En_6_Chapter.xhtml_PB133)–[134](#533412_2_En_6_Chapter.xhtml_PB134)Metaphor[124](#533412_2_En_6_Chapter.xhtml_PB124)Metonymy[124](#533412_2_En_6_Chapter.xhtml_PB124)Minsky, M.[103](#533412_2_En_5_Chapter.xhtml_PB103)Modal verb[57](#533412_2_En_3_Chapter.xhtml_PB57)Morphological parsing[81](#533412_2_En_4_Chapter.xhtml_PB81)Morphology[6](#533412_2_En_1_Chapter.xhtml_PB6)Morphology analysis[100](#533412_2_En_5_Chapter.xhtml_PB100)Movie comments[389](#533412_2_En_15_Chapter.xhtml_PB389)Multi-head attention[191](#533412_2_En_8_Chapter.xhtml_PB191)–[192](#533412_2_En_8_Chapter.xhtml_PB192), [415](#533412_2_En_16_Chapter.xhtml_PB415), [451](#533412_2_En_17_Chapter.xhtml_PB451)–[452](#533412_2_En_17_Chapter.xhtml_PB452)Multiple document summarization[217](#533412_2_En_9_Chapter.xhtml_PB217)–[218](#533412_2_En_9_Chapter.xhtml_PB218)NNamed entity recognition (NER)[228](#533412_2_En_9_Chapter.xhtml_PB228), [313](#533412_2_En_12_Chapter.xhtml_PB313)Natural language generation (*NLG*)[12](#533412_2_En_1_Chapter.xhtml_PB12)Natural language processing (NLP)[3](#533412_2_En_1_Chapter.xhtml_PB3)–[17](#533412_2_En_1_Chapter.xhtml_PB17)Natural Language Toolkit (NLTK)[277](#533412_2_En_11_Chapter.xhtml_PB277)–[281](#533412_2_En_11_Chapter.xhtml_PB281), [283](#533412_2_En_11_Chapter.xhtml_PB283)–[299](#533412_2_En_11_Chapter.xhtml_PB299), [301](#533412_2_En_11_Chapter.xhtml_PB301)–[307](#533412_2_En_12_Chapter.xhtml_PB307), [310](#533412_2_En_12_Chapter.xhtml_PB310), [313](#533412_2_En_12_Chapter.xhtml_PB313), 314, 320, [323](#533412_2_En_13_Chapter.xhtml_PB323)–[336](#533412_2_En_13_Chapter.xhtml_PB336), [338](#533412_2_En_13_Chapter.xhtml_PB338)–[350](#533412_2_En_13_Chapter.xhtml_PB350), [441](#533412_2_En_17_Chapter.xhtml_PB441)Natural language understanding (NLU)[12](#533412_2_En_1_Chapter.xhtml_PB12)–[14](#533412_2_En_1_Chapter.xhtml_PB14), [50](#533412_2_En_3_Chapter.xhtml_PB50), [66](#533412_2_En_3_Chapter.xhtml_PB66), [72](#533412_2_En_4_Chapter.xhtml_PB72), [313](#533412_2_En_12_Chapter.xhtml_PB313)Next sentence prediction (NSP)[194](#533412_2_En_8_Chapter.xhtml_PB194), [195](#533412_2_En_8_Chapter.xhtml_PB195)N-grams[21](#533412_2_En_2_Chapter.xhtml_PB21), [22](#533412_2_En_2_Chapter.xhtml_PB22), [26](#533412_2_En_2_Chapter.xhtml_PB26)–[36](#533412_2_En_2_Chapter.xhtml_PB36), [38](#533412_2_En_2_Chapter.xhtml_PB38), [40](#533412_2_En_2_Chapter.xhtml_PB40)–[42](#533412_2_En_2_Chapter.xhtml_PB42), 49, [59](#533412_2_En_3_Chapter.xhtml_PB59), [60](#533412_2_En_3_Chapter.xhtml_PB60), [62](#533412_2_En_3_Chapter.xhtml_PB62), [88](#533412_2_En_4_Chapter.xhtml_PB88), [90](#533412_2_En_4_Chapter.xhtml_PB90), [92](#533412_2_En_4_Chapter.xhtml_PB92), [95](#533412_2_En_4_Chapter.xhtml_PB95), [210](#533412_2_En_9_Chapter.xhtml_PB210), [303](#533412_2_En_12_Chapter.xhtml_PB303)–[305](#533412_2_En_12_Chapter.xhtml_PB305), [307](#533412_2_En_12_Chapter.xhtml_PB307), [308](#533412_2_En_12_Chapter.xhtml_PB308), [310](#533412_2_En_12_Chapter.xhtml_PB310)Noun phrase (NP)[74](#533412_2_En_4_Chapter.xhtml_PB74)Nouns[45](#533412_2_En_3_Chapter.xhtml_PB45), [46](#533412_2_En_3_Chapter.xhtml_PB46), [52](#533412_2_En_3_Chapter.xhtml_PB52), [54](#533412_2_En_3_Chapter.xhtml_PB54), [56](#533412_2_En_3_Chapter.xhtml_PB56), [58](#533412_2_En_3_Chapter.xhtml_PB58)PParsing[72](#533412_2_En_4_Chapter.xhtml_PB72), [77](#533412_2_En_4_Chapter.xhtml_PB77)–[78](#533412_2_En_4_Chapter.xhtml_PB78), [81](#533412_2_En_4_Chapter.xhtml_PB81)–[96](#533412_2_En_4_Chapter.xhtml_PB96), [304](#533412_2_En_12_Chapter.xhtml_PB304), [313](#533412_2_En_12_Chapter.xhtml_PB313)Part-of-Speech (POS)[45](#533412_2_En_3_Chapter.xhtml_PB45)–[46](#533412_2_En_3_Chapter.xhtml_PB46), [66](#533412_2_En_3_Chapter.xhtml_PB66), [69](#533412_2_En_4_Chapter.xhtml_PB69)Path-based Similarity[135](#533412_2_En_6_Chapter.xhtml_PB135)–[137](#533412_2_En_6_Chapter.xhtml_PB137), [149](#533412_2_En_6_Chapter.xhtml_PB149)PENN Treebank47–49PENN Treebank Tagset[323](#533412_2_En_13_Chapter.xhtml_PB323), [339](#533412_2_En_13_Chapter.xhtml_PB339)–[341](#533412_2_En_13_Chapter.xhtml_PB341)Perplexity[34](#533412_2_En_2_Chapter.xhtml_PB34)–[35](#533412_2_En_2_Chapter.xhtml_PB35), [42](#533412_2_En_2_Chapter.xhtml_PB42)Phonetics[6](#533412_2_En_1_Chapter.xhtml_PB6)Phonological parsing[82](#533412_2_En_4_Chapter.xhtml_PB82)Pointer-generator networks[224](#533412_2_En_9_Chapter.xhtml_PB224)Pointwise Mutual Information (PMI)[142](#533412_2_En_6_Chapter.xhtml_PB142)Polysemy[124](#533412_2_En_6_Chapter.xhtml_PB124), [132](#533412_2_En_6_Chapter.xhtml_PB132)Porter Stemmer[323](#533412_2_En_13_Chapter.xhtml_PB323), [327](#533412_2_En_13_Chapter.xhtml_PB327)–[330](#533412_2_En_13_Chapter.xhtml_PB330)POS tagger[323](#533412_2_En_13_Chapter.xhtml_PB323), [343](#533412_2_En_13_Chapter.xhtml_PB343), [344](#533412_2_En_13_Chapter.xhtml_PB344), [346](#533412_2_En_13_Chapter.xhtml_PB346)–[348](#533412_2_En_13_Chapter.xhtml_PB348)POS tagging[46](#533412_2_En_3_Chapter.xhtml_PB46), 47, 49–[51](#533412_2_En_3_Chapter.xhtml_PB51), [59](#533412_2_En_3_Chapter.xhtml_PB59), [60](#533412_2_En_3_Chapter.xhtml_PB60), [62](#533412_2_En_3_Chapter.xhtml_PB62), [64](#533412_2_En_3_Chapter.xhtml_PB64), [66](#533412_2_En_3_Chapter.xhtml_PB66), [67](#533412_2_En_3_Chapter.xhtml_PB67), [128](#533412_2_En_6_Chapter.xhtml_PB128), [279](#533412_2_En_11_Chapter.xhtml_PB279), [323](#533412_2_En_13_Chapter.xhtml_PB323), [338](#533412_2_En_13_Chapter.xhtml_PB338)–[344](#533412_2_En_13_Chapter.xhtml_PB344), [350](#533412_2_En_13_Chapter.xhtml_PB350)POS Tagset[339](#533412_2_En_13_Chapter.xhtml_PB339)Positional encoding[190](#533412_2_En_8_Chapter.xhtml_PB190), [452](#533412_2_En_17_Chapter.xhtml_PB452), [456](#533412_2_En_17_Chapter.xhtml_PB456)Positive point-wise mutual information (PPMI)[142](#533412_2_En_6_Chapter.xhtml_PB142)–[146](#533412_2_En_6_Chapter.xhtml_PB146), [149](#533412_2_En_6_Chapter.xhtml_PB149)Pragmatic[128](#533412_2_En_6_Chapter.xhtml_PB128)Pragmatic ambiguity[8](#533412_2_En_1_Chapter.xhtml_PB8)Pragmatic analysis[12](#533412_2_En_1_Chapter.xhtml_PB12), [14](#533412_2_En_1_Chapter.xhtml_PB14), 16, [151](#533412_2_En_7_Chapter.xhtml_PB151)Predicates[112](#533412_2_En_5_Chapter.xhtml_PB112), [113](#533412_2_En_5_Chapter.xhtml_PB113)Prepositions[45](#533412_2_En_3_Chapter.xhtml_PB45), [53](#533412_2_En_3_Chapter.xhtml_PB53)–[55](#533412_2_En_3_Chapter.xhtml_PB55)Probabilistic context-free grammar (PCFG)[89](#533412_2_En_4_Chapter.xhtml_PB89)–[93](#533412_2_En_4_Chapter.xhtml_PB93), [96](#533412_2_En_4_Chapter.xhtml_PB96)Probabilistic Ranking Principle (PRP)[202](#533412_2_En_9_Chapter.xhtml_PB202)Pronouns[45](#533412_2_En_3_Chapter.xhtml_PB45), [53](#533412_2_En_3_Chapter.xhtml_PB53), [55](#533412_2_En_3_Chapter.xhtml_PB55)–[57](#533412_2_En_3_Chapter.xhtml_PB57)QQ&A chatbots[19](#533412_2_En_2_Chapter.xhtml_PB19)Q&A systems16, [224](#533412_2_En_9_Chapter.xhtml_PB224)–[229](#533412_2_En_9_Chapter.xhtml_PB229), [231](#533412_2_En_9_Chapter.xhtml_PB231), [234](#533412_2_En_9_Chapter.xhtml_PB234), [236](#533412_2_En_9_Chapter.xhtml_PB236)Quadrigram[22](#533412_2_En_2_Chapter.xhtml_PB22), [33](#533412_2_En_2_Chapter.xhtml_PB33), [306](#533412_2_En_12_Chapter.xhtml_PB306), [312](#533412_2_En_12_Chapter.xhtml_PB312)Quantifiers[112](#533412_2_En_5_Chapter.xhtml_PB112)Query-focused summarization systems[216](#533412_2_En_9_Chapter.xhtml_PB216)–[217](#533412_2_En_9_Chapter.xhtml_PB217)Query-likelihood[207](#533412_2_En_9_Chapter.xhtml_PB207), [208](#533412_2_En_9_Chapter.xhtml_PB208)Question-Answering System based on Knowledge Base (KBQA)[228](#533412_2_En_9_Chapter.xhtml_PB228)RRecurrent neural networks (RNNs)[171](#533412_2_En_7_Chapter.xhtml_PB171), [180](#533412_2_En_8_Chapter.xhtml_PB180)–[187](#533412_2_En_8_Chapter.xhtml_PB187), [196](#533412_2_En_8_Chapter.xhtml_PB196), [411](#533412_2_En_16_Chapter.xhtml_PB411)Referring Expression (RE)[160](#533412_2_En_7_Chapter.xhtml_PB160)Regular language (RL)[79](#533412_2_En_4_Chapter.xhtml_PB79)Resnik method[138](#533412_2_En_6_Chapter.xhtml_PB138), [149](#533412_2_En_6_Chapter.xhtml_PB149)Rhetorical structure theory (RST)[160](#533412_2_En_7_Chapter.xhtml_PB160), [210](#533412_2_En_9_Chapter.xhtml_PB210), [211](#533412_2_En_9_Chapter.xhtml_PB211)Rule-based POS tagging47Rule-based QA systems227SSelectional restrictions[111](#533412_2_En_5_Chapter.xhtml_PB111)Self-attention[191](#533412_2_En_8_Chapter.xhtml_PB191), [450](#533412_2_En_17_Chapter.xhtml_PB450)Self-attention mechanism227Semantic ambiguity[7](#533412_2_En_1_Chapter.xhtml_PB7)Semantic analysis[12](#533412_2_En_1_Chapter.xhtml_PB12), [14](#533412_2_En_1_Chapter.xhtml_PB14), [119](#533412_2_En_6_Chapter.xhtml_PB119), [120](#533412_2_En_6_Chapter.xhtml_PB120), [279](#533412_2_En_11_Chapter.xhtml_PB279), [304](#533412_2_En_12_Chapter.xhtml_PB304), [363](#533412_2_En_14_Chapter.xhtml_PB363)–[366](#533412_2_En_14_Chapter.xhtml_PB366), 374Semantic categorization[371](#533412_2_En_14_Chapter.xhtml_PB371)Semantic level[6](#533412_2_En_1_Chapter.xhtml_PB6)Semantic networks[102](#533412_2_En_5_Chapter.xhtml_PB102)Semantic processing[101](#533412_2_En_5_Chapter.xhtml_PB101)Semantics[51](#533412_2_En_3_Chapter.xhtml_PB51), [111](#533412_2_En_5_Chapter.xhtml_PB111), [112](#533412_2_En_5_Chapter.xhtml_PB112), [115](#533412_2_En_5_Chapter.xhtml_PB115)Semantic similarity[360](#533412_2_En_14_Chapter.xhtml_PB360), [363](#533412_2_En_14_Chapter.xhtml_PB363), [366](#533412_2_En_14_Chapter.xhtml_PB366)–374Semi-supervised methods[129](#533412_2_En_6_Chapter.xhtml_PB129)Sentiment analysis16, [377](#533412_2_En_15_Chapter.xhtml_PB377), [378](#533412_2_En_15_Chapter.xhtml_PB378), [441](#533412_2_En_17_Chapter.xhtml_PB441)Shannon’s method[31](#533412_2_En_2_Chapter.xhtml_PB31), [32](#533412_2_En_2_Chapter.xhtml_PB32)Sherlock Holmes[27](#533412_2_En_2_Chapter.xhtml_PB27)–[31](#533412_2_En_2_Chapter.xhtml_PB31), [33](#533412_2_En_2_Chapter.xhtml_PB33), [36](#533412_2_En_2_Chapter.xhtml_PB36)–[38](#533412_2_En_2_Chapter.xhtml_PB38), [41](#533412_2_En_2_Chapter.xhtml_PB41), [42](#533412_2_En_2_Chapter.xhtml_PB42), [283](#533412_2_En_11_Chapter.xhtml_PB283), [284](#533412_2_En_11_Chapter.xhtml_PB284), [287](#533412_2_En_11_Chapter.xhtml_PB287), [292](#533412_2_En_11_Chapter.xhtml_PB292), [293](#533412_2_En_11_Chapter.xhtml_PB293), [299](#533412_2_En_11_Chapter.xhtml_PB299), [300](#533412_2_En_11_Chapter.xhtml_PB300), [305](#533412_2_En_12_Chapter.xhtml_PB305), [307](#533412_2_En_12_Chapter.xhtml_PB307), [308](#533412_2_En_12_Chapter.xhtml_PB308), [310](#533412_2_En_12_Chapter.xhtml_PB310), [312](#533412_2_En_12_Chapter.xhtml_PB312), [315](#533412_2_En_12_Chapter.xhtml_PB315)–[318](#533412_2_En_12_Chapter.xhtml_PB318)Single document summarization[218](#533412_2_En_9_Chapter.xhtml_PB218)Smoothing[144](#533412_2_En_6_Chapter.xhtml_PB144)–[146](#533412_2_En_6_Chapter.xhtml_PB146)Smoothing techniques[36](#533412_2_En_2_Chapter.xhtml_PB36)Snowball Stemmer[323](#533412_2_En_13_Chapter.xhtml_PB323), [327](#533412_2_En_13_Chapter.xhtml_PB327), [329](#533412_2_En_13_Chapter.xhtml_PB329)–[330](#533412_2_En_13_Chapter.xhtml_PB330)spaCy[277](#533412_2_En_11_Chapter.xhtml_PB277), [303](#533412_2_En_12_Chapter.xhtml_PB303), [313](#533412_2_En_12_Chapter.xhtml_PB313)–320, [353](#533412_2_En_14_Chapter.xhtml_PB353), [354](#533412_2_En_14_Chapter.xhtml_PB354), [360](#533412_2_En_14_Chapter.xhtml_PB360)–[363](#533412_2_En_14_Chapter.xhtml_PB363), [365](#533412_2_En_14_Chapter.xhtml_PB365)–[376](#533412_2_En_15_Chapter.xhtml_PB376), [378](#533412_2_En_15_Chapter.xhtml_PB378)–[396](#533412_2_En_15_Chapter.xhtml_PB396), [402](#533412_2_En_15_Chapter.xhtml_PB402)–[409](#533412_2_En_15_Chapter.xhtml_PB409), [411](#533412_2_En_16_Chapter.xhtml_PB411)–[413](#533412_2_En_16_Chapter.xhtml_PB413), [415](#533412_2_En_16_Chapter.xhtml_PB415), [419](#533412_2_En_16_Chapter.xhtml_PB419), [434](#533412_2_En_16_Chapter.xhtml_PB434)–[438](#533412_2_En_16_Chapter.xhtml_PB438), [441](#533412_2_En_17_Chapter.xhtml_PB441)Speech recognition[11](#533412_2_En_1_Chapter.xhtml_PB11)–[14](#533412_2_En_1_Chapter.xhtml_PB14), [304](#533412_2_En_12_Chapter.xhtml_PB304)Stem[23](#533412_2_En_2_Chapter.xhtml_PB23)Stemming[279](#533412_2_En_11_Chapter.xhtml_PB279), [323](#533412_2_En_13_Chapter.xhtml_PB323), [326](#533412_2_En_13_Chapter.xhtml_PB326), [327](#533412_2_En_13_Chapter.xhtml_PB327), [329](#533412_2_En_13_Chapter.xhtml_PB329), [338](#533412_2_En_13_Chapter.xhtml_PB338)Stochastic POS tagging47Stop Words[330](#533412_2_En_13_Chapter.xhtml_PB330)Subject-Predicate-Object (SPO)[228](#533412_2_En_9_Chapter.xhtml_PB228)SummaRuNNer[221](#533412_2_En_9_Chapter.xhtml_PB221), [222](#533412_2_En_9_Chapter.xhtml_PB222)Supervised discourse segmentation[159](#533412_2_En_7_Chapter.xhtml_PB159)Supervised learning (SL)[129](#533412_2_En_6_Chapter.xhtml_PB129)SVD model[208](#533412_2_En_9_Chapter.xhtml_PB208)Symbolic representations[122](#533412_2_En_6_Chapter.xhtml_PB122)Synonyms[125](#533412_2_En_6_Chapter.xhtml_PB125)Synsets[130](#533412_2_En_6_Chapter.xhtml_PB130), [149](#533412_2_En_6_Chapter.xhtml_PB149)Syntactic ambiguity[7](#533412_2_En_1_Chapter.xhtml_PB7)Syntactic levels[6](#533412_2_En_1_Chapter.xhtml_PB6)Syntactic parsing[82](#533412_2_En_4_Chapter.xhtml_PB82)Syntactic rules[70](#533412_2_En_4_Chapter.xhtml_PB70)Syntax[50](#533412_2_En_3_Chapter.xhtml_PB50), [69](#533412_2_En_4_Chapter.xhtml_PB69)–[72](#533412_2_En_4_Chapter.xhtml_PB72)Syntax analysis[14](#533412_2_En_1_Chapter.xhtml_PB14), [69](#533412_2_En_4_Chapter.xhtml_PB69)TTag sequence frequency[62](#533412_2_En_3_Chapter.xhtml_PB62)Taggers Evaluations[65](#533412_2_En_3_Chapter.xhtml_PB65)–[67](#533412_2_En_3_Chapter.xhtml_PB67)Tagging[46](#533412_2_En_3_Chapter.xhtml_PB46)–[50](#533412_2_En_3_Chapter.xhtml_PB50), [59](#533412_2_En_3_Chapter.xhtml_PB59)–[67](#533412_2_En_3_Chapter.xhtml_PB67), [375](#533412_2_En_15_Chapter.xhtml_PB375), [376](#533412_2_En_15_Chapter.xhtml_PB376), [396](#533412_2_En_15_Chapter.xhtml_PB396)Tagset[58](#533412_2_En_3_Chapter.xhtml_PB58)–[60](#533412_2_En_3_Chapter.xhtml_PB60)Taskmaster[470](#533412_2_En_17_Chapter.xhtml_PB470)TensorFlow[356](#533412_2_En_14_Chapter.xhtml_PB356), [375](#533412_2_En_15_Chapter.xhtml_PB375), [395](#533412_2_En_15_Chapter.xhtml_PB395)–[397](#533412_2_En_15_Chapter.xhtml_PB397), [405](#533412_2_En_15_Chapter.xhtml_PB405), [411](#533412_2_En_16_Chapter.xhtml_PB411), [412](#533412_2_En_16_Chapter.xhtml_PB412), [421](#533412_2_En_16_Chapter.xhtml_PB421)–[428](#533412_2_En_16_Chapter.xhtml_PB428), [430](#533412_2_En_16_Chapter.xhtml_PB430), [441](#533412_2_En_17_Chapter.xhtml_PB441), [445](#533412_2_En_17_Chapter.xhtml_PB445)–[470](#533412_2_En_17_Chapter.xhtml_PB470)Term-context matrix[142](#533412_2_En_6_Chapter.xhtml_PB142), [144](#533412_2_En_6_Chapter.xhtml_PB144), [149](#533412_2_En_6_Chapter.xhtml_PB149)Term Distribution Models[202](#533412_2_En_9_Chapter.xhtml_PB202)–[207](#533412_2_En_9_Chapter.xhtml_PB207)Term-document Matrix[140](#533412_2_En_6_Chapter.xhtml_PB140)–[142](#533412_2_En_6_Chapter.xhtml_PB142)Term-frequency (TF)[200](#533412_2_En_9_Chapter.xhtml_PB200)Text analysis[277](#533412_2_En_11_Chapter.xhtml_PB277), [284](#533412_2_En_11_Chapter.xhtml_PB284), [288](#533412_2_En_11_Chapter.xhtml_PB288), [292](#533412_2_En_11_Chapter.xhtml_PB292), [296](#533412_2_En_11_Chapter.xhtml_PB296), [334](#533412_2_En_13_Chapter.xhtml_PB334)–[336](#533412_2_En_13_Chapter.xhtml_PB336)Text classification[279](#533412_2_En_11_Chapter.xhtml_PB279), [375](#533412_2_En_15_Chapter.xhtml_PB375)–[378](#533412_2_En_15_Chapter.xhtml_PB378)Text coherent[160](#533412_2_En_7_Chapter.xhtml_PB160)Text processing[283](#533412_2_En_11_Chapter.xhtml_PB283)–[284](#533412_2_En_11_Chapter.xhtml_PB284), [288](#533412_2_En_11_Chapter.xhtml_PB288)Text summarization[213](#533412_2_En_9_Chapter.xhtml_PB213)–[224](#533412_2_En_9_Chapter.xhtml_PB224), [235](#533412_2_En_9_Chapter.xhtml_PB235), [236](#533412_2_En_9_Chapter.xhtml_PB236)Text Tiling[210](#533412_2_En_9_Chapter.xhtml_PB210)*TextCategorizer*[375](#533412_2_En_15_Chapter.xhtml_PB375), [378](#533412_2_En_15_Chapter.xhtml_PB378)–[384](#533412_2_En_15_Chapter.xhtml_PB384), [386](#533412_2_En_15_Chapter.xhtml_PB386)–[389](#533412_2_En_15_Chapter.xhtml_PB389), [393](#533412_2_En_15_Chapter.xhtml_PB393), [394](#533412_2_En_15_Chapter.xhtml_PB394)*TextTeaser*[221](#533412_2_En_9_Chapter.xhtml_PB221)*TextTiling algorithm*158Thesaurus[133](#533412_2_En_6_Chapter.xhtml_PB133)–[140](#533412_2_En_6_Chapter.xhtml_PB140)TL system[235](#533412_2_En_9_Chapter.xhtml_PB235)Tokenization[277](#533412_2_En_11_Chapter.xhtml_PB277), [279](#533412_2_En_11_Chapter.xhtml_PB279)–[280](#533412_2_En_11_Chapter.xhtml_PB280), [290](#533412_2_En_11_Chapter.xhtml_PB290)–[296](#533412_2_En_11_Chapter.xhtml_PB296), 314–320, [323](#533412_2_En_13_Chapter.xhtml_PB323)–[326](#533412_2_En_13_Chapter.xhtml_PB326), [338](#533412_2_En_13_Chapter.xhtml_PB338)Tokens[23](#533412_2_En_2_Chapter.xhtml_PB23)Top-Down parser[83](#533412_2_En_4_Chapter.xhtml_PB83)–[85](#533412_2_En_4_Chapter.xhtml_PB85)Topic-based method[221](#533412_2_En_9_Chapter.xhtml_PB221)–[222](#533412_2_En_9_Chapter.xhtml_PB222)Topic generation[377](#533412_2_En_15_Chapter.xhtml_PB377)Transfer learning (TL)[175](#533412_2_En_8_Chapter.xhtml_PB175)–[180](#533412_2_En_8_Chapter.xhtml_PB180), [196](#533412_2_En_8_Chapter.xhtml_PB196)TransferTransfo Conversational Agents[234](#533412_2_En_9_Chapter.xhtml_PB234)–[236](#533412_2_En_9_Chapter.xhtml_PB236)Transformation-based Learning[63](#533412_2_En_3_Chapter.xhtml_PB63), [67](#533412_2_En_3_Chapter.xhtml_PB67)Transformers[171](#533412_2_En_7_Chapter.xhtml_PB171), [188](#533412_2_En_8_Chapter.xhtml_PB188)–[192](#533412_2_En_8_Chapter.xhtml_PB192), [194](#533412_2_En_8_Chapter.xhtml_PB194)–[196](#533412_2_En_8_Chapter.xhtml_PB196), [277](#533412_2_En_11_Chapter.xhtml_PB277), [411](#533412_2_En_16_Chapter.xhtml_PB411)–[416](#533412_2_En_16_Chapter.xhtml_PB416), [420](#533412_2_En_16_Chapter.xhtml_PB420)–[428](#533412_2_En_16_Chapter.xhtml_PB428), [432](#533412_2_En_16_Chapter.xhtml_PB432)–[438](#533412_2_En_16_Chapter.xhtml_PB438), [441](#533412_2_En_17_Chapter.xhtml_PB441), [445](#533412_2_En_17_Chapter.xhtml_PB445)–[470](#533412_2_En_17_Chapter.xhtml_PB470)Trigrams[21](#533412_2_En_2_Chapter.xhtml_PB21), [27](#533412_2_En_2_Chapter.xhtml_PB27), [33](#533412_2_En_2_Chapter.xhtml_PB33), [305](#533412_2_En_12_Chapter.xhtml_PB305)Turing, A.[4](#533412_2_En_1_Chapter.xhtml_PB4), [8](#533412_2_En_1_Chapter.xhtml_PB8)Turing test[4](#533412_2_En_1_Chapter.xhtml_PB4)Two-tower model[201](#533412_2_En_9_Chapter.xhtml_PB201)UUnigram[21](#533412_2_En_2_Chapter.xhtml_PB21), [27](#533412_2_En_2_Chapter.xhtml_PB27), [28](#533412_2_En_2_Chapter.xhtml_PB28), [33](#533412_2_En_2_Chapter.xhtml_PB33)Unsupervised discourse segmentation[156](#533412_2_En_7_Chapter.xhtml_PB156)Utterance[23](#533412_2_En_2_Chapter.xhtml_PB23)VVagueness[104](#533412_2_En_5_Chapter.xhtml_PB104), [105](#533412_2_En_5_Chapter.xhtml_PB105)Vectorial representations[122](#533412_2_En_6_Chapter.xhtml_PB122)Vector space model[200](#533412_2_En_9_Chapter.xhtml_PB200)–[204](#533412_2_En_9_Chapter.xhtml_PB204)Verb-phrase (VP)[74](#533412_2_En_4_Chapter.xhtml_PB74)–[75](#533412_2_En_4_Chapter.xhtml_PB75)Verb phrase subcategorization[76](#533412_2_En_4_Chapter.xhtml_PB76)–[77](#533412_2_En_4_Chapter.xhtml_PB77)Verbs[45](#533412_2_En_3_Chapter.xhtml_PB45), [46](#533412_2_En_3_Chapter.xhtml_PB46), 49, [56](#533412_2_En_3_Chapter.xhtml_PB56)–[58](#533412_2_En_3_Chapter.xhtml_PB58), [61](#533412_2_En_3_Chapter.xhtml_PB61), [65](#533412_2_En_3_Chapter.xhtml_PB65)Verifiability[104](#533412_2_En_5_Chapter.xhtml_PB104)WWake word[443](#533412_2_En_17_Chapter.xhtml_PB443), [444](#533412_2_En_17_Chapter.xhtml_PB444)Wide&Deep model[201](#533412_2_En_9_Chapter.xhtml_PB201), 205William Shakespeare[32](#533412_2_En_2_Chapter.xhtml_PB32)WordCloud[323](#533412_2_En_13_Chapter.xhtml_PB323), [336](#533412_2_En_13_Chapter.xhtml_PB336)–[338](#533412_2_En_13_Chapter.xhtml_PB338)Word Form[23](#533412_2_En_2_Chapter.xhtml_PB23)Word frequency[62](#533412_2_En_3_Chapter.xhtml_PB62)WordNet[127](#533412_2_En_6_Chapter.xhtml_PB127), [129](#533412_2_En_6_Chapter.xhtml_PB129)–[133](#533412_2_En_6_Chapter.xhtml_PB133), [149](#533412_2_En_6_Chapter.xhtml_PB149)Word prediction[19](#533412_2_En_2_Chapter.xhtml_PB19), [20](#533412_2_En_2_Chapter.xhtml_PB20)Word sense[127](#533412_2_En_6_Chapter.xhtml_PB127)Word sense disambiguation (WSD)[127](#533412_2_En_6_Chapter.xhtml_PB127)–[129](#533412_2_En_6_Chapter.xhtml_PB129), [148](#533412_2_En_6_Chapter.xhtml_PB148), [149](#533412_2_En_6_Chapter.xhtml_PB149)Word tokenization[279](#533412_2_En_11_Chapter.xhtml_PB279)Word usage frequency[295](#533412_2_En_11_Chapter.xhtml_PB295)–[296](#533412_2_En_11_Chapter.xhtml_PB296)Word vectors[140](#533412_2_En_6_Chapter.xhtml_PB140), [353](#533412_2_En_14_Chapter.xhtml_PB353), [354](#533412_2_En_14_Chapter.xhtml_PB354), [357](#533412_2_En_14_Chapter.xhtml_PB357)–[360](#533412_2_En_14_Chapter.xhtml_PB360)word2vec[354](#533412_2_En_14_Chapter.xhtml_PB354), [360](#533412_2_En_14_Chapter.xhtml_PB360)World knowledge[120](#533412_2_En_6_Chapter.xhtml_PB120), [128](#533412_2_En_6_Chapter.xhtml_PB128)XXiao Ice QA System[232](#533412_2_En_9_Chapter.xhtml_PB232)–[234](#533412_2_En_9_Chapter.xhtml_PB234)Xiaowei[443](#533412_2_En_17_Chapter.xhtml_PB443), [470](#533412_2_En_17_Chapter.xhtml_PB470)ZZeugma Test[124](#533412_2_En_6_Chapter.xhtml_PB124)–[125](#533412_2_En_6_Chapter.xhtml_PB125), [148](#533412_2_En_6_Chapter.xhtml_PB148)Zipf’s law[36](#533412_2_En_2_Chapter.xhtml_PB36)