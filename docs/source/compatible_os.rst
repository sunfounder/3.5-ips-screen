.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message


.. _compatible_os:

Compatible Systems and Raspberry Pi Boards
===============================================

The 3.5'' IPS screen is driven by SunFounder's unified driver (currently **v1.0.10**). The driver detects the system and kernel it runs on, so the same install command works on every supported combination.

We tested the 64-bit images of Raspberry Pi OS Trixie, Raspberry Pi OS Bookworm, Kali Linux 2026.3, and Ubuntu 26.10 on Raspberry Pi 5, 4 Model B, 3B / 3B+, and Zero 2 W. **All of these combinations work:**

.. list-table::
   :header-rows: 1
   :widths: 30 16 16 16 16

   * - Operating System (64-bit)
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
   * - Kali Linux 2026.3 (X11 desktop)
     - ✔
     - ✔
     - ✔
     - ✔
   * - Ubuntu 26.10
     - ✔
     - ✔
     - ✔
     - ✔

.. note::

   * Use the **64-bit** images. The 32-bit images are not supported.
   * On the **Zero 2 W** a 40-pin header has to be soldered onto the board first.
   * On **Kali** the driver uses the fbdev single-screen mode, so the screen and an HDMI monitor cannot be used at the same time.
   * **Trixie Lite** has no desktop: the screen shows the console, and the orientation is set in ``config.txt`` (see :ref:`screen_rotation`).
   * Other systems — for example RetroPie — and other versions are not supported.
   * The Raspberry Pi needs internet access while the driver is installed.

Which One Should I Choose?
--------------------------

* **First time with a Raspberry Pi?** Use **Raspberry Pi OS Trixie Desktop (64-bit)**. Everything in this guide is written with that system in mind.
* **Need a very light system without a desktop?** Use **Trixie Lite**. The screen then shows the console.
* **Ubuntu or Kali user?** Both work. On Kali, keep in mind that only one screen can be used at a time.

Next Steps
----------

* Prepare the hardware: :doc:`get_started/need_components`
* Install the system: :doc:`get_started/install_os`
* Install the driver: :ref:`install_driver`
