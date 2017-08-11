How to add or remove language list in cicool

## ## ## ## ## ## ## To add a language you can manually translate for a new language

Like the example i want to add african language so all you have to do is


1. copy all application/language/indonesian/* files into application/language/african folder
2. then you translate one by one file into the desired language
3. then edit the application/helpers/app_helper.php file
Search get_langs function

`````````
if (!function_exists('get_langs'))
{
    function get_langs()
    {
    	return [
    		[
    			'folder_name' => 'english',
    			'name' => 'English',
    			'initial_name' => 'gb',
    			'icon_name' => 'flag-icon-gb',
    		],
    		[
    			'folder_name' => 'indonesian',
    			'name' => 'Indonesian',
    			'initial_name' => 'id',
    			'icon_name' => 'flag-icon-id',
    		],
...
`````````

And you add new language to africa be

`````````
if (!function_exists('get_langs'))
{
    function get_langs()
    {
    	return [
    		[
    			'folder_name' => 'english',
    			'name' => 'English',
    			'initial_name' => 'gb',
    			'icon_name' => 'flag-icon-gb',
    		],
    		[
    			'folder_name' => 'african',
    			'name' => 'african',
    			'initial_name' => 'za',
    			'icon_name' => 'flag-icon-za',
    		],
    		[
    			'folder_name' => 'indonesian',
    			'name' => 'Indonesian',
    			'initial_name' => 'id',
    			'icon_name' => 'flag-icon-id',
    		],

`````````


For icon name you can search on the following site list
[http://flag-icon-css.lip.is/](http://flag-icon-css.lip.is/)

And now you have successfully added a new language


### ### ### ### ### ### ### how to remove lang from list 

for remove langguage from list you just remove array data lang on function get_langs on application/helpers/app_helper.php