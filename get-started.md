* 1.Prepare a json file than describe the native class or globals.
```
{
	"className":"Point",
	"functions": {
		"move" : {
			"returnType" : "int",
			"args"   : [
				{"name":"x", "type":"int32_t"},
				{"name":"y", "type":"int32_t"}
			]
		},
		"add" : {
			"returnType" : "string",
			"args"   : [
				{"name":"x", "type":"int32_t"},
				{"name":"y", "type":"int32_t"}
			]
		},
		"copy" : {
			"returnType" : "bool",
			"args"   : [
				{"name":"other", "type":"Point*"}
			]
		}
	},
	"attributes" : [
		{"name":"x", "type":"int32_t"},
		{"name":"y", "type":"int32_t"},
		{"name":"magic", "type":"string"}
	],
	"constants" : [
		{"name":"DEFAULT_NAME", "type":"string", "value":"jim"},
		{"name":"DEFAULT_X", "type":"int32_t", "value":10},
		{"name":"DEFAULT_Y", "type":"int32_t", "value":100}
	]
}
```

* 2.run the script 
```
mkdir -p output
node gen-v8-binding.js samples/point.json
```

This will generate 4 files:

* 1).output/PointBinding.h : the header file of the binding functions.
* 2).output/PointBinding.cpp :the implemention file of the binding functions.
* 3).output/Point.h
* 4).output/Point.cpp
