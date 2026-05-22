# Plan: Add Anthropic Adapter to Multi-Agent Starter Kit

## Goal

Add Claude (Anthropic) as a first-class LLM provider alongside the existing OpenAI and Mistral
adapters, so users can select it per-request from both the API and the frontend UI.

---

## Files to Change

### 1. `apps/api/pyproject.toml`
Add `langchain-anthropic` as a dependency.

```diff
     "langchain-mistralai>=1.1.2",
+    "langchain-anthropic>=0.3.0",
```

---

### 2. `apps/api/src/api/config.py`
- Extend `LLMProvider` literal to include `"anthropic"`.
- Add `anthropic_api_key` and `anthropic_model` fields to `Settings`.

```diff
-LLMProvider = Literal["openai", "mistral"]
+LLMProvider = Literal["openai", "mistral", "anthropic"]

 class Settings(BaseSettings):
     ...
     mistral_model: str = "mistral-small-latest"
+
+    # ── Anthropic ─────────────────────────────────────────────────────────────
+    anthropic_api_key: str = ""
+    anthropic_model: str = "claude-sonnet-4-6"
```

---

### 3. `apps/api/src/api/agent/graph.py`
Add the Anthropic branch inside `build_llm()`.

```diff
     if resolved == "mistral":
         ...
         return ChatMistralAI(...)
+
+    if resolved == "anthropic":
+        if not settings.anthropic_api_key:
+            raise ValueError(
+                "ANTHROPIC_API_KEY is not configured. "
+                "Set it in your .env file to use the Anthropic provider."
+            )
+        from langchain_anthropic import ChatAnthropic
+
+        return ChatAnthropic(
+            model=settings.anthropic_model,
+            api_key=settings.anthropic_api_key,
+            streaming=True,
+        )

     raise ValueError(f"Unknown LLM provider: {resolved!r}")
```

---

### 4. `apps/api/src/api/routers/agent.py`
Update the `provider` field description in `ChatRequest` to mention `"anthropic"`.

```diff
-        "One of 'openai' or 'mistral'. "
+        "One of 'openai', 'mistral', or 'anthropic'. "
```

---

### 5. `.env.example`
Add Anthropic environment variable entries.

```diff
+# ─── Anthropic ───────────────────────────────────────────────────────────────
+ANTHROPIC_API_KEY=your_anthropic_api_key_here
+ANTHROPIC_MODEL=claude-sonnet-4-6

 # Default provider: update to 'anthropic' to use Claude by default
-LLM_PROVIDER=openai
+LLM_PROVIDER=openai   # 'openai' | 'mistral' | 'anthropic'
```

---

### 6. `apps/web/lib/types.ts`
Add `"anthropic"` to the `LLMProvider` type and its display label.

```diff
-export type LLMProvider = "openai" | "mistral"
+export type LLMProvider = "openai" | "mistral" | "anthropic"

 export const PROVIDER_LABELS: Record<LLMProvider, string> = {
   openai: "OpenAI",
   mistral: "Mistral",
+  anthropic: "Anthropic",
 }
```

---

### 7. `apps/web/components/chat/provider-selector.tsx`
Add the Anthropic icon entry to `PROVIDER_ICONS`.

```diff
 const PROVIDER_ICONS: Record<LLMProvider, string> = {
   openai: "⬛",
   mistral: "🟠",
+  anthropic: "🟣",
 }
```

---

## Change Summary

| File | Change |
|------|--------|
| `apps/api/pyproject.toml` | Add `langchain-anthropic>=0.3.0` dependency |
| `apps/api/src/api/config.py` | Extend `LLMProvider` type + add `anthropic_api_key` / `anthropic_model` settings |
| `apps/api/src/api/agent/graph.py` | Add Anthropic branch in `build_llm()` using `ChatAnthropic` |
| `apps/api/src/api/routers/agent.py` | Update provider field description string |
| `.env.example` | Add `ANTHROPIC_API_KEY` and `ANTHROPIC_MODEL` entries |
| `apps/web/lib/types.ts` | Add `"anthropic"` to `LLMProvider` type and `PROVIDER_LABELS` |
| `apps/web/components/chat/provider-selector.tsx` | Add Anthropic icon to `PROVIDER_ICONS` |

## Default Model

`claude-sonnet-4-6` — strong capability, good speed. Can be overridden via `ANTHROPIC_MODEL` in `.env`.

## Notes

- No changes needed to `graph.py`'s graph structure — `build_llm()` is the only LLM-aware layer.
- The `ChatAnthropic` class from `langchain-anthropic` is fully compatible with LangChain's
  `BaseChatModel` interface, so `bind_tools()` and streaming work out of the box.
- The frontend change is purely additive — the new provider appears in the dropdown automatically
  because `PROVIDER_LABELS` drives the list.