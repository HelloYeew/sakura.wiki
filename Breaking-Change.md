This page list the framework API breaking change or some major change to the framework.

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