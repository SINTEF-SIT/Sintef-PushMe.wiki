#SYSTEM TEST DOCUMENT
_Below follows the document created for the system test held in the end of the project period. This document was used by the developers and the QAs to ensure the quality of the product before release._
##INTRODUCTION
This chapter describes the strategy and approach to testing quality assurance used to validate the quality of the system prior to deploying version in Staging environment
Schedule and Milestones
•	System Test - Test listed features for service release. Also, do regression testing for standard work processes and integrations. For all invited testers.<br>
•	On the first day of the system test (May 15), the quality assurance responsible will walk through the functionality to be tested.<br>
•	This will be followed by morning recaps and follow up every morning, with a follow up on who will test what.<br>
•	Final wrap-up on May 22.<br>
##SUCCESS CRITERIA
Status of each exit criteria below is set to passed.
•	Issues with fix version 1.0 are closed<br>
•	Tests are executed according to test plan, all high risk/priority tests are run and no severe defects are found<br>
•	No new functionality is added during System Test execution<br>
•	0 critical cases open	 
•	0 high cases open<br>
•	The level of Quality of the system must meet the requirements<br>
##TEST OBJECTIVES
•	Register a new user<br>
•	Log in<br>
•	Accessing admin interface<br>
•	Show number of steps today compared to daily goal<br>
•	Training registration<br>
•	Logging functionality<br>
•	Leader board / Trophies<br>
•	Show random tips for user<br>
•	Calendar shows activity on given day<br>
•	Change activity level to change the goal<br>
•	Change language from English to Norwegian<br>
•	Test the upgrades and creation of new databases<br>
##TEST STRATEGY
###TEST STRATEGY TO FOLLOW
Analytical: Risk-based testing – The more important areas are addressed first by testing.<br>
Methodical: Failure-based (including error guessing and fault-attacks), experienced-based, checklist based, and quality characteristic based testing.<br>
Process- or standard-compliant: Specified by industry-specific standards.<br>
Dynamic and heuristic: Exploratory testing, execution & evaluation are concurrent tasks.<br>
Consultative	 

Risk - Priority - Test technique - Coverage type<br>
1 - affects "whole" product - Critical - Positive testing - Standard scenario<br>
2 - affects large part of product - High - Negative testing - Non-standard scenario<br>
3 - affects isolated part of product - Medium - Boundaries	 <br>
4 - affects small part of product - Low	 	 <br>
###QUALITY OBJECTIVES
Primary objective<br>
•	Assure that the list of issues with fix version 1.0 are fixed.<br>
•	Assure that the system is ready for deployment into Staging environment.<br>
•	Functionality that worked in earlier builds must also work (or be improved) in version 1.0 (regressions).<br>
Secondary objective<br>
•	Identify and expose issues and associated risks to the project management.<br>
•	Communicate all known issues to the project management.<br>
•	Ensure that issues are addressed in an appropriate matter before release.<br>
##DEPENDENCIES/REQUIREMENTS
###SOFTWARE AND HARDWARE REQUIREMENTS
Who is testing with which browser:<br>
Internet Explorer 10: Ivar<br>
Internet Explorer 11: Erik<br>
Firefox: Emil<br>
Chrome: Itishree<br>
Safari: Robin<br>

###ENVIRONMENTS
Login from: http://localhost:9000<br>
Installation and files required: Follow installation instructions<br>
Test data and database<br>
Database server: localhost<br>
Database: pushme<br>
##ROLES, ACTIVITIES AND RESPONSIBILITIES
Team Leader / Quality assurance responsible: Ivar Andreas Nyland - Acceptance, exploratory<br>
System architect: Erik Bugge - Functional, usability, performance, navigation, exploratory<br>
Developer: Emil Heien - Acceptance, exploratory	<br>
Developer: Itishree Mohallick - UI / styling<br>
Designer / developer: Robin Nordlien - Acceptance, exporatory<br>
Customer: Thomas Vilarinho - Acceptance, exploratory<br>
  
##BUG REPORTING
Bug: Confirmed bug. Worked in previous builds, does not work in 1.0.<br>
Improvement: No error message but functionality does not work as required<br>
Unconfirmed bug: Bug that need more testing/investigation<br>
Problem Case: Does not work in some situations or require workarounds<br>
Feature Request: Request for new feature<br>

##TEST ACTIVITIES 
Test case	Status	Tested by	Date<br>
Register a new user	DONE	 Everyone	 15.05.2015<br>
Log in	DONE	 Everyone	 15.05.2015<br>
Accessing admin interface	DONE	 Ivar	 20.05.2015<br>
Show number of steps today compared to daily goal	DONE	 Robin	 18.05.2015<br>
Training registration	DONE	 Itishree	 18.05.2015<br>
Logging functionality	DONE	 Robin	 20.05.2015<br>
Leader board / Trophies	DONE	 Emil	 15.05.2015<br>
Show random tips for user	DONE	 Emil	 19.05.2015<br>
Calendar shows activity on given day	DONE	Erik	20.05.2015<br>
Change activity level to change the goal	DONE	Erik	20.05.2015<br>
Change language from English to Norwegian	DONE	Robin	15.05.2015<br>

Use the following statuses:<br>
PENDING NOT WORKING DONE<br>
 
 