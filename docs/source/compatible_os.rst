.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

Compatible Systems and Raspberry Pi Boards
===============================================

The 3.5'' IPS screen is driven by SunFounder's unified driver (currently **v1.0.10**). The driver detects the operating system and kernel it runs on, so the same install command works on Raspberry Pi OS, Ubuntu, and Kali Linux.

.. note::

   * The Raspberry Pi needs internet access while the driver is installed.
   * Only the boards and systems below have been tested. With other versions the screen may not work, or the touch and rotation may behave differently.
   * Systems that are not listed — for example RetroPie — are not supported by the current driver.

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
     - Tested with Raspberry Pi OS Bookworm
   * - Raspberry Pi Zero 2 W
     - ✔
     - Tested with Raspberry Pi OS Trixie; a 40-pin header has to be soldered onto the board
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
     - Tested On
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

Which One Should I Choose?
--------------------------

* **First time with a Raspberry Pi?** Use **Raspberry Pi OS (Trixie Desktop, 64-bit)**. Everything in this guide is written with that system in mind.
* **Need a very light system without a desktop?** Use **Trixie Lite**. The screen then shows the console, and the orientation is set in ``config.txt`` (see :ref:`screen_rotation`).
* **Ubuntu or Kali user?** Both work, but only the versions listed above. On Kali the driver uses the fbdev single-screen mode, so the screen and an HDMI monitor cannot be used at the same time.

Next Steps
----------

* Prepare the hardware: :doc:`get_started/need_components`
* Install the system: :doc:`get_started/install_os`
* Install the driver: :ref:`install_driver`
