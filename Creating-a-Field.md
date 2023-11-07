## Creating a Field. 
Fields also extends the Common prototype and has some basic requirements, while form fields including buttons can also be long, it is suggested to make a separate file for it. and be able to manage everything separately and keep the codebase clean.

### A simple field consists of the following. 
```
 public function fieldName()
    {
        $fields[] = [[
            "name"=>"",
            "type"=>"",
            "placeholder"=>"",
            "required"=>true,
            "label"=>"",
        ],
        ];

        return $fields;
    }
```
## Parameters
While fields are more like your general form fields with the following parameters.
```
"name" => "desc",
"desc" => "Short description, shared with the user.",
"value" => "",
"type" => "textarea",
"rows" => 4,
"required" => true
```
It consists of several parameters you can add such as:
- #### Name
- Description
- Value 
- Type [File, text, number, checkbox, textarea,hidden,dropzone,] and more
- rows [usual for text areas to define the height]
- required [true or false]
- id 
- min and max 
- multiple [true]
- options [for select type, and add values also]
- step

and more.

## Code Sample 
A field can be structured with more context and variables like styles, and settings. And example below has multiple fields defined in a single form.

```
public static function test(array $doc_type): array
	{
		return [[
			"type" => "hidden",
			"name" => "doc_type_id",
			"value" => $doc_type['doc_type_id']
		],[
			"type" => "hidden",
			"name" => "address",
			"value" => true
		],[
			"row_style" => [
				"height" => "100%",
			],
			"style" => [
				"height" => "100%",
			],
			"type" => "dropzone",
			"placeholder" => "To test the address identification,<br><b>drag and drop ".str::A(DocType::getTitle($doc_type))."</b> to test against.",
			"settings" => [
				"acceptedFiles" => "image/*,application/pdf,.heic",
			]
		]];
	}
```
Defining multiple fields within one field name usually works when you creating a form and perhaps you want 2 fields in a row, you do something like this: 
```
$fields[] = [[
            "name"=>"Name",
            "type"=>"text",
            "placeholder"=>"",
            "required"=>true,
            "label"=>"",
        ],[
            "name"=>"Surname",
            "type"=>"text",
            "placeholder"=>"",
            "required"=>true,
            "label"=>"",
        ],
        ];
```
Above we have created 2 form fields which will display within a row, making new defined field will create a new row. e.g 
```
$fields[] = [[
            "name"=>"Email",
            "type"=>"email",
            "placeholder"=>"",
            "required"=>true,
            "label"=>"",
        ]];

$fields[] .= [[
            "name"=>"Mobile",
            "type"=>"text",
            "placeholder"=>"",
            "required"=>true,
            "label"=>"",
        ]];
```
Above we have created 2 fields separate from each other and which generates on 2 separate rows. You can assign size to a field using the "size" parameter and it would require a general Bootstrap direction column e.g 
```
"size"=>"sm-2"
```
This field will have a size 2 of column 12 on a bootstrap structure.
* You can add multiple elements to a field, and elements
```
$fields[] = [
"type" => "number",
"name" => "refresh_minutes",
"value" => $refresh_minutes,
"step" => 1,
"min" => 0,
"label" => [
            "title" => "Refresh frequency",
            "desc" => "Set the number of minutes between each refresh.",
          ],
"desc" => "If no time or zero is set, the tile will not refresh."
];
```
Once the field are created they can be used on the forms. See forms page to understand how to create forms
```
$form = new Form([
            "action"=>"search",
            "rel_table"=>"client",
            "fields"=> Field::companyNo(),
        ]);
```
