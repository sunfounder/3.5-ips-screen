.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message
   
.. _install_os:

2. OS をインストールする
===================================

Raspberry Pi には内部ストレージがないため、**microSD カード** から起動します。最初の手順は、そのカードに OS（オペレーティングシステム）を書き込むことです。

書き込みには **Raspberry Pi Imager** を使います。Windows、macOS、Linux で使える無料ツールで、OS のダウンロード、カードへの書き込み、Wi-Fi やログインの設定まで行えます。

.. note::

   書き込みをすると **microSD カードの中身はすべて消えます** 。必要なファイルは事前にバックアップしてください。

対応モデルと OS バージョン
-------------------------------------

.. warning::

   * この手順は、下記のモデルと OS バージョンにのみ対応します。
   * それ以外のバージョンでは、ドライバーのインストール後に 3.5'' IPS スクリーンが正しく動作しない可能性があります。

* **対応モデル**: Raspberry Pi 5、Raspberry Pi 4 Model B、Raspberry Pi 3B / 3B+、Raspberry Pi Zero 2 W

* **対応 OS バージョン** （すべて 64 ビット）

  - **Trixie Desktop**
  - **Trixie Lite** （デスクトップなし）
  - **Bookworm Desktop** （|link_bookwarm_250513|）
  - **Kali Linux**
  - **Ubuntu Desktop 26.10**

    Raspberry Pi OS はすべての対応ボードで動作します。Ubuntu Desktop 26.10 と Kali は Zero 2 W 用がなく、Ubuntu Desktop は Raspberry Pi 5 と 4B 用のみ提供されています。詳しい組み合わせは :``/compatible_os`` をご覧ください。

必要な部品
------------------------------

* パソコン（Windows、macOS、Linux）と SD カードリーダー
* microSD カード（16GB 以上、SanDisk や Samsung を推奨）

-------------------

1. Raspberry Pi Imager をインストールする
-------------------------------------------

#. Raspberry Pi Imager の公式ダウンロードページ |link_rpi_imager| を開き、お使いのパソコン用の版をダウンロードします。

   .. image:: img/imager_download.png
      :width: 70%

#. 画面の指示（言語、インストール先、確認）に従ってインストールし、**Raspberry Pi Imager** を起動します。

   .. image:: img/imager_install.png
      :width: 90%

--------------------------------------

2. OS を microSD カードに書き込む
------------------------------------------------

#. カードリーダーで microSD カードをパソコンに差し込みます。カードは消去されるので、必要なデータは先にバックアップしてください。

   .. image:: img/insert_sd.png
      :width: 90%

#. Raspberry Pi Imager を開き、**Choose Device** をクリックしてボードを選びます（例: **Raspberry Pi 5** 、**Raspberry Pi 4** ）。

   .. image:: img/imager_device.png
      :width: 90%

#. **Choose OS** をクリックして OS を選びます:

   * **Trixie** （おすすめ）: **Raspberry Pi OS (64-bit)** を選びます。
   * **Bookworm**: **Raspberry Pi OS (Other) → Raspberry Pi OS (Legacy, 64-bit)** を選びます。
   * **Kali**: **Other specific-purpose OS → Kali Linux** を選び、お使いの Raspberry Pi に合うイメージを選びます。
   * **Ubuntu**: **Other general-purpose OS → Ubuntu** を選び、お使いの Raspberry Pi に合うイメージを選びます。

   .. image:: img/imager_os.png
      :width: 90%

   .. tip::

      ボードによって選べる OS は異なります。目的の版がない場合は :``/compatible_os`` の検証済みの組み合わせを確認してください。迷ったら Raspberry Pi OS を選べば、すべての対応モデルで動作します。

#. **Choose Storage** で microSD カードを選びます。

   .. image:: img/imager_storage.png
      :width: 90%

#. **Next** をクリックします。ここで OS のカスタマイズ（次のセクション）を行うか、省略できます。

   .. note::

      * モニター、キーボード、マウスを Raspberry Pi に直接接続する場合は **SKIP CUSTOMISATION** を選んでもかまいません。
      * Wi-Fi 経由で *ヘッドレス* （遠隔操作）で使う場合は、カスタマイズを必ず設定してください。設定しないと後からリモートログインできません。

   .. image:: img/imager_custom_skip.png
      :width: 90%

