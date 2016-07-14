# Pisi Linux 2.0, Pisi life Deposuna hoşgeldin.
***

Pisi life, sahipli ve 3. taraf lisanlara sahip paketlerin barındırıldığı depodur. <br><br>

##Depoyu Pisi Linux'a ekleme

###**1: Paket yöneticisinden ekleme**

Paket yöneticisini açın,sağ üst kısımdan ayarlar'ı açın.

![screenshot](https://s31.postimg.org/xrq4wnsvv/Paket_yoneticisi_ayarlari.png)

Depolar sekmesine girin.<br>

Depo İsmini girin(Örneğin; pisilife)<br>
Depo adresi :  https://github.com/pisilinux/pisilife-2/raw/master/pisi-index.xml.xz
![screenshot](https://s31.postimg.org/aluhjuwmj/Paket_yoneticisi_depo_ekleme.png)

###**2: Konsoldan depoyu ekleme**
Uçbirim(Konsol) açın ve aşağıda ki komut ile depoyu ekleyin.<br>
`sudo pisi ar pisilife https://github.com/pisilinux/pisilife-2/raw/master/pisi-index.xml.xz`

Depoları güncellemek için:

`sudo pisi emup`
