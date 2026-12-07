[![Tests](https://github.com/kassko/data-mapper/actions/workflows/tests.yml/badge.svg)](
https://github.com/kassko/data-mapper/actions/workflows/tests.yml
)

# DataMapper

A powerful PHP 8.1+ library for mapping and hydrating data objects with lazy loading, expression language, and advanced features.

## Origin

This project was initiated as a personal open-source initiative, developed independently and outside of any professional assignment.

It is not affiliated with, nor owned by, any organization.

[Read more about the project background](./ABOUT.md)

## Requirements

- PHP >= 8.1
- PSR-3 Logger Interface (optional, for logging)
- PSR-16 Simple Cache (optional, for caching)

## Installation

```bash
composer require kassko/data-mapper:^2.54-rc@rc
```

## Quick Start

### Boot DataMapper

If you're in a Symfony app and use kassko/data-mapper-bundle, DataMapper is booted and you can skip this section.
```php
use Kassko\DataMapper\DataMapperBuilder;

$dataMapperbuilder = new DataMapperBuilder();

// Optional: Add a PSR-3 logger
$dataMapperbuilder->setLogger($yourLogger);

// Optional: Add PSR-16 caches
$dataMapperbuilder->setDataSourceCache($cache);    // Cache for data sources
$dataMapperbuilder->setMappingCache($cache);       // Cache for MappingStrategy conversions

// Optional: Enable MappingStrategy feature (disabled by default)
$dataMapperbuilder->enableMappingStrategy();

// Optional: Add custom hydrators
$dataMapperbuilder->addCustomHydrator('my_parser', function(array $data): ?object {
    return new MyClass($data);
});

// Optional: Add custom object mappers (for DTO-to-domain mapping)
$dataMapperbuilder->addCustomObjectMapper('my_mapper', function(?object $dto): ?object {
    return $dto ? new MyDomainClass($dto->getName()) : null;
});

$dataMapper = $dataMapperbuilder->build();
```
Discover everything you can configure with DataMapperBuilder [here](docs/classes/DataMapperBuilder.md#configuration-methods).

### Configure your data object

```php
use Kassko\DataMapper\Attribute\DataSource;
use Kassko\DataMapper\ObjectExtension\LoadableTrait;

class Person
{
    use LoadableTrait;

    private int $id;
    private ?string $firstName = null;
    private ?string $lastName = null;
    #[DataSource(class: '\Kassko\Sample\NickNameReferential', method: 'getNickNameByPerson', args: ['#id'])]
    private ?string $nickName = null;

    public function getNickName()
    {
        $this->loadProperty('nickName');
        return $this->nickName;
    }
}
```

### Hydrate properties from raw data
```php
$hydrator = $dataMapper->getHydrator();

$rawData = ['first_name' => 'John', 'last_name' => 'Doe'];
$person = $hydrator->hydrate(Person::class, $rawData);

// Supports deep path mapping (e.g., 'address.street')
```

### Map objects from DTO sources
```php
$objectMapper = $dataMapper->getObjectMapper();

// Map a DTO to a domain object
$personDto = new PersonDto('John', 'Doe');
$person = $objectMapper->map(Person::class, $personDto);

// Supports deep path mapping (e.g., 'address.street')
```

### Or lazy load a property

```php
$person = new Person();
$person->setId(1);
$person->getNickName(); // Trigger lazy loading from the nick name referential source
```

If your data source class has dependencies and so cannot be instantiated directly (which is common), you need to configure a service provider which can provide it.
```php
$dataMapperbuilder->setContainer($container);
$dataMapperbuilder->addLocator($serviceLocator);
$dataMapperbuilder->addFactoryService($factoryService, 'create');
```
See the other ways to provide a service provider and detailed examples [here](docs/classes/DataMapperBuilder.md#configuration-methods).


Discover everything you can do with DataMapper [here](docs/READ_MORE.md#features).
See in more detail how to use DataMapper with examples [here](EXAMPLE.md).
Get an overview of DataMapper's architecture and operating principles [here](docs/architecture/ARCHITECTURE.md).

## Examples

### Basic Usage

### Simple Property Mapping

```php
use Kassko\DataMapper\Attribute\Property;

class Person
{
    #[Property(sourceField: 'first_name')]
    private ?string $firstName = null;

    #[Property(sourceField: 'last_name')]
    private ?string $lastName = null;
}

// Hydration
$rawData = ['first_name' => 'John', 'last_name' => 'Doe'];
$person = $hydrator->hydrate(Person::class, $rawData);
```

### Lazy Loading

#### Single-Property Data Source

Use `DataSource` or `SinglePropDataSource` when each property has its own data source:

```php
use Kassko\DataMapper\Attribute\SinglePropDataSource;
use Kassko\DataMapper\ObjectExtension\LoadableTrait;

class User
{
    use LoadableTrait;

    private int $id;

    #[SinglePropDataSource(
        class: UserNameService::class,
        method: 'getName',
        args: ['#id']
    )]
    private ?string $name = null;

    #[SinglePropDataSource(
        class: UserAvatarService::class,
        method: 'getAvatar',
        args: ['#id']
    )]
    private ?string $avatar = null;

    public function getName(): ?string
    {
        $this->loadProperty('name');
        return $this->name;
    }
}
```

#### Multi-Property Data Source

Use `MultiPropDataSource` when multiple properties come from the same source.

**Important**: Each `MultiPropDataSource` id can only be explicitly referenced ONCE per class via `DataSourceRef`. Other properties are automatically hydrated via "cross-hydration" when the returned data contains keys matching their source field mappings.

```php
use Kassko\DataMapper\Attribute\MultiPropDataSource;
use Kassko\DataMapper\Attribute\DataSourceRef;
use Kassko\DataMapper\Attribute\Property;
use Kassko\DataMapper\ObjectExtension\LoadableTrait;

#[MultiPropDataSource(
    id: 'personData',
    class: PersonDataSource::class,
    method: 'findById',  // Returns ['first_name' => 'John', 'last_name' => 'Doe', 'email' => 'john@example.com']
    args: ['#id']
)]
class Person
{
    use LoadableTrait;

    private int $id;

    // Only ONE property explicitly references the MultiPropDataSource
    #[DataSourceRef(id: 'personData')]
    #[Property(sourceField: 'first_name')]
    private ?string $firstName = null;

    // Cross-hydrated automatically from 'last_name' key in the returned data
    #[Property(sourceField: 'last_name')]
    private ?string $lastName = null;

    // Cross-hydrated automatically from 'email' key in the returned data
    private ?string $email = null;

    public function __construct(int $id)
    {
        $this->id = $id;
    }

    public function getFirstName(): ?string
    {
        $this->loadProperty('firstName');
        return $this->firstName;
    }
}
```

#### Mixed Single and Multi-Property Sources

```php
use Kassko\DataMapper\Attribute\MultiPropDataSource;
use Kassko\DataMapper\Attribute\SinglePropDataSource;
use Kassko\DataMapper\Attribute\DataSourceRef;
use Kassko\DataMapper\ObjectExtension\LoadableTrait;

#[MultiPropDataSource(
    id: 'personData',
    class: PersonDataSource::class,
    method: 'findById',  // Returns ['firstName' => 'John', 'lastName' => 'Doe']
    args: ['#id']
)]
class Person
{
    use LoadableTrait;

    private int $id;

    // From multi-property source - ONE explicit reference
    #[DataSourceRef(id: 'personData')]
    private ?string $firstName = null;

    // Cross-hydrated from 'personData' result
    private ?string $lastName = null;

    // From single-property source (independent)
    #[SinglePropDataSource(
        class: AvatarService::class,
        method: 'getAvatar',
        args: ['#id']
    )]
    private ?string $avatar = null;
}
```

#### Centralize data sources

```php
use Kassko\DataMapper\Attribute\MultiPropDataSource;
use Kassko\DataMapper\Attribute\DataSourceRef;
use Kassko\DataMapper\Attribute\DataSourcesStore;

#[DataSourcesStore([
    new SinglePropDataSource(id: 'preferencesSource', class: PreferencesDataSource::class, method: 'getPreferences', args: ['#userId', '#role']),
    new MultiPropDataSource(id: 'userSource', class: UserDataSource::class, method: 'getUser', args: ['#userId'])
])]
class UserProfile
{
    use LoadableTrait;

    private int $userId;

    #[DataSourceRef(id: 'userSource')]
    private ?string $role = null;

    #[DataSourceRef(id: 'preferencesSource')]
    private ?array $preferences = null;

    public function getPreferences(): ?array
    {
        $this->loadProperty('preferences');
        return $this->preferences;
    }
}
```

#### Expression Language

```php
#[DataSource(
    class: ComplexService::class,
    method: 'process',
    args: [
        '#id',                              // Property via getter
        '!#internalId',                     // Property direct access
        '##object',                         // Current object
        "expr(source('otherSource')['key'])",  // Other DataSource result
        "expr(context('tenant_id'))",       // Context value
        "expr(strictProperty('secret'))",   // Direct property access
    ]
)]
private ?Result $result = null;
```

See more examples [here](EXAMPLE.md).

## Testing

```bash
composer install
vendor/bin/phpunit
```

## License

Apache-2.0
