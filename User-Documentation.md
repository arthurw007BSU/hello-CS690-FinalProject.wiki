# Home Maintenance Tracker v3 – User Guide

## 
The Home Maintenance Tracker is a simple console-based application that helps homeowners:
- Track one-time and recurring maintenance tasks
- Log expenses related to maintenance
- Set reminders for upcoming recurring tasks
- Mark tasks as complete

All data is saved automatically to local files (`tasks.json` and `expenses.json`).

---

## How to Run the Program

1. Open a terminal or command prompt
2. Navigate to the root folder folder you extracted the files to. eg(MaintenanceTracker/)  Hint: the folder should contain `MaintenanceTracker.exe` or `MaintenanceTracker.dll` files in it.
3. Run:

   dotnet `MaintenanceTracker.dll`

   --or-- 

   simply type `MaintenanceTracker.exe`

   --or--

   from windows file explorer:
 
   double click `MaintanenceTracker.exe`

---
## reminders for upcoming tasks are presented when you start the appliction

## Main Menu Options

| Option | Description |
|--------|-------------|
| `1` Log a Maintenance Task | Create a new task with due date, and optionally mark it as recurring |
| `2` Mark a Task as Complete | Mark a selected task as finished |
| `3` View Upcoming Tasks | Display all tasks, sorted by due date |
| `4` Log an Expense | Attach a cost entry to a maintenance task |
| `5` View Reminders | Show upcoming recurring tasks due in the next 7 days |
| `6` Quit | Exit the program safely |

---

## Option 1: Log a Maintenance Task 
Select option 1 from the main menu

![image](https://github.com/user-attachments/assets/2e841f60-480c-4cd1-b7cf-4dd7c8b944d0)

Enter a desicription of the task

![image](https://github.com/user-attachments/assets/e87f56bf-2784-4587-b8c7-1d38cea2fe3d)

Enter a due date for the task in yyyy-mm-dd format

![image](https://github.com/user-attachments/assets/f45236cf-5ba6-4323-b342-bd0a7320b9d1)

Enter 'y' or 'n' to set a recurrence

![image](https://github.com/user-attachments/assets/2b7d3f0f-9264-4963-be96-10b7107e0ec8)

Press 'Enter' to log the task

![image](https://github.com/user-attachments/assets/7438481b-79bc-4180-aa26-df0c0ab2ab93)

Press 'Enter' once more to return the main menu

## Option 2: Mark a Task as Complete
Select option 2 from the main menu

![image](https://github.com/user-attachments/assets/108d38b8-32d9-47a6-bae4-42d3c2067427)

Select the task by 'ID' that you want to mark as complete.

![image](https://github.com/user-attachments/assets/67d630da-b012-4754-92ed-1fbcbb15fc33)

Press 'Enter' and you will see that the operation was completed successfully.

![image](https://github.com/user-attachments/assets/79fece5c-9901-45fa-8ede-3b45a3bc5cb1)

## Option 3: View Upcoming Tasks

From the Main Menu select option 3

![image](https://github.com/user-attachments/assets/0c0994a7-a8f3-4528-a1f7-1efb85f84a38)

The upcoming tasks will be displayed.

![image](https://github.com/user-attachments/assets/8f444fc5-5d49-4b83-aab7-febf224de089)

Press 'Enter' to continue back to 'Main Menu'

## Option 4: Log an Expense 

From the Main Menu select option 4

![image](https://github.com/user-attachments/assets/93d665f1-97bb-4cd0-9d9a-18da13bafd5b)

Enter the ID nubmer for this expense

![image](https://github.com/user-attachments/assets/803c43b1-5beb-414d-a0f7-589ed3550c70)

Enter an amount to for the expense

![image](https://github.com/user-attachments/assets/8e5fe337-04b0-4807-bfe1-01ab6446acf7)

Enter a note for the expense.

![image](https://github.com/user-attachments/assets/8ee0e861-c15b-46a0-b418-7ea55b665154)

Press 'Enter' to complete this operation

![image](https://github.com/user-attachments/assets/226d015f-4345-498d-b63e-c2e2425a7331)

Press "Enter to return to the Main Menu

## Option 5: View Reminders

From the Main Menu Screen Select Option 5

![image](https://github.com/user-attachments/assets/b5b84765-318d-4dd5-ab10-603ca2eaf21f)

Any upcoming recurring tasks due within 7 days will be displayed on the screen.

![image](https://github.com/user-attachments/assets/4108829d-51d4-423b-a1fb-e724127e7868)

Press 'Enter to return to the Main Menu

## Option 6: Quit the Application

From the Main Menu Screen Select Option 6

![image](https://github.com/user-attachments/assets/7b5081c4-c4e2-44e5-8c66-d31d06bd0c18)

The application close.

![image](https://github.com/user-attachments/assets/34c31813-d0a8-49b2-adb8-7006b9aa6bdb)

## Data Storage

The following files are automatically created and updated:

- `tasks.json` — All saved maintenance tasks
- `expenses.json` — All logged expenses

You don’t need to save anything manually.

---

## Notes

- The app runs entirely in the terminal
- Date format must be entered as `yyyy-mm-dd` (e.g., `2025-06-15`)
- Expense amounts must be numeric (e.g., `129.99`)
- Completed recurring tasks do **not** currently generate new instances automatically (this is planned for a future update)

---

***

# version 1.0.0
### Log A Maintenance Task:

***

From the conlsole type 'dotnet run' and press ENTER

![image](https://github.com/user-attachments/assets/f217c0a6-47ec-4312-82a9-ea0dda8ba65e)

You will be present with a console menu.

![image](https://github.com/user-attachments/assets/100813f1-06ed-4439-92cd-612a649099db)

Type '1' for Option 1 from the menu and press <ENTER> to log a maintenance task.

![image](https://github.com/user-attachments/assets/2ec12130-9c3e-4098-bef6-2b5d03ac0f3e)

Type a description and press <ENTER>

Enter a future due date in the format specified. and press ENTER

![image](https://github.com/user-attachments/assets/54dfd928-5347-4810-ac5d-7d8944befc49)

Your task will be logged SUCCESSFULLY!!!!

![image](https://github.com/user-attachments/assets/e53b2a40-f09d-42ed-8a16-6247ead904d1)

Press <ENTER> to return to the main menu.

### View an Upcoming Task:
***

To view an upcoming task, from the main menu:
Type '3' for Option 3

![image](https://github.com/user-attachments/assets/227467de-b6c7-42a3-a8ad-1b0eff2f6c6b)

The upcoming task will be displayed on the screen.
Press <ENTER> to return to the main menu.

### Exit the Maintenance Tracker Applicaton:

***

To exit the app, simply select option 6 and press ENTER to quit.

![image](https://github.com/user-attachments/assets/6916baec-58ca-4e66-b433-26cc86d39436)

### New features are coming soon!

