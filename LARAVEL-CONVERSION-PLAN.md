# Laravel-এ Admin Template রূপান্তর — পরিকল্পনা (যাচাই করা)

তৈরি: ২০২৬-১১-২৪, `admin-dashboard__3.zip` খুলে সরাসরি যাচাই করে।
উৎস ফাইল: `~/workspace/user/files/admin-dashboard__3.zip` (এক্সট্রাক্ট করা কপি: `~/workspace/admin-template/`)

## ১. টেমপ্লেটে আসলে যা আছে (যাচাই করা তালিকা)

- **অ্যাডমিন ড্যাশবোর্ড — `index.html` (১,৫৭২ লাইন):** একটাই ফাইলে ৩টি ভিউ — ড্যাশবোর্ড (লাইন ৬১১), ডাটা টেবিল (৮৮৫), ফর্ম (১১৭৮)। সাইডবারে Analytics/Settings লেখা থাকলেও সেগুলোর কোনো আলাদা ভিউ এই ফাইলে নেই — শুধু মেনু লেবেল। সাইডবার collapse, ডার্ক মোড, ৬টি থিম (indigo/emerald/sky/rose/violet/amber), ইউজার টেবিলে সার্চ–ফিল্টার–সর্ট–পেজিনেশন, Add/Edit মডাল, CSV এক্সপোর্ট।
- **বাংলা গ্যাজেট শপ — `home.html`, `products.html`, `product.html`:** ~১২টি প্রোডাক্ট (অরা প্রো ম্যাক্স এএনসি হেডফোন ৳৮,৪৯০; টাইটান আল্ট্রা ২ স্মার্টওয়াচ ৳৫,২৯০; কিবোর্ড, স্পিকার, মাউস, চার্জারসহ), দাম ৳১,৩৫০–১৪,৯০০, ক্যাটাগরি audio/wearables/computing/accessories/gadgets। কার্ট ও উইশলিস্ট শুধু `localStorage`-এ (`shop_cart`, `shop_wishlist`)।
- **অথ পেজ — ৬টি:** login, register, forgot-password, reset-password, otp, lock-screen। সব ফর্মই `@submit.prevent` দিয়ে ডামি JS হ্যান্ডলার — কোনো `action`/`method` নেই, মানে Laravel-এ এগুলো শুধু কনভার্ট করলেই হবে না, আসল অথ (Breeze/Fortify বা নিজের) বসাতে হবে।
- **ডাটা:** সব হার্ডকোড করা স্যাম্পল — `app.js`-এ ১০ জন ইউজার (id ১০১–১১০, যেমন Md. Imran Hossain, Anika Rahman), ড্যাশবোর্ডের নোটিফিকেশন ৩টি। কোনো ব্যাকএন্ড/API নেই।
- **স্ট্যাক:** Tailwind Play CDN (`cdn.tailwindcss.com`, কনফিগে `darkMode: 'class'`, brand indigo #4f46e5, ফন্ট Plus Jakarta Sans) + Alpine.js 3.14.8 CDN + `style.css` (৫১ লাইন) + `app.js` (৪৭৭ লাইন, `dashboardApp`)।
- **উপেক্ষা করতে হবে:** `src/App.tsx` (খালি `<div></div>`), `package.json`/`vite.config.ts`/`tsconfig.json` — এগুলো AI Studio-র React স্ক্যাফোল্ড, টেমপ্লেটের আসল অংশ নয়। Laravel-এ নতুন করে Vite + Tailwind সেটআপ লাগবে।

## ২. সিদ্ধান্ত — দুটি পথ (ব্যবহারকারী এখনো উত্তর দেননি)

ব্যবহারকারীর আসল কথা ছিল: টেমপ্লেটটা Laravel অ্যাপের **অ্যাডমিন ড্যাশবোর্ড** হিসেবে ব্যবহার করতে চান। তাই পথ A-ই তাঁর কথার সঙ্গে মেলে।

| | A: শুধু অ্যাডমিন (সুপারিশ) | B: শপ + অ্যাডমিন |
|---|---|---|
| কাজ | Blade লেআউট + ড্যাশবোর্ড/টেবিল/ফর্ম + অথ + ইউজার CRUD | A-র সবকিছু + শপের ৩ পেজ + প্রোডাক্ট/অর্ডার/কার্ট ডাটাবেজে |
| নতুন টেবিল | `users`-এ role/status যোগ | + `products`, `categories`, `orders`, `order_items`, `carts` |
| সময় | ছোট — প্রথমে চালু করা যায় | প্রায় দ্বিগুণ — কার্ট/চেকআউট/পেমেন্ট সিদ্ধান্ত লাগবে |

## ৩. ফাইল ম্যাপ (A পথের জন্য)

| এখন | Laravel-এ হবে |
|---|---|
| `index.html` `<head>` + Tailwind কনফিগ + ফন্ট | `resources/views/layouts/admin.blade.php` (`@vite`, `tailwind.config.js`-এ brand indigo + Plus Jakarta Sans, `darkMode: 'class'`) |
| `index.html` সাইডবার (লাইন ~১৫০–৪০০) | `resources/views/components/admin/sidebar.blade.php` |
| `index.html` হেডার/নোটিফিকেশন/প্রোফাইল | `resources/views/components/admin/header.blade.php` |
| `index.html` ড্যাশবোর্ড ভিউ | `resources/views/admin/dashboard.blade.php` |
| `index.html` টেবিল ভিউ + `app.js` users | `resources/views/admin/users/index.blade.php` + `UserController` (সার্চ/ফিল্টার/সর্ট/পেজিনেশন সার্ভারে) |
| `index.html` ফর্ম ভিউ + `app.js` form | `resources/views/admin/users/create.blade.php`, `edit.blade.php` |
| `style.css` | `resources/css/app.css` (Vite দিয়ে) |
| `app.js` Alpine `dashboardApp` | `resources/js/app.js` — Alpine npm দিয়ে, অথবা আপাতত CDN রেখে ধাপে ধাপে সরানো |
| ৬টি অথ HTML | Laravel Breeze (Blade) দিয়ে প্রতিস্থাপন; OTP/লক-স্ক্রিন কাস্টম করতে হবে — Breeze-এ এগুলো নেই |
| `public/`-এ ছবি | Unsplash URL আপাতত রাখা যায়; পরে `storage/app/public` |

## ৪. স্টার্টার কোড (A পথ — কপি করে বসানো যায়)

### `routes/web.php`
```php
use App\Http\Controllers\Admin\DashboardController;
use App\Http\Controllers\Admin\UserController;

Route::middleware(['auth'])->prefix('admin')->name('admin.')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');
    Route::resource('users', UserController::class);
});
```

### `resources/views/layouts/admin.blade.php` (কঙ্কাল)
```blade
<!DOCTYPE html>
<html lang="bn" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title', 'অ্যাডমিন ড্যাশবোর্ড')</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body x-data="dashboardApp" x-cloak class="h-full bg-slate-50 dark:bg-slate-950 font-sans antialiased">
    @include('components.admin.sidebar')
    <div class="lg:pl-64">
        @include('components.admin.header')
        <main class="p-6">@yield('content')</main>
    </div>
</body>
</html>
```
দ্রষ্টব্য: মূল `index.html`-এ `<body x-data="dashboardApp">` — Blade-এও Alpine-র `dashboardApp` একইভাবে চলবে, শুধু `x-show="currentView === 'dashboard'"` ভিউগুলোকে আলাদা Blade ফাইলে ভেঙে রুট দিয়ে বদলাতে হবে; এক পেজে তিন ভিউ রাখার দরকার নেই।

### মাইগ্রেশন — `users` টেবিলে যোগ (Laravel-এর ডিফল্ট `users` আছে ধরে)
```php
Schema::table('users', function (Blueprint $table) {
    $table->string('role')->default('Member');      // Super Admin / Manager / Developer / Designer / Editor / Support / Member
    $table->string('status')->default('Active');    // Active / Pending / Inactive
    $table->unsignedInteger('orders')->default(0);
    $table->decimal('spent', 10, 2)->default(0);    // স্যাম্পলে $3,420.00 — টাকায় নিলে ৳ ধরতে হবে, সিদ্ধান্ত লাগবে
});
```

### সিডার — স্যাম্পল ডাটা (শুধু শুরু করার জন্য, আসল ডাটা নয়)
`app.js`-এর ১০ জন ইউজার (Imran Hossain, Anika Rahman, Tanvir Ahmed, Sadia Islam, Kamal Hasan, Farzana Akter, Naimur Rahman, Rubina Yasmin, Zubair Hossain, Tasnim Jahan) দিয়ে `UserSeeder`; শপ নিলে `home.js`-এর ১২টি প্রোডাক্ট দিয়ে `ProductSeeder` (নাম, দাম টাকায়, ক্যাটাগরি, ভ্যারিয়েন্ট/রং)।

## ৫. শুরুর আগে ব্যবহারকারীর কাছে যা জানতে হবে
1. শুধু অ্যাডমিন (A), নাকি শপসহ (B)?
2. অ্যাপটা কী ধরনের — শুধু গ্যাজেট শপ, নাকি অন্য কিছু? (ড্যাশবোর্ডের কার্ড/মেনু সেভাবে সাজবে)
3. Laravel ও PHP ভার্সন / হোস্টিং আছে কি, নাকি নতুন `laravel new` থেকে শুরু করব?
4. অথ: Laravel Breeze চলবে, নাকি নিজের লগইন/OTP চান? (OTP ও লক-স্ক্রিন Breeze-এ নেই)
5. টাকা: ইউজারের `spent` ডলারে ($) স্যাম্পল, শপের দাম টাকায় (৳) — অ্যাডমিনে কোন মুদ্রা দেখাব?

## ৬. সতর্কতা
- Tailwind Play CDN প্রোডাকশনে ব্যবহার করবেন না — Vite দিয়ে বিল্ড করতে হবে, নইলে কাস্টম `brand` কালার ও ডার্ক মোড ঠিকমতো কাজ করবে না।
- `localStorage`-এর ডার্ক মোড/থিম (`admin_dark_mode`, `admin_theme`) আর কার্ট (`shop_cart`) Laravel-এ গেলে সার্ভার-সাইডে (DB/session) নিতে হবে, নইলে লগইন করলেও অন্য ডিভাইসে থাকবে না।
- শপের ছবি সব Unsplash হটলিংক — নিজের ছবি না থাকলে পরে ভেঙে যেতে পারে।
