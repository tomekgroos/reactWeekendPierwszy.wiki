# Zadania domowe z React JS 

## Ćwiczenie 1

1.	Utwórz komponent, który będzie zawierał dane osobowe (Imię, Nazwisko, Wiek, Płeć) i wyświetl je na ekranie,
2.	Dodaj konieczną walidację dla każdego z pól (Wiek musi być liczbą, płeć musi być jedną wartością z ‘k’ oraz ‘m’, Imię i nazwisko musi zaczynać się wielką literą i mieć minimalną długość dwóch znaków),
3.	Pamiętaj o wyświetlaniu wyniku walidacji,
4.	Pamiętaj o przechowywaniu stanu aplikacji w komponencie.


## Ćwiczenie 2

1.	Stwórz komponent Parent,
2.	Stwórz komponent NestedInParent, który będzie otrzymywał od parent dane nt. Imienia i Nazwiska autora skryptu (mogą być ręcznie wpisane w kodzie). Komponent NestedInParent powinien być tworzony (wkomponowany) w komponent parent (użyj this.props).
3.	Stwórz trzeci komponent o nazwie LowestChild, który będzie otrzymywał od NestedInParent dane nt. Imienia i Nazwiska autora skryptu (użyj this.props) oraz je wyświetlał.

Pamiętaj, że dane mają być zdefiniowane jedynie w parent. Od parent są one przekazywane w dół do NestedInParent, a z  NestedInParent do  LowestChild. W przypadku każdego przekazania w dół należy użyć mechanizmu props (this.props).


## Ćwiczenie 3

1.	Stwórz komponent Calc, który nie posiada stanu, ale pozwala na wprowadzenie (okno prompt) wartości liczbowych,
2.	Stwórz komponent Parent zawierający stan, w którym przechowywana jest i wyświetlana suma liczb wprowadzanych przez użytkownika. Komponent Parent powinien zawierać w sobie utworzenie komponentu Calc.

This.state powinien być utworzony i przechowywany w Parent.


## Ćwiczenie 4

1.	Utwórz komponent LifecycleTest, w którym stan będzie reprezentowany przez jedną wartość liczbową o nazwie counter, do której będzie można odwołać się poprzez this.state. counter (Pamiętaj o konstruktorze, w którym zainicjalizujesz stan i tym, że pierwsza linia konstruktora musi posiadać super(props);
2.	Wartość counter będzie zwiększana podczas klikania w przycisk, który także w danym komponencie należy zdefiniować,
3.	Jeśli wartość jest większa niż 10 to licznik powinien zostać wyświetlany, jeśli nie jest większa niż 10 to nie powinien być wyświetlany. Użyj shouldComponentUpdate() aby zdefiniować zachowanie komponentu (to czy powinien być odświeżany czy też nie)


## Ćwiczenie 5

1.	Utwórz nowy komponent z routingiem do minimum 4 podstron. Każda podstrona powinna generować inny komponent. Mogą to być także pozostałe komponenty z pracy domowej.

