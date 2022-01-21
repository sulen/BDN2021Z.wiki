# Entity Framework

Jako narzędzie do mapowania obiektowo-relacyjnego został użyty Entity Framework.
Zapewnia on możliwość pracy na obiektach, które reprezentują encje w bazie danych.

Przy bazie Northwind mamy podejście Database first, gdzie encje budowane są na podstawie istniejącej bazy. W naszym przypadku, używając bazy PostgreSQL, potrzebna była dodatkowa konfiguracja w kodzie, aby poprawnie poprowadzić nawigacje. 

Do pokazania różnych możliwości wykorzystania i optymalizacji Entity frameworka zostały stworzone następujące akcje
* orders/copy - operacja kopiowania, wykorzystuje metodę AsNoTracking() która powoduje nie śledzenia encji w kontekście i łatwe stworzenie jej kopii
* products/sales - wywołujemy tutaj raw SQL do wykonania funkcji bazodanowej i zmapowanie wyniku do specjalnie stworzonej encji. W sekcji porównania wydajności znajduje się porównanie czasu wykonania między funkcją na bazie i LINQ.
* products - zapytanie z wieloma filtrami, gdzie do query dodajemy tylko podane filtry tworząc obiekt typu IQueryable a dopiero później wywołujemy query
* orders - optymalizacja query poprzez jawne ustawienie zachowania AsSingleQuery lub AsSplitQuery, powodujące wykonanie jednego query lub wielu i później złożenie encji w kontekście (przy wielu join). Porównanie wydajności tych dwóch metod przy różnych query w sekcji porównania wydajności


**Obsługa konfliktów współbieżności**
Do pokazania w jaki sposób Entity framework może radzić sobie z konfliktami współbieżności skonfigurowano kolumnę ShippedDate w tabeli orders jako concurrency token
```
            builder.Entity<Order>()
                .Property(p => p.ShippedDate)
                .IsConcurrencyToken();
```
przy wystąpieniu konfliktu to właśnie pole będzie odpowiadać za jego rozwiązanie poprzez sprawdzenie czy jego wartość nie zmieniła się w czasie wykonywania transakcji