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