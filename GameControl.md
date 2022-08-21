# GameControl
Jest klasą która przeprowadza symulacje gry w statki.

## Metody/Funkcje
### private void NextTurnAuto()
* jest używana przez **public void StartFullGame()**
* wywołuje metodę **MakeMove** graczy/botów
* Wypisuje w konsoli odpowiednie komunikaty

### private void EndGameByTimeOut()
* wypisuje komunikat w przypadku gdy osiągnięto maksymalną liczbę tur

### private void EndGameByWin()
* wypisuje komunikat w przypadku gdy jeden z graczy/botów wygrał

### private void ShowGameRecap()
* wypisuje podsumowanie gry

### public void PlaceShipsMain()
* ustawia dla każdego gracza statki
* dla każdego statku wywołuje metodę **PlaceShipRandomlyForPlayer**

### private void PlaceShipRandomlyForPlayer(int size, List<GridCoordinates> takenGrids, string shipName, int playerIndex)
* losuje współrzędne max x razy, jeżeli współrzędne są prawidłowe to są one zwracane, w przypadku nie znalezienia poprawnych współrzędnych zostaną wybrane pierwsze prawidłowe współrzędne

### private Tuple<bool, GridCoordinates[]> VerifyFreeGridsAndReturnThem(List<GridCoordinates> takenGrids, GridCoordinates coordinates, int size, Direction direction)
* sprawdza czy dane są współrzędne pod względem:
    * czy pole jest wolne
    * czy pole mieści się w polu gry
* jeżeli współrzędne są poprawne to zwraca **TRUE** oraz tablice z współrzędnymi dla danego statku
* w przeciwnym przypadku zwracane jest **FALSE** oraz pusta tablica

### public void StartFullGame()
* obsługuje całą logikę symulacji
* wywołuje metodę **NextTurnAuto**
* zwiększa licznik tur
