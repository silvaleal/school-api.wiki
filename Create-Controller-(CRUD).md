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

## Herança `CRUDController`
O `CRUDController` fornece métodos compartilhados para respostas HTTP:

- `list()` — retorna todos os registros
- `index($uniqueId)` — retorna um registro por `uniqueid`
- `unique()` — retorna o primeiro registro da tabela
- `store()` — cria um registro a partir do JSON recebido
- `update($uniqueId)` — atualiza um registro existente
- `delete($uniqueId)` — remove um registro

O controller captura exceções e responde sempre em JSON via `Flight::json()`.
## Nota
Herdamos os métodos do `CRUDController` para não precisar recriar tudo do zero.