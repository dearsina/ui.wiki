## Forms 
They follow the same procedure, they need to be built within Cards and have access to Prototype
```
$form = new Form([
            "action"=>"search",
            "rel_table"=>"client",
            "fields"=> (new Field())->companyNo(),
            "buttons"=>[[
                "type"=>"submit",
                "title"=>"Search",
                "colour"=>"primary",
            ]]
        ]);
```
### Example
```
public function searchCompany() : string
    {

        $form = new Form([
            "action"=>"search",
            "rel_table"=>"client",
            "fields"=> (new Field())->companyNo(),
            "buttons"=>[[
                "type"=>"submit",
                "title"=>"Search",
                "colour"=>"primary",
            ]]
        ]);

        $card = new \App\UI\Card\Card([
            "header"=>"Search company",
            "body"=>$form->getHTML(),
            "footer"=>"Company field is required for the search",
        ]);

        return $card->getHTML();
    }

}
```