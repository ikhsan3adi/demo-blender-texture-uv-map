# UV Mapping & Texturing

Untuk memahami texture pada 3D, saya membuat sebuah objek 3D cangkir untuk ditambahkan texture gambar. Memberikan gambar pada permukaannya tidak bisa langsung begitu saja. Di sinilah saya mempelajari proses UV Mapping dan Texturing.

## Poin-poin penting:

- ### UV Mapping
  UV Mapping adalah proses yang menjembatani model 3D dengan gambar tekstur 2D. Pada dasarnya, ini adalah proses "membuka" atau "membentangkan" permukaan cangkir 3D menjadi sebuah peta 2D datar.

- ### Seams
  Untuk "membuka" model 3D perlu dilakukan penandaan Seams (jahitan). Seams ini berfungsi seperti garis gunting. Penempatannya harus strategis, yaitu di tempat-tempat yang tersembunyi atau di sambungan alami objek, seperti di belakang gagang atau di tepi atas dan bawah cangkir. Jika salah menandai, hasil peta 2D-nya bisa rusak atau penyok /distort.

- ### Unwrap
  Setelah Seams ditentukan, saya melakukan Unwrap, yang secara otomatis membentangkan model 3D menjadi datar berdasarkan Seams yang sudah dibuat. Hasilnya adalah UV Layout.

- ### UV Layout sebagai blueprint
  UV Layout yang saya ekspor menjadi panduan yang penting saat saya menyiapkan gambar di Photoshop. Berkat layout ini, saya tahu persis di mana harus meletakkan logo Blender dan Godot agar pas di badan cangkir.

- ### Menghubungkan Tekstur
  Langkah terakhir adalah di dalam Blender. Saya membuat Material baru dan menggunakan Shader Nodes serta mengganti input Base Color di node Principled BSDF menjadi Image Texture. Node Image Texture inilah yang saya gunakan untuk memuat file .png yang sudah saya siapkan.
