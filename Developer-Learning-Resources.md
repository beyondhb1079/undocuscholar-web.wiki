**Note**: This page assumes you are familiar with coding, the terminal, and Git. Refer to [Getting Started on Development](Getting-Started-on-Development) otherwise. Additionally, you must be [set up](Dev-Setup) for your team.

# Development Teams
There are 3 development teams in the project:
* Web
  * Front end - Deals with what the user sees
  * Back end - Deals with providing the data to the front end and mobile apps
* Android
* iOS

As of January 2017, only the Web application is in development.

In any case, each team uses its own set of tools/languages apart from the terminal and Git. Each team also has its own repository as the code is independent of each other. For the team you choose to contribute to, it's important to familiarize yourself with their code base and the languages/tools used. Each

Additionally, each team has its own Wiki for documentation specific to the project. Any documentation that pertains to all repos will be found in this Wiki however.

## Web Development
**Repository**: https://github.com/beyondhb1079/undocuscholar-web

The web application consists of a full-stack web framework called Django. "full-stack" just means that it manages the data itself to the website you see and interact with and also manages the web interface. The web team is divided into two: the frontend and backend subteams. The frontend subteam deals with the user interface and interaction whereas the backend subteam deals with managing the data and providing an API the Android/iOS teams can use. Listed here is learning material relevant to web development.

### Python
This is the programming language Django is built on top of. If you're not familiar with Python, [Codecademy](http://codecademy.com/learn/python) has a great interactive tutorial to get you familiar with it. It should be easy to follow for any programmer. Do note however, this tutorial uses Python 2, whereas our project uses Python 3. The syntax is similar enough to use this tutorial, but do note the [differences](http://sebastianraschka.com/Articles/2014_python_2_3_key_diff.html). Additionally, it should be pretty easy to Google how to do anything in Python.

#### How to Contribute
As you're learning Python you should take a look at our code, explore around, try to make sense of what you see (at least understanding the syntax), and review pull requests, commenting on code, asking questions for understanding, etc. Having someone with limited knowledge of the code commenting on new code helps everyone write better code.

#### Next Steps
Explore the code and ask questions. If there are any [pull requests](https://github.com/beyondhb1079/undocuscholar-web/pulls), view them and ask about any Python syntax you don't understand (Don't worry if you don't understand the Django framework library yet).

### Django
This is the web framework our app is built on top of. You'll see why we chose to use this framework once you follow the [Django tutorial](https://docs.djangoproject.com/en/1.9/intro/install/). Django is also well documented so anything you want to do that Django might already provide is on there.

#### How to Contribute
As you're learning Django, as before, you should take a look at the code base, explore around, try to make sense of what you see, and review pull requests, comment on code, ask questions for understanding, etc. Having someone with limited knowledge of the code commenting on new code helps everyone write better code.

#### Next Steps
Learn about HTML/CSS if you're doing frontend development and Restful APIs if you're doing backend development.

### URIs
HTTP is the basic protocol of internet as seen by a web browser or a web application so it's good to understand how the URLs are formed. Check the [Wikipedia article](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) to learn all about it.

### HTML/CSS (Front End)
The Django tutorial may have assumed basic knowledge of HTML. In any case, the frontend team needs to be familiar with HTML, CSS and Javascript. [Codecademy](https://www.codecademy.com/learn/all) has a great tutorials for these and it's easy to experiment with.

### Restful API (Back End)
Essential to understanding how the data the web app has is named and will be provided to mobile apps is understanding what a _Restful API_ is. Check out the [REST API Tutorial](http://www.restapitutorial.com/) to learn all about REST APIs. Then, checkout the [Django REST Framework Tutorial](http://www.django-rest-framework.org/tutorial/1-serialization/) to learn about the REST framework we are using for UndocuScholar. Additionally, you'll see the word JSON a lot in these tutorials, it's basically syntax for describing content, but feel free to look more into it.

## Android Development
**Repository**: https://github.com/beyondhb1079/undocuscholar-android

See [Developer Learning Resources](https://github.com/beyondhb1079/undocuscholar-android/wiki/Developer-Learning-Resources) in the Android repository.

## iOS Development
**Repository**: https://github.com/beyondhb1079/undocuscholar-ios

See [Developer Learning Resources](https://github.com/beyondhb1079/undocuscholar-ios/wiki/Developer-Learning-Resources) in the iOS repository.