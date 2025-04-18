# Welcome to the Maintenance Tracker page.

## Scenario: A Day in the Life of Mark

Morning

Mark steps into the kitchen and notices a small leak under the sink. “Didn’t I fix this last year?” he wonders, trying to remember the last time he called a plumber. He sighs, realizing he never kept track of past repairs.

Late Morning

While mowing the lawn, Mark remembers that the HVAC system is due for its annual servicing. “When did I last change the air filter?” he asks himself. He checks his phone but finds no notes about it. “I need a way to track these things,” he mutters.

Lunch

During lunch, Mark chats with a neighbor about home maintenance schedules. “I have a checklist for all the seasonal tasks,” they say. Mark likes the idea but wishes there was an easier way to get reminders for these tasks instead of relying on memory.

Afternoon

Later, Mark receives a bill for a home repair he recently had done. He wonders how much he’s spent on maintenance this year but realizes he has no organized record of costs. “If I tracked these expenses, I could budget better,” he thinks.

Evening

At the end of the day, Mark looks around his house, appreciating how much work goes into keeping everything in shape. “If I had a tool to log maintenance tasks, track expenses, and get reminders for recurring upkeep, I’d feel more on top of things,” he resolves.

***
# Business Requirements
* BR1. Log Maintenance Activities
The system shall allow user to log maintenance tasks and review previous tasks with details such as date, description.

* BR2. Expense Tracking 
The system shall allow user to log expenses related to maintenance tasks.

* BR3. Notifications and Reminders
The system shall reminder user of upcoming maintenance tasks based on due dates or recurring schedules.

***

# Use cases
* UC1: User logs a task
   * from the menu the user will select the log task option:
   * the user will input a description of the task
   * the user will input a due date for the task.
   * the user will be allowed to input notes regarding the task.
   * the task will be saved.
   * the system will confirm the success of the operation.

   * [FR1 Create / Log a Maintenance Task](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/11)

   * [NFR1.1 Save tasks in a file](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/12)

   * [NFR1.2 Create task with recurrence](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/14)

   * [NFR1.3: Easy menu](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/20)

* UC2: User logs an expense
   * from the menu the user will select the log expense option:
   * the system will display a list of open tasks
   * the user select the task id for the task the expense is tied to.
   * the user will be allowed to input notes regarding the expense.
   * the expense will be saved.
   * the system will confirm the success of the operation.

   * [FR2 Log an Expense](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/16)

   * [NFR2.1 Save expense to file ](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/21)

* UC3:  View reminders of upcoming tasks
   * from the menu the user will select the view upcoming tasks option:
   * the system will display a list of open tasks.

   * [FR3 View Reminders/Upcoming tasks](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/18)

   * [NFR3.1: Allow the user input time frame for reminder ](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/19)

***
# Constraints

Must use dotnet version 8 and produce a console project as the user interface.