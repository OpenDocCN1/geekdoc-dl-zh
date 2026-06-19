![](images/978-981-16-8615-3_CoverFigure.jpg)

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

More information about this series at [https://​link.​springer.​com/​bookseries/​16715](https://link.springer.com/bookseries/16715)

Teik Toe TeohNanyang Business School, Nanyang Technological University, Singapore, SingaporeZheng RongNanyang Technological University, Singapore, SingaporeISSN 2730-9908e-ISSN 2730-9916Machine Learning: Foundations, Methodologies, and ApplicationsISBN 978-981-16-8614-6e-ISBN 978-981-16-8615-3[https://doi.org/10.1007/978-981-16-8615-3](https://doi.org/10.1007/978-981-16-8615-3)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Singapore Pte Ltd.

The registered company address is: 152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

Preface

This book is a practical guide to Python programming and artificial intelligence, written by [Dr.​ Teoh Teik Toe](http://research.ntu.edu.sg/expertise/academicprofile/Pages/StaffProfile.aspx?ST_EMAILID=TTTEOH). It contains many articles, notes, and lessons learnt on Python programming, artificial intelligence, and deep learning during Dr. Teoh’s career as a deep learning practitioner and a trusted advisor.

Dr. Teoh has been pursuing research in big data, deep learning, cybersecurity, artificial intelligence, machine learning, and software development for more than 25 years. His works have been published in more than 50 journals, conference proceedings, books, and book chapters. His qualifications include a PhD in computer engineering from the NTU, Doctor of Business Administration from the University of Newcastle, Master of Law from the NUS, LLB and LLM from the UoL, and CFA, ACCA and CIMA. He has more than 15 years’ experience in data mining, quantitative analysis, data statistics, finance, accounting, and law and is passionate about the synergy between business and technology. He believes that artificial intelligence should be made easy for all to understand and is eager to share his knowledge of the field.

Zheng Rong is a software engineer with 4 years of experience. He embraces the ambiguity of data and enjoys the challenges presented by business problems. He has 3 years of teaching experience in data mining and data science, and coauthored three journal publications on artificial intelligence and deep learning. He is interested in making artificial intelligence programming and technology easy to understand for all, including those from a non-technical background.

The field of artificial intelligence is very broad. It focuses on creating systems capable of executing tasks which would require some form of human intelligence. In-depth knowledge and understanding of the field is required to be able to develop good artificial intelligence programs. The concepts used in self-driving cars and virtual assistants like Amazon’s Alexa may seem very complex and difficult to grasp. Entering the field of artificial intelligence and data science can seem daunting to beginners with little to no prior background, especially those with no programming experience.

Throughout his career, Dr. Teoh has delivered many lectures to students from all walks of life about artificial intelligence. There were many students who had limited experience in programming and began with no knowledge of artificial intelligence. However, under his guidance, they eventually gained confidence in writing their own artificial intelligence programs. Through the materials compiled in this book, he hopes to empower more beginners who are eager to study artificial intelligence and enrich their learning process. Hence, the aim of *Artificial Intelligence in Python* is to make AI accessible and easy to understand for people with little to no programming experience through practical exercises. By going through the materials covered in this book, newcomers will gain the knowledge they need on how to create such systems, which are capable of executing tasks that require some form of human-like intelligence.

This book will begin by introducing readers to various topics and examples of programming in Python, as well as key concepts in artificial intelligence. Python will be introduced, and programming skills will be imparted as we go along. Concepts and code snippets will be covered in a step-by-step manner to guide and instill confidence in beginners. Complex subjects in deep learning and machine learning will be broken down into easy-to-digest content and examples. Basics of artificial intelligence, such as classification and regression, will be imparted to build a solid foundation for beginners before moving to more advanced chapters. Artificial intelligence implementations will also be shared, allowing beginners to generate their own artificial intelligence algorithms for reinforcement learning, style transfer, chatbots, and speech and natural language processing.

Teik Toe TeohZheng RongSingapore, SingaporeAcknowledgments

We would like to acknowledge and thank all our families and friends who have supported us throughout this journey, as well as all those who have helped make this book possible.

Our tutorials and code are compiled from various sources. Without the work of the authors in the references, our book would not have been possible. Credits for Python installation goes to quantecon and pdflatex. The following codes are compiled so that it can be a quick guide and reference.

# Part IPython

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_1](https://doi.org/10.1007/978-981-16-8615-3_1)

# 1. Python for Artificial Intelligence

Teik Toe Teoh^([1](#522729_1_En_1_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_1_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Python is a very popular programming language with many great features for developing Artificial Intelligence. Many Artificial Intelligence developers all around the world use Python. This chapter will provide an introduction to the Python Programming Language before covering its history and common uses and explain why it is so popular among Artificial Intelligence developers.

> **Learning outcomes:**
> 
> *   Introduce the Python programming language.

**“Python has gotten sufficiently weapons grade that we don’t descend into R anymore. Sorry, R people. I used to be one of you but we no longer descend into R.” – Chris Wiggins**

[Python](https://www.python.org) is a general-purpose programming language conceived in 1989 by Dutch programmer [Guido van Rossum](https://en.wikipedia.org/wiki/Guido_van_Rossum).

Python is free and open source, with development coordinated through the [Python Software Foundation](https://www.python.org/psf/).

Python has experienced rapid adoption in the last decade and is now one of the most commonly used programming languages.

## 1.1 Common Uses

Python is a general-purpose language used in almost all application domains such as

*   Communications

*   Web development (Flask and Django covered in the future chapters)

*   CGI and graphical user interfaces

*   Game development

*   AI and data science (very popular)

*   Multimedia, data processing, security, etc.

Python is beginner-friendly and routinely used to teach computer science and programming in the top computer science programs.

Python is particularly popular within the scientific and data science communities.

It is steadily [replacing familiar tools like Excel](https://news.efinancialcareers.com/us-en/3002556/python-replaced-excel-banking) in the fields of finance and banking.

### 1.1.1 Relative Popularity

The following chart, produced using Stack Overflow Trends, shows one measure of the relative popularity of Python.![](images/522729_1_En_1_Chapter/522729_1_En_1_Figa_HTML.png)

The figure indicates not only that Python is widely used but also that adoption of Python has accelerated significantly since 2012.

This is driven at least in part by uptake in the scientific domain, particularly in rapidly growing fields like data science.

For example, the popularity of [pandas](http://pandas.pydata.org/), a library for data analysis with Python, has exploded, as seen here.

(The corresponding time path for MATLAB is shown for comparison.)

Note that pandas takes off in 2012, which is the same year that we see Python’s popularity begins to spike in the first figure.

Overall, it is clear that

*   Python is [one of the most popular programming languages worldwide](http://spectrum.ieee.org/computing/software/the-2017-top-programming-languages).

*   Python is a major tool for scientific computing, accounting for a rapidly rising share of scientific work around the globe.

![](images/522729_1_En_1_Chapter/522729_1_En_1_Figb_HTML.png)

### 1.1.2 Features

Python is a [high-level language](https://en.wikipedia.org/wiki/High-level_programming_language) suitable for rapid development.

It has a relatively small core language supported by many libraries.

Multiple programming styles are supported (procedural, object-oriented, functional, etc.)

Python is interpreted rather than compiled.

### 1.1.3 Syntax and Design

One nice feature of Python is its elegant syntax—we will see many examples later on.

Elegant code might sound superfluous, but in fact it is highly beneficial because it makes the syntax easy to read and easy to remember.

Remembering how to read from files, sort dictionaries, and other such routine tasks means that you do not need to break your flow in order to hunt down correct syntax.

Closely related to elegant syntax is an elegant design.

Features like iterators, generators, decorators, and list comprehensions make Python highly expressive, allowing you to get more done with less code.

[Namespaces](https://en.wikipedia.org/wiki/Namespace) improve productivity by cutting down on bugs and syntax errors.

## 1.2 Scientific Programming

Python has become one of the core languages of scientific computing.

It is either the dominant player or a major player in

*   [Machine learning and data science](http://scikit-learn.org/stable/)

*   [Astronomy](http://www.astropy.org/)

*   [Artificial intelligence](https://wiki.python.org/moin/PythonForArtificialIntelligence)

*   [Chemistry](http://chemlab.github.io/chemlab/)

*   [Computational biology](http://biopython.org/wiki/Main_Page)

*   [Meteorology](https://pypi.org/project/meteorology/)

Its popularity in economics is also beginning to rise.

## 1.3 Why Python for Artificial Intelligence

Python is very popular for Artificial Intelligence developers for a few reasons:

1.  1.

    It is easy to use:

*   Python is easy to use and has a fast learning curve. New data scientists can easily learn Python with its simple to utilize syntax and better comprehensibility.

*   Python additionally gives a lot of data mining tools that help in better handling of the data, for example, Rapid Miner, Weka, Orange, and so on.

*   Python is significant for data scientists since it has many useful and easy to use libraries like Pandas, NumPy, SciPy, TensorFlow, and many more concepts that a skilled Python programmer must be well acquainted with.

1.  2.

    Python is flexible:

*   Python not only lets you create software but also enables you to deal with the analysis, computing of numeric and logical data, and web development.

*   Python has additionally become ubiquitous on the web, controlling various prominent websites with web development frameworks like TurboGears, Django, and Tornado.

*   It is perfect for developers who have the talent for application and web development. No big surprise, most data scientists favor this to the next programming alternatives available in the market.

1.  3.

    Python builds better analytics tools:

*   Data analytics is a necessary part of data science. Data analytics tools give information about different frameworks that are important to assess the performance in any business. Python programming language is the best choice for building data analytics tools.

*   Python can easily provide better knowledge, get examples, and correlate data from big datasets. Python is additionally significant in self-service analytics. Python has likewise helped the data mining organizations to all the more likely to handle the data for their sake.

1.  4.

    Python is significant for deep learning:

*   Python has a lot of packages like TensorFlow, Keras, and Theano that are assisting data scientists with developing deep learning algorithms. Python gives superior help with regard to deep learning algorithms.

*   Deep learning algorithms were inspired by the human brain architecture. It manages to build artificial neural networks that reenact the conduct of the human mind. Deep learning neural networks give weight and biasing to different input parameters and give the desired output.

1.  5.

    Huge community base:

*   Python has a gigantic community base of engineers and data scientists like [Python.​org](http://Python.org), [Fullstackpython.​com](http://Fullstackpython.com), [realpython.​com](http://realpython.com), etc. Python developers can impart their issues and thoughts to the community. Python Package Index is an extraordinary place to explore the different skylines of the Python programming language. Python developers are continually making enhancements in the language that is helping it to turn out to be better over time.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_2](https://doi.org/10.1007/978-981-16-8615-3_2)

# 2. Getting Started

Teik Toe Teoh^([1](#522729_1_En_2_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_2_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

In order to write Python code effectively, this chapter will introduce various software development tools that will aid the learning and development process. Jupyter Notebook and Anaconda are very useful tools that will make programming in Python simpler for learners and are commonly used in the industry. Setting up your development environment will be simple to achieve through following our step-by-step guide.

In this chapter, we will be focusing on setting up our Python environment.

## 2.1 Setting up Your Python Environment

In this lecture, you will learn how to

1.  1.

    Set up your very own Python environment and get it up and running.

2.  2.

    Execute simple Python commands.

3.  3.

    Run a sample program.

4.  4.

    Install the code libraries that are needed for our lecture.

## 2.2 Anaconda

The [core Python package](https://www.python.org/downloads/) is easy to install but **not** what you should choose for these lectures.

We require certain libraries and the scientific programing eco system, which

*   The core installation (e.g., Python 3.7) does not provide.

*   Is painful to install one piece at a time (*concept of a package manager*).

Hence, we will be using a distribution with the following features:

1.  1.

    The core Python language **and**

2.  2.

    Compatible versions of the most popular scientific libraries.

And, we are using [Anaconda](https://www.anaconda.com/what-is-anaconda/).

Anaconda is

*   Very popular

*   Cross-platform

*   Comprehensive

*   Completely unrelated to the Nicki Minaj song of the same name

Anaconda also comes with a great package management system to organize your code libraries.

Note

All of what follows assumes that you adopt this recommendation.

### 2.2.1 Installing Anaconda

To install Anaconda, [download](https://www.anaconda.com/download/) the binary and follow the instructions.

Important points:

*   Install the latest version.

*   If you are asked during the installation process whether you would like to make Anaconda your default Python installation, say yes.

### 2.2.2 Further Installation Steps

Choose the version corresponding to your operating system (Fig. [2.1](#522729_1_En_2_Chapter.xhtml_Fig1)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig1_HTML.png)

Fig. 2.1

Anaconda installation page

Choose Python 3.6 or higher (for newer versions; Fig. [2.2](#522729_1_En_2_Chapter.xhtml_Fig2)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig2_HTML.png)

Fig. 2.2

Python version

Open the installer after you have downloaded it. Double click on it to open installer (Fig. [2.3](#522729_1_En_2_Chapter.xhtml_Fig3)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig3_HTML.png)

Fig. 2.3

After you have downloaded your installer

Click next (Fig. [2.4](#522729_1_En_2_Chapter.xhtml_Fig4)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig4_HTML.png)

Fig. 2.4

Continue installation

Accept the terms and click next (Fig. [2.5](#522729_1_En_2_Chapter.xhtml_Fig5)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig5_HTML.png)

Fig. 2.5

Continue installation

Use this setting (Fig. [2.6](#522729_1_En_2_Chapter.xhtml_Fig6)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig6_HTML.png)

Fig. 2.6

Continue installation

Use start menu and find anaconda prompt (Figs. [2.7](#522729_1_En_2_Chapter.xhtml_Fig7) and [2.8](#522729_1_En_2_Chapter.xhtml_Fig8)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig7_HTML.png)

Fig. 2.7

Use start menu and find anaconda prompt

![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig8_HTML.png)

Fig. 2.8

Anaconda prompt—used for installing packages

Congratulations! You have successfully installed anaconda.

### 2.2.3 Updating Anaconda

Anaconda supplies a tool called conda to manage and upgrade your Anaconda packages.

One conda command you should execute regularly is the one that updates the whole Anaconda distribution.

As a practice run, please execute the following:

1.  1.

    Open up a terminal.

2.  2.

    Type conda update anaconda.

For more information on conda, type conda help in a terminal.

## 2.3 Installing Packages

Open up anaconda prompt.

Use start menu and find anaconda prompt (Fig. [2.9](#522729_1_En_2_Chapter.xhtml_Fig9)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig9_HTML.png)

Fig. 2.9

Anaconda prompt—used for installing packages

Command: pip install ∖<package-name∖>

## 2.4 Virtual Environment

A virtual environment is a Python environment such that the Python interpreter, libraries, and scripts installed into it are isolated from those installed in other virtual environment (Fig. [2.10](#522729_1_En_2_Chapter.xhtml_Fig10)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig10_HTML.png)

Fig. 2.10

Create virtual environment

Command: python -m venv ∖<name of env∖>

Once you have created a virtual environment, you may activate it (Fig. [2.11](#522729_1_En_2_Chapter.xhtml_Fig11)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig11_HTML.png)

Fig. 2.11

Activate virtual environment

On Windows, run:

∖<name of env∖>∖Scripts∖activate.bat

On Unix or MacOS, run:

source ∖<name of env∖>/bin/activate

After which we can pip install any libraries using the command above

## 2.5 Jupyter Notebooks

[Jupyter](http://jupyter.org/) notebooks are one of the many possible ways to interact with Python and the scientific libraries.

They use a *browser-based* interface to Python with

*   The ability to write and execute Python commands.

*   Formatted output in the browser, including tables, figures, animation, etc.

*   The option to mix in formatted text and mathematical expressions.

Because of these features, Jupyter is now a major player in the scientific computing ecosystem (Fig. [2.12](#522729_1_En_2_Chapter.xhtml_Fig12)).![](images/522729_1_En_2_Chapter/522729_1_En_2_Fig12_HTML.png)

Fig. 2.12

A Jupyter Notebook viewed in the browser

While Jupyter is not the only way to code in Python, it is great for when you wish to

*   Get started.

*   Test new ideas or interact with small pieces of code.

*   Share scientific ideas with students or colleagues.

### 2.5.1 Starting the Jupyter Notebook

Once you have installed Anaconda, you can start the Jupyter Notebook. Either

*   Search for Jupyter in your applications menu, or

*   Open up a terminal and type jupyter notebook.

*   Windows users should substitute “Anaconda command prompt” for “terminal” in the previous line.

If you use the second option, you will see something like this:

The output tells us the notebook is running at http://localhost: 8888/.

*   localhost is the name of the local machine.

*   8888 refers to [port number](https://en.wikipedia.org/wiki/Port_%2528computer_networking%2529) 8888 on your computer.

Thus, the Jupyter kernel is listening for Python commands on port 8888 of our local machine.

Hopefully, your default browser has also opened up with a web page that looks something like this:

What you see here is called the Jupyter *dashboard*.

If you look at the URL at the top, it should be localhost:8888 or similar, matching the message above.

Assuming all this has worked OK, you can now click on New at the top right and select Python 3 or similar.

Here is what shows up on our machine:

The notebook displays an *active cell*, into which you can type Python commands.

### 2.5.2 Notebook Basics

Let us start with how to edit code and run simple programs.

#### Running Cells

Notice that, in the previous figure, the cell is surrounded by a green border.

This means that the cell is in *edit mode*.

In this mode, whatever you type will appear in the cell with the flashing cursor.

When you are ready to execute the code in a cell, hit Shift-Enter instead of the usual Enter.

(Note: There are also menu and button options for running code in a cell that you can find by exploring.)

#### Modal Editing

The next thing to understand about the Jupyter Notebook is that it uses a *modal* editing system.

This means that the effect of typing at the keyboard **depends on which mode you are in**.

The two modes are

1.  1.Edit mode

    *   It is indicated by a green border around one cell, plus a blinking cursor.

    *   Whatever you type appears as is in that cell.

2.  2.Command mode![](images/522729_1_En_2_Chapter/522729_1_En_2_Figa_HTML.png)![](images/522729_1_En_2_Chapter/522729_1_En_2_Figb_HTML.png)

    *   The green border is replaced by a gray (or gray and blue) border.

    *   Keystrokes are interpreted as commands—for example, typing b adds a new cell below the current one.

    ![](images/522729_1_En_2_Chapter/522729_1_En_2_Figc_HTML.png)

To switch to

*   Command mode from edit mode, hit the Esc key or Ctrl-M.

*   Edit mode from command mode, hit Enter or click in a cell.

The modal behavior of the Jupyter Notebook is very efficient when you get used to it.

#### Inserting Unicode (e.g., Greek Letters)

Python supports [unicode](https://docs.python.org/3/howto/unicode.html), allowing the use of characters such as *α* and *β* as names in your code.

In a code cell, try typing ∖alpha and then hitting the tab key on your keyboard.

#### A Test Program

Let us run a test program.

Here is an arbitrary program we can use: [http://​matplotlib.​org/​3.​1.​1/​gallery/​pie_​and_​polar_​charts/​polar_​bar.​html](http://matplotlib.org/3.1.1/gallery/pie_and_polar_charts/polar_bar.html).

On that page, you will see the following code:![](images/522729_1_En_2_Chapter/522729_1_En_2_Figaa_HTML.png)

Do not worry about the details for now—let us just run it and see what happens.

The easiest way to run this code is to copy and paste it into a cell in the notebook.

Hopefully, you will get a similar plot.

### 2.5.3 Working with the Notebook

Here are a few more tips on working with Jupyter Notebooks.

#### Tab Completion

In the previous program, we executed the line import numpy as np.

*   NumPy is a numerical library we will work with in depth.

After this import command, functions in NumPy can be accessed with np.function_name type syntax.

*   For example, try np.random.randn(3).

We can explore these attributes of np using the Tab key.

For example, here we type np.ran and hit Tab.

Jupyter offers up the two possible completions, random and rank.

In this way, the Tab key shows you available completion options and can reduce the amount of typing required.

#### On-Line Help

To get help on np, say, we can execute np?. However, do remember to import numpy first.![](images/522729_1_En_2_Chapter/522729_1_En_2_Figbb_HTML.png)

Documentation appears in a split window of the browser, like so:

Clicking on the top right of the lower split closes the on-line help.

#### Other Content

In addition to executing code, the Jupyter Notebook allows you to embed text, equations, figures, and even videos in the page.

For example, here we enter a mixture of plain text and LaTeX instead of code.

Next, we press the Esc button to enter command mode and then type m to indicate that we are writing [Markdown](http://daringfireball.net/projects/markdown/), a markup language similar to (but simpler than) LaTeX.

(You can also use your mouse to select Markdown from the Code drop-down box just below the list of menu items.)

Now we Shift+Enter to produce this:

### 2.5.4 Sharing Notebooks

Notebook files are just text files structured in [JSON](https://en.wikipedia.org/wiki/JSON) and typically ending with .ipynb.

You can share them in the usual way that you share files—or by using web services such as [nbviewer](http://nbviewer.jupyter.org/).

The notebooks you see on that site are **static** html representations.

To run one, download it as an ipynb file by clicking on the download icon.

Save it somewhere, navigate to it from the Jupyter dashboard, and then run as discussed above.![](images/522729_1_En_2_Chapter/522729_1_En_2_Figd_HTML.png)![](images/522729_1_En_2_Chapter/522729_1_En_2_Fige_HTML.png)![](images/522729_1_En_2_Chapter/522729_1_En_2_Figf_HTML.png)![](images/522729_1_En_2_Chapter/522729_1_En_2_Figg_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_3](https://doi.org/10.1007/978-981-16-8615-3_3)

# 3. An Introductory Example

Teik Toe Teoh^([1](#522729_1_En_3_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_3_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

A few introduction scripts are provided here as we break down the components written in a standard Python script. Introductory concepts such as importing packages, code syntax, and variable names will be covered in this chapter. Basic topics such as lists, loops, and conditions would be touched on to get readers with no Python programming experience started.

> **Learning outcomes:**
> 
> *   Learn how to import files and packages into Python.
>     
>     
> *   Learn about lists in Python.
>     
>     
> *   Learn how to use various loops in Python.

## 3.1 Overview

We are now ready to start learning the Python language itself.

In this lecture, we will write and then pick apart small Python programs.

The objective is to introduce you to basic Python syntax and data structures.

Deeper concepts will be covered in later lectures.

You should have read the chapter on getting started with Python before beginning this one.

## 3.2 The Task: Plotting a White Noise Process

Suppose we want to simulate and plot the white noise process *𝜖* [0], *𝜖* [1], …, *𝜖* [*T*], where each draw *𝜖* [*t*] is independent standard normal.

In other words, we want to generate figures that look something like this:

(Here *t* is on the horizontal axis and *𝜖* [*t*] is on the vertical axis.)

We will do this in several different ways, each time learning something more about Python.

We run the following command first, which helps ensure that plots appear in the notebook if you run it on your own machine.![](images/522729_1_En_3_Chapter/522729_1_En_3_Figa_HTML.png)

## 3.3 Our First Program

Here are a few lines of code that perform the task we set:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figay_HTML.png)

Let us break this program down and see how it works.

### 3.3.1 Imports

The first two lines of the program import functionality from external code libraries.

The first line imports NumPy, a favorite Python package for tasks like

*   Working with arrays (vectors and matrices)

*   Common mathematical functions like cos and sqrt

*   Generating random numbers

*   Linear algebra, etc.

After import numpy as np, we have access to these attributes via the syntax np.attribute.

Here are two more examples:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figb_HTML.png) ![](images/522729_1_En_3_Chapter/522729_1_En_3_Figc_HTML.png)We could also use the following syntax:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figd_HTML.png)

But the former method (using the short name np) is convenient and more standard.

#### Why So Many Imports?

Python programs typically require several import statements.

The reason is that the core language is deliberately kept small, so that it is easy to learn and maintain.

When you want to do something interesting with Python, you almost always need to import additional functionality.

#### Packages

As stated above, NumPy is a Python *package*.

Packages are used by developers to organize code they wish to share.

In fact, a package is just a directory containing

1.  1.

    Files with Python code—called **modules** in Python speak.

2.  2.

    Possibly some compiled code that can be accessed by Python (e.g., functions compiled from C or FORTRAN code).

3.  3.

    A file called __init__.py that specifies what will be executed when we type import package_name.

In fact, you can find and explore the directory for NumPy on your computer easily enough if you look around.

On this machine, it is located in![](images/522729_1_En_3_Chapter/522729_1_En_3_Fige_HTML.png)

#### Subpackages

Consider the line 𝜖_values = np.random.randn(100).

Here np refers to the package NumPy, while random is a **subpackage** of NumPy.

Subpackages are just packages that are subdirectories of another package.

### 3.3.2 Importing Names Directly

Recall this code that we saw above:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figf_HTML.png)Here is another way to access NumPy’s square root function![](images/522729_1_En_3_Chapter/522729_1_En_3_Figg_HTML.png)

This is also fine.

The advantage is less typing if we use sqrt often in our code.

The disadvantage is that, in a long program, these two lines might be separated by many other lines.

Then, it is harder for the readers to know where sqrt came from, should they wish to.

### 3.3.3 Random Draws

Returning to our program that plots white noise, the remaining three lines after the import statements are![](images/522729_1_En_3_Chapter/522729_1_En_3_Figh_HTML.png)

The first line generates 100 (quasi) independent standard normals and stores them in 𝜖_values.

The next two lines generate the plot.

We can and will look at various ways to configure and improve this plot below.

## 3.4 Alternative Implementations

Let us try writing some alternative versions of our first program, which plotted Independent and Identically Distributed draws from the normal distribution.

The programs below are less efficient than the original one and hence somewhat artificial.

But they do help us illustrate some important Python syntax and semantics in a familiar setting.

### 3.4.1 A Version with a for Loop

Here is a version that illustrates for loops and Python lists.![](images/522729_1_En_3_Chapter/522729_1_En_3_Figi_HTML.png)In brief,

*   The first line sets the desired length of the time series.

*   The next line creates an empty *list* called 𝜖_values that will store the *𝜖* [*t*] values as we generate them.

*   The statement # empty list is a *comment* and is ignored by Python’s interpreter.

*   The next three lines are the for loop, which repeatedly draws a new random number *𝜖* [*t*] and appends it to the end of the list 𝜖_values.

*   The last two lines generate the plot and display it to the user.

Let us study some parts of this program in more detail.

### 3.4.2 Lists

Consider the statement 𝜖_values = [], which creates an empty list.

Lists are a *native Python data structure* used to group a collection of objects.

For example, try![](images/522729_1_En_3_Chapter/522729_1_En_3_Figj_HTML.png)

The first element of x is an [integer](https://en.wikipedia.org/wiki/Integer_%2528computer_science%2529), the next is a [string](https://en.wikipedia.org/wiki/String_%2528computer_science%2529), and the third is a [Boolean value](https://en.wikipedia.org/wiki/Boolean_data_type).

When adding a value to a list, we can use the syntax list_name. append(some_value).![](images/522729_1_En_3_Chapter/522729_1_En_3_Figk_HTML.png) ![](images/522729_1_En_3_Chapter/522729_1_En_3_Figl_HTML.png)

Here append() is what is called a *method*, which is a function “attached to” an object—in this case, the list x.

We will learn all about methods later on, but just to give you some idea,

*   Python objects such as lists, strings, etc. all have methods that are used to manipulate the data contained in the object.

*   String objects have [string methods](https://docs.python.org/3/library/stdtypes.html#string-methods), list objects have [list methods](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists), etc.

Another useful list method is pop()![](images/522729_1_En_3_Chapter/522729_1_En_3_Figm_HTML.png) ![](images/522729_1_En_3_Chapter/522729_1_En_3_Fign_HTML.png) ![](images/522729_1_En_3_Chapter/522729_1_En_3_Figo_HTML.png)Lists in Python are zero-based (as in C, Java, or Go), so the first element is referenced by x[0].![](images/522729_1_En_3_Chapter/522729_1_En_3_Figp_HTML.png) ![](images/522729_1_En_3_Chapter/522729_1_En_3_Figq_HTML.png)

### 3.4.3 The for Loop

Now let us consider the for loop from [the program above](https://www.docs/part1/python_by_example:firstloopprog), which was![](images/522729_1_En_3_Chapter/522729_1_En_3_Figr_HTML.png)

Python executes the two indented lines ts_length times before moving on.

These two lines are called a code block, since they comprise the “block” of code that we are looping over.

Unlike most other languages, Python knows the extent of the code block *only from indentation*.

In our program, indentation decreases after line 𝜖_values.append(e), telling Python that this line marks the lower limit of the code block.

More on indentation below—for now, let us look at another example of a for loop![](images/522729_1_En_3_Chapter/522729_1_En_3_Figs_HTML.png)This example above helps to illustrate how the for loop works: When we execute a loop of the form![](images/522729_1_En_3_Chapter/522729_1_En_3_Figt_HTML.png)The Python interpreter performs the following:

*   For each element of the sequence, it “binds” the name variable_name to that element and then executes the code block.

The sequence object can in fact be a very general object, as we will see soon enough.

### 3.4.4 A Comment on Indentation

In discussing the for loop, we explained that the code blocks being looped over are delimited by indentation.

In fact, in Python, **all** code blocks (i.e., those occurring inside loops, if clauses, function definitions, etc.) are delimited by indentation.

Thus, unlike most other languages, whitespace in Python code affects the output of the program.

Once you get used to it, this is a good thing. It

*   Forces clean, consistent indentation, improving readability.

*   Removes clutter, such as the brackets or end statements used in other languages.

On the other hand, it takes a bit of care to get right, so please remember:

*   The line before the start of a code block always ends in a colon

    *   for i in range(10):

    *   if x >y:

    *   while x <100:

    *   etc.

*   All lines in a code block **must have the same amount of indentation**.

*   The Python standard is 4 spaces and that is what you should use.

### 3.4.5 While Loops

The for loop is the most common technique for iteration in Python.

But, for the purpose of illustration, let us modify [the program above](https://www.docs/part1/python_by_example:firstloopprog) to use a while loop instead.![](images/522729_1_En_3_Chapter/522729_1_En_3_Figu_HTML.png)Note that

*   The code block for the while loop is again delimited only by indentation.

*   The statement i = i + 1 can be replaced by i += 1.

## 3.5 Another Application

Let us do one more application before we turn to exercises.

In this application, we plot the balance of a bank account over time.

There are no withdraws over the time period, the last date of which is denoted by *T*.

The initial balance is *b* [0] and the interest rate is *r*.

The balance updates from period *t* to *t* + 1 according to![ $$\displaystyle \begin{aligned} b_{t+1} = (1 + r) b_t\end{aligned} $$ ](images/522729_1_En_3_Chapter/522729_1_En_3_Chapter_TeX_Equ1.png)(3.1)In the code below, we generate and plot the sequence *b* [0], *b* [1], …, *b* [*T*] generated by ([3.1](#522729_1_En_3_Chapter.xhtml_Equ1)).Instead of using a Python list to store this sequence, we will use a NumPy array.![](images/522729_1_En_3_Chapter/522729_1_En_3_Figv_HTML.png)

The statement b = np.empty(T+1) allocates storage in memory for T+1 (floating point) numbers.

These numbers are filled in by the for loop.

Allocating memory at the start is more efficient than using a Python list and append, since the latter must repeatedly ask for storage space from the operating system.

Notice that we added a legend to the plot—a feature you will be asked to use in the exercises.

## 3.6 Exercises

Now we turn to exercises. It is important that you complete them before continuing, since they present new concepts we will need.

### 3.6.1 Exercise 1

Your first task is to simulate and plot the correlated time series![ $$\displaystyle \begin{aligned} x_{t+1} = \alpha \, x_t + \epsilon_{t+1} \quad \text{where} \quad x_0 = 0 \quad \text{and} \quad t = 0,\ldots,T \end{aligned}$$ ](images/522729_1_En_3_Chapter/522729_1_En_3_Chapter_TeX_Equa.png)The sequence of shocks {*𝜖* [*t*]} is assumed to be IID and standard normal.In your solution, restrict your import statements to![](images/522729_1_En_3_Chapter/522729_1_En_3_Figw_HTML.png)

Set *T* = 200 and *α* = 0.9.

### 3.6.2 Exercise 2

Starting with your solution to exercise 2, plot three simulated time series, one for each of the cases *α* = 0, *α* = 0.8, and *α* = 0.98.

Use a for loop to step through the *α* values.

If you can, add a legend, to help distinguish between the three time series.

Hints:

*   If you call the plot() function multiple times before calling show(), all of the lines you produce will end up on the same figure.

*   For the legend, note that the expression ’foo’ + str(42) evaluates to ’foo42’.

### 3.6.3 Exercise 3

Similar to the previous exercises, plot the time series![ $$\displaystyle \begin{aligned} x_{t+1} = \alpha \, |x_t| + \epsilon_{t+1} \quad \text{where} \quad x_0 = 0 \quad \text{and} \quad t = 0,\ldots,T \end{aligned}$$ ](images/522729_1_En_3_Chapter/522729_1_En_3_Chapter_TeX_Equb.png)Use *T* = 200, *α* = 0.9 and {*𝜖* [*t*]} as before.

Search online for a function that can be used to compute the absolute value |*x* [*t*]|.

### 3.6.4 Exercise 4

One important aspect of essentially all programming languages is branching and conditions.

In Python, conditions are usually implemented with an if–else syntax.

Here is an example that prints − 1 for each negative number in an array and 1 for each nonnegative number![](images/522729_1_En_3_Chapter/522729_1_En_3_Figx_HTML.png) ![](images/522729_1_En_3_Chapter/522729_1_En_3_Figy_HTML.png)

Now, write a new solution to Exercise 3 that does not use an existing function to compute the absolute value.

Replace this existing function with an if–else condition.

### 3.6.5 Exercise 5

Here is a harder exercise that takes some thought and planning.

The task is to compute an approximation to *π* using [Monte Carlo](https://en.wikipedia.org/wiki/Monte_Carlo_method).

Use no imports besides![](images/522729_1_En_3_Chapter/522729_1_En_3_Figz_HTML.png)Your hints are as follows:

*   If *U* is a bivariate uniform random variable on the unit square (0, 1)², then the probability that *U* lies in a subset *B* of (0, 1)² is equal to the area of *B*.

*   If *U* [1], …, *U* [*n*] are IID copies of *U*, then, as *n* gets large, the fraction that falls in *B* converges to the probability of landing in *B*.

*   For a circle, *area* = *π* ∗ *radius* ².

## 3.7 Solutions

### 3.7.1 Exercise 1

Here is one solution.![](images/522729_1_En_3_Chapter/522729_1_En_3_Figaa_HTML.png)

### 3.7.2 Exercise 2

![](images/522729_1_En_3_Chapter/522729_1_En_3_Figab_HTML.png)

### 3.7.3 Exercise 3

Here’s one solution:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figac_HTML.png)

### 3.7.4 Exercise 4

Here is one way:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figad_HTML.png)Here is a shorter way to write the same thing:![](images/522729_1_En_3_Chapter/522729_1_En_3_Figae_HTML.png)

### 3.7.5 Exercise 5

Consider the circle of diameter 1 embedded in the unit square.

Let *A* be its area, and let *r* = 1∕2 be its radius.

If we know *π*, then we can compute *A* via *A* = *πr* ².

But here the point is to compute *π*, which we can do by *π* = *A*∕*r* ².

Summary: If we can estimate the area of a circle with diameter 1, then dividing by *r* ² = (1∕2)² = 1∕4 gives an estimate of *π*.

We estimate the area by sampling bivariate uniforms and looking at the fraction that falls into the circle.![](images/522729_1_En_3_Chapter/522729_1_En_3_Figaf_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_4](https://doi.org/10.1007/978-981-16-8615-3_4)

# 4. Basic Python

Teik Toe Teoh^([1](#522729_1_En_4_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_4_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Basic Python programming begins with an understanding of the fundamental variables, types, and operators used in the language, as well as how to respond to errors. Basic types introduced will include Numbers, Lists, Strings, Sets, and Dictionaries. Different operations can be applied to the different data types. Learn the rules of Python programming and perform simple tasks with variables, types, and operators through the exercises provided. Learning error handling concepts will help to capture and respond to exceptions efficiently.

> **Learning outcomes:**
> 
> *   Write your first line of code.
>     
>     
> *   Learn and apply the core Python variables, data types, and operators.
>     
>     
> *   Employ variables, data types, and operators in loops and logical conditions to perform simple tasks.
>     
>     
> *   Capture and respond efficiently to exceptions.
>     
>     
> *   Use sets to extract unique data from lists.

After a brief introduction in Chap. [3](#522729_1_En_3_Chapter.xhtml), let us do a recap of what we have learnt in this chapter. We will be deep diving into features in Python in the next chapter.

Python is an interpreted language with a very simple syntax. The first step in learning any new language is producing “Hello, World!”.

You will have opened a new notebook in Jupyter Notebook:![](images/522729_1_En_4_Chapter/522729_1_En_4_Figa_HTML.png)Note two things:

*   The drop-down menu item that says code.

*   The layout of the text entry box below that (which starts with In []:).

This specifies that this block is to be used for code. You can also use it for structured text blocks like this one by selecting markdown from the menu list. This tutorial will not teach markdown, but you can learn more [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

The tutorial that follows is similar to [Learn Python’s](https://www.learnpython.org/), although here you will run the examples on your own computer.

## 4.1 Hello, World!

For now, let us start with “Hello, World!”.

Type the below text into the code block in your notebook and hit Ctrl-Enter to execute the code:

print(“Hello, World!)![](images/522729_1_En_4_Chapter/522729_1_En_4_Figabc_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figb_HTML.png)

You just ran your first program. See how Jupyter performs code highlighting for you, changing the colors of the text depending on the nature of the syntax used. print is a protected term and gets highlighted in green.

This also demonstrates how useful Jupyter Notebook can be. You can treat this just like a document, saving the file and storing the outputs of your program in the notebook. You could even email this to someone else and, if they have Jupyter Notebook, they could run the notebook and see what you have done.

From here on out, we will simply move through the Python coding tutorial and learn syntax and methods for coding.

## 4.2 Indentation

Python uses indentation to indicate parts of the code that needs to be executed together. Both tabs and spaces (usually four per level) are supported, and my preference is for tabs. This is the subject of mass debate, but do not worry about it. Whatever you decide to do is fine, but **do not—under any circumstances—mix tab indentation with space indentation.**

In this exercise, you will assign a value to a variable, check to see if a comparison is true, and then—based on the result—print.

First, spot the little + symbol on the menu bar just after the save symbol. Click that and you will get a new box to type the following code into. When you are done, press Ctrl-Enter or the Run button.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figc_HTML.png)![](images/522729_1_En_4_Chapter/522729_1_En_4_Figd_HTML.png)Any non-protected text term can be a variable. Please take note of the naming convention for Python’s variable. x could just have easily been rewritten as your name. Usually, it is good practice to name our variables as descriptively as possible. This allows us to read algorithms/code like text (i.e., the code describes itself). It helps other people to understand the code you have written as well.

*   To assign a variable with a specific value, use =.

*   To test whether a variable has a specific value, use the Boolean operators:

    *   equal: ==

    *   not equal: !=

    *   greater than: >

    *   less than: <

*   You can also add helpful comments to your code with the # symbol. Any line starting with a # is not executed by the interpreter. Personally, I find it very useful to make detailed notes about my thinking since, often, when you come back to code later you cannot remember why you did, what you did, or what your code is even supposed to do. This is especially important in a team setting when different members are contributing to the same codebase.

## 4.3 Variables and Types

Python is not “statically-typed.” This means you do not have to declare all your variables before you can use them. You can create new variables whenever you want. Python is also “object-oriented,” which means that every variable is an object. That will become more important the more experience you get.

Let us go through the core types of variables:

### 4.3.1 Numbers

Python supports two data types for numbers: integers and floats. Integers are whole numbers (e.g., 7), while floats are fractional (e.g., 7.321). You can also convert integers to floats, and vice versa, but you need to be aware of the risks of doing so.

Follow along with the code:![](images/522729_1_En_4_Chapter/522729_1_En_4_Fige_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figf_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figg_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figh_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figi_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figj_HTML.png)

Note how you lost precision when you converted a float to an int? Always be careful, since that could be the difference between a door that fits its frame and the one that is far too small.

### 4.3.2 Strings

Strings are the Python term for text. You can define these in either single or double quotes. I will be using double quotes (since you often use a single quote inside text phrases).

Try these examples:![](images/522729_1_En_4_Chapter/522729_1_En_4_Figk_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figl_HTML.png)You can also apply simple operators to your variables or assign multiple variables simultaneously.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figm_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Fign_HTML.png)Note, though, that mixing variable data types causes problems.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figo_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figp_HTML.png)

Python will throw an error when you make a mistake like this and the error will give you as much detail as it can about what just happened. This is extremely useful when you are attempting to “debug” your code.

In this case, you are told: TypeError: unsupported operand type(s) for +: ’int’ and ’str’.

And the context should make it clear that you tried to combine two integer variables with a string.

You can also combine strings with placeholders for variables:

*   Add variables to a string with format, e.g., "Variable {}".format(x) will replace the {} in the string with the value in the variable x.

*   Floating point numbers can get out of hand (imagine including a number with 30 decimal places in a string), and you can format this with "Variable {:10.4f}".format(x), where 10 is the amount of space allocated to the float (useful if you need to align a column of numbers; you can also leave this out to include all significant digits) and the .4f is the number of decimals after the point. Vary these as you need.

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figq_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figr_HTML.png)

### 4.3.3 Lists

Lists are an ordered list of any type of variable. You can combine as many variables as you like, and they could even be of multiple data types. Ordinarily, unless you have a specific reason to do so, lists will contain variables of one type.

You can also iterate over a list (use each item in a list in sequence).

A list is placed between square brackets: [].![](images/522729_1_En_4_Chapter/522729_1_En_4_Figs_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figt_HTML.png)If you try to access an item in a list that is not there, you will get an error.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figu_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figv_HTML.png)Let us put this together with a slightly more complex example. But first, some new syntax:

*   Check what type of variable you have with isinstance, e.g., isinstance(x, float) will be True if x is a float.

*   You have already seen for, but you can get the loop count by wrapping your list in the term enumerate, e.g., for count, x in enumerate(mylist) will give you a count for each item in the list.

*   Sorting a list into numerical or alphabetical order can be done with sort.

*   Getting the number of items in a list is as simple as asking len(list).

*   If you want to count the number of times a particular variable occurs in a list, use list.count(x) (where x is the variable you are interested in).

Try this for yourself.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figw_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figx_HTML.png)

### 4.3.4 Dictionaries

Dictionaries are one of the most useful and versatile data types in Python. They are similar to arrays but consist of key:value pairs. Each value stored in a dictionary is accessed by its key, and the value can be any sort of object (string, number, list, etc.).

This allows you to create structured records. Dictionaries are placed within {}.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figy_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figz_HTML.png)

Note that you can nest dictionaries and lists. The above shows you how you can add values to an existing dictionary or create dictionaries with values.

You can iterate over a dictionary just like a list, using the dot term .items(). In Python 3, the dictionary maintains the order in which data were added, but older versions of Python do not.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figaa_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figab_HTML.png)You add new records as shown above, and you remove records with del or pop. They each have a different effect.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figac_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figad_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figae_HTML.png)

One thing to get into the habit of doing is to test variables before assuming they have characteristics you are looking for. You can test a dictionary to see if it has a record and return some default answer if it does not have it.

You do this with the .get("key", default) term. Default can be anything, including another variable, or simply True or False. If you leave default blank (i.e., .get("key")), then the result will automatically be False if there is no record.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figaf_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figag_HTML.png)

## 4.4 Basic Operators

Operators are the various algebraic symbols (such as +, -, *, /, %, etc.). Once ’you have learned the syntax, programming is mostly mathematics.

### 4.4.1 Arithmetic Operators

As you would expect, you can use the various mathematical operators with numbers (both integers and floats).![](images/522729_1_En_4_Chapter/522729_1_En_4_Figah_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figai_HTML.png)

### 4.4.2 List Operators

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figaj_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figak_HTML.png)We can put this together into a small project.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figal_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figam_HTML.png)

### 4.4.3 String Operators

You can do a surprising amount with operators on strings.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figan_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figao_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figap_HTML.png)Something to keep in mind is that strings are lists of characters. This means you can perform a number of list operations on strings. Additionally, there are a few more new operations that you can perform on strings compared to lists.

*   Get the index for the first occurrence of a specific letter with string.index("l"), where l is the letter ’you are looking for.

*   As in lists, count the number of occurrences of a specific letter with string.count("l").

*   Get slices of strings with string[start:end], e.g., string[3:7]. If ’you are unsure of the end of a string, remember you can use negative numbers to count from the end, e.g., string[:-3] to get a slice from the first character to the third from the end.

*   You can also “step” through a string with string[start:stop:step], e.g., string[2:6:2], which will skip a character between the characters 2 and 5 (i.e., 6 is the boundary).

*   You can use a negative “step” to reverse the order of the characters, e.g., string[::-1].

*   You can convert strings to upper- or lower-case with string.upper() and string.lower().

*   Test whether a string starts or ends with a substring with:

    *   string.startswith(substring) which returns True or False

    *   string.endswith(substring) which returns True or False

*   Use in to test whether a string contains a substring, so substring in string will return True or False.

*   You can split a string into a genuine list with .split(s), where s is the specific character to use for splitting, e.g., s = "," or s = " ". You can see how this might be useful to split up text which contains numeric data.

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figaq_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figar_HTML.png)

## 4.5 Logical Conditions

In the section on [Indentation](https://www.docs/part1/basic_python:Indentation), you were introduced to the if statement and the set of boolean operators that allow you to test different variables against each other.

To that list of Boolean operators are added a new set of comparisons: and, or, and in.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figas_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figat_HTML.png)

These can be used to create nuanced comparisons using if. You can use a series of comparisons with if, elif, and else.

Remember that code must be indented correctly or you will get unexpected behavior.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figau_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figav_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figaw_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figax_HTML.png)Two special cases are not and is.

*   not is used to get the opposite of a particular Boolean test, e.g., not(False) returns True.

*   is would seem, superficially, to be similar to ==, but it tests for whether the actual objects are the same, not whether the values which the objects reflect are equal.

A quick demonstration:![](images/522729_1_En_4_Chapter/522729_1_En_4_Figay_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figaz_HTML.png)

## 4.6 Loops

Loops iterate over a given sequence, and—here—it is critical to ensure your indentation is correct or ’you will get unexpected results for what is considered inside or outside the loop.

*   For loops, for, which loop through a list. There is also some new syntax to use in for loops:

    *   In [Lists](https://www.docs/part1/basic_python:Lists) you saw enumerate, which allows you to count the loop number.

    *   Range creates a list of integers to loop, range(start, stop) creates a list of integers between start and stop, or range(num) creates a zero-based list up to num, or range(start, stop, step) steps through a list in increments of step.

*   While loops, while, which execute while a particular condition is True. And some new syntax for while is:

    *   while is a conditional statement (it requires a test to return True), which means we can use else in a while loop (but not for)

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figba_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbb_HTML.png)

Pay close attention to the indentation in that while loop. What would happen if count += 1 were outside the loop?

What happens if you need to exit loops early or miss a step?

*   break exits a while or for loop immediately.

*   continue skips the current loop and returns to the loop conditional.

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbc_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbd_HTML.png)

## 4.7 List Comprehensions

One of the common tasks in coding is to go through a list of items, edit or apply some form of algorithm, and return a new list.

Writing long stretches of code to accomplish this is tedious and time-consuming. List comprehensions are an efficient and concise way of achieving exactly that.

As an example, imagine we have a sentence where we want to count the length of each word but skip all the “the”s:![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbe_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbf_HTML.png)

## 4.8 Exception Handling

For the rest of this section of the tutorial, ’we are going to focus on some more advanced syntax and methodology.

In [Python basics: Strings](02—Python basics.ipynb#Strings), you say how the instruction to concatenate a string with an integer using the + operator resulted in an error:![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbg_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbh_HTML.png)

In Python, this is known as an exception. The particular exception here is a TypeError. Getting exceptions is critical to coding, because it permits you to fix syntax errors, catch glitches where you pass the wrong variables, or your code behaves in unexpected ways.

However, once your code goes into production, errors that stop your program entirely are frustrating for the user. More often than not, there is no way to exclude errors and sometimes the only way to find something out is to try it and see if the function causes an error.

Many of these errors are entirely expected. For example, if you need a user to enter an integer, you want to prevent them typing in text, or—in this era of mass hacking—you want to prevent a user trying to include their own code in a text field.

When this happens what you want is to way to try to execute your code and then catch any expected exceptions safely.

*   Test and catch exceptions with try and except.

*   Catch specific errors, rather than all errors, since you still need to know about anything unexpected; otherwise, you can spend hours trying to find a mistake which is being deliberately ignored by your program.

*   Chain exceptions with, e.g., except (IndexError, TypeError):. Here is a link to all the [common exceptions](https://docs.python.org/3/library/exceptions.html).

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbi_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbj_HTML.png)You can also deliberately trigger an exception with raise. To go further and write your own types of exceptions, consider [this explanation](https://stackoverflow.com/a/26938914).![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbk_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbl_HTML.png)

### 4.8.1 Sets

Sets are lists with no duplicate entries. You could probably write a sorting algorithm, or dictionary, to achieve the same end, but sets are faster and more flexible.![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbm_HTML.png) 

*   Create a unique set of terms with set.

*   To get members of a set common to both of two sets, use set1.intersection(set2).

*   Get the unique members of each of one set and another, use set1.symmetric_difference(set2).

*   To get the unique members from the asking set (i.e., the one calling the dot function), use set1.difference(set2).

*   To get all the members of each of two lists, use set1.union(set2).

![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbn_HTML.png)![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbo_HTML.png) ![](images/522729_1_En_4_Chapter/522729_1_En_4_Figbp_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_5](https://doi.org/10.1007/978-981-16-8615-3_5)

# 5. Intermediate Python

Teik Toe Teoh^([1](#522729_1_En_5_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_5_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Codes covered in Basic Python were generally limited to short snippets. Intermediate Python will cover concepts that will allow codes to be reused such as developing functions, classes, objects, modules, and packages. Functions are callable modules of code that are written to take in parameters to perform a task and return a value. Decorators and closures can be applied to modify function behaviors. Objects encapsulate both variables and functions into a single entity which are defined in classes. A module in Python is a set of classes or functions that encapsulate a single, and related, set of tasks. Packages are a set of modules collected together into a single focused unit.

> **Learning outcomes:**
> 
> *   Develop and use reusable code by encapsulating tasks in functions.
>     
>     
> *   Package functions into flexible and extensible classes.
>     
>     
> *   Apply closures and decorators to functions to modify function behavior.

The code from the previous chapter (Python syntax (basic)) was limited to short snippets. Solving more complex problems means more complex code stretching over hundreds, to thousands, of lines, and—if you want to reuse that code—it is not convenient to copy and paste it multiple times. Worse, any error is magnified, and any changes become tedious to manage.

Imagine that you have a piece of code that you have written, and it has been used in many different files. It would be troublesome to modify every single files when we have to change the function. If the code used is critical for the application, it would be disastrous to miss out changes to the code. It would be far better to write a discrete module to contain that task, get it absolutely perfect, and call it whenever you want the same problem solved or task executed.

In software, this process of packaging up discrete functions into their own modular code is called “abstraction.” A complete software system consists of a number of discrete modules all interacting to produce an integrated experience.

In Python, these modules are called functions and a complete suite of functions grouped around a set of related tasks is called a library or module. Libraries permit you to inherit a wide variety of powerful software solutions developed and maintained by other people.

Python is [open source](https://en.wikipedia.org/wiki/Open-source_software), which means that its source code is released under a license which permits anyone to study, change, and distribute the software to anyone and for any purpose. Many of the most popular Python libraries are also open source. There are thousands of shared libraries for you to use and—maybe, when you feel confident enough—to contribute to with your own code.

## 5.1 Functions

Functions are callable modules of code, some with parameters or arguments (variables you can pass to the function), which performs a task and may return a value. They are a convenient way to package code into discrete blocks, making your overall program more readable, reusable, and saving time.

You can also easily share your functions with others, saving them time as well.

*   You structure a function using def, like so: def function_name(parameters): code return response.

*   return is optional but allows you to return the results of any task performed by the function to the point where the function was called.

*   To test whether an object is a function (i.e., callable), use callable, e.g., callable(function) will return 1.

![](images/522729_1_En_5_Chapter/522729_1_En_5_Figa_HTML.png)![](images/522729_1_En_5_Chapter/522729_1_En_5_Figb_HTML.png)

An argument can be any variable, such as integers, strings, lists, dictionaries, or even other functions. This is where you start realizing the importance of leaving comments and explanations in your code because you need to ensure that anyone using a function knows what variables the function expects and in what order.

Functions can also perform calculations and return these to whatever called them.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figc_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figd_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Fige_HTML.png)

You can see that swapping username and greeting in the say_hello_to_user function would be confusing, but swapping the numbers in sum_two_numbers would not cause a problem.

Not only can you call functions from functions, but you can also create variables that are functions or the result of functions.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figf_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figg_HTML.png)

With careful naming and plenty of commentary, you can see how you can make your code extremely readable and self-explanatory.

A better way of writing comments in functions is called docstrings.

*   Docstrings are written as structured text between three sets of inverted commas, e.g., """ This is a docstring """.

*   You can access a function’s docstring by calling function.__doc__.

![](images/522729_1_En_5_Chapter/522729_1_En_5_Figh_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figi_HTML.png)

## 5.2 Classes and Objects

A complete Python object is an encapsulation of both variables and functions into a single entity. Objects get their variables and functions from classes.

Classes are where most of the action happens in Python and coding consists, largely, of producing and using classes to perform tasks.

A very basic class would look like this:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figj_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figk_HTML.png)Let us unpack the new syntax.

*   You instantiate a class by calling it as class(). If you only called class, without the brackets, you would gain access to the object itself. This is useful as you can pass classes around as you would for variables.

*   All variables and functions of a class are reached via the dotted call, .function() or .variable. You can even add new functions and variables to a class you created. Remember, though, these will not exist in new classes you create since you have not changed the underlying code.

*   Functions within a class require a base argument that, by convention, is called self. There is a complex explanation as to why self is needed, but—briefly—think of it as the instance of the object itself. So, inside the class, self.function is the way the class calls its component functions.

*   You can also access the docstrings as you would before.

![](images/522729_1_En_5_Chapter/522729_1_En_5_Figl_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figm_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Fign_HTML.png)Classes can initialize themselves with a set of available variables. This makes the self referencing more explicit and also permits you to pass arguments to your class to set the initial values.

*   Initialize a class with the special function def __init__(self).

*   Pass arguments to your functions with __init__(self, arguments).

*   We can also differentiate between arguments and keyword arguments:

    *   **arguments**: these are passed in the usual way, as a single term, e.g., my_function(argument).

    *   **keyword arguments**: these are passed the way you would think of a dictionary, e.g., my_function(keyword_argument = value). This is also a way to initialize an argument with a default. If you leave out the argument when it has a default, it will apply without the function failing.

    *   Functions often need to have numerous arguments and keyword arguments passed to them, and this can get messy. You can also think of a list of arguments like a list and a list of keyword arguments like a dictionary. A tidier way to deal with this is to reference your arguments and keyword arguments like this, my_function(*args, **kwargs), where *args will be available to the function as an ordered list and **kwargs as a dictionary.

![](images/522729_1_En_5_Chapter/522729_1_En_5_Figo_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figp_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figq_HTML.png)

Using *args and **kwargs in your function calls while you are developing makes it easier to change your code without having to go back through every line of code that calls your function and bug-fix when you change the order or number of arguments you are calling.

This reduces errors, improves readability, and makes for a more enjoyable and efficient coding experience.

At this stage, you have learned the fundamental syntax, as well as how to create modular code. Now we need to make our code reusable and shareable.

## 5.3 Modules and Packages

A module in Python is a set of classes or functions that encapsulate a single, and related, set of tasks. Packages are a set of modules collected together into a single focused unit. This can also be called a library.

Creating a module is as simple as saving your class code in a file with the .py extension (much as a text file ends with .txt).

### 5.3.1 Writing Modules

A set of modules in a library have a specific set of requirements. Imagine we wish to develop a ping pong game. We can place the game logic in one module and the functionality for drawing the game in another. That leads to a folder with the following file structure:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figr_HTML.png)Within each file will be a set of functions. Assume that, within draw.py, there is a function called draw_game. If you wanted to import the draw_game function into the game.py file, the convention is as follows:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figs_HTML.png)

This will import everything in the draw.py file. After that, you access functions from the file by making calls to, for example, draw.draw_game.

Or, you can access each function directly and only import what you need (since some files can be extremely large and you do not necessarily wish to import everything):![](images/522729_1_En_5_Chapter/522729_1_En_5_Figt_HTML.png)You are not always going to want to run programs from an interpreter (like Jupyter Notebook). When you run a program directly from the command-line, you need a special function called main, which is then executed as follows:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figu_HTML.png)Putting that together, the syntax for calling game.py from the command-line would be:

*   Python functions and classes can be saved for reuse into files with the extension .py.

*   You can import the functions from those files using either import filename (without the .py extension) or specific functions or classes from that file with from filename import class, function1, function2.

*   You may notice that, after you run your program, Python automatically creates a file with the same name, but with .pyc as an extension. This is a compiled version of the file and happens automatically.

*   If you intend to run a file from the command-line, you must insert a main function and call it as follows: if __name__ == ’__main__’: main().

*   If a module has a large number of functions you intend to use throughout your own code, then you can specify a custom name for use. For example, a module we will learn about in the next section is called pandas. The convention is to import it as import pandas as pd. Now you would access the functions in pandas using the dot notation of pd.function.

*   You can also import modules based on logical conditions. If you import these options under the same name, your code is not affected by logical outcomes.

Putting all of this together in a pseudocode example (i.e., this code does not work, so do not try executing it):![](images/522729_1_En_5_Chapter/522729_1_En_5_Figv_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figw_HTML.png)

Using the following pseudocode, the program will break. Note, though, that this shows how “safe” it is to experiment with code snippets in Jupyter Notebook. There is no harm done.

## 5.4 Built-in Modules

There are a vast range of built-in modules. Jupyter Notebook comes with an even larger list of third-party modules you can explore.

*   After you have imported a module, dir(module) lets you see a list of all the functions implemented in that library.

*   You can also read the help from the module docstrings with help(module).

Let us explore a module you will be using and learning about in future sessions of this course, pandas.

We will print the top 1000 characters of pandas docstring.

![](images/522729_1_En_5_Chapter/522729_1_En_5_Figx_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figy_HTML.png)![](images/522729_1_En_5_Chapter/522729_1_En_5_Figz_HTML.png)![](images/522729_1_En_5_Chapter/522729_1_En_5_Figaa_HTML.png)Similar to docstring, as the list of functions and attributes in pandas can be overwhelmingly huge. We would truncate to the top 15 in the library. To help with development, we can always open another shell and open python in interactive mode and try out some of the functions and atrribute in different modules.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figab_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figac_HTML.png)Also, notice that the directory is sorted in alphabetical order. To look for any variables, we can always do a list comprehension and filter. For example, to look for all the attributes starting with “d,” we can:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figad_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figae_HTML.png)Alternatively, we can use filter to help us to get to the attributes we are looking for:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figaf_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figag_HTML.png)

## 5.5 Writing Packages

Packages are libraries containing multiple modules and files. They are stored in directories and have one important requirement: each package is a directory which **must** contain an initialisation file called (unsurprisingly) __init__.py.

The file can be entirely empty, but it is imported and executed with the import function. This permits you to set some rules or initial steps to be performed with the first importation of the package.

You may be concerned that—with the modular nature of Python files and code—you may import a single library multiple times. Python keeps track and will only import (and initialize) the package once.

One useful part of the __init__.py file is that you can limit what is imported with the command from package import *.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figah_HTML.png)

This means that from package import * actually only imports class1 and class2

The next two sections are optional since, at this stage of your development practice, you are far less likely to need to produce code of this nature, but it can be useful to see how Python can be used in a slightly more advanced way.

## 5.6 Closures

Python has the concept of scopes. The variables created within a class or a function are only available within that class or function. The variables are available within the scope of the place they are called. If you want variables to be available within a function, you pass them as arguments (as you have seen previously).

Sometimes you want to have a global argument available to all functions, and sometimes you want a variable to be available to specific functions without being available more generally. Functions that can do this are called closures, and closures start with nested functions.

A nested function is a function defined inside another function. These nested functions gain access to the variables created in the enclosing scope.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figai_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figaj_HTML.png)It is useful to remember that functions are also objects, so we can simply return the nested function as a response.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figak_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figal_HTML.png)

## 5.7 Decorators

Closures may seem a little esoteric. Why would you use them?

Think in terms of the modularity of Python code. Sometimes you want to pre-process arguments before a function acts on them. You may have multiple different functions, but you want to validate your data in the same way each time. Instead of modifying each function, it would be better to enclose your function and only return data once your closure has completed its task.

One example of this is in websites. Some functions should only be executed if the user has the rights to do so. Testing for that in every function is tedious.

Python has syntax for enclosing a function in a closure. This is called the decorator, which has the following form:![](images/522729_1_En_5_Chapter/522729_1_En_5_Figam_HTML.png)

This is equivalent to function = decorator(function), which is similar to the way the closures are structured in the previous section.

As a silly example, we have![](images/522729_1_En_5_Chapter/522729_1_En_5_Figan_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figao_HTML.png)You can modify the output as well as the input.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figap_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figaq_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figar_HTML.png)You can use decorators to check that an argument meets certain conditions before running the function.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figas_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figat_HTML.png)Sometimes, though, you want to pass new arguments to a decorator so that you can do something before executing your function. That rests on doubly nested functions.![](images/522729_1_En_5_Chapter/522729_1_En_5_Figau_HTML.png) ![](images/522729_1_En_5_Chapter/522729_1_En_5_Figav_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_6](https://doi.org/10.1007/978-981-16-8615-3_6)

# 6. Advanced Python

Teik Toe Teoh^([1](#522729_1_En_6_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_6_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Advanced Python will cover concepts in Python to allow a deeper understanding of its behavior. Topics covered are Magic Methods, Comprehension, Functional Parts, Iterables, Decorators, Object Oriented Programming, Properties, and Metaclasses. Magic methods are special methods that can enrich class designs by giving access to Python built-in syntax features. Comprehension, Functional Parts, Iterables, and Decorators are useful features that can help make code writing simpler and cleaner. Learning about Properties and Metaclasses work helps write better structured code using the Object Oriented Programming Paradigm.

> **Learning outcomes:**
> 
> *   Understand python magic methods and what is Pythonic code.
>     
>     
> *   Learn and apply object oriented concepts in python.
>     
>     
> *   Understand how MRO is done in python.
>     
>     
> *   Explore advanced tips and tricks.

Now we will try to cover some advanced features of the language.

## 6.1 Python Magic Methods

Before we look at magic methods, here is a quick overview of the different types of method naming conventions:![](images/522729_1_En_6_Chapter/522729_1_En_6_Figa_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figb_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figc_HTML.png)So we can see here that we cannot access the private method outside the class, this is due to name mangling. The members can be inspected using the built-in dir method.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figd_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Fige_HTML.png)As we see, the name has changed to _A_foo and that is the only reason it is “private”; if we explicitly call it by its mangled name, it is very much accessible.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figf_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figg_HTML.png)It is worth noting that the __magic_method__ format does not do anything special unless we use the predefined names. It is also strongly advised that you only override the built-in magic methods and not redefine your own as I had just done previously.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figh_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figi_HTML.png)You can even add stuff like **slicing capabilities**![](images/522729_1_En_6_Chapter/522729_1_En_6_Figj_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figk_HTML.png)Note

We have covered a very small subset of all the “magic” functions. Please do have a look at the official Python docs for the exhaustive reference.

### 6.1.1 Exercise

In this exercise, we will practice how to use magic method in Python.

Task: The exchange rate between SGD and Euro is 1 to 1.8\. Do some arithmetic operations with SGD and Euro.

*   Add 20 SGD to 40 EURO and give your answer in SGD.

*   Subtract 20 SGD from 40 EURO and give your answer in SGD.

*   Subtract 20 Euro from 100 SGD and give your answer in Euro.

![](images/522729_1_En_6_Chapter/522729_1_En_6_Figl_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figm_HTML.png)

The answer does not look good.

A clearer and more understandable approach is to use OOP.

Task: **Implement the following tasking using class and OO.**

### 6.1.2 Solution

![](images/522729_1_En_6_Chapter/522729_1_En_6_Fign_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figo_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figp_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figq_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figr_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figs_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figt_HTML.png)

## 6.2 Comprehension

Python comprehensions give us interesting ways to populate built-in data structures, *in terms of expressions*, as mathematicians would do. Comprehensions are a paradigm borrowed from functional languages and provide a great deal of syntactic sugar.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figu_HTML.png)We can also define slightly more complex expressions with the use of if statements and nested loops.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figv_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figw_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figx_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figy_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figz_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figaa_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figab_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figac_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figad_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figae_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figaf_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figag_HTML.png)

## 6.3 Functional Parts

There are a lot of concepts borrowed from functional languages to make the code look more elegant. List comprehension was just scratching the surface. We have built-in helpers such as lambda, filter, zip, map, all, any to help us write cleaner code. Other than the built-in components, we have functools (which I will not be covering) which even helps us with partial functions and currying.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figah_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figai_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figaj_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figak_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figal_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figam_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figan_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figao_HTML.png)

Though zip looks trivial, it is a fairly important operation for mathematical algorithms—matrices, curve fitting, interpolation, pattern recognition, that sort of thing. It is also very important in engineering applications like digital signal processing where much of what you do is combine multiple signals or apply linear transforms to them—both are based on the sample index, hence, zip it.

It would be a pain to reimplement it every time taking care of all edge cases, etc.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figap_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figaq_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figar_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figas_HTML.png)

## 6.4 Iterables

Lists, dicts, and tuples are iterables. That is, we can “iterate” through them. Any object that supports the iterator protocol is an iterator. The iterator protocol states that the object should override the __iter__ magic method that returns an object that has a .next() method and raises a StopIteration exception.

There are 4 key ways to create an iterable:![](images/522729_1_En_6_Chapter/522729_1_En_6_Figat_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figau_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figav_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figaw_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figax_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figay_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figaz_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figba_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbb_HTML.png)

## 6.5 Decorators

Before we start with decorators, we need to know a bit about closures. A closure is a function object that remembers values in enclosing scopes regardless of whether those scopes are still present in memory. The most common case is when we define a function within a function and return the inner function. If the inner function definition uses variables/values in the outer function, it maintains the references to those even after it is returned (and no longer in the scope of the outer function).![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbc_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbd_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbe_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbf_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbg_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbh_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbi_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbj_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbk_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbl_HTML.png)

## 6.6 More on Object Oriented Programming

Let us take another look at classes and OO in python. We will start with multiple inheritance (or mixins).

### 6.6.1 Mixins

Let us start with this inheritance model:![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbm_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbn_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbo_HTML.png)What if the mixin is slightly more complex? (Note, no matter how complex stuff gets—which it should not, Python will never let you create a circular dependency!)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbp_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbq_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbr_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbs_HTML.png)Note

MRO is also the reason why super() is called in the manner it is. You need both the class and the object to traverse the next parent in the MRO.

### 6.6.2 Attribute Access Hooks

Next let us have a look at two magic functions which deal with object variable access, __getattr__ and __setattr__. The __getattr__ method returns the value of the named attribute of an object. If not found, it returns the default value provided to the function. __setattr__ is called when an attribute assignment is attempted.

This allows us to hook into attribute setting and assignment conveniently.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbt_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbu_HTML.png)Here are some uses cases. __getattr__ can help us refactor and clean up our code. This is handy in lots of places and avoids having to wrap things in try/except blocks. Consider the following:![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbv_HTML.png)

The code can be replaced by

foo = getattr(settings, ‘FOO’, None)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbw_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbx_HTML.png)

### 6.6.3 Callable Objects

You can make an object callable (a functor) by overriding the magic __call__ method. You can call the object like a function and the __call__ method will be called instead. This is useful when you want to have more complex functionality (like state) plus data but want to keep the syntactic sugar/simplicity of a function.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figby_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figbz_HTML.png)

### 6.6.4 _*new_* vs _*init_*

Until now we never bothered to see how/when the Python objects were created. The __init__ function just deals with handling the initialization of the object, and the actual creation happens within __new__, which can be overridden.

From the Python mailing list, we have![](images/522729_1_En_6_Chapter/522729_1_En_6_Figca_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcb_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcc_HTML.png)This approach is useful for the factory design pattern.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcd_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figce_HTML.png)

## 6.7 Properties

Properties are ways of adding behavior to instance variable access, i.e., trigger a function when a variable is being accessed. This is most commonly used for getters and setters.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcf_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcg_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figch_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figci_HTML.png)So how does this magic happen? how do properties work? It so happens that properties are data descriptors. Descriptors are objects that have a __get__, __set__, __del__ method. When accessed as a member variable, the corresponding function gets called. Property is a class that implements this descriptor interface, there is nothing more to it.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcj_HTML.png)

## 6.8 Metaclasses

Metaclasses are classes that create new classes (or rather a class whose instances are classes themselves). They are useful when you want to dynamically create your own types. For example, when you have to create classes based on a description file (XML)—like in the case of some libraries built over WSDL (PyVmomi) or in the case when you want to dynamically mix two or more types of classes to create a new one (e.g., a VM type, an OS type, and an interface type—used in NuTest framework developed by the automation team).

Another reason is to enforce some checking/have restrictions in the user-defined classes. Like in the case of Abstract Base Class (ABCMeta). The metaclass that creates the user-defined class can run some pre-checks (whether certain functions are defined, etc.) and some preprocessing (adding new methods, etc.) if required.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figck_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcl_HTML.png)

In this case, we see that “m” which is an instance of “Me” works as expected. Here we are using the metaclass to just print out the flow, but we can do much more.

Also if you note, we see that the args to __init__ are the same as args to __new__, which is again as expected.![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcm_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcn_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figco_HTML.png)![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcp_HTML.png)Note

What the __metaclass__ does is it tells the interpreter to parse the class in question, get the name, the attribute dictionary, and the base classes, and create it using a “type” type, in this case, the MyMet class. In its most primitive form that is how classes are created, using the “type” inbuilt class. We use this a lot to dynamically mix classes in NuTest.

![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcq_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcr_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figcs_HTML.png) ![](images/522729_1_En_6_Chapter/522729_1_En_6_Figct_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_7](https://doi.org/10.1007/978-981-16-8615-3_7)

# 7. Python for Data Analysis

Teik Toe Teoh^([1](#522729_1_En_7_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_7_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

This chapter will introduce Ethics in algorithm development and common tools that are used for data analysis. Ethics is an important consideration in developing Artificial Intelligence algorithms. The outputs of computers are derived from the data that are provided as input and the algorithms developed by Artificial Intelligence developers who must be held accountable in their analysis. Tools such as Numpy, Pandas, and Matplotlib are covered to aid in the data analysis process. Numpy is a powerful set of tools to work with complete data lists efficiently. Pandas is a package designed to make working with “relational” or “labeled” data both easy and intuitive. Finally, Matplotlib is a powerful Python plotting library used for data visualization.

> **Learning outcomes:**
> 
> *   Identify concepts in ethical reasoning, which may influence our analysis and results from data.
>     
>     
> *   Learn  and apply a basic set of methods from the core data analysis libraries of Numpy, Pandas, and Matplotlib.

Data has become the most important language of our era, informing everything from intelligence in automated machines to predictive analytics in medical diagnostics. The plunging cost and easy accessibility of the raw requirements for such systems—data, software, distributed computing, and sensors—are driving the adoption and growth of data-driven decision-making.

As it becomes ever-easier to collect data about individuals and systems, a diverse range of professionals—who have never been trained for such requirements—grapple with inadequate analytic and data management skills, as well as the ethical risks arising from the possession and consequences of such data and tools.

Before we go on with the technical training, consider the following on the ethics of the data we use.

## 7.1 Ethics

Computers cannot make decisions. Their output is an absolute function of the data provided as input, and the algorithms applied to analyze that input. The aid of computers in decision-making does not override human responsibility and accountability.

It should be expected that both data and algorithms should stand up to scrutiny so as to justify any and all decisions made as a result of their output. “Computer says no,” is not an unquestionable statement.

Our actions—as data scientists—are intended to persuade people to act or think other than the way they currently do based on nothing more than the strength of our analysis, and informed by data.

The process by which we examine and explain why what we consider to be right or wrong is considered right or wrong in matters of human conduct belongs to the study of ethics.

> Case-study: *Polygal* was a gel made from beet and apple pectin. Administered to a severely wounded patient, it was supposed to reduce bleeding. To test this hypothesis, [Sigmund Rascher](https://en.wikipedia.org/wiki/Sigmund_Rascher) administered a tablet to human subjects who were then shot or—without anesthesia—had their limbs amputated.
> 
> During the Second World War, and under the direction of senior Nazi officers, medical experiments of quite unusual violence were conducted on prisoners of war and civilians regarded by the Nazi regime as sub-human. After the war, twenty medical doctors were tried for war crimes and crimes against humanity at the [Doctor’s Trial](https://en.wikipedia.org/wiki/Doctors%2527_trial) held in Nuremberg from 1946 to 1949.
> 
> In 1947 Kurt Blome—Deputy Reich Health Leader, a high-ranking Nazi scientist—was acquitted of war crimes on the strength of intervention by the USA. Within two months, he was being debriefed by the US military who wished to learn everything he knew about biological warfare.
> 
> Do you feel the USA was “right” or “wrong” to offer Blome immunity from prosecution in exchange for what he knew?
> 
> There were numerous experiments conducted by the Nazis that raise ethical dilemmas, including: immersing prisoners in freezing water to observe the result and test hypothermia revival techniques; high altitude pressure and decompression experiments; sulfanilamide tests for treating gangrene and other bacterial infections.
> 
> Do you feel it would be “right” or “wrong” to use these data in your research and analysis?

Whereas everything else we do can describe human behavior as it *is*, ethics provides a theoretical framework to describe the world as it *should*, or *should not* be. It gives us full range to describe an ideal outcome, and to consider all that we know and do not know, which may impede or confound our desired result.

> Case-study: A Nigerian man travels to a conference in the USA. After one of the sessions, he goes to the bathroom to wash his hands. The electronic automated soap dispenser does not recognize his hands beneath the sensor. A white American sees his confusion and places his hands beneath the device. Soap is dispensed. The Nigerian man tries again. It still does not recognize him.
> 
> How would something like this happen? Is it an ethical concern?

When we consider ethical outcomes, we use the terms *good* or *bad* to describe judgments about people or things, and we use *right* or *wrong* to refer to the outcome of specific actions. Understand, though, that—while right and wrong may sometimes be obvious—we are often stuck in ethical dilemmas.

How we consider whether an action is right or wrong comes down to the tension between what was intended by an action, and what the consequences of that action were. Are only intensions important? Or should we only consider outcomes? And how absolutely do you want to judge this chain: the *right* motivation, leading to the *right* intention, performing the *right* action, resulting in only *good* consequences. How do we evaluate this against what it may be impossible to know at the time, even if that information will become available after a decision is made?

We also need to consider competing interests in good and bad outcomes. A good outcome for the individual making the decision may be a bad decision for numerous others. Conversely, an altruistic person may act only for the benefit of others even to their own detriment.

Ethical problems do not always require a call to facts to justify a particular decision, but they do have a number of characteristics:

*   *Public*: the process by which we arrive at an ethical choice is known to all participants.

*   *Informal*: the process cannot always be codified into law like a legal system.

*   *Rational*: despite the informality, the logic used must be accessible and defensible.

*   *Impartial*: any decision must not favor any group or person.

Rather than imposing a specific set of rules to be obeyed, ethics provides a framework in which we may consider whether what we are setting out to achieve conforms to our values, and whether the process by which we arrive at our decision can be validated and inspected by others.

No matter how sophisticated our automated machines become, unless our intention is to construct a society “of machines, for machines”, people will always be needed to decide on what ethical considerations must be taken into account.

There are limits to what analysis can achieve, and it is up to the individuals producing that analysis to ensure that any assumptions, doubts, and requirements are documented along with their results. Critically, it is also each individual’s personal responsibility to raise any concerns with the source data used in the analysis, including whether personal data are being used legitimately, or whether the source data are at all trustworthy, as well as the algorithms used to process those data and produce a result.

## 7.2 Data Analysis

This will be a very brief introduction to some tools used in data analysis in Python. This will not provide insight into the approaches to performing analysis, which is left to self-study, or to modules elsewhere in this series.

### 7.2.1 Numpy Arrays

Data analysis often involves performing operations on large lists of data. Numpy is a powerful suite of tools permitting you to work quickly and easily with complete data lists. We refer to these lists as arrays, and—if you are familiar with the term from mathematics—you can think of these as matrix methods.

By convention, we import Numpy as np: import numpy as np.

We’re also going to want to be generating a lot of lists of random floats for these exercises, and that’s tedious to write. Let’s get Python to do this for us using the random module.![](images/522729_1_En_7_Chapter/522729_1_En_7_Figby_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figbz_HTML.png)

There is a useful timer function built in to Jupyter Notebook. Start any line of code with %time and you’ll get output on how long the code took to run.

This is important when working with data-intensive operations where you want to squeeze out every drop of efficiency by optimizing your code.

We can now perform operations directly on all the values in these Numpy arrays. Here are two simple methods to use.

*   Element-wise calculations: you can treat Numpy arrays as you would individual floats or integers. Note, they must either have the same shape (i.e. number or elements), or you can perform bitwise operations (operate on each item in the array) with a single float or int.

*   Filtering: You can quickly filter Numpy arrays by performing boolean operations, e.g. np_array[np_array >num], or, for a purely boolean response, np_array >num.

![](images/522729_1_En_7_Chapter/522729_1_En_7_Figc_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figd_HTML.png)

### 7.2.2 Pandas

We briefly experimented with Pandas back in [Built-in modules](03 - Python intermediate.ipynb#Built-in-modules).

The description given for Pandas there was:

***pandas*** *is a Python package providing fast, flexible, and expressive data structures designed to make working with “relational” or “labeled” data both easy and intuitive. It aims to be the fundamental high-level building block for doing practical,* ***real world*** *data analysis in Python. Additionally, it has the broader goal of becoming* ***the most powerful and flexible open source data analysis / manipulation tool available in any language***.

Pandas was developed by [Wes McKinney](http://wesmckinney.com/) and has a marvelous and active development community. Wes prefers Pandas to be written in the lower-case (I’ll alternate).

Underneath Pandas is Numpy, so they are closely related and tightly integrated. Pandas allows you to manipulate data either as a Series (similarly to Numpy, but with added features) or in a tabular form with rows of values and named columns (similar to the way you may think of an Excel spreadsheet).

This tabular form is known as a DataFrame. Pandas works well with Jupyter Notebook and you can output nicely formatted dataframes (just make sure the last line of your code block is the name of the dataframe).

The convention is to import pandas as pd: import pandas as pd.

The following tutorial is taken directly from the “10 minutes to pandas” section of the [Pandas documentation](https://pandas.pydata.org/pandas-docs/stable/10min.html). Note, this isn’t the complete tutorial, and you can continue there.

Object Creation in Pandas

The following code will be on object creation in Pandas.

Create a Series by passing a list of values, and letting pandas create a default integer index.![](images/522729_1_En_7_Chapter/522729_1_En_7_Fige_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figf_HTML.png)

Note that np.nan is Numpy’s default way of presenting a value as “not-a-number.” For instance, divide-by-zero returns np.nan. This means you can perform complex operations relatively safely and sort out the damage afterward.

Create a DataFrame by passing a Numpy array, with a datetime index and labeled columns.![](images/522729_1_En_7_Chapter/522729_1_En_7_Figg_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figh_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figi_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figj_HTML.png)We can also mix text and numeric data with an automatically generated index.![](images/522729_1_En_7_Chapter/522729_1_En_7_Figk_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figl_HTML.png)The numbers down the left-hand side of the table are called the index. This permits you to reference a specific row. However, Pandas permits you to set your own index, as we did where we set a date range index. You could set one of the existing columns as an index (as long as it consists of unique values) or you could set a new custom index.![](images/522729_1_En_7_Chapter/522729_1_En_7_Figm_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Fign_HTML.png)Pandas can work with exceptionally large datasets, including millions of rows. Presenting that takes up space and, if you only want to see what your data looks like (since, most of the time, you can work with it symbolically), then that can be painful. Fortunately, Pandas comes with a number of ways of viewing and reviewing your data.

*   See the top and bottom rows of your dataframe with df.head() or df.tail(num) where num is an integer number of rows.

*   See the index, columns, and underlying Numpy data with df.index, df.columns, and df.values, respectively.

*   Get a quick statistical summary of your data with df.describe().

*   Transpose your data with df.T.

*   Sort by an axis with df.sort_index(axis=1, ascending=False) where axis=1 refers to columns, and axis=0 refers to rows.

*   Sort by values with df.sort_values(by=column).

![](images/522729_1_En_7_Chapter/522729_1_En_7_Figo_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figp_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figq_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figr_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figs_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figt_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figu_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figv_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figw_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figx_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figy_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figz_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figaa_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figab_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figac_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figad_HTML.png)

#### Selections

One of the first steps in data analysis is simply to filter your data and get slices you’re most interested in. Pandas has numerous approaches to quickly get only what you want.

*   Select a single column by addressing the dataframe as you would a dictionary, with df[column] or, if the column name is a single word, with df.column. This returns a series.

*   Select a slice in the way you would a Python list, with df[], e.g. df[:3], or by slicing the indices, df["20130102":"20130104"].

*   Use .loc to select by specific labels, such as:

    *   Get a cross-section based on a label, with e.g. df.loc[index[0]].

    *   Get on multi-axis by a label, with df.loc[:, ["A", "B"]] where the first : indicates the slice of rows, and the second list ["A", "B"] indicates the list of columns.

*   As you would with Numpy, you can get a boolean-based selection, with e.g. df[df.A >num].

There are a *lot* more ways to filter and access data, as well as methods to set data in your dataframes, but this will be enough for now.![](images/522729_1_En_7_Chapter/522729_1_En_7_Figae_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figaf_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figag_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figah_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figai_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figaj_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figak_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figal_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figam_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figan_HTML.png)

### 7.2.3 Matplotlib

In this last section, you get to meet *Matplotlib*, a fairly ubiquitous and powerful Python plotting library. Jupyter Notebook has some “magic” we can use in the line %matplotlib inline, which permits us to draw charts directly in this notebook.

Matplotlib, Numpy, and Pandas form the three most important and ubiquitous tools in data analysis.

Note that this is the merest slither of an introduction to what you can do with these libraries.![](images/522729_1_En_7_Chapter/522729_1_En_7_Figao_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figap_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figaq_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figa_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figar_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figas_HTML.png)

## 7.3 Sample Code

![](images/522729_1_En_7_Chapter/522729_1_En_7_Figat_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figau_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figb_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figav_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figaw_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figax_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figay_HTML.png) ![](images/522729_1_En_7_Chapter/522729_1_En_7_Figaz_HTML.png)![](images/522729_1_En_7_Chapter/522729_1_En_7_Figba_HTML.png)

And that’s it for this quick introduction to Python and its use in data analysis.

# Part IIArtificial Intelligence Basics

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_8](https://doi.org/10.1007/978-981-16-8615-3_8)

# 8. Introduction to Artificial Intelligence

Teik Toe Teoh^([1](#522729_1_En_8_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_8_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Humans can accomplish tasks that scientists are still trying to fathom, and such tasks are hard to write algorithms for. Artificial Intelligence programs are thus written in a way that allows these algorithms to learn from data. This makes data quality crucial to the performance of the algorithm. Data exploration and investigation are a must for Artificial Intelligence developers to identify appropriate charts, present data to visualize its core characteristics, and tell stories observed.

> **Learning outcomes:**
> 
> *   Investigate and manipulate data to learn its metadata, shape, and robustness.
>     
>     
> *   Identify an appropriate chart and present data to illustrate its core characteristics.
>     
>     
> *   Aggregate and present data-driven analysis using NumPy, Pandas, and Matplotlib.

In the 1950s, Artificial Intelligence was viewed as a futuristic, theoretical part of computer science. Now, due to increases in computing capacity and extensive research into algorithms, Artificial Intelligence is now a viable reality. So much so that many of the products we use every day have some variations of Artificial Intelligence built into them.

Artificial Intelligence is a program for a machine in order to execute tasks that a human could do. Writing algorithms for tasks that humans can do can be very challenging. The human mind can do many things that scientists could not understand, much less approximate. For example, how would we write algorithms for these tasks?

1.  1.

    A song comes on the radio, and most listeners of music can quickly identify the genre, maybe the artist, and probably the song.

2.  2.

    An art critic sees a painting he has never seen before, yet he could most likely identify the era, the medium, and probably the artist.

3.  3.

    A baby can recognize her mom’s face at a very early age.

The simple answer is that you cannot write algorithms for these. Algorithms use mathematics. Humans who accomplish these tasks could not explain mathematically how they drew these conclusions. They were able to achieve these results because they learned to do these things over time. Artificial Intelligence was designed to simulate human learning on a computer.

In fact, during the early stages of Artificial Intelligence research, the researchers began with developing algorithms to try to approximate human intuition. This code could be viewed as a huge if/else statement which produces the answer. This turned out to be an incredibly inefficient approach due to the complexity of the human mind. The rules are very rigid and are most likely to become obsolete as circumstances change over time.

Instead of trying to program a machine to act as a brain, why do not we just feed it a bunch of data so that it can figure out the best algorithm on its own? That is where machine learning algorithms would come into play. Machine learning algorithms are the engine of practically every Artificial Intelligence system.

Machine learning is what enables smart systems to get smarter. These algorithms are designed to equip Artificial Intelligence with the power to self-educate and improve its own accuracy over time, learning from the data it is steadily taking in. This means the Artificial Intelligence is always adjusting to interactions between data points, providing living, breathing data analysis as the data quality changes.

And because machine learning is an iterative process, the data quality, particularly early on, is crucial to performance. AI that gets trained on datasets with anomalies or incorrectly tagged information will lead to false positives and less effective machine learning.

Therefore, the quality of the data used must be good in order to create good artificial intelligence programs. Both Artificial Intelligence engineers and data scientists have to be very data-savvy for data processing. Hence, the skills required often overlap.

There are a number of tools used by Artificial Intelligence engineers and data scientists to understand and analyze data. We will get to those, but one of the fundamentals is simply exploring a new dataset.

## 8.1 Data Exploration

Usually, in data courses, you are presented with a nice clean dataset and run some algorithms on it and get some answers. That is not helpful to you. Except for data you collect, you are unlikely to know the shape and contents of a dataset you import from others, no matter how good their research.

Especially for large datasets, it can be difficult to know how many unique terms you may be working with and how they relate to each other.

Open your own Jupyter Notebook and follow along with the code:![](images/522729_1_En_8_Chapter/522729_1_En_8_Figza_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figa_HTML.png)

These are the first ten rows of the Pandas dataframe. You can think of a dataframe as being like a database table allowing you to do bulk operations, or searches and filters, on the overall data.

The top bolded row of the dataframe contains the terms which describe the data in each column. Not all of those terms will be familiar, and—even when familiar—the units may not be obvious. These *headers* are another form of metadata.

The data about the overall dataset is called *descriptive metadata*. Now we need information about the data within each dataset. That is called ***structural metadata***, a grammar describing the structure and definitions of the data in a table.

Sometimes the data you are working with has no further information and you need to experiment with similar data to assess what the terms mean, or what unit is being used, or to gap-fill missing data. Sometimes there is someone to ask. Sometimes you get a structural metadata definition to work with.

This process, of researching a dataset, of exploration and tremendous frustration, is known as *munging* or *data wrangling*.

In this case, the publisher has helpfully provided another table containing the definitions for the structural metadata.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figzb_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figzc_HTML.png)

The column widths are too narrow to read the full text. There are two ways we can widen them. The first is to adjust the output style of the dataframe. The second is to pull out the text from each cell and iterate through a list. The first is easier (one line), but the second is an opportunity to demonstrate how to work with dataframes.

We can explore each of these metadata terms, but rows 2 to 5 would appear the most relevant.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figzd_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figze_HTML.png)The second approach is two lines and requires some new coding skills. We address an individual cell from a specific dataframe column as follows:![](images/522729_1_En_8_Chapter/522729_1_En_8_Figf_HTML.png)We have four terms and it would be tedious to type out each term we are interested in this way, so we will use a loop. Python uses whitespace indentation to structure its code.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figg_HTML.png)

This will loop through the list of variables you have, giving the name variable to each item. Everything indented (using either a tab or four spaces to indent) will be executed in order in the loop. In this case, the loop prints the variable.

We are also going to use two other code terms:

*   ’{}{}’.format(var1, var2)—used to add variables to text; {} braces will be replaced in the order the variables are provided

*   range—a way to create a numerical list (e.g., range(2,6) creates a list of integers like this [2,3,4,5])

![](images/522729_1_En_8_Chapter/522729_1_En_8_Figh_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figi_HTML.png)

Unless you work in epidemiology, “attack rate” may still be unfamiliar. The US Centers for Disease Control and Prevention has a [self-study course](https://www.cdc.gov/ophss/csels/dsepd/ss1978/) which covers the principles of epidemiology and contains this definition: “In the outbreak setting, the term attack rate is often used as a synonym for risk. It is the risk of getting the disease during a specified period, such as the duration of an outbreak.”

An “Attack rate (per 1000)” implies the rate of new infections per 1,000 people in a particular population.

There are two more things to find out: how many governorates are there in Yemen, and over what period do we have data?![](images/522729_1_En_8_Chapter/522729_1_En_8_Figj_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figk_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figl_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figm_HTML.png)

We can now summarize what we have learned: data covering a daily update of cholera infection and fatality rates for 131 days, starting on 22 May till 14 January 2018 for the 26 governorates in Yemen.

Mostly this confirms what was in the description on HDX, but we also have some updates and additional data to consider.

Before we go any further, it is helpful to check that the data presented are in the format we expect. Are those integers and floats defined that way, or are they being interpreted as text (because, for example, someone left commas in the data)?![](images/522729_1_En_8_Chapter/522729_1_En_8_Fign_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figo_HTML.png)

Immediately we notice a problem. Our “Dates” are not of a date-type, and “Cases” are not integers. This will cause us problems as we get deeper into our analysis. Thankfully, conversion is quick and easy.

Pandas will attempt to figure out what type of object each value is and assign it appropriately. If it cannot figure it out, then the default is to convert it to a text string. There are a number of ways in which numbers and dates can be formatted confusingly, and the most common for integers is when commas are included.

Ordinarily—especially if we intend to download each update of these data and use the series regularly—we can specify transformations on load. We did not know about these problems when we started, so we will fix it directly now.

These sorts of transformations—converting dates, integers, and floats—are common requirements and it is useful to get a grasp of them at the beginning. In later modules, we will consider more complex transformations and gap-filling.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figp_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figq_HTML.png)

The code used to transform “Cases” (the bit to the right of = and between the []) is called a [list comprehension](https://www.datacamp.com/community/tutorials/python-list-comprehension). These are very efficient, taking little time to execute.

The time it takes code to run is not a major concern right now, with only 2,803 rows, but it becomes a major factor once we work with larger datasets and is something addressed in later modules.

Our data are a time series and our analysis will focus on attempting to understand what is happening and where. We are continuing to explore the shape of it and assessing how we can best present the human story carried by that data.

We know that the cholera epidemic is getting worse, since more governorates were added in since the time series began. To get a rough sense of how the disease and humanitarian response has progressed, we will limit our table only to the columns we are interested in and create two slices at the start and end of the series.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figr_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figs_HTML.png)  ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figt_HTML.png)

There is a great deal of data to process here, but the most important is that the attack rate has risen exponentially, and cholera has spread to more areas.

However, there are also a few errors in the data. Note that *Al Jawf* appears twice (as “Al Jawf” and as “Al_Jawf”). It is essential to remember that computers are morons. They can only do exactly what you tell them to do. Different spellings, or even different capitalizations, of words are different words.

You may have hoped that the data munging part was complete, but we need to fix this. We should also account for the introduction of “Moklla” and “Say’on,” which are two districts in the governorate of “Hadramaut” so that we do only have a list of governorates (and you may have picked this up if you’d read through the comments in the metadata earlier).

We can now filter our dataframe by the groups of governorates we need to correct. This introduces a few new concepts in Python. The first of these is that of a *function*. This is similar to the libraries we have been using, such as Pandas. A function encapsulates some code into a reusable object so that we do not need to repeat ourselves and can call it whenever we want.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figu_HTML.png)  ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figv_HTML.png)Now we can run our function on our data and reproduce the two tables from before.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figw_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figx_HTML.png)  ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figy_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figz_HTML.png)We can also create a line chart to see how the number of cases has progressed over time. This will be our first use of *Matplotlib*, a fairly ubiquitous and powerful Python plotting library. Jupyter Notebook has some “magic” we can use in the line %matplotlib inline, which permits us to draw charts directly in this notebook.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figaa_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figab_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figb_HTML.png)

These are not glamorous charts or tables. This last is what I call a *spaghetti chart* because of the tangle of lines that make it difficult to track what is happening.

However, they are useful methods for investigating what the data tell us and contextualizing it against the events behind the data.

Perhaps, given where we are, you feel some confidence that you could begin to piece together a story of what is happening in the Yemen cholera epidemic?

## 8.2 Problems with Data

We will be exploring the data and the trouble with accuracy.

Sitting at your computer in comfortable surroundings—whether in a quiet office or the clatter and warmth of your favorite coffee shop—it is tempting to place confidence in a neat table of numbers and descriptions. You may have a sense that data are, in some reassuring way, *truthy*.

They are not.

All data are a reflection of the time when they were collected, the methodology that produced it, and the care with which that methodology was implemented. It is a sample of a moment in time and it is inherently imperfect.

Medical data, produced by interviewing patient volunteers, is reliant on self-reported experiences and people—even when they are trying to be honest and reporting on something uncontroversial—have imperfect memories. Blood or tissue samples depend on the consistency with which those samples were acquired, and the chain that stretches from patient, to clinic, to courier, to laboratory, and to data analyst. Anything can go wrong, from spillage to spoilage to contamination to overheating or freezing.

Even data generated autonomously via sensors or computational sampling is based on what a human thought was important to measure and implemented by people who had to interpret instructions on what to collect and apply it to the tools at hand. Sensors can be in the wrong place, pointing in the wrong direction, miscalibrated, or based on faulty assumptions from the start.

Data carry the bias of the people who constructed the research and the hopes of those who wish to learn from it.

Data are inherently uncertain and any analysis must be absolutely cognizant of this. It is the reason we start with ethics. We must, from the outset, be truthful to ourselves.

In future lessons, we will consider methods of assessing the uncertainty in our data and how much confidence we can have. For this lesson, we will develop a theoretical understanding of the uncertainty and which data we can use to tell a story about events happening in Yemen.

In the space of six months (from May to November 2017), Yemen went from 35,000 cholera cases to almost 1 million. Deaths now exceed 2000 people per month and the attack rate per 1000 has gone from an average of 1 to 30\. This reads like an out-of-control disaster.

At the same time, however, the fatality rate has dropped from 1% to 0.2%.

Grounds for optimism, then? Somehow medical staff are getting on top of the illness even as infection spreads?

Consider how these data are collected. Consider the environment in which it is being collected.

> **Background:** reading on what is happening in Yemen (December 2017):
> 
> *   Yemen: Coalition Blockade Imperils Civilians—Human Rights Watch, 7 December 2017
>     
>     
> *   What is happening in Yemen and how are Saudi Arabia’s airstrikes affecting civilians—Paul Torpey, Pablo Gutiérrez, Glenn Swann and Cath Levett, The Guardian, 16 September 2016
>     
>     
> *   Saudi “should be blacklisted” over Yemen hospital attacks—BBC, 20 April 2017
>     
>     
> *   Process Lessons Learned in Yemen’s National Dialogue—Erica Gaston, USIP, February 2014\. According to UNICEF, as of November 2017, “More than 20 million people, including over 11 million children, are in need of urgent humanitarian assistance. At least 14.8 million are without basic healthcare and an outbreak of cholera has resulted in more than 900,000 suspected cases.”

Cholera incidence data are being collected in an active war zone where genocide and human rights violations committed daily. Hospital staff are stretched thin, and many have been killed. Islamic religious law requires a body to be buried as soon as possible, and this is even more important in a conflict zone to limit further spread of disease.

The likelihood is that medical staff are overwhelmed and that the living and ill must take precedence over the dead. They see as many people as they can, and it is a testament to their dedication and professionalism that these data continue to reach the WHO and UNICEF.

There are human beings behind these data. They have suffered greatly to bring it to you.

In other words, all we can be certain of is that the Cases and Deaths are the minimum likely and that attack and death rates are probably extremely inaccurate. The undercount in deaths may lead to a false sense that the death rate is falling relative to infection, but one should not count on this.

Despite these caveats, humanitarian organizations must use these data to prepare their relief response. Food, medication, and aid workers must be readied for the moment when fighting drops sufficiently to get to Yemen. Journalists hope to stir public opinion in donor nations (and those outside nations active in the conflict), using these data to explain what is happening.

The story we are working on must accept that the infection rate is the only data that carry a reasonable approximation of what is happening and that these data should be developed to reflect events.

A good artificial intelligence engineer is confident across a broad range of expertise and against a rapidly changing environment in which the tools and methods used to pursue our profession are in continual flux. Most of what we do is safely hidden from view.

The one area where what we do rises to the awareness of the lay public is in the presentation of our results. It is also an area with continual development of new visualization tools and techniques.

This is to highlight that the presentation part of this course may date the fastest and you should take from it principles and approaches to presentation and not necessarily the software tools.

Presentation is everything from writing up academic findings for publication in a journal, to writing a financial and market report for a business, to producing journalism on a complex and fast-moving topic, and to persuading donors and humanitarian agencies to take a particular health or environmental threat seriously.

It is, first and foremost, about organizing your thoughts to tell a consistent and compelling story.

## 8.3 A Language and Approach to Data-Driven Story-Telling

There are “lies, damned lies, and statistics,” as Mark Twain used to say. Be very careful that you tell the story that is there, rather than one which reflects your own biases.

According to Edward Tufte, professor of statistics at Yale, [graphical displays should](https://www.edwardtufte.com/tufte/books_be):

*   Show the data

*   Induce the viewer to think about the substance, rather than about the methodology, graphic design, the technology of graphic production, or something else

*   Avoid distorting what the data have to say

*   Present many numbers in a small space

*   Make large datasets coherent

*   Encourage the eye to compare different pieces of data

*   Reveal the data at several levels of detail, from a broad overview to the fine structure

*   Serve a reasonably clear purpose: description, exploration, tabulation, or decoration

*   Be closely integrated with the statistical and verbal descriptions of a dataset

There are a lot of people with a great many opinions about what constitutes good visual practice. Manual Lima, in his Visual Complexity blog, has even come up with an [Information Visualization Manifesto](http://www.visualcomplexity.com/vc/blog/?p=644).

Any story has a beginning, a middle, and a conclusion. The story-telling form can vary, but the best and most memorable stories have compelling narratives easily retold.

Throwing data at a bunch of charts in the hopes that something will stick does not promote engagement anymore than randomly plunking at an instrument produces music.

Story-telling does not just happen.

Sun Tzu said, “There are not more than five musical notes, yet the combinations of these five give rise to more melodies than can ever be heard.”

These are the fundamental chart-types which are used in the course of our careers:

*   Line chart

*   Bar chart

*   Stacked / area variations of bar and line

*   Bubble-charts

*   Text charts

*   Choropleth maps

*   Tree maps

In addition, we can use small multiple versions of any of the above to enhance comparisons. Small multiples are simple charts placed alongside each other in a way that encourages analysis while still telling an engaging story. The axes are the same throughout and extraneous chart guides (like dividers between the charts and the vertical axes) have been removed. The simple line chart becomes both modern and information-dense when presented in this way.

There are numerous special types of charts (such as [Chernoff Faces](https://en.wikipedia.org/wiki/Chernoff_face)), but you are unlikely to have these implemented in your charting software.

Here is a simple methodology for developing a visual story:

*   Write a flow-chart of the narrative encapsulating each of the components in a module.

*   Each module will encapsulate a single data-driven *thought* and the type of chart will be imposed by the data:

    *   Time series can be presented in line charts or by small multiples of other plots

    *   Geospatial data invites choropleths

    *   Complex multivariate data can be presented in tree maps

*   In all matters, be led by the data and by good sense.

*   Arrange those modules in a series of illustrations.

*   Revise and edit according to the rules in the previous points.

Writing a narrative dashboard with multiple charts can be guided by George Orwell’s rules from [Politics and the English Language](http://www.orwell.ru/library/essays/politics/english/e_polit/):

1.  1.

    Never use a pie chart; use a table instead.

2.  2.

    Never use a complicated chart where a simple one will do.

3.  3.

    Never clutter your data with unnecessary grids, ticks, labels, or detail.

4.  4.

    If it is possible to remove a chart without taking away from your story, always remove it.

5.  5.

    Never mislead your reader through confusing or ambiguous axes or visualizations.

6.  6.

    Break any of these rules sooner than draw anything outright barbarous.

## 8.4 Example: Telling Story with Data

Our example would be to telling the story of an epidemic in Yemen.

We have covered a great deal in this first lesson and now we come to the final section. Before we go further, we need two new libraries. *GeoPandas* is almost identical to Pandas but permits us to work with geospatial data (of which, more in a moment). *Seaborn* is similar to Matplotlib (and is a simplified wrapper around Matplotlib) but looks better, is designed for statistical data, and is simpler to use.

Our first step is to improve the line chart drawn at the end of the [initial exploration](https://www.docs/part2/data_as_a_science:Initial-exploration). I mentioned the notion of *small multiples* earlier, and here is our first opportunity to draw it. Notice how much can be achieved in only a few lines of code, most of which (below) is about formatting the charts themselves.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figac_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figad_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figae_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figc_HTML.png)

Notice how, even with the condensed format, it is still straightforward to understand what is happening and the overall display makes for a compelling and engaging visual.

Unfortunately, unless you know Yemen well, this story is incomplete. It is difficult to see where these changes are taking place, or how each governorate is related to the others in physical space. For that we need to plot our data onto a map.

There are a number of limits for publishing data on maps:

*   A choropleth map is really a type of bar chart where the height of the bars is reflected by a color gradient in 2D space.

*   Boundaries that make up regions, districts (or governorates) are of wildly different sizes and can mislead into prioritizing size over color scale.

Despite these limitations, map-based charts are useful for grounding data in a physical place. When used in combination with other charts (such as the line charts above), one can build a complete narrative.

To draw a map, we need a [shapefile](http://wiki.openstreetmap.org/wiki/Shapefiles). These are a collection of several files developed according to a standard created by [Esri](https://www.esri.com/en-us/home) that contain information shapes defined by geographic points, polylines, or polygons, as well as additional files with metadata or attributes.

HDX has exactly what we need as [Yemen—Administrative Boundaries](https://data.humdata.org/dataset/yemen-admin-boundaries). Download the shapefile [zip files](https://data.humdata.org/dataset/6b2656e2-b915-4671-bfed-468d5edcd80a/resource/1574d33c-c002-4294-a7c4-89433728c9b3/download/yemen_admin_20171007_shape.zip) to a folder and unzip all the files.

Now we are going to create a GeoPandas dataframe to open the shapefile and then join this dataframe to our existing data so that we can draw maps.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figaf_HTML.png) ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figag_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Figd_HTML.png)

And here we hit a fundamental limit of a map; it would be nice to show a time series of how events progressed.

Well, remember the small multiple. So, to end this first lesson, here is what a small multiple map looks like.![](images/522729_1_En_8_Chapter/522729_1_En_8_Figah_HTML.png)  ![](images/522729_1_En_8_Chapter/522729_1_En_8_Figai_HTML.png)![](images/522729_1_En_8_Chapter/522729_1_En_8_Fige_HTML.png)

That brings us to the end of this lesson and this case-study. You can play around with the code, pick a different column to visualize (perhaps “Deaths”), and can learn more in the libraries about how to present these charts.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_9](https://doi.org/10.1007/978-981-16-8615-3_9)

# 9. Data Wrangling

Teik Toe Teoh^([1](#522729_1_En_9_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_9_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Often, data collected from the source are messy and incomplete, which cannot be fed directly into Artificial Intelligence Programs. Data Wrangling skills are needed to create efficient ETL pipelines for usable data. There are many functions in Pandas that allow us to deal with a wide variety of circumstances. This chapter will illustrate how to handle Missing Data Values, Duplicates, Mapping Values, Outliers, Permutations, Merging and Combining, Reshaping, and Pivoting.

> **Learning outcomes:**
> 
> *   Learn how to use pandas to perform data cleaning and data wrangling.
>     
>     
> *   Apply data cleaning and data wrangling techniques on real life examples.

Suppose you are working on a machine learning project. You decide to use your favorite classification algorithm only to realize that the training dataset contains a mixture of continuous and categorical variables and you’ll need to transform some of the variables into a suitable format. You realize that the raw data you have can’t be used for your analysis without some manipulation—what you’ll soon know as data wrangling. You’ll need to clean this messy data to get anywhere with it.

It is often the case with data science projects that you’ll have to deal with messy or incomplete data. The raw data we obtain from different data sources is often unusable at the beginning. All the activity that you do on the raw data to make it “clean” enough to input to your analytical algorithm is called data wrangling or data munging. If you want to create an efficient ETL pipeline (extract, transform, and load) or create beautiful data visualizations, you should be prepared to do a lot of data wrangling.

As most statisticians, data analysts, and data scientists will admit, most of the time spent implementing an analysis is devoted to cleaning or wrangling the data itself, rather than to coding or running a particular model that uses the data. According to O’Reilly’s 2016 Data Science Salary Survey, 69% of data scientists will spend a significant amount of time in their day-to-day dealing with basic exploratory data analysis, while 53% spend time cleaning their data. Data wrangling is an essential part of the data science role—and if you gain data wrangling skills and become proficient at it, you’ll quickly be recognized as somebody who can contribute to cutting-edge data science work and who can hold their own as a data professional.

In this chapter, we will be implementing and showing some of the most common data wrangling techniques used in the industry. But first, let us import the required libraries.![](images/522729_1_En_9_Chapter/522729_1_En_9_Figa_HTML.png)

## 9.1 Handling Missing Data

### 9.1.1 Missing Data

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figb_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figc_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figd_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Fige_HTML.png)

### 9.1.2 Removing Missing Data

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figf_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figg_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figh_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figi_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figj_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figk_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figl_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figm_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Fign_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figo_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figp_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figq_HTML.png)

## 9.2 Transformation

### 9.2.1 Duplicates

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figr_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figs_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figt_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figu_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figv_HTML.png)![](images/522729_1_En_9_Chapter/522729_1_En_9_Figw_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figx_HTML.png)![](images/522729_1_En_9_Chapter/522729_1_En_9_Figy_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figz_HTML.png)![](images/522729_1_En_9_Chapter/522729_1_En_9_Figaa_HTML.png)

### 9.2.2 Mapping

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figab_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figac_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figad_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figae_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figaf_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figag_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figah_HTML.png)

## 9.3 Outliers

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figai_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figaj_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figak_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figal_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figam_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figan_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figao_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figap_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figaq_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figar_HTML.png)

## 9.4 Permutation

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figas_HTML.png)![](images/522729_1_En_9_Chapter/522729_1_En_9_Figat_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figau_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figav_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figaw_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figax_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figay_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figaz_HTML.png)

## 9.5 Merging and Combining

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figba_HTML.png)![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbb_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbc_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbd_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbe_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbf_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbg_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbh_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbi_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbj_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbk_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbl_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbm_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbn_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbo_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbp_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbq_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbr_HTML.png)

## 9.6 Reshaping and Pivoting

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbs_HTML.png)![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbt_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbu_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbv_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbw_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbx_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figby_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figbz_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figca_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcb_HTML.png)

## 9.7 Wide to Long

![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcc_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcd_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figce_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcf_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcg_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figch_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figci_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcj_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figck_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcl_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcm_HTML.png) ![](images/522729_1_En_9_Chapter/522729_1_En_9_Figcn_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_10](https://doi.org/10.1007/978-981-16-8615-3_10)

# 10. Regression

Teik Toe Teoh^([1](#522729_1_En_10_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_10_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Regression estimates the relationship between dependent variables and independent variables. Linear regression is an easily understood, popular basic technique, which uses historical data to produce an output variable. Decision Tree regression arrives at an estimate by applying conditional rules on the data, narrowing possible values until a single prediction is made. Random Forests are clusters of individual decision trees that produce a prediction by selecting a vote by majority voting. Neural Networks are a representation of the brain and learns from the data through adjusting weights to minimize the error of prediction. Proper Data Processing techniques can further improve a model’s prediction such as ranking feature importance and outlier removal.

> **Learning outcomes:**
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
> *   Data cleaning to help improve our model’s RMSE

Regression looks for relationships among variables. For example, you can observe several employees of some company and try to understand how their salaries depend on the features, such as experience, level of education, role, city they work in, and so on.

This is a regression problem where data related to each employee represent one observation. The presumption is that the experience, education, role, and city are the independent features, and the salary of the employee depends on them.

Similarly, you can try to establish a mathematical dependence of the prices of houses on their areas, numbers of bedrooms, distances to the city center, and so on.

Generally, in regression analysis, you usually consider some phenomenon of interest and have a number of observations. Each observation has two or more features. Following the assumption that (at least) one of the features depends on the others, you try to establish a relation among them.

The dependent features are called the dependent variables, outputs, or responses.

The independent features are called the independent variables, inputs, or predictors.

Regression problems usually have one continuous and unbounded dependent variable. The inputs, however, can be continuous, discrete, or even categorical data such as gender, nationality, brand, and so on.

It is a common practice to denote the outputs with x and inputs with y. If there are two or more independent variables, they can be represented as the vector *x* = (*x* [1], …, *x* [*r*]), where r is the number of inputs.

When Do You Need Regression?

Typically, you need regression to answer whether and how some phenomenon influences the other or how several variables are related. For example, you can use it to determine if and to what extent the experience or gender impacts salaries.

Regression is also useful when you want to forecast a response using a new set of predictors. For example, you could try to predict electricity consumption of a household for the next hour given the outdoor temperature, time of day, and number of residents in that household.

Regression is used in many different fields: economy, computer science, social sciences, and so on. Its importance rises every day with the availability of large amounts of data and increased awareness of the practical value of data.

It is important to note is that regression does not imply causation. It is easy to find examples of non-related data that, after a regression calculation, do pass all sorts of statistical tests. The following is a popular example that illustrates the concept of data-driven “causality.”![](images/522729_1_En_10_Chapter/522729_1_En_10_Figa_HTML.png)

It is often said that correlation does not imply causation, although, inadvertently, we sometimes make the mistake of supposing that there is a causal link between two variables that follow a certain common pattern

Dataset: “Alumni Giving Regression (Edited).csv”

You can obtain the dataset from this link:

![](images/522729_1_En_10_Chapter/522729_1_En_10_Figza_HTML.png)Also, you may run the following code in order to download the dataset in google colab:![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzb_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzc_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzd_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figze_HTML.png)In general, we will import dataset for structured dataset using pandas. We will also demonstrate the code for loading dataset using NumPy to show the differences between both libraries. Here, we are using a method in pandas call read_csv, which takes the path of a csv file. ’CS’ in CSV represents comma separated. Thus, if you open up the file in excel, you would see values separated by commas.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzf_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzg_HTML.png)In pandas, it is very convenient to handle numerical data. Before doing any model, it is good to take a look at some of the dataset’s statistics to get a “feel” of the data. Here, we can simple call df.describe, which is a method in pandas dataframe![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzh_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figzi_HTML.png)

Furthermore, pandas provides a helpful method to calculate the pairwise correlation between two variables. What is correlation?

The term “correlation” refers to a mutual relationship or association between quantities (numerical number). In almost any business, it is very helping to express one quantity in terms of its relationship with others. We are concerned with this because business plans and departments are not isolated! For example, sales might increase when the marketing department spends more on advertisements, or a customer’s average purchase amount on an online site may depend on his or her characteristics. Often, correlation is the first step to understanding these relationships and subsequently building better business and statistical models.

For example: “D” and “E” have a strong correlation of 0.93, which means that when D moves in the positive direction E is likely to move in that direction too. Here, notice that the correlation of A and A is 1\. Of course, A would be perfectly correlated with A.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figj_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figk_HTML.png)

In general, we would need to test our model. train_test_split is a function in Sklearn model selection for splitting data arrays into two subsets for training data and for testing data. With this function, you do not need to divide the dataset manually. You can use from the function train_test_split using the following code sklearn.model_selection import train_test_split. By default, Sklearn train_test_split will make random partitions for the two subsets. However, you can also specify a random state for the operation.

Here, take note that we will need to pass in the X and Y to the function. X refers to the features while Y refers to the target of the dataset.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figl_HTML.png)

## 10.1 Linear Regression

Linear regression is a basic predictive analytics technique that uses historical data to predict an output variable. It is popular for predictive modeling because it is easily understood and can be explained using plain English.

The basic idea is that if we can fit a linear regression model to observed data, we can then use the model to predict any future values. For example, let us assume that we have found from historical data that the price (P) of a house is linearly dependent upon its size (S)—in fact, we found that a house’s price is exactly 90 times its size. The equation will look like this: P = 90*S

With this model, we can then predict the cost of any house. If we have a house that is 1,500 square feet, we can calculate its price to be: P = 90*1500 = $135,000

There are two kinds of variables in a linear regression model:

*   The input or predictor variable is the variable(s) that help predict the value of the output variable. It is commonly referred to as X.

*   The output variable is the variable that we want to predict. It is commonly referred to as Y.

To estimate Y using linear regression, we assume the equation: Y[e] = α + β X where Y[e] is the estimated or predicted value of Y based on our linear equation. Our goal is to find statistically significant values of the parameters α and β that minimize the difference between Y and Y[e]. If we are able to determine the optimum values of these two parameters, then we will have the line of best fit that we can use to predict the values of Y, given the value of X. So, how do we estimate α and β? We can use a method called ordinary least squares.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figb_HTML.png)

The objective of the least squares method is to find values of α and β that minimize the sum of the squared difference between Y and Y[e]. We will not delve into the mathematics of least squares in our book.

Here, we notice that when E increases by 1, our Y increases by 0.175399\. Also, when C increases by 1, our Y falls by 0.044160.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figm_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Fign_HTML.png)

## 10.2 Decision Tree Regression

A decision tree is arriving at an estimate by asking a series of questions to the data, each question narrowing our possible values until the model gets confident enough to make a single prediction. The order of the question and their content are being determined by the model. In addition, the questions asked are all in a True/False form.

This is a little tough to grasp because it is not how humans naturally think, and perhaps the best way to show this difference is to create a real decision tree from. In the above problem x1, x2 are two features that allow us to make predictions for the target variable y by asking True/False questions.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figc_HTML.png)

The decision of making strategic splits heavily affects a tree’s accuracy. The decision criteria are different for classification and regression trees. Decision trees regression normally use mean squared error (MSE) to decide to split a node into two or more sub-nodes. Suppose we are doing a binary tree; the algorithm will first pick a value and split the data into two subsets. For each subset, it will calculate the MSE separately. The tree chooses the value with results in smallest MSE value.

Let us examine how is Splitting Decided for Decision Trees Regressor in more detail. The first step to create a tree is to create the first binary decision. How are you going to do it?

1.  1.

    We need to pick a variable and the value to split on such that the two groups are as different from each other as possible.

2.  2.

    For each variable, for each possible value of the possible value of that variable see whether it is better.

3.  3.

    Take weighted average of two new nodes (mse*num_samples).

To sum up, we now have:

*   A single number that represents how good a split is, which is the weighted average of the mean squared errors of the two groups that create.

*   A way to find the best split, which is to try every variable and to try every possible value of that variable and see which variable and which value gives us a split with the best score.

Training of a decision tree regressor will stop when some stopping condition is met:

1.  1.

    When you hit a limit that was requested (for example: max_depth).

2.  2.

    When your leaf nodes only have one thing in them (no further split is possible, MSE for the train will be zero but will overfit for any other set—not a useful model).

![](images/522729_1_En_10_Chapter/522729_1_En_10_Figo_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figp_HTML.png)

## 10.3 Random Forests

What is a Random Forest? And how does it differ from a Decision Tree?

The fundamental concept behind random forest is a simple but powerful one—the wisdom of crowds. In data science speak, the reason that the random forest model works so well is: A large number of relatively uncorrelated models (trees) operating as a committee will outperform any of the individual constituent models.

The low correlation between models is the key. Just like how investments with low correlations (like stocks and bonds) come together to form a portfolio that is greater than the sum of its parts, uncorrelated models can produce ensemble predictions that are more accurate than any of the individual predictions. The reason for this wonderful effect is that the trees protect each other from their individual errors (as long as they do not constantly all err in the same direction). While some trees may be wrong, many other trees will be right, so as a group the trees are able to move in the correct direction. So the prerequisites for random forest to perform well are:

1.  1.

    There needs to be some actual signals in our features so that models built using those features do better than random guessing.

2.  2.

    The predictions (and therefore the errors) made by the individual trees need to have low correlations with each other.

So how does random forest ensure that the behavior of each individual tree is not too correlated with the behavior of any of the other trees in the model? It uses the following two methods:

1.  1.

    Bagging (Bootstrap Aggregation)—Decision trees are very sensitive to the data they are trained on—small changes to the training set can result in significantly different tree structures. Random forest takes advantage of this by allowing each individual tree to randomly sample from the dataset with replacement, resulting in different trees. This process is known as bagging.

2.  2.

    Feature Randomness—In a normal decision tree, when it is time to split a node, we consider every possible feature and pick the one that produces the most separation between the observations in the left node vs. those in the right node. In contrast, each tree in a random forest can pick only from a random subset of features. This forces even more variation among the trees in the model and ultimately results in lower correlation across trees and more diversification.

As Random Forest is actually a collection of Decision Trees, this makes the algorithm slower and less effective for real-time predictions. In general, Random Forest can be fast to train, but quite slow to create predictions once they are trained. This is due to the fact that it has to run predictions on each individual tree and then average their predictions to create the final prediction.

Each individual tree in the random forest splits out a class prediction and the class with the most votes becomes our model’s prediction. Decision Trees do suffer from overfitting while Random Forest can prevent overfitting resulting in better prediction most of the time.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figq_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figr_HTML.png)

## 10.4 Neural Network

Neural networks are the representation we make of the brain: neurons interconnected to other neurons, which forms a network. A simple information transits in a lot of them before becoming an actual thing, like “move the hand to pick up this pencil.”

The operation of a complete neural network is straightforward : one enters variables as inputs (for example, an image if the neural network is supposed to tell what is on an image), and after some calculations, an output is returned (probability of whether an image is a cat).![](images/522729_1_En_10_Chapter/522729_1_En_10_Figd_HTML.png)

When an input is given to the neural network, it returns an output. On the first try, it cannot get the right output by its own (except with luck) and that is why, during the learning phase, every input comes with its label, explaining what output the neural network should have guessed. If the choice is the good one, actual parameters are kept and the next input is given. However, if the obtained output does not match the label, weights are changed. Those are the only variables that can be changed during the learning phase. This process may be imagined as multiple buttons that are turned into different possibilities every time an input is not guessed correctly. To determine which weight is better to modify, a particular process, called “backpropagation” is done.

Below is the code to create a simple neural network in python:

The following code is telling python to add a layer of 64 neurons into the neural network. We can stack the models by adding more layers of neuron. Or we can simply increase the number of neurons. This can be thought of as to increase the number of “neurons” in one’s brain and thereby improving one’s learning ability.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figs_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figt_HTML.png)

## 10.5 How to Improve Our Regression Model

### 10.5.1 Boxplot

![](images/522729_1_En_10_Chapter/522729_1_En_10_Fige_HTML.png)

A boxplot is a standardized way of displaying the distribution of data based on a five number summary (“minimum,” first quartile (Q1), median, third quartile (Q3), and “maximum”). It tells you about your outliers and what their values are. It can also tell you if your data is symmetrical, how tightly your data is grouped, and if and how your data is skewed.

Here is an image that shows normal distribution on a boxplot:![](images/522729_1_En_10_Chapter/522729_1_En_10_Figf_HTML.png)

As seen, a boxplot is a great way to visualize your dataset. Now, let us try to remove the outliers using our boxplot plot. This can be easily achieved with pandas dataframe. But do note that the dataset should be numerical to do this.

Code for boxplot:![](images/522729_1_En_10_Chapter/522729_1_En_10_Figu_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figv_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figg_HTML.png)

As shown in the plot, there are values in column 0 that are outliers, which are values that are extremely large or small. This can skew our dataset. A consequence of having outliers in our dataset is that our model cannot learn the right parameters. Thus, it results in a poorer prediction.

### 10.5.2 Remove Outlier

The code removes outlier that is more than 99th percentile. Next, let us apply this on values lower than 1st percentile.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figw_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figx_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figh_HTML.png)Here, we have removed the outliers from the data successfully.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figy_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figz_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figi_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figaa_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figab_HTML.png)

### 10.5.3 Remove NA

To drop all the rows with the NaN values, you may use :![](images/522729_1_En_10_Chapter/522729_1_En_10_Figac_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figad_HTML.png)

## 10.6 Feature Importance

Apart from data cleaning, we can apply use variables that we deem to be important to us. One way of doing so is via feature importance of random forest trees. In many use cases it is equally important to not only have an accurate but also an interpretable model. Oftentimes, apart from wanting to know what our model’s house price prediction is, we also wonder why it is this high/low and which features are most important in determining the forecast. Another example might be predicting customer churn—it is very nice to have a model that is successfully predicting which customers are prone to churn, but identifying which variables are important can help us in early detection and maybe even improving the product/service.

Knowing feature importance indicated by machine learning models can benefit you in multiple ways, for example:

1.  1.

    By getting a better understanding of the model’s logic you can not only verify it being correct but also work on improving the model by focusing only on the important variables.

2.  2.

    The above can be used for variable selection—you can remove x variables that are not that significant and have similar or better performance in much shorter training time.

3.  3.

    In some business cases it makes sense to sacrifice some accuracy for the sake of interpretability. For example, when a bank rejects a loan application, it must also have a reasoning behind the decision, which can also be presented to the customer.

We can obtain the feature importance using this code:![](images/522729_1_En_10_Chapter/522729_1_En_10_Figae_HTML.png)Then, we can sort the feature importance for ranking and indexing.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figaf_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figag_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figah_HTML.png)Let us use the top 3 features and retrain another model. Here, we took a shorter time to train the model, yet the RMSE does not suffer due to fewer features.![](images/522729_1_En_10_Chapter/522729_1_En_10_Figai_HTML.png)![](images/522729_1_En_10_Chapter/522729_1_En_10_Figaj_HTML.png)

## 10.7 Sample Code

![](images/522729_1_En_10_Chapter/522729_1_En_10_Figak_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figal_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figam_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figan_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figao_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figap_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figaq_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figar_HTML.png) ![](images/522729_1_En_10_Chapter/522729_1_En_10_Figas_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_11](https://doi.org/10.1007/978-981-16-8615-3_11)

# 11. Classification

Teik Toe Teoh^([1](#522729_1_En_11_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_11_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Generally classification is about predicting a label whereas regression is usually used to predict a quantity. Classification models approximate a mapping function from inputs to produce a class or category. Logistic regression is used instead of linear regression for binary classification problems. It produces a value ranging from 0 to 1, which can be interpreted as a probability that an event occurred. Decision Trees, Random Forests, and Neural Networks can also be used for classification tasks, similar to that in regression. Support vector machines calculate a hyperplane that maximizes the distance between classes. Naive Bayes uses Bayes’ Theorem to predict classes under the assumption of independence. Similarly, Data processing techniques can further improve classification performance as well.

> **Learning outcomes:**
> 
> *   Learn the difference between classification and regression. Be able to differentiate between classification and regression problems.
>     
>     
> *   Learn and apply basic models for classification tasks using sklearn and keras.
>     
>     
> *   Learn data processing techniques to achieve better classification results.

We have learnt about regression previously. Now, let us take a look at classification. Fundamentally, classification is about predicting a label and regression is about predicting a quantity.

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

For example, if a classification predictive model made 5 predictions and 3 of them were correct and 2 of them were incorrect, then the classification accuracy of the model based on just these predictions would be![](images/522729_1_En_11_Chapter/522729_1_En_11_Figza_HTML.png)

An algorithm that is capable of learning a classification predictive model is called a classification algorithm.

Dataset: “Diabetes (Edited).csv”

You can obtain the dataset from this link [https://​www.​dropbox.​com/​s/​ggxo241uog06yhj/​Diabetes (Edited).​csv?​dl=​0](https://www.dropbox.com/s/ggxo241uog06yhj/Diabetes%2520%2528Edited%2529.csv?dl=0)

Also, you may run the following code in order to download the dataset in google colab:![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzb_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzc_HTML.png)

Firstly, we will work on preprocessing the data. For numerical data, often we would preprocess the data by scaling it. In our example, we apply standard scalar, a popular preprocessing technique.

Standardization is a transformation that centers the data by removing the mean value of each feature and then scale it by dividing (non-constant) features by their standard deviation. After standardizing data the mean will be zero and the standard deviation one.

Standardization can drastically improve the performance of models. For instance, many elements used in the objective function of a learning algorithm assume that all features are centered around zero and have variance in the same order. If a feature has a variance that is orders of magnitude larger than others, it might dominate the objective function and make the estimator unable to learn from other features correctly as expected.

Here the code that does the scaling is as follows:![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzd_HTML.png)

Notice that we are using the scalar fitted on our X_train to transform values in X_test. This is to ensure that our model does not learn from the testing data. Usually, we would split our data before applying scaling. It is a bad practice to do scaling on the full dataset.

Apart from standard scaling we can use other scalar such as MinMaxScalar. feature_range refers to the highest and lowest values after scaling. By default, “feature_range” is − 1 to 1\. However, this range may prove to be too small as changes in our variable would be compressed to maximum of − 1 to 1.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figze_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzf_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzg_HTML.png)In order to reduce code duplication as seen in the chapter on Regression. We can abstract the model and create a function to help us train and predict. Here is the explanation for the code:![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzh_HTML.png)We train the model using scaled_X_train and provide its label y_train![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzi_HTML.png)We predict the model on our testing data and store its result in the variable y_predicted![](images/522729_1_En_11_Chapter/522729_1_En_11_Figzj_HTML.png)

We create a confusion matrix given our y_test and y_pred. And what is a confusion matrix?

A Confusion matrix is an N x N matrix used for evaluating the performance of a classification model, where N is the number of target classes. The matrix compares the actual target values with those predicted by the model. This gives us a holistic view of how well our classification model is performing and what kinds of errors it is making.

*   Expected down the side: Each row of the matrix corresponds to a predicted class.

*   Predicted across the top: Each column of the matrix corresponds to an actual class.

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figk_HTML.png)

Lastly, this code calculates the accuracy for us. Accuracy is the number of correctly predicted data points out of all the data points. More formally, it is defined as the number of true positives and true negatives divided by the number of true positives, true negatives, false positives, and false negatives. These values are the outputs of a confusion matrix.

Here, we are assuming a binary classification problem. For multi-class classification problem, I would highly recommend using sklearn’s accuracy function for its calculation.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figl_HTML.png)

## 11.1 Logistic Regression

Why not use linear regression?

Suppose we have a data of tumor size vs. its malignancy. As it is a classification problem, if we plot, we can see, all the values will lie on 0 and 1\. And if we fit best found regression line, by assuming the threshold at 0.5, we can do line pretty reasonable job.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figa_HTML.png)We can decide the point on the x axis from where all the values lying to its left side are considered as negative class and all the values lying to its right side are positive class.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figb_HTML.png)But what if there is an outlier in the data. Things would get pretty messy. For example, for 0.5 threshold,![](images/522729_1_En_11_Chapter/522729_1_En_11_Figc_HTML.png)

If we fit best found regression line, it still will not be enough to decide any point by which we can differentiate classes. It will put some positive class examples into negative class. The green dotted line (Decision Boundary) is dividing malignant tumors from benign tumors, but the line should have been at a yellow line that is clearly dividing the positive and negative examples. So just a single outlier is disturbing the whole linear regression predictions. And that is where logistic regression comes into a picture.

As discussed earlier, to deal with outliers, Logistic Regression uses Sigmoid function. An explanation of logistic regression can begin with an explanation of the standard logistic function. The logistic function is a Sigmoid function, which takes any real value between zero and one. It is defined as![ $$\displaystyle \begin{aligned} \sigma(t)=\frac{e^t}{e^t+1}=\frac{1}{1+e^{-t}} \end{aligned} $$ ](images/522729_1_En_11_Chapter/522729_1_En_11_Chapter_TeX_Equa.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figd_HTML.png)And if we plot it, the graph will be S curve.![](images/522729_1_En_11_Chapter/522729_1_En_11_Fige_HTML.png)Now, when logistic regression model come across an outlier, it will take care of it.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figf_HTML.png)Another way of looking at logistic regression:![](images/522729_1_En_11_Chapter/522729_1_En_11_Figg_HTML.png)Consider the case where we are looking at a classification problem and our output is probability. Our output is from 0 to 1, which represents the probability that the event has occurred. Using linear regression would result in output from 1 to infinity, which when mapped to a sigmoid function goes very well into 0 to 1 depending on the output of linear regression.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figm_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Fign_HTML.png)Sample result:![](images/522729_1_En_11_Chapter/522729_1_En_11_Figo_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figp_HTML.png)Here is an example of a confusion matrix in python.

*   274 is when the Actual class is True and Predicted class is True.

*   31 is when the Actual class is True and Predicted class is False.

*   62 is when the Actual class is False and Predicted class is True.

*   93 is when the Actual class is False and Predicted class is False.

**Improvement to Our Code**

Recall we have written a helper function to help us to capture the logic of training the model, predicting the output and printing the train and test accuracy as well as confusion matrix? Let us put it to use here!

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figq_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figr_HTML.png)

We have managed to reduce multiple lines of code to a succinct function call. This is a huge improvement in terms of code maintenance and code changes. If we need to change any of our code, we only have to apply it on our train_and_predict_using_model function.

## 11.2 Decision Tree and Random Forest

The code and intuition behind Decision Tree and Random Forest is similar to that in regression. Thus, we will not be delving deeper into both models.

The code is as follows:![](images/522729_1_En_11_Chapter/522729_1_En_11_Figs_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figt_HTML.png)

## 11.3 Neural Network

Lastly, we have neural network. Similar to logistic regression, we have to map our output from -inf to inf to 0 to 1. Here, we will have to add a Dense layer with a sigmoid activation function. For multi-class, we should use a softmax activation function.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figu_HTML.png)Here, we added a last layer mapping to a sigmoid function. Notice that we have 1 neuron in this layer as we would like to have 1 prediction. This might be different for multi-class, and we should always check out the documentation.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figv_HTML.png)Also, we would need to tell the model that we need to use a different loss function. Here, for binary classification problem (Yes/No). binary_crossentropy is the way to go. For multi-class classification problem, we might need to use categorical_crossentropy as the loss function.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figw_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figx_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figy_HTML.png)From above, notice that the training accuracy is at 71%, which might be a case of underfitting. To improve our model, we can always increase the number of neurons/layer or increase the epoch for training.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figz_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figaa_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figab_HTML.png)

Now, our accuracy on training has reached 99%. However, accuracy of test is still lower. This might be because of testing dataset differing from training dataset or overfitting. For overfitting, we will look at some regularization techniques. For now, adding Dropout layer and reducing training epoch would work just fine.

## 11.4 Logistic Regression

*   [https://​scikit-learn.​org/​stable/​modules/​generated/​sklearn.​linear_​model.​LogisticRegressi​on.​html](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figac_HTML.png)

## 11.5 Decision Tree

*   [https://​scikit-learn.​org/​stable/​modules/​generated/​sklearn.​tree.​DecisionTreeClas​sifier.​html](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figad_HTML.png)

## 11.6 Feature Importance

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figae_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figaf_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figag_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figh_HTML.png)

## 11.7 Remove Outlier

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figah_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figai_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figaj_HTML.png)

## 11.8 Use Top 3 Features

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figak_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figal_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figam_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figan_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figao_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figap_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figaq_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figar_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figas_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figat_HTML.png)

## 11.9 SVM

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figau_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figav_HTML.png)

### 11.9.1 Important Hyper Parameters

For Support Vector Machines (SVM) here are some important parameters to take note of:

Kernel

Kernel Function generally transforms the training set of data so that a non-linear decision surface is able to transformed to a linear equation in a higher number of dimension spaces. Some of the possible parameters are as follows:

*   Radial basis function

*   Polynomial

*   Sigmoid

Here is an illustrated use of a radial basis function (rbf) kernel.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figi_HTML.png)Another important parameter would be class_weight. Here, it is mainly used for unbalanced dataset.![](images/522729_1_En_11_Chapter/522729_1_En_11_Figaw_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figax_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figay_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figaz_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figba_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbb_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbc_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbd_HTML.png)

## 11.10 Naive Bayes

It is a classification technique based on Bayes’ Theorem with an assumption of independence among predictors. In simple terms, a Naive Bayes classifier assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature.

For example, a fruit may be considered to be an apple if it is red, round, and about 3 inches in diameter. Even if these features depend on each other or upon the existence of the other features, all of these properties independently contribute to the probability that this fruit is an apple and that is why it is known as “Naive.”

Naive Bayes model is easy to build and particularly useful for very large datasets. Along with simplicity, Naive Bayes is known to outperform even highly sophisticated classification methods.

Bayes’ theorem provides a way of calculating posterior probability P(c|x) from P(c), P(x), and P(x|c)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figj_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbe_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbf_HTML.png)![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbg_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbh_HTML.png)

## 11.11 Sample Code

![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbi_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbj_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbk_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbl_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbm_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbn_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbo_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbp_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbq_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbr_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbs_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbt_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbu_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbv_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbw_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbx_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figby_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figbz_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figca_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figcb_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figcc_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figcd_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figce_HTML.png) ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figcf_HTML.png)  ![](images/522729_1_En_11_Chapter/522729_1_En_11_Figcg_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_12](https://doi.org/10.1007/978-981-16-8615-3_12)

# 12. Clustering

Teik Toe Teoh^([1](#522729_1_En_12_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_12_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Supervised algorithms use labeled data as an input for developing a prediction model. However, the amount of unlabeled data collected often far exceeds that of labeled data. Unsupervised algorithms, such as clustering algorithms, are algorithms that are able to make use of these unlabeled data to extract useful insights. One example is the K-means algorithm which clusters the data into K different clusters. The elbow method will be used to select a suitable number of clusters to select the value of K.

> **Learning outcomes:**
> 
> *   Understand the difference between supervised and unsupervised algorithms.
>     
>     
> *   Learn and apply the K-means algorithm for clustering tasks using sklearn.
>     
>     
> *   Learn the elbow method to select a suitable number of clusters.

## 12.1 What Is Clustering?

Clustering is the task of dividing the population or data points into a number of groups, such that data points in the same groups are more similar to other data points within the group and dissimilar to the data points in other groups. Clustering is a form of unsupervised algorithm. This means that unlike classification or regression, clustering does not require ground truth labeled data. Such algorithms are capable of finding groups that are not explicitly labeled and identify underlying patterns that might appear in the dataset. One of the simplest, yet effective clustering algorithm is the K-means algorithm.![](images/522729_1_En_12_Chapter/522729_1_En_12_Figa_HTML.png)

## 12.2 K-Means

K-means is used for a variety of cases, such as:

*   Customer profiling

*   Market segmentation

*   Computer vision

*   Geo-statistics

*   Astronomy

The K-means algorithm clusters data by trying to separate samples in n groups of equal variance, minimizing a criterion known as the inertia or within-cluster sum-of-squares. The K-means algorithm aims to choose centroid that minimizes the inertia or within-cluster sum-of-squares criterion:![](images/522729_1_En_12_Chapter/522729_1_En_12_Equa_HTML.png)The steps for the K-means algorithm are as follows:

1.  1.

    Ask user how many clusters they would like (e.g., k=5).

2.  2.

    Randomly guess k cluster center locations.

3.  3.

    Each data point identifies which center is closest to according to the sum-of-squares criterion. (Thus, each center “owns” a set of data points.)

4.  4.

    Reposition the k cluster center locations by minimizing the sum-of-squares criterion. This can be achieved by setting the new locations as the average of all the points in a cluster.

5.  5.

    Repeat steps 3 and 4 until no new data points are added or removed from all clusters or the predefined maximum number of iterations has been reached.

## 12.3 The Elbow Method

As you can see in the first step of the K-means algorithm, the user has to specify the number of clusters to be used for the algorithm. We can do this by attempting the K-means for various values of K and visually selecting the K-value using the elbow method. We would like a small sum-of-squares error, and however, the sum-of-squares error tends to decrease toward 0 as we increase the value of k. Sum-of-squares will decrease toward 0 with increasing k, because when k is equal to the number of data points, each data point is its own cluster, and there will be no error between it and the center of its cluster.![](images/522729_1_En_12_Chapter/522729_1_En_12_Figb_HTML.png)![](images/522729_1_En_12_Chapter/522729_1_En_12_Figc_HTML.png)![](images/522729_1_En_12_Chapter/522729_1_En_12_Figd_HTML.png)The following code example shows the K-means algorithm and the elbow visualization using the Iris dataset which can be obtained from: [https://​www.​kaggle.​com/​uciml/​iris](https://www.kaggle.com/uciml/iris):![](images/522729_1_En_12_Chapter/522729_1_En_12_Figaa_HTML.png)![](images/522729_1_En_12_Chapter/522729_1_En_12_Figbb_HTML.png)![](images/522729_1_En_12_Chapter/522729_1_En_12_Fige_HTML.png)![](images/522729_1_En_12_Chapter/522729_1_En_12_Figcc_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_13](https://doi.org/10.1007/978-981-16-8615-3_13)

# 13. Association Rules

Teik Toe Teoh^([1](#522729_1_En_13_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_13_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Association rule analysis is a technique which discovers the association between various items within large datasets in different types of databases and can be used as a form of feature engineering. The Apriori algorithm covered, mines for frequent itemsets and association rules in a database. Support, Lift, Conviction, and Confidence are important values that represent the strength of an association.

> **Learning outcomes:**
> 
> *   Learn the general concept of association rule mining.
>     
>     
> *   Understand concepts of support, lift, and confidence in a rules.
>     
>     
> *   Learn the Apriori algorithm for association rule mining.

## 13.1 What Are Association Rules

Association rules are “if-then” statements that help to show the probability of relationships between data items, within large datasets in various types of databases.

Association rule mining is the process of engineering data into a predictive feature in order to fit the requirements or to improve the performance of a model. The Apriori Algorithm is an algorithm used to perform association rule mining over a structured dataset.

Concepts in Association Rules:

*   Transaction Record. A Transaction record is a record of all the purchases made in one transaction. For example, Receipt from NTUC supermarket, Invoice for mobile phone contract, Invoice of software purchase, etc.

*   Transactional Data Binary Format:

    *   Each row is a transaction record.

    *   Each column represents a unique item.

    *   Each row then records a sequence of 0 or 1 (the item in that column was purchased).

    Note: Some software require the dataset to be in transactional data binary format in order to perform association analysis. Not SAS EM. An example of a Transactional Data Binary Format:![](images/522729_1_En_13_Chapter/522729_1_En_13_Figa_HTML.png)

    In the image above, each row (transaction ID) shows the items purchased in that single transaction (aka receipt).If there are many possible items, dataset is likely to be sparse, i.e. many zeros or NAs.

*   Itemset. A Itemset is a set of items in a transaction. An itemset of size 3 means there are 3 items in the set. In general, it can be of any size, unless specified otherwise.

*   Association Rule

    *   Forms: X => Y

    *   X associated with Y.

    *   X is the “antecedent” itemset; Y is the “consequent” itemset.

    *   There might be more than one item in X or Y.

## 13.2 Apriori Algorithm

Apriori Algorithm Steps

1.  1.

    Candidate itemsets are generated using only the large itemsets of the previous pass without considering the transactions in the database.

2.  2.

    The large itemset of the previous pass is joined with itself to generate all itemsets whose size is higher by 1.

3.  3.

    Each generated itemset that has a subset which is not large is deleted. The remaining itemsets are the candidate ones.

![](images/522729_1_En_13_Chapter/522729_1_En_13_Figb_HTML.png)

The Apriori algorithm assumes all subsets of a frequent itemset to be frequent. Similarly, for any infrequent itemset, all its supersets must also be infrequent.

## 13.3 Measures for Association Rules

In order to select the interesting rules out of multiple possible rules from this small business scenario, we will be using the following measures:

*   Support

*   Confidence

*   Lift

*   Conviction

1.  1.

    Support is an indication of how frequently the item appears in the dataset. For example, how popular a product is in a shop. The support for the combination A and B would be,- P(AB) or P(A) for Individual A.

2.  2.

    Confidence is an indication of how often the rule has been found to be true. It indicates how reliable the rule is. For example, how likely is it that someone would buy toothpaste when buying a toothbrush. In other words, confidence is the conditional probability of the consequent given the antecedent,- P(B—A), where P(B—A) = P(AB)/P(A).

3.  3.

    Lift is a metric to measure the ratio of the confidence of products occurring together if they were statistically independent. For example, how likely is another product purchased when purchasing a product, while controlling how popular the other product is.

    A lift score that is close to 1 indicates that the antecedent and the consequent are independent and occurrence of antecedent has no impact on occurrence of consequent. A Lift score that is greater than 1 indicates that the antecedent and consequent are dependent to each other, and the occurrence of antecedent has a positive impact on occurrence of consequent. A lift score that is smaller than 1 indicates that the antecedent and the consequent are substitute each other that means the existence of antecedent has a negative impact to consequent or vice versa.

    Consider an association rule “if A then B.” The lift for the rule is defined as- P(B—A)/P(B), which is also P(AB)/(P(A)*P(B)).As shown in the formula, lift is symmetric in that the lift for “if A then B” is the same as the lift for “if B then A.”

4.  4.

    Conviction score is a ratio between the probability that one product occurs without another while they were dependent and the actual probability of one products’ existence without another. It measures the implied strength of the rule from statistical independence. For example, if the (oranges) → (apples) association has a conviction score of 1.5; the rule would be incorrect 1.5 times more often (50% more often) if the association between the two were totally independent.

    The Conviction score of A -> B would be defined as: −(1−Support(B))/(1−Confidence(A -> B))

By using the earlier shown dataset we can calculate the support, confidence, and lift of a rule.![](images/522729_1_En_13_Chapter/522729_1_En_13_Figc_HTML.png)For example, for the rule {milk, bread} => Butter, we can calculate the following measures:

*   Support ({milk}) = 2/5 = 0.4

*   Support ({milk, bread}) = 2/5 = 0.4

*   Confidence ({milk, bread} => Butter)= 1/2 = 0.5

*   Lift ({milk, bread} => Butter) = (1/2) / (2/5) = 1.25

We have generated a sample dataset consisting of nine transactions in an hour. Each transaction is a combination of 0s and 1s, where 0 represents the absence of an item and 1 represents the presence of it.

We can find multiple rules from this scenario. For example, in a transaction of milk and bread, if milk is bought, then customers also buy bread.![](images/522729_1_En_13_Chapter/522729_1_En_13_Figaa_HTML.png) ![](images/522729_1_En_13_Chapter/522729_1_En_13_Figbb_HTML.png) ![](images/522729_1_En_13_Chapter/522729_1_En_13_Figcc_HTML.png)![](images/522729_1_En_13_Chapter/522729_1_En_13_Figdd_HTML.png)

# Part IIIArtificial Intelligence Implementations

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_14](https://doi.org/10.1007/978-981-16-8615-3_14)

# 14. Text Mining

Teik Toe Teoh^([1](#522729_1_En_14_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_14_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Text mining is the process of extracting meaning from unstructured text documents using both machine learning and natural language processing techniques. It enables the process of converting reviews into specific recommendations that can be used. Text data would be represented in structured formats through converting text into numerical representations. Structured text data can then be ingested by Artificial Intelligence algorithms for various tasks such as sentence topic classification and keyword extraction.

> **Learning outcomes:**
> 
> *   Represent text data in structured and easy-to-consume formats for text mining.
>     
>     
> *   Perform sentence classification tasks on text data.
>     
>     
> *   Identify important keywords for sentence classification.

Text mining combines both machine learning and natural language processing (NLP) to draw meaning from unstructured text documents. Text mining is the driving force behind how a business analyst turns 50,000 hotel guest reviews into specific recommendations, how a workforce analyst improves productivity and reduces employee turnover, and how companies are automating processes using chatbots.

A very popular and current strategy in this field is Vectorized Term Frequency and Inverse Document Frequency (TF-IDF) representation. In fact, Google search engine also uses this technique when a word is searched. It is based on unsupervised learning technique. TF-IDF converts your document text into a bag of words and then assigns a weighted term to each word. In this chapter, we will discuss how to use text mining techniques to get meaningful results for text classification.

## 14.1 Read Data

![](images/522729_1_En_14_Chapter/522729_1_En_14_Figza_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figzb_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figzc_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figd_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Fige_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figf_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figg_HTML.png)

## 14.2 Date Range

Articles are between July 2014 and July 2018.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figh_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figi_HTML.png)![](images/522729_1_En_14_Chapter/522729_1_En_14_Figa_HTML.png)

## 14.3 Category Distribution

In our data, there are a total of 31 categories.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figj_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figk_HTML.png)Most of the articles are related to politics. Education related articles have the lowest volume.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figl_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figm_HTML.png)![](images/522729_1_En_14_Chapter/522729_1_En_14_Figb_HTML.png)

## 14.4 Texts for Classification

In our example, we will only use the headline to predict category. Also, we will only be using 2 categories, sports and crime, for simplicity. Notice that we are using CRIME and COMEDY categories from our dataset.![](images/522729_1_En_14_Chapter/522729_1_En_14_Fign_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figo_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figp_HTML.png)![](images/522729_1_En_14_Chapter/522729_1_En_14_Figc_HTML.png)

## 14.5 Vectorize

Text Vectorization is the process of converting text into numerical representation.

*   Binary Term Frequency

*   Bag of Words (BoW) Term Frequency

*   (L1) Normalized Term Frequency

*   (L2) Normalized TF-IDF

*   Word2Vec

Binary Term Frequency

Binary Term Frequency captures presence (1) or absence (0) of term in document.

Bag of Words (BoW) Term Frequency

Bag of Words (BoW) Term Frequency captures frequency of a term in the document. This is unlike Binary Term Frequency, which only captures whether a term is in the document or is not in the document.

The following code is an example of Bag of Words Term Frequency:![](images/522729_1_En_14_Chapter/522729_1_En_14_Figq_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figr_HTML.png)An important note is the vocabulary is placed in a dictionary and python dictionaries are unsorted. Notice that the header in the following code is different from the first example.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figs_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figt_HTML.png)This is because of dictionary in python. See below:![](images/522729_1_En_14_Chapter/522729_1_En_14_Figu_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figv_HTML.png)

## 14.6 CountVectorizer

Let’s move on to our code example. Now, let’s look at 10 words from our vocabulary. We have also removed words that appear in 95% of documents. In text analytics, such words (stop words) are not meaningful. An intuitive approach to understanding removal of stop words is that in a sentence, many words are present because of grammatical rules and do not add extra content or meaning. Ignoring such words would allow us to distill the key essence of a document and sentence. Sweet, after removing stop words by having maxdf=0.95, our key words are mostly crime and comedy related.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figw_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figx_HTML.png)We can also use machine learning models learnt previously to classify our headlines! See code below:![](images/522729_1_En_14_Chapter/522729_1_En_14_Figy_HTML.png)Wow, we achieve 95.19% in classifying headlines. This is a remarkable feat for our machine!![](images/522729_1_En_14_Chapter/522729_1_En_14_Figz_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figaa_HTML.png)

## 14.7 TF-IDF

We implement a L2 Normalized TF-IDF transformation on the Word counts provided, as shown below in this example.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figab_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figac_HTML.png)

For L1 Normalized Term Frequency, it can be done by passing: *norm* = *′l*1*′*, *use* [*i*] *df* = *False*, and *smooth* [*i*] *df* = *False* into TfidfTransformer.

## 14.8 Feature Extraction with TF-IDF

Apart from text classification, we can use TF-IDF to discover “important” keywords. Here is a few example that shows the importance of each individual word. Such technique is simple and easy to use. But on a cautionary note, using TF-IDF is heavily dependent on the input data and the importance of the text is closely related to the frequency in the document and across the entire data.![](images/522729_1_En_14_Chapter/522729_1_En_14_Figad_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figae_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figaf_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figag_HTML.png)![](images/522729_1_En_14_Chapter/522729_1_En_14_Figah_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figai_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figaj_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figak_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figal_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figam_HTML.png)

## 14.9 Sample Code

![](images/522729_1_En_14_Chapter/522729_1_En_14_Figan_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figao_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figap_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figaq_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figar_HTML.png) ![](images/522729_1_En_14_Chapter/522729_1_En_14_Figas_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_15](https://doi.org/10.1007/978-981-16-8615-3_15)

# 15. Image Processing

Teik Toe Teoh^([1](#522729_1_En_15_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_15_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Image processing is a process of applying various operations on image data to extract useful information or produce an enhanced output. OpenCV, Scikit-image, and Pillow are useful tools that make image processing simpler. Techniques covered include generating histograms, extracting contours, grayscale transformation, histogram equalization, Fourier transformation, high pass filtering, and pattern recognition. A template matching example shown will be used to find and locate numbers and letters on a car plate.

> **Learning outcomes:**
> 
> *   Learn and apply basic image processing techniques.
>     
>     
> *   Write image processing pipeline with OpenCV in Python.
>     
>     
> *   Perform object detection through template matching.

This chapter provides an introduction to basic image processing techniques using the OpenCV computer vision library and some standard data analysis libraries in Python.

## 15.1 Load the Dependencies

This chapter requires the following libraries: **numpy**, **pandas**, **cv2**, **skimage**, **PIL**, **matplotlib**![](images/522729_1_En_15_Chapter/522729_1_En_15_Figza_HTML.png)

## 15.2 Load Image from urls

In this step we will read images from urls, and display them using openCV, please note the difference when reading image in RGB and BGR format. The default input color channels are in BGR format for openCV.

The following code allows us to show images in a Jupyter notebook and here is a brief walk through of what each step does:

*   io.imread

    *   read the picture as numerical array/matrixes

*   cv.cvtColor

    *   convert BGR into RGB

    *   image when loaded by OpenCV is in BGR by default

*   cv.hconcat

    *   display images (BGR version and RGB version) and concatenate them horizontally

*   cv2_imshow (for google colab). On local please use matplotlib

    *   display images on our screen

![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzb_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzc_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figa_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figb_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figc_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figd_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Fige_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figf_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzd_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figze_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzf_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzg_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzh_HTML.png)

## 15.3 Image Analysis

Here we will analyze the image’s contours and histograms. Firstly, let us take a look at some of the image’s data.

Notice that a RGB image is 3 dimension in nature? Let us make sense of its shape and what the numbers represent.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzi_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzj_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figg_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figh_HTML.png)

## 15.4 Image Histogram

Sometimes you want to enhance the contrast in your image or expand the contrast in a particular region while sacrificing the detail in colors that do not vary much, or do not matter. A good tool to find interesting regions is the histogram. To create a histogram of our image data, we use the matplot.pylab hist() function.

Display the histogram of all the pixels in the color image.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzk_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figi_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figj_HTML.png)Display the histogram of R, G, B channel. We could observe that the green channel has many pixels in 255, which represents the white patch in the image.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzl_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figk_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figl_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzm_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figm_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Fign_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzn_HTML.png)

## 15.5 Contour

Contours can be explained simply as a curve joining all the continuous points (along the boundary), having same color or intensity. The contours are a useful tool for shape analysis and object detection and recognition.

Here is one method: Use the matplotlib contour. Refer to https://matplotlib.org/api/_as_gen/matplotlib.pyplot. contour.html for more details.

Notice that the edges of the cat is being highlighted here. matplotlib takes in the NumPy array and is able to return you the contours based on the origin.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzo_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figo_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figp_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figq_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figr_HTML.png)

Another way would be to use opencv for contour finding. In OpenCV, finding contours is like finding white object from black background. So remember, object to be found should be white and background should be black.

See, there are three arguments in cv.findContours() function, first one is source image, second is contour retrieval mode, third is contour approximation method. And it outputs a modified image, contours, and hierarchy. Contours is a Python list of all the contours in the image. Each individual contour is a NumPy array of (x,y) coordinates of boundary points of the object.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzp_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figs_HTML.jpg)

## 15.6 Grayscale Transformation

The following section provides some examples of conducting mathematical transformations of the grayscale image.

This is an inverse operation of the grayscale image; you could see that the bright pixels become dark, and the dark pixels become bright.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzq_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figt_HTML.png)Another transform of the image, after adding a constant, all the pixels become brighter and a hazing-like effect of the image is generated.

*   The lightness level of the gray_image decreases after this step.

![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzr_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figu_HTML.jpg)

## 15.7 Histogram Equalization

This section demonstrates histogram equalization on a dark image. This transform flattens the gray-level histogram so that all intensities are as equally common as possible. The transform function is a cumulative distribution function (cdf) of the pixel values in the image (normalized to map the range of pixel values to the desired range). This example uses image 4 (im4).![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzs_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figv_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figw_HTML.png)

## 15.8 Fourier Transformation

A Fourier transform is used to find the frequency domain of an image. You can consider an image as a signal which is sampled in two directions. So taking a Fourier transform in both X and Y directions gives you the frequency representation of image. For the sinusoidal signal, if the amplitude varies so fast in short time, you can say it is a high frequency signal. If it varies slowly, it is a low frequency signal. Edges and noises are high frequency contents in an image because they change drastically in images.

*   Blur the grayscale image by a Gaussian filter with kernel size of 10

    *   imBlur = cv.blur(gray_image,(5,5))

*   Transform the image to frequency domain

    *   f = np.fft.fft2(imBlur)

*   Bring the zero-frequency component to the center

    *   fshift = np.fft.fftshift(f)

    *   magnitude_spectrum = 30*np.log(np.abs(fshift))

![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzt_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figx_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figy_HTML.png)

## 15.9 High pass Filtering in FFT

This section demonstrates conducting a high pass filter to remove the low frequency component, resulting in a sharpened image which contains the edges. Such technique allows us to find edges in the image.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzu_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figz_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figaa_HTML.png)

## 15.10 Pattern Recognition

In the following section, we are going to go through pattern matching. Notice the below is a car plate number from this url: [https://​www.​hdm-stuttgart.​de/​~maucher/​Python/​ComputerVision/​html/​_​images/​template.​png](https://www.hdm-stuttgart.de/~maucher/Python/ComputerVision/html/_images/template.png). A copy of the image is available in dropbox as well. We would try to find individual alphabets. A common use case that is already widely implemented would be car plate number tracking.![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzv_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzw_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzx_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figab_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figac_HTML.png)The following code crops out a portion of the image: template = full[240:370,190:250]. The numbers correspond to the width and height of the image. We are plotting the segment out. Here is what it looks like:![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzy_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzz_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figad_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figae_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figaf_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzaa_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figag_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figah_HTML.png)

Notice that there is a mark at the top left hand corner of L in the image. This is because the L is being moved across the entire image and when there is a match it will be captured. You can try to change the shape and size of L, by rotating and resizing. The result might be different depending on the correlation between the template and the original image.

## 15.11 Sample Code

![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzab_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzac_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzad_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzae_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzaf_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzag_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzah_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzai_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzaj_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzak_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzal_HTML.png) ![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzam_HTML.png)![](images/522729_1_En_15_Chapter/522729_1_En_15_Figzan_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_16](https://doi.org/10.1007/978-981-16-8615-3_16)

# 16. Convolutional Neural Networks

Teik Toe Teoh^([1](#522729_1_En_16_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_16_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Convolutional Neural Networks are neural networks with convolution layers which perform operations similar to image processing filters. Convolutional Neural Networks are applied in a variety of tasks related to images such as image classification, object detection, and semantic segmentation. Popular Network architectures include ResNet, GoogleNet, and VGG. These networks are often trained on very large datasets, can be downloaded in Keras and Tensorflow, and can be later used for finetuning on other tasks.

> **Learning outcomes:**
> 
> *   Understand how convolution, pooling, and flattening operations are performed.
>     
>     
> *   Perform an image classification task using Convolutional Neural Networks.
>     
>     
> *   Familiarize with notable Convolution Neural Network Architectures.
>     
>     
> *   Understand Transfer Learning and Finetuning.
>     
>     
> *   Perform an image classification task through finetuning a Convolutional Neural Network previously trained on a separate task.
>     
>     
> *   Exposure to various applications of Convolutional Neural Networks.

A fully connected neural network consists of a series of fully connected layers that connect every neuron in one layer to every neuron in the other layer. The main problem with fully connected neural networks is that the number of weights required is very large for certain types of data. For example, an image of 224x224x3 would require 150528 weights in just the first hidden layer and will grow quickly for even bigger images. You can imagine how computationally intensive things would become once the images reach dimensions as large as 8K resolution images (7680×4320), training such a network would require a lot of time and resources.

However, for image data, repeating patterns can occur in different places. Hence we can train many smaller detectors, capable of sliding across an image, to take advantage of the repeating patterns. This would reduce the number of weights required to be trained.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figa_HTML.png)A Convolutional Neural Network is a neural network with some convolutional layers (and some other layers). A convolutional layer has a number of filters that does the convolutional operation.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figb_HTML.png)

## 16.1 The Convolution Operation

The convolution operation is very similar to image processing filters such as the Sobel filter and Gaussian Filter. The Kernel slides across an image and multiplies the weights with each aligned pixel, element-wise across the filter. Afterwards the bias value is added to the output.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figc_HTML.png)There are three hyperparameters deciding the spatial of the output feature map:

*   Stride (S) is the step each time we slide the filter. When the stride is 1 then we move the filters one pixel at a time. When the stride is 2 (or uncommonly 3 or more, though this is rare in practice) then the filters jump 2 pixels at a time as we slide them around. This will produce smaller output volumes spatially.

*   Padding (P): The inputs will be padded with a border of size according to the value specified. Most commonly, zero-padding is used to pad these locations. In neural network frameworks (caffe, TensorFlow, PyTorch, MXNet), the size of this zero-padding is a hyperparameter. The size of zero-padding can also be used to control the spatial size of the output volumes.

*   Depth (D): The depth of the output volume is a hyperparameter too; it corresponds to the number of filters we use for a convolution layer.

Given w as the width of input, and F is the width of the filter, with P and S as padding, the output width will be: (W+ 2P−F)/S+1\. Generally, set P=(F−1)/2 when the stride is S=1 ensures that the input volume and output volume will have the same size spatially.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figd_HTML.png)

For an input of 7 × 7 × 3 and an output depth of 2, we will have 6 kernels as shown below. Three for the first depth output and another 3 for the second depth output. The outputs of each filter are summed up to generate the output feature map.

In the example below, the output from each Kernel of Filter W1 is as follows:

Output of Kernel 1 = 1 Output of Kernel 2 = −2 Output of Kernel 3 = 2 Output of Filter W1 = Output of Kernel 1 + Output of Kernel 2 + Output of Kernel 3 + bias= 1 − 2 + 2 + 0 = 1.

## 16.2 Pooling

Nowadays, a CNN always exploits extensive weight-sharing to reduce the degrees of the freedom of models. A pooling layer helps reduce computation time and gradually build up spatial and configural invariance. For image understanding, pooling layer helps extract more semantic meaning. The max pooling layer simply returns the maximum value over the values that the kernel operation is applied on. The example below illustrates the outputs of a max pooling and average pooling operation, respectively, given a kernel of size 2 and stride 2\.![](images/522729_1_En_16_Chapter/522729_1_En_16_Fige_HTML.png)

## 16.3 Flattening

Adding a Fully Connected layer is a (usually) cheap way of learning non-linear combinations of the high-level features as represented by the output of the convolutional layer. The Fully Connected layer is learning a possibly non-linear function in that space.

By flattening the image into a column vector, we have converted our input image into a suitable form for our Multi-Level Perceptron. The flattened output is fed to a feed-forward neural network and backpropagation applied to every iteration of training. Over a series of epochs, the model is able to distinguish between dominating and certain low-level features in images and classify them using the Softmax Classification technique.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figf_HTML.png)

## 16.4 Exercise

We will build a small CNN using Convolution layers, Max Pooling layers, and Dropout layers in order to predict the type of fruit in a picture.

The dataset we will use is the fruits 360 dataset. You can obtain the dataset from this link: [https://​www.​kaggle.​com/​moltean/​fruits](https://www.kaggle.com/moltean/fruits)![](images/522729_1_En_16_Chapter/522729_1_En_16_Figg_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figh_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figi_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figj_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figk_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figl_HTML.png)![](images/522729_1_En_16_Chapter/522729_1_En_16_Figm_HTML.png)![](images/522729_1_En_16_Chapter/522729_1_En_16_Fign_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figo_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figp_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figq_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figr_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figs_HTML.png)![](images/522729_1_En_16_Chapter/522729_1_En_16_Figt_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figu_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figv_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figw_HTML.png)

## 16.5 CNN Architectures

There are various network architectures being used for image classification tasks. VGG16, Inception Net (GoogLeNet), and Resnet are some of the more  notable ones.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figx_HTML.png)

### 16.5.1 VGG16

The VGG16 architecture garnered a lot of attention in 2014\. It makes the improvement over its predecessor, AlexNet, through replacing large kernel-sized filters (11 and 5 in the first and second convolutional layer, respectively) with multiple 3×3 kernel-sized filters stacked together.

### 16.5.2 Inception Net

Before the Dense layers (which are placed at the end of the network), each time we add a new layer we face two main decisions:

1.  1.

    Deciding whether we want to go with a Pooling or Convolutional operation;

2.  2.

    Deciding the size and number of filters to be passed through the output of the previous layer.

Google researchers developed the Inception module allows us to apply different options all together in one single layer.

The main idea of the Inception module is that of running multiple operations (pooling, convolution) with multiple filter sizes (3x3, 5x5…) in parallel so that we do not have to face any trade-off.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figy_HTML.png)

### 16.5.3 ResNet

Researchers thought that increasing more layers would improve the accuracy of the models. But there are two problems associated with it.

1.  1.

    Vanishing gradient problem—Somewhat solved with regularization like batch normalization, etc. Gradients become increasingly smaller as the network becomes deeper, making it harder to train deep networks.

2.  2.

    The authors observed that adding more layers did not improve the accuracy. Also, it is not over-fitting also as the training error is also increasing.

The basic intuition of the Residual connections is that, at each conv layer the network learns some features about the data F(x) and passes the remaining errors further into the network. So we can say the output error of the conv layer is H(x) = F(x) -x.

This solution also helped to alleviate the vanishing gradient problem as gradients can flow through the residual connections.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figz_HTML.png)

## 16.6 Finetuning

Neural networks are usually initialized with random weights. These weights will converge to some values after training for a series of epochs, to allow us to properly classify our input images. However, instead of a random initialization, we can initialize those weights to values that are already good to classify a  different dataset.

Transfer Learning is the process of training a network that already performs well on one task, to perform a different task. Finetuning is an example of transfer learning, where we use another network trained on a much larger dataset to initialize and simply train it for classification. In finetuning, we can keep the weights of earlier layers as it has been observed that the Early layers contain more generic features, edges, color blobs and are more common to many visual tasks. Thus we can just Finetune the later layers which are more specific to the details  of the class.

Through Transfer Learning, we would not require a dataset as big compared to having to train a network from scratch. We can reduce the required number of images from hundreds of thousands or even millions of images down to just a few thousands. Training Time is also sped up during the retraining process as it is much easier due to the initialization.

In the exercise below, we will finetune a ResNet50, pretrained on ImageNet (more than 14 million images, consisting of 1000 classes) for the same fruit classification task. In order to speed up the training process, we will freeze ResNet and simply train the last linear layer.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figaa_HTML.png)![](images/522729_1_En_16_Chapter/522729_1_En_16_Figab_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figac_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figad_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figae_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figaf_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figag_HTML.png) ![](images/522729_1_En_16_Chapter/522729_1_En_16_Figah_HTML.png)

## 16.7 Other Tasks That Use CNNs

CNNs are used in many other tasks apart from Image classification.

### 16.7.1 Object Detection

Classification tasks only tell us what is in the image and not where the object is. Object detection is the task of localizing objects within an image. CNNs, such as ResNets, are usually used as the feature extractor for object detection networks.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figai_HTML.png)

