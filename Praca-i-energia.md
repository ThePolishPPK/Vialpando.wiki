# Ruch harmoniczny

Ruch harmoniczny jest najprostszym rodzajem drgań. Przykładem może być modelowy ruch ciężarka na sprężynie.

## Zakres działań programu

Program przedstawia zachowanie bloczku umieszczonego na podłożu oraz połączonego ze sprężyną. Współczynnik tarcia między podłożem a blokiem jest równy zeru. Na bieżąco obliczana jest energia kinetyczna, potencjalna, siła, przyśpieszenie oraz prędkość poruszającego się bloczku. Dane te są wyświetlane cały czas na ekranie. Dodatkowo przemieszczenie jest umieszczane na wykresie.

## Funkcjonalność programu

Blok w każdym momencie można "złapać" kursorem myszy poprzez naciśnięcie lewego przycisku na niego. Taki blok można przesuwać w prawo lub lewo do momentu osiągnięcia limitu długości sprężyny, lub jej początku.

Parametry programu, jakie można modyfikować to:

- Ilość zwojów sprężyny

- Długość zwojów sprężyny

- Masa bloku

- Współczynnik sprężystości

- Odległość punktu równowagi od początku sprężyny

### Ograniczenia

| Parametr | Zakres od | Zakres do | Dokładność |
| --- | --- | --- | --- |
| Ilość zwojów | 1 | 256 | 1 |
| Długość zwojów | 0.001 m | 1 m | 0.001 m |
| Masa bloku | 0.01 kg | 256 kg | 0.01 kg |
| Punkt równowagi | 0.01 m | Ilość * długość zwojów | 0.01 m |
| Współczynnik sprężystości | 0.01 | 16 | 0.001 |