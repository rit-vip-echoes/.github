# Task Management

## Overview
Keeping track of progress, planning and managing deadlines, and documentation will be handled in 3 key areas.

- GitHub Projects handles the tracking of tasks, deadlines and sprint planning.
- A GitHub repository Wiki page will store technical documentation related to the architecture and execution of the game right in the repository for easy access.
- A Google Docs Game Design Document (GDD) will store information related to the actual design of the game, as well as meeting notes and playtest feedback.

High Level Workflow
    <br>`Sprint Plan adds feature` -> `Issue for feature added to taskboard` -> `Work on the feature` -> `Finished and tested feature` -> `Documentation added to Wiki and GDD Doc` -> `Create Pull Request` -> `Approved Pull Request closes issue and merges feature`

### Milestones
Milestones are effectively what GitHub calls Sprints, and we'll utilize them as Sprints within echoes. Milestones are how we separate out a semester into iterative 'chunks', in which teams set development goals to achieve during a Sprint.

Milestones will need to be setup to allow for the proper per-Sprint views of tasks. These are setup externally to the project inside of the repository.

1. In the repository, navigate to the `Issues` tab.
   
   <img width="2877" height="1565" alt="Screenshot 2026-09-14 130845" src="https://github.com/user-attachments/assets/7b27ed38-e6eb-4047-962b-cfffd8adffd5" />
   
3. Select `Milestones` in the bottom left.
4. Select the green `New milestone` box in the upper right hand corner.
5. Add information: the current Sprint number, the end of the Sprint, and the Sprint goal.
  <img width="1378" height="635" alt="image" src="https://github.com/user-attachments/assets/14c91b52-50ab-4c19-81d7-81067ca58227" />
6. Repeat for every planned Sprint (refer to the myCourses schedule for specific dates).


## Projects
During a Sprint, task management will be undertaken through GitHub [Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects). 

These are project boards, where teams will keep track of their current, planned and completed tasks by organizing them into separate columns. Board organization differs slightly team by team, but generally all teams have columns for a Project Backlog, a Sprint Backlog, In Progress Tasks, Tasks Under Review, Completed Tasks, and a Task Graveyard.
 -    Project Backlog: used for tracking all tasks to be completed at some point over the project. When a task is created, this is where it first goes.
 -    Sprint Backlog: Tasks to be completed over the current Sprint. Tasks are taken from the project backlog at the beginning of the Sprint and placed here.
 -    In Progress: Tasks that are currently being worked on by someone. 
 -    Under Review: Completed tasks that are awaiting a PR or review from a lead.
 -    Completed: Tasks that have been finished. THIS INCLUDES DOCUMENTATION! Please document your code before considering it complete.
 -    Blocked: Tasks that cannot be worked on due to reliance on other tasks or other external factors.
 -    Graveyard: Tasks that were created but for one reason or another the team decided were not necessary. Placed here for posterity's sake, in case there's ever a need to reference an abandoned task. 

It's important to regularly update the project board, not just for your team's sake but for the production team and other leads to be able to keep track of progress across teams. The producers and Erika should be able to open up the project board at any given time and have a comprehensive understanding of where the project is at and what every team member is working on at a given time.

### Issue Creation

1. Type the issue name in the bottom dialogue box on the project board, then hit `enter`.
   
   <img width="1891" height="155" alt="image" src="https://github.com/user-attachments/assets/ca4f2129-780e-4b3a-b860-cb92915f4724" />
3. Select a type of [issue](https://github.com/rit-vip-echoes/.github/edit/main/profile/taskMgmt.md#issue-types)
4. Then fill out the needed information. Information needed varies depending on its type.
5. Add additional organizational information to each task.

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

### Status Deletion
1. Navigate to your project.
2. In the top-right, click the three dots icon to open the menu.

<img width="454" height="468" alt="Screenshot 2025-09-07 185343" src="https://github.com/user-attachments/assets/563f291b-89d9-4eca-9f00-d7713f374630" />

4. In the menu, click  Settings to access the project settings.
5. Navigate to the status section. 
6. Remove any uneeded statuses.

<img width="1792" height="761" alt="Screenshot 2025-09-07 185407" src="https://github.com/user-attachments/assets/23ee85a4-aa2b-40ab-bd6b-2d42d4593b09" />


## Issue Types
Each issue type has its own template information to fill out. These are not always required pieces of information, so use as much or as little of the templates as needed.

### Tasks
Tasks are general non-dev project tasks, and smaller dev tasks that don't qualify as a full feature. Examples would be minor art assets and system overhauls, as well as process documentation. 

### Features
A feature that needs to be added or modified for the project. Any kind of new player interaction would fall under this category; this includes UI systems, mechanics, controls, major art assets, etc. 

### Bugs
Use bugs to track issues and how they are reproduced. These should be added to the project board in the meeting after any playtest to make sure any bugs are not forgotten about and persist throughout the project far longer than they should.

It's very important that bugs, upon completion, receive extensive testing to make sure the bug was fully fixed and that no new bugs were created in the process. Ideally, when fixing a bug you do not create new bugs. However, if a bugfix is essential enough that its better to have a buggy fix to a bugfix, then you'll need to add the new bugs to the board as well. This should be a conversation with the team, not an individual decision to create more issues than you've solved. 