### 16.7.2 Semantic Segmentation

Using Fully Convolutional Nets, we can generate output maps which tell us which pixel belongs to which classes. This task is called Semantic Segmentation.![](images/522729_1_En_16_Chapter/522729_1_En_16_Figaj_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_17](https://doi.org/10.1007/978-981-16-8615-3_17)

# 17. Chatbot, Speech, and NLP

Teik Toe Teoh^([1](#522729_1_En_17_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_17_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Chatbots are programs that are capable of conversing with people trained for their specific tasks, such as providing parents with information about a school. This chapter will provide the skills required to create a basic chatbot that can converse through speech. Speech to text tools will be used to convert speech data into text data. An encoder-decoder architecture model will be trained using Long-Short Term Memory units for a question and answer task for conversation.

> **Learning outcomes:**
> 
> *   Explore into speech to text capabilities in python.
>     
>     
> *   Represent text data in structured and easy-to-consume formats for chatbots.
>     
>     
> *   Familiarize with the Encoder-Decoder architecture.
>     
>     
> *   Develop a chatbot to answer questions.

In this chapter, we will explore the speech to text capabilities with python, then we will assemble a seq2seq LSTM model using Keras Functional API to create a working Chatbot which would answer questions asked to it. You can try integrating both programs together. However, do note that the code we have provided does not integrate both component.

Chatbots have become applications themselves. You can choose the field or stream and gather data regarding various questions. We can build a chatbot for an e-commerce website or a school website where parents could get information about the school.

Messaging platforms like Allo have implemented chatbot services to engage users. The famous [Google Assistant](https://assistant.google.com/), [Siri](https://www.apple.com/in/siri/), [Cortana](https://www.microsoft.com/en-in/windows/cortana), and [Alexa](https://www.alexa.com/) may have been build using similar models.

So, let us start building our Chatbot.

## 17.1 Speech to Text

![](images/522729_1_En_17_Chapter/522729_1_En_17_Figa_HTML.png)

The following code requires SpeechRecognition, pipwin, and pyaudio. Please install first before carrying out the code. The code adjusts according to the ambient noise which help to capture what we have said. If there is an error, try adjusting the duration parameter in adjust_for_ambient_noise. Now we have managed to capture what is said in r.recognize_google(audio). We will be able to use this can pass it to our chatbot.

## 17.2 Importing the Packages for Chatbot

We will import [TensorFlow](https://www.tensorflow.org) and our beloved [Keras](https://www.tensorflow.org/guide/keras). Also, we import other modules which help in defining model layers.![](images/522729_1_En_17_Chapter/522729_1_En_17_Figb_HTML.png)

## 17.3 Preprocessing the Data for Chatbot

### 17.3.1 Download the Data

The dataset hails from [chatterbot/​english on Kaggle](https://www.kaggle.com/kausr25/chatterbotenglish).com by [kausr25](https://www.kaggle.com/kausr25). It contains pairs of questions and answers based on a number of subjects like food, history, AI, etc.

The raw data could be found from this repo -> [https://​github.​com/​shubham0204/​Dataset_​Archives](https://github.com/shubham0204/Dataset_Archives)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figc_HTML.png)

### 17.3.2 Reading the Data from the Files

We parse each of the .yaml files.

*   Concatenate two or more sentences if the answer has two or more of them.

*   Remove unwanted data types which are produced while parsing the data.

*   Append <START> and <END> to all the answers.

*   Create a Tokenizer and load the whole vocabulary ( questions + answers ) into it.

![](images/522729_1_En_17_Chapter/522729_1_En_17_Figd_HTML.png)

### 17.3.3 Preparing Data for Seq2Seq Model

Our model requires three arrays, namely encoder_input_data, decoder_input_data, and decoder_output_data.

For encoder_input_data :

*   Tokenize the questions. Pad them to their maximum length.

For decoder_input_data :

*   Tokenize the answers. Pad them to their maximum length.

For decoder_output_data :

*   Tokenize the answers. Remove the first element from all the tokenized_answers. This is the <START> element which we added earlier.

![](images/522729_1_En_17_Chapter/522729_1_En_17_Fige_HTML.png)  ![](images/522729_1_En_17_Chapter/522729_1_En_17_Figf_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figg_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figh_HTML.png)

## 17.4 Defining the Encoder-Decoder Model

The model will have Embedding, LSTM, and Dense layers. The basic configuration is as follows.

*   2 Input Layers : One for encoder_input_data and another for decoder_input_data.

*   Embedding layer : For converting token vectors to fix sized dense vectors. **(Note : Do not forget the** **mask_zero=True** **argument here )**

*   LSTM layer : Provide access to Long-Short Term cells.

Working :

1.  1.

    The encoder_input_data comes in the Embedding layer ( encoder_embedding ).

2.  2.

    The output of the Embedding layer goes to the LSTM cell which produces 2 state vectors ( h and c which are encoder_states ).

3.  3.

    These states are set in the LSTM cell of the decoder.

4.  4.

    The decoder_input_data comes in through the Embedding layer.

5.  5.

    The Embeddings goes in LSTM cell ( which had the states ) to produce seqeunces.

Image credits to [Hackernoon](https://hackernoon.com/tutorial-3-what-is-seq2seq-for-text-summarization-and-why-68ebaa644db0).![](images/522729_1_En_17_Chapter/522729_1_En_17_Figi_HTML.png)

## 17.5 Training the Model

We train the model for a number of epochs with RMSprop optimizer and categorical_crossentropy loss function.![](images/522729_1_En_17_Chapter/522729_1_En_17_Figj_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figk_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figl_HTML.png) ![](images/522729_1_En_17_Chapter/522729_1_En_17_Figm_HTML.png) ![](images/522729_1_En_17_Chapter/522729_1_En_17_Fign_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figo_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figp_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figq_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figr_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figs_HTML.png) ![](images/522729_1_En_17_Chapter/522729_1_En_17_Figt_HTML.png) ![](images/522729_1_En_17_Chapter/522729_1_En_17_Figu_HTML.png)

## 17.6 Defining Inference Models

We create inference models which help in predicting answers.

**Encoder inference model**: Takes the question as input and outputs LSTM states ( h and c ).

**Decoder inference model**: Takes in 2 inputs, one is the LSTM states ( Output of encoder model ), second is the answer input sequences ( ones not having the <start> tag ). It will output the answers for the question which we fed to the encoder model and its state values.![](images/522729_1_En_17_Chapter/522729_1_En_17_Figv_HTML.png)

## 17.7 Talking with Our Chatbot

First, we define a method str_to_tokens which converts str questions to Integer tokens with padding.

1.  1.

    First, we take a question as input and predict the state values using enc_model.

2.  2.

    We set the state values in the decoder’s LSTM.

3.  3.

    Then, we generate a sequence which contains the <start> element.

4.  4.

    We input this sequence in the dec_model.

5.  5.

    We replace the <start> element with the element which was predicted by the dec_model and update the state values.

6.  6.

    We carry out the above steps iteratively until we hit the <end> tag or the maximum answer length.

![](images/522729_1_En_17_Chapter/522729_1_En_17_Figw_HTML.png)![](images/522729_1_En_17_Chapter/522729_1_En_17_Figx_HTML.png)

## 17.8 Sample Code

![](images/522729_1_En_17_Chapter/522729_1_En_17_Figy_HTML.png) ![](images/522729_1_En_17_Chapter/522729_1_En_17_Figz_HTML.png) ![](images/522729_1_En_17_Chapter/522729_1_En_17_Figaa_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_18](https://doi.org/10.1007/978-981-16-8615-3_18)

# 18. Deep Convolutional Generative Adversarial Network

Teik Toe Teoh^([1](#522729_1_En_18_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_18_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Deep convolutional generative adversarial networks consist of two models that are trained simultaneously by an adversarial process. A generator network learns to produce images that look real, while a discriminator network learns to tell real images apart from fakes. This process trains the generator network to generate real images that may not be found in the original dataset.

> **Learning outcomes:**
> 
> *   Understand the difference between generative and discriminative models.
>     
>     
> *   Understand the roles of the generator and discriminator in a GAN system.
>     
>     
> *   Train a GAN to generate new images.

## 18.1 What Are GANs?

[Generative Adversarial Networks](https://arxiv.org/abs/1406.2661) (GANs) are one of the most interesting ideas in computer science today. Two models are trained simultaneously by an adversarial process. A *generator* (“the artist”) learns to create images that look real, while a *discriminator* (“the art critic”) learns to tell real images apart from fakes.

During training, the *generator* progressively becomes better at creating images that look real, while the *discriminator* becomes better at telling them apart. The process reaches equilibrium when the *discriminator* can no longer distinguish real images from fakes.

This notebook demonstrates this process on the MNIST dataset. The following animation shows a series of images produced by the *generator* as it was trained for 50 epochs. The images begin as random noise and increasingly resemble handwritten digits over time.

To learn more about GANs, we recommend MIT’s [Intro to Deep Learning](http://introtodeeplearning.com/) course.

## 18.2 Setup

The following code represents the setup stage for dcgan.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figza_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figzb_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figzc_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figzd_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figze_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figzf_HTML.png)

### 18.2.1 Load and Prepare the Dataset

You will use the MNIST dataset to train the generator and the discriminator. The generator will generate handwritten digits resembling the MNIST data.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figzg_HTML.png)![](images/522729_1_En_18_Chapter/522729_1_En_18_Figh_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figi_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figj_HTML.png)

## 18.3 Create the Models

Both the generator and discriminator are defined using the [Keras Sequential API](https://www.tensorflow.org/guide/keras#sequential_model).

### 18.3.1 The Generator

The generator uses tf.keras.layers.Conv2DTranspose (upsampling) layers to produce an image from a seed (random noise). Start with a Dense layer that takes this seed as input, then upsample several times until you reach the desired image size of 28x28x1\. Notice the tf.keras.layers.LeakyReLU activation for each layer, except the output layer, which uses tanh.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figk_HTML.png)Use the (as yet untrained) generator to create an image.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figl_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figm_HTML.png)

### 18.3.2 The Discriminator

The discriminator is a CNN-based image classifier.![](images/522729_1_En_18_Chapter/522729_1_En_18_Fign_HTML.png)![](images/522729_1_En_18_Chapter/522729_1_En_18_Figa_HTML.png)Use the (as yet untrained) discriminator to classify the generated images as real or fake. The model will be trained to output positive values for real images, and negative values for fake images.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figo_HTML.png)![](images/522729_1_En_18_Chapter/522729_1_En_18_Figp_HTML.png)

## 18.4 Define the Loss and Optimizers

Define loss functions and optimizers for both models.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figq_HTML.png)

### 18.4.1 Discriminator Loss

This method quantifies how well the discriminator is able to distinguish real images from fakes. It compares the discriminator’s predictions on real images to an array of 1s, and the discriminator’s predictions on fake (generated) images to an array of 0s.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figr_HTML.png)

### 18.4.2 Generator Loss

The generator’s loss quantifies how well it was able to trick the discriminator. Intuitively, if the generator is performing well, the discriminator will classify the fake images as real (or 1). Here, we will compare the discriminator’s decisions on the generated images to an array of 1s.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figs_HTML.png)The discriminator and the generator optimizers are different since we will train two networks separately.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figt_HTML.png)

## 18.5 Save Checkpoints

This notebook also demonstrates how to save and restore models, which can be helpful in case a long running training task is interrupted.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figu_HTML.png)

## 18.6 Define the Training Loop

![](images/522729_1_En_18_Chapter/522729_1_En_18_Figv_HTML.png)The training loop begins with generator receiving a random seed as input. That seed is used to produce an image. The discriminator is then used to classify real images (drawn from the training set) and fake images (produced by the generator). The loss is calculated for each of these models, and the gradients are used to update the generator and discriminator.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figw_HTML.png)![](images/522729_1_En_18_Chapter/522729_1_En_18_Figx_HTML.png)Generate and save images.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figy_HTML.png)

### 18.6.1 Train the Model

Call the train() method defined above to train the generator and discriminator simultaneously. Note, training GANs can be tricky. It’s important that the generator and discriminator do not overpower each other (e.g. that they train at a similar rate).

At the beginning of the training, the generated images look like random noise. As training progresses, the generated digits will look increasingly real. After about 50 epochs, they resemble MNIST digits. This may take about one minute/epoch with the default settings on Colab.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figz_HTML.png)![](images/522729_1_En_18_Chapter/522729_1_En_18_Figb_HTML.png)Restore the latest checkpoint.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figaa_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figab_HTML.png)

