You can now create `yii2-app-bridge` project with composer (reconfigured yii2-app-basic just for bridge with couple more features):

```bash
$ composer create-project naffiq/yii2-app-bridge MY_APP_NAME
```

Create `config/local.php` (you may copy `config/example.local.php` for example) and configure your local environment DB.

```bash
$ cp config/example.local.php config/local.php
```

> Note: `local.php` is registered in `.gitignore` to prevent config collisions between developers 

Then run migrations with single command:

```bash
$ ./vendor/bin/bridge-install
```

More on project page [naffiq/yii2-app-bridge](https://github.com/naffiq/yii2-app-bridge)