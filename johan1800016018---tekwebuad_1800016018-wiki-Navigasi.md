### Membuat Navigasi

1. buka project anda kemudian tambahkan link dengan nama Home dan Student, kosongkan isi linknya .

![hu 1](https://user-images.githubusercontent.com/62320775/77921765-63b52e80-72ca-11ea-9bcb-3cefb6d327fc.JPG)

2. kemudian buka folder project anda klik kanan dan jalankan git bash here (saya mengunakan windows) sebelumnya instal terlebih dahulu app git nya.kemudian masukan perintah seperti berikut ini untuk membuat halaman baru bernama home dan student.


3. kemudian buka cmd masukan perintah untuk menjalankan angularnya (localhost)
 - cd (nama folder project)
 - ng serve


4. sebelumnya kita sudah membuat page home dan student jadi, secara otomatis di app.module.ts akan muncul **HomeComponent** dan **StudentComponent**


5. setelah itu buka app-modulerouting.ts, tambahkan syntax berikut ini
______________________________________________________________________
import { HomeComponent } from ‘./pages/home/home.component’;

import { StudentComponent } from ‘./pages/student/student.component’;

{ path : ‘home’,
Component : HomeComponent; },

{ path : ‘student,
Component : StudentComponent; }
_____________________________________________________________________


6. kemudiaan buka project anda dan masukan linknya disana


7. maka tampilannya akan seperti berikut ini jika, di pilih home maka akan muncuk (home works) jika student (student works)


