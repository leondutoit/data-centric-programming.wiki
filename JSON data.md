Just like delimited data, [JSON](http://json.org/) data, short for JavaScript Object Notation is nearly everywhere in the data science world. Similar to a data frame, a JSON object is a 'container' for data. The data it contains can have many different types. The basic structure is a set of key/value pairs. Let's look at the possible combinations for key/value pairs and a specific example.

```JSON
// generally
{
  <string>: <string, number, object, array, true, false, null>
}

// example
{
  "key1": "bla",
  "key2": 80,
  "key3": { "key3Inner": 9 },
  "key4": [5, 6, 6, 7, 3, 4],
  "key5": true,
  "key6": false,
  "key7": null 
}
```

### Python

### R