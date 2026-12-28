# Samenvatting Advanced Programming (semester 1, 2026-2027)

**Bronnen:** slides 1 t.e.m. 4 (analyse van algoritmen, basisdatastructuren, ADT's, Java Collections interfaces), cursus *Datastructuren en algoritmen in Java* (h1 t.e.m. 8), cursus *Clean Code*, cursus *Lambda's en streams*, de studiewijzer en je eigen oefenmap.

**Legende**

| Symbool | Betekenis |
|---|---|
| 🎯 | Grote kans op een examenvraag |
| ✏️ | Moet je zelf kunnen coderen |
| 💡 | Extra uitleg, niet letterlijk uit de cursus |
| ⚠️ | Veelgemaakte fout |

## Het examen

| Onderdeel | Gewicht |
|---|---|
| Examen semester 1 | 50 % |
| Toets Clean Code | 5 % |
| Toets sorteeralgoritmen | 5 % |
| Examen semester 2 | 40 % |

Het examen van semester 1 is een computerexamen in Ans met twee delen:

- **Codeeroefeningen in IntelliJ.** ⚠️ Een oplossing met een compile- of runtimefout krijgt **0**. Ze moet foutloos én efficiënt zijn.
- **Theorievragen**, open en meerkeuze. De studiewijzer vraagt om volledig te antwoorden: geef dus altijd de definitie, de complexiteit én het waarom.

> 💡 Compileer tijdens het examen na elke methode. Vijf werkende methodes zijn meer waard dan acht methodes die niet compileren.

## Inhoud

1. [Analyse van algoritmen (Big-O)](#1-analyse-van-algoritmen-big-o)
2. [Basisdatastructuren: array en gelinkte lijst](#2-basisdatastructuren-array-en-gelinkte-lijst)
3. [Abstracte datatypes (ADT)](#3-abstracte-datatypes-adt)
4. [Java Collections: interfaces](#4-java-collections-interfaces)
5. [Java Collections: implementaties](#5-java-collections-implementaties)
6. [Immutable klassen](#6-immutable-klassen)
7. [Trees](#7-trees)
8. [Heaps](#8-heaps)
9. [Recursie](#9-recursie)
10. [Clean Code](#10-clean-code)
11. [Lambda's en streams](#11-lambdas-en-streams)
12. [Welke structuur kies ik?](#12-welke-structuur-kies-ik)
13. [Zelftest](#13-zelftest)

---

## 1. Analyse van algoritmen (Big-O)

**Datastructuur**: een systematische manier om data te organiseren en te benaderen.
**Algoritme**: een stap-voor-stapprocedure om een taak uit te voeren in een eindige tijd.

### Waarom niet gewoon de tijd meten?

Experimenteel meten (chronometreren) heeft drie nadelen:

1. Het resultaat hangt af van hardware en software.
2. Je test maar een beperkt aantal inputs.
3. Je moet het algoritme eerst volledig implementeren.

Daarom tellen we **primitieve operaties** (toekenning, vergelijking, rekenbewerking, array-toegang, methode-oproep, return) in functie van de inputgrootte *n*. We kijken naar de **worst case**: die geeft een bovengrens die altijd geldt.

### De zeven functies 🎯

Van snel naar traag:

| Big-O | Naam | Typisch voorbeeld | n = 1000 |
|---|---|---|---|
| O(1) | constant | `array[i]` | 1 |
| O(log n) | logaritmisch | binair zoeken | ± 10 |
| O(n) | lineair | één lus, zoeken in een lijst | 1000 |
| O(n log n) | n-log-n | goede sorteeralgoritmen | ± 10 000 |
| O(n²) | kwadratisch | twee geneste lussen, insertion sort | 1 000 000 |
| O(n³) | kubisch | drie geneste lussen | 10⁹ |
| O(2ⁿ) | exponentieel | alle deelverzamelingen | onhaalbaar |

### Definitie en rekenregels

f(n) is O(g(n)) als er constanten c > 0 en n₀ ≥ 1 bestaan zodat **f(n) ≤ c · g(n) voor alle n ≥ n₀**.

- Laat constante factoren weg: 5n → O(n).
- Laat lagere termen weg: 3n² + 100n + 7 → O(n²).
- Na elkaar: **optellen** (de grootste wint). Genest: **vermenigvuldigen**.
- Halveer je het probleem in elke stap, dan is het O(log n).

```java
for (int i = 0; i < n; i++) { ... }                                  // O(n)
for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) { ... }      // O(n²)
for (int i = 0; i < n; i++) for (int j = 0; j <= i; j++) { ... }     // 1+2+...+n = n(n+1)/2 → O(n²)
for (int i = 1; i < n; i *= 2) { ... }                               // O(log n)
```

### Insertion sort als voorbeeld ✏️

```java
// File: InsertionSort.java
public class InsertionSort {
    public static void sort(int[] a) {
        for (int i = 1; i < a.length; i++) {
            int current = a[i];
            int j = i - 1;
            while (j >= 0 && a[j] > current) {
                a[j + 1] = a[j];     // schuif grotere waarden op
                j--;
            }
            a[j + 1] = current;
        }
    }
}
```

- **Best case**: al gesorteerd, de while-lus draait nooit → O(n).
- **Worst case**: omgekeerd gesorteerd → 1 + 2 + … + (n−1) = n(n−1)/2 → **O(n²)**.

---

## 2. Basisdatastructuren: array en gelinkte lijst

Er zijn maar twee basisbouwstenen. Alle andere structuren worden ermee gebouwd.

### 2.1 Array

Elementen staan naast elkaar in het geheugen. Het adres van element *i* wordt berekend (startadres + i × grootte), daarom is toegang op index **O(1)**.

| Bewerking | Complexiteit | Waarom |
|---|---|---|
| Lezen/schrijven op index | O(1) | adres is te berekenen |
| Achteraan toevoegen (plaats vrij) | O(1) | |
| Vooraan of tussenin toevoegen/verwijderen | O(n) | elementen moeten opschuiven |
| Zoeken (ongesorteerd) | O(n) | |
| Zoeken (gesorteerd) | O(log n) | binair zoeken |

Nadeel: **vaste grootte**, vastgelegd bij het aanmaken.

⚠️ `int[] b = a;` kopieert enkel de **referentie**. Een echte kopie maak je met `Arrays.copyOf(a, a.length)` of `a.clone()`. Dat is nog altijd een *shallow copy*: bij een array van objecten verwijzen beide arrays naar dezelfde objecten.

**Oefening ShoppingCart** (max. 5 producten, geen gaten in de array) ✏️

```java
// File: ShoppingCart.java
public class ShoppingCart {
    private static final int MAX_PRODUCTS = 5;
    private final String[] products = new String[MAX_PRODUCTS];
    private int size = 0;

    public void add(String product) {
        if (size == MAX_PRODUCTS) throw new IllegalStateException("Cart is full");
        products[size++] = product;
    }

    public void remove(int index) {
        if (index < 0 || index >= size) throw new IndexOutOfBoundsException("Index: " + index);
        for (int i = index; i < size - 1; i++) products[i] = products[i + 1];
        products[--size] = null;            // laatste cel vrijmaken voor de garbage collector
    }

    public int size() { return size; }
    public String get(int index) { return products[index]; }
}
```

### 2.2 Enkel gelinkte lijst

Elke **knoop** (`Node`) bevat data en een verwijzing `next` naar de volgende. De lijst onthoudt `head` en eventueel `tail`.

```
head → [A|•] → [B|•] → [C|null] ← tail
```

✏️ **Volledige implementatie met tail**

```java
// File: SingleLinkedList.java
import java.util.NoSuchElementException;

public class SingleLinkedList<E> {
    private static class Node<E> {
        E data;
        Node<E> next;
        Node(E data, Node<E> next) { this.data = data; this.next = next; }
    }

    private Node<E> head;
    private Node<E> tail;
    private int size;

    public boolean isEmpty() { return size == 0; }
    public int size() { return size; }

    public void addFirst(E e) {                    // O(1)
        head = new Node<>(e, head);
        if (tail == null) tail = head;             // lijst was leeg
        size++;
    }

    public void addLast(E e) {                     // O(1) dankzij tail
        Node<E> node = new Node<>(e, null);
        if (isEmpty()) head = node;
        else tail.next = node;
        tail = node;
        size++;
    }

    public E removeFirst() {                       // O(1)
        if (isEmpty()) throw new NoSuchElementException();
        E data = head.data;
        head = head.next;
        if (head == null) tail = null;             // lijst is nu leeg
        size--;
        return data;
    }

    public E removeLast() {                        // O(n): voorlaatste moet gezocht worden
        if (isEmpty()) throw new NoSuchElementException();
        if (size == 1) return removeFirst();
        Node<E> previous = head;
        while (previous.next != tail) previous = previous.next;
        E data = tail.data;
        previous.next = null;
        tail = previous;
        size--;
        return data;
    }
}
```

🎯 **Waarom blijft `removeLast` O(n), zelfs met een tail?** Je weet wel wat de laatste knoop is, maar je hebt de **voorlaatste** nodig om die de nieuwe tail te maken. Een enkel gelinkte lijst kan niet achteruit, dus moet je van voren af aan lopen.

### 2.3 Dubbel gelinkte lijst met sentinels

Elke knoop heeft ook een `prev`. **Sentinels** (header en trailer) zijn lege wachtknopen aan het begin en het einde. Voordeel: elke echte knoop heeft altijd twee buren, dus vallen de speciale gevallen "lege lijst" en "eerste/laatste knoop" weg.

```
header ⇄ [A] ⇄ [B] ⇄ [C] ⇄ trailer
```

✏️

```java
// File: DoubleLinkedList.java
import java.util.NoSuchElementException;

public class DoubleLinkedList<E> {
    private static class Node<E> {
        E data;
        Node<E> prev, next;
        Node(E data, Node<E> prev, Node<E> next) {
            this.data = data; this.prev = prev; this.next = next;
        }
    }

    private final Node<E> header = new Node<>(null, null, null);
    private final Node<E> trailer = new Node<>(null, header, null);
    private int size;

    public DoubleLinkedList() { header.next = trailer; }

    public boolean isEmpty() { return size == 0; }
    public int size() { return size; }

    public void addFirst(E e) { addBetween(e, header, header.next); }
    public void addLast(E e)  { addBetween(e, trailer.prev, trailer); }

    public E removeFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        return remove(header.next);
    }

    public E removeLast() {
        if (isEmpty()) throw new NoSuchElementException();
        return remove(trailer.prev);
    }

    private void addBetween(E e, Node<E> before, Node<E> after) {
        Node<E> node = new Node<>(e, before, after);
        before.next = node;
        after.prev = node;
        size++;
    }

    private E remove(Node<E> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        size--;
        return node.data;
    }
}
```

### 2.4 Vergelijking 🎯

| Bewerking | Array | Enkel gelinkt | Enkel + tail | Dubbel gelinkt |
|---|---|---|---|---|
| Vooraan toevoegen | O(n) | O(1) | O(1) | O(1) |
| Vooraan verwijderen | O(n) | O(1) | O(1) | O(1) |
| Achteraan toevoegen | O(1) | O(n) | **O(1)** | O(1) |
| Achteraan verwijderen | O(1) | O(n) | **O(n)** | **O(1)** |
| Toegang op index | **O(1)** | O(n) | O(n) | O(n) |
| Zoeken op waarde | O(n) | O(n) | O(n) | O(n) |

Een gelinkte lijst groeit onbeperkt, maar gebruikt per element extra geheugen voor de verwijzingen.

**Circulaire gelinkte lijst**: `tail.next` wijst naar `head`. Je hoeft dan enkel `tail` bij te houden (`head = tail.next`). `rotate()` is gewoon `tail = tail.next` → O(1). Handig voor round robin.

---

## 3. Abstracte datatypes (ADT)

Een **ADT** beschrijft **wat** je met data kan doen (welke operaties), niet **hoe**. In Java druk je dat uit met een **interface**. Een datastructuur is de concrete implementatie.

| ADT | Principe | Belangrijkste operaties | Goede implementatie |
|---|---|---|---|
| **Stack** | LIFO (last in, first out) | `push`, `pop`, `top` | array (achteraan) of enkel gelinkt (vooraan) |
| **Queue** | FIFO (first in, first out) | `enqueue`, `dequeue`, `first` | circulaire array of enkel gelinkt + tail |
| **Priority queue** | laagste prioriteit eerst | `insert`, `removeMin`, `min` | heap |
| **Deque** | beide uiteinden | `addFirst/Last`, `removeFirst/Last` | circulaire array of dubbel gelinkt |
| **List** | volgorde + index | `get(i)`, `set(i,e)`, `add(i,e)`, `remove(i)` | dynamische array |
| **Map** | unieke sleutel → waarde | `put`, `get`, `remove` | hashtable |
| **Set** | unieke elementen | `add`, `contains`, `remove` | hashtable |

Voorbeelden: undo-knop en terugknop van de browser (stack), printerwachtrij (queue), spoeddienst (priority queue).

### Alles met uitvoeringstijd O(1) waar het kan 🎯

- **Stack op een array**: top = achteraan. Vooraan zou alles moeten opschuiven, dus O(n).
- **Stack op een enkel gelinkte lijst**: top = vooraan. Achteraan verwijderen zou O(n) zijn.
- **Queue op een enkel gelinkte lijst + tail**: achteraan toevoegen, **vooraan verwijderen**. Omgekeerd zou `removeLast` O(n) zijn.
- **Queue op een array**: gebruik een **circulaire array**. Anders moet bij elke `dequeue` alles opschuiven.

✏️ **Queue op een circulaire array**

```java
// File: ArrayQueue.java
import java.util.NoSuchElementException;

public class ArrayQueue<E> {
    private final E[] data;
    private int front = 0;
    private int size = 0;

    @SuppressWarnings("unchecked")
    public ArrayQueue(int capacity) { data = (E[]) new Object[capacity]; }

    public boolean isEmpty() { return size == 0; }

    public void enqueue(E e) {
        if (size == data.length) throw new IllegalStateException("Queue is full");
        data[(front + size) % data.length] = e;     // modulo laat de index terug naar 0 springen
        size++;
    }

    public E dequeue() {
        if (isEmpty()) throw new NoSuchElementException();
        E e = data[front];
        data[front] = null;
        front = (front + 1) % data.length;
        size--;
        return e;
    }
}
```

### Priority queue: twee eenvoudige versies

| | `insert` | `removeMin` |
|---|---|---|
| Ongesorteerde lijst | O(1) | O(n) |
| Gesorteerde lijst | O(n) | O(1) |
| **Heap** | O(log n) | O(log n) |

### Records

Een `record` is een korte, onveranderlijke dataklasse. De compiler maakt zelf de constructor, de accessors (`p.name()`, dus zonder `get`), `equals`, `hashCode` en `toString`.

```java
public record Person(String name, int age) {
    public Person {                                       // compacte constructor
        if (age < 0) throw new IllegalArgumentException("age < 0");
    }
}
```

⚠️ Een record is maar *shallow* immutable: zit er een `List` in, dan kan de inhoud van die lijst nog wijzigen. Maak dus een kopie met `List.copyOf(...)`.

---

## 4. Java Collections: interfaces

```
Iterable
 └─ Collection
     ├─ SequencedCollection ── List, Deque
     ├─ Queue ── Deque
     └─ Set ── SortedSet ── NavigableSet
Map ── SortedMap ── NavigableMap      (Map is GEEN Collection!)
```

### Iterator

`Iterable` heeft één abstracte methode: `iterator()`. Daardoor werkt een for-eachlus.

| `Iterator` | Betekenis |
|---|---|
| `hasNext()` | is er nog een volgende? |
| `next()` | geef het volgende element |
| `remove()` | verwijder het laatst teruggegeven element |

⚠️ Verwijder nooit via de collection zelf in een for-eachlus: dat geeft een `ConcurrentModificationException`. Gebruik `iterator.remove()` of `removeIf(...)`.

```java
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    if (it.next().startsWith("A")) it.remove();
}
names.removeIf(n -> n.startsWith("A"));      // korter
```

`ListIterator` (enkel bij List) kan ook **achteruit** (`hasPrevious`, `previous`) en kan elementen **toevoegen** en **wijzigen** (`add`, `set`).

### Queue: twee reeksen methodes 🎯

| Actie | Gooit exception | Geeft speciale waarde |
|---|---|---|
| Toevoegen | `add(e)` | `offer(e)` → false |
| Verwijderen | `remove()` | `poll()` → null |
| Bekijken | `element()` | `peek()` → null |

### Deque

| | Vooraan (exception / waarde) | Achteraan (exception / waarde) |
|---|---|---|
| Toevoegen | `addFirst` / `offerFirst` | `addLast` / `offerLast` |
| Verwijderen | `removeFirst` / `pollFirst` | `removeLast` / `pollLast` |
| Bekijken | `getFirst` / `peekFirst` | `getLast` / `peekLast` |

🎯 **Een interface `Stack` bestaat niet in Java.** Er is wel een oude klasse `Stack`, maar de JavaDoc raadt zelf aan om een `Deque` te gebruiken: `push(e)` = `addFirst`, `pop()` = `removeFirst`, `peek()` = `peekFirst`.

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.push(2);
stack.pop();      // 2
```

### Map

```java
Map<String, Integer> count = new HashMap<>();
count.put("a", 1);                          // overschrijft als de sleutel al bestaat
count.get("b");                             // null
count.getOrDefault("b", 0);                 // 0
count.merge("a", 1, Integer::sum);          // teller verhogen
for (Map.Entry<String, Integer> e : count.entrySet())
    System.out.println(e.getKey() + "=" + e.getValue());
```

Drie views: `keySet()` (Set), `values()` (Collection, want waarden mogen dubbel zijn), `entrySet()` (Set van entries). Een view is geen kopie: verwijder je iets uit de view, dan is het ook weg uit de map.

### Comparable vs. Comparator 🎯

| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Methode | `int compareTo(T o)` | `int compare(T a, T b)` |
| Waar | in de klasse zelf | aparte klasse of lambda |
| Aantal volgordes | één: de **natuurlijke ordening** | zoveel je wil |
| Gebruik | `Collections.sort(list)` | `list.sort(comparator)` |

Resultaat: negatief = eerste komt eerst, 0 = gelijk, positief = tweede komt eerst.

```java
list.sort(Comparator.comparing(Person::name));
list.sort(Comparator.comparingInt(Person::age).reversed().thenComparing(Person::name));
```

⚠️ Schrijf niet `return a.age - b.age;`: dat kan overflowen. Gebruik `Integer.compare(a.age, b.age)`.

---

## 5. Java Collections: implementaties

### 5.1 ArrayList: dynamische array 🎯

- Intern: `Object[] elementData` + `int size`.
- `new ArrayList<>()` start met een **lege** array (capaciteit 0). Pas bij de eerste `add` wordt dat **10**.
- Is de array vol, dan groeit hij met **50 %**: 10 → 15 → 22 → 33 … Er komt een nieuwe array en alles wordt gekopieerd.
- `new ArrayList<>(100)`: zelf de startcapaciteit kiezen als je weet hoeveel er komt.

**Amortized analysis.** Eén `add` is worst case O(n), want soms moet er gekopieerd worden. Dat gebeurt zelden: *n* keer toevoegen kost samen O(n). Verdeeld over alle oproepen is dat gemiddeld **O(1) per add**: *amortized* O(1).

✏️ **Dynamische array (oefening 9)**

```java
// File: DynamicArray.java
import java.util.Arrays;

public class DynamicArray<E> {
    private Object[] elements = new Object[10];
    private int size;

    public void add(E e) {
        if (size == elements.length)
            elements = Arrays.copyOf(elements, elements.length + elements.length / 2);   // +50 %
        elements[size++] = e;
    }

    @SuppressWarnings("unchecked")
    public E get(int index) {
        if (index < 0 || index >= size) throw new IndexOutOfBoundsException("Index: " + index);
        return (E) elements[index];
    }

    public int size() { return size; }
}
```

### 5.2 LinkedList

Dubbel gelinkte lijst die `List` **en** `Deque` implementeert. Zoeken op index start aan de dichtste kant, maar blijft worst case n/2 stappen → O(n).

Kies ze enkel als je vaak vooraan toevoegt of verwijdert **en** geen index nodig hebt.

**Round Robin Scheduler (oefening 10)**: elk proces krijgt om de beurt een tijdslot. Neem het voorste proces, voer een stap uit en zet het achteraan terug als het niet klaar is.

```java
// File: RoundRobinScheduler.java
import java.util.LinkedList;
import java.util.Queue;

public class RoundRobinScheduler {
    public static class Process {
        final String name;
        private int remainingSteps;
        Process(String name, int steps) { this.name = name; this.remainingSteps = steps; }
        void execute() { remainingSteps--; }
        boolean isFinished() { return remainingSteps <= 0; }
    }

    private final Queue<Process> processes = new LinkedList<>();

    public void add(Process p) { processes.offer(p); }

    /** Voert één stap uit en geeft de naam van het proces terug, of null als er geen meer is. */
    public String step() {
        Process current = processes.poll();
        if (current == null) return null;
        current.execute();
        if (!current.isFinished()) processes.offer(current);
        return current.name;
    }
}
```

### 5.3 ArrayDeque: circulaire dynamische array 🎯

- `head` = index van het **eerste element**.
- `tail` = index waar het **volgende** element komt. Dus `elements[tail]` is altijd `null` en het laatste element staat op `tail - 1`.
- Er is altijd minstens één lege cel. Daarom maakt de lege constructor een array van **16 + 1**.
- `addFirst` op een lege deque plaatst het element op index 16: `head` loopt "achteruit" rond.
- Als `head == tail` na een toevoeging, dan is de array vol en wordt hij meteen uitgebreid: **verdubbelen** onder 64 elementen, daarna **+50 %**.
- Beide uiteinden O(1) (amortized).

`ArrayDeque` is de beste keuze voor een stack en een deque. Ze laat geen `null` toe.

### 5.4 HashMap en hashtable 🎯

Een **hashtable** is een array waarbij de **hashfunctie** de sleutel omzet naar een index.

```
sleutel → hashCode() → omrekenen naar 0..capaciteit-1 → bucket
```

| Begrip | Betekenis |
|---|---|
| **Bucket** | één plaats in de array, kan meerdere entries bevatten |
| **Collision** | twee sleutels komen in dezelfde bucket terecht |
| **Oplossing** | elke `Node` heeft een `next`: een gelinkte lijst per bucket |
| **Capaciteit** | aantal buckets |
| **Laadfactor** | aantal elementen / capaciteit. Standaard **0,75**; daarboven verdubbelt de tabel |

Te lage laadfactor = geheugen verspild. Te hoge = veel collisions, dus trager.

`put`, `get`, `remove`, `containsKey`: **O(1)**. `containsValue`: **O(n)**, want je kan niet hashen op een waarde.

✏️ **Eenvoudige hashtable (oefening 12)**

```java
// File: SimpleHashMap.java
import java.util.Objects;

public class SimpleHashMap<K, V> {
    private static class Node<K, V> {
        final K key;
        V value;
        Node<K, V> next;
        Node(K key, V value, Node<K, V> next) { this.key = key; this.value = value; this.next = next; }
    }

    @SuppressWarnings("unchecked")
    private final Node<K, V>[] buckets = (Node<K, V>[]) new Node[16];

    private int indexFor(K key) {
        return Math.floorMod(Objects.hashCode(key), buckets.length);  // hashCode kan negatief zijn
    }

    public void put(K key, V value) {
        int i = indexFor(key);
        for (Node<K, V> n = buckets[i]; n != null; n = n.next)
            if (Objects.equals(n.key, key)) { n.value = value; return; }   // sleutel bestaat al
        buckets[i] = new Node<>(key, value, buckets[i]);
    }

    public V get(K key) {
        for (Node<K, V> n = buckets[indexFor(key)]; n != null; n = n.next)
            if (Objects.equals(n.key, key)) return n.value;
        return null;
    }
}
```

### 5.5 equals en hashCode 🎯

**Contract van `equals`**: reflexief, symmetrisch, transitief, consistent, en `x.equals(null)` is altijd false.

**Contract van `hashCode`**:

1. Consistent: zelfde object, zelfde hashcode zolang het niet wijzigt.
2. **`a.equals(b)` ⇒ `a.hashCode() == b.hashCode()`**.
3. Het omgekeerde geldt **niet**: gelijke hashcodes betekenen enkel dezelfde bucket.

**Waarom altijd samen overschrijven?** Doe je enkel `equals`, dan krijgen twee gelijke objecten een verschillende hashcode. Ze komen in een andere bucket en `contains` vindt het object niet meer.

```java
// File: Student.java
import java.util.Objects;

public class Student {
    private final int id;
    private final String lastName;

    public Student(int id, String lastName) { this.id = id; this.lastName = lastName; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Student other = (Student) o;
        return id == other.id && Objects.equals(lastName, other.lastName);
    }

    @Override
    public int hashCode() { return Objects.hash(id, lastName); }
}
```

### 5.6 De varianten

| Klasse | Intern | Volgorde | add / contains / remove |
|---|---|---|---|
| `HashSet` | HashMap met dummy waarden | geen | O(1) |
| `LinkedHashSet` | LinkedHashMap | **volgorde van toevoegen** | O(1) |
| `TreeSet` | gebalanceerde binaire boom | **gesorteerd** | O(log n) |
| `HashMap` | hashtable | geen | O(1) |
| `LinkedHashMap` | hashtable + dubbel gelinkte lijst (`before`, `after`) | volgorde van toevoegen | O(1) |
| `TreeMap` | gebalanceerde binaire boom | gesorteerd op sleutel | O(log n) |
| `PriorityQueue` | heap in een array | kleinste vooraan | O(log n), `peek` O(1), `contains` O(n) |

⚠️ `TreeSet` gebruikt `compareTo`/`compare`, niet `equals`. Geeft `compare` 0, dan ziet de set ze als hetzelfde element. Zorg dus dat beide overeenkomen: `compareTo == 0` ⇔ `equals` true.

⚠️ Een `PriorityQueue` afdrukken of met for-each overlopen geeft **niet** de gesorteerde volgorde. Enkel herhaald `poll()` doet dat.

---

## 6. Immutable klassen

Zit een object in een `HashSet` en verander je daarna een veld dat in `hashCode` gebruikt wordt, dan wijst de nieuwe hashcode naar een andere bucket. Het object zit er nog in, maar `contains` en `remove` vinden het niet meer.

**Recept** 🎯✏️

1. Maak de klasse `final` (geen subklassen).
2. Geen setters. Een "wijziging" geeft een **nieuw object** terug.
3. Alle velden `private final`.
4. Bij muteerbare velden: **defensieve kopie** in de constructor **en** in de getter.

```java
// File: ImmutableRace.java
import java.util.ArrayList;
import java.util.List;

public final class ImmutableRace {
    private final String name;
    private final List<String> drivers;

    public ImmutableRace(String name, List<String> drivers) {
        this.name = name;
        this.drivers = List.copyOf(drivers);      // kopie die ook niet wijzigbaar is
    }

    public String getName() { return name; }
    public List<String> getDrivers() { return drivers; }

    public ImmutableRace withDriver(String driver) {
        List<String> copy = new ArrayList<>(drivers);
        copy.add(driver);
        return new ImmutableRace(name, copy);
    }
}
```

⚠️ `List.copyOf` kopieert de lijst, niet de objecten erin. Zijn die muteerbaar, kopieer dan ook elk object (*deep immutability*). `Collections.unmodifiableList(list)` is maar een **view**: wie de originele lijst nog heeft, kan ze blijven wijzigen.

Voordelen: veilig als sleutel in een map, veilig met meerdere threads, makkelijker te begrijpen. Voorbeeld: `String`.

---

## 7. Trees

Een **tree** is een **niet-lineaire**, hiërarchische structuur.

| Begrip | Betekenis |
|---|---|
| Root | bovenste node, zonder parent (level 0) |
| Leaf | node zonder children |
| Internal node | node met minstens één child |
| Siblings | nodes met dezelfde parent |
| Edge | verbinding tussen parent en child |
| Ancestor / descendant | alles erboven op het pad naar de root / alles eronder |
| **Depth** van een node | aantal edges **omhoog** tot de root. Root = 0 |
| **Height** van een node | langste pad **omlaag** tot een leaf. Leaf = 0 |
| Height van de tree | height van de root |

**Soorten** 🎯

- **Binair**: elke node heeft maximaal 2 children.
- **Complete**: elk niveau is vol, behalve eventueel het laatste, en dat is van links naar rechts gevuld.
- **Binary search tree (BST)**: links alles kleiner, rechts alles groter, voor **elke** node.
- **Gebalanceerd**: voor elke node verschilt de hoogte van links en rechts maximaal 1.

### Zoeken: waarom O(log n), en wanneer niet?

Bij elke stap valt één subtree weg. In een gebalanceerde boom halveer je zo de zoekruimte: O(log n). Voeg je **gesorteerde data** toe (1, 2, 3, 4 …), dan hangt alles aan één kant. De boom is dan eigenlijk een gelinkte lijst: **O(n)**. AVL- en red-blacktrees herstellen zelf het evenwicht (implementatie niet te kennen).

| | Ongesorteerde array | Gesorteerde array | Gebalanceerde BST |
|---|---|---|---|
| add | O(1) | O(n) | O(log n) |
| remove | O(n) | O(n) | O(log n) |
| contains | O(n) | O(log n) | O(log n) |

### BST iteratief (oefening 14) ✏️

```java
// File: BinarySearchTree.java
import java.util.*;

public class BinarySearchTree {
    private static class Node {
        final int value;
        Node left, right;
        Node(int value) { this.value = value; }
    }

    private Node root;

    public boolean insert(int value) {
        if (root == null) { root = new Node(value); return true; }
        Node current = root;
        while (true) {
            if (value == current.value) return false;          // geen duplicaten
            if (value < current.value) {
                if (current.left == null) { current.left = new Node(value); return true; }
                current = current.left;
            } else {
                if (current.right == null) { current.right = new Node(value); return true; }
                current = current.right;
            }
        }
    }

    public boolean contains(int value) {
        Node current = root;
        while (current != null) {
            if (value == current.value) return true;
            current = value < current.value ? current.left : current.right;
        }
        return false;
    }

    public int min() {
        if (root == null) throw new NoSuchElementException();
        Node current = root;
        while (current.left != null) current = current.left;
        return current.value;
    }

    public int max() {
        if (root == null) throw new NoSuchElementException();
        Node current = root;
        while (current.right != null) current = current.right;
        return current.value;
    }

    /** Breedte eerst: met een queue. */
    public List<Integer> levelOrder() {
        List<Integer> result = new ArrayList<>();
        Queue<Node> queue = new ArrayDeque<>();
        if (root != null) queue.offer(root);
        while (!queue.isEmpty()) {
            Node n = queue.poll();
            result.add(n.value);
            if (n.left != null) queue.offer(n.left);
            if (n.right != null) queue.offer(n.right);
        }
        return result;
    }

    /** Diepte eerst: met een stack. Rechts eerst pushen, zodat links eerst afgehandeld wordt. */
    public List<Integer> preOrder() {
        List<Integer> result = new ArrayList<>();
        Deque<Node> stack = new ArrayDeque<>();
        if (root != null) stack.push(root);
        while (!stack.isEmpty()) {
            Node n = stack.pop();
            result.add(n.value);
            if (n.right != null) stack.push(n.right);
            if (n.left != null) stack.push(n.left);
        }
        return result;
    }

    /** Gesorteerd, recursief. */
    public List<Integer> inOrder() {
        List<Integer> result = new ArrayList<>();
        inOrder(root, result);
        return result;
    }

    private void inOrder(Node n, List<Integer> result) {
        if (n == null) return;
        inOrder(n.left, result);
        result.add(n.value);
        inOrder(n.right, result);
    }

    public int height() { return height(root); }
    private int height(Node n) {
        return n == null ? -1 : 1 + Math.max(height(n.left), height(n.right));
    }
}
```

### Traversals 🎯

Voor de boom uit de cursus:

```
            25
        /        \
      20          27
     /  \        /  \
   15    22    26    30
                    /  \
                  29    32
```

| Traversal | Volgorde | Resultaat |
|---|---|---|
| Level-order (breedte eerst) | niveau per niveau | 25 20 27 15 22 26 30 29 32 |
| Pre-order (diepte eerst) | node, links, rechts | 25 20 15 22 27 26 30 29 32 |
| In-order | links, node, rechts | 15 20 22 25 26 27 29 30 32 (**gesorteerd**) |

### Boom in een array

| Van node op index *i* | Formule |
|---|---|
| Linkerkind | 2i + 1 |
| Rechterkind | 2i + 2 |
| Parent | ⌊(i − 1) / 2⌋ |

Bij een onvolledige boom ontstaan gaten (geheugenverlies). Bij een **complete** boom niet: daarom werkt dit perfect voor een heap.

---

## 8. Heaps

Een heap voldoet aan twee eigenschappen 🎯:

1. Het is een **complete binaire boom**.
2. **Heap-eigenschap**: in een min-heap is elke node ≤ zijn children, in een max-heap ≥.

Het minimum (of maximum) staat dus altijd in de **root**, op index 0. Een heap is *zwak geordend*: tussen links en rechts is er geen volgorde. Zoeken naar een willekeurige waarde is daarom O(n).

| | BST | Heap |
|---|---|---|
| Ordening | links < node < rechts | enkel parent t.o.v. child |
| Zoeken | O(log n) | O(n) |
| Minimum bekijken | O(log n) | **O(1)** |
| Gesorteerd overlopen | ja (in-order) | nee |

**Toevoegen (heapify-up)**: zet het element op de eerste vrije plaats achteraan. Wissel met de parent zolang de volgorde fout is.
**Verwijderen (heapify-down)**: neem de root weg, zet het **laatste** element in de root. Wissel met het **kleinste** kind (min-heap) of het **grootste** (max-heap) tot het klopt.

Beide maximaal de hoogte van de boom: **O(log n)**.

✏️ **Priority queue op een min-heap (oefening 16)**

```java
// File: MinHeap.java
import java.util.Arrays;
import java.util.NoSuchElementException;

public class MinHeap {
    private int[] heap = new int[8];
    private int size;

    public void add(int value) {
        if (size == heap.length) heap = Arrays.copyOf(heap, heap.length * 2);
        int i = size++;
        while (i > 0 && heap[(i - 1) / 2] > value) {   // parent zakt, waarde pas op het einde plaatsen
            heap[i] = heap[(i - 1) / 2];
            i = (i - 1) / 2;
        }
        heap[i] = value;
    }

    public int peek() {
        if (size == 0) throw new NoSuchElementException();
        return heap[0];
    }

    public int remove() {
        int min = peek();
        int last = heap[--size];
        int i = 0;
        while (2 * i + 1 < size) {
            int child = 2 * i + 1;
            if (child + 1 < size && heap[child + 1] < heap[child]) child++;   // kleinste kind
            if (last <= heap[child]) break;
            heap[i] = heap[child];
            i = child;
        }
        heap[i] = last;
        return min;
    }

    public boolean isEmpty() { return size == 0; }
}
```

**Efficiënt omwisselen**: een swap kost 3 kopieën. Onthoud de waarde in een variabele, schuif de andere op en plaats de waarde pas op het einde. Zo worden 3 swaps (9 kopieën) maar 5 kopieën. De code hierboven doet dat.

---

## 9. Recursie

Een methode is **recursief** als ze zichzelf oproept. Drie kenmerken 🎯:

1. Ze roept zichzelf op.
2. Elke oproep maakt het probleem **eenvoudiger**.
3. Er is een **base case** die de herhaling stopt.

Zonder bereikbare base case krijg je een `StackOverflowError`.

```java
// File: Recursion.java
public class Recursion {
    public static long factorial(int n) {
        if (n < 0) throw new IllegalArgumentException("n < 0");
        if (n == 0) return 1;                      // base case
        return n * factorial(n - 1);               // eenvoudiger probleem
    }

    public static String reverse(String s) {
        return s.isEmpty() ? "" : reverse(s.substring(1)) + s.charAt(0);
    }

    public static int binarySearch(int[] a, int target, int low, int high) {
        if (low > high) return -1;
        int mid = low + (high - low) / 2;
        if (a[mid] == target) return mid;
        return a[mid] < target
                ? binarySearch(a, target, mid + 1, high)
                : binarySearch(a, target, low, mid - 1);
    }
}
```

`factorial(4)` = 4 · f(3) = 4 · 3 · f(2) = 4 · 3 · 2 · f(1) = 4 · 3 · 2 · 1 · f(0) = 24.

**Recursie of iteratie?** Recursie is meestal **minder efficiënt**: elke oproep neemt plaats op de call stack. Je gebruikt ze omdat de oplossing vaak eenvoudiger en leesbaarder is, vooral bij structuren die zelf recursief zijn. Elke subtree is opnieuw een tree.

**Vast patroon bij lijsten en bomen**: een publieke methode zonder parameter, die een private methode met de startknoop oproept.

```java
public Node getLast() { return isEmpty() ? null : getLast(head); }

private Node getLast(Node node) {
    return node.getNext() == null ? node : getLast(node.getNext());
}
```

---

## 10. Clean Code

**Boy scout rule**: laat de code altijd iets netter achter dan je ze vond. Code wordt één keer geschreven en vaak gelezen.

### Namen

| Regel | Slecht | Goed |
|---|---|---|
| Toon de bedoeling | `int d; // days` | `int elapsedTimeInDays` |
| Betekenisvol verschil | `order1`, `order2` | `currentOrder`, `previousOrder` |
| Geen noise words | `ProductInfo`, `ProductData` | `Product` |
| Geen encodings | `m_name`, `ICustomerService` | `name`, `CustomerService` |
| Uitspreekbaar en doorzoekbaar | `genymdhms`, `7` | `generationTimestamp`, `MAX_COURSES_PER_STUDENT` |
| Geen magic numbers | `* 9.81` | `* GRAVITATIONAL_CONSTANT` |
| Enum i.p.v. int-constanten | `STOP = 0` | `enum SpeedPreset { STOP, … }` |
| Eén woord per concept | `get`/`fetch`/`retrieve` door elkaar | overal `get` |

- Klassen: **zelfstandig naamwoord**. Methodes: **werkwoord**.
- Variabelen: grote scope → lange naam. Methodes omgekeerd: publiek → kort (`add`), private → lang en beschrijvend.

### Functies 🎯

- **Klein**: streef naar maximaal 5 regels, zeker onder 20. Inspringing maximaal 1 of 2 niveaus.
- **Doe één ding.** Test: kan je er nog een stuk uithalen met een zinvolle eigen naam? Dan doet ze te veel.
- **Eén abstractieniveau** per functie.
- **Argumenten**: 0 is ideaal, dan 1, dan 2. Vanaf 3: groepeer in een object of gebruik het **Builder-pattern**.
- **Geen flag arguments** (`book(customer, true)`): maak twee functies.
- **Geen side effects** en geen output arguments.
- **Command Query Separation**: ofwel iets doen (`void`), ofwel iets teruggeven, niet beide.
- **Exceptions in plaats van error codes.**
- **Geen `null` teruggeven**: geef een lege collectie of een `Optional`.
- **DRY**: don't repeat yourself. Verwijder dead code, git bewaart de geschiedenis.
- **Switch**: hoogstens één per selectietype, om polymorfe objecten te maken. Gebruik verder polymorfisme.

### Commentaar

Goed: juridisch, uitleg van de bedoeling, waarschuwing voor gevolgen, TODO, JavaDoc bij een publieke API.
Slecht: herhalen wat de code zegt, logboek van wijzigingen, uitgecommentarieerde code, commentaar bij sluitaccolades, verouderde info. **Commentaar maakt slechte code niet goed**: hernoem of splits liever.

### Opmaak en algemeen

- **Krantenprincipe**: het belangrijkste bovenaan, details onderaan. De oproeper staat boven de opgeroepen functie.
- Witregel tussen concepten; wat samenhoort, staat dicht bij elkaar. De teamafspraken gaan voor op je eigen voorkeur.
- Vermijd negaties: `if (isValid)` in plaats van `if (!isNotValid)`.
- `return age >= 18;` in plaats van `if … return true; else return false;`.
- Zet voorwaarden in een methode: `if (isEligibleForDiscount(customer))`.
- `"Joe".equals(name)` voorkomt een `NullPointerException`.
- Altijd accolades. **Fail fast**: controleer foute input meteen bovenaan.

### TDD: de drie wetten 🎯

1. Schrijf geen productiecode voordat je een **falende test** hebt.
2. Schrijf niet meer test dan nodig om te falen (niet compileren telt als falen).
3. Schrijf niet meer productiecode dan nodig om de test te laten slagen.

Cyclus: **red → green → refactor**.

```java
@Test
void givenFullCart_whenAdd_thenThrowsException() {
    ShoppingCart cart = new ShoppingCart();
    for (int i = 0; i < 5; i++) cart.add("p" + i);

    assertThatThrownBy(() -> cart.add("extra"))
            .isInstanceOf(IllegalStateException.class);
}
```

---

## 11. Lambda's en streams

**Functionele interface**: interface met exact **één abstracte methode** (default en static methodes mogen wel).
**Lambda**: korte implementatie daarvan: `(parameters) -> body`. Accolades en `return` mogen weg bij één regel.

Evolutie: aparte klasse → anonieme inwendige klasse → lambda → **methodereferentie**.

```java
names.sort(new Comparator<String>() {
    @Override public int compare(String a, String b) { return a.compareToIgnoreCase(b); }
});
names.sort((a, b) -> a.compareToIgnoreCase(b));
names.sort(String::compareToIgnoreCase);
```

| Interface | Descriptor | Methode |
|---|---|---|
| `Predicate<T>` | T → boolean | `test` |
| `Function<T,R>` | T → R | `apply` |
| `Consumer<T>` | T → void | `accept` |
| `Supplier<T>` | () → T | `get` |
| `UnaryOperator<T>` | T → T | `apply` |
| `BinaryOperator<T>` | (T, T) → T | `apply` |

**Geneste klassen**: een *inner class* (niet-static) hoort bij een object van de buitenklasse en kan aan zijn velden. Een *static nested class* kan dat niet en bestaat zelfstandig. `Node` in een gelinkte lijst is typisch `private static`.

### Streams

Een stream is een reeks elementen waarop je bewerkingen aaneenschakelt. Hij slaat niets op, wijzigt de bron niet en is maar **één keer** te gebruiken.

- **Tussenbewerkingen** geven een stream terug en zijn **lazy**: `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`.
- **Eindbewerkingen** starten het werk: `forEach`, `collect`, `toList`, `reduce`, `count`, `anyMatch`, `allMatch`, `noneMatch`, `findFirst`, `findAny`.

```java
List<String> result = people.stream()
        .filter(p -> p.age() >= 18)
        .sorted(Comparator.comparing(Person::name))
        .map(Person::name)
        .toList();

int total = numbers.stream().reduce(0, Integer::sum);       // met startwaarde: int
Optional<Integer> max = numbers.stream().reduce(Integer::max); // zonder: Optional
Map<Integer, List<Person>> byAge = people.stream().collect(Collectors.groupingBy(Person::age));
```

**Stateless** (`filter`, `map`) bekijkt elk element apart. **Stateful** (`sorted`, `distinct`, `limit`, `skip`) moet andere elementen onthouden.

---

## 12. Welke structuur kies ik?

| Ik wil … | Kies | Waarom |
|---|---|---|
| snel op index lezen | `ArrayList` | O(1) |
| stack of beide uiteinden | `ArrayDeque` | O(1), geen knopen in het geheugen |
| gewone wachtrij | `ArrayDeque` of `LinkedList` | O(1) |
| altijd de kleinste/dringendste eerst | `PriorityQueue` | O(log n) |
| dubbels weren | `HashSet` | O(1) |
| dubbels weren, volgorde van toevoegen houden | `LinkedHashSet` | O(1) |
| altijd gesorteerd en uniek | `TreeSet` | O(log n) |
| opzoeken via sleutel | `HashMap` | O(1) |
| opzoeken via sleutel, gesorteerd | `TreeMap` | O(log n) |

---

## 13. Zelftest

<details><summary>1. Waarom is <code>add</code> bij een ArrayList O(1) amortized en niet gewoon O(1)?</summary>

Meestal is er plaats en is het O(1). Is de interne array vol, dan komt er een nieuwe die 50 % groter is en moeten alle n elementen gekopieerd worden: O(n). Dat gebeurt zo zelden dat n toevoegingen samen O(n) kosten, dus gemiddeld O(1) per toevoeging.
</details>

<details><summary>2. Je implementeert een queue met een enkel gelinkte lijst met tail. Aan welke kant voeg je toe en waarom?</summary>

Achteraan toevoegen (O(1) dankzij tail) en vooraan verwijderen (O(1)). Omgekeerd zou verwijderen achteraan O(n) zijn, want je moet de voorlaatste knoop zoeken.
</details>

<details><summary>3. Wat gebeurt er als je enkel <code>equals</code> overschrijft en objecten in een HashSet steekt?</summary>

Twee gelijke objecten hebben dan verschillende hashcodes (uit `Object`) en komen meestal in een andere bucket. De set bewaart dan dubbels en `contains` met een gelijk object geeft false.
</details>

<details><summary>4. Wat is de complexiteit van <code>for (i = 0; i &lt; n; i++) for (j = 1; j &lt; n; j *= 2)</code>?</summary>

O(n log n): de buitenste lus n keer, de binnenste log₂ n keer.
</details>

<details><summary>5. Voeg 43, 10, 79, 90, 12, 54, 11, 9 en 50 toe aan een lege BST. Geef de level-order en de hoogte.</summary>

43 | 10 79 | 9 12 54 90 | 11 50. Level-order: 43 10 79 9 12 54 90 11 50. De hoogte is 3.
</details>

<details><summary>6. Waarom mag je een object in een HashSet niet meer wijzigen?</summary>

Als een veld wijzigt dat in `hashCode` zit, wijst de nieuwe hashcode naar een andere bucket. `contains` en `remove` zoeken op de verkeerde plaats. Oplossing: maak de klasse immutable.
</details>

<details><summary>7. Voeg 5, 3, 8, 1 toe aan een lege min-heap. Hoe ziet de array eruit?</summary>

[5] → [3, 5] → [3, 5, 8] → 1 komt op index 3, wisselt met 5 en dan met 3 → **[1, 3, 8, 5]**.
</details>

<details><summary>8. Verschil tussen <code>poll()</code> en <code>remove()</code> op een lege queue?</summary>

`poll()` geeft `null`, `remove()` gooit een `NoSuchElementException`.
</details>

<details><summary>9. Waarom heeft ArrayDeque altijd één lege cel nodig?</summary>

`tail` wijst naar de plaats van het volgende element, dus `elements[tail]` moet `null` zijn. Zonder lege cel zou `head == tail` zowel "leeg" als "vol" kunnen betekenen.
</details>

<details><summary>10. Wanneer kies je TreeMap boven HashMap?</summary>

Enkel als de sleutels gesorteerd moeten zijn (of als je bv. de kleinste sleutel nodig hebt). Anders is HashMap sneller: O(1) tegenover O(log n).
</details>

<details><summary>11. Is <code>public boolean pay(double amount)</code> clean?</summary>

Nee: de methode wijzigt de toestand én geeft een antwoord. Dat schendt Command Query Separation. Splits in `void pay(double amount)` en `boolean isPaid()`.
</details>
