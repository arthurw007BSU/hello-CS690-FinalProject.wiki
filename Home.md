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
# use cases
* UC1 [Create / Log a Maintenance Task](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/11)
   * from the menu the user will select the log task option:
   * the user will input a description of the task
   * the user will input a due date for the task.
   * the user will be allowed to input notes regarding the task.
   * the task will be saved.
   * the system will confirm the success of the operation.
* UC2 [Log an Expense](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/16)
   * from the menu the user will select the log expense option:
   * the system will display a list of open tasks
   * the user select the task id for the task the expense is tied to.
   * the user will be allowed to input notes regarding the expense.
   * the expense will be saved.
   * the system will confirm the success of the operation.
* UC3 [View Reminders/Upcoming tasks](https://github.com/arthurw007BSU/hello-CS690-FinalProject/issues/18)
   * from the menu the user will select the view upcoming tasks option:
   * the system will display a list of open tasks.




***
# Domain Model
* Version 2

![Domain Model v2 4-12](https://github.com/user-attachments/assets/45a16cd0-3a53-45a9-bd01-eda82a5392aa)

* Version 1

![domain 4-5](https://github.com/user-attachments/assets/24dd3d7a-718a-4b23-b825-129070174d18)
***
# Activity diagram 

![Log activity](https://github.com/user-attachments/assets/e8bfc66f-1c32-4804-8ebf-a47268089d1b)
![expense activity](https://github.com/user-attachments/assets/067ffb3c-242f-40a6-87e8-df07cf2e1b69)
![recurring activity](https://github.com/user-attachments/assets/a7089a4e-be7d-450a-8980-58052633ce04)
![reports activity](https://github.com/user-attachments/assets/38da2178-5e38-4817-956f-d38802109a84)

***
# Deployment
* Go to the [download project](https://github.com/arthurw007BSU/hello-CS690-FinalProject)
* At the Code section, Select the 'Local' and you will have options to copy or download.
![image](https://github.com/user-attachments/assets/09f9c85a-6c82-4b49-a470-5f657a5dd183)

* Navigate to the folder structure 'hello-CS690-FinalProject/MaintenanceTracker' in your coding environment.

* Type 'dotnet run'

* Have fun!

# Constraints

Must use dotnet version 8 and produce a console project as the user interface.