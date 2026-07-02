# Firma w Notion — system operacyjny freelancera
### Instrukcja budowy szablonu (30–45 minut) + treść do sprzedaży jako duplikowalny template

Ten plik to kompletna specyfikacja produktu. Zbuduj według niej szablon na swoim koncie
Notion (raz), potem: `Share → Publish → Allow duplicate as template` — i sprzedajesz link
do duplikacji. Kupujący dostaje link na stronie pobierania.

---

## Struktura stron

```
🏠 Firma (strona główna / dashboard)
├── 👥 Klienci        (baza danych)
├── 📁 Projekty       (baza danych)
├── ✅ Zadania        (baza danych)
├── 💰 Finanse        (baza danych)
└── 📚 Baza wiedzy    (strony + szablony powtarzalnych procesów)
```

## Baza „Klienci"

Właściwości: Nazwa (title) · Status (select: Lead / Rozmowy / Aktywny / Uśpiony / Stracony) ·
Osoba kontaktowa (text) · E-mail (email) · NIP (text) · Źródło (select: polecenie / LinkedIn /
Google / inne) · Wartość łączna (rollup z Projektów, sum) · Notatki (text) · Projekty (relation).

Widoki: **Pipeline** (board po Statusie — to Twój CRM), **Wszyscy** (tabela).

## Baza „Projekty"

Właściwości: Nazwa (title) · Klient (relation → Klienci) · Status (select: Wycena / Umowa /
W realizacji / Poprawki / Zakończony) · Kwota netto (number, zł) · Zaliczka opłacona (checkbox) ·
Deadline (date) · Runda poprawek (number, domyślnie 0) · Zadania (relation) · Faktury (relation → Finanse).

Widoki: **Tablica produkcyjna** (board po Statusie), **Kalendarz** (po Deadline),
**Do zafakturowania** (filtr: Status = Zakończony AND brak powiązanej faktury końcowej).

## Baza „Zadania"

Właściwości: Zadanie (title) · Projekt (relation) · Termin (date) · Zrobione (checkbox) ·
Kontekst (select: produkcja / marketing / administracja).

Widoki: **Dziś** (filtr: Termin ≤ dziś AND !Zrobione), **Wg projektu** (grupowanie po relacji).
Kluczowy widok to „Dziś" — z niego pracujesz, reszta to archiwum.

## Baza „Finanse"

Właściwości: Opis (title) · Typ (select: przychód / koszt / ZUS / podatek) · Kwota (number) ·
Data (date) · Projekt (relation) · Faktura nr (text) · Opłacona (checkbox) · Termin płatności (date).

Widoki: **Miesiąc** (tabela, filtr: bieżący miesiąc, suma pod kolumną Kwota),
**Nieopłacone faktury** (filtr: Typ = przychód AND !Opłacona — Twoja lista windykacyjna),
**Rok podatkowy** (grupowanie po miesiącu, sumy — kontrola progu ryczałtu/VAT).

## Dashboard (strona główna)

Ułóż w kolumnach linked views:
1. **Dziś** — zadania na dziś (lewa kolumna, największa)
2. **Pipeline** — leady i rozmowy (prawa góra)
3. **Nieopłacone faktury** (prawa środek — codzienny rzut oka = brak zaskoczeń)
4. **Przychód w tym miesiącu** (widok Finanse-Miesiąc, zwinięty)
5. Pod spodem: przyciski-linki do szablonów z Bazy wiedzy

## Baza wiedzy — strony do wypełnienia

- Onboarding klienta (wklej treść z `niezbednik-freelancera/checklista-onboardingu.md`)
- Szablon oferty (wklej z `szablon-oferty-i-wyceny.md`)
- E-maile: follow-up i windykacja (wklej z `emaile-i-windykacja.md`)
- Checklista zamknięcia projektu: faktura końcowa → prośba o opinię → case study → follow-up po 3 mies.

*(Tak — produkt #2 częściowo konsumuje treści produktu #1. To celowe: pakiet „wszystko" za
249 zł ma wspólny rdzeń, a każdy produkt broni się osobno.)*

## Automatyzacje (Notion buttons)

- Przycisk „Nowy projekt": tworzy wpis w Projektach + 5 standardowych zadań (kickoff, brief,
  produkcja, poprawki, faktura końcowa).
- Przycisk „Nowy lead": wpis w Klientach ze statusem Lead + zadanie „follow-up za 3 dni".

## Materiał wideo do produktu

Nagraj 1 przejście przez system (Loom, 10–15 min): dashboard → dodanie leada → lead zamienia
się w projekt → zadania → faktura → windykacja. Link do wideo dołącz na stronie pobierania.
To podnosi postrzeganą wartość produktu bardziej niż cokolwiek innego.
