
### Setup a publishable model

#### With boolean flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasPublishedFlag;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasPublishedFlag;
}
```

*Model must have boolean `is_published` column in database table.*

#### With timestamp flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasPublishedAt;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasPublishedAt;
}
```

*Model must have nullable timestamp `published_at` column in database table.*

### Available functions

#### Get only published models

```php
Post::all();
Post::withoutUnpublished();
```

#### Get only unpublished models

```php
Post::onlyUnpublished();
```

#### Get published + unpublished models

```php
Post::withUnpublished();
```

#### Publish model

```php
Post::where('id', 4)->publish();
```

#### Unpublish model

```php
Post::where('id', 4)->unpublish();
```