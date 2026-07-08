# Setup

TangledMaze doesn't have a dedicated API for developers, but it's just as well possible to generate mazes with it.

Using Maven install the jar to your maven repository:  
```console
mvn install:install-file \
  -Dfile=path/to/TangledMaze-vX.X.X.jar \
  -DgroupId=me.gorgeousone \
  -DartifactId=tangledmaze \
  -Dversion=X.X.X \
  -Dpackaging=jar
```

And add it as dependency to your pom.xml:
```xml
<dependencies>
    ...
    <dependency>
        <groupId>me.gorgeousone</groupId>
        <artifactId>tangledmaze</artifactId>
        <version>X.X.X</version>
	<!-- aka running on the server, not compiled into this jar -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```

# Examples

## Creating a Maze
Creating a maze combining a rectangle and a circle
```java
import me.gorgeousone.tangledmaze.SessionHandler;
import me.gorgeousone.tangledmaze.clip.Clip;
import me.gorgeousone.tangledmaze.clip.ClipAction;
import me.gorgeousone.tangledmaze.clip.ClipActionFactory;
import me.gorgeousone.tangledmaze.clip.ClipFactory;
import me.gorgeousone.tangledmaze.clip.ClipType;
import me.gorgeousone.tangledmaze.generation.building.BlockPalette;
import me.gorgeousone.tangledmaze.generation.building.BuildHandler;
import me.gorgeousone.tangledmaze.maze.MazePart;
import me.gorgeousone.tangledmaze.maze.MazeProperty;
import me.gorgeousone.tangledmaze.maze.MazeSettings;
import me.gorgeousone.tangledmaze.util.blocktype.BlockType;
import me.gorgeousone.tangledmaze.util.text.TextException;

World world = Bukkit.getWorld("world");
UUID rndID = UUID.randomUUID();

Block exit = world.getBlockAt(10, 64, 0);
Block rectMin = world.getBlockAt(0, 64, 0);
Block rectMax = world.getBlockAt(20, 64, 20);
Block circleMin = world.getBlockAt(10, 64, 10);
Block circleMax = world.getBlockAt(30, 64, 30);

//create a build handler (that I forgot to expose)
SessionHandler sessionHandler = new SessionHandler();
BuildHandler buildHandler = new BuildHandler(this, sessionHandler);

//create rectangle maze clip
Clip maze = ClipFactory.createClip(rndID, Arrays.asList(rectMin, null, rectMax), ClipType.RECTANGLE);
maze.toggleExit(exit);

//add a circle to the maze shape
Clip circleClip = ClipFactory.createClip(rndID, Arrays.asList(circleMin, null, circleMax), ClipType.ELLIPSE);
ClipAction addition = ClipActionFactory.addClip(maze, circleClip);
maze.processAction(addition, true);

//list blocks to build maze with
BlockPalette blocks = new BlockPalette();
blocks.addBlock(BlockType.get(Material.STONE), 10);
blocks.addBlock(BlockType.get(Material.DIRT), 1);

//configure maze settings
MazeSettings settings = new MazeSettings();
settings.setPalette(MazePart.WALLS, blocks);
settings.setValue(MazeProperty.WALL_HEIGHT, 5);

//build maze walls
try {
    buildHandler.buildMaze(maze, settings, MazePart.WALLS, false, () -> getLogger().log(Level.INFO, "Finished!"));
} catch (TextException e) {
    //also forgot to add a getter for the text of this exception
    e.sendTextTo(Bukkit.getConsoleSender());
}
```

## Accessing Player Mazes
Finding out information about the maze of a player
```java
import me.gorgeousone.tangledmaze.SessionHandler;
import me.gorgeousone.tangledmaze.TangledMazePlugin;
import me.gorgeousone.tangledmaze.clip.Clip;
import me.gorgeousone.tangledmaze.maze.MazeProperty;
import me.gorgeousone.tangledmaze.maze.MazeSettings;

TangledMazePlugin mazePlugin = TangledMazePlugin.getInstance();
SessionHandler sessionHandler = mazePlugin.getSessionHandler();

Clip maze = sessionHandler.getMazeClip(playerUID);
boolean buildState = sessionHandler.isBuilt(null);
MazeSettings settings = sessionHandler.getSettings(playerUID);
int height = settings.getValue(MazeProperty.WALL_HEIGHT);
```
