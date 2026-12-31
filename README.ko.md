# Chzzk for Home Assistant

[![Built with Claude Code](https://img.shields.io/badge/Built%20with%20Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/code)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![HACS](https://img.shields.io/badge/HACS-Default-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/saya6k)

[치지직(Chzzk)](https://chzzk.naver.com) 스트리밍 채널을 Home Assistant에 노출하는 커스텀 통합으로, 공식 Twitch 통합과 동일한 모델로 설계됐습니다. 추가로 **LLM API**를 제공하여 대화 에이전트(OpenAI, Anthropic, Google Generative AI, Ollama 등)가 "X 지금 방송해?" 같은 질문에 도구 호출로 답할 수 있으며, 시각적 피드백은 [`voice-satellite-card-integration`](https://github.com/jxlarrea/voice-satellite-card-integration)으로 렌더링됩니다.

**Home Assistant 2026.10.0b0 이상**이 필요합니다.

## 엔티티 (채널당)

| 엔티티 | 타입 | 비고 |
| --- | --- | --- |
| Streaming | binary_sensor | 방송 중이면 `on`, `entity_picture` = 라이브 썸네일 / 아바타 |
| Title | sensor | 현재 방송 제목 |
| Category | sensor | `liveCategoryValue` (게임 / 토크 등) |
| Viewers | sensor | `concurrentUserCount`, `state_class: measurement` |
| Started at | sensor | `openDate`, `device_class: timestamp` |
| Followers | sensor | 채널 팔로워 수 |

## 엔티티 (카테고리당)

통합의 **구성** 메뉴에서 **카테고리 추가**를 선택하고 카테고리 URL(`chzzk.naver.com/category/GAME/League_of_Legends`)이나 type/id(`GAME/League_of_Legends`)를 입력합니다. 카테고리마다 별도 디바이스가 생성되며 5분마다 갱신됩니다.

| 엔티티 | 타입 | 비고 |
| --- | --- | --- |
| Live channels | sensor | `openLiveCount`, `state_class: measurement`; `channels` 속성에 시청자 상위 5개 방송(`channel_id`, `channel_name`, `title`, `viewers`)이 포함되며 기록되지 않습니다 |
| Viewers | sensor | 카테고리 전체 `concurrentUserCount` 합계, `state_class: measurement` |

## 미디어 소스

구성된 채널이 **미디어 → Chzzk** 아래에 표시됩니다. 채널을 열면 방송 중일 때 맨 위에 라이브(🔴 LIVE — HLS)가, 그 아래 최신 동영상(다시보기·업로드) 20개(MP4, 인코딩 중인 다시보기는 HLS)가 나열됩니다. 모두 이를 지원하는 미디어 플레이어(Chromecast, VLC, 브라우저 등)에서 재생할 수 있습니다. 자동화에서는 다음과 같이 사용합니다:

```yaml
action: media_player.play_media
target:
  entity_id: media_player.living_room_tv
data:
  media_content_id: media-source://chzzk/live/<channel_id>
  media_content_type: channel
```

미디어 ID는 chzzk.naver.com URL과 동일한 형태입니다: `chzzk.naver.com/live/<channel_id>` → `media-source://chzzk/live/<channel_id>`, `chzzk.naver.com/video/<video_no>` → `media-source://chzzk/video/<video_no>` (`media_content_type: video`). 구성하지 않은 채널이나 동영상도 재생할 수 있습니다.

재생 URL은 재생 시점에 Chzzk에서 받아오므로 항상 새로 서명된 주소가 사용됩니다. 성인 전용 채널과 동영상은 로그인 쿠키가 필요합니다.

## LLM API

설치 후 **설정 → 음성 비서 → [에이전트] → 선택된 LLM API**에 **"Chzzk"** 항목이 표시됩니다. 활성화하면 두 도구가 노출됩니다:

- `chzzk__list_channels()` — 구성된 모든 채널
- `chzzk__channel_status(channel)` — 표시명 또는 32자 hex ID로 단일 채널 조회

도구 결과는 `llm.ToolResult`를 사용하며, `data`는 [`voice-satellite-card-llm-tools`](https://github.com/jxlarrea/voice-satellite-card-llm-tools)의 컨벤션을 따릅니다: `source`, `auto_display`, `instruction`, `results[]` (각 항목에 `image_url` / `thumbnail_url` / `title` / `source_url` 포함). 매칭되는 satellite Lovelace 카드가 이미지 그리드를 자동으로 렌더링하며, LLM은 항목별 부가 필드(`is_streaming`, `stream_title`, `category`, `viewer_count` 등)로 설명합니다.

<!-- ha-marketplace:exclude-start -->
## 설치

### HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=saya6k&repository=ha-chzzk&category=integration)

1. **HACS** → **Chzzk** 검색
2. 설치 후 Home Assistant 재시작

### 수동 설치

`custom_components/chzzk/`를 Home Assistant config의 `custom_components/` 디렉터리에 복사하고 재시작합니다.
<!-- ha-marketplace:exclude-end -->

## 설정

1. **설정 → 기기 및 서비스 → 통합 추가 → Chzzk**
2. 채널 URL(`https://chzzk.naver.com/<channel_id>`) 또는 32자 채널 ID를 붙여넣습니다.
3. (선택) 다음 화면에서 chzzk.naver.com의 `NID_AUT`와 `NID_SES` 쿠키를 붙여넣습니다 — 성인 전용 채널이나 향후 인증 기능에만 필요하며, 비워두면 건너뜁니다.

## 동작 원리

두 개의 Chzzk 엔드포인트를 **다른 주기**로 폴링하여 세션당 호출 비율을 낮게 유지합니다(지속적인 트래픽 시 Chzzk가 NID 쿠키를 무효화한 사례가 있습니다):

```
# 60초마다 — 분 단위 상태: 라이브 플래그, 시청자 수, 제목, 썸네일 URL
GET https://api.chzzk.naver.com/polling/v2/channels/<channel_id>/live-status

# 10분마다 — 천천히 바뀌는 메타데이터: 채널명, 아바타, 팔로워 수
GET https://api.chzzk.naver.com/service/v1/channels/<channel_id>
```

결과적으로 **채널당 분당 ~1.1회의 API 호출**이 발생하며, 단순한 "양쪽 모두 30초마다" 패턴 대비 약 72% 감소합니다. 썸네일 이미지 자체(`livecloud-thumb.akamaized.net/.../snapshot_720.jpg`)는 NID 쿠키를 읽지 않는 Chzzk CDN에서 제공되므로, 브라우저나 Glance 위젯이 몇 번 다시 그리든 레이트 리밋과는 무관합니다.

쿠키를 입력한 경우, 모든 API 요청에 `Cookie: NID_AUT=...; NID_SES=...` 헤더로 전송됩니다. 만료 시 통합의 **구성** 옵션에서 쿠키를 갱신하세요.

## 왜 Naver OAuth가 아닌 쿠키인가

Chzzk의 내부 API는 OAuth 액세스 토큰이 아닌 세션 쿠키로 인증합니다. Naver Application Credentials가 있어도 토큰을 Chzzk 세션으로 교환할 수 없기 때문에 쿠키 방식을 사용합니다.

## Glance 위젯

이 통합은 구성된 모든 채널을 집계하는 인증된 REST 엔드포인트를 노출합니다 — URL을 [Glance](https://github.com/glanceapp/glance) `custom-api` 위젯에 넣으면 Glance가 Chzzk의 비공개 API와 직접 통신하지 않고도 대시보드 타일을 구성할 수 있습니다.

```
GET http://homeassistant.local:8123/api/chzzk/channels
Authorization: Bearer <Home Assistant long-lived access token>
```

응답 (축약):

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

### Glance YAML 예시

**HA 프로필 → 보안 → 토큰 만들기**에서 장기 액세스 토큰(long-lived access token)을 생성하여 Glance 환경(예: `docker-compose.yml`)에 `HA_TOKEN`으로 저장한 뒤 위젯에서 참조합니다:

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

JSON에 원시 숫자와 썸네일 URL이 그대로 노출되므로 이미지 그리드, 차트, 색상 규칙 등 Glance의 `custom-api` 템플릿이 지원하는 모든 기능을 사용할 수 있습니다.

## 제한사항

- 비공개 API를 사용하므로 엔드포인트, 필드, 레이트 리밋이 예고 없이 변경될 수 있습니다.
- 성인 전용(18+) 채널은 로그인이 필요하므로 선택적 인증 단계에서 쿠키를 제공하세요.
- Twitch 통합의 *Clips* 및 *Subscribers* 기능에 해당하는 Chzzk 기능은 없습니다.

## 라이선스

Apache 2.0.
