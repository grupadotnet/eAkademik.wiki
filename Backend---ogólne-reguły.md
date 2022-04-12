# Wymagania
* .NET 5+
* PostgreSQL
* Visual Studio 2019/2022 lub Rider
* pgAdmin lub inne narzędzie do zarządzania bazami danych

# Setup aplikacji

1. Stworzyć bazę danych o nazwie **eAkademik**
2. Sprawdzić poprawność connection stringa (appsettings.developent.json)
3. Jeżeli posiadacie inny username lub password do bazy danych zmodyfikujcie plik json jednoczesnie dodajac go do .gitignore
4. Uruchomić migracje 
[Ef Core Migracje](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/managing?tabs=dotnet-core-cli)
5. Sprawdzić czy aplikacja się uruchamia

# Architektura

![image](https://user-images.githubusercontent.com/42520499/163015210-9c976b05-1ba3-4bdf-99d2-d095a1a35166.png)



# Struktura projektu

1.  Properties
2.  Context
3.  Controllers
4.  Migrations
5.  Services
6.  eAkademik.Model
7.  eAkademik.Seed

# Tworzenie migracji 

* Tabele bazodanowe za pomocą narzędzia Entity Framework Core mapowane są na klasy i vice versa.
* Klasy reprezentujące encje bazodanowe tworzymy w bibliotece klas **eAkademik.Model** w celu poprawy czytelności kodu i zarządzalności powiązań
* Na chwilę obecną załóżmy że encje bazodanowe będą anemiczne jak będzie czas pobawimy się DDD i OOP i będzie refactoryzować kod

1. Tworzenie tabeli 
* Należy stworzyć klasę w **eAkademik.Model**
* W **Context.cs** zdefiniować pole    `public DbSet<nazwa_klasy> Users { get; set; }`
* Jeżeli kolumny tabeli (czyli w klasie właściwości) mają mieć specjalne właśności (required, not null, default value ...). 
Tworzymy w katalogu **Context/EntityTypeConfigurations** klasę  `<nazwa_klasy>EntityTypeConfiguration`. Klasa ta musi implementować interfejs 
`IEntityTypeConfiguration<<nazwa_klasy>>`. W metodzie `Configure` implementujemy logikę określającą zachowanie tabeli wywołując metody obiektu `builder`
* Klasy `<nazwa_klasy>EntityTypeConfiguration` nie trzeba wywoływać ręcznie.
* Następnie należy stworzyć migrację `dotnet ef migrations add <nazwa_migracji>` lub `Add-Migration <nazwa migracji>`
* Kolejnym krokiem jest zaaplikowanie zmian znajdujących się w migracji za pośrednictwem `dotnet ef database update` lub `Update-Database`


2. Modyfikacja tabeli 






## Fluent API
[Fluent API Tutorial](https://www.entityframeworktutorial.net/efcore/fluent-api-in-entity-framework-core.aspx)


# Tworzenie seedów



