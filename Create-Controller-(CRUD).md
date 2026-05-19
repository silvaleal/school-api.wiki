# Criar Controller CRUD

```php
# app/Controllers/YourController.php
<?php

namespace App\Controllers;

use App\Services\CRUDService;

class YourController extends CRUDController
{
    public function __construct(
        protected CRUDService $service
    ) {}
}
```

## Nota
Herdamos os métodos do `CRUDController` para não precisar recriar tudo do zero.