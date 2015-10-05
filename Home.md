# Model

Setiap model yang akan dibuat merepresentasikan tabel yang ada di database. Misalnya dalam database terdapat tabel book dengan attribute id, title, writer. Model yang akan dibuat di _app/models/Book.php_ kira-kira akan seperti ini:

```
<?php 
namespace app\models;
class Book extends \BaseModel
{
    public function tableName()
    {
        return 'book';
    }
}
```

# Model Relation

Untuk memodelkan relasi yang ada diantara tabel-tabel seperti one-to-one, one-to-many, dan many-to-many. BaseModel SliMedoo memiliki hasone dan hasmany (tanpa tabel pivot dan dengan tabel pivot) method.

### Has One

```
public function getWriter()
{
    // Asumsikan class ini (this) memiliki attribute writer_id yang menjadi relasi ke model Writer
    // pada atrribute id-nya. Jadi untuk mendapatkan model Writer dari class ini hanya $book->writer 
    // (asumsikan $book adalah object dari class ini).
    return $this->hasOne(Writer::className(), ['id', 'writer_id']);
}
```

### Has Many (without pivot table)

```
public function getWriters()
{
    // Data yang di-return untuk pemanggilan ini adalah array of object dari class model Writer yang memiliki
    // nilai dari attribute type sama dengan $this->writer_type.
    return $this->hasMany(Writer::className(), ['type', 'writer_type']);
}
```

### Has Many (with pivot table)

```
public function getWriters()
{
    // Perlu diperhatikan bahwa table pivot tidak perlu dibuat model. Untuk mendapatkan relasi many to many
    // dari tabel pivot hanya perlu menambahkan nama table pada method hasMany(). Dan susunan dari array pada
    // parameter kedua adalah [table_name, from_attribute, to_attribute].
    return $this->hasMany(Writer::className(), ['book_writer', 'book_id', 'writer_id']);
}
```

# Rule Attribute

Pada class model juga dapat melakukan validasi attribute pada client side. Untuk dokumentasi lebih lanjut mengenai ini dapat dilihat di [verifyjs.com](http://verifyjs.com/).

```
public function rules()
{
    return [
        [['title', 'writer'], 'required'],
        [['writer'], 'max(255)']
    ];  
}
```

# Controller

Controller yang akan menghubungkan model dan view dan melakukan beberapa route. Dan perlu diperhatikan untuk penamaan file dan class controller perlu menambahkan "Controller" misal _WelcomeController.php_. Contoh dari class controller sederhana:

```
<?php
namespace app\controllers;
class WelcomeController extends \BaseController
{
    // Dapat diakses melalui alamat http://urlproject/welcome/hello/gilang (read. Route)
    public function actionHello($name)
    {
        echo "Hello, " . $name . "!";
    }
}
```

# Auth

Untuk membatasi user yang dapat mengakses route tertentu dapat dilakukan pada class controller dengan method rules().

```
public function rules()
{
    return [
        'auth' => [
             // hanya user yang sudah login yang dapat mengakses actionLogout()
            '@' => ['logout'],
            // hanya user yang belum login/register yang dapat mengakses actionLogin(), actionRegister()
            '#' => ['login', 'register'], 
        ]
    ];
}
```

# Route

Route akan otomatis mengikuti penamaan class controller dan method action yang ada di dalamnya misal _http://urlproject/className/action/args0/args1/args3_. Atau dapat juga menambahkan custom route menggunakan route yang dimiliki Slim dengan mengoverride method routes dari \BaseController.

```
public function routes()
{
     $results = parent::routes();
     // Ketika diarahkan ke alamat http://urlproject/ maka method actionIndex akan dijalankan.
     $results['/'] = self::className() . ':actionIndex';
     return $results;
}
```

# View

Setidaknya pada file view perlu mendefinisikan title dengan menambahkan ini di paling atas file.

```
<?php $this->title = "Welcome!" ?>
```