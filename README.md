# Asystent PLANU

Asystent planowania odnowień dla leśniczego. Działa jako zakładka w przeglądarce, w dwóch miejscach:

- **Szkicownik** – odczytuje opis taksacyjny, pomaga narysować szkic, liczy powierzchnie, skład i sadzonki, wypełnia główkę szkicu.
- **SILPweb, Projekty planów** – na podstawie szkicu przygotowuje pozycję planu: grupę, materiały i czynności, i wpisuje ją do SILP.

## Uruchomienie

1. Otwórz stronę instalacyjną `index.html` i wpisz RDLP, nadleśnictwo i leśnictwo.
2. Przeciągnij kafelek „Asystent PLANU” na pasek zakładek (Ctrl+Shift+B).
3. Zaloguj się do SILP, otwórz Szkicownik albo Projekty planów i kliknij zakładkę.

Nowe wersje pobierają się same.

## Dane

Asystent pracuje w zalogowanej sesji użytkownika. Dane zostają w przeglądarce, na zewnątrz nic nie jest wysyłane. Z GitHuba pobierane są tylko kod i słowniki.

## Pliki

| Plik | Zawartość |
|---|---|
| `asystent.js` | asystent leśniczego |
| `silpweb.js` | moduł Projektów planów, pobierany przez asystenta |
| `slowniki.json` | materiały, czynności, składy, normy i zasady nadleśnictw |
| `panel_specjalisty2.js` | asystent specjalisty: kontrola szkiców i planów, konfiguracja zasad |
| `panel_specjalisty.js` | starszy edytor paczki kodów |
| `index.html` | strona instalacyjna |

Praca inżynierska, wersja pilotażowa.
