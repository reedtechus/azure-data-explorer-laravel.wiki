Add the following to the `composer.json`
```json
    "repositories": [
        {
            "type": "path",
            "url": "~/dev/packages/azure-data-explorer"
        }
    ],
```

Then run 
```bash
composer remove reedtechus/azure-data-explorer
composer require reedtechus/azure-data-explorer
```

For the package testing Laravel site, add the following repositories to test with local development.

```json
    "repositories": [
        {
            "type": "path",
            "url": "~/dev/packages/azure-data-explorer-laravel"
        },
        {
            "type": "path",
            "url": "~/dev/packages/azure-data-explorer"
        }
    ],
```