![Okładka](/cover.png)

# Generowanie kodu za pomocą AI z nadzieją, że zadziała

Jak udawać prawdziwą pracę robiąc nic

---

# Spis treści

## Wstęp
Jak to wszystko zaczęło być zarówno łatwiejsze, jak i znacznie trudniejsze.

---

# Rozdział 1 — AI jako stażysta idealny (pod warunkiem nadzoru)

### 1.1. Dlaczego AI nie zastąpi programistów  
### 1.2. Jakie zadania AI robi świetnie  
### 1.3. Czego AI robić nie powinna (bo spłonie projekt)  

---

# Rozdział 2 — Sztuka pisania promptów

### 2.1. Prompt to nie zaklęcie — to specyfikacja  
### 2.2. Świetny prompt vs. zły prompt — przykłady  
### 2.3. Jak wytresować AI w 3 krokach  
### 2.4. Style pracy: pair programming, code-generation, refactoring

---

# Rozdział 3 — Generowanie kodu w TypeScript

### 3.1. AI jako generator boilerplate  
### 3.2. Tworzenie modułów, klas i interfejsów  
### 3.3. Generowanie typów z danych  
### 3.4. Kiedy AI pisze kod szybciej, ale gorzej — i odwrotnie

---

# Rozdział 4 — Refaktoryzacja z AI

### 4.1. Przepisywanie legacy: marzenie czy koszmar?  
### 4.2. Jak AI „upiększa” kod, ale psuje logikę  
### 4.3. Jak zmuszać AI do minimalnych zmian  
### 4.4. Techniki porównywania wersji i kontrolowania zmian

---

# Rozdział 5 — Debugowanie razem z modelem

### 5.1. AI jako gumowa kaczka na sterydach  
### 5.2. Jak dawać AI kontekst, który ma sens  
### 5.3. Debugowanie TypeScripta: case study  
### 5.4. Najczęstsze halucynacje i jak je wykrywać

---

# Rozdział 6 — Testy pisane automatycznie

### 6.1. AI jako generator testów jednostkowych  
### 6.2. Jak sprawić, by testy były realistyczne  
### 6.3. AI + Jest / Vitest / Playwright  
### 6.4. Najczęstsze błędy AI w testach

---

# Rozdział 7 — Automatyzacje i narzędzia AI w praktyce

### 7.1. GitHub Copilot — realne zastosowania  
### 7.2. ChatGPT / Claude / inne LLM-y — którego używać kiedy  
### 7.3. Workflows, makra i skrypty generowane przez AI  
### 7.4. Przykładowe integracje w projektach TS

---

# Rozdział 8 — Bezpieczeństwo i zaufanie do AI

### 8.1. Czy AI może przypadkiem wyciekać dane?  
### 8.2. Co robić, gdy AI generuje funkcje, które nie istnieją  
### 8.3. Modele a licencje open source  
### 8.4. Odpowiedzialność za kod napisany przez AI

---

# Rozdział 9 — Jak naprawdę pracować szybciej z AI

### 9.1. Co warto automatyzować  
### 9.2. Co nadal trzeba zrobić ręcznie  
### 9.3. Sztuka delegowania nudnych zadań modelom  
### 9.4. Produktywność senior developera 2.0

---

# Rozdział 10 — Przyszłość programowania z AI

### 10.1. Jak zmieni się praca devów w najbliższe 5 lat  
### 10.2. Jak się uczyć, żeby nie zostać w tyle  
### 10.3. Dlaczego seniorzy nadal będą potrzebni

---

# Zakończenie
Ostateczna odpowiedź na pytanie: czy ten kod faktycznie działa?

---

# Wstęp

Jeśli sięgasz po tę książkę, to znaczy, że coś w Twojej pracy zaczęło wyglądać podejrzanie znajomo.  
Być może:
- wkleiłeś kod wygenerowany przez AI i modliłeś się, żeby tym razem naprawdę działał,
- poprosiłeś model o refaktoryzację, a dostałeś elegancką wersję… zupełnie innej funkcji,
- a może debugowałeś pół dnia, żeby odkryć, że AI wymyśliła sobie metodę, która nie istnieje w żadnej bibliotece znanej ludzkości.

