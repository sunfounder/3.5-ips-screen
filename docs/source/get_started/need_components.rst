.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

1. ほかに必要なもの
===============================

画面を使い始める前に、必要なハードウェアを準備します。

画面本体は 40 ピンの GPIO ヘッダーに直接差し込むだけなので、ケーブルもハンダ付けも不要です。パッケージには **タッチペン** が 1 本付属しています。

必要な部品
------------------------------

* **Raspberry Pi**

  * **対応モデル**: Raspberry Pi 5、Raspberry Pi 4 Model B、Raspberry Pi 3B / 3B+、Raspberry Pi Zero 2 W
  * その他のモデル（Raspberry Pi Zero、Pi 1、Pi 2 など）は正式にはサポートしていません。詳しくは :``/compatible_os`` をご覧ください。

  .. image:: img/need_pi.jpg

* **電源アダプター**

  Raspberry Pi のモデルごとに必要な電源が異なります。  
  安定動作のため、純正の電源アダプターをおすすめします:

  * **Raspberry Pi 5**: **5V 5A USB-C 電源** （純正 27W）。USB-C PD 対応の充電器でも、十分な電流が供給できれば使用できます。

  * **Raspberry Pi 4 Model B**: **5V 3A USB-C 電源** （純正 15W）。USB-C PD や QC 2.0 の急速充電器も使用できます。

  * **Raspberry Pi 3B / 3B+**: **5V 2.5A Micro-USB 電源** （純正 12.5W）。

  * **Raspberry Pi Zero 2 W**: **5V 2A Micro-USB 電源** 。

  .. image:: img/need_power.png
    :width: 400

* **microSD カード**

  Raspberry Pi には内部ストレージがありません。起動もデータの保存も **microSD カード** で行います。

  .. image:: img/need_sd.jpg
    :width: 200

  * 最小: **16GB**
  * 推奨: **32GB** 以上（性能と安定性のため）
  * おすすめのブランド: **SanDisk** 、**Samsung**

  .. note::

     ドライバーのインストールでは、起動設定（``/boot/firmware/config.txt`` ）、デバイスツリーオーバーレイを変更し、カーネルモジュールを読み込みます。新しく書き込んだカードから始めるのがおすすめです。問題が起きた場合は、``sudo sf-tft uninstall`` と再起動で元に戻せます。

任意の部品
------------------------

必須ではありませんが、セットアップとトラブルシューティングがぐっと楽になります。

* **モニター（HDMI またはテレビ）**

  初心者の方には HDMI 入力のあるディスプレイを強くおすすめします。システムの設定やグラフィカルなアプリの操作が格段に楽になります。

  .. image:: img/need_screen.png
    :width: 400

* **HDMI ケーブル**

  * Raspberry Pi 4B、Raspberry Pi 5、Zero 2 W は **Micro HDMI ケーブル** 、Raspberry Pi 3B / 3B+ は **通常の HDMI ケーブル** が必要です。
  * Raspberry Pi 4B / 5 では **HDMI0** （USB-C 電源端子に近い方）の使用をおすすめします。

  .. image:: img/need_hdmi.png
    :width: 400

* **キーボードとマウス**

  * OS の初期設定では特に役立ちます。
  * 後から SSH / VNC に切り替えることもできますが、初心者の方には USB またはワイヤレスのキーボードとマウスをおすすめします。

  .. image:: img/need_keyboard_mouse.png
    :width: 500
