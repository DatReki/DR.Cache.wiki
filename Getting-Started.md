To get started using the library you first have to configure it. You have to do this before you call the library elsewhere.
```cs
MemoryCacheOptions options = new()
{
    //The maximum amount of items in the cache.
    SizeLimit = 100
};

_ = new Configuration(TimeSpan.FromMinutes(10), options);
```
In this example, we simply say that the cache can maximum hold 100 items and that each item within the cache stays for 10 minutes.
With [MemoryCacheOptions](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.caching.memory.memorycacheoptions?view=dotnet-plat-ext-6.0&viewFallbackFrom=net-6.0) you can configure additional options.

From here on you can start calling the methods in the library. You can either get/pass objects from/to the functions or use generics

## Add item to the cache
```cs
Cache.Set("keyName", "Value");
```
`keyName` must always be a string but `value` can be an object or a generic. If you want to use a generic:
```cs
public partial class Data
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public List<string> Tags { get; set; } = new();
    public DateTime Created { get; set; }
    public DateTime Updated { get; set; }
    public double Price { get; set; }
}

Data productData = new Data()
{
    Name = "Wooden door",
    Description = "Height: 1.2m. Width: 40cm. Depth: 5cm.",
    Tags = new() { "Door", "Wood" },
    Created = DateTime.ParseExact("24/05/2019", "d/M/yyyy", CultureInfo.InvariantCulture),
    Updated = DateTime.ParseExact("04/08/2021", "d/M/yyyy", CultureInfo.InvariantCulture),
    Price = 45.64
};

Cache.Set<Data>("keyName", productData);
```

## Get item from the cache
```cs
object result = Cache.Get("keyName");
// Or
Data result = Cache.Get<Data>("keyName");
```

## Check if cached item exits
```cs
bool result = Cache.Exists("keyName");
// Or
bool result = Cache.Exists<Data>("keyName");
```

## Try to get an item from cache
```cs
if (Cache.TryGetValue("keyName", out object result)) { }
// Or
if (Cache.TryGetValue<Data>("keyName", out Data result)) { }
```

## Update cached item
```cs
productData = new Data()
{
    Name = productData.Name,
    Description = "Height: 1.4m. Width: 45cm. Depth: 6.5cm",
    Tags = productData.Tags,
    Created = productData.Created,
    Updated = DateTime.UtcNow,
    Price = 35.70
};

Cache.Update("keyName", productData);
// Or
Cache.Update<Data>("keyName", productData);
```

## Remove cached item
```cs
Cache.Remove("keyName");
```
