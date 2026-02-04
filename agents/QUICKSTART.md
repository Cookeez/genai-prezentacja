# 🎮 Szybka Ściągawka - Orkiestrator

## Jak wrzucić luźny pomysł?

### Opcja A: Bezpośrednio w czacie
```
@ORKIESTRATOR
Mam taki pomysł: [TWÓJ POMYSŁ]
I jeszcze pytanie: [TWOJE PYTANIE]
```

### Opcja B: Do pliku
1. Otwórz `content/ideas.md`
2. Dodaj swój pomysł w sekcji "NOWE POMYSŁY"
3. Napisz: `@ORKIESTRATOR przetwórz pomysły`

---

## Co możesz wrzucać?

✅ **LUŹNE MYŚLI**
- "Może by pokazać ten case study z naszej firmy..."
- "Wpadł mi pomysł na nową sekcję..."
- "Zastanawiam się czy dodać demo..."

✅ **PYTANIA**
- "Jak to zrobić technicznie?"
- "Czy to nie za trudne dla słuchaczy?"
- "Gdzie to pasuje w strukturze?"

✅ **MATERIAŁY DO PRZETWORZENIA**
- Linki do artykułów
- Notatki z rozmów
- Fragmenty dokumentów
- Pomysły z głowy o 23:00 😉

✅ **ZADANIA / TODO**
- "Muszę przygotować przykładowe CV"
- "Trzeba sprawdzić statystyki"
- "Dopytać o to RODO"

---

## Co zwraca agent?

```
## 📊 ANALIZA POMYSŁÓW

### ✅ PRZYDZIELONE DO SLAJDÓW
- Pomysł 1 → Slajd X (z sugerowaną treścią)
- Pomysł 2 → Nowy slajd (propozycja)

### ⚠️ DO DOPEŁNIENIA  
- Pytania wymagające doprecyzowania
- Brakujące informacje

### 💡 NOWE SUGESTIE
- Co jeszcze można dodać
- Zmiany w strukturze

### 📋 CHECKLISTA
- Konkretne rzeczy do zrobienia
- Checkboxy do odhaczenia

### 🎯 NASTĘPNE KROKI
- Co zrobić teraz
```

---

## Przykład sesji

**TY:**
```
@ORKIESTRATOR
Mam case study z naszej firmy - używamy AI do CV i zaoszczędziliśmy 
massę czasu. Ale nie wiem czy nie za techniczne? I co z RODO?

I jeszcze: fajnie by pokazać darmowe narzędzia.
```

**AGENT:**
```
## 📊 ANALIZA

### ✅ PRZYDZIELONE
- Case study CV → Slajd 4
- RODO → Slajd 13 (pytanie do wyjaśnienia)
- Darmowe narzędzia → Slajd 9

### ⚠️ DO DOPEŁNIENIA
- Ile dokładnie zaoszczędziliście czasu?
- Których narzędzi dotyczy case study?
- Macie politykę RODO dla AI?

### 📋 CHECKLISTA
- [ ] Przygotować konkretne liczby
- [ ] Lista narzędzi, które pokazujecie
- [ ] Weryfikacja RODO

### 🎯 NASTĘPNE KROKI
1. Uzupełnij liczby w ideas.md
2. Sprawdź politykę RODO
3. Agent wygeneruje treści slajdów
```

**TY:**
```
OK, liczby: 50 CV w 5 minut zamiast 4h. Narzędzie: ChatGPT Plus.
RODO: używamy wersji EU, mamy zgodę.
```

**AGENT:**
```
## ✅ ZAKTUALIZOWANO

Wprowadzam zmiany:
- Slajd 4: Dodano case study "50 CV → 10 kandydatów w 5 min"
- Slajd 13: Dodano FAQ o RODO
- Slajd 9: ChatGPT Plus jako przykład narzędzia

Wszystko gotowe! ✅
```

---

## Komendy specjalne

| Komenda | Co robi |
|---------|---------|
| `@ORKIESTRATOR` + tekst | Przetwórz nowe pomysły |
| `@ORKIESTRATOR --status` | Pokaż stan wszystkich pomysłów |
| `@ORKIESTRATOR --missing` | Lista brakujących informacji |
| `@ORKIESTRATOR --generate 4` | Wygeneruj treść dla slajdu 4 |
| `@ORKIESTRATOR --export` | Eksportuj do gotowych slajdów |

---

## Wskazówki

1. **Nie filtruj się** - wrzucaj wszystko, nawet głupie pomysły
2. **Bądź konkretny** - im więcej szczegółów, tym lepiej
3. **Pytaj** - agent pomoże w decyzjach
4. **Iteruj** - możesz wrzucać wielokrotnie
5. **Używaj checklisty** - śledź co zostało zrobione

---

## Gdzie co jest?

- `content/ideas.md` - bufor na nowe pomysły
- `content/checklist.md` - lista zadań
- `content/ideas_processed.md` - przetworzone pomysły
- `agents/orchestrator.md` - pełna dokumentacja
- `agents/orchestrator-prompt.md` - jak działa agent

---

**Gotowy? Wrzuć pierwszy pomysł!** 🚀

Napisz: `@ORKIESTRATOR` i opisz co masz na myśli.
