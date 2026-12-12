# assets

Public, provider-independent static assets: application icons, agent avatars, logos, banners, backgrounds, notification sounds and similar files that are safe to distribute. Nothing private belongs here (no credentials, infrastructure details, client work or unpublished personal content).

## Layout

Folders are added only when they hold files.

```
icons/<purpose>/<name>.png     e.g. icons/notification/truenas.png
licenses/                      license texts of upstream sources
NOTICE.md                      sources, licenses and trademark notices
```

Likely future folders: `avatars/`, `logos/`, `banners/`, `backgrounds/`, `sounds/`. Names are lowercase with hyphens, matching the upstream name where there is one.

### Notification icons

`icons/notification/` holds 512x512 transparent PNGs. The logo is scaled to fit within 336 px and centered, leaving an 88 px margin, so iOS rounded or circular masks do not clip it.

## Usage

Always link a tag, never `main`, so a URL never changes under you:

```
https://cdn.jsdelivr.net/gh/Vuldren/assets@v1.0.0/icons/notification/truenas.png
```

Example (Bark):

```
curl -X POST https://api.day.app/push -H 'Content-Type: application/json' \
  -d '{"device_key":"KEY","title":"Hi","body":"Hi","icon":"https://cdn.jsdelivr.net/gh/Vuldren/assets@v1.0.0/icons/notification/truenas.png"}'
```

To change or add an asset, commit it and create a new tag (`v1.1.0`); old tags and their URLs keep working.

## Licensing

See [NOTICE.md](NOTICE.md). Third-party logos stay the property of their owners.
