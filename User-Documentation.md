# Home Maintenance Tracker v2 – User Guide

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
2. Navigate to the folder containing the published `.exe` or `.dll`
3. Run:

dotnet MaintenanceTracker.dll

Or, if you have a self-contained executable:
```bash
./MaintenanceTracker.exe
```

---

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

## Recurring Tasks

- When logging a task, you're asked if it's recurring
- You can enter how many days should pass between occurrences
- The app reminds you when a recurring task is due soon

---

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

