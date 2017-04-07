1. Clone or Download [RamenResource](https://github.com/ordent/ramenresource) to your project
2. Register RamenResource Namespace to your project's `composer.json` file

        "autoload": {
            "classmap": [
                "database"
            ],
            "psr-4": {
                "App\\": "app/",
                "Ordent\\RamenResource\\": "ramenresource/src/"
            }
        },

3. Install any depedencies (currently only fractal)

        composer require league/fractal

4. register RamenResource ServiceProvider in your project `App\Providers\ServiceProvider.php`

        public function register()
        {
            $this->app->register(\Ordent\RamenResource\ServiceProvider::class);
        }

5. register RamenResource response middleware in `App\Http\Kernel.php`

         protected $middleware = [

             // other middlewares...

             \Ordent\RamenResource\Response\ResponseMiddleware::class,
        ];