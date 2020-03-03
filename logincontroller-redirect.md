use App\Http\Controllers\Controller;
use App\Providers\RouteServiceProvider;
use Illuminate\Foundation\Auth\AuthenticatesUsers;
use Illuminate\Support\Facades\Auth;





  public function redirectTo()
    {
        if(Auth::user()->hasRole('admin')){
            $this->redirectTo = route('admin.users.index');
            return $this->redirectTo;
        }

        $this->redirectTo = route('home');
            return $this->redirectTo;
    }