# Software Requirements Specification
## For  Happy Tasks
* Version 1.0 approved
* Prepared by [Garry Lachman](https://github.com/garrylachman)
* 15/08/2019

Table of Contents
=================

## 1. Introduction
### 1.1 Purpose 
"Happy Tasks" is an easy Python Framework for building tasks based batch processes. A network of pipelines, triggers, dependencies, workflow management, reporting & scheduling.
Designed to operate on a backend server that performs batch jobs like ETA, Aggregation and any other backend task.

### 1.2 Product Scope
The primary goal is to provide an easy framework to build, run & schedule backend tasks. Each task divided into small jobs, each job responsible to its own scope only. Each job can trigger other jobs and pipe the result to the next one. The workflow must be monitored in each step of the workflow. A User Interface client will show the tasks, the running tasks, the pipelines and alert in case of failure.

Provide a short description of the software being specified and its purpose, including relevant benefits, objectives, and goals. Relate the software to corporate goals or business strategies. If a separate vision and scope document is available, refer to it rather than duplicating its contents here.
### 1.3 References
TBD

## Overall Description
### 2.1 Product Perspective
![Product Perspective UML](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Product_Perspective.png)

### 2.2 Product Functions
- **Daemon** - runs as service and responsible for runs the tasks by their schedule, triggers or dependencies.
- **Base Task** - an abstract task that contains similar functionality for all tasks like input, output, execution, dependencies & triggers.
- **Basic Tasks** - Basic and common tasks that extend the Base Task. The basic tasks can be extended by the user later. ex: 
  - **File System Task** (watchdog, import, export).
  - **Http Task** (API requests, scraping, reporting).
  - **DB Task** (will be extended as new tasks for each database server, will contain library like SQLAlchemy)
  - **Parser Task** (will be extended as new tasks for different files types like LOG, CSV, TXT...)
  - **MapFilterReduce Task** (map, filter, and reduce. can be used separately or all three combinations)
- **Flow** - The flow is a collection of connected tasks together creating a complete task.
- **Dashboard** - Web-based dashboard, view, edit, add & remove flows, watch logs & alerts.
- **API** - HTTP API used by the dashboard or/and by the user by 3rd party software.
#### Flow
![Tasks Flow](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Happy-Tasker-SRS-Flow1.png)
#### Executer
![Executer Flow](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Deamon-Executer-flow.png)
### 2.3 User Classes and Characteristics
| User | Description |
|:---|:---|
| Developer | The developer has to build the tasks and the flow sequence. Python knowledge is required. |
| DevOps / IT | The server can be installed by the DevOps/IT team or by the developer. |
| Admin | Admin has the rights to access the dashboard, perform maintenance tasks from the dashboard and modify parameters. | 
### 2.4 Operating Environment
The software designed to run on Linux server but with small adjustments can be run on any operating system that runs Python 3.x. The hardware requirements depend on the tasks.
### 2.5 Design and Implementation Constraints
The tasks must be developed by the program needs, We provide only task abstraction and some basic tasks. The developer must have knowledge in Python 3.x. 
### 2.6 User Documentation
Guidelines, documentation & examples will be delivered along with the software.
### 2.7 Assumptions and Dependencies
* Python 3.4+
