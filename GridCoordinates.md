# GridCoordinates
Jest strukturą przechowującą współrzędne na planszy.

## Metody/Funkcje:
### public static bool ValidateParams(string stringCoordinates)
Przeprowadza walidacje parametrów, jeżeli stringCoordinates jest prawidłowe to zostanie zwrócony rezultat funkcji bool ValidateParams(char x, int y)  w przeciwnym przypadku zostanie zwrócone false

### public static bool ValidateParams(char x, int y)
Sprawdza czy podzielone parametry są poprawne

### public string GetCombinedCoordinatesAsString()
Zwraca _x + _y