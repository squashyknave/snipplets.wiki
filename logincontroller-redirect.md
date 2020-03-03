    public function redirectTo()
    {
        if(Auth::user()->hasRole('admin')){
            $this->redirectTo = route('admin.users.index');
            return $this->redirectTo;
        }

        $this->redirectTo = route('home');
            return $this->redirectTo;
    }