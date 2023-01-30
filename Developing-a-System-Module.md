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