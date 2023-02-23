# Token Action HUD Core 1.3.0
## Actor and Token Variables
`actor` and `token` variables are now available in the core ActionHandler and RollHandler classes. `actorId` and `tokenId` no longer need to be included in the action's encodedValue, instead the system module's RollHandler can use `this.actor` and `this.token`, e.g., `CoreUtils.getItem(this.actor, actionId)`.

## ActionHandler#buildSystemActions
The `buildSystemActions` method called by Token Action HUD Core no longer passes the `character` parameter. `subcategoryIds` is still passed. Instead, the `character` data can now be accessed from the core ActionHandler itself: `this.actor`, `this.token`, `this.characterName`.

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