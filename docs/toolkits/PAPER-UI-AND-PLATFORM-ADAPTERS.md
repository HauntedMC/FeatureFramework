# Paper UI and Platform Adapters

The Paper module provides platform-specific helpers for command and Brigadier integration, packets, registries, time, and HUD adapters.

## Application UI ownership

Applications own their inventory menus and previews. Use `PaperFeatureResources` to register UI listeners, schedule updates and close feature-owned views during teardown. Keep each inventory session scoped to the feature that opened it.

## Time helpers

FeatureFramework scheduling APIs use `BukkitTime` where a Minecraft time quantity is expected:

```java
BukkitTime.ticks(20);
BukkitTime.seconds(5);
BukkitTime.minutes(1);
```

This keeps units explicit instead of spreading manual tick conversions through feature code.

## Native Paper APIs

FeatureFramework does not need to wrap every Paper API. Use native APIs when they are clearer. The important question is who owns any long-lived registration or resource and how it is cleaned up.

Keep platform code near the edge of the feature where practical so domain services and capability contracts remain easy to test and reuse.