-------------------

.. _imager_custom:

3. OS のカスタマイズ設定
------------------------------------------

.. tip::

   ホスト名、ユーザー名、パスワードを入力したら、必ず控えておいてください。後で Raspberry Pi にログインするときに必要です。この手順を省略した場合は、初回起動時に Raspberry Pi OS がユーザー作成を求めます。

#. **ホスト名の設定**

   * Raspberry Pi に分かりやすい一意の名前を付けます（例: ``my-pi`` ）。
   * 後から ``ホスト名.local`` （例: ``my-pi.local`` ）でアクセスできます。

   .. image:: img/imager_custom_hostname.png
      :width: 90%

#. **地域の設定**

   * 国を選ぶと、タイムゾーンとキーボードレイアウトが自動で設定されます。
   * 必要に応じて調整し、**Next** をクリックします。

   .. image:: img/imager_custom_local.png
      :width: 90%

#. **ユーザー名とパスワードの設定**

   Raspberry Pi にログインするためのアカウントを作成します。

   .. image:: img/imager_custom_user.png
      :width: 90%

#. **Wi-Fi の設定**

   * Wi-Fi の **SSID** （ネットワーク名）と **パスワード** を入力します。
   * 初回起動時に自動でこのネットワークに接続します。

   .. image:: img/imager_custom_wifi.png
      :width: 90%

#. **SSH を有効にする（任意・推奨）**

   * SSH を有効にすると、モニターなしでパソコンからログインできます。
   * ユーザー名とパスワード、または SSH キーでログインできます。

   .. image:: img/imager_custom_ssh.png
      :width: 90%

#. **Raspberry Pi Connect を有効にする（任意）**

   Raspberry Pi Connect を使うと、Web ブラウザーで Raspberry Pi のデスクトップを開けます。

   * **Raspberry Pi Connect** をオンにして **OPEN RASPBERRY PI CONNECT** をクリックします。

     .. image:: img/imager_custom_connect.png
        :width: 90%

   * ブラウザーで Raspberry Pi Connect のサイトが開きます。Raspberry Pi ID アカウントでログインするか、新規登録します。

     .. image:: img/imager_custom_open.png
        :width: 90%

   * **New auth key** のページで、1 回限り有効な認証キーを作成します。

     * Raspberry Pi ID アカウントが組織に属していない場合は **Create auth key and launch Raspberry Pi Imager** を選びます。
     * 組織に属している場合は、いずれかを選んでからキーを作成します。
     * キーの有効期限が切れる前に、Raspberry Pi の電源を入れてインターネットに接続してください。

     .. image:: img/imager_custom_authkey.png
        :width: 90%

   * ブラウザーから Imager を開くか確認されたら、許可します。

     * Imager が Raspberry Pi Connect タブで開き、認証トークンが表示されます。
     * トークンが自動で入らない場合は、Raspberry Pi Connect のページの **Having trouble?** を開き、トークンをコピーして Imager に貼り付けます。

     .. image:: img/imager_custom_connect_token.png
        :width: 90%

-------------------

4. OS イメージを書き込む
-----------------------------

#. 設定を確認して **WRITE** をクリックします。

   .. image:: img/imager_writing.png
      :width: 90%

#. カードに既にデータがある場合、すべて消去される旨の警告が表示されます。正しいドライブを選んだことを確認し、**I UNDERSTAND, ERASE AND WRITE** をクリックします。

   .. image:: img/imager_erase.png
      :width: 90%

#. 書き込みと検証が終わるまで待ちます。**Write complete!** と表示され、カードは自動で取り出し可能になります。

   .. image:: img/imager_finish.png
      :width: 90%

#. カードを抜いて Raspberry Pi の底面のスロットに差し込み、電源を接続します。

   .. image:: img/os_sd_to_pi.jpg
      :width: 70%

   .. tip::

      初回起動には数分かかり、途中で 1〜2 回自動的に再起動することがあります。これは正常な動作です。電源を抜かないでください。
