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
##### Libraries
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

###### Multiprocess
The daemon operates in own process and the executor runs on multiple processes. The communication between the processes works on IPC (Inter-Process Communication) based on TCP/IP. The daemon listens on a specific port and the works connect to daemon port and listen for incoming jobs.
Working in TCP/IP mode opens the opportunity to run the job across multiple servers.

###### Tasks
Each task exposes methods and properties, please read more in tasks feature.

### 3.4 Communications Interfaces
###### API / Dashboard
The API and the dashboard communicate using the HTTP protocol. The port & the bind-address can be select using a configuration file. For local machine - loop-back can be selected, for the local network - private network address or 0.0.0.0 for the wide world. More restrictions can be applied using servers Firewall like [iptables](https://linux.die.net/man/8/iptables).

###### Tasks
The tasks can interact with different external interfaces like HTTP Calls, Database servers, Network FS or E-Mail. A custom task can implement any protocol that allowed in the server's firewall.

## System Features

### 4.1 Base Task

#### 4.1.1 Description
The abstraction class for a task contains the base needed implementation for the task to run. Any class must have to extend this class.
##### 4.1.1.1 Properties
| Property | Type | Required | Description |
|:---------|:---------|:---------:|:------------|
| name | string | :heavy_check_mark: | Task friendly name |
| status | enum | :heavy_check_mark: | **Progress status**<ul><li>`NOT_STARTED`</li><li>`RUNNING`</li><li>`IDLE`</li><li>`COMPLETED`</li><li>`ERROR`</li></ul> |
| error | Exception | | In case of error, the exception is assigned to this property |
| config | ITaskConfig | Task configuration from flow's task config |
| in_data | ITaskInput | Task input data |
| out_data | ITaskOutput | Task output data |

##### 4.1.1.2 Lifecycle Hooks
| Hook | Return | Purpose |
|:-----|:-------|:--------|
| initHook() | void | Task initialize, runs before input data is assigned |
| configHook(ITaskConfig) | ITaskConfig | Task configuration assignment, by default the config is assigned to self.config, in this hook, the config can be modified. the modified config has to call parent method (`super().configHook(ITaskConfig)`) |
| inputHook(ITaskInput) | data | Data input assign, by default the data is assigned to self.data, in this hook, the data can be modified. the modified data has to call parent method (`super().inputHook(ITaskInput)`) |
| validateHook() | boolean | Validate the input data and return True if the input data validated or False if not |
| executeHook() | void | Data execution hook. Here the task logic is done |
| outputHook() | ITaskOutput | The hook is run after execution is done and the `status` changed to `COMPLETED` |
| idleHook() | void | The Hook is run when `status` changed to `IDLE` |

##### 4.1.1.3 Methods
| Method | Purpose |
|:-------|:--------|
| complete() | `status` changed to `COMPLETED` |
| error(e) | In case of exception call this method with the Exception object, `status` changed to `ERROR` |

#### 4.1.2   Stimulus/Response Sequences
| Stimulus | Response |
|:---------|:---------|
| Task object created | initHook is called |
| Task configuration is assigned | configHook is called with the task configuration as param. if this hook is implemented the configuration can be changed inside the hook function and the modified version has to be passed to parent function (`super().configHook(ITaskConfig)`). The configuration can be accessed using `self.config` property  |
| Task input data is assigned | inputHook is called with the task input data as param. if this hook is implemented the data can be changed inside the hook function and the modified version has to be passed to parent function (`super().inputHook(ITaskInput)`). The data can be accessed using `self.in_data` property |
| Validate task input | validateHook is called in order to validate if the input data are valid, in case of invalid data `error(e)` method will be called. |
| Execution | executeHook is called in order to start the task execution. At the end the task must call `complete()` or `error(e)` methods.  |
| Task execution complete - successfully | The task output has to be assigned to `self.out_data` property and `self.complete()` method has to be called |
| Task execution complete - failed | In case the task cannot be completed or something goes wrong, the method `self.error(e)` has to be called. The first param must be the Exception |

List the sequences of user actions and system responses that stimulate the behavior defined for this feature. These will correspond to the dialog elements associated with use cases.
#### 4.1.3   Functional Requirements
Itemize the detailed functional requirements associated with this feature. These are the software capabilities that must be present in order for the user to carry out the services provided by the feature, or to execute the use case. Include how the product should respond to anticipated error conditions or invalid inputs. Requirements should be concise, complete, unambiguous, verifiable, and necessary. Use “TBD” as a placeholder to indicate when necessary information is not yet available.
 
Each requirement should be uniquely identified with a sequence number or a meaningful tag of some kind.

