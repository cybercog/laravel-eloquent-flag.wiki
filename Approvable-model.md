### Setup an approvable model

#### With boolean flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasApprovedFlag;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasApprovedFlag;
}
```

*Model must have boolean `is_approved` column in database table.*

#### With timestamp flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasApprovedAt;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasApprovedAt;
}
```

*Model must have nullable timestamp `approved_at` column in database table.*

### Available functions

#### Get only approved models

```php
Post::all();
Post::withoutDisapproved();
```

#### Get only disapproved models

```php
Post::onlyDisapproved();
```

#### Get approved + disapproved models

```php
Post::withDisapproved();
```

#### Approve model

```php
Post::where('id', 4)->approve();
```

#### Disapprove model

```php
Post::where('id', 4)->disapprove();
```