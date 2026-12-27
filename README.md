# Chzzk for Home Assistant

[![Built with Claude Code](https://img.shields.io/badge/Built%20with%20Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/code)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![HACS](https://img.shields.io/badge/HACS-Default-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/saya6k)

A custom integration that surfaces [Chzzk (치지직)](https://chzzk.naver.com) streaming channels in Home Assistant, modelled on the official Twitch integration. Bonus: an **LLM API** that lets conversation agents (OpenAI, Anthropic, Google Generative AI, Ollama, …) answer "is X streaming?" by calling tools, with visual feedback rendered by [`voice-satellite-card-integration`](https://github.com/jxlarrea/voice-satellite-card-integration).

Requires **Home Assistant 2026.10.0b0 or later**.

## Entities (per channel)

| Entity | Type | Notes |
| --- | --- | --- |
| Streaming | binary_sensor | `on` while the channel is live, `entity_picture` = live thumbnail / avatar |
| Title | sensor | Current broadcast title |
| Category | sensor | `liveCategoryValue` (game / talk / etc.) |
| Viewers | sensor | `concurrentUserCount`, `state_class: measurement` |
| Started at | sensor | `openDate`, `device_class: timestamp` |
| Followers | sensor | Channel follower count |

## Entities (per category)

Add a category from the integration's **Configure** menu (**Add a category**) with its URL (`chzzk.naver.com/category/GAME/League_of_Legends`) or type/id (`GAME/League_of_Legends`). Each category becomes its own device, polled every 5 minutes.

| Entity | Type | Notes |
| --- | --- | --- |
| Live channels | sensor | `openLiveCount`, `state_class: measurement`; attribute `channels` lists the 5 most-watched streams (`channel_id`, `channel_name`, `title`, `viewers`) and isn't recorded |
| Viewers | sensor | `concurrentUserCount` summed over the category, `state_class: measurement` |

## Media source

Configured channels appear under **Media → Chzzk**. Open a channel to find its live stream (🔴 LIVE, on top while on air — HLS) followed by its 20 latest videos (replays and uploads — MP4, or HLS while a replay is still being encoded). Both play on any media player that handles them (Chromecast, VLC, browser, …). From an automation:

```yaml
action: media_player.play_media
target:
  entity_id: media_player.living_room_tv
data:
  media_content_id: media-source://chzzk/live/<channel_id>
  media_content_type: channel
```

Media ids mirror chzzk.naver.com URLs: `chzzk.naver.com/live/<channel_id>` → `media-source://chzzk/live/<channel_id>`, `chzzk.naver.com/video/<video_no>` → `media-source://chzzk/video/<video_no>` (with `media_content_type: video`). Any channel or video works here, not only configured ones.

The web address also works as is: `media-source://chzzk/https://chzzk.naver.com/live/<channel_id>`.

On Kodi, live streams need the [Chzzk add-on for Kodi](https://github.com/saya6k/kodi-extras) (`plugin.video.chzzk` 0.8.3 or later) installed, because Kodi's own player cannot open them. They play without the broadcast title and chat.

Playback URLs are fetched from Chzzk when playback starts, so they're always freshly signed. Adult-only channels and videos need the login cookies.

## LLM API

Once installed, an **"Chzzk"** entry shows up under **Settings → Voice assistants → [agent] → Selected LLM APIs**. Enable it to expose two tools:

- `chzzk__list_channels()` — every configured channel
- `chzzk__channel_status(channel)` — single channel by display name or 32-hex id

Tool results use `llm.ToolResult`; its `data` preserves the convention used by [`voice-satellite-card-llm-tools`](https://github.com/jxlarrea/voice-satellite-card-llm-tools): `source`, `auto_display`, `instruction`, `results[]` with each item carrying `image_url` / `thumbnail_url` / `title` / `source_url`. The matching satellite Lovelace card auto-renders an image grid; the LLM uses the extra per-item fields (`is_streaming`, `stream_title`, `category`, `viewer_count`, …) to narrate.

<!-- ha-marketplace:exclude-start -->
## Install

### HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=saya6k&repository=ha-chzzk&category=integration)

1. **HACS** → search for **Chzzk**
2. Install it, restart Home Assistant

### Manual

Copy `custom_components/chzzk/` into your Home Assistant config's `custom_components/` directory and restart.
<!-- ha-marketplace:exclude-end -->

## Setup

1. **Settings → Devices & Services → Add Integration → Chzzk**
2. Paste the channel URL (`https://chzzk.naver.com/<channel_id>`) or the 32-char channel ID
3. (Optional) On the next screen, paste `NID_AUT` and `NID_SES` cookies from chzzk.naver.com — only needed for adult-only channels or future authenticated features. Leave blank to skip.

## How it works

Two Chzzk endpoints, polled on **different cadences** to keep the per-session call rate low (Chzzk has been known to revoke NID cookies under sustained traffic):

```
# every 60 s  — minute-to-minute state: live flag, viewers, title, thumbnail URL
GET https://api.chzzk.naver.com/polling/v2/channels/<channel_id>/live-status

# every 10 min — slow-changing metadata: channel name, avatar, follower count
GET https://api.chzzk.naver.com/service/v1/channels/<channel_id>
```

That works out to **~1.1 API calls per channel per minute** — about a 72 % drop versus the naive "both endpoints every 30 s" pattern. Thumbnail images themselves (`livecloud-thumb.akamaized.net/.../snapshot_720.jpg`) come from Chzzk's CDN, which doesn't read NID cookies, so however many times your browser or Glance widget redraws them is irrelevant for rate-limiting purposes.

If you supplied cookies, they're sent as the `Cookie: NID_AUT=...; NID_SES=...` header on every API request. Refresh the cookies via the integration's **Configure** options when they expire.

## Why cookies and not Naver OAuth

Chzzk's internal APIs authenticate via session cookies, not OAuth access tokens. Even with Naver Application Credentials, the token can't be exchanged for a Chzzk session — so cookies it is.

## Glance widget

The integration exposes an authenticated REST endpoint that aggregates every configured channel — drop the URL into a [Glance](https://github.com/glanceapp/glance) `custom-api` widget and you get a dashboard tile without Glance having to talk to Chzzk's undocumented API directly.

```
GET http://homeassistant.local:8123/api/chzzk/channels
Authorization: Bearer <Home Assistant long-lived access token>
```

Response (abridged):

```json
{
  "count": 2,
  "live_count": 1,
  "channels": [
    {
      "channel_id": "abc...",
      "name": "홍길동",
      "is_live": true,
      "title": "오늘은 발로란트",
      "category": "발로란트",
      "viewers": 1234,
      "started_at": "2026-05-19T17:12:18+00:00",
      "channel_url": "https://chzzk.naver.com/abc...",
      "live_url": "https://chzzk.naver.com/live/abc...",
      "avatar_url": "https://...",
      "live_thumbnail_url": "https://...",
      "follower_count": 5678,
      "available": true
    }
  ]
}
```

### Glance YAML example

Create a long-lived access token under **HA profile → Security → Create token**, store it as `HA_TOKEN` in Glance's environment (e.g. in `docker-compose.yml`), and reference it from the widget:

```yaml
- type: custom-api
  title: Chzzk
  cache: 30s
  url: http://homeassistant.local:8123/api/chzzk/channels
  headers:
    Authorization: Bearer ${HA_TOKEN}
  template: |
    <ul class="list list-gap-10 collapsible-container">
      {{ range .JSON.Array "channels" }}
        <li>
          <a class="size-h4 color-primary-if-not-visited"
             href='{{ if .Bool "is_live" }}{{ .String "live_url" }}{{ else }}{{ .String "channel_url" }}{{ end }}'
             target="_blank">
            {{ .String "name" }}
            {{ if .Bool "is_live" }}<span class="color-positive">● LIVE</span>{{ else }}<span class="color-base-muted">offline</span>{{ end }}
          </a>
          {{ if .Bool "is_live" }}
            <div class="size-h6 color-base">{{ .String "title" }}</div>
            <div class="size-h6 color-base-muted">
              {{ .String "category" }} · {{ .Int "viewers" | formatNumber }} viewers
            </div>
          {{ end }}
        </li>
      {{ end }}
    </ul>
```

Anything Glance's `custom-api` template supports works — image grid, charts, color rules — because the JSON exposes the raw numbers and thumbnail URLs.

## Limitations

- The API is undocumented. Endpoints, fields, or rate limits may change without notice.
- Adult-only channels (18+) require login; provide cookies in the optional auth step.
- The Twitch integration's *Clips* and *Subscribers* features have no Chzzk equivalent.

## License

Apache 2.0.
