ddev config
prompt docroot location = public
pas in de config.yaml eventueel wat data aan

https://ddev.readthedocs.io/en/stable/users/quickstart/#laravel-composer

ddev composer create "laravel/laravel:^12"

```
composer require laravel/jetstream
```

```
php artisan jetstream:install livewire --dark
```

```
php artisan install:api
```



# migration (database)

in vendor  kijk naar name space zo kunnen we in OOP migraten

ddev php artisan --> geeft alle opties
**om data te migraten** --> terminal command: ddev php artisan migrate

laravel docs
https://laravel.com/docs/11.x/readme  goed kijken naar de versie zie linksboven

db tabel aanmaken altijd meervoud
ddev php artisan make:migration (zie folder database --> migrations)

laatste migratie terugdraaien --> ddev php artisan migrate:rollback

**tabel updaten** -->  ddev php artisan make:migration --> update_tablename_table

# routing
web.php dient voor websites routes zelf
voor api folder
ddev php artisan install:api


## model & controller aanmaken
controller+ model maken
**ddev artisan make:controller -m** 
type selecteren
modelnaam kiezen (enkelvoud van je tabel)
aanmaken of niet 

## migration
php artisan migrate
php artisan migrate:status   --> check status
## rollback

php artisan migrate:rollback
php artisan migrate:rollback --step=5


admin panel
paginas aanmaken 

ddev php artisan make:filament-resource Customer




## swagger
generate docs 
ddev php artisan l5-swagger:generate

# testin
ddev php artisan make:test