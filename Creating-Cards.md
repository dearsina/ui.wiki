## Create a Card
Cards also extends the Common Prototype and can be created like so:
```
$card = new \App\UI\Card\Card([
            "header"=>"",
            "body"=>"",
            "footer"=>"",
        ]);

        return $card->getHTML();
```
Sample Example:
```
public function searchCompany() : string
    {
        $card = new \App\UI\Card\Card([
            "header"=>"Search company",
            "body"=>$form->getHTML(),
            "footer"=>"Company field is required for the search",
        ]);

        return $card->getHTML();
    }