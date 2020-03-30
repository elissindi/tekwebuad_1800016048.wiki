## Langkah-Langkah Membuat Navigasi
1. Buka Command Prompt masukkan perintah **cd tekweb1800016048** untuk berpindah ke direktori **tekweb1800016048**, kemudian masukkan perintah **ng serv**e untuk ke localhost

   ![1](https://user-images.githubusercontent.com/62318295/77917998-79742500-72c5-11ea-8a21-10e075d8970c.png)

2. Buka file yang pekan lalu kita buat

   **Coding**

   ![2](https://user-images.githubusercontent.com/62318295/77918293-dc65bc00-72c5-11ea-94f9-e24085068071.png)

   **Tampilan**

   ![3](https://user-images.githubusercontent.com/62318295/77918287-db348f00-72c5-11ea-91a6-3a08e49284bc.png)

3. Ubah coding dalam file **Halaman-Utama.html** menjadi seperti di bawah ini
   
   **Coding**

   ![4](https://user-images.githubusercontent.com/62318295/77919194-11bed980-72c7-11ea-8dfd-265c70915606.png)

   **Tampilan**

   ![5](https://user-images.githubusercontent.com/62318295/77919197-11bed980-72c7-11ea-987a-e0db9a53af9a.png)

4. Buka folder **tekweb1800016048**. klik Kanan, klik **Git Bash**
   
   ![6](https://user-images.githubusercontent.com/62318295/77919200-12577000-72c7-11ea-83e6-6d5834db5574.png)

5. Masukkan perintah **ng generate component pages/home** untuk membuat component baru secara otomatis bernama **home** di folder **pages**.

   ![7](https://user-images.githubusercontent.com/62318295/77919201-12f00680-72c7-11ea-81d9-385d1cc09926.png)

6. Maka, akan ada folder baru di **C:\Users\WIN10\tekweb1800016048\src\app\pages bernama home**
   
   ![8](https://user-images.githubusercontent.com/62318295/77919203-13889d00-72c7-11ea-8f98-98e7fe0bb4d3.png)

7. di dalam folder tersebut akan ada 4 file yaitu **home.component.css, home.component.ts, home.component.html, dan home.component.spec.ts**
   
   **home.component.html**

   ![9](https://user-images.githubusercontent.com/62318295/77921079-7b3fe780-72c9-11ea-930f-175590d43bdc.png)

   **home.component.spec.ts**
 
   ![10](https://user-images.githubusercontent.com/62318295/77921067-78dd8d80-72c9-11ea-805d-b322f990678b.png)

   **home.component.ts**

   ![11](https://user-images.githubusercontent.com/62318295/77921072-7aa75100-72c9-11ea-8f5d-c3c1faa6a770.png)

   TemplateUrlnya mengarah ke home.component.html

8. Selanjutnya mengatur routing. Agak jika di klik home muncul tampilan home. masukkan perintah **import { HomeComponent } from './pages/home/home.component';** dan  pada routes masukkan perintah **{path:'home', component:HomeComponent}** . 

   ![15](https://user-images.githubusercontent.com/62318295/77921687-4b451400-72ca-11ea-8c33-752d1c5acba3.png)

9. HomeComponent berasal dari **app.module.ts**

   ![14](https://user-images.githubusercontent.com/62318295/77921985-a5de7000-72ca-11ea-8ac7-cf1f0fba738e.png)

10. Tambahkan home pada localhost4200/home maka tampilan akan menjadi seprti di bawah ini. Home works keluar menggunakan sebuah container pada halaman-utama.html

    ![16](https://user-images.githubusercontent.com/62318295/77922154-dfaf7680-72ca-11ea-8b96-49d5f8e8effc.png)

11. Masukkan perintah routerLink ke dalam file **Halaman-Utama.html** agar saat mengklik tulisan home menuju ke halaman home.

    ![19](https://user-images.githubusercontent.com/62318295/77922161-e0e0a380-72ca-11ea-88eb-a74249ecbd64.png) 

12. Saat mengklik **Home** makan akan muncul tulisan _Home Works!. Home works bekerja dengan cara memanggil home.component yang diatur oleh routing, dari home.component kemudian mengambil template-url dari home.component.html

    ![20](https://user-images.githubusercontent.com/62318295/77922163-e1793a00-72ca-11ea-8d1b-17ad275deb00.png)

13. Selanjutnya membuat Component **student** secara manual. dengan cara, membuat folder baru di dalam folder pages dengan nama students. kemudian salin dan tempel semua file yang ada di folder **hom**e.
 
    ![27](https://user-images.githubusercontent.com/62318295/77923080-1e91fc00-72cc-11ea-8f94-f85a027f9123.png)
 
14. Kemudian, ubah semua nama file menjadi **student.component**

    ![28](https://user-images.githubusercontent.com/62318295/77923175-41bcab80-72cc-11ea-813e-3179b84d6c67.png)

15. ubah isi file yang tadinya HomeComponent menjadi StudentComponent. ubah semua tulisan Home menjadi Student satu-persatu.

    **student.component.spec.ts**

     ![31](https://user-images.githubusercontent.com/62318295/77923516-c0b1e400-72cc-11ea-8ad0-c89955bb37d6.png)

    **student.component.ts**

     ![32](https://user-images.githubusercontent.com/62318295/77923521-c1e31100-72cc-11ea-96e4-e7e77af40c35.png)

16. Membuat router untuk mengarahkan home dan student ke halaman masing-masing dengan memasukkan perintah routerLink="/home">HOME dan routerLink="/student">STUDENT

    ![33](https://user-images.githubusercontent.com/62318295/77923705-01116200-72cd-11ea-85c5-d550e00aba4b.png)

17. maka hasilnya seperti berikut

    **Saat mengklik Student**

    ![35](https://user-images.githubusercontent.com/62318295/77928302-72074880-72d2-11ea-8045-c1862231bb76.png)

    **Saat mengklik Home**

    ![34](https://user-images.githubusercontent.com/62318295/77928299-70d61b80-72d2-11ea-9097-89ffa76559d4.png)

18. Selanjutnya, membuat Component baru bernama **Teacher**. masukkan perintah **ng generate component pages/teacher**

    ![36](https://user-images.githubusercontent.com/62318295/77924431-da9ff680-72cd-11ea-98d8-0fd3b047fa58.png)

19. Tambahkan perintah dalam **app.module.ts**

    import { TeacherComponent } from './pages/teacher/teacher.component'; dan TeacherComponent pada @NgModule

    ![37](https://user-images.githubusercontent.com/62318295/77925023-92cd9f00-72ce-11ea-8368-1d56b338354c.png)

20. Tambahkan perintah dalam **app.routing-module.ts** import { TeacherComponent } from './pages/teacher/teacher.component'; dan path:'teacher', component:TeacherComponent dalam const routes: Routes

    ![38](https://user-images.githubusercontent.com/62318295/77925025-93663580-72ce-11ea-84d9-40db770faca0.png)

21. isi teacher component html seperti berikut

    ![39](https://user-images.githubusercontent.com/62318295/77928697-efcb5400-72d2-11ea-81bf-87f7b65a42e8.png)
 
22. Tambahkan perintah 	routerLink="/teacher">TEACHER dalam file halaman-utama.html

    ![42](https://user-images.githubusercontent.com/62318295/77925020-919c7200-72ce-11ea-9a76-097b8576944c.PNG)

23. Tampilannya seperti berikut ini

    ![41](https://user-images.githubusercontent.com/62318295/77925030-94976280-72ce-11ea-9594-1c15153b3532.PNG)


## Navigasi kembali ke Halaman Semula

   **Coding**

   ![40](https://user-images.githubusercontent.com/62318295/77926901-e17c3880-72d0-11ea-95d1-c3b2e7d2c37b.png)

   **Tampilan**

   ![43](https://user-images.githubusercontent.com/62318295/77927410-649d8e80-72d1-11ea-9c3b-67dd5aaead11.PNG)