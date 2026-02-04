# Agent Orkiestrator - Dokumentacja

## Cel
Agent ten pomaga organizować luźne pomysły, notatki i przemyślenia dotyczące prezentacji "AI w HR dla MSP" i automatycznie umieszcza je w odpowiednich sekcjach prezentacji.

## Jak używać

### Sposób 1: Bezpośrednio z AI Assistant
Wrzuć swoje luźne myśli w formacie:

```
@ORKIESTRATOR
[Twoje luźne pomysły, notatki, przemyślenia...]
```

Agent przeanalizuje i:
- skategoryzuje pomysły
- zasugeruje, do którego slajdu pasują
- zaproponuje treść
- zidentyfikuje luki wymagające doprecyzowania

### Sposób 2: Plik ideas.md
Dodaj pomysły do pliku `content/ideas.md` i poproś o przetworzenie.

---

## Format wejściowy (przykład)

```
@ORKIESTRATOR
Mam taki pomysł, żeby pokazać jak w naszej firmie używamy AI do filtrowania CV.
Zaoszczędziliśmy wtedy mnóstwo czasu. Wcześniej musiałam przeglądać 50 CV 
ręcznie, teraz AI robi to w 5 minut i wybiera top 10.

Pytanie: Jak to się ma do RODO? Czy można w ogóle przetwarzać CV przez AI?

Inna myśl: Fajnie by było pokazać jakieś konkretne narzędzia, które są darmowe 
lub tanie dla MSP. Wiecie coś o takich?

I jeszcze: Czy powinniśmy wspomnieć o oporze pracowników przed AI?
Bo u nas był taki przypadek...
```

---

## Format wyjściowy

Agent zwróci:

```markdown
## 📊 PRZETWORZONE POMYSŁY

### ✅ PRZYDZIELONE DO SLAJDÓW

**Slajd 4: Rekrutacja**
- ✅ Case study: Filtrowanie CV (50→10 kandydatów w 5 min)
- 📝 Sugerowana treść: "W praktyce: Jak firma X przeszła z 4h na przeglądanie CV do 5 minut dzięki AI"
- 📍 Umieść w sekcji "Case study" na slajdzie 4

**Slajd 13: Pułapki**
- ✅ Temat: Opor pracowników przed AI
- 📝 Sugerowana treść: Sekcja o zmianie mindsetu i edukacji zespołu
- 📍 Slajd 13, punkt "Opór pracowników przed zmianami"

**Slajd 9: Narzędzia**
- ✅ Temat: Darmowe/tanie narzędzia dla MSP
- ⚠️ WYMAGA DOPEŁNIENIA: Jakie konkretnie narzędzia chcesz pokazać?
- 📝 Sugerowane do dodania: ChatGPT Plus, Make.com, Notion AI

### ❓ PYTANIA DO DOPRECYZOWANIA

1. **RODO i AI w CV** (Slajd 13)
   - Czy masz wewnętrzną politykę RODO w tej kwestii?
   - Czy korzystasz z EU-hosted AI czy OpenAI?
   - Sugeruję: Dodaj slajd 13A "RODO i AI - co musisz wiedzieć"

### 💡 NOWE SUGESTIE

Na podstawie Twoich pomysłów, sugeruję:

1. **Nowy slajd lub sekcja**: "Jak przekonać zespół do AI"
   - Pasuje między slajd 12 a 13
   - Case study z Waszej firmy o oporze

2. **Demo live**: Pokaż rzeczywiste filtrowanie CV
   - Przygotuj 3 przykładowe CV
   - Nagraj ekran lub zrób na żywo

### 📋 CHECKLIST - CO MUSISZ PRZYGOTOWAĆ

- [ ] Przykładowe CV do demo (3 sztuki)
- [ ] Lista konkretnych narzędzi AI, z których korzystasz
- [ ] Informacje o RODO w Waszej firmie
- [ ] Anonimowa wersja case study o oporze pracowników
- [ ] Konkretne liczby: oszczędność czasu, koszty

### 🎯 NASTĘPNE KROKI

1. Uzupełnij brakujące informacje (zaznaczone ⚠️)
2. Przydzielone pomysły są gotowe do włączenia w slajdy
3. Rozważ dodanie sugerowanych nowych sekcji
```

---

## Komendy specjalne

### @ORKIESTRATOR --status
Pokaż aktualny stan wszystkich pomysłów i co zostało już przypisane.

### @ORKIESTRATOR --generate [numer slajdu]
Wygeneruj pełną treść dla konkretnego slajdu na podstawie zebranych pomysłów.

### @ORKIESTRATOR --missing
Pokaż listę wszystkich luk i brakujących informacji w prezentacji.

### @ORKIESTRATOR --export
Wyeksportuj wszystko do gotowych slajdów (HTML/Markdown/PDF).

---

## Architektura agenta

```
Luźne pomysły (input)
         ↓
    [Parser] - ekstrakcja tematów, pytań, akcji
         ↓
    [Klasyfikator] - dopasowanie do struktury slajdów
         ↓
    [Analizator] - identyfikacja luk i zależności
         ↓
    [Generator] - propozycje treści
         ↓
    [Kompilator] - finalne przypisanie i checklista
         ↓
Uporządkowane pomysły + checklista + sugestie (output)
```

---

## Pliki systemu

- `agents/orchestrator.md` - ta dokumentacja
- `content/ideas.md` - bufor na luźne pomysły
- `content/ideas_processed.md` - przetworzone i przypisane pomysły
- `content/checklist.md` - lista rzeczy do przygotowania
- `scripts/process_ideas.py` - skrypt automatyzujący (opcjonalnie)

---

## Wskazówki

1. **Nie przejmuj się formą** - wrzucaj myśli nawet w punktach, nawet chaotycznie
2. **Bądź konkretny** - im więcej szczegółów, tym lepsze przypisanie
3. **Zadawaj pytania** - agent zidentyfikuje co wymaga doprecyzowania
4. **Iteruj** - możesz wrzucać pomysły wielokrotnie, system kumuluje wiedzę
5. **Korzystaj z checklisty** - śledź co zostało już przygotowane
