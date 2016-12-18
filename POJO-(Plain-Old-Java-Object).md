Di java POJO (Plain Old Java Object) adalah sebuah object yang berdiri sendiri tidak memiliki ketergantungan dengan class lain atau tidak perlu untuk meng-extends kelas lain. POJO ini sendiri sering digunakan sebagai model untuk sebuah data tertentu. Berikut ini adalah hal - hal yang perlu di ketahui mengenai POJO ini.

##1. Setter
Setter ini adalah sebuah method yang terdapat dalam POJO yang berguna untuk membuat atau memberi nilai dari sebuah object. Berikut ini contoh pembuatan setter dalam POJO.
```java
class Orang{
   private String nama_depan;
   private String naa_belakang;

   public void setNama_depam(String nama_depan){
       this.nama_depan = nama_depan;
   }

   public void setNama_belakang(String nama_belakang){
       this.nama_belakang = nama_belakang;
   }

}
```
Pada contoh di atas pada method setNama_depan untuk **this.nama_depan** adalah variabel yang mengacu pada **private String nama_depan**, dan untuk **nama_depan** adalah variabel yang mengacu pada parameter dari **setNama_depan(String nama_depan)**.

##2. Getter
Getter ini adalah sebuaah method yang digunakan untuk mengambil nilai dari sebuah object yang telah kita berikan nilainya. Berikut ini contoh pembuatan getter dalam POJO.
```java
class Orang{
   private String nama_depan;
   private String nama_belakang;

   public String getNama_depan(){
      return nama_depan;
   }

   public String getNama_belakang(){
      return nama_belakang;
   }

}
```
Pada getter ini setiap method selalu mereturn atau memiliki nilai kembalian dengan type data variabelnya.