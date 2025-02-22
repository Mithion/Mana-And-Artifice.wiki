### Sample Recipe
```json
{
	"type": "mna:eldrin-fume",
	"item": "mna:mote_air",
	"power_provided": 
	{
		"affinity": "WIND",
		"amount": 25600
	}
}

```

### Supported Properties

* **type**: Must be "mna:eldrin-fume"
* **item**: The burnable item, not the fuel.
* **power_provided**: An object consisting of the affinity and amount of power provided over the entire burn duration.