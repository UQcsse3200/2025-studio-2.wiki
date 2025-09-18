<h2>Overview</h2>
<p>The parallax background system creates depth and immersion in 2D games by rendering multiple background layers that scroll at different speeds relative to the camera movement. Layers closer to the camera move faster, while distant layers move slower, simulating the visual effect of depth perception.</p>
<p>The system supports both tiled backgrounds (for seamless patterns) and stretched backgrounds (for large single images), with full control over scaling, positioning, and parallax factors for each layer.</p>
<h2>Key Components</h2>

| Class | Role | Description |
| :--- | :--- | :----------- |
| ParallaxBackgroundComponent | Main Controller | A render component that manages multiple parallax layers and orchestrates their rendering. Added to entities that need parallax backgrounds. |
| ParallaxLayer | Layer Renderer | Represents a single background layer with its own texture, parallax factor, and rendering properties. Handles the math for parallax scrolling and efficient tile rendering. |

</div>
<h2>How It Works</h2>
<p>The parallax system operates on a simple principle: different layers move at different speeds relative to the camera position.</p>
<p><strong>Parallax Factor</strong>: Each layer has a factor between 0.0 and 1.0:</p>
<ul>
<li><code>0.0</code> = Layer remains completely static (like distant mountains)</li>
<li><code>0.5</code> = Layer moves at half the camera speed (middle distance)</li>
<li><code>1.0</code> = Layer moves at full camera speed (foreground elements)</li>
</ul>
<p><strong>Rendering Modes</strong>:</p>
<ol>
<li><strong>Stretched Mode</strong>: Single texture scaled to fit the viewport, ideal for sky gradients or large background images</li>
<li><strong>Tiled Mode</strong>: Texture repeated seamlessly across the world, perfect for cloud patterns, star fields, or repeating landscape elements</li>
</ol>
<p><strong>Performance Optimization</strong>: For tiled layers, the system calculates which tiles are visible and only renders those, ensuring smooth performance even with large worlds.</p>
<h2>Usage Guide</h2>
<h3>Basic Setup</h3>
<p>In your game area class, create a parallax background component and add it to a background entity:</p>
<div class="MarkdownCodeBlock_container__nRn2j"><div class="MarkdownCodeBlock_codeBlock__rvLec force-dark"><div class="MarkdownCodeBlock_codeHeader__zWt_V"><div class="MarkdownCodeBlock_languageName__4_BF8">java</div><div class="MarkdownCodeBlock_codeActions__wvgwQ"><button class="button_root__TL8nv button_ghost__YsMI5 button_sm__hWzjK button_center__RsQ_o button_showIconOnly-always__05Gb5 MarkdownCodeBlock_codeActionButton__xJBAg" type="button" data-theme="ghost"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m21.205 7.556-5.291-5.265A.995.995 0 0 0 15.209 2h-6.5a1 1 0 0 0-1 1v2.235h2V4h4.503v4.265a1 1 0 0 0 1 1H19.5v5.5h-1.209v2H20.5a1 1 0 0 0 1-1v-7.5a.998.998 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865V5.409Z"></path><path d="m15.996 12.791-5.291-5.265a1 1 0 0 0-.705-.29H3.5a1 1 0 0 0-1 1V21a1 1 0 0 0 1 1h11.791a1 1 0 0 0 1-1v-7.5a1 1 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865v-1.856ZM4.5 20V9.235h4.503V13.5a1 1 0 0 0 1 1h4.288V20H4.5Z"></path></svg><span class="button_label__mCaDf"></span></button></div></div><div class="" data-collapsed="unknown"><pre class="MarkdownCodeBlock_preTag__QMZEO MarkdownCodeBlock_horizontalScrollable__aGZiW" style="display: block; overflow-x: auto; background: rgb(43, 43, 43); color: rgb(248, 248, 242); padding: 0.5em;"><code class="language-java" style="white-space: pre;"><span style="color: rgb(212, 208, 171);">// In your GameArea class</span><span>
</span><span></span><span class="hljs-function" style="color: rgb(220, 198, 224);">private</span><span class="hljs-function"> </span><span class="hljs-function" style="color: rgb(220, 198, 224);">void</span><span class="hljs-function"> </span><span class="hljs-function" style="color: rgb(0, 224, 224);">createParallaxBackground</span><span class="hljs-function" style="color: rgb(245, 171, 53);">()</span><span class="hljs-function"> </span><span>{
</span><span>    Entity backgroundEntity = </span><span style="color: rgb(220, 198, 224);">new</span><span> Entity();
</span><span>    ParallaxBackgroundComponent parallax = </span><span style="color: rgb(220, 198, 224);">new</span><span> ParallaxBackgroundComponent(
</span><span>        camera, </span><span style="color: rgb(212, 208, 171);">// Your game camera</span><span>
</span><span>        </span><span style="color: rgb(245, 171, 53);">50.0f</span><span>,  </span><span style="color: rgb(212, 208, 171);">// Map width</span><span>
</span><span>        </span><span style="color: rgb(245, 171, 53);">20.0f</span><span>   </span><span style="color: rgb(212, 208, 171);">// Map height</span><span>
</span>    );
    
    backgroundEntity.addComponent(parallax);
    spawnEntity(backgroundEntity);
}
</code></pre></div></div></div>
<h3>Adding Simple Layers</h3>
<div class="MarkdownCodeBlock_container__nRn2j"><div class="MarkdownCodeBlock_codeBlock__rvLec force-dark"><div class="MarkdownCodeBlock_codeHeader__zWt_V"><div class="MarkdownCodeBlock_languageName__4_BF8">java</div><div class="MarkdownCodeBlock_codeActions__wvgwQ"><button class="button_root__TL8nv button_ghost__YsMI5 button_sm__hWzjK button_center__RsQ_o button_showIconOnly-always__05Gb5 MarkdownCodeBlock_codeActionButton__xJBAg" type="button" data-theme="ghost"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m21.205 7.556-5.291-5.265A.995.995 0 0 0 15.209 2h-6.5a1 1 0 0 0-1 1v2.235h2V4h4.503v4.265a1 1 0 0 0 1 1H19.5v5.5h-1.209v2H20.5a1 1 0 0 0 1-1v-7.5a.998.998 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865V5.409Z"></path><path d="m15.996 12.791-5.291-5.265a1 1 0 0 0-.705-.29H3.5a1 1 0 0 0-1 1V21a1 1 0 0 0 1 1h11.791a1 1 0 0 0 1-1v-7.5a1 1 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865v-1.856ZM4.5 20V9.235h4.503V13.5a1 1 0 0 0 1 1h4.288V20H4.5Z"></path></svg><span class="button_label__mCaDf"></span></button></div></div><div class="" data-collapsed="unknown"><pre class="MarkdownCodeBlock_preTag__QMZEO MarkdownCodeBlock_horizontalScrollable__aGZiW" style="display: block; overflow-x: auto; background: rgb(43, 43, 43); color: rgb(248, 248, 242); padding: 0.5em;"><code class="language-java" style="white-space: pre;"><span style="color: rgb(212, 208, 171);">// Add a distant mountain layer that barely moves</span><span>
</span><span>Texture mountains = </span><span style="color: rgb(220, 198, 224);">new</span><span> Texture(</span><span style="color: rgb(171, 227, 56);">"images/mountains.png"</span><span>);
</span><span>parallax.addLayer(mountains, </span><span style="color: rgb(245, 171, 53);">0.1f</span><span>);
</span>
<span></span><span style="color: rgb(212, 208, 171);">// Add middle-distance clouds</span><span>
</span><span>Texture clouds = </span><span style="color: rgb(220, 198, 224);">new</span><span> Texture(</span><span style="color: rgb(171, 227, 56);">"images/clouds.png"</span><span>);
</span><span>parallax.addLayer(clouds, </span><span style="color: rgb(245, 171, 53);">0.3f</span><span>);
</span>
<span></span><span style="color: rgb(212, 208, 171);">// Add close hills</span><span>
</span><span>Texture hills = </span><span style="color: rgb(220, 198, 224);">new</span><span> Texture(</span><span style="color: rgb(171, 227, 56);">"images/hills.png"</span><span>);
</span><span>parallax.addLayer(hills, </span><span style="color: rgb(245, 171, 53);">0.7f</span><span>);
</span></code></pre></div></div></div>
<h3>Advanced Layer Configuration</h3>
<div class="MarkdownCodeBlock_container__nRn2j"><div class="MarkdownCodeBlock_codeBlock__rvLec force-dark"><div class="MarkdownCodeBlock_codeHeader__zWt_V"><div class="MarkdownCodeBlock_languageName__4_BF8">java</div><div class="MarkdownCodeBlock_codeActions__wvgwQ"><button class="button_root__TL8nv button_ghost__YsMI5 button_sm__hWzjK button_center__RsQ_o button_showIconOnly-always__05Gb5 MarkdownCodeBlock_codeActionButton__xJBAg" type="button" data-theme="ghost"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m21.205 7.556-5.291-5.265A.995.995 0 0 0 15.209 2h-6.5a1 1 0 0 0-1 1v2.235h2V4h4.503v4.265a1 1 0 0 0 1 1H19.5v5.5h-1.209v2H20.5a1 1 0 0 0 1-1v-7.5a.998.998 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865V5.409Z"></path><path d="m15.996 12.791-5.291-5.265a1 1 0 0 0-.705-.29H3.5a1 1 0 0 0-1 1V21a1 1 0 0 0 1 1h11.791a1 1 0 0 0 1-1v-7.5a1 1 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865v-1.856ZM4.5 20V9.235h4.503V13.5a1 1 0 0 0 1 1h4.288V20H4.5Z"></path></svg><span class="button_label__mCaDf"></span></button></div></div><div class="" data-collapsed="unknown"><pre class="MarkdownCodeBlock_preTag__QMZEO MarkdownCodeBlock_horizontalScrollable__aGZiW" style="display: block; overflow-x: auto; background: rgb(43, 43, 43); color: rgb(248, 248, 242); padding: 0.5em;"><code class="language-java" style="white-space: pre;"><span style="color: rgb(212, 208, 171);">// Tiled cloud layer that repeats horizontally</span><span>
</span><span>Texture cloudTile = </span><span style="color: rgb(220, 198, 224);">new</span><span> Texture(</span><span style="color: rgb(171, 227, 56);">"images/cloud_tile.png"</span><span>);
</span>parallax.addTiledLayer(
    cloudTile,
<span>    </span><span style="color: rgb(245, 171, 53);">0.2f</span><span>,    </span><span style="color: rgb(212, 208, 171);">// Parallax factor</span><span>
</span><span>    </span><span style="color: rgb(220, 198, 224);">true</span><span>,    </span><span style="color: rgb(212, 208, 171);">// Tile horizontally</span><span>
</span><span>    </span><span style="color: rgb(220, 198, 224);">false</span><span>,   </span><span style="color: rgb(212, 208, 171);">// Don't tile vertically</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">256</span><span>,     </span><span style="color: rgb(212, 208, 171);">// Tile width</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">128</span><span>,     </span><span style="color: rgb(212, 208, 171);">// Tile height</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">0</span><span>,       </span><span style="color: rgb(212, 208, 171);">// X offset</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">5.0f</span><span>     </span><span style="color: rgb(212, 208, 171);">// Y offset (higher in sky)</span><span>
</span>);

