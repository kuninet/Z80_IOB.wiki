# Z80 I/Oボード (KZ80_IOB)

## 概要
- [Z80 CPUボード](https://github.com/kuninet/Z80_CPUB)や[SBC8080 CPUルーズキット](https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/)と組み合わせて使用できるI/Oボードです。
  - 8255AパラレルLSIを搭載可能です。
  - 8251シリアルLSIにより、PC/Macのターミナルソフトと通信できます。
  - FM音源チップ搭載Arduinoシールド(基板鋭意検討中)を搭載するためのピンソケット端子があります。

![基板](img/KZ80-IOB-REV1.1-2.jpg)

## 部品組み付け例
- 下記写真は部品の組付け例です。
![組み付け例](img/KZ80-IOB-REV1.1-1.jpg)

## 回路について
- REV1基板の回路図は[こちら](https://github.com/kuninet/Z80_IOB/blob/master/image/Z80-8251-PPI-REV1.pdf)または[リリース1](https://github.com/kuninet/Z80_IOB/releases/tag/1)のzipファイルをご覧ください。

![回路図REV1](https://github.com/kuninet/Z80_IOB/blob/master/image/Z80-8251-PPI-REV1.jpg)

- 最近の回路図(試作中)は[こちら](https://github.com/kuninet/Z80_IOB/blob/master/image/Z80-8251-PPI.pdf)です。

![回路図](https://github.com/kuninet/Z80_IOB/blob/master/image/Z80-8251-PPI.jpg)

### パラレルI/O(8255)について
- データバス(D0〜D7)、アドレスバス(A0、A1)はSBC8080バスに直結しています。
- #RD(入力)/#WR(出力)/RESET(リセット)はそれぞれSBC8080バスの#IOR/#IOW/RES端子へ接続しています。
- 入出力用のポートA/B/Cは、2x7(14ピン)ヘッダと接続しています。外部機器との接続に利用してください。
- #CE(チップイネーブル)は74HC138と接続しており、2x8ピンヘッダでI/Oアドレスを選択できます。

### シリアルI/O(8251)について
- データバス(D0〜D7)、アドレスバス(A0)はSBC8080バスに直結しています。
- #RD(入力)/#WR(出力)/RESET(リセット)/INT(割り込み要求)はそれぞれSBC8080バスの#IOR/#IOW/RES/INT端子へ接続しています。
- 入出力用に1x6ピンヘッダへ接続します。[SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/)など同様 TTLレベルのシリアル-USB変換基板等を使用して接続してください。
- #CE(チップイネーブル)は74HC138と接続しており、2x8ピンヘッダでI/Oアドレスを選択できます。
- シリアル用のクロックは水晶振動子4.9152MHzを74HC4060により発振させて153.6kHzを生成しています。

### その他
- FM音源(YM2151)Arduinoシールドは、以下の[「Arduino で YAMAHA YM2151 を VGM ファイルで演奏させる」](https://another.maple4ever.net/archives/2441/)の作例に準拠しています。
  - https://another.maple4ever.net/archives/2441/
  - https://github.com/h1romas4/arduino-vgmplayer
  - ☆Z80のI/Oアドレスデコード信号をYM2151の#CSへ渡すためAnalogピンの1つを使用しています。
- FM音源(YM2151)Arduinoシールドのリセット端子が負論理のため、RES信号をトランジスタ(2SC1855)のNOT回路経由で反転させています。

## KiCADデータ等について
- [KiCADデータ等はこちら](https://github.com/kuninet/Z80_IOB)にあります。参考にしてください。

## 組み付けする部品等について
- 部品表は[以下](https://github.com/kuninet/Z80_IOB/blob/master/KiCAD/Z80-8251-PPI.ods)にあります。OpenOfficeなどのCalc形式となっています。
  - https://github.com/kuninet/Z80_IOB/blob/master/KiCAD/Z80-8251-PPI.ods
- 特に特別な部品はありません。ロジックICは74HCタイプを使用してください。
- パラレルI/O、シリアルI/O、FM音源のI/Oアドレスは以下が推奨です。

|種類|I/Oアドレス|
|:--|:--|
|パラレルI/O(8255A)|C0h|
|シリアルI/O(8251)|00h|
|FM音源|40h|

- 下記写真はジャンパ設定例です。
![ジャンパ例](img/KZ80-IOB-2.jpg)

  - [SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/)と組み合わせて使用する場合は、上記設定だとシリアルI/Oアドレスがバッティングするため注意してください。(SUBルーズキットの8251を外す or アドレスをずらすなど)

### REV1.1基板について
- 以下のREV1基板の課題は修正しました。
- [リリース1](https://github.com/kuninet/Z80_IOB/releases/tag/1)として固めました。

### REV.1基板の注意
- ~~トランジスタのパターンが狭いためはんだ付けがしずらいかもしれません。~~
- ~~パラレルI/O(8255)の入出力用2x7(14ピン)端子が、LSIの仕様上のグループA/Bと一致していません。~~ REV1.1で修正しました。

## 参考URL

https://kuninet.wordpress.com/2018/10/29/kz80-iob-rev1/
