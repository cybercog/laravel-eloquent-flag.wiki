### Prepare database

#### Boolean flag

```php
public function up()
{
    Schema::create('posts', function (Blueprint $table) {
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
    Schema::create('posts', function (Blueprint $table) {
        $table->increments('id');
        $table->string('title');
        $table->timestamp('published_at')->nullable();
        $table->timestamps();
    });
}
```

*Change `published_at` on any other `Timestamp` flag database column name.*

## Flags usage examples

### [[Activatable model|activatable-model]]

### [[Acceptable model|acceptable-model]]

### [[Approvable model|approvable-model]]

### [[Publishable model|publishable-model]]

### [[Verifiable model|verifiable-model]]

### [[Keepable model|keepable-model]]

### [[Expirable model|expirable-model]]

### [[Closable model|closable-model]]