<span></span><span style="color: rgb(212, 208, 171);">// Scaled and offset background</span><span>
</span><span>Texture sky = </span><span style="color: rgb(220, 198, 224);">new</span><span> Texture(</span><span style="color: rgb(171, 227, 56);">"images/sky_gradient.png"</span><span>);
</span>parallax.addLayer(
    sky,
<span>    </span><span style="color: rgb(245, 171, 53);">0.05f</span><span>,  </span><span style="color: rgb(212, 208, 171);">// Very slow parallax</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">0</span><span>,      </span><span style="color: rgb(212, 208, 171);">// X offset</span><span>
</span><span>    -</span><span style="color: rgb(245, 171, 53);">2.0f</span><span>,  </span><span style="color: rgb(212, 208, 171);">// Y offset (lower position)</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">2.0f</span><span>,   </span><span style="color: rgb(212, 208, 171);">// X scale (wider)</span><span>
</span><span>    </span><span style="color: rgb(245, 171, 53);">1.5f</span><span>    </span><span style="color: rgb(212, 208, 171);">// Y scale (taller)</span><span>
</span>);
</code></pre></div></div></div>
<h3>Creating Depth with Multiple Layers</h3>
<div class="MarkdownCodeBlock_container__nRn2j"><div class="MarkdownCodeBlock_codeBlock__rvLec force-dark"><div class="MarkdownCodeBlock_codeHeader__zWt_V"><div class="MarkdownCodeBlock_languageName__4_BF8">java</div><div class="MarkdownCodeBlock_codeActions__wvgwQ"><button class="button_root__TL8nv button_ghost__YsMI5 button_sm__hWzjK button_center__RsQ_o button_showIconOnly-always__05Gb5 MarkdownCodeBlock_codeActionButton__xJBAg" type="button" data-theme="ghost"><svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m21.205 7.556-5.291-5.265A.995.995 0 0 0 15.209 2h-6.5a1 1 0 0 0-1 1v2.235h2V4h4.503v4.265a1 1 0 0 0 1 1H19.5v5.5h-1.209v2H20.5a1 1 0 0 0 1-1v-7.5a.998.998 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865V5.409Z"></path><path d="m15.996 12.791-5.291-5.265a1 1 0 0 0-.705-.29H3.5a1 1 0 0 0-1 1V21a1 1 0 0 0 1 1h11.791a1 1 0 0 0 1-1v-7.5a1 1 0 0 0-.295-.709Zm-4.993-2.147 1.865 1.856h-1.865v-1.856ZM4.5 20V9.235h4.503V13.5a1 1 0 0 0 1 1h4.288V20H4.5Z"></path></svg><span class="button_label__mCaDf"></span></button></div></div><div class="" data-collapsed="unknown"><pre class="MarkdownCodeBlock_preTag__QMZEO MarkdownCodeBlock_horizontalScrollable__aGZiW" style="display: block; overflow-x: auto; background: rgb(43, 43, 43); color: rgb(248, 248, 242); padding: 0.5em;"><code class="language-java" style="white-space: pre;"><span class="hljs-function" style="color: rgb(220, 198, 224);">private</span><span class="hljs-function"> </span><span class="hljs-function" style="color: rgb(220, 198, 224);">void</span><span class="hljs-function"> </span><span class="hljs-function" style="color: rgb(0, 224, 224);">setupParallaxLayers</span><span class="hljs-function" style="color: rgb(245, 171, 53);">(ParallaxBackgroundComponent parallax)</span><span class="hljs-function"> </span><span>{
</span><span>    </span><span style="color: rgb(212, 208, 171);">// Layer 1: Far background (sky) - almost static</span><span>
</span><span>    parallax.addScaledLayer(skyTexture, </span><span style="color: rgb(245, 171, 53);">0.05f</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>, </span><span style="color: rgb(245, 171, 53);">2.0f</span><span>);
</span>    
<span>    </span><span style="color: rgb(212, 208, 171);">// Layer 2: Distant mountains - slow movement</span><span>
</span><span>    parallax.addLayer(mountainsTexture, </span><span style="color: rgb(245, 171, 53);">0.15f</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>, -</span><span style="color: rgb(245, 171, 53);">1.0f</span><span>);
</span>    
<span>    </span><span style="color: rgb(212, 208, 171);">// Layer 3: Mid-distance hills - moderate movement</span><span>
</span><span>    parallax.addLayer(hillsTexture, </span><span style="color: rgb(245, 171, 53);">0.4f</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>, -</span><span style="color: rgb(245, 171, 53);">0.5f</span><span>);
</span>    
<span>    </span><span style="color: rgb(212, 208, 171);">// Layer 4: Close trees - faster movement</span><span>
</span><span>    parallax.addTiledLayer(treesTexture, </span><span style="color: rgb(245, 171, 53);">0.7f</span><span>, </span><span style="color: rgb(220, 198, 224);">true</span><span>, </span><span style="color: rgb(220, 198, 224);">false</span><span>, </span><span style="color: rgb(245, 171, 53);">200</span><span>, </span><span style="color: rgb(245, 171, 53);">300</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>);
</span>    
<span>    </span><span style="color: rgb(212, 208, 171);">// Layer 5: Foreground elements - near camera speed</span><span>
</span><span>    parallax.addTiledLayer(grassTexture, </span><span style="color: rgb(245, 171, 53);">0.9f</span><span>, </span><span style="color: rgb(220, 198, 224);">true</span><span>, </span><span style="color: rgb(220, 198, 224);">false</span><span>, </span><span style="color: rgb(245, 171, 53);">64</span><span>, </span><span style="color: rgb(245, 171, 53);">32</span><span>, </span><span style="color: rgb(245, 171, 53);">0</span><span>, -</span><span style="color: rgb(245, 171, 53);">3.0f</span><span>);
</span>}
</code></pre></div></div></div>
<h3>Performance Tips</h3>
<ol>
<li><strong>Use appropriate texture sizes</strong>: Tiled textures should be power-of-two dimensions when possible</li>
<li><strong>Limit layer count</strong>: 3-5 layers typically provide good depth without performance impact</li>
<li><strong>Use tiling sparingly</strong>: Only tile layers that need to repeat infinitely</li>
</ol>
<h2>System Architecture</h2>
<p>The parallax system is designed with separation of concerns:</p>
<ul>
<li><strong>ParallaxBackgroundComponent</strong> manages the collection of layers and integrates with the ECS rendering pipeline</li>
<li><strong>ParallaxLayer</strong> encapsulates the math and rendering logic for individual layers</li>
<li>Each layer independently calculates its position based on camera movement and its parallax factor</li>
<li>The system automatically handles viewport culling for tiled layers to maintain performance</li>
</ul>
<p>The component renders at the lowest priority (<code>Integer.MIN_VALUE</code>) to ensure backgrounds appear behind all other game elements.</p>