  RamenResource add several custom response to Laravel response. You can use it the same way you use laravel response.

    //create json response of resource collection in json format using Fractal
    response()->resourceCollection($resources);

    //create json response of resource item in json format using Fractal
    response()->resourceItem($resource);

    //throw json error 401 unauthorized
    response()->errorUnauthorized();

    //throw json error 403 forbidden
    response()->errorForbidden();

    //throw json error 404 not found
    response()->errorNotFound();

    //throw json error 500 generic interal
    response()->errorInternal();

    //throw custom json error
    response()->error($code, $message)

Transformer
---------------
  If you use `resourceCollection()` or `resourceItem()` to create response for your resource, you can add Transformer to control the resource output. To add the Transformer, create `getTransformer()` function in the resource class which return Closure or Transformer object.

     class User
    {
         public function getTransformer(){

            //use Closure as Transformer. The Closure must return array
            return function($user){
                return $user->toArray();
            };
    }

    //or

    use UserTransformer;

     class User
    {
         public function getTransformer(){

            //return your UserTransformer, which extend \League\Fractal\TransformerAbstract
            return New UserTransformer();
    }

  alternatively, you can add your transformer to the response object

    response()->resourceItem($resource)
        ->setTransformer(New UserTransformer);