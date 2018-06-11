To deal with database, we implement Eloquent, same as Laravel. So all documentation you will probably need can be found here [Eloquent Documentation](https://laravel.com/docs/5.6/eloquent).

To create a model you will just have to extend Model from Eloquent and put your model on namespace **App\Models**.

Here is the code for a User model:

```php
<?php

namespace App\Models;

use \Illuminate\Database\Eloquent\Model;
use App\Models\Group;

class User extends Model {

    protected $table = 'users';
    protected $fillable = ['name', 'lastname', 'username', 'email', 'group_id', 'registration_date', 'status', 'picture'];

    public function group() {
        return $this->belongsTo(Group::class);
    }

}
```