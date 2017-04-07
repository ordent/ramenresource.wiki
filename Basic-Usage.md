  the easiest way to use RamenResource is by adding the trait to your controller and set it up in controller's constructor
    
    use Ordent\RamenResource\ResourceControllerTrait;

    class Controller
    {
        use ResourceControllerTrait;

        public function __construct(){
            $this->setResource('App\User');
        }
    }

  then you can access default resource handler (index, show, store, update, & delete) from your routes :

    Route::get('/', Controller@index);
    Route::get('/{id}'. Controller@show);  // parameter must be 'id' to work
    Route::post('/', Controller@store);
    Route::post('{id}/', Controller@update);
    Route::post('/{id}', Controller@delete);

Using RamenResource Manually
-----------------------------------------
  Alternatively, you can use RamenResource manually by instantiate the client.

    use Ordent\RamenResource\Client;
    use Illuminate\Http\Request;

    public function index(Request $request){

        $client = New Client('App\User');  //don't forget to supply the model as Client's argument
        $resources = $client->index($request);
        return response()->resourceCollection($resources);
    }