### 18.6.2 Create a GIF

![](images/522729_1_En_18_Chapter/522729_1_En_18_Figac_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figad_HTML.png)![](images/522729_1_En_18_Chapter/522729_1_En_18_Figc_HTML.png)Use imageio to create an animated gif using the images saved during training.![](images/522729_1_En_18_Chapter/522729_1_En_18_Figae_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figaf_HTML.png) ![](images/522729_1_En_18_Chapter/522729_1_En_18_Figag_HTML.png)Final Output

Epoch 0:

![](images/522729_1_En_18_Chapter/522729_1_En_18_Figd_HTML.png)Epoch 10:![](images/522729_1_En_18_Chapter/522729_1_En_18_Fige_HTML.png)Epoch 30:![](images/522729_1_En_18_Chapter/522729_1_En_18_Figf_HTML.png)Epoch 50:![](images/522729_1_En_18_Chapter/522729_1_En_18_Figg_HTML.png)

Notice after around 40 epochs the model learns how to generate digits.

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_19](https://doi.org/10.1007/978-981-16-8615-3_19)

# 19. Neural Style Transfer

Teik Toe Teoh^([1](#522729_1_En_19_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_19_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Neural style transfer takes in a content image and a style image to blend them together so that the output looks like the content image, but is painted in the style of the reference image. This can be done by using the features present in a previously trained network and well defined loss functions. A style loss is defined to represent how close the image is in terms of style to the reference. The content loss is defined to ensure important features of the original image is preserved.

> **Learning outcomes:**
> 
> *   Familiarize with Neural style transfer.
>     
>     
> *   Generate Style and Content representations.
>     
>     
> *   Perform style transfer.
>     
>     
> *   Reduce high frequency artifacts through regularization.

This tutorial uses deep learning to compose one image in the style of another image (ever wish you could paint like Picasso or Van Gogh?). This is known as *neural style transfer*, and the technique is outlined in A Neural Algorithm of Artistic Style (Gatys et al.).

Note: This tutorial demonstrates the original style-transfer algorithm. It optimizes the image content to a particular style. Modern approaches train a model to generate the stylized image directly (similar to cycleGAN). This approach is much faster (up to 1000×).

For a simple application of style transfer check out this [tutorial](https://www.tensorflow.org/hub/tutorials/tf2_arbitrary_image_stylization) to learn more about how to use the pretrained [Arbitrary Image Stylization model](https://tfhub.dev/google/magenta/arbitrary-image-stylization-v1-256/2) from [TensorFlow Hub](https://tfhub.dev) or how to use a style-transfer model with [TensorFlow Lite](https://www.tensorflow.org/lite/models/style_transfer/overview).

Neural style transfer is an optimization technique used to take two images—a *content* image and a *style reference* image (such as an artwork by a famous painter)—and blend them together so the output image looks like the content image, but “painted” in the style of the style reference image.

This is implemented by optimizing the output image to match the content statistics of the content image and the style statistics of the style reference image. These statistics are extracted from the images using a convolutional network.

For example, let us take an image of this dog and Wassily Kandinsky’s Composition 7:

[Yellow Labrador Looking](https://commons.wikimedia.org/wiki/File:YellowLabradorLooking_new.jpg), from Wikimedia Commons by [Elf](https://en.wikipedia.org/wiki/User:Elf). License [CC BY-SA 3.​0](https://creativecommons.org/licenses/by-sa/3.0/deed.en)

Now how would it look like if Kandinsky decided to paint the picture of this Dog exclusively with this style? Something like this?

## 19.1 Setup

### 19.1.1 Import and Configure Modules

![](images/522729_1_En_19_Chapter/522729_1_En_19_Figza_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figzb_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figzc_HTML.png)Download images and choose a style image and a content image:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figzd_HTML.png)

## 19.2 Visualize the Input

Define a function to load an image and limit its maximum dimension to 512 pixels.![](images/522729_1_En_19_Chapter/522729_1_En_19_Figze_HTML.png)Create a simple function to display an image:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figzf_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figzg_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figa_HTML.png)

## 19.3 Fast Style Transfer Using TF-Hub

This tutorial demonstrates the original style-transfer algorithm, which optimizes the image content to a particular style. Before getting into the details, let us see how the [TensorFlow Hub model](https://tfhub.dev/google/magenta/arbitrary-image-stylization-v1-256/2) does this:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figh_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figb_HTML.png)

## 19.4 Define Content and Style Representations

Use the intermediate layers of the model to get the *content* and *style* representations of the image. Starting from the network’s input layer, the first few layer activations represent low-level features like edges and textures. As you step through the network, the final few layers represent higher-level features—object parts like *wheels* or *eyes*. In this case, you are using the VGG19 network architecture, a pretrained image classification network. These intermediate layers are necessary to define the representation of content and style from the images. For an input image, try to match the corresponding style and content target representations at these intermediate layers.

Load a [VGG19](https://keras.io/applications/#vgg19) and test run it on our image to ensure it is used correctly:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figi_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figj_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figk_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figl_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figm_HTML.png)Now load a VGG19 without the classification head, and list the layer names![](images/522729_1_En_19_Chapter/522729_1_En_19_Fign_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figo_HTML.png)Choose intermediate layers from the network to represent the style and content of the image:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figp_HTML.png)

### 19.4.1 Intermediate Layers for Style and Content

So why do these intermediate outputs within our pretrained image classification network allow us to define style and content representations?

At a high level, in order for a network to perform image classification (which this network has been trained to do), it must understand the image. This requires taking the raw image as input pixels and building an internal representation that converts the raw image pixels into a complex understanding of the features present within the image.

This is also a reason why convolutional neural networks are able to generalize well: they are able to capture the invariances and defining features within classes (e.g. cats vs. dogs) that are agnostic to background noise and other nuisances. Thus, somewhere between where the raw image is fed into the model and the output classification label, the model serves as a complex feature extractor. By accessing intermediate layers of the model, you are able to describe the content and style of input images.

## 19.5 Build the Model

The networks in tf.keras.applications are designed so you can easily extract the intermediate layer values using the Keras functional API.

To define a model using the functional API, specify the inputs and outputs:

model = Model(inputs, outputs)

This following function builds a VGG19 model that returns a list of intermediate layer outputs:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figq_HTML.png)And to create the model:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figr_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figs_HTML.png)

## 19.6 Calculate Style

The content of an image is represented by the values of the intermediate feature maps.

It turns out, the style of an image can be described by the means and correlations across the different feature maps. Calculate a Gram matrix that includes this information by taking the outer product of the feature vector with itself at each location, and averaging that outer product over all locations. This Gram matrix can be calculated for a particular layer as![ $$\displaystyle \begin{aligned}G^l_{cd} = \frac{\sum_{ij} F^l_{ijc}(x)F^l_{ijd}(x)}{IJ}\end{aligned}$$ ](images/522729_1_En_19_Chapter/522729_1_En_19_Chapter_TeX_Equa.png)This can be implemented concisely using the tf.linalg.einsum function:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figt_HTML.png)

## 19.7 Extract Style and Content

Build a model that returns the style and content tensors.![](images/522729_1_En_19_Chapter/522729_1_En_19_Figu_HTML.png)When called on an image, this model returns the gram matrix (style) of the style_layers and content of the content_layers:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figv_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figw_HTML.png)

## 19.8 Run Gradient Descent

With this style and content extractor, you can now implement the style-transfer algorithm. Do this by calculating the mean square error for your image’s output relative to each target, then take the weighted sum of these losses.

Set your style and content target values:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figx_HTML.png)Define a tf.Variable to contain the image to optimize. To make this quick, initialize it with the content image (the tf.Variable must be the same shape as the content image):![](images/522729_1_En_19_Chapter/522729_1_En_19_Figy_HTML.png)Since this is a float image, define a function to keep the pixel values between 0 and 1:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figz_HTML.png)Create an optimizer. The paper recommends LBFGS, but Adam works okay, too:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figaa_HTML.png)To optimize this, use a weighted combination of the two losses to get the total loss:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figab_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figac_HTML.png)Use tf.GradientTape to update the image.![](images/522729_1_En_19_Chapter/522729_1_En_19_Figad_HTML.png)Now run a few steps to test:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figae_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figc_HTML.png)Since it is working, perform a longer optimization:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figaf_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figd_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figag_HTML.png)

