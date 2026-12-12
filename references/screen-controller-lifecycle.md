# Screen Controller Lifecycle

A screen controller owns the behaviour and lifetime of one screen or UI feature.

## Lifecycle

~~~text
CREATE
  | resolve required instances
  | connect events
  v
CLOSED <---- Close()
  | Open()
  v
OPEN
  | state/data updates
  | navigation
  | async work
  v
CLOSED
  | Destroy()
  v
DESTROYED
~~~

## Controller responsibilities

- Resolve required GUI instances once.
- Own event connections.
- Own active tweens and temporary tasks.
- Expose a predictable Open/Close/Destroy API.
- Prevent duplicate activation.
- Ignore stale async results after close/destroy.
- Restore UI to a known state when reopened.

## Connection cleanup example

~~~lua
--!strict
local Janitor = {}
Janitor.__index = Janitor

function Janitor.new()
    return setmetatable({
        Items = {} :: {any},
        Destroyed = false,
    }, Janitor)
end

function Janitor:Add(item: any)
    assert(not self.Destroyed, "Cannot add to destroyed Janitor")
    table.insert(self.Items, item)
    return item
end

function Janitor:Destroy()
    if self.Destroyed then
        return
    end
    self.Destroyed = true

    for index = #self.Items, 1, -1 do
        local item = self.Items[index]
        if typeof(item) == "RBXScriptConnection" then
            item:Disconnect()
        elseif typeof(item) == "Instance" then
            item:Destroy()
        elseif typeof(item) == "thread" then
            pcall(task.cancel, item)
        elseif type(item) == "function" then
            pcall(item)
        end
        self.Items[index] = nil
    end
end

return Janitor
~~~

This is a small illustrative cleanup utility. Production code should define exactly which resource types it accepts and test cancellation/cleanup paths.

## Common lifecycle bugs

- A screen is opened repeatedly and every open connects another Activated handler.
- A tween completes after the screen has closed and changes hidden UI.
- A remote response updates an old selection.
- A delayed task refers to a destroyed instance.
- A card is rebuilt and the controller still points to its old instance.

## Test cases

Open/close repeatedly; trigger async request then close; reopen before old response; destroy while tweening; change selected item during load; verify no duplicate action and no Output errors.
