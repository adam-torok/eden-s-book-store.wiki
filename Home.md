# Welcome to the eden-s-book-store wiki! 💡

Sorry, yet i didnt upload the restapi yet

Eden’s Book Store is a web app, where you can review some books, add rating to them. It is fully responsive, built mainly for mobile devices, but looks cool on tablets, and desktop view too.

![asd](https://media.giphy.com/media/lPdL3JVTRpAFgY4s8N/giphy.gif)
![](https://media.giphy.com/media/iIkKmIdbZoPvqBgV4l/giphy.gif)

_Sorry for poor gif quality_
🤷🏼‍♀️


# Goal 
I’ve created this project mainly for learning Vue and the basics of creating a REST API. I managed to implement the CRUD operations in this side project of mine, which allows you to Create a new book, Read every or a single Book, Update them and even delete them.


# Used stuffs from CDN 

I used google fonts for my Pangolin font imported via CDN. This font is a little bit more playful, that’s why I chose it <br>
For the animations I used animate.css 3.5.1 which is an older version for animate.css - but I used it before and the new versions are stinky for me <br>
For the various icons I used fontawesome which is just the best even for free users. <br>
I used tailwindcss as a CSS library, which looks better than Bootstrap in my opinion.

# The frontend has a structure like this 

View —> Have the main functions for calling an api, which is imported to the view.
	—> It has all the needed components, and the functions, and needed data is passed as props into them
	—> Every view have a router using Vue Router - thus if you want to check a single book than the route will be edenbookstore/Book/3 

Components ---> All the needed data is passed as a props, but each individual components have filters, and other methods as needed.

Routes —> Basically an array of route objects

Storage —-> Have all the images I will need for the ‘brand’

Api —> Contains all the needed endpoints, and the functions needed, I’m using fetch in a simple way, thus makes it easier to read code

I didn’t comment my code, wanted to write it as clean as possible so comments are not needed. (Except any todos on the run)

# Some thoughts on the REST API.

The rest API is built in PHP with RedBean ORM for a cleaner architecture.
 I didn’t use any php routing in the REST api, because I used vanilla PHP without any frameworks. Anyway I created and modified a htaccess file that does the routing for me, (basically deletes the .php from every page, and helps reads easier endpoints like http://restapi.com/Book/35 - that reads the book of the id of 35. <br>
<br>
**Example response for a simple call for a book of id 35 - it's good old JSON**

{
"id": "35",
"authorId": "0",
"title": "Games You Can Play With Your Pussy",
"desc": "Games You Can Play With Your Pussy and lots of other stuff cat owners should know. Hilarious, humorous book that will leave every cat-lover rolling with laughter. Includes Naming Your Pussy, How to Feed Your Pussy, Sleeping with Your Pussy, Disciplining Your Pussy, How to Handle A Hot Pussy and lots more. Very entertaining but it helps to have a somewhat perverted sense of humor.",
"cover": "https://static.boredpanda.com/blog/wp-content/uuuploads/worst-book-covers-titles/worst-book-covers-titles-7.jpg",
"author": "Morgan Kody",
"rating": "4",
"genre": "Educational",
"time": "2020-08-14 21:53:58"
}

# What I’ve learned - 

I’m going to make and use a REST api if possible - makes our lives better <br>
Explored how components can communicate with eachoter in Vue <br>
Simplicity is our friend <br>
ORM is just fantastic, if you’re tired of writing the same query but for different objects. <br>
Clean code rocks 🤘🏼 <br>
If needed, don’t be lazy to implement some CSS methodologies like BEM, because on the long run, it will pay off <br>


# In the future,  <br>
I want to implement some simple search on the home page, filtering the books,
<br>
I’d like to create authors and create the relationships between books and authors, 
<br>
Maybe a simple authenticate system using Firebase
<br>
Do a Polling, so if there’s new book added, send a notification to the users via the js notification library
<br>

![](https://ouch-cdn.icons8.com/preview/331/b9127302-6604-41ce-a59d-28e341b4cc3d.png)

