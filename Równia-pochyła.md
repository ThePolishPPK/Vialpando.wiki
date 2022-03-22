# Równia pochyła

Równia pochyła to jedna z maszyn prostych tworzona za pomocą dwóch płaszczyzn znajdujących się pod pewnym kątem do siebie. Ciało na niej umieszczone przedstawia pewien rozkład sił działający na niego, a nawet ruch jeśli siła tarcia jest mniejsza aniżeli ześlizgu.

## Zakres działań programu

Program przedstawia równie pochyłą na bazie trójkąta, która jest charakteryzowana parametrami tj.: długość, kąt nachylenia od płaszczyzny poziomej oraz tarcie. Umieszczony na niej blok posiada swoją masę. Na cały układ działa również siła grawitacji, która może ulec zmianie.

W prawym górnym rogu są dodatkowo wyświetlane przydatne informacje o układzie tj.:

- Prędkość obiektu

- Siła grawitacji oddziaływająca na obiekt

- Siła tarcia obiektu o równię

- Siła "ześlizgu" jaka działa na obiekt

- Siła nacisku obiektu na równię

- Siła z jaką podłoże oddziałuje na obiekt

## Funkcjonalność programu

Wszystkie parametry dotyczące równi oraz obiektu tj.: masa, natężenie pola grawitacyjnego, kąt równi, współczynnik tarcia oraz dystans, można edytować suwakami na ekranie głównym.

Obiekt po zsunięciu się z równi zostaje zatrzymany, można go przywrócić ponownie na początek równi pochyłej, należy wówczas skorzystać z przycisku **Przenieś na górę**.

Wektory sił oraz czas są skalowalne. Za pomocą suwaka w **Opcje** > **Skala wektorów siły** można zmieniać wartość skali, gdzie podawana wartość to proporcja wartości siły do ilości pikseli na ekranie. Skalę czasu modyfikuje się w **Opcje** > **Szybkość czasu**, gdzie wartość to proporcja czasu rzeczywistego to tego z symulacji.

Środowisko można skalować za pomocą kółka myszy. Przekręcenie kółka w górę powoduje przybliżenie, a w dół oddalenie.

Cały widok układu można przesuwać poprzez naciśnięcie i przytrzymanie lewego przycisku myszy wraz z przesuwaniem kursora.

### Ograniczenia

| Parametr | Zakres od | Zakres do | Dokładność |
| --- | --- | --- | --- |
| Masa obiektu | 0.01 kg | 65 536 kg | 0.01 kg |
| Przyspieszenie grawitacyjne | 0.1 m/s² | 256 m/s² | 0.1 m/s² |
| Kąt nachylenia równi | 0° | 90° | 0.1° |
| Współczynnik tarcia | 0 | 100 | 0.01 |
| Droga pokonywana przez blok | 0.001 m | 4 096 m | 0.001 m |