Jeśli przy którymkolwiek z tych punktów pokiwałeś głową — jesteś u siebie.

AI zmieniło sposób, w jaki programujemy.  
Nie jest już ciekawostką. Nie jest dodatkiem.  
To pełnoprawne narzędzie pracy — potężne, szybkie, ale kapryśne jak kot, który niby Cię lubi, ale jednak zrzuca rzeczy ze stołu.

Jako programiści znajdujemy się w momencie przełomowym:  
pierwszy raz w historii możemy delegować część kodowania… maszynie, która nie ma pełnego zrozumienia tego, co robi.

I właśnie dlatego ta książka powstała.

Chcę Ci pokazać:
- jak naprawdę pracować z AI,
- kiedy jej ufać, a kiedy traktować jak stażystę pierwszego dnia,
- jak dzięki niej pisać szybciej, ale nie gorzej,
- i jak nie dać się wkręcić w iluzję, że „AI wszystko załatwi”.

Bo prawda jest taka:  
**AI nie zastąpi programistów — ale da programistom supermoce.**

Pod warunkiem, że będziemy wiedzieć, jak z nich korzystać.

Gotowy?  
Przewróć stronę — i zobacz, co Twoja nowa gumowa kaczka na sterydach potrafi zrobić w TypeScripcie.


# 1.1. Dlaczego AI nie zastąpi programistów

Co jakiś czas w internecie wybucha panika:  
**„AI zabierze programistom pracę!”**

Brzmi to groźnie, ale w rzeczywistości jest to jeden z tych mitów, które wracają jak bumerang — głośny, efektowny, ale kompletnie oderwany od realiów.

AI potrafi pisać kod.  
Potrafi pisać go szybko.  
Zdarza jej się nawet pisać go ładnie.

Ale… nie potrafi *myśleć jak programista*.

Żeby napisać sensowny kod, trzeba czegoś więcej niż znajomości składni:

- zrozumienia kontekstu biznesowego,
- ogarnięcia zależności i architektury,
- przewidywania edge case’ów,
- świadomości konsekwencji zmian,
- doświadczenia zdobywanego latami,
- intuicji, która mówi „to się wysypie na produkcji o 3:47”.

AI tego nie ma.

Model generuje ciąg tokenów — statystycznie dopasowaną odpowiedź.  
Nie *rozumie* projektu, tylko go *symuluje*.

Dlatego AI jest świetnym narzędziem, ale fatalnym samodzielnym wykonawcą.

Zabierze Ci:
- nudę,
- powtarzalne zadania,
- boilerplate,
- żmudne przepisywanie struktur.

Ale nie zabierze:
- decyzji architektonicznych,
- odpowiedzialności za projekt,
- analizy wymagań,
- projektowania API,
- debugowania sytuacji, które nie mieszczą się w szkolnych przykładach,
- myślenia abstrakcyjnego.

I bardzo dobrze.

To nie jest moment, w którym programiści powinni się bać AI.  
To moment, w którym powinniśmy zacząć jej używać tak, jak używamy kompilatorów, GitHuba czy frameworków:  
**jako narzędzia, które pozwala robić więcej w krótszym czasie.**

AI nie zastąpi programisty.  
Ale programista, który używa AI, zastąpi pięciu takich, którzy tego nie robią.

I właśnie o tym jest ta książka.

# 1.2. Jakie zadania AI robi świetnie

Skoro ustaliliśmy już, że AI nie zabierze Ci pracy, to czas na przyjemniejszą część:  
**czego możesz jej bez obaw delegować.**

Bo jeśli traktujesz AI jak stażystę, to jest to najzdolniejszy, najszybszy i najbardziej odporny na wypalenie stażysta, jakiego możesz dostać.  
Tylko trzeba wiedzieć, *do czego* go użyć.

---

## **1. AI jest mistrzem powtarzalnych schematów**

Boilerplate?  
Interfejsy powtarzane w 12 odmianach?  
Klasy DTO z minimalnymi różnicami?

