# 1. Opis aplikacji
Aplikacja, którą wykonałem jest prostym programem pełniącym rolę interfejsu użytkownika do zarządzania bazą danych. Program posiada następujące funkcje:
* dodanie rekordu,
* usunięcie rekordu,
* wyszukanie rekordu po imieniu lub/oraz po nazwisku,
* wyświetlenie wszystkich rekordów w bazie,
* edycja rekordu.

Projekt oparty jest na języku Java. Do połączenia interfejsu z bazą danych wykorzystałem bibliotekę JDBC. Interfejsu został wykonany przy pomocy biblioteki Swing, a jego wygląd prezentuję na poniższej grafice:

![Interfejs użytkownika](https://github.com/grzesiekzagorski/DataBase_Project/blob/master/zdjęcia/interfejs.jpg)

# 2. Baza danych
Baza danych została wykonana w języku SQL w oparciu o PostgreSQL - system zarządzania relacyjnymi bazami danych.
Baza składa się z 6 tabel, jej wygląd prezentuję na niżej zamieszczonym diagramie:

![Diagram Bazy](https://github.com/grzesiekzagorski/DataBase_Project/blob/master/zdjęcia/bazaDiagram.jpg) 

# 3.Opis użytych technologii i bibliotek

## JDBC

JDBC, czyli Java DataBase Conectivity - jest to interfejs pozwalający na ustanowienie połączenia do bazy danych z poziomu aplikacji napisanej w Javie. Biblioteki, których potrzebujemy, zawierają pakiety java.sql.* i są w taki sam sposób dostępny jak  kolekcje w pakietach java.util.* .

## Swing
Swing to technologia - zestaw bibliotek dla języka Java - służąca do implementacji aplikacji Graficznego Interfejsu Użytkownika (ang. Graphical User Interface, akr. GUI); zarówno typowych aplikacji uruchamianych bezpośrednio przez system operacyjny, jak i apletów osadzanych na stronach WWW.

## Intellij IDEA
Zintegrowane środowisko programowania Java (IDE) do tworzenia oprogramowania komputerowego.
 