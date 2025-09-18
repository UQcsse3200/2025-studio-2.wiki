<h2>Overview</h2>
<p>The floor system provides a comprehensive solution for creating tiled floor entities with proper edge handling and corner management. The system automatically selects appropriate tile textures based on position within the floor area, creating seamless tiled surfaces that can be used for platforms, ground areas, and decorative elements.</p>
<p>The system supports two main floor types: regular floors with complete borders and ground floors that extend infinitely downward. All floors are built using a 9-slice approach with corner tiles, edge tiles, and middle tiles that seamlessly connect.</p>
<h2>Key Components</h2>

Class | Role | Description
-- | -- | --
TiledFloorComponent | Complete Floor Renderer | Renders floors with all nine tile types including corners, edges, and middle sections. Ideal for platforms and enclosed floor areas.
TiledGroundFloorComponent | Ground Floor Renderer | Renders floors without bottom edges, designed for ground surfaces that extend downward. Uses six tile types excluding bottom corners and edges.
FloorFactory | Entity Creator | Factory class that creates different types of floor entities with appropriate components and physics properties. Manages texture loading and tile configuration.


<h2>How It Works</h2>
<p>The floor system uses a tile-based approach where floors are composed of multiple texture regions arranged in a grid pattern:</p>
<p><strong>Tile Selection Logic</strong>: The system automatically determines which tile texture to use based on a tile's position within the floor grid. Corner tiles are used at the four corners, edge tiles along the borders, and middle tiles fill the interior space.</p>
<p><strong>Dynamic Sizing</strong>: Floors automatically calculate the number of tiles needed based on the entity's scale dimensions. The system ensures tiles fit perfectly by adjusting tile size rather than leaving partial tiles.</p>
<p><strong>Texture Management</strong>: All tile textures are loaded as individual PNG files and converted to TextureRegions for efficient rendering. The factory pattern centralizes texture management and provides different floor configurations.</p>
<p><strong>Physics Integration</strong>: Floors can be created with or without physics collision, allowing for both solid platforms and decorative background elements.</p>
<h2>Usage Guide</h2>
<h3>Basic Floor Creation</h3>
<pre><code class="language-java">// Create a solid platform floor
Entity platform = FloorFactory.createStaticFloor();
platform.setPosition(10f, 5f);
platform.setScale(8f, 2f); // 8 units wide, 2 units tall
spawnEntity(platform);

// Create a ground floor that extends downward
Entity ground = FloorFactory.createGroundFloor();
ground.setPosition(0f, 0f);
ground.setScale(20f, 10f); // 20 units wide, 10 units tall
spawnEntity(ground);

// Create a decorative floor without collision
Entity decoration = FloorFactory.createDecorativeFloor();
decoration.setPosition(15f, 8f);
decoration.setScale(4f, 1f);
spawnEntity(decoration);
</code></pre>
<h3>Custom Floor Components</h3>
<pre><code class="language-java">// Using TiledFloorComponent directly for custom configurations
Entity customFloor = new Entity()
    .addComponent(new TiledFloorComponent(
        topLeftCorner, topRightCorner, bottomLeftCorner, bottomRightCorner,
        topEdge, bottomEdge, leftEdge, rightEdge, middleTile))
    .addComponent(new PhysicsComponent())
    .addComponent(new ColliderComponent().setLayer(PhysicsLayer.OBSTACLE));

customFloor.getComponent(PhysicsComponent.class).setBodyType(BodyType.StaticBody);

// Using TiledGroundFloorComponent for ground surfaces
Entity groundSurface = new Entity()
    .addComponent(new TiledGroundFloorComponent(
        topLeftCorner, topRightCorner, topEdge, leftEdge, rightEdge, middleTile));
</code></pre>
<h3>Floor Types and Use Cases</h3>
<p><strong>Static Floor (<code>createStaticFloor()</code>)</strong>:</p>
<ul>
<li>Complete enclosed platforms with all borders</li>
<li>Ideal for floating platforms, building floors, elevated surfaces</li>
<li>Includes physics collision for solid surfaces</li>
<li>Uses all nine tile types for complete border rendering</li>
</ul>
<p><strong>Ground Floor (<code>createGroundFloor()</code>)</strong>:</p>
<ul>
<li>Ground surfaces that extend downward without bottom borders</li>
<li>Perfect for terrain, cave floors, base ground levels</li>
<li>Includes physics collision but no bottom edge rendering</li>
<li>Uses six tile types (excludes bottom corners and edges)</li>
</ul>
<p><strong>Decorative Floor (<code>createDecorativeFloor()</code>)</strong>:</p>
<ul>
<li>Visual-only floors without physics collision</li>
<li>Used for background elements, carpet textures, surface details</li>
<li>Same visual appearance as static floors but no collision</li>
<li>Players and objects pass through these floors</li>
</ul>
<h2>Implementation Details</h2>
<h3>TiledFloorComponent</h3>
<pre><code class="language-java">/**
 * A render component for dynamically tiling a floor texture with corners, edges, and middle tiles.
 * Handles the complete 9-slice tiling pattern for enclosed floor areas.
 */