AI robi to błyskawicznie i bez narzekań.

Dajesz przykład → generujesz 30 wariantów → gotowe.

---

## **2. Dokumentacja, której nikt normalny nie chce pisać**

Modele *kochają* dokumentować:
- endpointy,
- funkcje,
- moduły,
- README,
- changelogi,
- wiki projektową.

To, co dla ludzi jest karą, dla AI jest chwilą relaksu.  
Pozwól jej sobie ulżyć.

---

## **3. Wyjaśnianie skomplikowanego kodu**

Masz 600 linii legacy, które wyglądają, jakby ktoś je pisał pod presją zegara i płonącego serwera?

Wklej je do modelu.

AI:
- opisze logikę,
- znajdzie zależności,
- streści działanie funkcji,
- czasem zasugeruje uproszczenia.

To działa często lepiej niż najlepszy code review.

---

## **4. Generowanie pomysłów i wariantów**

Szukasz architektury?  
Potrzebujesz trzech możliwych podejść?  
Nie masz pomysłu na strukturę modułu?

AI jest jak kolega z zespołu, który wypił za dużo kawy:
- podaje warianty w sekundę,
- myśli szeroko,
- czasem przesadza, ale zawsze coś wybierzesz.

---

## **5. Konwersje struktur danych**

To jest supermoc, o której wielu devów zapomina.

AI potrafi świetnie konwertować:
- JSON → interfejsy TypeScript,
- OpenAPI → modele i endpointy,
- SQL → typy i selektory,
- CSV → obiekty,
- HTML → JSX,
- „coś” → „cokolwiek”.

To, co normalnie zajmuje kilkanaście minut, tu trwa kilka sekund.

---

## **6. Generowanie testów**

Przy odpowiednim kontekście AI potrafi pisać:
- testy jednostkowe,
- testy integracyjne,
- scenariusze end-to-end.

Nie zawsze idealnie, ale:
- pokrycie rośnie,
- struktura jest uporządkowana,
- a Ty oszczędzasz masę czasu.

---

## **7. Pomoc przy refaktoryzacji (jeśli zadanie jest precyzyjne)**

AI dobrze sobie radzi z poleceniami typu:
- „zamień callbacki na async/await, nic poza tym,”  
- „użyj nowego typu, ale nie zmieniaj logiki,”  
- „przepisz na klasę, zachowaj API.”

Krótko i konkretnie.

Im bardziej ogólnikowe polecenie, tym większa szansa, że model zrobi remiks kodu na własnych zasadach.

---

Podsumowanie?

**AI jest genialna tam, gdzie wymagana jest szybkość, powtarzalność i brak emocji.  
Ale nie tam, gdzie potrzeba rozumienia, odpowiedzialności i przewidywania konsekwencji.**

W kolejnym podrozdziale zobaczysz, dlaczego to takie ważne.

# 1.3. Czego AI robić nie powinna (bo spłonie projekt)

Skoro omówiliśmy już, co AI robi świetnie, to czas przejść do drugiej strony medalu:  
zadań, których **nie wolno** jej powierzać, jeśli zależy Ci na stabilnym projekcie i zdrowiu psychicznym zespołu.

AI jest szybka.  
AI jest pomocna.  
AI jest kreatywna.

Ale AI potrafi również wyprodukować logiczny koszmar w ładnym opakowaniu.

Dlatego są obszary, w których model powinien mieć zakaz wstępu.

---

## **1. Projektowanie architektury od zera**

Jeśli poprosisz AI o:
- zaprojektowanie całej aplikacji,
- stworzenie kompletnego flow,
- narzucenie struktury plików,
- zaplanowanie warstw i zależności,

…to dostaniesz coś, co wygląda sensownie *na papierze*, ale w praktyce:
- łamie wzorce,
- zawiera powtórzenia,
- nie skaluje się,
- nie uwzględnia edge case’ów,
- nie bierze pod uwagę realiów Twojego projektu.

AI nie zna Twojej domeny.  
Nie zna Twojego zespołu.  
Nie zna Waszych ograniczeń.

