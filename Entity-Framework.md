# Entity Framework

Jako narzędzie do mapowania obiektowo-relacyjnego został użyty Entity Framework.
Zapewnia on możliwość pracy na obiektach które reprezentują encje w bazie danych przy okazji dając transakcyjność i kontrole zasobów.

Przy bazie Northwind mamy podejście Database first, gdzie encje budowane są na podstawie istniejącej bazy. W naszym przypadku, używając bazy PostgreSQL, potrzebna była dodatkowa konfiguracja, aby poprawnie poprowadzić nawigacje. 