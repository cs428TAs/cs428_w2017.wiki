Still working on getting everything documented but the following should give you a good idea of where I want to go with this...

# Overview
I propose that we build an app (iOS and Android) for creating and participating in scavenger hunts. Scavenger hunts would be composed of a list of GPS locations that must be visited sequentially. Users would start at a designated point and continue progressing through the scavenger hunt, unlocking each new point along the way. The final point would have an associated cash value that the user receives upon completing the scavenger hunt.

# Audience
The app is meant to provide business owners with a simple and cost-effective way to generate foot-traffic in their establishments. The idea would be that an outdoor mall, or group of businesses, could set their business locations as points along the scavenger hunt route, that would cause users to go out of their way to go visit that spot. (Think "Pokemon Go Effect").

# Money Reward
This money system would be setup like Venmo or similar services using Venmo API, Google Wallet, Apple Wallet, etc. Each scavenger hunt would have a designated way in which users are (potentially) rewarded on completion. For example, the first person gets all the money, every person who completes it is entered for a drawing to win all the money, the money is given out in small increments to every person who completes it, exploding reward (drawing, but dollar amount goes up proportional to the number of people who visited/entered), etc.

# Locations
Each location can have custom text, picture, and video content. Additionally, parts of the message can be locked, requiring a code to be viewed. In this way, scavenger hunt creators have the option to unlock the next location in a scavenger hunt when the previous location is visited, or instead, rely on the user receiving some kind of code (either from a location message, or from the business itself) to unlock the full message.

# Technology
* iOS (Swift 3.0)
* Android (Java)
* Server/Database (Open to ideas, but maybe a Node/Express server with a Mongo database?)
   - Recommend LAMP stack with Laravel framework 
* Potentially React/Angular website interface (Ideally, we would create a website as well where people could log into a dashboard for scavenger hunt creation and to view stats associated with the various scavenger hunts they have both created and completed. I would imagine an Angular or React front end with a Node/Express server for the backend.)

## Interested Individuals

1. Jesse Thomson
2. Hojune Yoo
3. Dan Steren