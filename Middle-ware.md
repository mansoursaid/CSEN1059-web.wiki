Currently there are three middleware classes.

They are 'isAdmin', 'isAgent', 'isSupervisor'. All three middlewares allow the incomming request to pass if the user is authenticated and with a type that is matching to the middleware name.
==========

You can use them in the Controllers as follows:

class UsersController extends Controller

    public function __construct() {
 
     // This means that apply the middleware 'isAdmin' only on the show action.
     $this->middleware('isAdmin', ['only' => ['show']]);
    }

}
==========

For more about middleware: https://laravel.com/docs/master/middleware