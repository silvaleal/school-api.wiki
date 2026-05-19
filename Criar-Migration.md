# Criar uma Migration

O projeto usa migrations em `app/Migrations/` para definir as tabelas do SQLite.

```php
# Exemplo: `app/Migrations/YourMigration.php`
<?php

namespace App\Migrations;

use RotyPHP\SQLite3\SQLiteMigration;

class YourMigrationextends SQLiteMigration {
    public string $table = "table_name";

    public function columns() {
        $this->int('id')->primKey()->autoinc();
        $this->bigint('uniqueid');
        $this->text('name');
        // outros campos aqui
    }
}
```

# Nota 
Para criar o seu `database.db`, use `php migrations` no seu terminal.
