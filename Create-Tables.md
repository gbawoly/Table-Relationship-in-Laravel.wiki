# **১. টেবিল তৈরী করা**
    ধরি MySql এ test নামের একটি database তৈরী করা হয়েছে।  test database এর সাথে connect করার জন্য লারাভেল প্রজেক্ট এর .env file edit করতে হবে
![capture](https://user-images.githubusercontent.com/41226038/50444731-4f022200-0934-11e9-9c97-510450815721.JPG)

এখন database এ users, users_details, post ও post_comments নামের ৪টি টেবিল create করার জন্য project root folder এ php artisan e command দিতে হবে, 
php artisan make:migration users_table --create=users
তাহলে \app\database\migrations এ 2018_12_122858_users_table নামের ফাইল দেখা যাবে। users table এ যতগলো field থাকবে তা  Schema তে declare করে দিতে হবে।
public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('email', 50);
            $table->timestamps();
        });
    }