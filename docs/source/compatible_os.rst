.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

Kompatible Systeme und Raspberry-Pi-Boards
===============================================

Der 3,5''-Bildschirm wird vom einheitlichen SunFounder-Treiber (aktuell **v1.0.10**) angesprochen. Der Treiber erkennt Betriebssystem und Kernel selbst, daher funktioniert derselbe Installationsbefehl auf jeder unterstützten Kombination.

Das sind die Ergebnisse unserer Tests mit den 64-Bit-Images:

.. list-table::
   :header-rows: 1
   :widths: 30 16 16 16 16

   * - Betriebssystem (64 Bit)
     - Pi 5
     - Pi 4B
     - Pi 3B / 3B+
     - Zero 2 W
   * - Raspberry Pi OS Trixie (Desktop / Lite)
     - ✔
     - ✔
     - ✔
     - ✔
   * - Raspberry Pi OS Bookworm (Desktop)
     - ✔
     - ✔
     - ✔
     - ✔
   * - Kali Linux 2026.3 (X11-Desktop)
     - ✔
     - ✔
     - ✔
     - ✘
   * - Ubuntu 26.10 (Desktop)
     - ✔
     - ✔
     - ✘
     - ✘

.. note::

   * Andere Systeme und Versionen wurden nicht getestet. Funktioniert der Bildschirm bei Ihnen nicht, senden Sie uns System- und Kernelversion – siehe :doc:`/faq`.
   * Der Raspberry Pi benötigt während der Treiberinstallation eine Netzwerkverbindung.

Welches System soll ich nehmen?
-------------------------------

* **Zum ersten Mal mit dem Raspberry Pi?** Nehmen Sie **Raspberry Pi OS Trixie Desktop (64 Bit)**. Die ganze Anleitung ist auf dieses System abgestimmt.
* **Sie brauchen ein sehr schlankes System ohne Desktop?** Nehmen Sie **Trixie Lite**. Der Bildschirm zeigt dann die Konsole.
* **Ubuntu- oder Kali-Nutzer?** Ubuntu Desktop läuft auf Raspberry Pi 5 und 4B; Kali auch auf dem 3B / 3B+, aber nicht auf dem Zero 2 W. Unter Kali kann immer nur ein Bildschirm verwendet werden.

Nächste Schritte
----------------

* Hardware vorbereiten: :doc:`/get_started/need_components`
* System installieren: :doc:`/get_started/install_os`
* Treiber installieren: :ref:`install_driver`
