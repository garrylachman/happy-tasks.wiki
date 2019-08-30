# Software Requirements Specification
### For Happy Tasks
* Version 1.0 approved
* Prepared by [Garry Lachman](https://github.com/garrylachman)
* 15/08/2019

# Table of Contents
	1. [For Happy Tasks](#for-happy-tasks) 
	1. [Revision History](#revision-history) 
1. [1. Introduction](#1-introduction) 
	1. [1.1 Purpose ](#11-purpose-) 
	1. [1.2 Product Scope](#12-product-scope) 
	1. [1.3 References](#13-references) 
1. [2. Overall Description](#2-overall-description) 
	1. [2.1 Product Perspective](#21-product-perspective) 
	1. [2.2 Product Functions](#22-product-functions) 
		1. [2.2.1 Flow](#221-flow) 
		1. [2.2.2 Executer](#222-executer) 
	1. [2.3 User Classes and Characteristics](#23-user-classes-and-characteristics) 
	1. [2.4 Operating Environment](#24-operating-environment) 
	1. [2.5 Design and Implementation Constraints](#25-design-and-implementation-constraints) 
	1. [2.6 User Documentation](#26-user-documentation) 
	1. [2.7 Assumptions and Dependencies](#27-assumptions-and-dependencies) 
1. [3. External Interface Requirements](#3-external-interface-requirements) 
	1. [3.1 User Interfaces](#31-user-interfaces) 
	1. [3.2 Hardware Interfaces](#32-hardware-interfaces) 
	1. [3.3 Software Interfaces](#33-software-interfaces) 
			1. [3.3.1 Libraries](#331-libraries) 
			1. [3.3.2 Multiprocess](#332-multiprocess) 
			1. [3.3.3 Tasks](#333-tasks) 
	1. [3.4 Communications Interfaces](#34-communications-interfaces) 
		1. [3.4.1 API / Dashboard](#341-api-/-dashboard) 
		1. [3.4.2 Tasks](#342-tasks) 
1. [4. System Features](#4-system-features) 
	1. [4.1 Task](#41-task) 
		1. [4.1.1 Description](#411-description) 
		1. [4.1.2 Inputs](#412-inputs) 
		1. [4.1.3 Progress Status](#413-progress-status) 
		1. [4.1.4 Lifecycle ](#414-lifecycle-) 
		1. [4.1.5   Stimulus/Response Sequences](#415---stimulus/response-sequences) 
		1. [4.1.6  Functional Requirements](#416--functional-requirements) 
	1. [4.2 Flow](#42-flow) 
		1. [4.2.1 Description](#421-description) 
		1. [4.2.2 Example](#422-example) 
			1. [4.2.2.1 Flow Sequence Diagram](#4221-flow-sequence-diagram) 
			1. [4.2.2.2 Flow Tasks](#4222-flow-tasks) 
			1. [4.2.2.3 Flow Config](#4223-flow-config) 
		1. [4.2.3 Execution](#423-execution) 
		1. [4.2.4 Lifecycle](#424-lifecycle) 
		1. [4.2.5   Stimulus/Response Sequences](#425---stimulus/response-sequences) 
		1. [4.2.6  Functional Requirements](#426--functional-requirements) 
	1. [4.3 Executer](#43-executer) 
		1. [4.3.1 Description](#431-description) 
			1. [4.3.1.1 Executer Queue](#4311-executer-queue) 
			1. [4.3.1.2 Executer Workers](#4312-executer-workers) 
			1. [4.3.1.3 Executer Sequence Diagram](#4313-executer-sequence-diagram) 
		1. [4.3.2 Config Options](#432-config-options) 
		1. [4.3.5   Stimulus/Response Sequences](#435---stimulus/response-sequences) 
		1. [4.3.6  Functional Requirements](#436--functional-requirements) 
1. [5. Enumerations](#5-enumerations) 
	1. [5.1 ErrorLevel](#51-errorlevel) 
	1. [5.2 TaskStatus](#52-taskstatus) 
1. [6. Exceptions](#6-exceptions) 
	1. [6.1 ConfigException](#61-configexception) 
		1. [6.1.1 TaskConfigException](#611-taskconfigexception) 
		1. [6.1.2 FlowConfigException](#612-flowconfigexception) 
		1. [6.1.3 DaemonConfigException](#613-daemonconfigexception) 
		1. [6.1.4 ExecutorConfigException](#614-executorconfigexception) 
	1. [6.2 TaskValidationException](#62-taskvalidationexception) 
	1. [6.3 TimeoutException](#63-timeoutexception) 
		1. [6.3.1 TaskTimeoutException](#631-tasktimeoutexception) 
		1. [6.3.2 FlowTimeoutException](#632-flowtimeoutexception) 
	1. [6.4 IPCException](#64-ipcexception) 
		1. [6.4.1 IPCBindException](#641-ipcbindexception) 
	1. [6.5 ExecutorWorkersException](#65-executorworkersexception) 


### Revision History
| Name    | Description                     | Revision | Date       |
| :------ | :------------------------------ | :------- | :--------- |
| Initial | Describes Task, Flow & Executor | 1.0.0    | 15/08/2019 |


## 1. Introduction
### 1.1 Purpose 
"Happy Tasks" is an easy Python Framework for building tasks based batch processes. A network of pipelines, triggers, dependencies, workflow management, reporting & scheduling.
Designed to operate on a backend server that performs batch jobs like ETA, Aggregation and any other backend task.

### 1.2 Product Scope
The primary goal is to provide an easy framework to build, run & schedule backend tasks. Each task divided into small jobs, each job responsible to its own scope only. Each job can trigger other jobs and pipe the result to the next one. The workflow must be monitored in each step of the workflow. A User Interface client will show the tasks, the running tasks, the pipelines and alert in case of failure.

Provide a short description of the software being specified and its purpose, including relevant benefits, objectives, and goals. Relate the software to corporate goals or business strategies. If a separate vision and scope document is available, refer to it rather than duplicating its contents here.
### 1.3 References
TBD

## 2. Overall Description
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
#### 2.2.1 Flow
![Tasks Flow](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Happy-Tasker-SRS-Flow1.png)
#### 2.2.2 Executer
![Executer Flow](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Deamon-Executer-flow.png)
### 2.3 User Classes and Characteristics
| User        | Description                                                  |
| :---------- | :----------------------------------------------------------- |
| Developer   | The developer has to build the tasks and the flow sequence. Python knowledge is required. |
| DevOps / IT | The server can be installed by the DevOps/IT team or by the developer. |
| Admin       | Admin has the rights to access the dashboard, perform maintenance tasks from the dashboard and modify parameters. |
### 2.4 Operating Environment
The software designed to run on Linux server but with small adjustments can be run on any operating system that runs Python 3.x. The hardware requirements depend on the tasks.
### 2.5 Design and Implementation Constraints
The tasks must be developed by the program needs, We provide only task abstraction and some basic tasks. The developer must have knowledge in Python 3.x. 
### 2.6 User Documentation
Guidelines, documentation & examples will be delivered along with the software.
### 2.7 Assumptions and Dependencies
* Python 3.4+
* Pip

## 3. External Interface Requirements
### 3.1 User Interfaces
Describe the logical characteristics of each interface between the software product and the users. This may include sample screen images, any GUI standards or product family style guides that are to be followed, screen layout constraints, standard buttons and functions (e.g., help) that will appear on every screen, keyboard shortcuts, error message display standards, and so on. Define the software components for which a user interface is needed. Details of the user interface design should be documented in a separate user interface specification.
### 3.2 Hardware Interfaces
Hardware can be used by developer implementation in a custom task.
### 3.3 Software Interfaces
##### 3.3.1 Libraries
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
* [python-interface](https://pypi.org/project/python-interface/) - Python interfaces

##### 3.3.2 Multiprocess
The daemon operates in own process and the executor runs on multiple processes. The communication between the processes works on IPC (Inter-Process Communication) based on TCP/IP. The daemon listens on a specific port and the works connect to daemon port and listen for incoming jobs.
Working in TCP/IP mode opens the opportunity to run the job across multiple servers.

##### 3.3.3 Tasks
Each task exposes methods and properties, please read more in tasks feature.

### 3.4 Communications Interfaces
#### 3.4.1 API / Dashboard
The API and the dashboard communicate using the HTTP protocol. The port & the bind-address can be select using a configuration file. For local machine - loop-back can be selected, for the local network - private network address or 0.0.0.0 for the wide world. More restrictions can be applied using servers Firewall like [iptables](https://linux.die.net/man/8/iptables).

#### 3.4.2 Tasks
The tasks can interact with different external interfaces like HTTP Calls, Database servers, Network FS or E-Mail. A custom task can implement any protocol that allowed in the server's firewall.


## 4. System Features

### 4.1 Task
> ID: <a id='FEATURE-1'>FEATURE-1</a>
#### 4.1.1 Description
The task implements the logic and the execution of the task. Each task has to execute the minimal as can logic and move the output data to the next task.  The idea behind seperating the logic to many task is the ability to catch errors, bugs & optimize performace. When we mix many components to one task we lose the ability to monitor the process by details.

The task recive an input data from the flow or other tasks. The task can be depened on multiple task that need to complete. A good example if 2 log readers that pass the data to aggregations task that combine the data.

* Task: **readUserUseageInServiceATask** - on complete run: `calculateUserUseage`
* Task: **readUserUseageInServiceBTask**- on complete run: `calculateUserUseage`
* Task: **calculateUserUseage** - depends on `readUserUseageInServiceATask` and `readUserUseageInServiceBTask`

The Flow is in change to manage the dependecices between the tasks. The task works in sandbox, its recive input and return output.

#### 4.1.2 Inputs
| Name       | Description                                                  |
| :--------- | :----------------------------------------------------------- |
| **name**   | Task friendly name                                           |
| **config** | The task configurations. The config can be generated from flow config or by caller task |
| **flow**   | The `Flow` details that contains: session_id, timestamp, caller_task |
| **in_data** | Array of input data. in some senerius the task can be depend on 1 or more other tasks,  in case of multiple task, the input data assigned as array. each element must contains the data itself and a source property.

#### 4.1.3 Progress Status
The task must be in one of the following progress status. The status is declared by the task depends on the progress.

For more details see [TaskStatus](#52-TaskStatus).

#### 4.1.4 Lifecycle 
The task has lifecycle, like any other creature. Its born, its learn, its work, its die. Each step in the lifecycle has to be hookable.

| Name                | Progress Status                              | Description                                                  |
| :------------------ | :------------------------------------------- | :----------------------------------------------------------- |
| **Init**            | `TaskStatus.NOT_STARTED`                     | Task initialization, in this stage the task is being created, still not configuration or data is knowen |
| **Config**          | `TaskStatus.NOT_STARTED`                     | The task is receiving the configuration from the flow        |
| **Data**            | `TaskStatus.NOT_STARTED`                     | The task is receiving the data from previus task             |
| **Pre Validation**  | `TaskStatus.NOT_STARTED`                     | The task is validating the input data                        |
| **Execution**       | `TaskStatus.RUNNING`                         | The tasks main logic, the tasks magic is done here           |
| **Post Validation** | `TaskStatus.RUNNING`                         | The task is validating the output data                       |
| **End of Life**     | `TaskStatus.COMPLETED` or `TaskStatus.ERROR` | The task is complete or failure, the output data is ready.   |
| **R.I.P**           | `TaskStatus.COMPLETED` or `TaskStatus.ERROR` | Rest in Peace. The object is being destroyed                 |


#### 4.1.5   Stimulus/Response Sequences
|      | Stimulus                           | Response                                                     |
| :--: | :--------------------------------- | :----------------------------------------------------------- |
|  1   | **Task object created**            | Init hook is called. New task object is created.             |
|  2   | **Task configuration is assigned** | Config hook is called with the task configuration as param. if this hook is implemented the configuration can be changed inside the hook and the modified version has to be passed to method. |
|      | :heavy_check_mark: Success         | The modifided configuration is assinged to the tasks variable |
|      | :x: Fail                           | The task has to rise an exception, the flow will handle it.  |
|  3   | **Task input data is assigned**    | Input hook is called with the task input data array as param. The task can receive data from one or more previous tasks so we use array. if this hook is implemented the data can be changed inside the hook and the modified version has to be passed to parent method |
|      | :heavy_check_mark: Success         | The modifided input data is assinged to the tasks variable   |
|      | :x: Fail                           | The task has to rise an exception, the flow will handle it.  |
|  4   | **Validate task input**            | Pre Validate hook is called in order to validate if the input data are valid, in case of invalid data `error(e)` method will be called. |
|      | :heavy_check_mark: Success         | The task is ready for execution. The task is change the progress status to `TaskStatus.RUNNING`. |
|      | :x: Fail                           | An exception must be created or catched than assigned to a variable. The task is change the progress status to `TaskStatus.ERROR`. |
|  5   | **Execution**                      | Execute hook is called in order to start the task execution. The tasks magic is happen here. |
|      | :heavy_check_mark: Success         | The output data is assigned to a variable, waiting for post validation.. |
|      | :x: Fail                           | An exception must be created or catched than assigned to a variable. The task is change the progress status to `TaskStatus.ERROR`. |
|  6   | **Validate task output**           | Post Validate hook is called in order to validate if the input data are valid, in case of invalid data `error(e)` method will be called. |
|      | :heavy_check_mark: Success         | The task is change the progress status to `TaskStatus.COMPLETED`. |
| | :x: Fail | An exception must be created or catched than assigned to a variable. 

#### 4.1.6  Functional Requirements
* [Enumerations](#Enumerations)
	* [TaskStatus](#52-TaskStatus)

### 4.2 Flow
> ID: <a id='FEATURE-2'>FEATURE-2</a>
#### 4.2.1 Description
If the Task is the micro - the job itself, the Flow is the macro plan. Here we design the sequence of tasks, their inputs, configs, the triggers. The Flow is in charge of how when running when and the result of each action.

The Flow handle the dependencies between  the tasks and  the triggers of  each Task in case of successful run or exception.

#### 4.2.2 Example
-  We provide HTTP proxy services, and our users are limited in the amount of bandwidth they can consume.
-  The proxy server writes log files for every request includes the bandwidth spent.
-  In case the user spends his bandwidth cap, we send an alert email and suspend the account.
-  In case of error - send email to administrator.

##### 4.2.2.1 Flow Sequence Diagram

![Flow Sequence Diagram](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Flow_Example.png)

##### 4.2.2.2 Flow Tasks
`logReaderTask` is our first task. The input data is an absolute path to log file or logs folder+file pattern provided by the flow. There are no dependencies on other tasks. Our logic is to scan the logs folder (in case we provide folder+patten), open & read the file/s line by line. We don't parse the file to separate the logic between tasks and option to use the same task with different config.
If the task complete successfully we trigger the `parseLogsTask`, in case of an error we trigger `reportAdministratorTask`.

> `logReaderTask` config section in YAML format.

```yml
name: logReaderTask
task: tasks.fs.FileReader
config:
  output: list
input_data:
  directory: "/var/log/"
  pattern: "users_[0-9]+.log"
triggers:
  complete:
    - parseLogsTask
  error:
    - reportAdministratorTask
```


`parseLogsTask` is receiving as input the output of the previous task. In `logReaderTask` config we specify `list` as output format, this configuration must be handled in the task. The task logic is to aggregate the log row and calculate how much each bandwidth each user used. This task depended on `logReaderTask`, we have to specify this.
If the task completes successfully, we trigger two tasks: `suspendUsersTask` and `sendAlertTask`, the tasks will be executed together.
In case of an error, we trigger `sendAlertTask`.

> `parseLogsTask` config section in YAML format.

```yml
name: parseLogsTask
task: tasks.custom.ParseLogs
dependencies:
  tasks:
    - logReaderTask
triggers:
  complete:
    - suspendUsersTask
    - sendAlertTask
  error:
    - reportAdministratorTask
```

`suspendUsersTask` is receiving aggregated bandwidth usage by users, this task is in a change to suspend users that spent their bandwidth limit. We can use the config to specify the threshold. This task does not trigger more tasks.

> `suspendUsersTask` config section in YAML format.

```yml
name: suspendUsersTask
task: tasks.custom.users.Suspend
config:
  threshold: 
    unit: MB
    value: 500
dependencies:
  tasks:
    - parseLogsTask
triggers:
  error:
    - reportAdministratorTask
```

`sendAlertTask` is receiving aggregated bandwidth usage by users, this task is sending email to users before reach thier limits. We can use the config to specify the threshold. This task does not trigger more tasks.

> `sendAlertTask` config section in YAML format.

```yml
name: sendAlertTask
task: tasks.custom.users.Alert
config:
  threshold: 
    unit: MB
    value: 400
    email: true
dependencies:
  tasks:
    - parseLogsTask
triggers:
  error:
    - reportAdministratorTask
```

`reportAdministratorTask` is our fallback task in case of error, the task is receving the error message from the failure task. This task can send email report or any job.

> `reportAdministratorTask` config section in YAML format.

```yml
name: reportAdministratorTask
task: tasks.custom.report.Email
config:
  email:
    to:
      - support@example.com
      - admin@example.com
    smtp:
      host: smtp.example.com
      port: 25
      username: username1
      password: password1
```

##### 4.2.2.3 Flow Config
The flow config contains all the flow tasks with their config. This example includes all the tasks configuration we demonstrate in previous section.

```yml
vars: #Use of YAML anchors to avoid typos
  tasks:
    - &logReaderTask "logReaderTask"
    - &parseLogsTask "parseLogsTask"
    - &reportAdministratorTask "reportAdministratorTask"
    - &suspendUsersTask "suspendUsersTask"
    - &sendAlertTask "sendAlertTask"

name: usersUsageFlow #Flow name
schedule: #Flow schedule (like crontab)
  enabled: true
  crontab: "*/15 * * * *" #Crontab format schedule
entrypoint: *logReaderTask #Entrypoint task

tasks: #Tasks list
- name: *logReaderTask
  task: tasks.fs.FileReader
  config:
    output: list
  input_data:
    directory: "/var/log/"
    pattern: users_[0-9]+.log
  triggers:
    complete:
      - *parseLogsTask
    error:
      - *reportAdministratorTask
- name: *parseLogsTask
  task: tasks.custom.ParseLogs
  dependencies:
    tasks:
      - *logReaderTask
  triggers:
    complete:
      - *suspendUsersTask
      - *sendAlertTask
    error:
      - *reportAdministratorTask
- name: *suspendUsersTask
  task: tasks.custom.users.Suspend
  config:
    threshold:
      unit: MB
      value: 500
  dependencies:
    tasks:
      - *parseLogsTask
  triggers:
    error:
      - *reportAdministratorTask
- name: *sendAlertTask
  task: tasks.custom.users.Alert
  config:
    threshold:
      unit: MB
      value: 400
      email: true
  dependencies:
    tasks:
      - *parseLogsTask
  triggers:
    error:
      - *reportAdministratorTask
- name: *reportAdministratorTask
  task: tasks.custom.report.Email
  config:
    email:
      to:
        - support@example.com
        - admin@example.com
      smtp:
        host: smtp.example.com
        port: 25
        username: username1
        password: password1
```

#### 4.2.3 Execution
The execution is done by a different process called `Executer`. The task details are sent via IPC to the executor. The flow just sends the jobs to the executor and wait for the results.
Multiple tasks can be sent to the `Executer` is thier dependecies already executed. The `Executer` manage an internal queue for execution.

#### 4.2.4 Lifecycle
The flow lifecycle starts when the scheduler decides to begin the `Flow`. The schedule parameters are configurable via the `Flow` YAML file.
The first task is sent to the `Executer`. The first task is the entry point task defined in `Flow` YAML.
Complete or Errors triggers must trigger the next tasks. 
The flow ends when no more tasks to execute. When the last triggered task has been completed, the flow will be reported as successful or failure.

#### 4.2.5   Stimulus/Response Sequences
|                | Stimulus                                     | Response                                                     |
| :------------: | :------------------------------------------- | :----------------------------------------------------------- |
|       1        | **Parsing configuration**                    | The first action of the flow is to load the YAML configuration file. |
|                | :heavy_check_mark: Success                   | The flow can contiune.                                       |
|                | :x: Fail                                     | Throws an Exception, the `Deamon` will catch the exception and report it. |
|       2        | **The flow ready for entry point execution** | The flow loaded and validate the configuration file. Now the first task sent to `Executor`. |
|                | :heavy_check_mark: Success                   | The executed task complete trigger tasks is sent to `Executer` |
|                | :x: Fail                                     | The executed task error trigger tasks is sent to `Executer`. If no triggers and flow throw Exception. |
|       3        | **Task execution completed**                 | Task that sent to execution is retuned successfully          |
|   _Triggers_   | With dependencies                            | The task has on complete triggers buy some of the triggered tasks have dependencies on tasks that still executing. In this case we will wait untill all dependencies will be completed. |
|   _Triggers_   | Without dependencies                         | The tasks sent to the `Executer`.                            |
|   _Triggers_   | Mixed                                        | Only the tasks that has all the dependencies or tasks without dependencies are sent to the `Executer`. |
| ~~_Triggers_~~ |                                              | No new tasks is sent to the `Executer`. No action is taken in case other tasks will trigger new tasks. |
|       4        | **No tasks left for execution**              | The flow is completed, reports back to the `Deamon` as completed task. |

#### 4.2.6  Functional Requirements
* [FEATURE-1](#FEATURE-1) - Task
* [FEATURE-3](#43-Executer) -Executer


### 4.3 Executer
> ID: <a id='FEATURE-3'>FEATURE-3</a>
#### 4.3.1 Description
A separate process that communicates with the daemon using IPC (Inter-Process Communication) to receive tasks to execute. The executer contains two separate parts.

##### 4.3.1.1 Executer Queue
The queue holds the tasks for execution. Each task the IPC got goes to the queue and wait for pick up.
##### 4.3.1.2 Executer Workers
Each Worker run on its own thread. The worker is pulling the queue for a task for execution, execute the task, return the output, and pull next task.
##### 4.3.1.3 Executer Sequence Diagram
![Executer Sequence Diagram](https://raw.githubusercontent.com/garrylachman/happy-tasks/wiki-files/srs/images/Executer_Sequenece.png)

#### 4.3.2 Config Options
The executor is configured via the daemon. Only the options will be covered here. The implementation will be described in the Daemon section.

> Executor YAML config section 
```YAML
ipc:
  host: 127.0.0.1
  port: 9000
log:
  dir: "/var/logs/happy_tasks"
  level: 1
workers:
  min: 1
  max: 5
```

| Name            | Type                         | Description                                                  |
| :-------------- | :--------------------------- | :----------------------------------------------------------- |
| **ipc.host**    | string                       | IPC listen host, for local binding use 127.0.0.1 (default), private network ip for private network access or 0.0.0.0 for public. |
| **ipc.port**    | int                          | IPC listen port (default 9000)                               |
| **workers.min** | int                          | Min number of workers (threads, default 1).                  |
| **workers.max** | int                          | Max number of workers (threads, default 1).                  |
| **log.dir**     | string                       | Logs directory.                                              |
| **log.level**   | [ErrorLevel](#51-ErrorLevel) | Logger level.                                                |

#### 4.3.5   Stimulus/Response Sequences
|      | Stimulus                                | Response                                                     |
| :--: | :-------------------------------------- | :----------------------------------------------------------- |
|  1   | **Parsing configuration**               | The executor parsing the configuration.                      |
|      | :heavy_check_mark: Success              | Continue to initialization                                   |
|      | :x: Fail                                | Rise [ExecutorConfigException](#614-ExecutorConfigException) exception |
|  2   | **Start workers**                       | The executor starting worker threads, the number of threads specified in the config |
|      | :heavy_check_mark: Success              | Workers waiting for work                                     |
|      | :x: Fail                                | Rise [ExecutorWorkersException](#65-ExecutorWorkersException) exception |
|  3   | **Start IPC**                           | The IPC is started and try to bind on provided host and ported gived in config. |
|      | :heavy_check_mark: Success              | The IPC is listening for incoming tasks                      |
|      | :x: Fail                                | Rise [IPCBindException](#641-IPCBindException) exception     |
|  4   | **Receive new task**                    | The task is added to the queue. If there are free worker the task will be pull for execution, and if the worker is busy the task will wait until one of the workers will be ready. |
|  5   | **The worker finish to execute a task** | The tasks output is returned to the executor and send back via IPC to the Daemon. |
|  6   | **Task execution timeout**              | If the task is execution over the time setted in the task, the worker rise exception [TaskTimeoutException](#631-TaskTimeoutException). |


#### 4.3.6  Functional Requirements
* [FEATURE-4](#44-Daemon) -Daemon
* [Exceptions](#Exceptions)
	* [IPCBindException](#641-IPCBindException)
	* [ExecutorWorkersException](#65-ExecutorWorkersException)
	* [ExecutorConfigException](#614-ExecutorConfigException)
	* [TaskTimeoutException](#631-TaskTimeoutException)
* [Enumerations](#Enumerations)
	* [ErrorLevel](#51-ErrorLevel)

## 5. Enumerations
An enumeration is a set of symbolic names (members) bound to unique, constant values. Within an enumeration, the members can be compared by identity, and the enumeration itself can be iterated over.

### 5.1 ErrorLevel
| Name      | Value |
| :-------- | :---- |
| **OFF**   | 0     |
| **DEBUG** | 1     |
| **INFO**  | 2     |
| **WARN**  | 3     |
| **ERROR** | 4     |
| **FATAL** | 5     |
| **ALL**   | 6     |

### 5.2 TaskStatus
| Name            | Value | Description                                                  |
| :-------------- | :---- | :----------------------------------------------------------- |
| **NOT_STARTED** | 0     | The task not started yet                                     |
| **RUNNING**     | 1     | The task is executing the logic                              |
| **COMPLETED**   | 2     | The task complete the execution                              |
| **ERROR**       | 3     | The task is failure to validate the input data or the execution failure |

## 6. Exceptions
When an error occurs, or exception as we call it, Python will normally stop and generate an error message. Happy tasks provides and handle set of custom exception.

### 6.1 ConfigException
#### 6.1.1 TaskConfigException
#### 6.1.2 FlowConfigException
#### 6.1.3 DaemonConfigException
#### 6.1.4 ExecutorConfigException
### 6.2 TaskValidationException
### 6.3 TimeoutException
#### 6.3.1 TaskTimeoutException
#### 6.3.2 FlowTimeoutException
### 6.4 IPCException
#### 6.4.1 IPCBindException
### 6.5 ExecutorWorkersException