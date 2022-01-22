# Porównanie wydajności
|                     Method |      Mean |     Error |     StdDev |    Median |
|--------------------------- |----------:|----------:|-----------:|----------:|
|       GetOrdersSingleQuery | 23.469 ms | 4.0620 ms | 11.9770 ms | 27.233 ms |
|        GetOrdersSplitQuery |  1.444 ms | 0.1123 ms |  0.2938 ms |  1.332 ms |
|    GetAllOrdersSingleQuery | 22.143 ms | 0.4427 ms |  1.2045 ms | 21.959 ms |
|     GetAllOrdersSplitQuery | 37.564 ms | 0.7433 ms |  1.8510 ms | 37.521 ms |
|    GetCustomersSingleQuery |  6.246 ms | 0.2391 ms |  0.7011 ms |  6.220 ms |
|     GetCustomersSplitQuery |  6.462 ms | 0.5217 ms |  1.5135 ms |  6.139 ms |
|           GetProductsQuery |  1.927 ms | 0.2701 ms |  0.7485 ms |  1.596 ms |
|     GetQuarterProductSales |  5.796 ms | 0.1806 ms |  0.5180 ms |  5.750 ms |
| GetQuarterProductSalesLinq |  6.647 ms | 0.2031 ms |  0.5892 ms |  6.623 ms |

Pomiary wykonane z wykorzystaniem biblioteki BenchmarkDotNet

### Omówienie wyników

|       GetOrdersSingleQuery | 23.469 ms | 4.0620 ms | 11.9770 ms | 27.233 ms |

|        GetOrdersSplitQuery |  1.444 ms | 0.1123 ms |  0.2938 ms |  1.332 ms |


Pobranie zamówień dla danego klienta - pobieramy dużo danych z dwóch tabel - products i orders, widać wielką różnice w wydajności single vs split query

|    GetAllOrdersSingleQuery | 22.143 ms | 0.4427 ms |  1.2045 ms | 21.959 ms |   
                                                                                                                                  |     GetAllOrdersSplitQuery | 37.564 ms | 0.7433 ms |  1.8510 ms | 37.521 ms |


Pobranie wszystkich zamówień bez klientów - pobieramy wszystkie dane z orders i products bez zawężenia wyników - split query wykonuje się dłużej

|    GetCustomersSingleQuery |  6.246 ms | 0.2391 ms |  0.7011 ms |  6.220 ms |  
                                                                                                                                   |     GetCustomersSplitQuery |  6.462 ms | 0.5217 ms |  1.5135 ms |  6.139 ms |


Pobranie wszystkich klientów - bardzo niewielka różnica pomiędzy query

|     GetQuarterProductSales |  5.796 ms | 0.1806 ms |  0.5180 ms |  5.750 ms |   
                                                                                                                                  | GetQuarterProductSalesLinq |  6.647 ms | 0.2031 ms |  0.5892 ms |  6.623 ms | 


Wykonanie funkcji na bazie kontra to samo zapytanie napisane w LINQ. Widać niewielką różnice na korzyść funkcji. W naszym przypadku query nie jest bardzo skomplikowane, ale przy dużo bardziej złożonych zapytaniach można skorzystać nie tylko z szybszego wykonania funkcji lub procedury na bazie (np. dzięki cache), ale także na ręcznych optymalizacjach które automatycznie wygenerowany kod sql z entity framework nie będzie zawierał.

Query wygenerowane przez linq
```
      SELECT c.category_name, p.product_name, round(COALESCE(SUM((o.unit_price * CAST(o.quantity AS real)) * (1 - o.discount)), 0)::numeric, 1), (date_part('month', o0.shipped_date)::INT + 2) / 3
      FROM categories AS c
      INNER JOIN products AS p ON c.category_id = p.category_id
      INNER JOIN order_details AS o ON p.product_id = o.product_id
      INNER JOIN orders AS o0 ON o.order_id = o0.order_id
      WHERE (o0.shipped_date >= TIMESTAMP '1997-01-01 00:00:00') AND (o0.shipped_date <= TIMESTAMP '1997-12-31 00:00:00')
      GROUP BY c.category_name, p.product_name, (date_part('month', o0.shipped_date)::INT + 2) / 3
      ORDER BY c.category_name
```

Funkcja
```
    SELECT a.category_name,
                b.product_name,
                ROUND(SUM(c.unit_price * c.Quantity * (1 - c.Discount))::NUMERIC, 2) AS product_sales,
                concat('Qtr ', EXTRACT(quarter FROM d.shipped_date)) AS shipped_quarter
FROM categories a
         INNER JOIN products b ON a.category_id = b.category_id
         INNER JOIN order_details c ON b.product_id = c.product_id
         INNER JOIN orders d ON d.order_id = c.order_id
WHERE d.shipped_date BETWEEN date('1997-01-01') AND date('1997-12-31')
GROUP BY a.category_name,
         b.product_name,
         concat('Qtr ', EXTRACT(quarter FROM d.shipped_date))
ORDER BY a.category_name,
```