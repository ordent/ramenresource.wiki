  To make storing uploaded files easier, RamenResource provide several helpers

Using Store Files Middleware
-----------------------------------
  You can store files from request using `StoreFilesMiddleware`. It will automatically store the files and merge the path back to the request,

    //use store file middleware.
    Request::post('/user', 'UserController@store')
        ->middleware('storeFiles');

*note : because the merged path will have same name as the uploaded file, you can't access it using `all()` method. You can only access it using `input()` method,

    //will return the path
    $request->input();

    //will return the file
    $request->all();

Using Store Files Trait
-------------------------------
  Alternatively, you can manually store the file anywhere using `StoreFilesTrait`

    Use Ordent\RamenResource\FIleUpload\StoreFilesTrait
    Use Illuminate\Http\Request;

    class Controller
    {
        use StoreFilesTrait;

        public function create(Request $request){

            //store files from request and get the path
            $filepaths = $this->storeFiles($request->files());

            //continue your process....
        }
    }