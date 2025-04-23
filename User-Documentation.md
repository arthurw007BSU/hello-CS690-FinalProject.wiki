# Home Maintenance Tracker v3 – User Guide

## 
The Home Maintenance Tracker is a simple console-based application that helps homeowners:
- Track one-time and recurring maintenance tasks
- Log expenses related to maintenance
- Set reminders for upcoming recurring tasks
- Mark tasks as complete

---

## How to Run the Program

1. Open a terminal or command prompt
2. Navigate to the root folder folder you extracted the files to. eg(MaintenanceTracker/)  Hint: the folder should contain `MaintenanceTracker.exe` or `MaintenanceTracker.dll` files in it.
3. Run:

   dotnet `MaintenanceTracker.dll`

![Screenshot 2025-04-22 141516](https://github.com/user-attachments/assets/f1dbd579-9cf2-497b-910c-cf4520349528)

---
## Reminders for upcoming tasks are presented when you start the appliction

![image](https://github.com/user-attachments/assets/c7bbe583-4170-44c4-aa6a-2bdb981fc606)

## Main Menu Options

![image](https://github.com/user-attachments/assets/9b136974-3b57-42b8-9db4-8f97f06b8f89)

Use the UP or DOWN arrow keys to select the menu options

---

## Logging a Maintenance Task 
* Select 'Log a Maintenance Task' from the menu

![image](https://github.com/user-attachments/assets/3742894e-acd1-40bc-ba5d-556c05ead820)

* Type in a desicription of the task and press [ENTER]

![image](https://github.com/user-attachments/assets/e87f56bf-2784-4587-b8c7-1d38cea2fe3d)

* Enter a due date for the task in yyyy-mm-dd format

![image](https://github.com/user-attachments/assets/f45236cf-5ba6-4323-b342-bd0a7320b9d1)

* Enter 'y' or 'n' to set a recurrence

![image](https://github.com/user-attachments/assets/2b7d3f0f-9264-4963-be96-10b7107e0ec8)

* Press [ENTER] to log the task

![image](https://github.com/user-attachments/assets/7438481b-79bc-4180-aa26-df0c0ab2ab93)

* Press [ENTER] once more to return the main menu

## Marking a Task as Complete
* Select  'Mark a Task as Complete' from the Main Menu

![image](https://github.com/user-attachments/assets/6ac4fb96-bdba-47ca-a008-329ed66ba41a)

* You will be presented with a list of task for you to choose as complete

![image](https://github.com/user-attachments/assets/108d38b8-32d9-47a6-bae4-42d3c2067427)

* Select the task by 'ID' that you want to mark as complete.

![image](https://github.com/user-attachments/assets/67d630da-b012-4754-92ed-1fbcbb15fc33)

* Press [ENTER]  and you will see that the operation was completed successfully.

![image](https://github.com/user-attachments/assets/79fece5c-9901-45fa-8ede-3b45a3bc5cb1)

## Viewing Upcoming Tasks

* Select 'View Upcoming Tasks' from the Main Menu

![image](https://github.com/user-attachments/assets/9d03bcd9-fd71-4a03-8777-e158e10176db)

* The upcoming tasks will be displayed.

![image](https://github.com/user-attachments/assets/8f444fc5-5d49-4b83-aab7-febf224de089)

* Press [ENTER] to continue back to 'Main Menu'

## Logging an Expense 

* Select 'Log an Expense' from the Main Menu

![image](https://github.com/user-attachments/assets/9527a637-fcee-4acb-8523-2664604ee5f8)

* Select the ID nubmer for this expense you want to log

![image](https://github.com/user-attachments/assets/803c43b1-5beb-414d-a0f7-589ed3550c70)

* Enter an amount to for the expense

![image](https://github.com/user-attachments/assets/8e5fe337-04b0-4807-bfe1-01ab6446acf7)

* Enter a note for the expense.

![image](https://github.com/user-attachments/assets/8ee0e861-c15b-46a0-b418-7ea55b665154)

* Press [ENTER] to complete this operation

![image](https://github.com/user-attachments/assets/226d015f-4345-498d-b63e-c2e2425a7331)

Press [ENTER] to return to the Main Menu

## Viewing Reminders

* Select 'View Reminders' from the Main Menu

![image](https://github.com/user-attachments/assets/3d78ba09-c2ac-4e97-97f5-7bc95ac41d65)

* Any upcoming recurring tasks due within the next 7 days will be displayed on the screen.

![image](https://github.com/user-attachments/assets/4108829d-51d4-423b-a1fb-e724127e7868)

Press [ENTER] to return to the Main Menu

## Quit the Application

* Select 'Quit' from the Main Menu

![image](https://github.com/user-attachments/assets/191f93f4-0e92-4891-986e-db69eb00934e)

* The application will close.

![image](https://github.com/user-attachments/assets/ff1d1b59-a2f7-412f-b944-29d8f7064123)

---

## Notes
Some environments do not display the emojis on the menu correctly. 

Instead of icons you see question marks next to the selection.

![image](https://github.com/user-attachments/assets/22e12b26-d746-44e2-a905-2a01dc1bbeec)

This is an encoding issue that may be addressed in a future release.

***
- The app runs entirely in the terminal
- Date format must be entered as `yyyy-mm-dd` (e.g., `2025-06-15`)
- Expense amounts must be numeric (e.g., `129.99`)
- Completed recurring tasks do **not** currently generate new instances automatically (this is planned for a future update)


## Data Storage

The following files are automatically created and updated:

- `tasks.json` — All saved maintenance tasks
- `expenses.json` — All logged expenses

You don’t need to save anything manually.

***