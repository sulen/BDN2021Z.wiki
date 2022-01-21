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

W entity framework możemy zapewnić transakcyjność na dwa sposoby:
* wykonać metode SaveChanges() która wysyła wszystkie wykonane w danym zakresie(scope) zmiany
* jawnie stworzyć i wykonać transakcje

W poniższym przykładzie widać obydwie te metody

```
            using var transaction = _dbContext.Database.BeginTransaction();

            var id = await _dbContext.Orders.Select(x => x.OrderId).MaxAsync();
            var order = _mapper.Map<Order>(orderDto);
            order.OrderId = (short)(id + 1);
            foreach (var product in orderDto.Products)
            {
                order.OrderDetails.Add(new OrderDetail
                {
                    ProductId = product.ProductId,
                    Quantity = product.Quantity,
                });
            }
            await _dbContext.Orders.AddAsync(order);
            await _dbContext.SaveChangesAsync();
            transaction.Commit();
```

### Wyświetlanie zamówień klienta

Możemy także wylistować wszystkie zamówienia klienta poprzez endpoint `GET /Orders​/{customerId}`