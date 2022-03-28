# Grawitacja

Grawitacja to zjawisko naturalne, polegające na wzajemnym przyciąganiu się dwóch lub więcej ciał. Jego wartość to natężenie pola, przedstawiana jako iloraz masy oraz siły działającej na ciało.

## Zakres działań programu

Program przedstawia zachowania obiektów, które oddziałują na siebie siłą grawitacji. Cała symulacja odbywa się w przestrzeni 2D, a obiekty na niej umieszczone są charakteryzowane cechami takimi jak: masa, promień, kolor, pozycja oraz prędkość wzdłuż osi X, oraz Y.

### Stan domyślny

Domyślnie w centrum układu znajduje się obiekt o masie oraz promieniu zbliżonym do ziemskiego. W nieco dalej znajduje się obiekt o masie 1 kg oraz promieniu 20% ziemskiego (Wartości dostosowane do jak najlepszej wizualizacji). Obiekt ten dodatkowo posiada prędkość V1 (orbitalną) równą +/- 5600 m/s.

## Funkcjonalność programu

### Zarządzanie obiektami

Obiekty można dodawać poprzez menu **Obiekty** > **Dodaj nowy obiekt**. Lub poprzez kliknięcie prawym przyciskiem myszy w puste miejsce symulowanego środowiska.

Modyfikacji podlegają wszystkie parametry obiektu. Aby je modyfikować, należy wybrać menu **Obiekty** > *{Numer obiektu}* > *Wartość*, lub poprzez kliknięcie prawego przycisku myszy na obiekcie.

Pola edycyjne są przystosowane do wprowadzenia wartości liczbowych w notacji naukowej (więcej na [Wikipedii](https://pl.wikipedia.org/wiki/Notacja_naukowa)) lub liczb zmiennoprzecinkowych z ustaloną ilością miejsc po przecinku. Po kliknięciu danej wartości rozpoczyna się jej edycja poprzez przesuwanie kursora. Kliknięcie pola z kolorami otwiera nowe okno nazywane *color picker*'em, pozwala ono na wybieranie koloru z pomocą przystosowanego do tego celu okienka oraz z wykorzystaniem formatu RGB lub HSV.

Wszystkie parametry można wpisać również "z klawiatury", wystarczy kliknąć pole edycyjne lewym przyciskiem myszy, jednocześnie trzymając **Control**.

Pozycje obiektów można zmieniać sprawniej poprzez naciśnięcie na nie lewego przycisku myszy oraz poruszając kursorem.

### Zarządzanie środowiskiem

Środowisko może być skalowane, dokonuje się tego w **Opcje** > **Skala**, gdzie podawana wartość to ilość metrów na jeden wyświetlany piksel.

Czas upływający w symulacji jest również skalowalny, a jego konfiguracja znajduje się w **Opcje** > **Szybkość czasu**. Wartość ta określa ilość sekund jakie minie w symulacji, gdy w rzeczywistości minie dokładnie jedna.

Wektory sił posiadają wiele konfigurowalnych parametrów tj.: skala, grubość linii, kąt strzałek, długość strzałek oraz kolor. Wszystkie te wartości modyfikowalne są w menu **Opcje** > **Opcje wektorów**. Jedynym niemodyfikowalnym bezpośrednio parametrem jest długość wektora, gdyż jest on zależny od siły działającej na ciało. Można jednak skalować wszystkie wektory jednocześnie, aby dostosować ich optymalny rozmiar.

Osie są dodatkową funkcjonalnością domyślnie wyłączoną, aby je aktywować, należy zaznaczyć okienko w **Opcje** > **Osie**. Jedynymi modyfikowalnymi parametrami osi są kolory etykiet oraz strzałek, możliwe do konfiguracji w **Opcje** > **Opcje osi**.

Aby przesunąć środowisko, należy kliknąć i przytrzymać lewy przycisk myszy w dowolnym miejscu środowiska, a następnie poruszać kursorem. W celu zmienienia skali całego układu można skorzystać z kółka myszy, przekręcenie kółka w górę spowoduje przybliżenie, a w dół oddalenie środowiska.

*Dodatkowo każdy obiekt próbujący przekroczyć zakres środowiska zostanie zatrzymany na jej granicach.*

### Ograniczenia

#### Środowisko

| Parametr | Zakres od | Zakres do | Dokładność |
| --- | --- | --- | --- |
| Skala | 0.05 m/px | 2¹⁸ m/px = 524 288 m/px | 0.01 m/px |
| Prędkość upływu czasu | 0 sim(s)/s | 2¹³ sim(s)/s = 16 384 sim(s)/s | 0.01 sim(s)/s |

*Wielkość środowiska jest stała i wynosi dokładnie 8\*10⁸m na 8\*10⁸m.*

Jednostka *sim(s) / s* to współczynnik czasu symulowanego do rzeczywistego. Przykładowo, 5 sim(s)/s oznacza minięcie 5 sekund w symulacji gdy w rzeczywistości jest to jedna sekunda.

#### Obiekty

| Parametr | Zakres od | Zakres do | Dokładność |
| --- | --- | --- | --- |
| Masa | 0.001 kg | 1\*10³⁰ kg | 5 cyfr znaczących |
| Promień | 0.001 m | 1\*10⁷ m | 0.001 m |
| Prędkość √X²+Y² | 0 m/s | 299 792 458 m/s | 0.00001 m/s |
| Pozycja X i Y | - 4\*10⁸ m | 4\*10⁸ m | ∞ m |

#### Wektory

| Parametr | Zakres od | Zakres do | Dokładność |
| --- | --- | --- | --- |
| Skala | 0.001 N/px | 1024 N/px | 0.00001 N/px |
| Szerokość | 0 px | 16 px | 1 px |
| Kąt grotu | 0° | 180° | 0.01° |
| Długość grotu | 0 px | 128 px | 1 px |