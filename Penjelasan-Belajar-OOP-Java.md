Java adalah sebuah bahasa pemeogramman yang di kembangkan untuk pemrogramman berebasis object. Nah untuk dapat menggunakan java dengan baik kita perlu mempelajari OOP ( Object Oriented Programming ).

# Dasar - dasar Java
Sebelum kita mulai mempelajari OOP kita perlu tau beberapa hal yang basic untuk memudahkan kita nantinya dalam mempelajari OOP ini. Nah berikut ini hal - hal pertama yang perlu kita kethui dalam persiapan kita untuk belajar OOP java.

##1. Object
Nah karna kita akkan belajar OOP dimana semua yang di olah nantinya adalah object maka yang pertama kita akan belajar mengenai apa yang di maksud dengan object. Nah Object ini dalam java adalah class. Object itu memiliki sifat, memiliki attribute berupa fungsi - fungsi. Beriut ini cara membuat sebuah object

```java
class Orang{
}
```

##2. Type Data
Dalam programming itu semua yang dilakukan adalah pengolahan data, untuk itu kita perlu tau type data itu apa. Type data adalah jenis sebuah data apakah itu dia angka atau huruf dengan fungsi yang berbeda - beda di setiap type datanya. Kenapa type data itu ada banyak dan bermacam - macam? Itu karena agar kita lebih mudah di dalam mengolah nya. Sebagai contoh unutk type data char dimana fungsinya adalah untuk membuat data huruf, nah pertanyaanya bagaimana kalau kita melakukan operasi penjumlahan atau perkalian dan operasi matematika lainya? Tentu tidak bisa kan. Nah untuk itu ada type data integer atau int dalam java dimana type datanya itu adalah angka, dengan integer ini kita bisa membuat atau melakukan operasi matematika seperti penjumlahan, pengurangan dan operasi matematika lainya. Nah untuk type data disini saya tidak jelaskan semua silahkan buka dibawah sini penjelasa lenggak dari official documentasi java.
https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html

##3. Variabel
Variabel dalam kamu bahasa indonesia bararti sesuatu yang bisa berubah. Nah kalau dalam dunia programming variabel ini adalah perwakilan dari sebuah data ataupun object. Nah variabel ini berfungsi untuk digunakan sebagai perwakilan dari sebuah data untuk di olah, pengolahan itu bisa sebagai untuk menyimpan sebuah data atau melakukan operasi matematika dan yang lainya. Nah berikut ini adalah pembuatan variabel.
```java
// variabel tanpa nilai
int umur;
// variabel dengan nilai
int umur = 20;

// variabel dari object tanpa nilai
Orang valOrang;

// Variabel dari object dengan nilai
Orang valOrang = new Orang();
```

##3. Modifier
Modifier ini adalah sebuah hak akses dari sebuah object, method atau variabel. Dengan modifier ini kita akan dapat mengatur akses dari sebuah variabel, method atau object yang akan kita olah nantinya. Berikut ini adalah contohnya :

```java
public class Main {
    public static void main(String[] args) {
    }
}
```
Diatas yang di maksud denga modifier adalah public. Nah fungsi dari modifier public ini adalah sebuah class, object, method atau variable bisa di akses secara utuh atau secara keseluruhan bisa dari luar package dan luar class.  Nah untuk penjelasan modifier yang lain silahkan buka disini :

https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html

##4. Method
Method adalah tempat dimana kita melakukan proses pengolahan data. Nah dalam membuat method ini setidaknya ada 4 hal yang perlu di perhatikan.
- **modifier** => adalah Hak akses dari sebuah method itu sendiri.
- **type return** => adalah hasil dari sebuah method itu sendiri.
- **name** => adalah nama dari sebuah method yang kita buat.
- **parameter** => adalah variabel yang ada dalam sebuah method.

Berikut ini adalah contoh dari method
```java
public static void showMessage(String message){
        System.out.println(message);
}
```

Dari code diatas yang dimaksud dengan `modifier` adalah `public`, type return adalah `void`, name adalah `showMessage` dan parameter adalah `(String message)`.

##5. Constructor
Constructor adalah fungsi atau method yang akan di panggil pada saat sebuah object dibuat.  Dengan constructor ini kita bisa membuat atau memberikan parameter. Berbeda dengan method constructor ini tidak memiliki return atau nilai kembalian dan hanya ada satu dalam sebuah class, jika ingin membuatnya lebih dari satu maka buat dengan paramter yang berbeda di setiap constructor nya. Nah dalam pembuatan contructor ini nama methodnya harus sama dengan nama class tersebut. Berikut ini contoh pembuatan contructor.
```java
class Orang{
    public Orang(){
    }
}
```
Diatas adalah contoh pembuatan constructor secara default, Berikut ini adalah contoh pembuatan contructor dengan parameter.
```java
class Orang{

    public Orang(String nama, int umur){
    }

}
```
Dan berikut ini contoh constructor yang lebih dari satu.
```java
class Orang{

    public Orang(){
    }

    public Orang(String nama){
    }

    public Orang(String nama, int umur){
    }

}
```
.