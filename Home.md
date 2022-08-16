# Battleships

Projekt umożliwia symulacje gry w statki. [Battleships (game)](https://en.wikipedia.org/wiki/Battleship_(game))

## Jak przeprowadzić symulacje?
Do symulacji jest używana klasa **GameControl**
Klasa przyjmuje następujące argumenty:
1. obiekt klasy implementującej interfejs ICanPlay
2. obiekt klasy implementującej interfejs ICanPlay
3. maksymalną liczbę tur w symulacji (domyślnie 150)
4. poziom "gadatliwości" symulacji (domyślnie 1)

### Przykładowe przeprowadzenie symulacji:
```
BattleshipBot bot1 = new BattleshipBot("Adam");
BattleshipBot bot2 = new BattleshipBot("Bob");
GameControl gameControl = new GameControl(bot1, bot2, 230, 1);
gameControl.StartFullGame();
```

## Możliwość napisania własnego bota lub interfejsu gracza do gry w statki:
Wystarczy napisać klasę która implementuje interfejs ICanPlay, interfejs ma obecnie 3 metody więc nie powinno być to trudne.

## Możliwość zagrania przeciwko komputerowi:
Zaimplementowałem przykładową klasę **BattleshipsPlayer** która pozwala na rozgrywkę z okna konsoli.