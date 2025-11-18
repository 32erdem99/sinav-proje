new databyse bas.
db adı:
sınav
oluştur.
Tabloyu aç:
create table users(
 id int auto_increment primary key,
 ad varchar(100),
 soyad varchar(100)
);
Tablo hazır.
baglan.php” dosyasını açıyorsun:
<?php
try{
   $bag = new PDO("mysql:host=localhost;dbname=sinav;charset=utf8","root","");
}catch(Exception $e){
   echo "bağlantı yok";
}
?>
bu dosyayı her dosyada kullanacksın.
Ana sayfa (index.php) açıyorsun:
Notepad++ → yeni dosya → index.php
En üste:
<?php include "baglan.php"; ?>
Veri tabanı artık bağlı
Kullanıcı ekleme formu yazıyorsun
index.php içine yaz:
<form method="post">
   <input name="ad" placeholder="ad">
   <input name="soyad" placeholder="soyad">
   <button>ekle</button>
</form>
Bu form veri gönderiyor.
POST ile veriyi alıp VT’ye kaydediyorsun.
index.php’de formun altına:
<?php
if($_POST){
   $ekle = $bag->prepare("insert into users(ad, soyad) values(?,?)");
   $ekle->execute([ $_POST["ad"], $_POST["soyad"] ]);
   echo "eklendi";
}
?>
Kayıtları listeleme:
Aynı index.php’ye en alta yaz:
<?php
$veri = $bag->query("select * from users");

foreach($veri as $v){
   echo $v["id"]." - ".$v["ad"]." ".$v["soyad"];
   echo " | <a href='sil.php?id=".$v['id']."'>sil</a>";
   echo " | <a href='guncelle.php?id=".$v['id']."'>güncelle</a>";
   echo "<br>";
}
?>
Bu liste artık sil ve güncelle linkleri içerir.
Silme dosyasını açıyorsun (sil.php)
Yeni dosya → sil.php
<?php
include "baglan.php";

$id = $_GET["id"];

$s = $bag->prepare("delete from users where id=?");
$s->execute([$id]);

header("Location:index.php");
?>
Silme hazır.
Güncelleme dosyası (guncelle.php)
Yeni dosya → guncelle.php:
En üst:
<?php
include "baglan.php";

$id = $_GET["id"];
$bul = $bag->prepare("select * from users where id=?");
$bul->execute([$id]);
$uye = $bul->fetch();
?>
Formu yaz:
<form method="post">
   <input name="ad" value="<?php echo $uye['ad']; ?>">
   <input name="soyad" value="<?php echo $uye['soyad']; ?>">
   <button>güncelle</button>
</form>
En alta güncelleme işlemi:
<?php
if($_POST){
   $g = $bag->prepare("update users set ad=?, soyad=? where id=?");
   $g->execute([ $_POST["ad"], $_POST["soyad"], $id ]);
   echo "güncellendi";
}
?>

