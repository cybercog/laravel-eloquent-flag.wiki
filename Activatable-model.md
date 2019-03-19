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
Post::withNotActivated();
```

#### Get only active models

```php
Post::withoutNotActivated();
```

#### Get only deactivated models

```php
Post::onlyNotActivated();
```

#### Activate model

```php
Post::where('id', 4)->activate();
```

#### Deactivate model

```php
Post::where('id', 4)->undoActivate();
```