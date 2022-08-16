# ICanPlay
jest interfejsem który umożliwia stworzenie własnego bota do gry w statki albo interfejsu dla gracza ludzkiego.

```
public interface ICanPlay
{
    string GetPlayerName();
    GridCoordinates MakeMove(List<Tuple<GridCoordinates, bool>> shotsTaken, List<Ship> playerShips);
    ICanPlay ReturnCopy();
}
```

## Metody:
### string GetPlayerName()
Zwraca nazwę gracza która jest używana w klasie **GameControl** do sygnalizowania czy strzał był celny czy nie

### GridCoordinates MakeMove(List<Tuple<GridCoordinates, bool>> shotsTaken, List<Ship> playerShips)
* Zwraca GridCoordinates które reprezentują pozycje na planszy gdzie ma zostać posłany pocisk.
* Jako argumenty przyjmuje shotsTaken który reprezentuje poprzednie wystrzelone strzały wraz z flagą informującą czy to było trafienie czy nie.
* Jako drugi argument przyjmuje playerShips który przechowuje listę statków jaką gracz posiada, ten argument może być wykorzystany w przypadku tworzenia interfejsu do gry dla gracza ludzkiego w celu powiadomienia go o statusie i pozycji jego statków.

### ICanPlay ReturnCopy()
Zwraca kopie obiektu implementującego interfejs ICanPlay
