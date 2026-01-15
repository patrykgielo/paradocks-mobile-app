# Flutter Fundamentals

> Podstawowe koncepcje Flutter, które musisz znać

## Widget - Fundament Flutter

**Wszystko w Flutter jest widgetem.**

Widget to niemutowalny opis części UI. Flutter buduje UI jako drzewo widgetów (widget tree).

### Typy widgetów

```dart
// StatelessWidget - nie ma wewnętrznego stanu
class GreetingWidget extends StatelessWidget {
  final String name;

  const GreetingWidget({super.key, required this.name});

  @override
  Widget build(BuildContext context) {
    return Text('Hello, $name!');
  }
}

// StatefulWidget - ma wewnętrzny stan
class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Count: $_count'),
        ElevatedButton(
          onPressed: () => setState(() => _count++),
          child: const Text('Increment'),
        ),
      ],
    );
  }
}
```

### Kiedy StatelessWidget vs StatefulWidget?

| Użyj StatelessWidget gdy... | Użyj StatefulWidget gdy... |
|-----------------------------|----------------------------|
| UI zależy tylko od props | UI zależy od lokalnego stanu |
| Dane przychodzą z zewnątrz | Widget zarządza własnymi danymi |
| Brak interakcji zmieniającej stan | Animacje, formularze, timery |

> 💡 **Tip:** W nowoczesnych aplikacjach często używamy StatelessWidget + external state management (Riverpod/BLoC) zamiast StatefulWidget.

## BuildContext

`BuildContext` to uchwyt do lokalizacji widgetu w drzewie. Używany do:
- Nawigacji
- Dostępu do Theme
- Dostępu do MediaQuery
- Dostępu do inherited widgets (Provider, etc.)

```dart
// Przykłady użycia BuildContext
Theme.of(context).colorScheme.primary
MediaQuery.of(context).size.width
Navigator.of(context).push(...)
ScaffoldMessenger.of(context).showSnackBar(...)
```

## Widget Lifecycle

### StatelessWidget
```
Constructor → build() → [rebuild on parent change]
```

### StatefulWidget
```
createState() → initState() → didChangeDependencies() → build()
    → [didUpdateWidget() → build()]*
    → deactivate() → dispose()
```

| Metoda | Kiedy wywoływana | Użycie |
|--------|------------------|--------|
| `initState()` | Raz, przy tworzeniu | Inicjalizacja, subskrypcje |
| `didChangeDependencies()` | Po initState i przy zmianie InheritedWidget | Reagowanie na zmiany kontekstu |
| `build()` | Przy każdym rebuild | Budowanie UI |
| `didUpdateWidget()` | Gdy parent przekaże nową konfigurację | Reagowanie na zmiany props |
| `dispose()` | Przy usuwaniu widgetu | Cleanup, anulowanie subskrypcji |

## Keys - Identyfikacja widgetów

Keys pomagają Flutter identyfikować widgety przy rebuilds.

```dart
// ValueKey - dla unikalnych wartości
ListView(
  children: items.map((item) =>
    ListTile(key: ValueKey(item.id), title: Text(item.name))
  ).toList(),
)

// GlobalKey - dostęp do State z zewnątrz
final _formKey = GlobalKey<FormState>();

Form(
  key: _formKey,
  child: ...,
)

// Walidacja
_formKey.currentState?.validate();
```

### Kiedy używać Keys?

| Scenariusz | Użyj Key? | Typ |
|------------|-----------|-----|
| Lista z reorderowaniem | ✅ | ValueKey |
| Animowane listy | ✅ | ValueKey/ObjectKey |
| Dostęp do State z zewnątrz | ✅ | GlobalKey |
| Statyczna lista | ❌ | - |
| Proste widgety | ❌ | - |

## Declarative UI

Flutter używa deklaratywnego podejścia - opisujesz **jak UI powinien wyglądać** dla danego stanu, nie **jak go zmienić**.

```dart
// ❌ Imperative (jak w Android/iOS native)
textView.setText("New text");
button.setEnabled(false);

// ✅ Declarative (Flutter)
@override
Widget build(BuildContext context) {
  return Column(
    children: [
      Text(currentText),  // UI jest funkcją stanu
      ElevatedButton(
        onPressed: isEnabled ? handlePress : null,
        child: Text('Click me'),
      ),
    ],
  );
}
```

## Composition over Inheritance

Flutter preferuje kompozycję widgetów nad dziedziczenie.

```dart
// ❌ Nie dziedzicz z widgetów
class MyButton extends ElevatedButton { ... } // NIE

// ✅ Komponuj widgety
class PrimaryButton extends StatelessWidget {
  final String label;
  final VoidCallback onPressed;

  const PrimaryButton({
    super.key,
    required this.label,
    required this.onPressed,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      style: ElevatedButton.styleFrom(
        backgroundColor: Theme.of(context).colorScheme.primary,
      ),
      onPressed: onPressed,
      child: Text(label),
    );
  }
}
```

## Constraints & Layout

Flutter layout działa w 3 krokach:

1. **Constraints go down** - parent mówi child "masz tyle miejsca"
2. **Sizes go up** - child mówi parent "potrzebuję tyle miejsca"
3. **Parent sets position** - parent decyduje gdzie umieścić child

```dart
// Constraints
ConstrainedBox(
  constraints: BoxConstraints(
    maxWidth: 300,
    minHeight: 100,
  ),
  child: Container(...),
)

// Flexible layout
Row(
  children: [
    Expanded(flex: 2, child: Container(color: Colors.red)),
    Expanded(flex: 1, child: Container(color: Colors.blue)),
  ],
)
```

## Najczęstsze błędy początkujących

### 1. Unbounded height w ListView
```dart
// ❌ Błąd: ListView w Column bez ograniczeń
Column(
  children: [
    ListView(...), // ERROR: Vertical viewport was given unbounded height
  ],
)

// ✅ Rozwiązanie: Expanded lub shrinkWrap
Column(
  children: [
    Expanded(child: ListView(...)),
    // lub
    ListView(shrinkWrap: true, ...),
  ],
)
```

### 2. setState() w build()
```dart
// ❌ Błąd
@override
Widget build(BuildContext context) {
  setState(() => counter++); // INFINITE LOOP!
  return Text('$counter');
}

// ✅ Prawidłowo - setState w response na event
onPressed: () => setState(() => counter++),
```

### 3. Async w initState
```dart
// ❌ Błąd
@override
void initState() {
  super.initState();
  final data = await fetchData(); // ERROR: Can't use await in initState
}

// ✅ Prawidłowo
@override
void initState() {
  super.initState();
  _loadData();
}

Future<void> _loadData() async {
  final data = await fetchData();
  if (mounted) {
    setState(() => _data = data);
  }
}
```

## Następne kroki

1. → [Project Structure](./project-structure.md) - struktura projektu
2. → [Architecture](../01-architecture/README.md) - wybierz architekturę
3. → [State Management](../02-state-management/README.md) - zarządzanie stanem
