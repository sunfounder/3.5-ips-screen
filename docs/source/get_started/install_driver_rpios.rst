.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver_rpios:

Install the Driver on Raspberry Pi OS
=========================================================

This section explains how to install the 3.5'' IPS screen driver on **Raspberry Pi OS**.  
You can access your Raspberry Pi either with a monitor or via SSH (headless), and then run the install command to enable the screen.

If You Have a Screen
-------------------------

**Required Components**

* Raspberry Pi
* Official Power Supply
* MicroSD Card
* HDMI Cable  
  (For Raspberry Pi 4/5, use **HDMI0**, the port nearest the power connector.)
* Monitor
* Keyboard and Mouse

**Steps**

#. Insert the microSD card into your Raspberry Pi.
#. Connect the keyboard, mouse, and monitor.
#. Power on your Raspberry Pi.
#. After booting, the Raspberry Pi OS desktop will appear. 

   .. image:: img/connect_all_rpios.jpg
      :width: 90%

#. Open a **Terminal** to enter commands.

   .. image:: img/open_terminal.png
      :width: 80%
      :align: center


If You Have No Screen (Headless)
----------------------------------

Without a monitor, you can configure and log in to your Raspberry Pi remotely.  
This is the most convenient method for most users.

**Required Components**

* Raspberry Pi
* Official Power Supply
* MicroSD Card
* A computer on the same network

**Tips**

* Make sure you have completed all settings described in :ref:`imager_custom` when installing the system with Raspberry Pi Imager.
* Ensure that your Raspberry Pi and your computer are on the same local network.
* For best stability, use Ethernet if available.


**Connect via SSH**

#. Open a terminal on your computer (Windows: **PowerShell**; macOS/Linux: **Terminal**) and connect to your Raspberry Pi:

   .. code-block:: bash

      ssh <username>@<hostname>.local
      # Example:
      ssh daisy@pi.local

#. Alternatively, locate your Pi's IP address from your router's DHCP list and connect with:

   .. code-block:: bash

      ssh <username>@<IP address>
      # Example:
      ssh daisy@192.168.1.42

#. On first login, type ``yes`` to confirm the SSH certificate.

#. Enter the password you configured in Raspberry Pi Imager.  
   (Nothing appears while typing—this is normal.)

#. After login, you now have full command-line access.

   .. image:: img/ssh_login.png
      :align: center


--------------------------------------

Graphical Remote Access (Optional)
----------------------------------------

If you prefer a graphical interface:

.. image:: img/desktop_trixie.png
   :align: center

* :ref:`remote_desktop` — Use **VNC** for full desktop access
* |link_rpi_connect| — Use **Raspberry Pi Connect** via browser

--------------------------------------

Install the Driver (Important)
--------------------------------------------------

This is the key step to enable the 3.5'' IPS screen. The same command works on the desktop and the Lite image.

#. Open a terminal (or the SSH session) on the Raspberry Pi.

#. Make sure ``curl`` is available. Raspberry Pi OS normally ships with it; if you are not sure, run:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Run the install command:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. The script detects your system and kernel, downloads the matching driver, and writes the configuration. At the end it asks whether to reboot — type ``y`` and press Enter.

#. After the reboot the desktop appears on the 3.5'' IPS screen:

   .. image:: img/tft_desktop_480x320.png
      :width: 70%
      :align: center

#. The first time you enter the desktop, the touch calibration window opens automatically. Follow :ref:`touch_calibration`, then the screen is ready to use.

.. note::

   * On Raspberry Pi OS the desktop runs on Wayland, so the 3.5'' screen is a second display output and the HDMI monitor can stay connected.
   * On the **Trixie Lite** image there is no desktop: the console is shown on the screen, and the orientation is set with the overlay parameter described in :ref:`screen_rotation`.

What to Do Next
---------------

* Touch does not feel accurate? Recalibrate: :ref:`touch_calibration`.
* Want the screen portrait, or rotated? See :ref:`screen_rotation`.
* Anything looks wrong? Run ``sudo sf-tft doctor`` and follow the hints, or check the :doc:`/faq`.
