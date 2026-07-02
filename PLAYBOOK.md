# Playbook operacyjny — ~2 godziny tygodniowo

Zasada: **wszystko, co może zrobić automat, robi automat.** Twoja praca to wyłącznie
marketing (rośnie ruch) i decyzje (raz w miesiącu, na podstawie liczb).

## Co działa samo (0 h)

| Proces | Automat |
|---|---|
| Płatność | Stripe Payment Links — pobiera pieniądze, wystawia paragon, wysyła potwierdzenie |
| Dostawa produktu | Przekierowanie po płatności → `dziekujemy.html` z linkiem do pobrania |
| Faktury dla firm | Stripe Invoicing / integracja z Fakturownią (ustaw raz) |
| Hosting sklepu | GitHub Pages — deploy automatyczny z tego repo, zero serwera |
| Zbieranie e-maili | Formularz zapisu na stronie → lista mailingowa (MailerLite darmowy do 1000 osób) |
| Sekwencja powitalna | Autoresponder: 3 maile (wartość → wartość → oferta) — piszesz raz |
| Podatki (na JDG) | Księgowość online (ifirma/inFakt ~150 zł/mies.) — sama liczy ryczałt |

## Rytm tygodniowy (~2 h, np. poniedziałek rano)

1. **(45 min) Jeden kawałek treści** — artykuł SEO (co 2 tyg.) albo lead magnet/aktualizacja.
   Tematy masz w `marketing/plan-tresci-seo.md`.
2. **(30 min) 3 posty social** — przeróbki treści z pkt 1 na LinkedIn + 1 inną platformę.
   Zaplanuj publikację na cały tydzień (Buffer darmowy).
3. **(15 min) Skrzynka** — odpowiedz na maile klientów. Przy produktach cyfrowych to
   zwykle 0–3 maile tygodniowo; szablony odpowiedzi trzymaj w pliku.
4. **(15 min) Rzut oka na Stripe** — sprzedaże, konwersja. Nie zmieniaj nic częściej
   niż raz w miesiącu.
5. **(15 min) 1 mail do listy** — najcenniejszy kanał; lista kupuje 5–10× lepiej niż ruch zimny.

## Rytm miesięczny (~1 h)

- Przejrzyj liczby: ruch (Cloudflare/GoatCounter), konwersja, przychód na produkt.
- Jedna decyzja na miesiąc: podnieś cenę / nowy produkt / ubij słaby produkt / nowy kanał.
- Zrób kopię zapasową listy mailingowej.

## Kiedy skalować, a kiedy nie

- **Skaluj** (nowy produkt, płatne reklamy), gdy konwersja > 1% utrzymuje się 2 miesiące —
  problem jest wtedy tylko w ruchu, a ruch da się kupić z zyskiem.
- **Nie skaluj**, gdy konwersja < 0,5% — najpierw napraw ofertę/stronę, inaczej spalisz budżet.
- Po przekroczeniu ~6–8k zł/mies.: oddeleguj tworzenie grafik/postów wirtualnej asystentce
  (500–1000 zł/mies.) — zejdziesz do < 1 h/tydz. własnej pracy.

## Wskaźniki alarmowe

- Sprzedaże = 0 przez 2 tygodnie przy ruchu > 1000/mies. → problem z ofertą lub ceną.
- Rosnące zwroty/reklamacje → problem z jakością lub obietnicą na stronie (obiecuj mniej).
- Ruch spada 2 miesiące z rzędu → wróć do 2 artykułów SEO/mies. zanim uschnie.
