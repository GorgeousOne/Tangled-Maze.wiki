# Setup

TangledMaze doesn't have a traditional API for developers, but it's possible to generate mazes with code.  


If you use Maven you can add the jar as library to your code:  
`mvn install:install-file -Dfile=path/to/TangledMaze-v2.x.x.jar -DgroupId=me.gorgeousone -DartifactId=tangledmaze -Dversion=2.x.x -Dpackaging=jar`

And add it as dependency to your pom.xml:
```
<dependencies>
    ...
    <dependency>
        <groupId>me.gorgeousone</groupId>
        <artifactId>tangledmaze</artifactId>
        <version>2.1.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
With `<scope>provided</scope>` you define that the TangledMaze.jar is provided / running on your server and does not need to be compiled into your project's jar file.  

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

World world = ...
UUID rndID = UUID.randomUUID();

Block exit = world.getBlockAt(10, 64, 0);
Block rectMin = world.getBlockAt(0, 64, 0);
Block rectMax = world.getBlockAt(20, 64, 20);
Block circleMin = world.getBlockAt(10, 64, 10);
Block circleMax = world.getBlockAt(30, 64, 30);

//creating handlers
SessionHandler sessionHandler = new SessionHandler();
BuildHandler buildHandler = new BuildHandler(this, sessionHandler);

//creating rectangle maze clip
Clip maze = ClipFactory.createClip(rndID, Arrays.asList(rectMin, null, rectMax), ClipType.RECTANGLE);
maze.toggleExit(exit);

//adding a circle to the maze shape
Clip circleClip = ClipFactory.createClip(rndID, Arrays.asList(circleMin, null, circleMax), ClipType.ELLIPSE);
ClipAction addition = ClipActionFactory.addClip(maze, circleClip);
maze.processAction(addition, true);

//listing blocks to build maze with
BlockPalette blocks = new BlockPalette();
blocks.addBlock(BlockType.get(Material.LEAVES), 10);
blocks.addBlock(BlockType.get(Material.GLOWSTONE), 1);

//configuring maze settings
MazeSettings settings = new MazeSettings();
settings.setPalette(MazePart.WALLS, blocks);
settings.setValue(MazeProperty.WALL_HEIGHT, 5);

//building maze walls
try {
    buildHandler.buildMaze(rndID, maze, settings, MazePart.WALLS);
} catch (TextException e) {
    e.sendTextTo(player);
}
```