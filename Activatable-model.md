### Setup an activatable model

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasActiveFlag;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasActiveFlag;
}
```

*Model must have boolean `is_active` column in database table.*

### Available functions

#### Get activated + not activated models

```php
Post::all();
Post::withNotActivated()->get();
```

#### Get only active models

```php
Post::withoutNotActivated()->get();
```

#### Get only not activated models

```php
Post::onlyNotActivated()->get();
```

#### Activate model

```php
Post::whereKey(4)->activate();
```

#### Undo model activation

```php
Post::whereKey(4)->undoActivate();
```