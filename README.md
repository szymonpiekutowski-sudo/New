# Firma pasywna — cel: 10 000 zł/mies. przy minimalnym zaangażowaniu

To repozytorium zawiera kompletny fundament biznesu opartego o **sprzedaż produktów cyfrowych** —
model o najniższych kosztach, najwyższej marży (~95%) i najmniejszej liczbie godzin pracy po starcie.

## Co jest w środku

| Plik / katalog | Co to jest |
|---|---|
| [`PLAN-BIZNESU.md`](PLAN-BIZNESU.md) | Model biznesowy, matematyka do 10 tys. zł/mies., koszty, plan startu na 8 tygodni |
| [`PLAYBOOK.md`](PLAYBOOK.md) | Operacje po starcie: ~2h tygodniowo, co automatyzujemy i czym |
| [`sklep/`](sklep/) | Gotowy sklep internetowy (statyczny HTML — hosting za 0 zł) + regulamin i polityka prywatności |
| [`produkty/`](produkty/) | **Gotowe produkty do sprzedaży**: pakiet dokumentów, e-book + działający kalkulator stawki, specyfikacja systemu Notion |
| [`marketing/`](marketing/) | 10 postów startowych, plan SEO, lead magnet (darmowa checklista), 3-mailowa sekwencja powitalna |
| [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) | Automatyczny deploy sklepu na GitHub Pages przy każdym pushu |

## Szybki start (jednorazowo, ~1 dzień roboczy)

Produkty są już napisane w `produkty/` — Twoja praca to podmiana [PLACEHOLDERÓW] na własne
dane, eksport do PDF/ZIP i konfiguracja sprzedaży:

1. **Przygotuj pliki produktów**: wyeksportuj dokumenty z `produkty/niezbednik-freelancera/`
   do DOCX/PDF (pakiet ZIP), e-book z `produkty/wyceniaj-sie-dobrze/` do PDF (+ dołącz
   `kalkulator-stawki.html` — działa offline), a system Notion zbuduj raz według
   `produkty/firma-w-notion/instrukcja-budowy.md` i opublikuj jako szablon do duplikacji.
2. **Załóż konto Stripe** (stripe.com — działa w Polsce) i utwórz *Payment Link* dla każdego
   produktu. W ustawieniach linku ustaw przekierowanie po płatności na
   `https://twoja-domena/dziekujemy.html?p=ID_PRODUKTU`. Wklej linki do konfiguracji produktów.
3. **Wgraj pliki produktów** do dowolnego hostingu plików (np. prywatny link) i wpisz adresy
   pobierania w `sklep/dziekujemy.html`.
4. **Włącz GitHub Pages**: Settings → Pages → Source: *GitHub Actions*. Sklep wystartuje sam
   po następnym pushu. (Opcjonalnie podepnij własną domenę, ~50 zł/rok.)
5. **Formalności**: do 3 225 zł przychodu/mies. (75% płacy minimalnej 2026) możesz działać jako
   *działalność nierejestrowana* — zero ZUS, zero rejestracji. Po przekroczeniu → JDG z
   ryczałtem. Szczegóły i uwaga prawna w `PLAN-BIZNESU.md`.

## Zasada działania po starcie

Klient wchodzi na stronę → klika „Kup" → płaci przez Stripe → Stripe sam wysyła paragon
i przekierowuje na stronę pobierania. **Zero Twojego udziału w transakcji.**
Twoja praca to ~2h tygodniowo na marketing i odpowiedzi na maile — patrz `PLAYBOOK.md`.
