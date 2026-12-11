# Laboratorium A: segmentacja zwierząt (Oxford-IIIT Pet)

**Cel:** oddzielić sylwetkę kota lub psa od tła metodami klasycznymi, bez sieci neuronowych.
Wynikiem dla każdego zdjęcia jest maska: `1` = zwierzę, `0` = tło.

## Co zawiera notebook `lab_A_segmentacja.ipynb`

| Zadanie | Zawartość |
|---|---|
| 1. Dane | pobranie i wczytanie zbioru, przykłady z maskami, podział na train / val / test |
| 2. Metoda podstawowa | GrabCut startujący od prostokąta w środku zdjęcia |
| 3. Metoda ulepszona | filtr medianowy, start od elipsy, morfologia, największy obiekt; porównanie z podstawową |
| 4. Ocena | dobór parametrów na `val`, wyniki IoU i Dice na `test` |
| 5. Błędy | przykłady nadsegmentacji i niedosegmentowania, przyczyny, propozycje ulepszeń |

## Wyniki na teście (3669 zdjęć)

| Metoda | IoU | Dice |
|---|---|---|
| podstawowa | 0,683 | 0,769 |
| ulepszona | **0,721** | **0,806** |

IoU i Dice mówią, jak dobrze maska pokrywa się z referencyjną (1 = idealnie).
Piksele niejednoznaczne (`trimap = 3`) są pomijane.

## Pliki i ich położenie

Ścieżki są liczone od folderu, w którym leży notebook.

| Co | Gdzie | Po co |
|---|---|---|
| zdjęcia | `pet/data/images/` | dane wejściowe (pobrane) |
| maski referencyjne | `pet/data/annotations/trimaps/` | do oceny wyników (pobrane) |
| listy podziału | `train.txt`, `val.txt`, `test.txt` | ten sam podział w laboratorium B |
| maski predykcji | `pet/predictions_test/` | 3669 masek metody ulepszonej, do porównania z laboratorium B |
| tabele i wykresy | wyjścia komórek notebooka | nie są zapisywane do osobnych plików |

