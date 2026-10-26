# Validation

Every check sanitizes its input first: surrounding whitespace, a leading `http://` or `https://` and trailing slashes are removed. `https://myerscode.com/` is checked as `myerscode.com`. A value that cannot be parsed returns `false` instead of throwing.

## Laravel validation rule

The package registers an `is_domain` rule:

```php
$request->validate([
    'domain' => ['required', 'is_domain'],
]);
```

Failure message: `The :attribute field is not a valid domain name.`

## Rule objects

Each check is also available as a `ValidationRule` in `Myerscode\Laravel\DomainValidator\Rules`:

```php
use Myerscode\Laravel\DomainValidator\Rules\IsDomain;
use Myerscode\Laravel\DomainValidator\Rules\IsTld;

$request->validate([
    'domain' => ['required', new IsDomain()],
    'tld' => ['required', new IsTld()],
]);
```

| Rule class | Passes when |
|---|---|
| `IsDomain` | the value parses as a domain with an ICANN suffix |
| `IsTld` | the value is a TLD in the IANA list |
| `HasIcannSuffix` | the suffix is in the ICANN section of the Public Suffix List |
| `HasPrivateSuffix` | the suffix is in the private section of the Public Suffix List |
| `HasKnownSuffix` | the suffix is in the Public Suffix List at all |

Failure messages live in the `domain-validator::validation` translation namespace (`is_domain`, `is_tld`, `is_icann`, `has_private_suffix`, `has_known_suffix`).

## Helper functions

The functions are namespaced under `Myerscode\Laravel\DomainValidator`:

```php
use function Myerscode\Laravel\DomainValidator\isDomain;
use function Myerscode\Laravel\DomainValidator\isTLD;
use function Myerscode\Laravel\DomainValidator\hasICANNSuffix;
use function Myerscode\Laravel\DomainValidator\hasKnownSuffix;
use function Myerscode\Laravel\DomainValidator\hasPrivateSuffix;

isDomain('myerscode.com');                      // true
isDomain('.com');                               // false

isTLD('.com');                                  // true
isTLD('.corgi');                                // false

hasICANNSuffix('myerscode.com');                // true
hasICANNSuffix('cloudfront.net');               // false

hasKnownSuffix('myerscode.co');                 // true
hasKnownSuffix('myerscode.corgi');              // false

hasPrivateSuffix('myerscode.cloudfront.net');   // true
hasPrivateSuffix('cloudfront.net');             // false
```

## Facades

Three facades expose the underlying PHP Domain Parser objects for lookups the helpers do not cover:

| Facade | Resolves to |
|---|---|
| `Facades\Rules` | `Pdp\Rules` (Public Suffix List) |
| `Facades\TopLevelDomain` | `Pdp\TopLevelDomains` (IANA list) |
| `Facades\Suffix` | static calls on `Pdp\Suffix` |

```php
use Myerscode\Laravel\DomainValidator\Facades\Rules;

Rules::resolve('www.myerscode.co.uk')->registrableDomain()->toString(); // myerscode.co.uk
```
