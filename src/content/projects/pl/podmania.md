---
title: 'PodMania'
description: 'Przeglądarkowa gra wyścigowa 3D tworzona z AI: własna fizyka, proceduralne trasy, przeciwnicy AI i rankingi w chmurze.'
pubDate: '2026-12-10'
heroImage: '../../../assets/projects/podmania/hero.jpg'
technologies: ['TypeScript', 'Three.js', 'Vite', 'Python', 'Blender', 'Firebase', 'Web Audio', 'PWA', 'Playwright']
link: 'https://szymonpucher.github.io/podmania/'
---

PodMania to przeglądarkowa gra wyścigowa 3D i eksperyment z budowaniem rozbudowanej aplikacji bez dedykowanego silnika gry. Dwie niezależnie sterowane turbiny sprawiają, że model jazdy uwzględnia nie tylko skręcanie, ale też zarządzanie temperaturą, skoki i technikę lądowania.

Projekt rozrósł się z 25 tras do **60 tras do jazdy na czas i 10 osobnych torów do wyścigów z AI**. Gra oferuje globalne rankingi czasów, cztery konfiguracje pojazdu, kampanię fabularną Canyon Crown z 12 różnymi rywalami oraz tryb Free Race z wyścigami, pojedynkami, eliminacjami i zadaniami bez rozbijania pojazdu. Obsługuje klawiaturę, kontrolery i dotyk oraz widok z kabiny i zza pojazdu.

**[Zagraj w PodManię](https://szymonpucher.github.io/podmania/)** · [Kod źródłowy na GitHubie](https://github.com/SzymonPucher/podmania)

## Wyzwania techniczne

- **Symulacja i renderowanie.** Model fizyki w TypeScripcie działa ze stałym krokiem 120 Hz, niezależnie od renderowania w Three.js. Uwzględnia różnicowy ciąg silników, układ unoszenia pojazdu, kolizje, temperaturę, uszkodzenia i przyspieszenie po lądowaniu. Z tej samej symulacji korzystają komputerowi rywale, co pozwala testować logikę wyścigu również bez ręcznej gry.
- **Generowanie tras na podstawie danych.** Trasy są zdefiniowane jako punkty kontrolne i wielokrotnego użytku elementy terenu zamiast ręcznie modelowanych siatek. Generator wyznacza geometrię na bazie krzywych, dane kolizji, właściwości nawierzchni, checkpointy i alternatywne drogi. Pozwala to rozbudowywać bibliotekę tras bez powielania logiki.
- **AI przeciwników.** Architektura rozdziela wyznaczanie trasy i profilu prędkości, sterowanie pojazdem oraz zarządzanie wyścigiem. Rywale wybierają odnogi tras i wykorzystują możliwości swoich pojazdów; podejmują też decyzje o wyprzedzaniu, obronie pozycji i kontroli temperatury. Gracz i rywale korzystają z tego samego modelu fizyki.
- **Modele 3D i wydajność.** Modele gracza i rywali generowane w Blenderze wykorzystują wypalone tekstury i proceduralne modele awaryjne. W przypadku rywali selektywne ładowanie i trzy poziomy szczegółowości ograniczają koszt renderowania. Widok z kabiny zawiera wskaźniki i dźwignie sterowania reagujące na telemetrię w czasie rzeczywistym. Web Audio miksuje dźwięki silników i kolizji w zależności od stanu symulacji, a grze towarzyszy ścieżka muzyczna.

![Przykłady geometrii tras i różnych biomów](../../../assets/projects/podmania/biomes.jpg)

## Niezawodność i wdrażanie

Do oceny tras, zachowania AI i zmian fizyki wykorzystuję automatyczne symulacje oraz testy przeglądarkowe bez interfejsu. Przykładowo, po podzieleniu generatora tras liczącego około 9,3 tys. linii na mniejsze moduły porównano hashe geometrii, danych kolizji i symulowanych przejazdów dla 60 tras do jazdy na czas oraz map testowych, aby zweryfikować zachowanie dotychczasowej logiki.

Vite buduje aplikację w TypeScripcie, a GitHub Actions wdraża ją na GitHub Pages. Firebase Authentication i Firestore obsługują opcjonalne logowanie przez Google, zapis w chmurze i rankingi. Pamięć lokalna i mechanizmy PWA pozwalają grać samodzielnie również offline. Interfejs jest dostępny po angielsku i po polsku.

## Mój wkład

Określałem zasady rozgrywki i kierunek techniczny, tworzyłem specyfikacje i kryteria akceptacji, testowałem zmiany w grze oraz przeglądałem ich implementację. Dużą część kodu tworzyłem z pomocą agentów AI, przede wszystkim Gemini i Claude, których wykorzystywałem również przy testowaniu, iteracjach i generowaniu zasobów. Specyfikacje i wyniki weryfikacji zapisywałem w repozytorium, co ułatwiało zarządzanie zakresem i ocenę kolejnych zmian.

Najciekawsze było dla mnie przekształcenie rosnącej liczby funkcji w system, który można wielokrotnie rozbudowywać i testować, zamiast implementować każdą kolejną trasę czy tryb gry od zera.

![Przykłady grafik tras wygenerowanych z pomocą AI](../../../assets/projects/podmania/map-art.jpg)
