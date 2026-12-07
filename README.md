# Laravel Architecture Guide

**Clean Architecture, DDD e hexagonal em Laravel — com exemplos práticos Ruim vs Bom**

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

> Escrito por **Daniel Andrade**, Engenheiro de Software Sênior com 10+ anos de PHP e Laravel. Senior Developer na **SyncPay** (mai/2025 – nov/2026), Tech Lead na **Dubpay** (mai/2024 – jun/2025); também Proesc, Trade Up, Opah IT, Magna Sistemas, Acordo Online e Liderança Cobranças.
>
> Stack: PHP, Laravel, Symfony, Yii, ReactJS, Next.js, Vue.js, APIs REST, microsserviços, webhooks, Redis, SQS, filas e processamento assíncrono, MySQL, PostgreSQL, SQL Server, AWS (EC2, S3, SQS), Docker, GitHub, CI/CD, Clean Architecture, Service/Repository, SOLID e testes automatizados.
>
> Este guia registra a forma como eu organizo aplicações Laravel em produção — principalmente APIs e sistemas financeiros, onde um erro de arquitetura vira prejuízo. Não é um framework novo nem uma receita única: é um conjunto de decisões com prós e contras, para você adaptar ao tamanho do seu projeto.

## Sumário

- [1. A arquitetura](#1-a-arquitetura)
- [2. As camadas](#2-as-camadas)
- [3. Regras que uso no dia a dia (Ruim vs Bom)](#3-regras-que-uso-no-dia-a-dia-ruim-vs-bom)
- [4. Repositórios e Ports](#4-repositórios-e-ports)
- [5. DTOs](#5-dtos)
- [6. Testes](#6-testes)
- [7. Estrutura de pastas](#7-estrutura-de-pastas)
- [8. Como reforçar a arquitetura](#8-como-reforçar-a-arquitetura)
- [9. Quando não usar tudo isso](#9-quando-não-usar-tudo-isso)

## 1. A arquitetura

```mermaid
flowchart LR
    HTTP[Cliente HTTP] --> Controller[Controller<br/>Recebe e responde]
    Controller --> Service[Application Service<br/>Orquestra o caso de uso]
    Service --> Domain[Domain<br/>Regras e invariantes]
    Domain --> Ports[Repository / Ports<br/>Contratos]
    Ports --> Infra[Infraestrutura<br/>Eloquent · MySQL · Redis · SQS · AWS]
    Service --> Queue[Fila SQS / Redis<br/>Trabalho assíncrono]
    Queue --> Worker[Worker<br/>Jobs e listeners]
    Worker --> Infra
    Service --> Events[Eventos de domínio<br/>ex.: ChargePaid]
    Events --> Listeners[Listeners<br/>Webhook · E-mail · Conciliação]
```

### A regra de dependência

As dependências apontam sempre para dentro: o Controller conhece o Service; o Service conhece o Domínio e os Ports; o Domínio não conhece ninguém. A Infraestrutura implementa os Ports. Trocar o MySQL por outro banco, ou o SQS pelo Redis, não muda uma linha do domínio.

Tudo o que pode demorar ou falhar — envio de webhook, conciliação, notificações — sai do caminho síncrono da requisição e vai para filas (SQS/Redis), processado por workers. A API responde rápido e o trabalho pesado acontece de forma assíncrona, com retry.

### Prós e contras

| Prós | Contras |
| --- | --- |
| A regra de negócio é testável sem HTTP e sem banco | Mais arquivos e mais camadas do que um CRUD simples precisa |
| Trocar a tecnologia de infraestrutura não toca o domínio | Curva de aprendizado para quem só conhece o MVC padrão do Laravel |
| Código previsível: cada decisão tem um lugar certo | Risco de overengineering num projeto pequeno demais (ver a seção 9) |
| Onboarding mais rápido: quem chega sabe onde procurar cada coisa | Exige disciplina — sem revisão, as camadas se misturam de novo em poucas semanas |

## 2. As camadas

### 2.1 Interface Adapters — a borda da aplicação

Controllers, Form Requests, API Resources e middlewares. É a camada que fala HTTP.

- **Controller**: recebe a requisição, valida a entrada via Form Request, chama o Service e devolve um Resource ou JSON. Não contém regra de negócio nem query.
- **Form Request**: regras de validação e autorização da entrada.
- **API Resource**: formato da resposta.

### 2.2 Application — os casos de uso

Services (um por caso de uso), DTOs de entrada e saída e eventos de aplicação.

- **Service**: orquestra o caso de uso — carrega o agregado pelo repositório, chama o domínio, persiste, despacha eventos e enfileira o que é assíncrono.
- Um service não sabe SQL, não sabe HTTP e não sabe qual fila está por trás do `dispatch`.

### 2.3 Domain — o coração

Entidades, agregados, value objects, eventos de domínio e invariantes. PHP puro, sem importar nada do framework.

- As regras vivem aqui. Exemplo: uma cobrança só pode ser cancelada se estiver pendente; ao ser confirmada, registra a data de pagamento e emite o evento `ChargePaid`.
- Se uma regra só existe num controller, ela não existe: ela vai ser duplicada no próximo endpoint que precisar dela.

### 2.4 Infrastructure — os detalhes

Repositórios Eloquent, implementações de Ports (gateway de pagamento, envio de e-mail), Jobs, workers, cache Redis, filas SQS e clientes HTTP.

- É a única camada que conhece MySQL, Redis, SQS e AWS — e é a única que pode ser trocada sem tocar no domínio.

### Quem pode depender de quem

| Camada | Pode depender de | Não pode depender de |
| --- | --- | --- |
| Controller | Application Service, Form Request, Resource | Eloquent, regra de negócio, SQL |
| Application Service | Domain, Ports (interfaces), DTOs | Eloquent, HTTP, detalhes de fila |
| Domain | Nada do framework | Framework, banco, serviços externos |
| Infrastructure | Tudo (implementa os Ports) | Decidir regra de negócio |

## 3. Regras que uso no dia a dia (Ruim vs Bom)

### 3.1 Controllers magros — uma responsabilidade por classe

❌ **Ruim:** o controller cria o cliente, salva o endereço e envia o e-mail de boas-vindas:

```php
class CustomerController extends Controller
{
    public function store(Request $request)
    {
        $customer = Customer::create($request->all());
        $customer->address()->create($request->input('address'));
        Mail::to($customer->email)->send(new WelcomeMail($customer));

        return response()->json($customer, 201);
    }
}
```

✅ **Bom:** o controller só recebe e responde; o caso de uso vive no service:

```php
class CustomerController extends Controller
{
    public function store(StoreCustomerRequest $request, CreateCustomerService $service)
    {
        return response()->json($service->execute($request->validated()), 201);
    }
}
```

### 3.2 Regra de negócio em Service e no Domínio, nunca no controller

❌ **Ruim:** o cancelamento de uma cobrança decidido no controller:

```php
public function cancel(Charge $charge)
{
    $charge->status = 'cancelled'; // qualquer status pode ser cancelado?
    $charge->save();

    return response()->json($charge);
}
```

✅ **Bom:** o service orquestra e o domínio guarda a invariante:

```php
class CancelChargeService
{
    public function execute(Charge $charge): void
    {
        $charge->cancel(); // só cancela se estiver pendente; senão, lança exceção
        $this->charges->save($charge);
    }
}
```

### 3.3 Validação em Form Request

❌ **Ruim:** validação inline, misturada com o fluxo:

```php
public function store(Request $request)
{
    $request->validate([
        'email' => 'required|email|unique:customers,email',
        'document' => 'required|string|size:14',
    ]);
    // ...
}
```

✅ **Bom:** a regra de entrada vive num Form Request reutilizável:

```php
class StoreCustomerRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'email' => ['required', 'email', 'unique:customers,email'],
            'document' => ['required', 'string', 'size:14'],
        ];
    }
}
```

### 3.4 N+1, eager loading e chunking

❌ **Ruim:** uma query por cliente ao listar cobranças, e a tabela inteira na memória numa exportação:

```php
$customers = Customer::all();

foreach ($customers as $customer) {
    echo $customer->charges->count(); // +1 query por cliente
}

$charges = Charge::all(); // carrega a tabela inteira na memória
```

✅ **Bom:** eager loading na lista e `chunk()` no processamento em lote:

```php
$customers = Customer::with('charges')->paginate(20);

Charge::chunk(1000, function ($charges) {
    // processa mil por vez, sem estourar a memória
});
```

### 3.5 IoC container — depender de abstrações

❌ **Ruim:** o service conhece o gateway concreto:

```php
class ChargePaymentService
{
    public function execute(Charge $charge): void
    {
        $gateway = new AsaasPaymentGateway(); // trocar de gateway = refatorar
        $gateway->charge($charge);
    }
}
```

✅ **Bom:** a dependência entra pelo construtor e o container resolve:

```php
class ChargePaymentService
{
    public function __construct(
        private PaymentGatewayInterface $gateway,
    ) {}

    public function execute(Charge $charge): void
    {
        $this->gateway->charge($charge);
    }
}

// AppServiceProvider
$this->app->bind(PaymentGatewayInterface::class, AsaasPaymentGateway::class);
```

### 3.6 Trabalho demorado vai para a fila

❌ **Ruim:** o webhook e o e-mail travam a resposta da API:

```php
public function confirm(Charge $charge)
{
    $charge->confirmPayment();
    $this->charges->save($charge);

    Http::post($charge->webhook_url, $charge->toArray()); // se o cliente demorar, a API demora
    Mail::to($charge->customer->email)->send(new PaymentConfirmedMail($charge));

    return response()->json($charge);
}
```

✅ **Bom:** a resposta volta na hora; o resto acontece em segundo plano:

```php
public function confirm(Charge $charge)
{
    $charge->confirmPayment();
    $this->charges->save($charge);

    SendChargeWebhookJob::dispatch($charge);
    event(new ChargePaid($charge)); // listeners cuidam de e-mail, conciliação etc.

    return response()->json($charge);
}
```

## 4. Repositórios e Ports

Um repositório é um contrato de persistência do agregado — não um atalho para query. A interface vive no Domínio (ou na Application), a implementação Eloquent vive na Infraestrutura.

```php
// Domain/Repositories/ChargeRepositoryInterface.php
interface ChargeRepositoryInterface
{
    public function find(int $id): ?Charge;
    public function findPending(): array;
    public function save(Charge $charge): void;
}
```

```php
// Infrastructure/Persistence/Eloquent/EloquentChargeRepository.php
class EloquentChargeRepository implements ChargeRepositoryInterface
{
    public function find(int $id): ?Charge
    {
        return ChargeModel::with('customer')->find($id);
    }

    public function save(Charge $charge): void
    {
        ChargeModel::query()->updateOrCreate(
            ['id' => $charge->id],
            $charge->toArray(),
        );
    }
}
```

```php
// AppServiceProvider
$this->app->bind(ChargeRepositoryInterface::class, EloquentChargeRepository::class);
```

Nos testes, o bind aponta para um `FakeChargeRepository` em memória — o service é testado sem banco, sem HTTP e sem framework.

## 5. DTOs

DTOs carregam dados através das fronteiras entre camadas: da entrada HTTP para o service, do service para a resposta. Dentro do domínio, use entidades — DTO não substitui entidade.

```php
final readonly class CreateChargeData
{
    public function __construct(
        public int $customerId,
        public float $amount,
        public string $dueDate,
    ) {}

    public static function fromValidated(array $validated): self
    {
        return new self(
            customerId: $validated['customer_id'],
            amount: (float) $validated['amount'],
            dueDate: $validated['due_date'],
        );
    }
}
```

Regras que sigo com DTOs:

- **Imutáveis** (`readonly`): quem recebe um DTO sabe que ele não vai mudar no caminho.
- **Tipados**: `int`, `float`, `string` — nada de array solto atravessando camada.
- **Sem lógica de negócio**: DTO transporta dado; quem decide é o domínio.
- **Um DTO por fronteira**: o DTO de entrada do caso de uso não é o DTO da resposta da API.

## 6. Testes

A pirâmide que uso:

| Nível | O que cobre | Exemplo |
| --- | --- | --- |
| **Unidade** | Domínio e services, com repositórios falsos | Cancelar cobrança pendente; recusar cancelar cobrança paga |
| **Feature** | HTTP de ponta a ponta, com banco de teste | `POST /api/charges` retorna 201 e persiste a cobrança |
| **Comportamento** | Fluxos inteiros (webhook, fila, listeners) | Webhook de pagamento confirmado atualiza a cobrança e dispara o evento |

Exemplo de teste de unidade do service, sem banco:

```php
public function test_cancels_a_pending_charge(): void
{
    $repository = new FakeChargeRepository();
    $charge = Charge::createPending(customerId: 1, amount: 100.00);
    $repository->save($charge);

    (new CancelChargeService($repository))->execute($charge);

    $this->assertTrue($repository->find($charge->id)->isCancelled());
}

public function test_cannot_cancel_a_paid_charge(): void
{
    $this->expectException(DomainException::class);

    $charge = Charge::createPending(customerId: 1, amount: 100.00);
    $charge->confirmPayment();

    (new CancelChargeService(new FakeChargeRepository()))->execute($charge);
}
```

### Testes de arquitetura

Além dos testes de comportamento, vale um teste que garante que as camadas não se misturam — por exemplo, que nenhum arquivo de `app/Domain` importa nada de `Illuminate`:

```php
public function test_domain_does_not_depend_on_the_framework(): void
{
    $files = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator(app_path('Domain'))
    );

    foreach ($files as $file) {
        if ($file->isFile()) {
            $this->assertStringNotContainsString(
                'Illuminate\\',
                file_get_contents($file->getPathname()),
                "Domínio não pode depender do framework: {$file->getPathname()}",
            );
        }
    }
}
```

Para rodar a suíte:

```bash
php artisan test
```

## 7. Estrutura de pastas

```text
app/
├── Http/
│   ├── Controllers/        # Borda HTTP: recebem, chamam o service, respondem
│   ├── Requests/           # Form Requests: validação e autorização da entrada
│   └── Resources/          # API Resources: formato da resposta
├── Application/
│   ├── Services/           # Casos de uso: um service por operação
│   ├── DTOs/               # Dados que atravessam as fronteiras
│   └── Events/             # Eventos de aplicação
├── Domain/
│   ├── Entities/           # Entidades e agregados
│   ├── ValueObjects/       # Objetos de valor (ex.: Money, Document)
│   ├── Events/             # Eventos de domínio (ex.: ChargePaid)
│   └── Repositories/       # Ports: interfaces de persistência e serviços externos
├── Infrastructure/
│   ├── Persistence/
│   │   └── Eloquent/       # Implementações dos repositórios
│   ├── Queue/              # Jobs e listeners
│   ├── Http/               # Clientes HTTP (gateways, webhooks)
│   └── Cache/              # Adaptadores de cache (Redis)
└── Providers/
    └── AppServiceProvider.php  # Binds das interfaces para as implementações
```

| Pasta | Papel |
| --- | --- |
| `app/Http` | Tudo que fala HTTP e nada mais |
| `app/Application` | Casos de uso e DTOs — orquestração, sem SQL e sem HTTP |
| `app/Domain` | Regras, invariantes e eventos — PHP puro, sem framework |
| `app/Infrastructure` | Detalhes: Eloquent, Redis, SQS, AWS, gateways |

Em aplicações maiores, organizo por **módulo** (vertical slicing): `app/Modules/Billing/...` com as quatro camadas dentro de cada módulo, em vez de uma pasta global por camada. A regra de dependência é a mesma; muda só o agrupamento.

## 8. Como reforçar a arquitetura

Arquitetura sem fiscalização vira sugestão. O que funciona para mim:

- **Code review com checklist**: o controller tem query? O domínio importa `Illuminate`? O service conhece HTTP? Se sim, volta.
- **Testes de arquitetura no CI**: o teste da seção 6 roda em `php artisan test` e quebra o build se o domínio depender do framework.
- **ADRs curtos**: decisões de arquitetura registradas em `docs/adr/` (ex.: "por que SQS e não Redis para filas de pagamento"), com contexto, decisão e consequências.
- **Convenções de nomes**: um service por caso de uso (`CreateChargeService`, `CancelChargeService`), um repositório por agregado, DTOs com o sufixo `Data`.

## 9. Quando não usar tudo isso

Nem todo projeto precisa das quatro camadas:

- **CRUD simples, MVP ou protótipo**: comece com controller + Form Request + Eloquent. Extraia Service e Repository quando a regra aparecer pela segunda vez — não antes.
- **Time de uma pessoa e prazo curto**: o custo de manter as camadas pode ser maior que o benefício.
- **Regra que muda toda semana**: isolar demais uma regra instável só move o retrabalho de lugar.

A arquitetura deve servir o produto, não o contrário. O objetivo não é ter pastas bonitas — é conseguir mudar o sistema sem medo, seis meses depois, com o time maior.

## Licença

Este guia está licenciado sob a licença MIT.

---

*Escrito por Daniel Andrade — Engenheiro de Software Sênior (PHP & Laravel).*
