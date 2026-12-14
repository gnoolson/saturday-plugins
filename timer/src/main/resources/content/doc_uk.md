<div class="pb-5">
    <a href="/plugin/timer">Завдання</a>
</div>

Модуль `timer` використовується для відкладеного запуску сценаріїв за таймером.

### API
```lua
local Timer = require("timer")

-- параметри для запуску сценарію із затримкою в 1 секунду (1000 мс)
local taskName = "task_1"
local delay = 1000
local scriptId = "xxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxx"
local args = {} -- таблиця параметрів, які будуть передані в Args сценарію

-- планування завдання; повертає id запланованого виконання (string)
-- якщо завдання з таким ім'ям уже існує — повертає nil
local id = Timer.createTask(taskName, delay, scriptId, args)

-- скасування запланованого виконання сценарію
-- повертає true, якщо завдання знайдено та скасовано
local flag = Timer.cancelTaskById(id)
-- local flag = Timer.cancelTaskByName("task_1")

-- перевірка, чи існує активне завдання
-- повертає true, якщо завдання заплановане та ще не виконане
-- local flag = Timer.taskExistsById(id)
-- local flag = Timer.taskExistsByName("task_1")

-- інформація про всі заплановані завдання (індексована таблиця / масив)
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
