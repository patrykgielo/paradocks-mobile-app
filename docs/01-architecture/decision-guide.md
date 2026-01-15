# Architecture Decision Guide

> Jak wybrać odpowiednią architekturę dla Twojego projektu

## Decision Tree

```
                    Jak duży jest projekt?
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
         Mały          Średni           Duży
      (1-3 ekrany)   (5-15 ekranów)  (15+ ekranów)
           │               │               │
           ▼               ▼               ▼
       Provider +      MVVM +        Clean Arch +
       Simple State    Riverpod      BLoC/Riverpod
```

## Matryca decyzyjna

| Czynnik | Provider | MVVM + Riverpod | Clean Architecture | BLoC |
|---------|----------|-----------------|--------------------| -----|
| Rozmiar projektu | Mały | Średni | Duży | Średni-Duży |
| Zespół | 1-2 osoby | 2-5 osób | 5+ osób | 3+ osób |
| Złożoność biznesowa | Niska | Średnia | Wysoka | Wysoka |
| Testowalność | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Time to market | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Maintainability | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Learning curve | Niska | Średnia | Wysoka | Wysoka |
| Boilerplate | Niski | Średni | Wysoki | Wysoki |

## Scenariusze

### Scenariusz 1: MVP / PoC
**Wybór: Provider + Simple structure**

```
lib/
├── models/
├── providers/
├── screens/
├── widgets/
└── main.dart
```

**Kiedy:**
- Deadline wczoraj
- Walidacja pomysłu
- 1-3 ekrany
- Solo developer

---

### Scenariusz 2: Startup / Product
**Wybór: MVVM + Riverpod (Light Clean Architecture)**

```
lib/
├── core/
├── features/
│   └── feature_name/
│       ├── data/
│       ├── domain/
│       └── presentation/
└── main.dart
```

**Kiedy:**
- Produkt z roadmapą
- 2-5 developerów
- Przewidywany wzrost
- Potrzeba testów

---

### Scenariusz 3: Enterprise / Long-term
**Wybór: Full Clean Architecture + BLoC**

```
lib/
├── core/
├── features/
│   └── feature_name/
│       ├── data/
│       │   ├── datasources/
│       │   ├── models/
│       │   └── repositories/
│       ├── domain/
│       │   ├── entities/
│       │   ├── repositories/
│       │   └── usecases/
│       └── presentation/
│           ├── bloc/
│           ├── pages/
│           └── widgets/
└── main.dart
```

**Kiedy:**
- Projekt enterprise
- 5+ developerów
- Wieloletni development
- Wysokie wymagania jakościowe
- Skomplikowana logika biznesowa

## Migration Path

```
Simple → MVVM + Riverpod → Clean Architecture
   │            │                   │
   └────────────┴───────────────────┘
        Można migrować stopniowo
```

### Jak migrować?

1. **Simple → MVVM:**
   - Wydziel logikę z widgetów do Providers/ViewModels
   - Stwórz warstwę Repository

2. **MVVM → Clean:**
   - Dodaj warstwę Domain (entities, use cases)
   - Rozdziel Models (DTOs) od Entities
   - Wprowadź abstrakcje Repository

## Pytania kontrolne

Odpowiedz na te pytania przed wyborem:

### Rozmiar i złożoność
- [ ] Ile ekranów będzie miała aplikacja? (1-5 / 5-15 / 15+)
- [ ] Jak złożona jest logika biznesowa? (prosta / średnia / złożona)
- [ ] Czy integrujemy z wieloma API/serwisami? (tak / nie)

### Zespół
- [ ] Ile osób będzie pracować nad kodem? (1-2 / 3-5 / 5+)
- [ ] Jaki jest poziom doświadczenia zespołu? (junior / mid / senior)
- [ ] Czy zespół zna już jakiś wzorzec? (provider / bloc / riverpod)

### Czas i jakość
- [ ] Kiedy jest deadline? (tydzień / miesiąc / kwartał+)
- [ ] Jak ważna jest testowalność? (nice-to-have / ważna / krytyczna)
- [ ] Jak długo projekt będzie utrzymywany? (miesiące / lata)

## Nasza rekomendacja dla Paradocks

### Wybór: **MVVM + Riverpod + Clean Architecture (Light)**

**Uzasadnienie:**
1. Projekt średniej wielkości z potencjałem wzrostu
2. Potrzeba dobrej testowalności
3. Balans między szybkością a skalowalnością
4. Riverpod daje type-safety i prostotę

### Konkretny setup:

```yaml
# State Management
flutter_riverpod: latest

# Dependency Injection
get_it + injectable  # lub tylko Riverpod providers

# Code Generation
freezed + json_serializable

# Routing
go_router
```

### Struktura:
```
lib/
├── core/              # Shared code
├── features/          # Feature-first
│   └── [feature]/
│       ├── data/      # Repository impl, models
│       ├── domain/    # Entities, repository abstract, use cases
│       └── presentation/  # Providers, pages, widgets
├── l10n/              # Translations
├── routing/           # Go Router config
└── main.dart
```

## Trade-offs do zaakceptowania

### Co zyskujemy:
- ✅ Testowalność
- ✅ Separacja concerns
- ✅ Skalowalność
- ✅ Type-safety (Riverpod)
- ✅ Maintainability

### Co tracimy:
- ❌ Szybkość początkowego setupu
- ❌ Więcej plików i folderów
- ❌ Krzywa uczenia dla juniorów
- ❌ Więcej boilerplate'u

## Następne kroki

1. → [Clean Architecture](./clean-architecture.md) - szczegóły warstw
2. → [MVVM Pattern](./mvvm-pattern.md) - implementacja z Riverpod
3. → [Dependency Injection](./dependency-injection.md) - konfiguracja DI
