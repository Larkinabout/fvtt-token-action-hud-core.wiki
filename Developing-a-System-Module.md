# System Module Classes

## ActionHandler

## RollHandler

Handles action events triggered when an action is clicked.

When an action is clicked, Token Action HUD Core does some prehandling, then calls the system module's `doHandleActionEvent`. From there, all handling is done by the system module.

### Methods
* `doHandleActionEvent(event, encodedValue)`: Handles action events by decoding the `encodedValue`, resolving how to handle the action based on the decoded values and calling an applicable method.
  * **event:** The event
  * **encodedValue:** The encoded value

Example: The 'Club' action is clicked, Token Action HUD Core calls the `doHandleActionEvent` method and passes the `event` and an `encodedValue` of `'item|JwV1vpBEqkarOZ8t|OdKi3mjCwQM7N8Iw|lbeVmFOH3ZzSRn7V'`. In this case, the encodedValue value includes the action type (item), the actor id (JwV1vpBEqkarOZ8t), the token id (OdKi3mjCwQM7N8Iw) and the item id (lbeVmFOH3ZzSRn7V). `doHandleActionEvent` decodes the encodedValue using `encodedValue.split('|')` and, using the action type, resolves to call another method called `_useItem`. It uses the actor id to get the actor object, uses the item id to get the item object from the actor object and calls the `use()` on the item.

## SystemManager

Used by Token Action HUD Core to register the system module's extended classes. This class must be passed from the Token Action HUD system module to Token Action HUD Core via the 'tokenActionHudSystemReady' hook. Token Action HUD Core will then call the following methods:

### Methods
* `doGetActionHandler`: Initialise and return the system module's ActionHandler.
* `doGetCategoryManager`: Intialise and return the system module's CategoryManager, or the CoreCategoryManager.
* `doGetRollHandler`: Initialise and return the system module's RollHandler.
* `doRegisterDefaultFlags`: Register the system module's default HUD layout and available subcategories.
* `doRegisterSettings`: Register the system module's settings.
* `getAvailableRollHandlers`: Return a list of available roll handlers.

# Token Action HUD Core Methods
## `ActionHandler#addSubcategoryToActionList(parentSubcategoryData, subcategoryData)`

Add a subcategory to the action list under the given parent subcategory.

### Parameters
* parentSubcategoryData: `{ id, type }`
  * **id:** The parent subcategory id, e.g., 'inventory'.
  * **type:** The parent subcategory type: 'system' or 'system-derived'.
* subcategoryData: `{ id, type, advancedCategoryOptions, hasDerivedSubcategories, isSelected, info1, info2, info3, subtitleClass }`
  * **id:** The subcategory id, e.g., 'weapons'.
  * **type:** The subcategory type: 'system' or 'system-derived'.
  * **advancedCategoryOptions:** Optional. `{ characterCount, showTitle }`
    * **characterCount:** Optional. The number of characters to show for each action's name within the subcategory.
    * **showTitle:** Optional. Whether to show the subcategory title on the HUD: true or false.
  * **hasDerivedSubcategories:** Optional. Whether the subcategory has derived subcategories of its own: true or false.
  * **isSelected:** Optional. Whether the subcategory is selected on the HUD: true or false.
  * **info1, info2, info3:** Optional. `{ class, text, title }`
    * **class:** Optional. The CSS class applied to the DIV.
    * **text:** The text.
    * **title:** Optional. The title applied to the DIV.
  * **subtitleClass:** The CSS class applied to the DIV. 

## `ActionHandler#addActionsToActionList(actions, subcategoryData)`

Add a list of actions to the action list under the given subcategory.

### Parameters
* actions: `{ id, name, encodedValue, cssClass, info1, info2, info3, selected }`
  * **id:** The action id. Most commonly the item id.
  * **name:** The action name displayed on the button.
  * **encodedValue:** The value passed to the `RollHandler` when an action is clicked.
  * **cssClass:** Optional. The CSS class applied to the button.
  * **info1, info2, info3:** `{ class, text, title }`
    * **class:** Optional. The CSS class applied to the DIV.
    * **text:** The text.
    * **title:** Optional. The title applied to the DIV.
  * **selected:** Optional. Whether the action is selected in the HUD: true or false.

# Variables

## encodedValue
A pipe-separated list of identifiers built by the `ActionHandler` and resolved by the `RollHandler`. Most commonly, encodedValue will include the action type, the action id, the actor id and the token id. All handling of the encodedValue is done on the system module side.