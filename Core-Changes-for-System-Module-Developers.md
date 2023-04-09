# Token Action HUD Core 1.3.2
## Update Existing Subcategories using `addSubcategoryToActionList`
The `addSubcategoryToActionList` method can now be used to update existing subcategories by passing `true` as the third parameter, e.g., `addSubcategoryToActionList(parentSubcategoryData, subcategoryData, true)`.

# Token Action HUD Core 1.3.0
## Actor and Token Variables
`actor` and `token` variables are now available in the core ActionHandler and RollHandler classes. `actorId` and `tokenId` no longer need to be included in the action's encodedValue, instead the system module's RollHandler can use `this.actor` and `this.token`, e.g., `CoreUtils.getItem(this.actor, actionId)`.

## ActionHandler#buildSystemActions
The `buildSystemActions` method called by Token Action HUD Core no longer passes the `character` parameter. `subcategoryIds` is still passed. Instead, the `character` data can now be accessed from the core ActionHandler itself: `this.actor`, `this.token`, `this.characterName`.

## listName Property
Action objects can include a `listName` property to display a different name in the dialog lists, e.g., `{ id: 'gO2Dz4cALMnDMHQi', name: 'Hempen Rope (50 ft.)', listName: 'Item: Hempen Rope (50 ft.)' }`

## RollHandler#doRenderItem
The `doRenderItem` function now only requires the actor object and item id, e.g., `this.doRenderItem(actor, itemId)`.

## Utils#getImage
The `getImage` function now accepts an image URL in place of an entity object, e.g., `getImage('icons/sundries/survival/rope-wrapped-brown.webp')`

## tokenActionHudCoreApiReady
Token Action HUD Core now calls the `tokenActionHudCoreApiReady` hook, which passes the core module object. TAH Core classes can be extended by wrapping the extending classes with this hook and referencing the TAH Core class within the passed core module object, like so:

```js
export let ActionHandler = null

Hooks.once('tokenActionHudCoreApiReady', async (coreModule) => {
    ActionHandler = class ActionHandler extends coreModule.api.ActionHandler {
        // TAH SYSTEM MODULE CLASS CODE HERE
    }
})
```

# Token Action HUD Core 1.2.0
## SystemManager#doRegisterDefaultFlags
The `SystemManager#doRegisterDefaultFlags` method now requires the object for default categories and subcategories to be returned. The `setFlag` is now handled by the core `registerDefaultFlags` method, which calls `doRegisterDefaultFlags`. Here's an example where `DEFAULTS` is the object of default categories and subcategories:
```js
async doRegisterDefaultFlags () {
    const defaults = {
        categories: [
            {
                nestId: 'inventory',
                id: 'inventory',
                name: game.i18n.localize('DND5E.Inventory'),
                subcategories: [
                    {
                        nestId: 'inventory_weapons',
                        id: 'weapons',
                        name: game.i18n.localize('ITEM.TypeWeaponPl'),
                        type: 'system',
                        hasDerivedSubcategories: false
                    }
                    // FURTHER SUBCATEGORIES HERE
                ]
            }
            // FURTHER CATEGORIES HERE

        ],
        subcategories: [
            { id: 'weapons', name: game.i18n.localize('ITEM.TypeWeaponPl'), type: 'system', hasDerivedSubcategories: false }
            // FURTHER  SUBCATEGORIES HERE
        ]
    }

    return defaults
}
```