Architektura to decyzje.  
AI jedynie przewiduje tekst.

---

## **2. Refaktoryzacja dużych modułów bez kontekstu**

Najprostsza droga do katastrofy.

AI:
- usunie coś, co wygląda „zbędnie”,
- doda coś „bardziej eleganckiego”,
- zrefaktoruje tak, że testy przechodzą… ale logika biznesowa już nie.

Bez jasnych, drobiazgowych instrukcji — nigdy.

---

## **3. Wymyślanie nowych funkcji, które… nie istnieją**

Klasyka.

AI czasem:
- generuje nieistniejące metody,
- używa fikcyjnych API,
- tworzy biblioteki, które „powinny istnieć”,
- miesza koncepcje z różnych frameworków.

Wszystko dlatego, że model nie sprawdza rzeczywistości — on ją *symuluje*.

---

## **4. Tworzenie krytycznych fragmentów logiki biznesowej**

Kiedy w grę wchodzą rzeczy typu:
- płatności,
- księgowania,
- uprawnienia,
- autoryzacja,
- przepływ zamówień,
- algorytmy podejmujące decyzje,

absolutnie nie możesz kopiować kodu z modelu bez wnikliwej weryfikacji.

AI nie rozumie konsekwencji błędów.  
Ty je potem gasisz.

---

## **5. Migracje danych lub schematów**

AI nie widzi Twojej bazy.  
Nie rozumie zależności między danymi.  
Nie przewiduje skutków zmian.

Poprosisz ją o migrację?  
Może przypadkowo:
- usunąć dane,
- nadpisać wartości,
- stworzyć niespójności,
- pominąć edge case’y, które są krytyczne.

Migracje to nie miejsce na statystyczne zgadywanie.

---

## **6. Automatyczne poprawki bezpieczeństwa**

AI potrafi zasugerować rozwiązania, które:
- wyglądają bezpiecznie,
- brzmią mądrze,
- ale w praktyce otwierają nowe luki.

Zwłaszcza w:
- authentikacji,
- JWT,
- XSS,
- CSRF,
- CORS,
- sanitizacji danych.

Modele nie są audytorami bezpieczeństwa.  
Ich celem nie jest „utrzymać Cię przy życiu”, tylko „napisać coś, co wygląda poprawnie”.

---

## **7. Automatyczne łączenie wielu zmian w jednej odpowiedzi**

To ukryty killer.

Jeśli poprosisz AI:  
„Zrefaktoruj to, dodaj to, usuń tamto, popraw styl i jeszcze napisz testy” —


# 2.1. Prompt to nie zaklęcie — to specyfikacja

Współczesne modele AI są często traktowane jak magiczne maszyny:  
wpisujesz coś w stylu *„napisz mi API do sklepu internetowego”*,  
a model zaczyna wypluwać kod z pewnością siebie godną seniora po trzech espresso.

Problem w tym, że AI nie jest magikiem.  
AI nie czyta Ci w myślach.  
AI nie „wie, o co chodzi”.

AI jedynie **reaguje na Twój prompt** — wszystko, co w nim *napisałeś*,  
i nic, czego *nie napisałeś*.

Dlatego pierwsza zasada pracy z modelami brzmi:

> **Prompt to nie prośba. To specyfikacja.**

I to bardzo dosłownie.

---

## **Kiedy prompt jest zbyt ogólny**

Jeśli napiszesz:  
„Napisz funkcję walidującą użytkownika.”

To AI:
- nie wie, jakie pola są wymagane,
- nie wie, czy walidacja ma rzucać błędy czy zwracać wynik,
- nie wie, jakiego frameworka używasz,
- nie wie, jak wygląda domena Twojej aplikacji.

Efekt?  
Kod „jakiś”.  
Działający „trochę”.  
Przydatny „może”.

---

## **Co musi zawierać dobry prompt**

Dobry prompt to nic innego jak **minimalna specyfikacja zadania**.

Powinien odpowiadać na pytania:

### **1. Co chcę osiągnąć?**
Cel → co ma powstać.

