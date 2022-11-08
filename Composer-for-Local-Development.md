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
composer require reedtechus/azure-data-explorer --dev
```
