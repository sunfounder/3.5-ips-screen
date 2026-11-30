.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

Kompatible Systeme und Raspberry-Pi-Boards
===============================================

Der 3,5''-Bildschirm wird vom einheitlichen SunFounder-Treiber (aktuell **v1.0.10**) angesprochen. Der Treiber passt sich an das Betriebssystem und den Kernel an, daher genügt derselbe Installationsbefehl für Raspberry Pi OS, Ubuntu und Kali Linux.

.. note::

   * Für die Treiberinstallation ist am Raspberry Pi eine Netzwerkverbindung nötig.
   * Nur die unten aufgeführten Systeme sind geprüft. Bei anderen Versionen funktioniert der Bildschirm möglicherweise nicht, oder Touch und Rotation verhalten sich anders.
   * Nicht aufgeführte Systeme (zum Beispiel RetroPie) werden vom aktuellen Treiber nicht unterstützt.

Unterstützte Boards
-------------------

.. list-table::
   :header-rows: 1
   :widths: 35 15 50

   * - Board
     - Support
     - Hinweise
   * - Raspberry Pi 5
     - ✔
     - Empfohlen
   * - Raspberry Pi 4 Model B
     - ✔
     - Empfohlen
   * - Raspberry Pi 3B / 3B+
     - ✔
     - Geprüft mit Raspberry Pi OS Bookworm
   * - Raspberry Pi Zero 2 W
     - ✔
     - Geprüft mit Raspberry Pi OS Trixie; eine 40-polige Stiftleiste muss aufgelötet werden
   * - Raspberry Pi Zero (Original) / Pi 1 / Pi 2
     - ✘
     - Nicht offiziell unterstützt

Geprüfte Systeme
----------------

.. list-table::
   :header-rows: 1
   :widths: 30 18 18 34

   * - Betriebssystem
     - Kernel
     - Geprüft auf
     - Hinweise
   * - Raspberry Pi OS Bookworm 64-bit (Debian 12)
     - 6.12.109
     - Pi 4 / Pi 3
     - Geprüft
   * - Raspberry Pi OS Trixie 64-bit (Debian 13)
     - 6.18.50
     - Pi Zero 2 W
     - Geprüft
   * - Raspberry Pi OS Trixie Lite (ohne Desktop)
     - 6.18.50
     - —
     - Geprüft; nur Konsolenausgabe, Rotation wird in ``config.txt`` gesetzt
   * - Kali Linux 2026.3 (X11-Desktop)
     - 6.12.34
     - —
     - Geprüft; fbdev-Einzelbildschirmmodus
   * - Ubuntu 26.10 for Raspberry Pi
     - 7.3.0-1003-raspi
     - —
     - Unterstützt seit Treiber v1.0.8

Nächste Schritte
----------------

* Hardware vorbereiten: :doc:`get_started/need_components`
* System installieren: :doc:`get_started/install_os`
* Treiber installieren: :ref:`install_driver`
