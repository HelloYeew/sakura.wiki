This page list the framework API breaking change or some major change to the framework.

# 2026/07/23 (2026.723.0)

## Refactor and rename all usage of british "colour" to american "color" ([#151](https://github.com/HelloYeew/sakura/pull/151))

All method related to color that use british spelling "colour" now renamed to american spelling "color". This include method, property, parameter, field, enum, etc.

# 2026/07/02 (2026.702.0)

## Add support for using variable font ([#129](https://github.com/HelloYeew/sakura/pull/129))

### `DefaultFontWeights` enum renamed to `FontWeights`

Before:

```csharp
new FontUsage("NotoSans", weight: DefaultFontWeights.Bold)
```

After:

```csharp
new FontUsage("NotoSans", weight: FontWeights.Bold)
```

### `FontUsage` now has a single constructor

The two old constructors (one `string weight`, one `DefaultFontWeights weight`) were ambiguous when
`weight` was omitted, so they were merged into one constructor whose `weight` parameter is a new
`FontWeight` type with implicit conversions from both `string` and `FontWeights`. Existing calls
still be usable:

```csharp
new FontUsage("NotoSans", size: 24)                       // weight omitted -> was ambiguous, now fine
new FontUsage("NotoSans", weight: "Bold")                 // string still works
new FontUsage("NotoSans", weight: FontWeights.Bold)       // enum still works
```

`FontUsage` also gained optional variable-axis overrides: `Fill`, `Grade`, `OpticalSize` (all
nullable), plus a `ToVariation()` helper.

### Bundled font files renamed

Per-weight `NotoSans-{weight}.ttf` files were replaced with single variable files
(`NotoSans-VF.ttf`, `NotoSans-ItalicVF.ttf`, `NotoSansSC-VF.ttf`, ... , `MaterialSymbols*-VF.ttf`).
Apps that referenced the built-in static filenames directly should use the family name instead.

# 2026/06/09

## Add source generator support for DI and code analyzer ([#102](https://github.com/HelloYeew/sakura/pull/102))

From this PR, the DI container now use source generator instead of reflection on binding dependency to the drawable. Everything should be work fine but all drawable should be change to using `partial` keyword for support source generator. The reflection still use as a fallback for old app. You can see the warning via Sakura's new code analyzer and logger warning when run in debug mode.

```
[runtime] 2026-06-09 07:39:49 [debug]: Reflection fallback used for type 'Sakura.Framework.Graphics.UserInterface.BasicCheckbox', Consider making it partial to enable source generation.
```

# 2026/06/04

## Decouple framework renderer-related class from OpenGL-specific to general class ([#94](https://github.com/HelloYeew/sakura/pull/94))

All class that has `GL` handle inside are now got decoupled to be more general for support for further renderer.

- `Texture.GlTexture` got removed, replaced with `Texture.BackendTexture`

Before :

```csharp
texture.GlTexture.Handle // uint
texture.GlTexture.Dispose()
```
After :

```csharp
texture.BackendTexture?.Handle // nint
texture.BackendTexture?.Dispose()
```

Cast to `GLTexture` inside GL-specific code if you need the raw `uint` handle like before.

```csharp
((GLTexture)texture.BackendTexture!).GLHandle
```

- `Texture` constructor got replaced from `GLTexture` to `INativeTexture`

Before :

```csharp
new Texture(glTexture)
new Texture(glTexture, uvRect)
```

After :

```csharp
new Texture(backendTexture) // INativeTexture
new Texture(backendTexture, uvRect)
```

- `GLTexture.Handle` (uint) renamed to `GLTexture.GLHandle` (uint) + new `Handle` (nint)

Before :

```csharp
uint h = glTexture.Handle;
```

After :

```csharp
uint h = glTexture.GLHandle; // for GL-specific code
nint h = glTexture.Handle; // backend-agnostic handle (INativeTexture)
```

- `IGraphicsSurface` restructured

`GetFunctionAddress`, `MakeCurrent`, `ClearCurrent` got moved to `IOpenGLGraphicsSurface` since it's GL-specific. Or use the new `IWindow.MakeCurrent()` / `IWindow.ClearCurrent()` methods if you hold an `IWindow`.

Before :

```csharp
surface.GetFunctionAddress
surface.MakeCurrent()
surface.ClearCurrent()
```

After :

```csharp
var glSurface = (IOpenGLGraphicsSurface)surface;
glSurface.GetFunctionAddress
glSurface.MakeCurrent()
glSurface.ClearCurrent()
```

Based on this change, IWindow required 2 new methods

```csharp
void MakeCurrent();
void ClearCurrent();
```

- `IRenderer` new required members

Due to changed in shader resource loading to make code outside framework code can use and shader now not OpenGL-specific, `IRenderer` must now implement these 2 members

```csharp
Storage ShaderStorage { get; set; }
IShader CreateShader(Storage storage, string vertexPath, string fragmentPath);
```

- `IShader` new required member

For using in video shader, `IShader` now required a new method

```csharp
void SetUniform(string name, float[] mat3x3);
```

- `Shader` class got renamed to `GLShader`

Before :

