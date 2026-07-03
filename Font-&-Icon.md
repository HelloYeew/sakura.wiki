## Font

Sakura have built-in text rendering support with complete set of fonts out of the box so your application or game handles international text correctly without any setup.

### Primary font

Sakura built-in primary font is [NotoSans](https://www.google.com/get/noto/) with the following fallback chain applied automatically:

- Thai (NotoSansThai)
- Japanese (NotoSansJP)
- Korean (NotoSansKR)
- Simplified Chinese (NotoSansSC)
- Traditional Chinese (NotoSansTC)
- Arabic (NotoSansArabic)
- Devanagari / Hindi (NotoSansDevanagari)
- Hebrew (NotoSansHebrew)
- Emoji (NotoColorEmoji, NotoEmoji for monochrome)

All of these are embedded in the framework assembly as variable fonts as a single file per family
that provides every weight (`Thin`, `ExtraLight`, `Light`, `Regular`, `Medium`, `SemiBold`, `Bold`,
`ExtraBold`, `Black`) through the OpenType `wght` axis. NotoSans additionally ships a separate italic
variable file. You still request weights the same way; the framework maps the weight you ask for onto
the axis at render time.

Note : Sakura still not support render the font that use COLRv1 vector font format like new NotoColorEmoji, please use bitmap font instead for now. (NotoColorEmoji we use is using bitmap version of it.)

### Render text in your application

[SpriteText](https://github.com/HelloYeew/sakura/blob/main/Sakura.Framework/Graphics/Drawables/SpriteText.cs) is the main drawable for rendering text.

```csharp
new SpriteText
{
    Text = "Hello, world!",
    Font = FontUsage.Default // Can omit
}
```

Use [FontUsage](https://github.com/HelloYeew/sakura/blob/main/Sakura.Framework/Graphics/Text/FontUsage.cs) to specify font weight and style. If use default font, use `FontUsage.Default` and can use `FontUsage.Default.With()` to override individual properties. (Default font is `NotoSans Regular` 24px)

```csharp
Font = FontUsage.Default.With(weight: "Regular", italics: true)
Font = FontUsage.Default.With(weight: FontWeights.Regular, italics: true)
Font = FontUsage.Default.With(size: 32)
```

### Variable fonts

The framework auto-detects whether a loaded font is a variable font (one file, many weights via the
`wght` axis) or a static font (one file per weight). Weight is selected with `FontWeights` or a weight-name
string:

```csharp
Font = FontUsage.Default.With(weight: FontWeights.Bold)   // typed
Font = FontUsage.Default.With(weight: "Bold")             // string (custom names allowed too)
```

To bundle your own variable family, drop in a single file and register it. The store recognises
these filename conventions: `{Family}[wght].ttf`, `{Family}-VariableFont_wght.ttf`, or
`{Family}-VF.ttf` (and the italic equivalents `{Family}-Italic[wght].ttf` / `-ItalicVF.ttf`):

```csharp
FontStore.AddFontFamily(fontStorage, "MyFont");                    // upright only
FontStore.AddFontFamily(fontStorage, "MyFont", hasItalics: true);
```

All weights then resolve to that one instance.

### Use custom font

- Place your font file in resource folder (e.g. `Resources/Fonts/*.ttf`)
- Load in `App`

```csharp
public class YourCustomFontApp : App
{
    protected override void Load()
    {
        base.Load();

        var fontStorage = new EmbeddedResourceStorage(typeof(AppHost).Assembly, "YourGame.Resources");
        FontStore.AddFontFamily(fontStorage, "MyFont");
    }
}
```

The second argument to `AddFont` is the filename. The alias (used as the family name in `FontUsage`) defaults to the filename without the extension — so `MyFont-Regular.ttf` is accessible as "MyFont-Regular". You can override this:

```csharp
FontStore.AddFont(fontStorage, "MyFont-Regular.ttf", alias: "MyFont-Regular");
FontStore.AddFont(fontStorage, "MyFont-Bold.ttf", alias: "MyFont-Bold");
```

Then you can use it in `SpriteText`:

```csharp
new SpriteText
{
    Text  = "Custom font text",
    Font  = FontUsage.Default.With(family: "MyFont", weight: "Regular", size: 20),
}
```

### Add fallback font

```csharp
    // Load all weights your font supports
    FontStore.AddFontFamily(fontStorage, "MySymbols");

    // Register as a fallback — tried after all built-in fallbacks
    FontStore.AddFallbackFamily("MySymbols");
```

To insert it earlier in the fallback chain — for example to override NotoEmoji with your own emoji font at high priority:

```csharp
    FontStore.InsertFallbackFamily(0, "MyEmoji"); // 0 is the highest priority
```

Replace all built-in fallbacks with your own:

```csharp
    FontStore.ClearFallbackFamilies();
    FontStore.AddFallbackFamily("MyPrimaryFallback");
    FontStore.AddFallbackFamily("MySecondaryFallback");
```

### Naming convention

The framework resolves a `FontUsage` to a loaded font by combining family and weight into a key like `{Family}-{Weight}` (e.g. `NotoSans-Bold`, `MyFont-Regular`). Italic variants use the key `{Family}-{Weight}Italic` (e.g. `NotoSans-BoldItalic`), except Regular italic which is `{Family}-Italic`.
When you add a font, make sure the alias you give it matches this convention if you want weight and italic resolution to work correctly from `FontUsage`.

Note : If you use `AddFontFamily`  to load a variable font, the framework will automatically register the matching font file for you.

### When the fallback system does automatically

When `SpriteText` lays out a string, it segments the text character by character. For each character it checks whether the primary font has a glyph for it. If not, it walks the fallback chain in order and uses the first font that does. This means a mixed-script string like "Hello สวัสดี 你好 مرحبا" renders correctly with no extra work on your part — NotoSans handles the Latin, NotoSansThai handles Thai, NotoSansSC handles Chinese, NotoSansArabic handles Arabic.
The line height and baseline are always driven by the primary font so metrics stay consistent even when fallback glyphs are interspersed.

## Icon

Sakura ships with the complete [Material Symbols](https://fonts.google.com/icons) icon set (outlined, rounded, sharp) embedded and ready to use. Icon are rendered as text glyphs from a variable icon font so they scale cleanly at any size and respect `Color` like any drawable.

```csharp
new IconSprite
{
    Anchor = Anchor.Centre,
    Origin = Anchor.Centre,
    Icon = IconUsage.Home,
    IconSize = 32f,
    Color = Color.White,
    Style = MaterialIconStyle.Rounded // Outlined (default), Rounded, Sharp
}
```

Available icons are defined in the `IconUsage` enum. You can also specify an icon by name:

```csharp
IconUsage.PlayArrow
IconUsage.VolumeUp
IconUsage.Star
```

Because Material Symbols are variable fonts, an `IconSprite` can vary the glyph per icon:

```csharp
new IconSprite
{
    Icon = IconUsage.Favorite,
    IconSize = 32f,
    Filled = true,                 // FILL axis: false = outlined (default), true = filled
    IconWeight = FontWeights.Bold, // wght axis: match nearby text weight
    Grade = 100,                   // GRAD axis (optional): emphasis, ~ -50..200
    // OpticalSize is auto-derived from IconSize unless you set it explicitly
}
```

- `Filled` toggles the `FILL` axis (0 <-> 1)
- `IconWeight` drives `wght` (100–700) so icons can match surrounding text weight.
- `Grade` fine-tunes emphasis via `GRAD`, useful on dark backgrounds.
- `OpticalSize` (`opsz`) is set automatically from the render size; override it to pin a value.
- `Style` (Outlined / Rounded / Sharp) still selects which font is used; the axes vary the glyph within it.

Filled and outlined (and different weights) of the same icon are cached as distinct glyphs, so mixing
them is cheap and correct.

### Using custom icon font

If you have your own ligature or codepoint icon font (e.g. Font Awesome, Phosphor, or a game-specific symbol font), load it the same way as a regular font and render it via SpriteText with a specific Unicode codepoint or ligature string.

- Load the font

```csharp
public override void Load()
{
    base.Load();
    var fontStorage = new EmbeddedResourceStorage(GetType().Assembly, "MyGame.Resources.Fonts");
    FontStore.AddFont(fontStorage, "MyIcons-Regular.ttf", alias: "MyIcons-Regular");
}
```

- Render by codepoint

```csharp
new SpriteText
{
    Text = char.ConvertFromUtf32(0xe001),
    Font = FontUsage.Default.With(family: "MyIcons", size: 24),
}
```

Recommend : Define a typed enum

```csharp
public enum MyIcon : uint
{
    Sword  = 0xe001,
    Shield = 0xe002,
    Potion = 0xe003,
}

// Usage
new SpriteText
{
    Text = char.ConvertFromUtf32((int)MyIcon.Sword),
    Font = FontUsage.Default.With(family: "MyIcons", size: 24),
}
```

See [Sakura Icon Generator](https://github.com/HelloYeew/sakura-icon-generator) on how `IconUsage` got created.



