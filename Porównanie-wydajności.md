# Porównanie wydajności

|                     Method |      Mean |     Error |    StdDev |    Median |
|--------------------------- |----------:|----------:|----------:|----------:|
|       GetOrdersSingleQuery |  3.499 ms | 0.5747 ms | 1.5734 ms |  2.788 ms |
|        GetOrdersSplitQuery |  1.480 ms | 0.0673 ms | 0.1908 ms |  1.436 ms |
|    GetAllOrdersSingleQuery | 21.409 ms | 0.4988 ms | 1.4150 ms | 21.047 ms |
|     GetAllOrdersSplitQuery | 34.286 ms | 0.6821 ms | 1.6859 ms | 33.774 ms |
|           GetProductsQuery |  1.704 ms | 0.1291 ms | 0.3662 ms |  1.559 ms |
|     GetQuarterProductSales |  5.488 ms | 0.1558 ms | 0.4342 ms |  5.394 ms |
| GetQuarterProductSalesLinq |  6.310 ms | 0.1847 ms | 0.5300 ms |  6.192 ms |
|         GetCustomersSingle |  5.885 ms | 0.1557 ms | 0.4518 ms |  5.779 ms |
|          GetCustomersSplit |  5.361 ms | 0.2587 ms | 0.7254 ms |  5.076 ms |

Pomiary wykonane z wykorzystaniem biblioteki BenchmarkDotNet

### Omówienie wyników

