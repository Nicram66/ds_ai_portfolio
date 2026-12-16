# Fabryka opowiadań AI

Aplikacja w Streamlit, która z jednego pomysłu tworzy kompletne, ilustrowane opowiadanie dla dzieci i zapisuje je jako gotowy do druku plik PDF.

[Kod na GitHubie](https://github.com/Nicram66/fabryka_opowiadan_AI){ .md-button .md-button--primary }

## Zrzuty ekranu

![Krok 1: wpisanie tematu opowiadania](img/krok1-temat.png)

## Jak działa

1. Na podstawie podanego tematu generuje tytuł i zarys fabuły, które można edytować.
2. Dzieli historię na 6 spójnych scen.
3. Składa sceny w płynne, kompletne opowiadanie.
4. Tworzy ilustracje do każdej sceny z zachowaniem wyglądu głównego bohatera.
5. Eksportuje całość do pliku PDF z obsługą polskich znaków.

## Technologie

Python, Streamlit, OpenAI API (Chat Completions i Images), Instructor, FPDF2, Pillow.
