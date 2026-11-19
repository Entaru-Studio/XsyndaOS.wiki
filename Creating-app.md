Чтобы создать приложение нужно знать Lua.

1. Создайте директорию для приложения `fs folder apps/myGame`
2. Создайте внутри файл `fs create apps/myGame/main.lua`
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

3. После, вы можете открыть своё приложение, введя команду `runApp (название приложения, в случае примера из пункта 1 указываем "myGame")`