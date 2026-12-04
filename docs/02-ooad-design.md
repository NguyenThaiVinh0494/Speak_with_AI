# Thiết kế Hệ thống Hướng Đối tượng (OOAD)

## 1. Biểu đồ lớp (Class Diagram)

Hệ thống tách biệt tầng **Entity** (mô hình dữ liệu) và tầng **Service** (xử lý nghiệp vụ) để dễ bảo trì và thay thế model AI khi cần.

```mermaid
classDiagram
    %% Entity Classes
    class User {
        +UUID id
        +String email
        +String level
        +Int streakDays
        +updateLevel(newLevel: String)
    }

    class Scenario {
        +String id
        +String title
        +String description
        +String targetLevel
        +String systemPrompt
    }

    class ConversationSession {
        +UUID id
        +UUID userId
        +String scenarioId
        +String interactionMode
        +DateTime createdAt
        +addMessage(msg: Message)
        +switchMode(mode: String)
        +getHistory(): List~Message~
    }

    class Message {
        +UUID id
        +String sender
        +String textEn
        +String textVi
        +String feedbackVi
        +List~Suggestion~ suggestions
        +String audioBase64
        +DateTime timestamp
    }

    class Suggestion {
        +String textEn
        +String textVi
    }

    class VocabularyItem {
        +UUID id
        +UUID userId
        +String phraseEn
        +String meaningVi
        +DateTime savedAt
    }

    %% Server Service Classes
    class ChatOrchestrator {
        -AIBrainService aiService
        -TTSService ttsService
        -SessionRepository repo
        +handleUserTurn(sessionId, audioBlob, textInput): TurnResponse
    }

    class AIBrainService {
        -String modelName = "gemini-4-hydrogen"
        +generateReply(audioOrText, history, scenario): AIJsonResponse
    }

    class TTSService {
        -String modelName = "gemini-3.8-flash-lite-tts"
        +synthesizeSpeech(textEn: String): String
    }

    %% [MỚI] Server Service cấp token cho chế độ Gọi điện
    class LiveTokenService {
        -Int ttlSeconds = 300
        +createEphemeralToken(scenarioId: String, level: String): LiveTokenResponse
    }

    %% Client Service Classes
    class AudioRecorderClient {
        -MediaRecorder recorder
        -HTMLAudioElement player
        +startRecording(): Promise~void~
        +stopRecording(): Promise~Blob~
        +playAudio(base64: String, speed: Float): Promise~void~
        +stopAudio(): void
    }

    %% [MỚI] Client Service cho chế độ Rảnh tay (VAD)
    class VADDetector {
        -AudioContext audioCtx
        -AnalyserNode analyser
        -Int silenceThresholdMs = 2000
        +startListening(onSpeechStart, onSpeechEnd): void
        +stopListening(): void
    }

    %% [MỚI] Client Service cho chế độ Gọi điện thời gian thực
    class RealtimeCallClient {
        -WebSocket ws
        -AudioWorkletNode micProcessor
        -Int callDurationSec
        +connect(ephemeralToken: String, systemPrompt: String): Promise~void~
        +interruptAI(): void
        +endCall(): Promise~void~
        +getTranscript(): List~Message~
    }

    %% Relationships
    User "1" --> "0..*" ConversationSession : owns
    User "1" --> "0..*" VocabularyItem : saves
    Scenario "1" --> "0..*" ConversationSession : defines
    ConversationSession "1" *-- "1..*" Message : contains
    Message "1" *-- "0..3" Suggestion : includes

    ChatOrchestrator --> AIBrainService : uses
    ChatOrchestrator --> TTSService : uses
    ChatOrchestrator --> ConversationSession : updates

    %% [MỚI] Quan hệ cho 2 chế độ mới
    AudioRecorderClient --> VADDetector : uses in hands_free
    RealtimeCallClient --> LiveTokenService : requests token
    RealtimeCallClient --> ConversationSession : saves call transcript
```

## 2. Biểu đồ tuần tự (Sequence Diagram — UC02)

