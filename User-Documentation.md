# Overview

The Task Manager is a personal application to help you track your "tasks", or activities, throughout the day. You can gain insights on how you are managing your time throughout the week.

The Task Manager application is a console-based with the following features:

* Start and complete timed tasks
* Assign tasks to categories
* View daily summaries
* View weekly summaries with a 4 week summary
* Delete task entries

This release focuses on core time tracking and reporting functionality.


# System Requirements

* .NET 9.0 SDK or compatible version
* Console/Terminal environment
* Spectre.Console library installed


# Setup

If you have not downloaded and set up the application, please refer to the [Deployment Documentation](https://github.com/coldicefisher/CS690-FinalProject3/wiki/Deployment-Documentation)


# How to Run the Application

Navigate to the project directory. From the project directory, run:

```bash
dotnet TaskManager.dll
```

The main menu will appear.

# Main Menu

```bash
************************************************************
Task Manager
************************************************************

1. Start Task
2. View Daily Summary
3. View Weekly Summary
4. Exit
```

Use the number keys to select an option.


# Starting a Task

## Step 1: Choose "Start Task"

Select:

```bash

1. Start Task
```

## Step 2: Select a task/Enter a task name

You will be presented with the following screen:

```bash
Create/Select a task                     
                                         
> ➕ Create New Task                     
  Architecture Planning                  
  Client Meeting                         
  Coding Feature A                       
  Deep Work                              
  Design Review                          
  Doing hw                               
  Long Run                               
  Making Video                           
  Meal Prep                            
```

You may create a new task or select an existing task. The existing task names will be displayed in alphabetical order.


### Step 2.1: Create a New Task

When you select "Create New Task", you will then be prompted to enter a task name:

```bash
************************************************************
Task Manager
************************************************************

1. Start Task
2. View Daily Summary
3. View Weekly Summary
4. Exit
Select option: 1

--------------------

Enter task name: Coding is fun
```

Press "Enter" when done.


### Step 2.2: Select Existing Task

You may select an existing task by navigating with the arrow keys and pressing "Enter"

```bash
************************************************************
Task Manager
************************************************************

1. Start Task
2. View Daily Summary
3. View Weekly Summary
4. Exit
Select option: 1

--------------------
Create/Select a task                     
                                         
  ➕ Create New Task                     
  Architecture Planning                  
> Client Meeting                         
  Coding Feature A                       
  Coding is fun                          
  Deep Work                              
  Design Review                          
  Doing hw                               
  Long Run                               
  Making Video                           
                   
```

## Step 3: Select/Enter Category

You will be prompted to type a new category or enter the number corresponding to an existing category.

```bash
************************************************************
Task Manager
************************************************************

1. Start Task
2. View Daily Summary
3. View Weekly Summary
4. Exit
Select option: 1

--------------------

Select Category:
1. Work
2. Personal
3. Study
4. College

--------------------
Please enter a number corresponding to the category, or type a new category name to create it.
Category: 
```

The task will begin immediately once you have chosen a category or entered a new category name.


# Working Screen

Once you have selected a category, the task will begin running immediately. While a task is active, the system displays the task name, the state of the task, the elapsed time since the task status was last changed, and actions for the task.

```bash
Task: Coding
State: Running
Elapsed: 00:12:34

Options:
1. Complete
2. Pause/Resume
3. Discard
```

## Complete

Stops the timing and records the task into storage.

## Pause

Stops the timer from running and does not accumulate towards the elapsed time.

## Resume

Restarts the timer after a pause.

## Discard

Cancels the task without saving it.


# Daily Summary

Select:

```bash
2. View Daily Summary
```

The system displays a table of all tasks completed today:

```bash
Task Name       | Category     | Time Spent
------------------------------------------------
Coding          | Work         | 01:32:11
Walking Dog     | Personal     | 00:18:42
```

If no tasks exist, you will see the following message:

**No tasks recorded today.**


# Weekly Summary

Select:

```bash
3. View Weekly Summary
```

## Step 1: Select a Week

You will see a list of available weeks. These weeks have recorded data:

```bash
Return
2026-02-22 to 2026-02-28
2026-02-15 to 2026-02-21
```

Select a week to continue or select "Return".


## Step 2: View 4-Week Aggregation

### Total Aggregation

After selecting a week, the system displays:

```bash
TOTAL AGGREGATES (2026-02-01 to 2026-02-28)
```

This shows combined totals across 4 weeks ending at the selected week.

### Weekly Aggregation

Each of the 4 weeks is displayed individually with:

* Category totals
* Task totals

Example:

```bash
Week 2026-02-22 to 2026-02-28
```

## Deleting an Entry

At the bottom of the Weekly Summary screen:

```bash
Delete Entry
Return
```

## Delete Process

### Step 1: Select a Day

Only days with data are shown:

```bash
Select a day:
Cancel
2026-02-23
2026-02-22
```

### Step 2: Select Entry

Entries for that day are displayed:

```bash
Cancel
15 | 14:32 | Coding | 00:45:22
14 | 13:10 | Walking Dog | 00:18:10
```

### Step 3: Confirm Deletion

Once selected, the entry is removed from storage.

A confirmation message appears:

```bash
Entry deleted successfully.
```

Deletion is permanent at this point.


# Data Storage

* Task logs are persisted locally via JSON files.
* Deletions and task completions are immediately saved.
* Categories are persisted when created.

# Known Limitations (Release 1.0)

* No edit functionality (delete only)
* No data export
* No user accounts (only personal use)


# Version Information

Release 1.0
Author: Jamey Harris
