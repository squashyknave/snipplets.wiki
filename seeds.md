`//user

<?php

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Hash;
use App\User;
use App\Role;


class UsersTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        User::truncate();
        DB::table('role_user')->truncate();

        $adminRole = Role::where('name', 'admin')->first();
        $organisatieRole = Role::where('name', 'organisatie')->first();
        $klantRole = Role::where('name', 'klant')->first();

        $admin = User::create([
             'name' => 'Admin User',
             'email' => 'admin@admin.com',
             'password' => Hash::make('password')
        ]);

        $organisatie = User::create([
                     'name' => 'Organisatie User',
                     'email' => 'organisatie@organisatie.com',
                     'password' => Hash::make('password')
                ]);

        $klant = User::create([
                      'name' => 'Klant User',
                      'email' => 'klant@klant.com',
                      'password' => Hash::make('password')
                 ]);

        $admin->roles()->attach($adminRole);
        $organisatie->roles()->attach($organisatieRole);
        $klant->roles()->attach($klantRole);
    }
}`