```mermaid
sequenceDiagram

    actor Learner as Người học (PC/Mobile)

    participant UI as AudioRecorderClient (Frontend)

    participant API as ChatOrchestrator (/api/chat)

    participant AI as AIBrainService (gemini-4-hydrogen)

    participant TTS as TTSService (gemini-3.8-flash-lite-tts)

    participant DB as Supabase

    Learner->>UI: Bấm Micro & nói
    UI->>UI: Ghi âm (MediaRecorder -> Blob)
    Learner->>UI: Dừng nói
    UI->>API: POST /api/chat (FormData: audio, sessionId)

    API->>DB: Lấy 10 tin nhắn gần nhất & Scenario
    DB-->>API: history, systemPrompt

    API->>AI: Gửi Audio + History + SystemPrompt (Structured JSON)
    AI-->>API: JSON { user_transcript, reply_en, reply_vi, feedback_vi, suggestions[] }

    API->>TTS: Chuyển reply_en thành giọng nói
    TTS-->>API: audioBase64

    par Lưu DB & Phản hồi Client
        API->>DB: Insert tin nhắn User & AI vào bảng messages
    and
        API-->>UI: 200 OK (JSON + audioBase64)
    end

    UI->>Learner: Phát âm thanh (audioBase64)
    UI->>Learner: Render text EN, nút dịch VI, thẻ sửa lỗi & 3 gợi ý
```

## 3. Biểu đồ trạng thái (State Diagram — Quản lý Micro & Audio)

```mermaid
stateDiagram-v2
    [*] --> Idle : Vào phòng chat

    Idle --> Recording : Nhấn nút Micro
    Recording --> Processing : Dừng ghi âm (>= 0.5s)
    Recording --> Idle : Hủy hoặc quá ngắn (< 0.5s)

    Processing --> Speaking : Nhận JSON + Audio thành công
    Processing --> Error : Lỗi mạng / Timeout

    Speaking --> Idle : Phát xong hoặc bấm Dừng
    Speaking --> Recording : Bấm Micro ngắt lời AI

    Error --> Idle : Đóng thông báo / Thử lại
```

## 4. Ánh xạ cấu trúc thư mục Next.js (App Router)

src/
├── app/
│   ├── layout.tsx                  # Cấu hình PWA manifest, viewport mobile
│   ├── page.tsx                    # Màn hình chọn Scenario & Level (A0–B1)
│   ├── chat/[sessionId]/page.tsx   # Màn hình phòng luyện nói chính (hỗ trợ 3 chế độ)
│   └── api/
│       ├── chat/route.ts           # Endpoint nhận FormData, gọi ChatOrchestrator (tap_to_talk & hands_free)
│       └── live-token/route.ts     # [MỚI] Cấp Ephemeral Token ngắn hạn cho WebSocket (realtime_call)
├── domain/
│   └── entities/                   # Định nghĩa TypeScript Interfaces/Types
│       ├── User.ts
│       ├── Scenario.ts
│       ├── Message.ts
│       ├── VocabularyItem.ts       # [MỚI] Sổ từ vựng cá nhân (khớp Class Diagram)
│       └── ConversationSession.ts  # Cập nhật thêm interactionMode ('tap_to_talk' | 'hands_free' | 'realtime_call')
├── services/
│   ├── ai/
│   │   ├── AIBrainService.ts       # Gọi gemini-4-hydrogen (Structured Output)
│   │   ├── TTSService.ts           # Gọi gemini-3.8-flash-lite-tts
│   │   ├── ChatOrchestrator.ts     # Điều phối AI + TTS + Repository
│   │   └── LiveTokenService.ts     # [MỚI] Xin Ephemeral Token cho Gemini Live API
│   ├── repository/
│   │   └── SessionRepository.ts    # Truy vấn Supabase
│   └── client/
│       ├── AudioRecorderClient.ts  # Xử lý MediaRecorder & Audio Player đa nền tảng
│       ├── VADDetector.ts          # [MỚI] Phát hiện giọng nói & khoảng lặng (~2s) cho chế độ Rảnh tay
│       └── RealtimeCallClient.ts   # [MỚI] Quản lý WebSocket 2 chiều, luồng PCM & ngắt lời cho Gọi điện
└── components/
    └── chat/
        ├── ModeSwitcher.tsx        # [MỚI] Thanh chuyển 3 chế độ (Bấm nói | Rảnh tay | Gọi điện)
        ├── MessageBubble.tsx       # Hiển thị câu AI, nút dịch, nút nghe 0.75x/1x
        ├── SuggestionChips.tsx     # 2-3 gợi ý câu trả lời kèm nghĩa tiếng Việt
        ├── MicControlBar.tsx       # Nút Micro dưới đáy (State Machine cho Bấm nói & Rảnh tay)
        └── RealtimeCallView.tsx    # [MỚI] Giao diện màn hình gọi điện (sóng âm, đếm giờ, tắt mic, cúp máy)
