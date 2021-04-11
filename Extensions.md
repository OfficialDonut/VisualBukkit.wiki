## Download
| Name  | Link |
| ------------- | ------------- |
| bStats  | https://www.dropbox.com/s/3g0xrkw1ojkgjhv/bStats-extension-1.0.0.jar?dl=0  |
| PlaceholderAPI  | https://www.dropbox.com/s/n76o5mavx8clmz3/PlaceholderAPI-extension-1.0.0.jar?dl=0  |
| Vault | https://www.dropbox.com/s/k5e4chcdh45d65a/Vault-extension-1.0.0.jar?dl=0 |

## Installing Extensions
1. Launch Visual Bukkit
2. Navigate to `Extensions > Manage`
3. Click the `Install` button
4. Select the extension jar
5. Restart Visual Bukkit

## Developing Extensions
#### Add Visual Bukkit as a dependency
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

#### Create a class extending VisualBukkitExtension
```java
import com.gmail.visualbukkit.blocks.BlockRegistry;
import com.gmail.visualbukkit.extensions.VisualBukkitExtension;

public class ExampleExtension extends VisualBukkitExtension {

    public ExampleExtension() {
        BlockRegistry.registerBlocks("example.extension.blocks");
    }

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
* The methods `getName()`, `getVersion()`, `getAuthor()`, and `getDescription()` must be implemented in this class and the information provided by them is displayed in the extension manager.
* You may optionally override the `setupManager(GridPane gridPane)` method if you wish to add more information in the extension manager.
* In the constructor of this class, you should call `BlockRegistry#registerBlocks` and pass the package name in which you define blocks so that they are registered with Visual Bukkit.

#### Define blocks
There are several block classes that you can extend:
* StatementBlock
  * ParentBlock
  * StructureBlock
    * EventBlock
* ExpressionBlock
  * EnumBlock

#### Deploy the extension
The last step is to compile the extension into a jar. The jar must have a manifest file with the `main-class` attribute set to the class extending `VisualBukkitExtension`. Remember to shade any external dependencies that are required by the extension but do not shade Visual Bukkit.