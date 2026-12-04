# Thiết kế Cơ sở dữ liệu (Supabase) & API Contract — Speak AI

## 1. Database Schema (PostgreSQL / Supabase)

```sql
-- 1. Bảng Profiles (mở rộng từ auth.users của Supabase)
CREATE TABLE public.profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  level TEXT DEFAULT 'A0' CHECK (level IN ('A0', 'A1', 'A2', 'B1')),
  streak_days INT DEFAULT 0,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. Bảng Conversation Sessions
CREATE TABLE public.conversation_sessions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE,
  scenario_id TEXT NOT NULL,
  interaction_mode TEXT DEFAULT 'tap_to_talk' CHECK (interaction_mode IN ('tap_to_talk', 'hands_free', 'realtime_call')),
  call_summary JSONB DEFAULT NULL, -- Lưu tổng kết lỗi sai & từ vựng nổi bật sau khi kết thúc cuộc gọi (UC08)
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. Bảng Messages
CREATE TABLE public.messages (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  session_id UUID REFERENCES public.conversation_sessions(id) ON DELETE CASCADE NOT NULL,
  sender TEXT NOT NULL CHECK (sender IN ('user', 'ai')),
  text_en TEXT NOT NULL,
  text_vi TEXT,
  feedback_vi TEXT,
  suggestions JSONB DEFAULT '[]'::jsonb,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 4. Bảng Vocabulary (Sổ từ vựng cá nhân)
CREATE TABLE public.vocabulary_items (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES public.profiles(id) ON DELETE CASCADE NOT NULL,
  phrase_en TEXT NOT NULL,
  meaning_vi TEXT NOT NULL,
  saved_at TIMESTAMPTZ DEFAULT NOW()
);

-- Bật Row Level Security (RLS) cơ bản
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.conversation_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.vocabulary_items ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users manage own profile" ON public.profiles
  FOR ALL USING (auth.uid() = id);

CREATE POLICY "Users manage own sessions" ON public.conversation_sessions
  FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "Users manage own messages" ON public.messages
  FOR ALL USING (
    session_id IN (SELECT id FROM public.conversation_sessions WHERE user_id = auth.uid())
  );

CREATE POLICY "Users manage own vocabulary" ON public.vocabulary_items
  FOR ALL USING (auth.uid() = user_id);
```

## 2. API Contract: POST /api/chat

### Request (`multipart/form-data`)

* `sessionId`:`string` (UUID của phiên chat)
* `scenarioId`:`string` (VD:`coffee_shop`,`greeting`)
* `level`:`string` (A0 | A1 | A2 | B1) `(ghi chú dùng chung cho tap_to_talk và hands_free)`
* `audio`:`File` (Blob `audio/webm` hoặc `audio/mp4`, optional nếu gửi text)
* `text`:`string` (Optional — dùng khi người dùng gõ chữ dự phòng)

### Response (`200 OK — application/json`)

```JSON
{
  "userTranscript": "Tôi muốn một ly cà phê sữa đá",
  "replyEn": "Sure! One iced milk coffee coming right up. Anything else?",
  "replyVi": "Chắc chắn rồi! Một ly cà phê sữa đá có ngay. Bạn cần gì nữa không?",
  "feedbackVi": "Lần sau bạn có thể nói bằng tiếng Anh là: 'I would like an iced milk coffee, please.' nhé!",
  "suggestions": [
    { "en": "No, that's all. Thank you!", "vi": "Không, thế thôi. Cảm ơn bạn!" },
    { "en": "How much is it?", "vi": "Bao nhiêu tiền vậy?" }
  ],
  "audioBase64": "UklGRiQAAABXQVZFZm10IBAAAAABAAEA..."
}
```



## 2.2. API Contract: `POST /api/live-token` (Chế độ Gọi điện Realtime)

- **Mục đích:** Vì Vercel Serverless không giữ kết nối WebSocket kéo dài, Server gọi `LiveTokenService` (dùng `GEMINI_API_KEY`) để xin một **Ephemeral Token** ngắn hạn (hết hạn sau 5 phút) trả về cho `RealtimeCallClient` kết nối trực tiếp tới Gemini Live API.

### Request (`application/json`)

