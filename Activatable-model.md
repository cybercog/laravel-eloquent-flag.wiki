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

#### Get only active models

```php
Post::all();
Post::withoutDeactivated();
```

#### Get only deactivated models

```php
Post::onlyDeactivated();
```

#### Get active + deactivated models

```php
Post::withDeactivated();
```

#### Activate model

```php
Post::where('id', 4)->activate();
```

#### Deactivate model

```php
Post::where('id', 4)->deactivate();
```