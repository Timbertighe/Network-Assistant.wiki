# Scheduled Tasks
Tasks can be scheduled, rather than being run on request
This is useful for daily tasks that an admin would typically perform manually each day


&nbsp;<br>
## Scheduling Tasks
    Tasks are scheduled using the core/tasks.yaml file
    When configuring tasks, the module and function name needs to be known, requiring some understanding of certain plugins
    Tasks are scheduled when the process starts. Adding new tasks requires a restart of the process

## Scheduled Tasks Format
    Each root YAML object in this tasks.yaml is the name of a task, the details are in line below that

    For example:

```
getlogs:
  day_of_week: 'mon-fri'
  hour: 10
  minute: 00
  second: 0
  plugin: 'junos'
  module: 'jtac_logs'
  func: 'extensive_logs'
  args:
    - host: 'Router-1'
    - chat_id: 'xx:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx@unq.gbl.spaces'
```

    In this example, we have a task named 'getlogs'
    This runs on week days, at 10am local time
    It uses the 'extensive_logs' function in the junos plugin
    It will pass a hostname and a chat_id to the function
    





&nbsp;<br>
- - - -
# Files
## schedule_tasks.py
### sched_tasks()
    Gets a list of tasks to schedule, and schedules them

    Parameters:
        scheduler : APScheduler class
            A globally defined APScheduler class

    Raises:
        Exception
            If the confif file couldn't be loaded

    Returns:
        None
    
&nbsp;<br>
- - - -
## tasks.yaml
  Configure scheduled tasks
  An explanation of the task format is above
