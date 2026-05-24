# Debug protocol

## Step 1 — classify before pasting
RUNTIME — crash / red screen / null error
BUILD   — compile fails in terminal
TYPE    — TypeScript underline
LOGIC   — wrong output, app still runs
API     — 4xx / 5xx from any endpoint
AUTH    — 401 / 403 / session error

## Step 2 — fill this template (not the whole file)
Error class: [from above]
File: [filename only]
Error: [exact message, 5 lines max]
Code: [the failing function, 30 lines max]
Expected: [one sentence]
Actual: [one sentence]
Tried: [list what you already tried]

## Step 3 — known errors

### React Native + Expo
Unable to resolve module X        → npx expo install X
Metro ENOENT / cache corrupt      → npx expo start --clear
null is not an object (X.Y)       → add optional chaining X?.Y
Text strings must be in <Text>    → wrap all string literals in <Text>
Invariant Violation: main not reg → check package.json main vs app.json
[Unhandled promise rejection]     → add try/catch or .catch()
Cannot read property navigate     → check NavigationContainer wraps app
EAS Build iOS signing error       → run eas credentials

### Expo Router
Route not found /X                → create app/X.tsx or fix router.push path
useRouter outside provider        → ensure app/_layout.tsx has <Stack>
Dynamic route not matching        → filename must be [param].tsx with brackets

### Supabase (any platform)
403 / RLS violation               → check Auth → Policies in Supabase dashboard
JWT expired                       → call supabase.auth.refreshSession() on mount
relation X does not exist         → check exact table name — case sensitive
permission denied for table X     → add CREATE POLICY for authenticated role
CORS error (web)                  → add domain in Supabase → Settings → API
Invalid API key                   → server ops need SUPABASE_SERVICE_ROLE_KEY
AuthSessionMissingError           → call getSession() before protected route

### Next.js
Hydration failed                  → wrap client code in useEffect or dynamic(ssr:false)
useRouter must be inside app      → add 'use client' to component
cookies() outside request scope   → only call in Server Components / Route Handlers
NEXT_PUBLIC_ var undefined        → rename env var with NEXT_PUBLIC_ prefix
API route 404                     → file must be app/api/[name]/route.ts
Module not found                  → npm install [package], check import spelling

### TypeScript
Type X not assignable to Y        → check function signature — fix types, avoid 'as'
Property X does not exist on Y    → check interface — may need optional chaining ?.
Object is possibly null           → add if (x) guard before use
Cannot find module @types/X       → npm install -D @types/X

### AI Agent / Claude API
429 Too Many Requests             → exponential backoff: wait 1s, 2s, 4s
Context length exceeded           → summarize old turns or truncate
Tool not found                    → validate tool names against registry
Invalid JSON in tool response     → wrap JSON.parse in try/catch with fallback
Function call loop                → add iteration counter, break after N
Anthropic overloaded_error        → retry after 30s

## Step 4 — fix loop
Attempt 2+: send NEW error only — never repaste the full file.
  "Still failing. New error: [2 lines]. Your fix changed [what]."

After 3 failed attempts: restate goal, not code.
  "I'm trying to [goal]. My approach was [approach]. Better way?"
