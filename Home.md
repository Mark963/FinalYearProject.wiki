# Car Make Viewer
**This MUST be run through node to work**

![](https://github.com/Mark963/FinalYearProject/blob/master/main.PNG?raw=true)

This single page application is used for finding out what sort of model a manufacture would create. To use this single page app you must start "main.js" through node.js. Once it is started you are presented with nine buttons.

![](https://github.com/Mark963/FinalYearProject/blob/master/buttons.PNG?raw=true)

Use these to display a manufacture's model they have created along with some information about the manufacture.
The button circled "post" displays a message which uses the app.post method. 

In the index.html script section, you can see jquery calling in html files when a button is clicked.

![](https://github.com/Mark963/FinalYearProject/blob/master/ford%20html.PNG?raw=true)

What this does is present the html page in the index.html page. Then in the main.js file it uses a app.get of the html file which it points to. 


![](https://github.com/Mark963/FinalYearProject/blob/master/ford%20main.PNG?raw=true)

I use the app.post method to display a message. Here we can see my code in the index.html file. Its calling to the main.js file and is to display the defined make and model.

![](https://github.com/Mark963/FinalYearProject/blob/master/postindex.PNG?raw=true)

Here then we see the code in my main.js file. Basically it is writing text to the console and is displaying in a pop up "The best car is a " and whatever the make and model are defined as.

![](https://github.com/Mark963/FinalYearProject/blob/master/post.PNG?raw=true)