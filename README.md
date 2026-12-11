# Seven Cards / 7C

Taktyczna gra planszowo-karciana dla 2–4 osób przy jednym komputerze, napisana w Pythonie z użyciem [pygame](https://www.pygame.org/). Stawiasz karty na planszy 7×7, niszczysz jednostki przeciwników i zbierasz punkty. Wygrywa ten, kto po 20 rundach ma ich najwięcej.

## Parę słów skąd to się wzięło

Generalnie grając z Wiktorem w papierowego RPG'a w settingu Shallow w jednej z karczm magowie grali w grę planszową. Owa gra polegała na wydłużaniu i wysadzaniu swoich węży na planszy 7x7. Już podczas samej sesji padł pomysł zaimplementowania takiej mini-gry, co też się dosyć szybko wydarzło z tą różnicą, że węże zmieniły się w karty. Gierkę napisaliśmy w wspólnie podczas świąt 2025. Sama mini-gierka nie jest naprawdę niczym ciekawym pod kątem kodu czy innego tego typu kwestii, chodziło tylko o to żeby ożywić świat Shallow i stworzyć ciekawe i grywalne zasady do planszówko-karcianki. 7C skończyliśmy w zeszłym roku, ale nikt nie napisał ReadMe więc uznałem dzisiejszego wieczoru, że skończonej rzeczy należy się readme i parę zdań kontekstu o niej, wrzuciłem też exe i zipa w realase tak aby każdy mogl sobie pograć.

## Screeny

<img width="1122" height="1007" alt="image" src="https://github.com/user-attachments/assets/6ab08852-a33d-4408-842f-356d68aca4c6" />
Po prawej wyświetlany jest opis wybranek z ręki karty, a na planszy podświetlane są pola gdzie może być ona położona.

<img width="732" height="732" alt="image" src="https://github.com/user-attachments/assets/87a008dd-d637-4fc9-954d-0672ffca506f" />
Wygląd planszy.

## Jak zagrac?

Do gry nie potrzeba Pythona ani instalacji.

1. Wejdź na stronę [wydania z grą](https://github.com/sigmod2/Card_game/releases/tag/Game).
2. Pobierz plik `.exe` z sekcji **Assets**.
3. Uruchom go (Windows bo nikomu się nie chciało pathlib zaimportowac i sciezki przepisac)

Windows wyświetli ostrzeżenie, należy je zignorować.

## Rozgrywka

**Lobby.** Na starcie wpisujesz nazwy graczy i wybierasz kolory za pomocą palety. Gracze z pustą nazwą nie biorą udziału w grze.

**Tura.**
1. Na końcu tury każdy gracz ma 5 kart na ręce.
2. Po kliknięciu karty na ręce wyświetla się opis wybranej karty po prawej stronie.
3. Połóż ją na podświetlonym polu planszy. Pierwszą kartę stawiasz na środku dolnej krawędzi planszy, kolejne muszą sąsiadować (bokiem) z Twoimi kartami.
4. Jeśli karta niszczy przeciwników, kliknij podświetlone wrogie karty, które chcesz usunąć.
5. Kliknij **END TURN**. Liczba punktów każdego gracza i jej zmiana w tej turze są widoczne w panelu po prawej stronie.

Po każdej turze plansza obraca się, więc każdy gracz zaczyna ze swojej strony.

**Koniec gry.** Gra trwa 20 rund. Na końcu zobaczysz wykres punktów wszystkich graczy rundą po rundzie oraz zwycięzcę.

### Karty

| Karta | Wartość | Działanie |
|---|---|---|
| **Archer** | 4 pkt | Po położeniu niszczy 1 wrogą kartę w sąsiedztwie (zasięg 1). |
| **Healer** | 1 pkt | Dodaje graczowi 1 punkt co turę. |
| **Mage** | tyle, ile najcenniejsza karta na planszy | Niszczy do 3 wrogich kart w sąsiedztwie (zasięg 1). |
| **Pikeman** | liczba Twoich Pikemanów na planszy | Nie robi nic poza zbieraniem punktów. |
| **Secret Agent** | 2 × liczba wrogich kart w zasięgu 2 | Można go postawić na dowolnym wolnym polu. |
| **Trebuchet** | 7 pkt | Niszczy wrogą kartę oddaloną o 2 lub 3 pola, tylko w liniach prostych. |
| **Cavalry** | 8 pkt | Po jej położeniu możesz zagrać dodatkową kartę. |

## Assety

Ukradliśmy. Muzyka to wybrane utworzy z Wiedźmina 1, dźwięki strzałów są pobrane z nagrań na yt czy stron z darmowymi samplami.
Pixelarty to pinterestowe grafiki spixelizowane przeze mnie (Konrada).

## Autorzy

- [@sigmod2](https://github.com/sigmod2)
- [KrzemienPasiasty](https://github.com/KrzemienPasiasty)
