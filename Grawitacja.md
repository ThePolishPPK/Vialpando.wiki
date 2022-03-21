# Grawitacja

Grawitacja to zjawisko naturalne, polegające na wzajemnym przyciąganiu się dwóch lub więcej ciał. Jego wartość to natężenie pola, przedstawiana jako iloraz masy oraz siły działającej na ciało.

## Zakres działań programu

Program przedstawia zachowania obiektów, które oddziałują na siebie siłą grawitacji. Cała symulacja odbywa się w przestrzeni 2D, a obiekty na niej umieszczone są charakteryzowane cechami takimi jak: masa, promień, kolor, pozycja oraz prędkość wzdłuż osi X, oraz Y.

### Stan domyślny

Domyślnie w centrum układu znajduje się obiekt o masie oraz promieniu zbliżonym do ziemskiego. W nieco dalej znajduje się obiekt o masie 1 kg oraz promieniu 20% ziemskiego (Wartości dostosowane do jak najlepszej wizualizacji). Obiekt ten dodatkowo posiada prędkość V1 (orbitalną) równą +/- 5600 m/s.

## Funkcjonalność programu

### Zarządzanie obiektami

Obiekty można dodawać poprzez menu **Obiekty** > **Dodaj nowy obiekt**.

Modyfikacji podlegają wszystkie parametry obiektu. Aby je modyfikować, należy wybrać menu **Obiekty** > *{Numer obiektu}* > *Wartość*. Pola edycyjne są przystosowane do wprowadzenia wartości liczbowych w notacji naukowej (więcej na [Wikipedii](https://pl.wikipedia.org/wiki/Notacja_naukowa)), po kliknięciu danej wartości rozpoczyna się jej edycja. Kliknięcie pola z kolorami otwiera nowe okno nazywane *color picker*'em, pozwala ono na wybieranie koloru z pomocą przystosowanego do tego celu okienka oraz z wykorzystaniem formatu RGB lub HSV.

### Zarządzanie środowiskiem

Środowisko może być skalowane, dokonuje się tego w **Opcje** > **Skala**, gdzie podawana wartość to ilość metrów na jeden wyświetlany piksel.

Czas upływający w symulacji jest również skalowalny, a jego konfiguracja znajduje się w **Opcje** > **Szybkość czasu**. Wartość ta określa ilość sekund jakie minie w symulacji, gdy w rzeczywistości minie dokładnie jedna.

Wektory sił posiadają wiele konfigurowalnych parametrów tj.: skala, grubość linii, kąt strzałek, długość strzałek oraz kolor. Wszystkie te wartości modyfikowalne są w menu **Opcje** > **Opcje wektorów**. Jedynym niemodyfikowalnym bezpośrednio parametrem jest długość wektora, gdyż jest on zależny od siły działającej na ciało. Można jednak skalować wszystkie wektory jednocześnie, aby dostosować ich optymalny rozmiar.

Osie są dodatkową funkcjonalnością domyślnie wyłączoną, aby je aktywować, należy zaznaczyć okienko w **Opcje** > **Osie**. Jedynymi modyfikowalnymi parametrami osi są kolory etykiet oraz strzałek, możliwe do konfiguracji w **Opcje** > **Opcje osi**.

Aby przesunąć środowisko, należy kliknąć i przytrzymać lewy przycisk myszy w dowolnym miejscu środowiska, a następnie poruszać kursorem. W celu zmienienia skali całego układu można skorzystać z kółka myszy, przekręcenie kółka w górę spowoduje przybliżenie, a w dół oddalenie środowiska.