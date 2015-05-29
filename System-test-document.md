#SYSTEM TEST DOCUMENT
_Below follows the document created for the system test held in the end of the project period. This document was used by the developers and the QAs to ensure the quality of the product before release._
##INTRODUCTION
This chapter describes the strategy and approach to testing quality assurance used to validate the quality of the system prior to deploying version in Staging environment
Schedule and Milestones
•	System Test - Test listed features for service release. Also, do regression testing for standard work processes and integrations. For all invited testers.
•	On the first day of the system test (May 15), the quality assurance responsible will walk through the functionality to be tested.
•	This will be followed by morning recaps and follow up every morning, with a follow up on who will test what.
•	Final wrap-up on May 22.
##SUCCESS CRITERIA
Status of each exit criteria below is set to passed.
Exit Criteria for System Test	Status	# of issues open after ST 	Severity	Comment (if deviation)
Issues with fix version 1.0 are closed	FAILED	14	Medium	 
Tests are executed according to test plan, all high risk/priority tests are run and no severe defects are found	PASSED	N/A	N/A	 
No new functionality is added during System Test execution	PASSED	N/A	N/A	 
0 critical cases open	PASSED	N/A	Critical	 
0 high cases open	PASSED	N/A	High	 
The level of Quality of the system must meet the requirements	PASSED	N/A	N/A	 
##TEST OBJECTIVES
•	Register a new user
•	Log in
•	Accessing admin interface
•	Show number of steps today compared to daily goal
•	Training registration
•	Logging functionality
•	Leader board / Trophies
•	Show random tips for user
•	Calendar shows activity on given day
•	Change activity level to change the goal
•	Change language from English to Norwegian
•	Test the upgrades and creation of new databases
##TEST STRATEGY
###TEST STRATEGY TO FOLLOW
Type used	Description
Analytical	Risk-based testing – The more important areas are addressed first by testing.
Methodical	Failure-based (including error guessing and fault-attacks), experienced-based, checklist based, and quality characteristic based testing.
Process- or standard-compliant	Specified by industry-specific standards.
Dynamic and heuristic	Exploratory testing, execution & evaluation are concurrent tasks.
Consultative	 

Risk	Priority	Test technique	Coverage type
1 - affects "whole" product	Critical	Positive testing	Standard scenario
2 - affects large part of product	High	Negative testing	Non-standard scenario
3 - affects isolated part of product	Medium	Boundaries	 
4 - affects small part of product	Low	 	 
###QUALITY OBJECTIVES
Primary objective
•	Assure that the list of issues with fix version 1.0 are fixed.
•	Assure that the system is ready for deployment into Staging environment.
•	Functionality that worked in earlier builds must also work (or be improved) in version 1.0 (regressions).
Secondary objective
•	Identify and expose issues and associated risks to the project management.
•	Communicate all known issues to the project management.
•	Ensure that issues are addressed in an appropriate matter before release.
##DEPENDENCIES/REQUIREMENTS
###SOFTWARE AND HARDWARE REQUIREMENTS
Who is testing with which browser:
Internet Explorer 10	Internet Explorer 11	Firefox	Chrome	Safari 
Ivar	Erik	Emil	Itishree	Robin
###ENVIRONMENTS
Login from: http://localhost:9000
Installation and files required: Follow installation instructions in appendix C.
Test data and database
Database server: localhost
Database: pushme
##ROLES, ACTIVITIES AND RESPONSIBILITIES
Role	Member	Testing	Status
Team Leader / Quality assurance responsible	Ivar Andreas Nyland	Acceptance, exploratory	Accepted
System architect	Erik Bugge	Functional, usability, performance, navigation, exploratory	Accepted
Developer	Emil Heien	Acceptance, exploratory	Accepted
Developer	Itishree Mohallick	UI / styling	Accepted
Designer / developer	Robin Nordlien	Acceptance, exporatory	Accepted
Customer	Thomas Vilarinho	Acceptance, exploratory	Accepted
  
##BUG REPORTING
Bug reporting is done in the bug reporting Excel sheet on Google Drive.
 
Issue type	Explanation
Bug	Confirmed bug. Worked in previous builds, does not work in 1.0.
Improvement	No error message but functionality does not work as required
Unconfirmed bug	Bug that need more testing/investigation
Problem Case	Does not work in some situations or require workarounds
Feature Request	Request for new feature
##TEST ACTIVITIES 
Test case	Status	Tested by	Date
Register a new user
DONE	 Everyone	 15.05.2015
Log in
DONE	 Everyone	 15.05.2015
Accessing admin interface
DONE	 Ivar	 20.05.2015
Show number of steps today compared to daily goal	DONE	 Robin	 18.05.2015
Training registration	DONE	 Itishree	 18.05.2015
Logging functionality	DONE	 Robin	 20.05.2015
Leader board / Trophies	DONE	 Emil	 15.05.2015
Show random tips for user	DONE	 Emil	 19.05.2015
Calendar shows activity on given day	DONE	Erik	20.05.2015
Change activity level to change the goal	DONE	Erik	20.05.2015
Change language from English to Norwegian	DONE	Robin	15.05.2015
Use the following statuses:
PENDING NOT WORKING DONE
 
 
