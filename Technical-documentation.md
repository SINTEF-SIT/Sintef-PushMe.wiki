_In this page we will have a look at the architecture of the system and the code and logic behind it. We will try to explain the core functionality so that further developement and extensions of PushMe will be easier._  
## Quick navigation
| Architecture | Logic description | 
| :----------: | :---------------: |
| ![http://www.codeproject.com/KB/aspnet/YouGradeMVC/MVC.png](http://i.imgur.com/lVpv1IK.png) | ![http://simpleicon.com/wp-content/uploads/Code-Optimization.png](http://i.imgur.com/RpIYLLo.png) |
| [Architecture](#Header1) | [ Logic description ](#Header2) |
# Architecture  
A play application follows the MVC architectural pattern applied to the Web architecture.  

This pattern splits the application into separate layers: the Presentation layer and the Model layer. The Presentation layer is further split into a View and a Controller layer.  

* The Model is the domain-specific representation of the information on which the application operates. Domain logic adds ‘meaning’ to raw data (e.g., calculating if today is the user’s birthday, or the totals, taxes, and shipping charges for a shopping cart). Most applications use a persistent storage mechanism such as a database to store data. MVC does not specifically mention the data access layer because it is understood to be underneath, or encapsulated by, the Model.
* The View renders the model into a form suitable for interactions, typically a user interface. Multiple views can exist for a single model, for different purposes. In a Web application the view is usually rendered in a ‘Web format’ like HTML, XML or JSON. However there are some cases where the view can be expressed in a binary form, e.g. dynamically rendered chart diagrams.
* The Controller responds to events (typically user actions) and processes them, and may also invoke changes on the model. In a Web application, events are typically HTTP requests: a Controller listens for HTTP requests, extracts relevant data from the ‘event’, such as query string parameters, request headers... And applies changes on the underlying model objects.

![https://www.playframework.com/documentation/1.0/images/diagrams_mvc](https://www.playframework.com/documentation/1.0/images/diagrams_mvc)

In a play application these three layers are defined in the app directory, each one in a separate package:

### app/controllers
A Controller is a Java class where each public, static, method is an action. An action is a Java entry point invoked when a HTTP Request is received. The Java code from the Controller class isn’t really object oriented: it’s mainly procedural code. The action method extracts relevant data from the HTTP request, reads or updates the model objects, and sends back a result which is wrapped into an HTTP Response.

### app/models
The domain model object layer is a set a Java classes using all the object oriented features available from the Java language. It contains data structures and operations on which the application operates. Whenever model objects need to be saved into a persistent storage, they may contain some glue artifacts like JPA annotations or SQL statements.

### app/views
Most of the application views are generated using an efficient templating system provided by play. The Controller gets some interesting data from the model layer, and then applies a template to decorate these objects. This packages contains HTML, XML, JSON... template files with special directives used to dynamically generate the model representation.  

***
Ref: https://www.playframework.com/documentation/1.0/main
***

# Logic description 
This chapter will contain a description of each part of the system. It will tell you how they were implemented, what code language was used, and which elements are dependent on eachother.