```csharp
var shader = new Shader(gl, storage, "my.vert", "my.frag");
```

After :

```csharp
var shader = new GLShader(gl, storage, "my.vert", "my.frag");
```

The `ShaderSource` enum now got removed due to the refactor on shader resource loading, the `(GL, string, string, ShaderSource) `constructor is now just `(GL, string, string)`.

- `GLShader` shader loading now requires a `Storage`

The old string resource path constructors are gone. Use `Storage`-based loading or the renderer factory instead.

Before :

```csharp
new Shader(gl, "Resources/Shaders/my.vert", "Resources/Shaders/my.frag")
new Shader(gl, "Resources/Shaders/my.vert", "Resources/Shaders/my.frag", assembly)
Shader.FromStorage(gl, storage, "my.vert", "my.frag")
```

After :

```csharp
renderer.CreateShader(myStorage, "my.vert", "my.frag") // Preferred — backend-agnostic
new GLShader(gl, storage, "my.vert", "my.frag") // Framework-internal GL only
```

- `VideoDecoder` / `VideoStore` constructors GL parameter removed

Before :

```csharp
new VideoDecoder(renderer, gl, textureManager, stream)
new VideoStore(storage, renderer, gl, textureManager)
```

After :

```csharp
new VideoDecoder(renderer, textureManager, stream)
new VideoStore(storage, renderer, textureManager)
```

- `HeadlessTextureManager` reflection hack got removed

Before this change, since `TextureManager` required `GLTexture` so we hacked this by use `RuntimeHelpers.GetUninitializedObject` and reflection. THis now initialize `HeadlessNativeTexture` instead.


# 2026/05/27

## Add multi-thread execution mode ([#83](https://github.com/HelloYeew/sakura/pull/83))

Sakura now support multi-thread execution mode that allow for better performance and latency. There are some notice in the code flow change anout mutating some window or the part that's on the other thread. See [threading documentation](Threading-Architecture.md) for more detail. Note that the default execution mode is still single-thread but the settings already saved in `FrameworkConfigManager` so you can use `Ctrl + F7` to switch between single-thread and multi-thread execution mode.

# 2026/05/25

## Atlas-related class are now required `IRenderer` in constructor ([#81](https://github.com/HelloYeew/sakura/pull/81))

The class that related to `TextureAtlas` (e.g. `GLTextureManager`, `IFontStore`) now required `IRenderer` in constructor since now the renderer are now deferred for further support for multithread in the future.

# 2026/04/30

## Improve `ScrollContainer` development experience and UX on use ([#79](https://github.com/HelloYeew/sakura/pull/79))

At first if you need to use the `ScrollContainer` in Sakura Framework you need to do something like this

```csharp
rightContainer.Add(parentPropertyFlow = new ScrollableContainer() { ... });
propertyFlow = new FlowContainer() { ... };
parentPropertyFlow.Add(propertyFlow);
```

Since if you override the `Child` or `Children` property using object initializer it will break the child inside the `ScrollContainer` (scrollbar, inner container etc.) So that's why the concept of "proxy" container got introduced. Now `Container` will have a "proxy container" that can seperate a list of internal drawable and a drawable that user can touch. So now it's safe to do something like this.

```csharp
rightContainer.Add(parentPropertyFlow = new ScrollableContainer
{
    Child = propertyFlow = new FlowContainer { ... }
});
```

See PR for more detail TL;DR : Use `Container.AddInternal()` to add an internal child that you don't want user to touch. And can use normal `Add` for real child.

Note : About the old code you can still using it but I really recommend to using the new syntax for better readibility.

# 2026/03/18

## Improvement on audio API ([#64](https://github.com/HelloYeew/sakura/pull/64))

The flow of playing track or sample has been change to better flow.

- Track : `GetChannel()` -> `channel.Play()` (Set `RestartPoint` via channel, not track anymore)
- Sample : Can use `GetChannel()` -> `channel.Play()` like Track too but can also use `sample.Play()` shortcut too if want to just fire-and-forget play.

```csharp
// Before
var track = TrackStore.Get("audio.ogg");
track.RestartPoint = 5000;
var channel = track.Play();
channel.Looping = true;

// After
var track = TrackStore.Get("audio.ogg");
var channel = track.GetChannel();
channel.RestartPoint = 5000;
channel.Looping = true;
channel.Play();
```

# 2026/02/05

## Change on renderer drawable scaling on draw ([#44](https://github.com/HelloYeew/sakura/pull/44))

At first we calculate the size of the drawable based on what renderer give the size that since we enabled the high DPI as default, this make the value that report from renderer about twice of the real pixel on the screen. (e.g. if you create a box with `new Vector2(60)` size, the actual size of the drawable will be 30*30 on the real pixel). That's why we changed the method on calculating the size to based on the pixel size of the real screen. There is no change required to the code but for migration to maintain the same size of the drawable just resize everything by half should be enough.

| Before | After |
| ------ | ----- |
| ![Before](https://github.com/user-attachments/assets/5483faf6-4255-444c-9cb6-e23a714c0eec)  | ![After](https://github.com/user-attachments/assets/350f4b76-2cfb-424c-8147-cfa50b9547d2) |