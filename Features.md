## Code generation

### Module generation
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Module`

![image](https://github.com/user-attachments/assets/687d504f-cb31-461e-aebc-969fd59f314c)

### Block generation
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Block`

![image](https://github.com/user-attachments/assets/1810f337-d864-4e74-a70d-361555278c0f)

### Plugin generation
At the moment, plugin generation is only available via the context menu. Right-click a method or anywhere in a PHP class

![image](https://github.com/user-attachments/assets/886443a6-c57c-43ea-81ba-c1b5ced9fea9)
![image](https://github.com/user-attachments/assets/2b5a78b7-3657-4030-b131-31ffb283ff82)

### Observer generation
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Observer`

![image](https://github.com/user-attachments/assets/e6c4f1f0-d230-48ee-a7da-f96ab8909ce2)

### Preference generation
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Preference`
This command is also available in the right-click context menu when you click anywhere in a PHP class or interface.

![image](https://github.com/user-attachments/assets/ba6f04cf-f23a-4ae9-87dd-1b68cbdc1491)
![image](https://github.com/user-attachments/assets/e3f1d720-41c2-4d0c-86e3-13f77cbec667)

### Sample XML file generation
Generate sample XML configuration files in the `etc` directory. All of these commands are also available in the File Explorer context menu

![image](https://github.com/user-attachments/assets/d951f5d9-c3cb-458f-8f7b-858b6853778b)

#### Generate `events.xml`:
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Events XML`

#### Generate `schema.graphqls`:
`Ctrl-Shift-P` -> `Magento Toolbox: Generate GraphQL Schema File`

#### Generate `routes.xml`:
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Routes XML`

#### Generate `acl.xml`:
`Ctrl-Shift-P` -> `Magento Toolbox: Generate ACL XML`

#### Generate `di.xml`:
`Ctrl-Shift-P` -> `Magento Toolbox: Generate DI XML`

#### Generate `webapi.xml`:
`Ctrl-Shift-P` -> `Magento Toolbox: Generate Webapi XML`

## Code definitions

### XML Class definitions
Magento Toolbox provides class and interface definitions and hover info inside XML files.

![image](https://github.com/user-attachments/assets/142f5bee-4f3c-4acf-af36-69e117b9832a)

You can jump to the target class or interface by `Ctrl` clicking or right-clicking -> `Go to Definition`

## Code decorations

### Plugin decorations

Magento Toolbox adds a gutter icon and class name decoration to classes that have interceptors/plugins.

![image](https://github.com/user-attachments/assets/c3ce3291-7d59-47f8-9e34-35e744005245)

Decorations are also added to the intercepted method

![image](https://github.com/user-attachments/assets/2d5d15f0-bfdb-4e89-b7b8-ad97e5e8d6c6)

### Observer decorations
Magento Toolbox adds a gutter icon and class name decoration to Observer classes.

![image](https://github.com/user-attachments/assets/59860b4c-d4b2-487d-b921-e84f7921989c)

Clicking event names will take you to the `di.xml` file where the observer is registered.

### Observer dispatch decorations
Hovering dispatched events will list all Observers that listen to this event

![image](https://github.com/user-attachments/assets/685dd196-62a7-4b31-86df-2c8cf564fc3c)

## Code lenses

### `Create an Observer` codelens
Automatically create observer classes by clicking the `Create an Observer` link.

![image](https://github.com/user-attachments/assets/bcef5185-9363-4220-8d3e-80db9e9e2f4e)


## Other features

### "Copy Magento Path" context menu
You can right-click any template or asset file to copy the Magento path in this format: `ModuleName::path/to/file.phtml`

### Generate and set up XML URN catalog
`Ctrl-Shift-P` -> `Magento Toolbox: Generate XML URN Catalog`    
Automatically generates and configures URN catalog for Magento.

## Extension configuration
Magento Toolbox configuration can be found `Settings` -> `Extensions` -> `Magento Toolbox`

### Configure a custom path to `bin/magento`

![image](https://github.com/user-attachments/assets/3bdce749-1867-46bc-977f-3ba5b58c0ee0)

Setting ID: `magento-toolbox.magentoCliPath`

### Add a file header comment to all generated PHP files
![image](https://github.com/user-attachments/assets/fc9ec610-4aff-44d5-ba4e-a16fa89f0a1f)

Setting ID: `magento-toolbox.phpFileHeaderComment`

### Add a file header comment to all generated XML files
![image](https://github.com/user-attachments/assets/f5f3c20c-27c6-470c-b261-2988c1ac5014)

Setting ID: `magento-toolbox.xmlFileHeaderComment`

