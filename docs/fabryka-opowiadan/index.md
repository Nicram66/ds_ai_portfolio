# Fabryka opowiadań AI

Aplikacja w Streamlit, która z jednego pomysłu tworzy kompletne, ilustrowane opowiadanie dla dzieci i zapisuje je jako gotowy do druku plik PDF.

[Kod na GitHubie](https://github.com/Nicram66/fabryka_opowiadan_AI){ .md-button .md-button--primary }

## Zrzuty ekranu

<div class="screens" markdown>

<figure markdown>
![Krok 1: temat, wygenerowany tytuł i opis](img/krok1-tytul-i-opis.jpg)
<figcaption>Krok 1: z podanego tematu AI tworzy tytuł i opis historii.</figcaption>
</figure>

<figure markdown>
![Krok 2: podział historii na sceny](img/krok2-sceny.jpg)
<figcaption>Krok 2: AI dzieli historię na 6 scen.</figcaption>
</figure>

</div>

## Przykładowe opowiadanie

Opowiadanie „Zosia i Macko: Przyjaciele z Bagna” zostało w całości wygenerowane przez aplikację, razem z tekstem, podziałem na sceny i ilustracjami.

<div class="pdf-preview">
  <a href="przyklad/zosia-i-macko.pdf"><img src="przyklad/strona-1.jpg" alt="Strona 1 opowiadania" loading="lazy"></a>
  <a href="przyklad/zosia-i-macko.pdf"><img src="przyklad/strona-2.jpg" alt="Strona 2 opowiadania" loading="lazy"></a>
  <a href="przyklad/zosia-i-macko.pdf"><img src="przyklad/strona-3.jpg" alt="Strona 3 opowiadania" loading="lazy"></a>
</div>

[Otwórz cały PDF (6 stron, 16 MB)](przyklad/zosia-i-macko.pdf){ .md-button .md-button--primary }

## Jak działa

1. Na podstawie podanego tematu generuje tytuł i zarys fabuły, które można edytować.
2. Dzieli historię na 6 spójnych scen.
3. Składa sceny w płynne, kompletne opowiadanie.
4. Tworzy ilustracje do każdej sceny z zachowaniem wyglądu głównego bohatera.
5. Eksportuje całość do pliku PDF z obsługą polskich znaków.

## Technologie

Python, Streamlit, OpenAI API (Chat Completions i Images), Instructor, FPDF2, Pillow.
