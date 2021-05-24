## Download
| Name  | Link |
| ------------- | ------------- |
| bStats  | https://www.dropbox.com/s/5lc2wwetoncutm1/bStats-Extension.jar?dl=0 |
| PlaceholderAPI  | https://www.dropbox.com/s/bhf1lb8tqrf9kxi/PlaceholderAPI-Extension.jar?dl=0 |
| Vault | https://www.dropbox.com/s/vtabxbxo05v3uni/Vault-Extension.jar?dl=0 |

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

    public ExampleExtension() {
        // register blocks
        // do anything else that needs to be done when the extension is first loaded
    }

    @Override
    public void activate() {
        // this runs when a project that has this extension enabled loads
        // you probably do not need to use this
    }

    @Override
    public void deactivate() {
        // this runs when a project that does not have this extension enabled loads (if this extension is activated)
        // you probably do not need to use this
    }

    @Override
    public String getName() {
        return "Example";
    }

    @Override
    public String getVersion() {
        return "1.0";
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
* The methods `getName()`, `getVersion()`, `getAuthor()`, and `getDescription()` must be implemented in this class (the information provided by them is displayed in the extension viewer).
* You may optionally override the methods `activate()`, `deactivate()`, and `setupInfoPane(GridPane gridPane)` if needed.
* In the constructor of this class you should call BlockRegistry method(s) to register blocks for your extension.

### Manually Define Blocks
There are several block classes that you can extend:
* Expression
* Statement
  * PluginComponent
  * Container

[Examples of blocks manually defined in Visual Bukkit.](https://github.com/OfficialDonut/VisualBukkit/tree/master/VB-Application/src/main/java/com/gmail/visualbukkit/blocks/definitions)

Call `BlockRegistry#register(VisualBukkitExtension extension, String packageName, ResourceBundle resourceBundle)` to register all block classes within the specified package.

### Generate Blocks
[Download the block generator jar](https://www.dropbox.com/s/f0c04j4oov3fg4d/BlockGenerator.jar?dl=0).

The generator is a doclet so to use it, you need to run the Javadoc Tool.

Example Invocation:

`javadoc @options.txt`
<details>
  <summary>Options.txt</summary>

```
-docletpath BlockGenerator.jar
-doclet com.gmail.visualbukkit.generator.GeneratorDoclet
-sourcepath ../src/main/java
-d GeneratorOutput
-deprecated
--ignore-source-errors

org.bukkit
org.bukkit.advancement
org.bukkit.attribute
org.bukkit.block
org.bukkit.block.banner
org.bukkit.block.data
org.bukkit.block.data.type
org.bukkit.block.structure
org.bukkit.boss
org.bukkit.enchantments
org.bukkit.entity
org.bukkit.entity.memory
org.bukkit.entity.minecart
org.bukkit.event.block
org.bukkit.event.enchantment
org.bukkit.event.entity
org.bukkit.event.hanging
org.bukkit.event.inventory
org.bukkit.event.player
org.bukkit.event.raid
org.bukkit.event.server
org.bukkit.event.vehicle
org.bukkit.event.weather
org.bukkit.event.world
org.bukkit.inventory
org.bukkit.inventory.meta
org.bukkit.loot
org.bukkit.map
org.bukkit.potion
org.bukkit.projectiles
org.bukkit.scoreboard

../src/main/java/org/bukkit/command/CommandSender.java
../src/main/java/org/bukkit/command/BlockCommandSender.java
../src/main/java/org/bukkit/command/ConsoleCommandSender.java
../src/main/java/org/bukkit/permissions/Permissible.java
../src/main/java/org/bukkit/permissions/ServerOperator.java
../src/main/java/org/bukkit/util/BoundingBox.java
../src/main/java/org/bukkit/util/EulerAngle.java
../src/main/java/org/bukkit/util/RayTraceResult.java
../src/main/java/org/bukkit/util/Vector.java
```
</details>

The generator will output `Blocks.json` which contains the JSON representation of the blocks along with a language file `Blocks.properties' which contains the properties of the blocks.

In your extension class call `BlockRegistry#register(VisualBukkitExtension extension, JSONArray blockArray, ResourceBundle resourceBundle)` to register the generated blocks where the JSONArray is created from the contents of the output file from the block generator.

### Block Resource Bundles
For both manually defined and generated blocks you must specify the resource bundle that contains the properties of the blocks.
```properties
blockID.descr=A description of the block
blockID.param=Param1 Name,Param2 Name,Param3 Name
blockID.title=The Block Title
```
The description property is optional, but the title property is required and the number of parameter names must match the number of parameters the block has.

### Deploy the extension
The last step is to compile the extension into a jar. The jar must have a manifest file with the `main-class` attribute set to the class extending `VisualBukkitExtension`. Remember to shade any external dependencies that are required by the extension but do not shade Visual Bukkit.