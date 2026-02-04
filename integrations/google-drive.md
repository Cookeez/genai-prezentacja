# Integracja z Google Drive

## Cel
Synchronizacja plików projektu "GenAI dla Firm 2025+" z Google Drive dla:
- Kopii zapasowej w chmurze
- Udostępniania materiałów współpracownikom
- Automatycznego eksportu prezentacji
- Synchronizacji między urządzeniami

---

## Sposoby integracji

### Opcja 1: Rclone (najprostsza, zalecana)
Narzędzie wiersza poleceń do synchronizacji z Google Drive.

**Zalety:**
- Szybka synchronizacja jednym poleceniem
- Obsługa wielu chmur (Google Drive, Dropbox, OneDrive, itp.)
- Działa na Windows, Mac, Linux
- Darmowa i open-source

**Instalacja:**
```bash
# Windows (winget)
winget install Rclone.Rclone

# Mac
brew install rclone

# Linux
curl https://rclone.org/install.sh | sudo bash
```

**Konfiguracja (pierwszy raz):**
```bash
rclone config
# Wybierz: n) New remote
# Name: gdrive
# Storage: 18) Google Drive
# client_id: (zostaw puste - domyślne)
# client_secret: (zostaw puste - domyślne)
# scope: 1) Full access
# Wybierz autoryzację w przeglądarce
```

**Użycie:**
```bash
# Synchronizacja lokal → Google Drive (jednokierunkowa)
rclone sync . gdrive:GenAI-Prezentacja --exclude-from .rcloneignore

# Synchronizacja dwukierunkowa (ostrożnie!)
rclone bisync . gdrive:GenAI-Prezentacja

# Kopia zapasowa tylko slajdów
rclone copy slides/ gdrive:GenAI-Prezentacja/slides
```

---

### Opcja 2: Google Drive API + Python
Programistyczna integracja dla zaawansowanych scenariuszy.

**Przygotowanie:**
1. Wejdź na https://console.cloud.google.com/
2. Utwórz nowy projekt
3. Włącz Google Drive API
4. Utwórz credentials (OAuth 2.0)
5. Pobierz plik `credentials.json`

**Instalacja bibliotek:**
```bash
pip install google-auth google-auth-oauthlib google-auth-httplib2 google-api-python-client
```

**Użycie skryptu:**
```bash
python scripts/sync_drive.py upload
python scripts/sync_drive.py download
python scripts/sync_drive.py backup
```

---

### Opcja 3: Google Drive Desktop (manualna)
Oficjalna aplikacja Google do synchronizacji.

**Zalety:**
- Najprostsza w obsłudze
- Automatyczna synchronizacja
- Integracja z Exploratorem/Finderem

**Wady:**
- Synchronizuje WSZYSTKO (nie można wykluczyć plików)
- Zajmuje miejsce na dysku lokalnym
- Brak kontroli wersji

**Instalacja:**
1. Pobierz z https://www.google.com/drive/download/
2. Zainstaluj i zaloguj się
3. Utwórz folder "GenAI-Prezentacja" w Google Drive
4. Przenieś tam pliki projektu

---

## Struktura folderów na Google Drive

```
GenAI-Prezentacja/
├── 📁 v1.0-current/           # Aktualna wersja prezentacji
│   ├── slides/
│   ├── content/
│   └── resources/
├── 📁 archive/                # Archiwum wersji
│   ├── v0.1-hr-only/
│   ├── v0.2-hybrid/
│   └── v0.3-full-2026/
├── 📁 materials/              # Materiały dodatkowe
│   ├── graphics/
│   ├── videos/
│   └── examples/
├── 📁 exports/                # Wyeksportowane wersje
│   ├── PDF/
│   ├── PowerPoint/
│   └── GoogleSlides/
├── 📄 README-GDRIVE.md        # Informacje o strukturze
└── 📄 CHANGELOG.md            # Historia zmian
```

---

## Pliki do wykluczenia z synchronizacji

Stwórz plik `.rcloneignore`:

```
# Git
.git/
.gitignore

# Tymczasowe
*.tmp
*.log
.DS_Store

# Duże pliki (jeśli nie chcesz synchronizować)
videos/
audio/
*.mp4
*.mov

# Środowisko
.env
.env.local

# Cache
__pycache__/
*.pyc
.cache/

# Eksporty (generowane automatycznie)
exports/
dist/
```

---

## Workflow z Google Drive

### Codzienna praca:
```bash
# 1. Pobierz najnowsze zmiany
rclone sync gdrive:GenAI-Prezentacja/v1.0-current .

# 2. Pracuj lokalnie...

# 3. Wyslij zmiany na Drive
rclone sync . gdrive:GenAI-Prezentacja/v1.0-current --exclude-from .rcloneignore
```

### Przed prezentacją:
```bash
# 1. Eksportuj do PDF/PowerPoint
# (zależnie od narzędzia do prezentacji)

# 2. Wrzuć na Drive do folderu exports/
rclone copy exports/ gdrive:GenAI-Prezentacja/exports

# 3. Udostępnij link prezenterowi
# (ręcznie przez interfejs Google Drive)
```

### Wersjonowanie (co większa zmiana):
```bash
# Zarchiwizuj obecną wersję
rclone copy gdrive:GenAI-Prezentacja/v1.0-current \
  gdrive:GenAI-Prezentacja/archive/v1.1-$(date +%Y%m%d)

# Kontynuuj pracę na v1.0-current
```

---

## Autoryzacja i bezpieczeństwo

### Dostęp do Google Drive:
- **Osobisty:** Pełny dostęp do swojego Drive
- **Współdzielony:** Dostęp do konkretnego folderu
- **Service Account:** Dostęp bez logowania (dla automatyzacji)

### Zabezpieczenia:
- Używaj OAuth 2.0 (nie wklejaj tokenów do repo!)
- Dodaj `credentials.json` i `token.json` do `.gitignore`
- Ogranicz uprawnienia aplikacji (tylko Google Drive, tylko odczyt/zapis)

---

## Troubleshooting

### Problem: "Error 403: Access Denied"
**Rozwiązanie:** Sprawdź uprawnienia OAuth w Google Cloud Console

### Problem: Synchronizacja jest wolna
**Rozwiązanie:** Użyj flagi `--transfers 10` (więcej równoległych transferów)

### Problem: Duplikaty plików
**Rozwiązanie:** Rclone używa ID plików, nie nazw. Usuń duplikaty ręcznie w Drive.

### Problem: "Token expired"
**Rozwiązanie:** Uruchom `rclone config` i odśwież token

---

## Dodatkowe zasoby

- **Rclone dokumentacja:** https://rclone.org/drive/
- **Google Drive API:** https://developers.google.com/drive
- **Przykłady skryptów:** `scripts/sync_drive.py`

---

## Szybki start (TL;DR)

```bash
# 1. Zainstaluj rclone
winget install Rclone.Rclone  # Windows

# 2. Skonfiguruj
rclone config
# Wybierz Google Drive, nazwij "gdrive", autoryzuj w przeglądarce

# 3. Synchronizuj
rclone sync . gdrive:GenAI-Prezentacja --exclude-from .rcloneignore

# Gotowe! 🎉
```
