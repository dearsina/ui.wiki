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
Cards are usually created on a separate file to allow management should the codebase get long or should we need to manage them individually 

## Structure 
```
$card = new card([
	 *    "accent" => "blue",
	 *    "header" => [
	 *        "title" => "Sign in to your account.",
	 *        "buttons" => [[
	 *            "title" => "Fancy header",
	 *            "strong" => true,
	 *            "colour" => "blue"
	 *        ],[
	 *            "hash" => "#go/somewhere",
	 *            "title" => "Go somewhere",
	 *            "icon" => "fire",
	 *            "colour" => "red"
	 *        ]]
	 *    ],
	 *    "body" => $form->getHTML(),
	 *    "footer" => "Don't have an account yet?",
	 *
	 *    "id" => "",    //The unique ID of this card div
	 *    "class" => [],    //Array or string of classes to add to this card div
	 *    "style" => [],    //Array of overriding styles for the card div
	 *    "draggable" => bool|[], //Make the card draggable. Can also be an array with custom settings
	 *    "resizable" => bool|[], //Make the card draggable. Can also be an array with custom settings
	 *    "script" => "", //Javascript, without the script tag.
	 *    "header" => [
	 *        "title" => "",    //If the header is just a string, it's assumed to be this key value
	 *        "html" => "",
	 *        "buttons" => [],
	 *        "button" => []
	 *    ],
	 *    "body" => [
	 *        "html" => "", //If the body is just a string, it's assumed to be this key value
	 *        "class" => [],
	 *        "style" => [],
	 *    ],
	 *    "footer" => [
	 *        "html" => "", //If the footer is just a string, it's assumed to be this key value
	 *        "class" => [],
	 *        "style" => [],
	 *    ]
	 * ]);
```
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
 