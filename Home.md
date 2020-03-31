# Introduction
MockBukkit is a framework that allows you to unit test a Bukkit plugin easily.
In order to start using it you will need to add it to your build.gradle and
an extra constructor

## Gradle integration
The following snippet has to be added to your `build.gradle` file.
It will add MockBukkit as a test dependency.
(for more information about this, see the `README.md` which is updated more frequently)
```gradle
repositories {
	mavenCentral()
	maven { url 'https://hub.spigotmc.org/nexus/content/repositories/public/' }
}

dependencies {
	testImplementation 'com.github.seeseemelk:MockBukkit-v1.14:0.2.1'
}
```

Then make sure your plugin's main class has the following two constructors
```java
public class MyPlugin extends JavaPlugin
{
    public MyPlugin()
    {
        super();
    }

    protected MyPlugin(JavaPluginLoader loader, PluginDescriptionFile description, File dataFolder, File file)
    {
        super(loader, desecription, dataFolder, file);
    }
}
```

You can now start using MockBukkit.
In your unit test class make sure you have got a ```@Before``` and ```@After``` methods like this
```java
private ServerMock server;
private MyPlugin plugin;

@Before
public void setUp()
{
    server = MockBukkit.mock();
    plugin = (MyPlugin) MockBukkit.load(MyPlugin.class);
}

@After
public void tearDown()
{
    MockBukkit.unload();
}
```

Now you can start using MockBukkit.

## My tests are being skipped!? (UnimplementedOperationException)
Sometimes your code may use a method that is not yet implemented in MockBukkit.
When this happens MockBukkit will, instead of returning placeholder values, throw
an `UnimplementedOperationException`.
These exception extends `AssumationException` and will cause the test to be skipped.

These exceptions should just be ignored, though pull requests that add functionality
to MockBukkit are always welcome!

## Articles
These links will help you get started with different components of MockBukkit:
- [Adding players and using PlayerMock](PlayerMock)
- [Using the EntityMock](EntityMock)
- [Using the MessageTarget interface](MessageTarget)
- [Using the WorldMock to easily created worlds on-the-fly](WorldMock)
- [Testing delays and timers using the BukkitSchedulerMock](BukkitSchedulerMock)