Event Schemas allows you to define field mappings of all the events.
it should be an implementation of  **Buonzz\Evorg\Schemas\SchemaInterface**

This interface has two methods:
* getEventName - is the event you wish to track, a-z characters only and no whitespace allowed. Should be the single form of the noun, like click instead of clicks.
* getMappings - is an associative array of fields with their mapping. example:

```
	public function getMappings(){
		$mappings = ['element' => ["type" => "string",  "index" => "not_analyzed"]];
		return $mappings;
	}
```

the valid values for mapping are [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html)

You can place the event schemes wherever you like. Once you are done creating your schemas, add it the **config/evorg.php file** in the event_schemas section:

```
	'event_schemas' =>[
		Buonzz\Evorg\Schemas\ClickSchema::class,
                Buonzz\Evorg\Schemas\ImpressionSchema::class,
                // end of built-in schemas, add yours below
	]
```