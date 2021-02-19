# Final report
# Abstract
Chatbot is widely popular nowadays and catching speed as an application of computer communication. Some programs respond intelligently like humans. This type of program is called a Chatbot.  This paper addresses the design and implementation of a Chatbot system. We will also study another application where Chatbots could be useful and techniques used while designing a Chatbot.

# INTRODUCTION
In today’s world computers play an important role in our society?  Computers give us information;  they entertain us and help us in lots of manners.  A  chatbot is a program designed to counterfeit smart communication on a text or spoken ground.  But this paper is based on the text-only chatbot. Chatbot recognizes the user input as well as by using pattern matching, access information to provide a predefined acknowledgment.  For example,  if the  user is  providing the bot  a  sentence like  “What  is  your  name?”  The chatbot is most likely to reply to something like “My name is Chatbot.” or the chatbot replies as “You can call me Chatbot.” based on the sentence given by the user. When the input is bringing into being in the database,  a  response from a predefined pattern is given to the user. A Chatbot is implemented using pattern comparing,  in which the order of the sentence is recognized and a saved response pattern is acclimatized to the exclusive variables of the sentence. They cannot register and respond to complex questions and are unable to perform compound activities [1]. Chatbot is relatively a new technology.  The application of a  Chatbot can be seen in various fields in the future. This paper covers the techniques used to design and implement a  Chatbot.

# Fundamental Design Techniques and Approaches
## Creating the dialog box
All the packages required for creating the dialog box are imported. The size of the dialog box and text area inside the dialog box is given.  A vertical scrollbar is used so that the screen is scrolled as the conversation goes on.  A horizontal scrollbar is never used because the size of the dialog box is fixed.
## Creating a database
Two-dimensional string arrays are applied to build a database. Rows in the array are used for request and response. All the even rows contain the request or questions and all the odd rows contain the response or answers. Columns in the array are applied to save different types of
questions that could be asked by the user and responses that a Chatbot can answer.  There is one row in the array which contains default responses that are used when the matching question is not found in the array.
## Modules Description
The description of the modules used in the implementation is given below: 
### Chatbot() 
In this function, all the variables used for creating the dialog box are added. Default close operation is set to EXIT_ON_CLOSE  so that the dialog box closes on exit. The required background color is set using the inbuilt set Background () function.

### Random() 
The input from the user is taken using the get Text () function. All the punctuation marks in the user's input are removed using the trim () function. The uppercase letters are converted to lowercase. A variable called response is used to hold a byte value and it is set to 0. While the response is 0, the match for the input is found in the database and it is returned as a response which is displayed in the text area. If the response is 1, then the match for the input is not found in the database. In this case, a default response is returned.  Random ()  function is used to choose the response saved in the database.


# Problem Statement
## What do we want to create?
### 1.1 A desktop Application
We want to create a conversational chatbot using Java which will be a web application. This Application will be a funny, conversational chatbot with a little inbuilt game that will be launching with the response of the user that he/she wants to play a game.

## What is our idea about?
### 2.1 Problem Statement
It is evident from the research carried out in the literature review that modern technologies most widely uses artificial intelligence. All the cell phones and computers now days have artificial intelligence application built in them some of the examples are Google Assistant, Alexa, Siri, and Cortana.
These applications are being widely used by users on their devices for fun and entertainment; here, we are trying to implement a small part of those applications with a surprise game.
Artificial intelligence chatbot is a technology that makes interactions between man and machines using natural language possible.
Chatbots are software agents that interact with the user in a conversation. The main goal of their creation was to resemble a human being in the way they perform said interaction, trying to make the user think he/she is writing to another human being.
The chatbot will allow users to feel confident and comfortable when using this service regardless of the user’s computer literacy due to the natural language used in messages. It also provides a very accessible and efficient service as all interactions will take place within the one chat conversation negating the need for the user to navigate through a site.
             
### 2.2 Proposed Solution
The proposed solution is to create a chatbot to simulate a human conversation to assist users with their conversation needs and to provide a more personal experience. Advancements in artificial intelligence, improved aptitude for decision making, broader availability of domains and corpus, have increased the practicality of integrating a chatbot into applications.
Users will be able to ask any queries in natural language that they are comfortable using such as; tell my name, tell time, play game simple fun chat. The chatbot will identify and understand what the user is asking and generate an appropriate response based on the conversational context. Immediate responses will be provided by the chatbot to follow the conversation quickly and to chat further.

## Has the idea/project been implemented by someone else in the past?
### 3.1 Yes the idea of the project have been performed before
This project idea was implemented many times before because it is a widely used idea, this idea is being used in the most popular google assistant, Amazon Alexa, Apple Siri, we are just trying to implement it on a smaller scale.

# Literature Review
We have installed and analyzed the software for the project, the list of its features is as follows: -

1.Can have simple conversations in your language
	
You can have friendly conversations with this.

2.Can recall your name

You can inform your name and then it will recall the name.
3.Can Make phone calls

You can ask the bot to make a phone call.
4.Can play music and perform other similar tasks

5.Have games to play

6. Can search for things on the internet, i.e. can work online. This bot can search and show you the results on the web.

These are the features we want to use in our project:-
1.Conversational chat
2. Recall your name
              
# Software Requirement Specification
Functional requirements are the features and functionality that the system must have or be able to perform whereas non-functional requirements define the manner or characteristic the system must have such as performance, usability, modifiability, maintainability, security, scalability, reliability, availability, configurable and design constraints.

## 1.Functional Requirements
1. The Chatbot will assist users with their queries and carry out appropriate actions such as play games, tell time.
2. The chatbot should be able to maintain the conversational state when the context may be unclear through previous messages and conversations.
3. Users will be able to converse with the Chatbot through text commands, and it will understand what the user is saying.
The chatbot will allow the user to see their provided name.

## 2.Non-Functional Requirements
The chatbot must be efficient with very little lag in response time, for instance no longer than 5 seconds to reply to a user message.
The chatbot must be reliable with next to no faults or bugs.
The use of natural language used to interact with the chatbot promotes human-computer interaction.
Appropriate handling of unexpected input and correctly inform the user if it cannot assist.

## 3.Software and Hardware Requirements
1. Software Requirements: IntelliJ Idea, JDK

2. Hardware Requirements: PC running on Windows

## Requirements to run the software:
PC running on windows and a good internet connection to download the Application.