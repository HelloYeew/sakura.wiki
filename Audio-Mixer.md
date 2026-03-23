## Low-pass filter

A low-pass filter is an effect that will cut off frequencies above a certain threshold to create a muffled sound.

```csharp
var muffleEffect = AudioManager.TrackMixer.AddLowPassFilter();
muffleEffect.CutoffFrequency.Value = 1000.0;

Scheduler.AddDelayed(() =>
{
    muffleEffect.Reset();
}, 5000)
```

## Ducking effect

Ducking is a common audio effect that will lower the volume of one audio source when another audio source is playing. Since this effect required the clock so it need to add to the draw heirarchy.

```csharp
public class YourAwesomeApp : App {
    private override void Load() {
        Add(new AudioDucker(AudioManager.SampleMixer, AudioManager.TrackMixer, AudioManager.TrackVolume)
        {
            Threshold = 0.05f,          // Triggers easily on quiet clicks
            DuckMultiplier = 0.05,      // Drops music to 5%
            RecoverySpeed = 0.02f       // Slow fade back up
        });
    }
}
```