
Inheritance adalah salah satu fitur dari OOP yang berfungsi sebagai penurunan class. Dengan inheritance ini memungkinkan kita agar tidak menulis ulang code dengan fungsi yang sama.

## Contoh Inheritance
Nah pada contoh kali ini kita akan membuat case class tentang kendaraan, disini kita akan membuat class BaseKendaraan sebagai class yang akan kit inheritance-kan. Dan dua class Motor dan Mobil adalah class yang akan kita turunkan dari class BaseKendaraan. Masalah yang kita akan selesaikan disini adalah kita tidak perlu membuat ulang attribute yang sama - sama dimiliki oleh Mobil dan Motor yaitu Warna, Nomor Kendaraan dan Kecepatan misalkan. Nah yang membedakan dari keduanya adalah Jumlah Roda, Kapasitas Penumpang dan Jenis Bahan Bakar misalkan. Nah sekarang coba implementasikan di coding nya.

```java
class BaseKendaraan{
   public String warna;
   public String no_plat;
   public int kecepetan_cc;

   public void setWarna(String warna){
      this.warna = warna;
   }

   public void setNo_plat(String no_plat){
      this.no_plat = no_plat;
   }

   public void setKecepatan(int kecepatan){
      this.kecepatan = kecepatan;
   }
}
```

Nah di atas adalah class BaseKendaraan di mana class itu akan kita turunkan ke class Mobil dan Motor. Nah berikut ini cara untuk melakukan inheritance nya : 

```java
class Mobil extends BaseKendaraan{
   public String nama_mobil;
   public int roda;

   public void onCreate(){
      this.nama_mobil = "Ferary";
      this.roda = 4;
      setWarna("Merah");
      setNo_plat("AB 5122 EA");
      setKecepatan(1200);
   }
```