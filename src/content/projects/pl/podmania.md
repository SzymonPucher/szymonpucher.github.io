---
title: 'PodMania'
description: 'Przeglądarkowa gra wyścigowa 3D science fiction na czas, ze sterowaniem dwoma silnikami, 60 trasami i globalnymi rankingami.'
pubDate: '2026-12-10'
heroImage: '../../../assets/projects/podmania/hero.jpg'
technologies: ['TypeScript', 'Three.js', 'Vite', 'Firebase', 'Web Audio', 'PWA', 'Playwright']
link: 'https://szymonpucher.github.io/podmania/'
---

PodMania to wyścigowa gra 3D na czas, która działa w przeglądarce. Łączy czystą pętlę „pobij swój czas” znaną z TrackManii z odczuciem prowadzenia ścigacza ciągniętego przez dwie potężne turbiny. Mała kabina gna za silnikami przez piaszczyste kaniony, lodowe jaskinie, kwasowe jeziora i mosty zawieszone w kosmosie. Nie trzeba niczego instalować ani zakładać konta. Wystarczy otworzyć stronę i jechać.

Kod źródłowy jest na [GitHubie](https://github.com/SzymonPucher/podmania).

## Jak się w to gra

### Sterujesz dwoma silnikami

Nie ma klawisza skrętu. Każdy silnik ma własne cztery klawisze dla czterech poziomów mocy: wsteczny (−30%), 30%, 70% i 100%. Skręcasz, ustawiając silnikom różną moc. Lewy na 100% i prawy na 70% daje łagodny łuk w prawo. Lewy na 100% i prawy na wstecznym obraca pojazd w miejscu. Przez pierwszą minutę wydaje się to dziwne, a potem staje się naturalne. Gra obsługuje też pady i dotykowe sterowanie na ekranie, a każdy klawisz można przypisać od nowa.

Pełna moc ma swoją cenę. Silniki na 100% się nagrzewają, a przegrzany silnik uszkadza kadłub. Kadłub cierpi też przy ocieraniu o ściany i złych lądowaniach. Uszkodzony pojazd stopniowo zwalnia, aż w końcu się rozpada. Szybki przejazd to więc w równym stopniu zarządzanie mocą, co szukanie idealnej linii.

### Skoki i boost przy lądowaniu

Na wielu trasach odrywasz się od ziemi: skoki nad przepaściami, stoły, skocznie, wyloty z jaskiń, zeskoki na niższy fragment trasy. W powietrzu silniki mogą się przeciążyć. Jeśli zdejmiesz ciąg przed przyziemieniem i wylądujesz czysto, dostajesz **Vector Landing Boost**. Łączenie czystych lądowań to jedna z głównych umiejętności, które gra nagradza.

### Cztery pojazdy

Przed każdym przejazdem wybierasz konfigurację. Każda zmienia to, jak najlepiej przejechać daną trasę:

- **Unmodified Pod**: pełna bazowa prędkość i pełny boost przy lądowaniu.
- **Nitro Boosters**: 5-sekundowy zbiornik dodatkowego ciągu, okupiony ciepłem i uszkodzeniami kadłuba.
- **Cooled Engines**: zbiornik chłodziwa, dzięki któremu dłużej utrzymasz pełną moc.
- **Flying Engines**: silniki, które nie psują się w powietrzu, ale bez boostu przy lądowaniu.

![Ekran przygotowania wyścigu: wybór pojazdu, poziomu trudności i trasy](../../../assets/projects/podmania/race-setup.jpg)

### 60 tras, medale i rankingi

Gra ma **60 tras** w czterech poziomach trudności (Easy, Medium, Hard, Expert), po 15 na poziom. Rozłożone są na siedem biomów: pustynię, pustynię z kryształowymi geodami, badlandy, lodowiec, podniebne trasy, wulkan i „starlight”, czyli głęboki kosmos z planetami i zorzami. Są trasy z punktu A do B, okrążenia po 3 pętle i kilka maratonów dłuższych niż trzy minuty.

Każda trasa ma czasy na brąz, srebro i złoto. Każdy medal to gwiazdka, więc do zebrania jest 180 gwiazdek. Czasy zapisują się lokalnie. Po zalogowaniu kontem Google są też synchronizowane z chmurą i trafiają do globalnego rankingu każdej trasy.

![Cztery z siedmiu biomów: pustynia, lodowiec, pustynia z geodami i badlandy](../../../assets/projects/podmania/biomes.jpg)

### Elementy tras i rozwidlenia

Trasy powstają z biblioteki ponad 70 elementów terenu. Część jest klasyczna: profilowane bandy, halfpipe'y, muldy, spirale i wiadukty. Inne są nowsze i bardziej nietypowe: lodowe mosty z małą przyczepnością i otwartymi krawędziami, strefy bocznego wiatru, przewody jonowe rozpędzające pojazd do około 500 km/h, przepaście bez dna, korkociągi pochylone do środka i szerokie areny, na których pola głazów wymuszają slalom.

Najnowsza mechanika to **rozwidlenia tras**. W pewnym miejscu trasa dzieli się na dwie odnogi i wybierasz jedną z nich. Część rozwidleń to wybór między ryzykiem a nagrodą: krótka, niebezpieczna linia albo dłuższa i bezpieczna. Inne są zbudowane tak, by dana odnoga pasowała do konkretnego pojazdu. Dolina do przeszybowania sprzyja Flying Engines, a rozgrzany tunel z gorącymi wyziewami Cooled Engines. Właściwy wybór zależy od konfiguracji, więc ta sama trasa jedzie się inaczej każdym pojazdem.

![Nieudane lądowanie: pojazd się rozpada, a ty wracasz na ostatni checkpoint](../../../assets/projects/podmania/crash.jpg)

## Pod maską

PodMania jest napisana w **TypeScripcie** (około 38 tysięcy linii) na bazie **Three.js**, budowana **Vite** i hostowana na **GitHub Pages**. Nie korzysta z silnika gry, więc fizyka, generowanie tras, kamera, HUD i menu to w całości własny kod.

- **Trasy generowane proceduralnie.** Mapa nie jest modelem 3D. To lista „stacji” (punktów kontrolnych) z przypisanymi elementami, np. „tu lodowy most” albo „rozwidlenie od stacji 12 do 18”. Przy wczytywaniu generator tras zamienia ją na krzywą Catmull-Rom i buduje nawierzchnię, ściany kanionu, jaskinie, mosty, dane kolizji, strefy fizyki nawierzchni i checkpointy. Dzięki temu nowa trasa to kilkaset linii danych, a nie praca w programie do modelowania.
- **Fizyka ze stałym krokiem.** Fizyka pojazdu działa ze stałą częstotliwością 120 Hz, niezależnie od liczby klatek. Renderowanie interpoluje między krokami fizyki, więc ruch jest płynny przy każdym odświeżaniu ekranu, a wynik przejazdu nie zależy od szybkości komputera. Fizyka obejmuje wysokość unoszenia, ciąg i temperaturę każdego silnika, przyczepność i opór różnych nawierzchni, ślizganie po ścianach, lot, lądowania i stopniowe uszkodzenia.
- **Dźwięk.** Odgłosy silników i zderzeń to sample, pocięte na bezszwowe pętle stereo przez małe skrypty w Pythonie i miksowane na żywo przez Web Audio API zależnie od mocy każdego silnika.
- **Firebase.** Logowanie Google i Firestore obsługują zapis w chmurze i rankingi. Bez nich gra przechodzi na pamięć lokalną, więc działa też w pełni offline.
- **PWA.** Grę można zainstalować jak aplikację i działa offline dzięki zapisanym w pamięci podręcznej zasobom. Wykrywa też przeglądarki wbudowane w aplikacje (np. w Messengerze) i proponuje otwarcie gry w zwykłej przeglądarce.

## Zbudowane z AI

PodMania to także mój eksperyment z budowaniem sporego projektu razem z AI. Ja podejmowałem decyzje projektowe, testowałem każdą zmianę w grze i przeglądałem wyniki. Większość kodu napisali agenci AI (Gemini i Claude), pracując na podstawie szczegółowych specyfikacji i recenzji, które są w repozytorium.

Przy tej skali pomogło kilka rzeczy:

- **Najpierw specyfikacja, potem kod.** Większe zmiany, jak rozbudowa z 25 do 60 tras, zaczynały się od spisanego planu z twardymi zasadami. Na przykład: nigdy nie zmieniaj oryginalnych 25 map, nigdy nie stawiaj checkpointu wewnątrz rozwidlenia i użyj każdego nowego elementu terenu co najmniej raz.
- **Automatyczna weryfikacja.** Harness w Playwright buduje każdą mapę w przeglądarce bez interfejsu i sprawdza, czy geometria nie ma błędnych wierzchołków. Potem przejeżdża każdą trasę autopilotem na prawdziwej fizyce, żeby potwierdzić, że przepaście da się przeskoczyć, rozwidlenia są wyważone między pojazdami, a złote czasy są osiągalne. Przed refaktoryzacją i po niej hash geometrii każdej trasy i symulowanego przejazdu potwierdza, że rozgrywka się nie zmieniła.
- **Grafika i muzyka z AI.** Każda trasa ma własny malowany baner, wygenerowany w Gemini na podstawie opisu układu trasy i jej biomu. Ścieżka dźwiękowa również jest wygenerowana przez AI.

![Wygenerowane przez AI banery ośmiu z 60 tras](../../../assets/projects/podmania/map-art.jpg)

## Zagraj

PodMania działa w każdej nowoczesnej przeglądarce na komputerze i telefonie. Klawiatura daje największą kontrolę, ale pad też sprawdza się dobrze.

**[Zagraj w PodManię →](https://szymonpucher.github.io/podmania/)**