## 19.9 Total Variation Loss

One downside to this basic implementation is that it produces a lot of high frequency artifacts. Decrease these using an explicit regularization term on the high frequency components of the image. In style transfer, this is often called the *total variation loss*:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figah_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figai_HTML.png)

This shows how the high frequency components have increased.

Also, this high frequency component is basically an edge detector. You can get similar output from the Sobel edge detector, for example:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figaj_HTML.png)The regularization loss associated with this is the sum of the squares of the values:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figak_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Fige_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figf_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figal_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figam_HTML.png)That demonstrated what it does. But there is no need to implement it yourself, TensorFlow includes a standard implementation:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figan_HTML.png) ![](images/522729_1_En_19_Chapter/522729_1_En_19_Figao_HTML.png)

## 19.10 Re-run the Optimization

Choose a weight for the total_variation_loss:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figap_HTML.png)Now include it in the train_step function:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figaq_HTML.png)Reinitialize the optimization variable:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figar_HTML.png)And run the optimization:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figas_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figg_HTML.png)![](images/522729_1_En_19_Chapter/522729_1_En_19_Figat_HTML.png)Finally, save the result:![](images/522729_1_En_19_Chapter/522729_1_En_19_Figau_HTML.png)© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022T. T. Teoh, Z. RongArtificial Intelligence with PythonMachine Learning: Foundations, Methodologies, and Applications[https://doi.org/10.1007/978-981-16-8615-3_20](https://doi.org/10.1007/978-981-16-8615-3_20)

# 20. Reinforcement Learning

Teik Toe Teoh^([1](#522729_1_En_20_Chapter.xhtml_Aff5)  ) and Zheng Rong^([2](#522729_1_En_20_Chapter.xhtml_Aff6))(1)Nanyang Business School, Nanyang Technological University, Singapore, Singapore(2)Nanyang Technological University, Singapore, Singapore

## Abstract

Reinforcement learning consists of developing an algorithm capable of achieving a particular objective through reward and punishment. A state is defined to allow the algorithm to understand its current circumstance and choose specific actions that it can take. Q-learning is the process of updating a Q-table to record the maximum expected future rewards. The algorithm will have to balance between exploration and exploitation in the learning process.

> **Learning outcomes:**
> 
> *   Introduction to the theories of reinforcement learning.
>     
>     
> *   Exploration of how Q-learning works.
>     
>     
> *   What is the next step after Q-learning.

Most of us would probably have heard of AI learning to play computer games on its own. A very popular example would be Deepmind. Deepmind took the world by surprise when its AlphaGo program won the Go world champion. In recent times, AI have been able to defeat human players in strategy game. One such example would be OpenAI’s AlphaStar. Here, the difficulty is compounded as such game requires long term strategic planning.

Dario “TLO” Wünsch, a professional StarCraft player, remarked “I’ve found AlphaStar’s gameplay incredibly impressive—the system is very skilled at assessing its strategic position, and knows exactly when to engage or disengage with its opponent. And while AlphaStar has excellent and precise control, it doesn’t feel superhuman—certainly not on a level that a human couldn’t theoretically achieve. Overall, it feels very fair—like it is playing a ‘real’ game of StarCraft.”

## 20.1 Reinforcement Learning Analogy

Consider the scenario of teaching a dog new tricks. The dog doesn’t understand human language, so we can’t tell him what to do. Instead, we can create a situation or a cue, and the dog tries to behave in different ways. If the dog’s response is desired, we reward them with their favorite snack. Now guess what, the next time the dog is exposed to the same situation, the dog executes a similar action with even more enthusiasm in expectation of more food. That’s like learning “what to do” from positive experiences. Similarly, dogs will tend to learn what not to do when face with negative experiences. For example, whenever the dog behaves undesirably, we would admonish it. This helps the dog to understand and reinforce behavior that is desirable. At the same time, the dog would avoid undesirable behavior.

That’s exactly how Reinforcement Learning works in a broader sense:

*   Your dog is an “agent” that is exposed to the environment. The environment could in your house, with you.

*   The situations they encounter are analogous to a state. An example of a state could be your dog standing and you use a specific word in a certain tone in your living room.

*   Our agents react by performing an action to transition from one “state” to another “state,” your dog goes from standing to sitting, for example. After the transition, they may receive a reward or penalty in return. You give them a treat! Or a “No” as a penalty. The policy is the strategy of choosing an action given a state in expectation of better outcomes.

Here are some points to take note of:

*   Greedy (pursuit of current rewards) is not always good.

    *   There are things that are easy to do for instant gratification, and there’s things that provide long term rewards. The goal is to not be greedy by looking for the quick immediate rewards, but instead to optimize for maximum rewards over the whole training.

*   Sequence matters in Reinforcement Learning

    *   The reward agent does not just depend on the current state but the entire history of states. Unlike supervised, timestep and sequence of state–action–reward is important here.

## 20.2 Q-learning

In our example below, we will be using OpenAI Gym’s Taxi environment.![](images/522729_1_En_20_Chapter/522729_1_En_20_Figa_HTML.png)  ![](images/522729_1_En_20_Chapter/522729_1_En_20_Figb_HTML.png)  ![](images/522729_1_En_20_Chapter/522729_1_En_20_Figc_HTML.png)![](images/522729_1_En_20_Chapter/522729_1_En_20_Figd_HTML.png)** There are four designated locations in the grid world indicated by R(ed), B(lue), G(reen), and Y(ellow). When the episode starts, the taxi starts off at a random square and the passenger is at a random location. The taxi drives to the passenger’s location, picks up the passenger, drives to the passenger’s destination (another one of the four specified locations), and then drops off the passenger. Once the passenger is dropped off, the episode ends. There are 500 discrete states since there are 25 taxi positions, 5 possible locations of the passenger (including the case when the passenger is the taxi), and 4 destination locations. Actions: There are 6 discrete deterministic actions: **![](images/522729_1_En_20_Chapter/522729_1_En_20_Fige_HTML.png)Rewards: There is a reward of −1 for each action and an additional reward of +20 for delivering the passenger. There is a reward of −10 for executing actions “pickup” and “dropoff” illegally. Rendering:![](images/522729_1_En_20_Chapter/522729_1_En_20_Figf_HTML.png)

State space is represented by: (taxi_row, taxi_col, passenger_location, destination).

Here, the highest number in the array represents the action that the Taxi agent would take.![](images/522729_1_En_20_Chapter/522729_1_En_20_Figg_HTML.png)![](images/522729_1_En_20_Chapter/522729_1_En_20_Figh_HTML.png) ![](images/522729_1_En_20_Chapter/522729_1_En_20_Figi_HTML.png)![](images/522729_1_En_20_Chapter/522729_1_En_20_Figj_HTML.png) ![](images/522729_1_En_20_Chapter/522729_1_En_20_Figk_HTML.png)![](images/522729_1_En_20_Chapter/522729_1_En_20_Figl_HTML.png)![](images/522729_1_En_20_Chapter/522729_1_En_20_Figm_HTML.png)

For state **369**

For episode in 0, q table action is 0 and it will ... **move south**.![](images/522729_1_En_20_Chapter/522729_1_En_20_Fign_HTML.png)For episode in 20000, q table action is 1 and it will ... **move north**.![](images/522729_1_En_20_Chapter/522729_1_En_20_Figo_HTML.png)For episode in 40000, q table action is 1 and it will ... **move north**.![](images/522729_1_En_20_Chapter/522729_1_En_20_Figp_HTML.png)

## 20.3 Running a Trained Taxi

This is a clearer view of the transition between states and the reward that will be received. Notice that, as the reward is consistently high for a trained model.![](images/522729_1_En_20_Chapter/522729_1_En_20_Figq_HTML.png)![](images/522729_1_En_20_Chapter/522729_1_En_20_Figr_HTML.png)

Here, we looked at how Q-table is being used in Q-learning. However, it is a primitive example as we are dealing with finite states. For infinite states, we would have to rely on a deep learning model instead of a table. This is called Deep Q-learning, which is not covered here.

IndexAAccess Hooks95Activation function193, 291Adam313Agent322, 325AlexNet269AlphaGo321AlphaStar321Anaconda9, 10, 12–15Antecedent220, 222, 224Apriori algorithm219–221, 224Arguments64, 68, 69, 76, 77, 80, 249Arithmetic operators50Association rules219–222Automatic import81BBackpropagation173, 265Bagging171Bag of words227, 231Batch normalization271Bayes’ Theorem206Binary classification183, 187, 194Binary Term Frequency231Blur252Boolean32, 43, 54, 55, 111, 116Boolean operators43, 54, 111Boxplot174–176, 197Built-in modules72, 111CCallable64, 88, 97Chatbot227, 277–279, 285Classes63, 66–70, 93, 101, 102, 104, 183, 184187, 189, 272, 274, 308Classification149, 165, 169, 183, 184, 187–189, 206, 213227, 230, 234, 261, 265, 269, 272, 273306–308Classification accuracy184Closures63, 76, 77, 91Clustering213, 218Comments43, 64, 65, 134Confidence184, 219, 221, 222, 224Confusion matrix187, 188, 192Consequent220, 222, 224Content representation303, 306, 308Contours243, 247–249Conviction221, 222, 224Convolution261–265, 269, 274, 289, 303, 308Convolutional neural networks261, 264, 265, 273, 274, 289, 292, 303308Correlation164, 166, 171, 172, 257, 258, 310Crossentropy194, 196, 202, 211, 259, 268, 272, 283293Cumulative distribution function250, 251CycleGAN303DData analysis4, 72, 107, 110, 112, 116, 118, 122126, 150, 239Data cleaning149, 150, 163, 178Data types41, 44–46, 48, 279Data visualization149Data wrangling128, 149, 150DCGAN290Decision tree170–172, 192, 193, 196, 203Decision tree regression169, 170Decoder277, 280, 282–285Decorators6, 63, 77, 79, 91, 93, 100Deep learning7, 165, 289, 303, 328Deepmind321Deep Q-Learning328Dense layer269, 282Descriptors100Dictionary48–50, 60, 68, 104, 116, 232Discriminator289–296Docstrings65, 67, 72Dropout196, 265Duplicates152, 153EEdges247, 252, 253, 272, 306Elbow method215–217Embedding281–283, 285Encoder277, 280–285Environment9, 14, 140, 141, 322, 324Epoch195, 196, 297Exceptions41, 58, 59FFalse negative187False positive126, 187Feature importance178, 197Finetuning261, 272Flattening261, 264, 265Floats44, 50, 110, 111, 130, 131Fourier transform252Frequency domain252Functions21, 28, 63–72, 74, 76, 77, 80, 8386, 95, 293GGaussian filter252, 262Generalize308Generative adversarial network289, 296Generators6, 89, 289–292, 294–296Getter99, 101Gram matrix310, 311HHeaders127, 232High frequency signal252High pass filter253Histogram equalization250, 251Hyperparameters262, 263IImage classification261, 269, 273, 292, 306, 308Image histograms243–246Image processing239, 262Inception Net269Indentation32–34, 42, 43, 54, 56, 129Inference284–286, 296Integers44, 50, 56, 64, 111, 129–131Invariance264, 308Iterables88, 89JJupyter Notebook15, 17, 20–22, 41–43, 70–72, 111, 112, 118126, 138, 240KKeyword arguments68Keyword extraction234, 235K-means213–215LLBFGS196, 313LeakyReLu291Lift219, 221, 222, 224Linear regression167–169, 188, 189List comprehensions6, 57, 75, 86, 131List operators51, 52Lists27, 31, 32, 41, 46, 48, 52, 5360, 64, 110Logical conditions36, 41, 54, 71Logistic regression188, 189, 192, 193, 196Long short term memory277, 282–285Loops56, 85Loss function194, 283, 293–295, 316Low frequency signal252MMachine learning6, 126, 149, 187, 227, 233Magic functions95Magic Methods82Magic methods81Mapping153, 183, 194Mean squared error163, 169–172, 174, 179, 313Merging157Metaclasses101, 102, 104Metadata125, 127–129, 134, 145Missing data72, 128, 150Mixins93, 94Modules29, 63, 64, 69–72, 74, 75, 110, 111131, 143, 278Multi-class classification184, 187, 193, 194Multi-label classification184Multiple inheritance93NNaive Bayes206, 207Natural language processing227, 277Nested functions76, 80Neural network7, 172–174, 193–196, 202, 203, 261, 263, 265272, 308Neural network architecture7, 261, 269, 277, 306OObject detection239, 247, 274Object Oriented Programming81, 84, 93Objects31, 32, 55, 66, 76, 97, 100, 274Operators41, 43, 45, 50–52, 54, 58Optimizer283, 293, 294, 313Outliers154, 175, 176, 188, 189, 197Overfitting172, 196PPackages7, 13, 14, 27, 29, 30, 69, 75Padding263, 280, 285Parameters7, 64, 168, 173, 176, 204, 262Pattern recognition254Penalty322, 324Perceptron265Permutation156Pivoting159Plotting27, 118, 138, 144, 254Policy322Pooling261, 264, 265, 269Private method81, 82Properties99, 100, 129, 206QQ-learning321, 322, 328Q-table328RRandom forest171, 172, 178, 192, 193, 203, 211Regression163, 164, 167–169, 174, 183, 188, 189, 192193, 196, 213Regularization196, 271, 303, 315, 316Reinforcement learning321, 322Reserved words81Reshaping159Residual connections271Resnet269, 271, 272, 274Reward322, 324–328RMSprop196, 283SScopes76, 91Semantic segmentation274Sentence classification227Seq2Seq277, 280Sets41, 60Setter99–101Sigmoid189, 193, 194Sobel filter262, 316Softmax193, 265Speech277Speech to text277, 278Standardization185State ,167, 282, 284, 285, 322324–328Story-telling141, 142Stride263, 264String operators52Strings32, 44, 46, 52, 53, 58, 64Style representation303, 306, 308Style transfer303, 306, 313, 315Subpackages30Substring53Supervised213, 322Support219, 221, 222, 224Support vector machine204–206Ttanh291Template matching239Term Frequency and Inverse Document Frequency227, 231, 234Text classification227, 234Text mining227Time-series132, 143, 145Tokenize280–284, 286Total variation loss315, 318Transactional Data Binary Format219, 220Transaction record219Transfer learning261, 272True negative187True positive187UUnderfitting195Unsupervised213, 227Upsampling291VVanishing gradient271Variables41, 43–46, 50, 54, 58, 64–68, 75, 7691, 129, 149, 163, 164, 168, 173, 178183VGG269, 306, 307, 309