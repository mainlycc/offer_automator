# OfferAutomator AI - Next.js

Aplikacja do automatyzacji odpowiedzi na oferty pracy i zlecenia z wykorzystaniem AI SDK.

## Funkcje

- **Klasyfikacja leadów** - automatyczne rozpoznawanie typu ogłoszenia (rekrutacja/zlecenie)
- **Ekstrakcja danych** - wyciąganie strukturalnych danych z ogłoszeń
- **Generowanie odpowiedzi** - tworzenie dwóch wariantów odpowiedzi (A & B)
- **Wsparcie wielu providerów AI** - Gemini, OpenAI, DeepSeek
- **Wysyłka e-mail** - integracja SMTP
- **Telegram** - import leadów z Telegrama
- **Załączniki** - zarządzanie stałymi załącznikami (CV, portfolio)

## Technologie

- **Next.js 16** - App Router
- **AI SDK** - `generateText`, `Output.object()`, structured output
- **Tailwind CSS 4** - stylowanie
- **TypeScript** - typowanie
- **Zod** - walidacja schematów

## Uruchomienie

1. Skopiuj plik `.env.local.example` do `.env.local`:
   ```bash
   cp .env.local.example .env.local
   ```

2. Uzupełnij klucze API w `.env.local`:
   ```env
   GEMINI_API_KEY=twoj_klucz_gemini
   DEEPSEEK_API_KEY=twoj_klucz_deepseek  # opcjonalne
   OPENAI_API_KEY=twoj_klucz_openai       # opcjonalne

   # SMTP (dla wysyłki emaili)
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=twoj_email@gmail.com
   SMTP_PASS=haslo_aplikacji
   SMTP_FROM=twoj_email@gmail.com
   ```

3. Zainstaluj zależności:
   ```bash
   pnpm install
   ```

4. Uruchom serwer deweloperski:
   ```bash
   pnpm dev
   ```

5. Otwórz http://localhost:3000

## Struktura projektu

```
src/
├── app/
│   ├── api/
│   │   ├── ai/
│   │   │   ├── classify/route.ts   # Klasyfikacja leadów
│   │   │   ├── parse/route.ts      # Ekstrakcja danych
│   │   │   └── generate/route.ts   # Generowanie odpowiedzi
│   │   ├── email/route.ts          # Wysyłka SMTP
│   │   └── telegram/route.ts       # API Telegram
│   ├── layout.tsx
│   ├── page.tsx                    # Główna strona aplikacji
│   └── globals.css
├── components/
│   ├── Layout.tsx
│   ├── Dashboard.tsx
│   ├── LeadDetails.tsx
│   ├── Generator.tsx
│   ├── Settings.tsx
│   ├── TelegramFeed.tsx
│   ├── SentMessages.tsx
│   ├── PromptsConfig.tsx
│   ├── TemplatesConfig.tsx
│   └── GlobalAttachments.tsx
└── lib/
    ├── ai/
    │   ├── providers.ts            # Konfiguracja providerów AI
    │   └── schemas.ts              # Zod schemas
    ├── types.ts                    # TypeScript types
    ├── constants.ts                # Stałe i ustawienia domyślne
    └── storage.ts                  # localStorage helpers
```

## API Endpoints

| Endpoint | Metoda | Opis |
|----------|--------|------|
| `/api/ai/classify` | POST | Klasyfikacja leada (rekrutacja/zlecenie) |
| `/api/ai/parse` | POST | Ekstrakcja danych z ogłoszenia |
| `/api/ai/generate` | POST | Generowanie dwóch wariantów odpowiedzi |
| `/api/email` | POST | Wysyłka e-mail przez SMTP |
| `/api/telegram` | POST | Pobieranie wiadomości z Telegrama |

## AI SDK

Aplikacja wykorzystuje AI SDK do generowania structured output:

```typescript
import { generateText, Output } from 'ai';

const result = await generateText({
  model: getModel('gemini-2.0-flash'),
  output: Output.object({
    schema: classificationSchema,
  }),
  prompt: text,
});
```

## Deployment

Deploy na Vercel:

```bash
pnpm build
vercel deploy
```

## Licencja

MIT
