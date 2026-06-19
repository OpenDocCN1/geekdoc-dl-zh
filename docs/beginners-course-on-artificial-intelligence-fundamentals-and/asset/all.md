![](Images/cover00199.jpeg)

Copyright © 2022 Emenwa Global.

All rights reserved. No part of this publication may be reproduced, distributed, or transmitted in any form or by any means, including photocopying, recording, or other electronic or mechanical methods, without the prior written permission of the publisher, except in the case of brief quotations embodied in critical reviews and certain other noncommercial uses permitted by copyright law. For permission requests, write to the publisher, addressed “Attention: Permissions Coordinator,” at the address below.

www.emenwa.com

Contents

[Welcome to The World Of Machines & Robots](#part0000.xhtml__Toc118727245)

[Why Learn Artificial Intelligence?](#part0000.xhtml__Toc118727246)

[Chapter 1 -  How to Get Started with AI](#part0001.xhtml__Toc118727247)

[Four different AI models](#part0001.xhtml__Toc118727248)

[Types Of Artificial Intelligence](#part0001.xhtml__Toc118727249)

[Reactive Machine AI](#part0001.xhtml__Toc118727250)

[Theory of Mind AI](#part0001.xhtml__Toc118727251)

[Self Aware AI](#part0001.xhtml__Toc118727252)

[Limited Memory AI](#part0001.xhtml__Toc118727253)

[Chapter 2 - Your AI Toolbox – Python Fundamentals](#part0002.xhtml__Toc118727254)

[The Jupyter Notebook](#part0002.xhtml__Toc118727255)

[Python for Windows & Mac](#part0002.xhtml__Toc118727256)

[Python for Linux](#part0002.xhtml__Toc118727257)

[Creating and Using Notebooks](#part0002.xhtml__Toc118727258)

[Teach The Machine to Display Text](#part0002.xhtml__Toc118727259)

[Variables](#part0002.xhtml__Toc118727260)

[Arrays and Lists](#part0002.xhtml__Toc118727261)

[if statements and conditions](#part0002.xhtml__Toc118727262)

[Loops](#part0002.xhtml__Toc118727263)

[Functions](#part0002.xhtml__Toc118727264)

[Classes and objects](#part0002.xhtml__Toc118727265)

[Chapter 3 – AI Techniques](#part0003.xhtml__Toc118727266)

[Reinforcement Learning](#part0003.xhtml__Toc118727267)

[Principles of Reinforcement Learning](#part0003.xhtml__Toc118727268)

[Input & Output](#part0003.xhtml__Toc118727269)

[Reward](#part0003.xhtml__Toc118727270)

[AI Environment](#part0003.xhtml__Toc118727271)

[Markov Decision Process](#part0003.xhtml__Toc118727272)

[Training and inference](#part0003.xhtml__Toc118727273)

[Training](#part0003.xhtml__Toc118727274)

[Inference](#part0003.xhtml__Toc118727275)

[Chapter 4 - Your First AI Model](#part0003.xhtml__Toc118727276)

[What is a Multi-Armed Bandit?](#part0003.xhtml__Toc118727277)

[Multi-armed bandit examples](#part0003.xhtml__Toc118727278)

[Solution](#part0003.xhtml__Toc118727279)

[The Thompson Sampling model](#part0003.xhtml__Toc118727280)

[Let’s code](#part0003.xhtml__Toc118727281)

[How it works](#part0003.xhtml__Toc118727282)

[Distribution](#part0003.xhtml__Toc118727283)

[Let’s Do The Multi-Armed Bandits Problem](#part0003.xhtml__Toc118727284)

[The Thompson Sampling in 3 Simple Steps](#part0003.xhtml__Toc118727285)

[Intuition](#part0003.xhtml__Toc118727286)

[Chapter 5 – The Use Of AI In Sales and Advertising](#part0004.xhtml__Toc118727287)

[The Issue](#part0004.xhtml__Toc118727288)

[Step 1: The environment inside a simulation](#part0004.xhtml__Toc118727289)

[Run The Simulation](#part0004.xhtml__Toc118727290)

[The AI Intuition](#part0004.xhtml__Toc118727291)

[Implementation](#part0004.xhtml__Toc118727292)

[Chapter 6 – Q Learning](#part0005.xhtml__Toc118727293)

[An Overview Of Q Learning](#part0005.xhtml__Toc118727294)

[Terms in Q-Learning](#part0005.xhtml__Toc118727295)

[The Bellman Equation](#part0005.xhtml__Toc118727296)

[Q-Learning in Python](#part0005.xhtml__Toc118727297)

[Chapter 7 – Tensor Flow & Keras](#part0006.xhtml__Toc118727298)

[The Ecosystem](#part0006.xhtml__Toc118727299)

[Installing Tensorflow](#part0006.xhtml__Toc118727300)

[Keras-rl API](#part0006.xhtml__Toc118727301)

[Chapter 8 – Iris Classification Neural Network](#part0007.xhtml__Toc118727302)

[Data Analysis and Preprocessing](#part0007.xhtml__Toc118727303)

[Building and Training a Model](#part0007.xhtml__Toc118727304)

[Evaluation and New Predictions](#part0007.xhtml__Toc118727305)

[Chapter 9 – Deep Q-Learning](#part0008.xhtml__Toc118727306)

[Difference between Q- Learning and Deep Q Learning](#part0008.xhtml__Toc118727307)

[Deep Q-Networks](#part0008.xhtml__Toc118727308)

[The Target Network](#part0008.xhtml__Toc118727309)

[Experience Replay](#part0008.xhtml__Toc118727310)

[Implementing Deep Q-Learning in Python using Keras & OpenAI Gym](#part0008.xhtml__Toc118727311)

[Chapter 10 – Deep convolutional Q-learning](#part0009.xhtml__Toc118727312)

[Convolutional Neural Networks](#part0009.xhtml__Toc118727313)

[Technology](#part0009.xhtml__Toc118727314)

[How to Install OpenAI Gym on Windows](#part0009.xhtml__Toc118727315)

[Install Xming](#part0009.xhtml__Toc118727316)

[Environment](#part0009.xhtml__Toc118727317)

[The Code](#part0009.xhtml__Toc118727318)

[Test](#part0009.xhtml__Toc118727319)

[Chapter 11 – What’s Next?](#part0010.xhtml__Toc118727320)

Welcome to The World Of Machines & Robots

Artificial intelligence (AI) is the term used to describe the emulation of human intelligence in systems designed to act and think like people. The phrase can also refer to any machine demonstrating human-like characteristics such as learning and problem-solving.

The ability of artificial intelligence to rationalize and execute actions that have the best likelihood of reaching a particular goal is its ideal feature. Machine learning (ML) is a subset of artificial intelligence that refers to the idea that computer systems can train and adjust to new data even without the assistance of humans. Deep learning approaches facilitate autonomous learning by absorbing massive volumes of unprocessed data such as text, photos, or video.

Artificial intelligence uses computers and technology to simulate the human mind's problem-solving and decision-making abilities. In its most basic form, artificial intelligence is a field that combines computer science and large datasets to solve problems. It also includes the subfields of machine learning and deep learning, which are commonly referenced in the context of artificial intelligence. AI algorithms are used in these areas to develop expert systems that make predictions or classifications based on input data.

In its most basic form, AI (artificial intelligence) refers to systems or robots that mimic human intelligence to execute tasks and can iteratively improve themselves based on the data they collect. AI manifests itself in a variety of ways. Here are a few examples:

*   AI is used by chatbots to more quickly and effectively comprehend client questions and respond accurately.
*   AI is used by smart assistants to extract essential data from massive free-text datasets to optimize scheduling.
*   Based on the watching patterns of consumers, recommendation engines can generate automated recommendations for TV programs.

Rather than focusing on one format or function, AI is far more about the process and the ability for superhuman reasoning and data processing. Although ideas of high-functioning, human-like robots taking over the world conjure up images of AI, the technology is not intended to replace people. Its goal is to vastly improve human skills and contributions. As a result, it is a vital commercial asset.

Why Learn Artificial Intelligence?

AI is a fascinating field at the vanguard of solving society's most serious problems, including sickness, pollution, and climate change. It is also a rapidly rising area of the economy, with AI software revenue predicted to grow 21.3% yearly to $62.5 billion in 2022\. Learning AI will prepare you for a demanding and rewarding job that pays well. The typical starting salary for an AI engineer is more than $119,000.

An AI engineer's roles and responsibilities will vary depending on their sector. Still, AI engineers generally design AI systems and apps to make better judgments, improve performance, and boost efficiency. AI engineering is a demanding career that necessitates the following skills:

*   Use AI to achieve your goals.
*   Use logic, probability analysis, and machine learning to solve problems.
*   Analyzing systems allows you to monitor and steer development efforts.
*   Learn about and use industry standards in voice recognition, data analysis, mining, and robotics.

Undoubtedly artificial intelligence is the most trending technology at present. Tech giants like Tesla, Amazon, and Netflix implement AI techniques to derive valuable insights from data and grow their businesses. This book teaches about artificial intelligence and how it can be implemented using Python.

We begin by walking you through the reasons we choose Python for artificial intelligence. We'll look at the most critical and popular Python packages for machine learning, deep learning and artificial intelligence.

After that, we will introduce artificial intelligence and discuss the different types of AI differences between artificial intelligence, machine learning and deep learning.

Lastly, we will use Python to implement a small demo voice assistant like Alexa.

Without further ado, we want to learn about Artificial Intelligence.

Chapter 1 - How to Get Started with AI

Where do I start? This is one of the biggest questions beginners have when they first enter the world of AI and machine learning. This chapter will help you get started with AI.

Four different AI models

These artificial intelligence (AI) models were chosen to be included in this book because they are employed in various industrial applications and can address many practical issues.

Before we examine them in-depth over the rest of the book, I'll only give their names here. In this book, you will learn everything there is to know about the four AI models:

*   Thompson Sampling
*   Q-learning
*   Deep Q-learning
*   Deep convolutional Q-learning

The most important thing you must learn here is the best language for Artificial Intelligence as a beginner. There are tons of languages that are designed specifically for AI and machine learning. But the best bet for any beginner is Python.

I say this because it's the industry standard for machine learning and artificial intelligence. If you get a job in this field, chances are you're probably using Python to do most of your work. It's great because you don't only use it for machine learning, Python can do many other things, and it's probably one of the more accessible languages to pick up and start using as a beginner.

I also recommend Python because it has the most modules (libraries) and community support for machine learning and artificial intelligence.

I recommend starting with Python. As you get more advanced, you can move into more specific languages, but python is a great one to get started with.

Types Of Artificial Intelligence

When explaining the many sorts of Artificial Intelligence systems to someone, you must categorize them depending on their functionality.

The following categories of artificial intelligence (AI) can be made based on how well they function:

*   Reactive Machines AI
*   Theory Of Mind AI
*   Self-aware AI
*   Limited Memory AI

Reactive Machine AI

This category of AI includes devices that only use the data that is now available and take into account the current circumstances. Reactive AI systems cannot draw conclusions from the data to choose the best action. They are only capable of a limited set of predetermined duties.

Theory of Mind AI

The Mind's Theory AI is a more sophisticated form of Artificial Intelligence. This type of machine is thought to play a significant influence on psychology. This AI will primarily focus on emotional intelligence to better understand human beliefs and thoughts.

Self Aware AI

Let us just hope we don't get to the point when machines have their own awareness and become self-aware. Given the current state of affairs, this form of AI seems a little far-fetched. However, reaching a level of superintelligence may be achievable in the future.

Limited Memory AI

As the name implies, Limited Memory AI may make better judgments by reviewing past data from its memory. Such an AI has a transitory or short-lived memory that can record prior events and evaluate future behaviors.

Self-driving automobiles are examples of Limited Memory AI, which makes decisions based on data obtained in the recent past. Self-driving cars, for example, employ sensors to detect pedestrians crossing the road, hilly roads, traffic signals, and so on to make smarter driving decisions. This helps to avoid future disasters.

AI is a vast field encompassing various fields such as Machine Learning, Deep Learning, and so on. We will learn more about Artificial Intelligence in later chapters of this book.

Chapter 2 - Your AI Toolbox – Python Fundamentals

You started your AI journey in the last chapter. You'll need your AI toolbox before you can continue.

This chapter is intended for persons new to the Python programming language. If you already know how to utilize Python's for/while loops, functions, and classes, you may skip this chapter, and you should be fine.

If you have never used Python before or have only recently started, I strongly advise you to follow this guide. You'll learn how to code the Python elements I specified in the previous paragraph, completely comprehend the programs in this book, and be able to code in Python on your own. Throughout the chapter, I'll also give you some exercises referred to as "homework," which I strongly advise you to complete.

Open your Python editor before you begin. I recommend using the Jupyter notebook.

The Jupyter Notebook

The Jupyter Notebook for Python is a part of the Anaconda package. We use Anaconda distribution for many things, including data science and machine learning. It is free for Windows, Linux, and macOS operating systems.

The first thing to do is go to the Anaconda official website and download the package. You can download Anaconda Individual Edition from the official [website](https://www.anaconda.com/products/individual).

Python for Windows & Mac

The installation process is pretty much the same with both OS. First, go to Anaconda's download page and get the graphical installer. Once it is downloaded, install it usually. You will find some prompts that you only need to click Next on. Lastly, click the Install button. Anaconda will work best if installed in a specified folder (C:\Anaconda3_Python) given in the installation.

![](Images/image00169.jpeg)

Python for Linux

Since a graphical installer is not available for Linux, we must use the command line to set up Anaconda. The installation file is obtained via a download from the website.

Then follow the following steps with either the 32-bit or 64-bit version of Anaconda installed on a Linux system.

1\. Launch Terminal in Linux.

2\. Navigate to the folder where the downloaded Anaconda program file is saved after downloading it.

3\. The filename usually includes the version number.

4\. Enter bash/Downloads/Anaconda3-2020.02-Linux-x86.sh (for the 32-bit version) or bash/Downloads/Anaconda3-2020.02-Linux-x86 64.sh (for the 64-bit version).

5\. The Anaconda installation wizard launches and prompts you to agree to the software license terms.

6\. Click on Agree.

7\. When the wizard asks where you want to put Anaconda, select a location. To proceed, please select the "next" option.

8\. Allow the wizard to extract the application. As soon as the extraction is finished, a confirmation message will appear.

Creating and Using Notebooks

Once Python has been installed, you can begin learning about the language's capabilities. To get down to business, we need to fire up Jupyter Notebook with the installed Anaconda package. The Anaconda Navigator allows you to access it. Find the Anaconda Navigator and launch it. We want to access the Jupyter Notebook. Find it and open it

![](Images/image00170.jpeg)

When you open up Jupyter Notebook, create a new file named Python 3 like this.

![](Images/image00171.jpeg)

In your browser, a new tab will open when you click on Python 3\. To create

a new notebook, go to New on the top right side of the page

and select Python 3\. The Python notebook has a cell where we can type our code. You can rename your Notebook if you click on Untitled1 next to the Jupyter icon in the top left corner of the page.

![](Images/image00172.jpeg)

There is currently nothing in this notebook. Click inside the cell and type in a code, like print("Hello World"). Then click on Run in the upper tab. See below for an example of the next line of text generated by this line of code.

![](Images/image00173.jpeg)

A shortcut to this is SHIFT + ENTER, and that will also run the code. Jupyter Notebook will show the output of the code in a separate line and open a new cell for another line or block of code you want to run.

You can use the cells for code or Markdown. Markdown is different from standard Python code. You can convert a cell to a markdown cell from the cell menu. If you convert a cell to Markdown, the In [ ] prompt will disappear. That means anything written in the cell will not run as Python code.

The Python code is interpreted at runtime and then executed line by line. The way this works is similar to a calculator. You type in an expression in the cell, click Run or press SHIFT + ENTER, and it will show us the output value in a new line.

You can save a Python Notebook to your computer by going to File. Click “Download as” from the dropdown and choose Notebook (.ipynb). After downloading the file, you can still access it anytime from the Open option in the File menu.

As you write codes and Run them throughout this course, you will be storing them in a central location or repository on the hard drive. A repository is like a fling cabinet or folder where developers save code. It's possible to make changes to existing examples, run them, and even add our own code samples to the folder.

As you have seen, the thing with AI is you teaching a computer what to do and watching it do what you just taught.

Teach The Machine to Display Text

The basics first. How to display text in the Python console. A console is a tool included with every Python editor that displays the information we want or any mistakes that occurred (hopefully none!).

The print() method is the simplest approach to display something in our console, as shown below:

print('Hello human!')

To start, launch your Jupyter Notebook. Simply search for it from the menu. Press your Mac or Windows button and search for Jupyter Notebook. Launch it and wait for it to open in your browser.

![](Images/image00174.jpeg)

Click on New, and then click on Python 3.

This will create a new Python file open in a new tab on your browser.

![](Images/image00175.gif)

As you see, when I run the command in that line, the console displays Hello, human! without the brackets and quotation marks.

You can also use one print () method to display more than a single line of text using the \n symbol. Play around with this while we learn about variables.

Variables

Variables are values assigned to a name and stored in our computer memory. They can be text, numbers, or floats (a float is a decimal number, such as 2.9).

You merely need to write the following to create a new variable:

y = y + 3 #y += 3

y = y - 3 #y -= 3

y = y * 2.5 #y *= 2.5

y = y / 3 #y /= 3

When you first look at the first line, it is not mathematically correct is it? I mean what is y = y + 3?

The "=" notation in Python and typical programs is not used the same way as in mathematics. It does not indicate that the two values are equal. What does it mean? It means that whatever the new y value is, it must store the data in front of it (the old y value + 3).

It is critical to recognize the equal sign is not depicting an equation but rather, it is showing that we are assigning a new variable with the to the preceding one.

You can also write these operations in the comments, as displayed on the right side.

Because it saves space, you'll generally find them written in this format.

You can try some simple algebra-like operations with new variables, such as:

x = 5

y += x

print(y)

Arrays and Lists

A list is just what it is. We can compute lists and arrays in a table. And there are dimensions to it. A list is like a one-dimensional (1D) vector or matrix. Like the below example:

| 1 |
| -3 |
| 7 |
| 43 |
| 2 |
| 0.6 |
| -9 |

Data can be stored in lists and arrays. Data can be variables, additional lists or arrays (known as multi-dimensional lists/arrays), or objects of various kinds (we will learn about them later).

And here's an example of a two-dimensional (2D) list/array with integers:

| 0.7 | 4 | 5.8 |
| -3 | 6 | 4 |
| 2 | 9 | 8 |

To make a 2D list, you must first make a list of lists. It is quite simple to make a list, as shown below:

L1 = list()

L2 = []

L3 = [2,9,1,4,7,5]

L4 = [[0.7, 4, 5.8], [-3, 6, 4], [2, 9, 8]]

L1, L2, L3, and L4 are the first four items. The first two lists contain nothing. The next two lists contain some predefined values. L3, for example, is a one-dimensional list. L4 is a two-dimensional list. As you can see, L4 is made up of three smaller 1D lists.

Throughout this book, array is used to refer to a "NumPy" array. NumPy is a Python library extensively used for list/array operations. A is a set of pre-coded scripts that allows you to do many activities without writing your code from scratch. Consider a NumPy array a particular list type with several additional functions.

You must specify a size and an initialization method when creating a NumPy array.

Here's an illustration:

import numpy as np
nparray = np.zeros((4,4))

The first line is an ‘import’ line. We import the NumPy library, but we say numpy as np. Using as we give NumPy the nickname np for ease in writing the code. The next thing we did was to create a new nparray, a 4 x 4 2D array filled with zeros. The initialization method is the section after the "."; in this case, we use the function zeros to fill this array with zeros.

You must provide the index of this value to access the values in a list or array. To change the first element in the L3 list, for example, you would need to use the index of the element. In Python, indexes begin at zero. To get the first item, you would have to write L3[0].

In order to access a single value in a multi-dimensional list/array, you must enter as many indexes as there are dimensions. To get 0 from our L4 list, for example, we would type L4[1][1]. The entire second row, which is a list, would be returned by L4[1].

if statements and conditions

An essential programming tool is if conditions. An if condition is used to determine whether a claim is true or false. The given assertion is true if, and only if, the accompanying statement is true.

In order to demonstrate this concept to you, I'll use some straightforward code that checks if a number is positive, negative, or equal to 0\.

a = 5

if a > 0:

    print('a is more than 0')

elif a == 0:

    print('a is 0')

else:

    print('a is less than 0')

We first created a new variable and called it a, then we assigned a value of 5 to it. When we mention “a” in the script, the computer uses 5 to check.

The following line looks through the preceding line to see if the variable is more than 0\. That is an if condition. We put instructions in the indented block following it to say that if the value in a is greater than 0, it should display the message that a is more than 0.

Then, if the code meets the first condition—if a is less than or equal to 0, the program runs the second condition introduced by the expression elif, which means else if. This sentence tells the computer to check that a is zero. If it is, it runs the indented command, resulting in the message "a is 0".

We use else to show the final condition. When all other conditions are not True, the instructions contained in other conditions are always carried out. In this scenario, failing either of the two conditions would result in a 0, and we would report an is lower than 0 as a result.

What our code will return can be easily foreseen. The first command will be print("a is more than 0"). In actuality, the results of running this code are as follows:

![](Images/image00176.gif)

In short, the if condition means to check a single statement. elif is used to check as many additional conditions as possible; and else is a true condition that will work when all other statements fail.

Additionally, it's crucial to understand that none of the others will be checked once one condition is met. Therefore, in this scenario, we no longer verify other claims after entering the first condition and confirming that it is true. Elif and else statements would need to be swapped out for new if statements if you wanted to examine other circumstances.

A condition that is contained in an if expression is always checked since a new if always checks an unused condition.

Loops

A loop is described as repeatedly performing the same instructions up until a condition is met that ends the loop. For instance, because the prior code was only run once, there was no loop; therefore, we just performed a single check.

There are two loops in Python:

*   for loops
*   while loops

There is a set amount of repetitions for for loops. One loop is completed when the program runs the precise instructions included in the for loop once. In the line for the for loop, you would state precisely how many times you want the loop to run.

Let us create a for loop. Take note of the arguments and terms used:

for x in range (1,10):

    print (x)

First, you must identify the type of loop to initialize this loop as a for loop. Next, construct the variable x, which will be connected to integer values ranging from (1,10). In this case, you are telling the computer to repeat the code. For the first loop, x will be 1, in the second, x will be 2, until it gets to 9, where it stops. Why would it stop at 9?

When talking about range in Python, the bounds are not counted. So, 10 is not included in the range (1,10). Thus, x will equal 9 at the end of the final loop.

The code we wrote merely instructs the program using the print() function to display the current value of x in the Python console. It's also critical to realize that until the for loop is completed, the main code does not move forward.

When we run our code, we get this result:

1

2

3

4

5

6

7

8

9

The output displays every integer greater than 0 and less than 10, as instructed in the command.

You can loop through list items by using a for loop in the manner described below:

L3 = [3,4,1,6,7,5]

for item in L3:

    print(item)

OUTPUT:

3

4

1

6

7

5

Let us check back on our 1D list (L3). This code displays each element in the L3 list after iterating over all of them. You can view every item of this array.

Contrarily, while loops require a condition to end. They continue as long as the prerequisite is met. Consider the while loop below:

stop = False

x = 0

while stop == False:

    x += 1

    print(x)

    if x >= 9:

        stop = True

OUTPUT:

1

2

3

4

5

6

7

8

9

Here, you see how we used a new stop variable. It is a condition that can only be given one of two possible values—True or False (this sort of variable is referred to as a bool). Then, we make a variable named x that will be used to track how frequently our while loop is run. Next, we construct a while loop, which will continue until the variable stop is changed to True.

x is raised by 1 in the loop, displayed, and checked to see if it exceeds or equals 19\. The loop will end if the value is greater than or equal to 19, at which point we set stop to True.

It's also crucial to understand that you can combine for and while loops. As an illustration, you would need to write two for loops: one that iterates through each row of the 2D list L4 we previously generated and one that iterates over each value in this row (within the first for loop). Possibly like this:

L4 = [[0.7, 4, 5.8], [-3, 6, 4], [2, 9, 8]]

for row in L4:

    for element in row:

        print(element)

OUTPUT:

0.7

4

5.8

-3

6

4

2

9

8

In conclusion, while and for loops make it simple to do repetitive jobs. For loops usually operate within a predetermined range; their termination is known in advance.

While loops operate on an indeterminate range; you may not be able to predict how many iterations will occur simply by glancing at their stop condition. While loops continue to function as long as the specific condition is met.

Functions

When trying to improve the readability of your code, functions are tremendously helpful. They can be considered as code blocks that are not part of the main code flow but will run when you call them in the code.

This is how you can create a function:

def add(x, y):

    result = x + y

    return result

x = add (3, 5)

print (x)

There are two parts to this code. The first part is the new function we have created to add two parameters. The second part executes the code of the first function.

You create a function when you write “def” followed by any name you want to give your function. You can also give your function new arguments. In our function, we gave the arguments, x, y. The arguments are the variables you want to use inside of your function and they will serve as a component of the link between the main code and the function.

You place brackets after the name and write the arguments of the function inside of them. Our function in this example accepts the two inputs x and y.

Then, after entering our function, we compute the result of adding a to b and refer to it as the addition result. Then, in the function's final line, we add the word return so that it will return a value when called from code. The returned value in this instance is result.

We then call our function from our main code. To do this, we write add and enter the two integers we wish to add between brackets. Remembering that the add function returns the outcome of this addition, we define the variable x to store the returned value. We simply print x in the final line to verify that this code is effective. You'll receive the following result if you execute it: 8

3 plus 5 equals 8, as you can verify by hand; you can also test it on other integers.

Functions in real-world code can be significantly longer and occasionally even call other functions.

Classes and objects

Similar to functions, classes are another component of the code that only runs when called by the main body of code. In the main body of our code, objects are instances of the respective class. Consider a class as a blueprint for anything, like a car, to help you understand it better. It includes details on how specific components appear and interact with one another. In Python, a class is a blueprint for something.

Based on the plan or model, you can imagine objects as actual constructions. An actual, functional, self-driving car, for instance, would be an example of an object. An automobile is built based on a plan you create (which is a class), which is subsequently an object. Of course, once you have a plan for something, you may make as many copies of it as you like; for instance, you can manufacture vehicles on a manufacturing line.

We will build a straightforward bot to offer more information about the classes. We start by creating a class that looks like this:

class Drive ():

    def __init__(self, posx, posy):

        self.posx = posx

        self.posy = posy

    def run (self, speedx, speedy):

        self.posx += speedx

        self.posy += speedy

We use the word class to indicate that a new class, Drive, is being created.

Writing a __init__() method, which is required when building a class, is the next crucial step. This function is automatically called when you create an object of the class in the code's main flow.

Self must be the only argument passed to every function in a class. This parameter is used to tell the program that the function and all the variables in it, begining with self, belong to this class. As soon as there is an object of this class, we can call the self variables. posx and posy, our Drive's initial positions, are two arguments taken by the __init__() method of our drive.

Additionally, we developed a mechanism to move our Drive by varying its posx and posy. A function hidden inside a class is a method. When we have a plan, you might think of it as instructions on how things must operate. For instance, using an automobile as an example, a method might define how our engine or gearbox operates.

You can now produce an object belonging to this class. Remember that this will be a real-life thing built according to a plan (class). The class was previously predefined and does not function with your code. The class is a vital element of your main code after you create an object. To do this, we can use this code:

drive = Drive(3, 4)

This will produce a new object of the class Drive, which we have given the name drive. The two arguments posx and posy that are passed to the class Drive’s __init__() method must also be specified. This is a requirement; you must always include all the arguments listed in the __init__() method when creating an object.

You may now move the drive and show its new location in the main code as follows:

drive.run(2, -1)

    print(drive.posx, drive.posy)

![](Images/image00177.gif)

We employ the run method from our Drive class in the first line. The definition of run indicates that it requires two arguments. These two inputs describe how much we shall increase posx and posy, respectively. The modified posx and posy are then simply displayed. This is where self comes into play since, without self in our Drive class, we wouldn't have access to the variables posx and posy via the method.

Running this code, you can see the output in the above screenshot.

The outcome shows that our drive went one unit backward on the y-axis and two units forward on the x-axis. As you may recall, posx was initially set to 3 and has since been increased by 2 using the move method from the Drive class; posy was initially set to 4 and has since been decreased by 1 using the same move method.

We can now create as many drives as we want without expanding our code, thanks to the work we invested in creating a Drive class. Objects are clones of classes, and we can make as many of them as we like.

In conclusion, a class can be considered a group of predefined instructions and closed-in methods. An object can be considered an instance of this class that is available in our code and executes along with it.

The Python basics you'll need to keep up with the code in this book were covered in this chapter, from displaying a simple text in the terminal to creating your first Python class. You now possess all the knowledge and abilities necessary to carry out the remaining steps of your AI journey. In the next chapter, we will start looking at these techniques to help you on your AI journey.

Chapter 3 – AI Techniques

This chapter is where the real study of AI theory begins! First, I will show you an introduction to Reinforcement Learning, a key area of AI, and the five guiding principles that guide every Reinforcement Learning model. You'll need those ideas to theoretically comprehend how to interpret each upcoming AI model in this book.

Reinforcement Learning

What do you think of when you hear the term AI? Many would say AI and machine learning are the same. It is more than that. While machine learning is a crucial aspect of AI, AI majorly refers to reinforcement learning.

Machine learning is statistical models that pick up on certain connections and use those correlations to generate predictions without explicit programming.

As I said, it is an aspect of AI, it does not contain the process of behaving and interacting with the environment the way humans do.

Indeed, as rational beings, we consistently continue to accomplish things with the following process:

1\. We collect input with our eyes, ears, or by recalling something from our memory. This is the first process.

2\. Our brain then processes these inputs.

3\. At some point, we decide what to do and do it.

This is how humans interact with our environment. This is what we replicate in terms of artificial intelligence.

And to that extent, Reinforcement Learning is the area of AI that focuses on creating machines that recreates this. We define artificial intelligence (AI) as the study of how to duplicate (or outperform) human intelligence. In that case, this is the most sophisticated kind of AI and the one that most closely resembles how we think.

The most amazing achievements in AI commercial applications are also produced by reinforcement learning.

In this book, we'll discuss the same industry application.

Principles of Reinforcement Learning

Let's start constructing the foundational elements of your knowledge of how reinforcement learning functions. These core tenets of reinforcement learning will provide you with a good foundation in the fundamentals of artificial intelligence.

There are 5 principles:

*   Input-output system
*   Reward
*   AI environment
*   Markov decision process
*   Training and inference

Now, let’s start to learn about each one in turn.

Input & Output

First, it's crucial to recognize that all current AI models are founded on the inputs and outputs principle. Artificial intelligence technology, such as robots, chatbots, algorithms, machine learning models, and reinforcement learning models, takes something as input and output.

These inputs and outputs have specific names in Reinforcement Learning: we call the input the state or input state. The AI’s response is the output. And in the center, there is nothing but a function that accepts a state as input and returns an action as output. We call this function a policy. We will use the term "policy" a lot.

Let us illustrate this with the AI of a self-driving car. What are the input and output in that scenario?

The embedded computer vision system would give the AI the input, and the output would be the car's next move. It is what the vision feeds to the AI that will make it either accelerate, slow down, turn left, turn right, or a brake.

It should be noted that the output at any time (t) could very well comprise numerous actions done concurrently. For example, the self-driving automobile can speed while also turning left. Similarly, the input at each time (t) might be constituted of various elements: primarily the image viewed by the computer vision system, but also some car parameters such as current speed, the gas remaining in the tank, and so on.

That is the first and most basic principle of Artificial Intelligence: an intelligent system (a policy) that accepts some pieces as input, performs some magic in the middle and returns some actions to conduct as output. Keep in mind that the inputs are also referred to as the states.

The reward is the following crucial principle.

Reward

A reward system evaluates the performance of every AI. This isn't complicated; the reward is a measure that will tell the AI how efficiently it performs over time.

The most basic example is a binary payout of 0 or 1\. Consider an AI that must estimate an outcome. If the guess is correct, the prize is 1, and if the guess is incorrect, the reward is 0\. This might very well be the AI's reward system; it indeed can be that simple!

Different AIs can have other reward structures; in this book, we will create five different real-world reward systems.

With that in mind, keep in mind that the AI's ultimate purpose will always be to maximize the collected reward over time.

The input and output system, as well as the reward, are the first two basic yet fundamental principles of Artificial Intelligence as it exists today. The AI environment is the next thing to examine.

AI Environment

An "AI environment" is what we refer to as the third principle. In this relatively straightforward structure, three items are defined at each time (t):

The three components are: the state, the action, and the reward (the performance metric)

We define an environment made up of the aforementioned components for every AI produced today based on reinforcement learning. However, it's crucial to realize that each AI ecosystem will contain more components than these three.

For example, the environment will include the map and gameplay if you create an AI to beat a racing car game. Or, using a self-driving automobile as an example, the environment would also include all of the highways that the AI is traveling on and the surrounding objects. But when creating any AI, the three components of state, action, and reward will always be there. The Markov decision process, the following principle, describes how they actually function.

Markov Decision Process

The Markov decision process, aka MDP, is a process where the AI engineer models the interaction of the AI with the environment in relation to time. It starts each process at t = 0. Each loop will go by 1, i.e., t = 1, etc.

t = n units of time (which can be seconds, minutes, etc.). The MDP carries the AI through a format of transition:

1\. The AI collects and checks the current input (state, st).

2\. The AI reacts (output, at).

3\. The AI gets a reward, rt = R (st, at,).

4\. The AI enters the following state, St+1.

Don’t forget that AI thrives on maximizing the accumulated rewards over time. This is the addition of all, that is, the sum of all the R (st, at,) received at each new loop in the process.

Four critical elements are already defining your AI understanding. Including one more crucial one finalizes the foundation of your knowledge of AI.

The final principle is training and inference; during training, the AI learns, while during inference, it predicts.

Training and inference

The final principle to grasp is training and inference. AI developers spend time training the AI, and there is a separate time for inference. Let’s understand what they mean:

Training

Now that you are aware of the three fundamental concepts, you can see that creating an environment with clearly defined input states, output actions, and a reward system is the first step in creating artificial intelligence (AI). You can infer from the fourth principle that we will create an AI to interact with this environment in an effort to maximize the cumulative reward over time.

Simply expressed, the AI will need to be educated to accomplish this over a preliminary (and extended) period of time. The AI is in training mode throughout that period, also known as the training phase. During such a period, the AI repeatedly tries to achieve a particular goal until it succeeds. The AI model's settings are changed after each attempt to perform better on subsequent attempts.

Consider creating a self-driving car that you want to be able to travel from point A to point B. Let's say you wish your autonomous vehicle could avoid certain obstacles. The training procedure is described as follows:

1\. You select an artificial intelligence (AI) model. We have learned about at least 4 of the AI models. Thompson Sampling, Q-learning, deep Q-learning, or deep convolutional Q-learning.

2\. You set up the model's parameters.

3\. By observing the states and taking their actions, your AI tries to move from point A to point B. For this initial attempt, you reward the AI more generously the closer it gets to B. You give the AI a very poor reward if it is unable to reach B or encounters an obstacle. You provide the AI with a very good reward if it can get to B without running into any obstacles. Similar to how you would teach a dog to sit, you would reward the dog when he does so by giving him a treat. And if the dog disobeys, you punish it with whatever minor penalty is necessary (negative reward). In Reinforcement Learning, that procedure is known as training.

4\. You alter the model's parameters at the conclusion of the attempt (also known as an episode) to perform better the following time. The parameters are intelligently changed using machine learning and deep learning techniques like stochastic gradient descent, back propagation, or iteratively solving equations (Q-Learning). This book will cover each of these methods.

5\. You keep repeating steps 3 and 4 until you achieve the desired performance or until you have your entirely safe autonomous vehicle!

That is training, then. How about inference from here?

Inference

Your AI enters inference mode after training and is prepared to function well. This principle basically includes the AI interacting with the environment and taking the necessary steps to achieve the objective that the AI was previously trained to do in training mode.

No parameters are changed after an episode in inference mode.

Consider a scenario where one of your clients requested that you create an AI to optimize flow in a smart grid. You run a company that specializes in building tailored AI solutions for businesses. To optimize these flows, you would first enter an R&D phase where you would train your AI (in training mode). Once you reach a high level of performance, you will deliver your AI to your client and enter production. Your AI would control the flows in the smart grid solely by observing the grid's present conditions and carrying out the tasks it has been programmed to do. Inference mode is that.

When the environment is unpredictable, you must quickly switch between training and inference modes to allow your AI to adjust to the new changes in the environment. A better solution would be to train your AI model daily and use the most recent model when entering inference mode.

That was the final fundamental idea shared by all AIs. Congratulations, you now have a firm foundation in artificial intelligence! Now that you have that, you are prepared to take on your first AI model, which will be used in the following chapter to solve the multi-armed bandit problem. This model is straightforward but quite effective and is still used frequently in business and marketing today.

You learned the four pillars of artificial intelligence in this chapter, viewed through the lens of reinforcement learning. First off, an AI receives an observation (such as attributes, images, or any other type of data) as input and outputs an action. And after that, it has a system of rewards that aid in performance evaluation. The AI will gain knowledge by making mistakes based on the rewards it receives over time. The AI environment consists of the input (state), the output (action), and the reward system. And the Markov decision process is where the AI engages with this environment. The AI merely executes its actions across episodes in inference mode without updating any of its parameters, that is, without learning. In training mode, the AI learns how to maximize its total reward by altering its parameters through iterations.

The following chapter will resolve the multi-armed bandit problem using Thompson Sampling, a straightforward Reinforcement Learning technique.

Chapter 4 - Your First AI Model

This chapter teaches you how to use your first AI model. You will construct a model that will address the infamous multi-armed bandit problem.

One of the most well-known problems in reinforcement learning is the multi-armed bandit problem.

What is a Multi-Armed Bandit?

In terms of marketing, a multi-armed bandit solution is a "smarter" or more sophisticated kind of A/B testing that uses machine learning algorithms to allocate additional revenue to variations performing well while assigning less attention to underperforming variations.

The phrase "multi-armed bandit" originates from a fictitious experiment in which a player must select from a variety of options (slot machines or "one-armed bandits"), each with an undetermined reward. The objective is to identify the best or most favorable result through a sequence of options. The gambler must choose which machines to pull, in what order, and how many times at the start of the experiment while odds and payouts are unknown. The "multi-armed bandit problem" is this.

The slot machines used in casinos back in the 1990s had a single-armed lever. After inserting the coin, you would pull the lever or the single arm you can see in the picture above. The three reels would then spin, and if you were lucky, you would receive the prize.

Single-armed bandits were the name given to these devices. If these are slot machines, why are they called "bandits?" They should be referred to as single-armed slot machines.

These slot machines were designed to steal your money, which is why they are known as bandits. That may sound absurd, but it explains why they are known as bandits.

Multi-armed bandit examples

Choosing which news articles to show a visitor on a news website is an example of a multi-armed bandit problem that occurs in the real world. Without visitor information, all click results are unknown. What articles will receive the most clicks is the first query. And what sequence should they be in? The website wants to increase engagement, but they have a lot of content to choose from and don't have the data they need to pursue a particular strategy.

The news website faces a similar challenge when deciding which advertisements to show its users. They want to increase advertising revenue in this situation, but it's possible that they don't know enough about the visitor to pursue a particular advertising strategy. They frequently have a huge selection of advertisements to choose from, which is a problem similar to that with news articles. Which advertisements will bring in the most money for their news site?

The website must decide on several options, each with an unknowable outcome and "payout."

Solution

As in any AI setting, your objective is to accumulate the most rewards during each play session. Consider placing a total bet of $1,000, which would entail pulling the arm of any of these five slot machines 1,000 times, each time wagering $1\. What should your strategy be to ensure that you leave the casino with the most money possible after playing 1,000 hands?

Determine which of these five slot machines has the highest possibility of awarding you a 1 prize in the fewest possible plays as the first part of your approach. In other words, you need to identify the slot machine with the highest success rate as soon as possible. Once you've figured it out, you must keep spinning the reels on that top slot machine.

Finding the most profitable slot machine is not difficult; one easy technique would be to play 100 times on each of these five machines before comparing the results to see which one paid you the most cash. According to statistics, this increases your likelihood of discovering the most generous slot machine.

Finding the best slot machine with the fewest trials is the trickiest part. Your initial AI model is helpful in this situation.

The Thompson Sampling model

Using this randomized probability matching approach, the number of pulls for a specific lever should match its real likelihood of being the best lever.

You will immediately construct this model. You will construct a straightforward application of this method immediately and will be shown the underlying theory later.

Let's begin straight away!

As previously stated, our issue is identifying the slot machine with the greatest chance of paying out among a variety. To play 100 games on each slot machine and then determine which one has the highest winning percentage would not be the best course of action. Thompson Sampling is a technique that offers a superior resolution.

I won't delve too deeply into the underlying theory because we'll discuss it later. For the time being, it is sufficient to note that Thompson Sampling uses the Beta distribution function, which accepts two arguments (distributions will be discussed further in this chapter). Let's assume for the purpose of simplicity that our slot machine is better the higher the first argument is and worse the higher the second argument is.

If we want to start this, we will first create a function defined as:

κ = β (a, b)

where

- x is a random choice from the Beta distribution

- β – represents the Beta function

- a – the first parameter

- b – the second parameter

We will talk more about this later.

Let’s code

NumPy is the only library you'll need. When working with multi-dimensional arrays and lists in general, this library is very helpful. It will be simpler to use if you give it the industry standard abbreviation, np.

We must now comprehend something crucial. You are developing a simulation whose objective is to replicate actual circumstances. In actuality, each slot machine offers us a chance to win, though some have a higher chance than others. Therefore, you must follow the same procedure when simulating this environment. But remember that our AI won't be aware of these predetermined winning percentages.

It cannot simply read them and determine the best machine based on these rates.

So, we will create a list. This list will be the chances of winning in a bandit casino. Create a list called conversionRates.

conversionRates = [0.15, 0.04, 0.13, 0.11, 0.05]

N = 10000

d = len(conversionRates)

We have placed a conversion rate (in percentage) for the five slot machines in this list. For instance, the first slot machine has a 15% of winning.

Then you produce N samples in total. Keeping in mind that you are running a simulation, you must have a predefined dataset that indicates whether you won or lost while playing. You also include a variable, d, representing the number of slot machines in your conversion rates list. Because the code would otherwise be more complicated and difficult to read, it is advantageous to use short variable names like that.

What will you do next? Since you are performing a simulation, each slot machine's wins and losses for each sample must be predetermined. You should try to achieve this on your own. You must own a set that will inform you whether you have won money playing a specific slot machine at any given time. The following line of code has the solution.

A = np.zeros((N, d))

for x in range(N):

    for y in range(d):

        if np.random.rand() < conversionRates[y]:

            A[x][y] = 1

We first create a 2d array of size N * d, filled with zeros, in the first line. This indicates that an array with N (in this case, 10,000) rows and d (in this case, 5) columns has been formed. You then traverse through each row in that 2D array, A, using a for loop. You iterate through each column in that row in a nested for loop. Line 5 of the preceding code snippet checks whether a random float number from the range (0,1) is smaller than the conversion rate for each slot machine (each column) for the corresponding slot machine.

It's the same as playing the slot machine since the likelihood of getting any float number from this range, where x is likewise in the range (0,1), is equal to x. For instance, if d = 0.15, there are 15 occasions out of 100 where a float value is less than 0.15, giving slot machine 1 a 15% probability of yielding a big prize. In other words, if the random float is lower, playing this specific machine at this specific timestep will result in a victory.

To be clear, if one of the N samples from your dataset A had the following characteristics: [0, 1, 0, 0, 1], you would win at that time by playing slot machine numbers 2 or 5.

The next step is to make two arrays, one for each slot machine, that will count how many times you have lost and won:

nPosReward = np.zeros(d)

nNegReward = np.zeros(d)

We create them and give them the names nPosReward (wins) and nNegReward (loss).

You may begin coding some Thompson Sampling since you have created a simulation set and these two counters. Remember that the theory and another illustration will be discussed later.

Start a for loop that will go over each sample in our dataset and select the optimal slot machine afterward. Create just two variables at first: selected, which will tell you which slot machine was picked, and maxRandom, which you'll use to determine which slot machine's Beta distribution prediction is the highest overall:

for a in range(N):

    selected = 0

    maxRandom = 0

You can now explore Thompson Sampling's heart. Inferring at random from our Beta distribution, you'll search all of your slot machines for the greatest value.

Use the NumPy method np.random.beta(a,b), which returns this random assumption. Knowing that, try to determine the best machine and the highest guess on your own! We haven't discussed the theory yet, so it's completely fine if you mess up, and I'll give you the solution. Good fortune!

I'm assuming you've tried it. Here is my response, whether it has worked out for you or not:

for y in range(d):

    randomBeta = np.random.beta(nPosReward[y] + 1, nNegReward[y] + 1)

    if randomBeta > maxRandom:

        maxRandom = randomBeta

        selected = y

Nothing is missing; this is all the code required to complete the task. To go over each slot machine and determine the best one, you design a for loop. You select a random draw, named randomBeta, from the Beta distribution and check to see if it is more than maxRandom for each slot machine with index y (keep in mind that you are still in the larger for loop with index I

If so, you set the selected to be equal to the index of this new highest-guess slot machine y and reassign maxRandom to be equal to randomBeta. The amount of wins and losses we have experienced on the particular slot machine is what the a and b arguments of the Beta function represent in this situation. Keep in mind that the stronger the first argument, the better and higher our random estimate will be; the stronger the second argument, the weaker and lower our random guess.

What should you do now that you've chosen the finest slot machine?

If you've won or lost, you must adjust your nPosReward or nNegReward accordingly. With the help of this code, we can do the following:

if A[x][selected] == 1:

    nPosReward[selected] += 1

else:

    nNegReward[selected] += 1

You can see how the A array you previously constructed is used in this instance. You have won this round if there is a 1 in the appropriate location in your A array. If you succeed, add 1 to the index in nPosReward that corresponds to the chosen machine. However, if you lose, you change nNegReward by adding 1 to that index. It is obvious that if you succeed the following time, your random estimate from the machine's Beta distribution will be greater, and if you fail, it will be lower.

This code already functions, but it would be beneficial to add a few lines of code to show which slot machine your code rates as the best:

nSelected = nPosReward + nNegReward

for x in range(d):

    print('Machine ' + str(x + 1) + ' was selected ' + str(nSelected[x]) + ' times')

    print('Conclusion: Best machine is ' + str(np.argmax(nSelected) + 1))

![](Images/image00178.gif)

As you can see, your algorithm determined that machine No. 1 is the best rather quickly. It took almost 2,000 rounds to complete (2,000 samples in your A set).

How it works

For this type of issue, Thompson Sampling is by far the best model; towards the conclusion of this chapter, you'll see a comparison with another approach. How does it perform its magic? Naturally, playing each of the five slot machines individually is the first step we take when trying to identify the greatest machine. So let's begin:

Round 1: We engage in a game on the first slot machine's arm. Say we receive 0 as our compensation.

Round 2: We engage in a game on the second slot machine's arm. Say we receive Reward Number 1.

Round 3: We engage in a game on the third slot machine arm. Say we receive 0 as our compensation.

Round 4: We engage in a game on the fourth slot machine arm. Say we receive 0 as our compensation.

Round 5: We engage in a game on the fifth slot machine arm. Say we receive Reward Number 1.

Now, why do you believe we have to make this decision? This was merely done to gather some preliminary data from each of the slot machines. Future rounds will require this information.

Things are starting to get interesting now. What will we do in round six? How will we play the arm?

We must review the events of the first five rounds, I suppose. We introduce two new variables for each slot machine, one that counts the instances when the machine returned a 0 reward and the other one that counts the instances when the machine returned a 1 reward.

That was the simple part. We've created every variable our AI needs. Now, the challenging math will come.

Distribution

We will explain distributions in mathematics as the next stage in our AI journey. I won't use the overly formal definitions you find in math books; instead, I'll use simple phrases of my own to explain this. I want to be sure that everyone is clear. Here it is: a variable's distribution is a function that will tell you the likelihood that the variable will take each potential value in its range of possible values.

Let's use another illustration to explain this concept. A distribution example can be seen in the graph above. Now, keep in mind that I specified two measures in the definition I provided you: "the possible ranges for the variable's values" and "the likelihood that this variable will have that value." In any distribution, the probability that the variable will take each possible value is shown on the y-axis, and the variable's possible range of values is shown on the x-axis.

If this isn't quite obvious, don't worry. In order to broaden our example, let's imagine that this variable on the previous graph represents the average annual pay of people in a particular nation.

The range of yearly incomes from the lowest salary to the maximum wage, let's say from 15,000 dollars to 150,000 dollars, would be represented on the x-axis. The likelihood that someone would get that income would be shown on the y-axis.

It ought to make more sense now. The low slope of the curve for low salaries indicates that there is little chance that an individual will make a salary of about $15,000.

The probabilities of people's wages then rise up to the middle of the x-axis, shown by the symbol, which represents the average of the salaries. Let's assume that is equivalent to $45,000\. Because most people in a given country make somewhere in the range of $45,000 per year, we intuitively grasp that the probability that an individual will earn that much is the highest. And for this reason, this wage has the highest distribution in the graph.

A Beta distribution also has a mean value that is determined by:

![](Images/image00179.gif)

![](Images/image00180.jpeg)

The probability of people that earn such salaries will decrease as we go above an annual salary of 45,000 dollars because fewer people will be earning such salaries. This trend will continue until we surpass a yearly salary of 150,000 dollars because very few people earn that much, resulting in a probability that is very close to zero.

Okay, it was an intuitive explanation of the distribution. You need to be aware that there are numerous distributions, including beta distributions, normal distributions, and many more. Gaussian distributions, for example, have a mean of 0 and a variance of 1.

The AI we developed to address our bandit problem is fundamentally based on the Beta distribution. Here are some examples of beta distributions:

![](Images/image00181.jpeg)

To be sure you comprehend how distributions function, let's practice.

Let's imagine that these three distributions represent the salary distributions in the three distinct countries that these distributions relate to. Which nation offers the greatest wages?

Obviously, the green one! In this nation, there is a favorable probability that the greatest earnings will be earned (remember, the salaries are on the x-axis, and the probabilities are on the y-axis).

Just a brief check to see if you were with me. Nevertheless, you must be aware of the two factors and how they affect the distribution, even if you don't remember the precise formula for a Beta distribution. Remember that this was already mentioned when we practiced solving the problem; it is now discussed in great detail.

Once more designating these two factors as a and b, we may use the following to designate the Beta distribution:

![](Images/image00182.jpeg)

What just happened? Why did x appear? Don't worry; we will make everything clear. In the formula above, y is the probability, the only function of x is the salary, and a and b are the two parameters always present in a beta distribution.

Again, you don't need to be familiar with the function's exact definition; instead, focus on remembering how its curve appears in the previous graph.

However, the function of the two parameters, a and b, is crucial for you to comprehend right now. The two things you need to understand and mentally picture are as follows:

1\. When two Beta distributions with the same parameter b are compared, the distribution with the bigger parameter a will be moved to the right.

2\. When two Beta distributions with the same parameter are compared, the one with a bigger parameter b will have a greater leftward shift.

All done! That is sufficient information to grasp intuitively how our AI will approach the Bandit challenge. Put another way, the higher the parameter a, the more the Beta distribution will shift to the right. The larger the parameter b, the more the Beta distribution will shift to the left.

You are now prepared to address the bandit issue. But first, allow me to pose a query that might help you grasp magic more quickly than this book can.

Which slot machine would you pick to bet your $1,000 on if the x-axis instead showed the success rates of the casino machines and the three Beta distributions each represented a different machine?

The yellow one is what you would pick!

Of course! Given that the distribution is most pushed to the right, there are favorable odds that it will have the highest conversion rates.

This was already covered in the chapter's earlier code part. I also mentioned that the better the slot machine, the higher the first parameter should be. In fact, the Beta distribution will be pushed closer to the right, increasing the likelihood that we will win on this particular slot machine. Additionally, as the second parameter increases, the slot machine becomes worse and the Beta distribution shifts to the left, decreasing our chances of winning on this machine.

And now, before we address the bandit issue, another query. If the five slot machines are connected to the following five Beta distributions of success rates, try to respond to the following question while keeping in mind that you have five slot machines at your disposal:

β ( ) 1,3 , β ( ) 1,5 , β ( ) 3,3 , β ( ) 5,3 , and β ( ) 5,1

Let us see the 5 slots. Which one will you choose as the one with the highest payout? The last one, obviously!

As a result of having the largest parameter a and the smallest parameter b, it is the one that is most moved to the right and, as a result, has the highest positive probabilities for conversion rates.

You are clearly prepared to grasp the wonder of AI if you are still with me. If not, read this paragraph once again. What follows Round 5 will be eventually revealed in the part after this one.

Let’s Do The Multi-Armed Bandits Problem

From this point on, we'll assign each slot machine a Beta distribution before starting each round. The slot machine numbered i (i=1,2,3,4,5) will be linked to this Beta distribution for each round:

![](Images/image00183.jpeg)

N![](Images/image00184.jpeg) (n) represents the total number of times that the slot machine number i paid out 1 reward up to round n.

N![](Images/image00185.jpeg) (n) is a count of how many times, up to round n, the slot machine number I gave a 0 reward.

Keep in mind that the Beta distribution β(a, b) shifts farther to the right the higher the parameter a. The distribution is shifted more to the left, the greater the parameter b. Since the parameter an is the number of times (plus 1) a slot machine returned a 1 up to round n, and the parameter b is the number of times (plus 1) a slot machine returned a 0 up to round n, it follows that the more often a slot machine returns a 1 (a success), the more to the right of center its distribution will be, and the more often a slot machine returns a 0 (a failure), the more to the left of center.

If you determined what a and b should be, congrats. In the practical tutorial mentioned above, we already used them; we had two arrays, nPosReward and nNegReward, which are N![](Images/image00184.jpeg) (n)  and N![](Images/image00185.jpeg) (n), respectively. Once you've grasped this, try to devise a plan of attack before I give you the answer.

Okay, the magic is about to be revealed to you. Before playing the arm in each round, we will randomly draw from the five distributions corresponding to the five slot machines.

![](Images/image00181.jpeg)

What did I mean when I said I'd randomly draw? First, keep in mind that the success rates for our bandit problem range from 0 to 1 on the x-axis. For instance, the machine returns a 1 reward (success) 25% of the time when x = 0.25\. The odds of having these success rates are still shown on the y-axis.

Let's concentrate on a single distribution, like the yellow one. How would draw at random from that distribution work? That would simply suggest that we choose an x-value at random from those where the distribution is positive, giving preference to those x-values where the probability is higher.

Say, for illustration, that x = 0.2 and y = 0.35 are the values that correspond to the purple curve's peak.

Then, if we were to choose from that yellow distribution randomly, we would have a 35% probability of selecting a success rate of 20%. To generalize this, suppose y = β yellow (x) is the function connected to the yellow distribution. If we draw at random from this distribution, we will have a β yellow (x) probability of selecting x for each success rate x on the x-axis. It means to "take a random draw from a distribution," often known as "sampling a distribution."

You now comprehend this. Therefore let's continue from where we left off. We stated that we would do a random draw from each of the five distributions, which correspond to the five slot machines, before playing the arm at every round. As a result, we get five values for the x-axis, one for each of the five slot machines. The following query is critical since it will reveal whether your understanding of the tactic is sound.

Based on the observation of these five values, which slot machine will you play, in your opinion? We are currently at the core of the plan, therefore, I really want you to take some time to respond to this question (you can also have a look at our previously written code). The sentence after this one contains the solution.

You are about to play the slot machine for which we received the highest of the five random draws, so I truly hope you attempted to figure it out on your own. Why? Because the highest success rates are correlated with the highest random draws, the highest success rates also have positive probabilities in the Beta distribution of the chosen slot machine.

We must choose the slot machine for which the Beta distribution has a positive probability around the highest success rates if we want to optimize the success rate of the machines we play (since we want to make money). That's the green distribution in the graph below.

![](Images/image00186.jpeg)

Hold on a minute. There is no rush to learning. We will take it step by step, reviewing the approach and its logic.

The Thompson Sampling in 3 Simple Steps

Here is what the AI will do once we have played the first five rounds on each of the five slot machines:

Step 1: each slot machine is represented by i (i=1,2,3,4,5), and we pick one θi (n) at random from its Beta distribution, which is

θi (n) ~ β (N![](Images/image00184.jpeg) (n) + 1, N![](Images/image00185.jpeg) (n) + 1)

where

N![](Images/image00184.jpeg) (n) represents the total number of times that the slot machine number i paid out 1 reward up to round n.

N![](Images/image00185.jpeg) (n) is a count of how many times, up to round n, the slot machine number I gave a 0 reward.

Step 2: pull the arm of the machine s (n) with the highest sampled θi (n):

s(n) = argmax (θi (n))

Step 3: update the equation (N![](Images/image00187.jpeg) (n) or the N![](Images/image00188.jpeg) (n)). This means if the slot gets a 1 reward, update N![](Images/image00187.jpeg) (n):= N![](Images/image00187.jpeg) (n) + 1; if it gets a negative reward, N![](Images/image00188.jpeg) (n):= N![](Images/image00188.jpeg) (n) + 1.

Then, until we have used all our $1,000, we repeat these three steps at each round.

This tactic, known as Thompson Sampling, is a straightforward but effective representation of the Reinforcement Learning subfield of AI.

Intuition

You should have the following intuition about why and how this operates (try to remember it or see it on the diagram):

Each slot machine's Beta distribution is unique. The slot machine's beta distribution will gradually move to the right over the course of the rounds. In contrast, the beta distributions of the strategies with lower conversion rates will gradually move to the left (Steps 1 and 3).

As a result, Step 2 will lead to an increase in the selection of the slot machine with the highest conversion rate.

And presto! Congratulations! You've just made a significant advancement in your quest by learning about a potent AI model. Thompson Sampling will be applied to another real-life model in later parts of the book, so I won't force you to go to a casino and try it out to see whether it actually works. Let me conclude this theoretical lesson by asking you a question. Recall from earlier in the book when I said that each AI we create today takes a state as an input, returns an action as an output, and receives a reward after playing the action (positive or negative). What are the input states, the actions taken, and the rewards won for this specific bandit problem? Before you continue reading, consider this.

First of all, we have the round as our input state, including whatever is assigned to these two parameters: N![](Images/image00187.jpeg) (n) and the N![](Images/image00188.jpeg) (n).

Second, we carry out the action. That is the arm we pull from the slot machine we have selected.

The last step is to collect the reward, whether 1 or 0 and repeat the process from the first step. If we get twice the money dropped in, we get the 1 reward, and if we lose the money, we get 0.

Using the effective sampling method known as Thompson Sampling, you may quickly determine which of several unknown conversion rates is the highest. The multi-armed bandit issue, which traditionally consists of multiple slot machines with various conversion rates for good outcomes, is always applied in the same frame. We saw how this AI handles the issue more effectively and quickly than conventional approaches.

In the following chapter, we'll conduct a thorough practical exercise to see how the multi-armed bandit framework can represent an online advertising challenge for businesses and how Thompson Sampling may contribute a lot of value.

Chapter 5 – The Use Of AI In Sales and Advertising

It's time to start coding, put your new knowledge to use, and refine your AI abilities! The moment has come to put Thompson Sampling into practice in order to address a real-world issue, namely increasing the sales of an online store.

You'll take action in this practical exercise and create the AI to address the issue. Staying engaged in this chapter is crucial because it will allow you to learn by doing, which is the most successful method of learning; as the saying goes, "practice makes perfect." To put it another way, I want you to come out on top in this AI adventure.

The Issue

There is this e-commerce retailer that has millions of clients. The clients only occasionally order things from the website and deliver them to their houses. Although the company is performing well, the board of executives has chosen to implement a strategy to increase sales.

The clients can sign up for a premium plan, granting them privileges like discounts, exclusive offers, free shipping, and so on. This e-commerce company's objective is to sign up as many clients as possible for this premium plan, which is offered at a monthly cost of $200\. Let's quickly perform some calculations to provide inspiration for developing an AI to increase this company's income.

Assume this e-commerce company has 100 million clients. Now compare two strategies—one ineffective, with a conversion rate of 1%, and the other effective, with a conversion rate of 11%—for converting clients to the premium plan. If the company uses a poor strategy, the additional revenue from the premium plan memberships will total 100,000,000 x 0.01 x 200 = $200,000,000 in a year.

However, suppose the company uses the proper technique. In that case, it will generate an additional $2,200,000,000 in income from the premium plan memberships in a single year (100,000,000 x 0.11 x 200). By choosing the finest technique, the company increases its sales by 2 billion dollars.

We only had two tactics in this utopian example and knew their conversion rates. We shall encounter nine different tactics in our case study. Our AI won't know which is the best and won't have any prior knowledge of their conversion rates.

But we'll assume that each of these nine tactics has a constant conversion rate. The marketing team carefully and intelligently developed these techniques, each with the same objective: to convert as many customers as possible to the premium plan. But each of these nine tactics is unique. To entice and urge customers to sign up for the premium plan, they have a variety of forms, packages, commercials, and special offers. The marketing team has no idea which of these nine techniques will prove to be the most successful. Here is a summary of how these nine tactics differ from one another:

![](Images/image00189.jpeg)

The marketing team needs to identify the approach with the highest conversion rate as soon as possible and for the least amount of money. They know that developing and implementing the finest plan will significantly boost the company's earnings. Additionally, the marketing gurus decided against sending a direct email to their 100 million customers because doing so would be expensive and run the danger of spamming too many people. Instead, they will gently use online learning to find the optimum approach. What is a virtual classroom? A fresh strategy is implemented every time a customer browses the e-commerce website.

The customer will suddenly see a pop-up ad while using the website that urges them to sign up for the premium plan. Only one of the nine techniques will be displayed to each website visitor. The user can then decide whether or not to take action and purchase the premium plan. The technique is successful if the consumer subscribes; if not, it fails. The more clients we engage in this with, the more input we gather and the more insight we gain into the ideal course of action.

Of course, we won't calculate this manually, visually, or using basic math. Instead, we want to employ the most intelligent algorithm that can quickly determine what the ideal tactic is. For the same two reasons: first, since implementing each technique has a cost (such as from the pop-up ad); and second, because the business wants to bother as few people as possible with its advertisement.

Step 1: The environment inside a simulation

This part is interesting because it contains a vital concept that you may not easily understand. Many beginners find it difficult to comprehend why a simulation was necessary for this particular issue.

It's fantastic if you already know why we need to create a simulation; it shows that you have online learning ingrained in your mind. If not, stay with me while I patiently explain.

For clarity, let's start by describing what would actually occur in the real world: you would simply show one of the nine "call to action" pop-up ads to clients browsing the website, one at a time.

You would have to ask each customer individually whether or not they subscribe to the premium plan. Therefore, you would have to do it one customer at a time, customer after customer. If the client complies, they will receive 1\. If not, there is no reward. According to this:

Round 1: We show Customer 1 Ad 1 of Strategy 1 and assess whether or not Customer 1 decides to subscribe. If yes, we receive a 1 reward; if no, we receive a 0 reward. Following our reward collection, we move on to the following customer (next round).

Round 2: We show Customer 2 (a new customer) Ad 2 of Strategy 2 and observe whether Customer 2 decides to subscribe. If yes, we receive a 1 reward; if no, we receive a 0 reward. Following our reward collection, we move on to the following customer (next round).

We do the same thing until we reach exhaust all nine strategies.

In round nine, we show Customer 9—a brand-new customer—Ad 9 of Strategy 9 and see if she decides to subscribe. If yes, we receive a 1 reward; if no, we receive a 0 reward. Following our reward collection, we move on to the following customer (next round).

Next step: In this stage, the Thompson Sampling is finally activated! We employ Thompson Sampling AI to determine which ad strategy will persuade the most people to subscribe to the premium plan. You only have one job!

A new customer, Customer 10, is shown with one of the nine commercials by the AI (powered by Thompson Sampling), who then monitors to see if the customer decides to subscribe.

If yes, we receive a 1 reward; if no, we receive a 0 reward. Following our reward collection, we move on to the following customer (next round).

Round 11: The AI (powered by Thompson Sampling) chooses one of the nine ads to show to a new client, let's say Client 11, and then checks to see if the client decides to subscribe. If yes, we receive a 1 reward; if no, we receive a 0 reward. Following our reward collection, we move on to the following customer (next round).

That is how we go until we reach out to all the customers with all the 9 strategies round by round. You get the message. At least until the AI discovers the perfect advertisement—the one with the highest conversion rate—this goes on and on for hundreds of rounds.

Let us explain this with an illustration: If you look at the Thompson Sampling algorithm, it only requires the number of times each ad earned a 1 reward in the prior rounds and the number of times each ad received a 0 reward in the prior rounds in each round, therefore we don't need anything more. Finally, and most importantly, Thompson Sampling does not absolutely require knowledge about the conversion rates of the commercials in order to determine which ad is the best.

However, we will need to assign a conversion rate to each of these ads to replicate this application. Simply said, if we don't do this, we won't be able to confirm that Thompson Sampling actually found the greatest advertisement. This is merely to make that the AI is functional.

Let us assume that you have started and run all the thousands of tests to get the conversion rates of each of the nine strategies. We will just assume random numbers here to explain how it will work in real life:

| Strategy | Conversion Rate |
| 1 | 0.05 |
| 2 | 0.12 |
| 3 | 0.20 |
| 4 | 0.16 |
| 5 | 0.03 |
| 6 | 0.01 |
| 7 | 0.07 |
| 8 | 0.09 |
| 9 | 0.02 |

Now, we are aware of the technique with the highest conversion rate in advance: Number 3\. But Thompson Sampling is unaware of this. If you pay close attention, you can notice that Thompson Sampling never uses the conversion rates when executing its algorithm through the rounds. As we run the prior rounds, it is only aware of the total number of wins (subscriptions) and losses (no subscriptions).

Last but not least, kindly remember that in a real-life scenario, we would not be aware of what these conversion rates may be. We only have them in mind for this simulation so that we can verify at the conclusion that our AI was successful in determining the best strategy, which in this case is Strategy 3.

Run The Simulation

Let's first review the environment's many elements (state, action, and reward):

1\. The state is merely a particular client to whom we apply a strategy and display an advertisement for that strategy.

2\. The strategy chosen to be used on the customer is action.

3\. If the customer purchases the premium plan, the reward is 1, and if not, it is 0.

Let's assume that this online retailer wishes to test its best strategy on 10,000 clients before making a decision. Why were 10,000 chosen? Since the sample size is large enough in terms of statistics to adequately represent the entire client base. So, depending on the adverts' previously established conversion rates, how will we mimic the response of 10,000 customers? We are left with no alternative but to use an Excel or Google Sheets spreadsheet to model how the 10,000 clients would react to each of the 9 advertising. This is the method we'll use; it's a fairly clever approach.

A matrix with 10,000 rows and 9 columns will be made. Each column will represent a certain strategy from 1 - 9, and each row will represent a consumer for the 10,000 customers.

Depending on whether each of these 10,000 clients would respond favorably (subscribe) or unfavorably (no subscribe) to each of the 9 tactics, we will enter a reward of 1 or 0 in the corresponding cells of this matrix. The "very nice trick" is used in this situation. Here is what we do in order to mimic how these 10,000 clients would respond to the 9 ads while taking into account their conversion rates:

We choose a random number between 0 and 1 for each customer (row) and each approach (column) in the table. The reward is 1 if this random number is less than the strategy's conversion rate. The reward is zero if this random number is greater than the strategy's conversion rate. How does that function? Because if we do that, there is a constant p% probability that we will receive a 1, where p is the conversion rate of the approach used to reach that consumer.

Take Strategy 4, for instance, which has a conversion rate of 0.16\. We assign a random value between 0 and 1 to each consumer. The odds of that random number falling between 0 and 0.16 are 16%, and the odds of falling between 0.16 and 1 are (100 - 16) = 84%. We have an 84% chance of obtaining a zero and a 16% chance of getting a 1, respectively, because we get a 1 when our random number is between 0 and 0.16 and a 0 when it is between 0.16 and 1.

That precisely simulates that when Strategy 4 is applied to a consumer, that customer will have a 16% chance of subscribing to the premium plan, which exactly translates to receiving a reward of 1.

I hope the trick appeals to you. It's a fairly traditional concept, but AI uses it frequently, so it's crucial that you are aware of it.

The AI Intuition

Every strategy has a unique Beta distribution. The highest conversion rate strategy's beta distribution will gradually move to the right across the rounds, while the lesser conversion rate strategies' beta distributions will gradually move to the left. As a result, in Step 2, the approach with the best conversion rate will be chosen more frequently. To help you grasp this, below is a graph showing the three Beta distributions of the three strategies:

![](Images/image00186.jpeg)

After taking a step back and brushing up, I believe you are now prepared for implementation. In the following part, you'll put all that theory into action—or, in programming terms, into code.

Implementation

We need three different libraries: You will construct the environment matrix using NumPy, plot the histogram using matplotlib.pyplot, and create the random numbers required for the experiment using random.

Type in the following code to import the needed libraries:

import numpy as np

import matplotlib.pyplot as plt

import random

Next, establish the parameters for the range of clients and advertising strategies:

N = 10000

d = 9

Then, construct the environment matrix for the simulation, which should have 10,000 rows for customers and 9 columns for tactics. At the beginning of each round, you draw a number at random, between 0 and 1, for each strategy. The reward will be 1 if this random number is less than the strategy's conversion rate. If not, it will be 0\. The code refers to the environment matrix as X.

conversion_rates = [0.05,0.12,0.20,0.16,0.03,0.01,0.07,0.09,0.02]

X = np.array(np.zeros([N,d]))

for  i  in  range(N):

 for  j  in  range(d):

 if  np.random.rand() <= conversion_rates[j]:

 X[i,j] = 1

You can begin implementing the AI now that the environment is prepared. Introduce and initialize the variables you'll need for the implementation as a first step in doing this:

1\. strategies selected rs: A list of the tactics that the Random Selection algorithm chose over the course of the rounds that start out as an empty list.

2\. strategies selected ts: A list containing the tactics that the Thompson Sampling AI model has chosen during the rounds. Make it start out as an empty list.

3\. total rewards rs: The overall reward that the Random Selection method has accumulated across the rounds.

4\. total rewards ts: The overall reward accumulated by the Thompson Sampling AI model over the rounds. Initialize it to 0\. Set the initials as 0\.

5\. number of rewards 1: A list of 9 elements containing the number of times each approach was awarded a single reward. Give it a starting value of nine zeros.

6\. the number of rewards 0: A list of 9 entries containing the number of times each strategy received a 0 reward for that approach. Give it a starting value of nine zeros.

strategies_selected_rs = []

strategies_selected_ts = []

total_reward_rs = 0

total_reward_ts = 0

numbers_of_rewards_1 = [0] * d

numbers_of_rewards_0 = [0] * d

The for loop that iterates across the 10,000 rows (i.e., the users) of this environment matrix must then be started. You will receive two different choices for the deployed strategy at each round: one from the Random Selection algorithm and one from Thompson Sampling.

In each round, the Random Selection algorithm just chooses a random strategy, so let's start there.

for  n  in  range(0, N):

 strategy_rs = random.randrange(d)

 strategies_selected_rs.append(strategy_rs)

 reward_rs = X[n, strategy_rs]

 total_reward_rs = total_reward_rs + reward_rs

The next step is to implement Thompson Sampling by precisely following Steps 1, 2, and 3\. Before coding the next section, I advise going over these instructions one more. Also, code without consulting my answer beforehand. The best approach to advance is to practice until you are perfect. You already have similar code in the previous chapter, so you have everything you need to code this. Here is the answer.

Implement Thompson Sampling gradually, beginning with the first step.

The first step is to choose a random number from the Beta distribution of each of the 9 strategies. We need a second for loop that iterates the 9 strategies.

The random library you loaded at the beginning has the betavariate() function, which is used to create the random draws from the Beta distributions.

 strategy_ts = 0

 max_random = 0

 for  i  in  range(0, d):

 random_beta = random.betavariate(numbers_of_rewards_1[i] + 1, numbers_of_rewards_0[i] + 1)

Next, we want to write the code to choose the strategy with the highest positive rewards:

Step 2 is implemented by remaining in the second for loop, which iterates the nine strategies, and employing a straightforward hack with an if condition to get the largest θi(n).

The secret is that if you find a random draw (random beta) when iterating the strategies greater than the maximum of the random draws you have so far obtained (max random), then that maximum becomes equal to that higher random draw.

strategy_ts = 0

 max_random = 0

 for  i  in  range(0, d):

 random_beta = random.betavariate(numbers_of_rewards_1[i] + 1, numbers_of_rewards_0[i] + 1)

 if  random_beta > max_random:

 max_random = random_beta

 strategy_ts = i

 reward_ts = X[n, strategy_ts]

Now to step 3, where you have to update the values of the N![](Images/image00187.jpeg) (n) and the N![](Images/image00188.jpeg) (n) parameters.

strategy_ts = 0

 max_random = 0

 for  i  in  range(0, d):

 random_beta = random.betavariate(numbers_of_rewards_1[i] + 1, numbers_of_rewards_0[i] + 1)

 if  random_beta > max_random:

 max_random = random_beta

 strategy_ts = i

 reward_ts = X[n, strategy_ts]

 if  reward_ts == 1:

 numbers_of_rewards_1[strategy_ts] = numbers_of_rewards_1[strategy_ts] + 1

 else:

 numbers_of_rewards_0[strategy_ts] = numbers_of_rewards_0[strategy_ts] + 1

 strategies_selected_ts.append(strategy_ts)

 total_reward_ts = total_reward_ts + reward_ts

Next, calculate the final score, which represents Thompson Sampling's relative return compared to our benchmark, which is Random Selection:

relative_return = (total_reward_ts - total_reward_rs) / total_reward_rs * 100

print("Relative Return: {:.0f} %".format(relative_return))

I achieved a 124% final relative return by running this code. In other words, Thompson Sampling nearly doubled my Random Selection benchmark's performance.

Finally, you can construct a histogram of the chosen number to verify that Strategy 2 (at index 1), which has the highest conversion rate, was the one chosen most frequently. Use the hist() function from the matplotlib library to accomplish this.

plt.hist(strategies_selected_ts)

plt.title('Histogram of Selections')

plt.xlabel('Strategy')

plt.ylabel('Number of times the strategy was selected')

plt.show()

![](Images/image00190.jpeg)

Here is the complete code:

import  numpy  as  np

import  matplotlib.pyplot  as  plt

import  random

N = 10000

d = 9

conversion_rates = [0.05,0.12,0.20,0.16,0.03,0.01,0.07,0.09,0.02]

X = np.array(np.zeros([N,d]))

for  i  in  range(N):

 for  j  in  range(d):

 if  np.random.rand() <= conversion_rates[j]:

 X[i,j] = 1

strategies_selected_rs = []

strategies_selected_ts = []

total_reward_rs = 0

total_reward_ts = 0

numbers_of_rewards_1 = [0] * d

numbers_of_rewards_0 = [0] * d

for  n  in  range(0, N):

 strategy_rs = random.randrange(d)

 strategies_selected_rs.append(strategy_rs)

 reward_rs = X[n, strategy_rs]

 total_reward_rs = total_reward_rs + reward_rs

 strategy_ts = 0

 max_random = 0

 for  i  in  range(0, d):

 random_beta = random.betavariate(numbers_of_rewards_1[i] + 1, numbers_of_rewards_0[i] + 1)

 if  random_beta > max_random:

 max_random = random_beta

 strategy_ts = i

 reward_ts = X[n, strategy_ts]

 if  reward_ts == 1:

 numbers_of_rewards_1[strategy_ts] = numbers_of_rewards_1[strategy_ts] + 1

 else:

 numbers_of_rewards_0[strategy_ts] = numbers_of_rewards_0[strategy_ts] + 1

 strategies_selected_ts.append(strategy_ts)

 total_reward_ts = total_reward_ts + reward_ts

relative_return = (total_reward_ts - total_reward_rs) / total_reward_rs * 100

print("Relative Return: {:.0f} %".format(relative_return))

plt.hist(strategies_selected_ts)

plt.title('Histogram of Selections')

plt.xlabel('Strategy')

plt.ylabel('Number of times the strategy was selected')

plt.show()

Chapter 6 – Q Learning

The concept we're about to examine is at the core of many AIs created today, including robotics, autonomous vehicles, and even AI gamers. At the heart of each model is Q-learning.

Q-Learning is one example of a reinforcement learning algorithm in which the algorithm learns a principle instructing an agent to execute a particular action in a particular situation. The Q-Learning algorithm uses the Markov Decision Process (MDP) to determine the best strategy for maximizing the single reward from the initial received state to the next consecutive state, resulting in the largest net total reward by performing an appropriate action.

A fairly well-known example of AI that has learned to play video games on its own is Deepmind. The company made headlines when Deepmind's AlphaGo software beat the South Korean champion in 2016\. Atari games like Breakout, Pong, and Space Invaders were among the numerous successful attempts to create bots in the past.

The AI agents adhere to the Reinforcement Learning machine learning paradigm of Q Learning.

An Overview Of Q Learning

Q-learning is an off-policy reinforcement learning technique where the AI agent checks out the state and input and chooses the appropriate course of action. The agent will choose what to do next based on its location in the surroundings.

The model's goal is to determine the optimum course of action given the situation as it is. In order to accomplish this, it might devise its own set of rules or deviate from the prescribed course of action. This indicates that there is no real need for a policy, which is why it is referred to as an off-policy.

Model-free refers to using predictions about the environment's anticipated response by the agent to make decisions. Instead of using a rewards system to encourage learning, it relies on trial and error.

A recommendation system for advertisements is an illustration of Q-learning. The advertisements you see in a typical ad suggestion system are determined by your past purchases or websites you may have visited. In the event that you have already purchased a TV, various brands of TVs will be suggested.

Terms in Q-Learning

State: This is the agent's current position in the environment.

Action, A: This is what the agent will do when it is in a certain state.

Reward: The agent will receive a good or negative reward for each activity.

Episode: When the agent finishes a state.

Q-Value: Used to evaluate the effectiveness of the Action, A, for a specific state, S. Q (A, S).

Temporal Difference: This is a formula to get the value of the current state and action and the prior state and action to determine the Q-Value.

The Bellman Equation

The Bellman Equation is used to evaluate a state and determine how advantageous it is to be in or take that condition. We shall receive the maximum optimal value in the ideal state.

Our agent's primary objective in this maze, which serves as his environment, is to get to the crown state, which will earn him a good reward (+1), and to stay away from the fire state, which will result in a failure (-1), which will earn him a bad reward.

![](Images/image00191.jpeg)

The formula is provided below. It finds the next state of our agent by using the current state, the reward connected to that state, the maximum anticipated reward, and a discount rate that gauges its significance to the current state. The learning rate controls how quickly or slowly the model will pick up new information.

We will initially give our agent some time to scout out its surroundings and determine how to get there. Once it has arrived at its destination, it will retrace its steps back to where it began, marking all values that eventually go there.

The agent won't encounter any issues up until we alter its starting position since it won't be able to navigate to the trophy state because all of the states have values of 1. Therefore, we should apply Bellman Equation to solve this problem:

V(s)=maxa(R(s,a)+ γV(s’))

In this equation, V(s) stands for the value of being in a particular state. The value for being in the subsequent state that we will reach after performing action an is V(s'). R(s, a) denotes the reward we receive for acting in state s. Since we have various options, we use maximal because our agent seeks to be in the best possible state. The discount factor, as previously mentioned, is. The Bellman equation in a deterministic setting is represented by this. In a stochastic or non-deterministic context, it will be slightly different.

The term "max" refers to the action that, given all possible options, the agent may do in a given situation and that, if repeated again, would result in the payoff.

For instance:

Because it is a wall, the state left to the fire state (V = 0.9) can only move up, down, and right (not accessible). The UP action has the highest value for that condition out of all the available options.

Since both options lead to the prize with the same amount of steps, our agent's present beginning state allows him to select any random action, whether it be up or right.

With the exception of the trophy and the fire state (V = 0), which do not have values because they are at the end of the maze, our agent will determine the value of each step using the Bellman equation.

Therefore, after creating such a plan, our agent can easily achieve its objective by just adhering to the increasing values.

Q-Learning in Python

Find the quickest route between two points by using Q-Learning. We have a collection of nodes, and we want the model to automatically determine the shortest path between them. We begin by bringing in the required modules:

Import numpy as np

Next, we define the possible actions for the agent. Create a new variable for that:

import  numpy  as  np

action = [0,1,2,3,4,5,6,7,8]

We have given the AI agent 9 possible actions to be taken. Now, we must create an array of rewards for each action.

rewards = np.array([[0,1,0,0,0,0,0,0,0],

            [1,0,1,0,1,0,0,0,0],

            [0,1,0,0,0,1,0,0,0],

            [0,0,0,0,0,0,1,0,0],

            [0,1,0,0,0,0,0,1,0],

            [0,0,1,0,0,0,0,0,0],

            [0,0,0,1,0,0,0,1,0],

            [0,0,0,0,1,0,1,0,1],

            [0,0,0,0,0,0,0,1,0]])

We create our environment by mapping each state to a specific place and determining the reduction factor and learning rate:

state_to_location = dict((state,location) for  location,state  in location_to_state.items())

gamma = 0.75

alpha = 0.9

The dictionary of states that is mapped to the indices and array of actions is then defined.

location_to_state = {'A': 0,

                     'B': 1,

                     'C': 2,

                     'D': 3,

                     'E': 4,

                     'F': 5,

                     'G': 6,

                     'H': 7,

                     'I': 8,

                     'J': 9,

                     }

Next, define the class agent and set its attributes:

state_to_location = dict((state,location) for  location,state  in location_to_state.items())

gamma = 0.75

beta = 0.9

class  QAgent():

    def__init__(self,beta,gamma,location_to_state,action,reward,state_to_location,Q):

 self.gamma = gamma

 self.beta = beta

 self.locaton_to_state = location_to_state

 self.actions = actions

 self.rewards = rewards

 self.state_to_location = state_to_location

 self.Q = Q

Then, we create its functions. The first function we must create is training, which will accustom the robot to its environment.

def  training(self, start  location, end location, iterations):

 rewards_new = np.copy(self.rewards)

 ending_state = self.location_to_state[end_location]

 rewards_new[ending_state, ending_state] = 999

 for  i  in  range(iterations):

 current_state = np.random.randint(0,9)

 playable_actions = []

 for  j  in  range(9):

 if  rewards_new[current_state, j] > 0:

 playable_actions.append(j

 next_state = np.random.choice(playable_actions)

 TD = rewards_new[current_state,next_state] + \

 self.gamma * self.Q[next_state, np.argmax(self.Q[next_state,])] - self.Q[current_state,next_state]

 self.Q[current_state,next_state] += self.beta * TD

route = [start_location]

next_location = start_location

self.get_optimal_route(start_location, end_location, next_location, route, self.Q)

The next we want to do is to define a new function for the agent to pick the best route for the next state.

 next_state = np.random.choice(playable_actions)

 TD = rewards_new[current_state, next_state] + gamma * Q[next_state, np.argmax(Q[next_state,])] - Q[current_state, next_state]

 Q[current_state, next_state] = Q[current_state, next_state] + alpha * TD

 route = [starting_location]

 next_location = starting_location

 while (next_location != ending_location):

 starting_state = location_to_state[starting_location]

 next_state = np.argmax(Q[starting_state,])

 next_location = state_to_location[next_state]

 route.append(next_location)

 starting_location = next_location

 return  route

# Printing the final route

print('Route:')

route('A', 'I')

Hurray! We have successfully implemented our first Q-Learning algorithm in Python. Try using the same Q-Learning algorithm to solve more difficult real-world situations to produce a spectacular response to the challenges the market is seeking.

Chapter 7 – Tensor Flow & Keras

Tensorflow acquired a sizable following over time and rose to become one of the most popular machine learning frameworks. The framework has been successfully adopted by Google into the popular data science languages Python, Java, C++, and JavaScript. According to respondents, TensorFlow and Python are the most frequently cited tool pairing in the community. This helped us get to the point where the technology was ready to "cross the chasm" and be used more easily. That is unquestionably one of the key objectives of TensorFlow 2.0, a new version. Let's go back to the beginning to learn more about this technique, though.

In general, multi-dimensional matrices, or tensors, can be used to abstract many machine learning and deep learning principles. Tensors are geometric objects in mathematics that represent the linear relationships between other geometric things. Tensors can be thought of as multidimensional data arrays or matrices, to simplify all ideas. We can efficiently and quickly apply matrix operations when we treat them as n-dimensional arrays. TensorFlow actually accomplishes that. Tensors are considered primitive units in this framework and can be used for a variety of functions. Take a look at the code below:

import  tensorflow  as  tf

const1 = tf.constant([[1,2,3], [1,2,3]]);

const2 = tf.constant([[3,4,5], [3,4,5]]);

result = tf.add(const1, const2);

print(result)

The output: tf.Tensor( [[4 6 8]  [4 6 8]], shape=(2, 3), dtype=int32)

As you can see, we have two constants defined and are adding their respective values. As a result of the addition, we received a Tensor object. We can also view the output's form and data type. You will notice that we haven't first created a session and then run this code if you are familiar with TensorFlow 1.0. One of the advantages of utilizing the new TensorFlow is this.

The Ecosystem

That example is clearly not what we need Tensorflow for more than math operations. Naturally, we want to utilize this library to develop predictors, classifiers, generative models, neural networks, and other systems. Typically, there are multiple processes involved in developing such solutions:

*   Data analysis and preprocessing
*   Creating and training the ML model, neural network, etc.
*   Model evaluation
*   Predictions

We may wish to use different machines to achieve this because training these models can be a costly and time-consuming procedure. It can take a while to train these models on the CPU, thus using GPU is always a preferable option. Tensor processing units, or TPUs, are the option that trains these models the fastest. Google first launched these back in 2016\. They are an application-specific integrated circuit (ASIC) accelerator for AI (ASIC). They are still rather pricey, though. In addition, we wish to integrate our model into other languages and deploy it to various platforms, such as the cloud and embedded systems (IoT).

When it comes to Python, we often use libraries like NumPy and pandas to analyze and manage data. Then, we use this information to incorporate it into the model we created. Data analysis is a topic unto itself, therefore, this is a little outside the purview of this post. However, TensorFlow provides several modules we can use for feature engineering and preprocessing. In addition, it offers datasets (tensorflow.datasets) that we can utilize for study in general, as well as training some of our bespoke solutions.

TensorFlow Hub is one of TensorFlow's most crucial components. There, we can use many different modules and low-level APIs. We can locate Keras, a high-level API, on top of these, let's say, fundamental components. We may say that TensorFlow 1.10.0 laid the foundation for 2.0 when Keras was included as the standard High-Level API. Prior to this, tensorflow.contrib module was utilized for this, and Keras was a distinct library. TensorFlow 1.10.0 brought us the news that Keras would soon replace the tensorflow.contrib module and be deleted in the near future. And making the API cleaner and easier to use was one of the key goals of TensorFlow 2.0\. In actuality, numerous APIs from version 1.0 have been either relocated or entirely eliminated. For instance, tf.app and tf.flags are no longer present, and some of the less popular tf.* methods have been transferred to other modules.

There are several pre-trained models in addition to this High-Level API, which we will use later in this post. These models can be tailored for your solution and were trained on a particular collection of data. Transferred learning is another name for this approach used in the creation of a machine learning solution. Because it expedites the process, transferred learning is becoming more and more popular among artificial intelligence engineers. Of course, you're free to use these already-trained models as quick fixes.

TensorFlow offers a variety of distribution choices as well, allowing us to select the platform on which we want to train our models. We shall delve into this more in the following chapters because this is determined during the framework installation. TensorFlow distributions that utilize the CPU, GPU, or TPU are available. We can finally save our model when it has been created. This paradigm can be used in more platforms and applications. We are about to enter the deployment world. Understanding that developing a model differs greatly from the rest of the application development process is crucial. These models are often created by data scientists and saved. Later, the application's business logic components will call these models.

Installing Tensorflow

 Install TensorFlow with GPU support if your machine has an NVIDIA® GPU. Although the CPU is simpler to install and configure, the GPU version is undoubtedly faster.

These instructions can be used to install TensorFlow if you're using Anaconda. You must first run the command: to construct a conda environment called "tensorflow."

conda create -n tensorflow pip python=3.10

Activate:

activate tensorflow

Finally, you must execute the code to install TensorFlow inside the environment you just constructed. Run this for the CPU version:

pip install tensorflow==2.0.0-alpha0

If you want to use the GPU version, this is the line to run:

pip install tensorflow-gpu==2.0.0-alpha0

You can also use native pip to install TensorFlow.

If you decide that you don't want to install TensorFlow at all, you now have a choice. The Google Collaboratory virtual environment, which allows us to train and create our models straight in the browser, was provided to us by some seriously fantastic guys. It's a fully cloud-based Jupyter notebook environment. The required lines of code that must be included in your Collab Jupyter Notebook are as follows:

from future import absolute_import, division, print_function, unicode_literals

!pip install -q tensorflow==2.0.0-alpha0

Well done! You have successfully installed TensorFlow. Let us talk about the next big thing.

Keras-rl API

As previously established, Keras is TensorFlow's standard High-Level API. Let's take a closer look at how this API works since we will later in this post utilize it to construct a basic neural network. For the neural network that we wish to construct, we can use a variety of layers depending on the type of challenge. In essence, Keras provides many sorts of layers that we must connect into a useful graph in order to answer our problem (tensorflow.keras.layers). When developing deep learning models, we can use this API in a variety of ways:

Using Sequential class

Using Functional API

Subclassing models

The first strategy is the most straightforward. We add levels in the desired order using the Sequential class, which serves as a placeholder for layers. This method may be the best choice if we want to construct neural networks as quickly as feasible. We can choose from a variety of Keras layer types as well. Dense is the most fundamental kind and the one we'll utilize in this article. There are numerous settings, activation choices, and other features available. For Convolutional Neural Networks, Recurrent Neural Networks, etc., the Keras API offers other sorts of layers in addition to Dense. This is outside the purview of the article. So let's look at how to create a neural network with sequential and dense data.

import tensorflow as tf

from tensorflow.keras import Sequential

from tensorflow.keras.layers import Dense

model = Sequential()

model.add(Dense(3, input_dim=2, activation='relu'))

model.add(Dense(1, activation='softmax'))

We import the Dense and Sequential first. Then, we make a single Sequential class object. The Neural Network's first layer is then added using the function add and the Dense class. The number of neurons in that layer is defined using the first argument in the Dense constructor. This layer differs from others in that input dim was used. In doing so, we expanded our network by adding an additional input layer with the number of neurons specified in the input dimparameter. Essentially, we added two levels with one single call. Two neurons make up the input layer in the first case, and three neurons make up the hidden layer in the second.

As you may have noticed, the activation parameter is another crucial element. We define the activation function for each neuron in a given layer using this parameter. We utilized the "relu" parameter in this instance to denote that the neurons in this layer will activate using the Rectifier method. Finally, we add another layer by calling the Sequential object's add method once more. One layer will be added because we are not utilizing the input dim parameter, and as it is the final layer we add to our neural network, it will also be the network's output layer.

Although similar, the functional approach is more adaptable. When creating intricate models with several operations, we might wish to use this approach because it is simple to understand. When a functional API is utilized, the network shown above looks like this:

import tensorflow as tf

from tensorflow.keras.layers import Input, Dense

input_layer = Input(shape=(2,))

model = Dense(3, activation='relu')(input_layer)

model = Dense(1, activation='softmax')(model)

Last but not least, we could use the Model sub-classing strategy. This method is preferred by those with extensive experience in software development, especially by engineers with an understanding of object-oriented design. We decide to inherit the Model class and define our own forward pass in this method. Once more, this is how the straightforward neural network that we created using earlier methods looks:

import tensorflow as tf

from tensorflow.keras import Model

from tensorflow.keras.layers import Dense

class SimpleNeuralNetwork(Model):

  def __init__(self):

    super(SimpleNeuralNetwork, self).__init__()

    self.layer1 = Dense(2, activation='relu')

    self.layer2 = Dense(3, activation='relu')

    self.outputLayer = Dense(1, activation='softmax')

  def call(self, x):

    x = self.layer1(x)

    x = self.layer2(x)

    return self.outputLayer(x)

model = SimpleNeuralNetwork()

Chapter 8 – Iris Classification Neural Network

In this chapter, we'll create a straightforward neural network that can identify the type of iris flower. We make use of the Iris Data Set for this. Along with the MNIST dataset, this data set is perhaps one of the most well-known datasets to be found in the pattern recognition literature. This dataset essentially serves as "Hello World" samples for classification issues. We can address this issue in a variety of ways, but we'll stick with a straightforward neural network. Check out our collection of articles about neural networks if you want to learn more. There, you can find details regarding the fundamental elements and modes of learning of neural networks.

Ronald Fisher initially presented the dataset in 1936\. In his article, The use of various measures in taxonomic difficulties, British statistician and botanist Ronald used this example. There are three classes in the dataset, each with 50 examples. Iris setosa, Iris virginica, and Iris versicolor are the only types of iris plants included in each class. The first class can be linearly divided into the other two, but the latter two cannot be linearly divided into one another. Every record has five characteristics:

Sepal length in cm

Sepal width in cm

Petal length in cm

Petal width in cm

Class (Iris setosa, Iris virginica, Iris versicolor)

The purpose of the neural network we'll build is to make predictions about the Iris flower's class based on other features. In other words, a neural network model that will characterize the link between attribute values and the class must be developed.

We will follow the procedures outlined in one of the earlier chapters to address this issue:

Analysis and preprocessing of the data

Building and training a model

Evaluating model

Making new predictions

Data Analysis and Preprocessing

Data analysis is a subject all on its own. We won't delve too deeply into feature engineering and analysis in this article, but we will take a look at several fundamental procedures:

Analyzing the types and nature of each feature is known as univariate analysis.

Missing Data Treatment: Finding missing data and developing a plan of action.

Comparison of features using correlation analysis.

Data Splitting - Since we only have one piece of information, we must create distinct data sets for the neural network's training and evaluation.

We may use the knowledge we learn from this analysis to make the right decisions while building the model. We import the data first:

COLUMN_NAMES = [

        'SepalLength',

        'SepalWidth',

        'PetalLength',

        'PetalWidth',

        'Species'

        ]

data = pd.read_csv('iris_dataset.csv', names=COLUMN_NAMES, header=0)

data.head()

Here is the out

![](Images/image00192.gif)

Building and Training a Model

For this categorization, a relatively simple neural network is required. Although we utilize the model sub-classing methodology, in this case, you can also test out other methods. The IrisClassifier class appears as follows:

class IrisClassifier(Model):

  def __init__(self):

    super(IrisClassifier, self).__init__()

    self.layer1 = Dense(10, activation='relu')

    self.layer2 = Dense(10, activation='relu')

    self.outputLayer = Dense(3, activation='softmax')

  def call(self, x):

    x = self.layer1(x)

    x = self.layer2(x)

    return self.outputLayer(x)

model = IrisClassifier()

model.compile(optimizer=tf.keras.optimizers.Adam(),

              loss='categorical_crossentropy',

              metrics=['accuracy'])

It is a tiny neural network with two layers and 10 neurons each. Because there are three different types of iris flowers, the last layer contains three neurons. Additionally, softmax is used for activation in the last layer. In other words, we shall receive a result in the form of likelihood. Train this neural network now. We employ the fit approach and pass provided training data for this.

model.fit(X_train, y_train, epochs=300, batch_size=10)

The number of epochs determines how long the network will take to process the entire training set. This can go on for a few minutes, with the following results:

![](Images/image00193.jpeg)

That’s how you create and train AI models. Now, let us test

Evaluation and New Predictions

The evaluation function is called to perform the testing. We provide it test data, and it makes predictions for each sample and compares them to the actual outcome:

scores = model.evaluate(X_test, y_test)

print("\nAccuracy: “ (scores[1]*100))

In our example, the accuracy was 95.56%.

Finally, to get some predictions, type in the following lines:

prediction = model.predict(X_test)

prediction1 = pd.DataFrame({'IRIS1':prediction[:,0],'IRIS2':prediction[:,1], 'IRIS3':prediction[:,2]})

prediction1.round(decimals=4).head()

We talked about a lot in this chapter. We had the opportunity to observe how the TensorFlow ecosystem functions generally and how to set them up. We also looked at some of the significant updates between versions 1.0 and 2.0\. Using Keras' high-level API, we could see how to evaluate data and construct neural networks. Finally, we applied these methods to a single problem.

Chapter 9 – Deep Q-Learning

The next AI model is excellent because it is the first AI model to truly draw inspiration from human intelligence. This book serves as both an introduction to deep learning and a crash course in artificial intelligence, so I hope you're ready to take the next thrilling step in your AI adventure.

In Q-learning, the agent learns over time to choose the optimum course of action for a specific state by taking advantage of the environment's incentives. The agent gains knowledge through a reward table in the gaming environment. To recall the benefit of the activity, a Q-value is updated by examining the reward obtained for the action taken in the current state. The Q-values are the values kept in the Q-table. Each Q-value corresponds to a state-activity pair and represents an action carried out from that state. A higher Q-value suggests greater benefits are more likely to be attained. Think of a situation where a car only has three options: pick up, drop off, and head north. The Q-value for pickup would be higher than other actions when the car is faced with a state that contains a passenger at a place. Q-values are given a random value at first. The values are updated in accordance with the following equation as the agent exposes itself to the environment and earns various rewards by carrying out various actions:

Q(state,action)←(1−α)Q(state,action)+α(reward+γmaxaQ(next state, actions))

Despite being straightforward, Q-learning is a very reliable approach for making a cheat sheet for our agent. This aids the agent in selecting the best course of action. The cheat sheet's 10,000 states and 1,000 actions per state make it too long in some situations. A table with 10 million cells will cause things to spiral out of control very soon. Therefore, it is impossible to extrapolate the Q-value of unexplored states to new states. This results in two issues:

The more states there are, the more memory is needed to save and update the table.

It would take too much time to investigate each state and build the necessary Q-table.

In deep Q-learning, the Q-value function is approximated by a neural network. The state is used as the input, and the Q-value for every action that might be taken is produced as the output. When employing deep Q-learning networks (DQNs), reinforcement learning involves the processes listed below:

The user keeps memories of prior events.

The Q-maximum network's output dictates the subsequent action.

The mean square error between the predicted Q-value and the target Q-value Q* is referred to as the loss function.

Difference between Q- Learning and Deep Q Learning

Deep Q-Learning was developed primarily to manage environments with continuous activity and states. Small and discrete environments can benefit from the simple Q-Learning method. This is due to the fact that it keeps track of a Q-table in which the rows represent specific states and the columns represent the different actions the agent might take in the environment. Q-learning can still be used in a continuous environment by discretizing the states. The Q-table grows absurdly huge and unusable if several variables have to be defined in every potential environment state. The cause is obvious: agents take longer to explore each state and update values when there are more rows and columns. As it makes use of a deep neural network to mimic the Q-table, this is not a workable approach.

Deep Q-Networks

We employ a neural network to simulate the Q-value function in deep Q-learning. The state is supplied as the input, and the output is the Q-value of every potential course of action.

What procedures are followed when employing deep Q-learning networks (DQNs) for reinforcement learning?

The user stores all of their prior knowledge in their memory.

The Q-maximum network's output dictates the subsequent action.

The loss function, in this case, is the mean squared error between the goal Q* value and the anticipated Q* value. In essence, this is a regression issue. However, as this is a reinforcement learning problem, we are unaware of the objective or actual value. Going back to the Bellman equation that was used to create the Q-value update equation, we have:

Q(St,At) ← Q(St,At) + α[Rt+1 + γmaxQ(St+1, a) - Q(St,At)]

The portion in bold text is the target. The network will update its gradient using backpropagation in order to finally converge, despite the fact that we can argue that it is anticipating its own value because R is the objective true reward.

We frequently rely on the policy or value functions when using reinforcement learning to sample behaviors. However, this is constantly evolving as we continue to understand what to examine. As we progress through the game, we learn more about the actual values of states and actions, which change the outcome.

Therefore, we attempt to learn how to map for continuously changing input and output. Then, what is the answer?

The Target Network

Since the predicted value and the goal value are calculated by the same network, there may be a significant disparity between the two. Therefore, we can employ two neural networks for learning rather than just one.

We could estimate the target using a different network. The architecture of this target network is identical to that of the function approximator, but its parameters are fixed. The parameters from the prediction network are replicated to the target network every C iteration (a hyperparameter). As a result of keeping the target function steady (for a while), training becomes more stable.

Experience Replay

We keep the agent's experiences in a database called et=(st,at,rt,st+1) to enable experience replay.

What does the preceding sentence mean? The system saves the data found for [state, action, reward, next state] - in a huge table rather than executing Q-learning on state/action pairings as they emerge during simulation or the actual experience.

Let's use an example to better grasp this.

Imagine that we are attempting to create a video game bot where each frame of the game reflects a distinct state. We could train our network by selecting a random sample of 64 frames out of the previous 100,000 frames. This would provide us a subset where there is little connection between the samples and improve sampling efficiency.

What have we learned thus far? The deep Q-learning technique that was utilized to preserve human-level performance in Atari games is made up of all of them.

The following is a list of the steps that make up a deep Q-network (DQN):

*   Our DQN will receive the game screen (states s) and process them before returning the Q-values of every action that could possibly be taken in that state.
*   Using the epsilon-greedy policy, choose a course of action. We choose a random action with probability epsilon and a maximum Q-value action with probability 1-epsilon, such as a = argmax(Q(s, a, w)).
*   To obtain a reward, carry out this action in one state and then transfer it to another. The preprocessed image of the following game screen is represented by state s'. This transition is saved as <s, a, r, s'> in our replay buffer.
*   The loss will then be determined by sampling a few random groups of transitions from the replay buffer.

Loss = (r + γmaxa’Q(s’, a’;θ’) – Q(s,a;θ))2

*   Reduce this loss by doing gradient descent with regard to our real network parameters.
*   Copy our actual network weights to the target network weights after every C iteration.
*   Copy our entire network weights to the target network weights after every C iteration. for all episodes, m.

Implementing Deep Q-Learning in Python using Keras & OpenAI Gym

Okay, so we clearly understand the theoretical foundations of deep Q-learning. Why don't you check it out right away? Yes, let's launch our Python notebooks right away!

We'll create an agent that can participate in the CartPole game. We can also utilize an Atari game, but it takes some time to teach an agent to use it (from a few hours to a day). You can test this on an Atari game on your machine because the principle guiding our strategy won't change.

One of the easiest environments in the OpenAI gym is the CartPole game simulator. The objective of CartPole is to balance a pole connected to a rolling cart with just one joint.

The state provides four different parameters in place of pixel information. We have the angle of the pole and the position of the cart. By making a succession of 0 or 1 actions, an AI agent can push the cart left or right.

Here, we'll use the keras-rl package, which enables us to immediately implement deep Q-learning.

Type the following commands in your terminal:

git clone https://github.com/matthiasplappert/keras-rl.git

cd keras-rl

pip install keras-rl

Next, you need to pip install h5py and gym. I recommend installing one after another.

Now you are ready. Create your .py file, and let us start coding.

You must import all the needed libraries. Type the following lines in the .py file:

import  numpy  as  np

import gym

from keras.models import Sequential

from keras.layers import Dense, Activation, Flatten

from keras.optimizers import Adam

from  rl.agents.dqn  import  DQNAgent

from  rl.policy  import  EpsGreedyQPolicy

from  rl.memory  import  SequentialMemory

Next step, we need to create the variables we must use in the script:

env = gym.make(ENVI)

np.random.seed(123)

env.seed(123)

nb_actions = env.action_space.n

We will then create a very basic hidden layer neural network model.

model = Sequential()

model.add(Flatten(input_shape=(1,) + env.observation_space.shape))

model.add(Dense(16))

model.add(Activation('relu'))

model.add(Dense(nb_actions))

model.add(Activation('linear'))

print(model.summary())

Configure and build our agent at this time. We will set our memory to be sequential and our policy to be epsilon greedy since we want to retain the outcomes of our activities as well as the rewards we receive for each one.

policy = EpsGreedyQPolicy()

memory = SequentialMemory(limit=50000, window_length=1)

dqn = DQNAgent(model=model, nb_actions=nb_actions, memory=memory, nb_steps_warmup=10,

target_model_update=1e-2, policy=policy)

dqn.compile(Adam(lr=1e-3), metrics=['mate'])

dqn.fit(env, nb_steps=5000, visualize=True, verbose=2)

Now to test, add this last line:

dqn.test(env, nb_episodes=5, visualize=True)

Multiple environments integrating DQN on Atari games are offered by OpenAI gym. Since the model is based on a convolutional neural network and takes direct frames from the game as input at each time step, those who have dealt with computer vision problems may intuitively understand this.

Deep RL approaches that are more complex, including Double DQN Networks, Dueling DQN, and Prioritized Experience Replay, can enhance learning even more. With even fewer episodes, these methods enable us to achieve higher results. These ideas will be covered in later publications.

I urge you to use at least another environment besides CartPole to practice the DQN algorithm and learn how to fine-tune the model for the best outcomes.

Chapter 10 – Deep convolutional Q-learning

We have explored a number of subjects thus far in our exploration of the field of reinforcement learning. In the beginning, we introduced reinforcement learning and demonstrated its operation. Then we discovered the most basic form of it: Q-Learning. To construct Deep Q-Learning, we combined that method with artificial neural networks. Now, if there is one thing that data scientists enjoy doing, it is fusing ideas to produce fresh, stunning models in unexpected ways. Determining what happens when convolutional neural networks are incorporated into the Deep Q-Learning framework—i.e., what happens when we give the learning agent the ability to "see"—is the purpose of this paper.

Let's review our prior knowledge before we begin to investigate this subject. Contrary to supervised and unsupervised learning methods, reinforcement learning uses human contact. This indicates that a learning agent attempts to accomplish a certain goal with a particular environment. It takes many activities during the pursuit that alter the environment's status and generate environmental feedback. Feedback can be given as a reward or a penalty. Based on this, the agent learns what actions are appropriate for different states.

We model this process mathematically using Markov Decision Processes (MDPs). The problem in which an agent searches for the best policy, denoted by the function, is given a formal formulation by MDPs. A policy is a function that links environmental conditions to the optimum course of action an agent can take in a given situation. The tuple (S, A, Pa, Ra) is used to describe MDPs, which are built from a number of concepts.

S is the collection of states. The agent receives the environment's state, St, at each time step t.

The agent has a defined state, and a set of actions called A. Based on the state St – At for when the agent decides whether or not to do a certain action.

The chance that an action in some state s will have an effect in time step t and have the state s' in time step t+1 is represented by the symbol Pa.

Ra, or more properly Ra(s, s'), is the anticipated reward that will be obtained as a result of doing action a to go from state s to state s'.

The algorithm we examine in this chapter is founded on a crucial idea: the importance of acting in a state when a policy is in effect. It indicates the anticipated benefit an agent will receive if they begin in state s, take action a, and adhere to policy q(s, a). It can be expressed as a mathematical formula in the following way:

![](Images/image00194.gif)

Where γ is the discount factor, which establishes the weight we want to attach to future rewards.

Convolutional Neural Networks

Deep Q- Learning is a great method to address problems, but perhaps we can go even further. Is it possible to teach our agent how to play video games? By "seeing" into the video, can we educate it to perform the action in the same way that humans do? Convolutional Neural Networks, a special type of neural network, are employed in this situation. We want to teach the learning agent how to play the video game by giving it input in the form of video game frames.

We had the chance to look into Convolutional Neural Networks in one of the earlier articles. We discussed the functional layers of these networks. In order to preprocess the image and convert it into a format that ordinary neural networks can use, additional layers of convolutional neural networks are employed. The initial step in doing this is identifying specific characteristics or features on the supplied image. The convolutional layer accomplishes this.

The convolutional network, sometimes known as CNN or ConvNet, is a particular type of deep neural network. A deep, forward-feeding artificial neural network is used. Keep in mind that the fundamental deep learning models, multi-layer perceptrons (MLPs), are also known as feed-forward neural networks. The models are referred to as "feed-forward" because information passes directly through them. The model's outputs cannot be fed back into it because there are no feedback connections.

The biological visual brain is especially the inspiration for CNNs. Small cell clusters in the brain are sensitive to particular portions of the visual field. This concept was developed by an intriguing experiment conducted by Hubel and Wiesel in 1962 (if you're interested in learning more, check out this video). In this experiment, the researchers demonstrated that specific brain neurons only fired or activated when there were edges of a specific orientation, such as vertical or horizontal edges. For instance, certain neurons lit up when shown vertical sides, whereas others lit up when shown a horizontal edge. Hubel and Wiesel discovered that these neurons were all neatly arranged in a columnar pattern and that they could generate visual perception when they worked together. CNN also takes advantage of the concept of specialized system components doing specific jobs because it is one that machines also employ.

One of the most important developments in the field of computer vision has been the use of convolutional neural networks. They have outperformed conventional computer vision significantly and have achieved cutting-edge results. These neural networks have demonstrated their effectiveness in numerous real-world case studies and applications, including:

*   Face recognition, object identification, segmentation, and image classification;
*   autonomous vehicles with CNN-based visual systems;
*   convolutional neural network classification of crystal structure.

You must go back to 2012 in order to comprehend this accomplishment, as that year Alex Krizhevsky won the ImageNet Competition by using convolutional neural networks to lower the classification error from 26% to 15%.

You should be aware that the ImageNet Large Scale Visual Recognition Challenge (ILSVRC), which started in 2010, is an annual competition where research teams evaluate their algorithms on the provided data set and strive to attain higher accuracy on a variety of visual recognition tasks.

After a long absence, neural networks started to acquire popularity again during this period. The "third wave of neural networks" is how many people refer to this. The other two waves were the 1940s through the 1960s and the 1970s through the 1980s.

You're aware that the feed-forward networks you'll be using were motivated by the human visual cortex, but what does that actually mean?

This image from Wikimedia explains it:

![Convolutional neural network](Images/image00195.jpeg)

The graphic demonstrates how you may enter an image into a neural network, which then processes it through a number of convolutions, subsampling, and fully connected layers before producing an output.

But what exactly are all the concepts?

Each neuron computes a dot product between its weights and a small receptive field that it is connected to in the input volume to determine the output of neurons that are attached to limited areas or receptive fields in the input. A feature map is extracted from the input image following each computation. In other words, see an image represented as a 5x5 matrix of values. Then, the picture slides a 3x3 matrix around the image as a window or kernel. You multiply the values of your 3x3 window by the portions of the image that the window is now obscuring at each location in that matrix. As a consequence, you will receive a single number that sums up all the data in the image window. This layer is used for filtering, and you look for patterns as the window passes across the image. The values produced by the convolution are multiplied by filters, which is how this works.

Subsampling's goal is to obtain an input representation by cutting down on its dimensions, which aids in lowering overfitting. Max pooling is one of the subsampling methods. Using this method, you choose the region's highest pixel value based on size. In other words, max pooling selects the biggest value from the image window the kernel is currently covering. For instance, a 2 x 2 max-pooling layer will choose the region with the highest pixel intensity value. You are correct that the pooling layer functions similarly to the convolution layer. The main difference is that the function applied to the kernel and the image window isn't linear. You can also take a kernel or window and move it over the image.

![Max pooling](Images/image00196.jpeg)

The fully connected layer's goal is to compress the high-level features that are combined and trained by convolutional layers. It sends the output that has been flattened to the output layer, where you can apply a sigmoid or a softmax classifier to predict the input class label.

Technology

You must have Python 3 installed locally to run the code from this chapter. The actual implementation is carried out with TensorFlow 2.0\. We have learned how to install and use Tensorflow 2.0.

Additionally, you must set up Atari Gym or Open AI Gym, depending on your preference. You can set it up by running this line:

How to Install OpenAI Gym on Windows

OpenAI Gym is a fantastic platform that enables computer scientists, both professional and amateur, to test various reinforcement learning (RL) algorithms and possibly even create their own.

OpenAI Gym is a Python package that includes a variety of RL environments, from straightforward "toy" environments to more difficult environments, like an Atari video game environment or a simulated robotics environment. It was created with the goal of becoming a standardized environment and benchmark for RL research.

The package's only drawback is that OpenAI Gym only supports Linux and macOS, despite the fact that more than 80% of desktop and laptop computers worldwide run on the Windows operating system.

But just because OpenAI Gym doesn't support Windows doesn't mean you can't make a Windows computer run OpenAI Gym. In this article, I'll outline the steps I took to set up OpenAI Gym on my Windows 10 computer.

I decided it would be better to set up OpenAI Gym in a separate Python environment, as Windows environments are not supported by the software. This was done to prevent possible damage to my primary Python installation.

The following command can be used in Conda to accomplish this at the terminal or Anaconda prompt:

conda create -n gym python=3 pip

With the help of this command, a Conda environment called "gym," which runs Python 3, is created.

Any packages you attempt to install within a Conda context without pip installed will instead be installed worldwide, to your base Python environment, rather than only locally within that environment. This is due to the fact that your local environment won't have a copy of the pip.

Run the following line to turn on your new environment.

activate gym

Then you can install gym with the following command:

pip install gym

After that, you must install pystan for the toytext environment. Use the following code:

conda install pystan

Next, you need an Atari environment. To run that, you must install git. Use the following lines:

conda install git

pip install git+https://github.com/Kojoley/atari-py.git

The last environment you would need to install is the Box2D environment.  To do that, run the following lines:

conda install swig

pip install Box2D

Lastly, use this line to install the remaining dependencies:

pip install gym[all]

There will be some error messages shown at this stage, but you can ignore them and move on.

pip install pyglet==1.2.4

pip install gym[box2d]

Install any more Python packages you want in your Conda setup after you've executed all these commands.

Install Xming

Install Xming, which is available for free download from their official page, on your computer. After installation, you must start the xming app every time you want to utilize OpenAI Gym by typing the following command at the Windows command prompt before launching your Python IDE:

set DISPLAY=:0

Run the following Python code to test your newly installed OpenAI Gym environment:

import gym

env = gym.make('CartPole-v0')

env.reset()

for _ in  range(1000):

    env.render()

    env.step(env.action_space.sample())

env.close()

A window depicting the outcomes of 1000 randomly chosen actions in the Cart Pole environment should appear if everything is set up properly.

Change "CartPole-v0" in line 3 of the code to the name of the environment you want to test in order to test it. For instance, "LunarLander-v2," "Taxi-v2," and "SpaceInvaders-v0."

Back to our CNN

Environment

In this section, we make use of the BreakoutDeterministic-v4 basic environment. The game is a vintage Atari 2600 game. Actually, the observation is an RGB image of the screen, which is a collection of shapes (210, 160, 3). Each action is repeated for k frames, where k is evenly sampled from \{2, 3, 4\}{2,3,4}.

The Code

As is customary with Python implementations, we begin by importing the appropriate modules and libraries:

import numpy as  np

import  random

from  collections  import  deque

import  matplotlib.pyplot  as  plt

from  PIL  import  Image

import imageio

import  os

import gym

from  tqdm  import  tqdm

from tensorflow.keras import Model, Sequential

from tensorflow.keras.layers import Dense, Conv2D, Flatten, Input

from tensorflow.keras.optimizers import Adam

from tensorflow.keras.losses import Huber

We imported some widely used libraries, including deque for experience replay memory, random for producing random values, and NumPy for calculations. The modules we imported for image processing are covered in the second section of imports. Tensorflow modules are covered in the last section. Note that we have imported layers for Conv2D and Flatten convolutional calculations. Apart from that, take note of the Huber loss that we imported.

For these items, Huber loss or Huber function works nicely. Let's now initialize and load the environment:

GAME_NAME = "BreakoutDeterministic-v4"

NUMBER_OF_FRAMES = 5

enviroment = gym.make(GAME_NAME).env

We use the class ImageProcessor to make picture manipulation easier. This class serves the following purposes:

Plot images from the frames from the environment have dimensions of 210x160x3\. resize and grayscale

To improve the performance of our convolutional neural network, we want to make that simpler.

Using this function, we will resize photos and convert them to grayscale, converting their dimensions to 84x84x2.

Process the env state - This function performs the same task as the one before it, but it also casts the picture into a nparray.

Saves the environment's current state to a specified place.

You can create gif files from photographs stored in a specific location.

The ImageProcessor class allows us to investigate the surroundings. To illustrate how it appeared in the original, we can first plot a few environmental states:

environment.reset()

frames = []

for  _  in  range(FRAMES):

 environment.step(environment.action_space.sample())

 frames.append(environment.ale.getScreenRGB())

img_processor.plot_frames(frames)

This is what the output looks like:

![](Images/image00197.jpeg)

Now, let us prepare this for the AI agent. Type this code:

frames = []

for  _  in  range(FRAMES):

 enviroment.step(environment.action_space.sample())

 frame = img_processor.resize_and_grayscale(environment.ale.getScreenRGB())

 frames.append(frame)

img_processor.plot_frames(frames, gray=True)

This will make the image in grayscale.

Now, let us create the agent:

class  Agent(object):

 def  __init__(self, environment, optimizer, image_shape):

 # atributes

 self._action_size = environment.action_space.n

 self._optimizer = optimizer

 self._image_shape = image_shape

 self.environment = environment

 self.expirience_replay = deque(maxlen=100000)

 # discount and exploration rate

 self.gamma = 0.6

 self.epsilon = 0.1

 # Building the networks

 self.q_network = self._build_compile_model()

 self.target_network = self._build_compile_model()

 self.alighn_target_model()

 def  store(self, state, action, reward, next_state, terminated):

 self.expirience_replay.append((state, action, reward, next_state, terminated))

 def  _update_epsilon(self):

 self.epsilon -= self.epsilon_decay

 self.epsilon = max(self.epsilon_min, self.epsilon)

 def  _build_compile_model(self):

 model = Sequential()

 model.add(Conv2D(32, 8, strides=(4, 4), padding="valid",activation="relu",

 input_shape = self._image_shape))

 model.add(Conv2D(64, 4, strides=(2, 2), padding="valid", activation="relu",

 input_shape = self._image_shape))

 model.add(Conv2D(64, 3, strides=(1, 1), padding="valid",activation="relu",

 input_shape = self._image_shape))

 model.add(Flatten())

 model.add(Dense(512, activation="relu"))

 model.add(Dense(self._action_size))

 huber = Huber()

 model.compile(loss = huber,

                           optimizer=self._optimizer,

                           metrics=["accuracy"])

 return  model

 def  align_target_model(self):

 self.target_network.set_weights(self.q_network.get_weights())

 def  act(self, frame):

 if  np.random.rand() <= self.epsilon:

 return  self.environment.action_space.sample()

 frame = np.expand_dims(np.asarray(frame).astype(np.float64), axis=0)

 q_values = self.q_network.predict(frame)

 return  np.argmax(q_values[0])

 def  retrain(self, batch_size):

 minibatch = random.sample(self.expirience_replay, batch_size)

 for  state, action, reward, next_state, terminated  in  minibatch:

 state = np.expand_dims(np.asarray(state).astype(np.float64), axis=0)

 next_state = np.expand_dims(np.asarray(next_state).astype(np.float64), axis=0)

 target = self.q_network.predict(state)

 if  terminated:

 target[0][action] = reward

 else:

 t = self.target_network.predict(next_state)

 target[0][action] = reward + self.gamma * np.amax(t)

 self.q_network.fit(state, target, epochs=1, verbose=0)

This implementation is very similar to the Deep Q-Learning implementation that we did. But there's a lot of code there. Let's break it down and examine some of its key components. The constructor initializes the entire procedure:

def  __init__(self, environment, optimizer, image_shape):

 # atributes

 self._action_size = environment.action_space.n

 self._optimizer = optimizer

 self._image_shape = image_shape

 self.environment = environment

 self.expirience_replay = deque(maxlen=100000)

 # discount and exploration rate

 self.gamma = 0.6

 self.epsilon = 0.1

 # Building networks

 self.q_network = self._build_compile_model()

 self.target_network = self._build_compile_model()

 self.align_target_model()

The greater memory for experience replay is the only variation from the prior implementation. Everything else is essentially the same. On the basis of the environment object that is supplied to this agent, we first determine the size of the state and action spaces. We also set up the experience reply memory and an optimizer. Then, using the _build compile model method, we create the Q-Network and the Target Network, and using the _align target model method, we align their weights. Because it includes the implementation's core, the _build compile model method is possibly the most intriguing one in this entire block of code. We construct convolutional neural networks this time:

def  _build_compile_model(self):

 model = Sequential()

 model.add(Conv2D(32, 8, strides=(4, 4), padding="valid",activation="relu",

 input_shape = self._image_shape))

 model.add(Conv2D(64, 4, strides=(2, 2), padding="valid", activation="relu",

 input_shape = self._image_shape))

 model.add(Conv2D(64, 3, strides=(1, 1), padding="valid",activation="relu",

 input_shape = self._image_shape))

 model.add(Flatten())

 model.add(Dense(512, activation="relu"))

 model.add(Dense(self._action_size))

 huber = Huber()

 model.compile(loss = huber,

                           optimizer=self._optimizer,

                           metrics=["accuracy"])

 return  model

Nothing revolutionary, am I correct? Only a few Conv2D layers, then multiple Flatten and Dense layers. The act function is where the entire expropriation-exploration notion that we discussed in the previous chapter is carried out. We either use the Q-Network to generate a prediction based on the epsilon value or choose a random action.

def  act(self, frame):

 if  np.random.rand() <= self.epsilon:

 return  self.environment.action_space.sample()

 frame = np.expand_dims(np.asarray(frame).astype(np.float64), axis=0)

 q_values = self.q_network.predict(frame)

 return  np.argmax(q_values[0])

Let's consider the retrain function. With this function, we train the Q-Network using random samples taken from the experience replay memory.

def  retrain(self, batch_size):

 minibatch = random.sample(self.expirience_replay, batch_size)

 for  state, action, reward, next_state, terminated  in  minibatch:

 state = np.expand_dims(np.asarray(state).astype(np.float64), axis=0)

 next_state = np.expand_dims(np.asarray(next_state).astype(np.float64), axis=0)

 target = self.q_network.predict(state)

 if  terminated:

 target[0][action] = reward

 else:

 t = self.target_network.predict(next_state)

 target[0][action] = reward + self.gamma * np.amax(t)

 self.q_network.fit(state, target, epochs=1, verbose=0)

Now that practically everything has been prepared, Before training, let's construct an object for the agent and initialize everything:

optimizer = Adam(learning_rate=0.01)

state = enviroment.reset()

agent = Agent(enviroment, optimizer, state.shape)

batch_size = 32

num_of_episodes = 1000

timesteps_per_episode = 1000

agent.q_network.summary()

Here is the output:

![](Images/image00198.jpeg)

Now, we can train our AI agent with the following code:

for  e  in  tqdm(range(0, num_of_episodes)):

 # Reset the environment

 state = environment.reset()

 # Initializing variables

 reward = 0

 terminated = False

 for  timestep  in  range(timesteps_per_episode):

 state = img_processor.process_env_state(state)

 # Action

 action = agent.act(state)

 # AI's action    

 next_state, reward, terminated, info = environment.step(action)

 next_state = img_processor.process_env_state(next_state)

 agent.store(state, action, reward, next_state, terminated)

 state = next_state

 if  terminated:

 agent.align_target_model()

 break

 if  len(agent.experience_replay) > batch_size:

 agent.retrain(batch_size)

Test

This code will evaluate our code:

total_epochs, total_penalties = 0, 0

num_of_episodes = 10

environment.reset()

counter = 0

for  e  in  range(num_of_episodes):

 state = enviroment.reset()

 state = img_processor.process_env_state(state)

 epochs = 0

 penalties = 0

 reward = 0

 total_reward = 0

 terminated = False

 for  timesteps  in  tqdm(range(timesteps_per_episode)):

 action = agent.act(state)

 state, reward, terminated, info = enviroment.step(action)

 state = img_processor.process_env_state(state)

 if  reward == –10:

 penalties += 1

 total_reward += reward

 epochs += 1

        img_processor.save_frame("images/frame_{}.png".format(counter))

 counter += 1

 total_penalties += penalties

 total_epochs += epochs

img_processor.makegif("images/")

print("-------------------------")

print("Done!")

print("-------------------------")

Our code has created an AI agent that plays the game by itself! Well done.

We had the opportunity to advance the Deep Q-Learning process in this article by fusing convolutional neural networks with it. By doing this, we were able to base the learning agent's behavior on visual information rather than a random integer. We also had the opportunity to observe this agent's behavior in one of the Atari 2600 games.

Chapter 11 – What’s Next?

You've made such huge progress! Let's take one final look back to see what information and abilities you've learned:

• You understand reinforcement learning quite well.

• You can apply it to resolve issues in the real world like for problems in advertising, to create algorithms, to create bots for games and so on.

• You have the ability to program in a unique method that puts you at the forefront of AI.

• It is possible to create systems that develop and learn over time.

• You have a strong foundation in AI that enables you to advance.

How can you practice what you have learned? What are your next plans? Your first action should be to practice, practice, and practice.

There are numerous ways to hone your AI abilities. You can participate in AI challenges. Many AI scientists use Kaggle. You can find challenges on the platform and try your hands with some of them.

There are many problems that deep reinforcement learning can be used to solve. Like the AI we developed for the self-driving car, you could create some new AIs. For instance, use your free time to learn about Kivy. With Kivy, you could create an AI that can play the game of table tennis.

You have also learned about the fantastic AI platform called OpenAI Gym. Why not use it to practice developing AIs for many different games, such as: (Breakout, Pacman, Space Invaders, and so on). Here are some cool new AI solutions you can start trying your skills with:

• An AI that competes in auto racing

• An AI that participates in Doom.

• Teaching a virtual robot to run and walk.

You should definitely visit the Open AI Gym website, where you may work and practice on all these amazing projects.

What would be the next action you would take to have an impact on the world, furthermore? Do you recall the 10 areas of application for artificial intelligence that we identified and described in the introduction? Simply choose your favorite! Choose the option that best resonates with you. Let's review what they were once more:

Energy, healthcare, transportation, and logistics

Education, security, employment, smart homes, and robotics round out the list.

You can use your new AI skills to tackle certain issues in these industries if you have an interest or passion in one of these fields or, even better, some domain expertise. Working for, joining, or starting your own tech company can help you have a greater influence. Each of these fields will always have a huge demand for AI, which will always give you many opportunities.

Thank you for learning.