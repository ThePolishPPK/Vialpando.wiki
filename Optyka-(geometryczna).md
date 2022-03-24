# Optyka (geometryczna)

Optyka geometryczna jest uproszczonym modelem układu załamującego promienie świetlne. W zależności od typu soczewki światło może zostać skupione lub rozproszone. Dodatkowo soczewka może odbijać światło pod pewnym kątem.

## Zakres działań programu

Program tworzy kilka promieni świetlnych, które po napotkaniu soczewki załamują się pod odpowiednim kątem. Zależy on od kąta padania na soczewkę oraz odległości między środkiem soczewki a punktem jej trafienia. Soczewki można dodawać, usuwać, obracać, przesuwać oraz modyfikować ich wewnętrzne parametry.

## Funkcjonalność programu

Aby modyfikować soczewkę należy najechać na nią kursorem myszy. Obszar, o którym mowa, znajduje się w centrum soczewki i ma promień 30 px.

Przesuwanie soczewki odbywa się najechanie kursorem na ww. obszar, naciśnięciu lewego przycisku myszy, a następnie poruszenie kursorem.

W celu obrócenia soczewki należy najechać kursorem na ww. obszar, a następnie przekręcić kółkiem myszy. Ruch w górę obróci soczewkę zgodnie z ruchem wskazówek zegara, a w dół przeciwnie.

Aby modyfikować parametry soczewki, należy umieścić kursor w ww. obszarze oraz kliknąć prawy przycisk myszy. Spowoduje to otwarcie menu, w którym możliwa jest edycja parametrów tj.: wysokość, ogniskowa oraz typ soczewki. Wspomniane menu daje również możliwość usunięcia danej soczewki.

W celu utworzenia nowej soczewki należy umieścić kursor w wolnej przestrzeni tak, aby nie znajdował się w ww. obszarze interakcji innej soczewki. Następnie należy kliknąć prawy przycisk myszy, co spowoduje otwarcie ww. menu edycji.

Ilość promieni świetlnych oraz odstęp między nimi jest edytowalny w menu **Opcje**.

### Ograniczenia

| Parametr | Zakres od | Zakres do | Dokładność |
| --- | --- | --- | --- |
| Ilość promieni świetlnych | 0 | 50 | 1 |
| Odstęp między promieniami | 0.001 m | 100 m | 0.001 m |
| Skala | 10 px/m | 1000000 px/m | 0.01 px/m |
| Wysokość soczewki | 0.001 m | 2 * ogniskowa | 0.001 m |
| Ogniskowa | wysokość soczewki / 2 | 5 m | 0.001 m |