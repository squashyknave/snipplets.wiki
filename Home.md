# Preparation


//- delete create/store/show methods UsersController


//- routes/web.php

Route::namespace('Admin')->prefix('admin')->name('admin.')->middleware('can:manage-users')->group(function(){
Route::resource('/users', 'UsersController', ['except' => ['show', 'create', 'store']]);});
    

//UsersController -> index function

return 'User index page';


//Vieuws/layouts/app.blade.php

`<a class="dropdown-item" href="{{ route('admin.users.index') }}">User Manager</a>`


//UsersController index()

$users = User::all();
return view('admin.users.index')->with('users', $users);


//make admin/users folders on views & index.blade.php copy past home.blade.php

    <div class="card-body">
                        <table class="table">
                            <thead>
                            <tr>
                                <th scope="col">#</th>
                                <th scope="col">Naam</th>
                                <th scope="col">Email</th>
                                <th scope="col">Rol</th>
                                <th scope="col">Actie</th>
                            </tr>
                            </thead>
                            <tbody>
                            @foreach($users as $user)
                            <tr>
                                <th scope="row">{{ $user->id }}</th>
                                <td>{{ $user->name }}</td>
                                <td>{{ $user->email }}</td>
                                <td>{{ implode(', ', $user->roles()->get()->pluck('name')->toArray()) }}</td>
                                <td>
                                    @can('edit-users')
                                        <a href="{{ route('admin.users.edit', $user->id) }}"><button type="button" class="btn btn-primary float-left">Edit</button></a>
                                    @endcan
                                    @can('delete-users')
                                        <form action="{{ route('admin.users.destroy', $user) }}" method="POST" class="float-left">
                                        @csrf
                                        {{ method_field('DELETE') }}
                                        <button type="submit" class="btn btn-danger">Delete</button>
                                    </form>
                                        @endcan
                                </td>
                            </tr>
                            @endforeach
                            </tbody>
                        </table>
                    </div>


//UsersController
    public function __construct()
    {
        $this->middleware('auth');
    }


    php artisan make:model Role -m 

//migrations roles_table
-id
$table->string('name');


    php artisan make:migration create_role_user_table


//role user migration

     $table->bigInteger('role_id')->unsigned();
     $table->bigInteger('user_id')->unsigned();

    php artisan migrate

 
//Role.php

 

    return $this->belongsToMany('App\User');


//User.php

    public function roles(){
        return $this->belongsToMany('App\Role');
    }

    public function hasAnyRoles($roles){

        if($this->roles()->whereIn('name', $roles)->first()){
            return true;
        }
        return false;
    }

    public function hasRole($role){

        if($this->roles()->where('name', $role)->first()){
            return true;
        }
        return false;
    }


//UserController edit function

      if(Gate::Denies('edit-users')){
            return redirect(route('admin.users.index'));
        }

        $roles = Role::all();

        return view('admin.users.edit')->with([
            'user' => $user,
            'roles' => $roles
        ]);


//make edit.blade.php under users

   @extends('layouts.app')

@section('content')
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-8">
                <div class="card">
                    <div class="card-header">Edit user {{ $user->name }} </div>

                    <div class="card-body">

                        <form action="{{ route('admin.users.update', $user) }}" method="POST">

                            <div class="form-group row">
                                <label for="email" class="col-md-2 col-form-label text-md-right">Email</label>

                                <div class="col-md-6">
                                    <input id="email" type="email" class="form-control @error('email') is-invalid @enderror" name="email" value="{{ $user->email }}" required autocomplete="email" autofocus>

                                    @error('email')
                                    <span class="invalid-feedback" role="alert">
                                        <strong>{{ $message }}</strong>
                                    </span>
                                    @enderror
                                </div>
                            </div>

                            <div class="form-group row">
                                <label for="email" class="col-md-2 col-form-label text-md-right">Name</label>

                                <div class="col-md-6">
                                    <input id="name" type="text" class="form-control @error('name') is-invalid @enderror" name="name" value="{{ $user->name }}" required autofocus>

                                    @error('name')
                                    <span class="invalid-feedback" role="alert">
                                        <strong>{{ $message }}</strong>
                                    </span>
                                    @enderror
                                </div>
                            </div>

                            @csrf
                            {{ method_field('PUT') }}
                            <div class="form-group row">
                                <label for="roles" class="col-md-2 col-form-label text-md-right">Roles</label>

                                <div class="col-md-6">
                            @foreach($roles as $role)
                                <div class="form-check">
                                    <input type="checkbox" name="roles[]" value="{{ $role->id }}"
                                    @if($user->roles->pluck('id')->contains($role->id)) checked @endif>
                                    <label>{{ $role->name }}</label>
                                </div>
                            @endforeach
                            </div>
                            <button type="submit" class="btn btn-primary">
                                Update</button>

                        </form>

                    </div>
                </div>
            </div>
        </div>
    </div>
@endsection


//UsersController update method

     $user->roles()->sync($request->roles);

        $user->name = $request->name;
        $user->email = $request->email;
        if($user->save()){
            $request->session()->flash('success', $user->name . ' has been updated');
        }else{
            $request->session()->flash('error', 'There was an error updating the user');
        }



        return redirect()->route('admin.users.index');


//UsersController Delete method

if(Gate::Denies('delete-users')){
            return redirect(route('admin.users.index'));
        }

        $user->roles()->detach();
        $user->delete();

        return redirect()->route('admin.users.index');


//User.php

`    public function hasAnyRoles($roles){

        if($this->roles()->whereIn('name', $roles)->first()){
            return true;
        }
        return false;
    }
public function hasRole($role){

        if($this->roles()->where('name', $role)->first()){
            return true;
        }
        return false;
    }`



//Authserviceprovider boot method

Gate::define('manage-users', function ($user){
            return $user->hasAnyRoles(['admin', 'organisatie']);
        });

        Gate::define('edit-users', function ($user){
            return $user->hasAnyRoles(['admin', 'organisatie']);
        });

        Gate::define('delete-users', function ($user){
            return $user->hasRole('admin');
        });



php artisan db:seed
