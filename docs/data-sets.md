# Data sets

Validation reads two raw lists from the Laravel cache: the [Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat) and the [IANA TLD list](https://data.iana.org/TLD/tlds-alpha-by-domain.txt).

## Commands

| Command | Does |
|---|---|
| `domain-validator:fetch` | downloads both lists into the configured storage disk |
| `domain-validator:cache` | copies the stored lists into the cache |
| `domain-validator:refresh` | runs `fetch`, then `cache` |

`cache` overwrites any list that is already cached, so each refresh replaces the cached data with the newly fetched files.

## Scheduling

Schedule the refresh so the lists stay current:

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('domain-validator:refresh')->daily();
```

## Configuration

Publish the config file:

```bash
php artisan vendor:publish --tag=config
```

`config/domain-validator.php`:

| Key | Default | Purpose |
|---|---|---|
| `cache_driver` | `env('CACHE_DRIVER', 'file')` | cache store holding the lists |
| `storage_driver` | `env('STORAGE_DRIVER', 'local')` | filesystem disk the fetched files are written to |
| `public_suffix.list_url` | publicsuffix.org list | where to download the Public Suffix List |
| `public_suffix.storage_name` | `public_suffix_list.dat` | file name on the storage disk |
| `public_suffix.cache_name` | `public_suffix_list.dat` | cache key |
| `iana_tld.list_url` | data.iana.org list | where to download the TLD list |
| `iana_tld.storage_name` | `tlds-alpha-by-domain.txt` | file name on the storage disk |
| `iana_tld.cache_name` | `tlds-alpha-by-domain.txt` | cache key |
