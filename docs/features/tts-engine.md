# Feature: TTS Engine (speechUtils.ts)

## Overview
OpenAI TTS API를 래핑하는 유틸리티 모듈.
모든 음성 출력은 이 모듈을 통해서만 이루어져야 한다.
컴포넌트에서 OpenAI SDK를 직접 호출하지 말 것. 사이트는 런타임에 TTS API를 호출하지 않는다(미리 생성한 MP3만 재생).

## Audio Resolution Pipeline (3-layer cache)

```
speak(text)
  │
  ├─1─ In-memory blob cache (Map<key, Blob>)  ← instant, current session
  │
  ├─2─ Static manifest (/audio/manifest.json)  ← CDN-served pre-generated MP3s
  │       key format: "{voice}|{model}|{text}"
  │
  └─3─ Per-book manifests (/audio/{bookId}/{bookId}.json)
           └─ 없으면 무음 (실시간 생성 없음 — 새 문구는 generate-audio.mjs에 추가 후 재생성)
```

## API

```typescript
// Core functions
speak(text: string, options?: SpeakOptions): Promise<void>
stopSpeaking(): void
pauseSpeaking(): void
resumeSpeaking(): void
isSpeaking(): boolean

// Pre-warming (fill blob cache before needed)
prewarm(texts: string[]): Promise<void>

// Voice preferences
setVoicePreferences(prefs: Partial<VoicePreferences>): void
getVoicePreferences(): VoicePreferences

// Types
interface SpeakOptions {
  priority?: 'high' | 'normal';   // high = cancel current speech immediately
  voice?: string;                  // overrides prefs.voice for this call
  model?: string;                  // overrides prefs.model for this call
}

interface VoicePreferences {
  voice: string;   // default: 'nova'
  model: string;   // default: 'tts-1'
}
```

## Supported Voices
`alloy`, `ash`, `coral`, `echo`, `fable`, `nova` (default), `onyx`, `sage`, `shimmer`

## Supported Models
| Model | Quality | Latency |
|-------|---------|---------|
| `tts-1` (default) | Standard | ~300ms |
| `tts-1-hd` | High definition | ~500ms |

## API Route: POST /api/tts (removed 2026-12-04)
유료 호출 방지를 위해 삭제. 되살리려면 git 기록에서 `src/app/api/tts/route.ts`를 복구.

## Audio Pre-Generation Script
`scripts/generate-audio.mjs` — run with `npm run generate-audio`
- Reads all books from `public/books/books.json`
- Fetches ch1 + ch2 content, splits into sentences (first 3000 chars)
- Calls OpenAI TTS and saves MP3s to `public/audio/`
- Updates `public/audio/manifest.json` with `voice|model|text → path` mappings
- Pre-warmed phrases include: library open, search focus, navigation cues

## Events
```typescript
TTS_STATE_EVENT  = 'barrierfree-web:tts-state-change'  // isSpeaking changed
TTS_BLOCKED_EVENT = 'barrierfree-web:tts-blocked'       // autoplay blocked by browser
```

## Implementation Notes
- `priority: 'high'` cancels in-flight audio (aborts fetch + pauses HTMLAudioElement) before starting new speech
- Blob URLs are revoked after playback to prevent memory leaks
- 30s safety timeout resolves the promise if audio events never fire
- Long book sentences should use `prewarm()` (called by BookReader on ±3 sentence window) rather than `speak()` to avoid latency at sentence boundaries
