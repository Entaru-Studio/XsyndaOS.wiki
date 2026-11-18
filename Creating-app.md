Чтобы создать приложение нужно знать Lua.

1. Создайте главный файл приложения в директории `user/`, имя которого должно быть уникально (например `myGame.lua`) (команда `fs create user/myGame.lua`)
2. Внутри структура должна выглядеть как тут:

```lua
local m = {}

function m.start(ctx)
    term.clear()
    term.setCursorPos(1, 1)

    while not ctx.isClosed() do
        local ev = {os.pullEvent()}

        if ev[1] == "key" and keys.getName(ev[2]) == "home" then
            ctx.close()
        end

        -- Or here
    end

    -- Here's your code

    term.clear()
    term.setCursorPos(1, 1)
end

return m
```

3. После, вы можете открыть своё приложение, введя команду `run user/(название файла без расширения).lua`