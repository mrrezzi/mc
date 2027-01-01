# Effortless Crafting Legacy (Forge 1.12.2)

Crafting z książki receptur z użyciem rzeczy z pobliskich skrzyń.

## Jak zbudować plik .jar (GitHub Actions)

1. Rozpakuj ZIP.
2. Na github.com utwórz nowe repozytorium (może być prywatne).
3. Na jego stronie kliknij **uploading an existing file** i przeciągnij **zawartość** folderu
   `EffortlessCraftingLegacy` (nie sam folder). Kliknij **Commit changes**.
4. Sprawdź, czy w repozytorium jest folder `.github`. Jeśli go nie ma (macOS ukrywa takie foldery):
   **Add file > Create new file**, nazwa `.github/workflows/build.yml`, wklej treść tego pliku z ZIP-a i zapisz.
5. Otwórz zakładkę **Actions** i poczekaj na zielony znaczek. Pierwsze budowanie może długo trwać.
6. Wejdź w to budowanie i na dole, w **Artifacts**, pobierz `EffortlessCraftingLegacy`. W środku jest `.jar`.

Czerwony znaczek oznacza błąd. Otwórz krok **Build mod** i skopiuj ostatnie ok. 50 linii.

## Instalacja

Forge dla 1.12.2. Ten sam `.jar` wrzuć do `mods` na serwerze i u każdego gracza, który chce używać moda.

## Obsługa

| Akcja | Efekt |
|---|---|
| Klik | jak w zwykłej grze |
| Ctrl + klik w recepturę | wytwarza, biorąc też ze skrzyń |
| Ctrl + kółko nad recepturą | liczba sztuk +/-1 (z Shift +/-10) |
| Pole nad książką | wpisanie liczby sztuk |
| Żółta ramka | da się zrobić dopiero po doliczeniu skrzyń |

Na Macu zamiast Ctrl używaj Cmd. Po każdym Ctrl + klik liczba wraca do 1.

Mod nie zużywa przedmiotów uszkodzonych, zaklętych, nazwanych ani z innymi danymi (np. pełnych shulkerów).
Pomija też nieotwarte skrzynie z łupem i skrzynie zamknięte kodem.

## Ustawienia

`config/effortlesscrafting.cfg` na serwerze: `range` (zasięg, 8), `maxItems` (limit sztuk naraz, 2304),
`unlockAllRecipes` (odblokowanie receptur przy wejściu, true).

## Licencja

LGPL-3.0-or-later. Kod napisany od nowa na podstawie pomysłu z moda Effortless Crafting 1.8.1-b
(Fabric 1.20.1, LGPL-3.0-or-later). Licencja oryginału: `LICENSE_original-LGPL-3.0.txt`.
Skrypty Gradle na podstawie szablonu CleanroomMC (MIT).
