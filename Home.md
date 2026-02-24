# Scenario: A Day in the Life of Alex

## Morning

Alex opens their laptop and starts working on a report. Two hours later, they glance at the clock and realize they’ve been scrolling through unrelated articles for half the time. “Where did my morning go?” Alex mutters, feeling frustrated.


## Late Morning

During a break, Alex chats with their colleague Priya, who mentions using a timer to track how long they spend on tasks. “It really helps me focus,” Priya says. Alex thinks about how helpful that would be but feels overwhelmed by the idea of constantly checking a stopwatch.


## Lunch

At lunch, Alex decides to plan the rest of the day. They jot down a quick to-do list: “Finish the report, reply to emails, prep for the meeting.” But by the time lunch is over, half the break has been spent texting friends. “I wish I could see how I’m really using my time,” Alex thinks.


## Afternoon

Alex spends the afternoon jumping between tasks. By the end of the day, they realize the report still isn’t finished, and several emails are still sitting in the inbox. “I thought I was working hard, but I didn’t get much done,” Alex sighs, closing the laptop.


## Evening

At home, Alex reflects on the day. “If I could just track how I’m spending my time, I’d know where I’m going wrong,” they think. They resolve to find a better way to manage their productivity.




# Business Requirement

The software shall help users improve their productivity by providing visibility into how they spend their time.


# Use Cases


## UC1: Log and track tasks

* [FR1: The system shall allow the user to select task logging, daily summary, or statistics view.](https://github.com/coldicefisher/CS690-FinalProject3/issues/13) HIGH priority as it is the main selection activity.
* [FR2: The system shall allow a user to enter a task or select an existing task.](https://github.com/coldicefisher/CS690-FinalProject3/issues/12) HIGH priority as the task selection/creation is the primary purpose of the application.
* [FR3: The system shall allow the user to complete the current task.](https://github.com/coldicefisher/CS690-FinalProject3/issues/14) HIGH priority as finishing the task officially logs the elapsed time.
* [FR4: The application shall record the start time and end time of each task.](https://github.com/coldicefisher/CS690-FinalProject3/issues/11) HIGH priority as the task log is the primary objective of the application.

## UC2: Pause/resume current task and discard task
* [FR5: The application shall allow the user to pause/resume the current task.](https://github.com/coldicefisher/CS690-FinalProject3/issues/5) MEDIUM priority as the application can still operate without pausing tasks.
* [FR6: The application shall allow the user to discard the current task.](https://github.com/coldicefisher/CS690-FinalProject3/issues/4) MEDIUM priority as discarding the current task is not essential.

## UC3: Display daily summary
* [FR7: The application shall display time elapsed for each event for the current day.](https://github.com/coldicefisher/CS690-FinalProject3/issues/10) MEDIUM priority because the application can run without displaying the current day's activity.
* [FR8: The application shall display the tasks in a console table layout with chart for the current day.](https://github.com/coldicefisher/CS690-FinalProject3/issues/6) LOW priority as the tabular format and chart is aesthetics only.

## UC4: Display average elapsed per task
* [FR9: The application shall display average time per task per day.](https://github.com/coldicefisher/CS690-FinalProject3/issues/9) HIGH priority as the statistics of time spent per task is the primary purpose of the application.
* [FR10: The application shall display the tasks per day in a console table layout with chart for the aggregate of days.](https://github.com/coldicefisher/CS690-FinalProject3/issues/3) LOW priority as the tabular format and chart is aesthetics only.

## UC5: Delete tasks in history
* [FR11: The application shall allow a user to delete a task in history](https://github.com/coldicefisher/CS690-FinalProject3/issues/2) LOW Priority as deleting tasks are not essential to the operation of the application. However, it is helpful to manage the task log to make edits.
* [FR12: The application shall confirm deletion of a task in history](https://github.com/coldicefisher/CS690-FinalProject3/issues/1) LOW priority as deletion is not necessary. The confirmation, however, should be compulsory if deletion is allowed.


# Non-Functional Requirements

* [NF1: The system shall be easy to use and require no more than 3 interactions to start tracking a task.](https://github.com/coldicefisher/CS690-FinalProject3/issues/8) HIGH priority as the application should be easy to use so the user will engage the application.
* [NF2: The system shall load in less than 2 seconds.](https://github.com/coldicefisher/CS690-FinalProject3/issues/7) LOW priority as initial load time should not affect the user tremendously.


