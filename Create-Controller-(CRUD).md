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

### O que isso faz

- Recebe a dependência `CRUDService`
- Herdar todos os métodos CRUD de `CRUDController`
- Permite adicionar lógica específica somente se necessário