The trouble with full stack generators is that if you are not very familiar with the stack you have built, it can be tricky to follow through the code logic and understand how to adapt the starter app to your own needs. To overcome that hurdle, this walkthrough will step through the main functionality of this app and highlight the main areas of interest.

#Intro

Firstly let's introduce the app and what it does.

If you have generated an app successfully and then started your database, run `gulp` and `npm start` in that order (all in separate terminal tabs or windows), then [http://localhost:3000](http://localhost:3000) should automatically open in your default browser. Note that in this example, I am using Angular 2 with Node + Express + Mongoose and Typescript (sometimes called the MEANT stack).

You should see this:

![Tutorial](http://i.imgur.com/rKLaDw1.png)

Note that it won't show any data until you type something in and press `+` or hit enter. Click an item and it will disappear. The data is persistent, so open two windows and you'll see both lists update. Restart the browser and the same items are still there - MongoDB is working!

#The Code

##Client Side

##Server Side
