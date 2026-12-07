# Spicy Umbrel App Store

A personal [umbrelOS](https://umbrel.com) community app store.

## Add it to your Umbrel

1. Open the **App Store** on your Umbrel.
2. Click the **⋯** menu (top right) → **Community App Stores**.
3. Paste `https://github.com/spicybackend/umbrel-apps` and click **Add**.
4. Open **Spicy App Store** and install an app.

## Apps

| App | Folder | Image |
|---|---|---|
| SearXNG RAMA — private metasearch with custom themes | `spicy-searxng-rama` | `ghcr.io/spicybackend/searxng-rama` (built from [spicybackend/searxng-RAMA](https://github.com/spicybackend/searxng-RAMA)) |

## Adding an app

- Folder name and app `id` must start with `spicy-`.
- Each app has `umbrel-app.yml` (listing) and `docker-compose.yml` (services).
- In `docker-compose.yml`, `app_proxy` points at `<app-id>_<service>_1` and the container port.
- Use prebuilt multi-arch images (amd64 + arm64), pinned as `tag@sha256:digest`.
- Keep persistent data under `${APP_DATA_DIR}`.
