.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

Compatible Systems and Raspberry Pi Boards
===============================================

The 3.5'' IPS screen is driven by SunFounder's unified driver (currently **v1.0.10**). The driver adapts itself to the operating system and kernel it finds, so the same install command works on Raspberry Pi OS, Ubuntu, and Kali Linux.

.. note::

   * The driver installation needs network access on the Raspberry Pi.
   * Only the systems listed below have been verified. With other versions the screen may not work, or touch and rotation may behave differently.
   * Systems not listed here (for example RetroPie) are not supported targets of the current driver.

Supported Boards
----------------

.. list-table::
   :header-rows: 1
   :widths: 35 15 50

   * - Board
     - Support
     - Notes
   * - Raspberry Pi 5
     - ✔
     - Recommended
   * - Raspberry Pi 4 Model B
     - ✔
     - Recommended
   * - Raspberry Pi 3B / 3B+
     - ✔
     - Verified with Raspberry Pi OS Bookworm
   * - Raspberry Pi Zero 2 W
     - ✔
     - Verified with Raspberry Pi OS Trixie; a 40-pin header has to be soldered onto the board
   * - Raspberry Pi Zero (original) / Pi 1 / Pi 2
     - ✘
     - Not officially supported

Verified Systems
----------------

.. list-table::
   :header-rows: 1
   :widths: 30 18 18 34

   * - Operating System
     - Kernel
     - Verified On
     - Notes
   * - Raspberry Pi OS Bookworm 64-bit (Debian 12)
     - 6.12.109
     - Pi 4 / Pi 3
     - Verified
   * - Raspberry Pi OS Trixie 64-bit (Debian 13)
     - 6.18.50
     - Pi Zero 2 W
     - Verified
   * - Raspberry Pi OS Trixie Lite (no desktop)
     - 6.18.50
     - —
     - Verified; console output only, rotation is set in ``config.txt``
   * - Kali Linux 2026.3 (X11 desktop)
     - 6.12.34
     - —
     - Verified; fbdev single-screen mode
   * - Ubuntu 26.10 for Raspberry Pi
     - 7.3.0-1003-raspi
     - —
     - Supported since driver v1.0.8

Next Steps
----------

* Prepare the hardware: :doc:`get_started/need_components`
* Install the system: :doc:`get_started/install_os`
* Install the driver: :ref:`install_driver`
