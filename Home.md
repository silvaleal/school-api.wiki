# Documentação do School API

## Visão Geral do Projeto

O `school-api` é uma REST API em PHP com arquitetura MVC, separação de camadas e uso de injeção de dependência.

Principais componentes:
- `app/Controllers/` — controla a resposta HTTP e converte para JSON
- `app/Services/` — lógica de negócios e acesso ao modelo
- `app/Models/` — modelos RotyPHP que representam tabelas SQLite
- `app/Routes/main.php` — registro das rotas da API
- `app/Migrations/` — definição das tabelas do banco
- `bootstrap.php` — inicialização do ambiente e carregamento de rotas

## Como o CRUD funciona

O projeto usa classes base genéricas para CRUD:

- `app/Controllers/CRUDController.php`
- `app/Services/CRUDService.php`

Essas classes abstraem a lógica comum de listar, criar, ler, atualizar e deletar.

### `CRUDController`

O controlador genérico usa `Flight::json()` para retornar JSON e capturar exceções.

Ações implementadas:
- `list()` — lista todos os registros
- `index($uniqueId)` — busca um registro por `uniqueid`
- `unique()` — busca o primeiro registro da tabela
- `store()` — cria um registro via JSON no corpo da requisição
- `update($uniqueId)` — atualiza um registro por `uniqueid`
- `delete($uniqueId)` — remove um registro por `uniqueid`

### `CRUDService`

O serviço genérico usa `RotyPHP\Model` para operar no banco SQLite.

Principais métodos:
- `getAll()`
- `getData($uniqueId)`
- `getUniqueData()`
- `create($data)`
- `update($data, $uniqueId)`
- `delete($uniqueId)`

### Rotas de exemplo

A configuração de rotas em `app/Routes/main.php` usa `Flight::route()` e middleware `AuthorizationKey`.

Exemplo de CRUD para `students`:

```php
Flight::route('GET /v1/students', [$studentsController, 'list'])->addMiddleware(AuthorizationKey::class);
Flight::route('POST /v1/student/create', [$studentsController, 'store'])->addMiddleware(AuthorizationKey::class);
Flight::route('GET /v1/student/@uniqueId', [$studentsController, 'index'])->addMiddleware(AuthorizationKey::class);
Flight::route('PATCH /v1/student/@uniqueId', [$studentsController, 'update'])->addMiddleware(AuthorizationKey::class);
Flight::route('DELETE /v1/student/@uniqueId', [$studentsController, 'delete'])->addMiddleware(AuthorizationKey::class);
```

## Passo a passo: criar um novo CRUD

A seguir está o fluxo completo para criar uma nova entidade CRUD.

### 1. Criar o modelo

Crie `app/Models/YourEntity.php`:

```php
<?php

namespace App\Models;

use RotyPHP\SQLite3\SQLiteModel;

class YourEntity extends SQLiteModel {
    public ?string $table = "your_entities";
}
```

Esse modelo define a tabela usada pelo RotyPHP.

### 2. Criar o serviço

Crie `app/Services/YourEntityService.php`:

```php
<?php

namespace App\Services;

use RotyPHP\Model;

class YourEntityService extends CRUDService
{
    public function __construct(
        protected Model $model
    ) {}
}
```

O serviço estende `CRUDService`, reaproveitando todo o comportamento CRUD.

### 3. Criar o controller

Crie `app/Controllers/YourEntityController.php`:

```php
<?php

namespace App\Controllers;

use App\Services\CRUDService;

class YourEntityController extends CRUDController
{
    public function __construct(
        protected CRUDService $service
    ) {}
}
```

O controller herda a implementação padrão e fica responsável apenas pela dependência.

### 4. Criar a migration

Crie `app/Migrations/YourEntity.php` com o nome da tabela e colunas:

```php
<?php

namespace App\Migrations;

use RotyPHP\SQLite3\SQLiteMigration;

class YourEntity extends SQLiteMigration {
    public string $table = "your_entities";

    public function columns() {
        $this->int('id')->primKey()->autoinc();
        $this->bigint('uniqueid');
        $this->text('name');
        // adicione outros campos aqui
    }
}
```

A coluna `uniqueid` é usada pelo serviço para buscar e atualizar registros unicamente.

### 5. Registrar o serviço e o controller nas rotas

Abra `app/Routes/main.php` e adicione:

```php
use App\Controllers\YourEntityController;
use App\Models\YourEntity;
use App\Services\YourEntityService;
```

Instancie o serviço e o controller:

```php
$yourEntityService = new YourEntityService(new YourEntity());
$yourEntityController = new YourEntityController($yourEntityService);
```

Adicione as rotas CRUD:

```php
Flight::route('GET /v1/your-entities', [$yourEntityController, 'list'])->addMiddleware(AuthorizationKey::class);
Flight::route('POST /v1/your-entity/create', [$yourEntityController, 'store'])->addMiddleware(AuthorizationKey::class);
Flight::route('GET /v1/your-entity/@uniqueId', [$yourEntityController, 'index'])->addMiddleware(AuthorizationKey::class);
Flight::route('PATCH /v1/your-entity/@uniqueId', [$yourEntityController, 'update'])->addMiddleware(AuthorizationKey::class);
Flight::route('DELETE /v1/your-entity/@uniqueId', [$yourEntityController, 'delete'])->addMiddleware(AuthorizationKey::class);
```

### 6. Atualizar o banco de dados

Execute o sistema de migrations do projeto ou crie a tabela diretamente no SQLite.

No modelo atual, `migrations.php` é responsável por aplicar as migrations definidas em `app/Migrations/`.

## Componentes importantes do projeto

### `bootstrap.php`

Carrega o autoload do Composer, lê o `.env`, configura o SQLite e importa as rotas.

### `app/Routes/main.php`

Responsável por instanciar services, controllers e registrar rotas.

### `app/Middlewares/AuthorizationKey.php`

Protege as rotas com middleware de autorização. Todas as rotas principais usam `AuthorizationKey::class`.

### `app/Controllers/DocController.php`

Renderiza a documentação automática em `/doc` a partir das rotas registradas.

### `config/routes.php` e `app/Views/doc.php`

Usados pela página de documentação para exibir instruções, cores e exemplos.

## Como testar os endpoints

Use um cliente HTTP como `curl` ou Postman.

Exemplo:

```bash
curl -X POST 'http://localhost:8000/v1/student/create' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer mykey' \
  -d '{"uniqueid":123,"name":"Maria"}'
```

Para listar:

```bash
curl -X GET 'http://localhost:8000/v1/students' -H 'Authorization: Bearer mykey'
```

## Dicas finais

- Use `uniqueid` como identificador público nas rotas.
- Separe validações em outro service ou middleware se desejar.
- Aproveite `CRUDController` e `CRUDService` para manter consistência entre entidades.
- Se precisar de regras específicas, estenda `CRUDService` ou adicione métodos ao controller.

---

Pronto! Esta documentação explica como criar um controller CRUD e todos os passos necessários para integrar uma nova entidade no projeto.