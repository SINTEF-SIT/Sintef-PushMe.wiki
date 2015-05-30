_In this page we will have a look at the code and logic behind PushMe, and we will try to explain the core functionality so that further developement and extensions of the system will be easier._  

### General information
There are a few things that you need to know before starting doing changes to the system. First of all you probably want to have a look at the Play Framework basics. If you're not familiar with i.e. routes you might have a hard time understand what is going on in the system. It's also reccomended to have some knowledge with Java and some basic web design. For this we're mainly using HTML, Javascripts and CSS. There's also some Scala code in the system, but you won't need to know too much of that.  
Here is a few links you might find helpfull:  
* [Getting started with Play](https://www.playframework.com/documentation/2.2.x/NewApplication)
* [Learn HTML](http://www.w3schools.com/html/)
* [Style with CSS](http://www.w3schools.com/css/default.asp)
* [Do magic with Javascripts](http://www.w3schools.com/js/default.asp)

Congratulations! You are now ready to [install](/IT2901PhysicalActivity/Sintef-PushMe/wiki/Installation-manual) PushMe and do [whatever](/IT2901PhysicalActivity/Sintef-PushMe/wiki/Apache-license-2.0) changes you'd like.


# Logic description 
This chapter will contain a description of each part of the system. It will tell you how they were implemented, what code languages were used, and which elements are dependent on eachother.

## The main template
In play it's common to use a [Scala main template](https://www.playframework.com/documentation/2.0/ScalaTemplateUseCases). We have called this `main.scala.html` and in this html file we add all imports (javascripts, css etc.) along with elements that will be shown on most of the pages in the application. We will not go into too much detail on the scala templates and the magic use of the `@` since you already know this so well (unless you skipped the tutorials on the top).  
  
Anyways, the way refer to stuff in the head of the page is by using routes. We can simply use the `@routes.Assets.at("PATH/TO/FILE.type")"` Here's an example of links to Bootstrap CSS and JQuery Javascript in the main head:  

```html
<head>
...
<link href="@routes.Assets.at("stylesheets/bootstrap.min.css")" rel="stylesheet">
<script src="@routes.Assets.at("javascripts/jquery.js")"></script>
...
</head
```
  
This might look a bit weird if you're new to routes, but if you have a look in the `conf/routes` file you'll see a route there which looks like this: `GET   /assets/*file   controllers.Assets.at(path="/public", file)`. This helps us locate our assets in the public folder by setting the path.
  
In the main view we have several other elements that is hardcoded into the template and therefore shown on several pages. These elements are the navigation bar, the footer, a calendar, a list over user activities and pedometer recording and a counter for calories burned. We'll have a look at each of these, and some of them will be more thoroughly described later in the wiki.

#### Navigation bar
The navigation bar is the fixed bar on top of the screen. Here you can see a list of buttons which all redirects to a certain page. You might also have noticed that the buttons really are html links that are styled with bootstrap classes to look like buttons, like this `<a class="btn">...</a>`. The button then links to a certain route `href="/<route>"`, and if the route is set in `conf/routes` like this: `GET   /<route>   controllers.RandomController.method()` Play will know which Java method to call upon.  
As an example we can see the flow in system when the Dashboard button is clicked.  
User clicks the button:
```html
<a class="btn" href="/dashboard">Dashboard</a>
```
Play then looks through the router after a ` GET   /dashboard` and sees than it shall call upon `DashboardController.dashboard()`:
```java
 	@Security.Authenticated(Secured.class)
	public static Result dashboard() {
		User user = ProfileController.findUser();
		TreeMap<User, Integer> leaderboard = StatisticsController.updateLeaderboards();
                return ok(dashboard.render(user, 
        		Tips.all(), 
        		0.0 , 
        		StatisticsController.getGoals(user), 
        		leaderboard, UserActivityController.getRecentUA(), 
        		UserActivityController.findPedoRecordings(), 
        		StatisticsController.getTopLeaderboard(leaderboard), 
        		surveyChecker(user),
        		surveyIds,
        		StatisticsController.updateMonthLine()));
    }
```
The method returns a Result which then renders the Dashboard site. You can see the render method takes alot of arguments. This is because the `dashboard.scala.html` file has this many parameters, and as you already know these can then be used in the view by using the scala magic. Here's an example on how to call on a paramter in a view:
```html
@(title:String)
<html>
<head>
<title>@title</title>
...
```