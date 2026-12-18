# Bendemen Media House

Dutch event audio dashboard. Winterfeest 2026 includes five empty cue lists.

## Deployment
Serve index.html over HTTPS from a dedicated public directory. Set DNS A record media.bendemen.com to your VPS IP. Example Caddyfile:

```
media.bendemen.com {
    root * /var/www/media-house/public
    file_server
}
```
Copy index.html into that public directory. Configure reverse proxy authentication for private use.

## Audio
Authorized FLAC/WAV/MP3 uploads and direct audio URLs retain original quality. Browser and hardware determine output resolution. Direct URL caching requires CORS and sufficient browser storage. IndexedDB and localStorage are device-specific. JSON exports contain cue sheets only, not audio. Keep original audio backups. Offline page reload is not guaranteed.

YouTube and Spotify use official embedded players with separate controls. Full tracks depend on provider/account. Fade, automatic sequencing and offline caching apply only to native audio. No extraction or DRM bypass. Ensure event playback rights. Use licensed local audio for critical cues.

Initial version has not been browser-tested. Test every cue before live use.
