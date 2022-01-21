# Operacje składania zamówień

### Dodawanie zamówień

Do wykoniania operacji złożenia zamówienia dostępny jest endpoint `POST /Orders`.

Przykładowe body które przyjmuje endpoint:
```
{
  "customerId": "ANATR",
  "employeeId": 1,
  "orderDate": "2022-01-21T18:22:38.196Z",
  "requiredDate": "2022-01-21T18:22:38.196Z",
  "shippedDate": "2022-01-21T18:22:38.196Z",
  "shipVia": 1,
  "freight": 0,
  "shipName": "string",
  "shipAddress": "string",
  "shipCity": "string",
  "shipRegion": "string",
  "shipPostalCode": "string",
  "shipCountry": "string",
  "products": [
    {
      "productId": 1,
      "quantity": 1
    },
    {
      "productId": 2,
      "quantity": 1
    }
  ]
}
```

Wygenerowana transakcja SQL:
```
INSERT INTO orders (order_id, customer_id, employee_id, freight, order_date, required_date, ship_address, ship_city, ship_country, ship_name, ship_postal_code, ship_region, ship_via, shipped_date)                                            
VALUES (@p0, @p1, @p2, @p3, @p4, @p5, @p6, @p7, @p8, @p9, @p10, @p11, @p12, @p13);                                
                 
INSERT INTO order_details (order_id, discount, product_id, quantity, unit_price)                                        
VALUES (@p14, @p15, @p16, @p17, @p18);
```


### Wyświetlanie zamówień klienta

Możemy także wylistować wszystkie zamówienia klienta poprzez endpoint `GET /Orders​/{customerId}`