
### Setup an expirable model

#### With boolean flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Inverse\HasExpiredFlag;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasExpiredFlag;
}
```

*Model must have boolean `is_expired` column in database table.*

#### With timestamp flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasExpiredAt;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasExpiredAt;
}
```

*Model must have nullable timestamp `expired_at` column in database table.*

### Available functions

#### Get only not expired models

```php
Post::all();
Post::withoutExpired();
```

#### Get only expired models

```php
Post::onlyExpired();
```

#### Get expired + not expired models

```php
Post::withExpired();
```

#### Set expire flag to model

```php
Post::where('id', 4)->expire();
```

#### Remove expire flag from model

```php
Post::where('id', 4)->unexpire();
```