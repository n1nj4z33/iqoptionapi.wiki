To buy active you can use `api.buy(price, active_id, option, direction)` method

* `price - your price to buy`
* `active_id - active identifier`
* `option - type of option ("turbo" or "binary")`
* `direction - direction to buy ("call" or "put")`

```python
api.buy(10, 76, "turbo", "call")
```