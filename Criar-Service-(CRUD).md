# Criar um Service CRUD

O service é a camada que conecta o controller ao modelo.

```php
# app/Services/YourService.php
<?php

namespace App\Services;

use RotyPHP\Model;

class YourService extends CRUDService
{
    public function __construct(
        protected Model $model
    ) {}
}
```

### Herança `CRUDService`
O `CRUDService` encapsula todas as operações com o modelo RotyPHP:

- `getAll()` — consulta todos os registros
- `getData($uniqueId)` — consulta por `uniqueid`
- `getUniqueData()` — consulta o primeiro registro
- `create($data)` — cria novo registro
- `update($data, $uniqueId)` — atualiza registro existente
- `delete($uniqueId)` — deleta registro

### Como usar
`(new YourService())->select()->first()`

Veja mais no RotyPHP.
