## Creating Tables and rows 
Tables are created using a generate method, See table generating section
- Rows can be used in two scenarios. 
1. For looop data: When you have an array of multiple data and you want to show all records at once. 
2. Static Data: When you want to display certain data in a table-like or row-like section 
e.g 
Product Name | Name,
Description | Description context
Price    | ZAR 2--

See examples on both scenations
``

## Rows [For loop data]
When you have a data result for example to list all users on the system, you will create a row handler like this:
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
The data will be looped and this is how you parse the data into a card body:
```
public function searchCompanies(array $a): bool
    {
        extract($a);

        $searchCompany = new CompaniesHouse();

        $companies = $searchCompany->searchCompany($vars['q'], 10, 0);

        foreach ($companies['items'] as $company) {

            $rows[] = $this->searchResultsTable($company, $a);

        }

        $this->output->update("#search-results", Table::generate($rows, [
            "style" => [
                "margin-top" => "1rem",
                "margin-left" => "0",
            ],
        ]));

        return true;

    }
```


