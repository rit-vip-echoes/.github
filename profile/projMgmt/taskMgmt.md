# Task Management

## Overview

## Issue Types
Each issue type has its own template information to fill out. These are not always required pieces of information, so use as much or as little of the templates as needed.

- **Tasks** are general non-dev project tasks, and smaller dev tasks that don't qualify as a full feature. 
  - Examples would be minor art assets and system overhauls, as well as background research & design activities. 
- **Features** are things that need to be added or modified for the project. 
  - Any kind of new player interaction would fall under this category; this includes UI systems, mechanics, controls, major art assets, etc. 
- **Bugs** track issues and how they are reproduced.
  - These should be added to the project board in the meeting after any playtest to make sure any bugs are not forgotten about and persist throughout the project far longer than they should. Bugs should *not* be worked on unless they are actively blocking other current work for the sprint or have been agreed upon as essential for the current sprint goal.
  
## Task Workflow
[Miro task workflow overview](https://miro.com/app/board/uXjVE_Rr0u4=/?share_link_id=500078833295)

## Common Activtities

### Issue Creation
1. Type the issue name in the bottom dialogue box on the project board, then hit `enter`.
   
   <img width="1891" height="155" alt="image" src="https://github.com/user-attachments/assets/ca4f2129-780e-4b3a-b860-cb92915f4724" />
2. Select a type of [issue](#issue-types)
3. Then fill out the needed information. Information needed varies depending on its type.
4. Add additional organizational information to each task.

   - Assignee : Person(s) working on the task.
   - Label(optional) : Additional label to assist with high level task understanding (ie. `enhancement`)
   - Milestone: Select the Milestone this task should go under. `None` is ok if the task is not yet ready for a Sprint. 

<img width="790" height="763" alt="Screenshot 2025-08-19 160710" src="https://github.com/user-attachments/assets/82460d20-1cb3-4f08-8918-a67fd636eabc" />

### Updating Tasks
Once you start on a task, its important to go to the project board and drag the task from "Sprint Backlog" to "In Progress", assigning yourself to the task and filling out the card if it was not already filled. 

As you work on a task, its important to keep the card updated with info as you start and stop work on a task, as this allows both your team and the production team to have a strong grasp on the work getting done. A useful way of achieving this is to leave comments on the task card itself. You should leave comments updating members on your status on the card whenever you make a push to a branch or repo, including when a task is completed. 

You can link a push to a task, allowing it to be viewed from the comments section, by beginning the commit message with "#(task number)". For example, naming your commit "#181 fixed character movement". 

### Completing a Task
After a task has been completed, move it to the "Under Review" column, adding a comment explaining what needs to be reviewed by another member in order to be considered complete. Once reviewed, tasks can then be moved to the "Done" column.

As echoes consists of students at a variety of years and disciplines, it’s important to have a mutual understanding of what is considered “done” for a task. For our purposes, a task must meet these criteria before it can be considered done and categorized as such:

1. The original task’s description has been fully completed/realized. 
2. Of presentable quality, no major bugs or oversights related to the task.
3. Progress on the task has been properly documented in all proper places (GitHub task board, GitHub wiki, GDD, etc). 
4. Reviewed and approved by other team members. 



