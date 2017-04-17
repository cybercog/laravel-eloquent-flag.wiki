### Setup a verifiable model

#### With boolean flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasVerifiedFlag;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasVerifiedFlag;
}
```

*Model must have boolean `is_verified` column in database table.*

#### With timestamp flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasVerifiedAt;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasVerifiedAt;
}
```

*Model must have nullable timestamp `verified_at` column in database table.*

### Available functions

#### Get only verified models

```php
Post::all();
Post::withoutUnverified();
```

#### Get only unverified models

```php
Post::onlyUnverified();
```

#### Get verified + unverified models

```php
Post::withUnverified();
```

#### Verify model

```php
Post::where('id', 4)->verify();
```

#### Unverify model

```php
Post::where('id', 4)->unverify();
```