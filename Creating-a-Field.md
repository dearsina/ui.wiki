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
- Name

---- Name is the name given to the field for input reference purposes.
- Description

---- Description is a mini paragraph provided to the input field which will display below or above the input field, usually explaining what the field is used for and what information can be added to it. E.g numerics, String and mutli-select dropdowns.
- Value 

---- Value is the input field default value which can be used to store primary data like, Id and user data.
- Type [File, text, number, checkbox, textarea,hidden,dropzone,] and more

---- The form field type has multiple types, We will dive into each type and what is required for each type in the Field type section below. 
- rows [usual for text areas to define the height]

---- A row is used on an input with field type as textarea, to specify how many rows needs to be added for the textarea to help users write long paragraphs easily. 
- required [true or false]

---- This parameter is for stating if the input field is a required section or not. Its values are always boolean [True or false]
- id 

---- The input ID parameyer, is an id you wish to give to the input field in order to affect it using JS or Jquery or any custom CSS.
- min and max 

---- This parameter is for defining the size of input within a field e.g how numbers behave on an input type of number e.g the minimum value a user can add is ["min" => "2"] and ["max"=>"10"] this ensures the correct configuration of the input field. 
- Steps

---- Steps are part of numbers to state how many increments should the number field use. end step = 2
- multiple [true]

---- Multiple is used for dropdowns or select to ensure that the input field allows multiple values selection, It takes boolean, true or false

- options [for select type, and add values also]

---- Options is a list of values into an array specifying the values of each select on a drop-down selection. 

## Field types
#### text
Here is a sample of the text field
```
public function userNames()
    {
        $fields[] = [[
            "name"=>"Name",
            "type"=>"text",
            "placeholder"=>"Enter first name",
            "required"=>true,
            "label"=>"firstname",
            "id"=>"firstname",
        ],[
            "name"=>"Surname",
            "type"=>"text",
            "placeholder"=>"Enter lastname",
            "required"=>true,
            "label"=>"lastname",
            "id"=>"firstname",
        ],
        ];

        return $fields;
    }
```
#### number
Here is an example of a numeric input
```
$left_fields[] = [
			"icon" => "stopwatch",
			"type" => "number",
			"step" => "0.1",
			"name" => "time",
			"value" => $values['time'],
			"label" => [
				"title" => "Hours",
				"style" => "font-weight:bold;"
			],
			"validation" => [
				"min" => [
					"rule" => 0.1,
					"msg" => "A minimum time of 0.1 hours is required."
				],
				"required" => [
					"rule" => true,
					"msg" => "Please enter a length of time, in hours."
				]
			],
		];
```
#### checkbox
```
[
			"id" => $checkbox_id,
			"type" => "checkbox",
			"name" => "seats[{$id}][timecheats]",
			"class" => "timecheats",
			"label" => "TimeCheats",
			"desc" => [
				"html" => "Enable for this seat",
				"style" => "margin-top:-.4rem;",
			],
			"value" => 1,
			"checked" => $timecheats,
			"script" => "$('#{$checkbox_id}').change(function() {calculateAmt();});"
		]
```
#### textarea
```
[
			"type" => "textarea",
			"name" => "desc",
			"placeholder" => "Describe the intended use of this template.",
			"value" => $desc,
			"label" => false,
			"desc" => "This will not be shared with the email recipient.",
			"col" => $col,
		]
```
#### hidden
```
[
			"id" => $checkbox_id,
			"type" => "checkbox",
			"name" => "seats[{$id}][timecheats]",
			"class" => "timecheats",
			"label" => "TimeCheats",
			"desc" => [
				"html" => "Enable for this seat",
				"style" => "margin-top:-.4rem;",
			],
			"value" => 1,
			"checked" => $timecheats,
			"script" => "$('#{$checkbox_id}').change(function() {calculateAmt();});"
		]
```
#### dropzone

#### select
Select values and options have to be passed as an Array same thing with the values.  
```
$field[] = [
			"type" => "select",
			"options" => $staff_options,
			"name" => "JobManagerID",
			"value" => $JobManagerID,
			"title" => "Manager",
			"required" => true,
		];
```

#### Radio
```
$right = [[
			"type" => "radio",
			"options" => $options,
			"name" => "access",
			"value" => $access ?: "admin",
			"label" => "What level of access should this seat have?",
			"required" => true,
		]];
```
#### Attachment
```
$fields[] = [
			"class" => "doc_type",
			"id" => "doc_fill_id",
			"type" => "select",
			"name" => "doc_fill_id",
			"value" => $doc_fill_id,
			"validation" => [
				"or" => "doc_type"
			],
			"options" => RelationAttachment::getWorkflowDocFillOptions($relation_workflow_id),
			"label" => [
				"title" => "Documents generated",
				"desc" => "Any Word or PDF documents generated in the workflow.",
			],
			"dependency" => [
				"relation_workflow_id" => [
					"value" => true
				]
			]
		];
```
#### URL
```
return [
			"name" => "url",
			"placeholder" => "https://www.example.com",
			"title" => "Enter the client website address",
			"type" => "url",
			"icon" => Icon::get("ai"),
			"desc" => "Will automate the ownership and whitelabelling.",
		];
```
#### email

```
$fields[] = [
			"type" => "email",
			"name" => "handover_email",
			"label" => "Email address of the new host",
			"placeholder" => "Email address",
			"value" => $handover_email,
			"desc" => "The new host doesn't have to be a current {$_ENV['title']} user."
		];

```
#### password
```
$fields[] = [
			"type" => "password",
			"name" => "password",
			"label" => [
				"title" => "Account password",
				"desc" => "Enter the password for the <b>{$third_party_account['username']}</b> account to start the sync.",
			],
			"desc" => "The password is not stored and will be required for each sync."
		];
```
#### HTML
```
$fields[] = [
			"type" => "html",
			"tag" => "p",
			"html" => "Once the handover is complete, it cannot be undone."
		];

$fields[] = [
				"type" => "html",
				"row_style" => $row_style,
				"class" => "float-right",
				"html" => button::generate([
					"rel_table" => "guest",
					"rel_id" => $guest_id,
					"icon" => "trash",
					"colour" => "grey",
					"basic" => true,
					"size" => "small",
					"onClick" => $script,
					"hash" => $hash,
					"approve" => $approve
				]),
				"col_style" => "max-width: 4.5rem;padding-bottom:1rem;",
			];
```
#### Date
```
$left_fields[] = [
			"type" => "date",
			"name" => "sent_dt",
			"label" => [
				"title" => "Date",
				"style" => "font-weight:bold;"
			],
			"value" => $values['bulk_timesheet_id'] ? $values['sent_dt'] : date("Y-m-d")
		];
```
#### Time
```
$time_field = [
			"type" => "time",
			"name" => "sent_dt_time",
			"value" => $timesheet['sent_dt'] ? date_create($timesheet['sent_dt'])->format("H:i:s") : date("H:i:s")
		];
```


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
