## Major Features

- Initial multiplayer support. Uses the system from WH2, where the "host" of the campaign that starts it gets to determine settings and, later in campaign, edit them. Clients have read-only access to those settings. Future update may see an enhancement here to allow anyone to edit.
- Rework of the backend for saving settings. Now, every option is either "global" or "campaign-specific". 
-- Campaign-specific settings are linked to an individual save game; editing them outside of a campaign will simply apply that setting to the next campaign created. When you load into an existing campaign, it will use the settings saved in that campaign. This is analogous to "difficulty" options.
-- Global settings are shared across the entire game, and editing them anywhere will change them everywhere. This is analogous to "hotkey" options.
- Rework of how the entire UI system works, allowing for some tremendous flexibility in the future. Every mod can have multiple "pages", to allow modders to split up their settings into multiple pages of similar type.
-- This also includes the first non-settings page, the "Infobox", which is a page with modder-defined text, and optionally an image and a link to the Steam Workshop page for this mod. Best used for a description and perhaps changelogs with a creative enough modder.
- MCT settings are now saved in AppData/Roaming/The Creative Assembly/Warhammer III/scripts/mct_registry.lua. I wanted to make my own folder but I couldn't without a bit of pain.

## Removals / In Progress / Known Issues

- Profiles have been temporarily disabled. You may notice a couple issues with ongoing campaigns losing their old settings. I have tried to apply forward compatibility as much as possible, but it's possible some stuff has been missed. You should be able to edit your settings in the campaign to fix any quirks.


***

## Modder Changes
- mct_mod:set_section_sort_function() was moved to mct_page:set_section_sort_function(). The former now applies the sort function to every settings page.
- option:get_uic_locked / option:set_uic_locked are removed - use option:is_locked / option:set_locked instead
- option:set_read_only / option:get_read_only will soon be removed - use option:is_locked / option:set_locked instead
- New method: `mct_mod:set_workshop_link(url)` / `mct_mod:get_workshop_link()` - used for displaying a button to open the Workshop page in-game in an Infobox page.
- New method: `mct_mod:create_settings_page(title, num_columns)` and `mct_mod:create_infobox_page(title, description, image_path)`. Will create a new Page in the left panel list of mods, underneath the main page.
- New method: `mct_mod:set_main_page(page)`. Will set the specified page as the one that will show up when you click the "main" row in the left panel list of mods. Defaults to a 2-column settings page.
- New method: `mct_mod:set_userdata(t)`, `mct_mod:set_userdata_kv(k, v)`, `mct_mod:get_userdata(as_table)`. Userdata is information about your mod that is saved alongside the saved settings in MCT, for ease of modder use. This can be used for things like forcing notifications when the user hasn't yet checked for new settings, or saving which lords they've played as, etc., for ease of use. Obviously use with care if you're not setting MCT as absolutely required.
- Reinstated: `mct_mod:get_settings()`.
- New method: `mct_mod:get_settings_by_section(section_key)`. Same as above, but for only a specified section.
- `mct_option:get_default_value(only_set)` - get the default setting for this option. If `true` is passed, it will only return a value if one was set using `mct_option:set_default_value(val)` - this is for the new "Revert to Defaults" buttons.
- `mct_section:set_is_collapsible(true|false)` - collapsible sections have a header that can be pressed to show/hide the contents of that section. Non-collapsible sections will always be fully opened and their header is normal text.
- `mct_section:set_description(text)` - assign text that will show up directly under the section header.

- I am starting to remove the "is_localised" boolean from almost all text functions in the game, and will instead just handle those automatically by testing if text is localised or not on the fly.