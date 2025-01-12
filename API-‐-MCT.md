The MCT object is the core starting point for interacting with the underlying Tool - to submit any new settings, to tweak the UI, or to respond to events.

***
## Retrieving MCT
The core MCT object can be retrieved using the following function:
```lua
local mct = get_mct()
```

It's a best-practice to retrieve the MCT object and then confirm it exists. This allows a modder to have fallback settings used when a user doesn't enable MCT.

```lua
local mct = get_mct()
if not is_nil(mct) then
    -- run your code!
end
```