### **2. W jakim kontekście?**
Framework, biblioteki, konwencje, ograniczenia.

### **3. Jakie są wymagania?**
Struktura danych, typy, edge case’y.

### **4. Czego AI nie wolno zmieniać?**
Stałe API, istniejące nazwy, ograniczenia logiki.

### **5. W jakim stylu ma być kod?**
- funkcyjny / obiektowy,  
- czysty TypeScript / z dekoratorami / z klasami,  
- z komentarzami / bez komentarzy.

Im więcej przekażesz, tym mniej model będzie musiał zgadywać.  
A zgadywanie to największe źródło błędów w generowaniu kodu.

---

## **Przykład: Zły prompt**

> „Napisz funkcję do logowania użytkownika.”

Efekt:  
100 możliwych wariantów.  
90% nie pasuje do Twojego projektu.  
10% wygląda dobrze, ale nie działa.

---

## **Przykład: Dobry prompt**

> „Napisz funkcję `loginUser(payload)` w TypeScript, używając async/await.  
> Payload zawiera pola: `email` (string), `password` (string).  
> Funkcja ma zwracać token JWT (string) lub rzucać błąd w przypadku niepoprawnych danych.  
> Używamy biblioteki `jsonwebtoken` i `bcrypt`.  
> Nie zmieniaj struktury istniejącej funkcji `findUserByEmail`.  
> Zwracaj tylko kod, bez komentarzy.”

Tu model:
- wie, jakie ma dane,  
- zna zależności,  
- rozumie cel,  
- zna restrykcje.

Nie przewiduje — on *realizuje*.

---

## **Modele nie potrzebują magii. Modele potrzebują kontekstu.**

Im bardziej precyzyjny jest prompt, tym lepszy kod otrzymasz.

Nie dlatego, że model staje się mądrzejszy.  
Tylko dlatego, że **mniej zgaduje**.

I to jest cała tajemnica.

W kolejnym podrozdziale zobaczysz praktyczne przykłady dobrych i złych promptów — i różnice potrafią być spektakularne.

# 2.2. Świetny prompt vs. zły prompt — przykłady

Skuteczność pracy z AI nie zależy od modelu.  
Nie zależy nawet od Twojego doświadczenia jako programisty.

W 90% przypadków zależy od **jakości promptu**.

Zły prompt daje złe wyniki.  
Średni prompt — średnie wyniki.  
Świetny prompt potrafi zmienić AI w turbo-seniora, który pisze kod szybciej niż Ty zdążysz odpalić terminal.

Poniżej znajdziesz konkretne, praktyczne przykłady — tak, żebyś mógł od razu zobaczyć różnicę.

---

## **Przykład 1 — Rejestracja użytkownika**

### ❌ Zły prompt

> „Napisz funkcję rejestracji użytkownika.”

Efekt:
- brak walidacji,
- brak obsługi błędów,
- brak zgodności z Twoim projektem,
- fikcyjne funkcje,
- brak hash’owania hasła.

Model *zgaduje* wszystko.

---

### ✅ Dobry prompt

> „Napisz funkcję `registerUser(payload)` w TypeScript.  
> Payload: `{ email: string; password: string }`.  
> Wymagania:  
> – email musi być poprawny,  
> – hasło min. 8 znaków.  
> Użyj `bcrypt` do hash’owania hasła.  
> Zapisywanie użytkownika wykonuje istniejąca funkcja `saveUser(data)`.  
> Nie zmieniaj jej sygnatury.  
> Zwróć nowo utworzonego użytkownika.  
> Bez komentarzy.”

Efekt:
- poprawna walidacja,
- sensowna struktura,
- logika zgodna z projektem,
- brak halucynacji.

Model nie zgaduje → po prostu pisze kod.

---

## **Przykład 2 — Endpoint w Express**

### ❌ Zły prompt

> „Stwórz endpoint do pobierania produktów.”

Model nie wie:
- jak wygląda produkt,
- jak wygląda Twoja baza,
- jakiego ORM-a używasz,
- jaki format odpowiedzi preferujesz.

