# Events and Debugging Assessment

Time to assess how well you have learned to use the debugging tools in Chrome Dev Tools, and writing click event listeners. This application is to show kids with illnesses and the memories the would like to make. Celebrities sign up to help kids make memories.

> 🧨 Make sure you answer the vocabulary and understanding questions at the end of this document before notifying your coaches that you are done with the project

## Event Listeners to Create

1. When the kid name is clicked, it should display their wish.
1. When the celebrity name is clicked, it should display their sport.
1. The pairings list should should contain the pairing in the following format.
   ```html
   {child name} will be making memories with {celebrity name}, a {celebrity
   sport} star, by {child wish}
   ```

Below is an animation showing how the application should look when complete and how the event listeners should work.

<img src="./images/debugging-events-assessment.gif" width="700px">

## Setup

Your instruction team will provide a link for you to create your assessment repository. Once your repo is created, clone it to your machine.

1. Make sure you are in your `workspace` directory.
1. `git clone {github repo SSH string}`.
1. `cd` into the directory it creates.
1. `code .` to open the project code.
1. Use the `serve` command to start the web server.
1. Open the URL provided in Chrome.

Make sure your Developer Tools are open at all times while working on this project. Use the messages provided in the Console to determine what code needs to be fixed or implemented, and use breakpoints in the Sources tab to step through your code as you debug.

## Vocabulary and Understanding

Before you click the "Complete Assessment" button on the Learning Platform, add your answers below each question and make a commit.

1. When a child is clicked on in the browser, which module contains the code that will execute on that event happening? Can you explain the algorithm of that logic?
   > The Kids.js module constains the code that executes when a child is clicked. First, the Kids() function iterates through the list of children from the database, to create an HTML string that is rendered as an ordered list in the DOM. Each list item includes data attributes that store information about the child, such as their wish. An event listener identifies which element on the webpage was clicked, then checks to see if the clicked element has a data-type of "kid". If so, it retreives relevant data from the element's data attributes and uses it to display a dynamic message based on the user's selection.
2. In the **Pairings** module, why must the `findCelebrityMatch()` function be invoked inside the `for..of` loop that iterates the kids array?
   > The arguments of the findCelebrityMatch() function are different on each iteration. The for loop provides a new kid object each time, and that object is passed into the function as an argument.
3. In the **CelebrityList** module, can you describe how the name of the sport that the celebrity plays can be displayed in the window alert text?

   > Similar answer to question one. The Celebrities() function iterates through the list of celebrities in the database, by converting each object to an HTML string. Data attributes (such as data-sport) are then added to each list item to store the celebrity's sport. In this instance, the event listener identifies if the dataset of a clicked object matches a data type of "celebrity". When a match is found, the program retrieves the celebrity's name and sport using the element's dataset properties (e.g. dataset.sport, and dataset.name) and displaying via a window alert.

4. Can you describe, in detail, the algorithm that is in the `main` module?
   > Main.js imports the functions Kids(), Celebrities(), and Pairings() from their respective modules. Each of these functions returns an HTML string representing a portion of the application. A maincontainer variable is created who's value targets the "container" element from the DOM. A variable called "applicationHMTL"is created to store the HTML structure of the application. This is built by invoking each imported function and combining thier returned HTML strings into a sngle template. The inner HTML of the container in the DOM, is then replaced with the applicationHTML.
