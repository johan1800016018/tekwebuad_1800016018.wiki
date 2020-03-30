### Membuat Navigasi

1. buka project anda kemudian tambahkan link dengan nama Home dan Student, kosongkan isi linknya .

![hu 1](https://user-images.githubusercontent.com/62320775/77921765-63b52e80-72ca-11ea-9bcb-3cefb6d327fc.JPG)

2. kemudian buka folder project anda klik kanan dan jalankan git bash here (saya mengunakan windows) sebelumnya instal terlebih dahulu app git nya.kemudian masukan perintah seperti berikut ini untuk membuat halaman baru bernama home dan student, dengan perintah ng generate component.

![Tu page](https://user-images.githubusercontent.com/62320775/77922280-0d94bb00-72cb-11ea-9ce5-2f0ebf1a0fc3.JPG)

3. kemudian buka cmd masukan perintah untuk menjalankan angularnya (localhost)
 - cd (nama folder project)
 - ng serve

   perlu diketahui bahwa untuk mengunakan angular cmd jangan ditutup agar tetap aktif.

4. sebelumnya kita sudah membuat page home dan student jadi, secara otomatis di app.module.ts akan muncul **HomeComponent** dan **StudentComponent**

![app-component](https://user-images.githubusercontent.com/62320775/77922744-a4617780-72cb-11ea-939e-ca7daf399900.JPG)

5. setelah itu buka app-modulerouting.ts, tambahkan syntax berikut ini
______________________________________________________________________
import { HomeComponent } from ‘./pages/home/home.component’;

import { StudentComponent } from ‘./pages/student/student.component’;

{ path : ‘home’,
Component : HomeComponent; },

{ path : ‘student,
Component : StudentComponent; }
_____________________________________________________________________

![app-routing](https://user-images.githubusercontent.com/62320775/77922879-d7a40680-72cb-11ea-8f02-ec1610218ff5.JPG)

6. kemudiaan buka project anda dan masukan linknya disana

![hu 1](https://user-images.githubusercontent.com/62320775/77921765-63b52e80-72ca-11ea-9bcb-3cefb6d327fc.JPG)

7. kemudian buka (localhost4200/home) maka tampilannya akan seperti berikut ini jika, di pilih home maka akan muncuk (home works) jika student (student works)

![navigation](https://user-images.githubusercontent.com/62320775/77923262-61ec6a80-72cc-11ea-8200-57bbf81719d4.JPG)

8. kemudian buat page teacher langkahnya sama seperti membuat page home dan student, hasilnya seperti berikut
![image](https://user-images.githubusercontent.com/62320775/77935843-35404f00-72dc-11ea-82f5-5a7497e41637.png)

9. setelah project anda selesai upload ke Github dengan bantuan Git bash here, caranya sebagai berikut ini
 Ini adalah langkah - langkah untuk upload folder projek yang telah kita buat sebelumnya :

    git init
    git status
    git add .
    git status
    git commit -m "tekweb1800016036"
    git push -u origin master
    git clone https://github.com/johan1800016018/tekwebuad_1800016018.git
    git push --force origin master


