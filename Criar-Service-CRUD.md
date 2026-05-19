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

### Por que estender `CRUDService`

Ao estender `CRUDService`, sua entidade herda todas as operações básicas de banco de dados:
- criação
- leitura
- atualização
- exclusão

### Como usar
`(new YourService())->select()->first()`

Veja mais no RotyPHP.
