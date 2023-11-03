# Navigations
The system has 2 levels of Navigation Levels 1 and 2, All navigation stages are created for multiple user levels, e.g Users, Salesman and Admin. User roles can be added or updated

- Level 1 is the top navigation, usually containing the Logo and a primary colour background like black.
- Level 2 is the navigation section below level 1 and usually has a white background colour

## Level 1 - Navigation 
A base level one for users will look something like this:
```
private function user() : void
{
        $children[] = [
            "icon" => [
                "name" => Icon::get("user"),
            ],
            "title" => "Profile",
            "alt" => "Manage your profile",
            "hash" => [
                "rel_table" => "user",
                "action" => "user",
            ],
        ];
        $children[] = [
            "icon" => [
                "name" => Icon::get("list"),
            ],
            "title" => "Logout",
            "alt" => "Logout",
            "hash" => [
//                "rel_table" => "client",
                "action" => "logout",
            ],
        ];
        $this->levels[]['items'][] = [
            "icon" => Icon::get("building"),
            "title"=> "User",
            "alt"=>"Manage your profile",
//            "hash"=>[
//                "rel_table"=>"user",
//                "action"=>"new"
//            ],
            "children"=>$children,
        ];
    }
```
BREAKDOWN:
- We create a function defining the link, Inside the function we parse in the navigation parent link and any children which form part of this link. 
e.g Parent: Companies
* Children are: "Add new" and "All companies"
- A link consists of several sections
```
// 1. The icon of the link is the name of the icon from the font-awesome library

"icon" => [
       "name" => Icon::get("plus"),
 ],

// 2. Title of the page

 "title" => "Add new",

//3. Alt tag to help with SEO and user-friendliness

"alt" => "Add new Company",

//4. Hash contains the endpoint for the link as "action" and the rel_table, some buttons like to the parent might not need the hash section but in case they don't have children they require the action

"hash" => [
                "rel_table" => "client",
                "action" => "new",
            ]
```
Then we have to refer to this link function "$this->user()" on the update function.

## Level 2 - Navigation
Level 2 navigations focus on the same setup as level 1 but we have to define the level like-so.
```
$this->levels[2]['items'][] = [
            "icon" => Icon::get("building"),
            "title"=> "Companies",
            "alt"=>"Manage Companies",
            "children"=>$children,
        ];
```
Within the navigation we then only need to refer to the footer being used:
```
public function footer() : array
{
		return $this->footers;
}
```

### Code Sample
Once done your code base should look something like so: 
```
namespace App\Common\Navigation;

use App\UI\Icon;

/**
 * Class User
 * @package App\Common\Navigation
 */
class User extends Prototype implements NavigationInterface {
	public function update() : array
	{
//		$this->levels[2]['title'] = "Optional title";
        $this->companies();
		return $this->levels;
	}

    private function companies() : void
    {
        $children[] = [
            "icon" => [
                "name" => Icon::get("plus"),
            ],
            "title" => "Add new",
            "alt" => "Add new Company",
            "hash" => [
                "rel_table" => "client",
                "action" => "new",
            ],
        ];
        $children[] = [
            "icon" => [
                "name" => Icon::get("list"),
            ],
            "title" => "All companies",
            "alt" => "Manage companies",
            "hash" => [
                "rel_table" => "client",
                "action" => "list",
            ],
        ];
        $this->levels[2]['items'][] = [
            "icon" => Icon::get("building"),
            "title"=> "Companies",
            "alt"=>"Manage Companies",
//            "hash"=>[
//                "rel_table"=>"client",
//                "action"=>"new"
//            ],
            "children"=>$children,
        ];
    }

	public function footer() : array
	{
		return $this->footers;
	}
}
```