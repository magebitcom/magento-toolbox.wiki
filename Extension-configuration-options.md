Magento Toolbox configuration can be found `Settings` -> `Extensions` -> `Magento Toolbox`

## Configure a custom path to `bin/magento`

![image](https://github.com/user-attachments/assets/3bdce749-1867-46bc-977f-3ba5b58c0ee0)

Setting ID: `magento-toolbox.magentoCliPath`

## Add a file header comment to all generated PHP files
![image](https://github.com/user-attachments/assets/fc9ec610-4aff-44d5-ba4e-a16fa89f0a1f)

Setting ID: `magento-toolbox.phpFileHeaderComment`

## Add a file header comment to all generated XML files
![image](https://github.com/user-attachments/assets/f5f3c20c-27c6-470c-b261-2988c1ac5014)

Setting ID: `magento-toolbox.xmlFileHeaderComment`

## Theme & layout navigation toggles

| Setting | Default | Description |
|---|---|---|
| `magento-toolbox.provideThemeDefinitions` | `true` | Jump-to-definition and hover for theme parents in `theme.xml`. |
| `magento-toolbox.provideLayoutDefinitions` | `true` | Jump-to-definition, hover, completion, and diagnostics for `layout/*.xml` and `page_layout/*.xml`. |

## Diagnostic toggles

Every diagnostic rule has its own boolean setting under `Settings` -> `Extensions` -> `Magento Toolbox` -> `Diagnostics`. All default to `true`.

| Setting ID | Rule |
|---|---|
| `magento-toolbox.diagnostics.observerDeclaration` | Duplicate / disabled observers in `events.xml` |
| `magento-toolbox.diagnostics.pluginDeclaration` | Duplicate / disabled plugins in `di.xml` |
| `magento-toolbox.diagnostics.pluginAttrType` | Wrong types on `<plugin>` attributes |
| `magento-toolbox.diagnostics.preferenceDeclaration` | Malformed `<preference>` entries |
| `magento-toolbox.diagnostics.invalidDiType` | Unknown classes referenced from `di.xml` |
| `magento-toolbox.diagnostics.invalidVirtualTypeSource` | Virtual types pointing at unknown classes |
| `magento-toolbox.diagnostics.aclResource` | Missing `id`/`title` on `<resource>` in `acl.xml` |
| `magento-toolbox.diagnostics.moduleDeclaration` | `module.xml` name mismatches folder structure |
| `magento-toolbox.diagnostics.moduleScope` | Config file in an unknown `etc/<area>/` folder |
| `magento-toolbox.diagnostics.webApiService` | Broken service class/method refs in `webapi.xml` |
| `magento-toolbox.diagnostics.cacheableFalseInDefaultLayout` | `cacheable="false"` in a `default.xml` layout |
