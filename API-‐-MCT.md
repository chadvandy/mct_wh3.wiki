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

# Methods
| Method           | Description                      |
| ------------     | ---------------------------      |
| [`register_mod`](https://github.com/chadvandy/mct_wh3/wiki/API-%E2%80%90-MCT#mctregister_modname)   | Create a new MCT.Mod object. |



## mct:register_mod(name)

| Parameter | Type | Description |
|---------- |------|-------------|
| name | string | The "key" for the newly created MCT.Mod. Should be globally unique. |

| Return    | Type | Description |
|---------- |------|-------------|
| 1 | MCT.Mod | The newly created MCT.Mod object. |

Primary way of creating a new MCT.Mod object. Should be used in a `.pack/script/mct/settings/?.lua` file.