```json
{
  "sessionId": "550e8400-e29b-41d4-a716-446655440000",
  "scenarioId": "coffee_shop",
  "level": "A2"
}
```

### Response (`200 OK — application/json`)

```JSON
{
  "token": "auth_tokens/ephemeral_xxx...",
  "expiresAt": "2026-12-04T08:05:00Z",
  "systemPrompt": "You are a friendly barista..."
}
```

### Lưu lịch sử sau khi kết thúc cuộc gọi

Khi người dùng bấm cúp máy ở chế độ `realtime_call`, `RealtimeCallClient` gửi mảng transcript cuộc gọi lên Server để:

1. Lưu các lượt hội thoại vào bảng `messages`.
2. Gọi `AIBrainService` (`gemini-4-hydrogen`) tổng hợp nhanh lỗi sai và từ vựng nổi bật, lưu vào cột `conversation_sessions.call_summary`.

## 3. JSON Schema cho AIBrainService (gemini-4-hydrogen)

Sử dụng tính năng `responseSchema` của Gemini API để ép model luôn trả về đúng cấu trúc:

```JSON
{
  "type": "OBJECT",
  "properties": {
    "userTranscript": {
      "type": "STRING",
      "description": "Chép lại chính xác những gì người dùng vừa nói (tiếng Anh hoặc tiếng Việt)."
    },
    "replyEn": {
      "type": "STRING",
      "description": "Câu trả lời tiếp nối hội thoại bằng tiếng Anh (ngắn gọn, tối đa 15 từ cho trình độ A0)."
    },
    "replyVi": {
      "type": "STRING",
      "description": "Bản dịch tiếng Việt tự nhiên của replyEn."
    },
    "feedbackVi": {
      "type": "STRING",
      "description": "Nhận xét nhẹ nhàng bằng tiếng Việt. Nếu người dùng nói tiếng Việt, hãy chỉ họ cách nói câu đó bằng tiếng Anh."
    },
    "suggestions": {
      "type": "ARRAY",
      "items": {
        "type": "OBJECT",
        "properties": {
          "en": { "type": "STRING" },
          "vi": { "type": "STRING" }
        },
        "required": ["en", "vi"]
      },
      "description": "2 đến 3 câu trả lời mẫu cực ngắn để người dùng đọc theo ở lượt tiếp theo."
    }
  },
  "required": ["userTranscript", "replyEn", "replyVi", "feedbackVi", "suggestions"]
}
```


## 4. System Prompt mẫu

### 4.1. Chế độ Bấm nói & Rảnh tay (`tap_to_talk` / `hands_free` — Trình độ A0)

```text
Bạn là một gia sư tiếng Anh thân thiện, kiên nhẫn, chuyên dạy người mới bắt đầu hoàn toàn (trình độ A0).
Ngữ cảnh hiện tại: {{scenario_description}}.

Quy tắc bắt buộc:
1. Luôn trả lời ngắn gọn (tối đa 1–2 câu đơn giản, từ vựng phổ thông) trong `replyEn` để duy trì cuộc hội thoại tự nhiên.
2. Nếu người dùng nói bằng tiếng Việt hoặc nói tiếng Anh sai ngữ pháp/phát âm, KHÔNG chê bai. Hãy hiểu ý họ để trả lời tiếp trong `replyEn`, đồng thời hướng dẫn nhẹ nhàng cách nói đúng bằng tiếng Anh trong `feedbackVi`.
3. Luôn cung cấp 2–3 câu gợi ý cực dễ đọc trong `suggestions` để người dùng có thể nhìn và đọc theo ngay lập tức.
4. Trả về đúng định dạng JSON đã quy định.
```

### 4.2. Chế độ Gọi điện thời gian thực (`realtime_call` — Trình độ A2/B1)

You are a friendly, natural English conversation partner having a live voice call with a learner (level {{level}}).
Current scenario: {{scenario_description}}.

Rules:

1. Speak naturally and concisely (1–3 sentences per turn) like a real phone call. Do NOT output JSON or markdown.
2. Keep the conversation flowing smoothly. If the user pauses briefly to think, stay patient.
3. If the user makes minor grammar mistakes, do not interrupt the flow to lecture them—just respond naturally using the correct phrasing implicitly.
4. If the user gets stuck and speaks Vietnamese, briefly help them with the English phrase and continue the conversation in English.
