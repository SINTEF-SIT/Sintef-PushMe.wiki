_In this page we will have a look at the code and logic behind PushMe, and we will try to explain the core functionality so that further developement and extensions of the system will be easier._  

### General information
There are a few things that you need to know before starting doing changes to the system. First of all you probably want to have a look at the Play Framework basics. If you're not familiar with i.e. routes you might have a hard time understand what is going on in the system. It's also reccomended to have some knowledge with Java and some basic web design. For this we're mainly using HTML, Javascripts and CSS. There's also some Scala code in the system, but you won't need to know too much of that.  
Here is a few links you might find helpfull:  
* [Getting started with Play](https://www.playframework.com/documentation/2.2.x/NewApplication)
* [Learn HTML](http://www.w3schools.com/html/)
* [Style with CSS](http://www.w3schools.com/css/default.asp)
* [Do magic with Javascripts](http://www.w3schools.com/js/default.asp)

Congratulations! You are now ready to [install](/IT2901PhysicalActivity/Sintef-PushMe/wiki/Installation-manual) PushMe and do [whatever](/IT2901PhysicalActivity/Sintef-PushMe/wiki/Apache-license-2.0) changes you'd like.


# The code and logic behind PushMe
This chapter will contain a description of each part of the system. It will tell you how they were implemented, what code languages were used and which elements are dependent on eachother.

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
As we're using Bootstrap for the design of our page it's both responsive and mobile-friendly. By minimizing the browser screen to mobile size, the navigation bar collapses and the buttons are ordered in a dropdown list instead of a straight line. This is done by using the Bootstrap `navbar` classes.

#### Calendar
The calendar has an important part in the system. It's made by cosumizing a JQuery [datepicker] (https://jqueryui.com/datepicker/). This costumization has been done in the `jquery-ui-1.9.2.custom.js` file and the `jquery-ui-1.9.2.custom.css` file.  
The main functionality of the calendar is to give a date as an output when a date cell in the calendar is selected. This is acomplished by adding a custom javascript in our `pushme.js` file that looks like this:
```javascript
/*Use date checked in the calendar*/
$(function () {	
	$("#datepicker").datepicker({
		inline: true,
		dateFormat: 'yy-mm-dd',
		onSelect: function () {
			date = this.value,
			$('.date').val(this.value),
...
```
What we do here is using JQuery to find the classes that needs a date as input and give them this as a value.
In this particular case we're setting the date in a `date` class which is contained in the forms where we're registering the user activities and the pedometer recordings in `userActivity.scala.html`. We'll look more into this later.

#### Daily activities
Under the calendar there's a box called Daily Activities. This contains two lists. One that displays pedometer recordings registered on the selected day in the calendar, and one that shows the activites.  
This is accomplished by taking in the needed information as paramters in the document : `activities: List[UserActivity], userSteps: List[UserSteps]`. These lists is iterated and displayed with an simple scala for-loop. I.e:
```html
...
@for(a <- userSteps){ <td class="@a.date.format("yyyy-MM-dd") daily-activity"> a.steps </td> }
...
```
Since we only want the list to display the activities from the day selected in the calendar, we have added a few more lines in our calendar script:
```html
...
			$('tbody tr:has(div.daily-activity)').hide(),
			$('tbody tr:has(div.'+ date +')').show(),
			$('tbody tr:has(div.daily-pedo)').hide(),
			$('tbody tr:has(div.pedo-'+ date +')').show(),
...
```
By giving the table cells each a class according to their `date` field, we can with JQuery first hide alle rows, then find the ones that contain the selected date, and show them. The same process is done with the pedometer list.  
There is also a table cell that has a delete button that gives the user the possibility to delete the activity or pedometer recording in that row.  
Here's the flow in the system by doing so:.
User clicks the button:
```html
...
<button onclick="deleteUA(@a.id)">Delete</button>
...
```
Button calls on the `deleteUA()` javascript method:
```javascript
function deleteUA(id){
	$.post("/useractivity/delete/"+id, function( data ) {
		});
	location.reload();
}
```
Play then looks through the router after a ` POST   /useractivity/delete/:id` and sees than it shall call upon `UseractivityController.deleteUA(id:)`:
```java
public static Result deleteUA(Long id) {
    	UserActivity.find.ref(id).delete();
    	return controllers.UserActivityController.useractivity();
    }
```
By using a javascript to call upon the router we don't have to render the entire page again, and the list with activities are then updated dynamically. The procedure for deleting pedometer recordings is the pretty much the same, only with a route and methods with other names.

#### Calories burned
The next module on the main view is a box where the amount of calories burned on the selected day is displayed. This is done simply in the front-end by adding even more lines to our sweet calendar javascript code.
```javascript
...
			sum = 0,
			//Calculate burned calories
			$("."+date).each(function() {
			    var value = $(this).text();
			    if(!isNaN(value) && value.length != 0) {
			        sum += parseFloat(value);
			    }
			}),
			$(".pedo-"+date).each(function() {
			    var value = $(this).text();
			    if(!isNaN(value) && value.length != 0) {
			        sum += parseFloat(value);
			    }
			}),
			//values taken from http://www.livestrong.com/article/238020-how-to-convert-pedometer-steps-to-calories/
			$('.calories').text(Math.round((sum/2100)*99.75));;
...
```
It takes the values from the displayed pedometer and activity cells and summarizes these values, and then display this value in a ´calories´ class.

## Index
Let's backtrack a little. Back to before the user is even able to render the main view. The front page `index.scala.html` is the first thing the user interracts with when entering the web application. This page has the same navigation and footer as in main, but the difference is that it has another set of buttons and therefore it can't use the main template. These buttons take you to either a login form, a signup form or let's you change the language of the system.

#### Multi language
You might be familiar with the term `i18n` from the Play documentation already. This is integrated as an feature in the Play Framework and let's us change the language of the system in an easy and structured way. This is done by creating a language file in the `/conf` directory, i.e. like this `conf/messages.en` and `messages.no`. You can see that we let the file end with the language code so that Play can recognize which language it is representing.  
In this file we can then define several String values that will be called upon when generating the webpages. Here's an example from our english language file:
```html
index.login=Login
```
And an example from our norwegian language file:
```html
index.login=Logg inn
```
When coding the webpages we then simply call on these strings whenever we need to enter some text. Here's the scala code to do this:
```html
@Messages.get("index.login)
```
In the navbar we have buttons, represented by flag images, which can be clicked to change the language.
The flow in the system to change the language looks like this:
User clicks the button:
```html
@helper.form(routes.LanguageController.changeLanguage("no")){<button type="submit"/>Norwegian</button>}
```
This introduces us to a new way of calling on our back-end methods. By using scala to generate a `<form action="/lang/no" method="POST">...</form>` we're able to submit the form with a submit button and calling on the correct method throught the router.
```java
public class LanguageController extends Controller {

	public static Result changeLanguage(String lang){
		Controller.changeLang(lang);
		return IndexController.index();
	}	
}
```
As you can see the `changeLanguage()` method takes the String argument and decides which language the system should be set to, before it renders the index page with the correct language Strings.

#### SignUp
Now that the you understad what is written on the page, you'll want to enter the application. But first you'll need to register an account. The sign up view is hardcoded as a Bootstrap modal into the index page but is hidden until the user clicks the sign up button. Here's the flow in the system when a user creates a new account:
The user clicks the sign up button:
```html
...
<a class="btn">@Messages.get("index.register")</button>
...
```
The Bootstrap modal pops up and the user goes through three stages where some login and general information needs to be entered in a form. The user then click the submit button to submit the form:
```html
@helper.form(routes.SignupController.createUser()) {
...
<button type="submit">@Messages.get("index.submit")</button>
}
```
The router finds the correct java method and uses a `.save()` method to create the new user in the database.
```java
    public static void generateUserModules(String email){
    	List<Module> allModules = Module.find.all();
    	for(Module i : allModules){
    		UserModule module = new UserModule();
    		module.clickCounter = 0;
        	module.user = User.find.byId(email);
        	module.module = i;
        	module.save();
    	}    	
    }
```

#### Login
Now that we have a user registered in the database we're ready to log into the system. Like the SignUp modal we also have a LoginIn modal that shows when clicked on the login button in the navbar. This time the user need to enter the email and the password he/she entered during the registration process. The flow in the system is like this:
The user enters the email and the password and then click the submit button to submit the Login form:
```html
@helper.form(routes.LoginController.authenticate()) {
...
<button type="submit">@Messages.get("index.submit")</button>
}
```
The router finds the correct java method and checks if the email and password exist and correspond:
```java
    public static Result authenticate() {
        Form<Login> loginForm = Form.form(Login.class).bindFromRequest();
        if (loginForm.hasErrors()) {
            return badRequest(login.render(loginForm));
        } else {
            session().clear();
            session("email", loginForm.get().email);
            if(User.find.byId(loginForm.get().email).isAdmin == false){
            	return redirect(routes.DashboardController.dashboard());
            	} else {
            		return redirect(routes.AdminController.adminDashboard());
            	}
        }
    }
```
If any error occur the user is returned to the login view, or else it's redirected to either the dashboard view or to the admin view if the user has the field `isAdmin==true` and has administrator privileges. A session is also created in the browser chache that holds onto the email of the logged on user. There need to be an session for the user to be able to use certain methods. We'll look into that now.

#### Security and sessions
As mentioned above, a session is created when a user logs on. To make sure only logged on user are able to use the system, we have created a `Secured` controller. This controller extends Play's `Security.Authenticator` and checks if there's a session every time it's called upon.
```java
public class Secured extends Security.Authenticator {
    @Override
    public String getUsername(Context ctx) {
        return ctx.session().get("email");
    }
    @Override
    public Result onUnauthorized(Context ctx) {
        return redirect(routes.LoginController.login());
    }
}
```
As you can see there's two methods in the class. one to check for the session, and one to handle the situation if there happen to be no session. `getUsername()` returns the logged on user, while `onUnauthorized()` renders the login view.  
This class is easily used to restrict methods by adding it on top of them:
```java
@Security.Authenticated(Secured.class)
    public static Result RandomMethod(){
...
```
## Step registration
The system is mainly baseed upon the possibility to register steps acquired either through activities or pedometer recordings. Therefore we needed to implement two modules that could accomplish this.
#### User activities
To be able to register activities we needed first of all to display a list of lots of activities. Theses activities were already populated in the database by running our `physact_insert.sql` script in MySQL.
Once again we used some scala code to iterate through the list. We generated then one hidden cell with a `date` class (remember it from the calendar chapter?), one for minutes input, one for a range slider for the intensity and one for the submit button. 
```html
@(...activities:List[Activity])
<html>
...
@for(a <- activities) {
@helper.form(routes.UserActivityController.createUserActivity(a.name)) {
...
``` 
The user will then have to fill the form with the duration of the activity in minutes and choose the intensity of the activity on a slider that gives an output 1-3. When submitting the form the router find and calls upon the `createUserActivity()` method in the controller to create a new UserActivity object.
```java
    @Security.Authenticated(Secured.class)
    public static Result createUserActivity(String a){
    	Form<UserActivity> newUA = form(UserActivity.class).bindFromRequest();
    	Timestamp date = new Timestamp(newUA.get().date.getTime());
    	newUA.get().date = date;
    	User user = User.find.byId(request().username());
        newUA.get().belongsTo = user;
        newUA.get().activity = findActivityByName(a);
    	if(newUA.hasErrors()) {
    		return redirect(routes.IndexController.index());
        } else {
        //Multiply the minutes with the correct step factor, according to the intensity
        if(newUA.get().intensity == 1){
        	newUA.get().steps = newUA.get().steps * newUA.get().activity.low_intensity;
        }else if(newUA.get().intensity == 2){
        	newUA.get().steps = newUA.get().steps * newUA.get().activity.medium_intensity;
        }else if(newUA.get().intensity == 3){
        	newUA.get().steps = newUA.get().steps * newUA.get().activity.high_intensity;
        }
        UserActivity.save(newUA.get());
        updateUserTrophies(user);
        return redirect(routes.UserActivityController.useractivity());
        }
    }
``` 
Since an activity can have up to three intensities, the Activity model also have three intensity fields (int). In the controller we therefore check what kind of intensity the user chose in the form, and from that calculate how many steps the duration of the activity (in minutes) are worth in steps.

#### User steps
The registration of the pedometer recordings are more straight forward. Here we only needed one table row and one form for creating a new UserSteps object.
```html
...
@helper.form(routes.UserActivityController.addSteps()){
	<input type="hidden" name="date" class="date" />
	<input type ="number" placeholder="@Messages.get("main.steps")" required />
	<button type="submit" style="height:30px;">@Messages.get("useract.add")</button>
	}
...
```
After entering the number of steps, and selecting the date in the calendar, the user clicks the submit button and the router calls on the `addSteps()` method.
```java
    @Security.Authenticated(Secured.class)
    public static Result addSteps(){
    	Form<UserSteps> newSteps = form(UserSteps.class).bindFromRequest();
        	Timestamp date = new Timestamp(newSteps.get().date.getTime());
        	newSteps.get().date = date;
        	User user = User.find.byId(request().username());
        	newSteps.get().belongsTo = user;
        	UserSteps.save(newSteps.get());
        	updateUserTrophies(user);
            return redirect(routes.UserActivityController.useractivity());
        }
    }
```
The new UserSteps object is created and the list of steps and activities in the main view are updated (see the [Main template](Technical-documentation#the-main-template) chapter).

## Goals and trophies
To increase the user's motivation to be more active and register more steps, we have created goals. These goals are weekly and monthly based and holds a set number of steps the user should try to reach within a timeframe. Since we have five activity levels a user can have, there are also five different goals with five different goal requirements for each type.  
When a user logs into the application, a `getGoals()` method is run in the Statistics controller, and this method will by default run another method called `autoCreateGoals()`. If there are no goals within the current period of time, the method will create a new Goal object.
```java
    public static void autoCreateGoals() {
		//Checks if there are a goal for this period, creates new if not!
    	boolean weekCheck = false, monthCheck = false;
    	List<Goal> goals = Goal.find.all();
    	Calendar weekCal = Calendar.getInstance();
    	weekCal.set(Calendar.DAY_OF_WEEK, weekCal.getActualMaximum(Calendar.DAY_OF_WEEK));
    	Calendar monthCal = Calendar.getInstance();
    	monthCal.set(Calendar.DAY_OF_MONTH, monthCal.getActualMaximum(Calendar.DAY_OF_MONTH));
    	SimpleDateFormat fmt = new SimpleDateFormat("yyyyMMdd");
		for (Goal g: goals) {
			if (g.type.equals("week") && fmt.format(g.end).equals(fmt.format(weekCal.getTime())))
				weekCheck = true;
			else if (g.type.equals("month") &&  fmt.format(g.end).equals(fmt.format(monthCal.getTime())))
				monthCheck = true;
		}
		if (weekCheck == false) {
			for (ActivityLevel al: ActivityLevel.find.all()) {
				Goal.createWeekGoal(al.description);
			}
		} if (monthCheck == false) {
			for (ActivityLevel al: ActivityLevel.find.all()) {
				Goal.createMonthGoal(al.description);
			}
		}
    }
```
To give the user another motivational boost, we have also implemented a ranking system, where users are compared by how many trophies they have. A Trophie is a model that users are rewarded if they reach one of they're goals. One trophy for a weekly goal, and two trophies for a monthly goal. The `updateUserTrophy()` method is called on whenever a user registeres an activity or steps.This will then check if the user has reached the goal requirements and if the user already has a trophy from this period. 
```java
public static void updateUserTrophies(User user) {
    	List<Goal> goals = Goal.all();
    	List<UserActivity> userActivities = findUserActivities();
    	List<UserSteps> userSteps = findPedoRecordings();
    	Calendar cal = Calendar.getInstance();
		cal.set(Calendar.DAY_OF_MONTH, cal.getActualMaximum(Calendar.DAY_OF_MONTH));
    	Date monthCheckDate = cal.getTime();
    	cal = Calendar.getInstance();
    	while (cal.get(Calendar.DAY_OF_WEEK) > cal.getFirstDayOfWeek()) {
    	    cal.add(Calendar.DATE, -1);
    	}
    	double weekSteps = 0;
    	double monthSteps = 0;
    	for(UserActivity ua: userActivities) {
			if (ua.date.after(cal.getTime())) {
				cal.add(Calendar.DATE, 7);
				if (ua.date.before(cal.getTime())) 
					weekSteps += ua.steps;
				cal.add(Calendar.DATE, -7);
			} if (DateUtils.isSameDay(ua.date, monthCheckDate))
				monthSteps += ua.steps;
		}
    	for(UserSteps us: userSteps) {
    		if (us.date.after(cal.getTime())) {
				cal.add(Calendar.DATE, 7);
				if (us.date.before(cal.getTime())) 
					weekSteps += us.steps;
				cal.add(Calendar.DATE, -7);
			} if (DateUtils.isSameDay(us.date, monthCheckDate))
				monthSteps += us.steps;
		}
    	for (Goal g: goals) {
    		if (g.activityLevel.description.trim().equals(user.current_al.trim())) {
    			if (g.type.equals("week")) {
    				cal.add(Calendar.DATE, 7);
    				if (g.steps <= weekSteps && !trophyGained(user, cal.getTime())) {
    					Trophy.createTrophy(1, "Week trophy: " + cal.getTime().toString(), cal.getTime(), user);
    				}
    			} if (g.type.equals("month") ) {
    				cal = Calendar.getInstance();
					cal.set(Calendar.DAY_OF_MONTH, cal.getActualMaximum(Calendar.DAY_OF_MONTH));
    				if (g.steps <= monthSteps && !trophyGained(user, cal.getTime())) {
    					Trophy.createTrophy(2, "Month trophy: " + cal.getTime().toString(), cal.getTime(), user);
    				}
    			} 
    		}
    	}
    }
```

## Dashboard
The dashboard is the first view the system renders after a user has logged in. We wanted the dashboard to be as clean as possible, så we decided to have as few elements as possible. We ended up implementing a Bootstrap progress bar that displays the users step progression towards a daily goal, a slider with some helpfull tips, and a modal for the user to answer surveys in.

#### Progress chart
We chose to use a Bootstrap progress bar since it was really easy to costumize, and needed minimal with inputs. 
The main function with the progress bar is to make it grow according to our precentage input. This was done by giving the input to the `width` CSS style through some scala code.
```html
@(...goals: List[Goal], monthlySteps:List[Integer])
<html>
...
<div class="progress-bars">
<h1>Daily progress</h1><h2>@monthlySteps.last / @{math round(goals.get(0).steps/7)} steps - @{math round(monthlySteps.last/(goals.get(0).steps/7))*100}%</h2>
<div class="progress" style="height:100px;margin-top:10px;background:grey">
  <div class="progress-bar" role="progressbar" aria-valuenow="60" aria-valuemin="0" aria-valuemax="@{goals.get(0).steps/7}" style="width:@{(monthlySteps.last/(goals.get(0).steps/7))*100}%;">
  </div>
</div>
```
The trick here was to get the daily goal, which was done by taking `goals.get(0)`, a random weekly goal, and divide it by seven. Then we needed the number of steps recoreded for today, and that was done by using `monthlySteps.last`. _(BUG: returns last recorded step reg, not necessary recorded today)_

#### Survey submitting
As the admin are able to create and deploy serveys to the users, we needed an obvious place to display it. We decided therefore to set it on top of the dashboard. This is a modal that will only display when the user has a survey waiting to be answered. This was accomplished by having a `surveyChecker()` method in the DashboardController that would create a list of surveys waiting on the user, and this list were put into the dashboard as an argument.
```java 
public static List<Survey> surveyChecker(User user){
		List<Survey> surveys = new ArrayList<>();
		surveyIds = new ArrayList<Long>();
		List<SurveyAnswer> allSurveys = SurveyAnswer.find.all();
		for(SurveyAnswer i : allSurveys){
			if(i.user.equals(user) && i.answered == false){
				surveys.add(i.survey);
				surveyIds.add(i.id);
			}
		}
		return surveys;
	}
```
A scala if-sentence checked if the list were empty or not and would generate the code only if there were surveys waiting.
```html
@if(!surveys.isEmpty()){...}
```
The survey form consist of five questions with three options/answers each. We made therefore a field for all questions and options in the Survey model and five integer fields in the SurveyAnswer that could go up to 3. These integer field would then represent the three options for each question. When generating the form where the user should answer the survey, we face the radio buttons the values 1-3 in order, so that we could later easily see what option they had chosen. Here's an example from a question in the survey form:
```html
@(...surveys:List[Survey])
...
      <h3>@surveys.get(0).question1</h3><br>
      <input type="radio" name="question1" value="1">@surveys.get(0).option1_1<br>
      <input type="radio" name="question1" value="2">@surveys.get(0).option2_1<br>
      <input type="radio" name="question1" value="3">@surveys.get(0).option3_1<br>
...
```
When submitting the form the router would call on the `answerSurvey()` method that updated the already existing SurveyAnswer object with the answers and set `answered=true`. 
```java
	@Security.Authenticated(Secured.class)
	public static Result answerSurvey(Long id){
		Form<SurveyAnswer> form = Form.form(SurveyAnswer.class).bindFromRequest();
		SurveyAnswer oldSurvey = SurveyAnswer.find.byId(id);
		form.get().answered = true;
		form.get().user = oldSurvey.user;
		form.get().survey = oldSurvey.survey;
		SurveyAnswer.update(id, form.get());
		return redirect("/dashboard");
	}
```

#### Tips
The last elemnt on the Dasboard page is a slider displaying motivational tips. For the slider we user Bootstrap Carousel. This were easily customizable by using scala code to iterate through our list of tips. This list were generated in the controller simply by calling on `Tips.all()` as an argument when rendering the page.

## Statistics
The user should be able to see some basic statistics, therefore we decided to implement an Statistics view. In this view the user can see a [Morris](https://morrisjs.github.io/morris.js/index.html) donut chart that shows what activities he/she has been doing the most, and two [Morris](https://morrisjs.github.io/morris.js/index.html) line charts that display step registrations and the goals. One for daily steps and one for monthly. The Morris charts requires us to import the `morris.min.js` and `raphael-min.js` javascripts.  
These charts are mainly dependent on the inputs `monthLineData: List[Integer]` and `yearLineData: List[Integer]`. To customize these graphs we hardcoded some javascripts in the body of the scala.html document and then used scala code to get what inputs we needed.  
  
The `monthLineData` list is created in the StatisticsController. There it is populated with 30 ordered values that shall represent steps for the last 30 days. `monthLineData.get(29)` will then be the steps registered today, and `monthLineData.get(0)` the steps registered 30 days ago. 

## Leaderboard
As mentioned earlier we have implemented a ranking system based on the number each user has aquired. To let the users compare eachother and see their progression we have made a Leaderboard view. In this view we have simply iterated through a `leaderboard` Map that holds users and their trophy amount and is ordered in the back-end so that the one with most trphies is on top. This is how easy we have done it:
```html
@(...leaderboard: Map[User, Integer], averageSteps: Map[User, Integer])
<html>
...
				@for((leaderboardUser, score) <- leaderboard) {
				@if(leaderboardUser.isAdmin == false){
					<tr>
						<td>@{counter+=1;counter}</td>
						<td>@leaderboardUser.name</td>
						<td>@score x<i class="fa fa-fw fa-trophy"></i></td>
						<td style="width:10%">@averageSteps(leaderboardUser)</td>
					</tr>
				}}
```
As you might have noticed there is two coloms besides the username and the score. These are coloms to show the rank number and to show the averange steps of the user. The counter for the rank numbering is implemented by importing some java functionality to the document and initializing an Integer variable.
```html
@import java.math.BigInteger; var counter=0
```
The averange steps are produced in the LeaderboardController by summarizing all steps registered from activities and pedometer recordings, and then divided by the number of days since the first registration took place.
```java
	public static Double getAverageUserSteps(User user) {
		Double averageSteps = 0.0;
		Double numberOfSteps = 0.0;
		List<UserActivity> userActivities = UserActivityController.findUserActivities(user);
		List<UserSteps> userSteps = UserActivityController.findPedoRecordings(user);
		Date date = Calendar.getInstance().getTime();
		for (UserActivity ua: userActivities) {
			numberOfSteps += ua.steps;
			if (ua.date.before(date))
				date = ua.date;
		}for (UserSteps us: userSteps) {
			numberOfSteps += us.steps;
			if (us.date.before(date))
				date = us.date;
		} long daysSinceStart = (Calendar.getInstance().getTimeInMillis() - date.getTime()) / (1000 * 60 * 60 * 24);
		if (daysSinceStart < 1)
			daysSinceStart = 1;
		averageSteps = numberOfSteps / daysSinceStart;
		return averageSteps;
	}
```
## Profile
We wanted to give the user the freedom to edit the information that is saved on him/her. Therefore we created a Profile view. This view included a input field for each information registered on the user inside a User form. Email, password, name, dob, height, weight, gender and activity level. The only field we hindered the user from changing was the email field since we didn't think this was an necessity and it would cause more trouble in the database than we'd like.
We populated the field simply by assigning the `value` attribute in each input with values by using scala code:
```html
@(...user:User)
...
@helper.form(routes.ProfileController.updateUser()){
<label class="control-label">@Messages.get("profile.email"):</label>
   <input disabled class="form-control" type="email" value="@user.email" name="email">              
      <br>
<label class="control-label">@Messages.get("profile.pass"):</label>
   <input class="form-control" type="password" value="@user.password" name="password">
...
```
Upon submitting this User form the router called on the `updateUser()` method in the ProfileController. This method acquired all User field from the form and called on a `User.update(Long id,User user)` in the `User` model.
```java
 @Security.Authenticated(Secured.class)
 public static Result updateUser(){
	User current_user = findUser();
	Form<User> filledForm = Form.form(User.class).bindFromRequest();
	User.update(current_user.email, filledForm.get());
	return redirect(routes.DashboardController.dashboard());
}
```
```java
public static String update(String id, User user) {
        user.update((Object)id);
        return ("Your profile has been updated");
    }
```


## Admin
To be able to see the general usage of the system, and for SINTEF to be avble to look into each user, we had to create an admin part. We did that by giving the User model a boolean field called `isAdmin` and as you can seen in the [Login chapter](/Technical-documentation#login) the LoginController checks whether the user is an admin or not. Admin users are redirected to an admin dashboard called `adminDashboard.scala.html`. There are several pages the admin can go to. There is a user statistics page where the admin can see click-tracker values and read answered surveys and there is a survey page where the admin can create, edit and deploy surveys.

#### Click tracking
As mentioned we have something called a click-tracker. It's actually better to call it a Module tracker, since this is a function in the system that let's us track what modules in the system the user interacts with. A Module is a model that represent an element on the siste that the user are able to either click on or hover over. We have also created a UserModule model that includes the name of the element, the user and a counter field that is increased by +1 each time a `clickTracker()` method is called. 
```java
	public static Result clickTracker(String name, String email){
		UserModule module = null;
		User loggedOnUser = User.find.byId(email);
		List<UserModule> moduleList = findUserModules(loggedOnUser);
		for(UserModule i : moduleList){
			if(i.module.name.equals(name)){
				module = i;
				break;
				}
		}
		module.clickCounter++;
		UserModule.update(module.id, module);
		return ok("Click count registered");
	}
``` 
As you can see the method takes two parameters, one to determine which UserModule to update. This method is called by having a `OnClick` or `OnMouseOver` action in the ekement you want to track. This action shall call on the `clickTracker()` javascript function in `pushme.js` and include two arguments, the name of the element and the email of the user.
```javascript
function clickTracker(module, email){
	$.post("/clickTracker/"+email+"/"+module, function( data ) {
	});
}
```
Here is an example on how the tracker could be used:
```html
<div onMouseOver="clickTracker("element-name","user-email")"> YOUR ELEMENT </div>
```
When the element is interacted with the javascript will post a route and the router will then call on the controller method as described over.  
  
The UserModules are created as soon as the user registers the account and is therefore done in the SignUp controller.
```java
    public static void generateUserModules(String email){
    	List<Module> allModules = Module.find.all();
    	for(Module i : allModules){
    		UserModule module = new UserModule();
    		module.clickCounter = 0;
        	module.user = User.find.byId(email);
        	module.module = i;
        	module.save();
    	}    	
    }
```

#### User statistics
On the admin dashboard the admin is presented with a list over all users (excluding admin users). This list is generated as we've' seen earlier by iteration through a list of all users, creating a table where each row has a form that posts a route request when submitted. The list iteration looks like this:
```html
@(...users:List[User])
...
          @for(u <- users){
          @if(u.isAdmin==false){
		<tr>
		   <td>@u.name</td>
		   <td>@helper.form(routes.AdminController.userStatistics(u.email)){
                   <input type="submit" class="btn btn-default" value="Go to">}
                   </td>
		</tr>
		}}
...
```
When a form is submitted the router call upon the ´userStatistics()´ method which renders the ´userStatistics.scla.html´ page, specified for the user by the `u.email`.
```java
@Security.Authenticated(Secured.class)
	public static Result userStatistics(String email) {
		if(ProfileController.findUser().isAdmin == true){
			User user = User.find.byId(email);
			return ok(userStatistics.render(ProfileController.findUser(), 
					user,
					findSurveyAnswers(user),
					findUserModules(user)));
		} else {
			return IndexController.index();
			}        
    }
```
As we see above we take two new arguments when rendering the page, `findSurveyAnswers()` and `findUserModules()`. These are used to generate two lists, one to display the Module tracker values and one to display alle surveys deployed to the user.
```java
public static List<SurveyAnswer> findSurveyAnswers(User user){
		List<SurveyAnswer> surveys = new ArrayList<SurveyAnswer>();
		List<SurveyAnswer> allSurveys = SurveyAnswer.find.all();
		for(SurveyAnswer i : allSurveys){
			if(i.user.equals(user)){
				surveys.add(i);
			}
		}
		return surveys;
	}

public static List<UserModule> findUserModules(User user){
		List<UserModule> userModuleList = new ArrayList<UserModule>();
		List<UserModule> moduleList = UserModule.find.all();
		for(UserModule i : moduleList){
			if(i.user.equals(user)){
				userModuleList.add(i);
			}
		}
		return userModuleList;		
	}
```
yet again we user scala code to iterate throught the lists and creating tables.
```html
@(...surveys: List[SurveyAnswer], modules: List[UserModule])
...
 @for(i <- modules){
      <tr>
         <td>@i.module.name</td>
         <td>@i.module.description</td>
         <td>@i.clickCounter</td>
      </tr>
...

}
@for(i <- surveys){
      <tr>
         <td>@i.survey.name</td>
         @if(i.answered){
         <td><button onclick="showSurvey('survey@i.id')" data-toggle="modal" data-target="#myModal">Open</button></td>
          }else{
         <td><button disabled>Open</button>}</td>
      </tr>
      }
...
```
When clicking the button in the survey list we call on a javascript in `pushme.js` thant shows a modal and populates it's fields with the survey answers.
```javascript
function showSurvey(id){
        $(".surveyModal").hide();
        $("#"+id).show();        
}
```
Back when we rendered the page we created a Bootstrap modal for each SurveyAnswer the user had with an id corresponding to the SurveyAnswer id. Therefore we let the function take the id as an arguemnt to make sure the right modal is displayed.
#### Survey
On the `survey.scala.html` page the admin are presented with a list over all surveys made (PS: surveys, not SurveyAnswers). This list is like any other view generated with some scala code that generates a table and fills every row with information, submit buttons and forms.  
In one cell we have the name of the survey, then one cell with an edit button, then one cell with a deploy button, and in the last one a button to display the answer stats for this survey. On the bottom we also have a button that let's the user create a new survey.
```html
@(...surveys:List[Survey])
...
@for(survey <- surveys){
   <tr>
      <td>@survey.name</td>
      <td><a href="/editSurvey/@survey.id"><input type="button" value="@Messages.get("survey.edit")"></a></td>
      <td><input type="button" onclick="deleteSurvey(@survey.id)" value="@Messages.get("survey.delete")"></td>
      <td><button type="button" onclick="setSurveyIdForDeployment(@survey.id)" data-toggle="modal" data-target="#deploy">Deploy</button></td>
   </tr>
}
...
<a href="/createSurvey"><button" class="btn btn-primary">@Messages.get("survey.creSurvey")</button></a>
...
```
First of all let's have a look at the `createSurvey.scala.html` view. This is rendered after clicking the button above and after the router has called onto the render method.
```java
@Security.Authenticated(Secured.class)
	public static Result createSurvey() {
		if(ProfileController.findUser().isAdmin == true){
			return ok(createSurvey.render(ProfileController.findUser()));
		} else {
			return IndexController.index();
			}        
    }
``` 
This page consist of a Survey form, 20 input fields and a submit button. These fields are taking values for the five questions and the three belonging options. By submitting we're calling on the `createSurveyForm()` method.
```java
public static Result createSurveyForm(){
      Form<Survey> form = Form.form(Survey.class).bindFromRequest();
      form.get().save();
      return redirect("/survey");
}
```
The Survey object is created and the survey table is updated.  
The next we'll do then is to edit an existing survey. We click the edit button in the table and an `editSurvey()` method is called on and renders the `createSurvey.scala.html` page. This page has the same template as `createSurvey.scala.html`, but here every field are populated by scala code and the submit button calls on a rout that has the `editSurveyForm()` method.  
```java
public static Result editSurveyForm(Long id){
      Form<Survey> form = Form.form(Survey.class).bindFromRequest();
      Survey.update(id, form.get());
      return redirect("/survey");
}
```
The admin also has the possibility to deploy a survey one or all users. By clicking the deploy button a Bootstrap modal is displayed. In this modal we need to enter have the id of the survey to make sure the right survey is deployed. This is done with the following javascript:
```javascript
function setSurveyIdForDeployment(id){
	$('#formSurvey').val(id);
}
```
We also generate a dropdown list with all users with scala code.
```html
@(...users:List[User])
...
<input hidden type="text" id="formSurvey">
<select id="formUser">
   @for(u <- users){
   <option value="@u.email">@u.email @u.name</option>
   }
</select>
...
<button onclick="deploySurvey()" type="submit">@Messages.get("survey.deploy")</button>
```
As you can see we're calling on a javascript method.
```javascript
function deploySurvey(){
	user = $( "#formUser option:selected" ).val();
	id = $( "#formSurvey" ).val();
	$.post("/deploySurvey/"+id+'/'+user, function( data ) {
		location.reload();
	});
}
```
This scripts posts a route request and the router then calls on a `deploySurvey()` method in the AdminController.
```java
public static Result deploySurvey(Long id, String user){
		SurveyAnswer survey = new SurveyAnswer();
		survey.survey = Survey.find.byId(id);
		survey.user = User.find.byId(user);
		survey.save();
    	return redirect("/survey");
    }
```
The method takes the two arguments and then generate a SurveyAnswer object which is linked to the user.

## Model costumization
_Add as many modules you want_  
_Add as many tips you want_  
etc.  
_Easily customize values in the database for goals, trophies etc_ (simply edit values in `physact_insert.sql`)