public class TiledFloorComponent extends RenderComponent {
    
    /**
     * Creates a new TiledFloorComponent with all nine tile types.
     * @param topLeftCorner Top-left corner tile texture
     * @param topRightCorner Top-right corner tile texture  
     * @param bottomLeftCorner Bottom-left corner tile texture
     * @param bottomRightCorner Bottom-right corner tile texture
     * @param topEdge Top edge tile texture
     * @param bottomEdge Bottom edge tile texture
     * @param leftEdge Left edge tile texture
     * @param rightEdge Right edge tile texture
     * @param middleTile Middle/fill tile texture
     */
    public TiledFloorComponent(TextureRegion topLeftCorner, TextureRegion topRightCorner,
                               TextureRegion bottomLeftCorner, TextureRegion bottomRightCorner,
                               TextureRegion topEdge, TextureRegion bottomEdge,
                               TextureRegion leftEdge, TextureRegion rightEdge,
                               TextureRegion middleTile)
}
</code></pre>
<h3>TiledGroundFloorComponent</h3>
<pre><code class="language-java">/**
 * A render component for ground floors that extend to the bottom of the screen.
 * Uses a 6-slice pattern excluding bottom edges and corners.
 */
public class TiledGroundFloorComponent extends RenderComponent {
    
    /**
     * Creates a new TiledGroundFloorComponent for ground surfaces.
     * @param topLeftCorner Top-left corner tile texture
     * @param topRightCorner Top-right corner tile texture
     * @param topEdge Top edge tile texture
     * @param leftEdge Left edge tile texture
     * @param rightEdge Right edge tile texture
     * @param middleTile Middle/fill tile texture
     */
    public TiledGroundFloorComponent(TextureRegion topLeftCorner, TextureRegion topRightCorner,
                                     TextureRegion topEdge, TextureRegion leftEdge,
                                     TextureRegion rightEdge, TextureRegion middleTile)
}
</code></pre>
<h3>FloorFactory</h3>
<pre><code class="language-java">/**
 * Factory to create Floor entities using individual PNG textures.
 * Manages texture loading and provides preconfigured floor entity types.
 */
public class FloorFactory {
    
    /**
     * Creates a static tiled floor entity with physics collision.
     * @return Complete floor entity with collision
     */
    public static Entity createStaticFloor()
    
    /**
     * Creates a ground floor that extends to the bottom of the screen.
     * @return Ground floor entity with collision but no bottom borders
     */
    public static Entity createGroundFloor()
    
    /**
     * Creates a decorative floor without physics collision.
     * @return Visual-only floor entity
     */
    public static Entity createDecorativeFloor()
}
</code></pre>
<h2>Tile Layout System</h2>
<p>The floor system uses a standardized 9-slice tile layout:</p>
<pre><code>[TopLeft]    [TopEdge]    [TopRight]
[LeftEdge]   [Middle]     [RightEdge] 
[BottomLeft] [BottomEdge] [BottomRight]
</code></pre>
<p><strong>Tile Selection Rules</strong>:</p>
<ul>
<li><strong>Corners</strong>: Used at the four corner positions of the floor area</li>
<li><strong>Edges</strong>: Used along the borders between corners</li>
<li><strong>Middle</strong>: Used for all interior positions</li>
<li><strong>Single Tile</strong>: When floor is 1x1, uses middle tile</li>
<li><strong>Single Row/Column</strong>: Special handling for thin floors</li>
</ul>
<p><strong>Ground Floor Layout</strong> (6-slice pattern):</p>
<pre><code>[TopLeft]  [TopEdge]  [TopRight]
[LeftEdge] [Middle]   [RightEdge]
[Middle]   [Middle]   [Middle]
</code></pre>
<h2>Performance Considerations</h2>
<p><strong>Texture Efficiency</strong>: The system loads each tile texture once and reuses TextureRegions, minimizing memory usage while supporting multiple floor instances.</p>
<p><strong>Batch Rendering</strong>: All tiles for a floor are rendered in a single draw call loop, optimizing GPU performance for large floor areas.</p>
<p><strong>Tile Validation</strong>: The system validates that all tile textures have identical dimensions during component creation, preventing rendering issues.</p>
<p><strong>Dynamic Sizing</strong>: Floors automatically calculate optimal tile counts and sizes, ensuring perfect fit without expensive runtime texture scaling.</p>
<h2>System Architecture</h2>
<p>The floor system follows a component-based architecture:</p>
<ul>
<li><strong>Factory Pattern</strong>: FloorFactory encapsulates entity creation and component configuration</li>
<li><strong>Component Composition</strong>: Floor entities combine rendering, physics, and collision components as needed</li>
<li><strong>Texture Management</strong>: Centralized texture loading with shared TextureRegions across instances</li>
<li><strong>Rendering Pipeline</strong>: Integrates with the existing RenderComponent system for automatic rendering</li>
</ul>
<p>The system seamlessly integrates with the game's Entity Component System (ECS) and physics engine, providing both visual and functional floor surfaces.</p></body></html>