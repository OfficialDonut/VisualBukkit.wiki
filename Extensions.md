## Download
| Name  | Link |
| ------------- | ------------- |
| bStats  | https://www.dropbox.com/s/3g0xrkw1ojkgjhv/bStats-extension-1.0.0.jar?dl=0  |
| PlaceholderAPI  | https://www.dropbox.com/s/n76o5mavx8clmz3/PlaceholderAPI-extension-1.0.0.jar?dl=0  |
| Vault | https://www.dropbox.com/s/k5e4chcdh45d65a/Vault-extension-1.0.0.jar?dl=0 |

## Install
1. Launch Visual Bukkit
2. Navigate to `Extensions > Install`
3. Select the extension jar
4. Restart Visual Bukkit

## Developing Extensions
[Extensions you might find useful to reference.](https://github.com/OfficialDonut/VisualBukkit/tree/master/VB-Extensions)

### Add Visual Bukkit as a dependency
<details>
  <summary>Maven</summary>

  ```xml
  <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
  </repository>
  ```
  ```xml
  <dependency>
      <groupId>com.github.OfficialDonut</groupId>
      <artifactId>VisualBukkit</artifactId>
      <version>[version]</version>
  </dependency>
  ```
</details>
<details>
  <summary>Gradle</summary>

  ```gradle
  repositories {
      maven { url 'https://jitpack.io' }
  }
  ```
  ```gradle
  dependencies {
      implementation 'com.github.OfficialDonut:VisualBukkit:[version]'
  }
  ```
</details>

### Create a class extending VisualBukkitExtension
```java
import com.gmail.visualbukkit.extensions.VisualBukkitExtension;

public class ExampleExtension extends VisualBukkitExtension {

    @Override
    public String getName() {
        return "Example";
    }

    @Override
    public String getVersion() {
        return "1.0.0";
    }

    @Override
    public String getAuthor() {
        return "Donut";
    }

    @Override
    public String getDescription() {
        return "This is an example";
    }
}
```
* The methods `getName()`, `getVersion()`, `getAuthor()`, and `getDescription()` must be implemented in this class, and the information provided by them is displayed in the extension viewer.
* You may optionally override the `setupInfoPane(GridPane gridPane)` method if you wish to add more information in the extension viewer.
* In the constructor of this class you should call BlockRegistry method(s) to register blocks for your extension.

### Manually Define Blocks
There are several block classes that you can extend:
* PluginComponent
* Expression
* Statement
  * Container

[Examples of blocks manually defined in Visual Bukkit.](https://github.com/OfficialDonut/VisualBukkit/tree/master/VB-Application/src/main/java/com/gmail/visualbukkit/blocks/definitions)

Call `BlockRegistry#register(String packageName, ClassLoader classLoader, ResourceBundle resourceBundle)` to register all block classes within the specified package.

### Generate Blocks
* [Download the block generator jar](https://www.dropbox.com/s/vxs7kb0qa64rgk3/BlockGenerator-3.0.0.jar?dl=0)
* The generator must be run with Java 8
* A Spigot jar and any jars containing classes for which you want to generate blocks must be on the classpath
* The generator reads from a script file which tells the generator for which classes to generate blocks
* The generator outputs a file containing the blocks formatted in a JSON array and a lang file containing the block properties

Invocation arguments:  
`<script file> <block output file> <lang output file>`

Example invocation:  
`java -cp ./* com.gmail.visualbukkit.generator.Driver script.txt Blocks.json Blocks.properties`

<details>
<summary>Script Options</summary>

```
#category <category>
        The category of the blocks

#plugin-module <module name>
        The plugin module required for the blocks

#include-deprecated
        Generate blocks for deprecated classes/methods

#reset
        Reset the values of #category, #plugin-module, #include-deprecated

#alias
<name.of.Class1=Class1 Alias>
<name.of.Class2=Class2 Alias>
<...>
        Defines class aliases

#blacklist
<blacklisted item 1>
<blacklisted item 2>
<...>
        Blocks will not be generated for items in the blacklist

#class
<name.of.Class1>
<name.of.Class2>
<...>
        Generate blocks for the specified classes

#package
<name.of.package1>
<name.of.package2>
<...>
        Generate blocks for all classes in the specified packages
```

</details>

Call `BlockRegistry#register(JSONArray array, ResourceBundle resourceBundle)` to register generated blocks where the JSONArray is created from the contents of the output file from the block generator.

### Block Resource Bundles
For both manually defined and generated blocks you must specify the resource bundle that contains the properties of the blocks.
```properties
blockID.category=The Block Category
blockID.parameters=Param1 Name,Param2 Name,Param3 Name
blockID.title=The Block Title
```
The category property is optional, but the title property is required and the number of parameter names must match the number of parameters the block has.

### Deploy the extension
The last step is to compile the extension into a jar. The jar must have a manifest file with the `main-class` attribute set to the class extending `VisualBukkitExtension`. Remember to shade any external dependencies that are required by the extension but do not shade Visual Bukkit.