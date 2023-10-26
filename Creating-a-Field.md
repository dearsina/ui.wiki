## Creating a field. 
Fields also extends the Common prototype, and has some basic requirements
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

Once the field are created they can be used on the forms. See forms page to understand how to create forms