# PixelOS13_SCG18
SCG18（AU版Galaxy A23 5G）向けのPixelOS13です。  
[https://sourceforge.net/projects/thegsis/files/PixelOS/](https://sourceforge.net/projects/thegsis/files/PixelOS/)をベースにして微調整しました。  
## 注意・警告
・カスタムROMの導入で発生した損害について作者は一切の責任を負いません。  
・カスタムROMを導入する際にBootloaderをUnlockすると、メーカーやキャリアからの保証や修理サービスは受けられなくなります。  
・これらより、カスタムROMの導入は完全自己責任とします。  
## インストール方法
1.SCG18の開発者向けオプションからOEMロック解除を許可  
2.音量プラスとマイナス同時押ししながらPCにUSB接続してDownload Modeに入る  
3.音量プラスを長押ししてBootloaderをUnlockする  
4.再起動して、再度Download Modeに入る  
5.PCのOdinから[SCG18KDS1BWL1](https://samfw.com/firmware/SCG18/KDI/SCG18KDS1BWL1)を焼く  
6.PCに「PASS!」と表示されたらUSBを切断し、Recoveryに入ってWipe data/factory resetを実行する  
7.OneUI5.1が起動したらSCG18をシャットダウンして再度Download Modeに入る  
8.PCで[このリンク](https://mega.nz/folder/GRFllDgT#Dbh5Wxzf5zpNRw_p6W6XPA)からsuper.tarとvbmeta_disabled.tarをダウンロード  
9.OdinのAPスロットでvbmeta_disabled.tarを焼く  
10.PCに「PASS!」と表示されたらSCG18は操作しないままUSBを切断し、再接続する  
11.APスロットでsuper.tarを焼く  
12.PCに「PASS!」と表示されたらUSBを切断し、Recoveryに入ってWipe data/factory resetを実行する  
~~~これでカスタムROMの導入は完了です。~~~
