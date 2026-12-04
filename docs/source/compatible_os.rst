.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

対応システムと Raspberry Pi ボード
===============================================

3.5'' IPS スクリーンは SunFounder の統合ドライバー（現在 **v1.0.10** ）で動作します。ドライバーが OS とカーネルを判別するため、同じインストールコマンドがすべての対応構成で使えます。

以下は 64 ビットイメージを使ったテスト結果です:

.. list-table::
   :header-rows: 1
   :widths: 30 16 16 16 16

   * - OS（64 ビット）
     - Pi 5
     - Pi 4B
     - Pi 3B / 3B+
     - Zero 2 W
   * - Raspberry Pi OS Trixie（Desktop / Lite）
     - ✔
     - ✔
     - ✔
     - ✔
   * - Raspberry Pi OS Bookworm（Desktop）
     - ✔
     - ✔
     - ✔
     - ✔
   * - Kali Linux 2026.3（X11 デスクトップ）
     - ✔
     - ✔
     - ✔
     - ✘
   * - Ubuntu 26.10（Desktop）
     - ✔
     - ✔
     - ✘
     - ✘

.. note::

   * ここにないシステムやバージョンは未検証です。画面が動作しない場合は、OS とカーネルのバージョンをお知らせください（:``/faq`` 参照）。
   * ドライバーのインストール中は Raspberry Pi をインターネットに接続する必要があります。

どれを選べばよいか
------------------

* **Raspberry Pi が初めての方**: **Raspberry Pi OS Trixie Desktop（64 ビット）** をおすすめします。このマニュアルはこのシステムを前提に書かれています。
* **デスクトップのない軽量なシステムが必要な場合**: **Trixie Lite** を選んでください。画面にはコンソールが表示されます。
* **Ubuntu や Kali をお使いの方**: Ubuntu Desktop は Raspberry Pi 5 と 4B で動作します。Kali は 3B / 3B+ でも動作しますが、Zero 2 W では動作しません。Kali では同時に 1 つの画面しか使えません。

次のステップ
------------

* ハードウェアの準備: :``/get_started/need_components``
* OS のインストール: :``/get_started/install_os``
* ドライバーのインストール: :``install_driver``
