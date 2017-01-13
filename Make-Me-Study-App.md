# Make Me Study App
## Introduction
Technology can be very, very distracting, especially for students. While there is nothing wrong with recreational use of the internet while in school, what often starts out as a small study break could turn into hours of wasted time.
 
Fortunately, technology can also be extremely useful. Through the use of browser plugins and mobile phone frameworks, technology can moderate study breaks and help students remain productive.   

## Make Me Study: A multi platform solution

Make Me Study offers study aids in multiple platforms and in multiple ways. There are three strategies that the app can help students study: 
1. By providing a small segment of study material to read
2. By providing a multiple choice quiz to test knowledge of content
3. By providing a flashcard style question where the user checks knowledge

Each of these strategies are interchangeable. To avoid unnecessary repetition, all the examples will assume a small multiple choice quiz. However, each one could be replaced with a flashcard or a small reading segment.  

### Cell Phone Lock Screen
Android: Android phones and tablets allow for widgets to be developed for the lock screen. Ideally, the widget could take enough space on the screen to push the lock mechanism off, forcing the user to answer the question before opening the phone. If that's not an option, it could be done in parallel with the normal lock mechanism. 

In addition to the lock screen, an app can force the user to answer quiz questions (or use a different strategy mentioned before) for every given period of time spent on facebook or youtube. In android, this would be done by running a background service that monitors which apps are active. The service would wait until an intent is launched to open an app like facebook or youtube, at which point, the background service would launch an activity requiring the user to answer a quiz question correctly to continue. Then it could wait until 15 minute or so have passed before launching another quiz question. 

IOS: I'm not sure if IOS supports lock screen widgets or background services. I welcome input from any IOS Developers who may know the answer. Assuming the support is there, the IOS app would mirror the android app.

### Browser plugins
I have seen a chrome plugin that will replace the Facebook feed with a motivational quote. The plugin would replace 
the feed of major social media cites with a quiz question. The user then must answer to continue with their browsing. It would be developed for Chrome, Firefox, and any other major browser. Like the android app, it could interrupt facebook usage to quiz the student 

### Web portal
The Web portal is where the quiz questions will be populated from. At a minimum, it must allow users to get, create, edit, and delete quiz questions with their respective answers. A helpful feature would be to import existing quizes from existing frameworks such as Quizlet. Another useful feature would be to create an algorithm to import a study guide and guess how to assign questions and answers. Trello does something similar with adding a list of tasks to a card. If a user pastes a list of tasks, Trello will prompt the user whether to add 1 new task, or a task for each element in the list. 

The web portal should also show the results of the quizes. This could include:
* most missed questions
* number of right and wrong
* Ranking with others pulling from the same set of quiz questions
 
### Web Server
The mobile widgets and browser plugins will need to select random quiz questions by making an HTTP call to the web server. The web server will act as the api endpoint for these web calls. It will also act as the back end to the Web Portal.

# Interested
1. Mike Farnsworth
2. ...