Langkah - Langkah : 

1. Buat Database di phpMyAdmin. Disini saya membuat database login yang baru karena database yang kemarin hilang setelah mengupdate XAMPP saya.
![image](https://user-images.githubusercontent.com/62321033/87768532-7a19d280-c846-11ea-8eb3-69ea731a6662.png)

2. Kemudian membuat tabel dengan nama : `login, komentar, barang, migrations, dan transaksi.`
![image](https://user-images.githubusercontent.com/62321033/87768829-ef85a300-c846-11ea-88f4-01e805e885ce.png)

3. Disini saya menggunakan bootstrap 4. Jangan lupa folder env kita rename telebih dahulu menjadi **_.env_.** Kemudian masukkan nama databse yang telah dibuat.
![image](https://user-images.githubusercontent.com/62321033/87773098-d8e24a80-c84c-11ea-8570-f63994622440.png)

4. Kemudian kita tambah beberapa file baru pada folder **_views._**
* Yang pertama kita membuat file dengan nama _layout.php_.
![image](https://user-images.githubusercontent.com/62321033/87773303-278fe480-c84d-11ea-86b2-b58770351bc6.png)

* Kemudian file _login.php_.
![image](https://user-images.githubusercontent.com/62321033/87773519-7b023280-c84d-11ea-8543-772888fb48d9.png)

* Selanjutnya file _navbar.php_.
![image](https://user-images.githubusercontent.com/62321033/87773642-a127d280-c84d-11ea-8f14-faea4ef2a133.png)

* Lalu yang terakhir file _register.php_.
![image](https://user-images.githubusercontent.com/62321033/87773910-ffed4c00-c84d-11ea-9008-acf1d4de0df9.png)

5. Selanjutnya, kita membuat folder baru didalam folder **_views._** dengan nama _barang._ Didalam folder _barang_ terdapat beberapa file yaitu: 
1. File _create.php_
![image](https://user-images.githubusercontent.com/62321033/87774130-58244e00-c84e-11ea-9b13-edd11db832e2.png)

2. File _index.php_
![image](https://user-images.githubusercontent.com/62321033/87774271-83a73880-c84e-11ea-92a8-ae823307eaba.png)

3. File _update.php_
![image](https://user-images.githubusercontent.com/62321033/87774345-9c175300-c84e-11ea-8cfb-442b0561a18e.png)

4. File _view.php_
![image](https://user-images.githubusercontent.com/62321033/87774417-b5200400-c84e-11ea-84a1-2d0a28ff4120.png)

6. Lalu kita tambah file baru didalam folder **_Controllers._**
* File _Auth.php_ 
![image](https://user-images.githubusercontent.com/62321033/87776367-de8e5f00-c851-11ea-87dd-6d04304378e2.png)

* File _Barang.php_
![image](https://user-images.githubusercontent.com/62321033/87776558-2dd48f80-c852-11ea-9145-c669e2041645.png)

7. Kemudian kita membuat file baru di dalam folder **_Entities._**
1. File _User.php_
![image](https://user-images.githubusercontent.com/62321033/87776708-61171e80-c852-11ea-84f3-ec0234dac1cc.png)

2. File _Barang.php_
![image](https://user-images.githubusercontent.com/62321033/87776838-9ae82500-c852-11ea-851e-f18e6b6d2392.png)
