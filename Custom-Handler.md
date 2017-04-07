  If RamenResource's basic handler (index, show, store, etc.) isn't enough for you, you can create your own custom handler.

Creating Custom Handler
--------------------------------
  Your custom handler can be a Closure or an Object. there isn't any prerequisite for custom handler. You don't have to use some trait or extend specific class.

    //closure / anonymous function handler
    $handler = function($model){

        //your handler process...

    };

    //class for your custom handler
    class CustomHandler
    {
        //handler for register process
        //handler function must be public
        public function register($model, $data, $anotherInput){

            //register process...

        }

        //handler for activation process
        public function activate($model, $id){

            //activation process...

        }
    }

  Your handler will always receive $model as its first argument. You can add another argument if your handler need it.

Registering Custom Handler
-----------------------------------
  To add your custom handler, simply write function `resourceHandler()` in your model. For Closure handler, you must write it in associative array.

    class User
    {
        //add this function in the model
        public function resourceHandler(){

            return [
                'register' => function($model, $data){

                    //register process...

                },
             ];
        }
    }

  For object handler, you can return the object itself or it's class path. Any public function in the object will be registered as custom handler.

    //return handler object
    public function resourceHandler(){

        return new CustomHandler;
    }

    //or

    //return handler's path
    public function resourceHandler(){

        return CustomHandler::class;
    }

Calling Custom Handler
------------------------------
  Custom Handler will automatically registered when you instantiate RamenResource's `Client` with the resource model. To call the Handler, execute it from the client.

    //instantiate the client with App\User model
    //any custom handler in the model will be registered to the client
    $client = New Client('App\User');

    //execute 'register' custom handler
    $client->register();

    //any parameter inserted will be passed to the handler
    $client->activate($id);

*note : If your handler have the same name as default handler (show, index, store, etc.) then it will override RamenResource default handler.*