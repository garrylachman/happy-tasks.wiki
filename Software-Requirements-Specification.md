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
* Pip

## External Interface Requirements
### 3.1 User Interfaces
Describe the logical characteristics of each interface between the software product and the users. This may include sample screen images, any GUI standards or product family style guides that are to be followed, screen layout constraints, standard buttons and functions (e.g., help) that will appear on every screen, keyboard shortcuts, error message display standards, and so on. Define the software components for which a user interface is needed. Details of the user interface design should be documented in a separate user interface specification.
### 3.2 Hardware Interfaces
Hardware can be used by developer implementation in a custom task.
### 3.3 Software Interfaces
* Python 3.4+
* [SQLAlchemy](https://www.sqlalchemy.org/) - a Database layer.
  * MySQL Client - [mysqlclient](https://pypi.org/project/mysqlclient/)
  * SQLite Client - [pysqlite](https://pypi.org/project/pysqlite/)
  * Oracle Client - [cx-Oracle](https://pypi.org/project/cx-Oracle/)
  * Postgres Client - [psycopg2](https://pypi.org/project/psycopg2/)
  * Microsoft SQL Client - [pyodbc](https://pypi.org/project/pyodbc/)
  * Firebird Client - [fdb](https://pypi.org/project/fdb/)
  * Sybase Client - [python-sybase](https://pypi.org/project/python-sybase/)
  * EXASOL Client - [sqlalchemy-exasol](https://pypi.org/project/sqlalchemy-exasol/)
* [schedule](https://pypi.org/project/schedule/) - Python job scheduling.
* [injector](https://pypi.org/project/injector/) - Dependecy Injector
* [fullqualname](https://pypi.org/project/fullqualname/) - The fully qualified name of an object in Python is the full dotted “path” to its definition
* [object_by_name](https://pypi.org/project/object_by_name/) - Get an object by name or dotted path, import if it necessary

Describe the connections between this product and other specific software components (name and version), including databases, operating systems, tools, libraries, and integrated commercial components. Identify the data items or messages coming into the system and going out and describe the purpose of each. Describe the services needed and the nature of communications. Refer to documents that describe detailed application programming interface protocols. Identify data that will be shared across software components. If the data sharing mechanism must be implemented in a specific way (for example, use of a global data area in a multitasking operating system), specify this as an implementation constraint.
### 3.4 Communications Interfaces
Describe the requirements associated with any communications functions required by this product, including e-mail, web browser, network server communications protocols, electronic forms, and so on. Define any pertinent message formatting. Identify any communication standards that will be used, such as FTP or HTTP. Specify any communication security or encryption issues, data transfer rates, and synchronization mechanisms.