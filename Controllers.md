## Creating a new Controller

This is the main structure of a controller. Must extend the base Controller from App\Core\Controller and call the construct of the super class.

Within the constructor of the super class, you can inform the role required for access this controller (optional, if not informed its gona be a public one).

```php
<?php
namespace App\Controllers;
use App\Core\Controller;

class ExampleController extends Controller {

    public function __construct() {
        parent::__construct();
    }

    public function index() {
    	// do something
    }
}
```


## Helper Methods on extended from Controller classes

### redirect(URL, FLASH_MESSAGES);

* URL (Required)[String] - The destination path
* FLASH_MESSAGES (Optional)[Array] - Array of messages

**Avaiable type of messages:** error, success, info

Example:

```php
$this->redirect('login', ['error' => 'This area is restricted to authenticated users. Please, login!']);
```


### view(VIEW_NAME, DATA);

* VIEW_NAME (Required)[String] - The name of the file inside Views folder
* DATA (Optional)[Array] - Data to be used for the view

Example:

```php
$this->view('Users/users_list', ['users' => User::all()]);
```


### template(VIEW_NAME, VIEW_DATA, TEMPLATE_DATA, TEMPLATE);

* VIEW_NAME (Required)[String] - The name of the file inside Views folder
* VIEW_DATA(Optional)[Array] - Data to be used for the view
* TEMPLATE_DATA (Optional)[Array] - Data to be used for the template file
* TEMPLATE (Optional) [String] - Name of template inside Templates folder (when not informed, use the default_template defined on config.php file)

Example:

```php
$this->template('Users/users_list', ['users' => User::all()], ['title' => 'List of users']);
```

### base(PATH, RETURN);

* PATH(Required)[String] - The path to be concatenated with the BASE_URL constant (defined on config.php file)
* RETURN(Optional)[Boolean] - If informed true, will return the value, other wise will 'echo' the value

Example:

```php
// path to bootstrap.css file
$this->base('assets/css/bootstrap.css');
```
