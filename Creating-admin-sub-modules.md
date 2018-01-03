In order to keep URL's of admin panels pages we suggest you to create sub-module and define it in your config as follows:

```php
<?php

return [
    // ... your config
    'modules' => [
        'admin' => [
            'class' => '\naffiq\bridge\BridgeModule',

            // Add your projects modules here to keep correct routing.
            'modules' => [
                'customModule' => ['class' => '\app\modules\your\CustomModule']
            ],
        ]
    ]
];
```

And create your controllers under that submodule with custom Gii.

But you can redefine `urlManager` component of your app to achieve the same result, Bridge doesn't enforce you to follow it's ways :)