# 10 - AI-Assisted Development

> Claude Code, agenty AI i automatyzacja development

## Zawartość

1. [Claude Code Setup](./claude-code-setup.md) - Konfiguracja
2. [Subagents](./subagents.md) - Multi-agent workflows
3. [Prompts & Commands](./prompts-commands.md) - Skuteczne promptowanie
4. [Best Practices](./best-practices.md) - AI-assisted development

## Przegląd

Claude Code to CLI narzędzie od Anthropic, które umożliwia:
- Autonomiczne czytanie/pisanie plików
- Wykonywanie komend shell
- Wyszukiwanie w kodzie
- Wieloagentowe workflow (subagents)

## Subagenty w Claude Code

### Wbudowane subagenty

| Agent | Użycie |
|-------|--------|
| **Explore** | Szybkie przeszukiwanie codebase (read-only) |
| **Plan** | Research przed planowaniem |
| **General-purpose** | Złożone, wielokrokowe zadania |

### Przykład użycia subagentów

```
User: Zrefaktoruj moduł auth zgodnie z Clean Architecture

Claude Code:
1. Spawn Explore agent → analiza obecnej struktury
2. Spawn Plan agent → plan refaktoryzacji
3. Wykonaj zmiany sekwencyjnie
4. Spawn Explore agent → weryfikacja
```

### Własne subagenty

Można definiować własne subagenty poprzez:
- Skills (`.claude/skills/`)
- Slash commands (`.claude/commands/`)

## Konfiguracja projektu dla Claude Code

### .claude/settings.json

```json
{
  "permissions": {
    "allow_file_write": true,
    "allow_bash": true,
    "allow_mcp": true
  },
  "context": {
    "include_patterns": [
      "lib/**/*.dart",
      "test/**/*.dart",
      "pubspec.yaml",
      "docs/**/*.md"
    ],
    "exclude_patterns": [
      "**/*.g.dart",
      "**/*.freezed.dart",
      "build/**",
      ".dart_tool/**"
    ]
  }
}
```

### .claude/commands/flutter-feature.md

```markdown
# flutter-feature

Create a new Flutter feature following Clean Architecture.

## Arguments
- $FEATURE_NAME - Name of the feature (e.g., "tasks", "profile")

## Instructions

1. Create feature directory structure:
   ```
   lib/features/$FEATURE_NAME/
   ├── data/
   │   ├── datasources/
   │   ├── models/
   │   └── repositories/
   ├── domain/
   │   ├── entities/
   │   ├── repositories/
   │   └── usecases/
   └── presentation/
       ├── providers/
       ├── pages/
       └── widgets/
   ```

2. Create base files for each layer
3. Register in dependency injection
4. Add to routing if needed
```

### .claude/skills/flutter-developer.md

```markdown
# Flutter Developer Skill

You are an expert Flutter developer. When working on this codebase:

## Architecture
- Follow Clean Architecture (data/domain/presentation layers)
- Use Riverpod for state management
- Use go_router for navigation
- Use Dio + Retrofit for API calls

## Conventions
- Use freezed for models and states
- Use injectable for DI
- Follow very_good_analysis lint rules
- Write tests for new features

## File naming
- snake_case for files
- UpperCamelCase for classes
- lowerCamelCase for functions/variables

## When creating new features:
1. Start with domain layer (entities, repository contract)
2. Then data layer (models, datasources, repository impl)
3. Then presentation (providers, pages, widgets)
4. Add tests alongside implementation
```

## Prompt Engineering dla Flutter

### Skuteczne prompty

```
✅ Dobre:
"Stwórz TaskRepository implementujący wzorzec offline-first:
- Najpierw czytaj z lokalnej bazy (Drift)
- Synchronizuj z API w tle
- Użyj Either<Failure, Success> dla error handling
- Dodaj unit testy"

❌ Słabe:
"Zrób repository dla tasków"
```

### Struktura dobrego prompta

```
1. CONTEXT: W jakim projekcie pracujemy
2. TASK: Co dokładnie ma być zrobione
3. CONSTRAINTS: Jakie ograniczenia/wymagania
4. OUTPUT: Jaki format wyniku oczekujemy
5. EXAMPLES: Opcjonalnie - przykłady
```

## Best Practices

### 1. Dziel duże zadania

```
❌ "Zbuduj cały moduł autoryzacji"

✅ "Krok 1: Stwórz User entity i AuthRepository contract"
✅ "Krok 2: Zaimplementuj Firebase Auth datasource"
✅ "Krok 3: Stwórz AuthRepositoryImpl"
✅ "Krok 4: Dodaj AuthProvider z Riverpod"
✅ "Krok 5: Stwórz LoginPage"
```

### 2. Używaj kontekstu

```
"W kontekście naszej Clean Architecture (patrz docs/01-architecture/),
stwórz UseCase dla resetowania hasła."
```

### 3. Weryfikuj zmiany

```
Po każdej większej zmianie:
- "Uruchom flutter analyze"
- "Uruchom flutter test"
- "Sprawdź czy build się kompiluje"
```

### 4. Iteruj

```
1. Poproś o implementację
2. Przejrzyj kod
3. Poproś o poprawki/ulepszenia
4. Dodaj testy
5. Zrefaktoruj jeśli potrzeba
```

## Claude Agent SDK

Dla zaawansowanych use cases można użyć Claude Agent SDK:

```python
# Python SDK example
from anthropic import Agent

agent = Agent(
    model="claude-opus-4-5-20251101",
    tools=[
        FileReadTool(),
        FileWriteTool(),
        BashTool(),
        GlobTool(),
    ]
)

result = await agent.run(
    "Create a new Flutter feature for user settings"
)
```

## Workflow: Feature Development

```
┌──────────────────────────────────────────────────────────┐
│                    FEATURE REQUEST                        │
│         "Add user profile editing feature"               │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│                   PLAN (subagent)                         │
│  1. Analyze existing auth module                         │
│  2. Design data model changes                            │
│  3. Plan API endpoints needed                            │
│  4. Identify UI components                               │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│                IMPLEMENT (main agent)                     │
│  1. Domain: UpdateProfileUseCase                         │
│  2. Data: ProfileModel, API endpoints                    │
│  3. Presentation: ProfileEditPage, Provider              │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│                 VERIFY (subagent)                         │
│  1. Run flutter analyze                                  │
│  2. Run flutter test                                     │
│  3. Manual review                                        │
└──────────────────────────────────────────────────────────┘
```

## Przydatne zasoby

- [Claude Code Documentation](https://code.claude.com/docs)
- [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Anthropic Engineering Blog](https://www.anthropic.com/engineering)

## Następne kroki

1. → [Claude Code Setup](./claude-code-setup.md) - konfiguracja
2. → [Subagents](./subagents.md) - multi-agent workflows
3. → [Best Practices](./best-practices.md) - najlepsze praktyki