Efekt?  
Losowy kod, zwykle z MongoDB, nawet jeśli masz Postgresa.

---

### ✅ Dobry prompt

> „Stwórz endpoint GET `/products` w Express.  
> Dane pobieramy przez istniejącą funkcję `db.products.findAll()`, która zwraca tablicę obiektów `{ id, name, price }`.  
> Odpowiedź ma mieć format: `{ data: Product[] }`.  
> W razie błędu zwróć status 500 z `{ error: string }`.  
> Zwróć tylko kod endpointu.”

Teraz:
- struktura odpowiedzi jest jasna,  
- źródło danych określone,  
- format błędów ustalony,  
- model wie, co robi.

---

## **Przykład 3 — Refaktoryzacja**

### ❌ Zły prompt

> „Popraw ten kod.”

To prośba o katastrofę.  
Model:
- zmienia logikę,
- upraszcza rzeczy, których nie wolno upraszczać,
- przepisuje połowę funkcji,
- dodaje swoje fantazje.

---

### ✅ Dobry prompt

> „Zrefaktoruj ten kod tak, aby:  
> – używać async/await zamiast callbacków,  
> – nie zmieniać logiki,  
> – nie usuwać żadnych warunków,  
> – nie zmieniać nazwy funkcji ani argumentów,  
> – zwracać kod 1:1 z oryginałem, tylko w nowszym stylu.”

To różnica między „remiksem” a prawdziwą refaktoryzacją.

---

## **Przykład 4 — Generowanie testów**

### ❌ Zły prompt

> „Napisz testy do tej funkcji.”

Model pisze testy abstrakcyjne, czasem oderwane od rzeczywistości.  
Często też zakłada, że funkcja robi coś, czego nie robi.

---

### ✅ Dobry prompt

> „Napisz testy do tej funkcji w Jest.  
> Funkcja zwraca obiekt `{ success: boolean, message: string }`.  
> Przypadki:  
> – poprawne dane powinny zwracać success: true,  
> – puste dane → success: false z komunikatem 'Invalid data'.  
> Nie generuj dodatkowych przypadków.  
> Tylko kod testów.”

Model rozumie:
- kontekst,
- framework,
- strukturę danych,
- zakres testów.

---

## **Przykład 5 — Tworzenie komponentu React**

### ❌ Zły prompt

> „Stwórz komponent React wyświetlający listę.”

Model ma milion możliwości i zazwyczaj wybiera losową.

---

### ✅ Dobry prompt

> „Stwórz komponent React `ProductList`.  
> Props: `items: { id: number; name: string }[]`.  
> Komponent ma renderować `<ul>` z elementami `<li>`.  
> Nie używaj zewnętrznych bibliotek.  
> Nie dodawaj styli.  
> Tylko czysty JSX.”

Krótkie → jasne → konkretne.

---

# **Podsumowanie**

Świetny prompt to mini-specyfikacja.  
Zły prompt to loteria.

Modele nie radzą sobie najlepiej z interpretacją niejasności.  
Ale radzą sobie doskonale z wykonywaniem precyzyjnych instrukcji.

W następnym podrozdziale zobaczysz, **jak wytresować model**, żeby pracował dokładnie tak, jak chcesz — i za każdym razem.


# 2.3. Jak wytresować AI w 3 krokach

Jeśli traktujesz AI jak magika, będziesz wiecznie sfrustrowany.  
Jeśli traktujesz AI jak stażystę, który potrzebuje jasnych instrukcji — nagle zacznie działać jak superproduktywny współpracownik.

Modele nie są inteligentne w ludzkim sensie.  
Nie "domyślają się”.  
Nie "czują kontekstu".

Ale można je **nauczyć zachowywać się przewidywalnie** — i to w dużej mierze zależy od Ciebie.

Oto trzy kroki, które sprawiają, że AI pracuje jak dobrze ułożony pies, a nie dziki szop w szafce z API.

---

# **Krok 1: Zdefiniuj rolę AI**

Modele działają *lepiej*, kiedy powiesz im, kim mają być.

To może brzmieć zabawnie, ale działa fenomenalnie.

