## Major Features

- Initial multiplayer support. Uses the system from WH2, where the "host" of the campaign that starts it gets to determine settings and, later in campaign, edit them. Clients have read-only access to those settings. Future update may see an enhancement here to allow anyone to edit.
- Rework of the backend for saving settings. Now, every option is either "global" or "campaign-specific". 
-- Campaign-specific settings are linked to an individual save game; editing them outside of a campaign will simply apply that setting to the next campaign created. When you load into an existing campaign, it will use the settings saved in that campaign. This is analogous to "difficulty" options.
-- Global settings are shared across the entire game, and editing them anywhere will change them everywhere. This is analogous to "hotkey" options.
- Rework of how the entire UI system works, allowing for some tremendous flexibility in the future. Every mod can have multiple "pages", to allow modders to split up their settings into multiple pages of similar type.
-- This also includes the first non-settings page, the "Infobox", which is a page with modder-defined text, and optionally an image and a link to the Steam Workshop page for this mod. Best used for a description and perhaps changelogs with a creative enough modder.

## Removals / In Progress / Known Issues

- Profiles have been temporarily disabled. You may notice a couple issues with ongoing campaigns losing their old settings. I have tried to apply forward compatibility as much as possible, but it's possible some stuff has been missed. You should be able to edit your settings in the campaign to fix any quirks.


***

## Modder Changes
- mct_mod:set_section_sort_function() was moved to mct_page:set_section_sort_function(). The former now applies the sort function to every settings page.
- option:get_uic_locked / option:set_uic_locked are removed - use option:is_locked / option:set_locked instead
- option:set_read_only / option:get_read_only will soon be removed - use option:is_locked / option:set_locked instead