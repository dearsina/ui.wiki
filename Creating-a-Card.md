## Create a Card
A card is a sample of code which lives within a page, cards classes need to extends the Common Prototype, this is how to call cards.
```
$card = new \App\UI\Card\Card([
            "header"=>"",
            "body"=>"",
            "footer"=>"",
        ]);

        return $card->getHTML();
```
Cards are usually created on a separate file to allow management should the codebase gets long or should we need to manage them individually 

## Code Example:
```
namespace App\Client;


use App\UI\Card\Prototype;
use App\UI\Form\Form;

class Card extends Prototype
{

    /**
     * Card to display Company search form
     * @return string
     */
    public function searchCompany() : string
    {

        $form = new Form([
            "action"=>"search",
            "rel_table"=>"client",
            "fields"=> Field::companyNo(),
        ]);

        $card = new \App\UI\Card\Card([
            "header"=>"Search",
            "body"=>$form->getHTML(),
            "footer"=>"",
        ]);

        return $card->getHTML();
    }

}
```