### ❌ Przykład bez roli:
> „Napisz funkcję walidującą dane.”

Brak stylu, brak tonu, brak założeń.

### ✅ Przykład z rolą:
> „Jesteś seniorem TypeScript z 10-letnim doświadczeniem w architekturze backendu.  
> Napisz funkcję `validateUser(payload)` która… [dalsze wymagania].”

Rola wpływa na:
- styl kodu,  
- decyzje techniczne,  
- szczegółowość,  
- strukturę odpowiedzi.

To ma znaczenie. Duże.

---

# **Krok 2: Zdefiniuj zasady (constraints)**

Role mówią „kto”, a zasady mówią „jak”.

To ograniczenia, które kierują modelem tak, by nie robił głupot.

Najważniejsze przykłady:

- **nie zmieniaj istniejącej logiki**,  
- **nie usuwaj żadnych warunków**,  
- **nie zmieniaj nazw funkcji i argumentów**,  
- **nie dodawaj nowych zależności**,  
- **zachowaj strukturę plików**,  
- **zwróć tylko kod, bez komentarzy**,  
- **rób tylko to jedno zadanie**.

Im precyzyjniejsze granice, tym AI jest bardziej przewidywalna.

Modele *uwielbiają* wypełniać wolne przestrzenie wyobraźnią.  
Twoje zasady mają tę przestrzeń zamknąć.

---

# **Krok 3: Daj modelowi wzorzec (pattern)**

AI kocha przykłady.

Jeśli pokażesz jej:
- styl kodu,
- przykład struktury,
- fragment wcześniej poprawnego rozwiązania,
- albo szkielet, który ma zostać zachowany,

to jakość odpowiedzi wzrośnie **o kilka poziomów**.

### ❌ Zły prompt:
> „Napisz testy do tej funkcji.”

### ✅ Dobry prompt z patternem:
> „Napisz testy w takim stylu, jak poniżej:  
> (tu wklejasz istniejący test)  
> Teraz dopisz testy do tej funkcji…”.

Model uczy się stylu — i powtarza go.

---

# **Połącz wszystko w jedną formę**

Najlepsze prompty mają trzy sekcje:

### **1. Rola**
> „Jesteś seniorem TypeScript…”

### **2. Zasady**
> „Nie zmieniaj logiki, nie modyfikuj argumentów, zwracaj tylko kod…”

### **3. Wzorzec / wymagania**
> „Użyj takiego stylu jak…, funkcja ma…, dane wejściowe to…”

To wystarczy, żeby AI była:
- spójna,  
- przewidywalna,  
- stabilna,  
- użyteczna.

A Ty przestaniesz się zastanawiać, dlaczego raz działa świetnie, a raz generuje kosmos.

---

# **Podsumowanie**

AI nie trzeba "rozumieć".  
AI trzeba **prowadzić**.

Kiedy nauczysz się definiować:
- rolę,  
- zasady,  
- wzorzec,

otrzymasz odpowiedzi, które wyglądają jak praca dobrego developera, a nie generatora losowych tokenów.

W kolejnym podrozdziale poznasz różne **style pracy z AI**, które pozwalają wykorzystać ją jako:
- pair-programmera,  
- generator kodu,  
- albo narzędzie do refaktoryzacji.

Każdy styl działa inaczej — i każdy ma swoje zastosowania.



# 2.4. Style pracy: pair programming, code-generation, refactoring

AI może pracować z Tobą na różne sposoby.  
Każdy z tych trybów daje inne efekty — i każdy wymaga innego stylu promptowania.

To trochę jak praca z różnymi członkami zespołu:
- jeden jest świetny w szybkim klepaniu kodu,
- drugi przeanalizuje problem wzdłuż i wszerz,
- trzeci idealnie sprzątnie bałagan, który ktoś zostawił w repo.

AI działa podobnie.  
A Ty możesz wybrać, *jakim trybem ma być dzisiaj*.

Oto trzy najważniejsze style pracy, które powinieneś opanować.

---

# **1. Pair programming — AI jako partner do myślenia**

