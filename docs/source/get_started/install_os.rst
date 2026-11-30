.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_os:

2. Installation des Betriebssystems
===========================================

In diesem Abschnitt wird erläutert, wie Sie ein kompatibles Betriebssystem auf Ihrem Raspberry Pi installieren.  
Je nach Raspberry-Pi-Modell und Anwendungsfall werden unterschiedliche Systeme unterstützt.

.. note::

    Der einheitliche Treiber (v1.0.10) unterstützt Raspberry Pi 5, 4B, 3B / 3B+ und Zero 2 W. Unterstützt und geprüft sind:

    * Für **Raspberry Pi OS**:

      - Trixie Desktop (64-bit), Kernel 6.18.50
      - Trixie Lite (64-bit, ohne Desktop), Kernel 6.18.50
      - Bookworm Desktop (64-bit), Kernel 6.12.109

    * Für **Ubuntu**:

      - Ubuntu 26.10 for Raspberry Pi, Kernel 7.3.0-1003-raspi (unterstützt seit Treiber v1.0.8)

    * Für **Kali Linux**:

      - Kali Linux 2026.3 (X11-Desktop), Kernel 6.12.34

    RetroPie wird vom aktuellen Treiber nicht unterstützt. Die vollständige Kompatibilitätsmatrix finden Sie unter :doc:`/compatible_os`.

.. toctree::
    :maxdepth: 1

    install_rpi_os
    install_other_os
