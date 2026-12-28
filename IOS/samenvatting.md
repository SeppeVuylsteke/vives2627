# Samenvatting IOS: Swift en SwiftUI (semester 1, 2026-2027)

**Bronnen:** *Apple Development Online Course Summary* (Dirk Hostens: tutorials 00 t.e.m. 09 en de overzichten Property Wrappers, NavigationStack, NavigationSplitView, Multiplatform en MVVM), en de *Assignments* met oplossingen (IntroductionSwift, GameZone, Tripplanner, PuzzleApp, RPN-calculator, HiddenPlaces, Movies, ReadingLog, PlantPal, BrewBar, DemoBindable, DemoNavPath).

> De overzichten, de projectcode en tutorial 08 las ik grondig; van de andere tutorials (383 KB in totaal) vooral de structuur en de kernbegrippen. De Swift-code hieronder is **niet gecompileerd**: ik had geen Xcode. Er zat geen info over de examenvorm in je map.

**Legende:** 🎯 begrijpen en uitleggen · ✏️ zelf kunnen coderen · 💡 extra uitleg · ⚠️ veelgemaakte fout

## Inhoud

1. [Swift: basis](#1-swift-basis)
2. [Optionals](#2-optionals)
3. [Functies en closures](#3-functies-en-closures)
4. [Fouten afhandelen](#4-fouten-afhandelen)
5. [Struct, class en enum](#5-struct-class-en-enum)
6. [Arrays](#6-arrays)
7. [SwiftUI: views en modifiers](#7-swiftui-views-en-modifiers)
8. [State en property wrappers](#8-state-en-property-wrappers)
9. [Lijsten en invoer](#9-lijsten-en-invoer)
10. [TabView](#10-tabview)
11. [Navigatie](#11-navigatie)
12. [MVVM met @Observable](#12-mvvm-met-observable)
13. [Async en JSON laden](#13-async-en-json-laden)
14. [SwiftData](#14-swiftdata)
15. [Multiplatform, tests en Xcode](#15-multiplatform-tests-en-xcode)
16. [De opdrachten: wat leer je waar?](#16-de-opdrachten-wat-leer-je-waar)
17. [Opvallende punten in de voorbeeldcode](#17-opvallende-punten-in-de-voorbeeldcode)
18. [Zelftest](#18-zelftest)

---

## 1. Swift: basis

```swift
let max = 10                 // constante: standaardkeuze
var average = 0.0            // variabele, type Double afgeleid
var name: String = "Seppe"   // type expliciet
let msg = "Hallo \(name), \(max * 2)"     // string interpolation
```

**Regel:** gebruik `let` tenzij de waarde moet wijzigen.

| Type | Voorbeeld |
|---|---|
| `String`, `Character` | `"tekst"`, `"a"` |
| `Int`, `Double`, `Float` | `5`, `3.14` |
| `Bool` | `true` |

⚠️ Swift converteert **nooit** automatisch: `Double(5) / Double(3)`. Tekst naar getal geeft een optional: `Int("12")` is `Int?`. `Int` delen door 0 crasht, `Double` geeft `inf`.

```swift
String(format: "%.2f", 3.14159)      // "3.14"
"  hi ".trimmingCharacters(in: .whitespacesAndNewlines)

for i in 1...5 { }        // 1 t.e.m. 5
for i in 0..<5 { }        // 0 t.e.m. 4
for letter in "SWIFT" { print(letter) }
while x > 0 { x -= 1 }
```

---

## 2. Optionals

🎯 Een **optional** (`String?`) bevat een waarde of **`nil`**. Zo dwingt Swift je om "geen waarde" af te handelen.

| Manier | Code | Gebruik |
|---|---|---|
| `if let` | `if let name { print(name) }` | enkel iets doen als er een waarde is |
| `guard let` | `guard let name else { return }` | vroeg stoppen; `name` blijft daarna bruikbaar |
| `??` | `name ?? "onbekend"` | standaardwaarde |
| `?.` | `user?.address?.city` | keten; geeft `nil` als er iets ontbreekt |
| `!` | `name!` | ⚠️ crasht bij `nil` |

---

## 3. Functies en closures

```swift
func greet(_ name: String, with greeting: String = "Hallo") -> String {
    "\(greeting) \(name)"          // één regel: return mag weg
}
greet("Seppe", with: "Dag")        // _ = geen label; with = extern label
```

| Mogelijkheid | Code |
|---|---|
| Tuple teruggeven | `-> (avg: Double, min: Int)?` |
| Variadisch | `func sum(_ n: Int...)` → `n` is een array |
| `inout` | `func inc(_ x: inout Int) { x += 1 }` en `inc(&x)` |
| Generic | `func first<T>(_ a: [T]) -> T?` |

✏️ Opdracht *calculate*:

```swift
func calculate(_ numbers: Int...) -> (avg: Double, min: Int, max: Int, count: Int)? {
    guard let min = numbers.min(), let max = numbers.max() else { return nil }
    let total = numbers.reduce(0, +)
    return (Double(total) / Double(numbers.count), min, max, numbers.count)
}
```

### Closures 🎯

Een **closure** is een functie zonder naam die je kan doorgeven.

```swift
names.filter({ (name: String) -> Bool in return name.hasPrefix("D") })   // volledig
names.filter { name in name.hasPrefix("D") }                             // trailing closure
names.filter { $0.hasPrefix("D") }                                       // $0 = eerste argument
```

`map` (omzetten), `filter` (selecteren), `reduce` (samenvatten), `sorted`. Kort met key path: `names.map(\.count)`.

Een functie die een functie teruggeeft:

```swift
func startsWith(_ letter: String) -> (String) -> Bool {
    { $0.hasPrefix(letter) }
}
names.filter(startsWith("E"))
```

---

## 4. Fouten afhandelen

```swift
enum ConversionError: Error { case empty, missing }

func count(_ text: String?) throws -> Int {
    guard let text else { throw ConversionError.missing }
    guard !text.isEmpty else { throw ConversionError.empty }
    return text.count
}

do {
    print(try count("iOS"))
} catch ConversionError.empty {
    print("leeg")
} catch {
    print(error.localizedDescription)      // error bestaat automatisch
}
```

| | Betekenis |
|---|---|
| `try?` | maakt van een fout `nil` |
| `defer { }` | voert altijd uit op het einde van de functie |
| `catch is CancellationError` | één soort fout opvangen |
| `LocalizedError` + `errorDescription` | leesbare melding voor de gebruiker |

**Optional of error?** Optional als "geen resultaat" normaal is. Error als de oproeper moet weten **waarom** het misging.

---

## 5. Struct, class en enum

🎯 **Belangrijkste verschil van de hele cursus**

| | **struct** (value type) | **class** (reference type) |
|---|---|---|
| Toekennen | **kopie** | **zelfde object** |
| Initializer | gratis | zelf schrijven |
| Overerving | nee | ja |
| Methode die wijzigt | `mutating` | gewoon |
| Gebruik | standaard, views, modellen | `@Observable`, SwiftData |

```swift
var a = StructPoint(x: 1); var b = a; b.x = 9    // a.x blijft 1
let c = ClassPoint(x: 1);  let d = c; d.x = 9    // c.x is nu ook 9
```

```swift
struct Player: Identifiable {
    let id = UUID()
    var name: String
    private(set) var score = 0                     // buiten de struct enkel leesbaar
    var label: String { "\(name): \(score)" }      // computed property, altijd var
    mutating func addPoint() { score += 1 }
}
```

`static` hoort bij het type (`JSONLoader.shared`). Protocollen: `Identifiable` (heeft `id`), `Hashable`, `Codable`/`Decodable`.

**Enum**

```swift
enum Size: String, CaseIterable { case small = "S", medium = "M", large = "L" }
Size.allCases                         // werkt dankzij CaseIterable
Size.small.rawValue                   // "S"

enum Route: Hashable {                // associated values
    case movie(Movie)
    case settings
}

switch route {                        // moet alle gevallen behandelen
case .movie(let movie): print(movie.title)
case .settings: print("instellingen")
}
```

---

## 6. Arrays

```swift
var list = [3, 1, 2]
list.append(4); list.count; list.isEmpty; list.contains(2)
list.first                       // optional
list.popLast()                   // optional, veilig
list.removeLast()                // ⚠️ crasht bij een lege array
list.removeAll { $0 > 3 }
list.swapAt(0, 1); list.shuffled(); list.randomElement()
Set(list)                        // dubbels weg
for (index, item) in list.enumerated() { }
people.sorted { ($0.last, $0.first) < ($1.last, $1.first) }     // op twee velden
```

---

## 7. SwiftUI: views en modifiers

🎯 SwiftUI is **declaratief**: je beschrijft hoe het scherm eruitziet bij een bepaalde toestand. Wijzigt de toestand, dan tekent SwiftUI opnieuw.

```swift
struct GameCard: View {
    let title: String                       // stored property
    let isCompleted: Bool
    var badgeColor: Color { isCompleted ? .green : .orange }     // computed

    var body: some View {
        HStack {
            Image(systemName: "gamecontroller.fill")
            VStack(alignment: .leading) {
                Text(title).font(.headline)
                Text(isCompleted ? "Klaar" : "Bezig").foregroundStyle(badgeColor)
            }
            Spacer()
        }
        .padding()
        .background(.thinMaterial, in: .rect(cornerRadius: 12))
    }
}

#Preview { GameCard(title: "Zelda", isCompleted: true) }
```

| Layout | |
|---|---|
| `VStack`, `HStack`, `ZStack` | onder, naast, op elkaar |
| `Spacer()` | neemt vrije ruimte in |
| `Grid`/`GridRow` | tabel |
| `ScrollView`, `List` | scrollen |

⚠️ **De volgorde van modifiers telt**: `.padding().background(.red)` kleurt ook de padding, `.background(.red).padding()` niet.

**Afbeeldingen**: `Image("naam").resizable().scaledToFill()`. Van internet: `AsyncImage(url:)`. Kleuren zet je in de **asset catalog**, ook `AccentColor`.

---

## 8. State en property wrappers

🎯✏️ **Kern van het vak.** Vraag altijd: *wie is eigenaar van de data, en wie mag ze wijzigen?* Er is telkens één **single source of truth**.

| Wrapper | Betekenis | Voorbeeld |
|---|---|---|
| `@State` | de view is **eigenaar** | `@State private var count = 0` |
| `@Binding` | de view **leent** van de ouder, lezen en schrijven | `@Binding var isOn: Bool` |
| `@Environment` | **gedeeld** via de hiërarchie | `@Environment(Store.self) private var store` |
| `@Bindable` | maakt **`$`** mogelijk op een `@Observable`-object | `@Bindable var todo: Todo` |
| geen | enkel lezen | `let movie: Movie` |

`$` maakt een **binding**: `TextField("Naam", text: $name)`.

```swift
struct ParentView: View {
    @State private var isOn = false
    var body: some View { ToggleRow(isOn: $isOn) }       // $ = binding doorgeven
}
struct ToggleRow: View {
    @Binding var isOn: Bool
    var body: some View { Toggle("Aan", isOn: $isOn) }
}
```

### @Binding of @Bindable? 🎯 (DemoBindable)

| Je geeft door | Kind gebruikt | Oproep |
|---|---|---|
| **struct** of gewone waarde | `@Binding var user: UserStruct` | `UserView(user: $user)` |
| **`@Observable` class** | `@Bindable var user: UserClass` | `UserView(user: user)`, zonder `$` |

**Waarom?** Een struct wordt gekopieerd, dus heb je een binding naar het origineel nodig. Bij een class heb je het origineel al; je mist enkel de `$`.

⚠️ `@Binding var book: Book` met een class en de oproep `EditView(book: book)` compileert niet: *Cannot convert value of type 'Book' to 'Binding\<Book\>'*.

In een `ForEach` over structs: `ForEach($store.users) { $user in UserView(user: $user) }`.

**Environment-object bewerken**: de waarde is alleen-lezen, dus maak lokaal een bindable.

```swift
var body: some View {
    @Bindable var store = store
    Toggle("Enkel open", isOn: $store.showOnlyOpen)
}
```

⚠️ Vergeet je `.environment(store)` in de App, dan **crasht** de app tijdens het uitvoeren.

---

## 9. Lijsten en invoer

```swift
List {
    ForEach(friends) { friend in Text(friend.name) }       // friend is Identifiable
        .onDelete { offsets in friends.remove(atOffsets: offsets) }
}
ForEach(names, id: \.self) { Text($0) }                    // enkel bij unieke waarden
```

| Invoer | Code |
|---|---|
| Tekst, wachtwoord | `TextField("Naam", text: $name)`, `SecureField(…)` |
| Aan/uit | `Toggle("Actief", isOn: $active)` |
| Getal | `Stepper("\(n)", value: $n, in: 1...10)`, `Slider(value: $x, in: 0...1)` |
| Datum | `DatePicker("Datum", selection: $date, displayedComponents: .date)` |
| Keuze | `Picker("Maat", selection: $size) { ForEach(Size.allCases, id: \.self) { Text($0.rawValue) } }` |
| Knop | `Button("Bewaar") { save() }.disabled(name.isEmpty)` |

⚠️ Het type van de tags in een `Picker` moet exact gelijk zijn aan het type van `selection`.

**Animatie**: `withAnimation { tiles.shuffle() }` of `.animation(.default, value: x)`.
**Leeg of fout**: `ContentUnavailableView("Geen films", systemImage: "film")`.

---

## 10. TabView

```swift
@State private var selected = 0
TabView(selection: $selected) {
    Tab("Vertrek", systemImage: "airplane.departure", value: 0) { DepartureView() }
        .badge(3)
    Tab("Info", systemImage: "info.circle", value: 1) { InfoView() }
}
```

`Tab` bestaat vanaf **iOS 18**. Ouder: `.tabItem { Label(…) }` met `.tag(0)`. Controleren met `if #available(iOS 18, *) { … } else { … }`. Vegen tussen pagina's: `.tabViewStyle(.page)`.

---

## 11. Navigatie

### Eenvoudig

```swift
NavigationStack {
    List(movies) { movie in
        NavigationLink(movie.title) { MovieDetailView(movie: movie) }
    }
    .navigationTitle("Films")
}
```

Terug uit code: `@Environment(\.dismiss) private var dismiss` en `dismiss()`.

⚠️ Een **gepusht** scherm krijgt **geen** eigen `NavigationStack` (dubbele balk). Een **sheet** wel.

### Met een path 🎯✏️ (DemoNavPath, Movies, BrewBar)

De navigatie is een **array**. Elk element is een scherm.

```swift
enum Route: Hashable { case movie(Movie), actor(Actor) }

NavigationStack(path: $path) {
    List(movies) { NavigationLink($0.title, value: Route.movie($0)) }
        .navigationDestination(for: Route.self) { route in
            switch route {
            case .movie(let m): MovieDetailView(movie: m)
            case .actor(let a): ActorDetailView(actor: a)
            }
        }
}
```

| Actie | Code |
|---|---|
| Vooruit | `path.append(.movie(m))` |
| Eén terug | `if !path.isEmpty { path.removeLast() }` |
| Naar het begin | `path = []` |
| Naar scherm *i* | `path = Array(path.prefix(i + 1))` |
| Vervangen | `path = [.confirmation(order)]` |

**BrewBar**: na *bestellen* **vervang** je het path, zodat de gebruiker niet terug kan en opnieuw bestelt. *Reorder* zet drie schermen tegelijk.

`Route` moet **`Hashable`** zijn, en dus ook alles wat erin zit.

| Nodig | Eenvoudig | Path |
|---|---|---|
| Detail tonen | ✅ | ✅ |
| Terug naar het begin, springen, deep link | ❌ | ✅ |

### Andere

- **NavigationSplitView**: kolommen (iPad, Mac). `List(items, id: \.self, selection: $selected)` in de sidebar, `if let selected` in de detailkolom.
- **Inloggen/uitloggen**: geen navigatie maar `if session.isSignedIn { HomeView() } else { LoginView() }`. Je kan niet terugvegen en het oude scherm verdwijnt met zijn state.
- **Sheet**: `.sheet(isPresented: $showing) { AddView() }`.

---

## 12. MVVM met @Observable

🎯 **Waarom?** Zonder architectuur krijg je lange views met logica erin, die je niet kan testen of hergebruiken.

| Laag | Taak | Voorbeeld | Aantal |
|---|---|---|---|
| **Model** | gegevens | `Todo` | veel |
| **Store** | gedeelde data van de app | `TodoStore` | **één**, in de App |
| **Service** | hulp zonder UI | `JSONLoader` | één (`shared`) |
| **ViewModel** | logica en toestand van **één scherm** | `AddTodoViewModel` | per scherm |
| **View** | tonen | `TodoListView` | |

✏️ **Volledig patroon**

```swift
// Store
@Observable
final class TodoStore {
    private(set) var todos: [Todo] = []
    func add(_ todo: Todo) { todos.append(todo) }
}

// App: één keer aanmaken en delen
@main
struct TodoApp: App {
    @State private var store = TodoStore()
    var body: some Scene {
        WindowGroup { ContentView().environment(store) }
    }
}

// ViewModel: import Foundation en Observation, nooit SwiftUI
@MainActor
@Observable
final class AddTodoViewModel {
    var title = ""
    private var trimmed: String { title.trimmingCharacters(in: .whitespacesAndNewlines) }
    var canSave: Bool { !trimmed.isEmpty }
    func save(to store: TodoStore) { store.add(Todo(title: trimmed)) }
}

// View
struct AddTodoView: View {
    @Environment(TodoStore.self) private var store
    @Environment(\.dismiss) private var dismiss
    @State private var viewModel = AddTodoViewModel()

    var body: some View {
        Form { TextField("Titel", text: $viewModel.title) }
            .toolbar {
                Button("Bewaar") { viewModel.save(to: store); dismiss() }
                    .disabled(!viewModel.canSave)
            }
    }
}
```

### De regels 🎯

1. Elke ViewModel is `@MainActor @Observable final class`.
2. Importeert **nooit SwiftUI**.
3. Bewaart **geen store**. Die komt mee als parameter: `save(to:)`, `loadTodos(into:)`.
4. De view bezit hem met `@State private var`.
5. Geen doorgeefproperties (`var title: String { todo.title }`).
6. `dismiss()` en "is de sheet open?" blijven in de **view**.

**Wanneer een ViewModel?** Alleen bij **echte logica**: validatie, foutmeldingen, laden, tekstopmaak. Een rij, een detailscherm met `@Bindable` of een instellingenscherm heeft er geen nodig.

⚠️ Schrijf nooit `@State private var store = TodoStore()` in een gewone view: die krijgt een eigen, lege store.

- `private(set)`: de view kan lezen, enkel de klasse kan wijzigen.
- `@ObservationIgnored`: wijzigen veroorzaakt geen hertekening. Nodig voor hulpvariabelen, zeker als `body` een methode oproept die ze wijzigt (anders een oneindige lus).

---

## 13. Async en JSON laden

🎯 `async` = de functie kan **pauzeren** zonder de app te blokkeren. `await` = hier kan dat gebeuren.

```
movies.json → JSONLoader → store.loadMovies() → viewModel.loadMovies(into:) → View
              leest/decodeert   bewaart, rethrow    isLoading, errorMessage      .task, spinner, fout
```

```swift
@MainActor @Observable
final class MovieListViewModel {
    private(set) var isLoading = false
    private(set) var errorMessage: String?

    func loadMovies(into store: MovieDataStore) async {
        guard !store.hasLoaded, !isLoading else { return }
        isLoading = true
        errorMessage = nil
        defer { isLoading = false }                 // stopt de spinner altijd
        do {
            try await store.loadMovies()
        } catch is CancellationError {
            // scherm verdween: geen fout
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}
```

```swift
Group {
    if viewModel.isLoading { ProgressView("Laden…") }
    else if let message = viewModel.errorMessage {
        ContentUnavailableView {
            Label("Laden mislukt", systemImage: "exclamationmark.triangle")
        } description: { Text(message) } actions: {
            Button("Opnieuw") { Task { await viewModel.loadMovies(into: store) } }
        }
    } else { List(store.movies) { Text($0.title) } }
}
.task { await viewModel.loadMovies(into: store) }
```

| `.task { }` | `Task { }` |
|---|---|
| start als de view **verschijnt**, stopt als ze verdwijnt | start na een **actie** van de gebruiker (knop) |

**JSON lezen**

```swift
struct Movie: Decodable, Hashable { let title: String }

guard let url = Bundle.main.url(forResource: "movies", withExtension: "json")
else { throw JSONLoaderError.fileNotFound }
let movies = try JSONDecoder().decode([Movie].self, from: Data(contentsOf: url))
```

⚠️ Bestand niet gevonden? Controleer **Target Membership**. Namen in de struct moeten gelijk zijn aan de JSON, of gebruik `CodingKeys`. Een `@Observable` class kan `Decodable` niet automatisch: schrijf `init(from:)` zelf.

---

## 14. SwiftData

🎯 Bewaart objecten blijvend op het toestel.

```swift
@Model                                         // enkel op een class
final class Friend {
    var name: String
    var birthday: Date
    init(name: String, birthday: Date) { self.name = name; self.birthday = birthday }
}

@main struct BirthdaysApp: App {
    var body: some Scene {
        WindowGroup { ContentView() }.modelContainer(for: Friend.self)
    }
}

struct ContentView: View {
    @Query(sort: \Friend.birthday) private var friends: [Friend]      // lezen, blijft actueel
    @Environment(\.modelContext) private var context                  // schrijven

    var body: some View {
        List {
            ForEach(friends) { Text($0.name) }
                .onDelete { offsets in
                    for i in offsets { context.delete(friends[i]) }
                }
        }
        .toolbar { Button("Nieuw") { context.insert(Friend(name: "Els", birthday: .now)) } }
    }
}
```

- Bewerken: `@Bindable var friend: Friend`. Wijzigingen worden automatisch bewaard.
- Omgekeerd sorteren: `@Query(sort: \Friend.birthday, order: .reverse)`.
- Filteren: `#Predicate<Friend> { $0.name.contains(search) }`.
- Enum in een model moet **`Codable`** zijn. Computed properties worden niet bewaard.
- Relatie: `@Relationship(deleteRule: .cascade)` verwijdert ook de kinderen.
- Preview: `.modelContainer(for: Friend.self, inMemory: true)`.

⚠️ Schrijf nooit `friends.remove(at:)`: `friends` is het resultaat van een query.
⚠️ Toon je een **gefilterde** lijst, zet `offsets` dan eerst om naar objecten uit **die** lijst.
⚠️ `@Query` werkt enkel in een **view**, niet in een ViewModel. Geef de `ModelContext` als parameter mee.

**Dynamische query** in `init`:

```swift
init(sort: SortDescriptor<Book>) { _books = Query(sort: [sort]) }
```

---

## 15. Multiplatform, tests en Xcode

```swift
#if os(iOS)
    .keyboardType(.emailAddress)      // bestaat niet op macOS
#endif
```

Op de Mac kan je niet vegen: voeg `.contextMenu` toe om te verwijderen.

**Unittest (Swift Testing)**

```swift
import Testing
@testable import ScoreKeeper

@Test("Lege titel mag niet") @MainActor
func emptyTitle() {
    let vm = AddTodoViewModel()
    vm.title = "   "
    #expect(vm.canSave == false)
}
```

**Xcode**: preview verversen Option+Cmd+P, starten Cmd+R, builden Cmd+B.

💡 In je map zit een crashrapport (`error.txt`): **Xcode 16.0 op macOS 15.2, Intel (X86-64)**, gestopt bij het opstarten met `abort()` en een melding over geheugen dat niet toegewezen kon worden. Je downloadde daarna Xcode 26.3 Universal. Controleer in Apples overzicht welke macOS-versie die nodig heeft voor je hem installeert.

---

## 16. De opdrachten: wat leer je waar?

| Opdracht | Onderwerp | Kern |
|---|---|---|
| IntroductionSwift | Swift | functies, errors, structs, enums, closures |
| GameZone | tutorial 1–3 | eigen view, computed properties, gradient, `TabView` met pagina's |
| Tripplanner | tutorial 4 | `Tab`, herbruikbare view, badge met `Timer` |
| PuzzleApp | tutorial 5–6 | `@State`, `swapAt`, `withAnimation`, geneste `ForEach` |
| RPN-calculator | MVVM | alle logica in de ViewModel, stack |
| HiddenPlaces | async | JSON, `NavigationSplitView`, `AsyncImage` |
| Movies | MVVM + path | `Route`, kruimelpad, `@Environment` |
| ReadingLog | SwiftData | `@Model`, `@Query`, iOS en macOS |
| PlantPal | dataflow | login, twee stores, `@Bindable` |
| BrewBar | path | store beheert de navigatie, geen `NavigationLink` |

**PuzzleApp in het kort**: de eerste tik onthoudt `selectedTile`, de tweede wisselt met `tiles.swapAt`. `isSolved` is een computed property: vergelijken met de gesorteerde array.

**RPN**: `3 4 +` → getallen op de stapel, bij een bewerking haal je er **twee** af. Let op de volgorde: bij `8 2 -` is het `8 - 2`, dus het **laatst** afgehaalde is het eerste getal. Vang af: te weinig getallen, delen door nul.

---

## 17. Opvallende punten in de voorbeeldcode

| Waar | Wat |
|---|---|
| `DemoBindable` | De commentaren in `UserClassViewModelView` en `UserStructViewModelView` staan **omgewisseld**. Juist is: een ViewModel met een **struct** bevat een **kopie**, dus de ouder verandert niet. Met een **class** werk je op hetzelfde object |
| `MyPlayground1` | `getUpperLowerCount` geeft `lowercased()` terug onder het label `upperCase` en omgekeerd |
| Overzicht Property Wrappers | De tabel zegt dat `@Bindable` voor SwiftData is; verderop staat juist dat het met **elke** `@Observable` class werkt |
| `HiddenPlaces` | Wijkt bewust af van de MVVM-regels: de ViewModel bezit daar zelf de datastore |

---

## 18. Zelftest

<details><summary>1. Verschil tussen struct en class, en wat betekent dat voor @Binding en @Bindable?</summary>

Een struct wordt gekopieerd, een class wordt gedeeld. Om een struct van de ouder te wijzigen heb je `@Binding` nodig. Bij een `@Observable` class heb je het object al; `@Bindable` voegt enkel `$` toe.
</details>

<details><summary>2. Wat loopt fout? <code>struct RowView: View { @State var todo: Todo }</code> met Todo als struct</summary>

De rij krijgt een eigen kopie. Wijzigingen komen niet terug bij de ouder, en nieuwe waarden van de ouder worden niet overgenomen. Gebruik `let` (enkel lezen) of `@Binding`.
</details>

<details><summary>3. Waarom importeert een ViewModel geen SwiftUI?</summary>

Ze bevat logica, geen UI. Zo blijft ze los van de view en kan je ze testen zonder scherm.
</details>

<details><summary>4. .task of Task { } voor "Opnieuw proberen"?</summary>

`Task { }`, want het is een actie van de gebruiker. `.task` is voor laden bij het verschijnen.
</details>

<details><summary>5. path = [.drink(d), .customize(o), .summary(o)]. De gebruiker bestelt. Wat wordt path en waarom?</summary>

`[.confirmation(o)]`. Je vervangt, zodat de terugknop naar het menu gaat en niet naar de samenvatting.
</details>

<details><summary>6. De app crasht meteen met een melding over TodoStore in de environment. Oorzaak?</summary>

`.environment(store)` ontbreekt op een ouder (of in de preview).
</details>

<details><summary>7. Wat doet defer in loadMovies?</summary>

`isLoading` wordt altijd false als de functie eindigt: na succes, een fout of een vroege return na die regel.
</details>

<details><summary>8. Waarom werkt @Model niet op een struct?</summary>

SwiftData volgt één gedeeld object. Structs worden gekopieerd en hebben geen identiteit.
</details>

<details><summary>9. Schrijf met een closure: alle namen langer dan 4 letters, in hoofdletters, gesorteerd.</summary>

`names.filter { $0.count > 4 }.map { $0.uppercased() }.sorted()`
</details>

<details><summary>10. Wanneer guard let en wanneer if let?</summary>

`guard let` om vroeg te stoppen als de waarde ontbreekt; daarna blijft de variabele bruikbaar. `if let` als je enkel binnen dat blok iets met de waarde doet.
</details>
