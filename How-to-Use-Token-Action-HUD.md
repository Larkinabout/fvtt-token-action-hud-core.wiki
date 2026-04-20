> [!IMPORTANT]
> This guide is for version 2.1.0+ of the module.

# HUD

## Unlock/Lock the HUD
<img width="1400" height="850" alt="token-action-hud-lock-unlock-hud" src="https://github.com/user-attachments/assets/8e9f2f7b-deee-4827-be45-5953ab3d6243" />

## Collapse/Expand the HUD
<img width="1400" height="850" alt="token-action-hud-collapse-expand-huf" src="https://github.com/user-attachments/assets/10f580bc-26b9-4841-9b7d-7d5843694600" />

## Reset Layout
<img width="1400" height="850" alt="token-action-hud-reset-layout" src="https://github.com/user-attachments/assets/5dcb67d4-b5e8-4aa9-a225-9c706dc9469f" />

# Groups

## Add a Group
<img width="1400" height="850" alt="token-action-hud-add-group" src="https://github.com/user-attachments/assets/9e341c1a-962a-48de-a419-cfc2cc3725ee" />

## Remove a Group
<img width="1400" height="850" alt="token-action-hud-delete-group" src="https://github.com/user-attachments/assets/7b85b5ce-bd11-4609-8a44-d3dd430d6dc3" />

## Move a Group
<img width="1400" height="850" alt="token-action-hud-move-group" src="https://github.com/user-attachments/assets/69793d7b-0b7c-48b5-ab9c-72a8809f9de3" />

## Add a Subgroup
<img width="1400" height="850" alt="token-action-hud-add-subgroup" src="https://github.com/user-attachments/assets/146c04cc-e4e8-4109-a8d1-1cba4e48d375" />

## Add Image to Group
<img width="1400" height="850" alt="token-action-hud-add-image-to-group" src="https://github.com/user-attachments/assets/ed2ea49c-95b3-413e-b5f5-1da3408b1a0a" />

# Hide Group Name
<img width="1400" height="850" alt="token-action-hud-hide-group-name" src="https://github.com/user-attachments/assets/8b20cfe7-d0c7-4633-8994-45f30a91c119" />

# Actions

## Add an Action
<img width="1400" height="850" alt="token-action-hud-add-action" src="https://github.com/user-attachments/assets/4b44d61e-22b1-424f-96ad-585a7627b3fb" />

## Delete an Action
<img width="1400" height="850" alt="token-action-hud-delete-action" src="https://github.com/user-attachments/assets/41ef91a4-ee61-41a2-a9eb-32410e8d9960" />

## Sort Actions Alphabetically
<img width="1400" height="850" alt="token-action-hud-sort-actions" src="https://github.com/user-attachments/assets/7797ff84-1475-484f-bdfa-f4cea6bf126f" />

## Reset Actions in All Groups
<img width="1400" height="850" alt="token-action-hud-reset-actions" src="https://github.com/user-attachments/assets/269c5ba8-a4c8-46de-b690-ee602586c4a6" />

# Module Settings

## Customize Style
A dialog of options to customize the style of the HUD. The custom style is only applied when the 'Style' module setting is set to 'Custom'.

## Style
The style or theme of the HUD. When 'Custom' is selected, the options from the 'Customize Style' dialog are applied.

## Direction
The direction the HUD will expand. 'Auto' will automatically switch the direction based on whether the HUD is located near to the top or bottom of the window.

## Grid Layout
When ticked, the grid layout is applied to all actions in the HUD. This setting overrides any other grid setting. The grid layout calculates the median width and sets all actions to the same width. Truncation of the action name may occur.

## HUD Scale
The scale of the HUD. Lower the number to decrease the scale of the HUD and raise the number to increase the scale of the HUD.

## Dragging
Choose when the HUD can be moved by clicking and dragging on the four-direction arrow icon. Choices are:
- **Always**: Always allow the HUD to be moved.
- **When Unlocked**: Only allow the HUD to be moved when the HUD is unlocked.
- **Never**: Never allow the HUD to be moved.

## Enable HUD
When ticked, the HUD is enabled. This setting can be toggled by pressing the 'Toggle HUD' hotkey (default is H).

## Roll Handler
Only available to the GM. The roll handler to use. If the Token Action HUD system module supports multiple roll handlers, the roll handler can be selected here.

## Allow HUD
Only available to the GM. Allow the HUD to be used by users with the selected role and above. 'Players' is the lowest role permission and would allow all users to use the HUD.

## Enable Customization
Only available to the GM. When unticked, only the default HUD layout will be used and all customization options (aside from module settings) will be disabled.

## Always Show HUD
When ticked, the HUD will show the user's assigned character. This is often used by players to show their character's HUD without needing to select their token first. The user must be assigned a character for this setting to work.

## Display Character Name
When ticked, the character's name will be displayed above the HUD. This setting is disabled when the HUD expands upwards.

## Icon Display
Where available, choose whether to display icons on the actions.

## Tooltip Display
Where available, choose how tooltips are displayed when actions are hovered. Choices are:
- **Full Tooltip**: Display the full tooltip.
- **Name Only**: Display the name only.
- **No Tooltips**: Do not display tooltips.

## Click to Open
When ticked, the HUD groups open and close when clicked rather than hovered.

## Open Item Sheet on Right-Click
When ticked, an item's sheet is opened when the action is right-clicked.

## Show Item Macros
Only applicable when the 'Item Macro' is installed. The options determine whether item macros are added to the HUD or replace the original action. The options are:
- **Show original item and item macro**: When selected, the item's original action and the item's macro are added as separate actions. Item macro actions are denoted by an 'M'.
- **Show item macro only**: The item's original action is replaced by the item macro.
- **Show original item only**: Item macros are not added to the HUD.

## Mark Active Actions with Asterisk
When ticked, toggleable actions will be marked with an asterisk (*) when they are active.

## Debug
When ticked, debug messages will be logged in the browser console. This setting should be switched off during normal play.

## Reset HUD
When ticked and 'Save Changes' is clicked, the HUD will reset to the default layout. This setting will untick itself once the HUD is reset.
