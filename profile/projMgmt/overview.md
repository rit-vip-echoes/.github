## Overview
Keeping track of progress, planning and managing deadlines, and documentation will be handled in 3 key areas.

- GitHub Projects handles the tracking of tasks, deadlines and sprint planning.
- A GitHub repository Wiki page will store technical documentation related to the architecture and execution of the game right in the repository for easy access.
- A Google Docs Game Design Document (GDD) will store information related to the actual design of the game, as well as meeting notes and playtest feedback.

High Level Workflow
    <br>`Sprint Plan adds feature` -> `Issue for feature added to taskboard` -> `Work on the feature` -> `Finished and tested feature` -> `Documentation added to Wiki and GDD Doc` -> `Create Pull Request` -> `Approved Pull Request closes issue and merges feature`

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