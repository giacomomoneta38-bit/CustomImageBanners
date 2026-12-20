# Custom Image Banners — Forge 1.20.1 starter

This repository is a **buildable starter implementation** for a Forge 1.20.1 (Minecraft 1.20.1) mod.

## What is implemented
- `/banner upload <url>` — OP level 2+, downloads an HTTP(S) image and stores a normalized PNG copy on the server.
- `/banner list` — lists saved IDs and dimensions.
- `/banner delete <id>` — deletes the saved server asset.
- `/banner reload` — flushes the JSON registry.
- Server-to-client packet transfer of uploaded image bytes.
- Client-side dynamic texture cache.
- File size and image dimension limits.

## Important: rendering is not implemented yet
This starter currently downloads, persists, and synchronizes image textures. It does **not yet** add a placeable custom banner item/block, `/banner give`, or the custom item/block-entity renderer that displays the uploaded texture in the world. Those need to be added as the next implementation layer; the synced textures are exposed by `ClientBannerCache.get(id)` for that renderer.

I am calling this out explicitly so this isn't mistaken for a finished image-banner mod.

## Build
- Install JDK 17.
- Use Gradle 8.x (ForgeGradle 6).
- Run `gradle build`.
- The output JAR will be in `build/libs/`.

For a standard Forge MDK workflow, you can also copy these sources into a freshly generated Forge 1.20.1 MDK project.

## Commands
```text
/banner upload https://example.com/image.png
/banner list
/banner delete <id>
/banner reload
```

All commands require permission level 2 (operator).

## Storage
The server writes assets to:
```text
<server-directory>/custom_banners/images/
<server-directory>/custom_banners/banners.json
```

After the image is downloaded, the original URL is only retained as metadata. Rendering/synchronization uses the local server copy.

## Production hardening still recommended
- Add DNS/IP validation and block private, loopback, link-local and metadata-service addresses to prevent SSRF.
- Add per-operator rate limits and an upload timeout/queue.
- Add client cache cleanup and reconnect/login synchronization.
- Add the custom banner item, item renderer, block, block entity and block-entity renderer.
- Decide whether banner assets should be synchronized to every player or only when needed.
