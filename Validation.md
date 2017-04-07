  RamenResource have its own validator, which still use Laravel validator. the main difference is it's automatically throw json error response when validation fails.

Writing Validation Rules
------------------------------
  you can write your validation rules in `ramenvalidation.php` file, in your project config folder. If there's no file with that name, you can create one. The file must return an array which contain set of validation rules.

    return [
        'create' => [
            'name' => 'required'
        ],
        'update' => [
            'name' => 'filled'
        ]

        //the rules also can be nested
        'user' => [
            'create' => [
                'email' => 'required|email'
            ]
        ]
    ]

Using Validation Middleware
-----------------------------------
  You can validate request using validation middleware. It will automatically throw json error if validation fails.

    //use validation middleware by call 'validate', followed by the rule key.
    //in this case, 'create' rules
    Request::post('/user', 'UserController@store')
        ->middleware('validate:create');

    //to call nested rules, write the rule key using dot notation
    Request::post('/user/{id}', 'UserController@update')
        ->middleware('validate:user.create');

Using Validation Trait
-------------------------------
  Alternatively, you can manually validate your data anywhere using `ValidationTrait`

    Use Ordent\RamenResource\Validator\ValidationTrait
    Use Illuminate\Http\Request;

    class Controller
    {
        use ValidationTrait;

        public function create(Request $request){

            //validate user input in $request using 'create' rule from config
            //return data if success, or throw json error to user
            $data = $this->validate($request, 'create');

            //continue your process....
        }
    }