W tym stylu AI **nie pisze za Ciebie kodu**.  
Zamiast tego pomaga Ci:
- analizować problemy,
- eksplorować rozwiązania,
- tworzyć architekturę,
- przewidywać konsekwencje zmian,
- badać edge case’y.

To AI w roli „inteligentnej gumowej kaczki”.

### Kiedy używać:
- kiedy jeszcze nie wiesz *jak* coś zrobić,
- kiedy projektujesz nowy moduł,
- kiedy porównujesz podejścia,
- kiedy chcesz przejść przez problem krok po kroku.

### Dobry prompt:
> „Zachowuj się jak senior TypeScript i pomóż mi przeanalizować ten problem.  
> Nie pisz kodu, dopóki o to nie poproszę.”

### Efekty:
- lepsze decyzje architektoniczne,
- mniej refaktoryzacji,
- mniej wracania do zadania „bo jednak coś nie przemyśleliśmy”.

---

# **2. Code-generation — AI jako generator kodu**

To najpopularniejszy styl:  
odpalasz prompt → dostajesz kod.

Idealny, kiedy zadanie jest:
- jasne,
- powtarzalne,
- dobrze opisane,
- pozbawione niejasności.

Na przykład:
- generowanie typów,
- tworzenie endpointów,
- pisanie boilerplate,
- transformacje danych,
- generowanie testów.

### Dobry prompt:
> „Napisz funkcję w TypeScript, korzystając tylko z tych zależności […].  
> Poniżej masz dane wejściowe i wyjściowe.  
> Zwróć tylko kod.”

### Cechy:
- najszybsza metoda pracy,
- świetna do nudnych zadań,
- wymaga precyzji promptów,
- nie nadaje się do otwartych problemów.

### Uwaga:
Jeśli zostawisz miejsce na interpretację — model zacznie interpretować.  
I wtedy pojawia się magia, której nie chcesz.

---

# **3. Refactoring — AI jako inteligentny reorganizator kodu**

To najbardziej niedoceniany styl, ale *jeden z najpotężniejszych*.

AI potrafi:
- przenosić logikę do mniejszych funkcji,
- usuwać duplikaty,
- modernizować kod do nowych standardów,
- przepisywać callbacki na async/await,
- poprawiać czytelność bez zmiany działania.

ALE…

Refaktoring działa tylko wtedy, gdy określisz bardzo twarde ograniczenia.

### Klucz jest prosty:
> **„Zmień tylko X, nie ruszaj Y.”**

### Dobry prompt:
> „Zrefaktoruj poniższy kod: użyj async/await, ale nie zmieniaj logiki,  
> nie usuwaj warunków, nie zmieniaj nazw funkcji ani argumentów,  
> nie dodawaj nowych zależności.”

### Wynik:
- czystszy kod,
- ta sama funkcjonalność,
- mniej błędów,
- większa czytelność.

### Ryzyko:
AI czasem próbuje „pomóc za bardzo”.  
Dlatego zawsze trzeba sprawdzać diff.

---

# **Jak wybrać styl?**

| Styl               | Kiedy używać                                   | AI robi…                       |
|--------------------|------------------------------------------------|--------------------------------|
| *Pair programming* | Gdy problem jest niejasny                      | Myśli razem z Tobą             |
| *Code generation*  | Gdy zadanie jest jasno opisane                 | Pisze kod                      |
| *Refactoring*      | Gdy masz gotowy, działający kod do poprawy     | Uprawia chirurgię precyzyjną   |

---

# **Podsumowanie**

AI nie jest narzędziem jednowymiarowym.

Może być:
- Twoim mentorem,
- Twoim sparing partnerem,
- Twoim kopistą,
- Twoim sprzątaczem po legacy,
- a czasem Twoim killerem (jeśli nie uważasz).

Dlatego musisz nauczyć się zmieniać styl pracy tak,  
jak zmieniasz narzędzia w edytorze.

W kolejnym rozdziale przejdziemy do praktyki:  
**generowanie kodu w TypeScript** — krok po kroku, z przykładami i realnymi use-case’ami.


