# AI Assistant Instructions

## Project Overview
Prezentacja "GenAI dla Firm" - uproszczony przewodnik dla początkujących, którzy chcą wdrożyć AI w firmie w 30 dni. Skierowana do właścicieli i managerów MŚP bez technicznego doświadczenia. Zawiera prosty framework promptowania (5 elementów), praktyczny plan wdrożenia (tydzień po tygodniu), rekomendacje narzędzi (ChatGPT, Claude, Make) oraz podstawy bezpieczeństwa (AI Act, RODO). Czas prezentacji: 60-70 minut. Celem jest przeprowadzenie uczestników od "zero" do "pierwsze wdrożenie w 30 dni".

## Architecture & Tech Stack
<!-- List the main technologies, frameworks, and architectural patterns -->
- Language: 
- Framework: 
- Database: 
- Other tools: 

## Development Guidelines

### Code Style
- Follow existing code patterns and conventions
- Keep functions small and focused
- Use meaningful variable and function names
- Add comments only when necessary to explain "why", not "what"

### Testing
- Write tests for new features
- Ensure existing tests pass before committing
- Follow existing testing patterns in the codebase

### Git Workflow
- Make focused, atomic commits
- Write clear commit messages
- Never commit secrets or sensitive data

## Project Structure
```
.
├── slides/           # Slajdy prezentacji (HTML/Markdown/PDF)
├── content/          # Treści, notatki, przykłady promptów
│   ├── ideas.md          # Bufor na luźne pomysły
│   ├── checklist.md      # Checklista zadań
│   └── prompty-hr.md     # 20 gotowych promptów
├── examples/         # Przykłady użycia AI w HR
├── resources/        # Grafiki, diagramy, materiały
├── scripts/          # Skrypty pomocnicze (generowanie, eksport)
└── agents/           # Konfiguracje agentów AI
    ├── orchestrator.md       # Dokumentacja orkiestratora
    └── orchestrator-prompt.md # Prompt systemowy
```

## Workflow - Jak pracować z AI

### Korzystanie z Agenta Orkiestratora

Masz luźne pomysły? Wrzuć je do systemu, a agent zorganizuje je za Ciebie!

**Sposób 1 - Bezpośrednio:**
```
@ORKIESTRATOR
[Tutaj Twoje luźne myśli, pomysły, notatki...]
```

**Sposób 2 - Z pliku:**
1. Dodaj pomysły do `content/ideas.md`
2. Poproś: "@ORKIESTRATOR przetwórz pomysły"

**Co zrobi agent:**
- ✅ Przypisze pomysły do konkretnych slajdów
- ⚠️ Zidentyfikuje brakujące informacje
- 💡 Zasugeruje nowe sekcje
- 📋 Wygeneruje checklistę do przygotowania
- 🎯 Zaproponuje następne kroki

### Standardowe komendy
- `@ORKIESTRATOR --status` - pokaż stan wszystkich pomysłów
- `@ORKIESTRATOR --missing` - pokaż listę luk
- `@ORKIESTRATOR --generate [numer]` - wygeneruj treść dla slajdu

## Common Commands
<!-- List frequently used commands for this project -->
- Build: 
- Test: 
- Lint: 
- Start: 

## Important Notes

### Tematy pokryte w prezentacji (8 rozdziałów):

1. **Wprowadzenie – Dlaczego zacząć już dzisiaj**
   - Statystyki: 87% Fortune 500, +41% przychody, 1200+ firm w Polsce
   - Konsekwencje braku wdrożenia AI

2. **Jak zacząć – 4-etapowa ścieżka wdrożenia**
   - Shadow Pilot (2-4 tyg, zero kosztów)
   - AI Champions (mies. 2-3)
   - Department Rollout (mies. 4-8) – HR, Marketing, Obsługa Klienta, Prawny
   - Enterprise Grade (mies. 9+) – Azure, AWS, prywatne LLM

3. **Jak promptować jak profesjonalista**
   - Struktura ROKF (Rola, Kontekst, Zadanie, Format)
   - Chain of Thought (CoT) + Self-Consistency
   - Tree of Thoughts (ToT), ReAct, Reflexion, Graph of Thoughts
   - Złoty szablon promptu (uniwersalny)

4. **Kontekst – Zarządzanie w praktyce**
   - Rozmiary kontekstu: Claude 3.5 (200k), Gemini 1.5 Pro (2M!)
   - RAG, System instructions, Chunking
   - Narzędzia: Mem0, Claude Projects, AnythingLLM

5. **Prawne uwarunkowania – AI Act i RODO**
   - AI Act obowiązuje od lutego 2025
   - Harmonogram sankcji, praktyki zakazane
   - RODO: automatyczne decyzje, prawo do wyjaśnień
   - Realne kary: TikTok (530M EUR), Meta (1.2B EUR)

6. **Bezpieczeństwo i anonimizacja**
   - Ranking bezpieczeństwa: Azure OpenAI #1
   - Techniki: maskowanie PII, generalizacja, synteza danych
   - Narzędzia: Microsoft Presidio, Redact, Syntho
   - Checklist zgodności (90 dni)

7. **Modele, narzędzia i usługi 2025**
   - Top 5: Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro, Grok-3, Llama 3.1 405B
   - Usługi: Copilot (~30$/mies), ChatGPT Enterprise (~60$/mies), Gemini (~20$/mies)
   - Automatyzacja: Make, Zapier, n8n, CrewAI, AutoGen
   - Polska Liga: ElevenLabs, Ramp, Syntho

8. **Roadmapa na 2025 i podsumowanie**
   - Miesiąc po miesiącu (1-12)
   - Koszty: 500-1500 zł → 5000-15000 zł/mies
   - ROI: jak osiągnąć zwrot w 12 miesięcy
   - Checklist pierwszych kroków

### Grupa docelowa:
- Właściciele i zarządzający MŚP w Polsce (5-50 osób)
- Dyrektorzy operacyjni, IT, HR, Marketingu
- Osoby odpowiedzialne za transformację cyfrową
- Zespoły chcące wdrożyć AI w codziennej pracy

### Czas trwania prezentacji:
- 90-120 minut (8 rozdziałów + Q&A)
- Możliwość podziału na 2 części po 60 min

### Język:
- Polski
- Terminologia biznesowa zrozumiała dla nie-technicznej publiczności

## Environment Setup
<!-- Required environment variables, API keys, etc. -->

---
*This file helps AI assistants understand and work effectively with your project.*
