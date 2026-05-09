# Pizza
Web API Evidence


(A)
 static PizzaService()
    {
        Pizzas = new List<Pizza>
        {
            new Pizza { Id = 1, Name = "Classic Italian", IsGlutenFree = false },
            new Pizza { Id = 2, Name = "Veggie", IsGlutenFree = true },
            new Pizza { Id = 3, Name = "Pepperoni", IsGlutenFree = false }
        };
    }

(B)
    HTTP/1.1 200 OK
Connection: close
Content-Type: application/json; charset=utf-8
Date: Sat, 09 May 2026 15:52:44 GMT
Server: Kestrel
Transfer-Encoding: chunked

[
  {
    "id": 1,
    "name": "Classic Italian",
    "isGlutenFree": false
  },
  {
    "id": 2,
    "name": "Veggie",
    "isGlutenFree": true
  },
  {
    "id": 3,
    "name": "Pepperoni",
    "isGlutenFree": false
  }
]

Sales Summary Function


string GenerateSalesSummary(List<FileSalesResult> details)
{
    var sb = new StringBuilder();
    double totalSales = details.Sum(x => x.Total);

    sb.AppendLine("Sales Summary");
    sb.AppendLine("----------------------------");
    sb.AppendLine($" Total Sales: {totalSales:C}");
    sb.AppendLine();
    sb.AppendLine(" Details:");

    foreach (var item in details)
    {
        sb.AppendLine($"  {item.FileName}: {item.Total:C}");
    }

    return sb.ToString();
}

