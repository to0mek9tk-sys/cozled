# CozyLED – iOS / Codemagic

Projekt źródłowy aplikacji SwiftUI do testowania kontrolera LED YH-098 używanego z CozyLife.

## Co zawiera

- włączanie i wyłączanie,
- wybór koloru,
- jasność,
- efekty i prędkość,
- timer,
- skanowanie Bluetooth LE,
- łączenie z urządzeniem,
- wykrywanie usług i charakterystyk,
- log diagnostyczny BLE,
- konfigurację `project.yml` dla XcodeGen,
- konfigurację `codemagic.yaml`.

## Ważne ograniczenie

Interfejs i diagnostyka Bluetooth są gotowe, ale komendy sterujące w `LEDStore.swift`
są tylko testowe. Protokół YH-098 nie jest publicznie opisany. Po uruchomieniu aplikacji
należy skopiować log BLE i na jego podstawie dopasować prawdziwy format poleceń.

## Wrzucenie na GitHub z Windowsa

1. Załóż nowe, puste repozytorium na GitHubie, np. `CozyLED`.
2. Rozpakuj ten ZIP.
3. Otwórz folder i zaznacz wszystkie pliki oraz folder `CozyLED`.
4. Na stronie repozytorium kliknij `Add file` → `Upload files`.
5. Przeciągnij całą zawartość folderu.
6. Kliknij `Commit changes`.

Nie wrzucaj nadrzędnego folderu jako dodatkowego poziomu. Pliki `codemagic.yaml`,
`project.yml` i `README.md` powinny znajdować się bezpośrednio w głównym katalogu repozytorium.

## Połączenie z Codemagic

1. Zaloguj się do Codemagic przez GitHub.
2. Dodaj repozytorium `CozyLED`.
3. Codemagic wykryje plik `codemagic.yaml`.
4. Najpierw uruchom workflow `iOS Simulator Test`.
5. Ten workflow sprawdzi, czy kod się kompiluje, ale utworzy aplikację symulatora,
   której nie da się zainstalować na zwykłym iPhonie.

## Uzyskanie instalowalnego IPA

Workflow `Signed iOS IPA` wymaga podpisywania Apple:

1. Potrzebne jest członkostwo Apple Developer Program.
2. W Codemagic dodaj integrację App Store Connect o nazwie `codemagic`.
3. Dodaj lub wygeneruj certyfikat deweloperski i profil provisioning.
4. Zarejestruj UDID iPhone’a w Apple Developer.
5. Uruchom workflow `Signed iOS IPA`.

Bez certyfikatu i profilu Apple Codemagic może sprawdzić kompilację, ale nie utworzy
instalowalnego pliku IPA dla fizycznego iPhone’a.
