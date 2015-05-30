_In this page we will have a look at the architecture of the system and the code and logic behind it. We will try to explain the core functionality so that further developement and extensions of PushMe will be easier._  

# Logic description 
This chapter will contain a description of each part of the system. It will tell you how they were implemented, what code language was used, and which elements are dependent on eachother.

## The main template
In play it's common to use a [Scala main template](https://www.playframework.com/documentation/2.0/ScalaTemplateUseCases). We have called this `main.scala.html` and in this html file we add all imports (javascripts, css etc.) along with elements that will be shown on most of the pages in the application. We will not go into too much detail on the scala templates and the magic user of the `@`, and if not we reccomend you have a look at [this](https://www.playframework.com/documentation/2.0/ScalaTemplates) site.  
