## Creating Tables and rows 


## Rows
Rows are created using a rowHandler method which can be created like so:
```
 public function rowHandler(array $cols, ?array $a = []): array
    {
        extract($a);
        $row['Company No'] = [
                "sm"=>2,
                "title"=>$cols['company_number'],
            ];

        $row['Company'] = [
            "value" => $cols['title'],
            "title" => [
                "html" => $cols['title'],
                "hash" => [
                    "rel_table" => "client",
                    "rel_id" => $cols['client_id'],
                ],
            ],
            "body" => $cols['address_snippet'],
            "button"=>[
                "icon"=>"add",
                "title"=>"Add Company",
                "hash"=>[
                    "rel_table"=>"client",
                    "action"=>"insert",
                    "vars"=>[
                        "company"=>$cols['company_number'],
                    ],
                ],
            ],
        ];
```


