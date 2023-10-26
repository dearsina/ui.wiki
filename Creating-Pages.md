## How to Setup pages
Creating a page always extend the Common Prototype and initiate the page with couple of required fields 
Initiate the page

```
$page = new Page([
   "title"=>"",
   "icon"=>"",
]);
```
```
### Set Grids or HTML Building blocks.
Look into the Grids page to see how Grids are created/defined.
```
```
$page->setGrid([
    "html"=>$this->card()->getHtml(),
  ]);
```
```
### Output the page 
```
$this->output->html($page->getHTML());
```