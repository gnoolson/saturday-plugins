<div class="pb-5">
    <a href="/plugin/timer">Tasks</a>
</div>

The `timer` module is used to schedule delayed script executions.

### API
```lua
local Timer = require("timer")

-- parameters for running a script with a 1-second (1000 ms) delay
local taskName = "task_1"
local delay = 1000
local scriptId = "xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxx"
local args = {} -- table of arguments passed to the target script's Args

-- schedule a task; returns the scheduled execution id (string)
-- returns nil if a task with the same name already exists
local id = Timer.createTask(taskName, delay, scriptId, args)

-- cancel a scheduled script execution
-- returns true if the task was found and canceled
local flag = Timer.cancelTaskById(id)
-- local flag = Timer.cancelTaskByName("task_1")

-- check if an active task exists
-- returns true if the task is scheduled and has not yet executed
-- local flag = Timer.taskExistsById(id)
-- local flag = Timer.taskExistsByName("task_1")

-- retrieve information about all scheduled tasks (array table)
local info = Timer.info()

Output.print(info)
--[[
{
    "1":{
        "delay":1000,
        "name":"task_1",
        "id":"xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxx"
    }
}
]]
```