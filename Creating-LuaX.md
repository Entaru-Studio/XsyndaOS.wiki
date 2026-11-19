LuaX выполняет Lua-код, который помимо этого может выполнять системные команды. Он имеет синтаксис Lua с доп. командой `runCommand()`.

Пример:
```lua
-- Open Updater
runCommand("runApp Updater")
```