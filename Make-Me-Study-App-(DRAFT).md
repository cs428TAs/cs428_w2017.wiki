# Make Me Study App
## Introduction
Technology can be very, very distracting. Few students can boast of never getting sucked into cell phones, social media, or games. 

## Make Me Study: A multi platform solution


### Cell Phone Lock Screen
Android: Android phones and tablets allow for widgets to be developed for the lock screen. Ideally, the widget could take enough space on the screen to push the lock mechanism off, forcing the user to answer the question before opening the phone. If that's not an option, it could be done in parallel with the normal lock mechanism. 

IOS: I'm not sure if IOS supports lock screen widgets. I welcome input from any IOS Developers who may know the answer.

### Browser plugins
I have seen a chrome plugin that will replace the Facebook feed with a motivational quote. The plugin would replace 
the feed of major social media cites with a quiz question. The user then must answer to continue with their browsing. It would be developed for Chrome, Firefox, and any other major browser. 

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