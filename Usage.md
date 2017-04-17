### Prepare database

#### Boolean flag

```php
public function up()
{
    Schema::create('post', function (Blueprint $table) {
        $table->increments('id');
        $table->string('title');
        $table->boolean('is_published');
        $table->timestamps();
    });
}
```

*Change `is_published` on any other `Boolean` flag database column name.*

#### Timestamp flag

```php
public function up()
{
    Schema::create('post', function (Blueprint $table) {
        $table->increments('id');
        $table->string('title');
        $table->timestamp('published_at')->nullable();
        $table->timestamps();
    });
}
```

*Change `published_at` on any other `Timestamp` flag database column name.*

### [[Activatable model|activatable-model]]

### [[Acceptable model|acceptable-model]]

### [[Approvable model|approvable-model]]

### [[Publishable model|publishable-model]]

### [[Verifiable model|verifiable-model]]

### [[Keepable model|keepable-model]]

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

### Setup a closable model

#### With boolean flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Inverse\HasClosedFlag;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasClosedFlag;
}
```

*Model must have boolean `is_closed` column in database table.*

#### With timestamp flag

```php
<?php

namespace App\Models;

use Cog\Flag\Traits\Classic\HasClosedAt;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasClosedAt;
}
```

*Model must have nullable timestamp `closed_at` column in database table.*

### Available functions

#### Get only not closed models

```php
Post::all();
Post::withoutClosed();
```

#### Get only closed models

```php
Post::onlyClosed();
```

#### Get closed + not closed models

```php
Post::withClosed();
```

#### Set close flag to model

```php
Post::where('id', 4)->close();
```

#### Remove close flag from model

```php
Post::where('id', 4)->open();
```