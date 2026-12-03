.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

1. What Else Do You Need?
===============================

Before we start using this screen, let's prepare the essential hardware.

The screen itself plugs straight onto the 40-pin GPIO header, so no cables or soldering are needed for it. A **touch pen** is included in the box for the touch panel.

Required Components
------------------------------

* **Raspberry Pi**

  * **Compatible models**: Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+, and Raspberry Pi Zero 2 W
  * A 40-pin GPIO header is required. The Zero 2 W is usually shipped without one, so it has to be soldered on first.
  * Other models (such as Raspberry Pi Zero, Pi 1, and Pi 2) are not officially supported. See :doc:`/compatible_os`.

  .. image:: img/need_pi.jpg

* **Power Adapter**

  Different Raspberry Pi models require different power supplies.  
  For best stability, it is recommended to use the official power adapter:

  * **Raspberry Pi 5**: **5V 5A USB-C power supply** (Official 27W PSU). A USB-C Power Delivery (PD) charger works too, as long as it provides sufficient current.

  * **Raspberry Pi 4 Model B**: **5V 3A USB-C power supply** (Official 15W PSU). A USB-C PD or QC 2.0 fast charger works too.

  * **Raspberry Pi 3B / 3B+**: **5V 2.5A Micro-USB power supply** (Official 12.5W PSU).

  * **Raspberry Pi Zero 2 W**: **5V 2A Micro-USB power supply**.

  .. image:: img/need_power.png
    :width: 400

* **Micro SD Card**

  The Raspberry Pi does not include built-in storage. It boots and stores all data on a **Micro SD card**.

  .. image:: img/need_sd.jpg
    :width: 200

  * Minimum: **16GB**
  * Recommended: **32GB** or higher for better performance and stability
  * Recommended brands: **SanDisk**, **Samsung**

  .. note::

     Installing the driver changes the boot configuration (``/boot/firmware/config.txt``), the device tree overlay, and loads a kernel driver, so it is best to start from a freshly flashed card. If anything goes wrong you can always revert it later with ``sudo sf-tft uninstall`` and a reboot.

Optional Components
------------------------

Although not strictly required, the following peripherals will significantly improve your setup and debugging experience:

* **Monitor (HDMI or TV)**

  For beginners, we strongly recommend using a display with an HDMI input. This makes it easier to configure the system and run graphical programs.

  .. image:: img/need_screen.png
    :width: 400

* **Micro HDMI Cable**

  * The Raspberry Pi 4B, Raspberry Pi 5, and Zero 2 W require a **Micro HDMI cable** to connect to a display; the Raspberry Pi 3B / 3B+ uses a **standard HDMI cable**.
  * It is recommended to use the **HDMI0 port** on the Raspberry Pi 4B / 5 (the one closest to the USB-C power port).

  .. image:: img/need_hdmi.png
    :width: 400

* **Keyboard & Mouse**

  * These are very useful during the initial OS setup.  
  * You can switch to remote access (SSH/VNC) later, but for beginners, a basic USB or wireless keyboard and mouse are highly recommended.

  .. image:: img/need_keyboard_mouse.png
    :width: 500
