## Create a Card
A card is a sample of code which lives within a page, cards classes need to extends the Common Prototype. below is a snippet of how a card is called and created. 
```
$card = new \App\UI\Card\Card([
  "header"=>"",
  "body"=>"",
  "footer"=>"",
]);
return $card->getHTML();
```
### BREAKDOWN
A card consist of the following sections with header and body being required and footer can be omitted, if not needed.
- header = A title section of the card.
- body = A body of the card, this can be simple text string or an HTML context.  
- footer = A section of card which is located at the bottom.

Cards are usually created on a separate file to allow management should the codebase get long or should we need to manage them individually 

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
On the code base above, We have created a form instance named form which is the code to create a form. refer to creating a form page for more context. The form will be rendered as an HTML context to the card body and rendered to the view. 
 