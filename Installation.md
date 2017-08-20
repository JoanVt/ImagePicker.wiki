# Installation

### Download dependency
```
composer require joanvt/imagepicker dev-master
```

### Add the service provider to our config/app.php file


```
Joanvt\ImagePicker\ImagePickerServiceProvider::class,
```


### Publish config file
```
php artisan vendor:publish --tag=Config
```
