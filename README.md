# SAYE (Sharesave): wnioski z planów

Prosta strona statyczna z wnioskami z blueprintu usługi SAYE (Miro) oraz diagramów i ekranów portalu webowego (Figma, FigJam), z odnośnikami do źródeł.

## Zawartość

- `index.html`: strona z wnioskami (z filtrem kategorii), macierzą blueprintu, mockupami z Figmy, tabelą faz i ekranów, listą założeń do weryfikacji oraz źródłami

## Kategorie

Kategorie to 5 torów blueprintu z Miro: Pracownik, Pracodawca i HR, Portal, Administracja planu, Systemy zewnętrzne. Filtr (przyciski nad wnioskami) działa na wnioskach i na macierzy blueprintu. Bez JavaScriptu widać wszystko.

## Mockupy

Trzy ramki z Figmy (diagram przepływu, ekrany „Join plan” i „My Sharesave”) są odtworzone w HTML i CSS, bez obrazów zewnętrznych.
- `README.md`: ten plik

## Podgląd lokalny

Otwórz `index.html` w przeglądarce. Strona nie wymaga budowania ani zależności.

## Publikacja na GitHub Pages

1. Wypchnij pliki do gałęzi `main`.
2. W repozytorium wejdź w **Settings → Pages**.
3. W sekcji **Build and deployment** wybierz **Deploy from a branch**, gałąź `main` i katalog `/ (root)`.
4. Po chwili strona będzie dostępna pod adresem podanym w ustawieniach Pages.

## Źródła

- Miro: blueprint usługi SAYE (plik prywatny)
- FigJam: przepływ usługi z portalem (plik prywatny)
- Figma: diagram przepływu i dwa ekrany portalu (plik prywatny)
- HMRC: pełna lista w sekcji „Źródła" na stronie

## Uwagi

- Pliki w Miro i Figmie są prywatne, dlatego repozytorium nie zawiera linków do nich.
- Dane na ekranach są przykładowe, a część założeń (rabat, limity wpłat, okno wykonania opcji, termin raportu ERS) czeka na weryfikację.
- Strona nie stanowi porady prawnej ani podatkowej.
