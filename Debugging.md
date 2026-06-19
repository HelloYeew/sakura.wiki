## Debugging Metal Renderer Performance

Sakura's Metal renderer can display Apple's [Metal Performance HUD](https://developer.apple.com/documentation/xcode/monitoring-your-metal-apps-graphics-performance/) for measure performance using tool that Apple provided like in Xcode.

The HUD will be drawn in [`CAMetalLayer`](https://developer.apple.com/documentation/quartzcore/cametallayer) at the top-right of window.

![Metal HUD](metal.png)

All environment variable that Apple provided should be work, see customization and list of envvar in [documentation](https://developer.apple.com/documentation/xcode/customizing-metal-performance-hud)

### Usage

Enable HUD

```shell
MTL_HUD_ENABLED=1 dotnet run
```

Add per-metric flag e.g. encoder GPU timing

```shell
MTL_HUD_ENABLED=1 MTL_HUD_ENCODER_TIMING_ENABLED=1 dotnet run
```
