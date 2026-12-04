.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

FAQ
===========================

Which Raspberry Pi models are supported?
-------------------------------------------

Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+, and Raspberry Pi Zero 2 W.  
The tested system and board combinations are in :doc:`/compatible_os`.

How do I open a terminal on the Raspberry Pi?
-----------------------------------------------

* **On the desktop**: click the terminal icon in the taskbar, or press **Ctrl + Alt + T**.
* **Without a monitor**: connect over SSH (see the appendix), then run the commands there.

Everything in this guide is typed into that terminal window. Copy a command, paste it, and press **Enter**.

Can this screen work on Ubuntu and Kali Linux?
-----------------------------------------------------------------

The unified driver supports **Raspberry Pi OS**, **Ubuntu for Raspberry Pi**, and **Kali Linux**.

All tested systems are 64-bit. Raspberry Pi OS (Trixie Desktop / Lite, Bookworm Desktop) works on every supported board. Ubuntu Desktop 26.10 is only available for Raspberry Pi 5 and 4B, and neither Ubuntu nor Kali is available for the Zero 2 W. The full matrix is in :doc:`/compatible_os`.

I use a system that is not listed. Will the screen work?
----------------------------------------------------------------

We have only tested the 64-bit images listed in :doc:`/compatible_os`. Another system or version may work as well, but we cannot promise it.

If the screen does not work on your system, please send us your system and kernel version. Run these two commands in a terminal:

.. code-block:: bash

   cat /etc/os-release
   uname -r

and send us the output:

* ``cat /etc/os-release`` shows the operating system name and version.
* ``uname -r`` shows the kernel version.

With these two lines we can check whether your system is supported, and if it is not, we will try to adapt the driver to it.

Why does my screen stay black or white after powering on?
--------------------------------------------------------------------

* Make sure the screen is fully seated on the 40-pin GPIO header.
* Make sure the install script has been run and the Raspberry Pi has been rebooted afterwards.
* Run the self-check and follow its hints:

  .. code-block:: bash

     sudo sf-tft doctor

How do I troubleshoot installation or runtime problems?
-----------------------------------------------------------

Always start with the self-check:

.. code-block:: bash

   sudo sf-tft doctor

It checks the configuration file, the driver module, the display output, the resolution, the touch device, the calibration state, and the system log one by one, and prints a hint for every item that reports ``[WARN]`` or ``[FAIL]``.

Can I use the 3.5'' IPS screen together with an HDMI monitor?
--------------------------------------------------------------------------------

Yes, under **Wayland** (the default Raspberry Pi OS desktop and Ubuntu): the 3.5'' screen is used as a second display output and both screens can be active at the same time.

On pure **X11** systems (such as Kali) the driver uses the fbdev single-screen mode, so only one display can be used at a time — disconnect the HDMI monitor.

Why is the screen orientation incorrect?
--------------------------------------------------------

The screen leaves the factory in the 180° (landscape) orientation. Rotate it in the desktop settings, with ``wlr-randr`` / ``xrandr``, or with the overlay parameter in ``config.txt``. See :ref:`screen_rotation` for the exact commands and values.

The touch position is not accurate. What should I do?
--------------------------------------------------------

Calibrate the touch panel:

.. code-block:: bash

   sudo sf-tft calibrate

Tap the four yellow crosses one by one (top-left, top-right, bottom-left, bottom-right), then tap **Done** on the test screen. See :ref:`touch_calibration`.

The touch calibration window did not appear. What now?
-------------------------------------------------------

Open it yourself from a terminal:

.. code-block:: bash

   sudo sf-tft calibrate

The window only opens automatically the first time you enter the desktop after installing the driver. If you closed it, or if you installed the driver on a Lite image and then added a desktop later, run the command above once.

In the Ubuntu desktop the touch lands on another screen. What can I do?
-----------------------------------------------------------------------

GNOME can route touch events to a different display. Bind the touch device to the 3.5'' screen once:

.. code-block:: bash

   sudo sf-tft touch-map

The mapping is kept after a reboot, so this only has to be done once.

What if I get ``git not found`` or network errors during installation?
--------------------------------------------------------------------------------------

* Make sure the Raspberry Pi is connected to the internet.
* The install script installs ``git`` automatically, but ``curl`` has to exist beforehand (see :ref:`install_driver`).
* If the network is restricted, run ``sudo apt update`` first and then retry the installation.

How do I uninstall the driver?
-------------------------------------------

.. code-block:: bash

   sudo sf-tft uninstall

Then reboot. The driver, the device tree overlay, the ``sf-tft`` tools, and the configuration entries added by the installer are removed, and the system boots on HDMI again.

Why does the fan keep spinning? Can it be controlled by software?
------------------------------------------------------------------------------------------

The fan header provides constant 5V power and does not support software control.  
The fan will always spin when connected.

What is the operating temperature range?
--------------------------------------------------------

The supported operating temperature is **-20°C to 60°C**.  
Avoid exceeding this range to prevent damage or reduced lifespan.

Remote Access Issues
---------------------

* **ssh: Could not resolve hostname ...**

  * Check that the hostname is correct.
  * If it still fails, use the Raspberry Pi's IP address instead of ``<hostname>.local``.

* **The term 'ssh' is not recognized... (Windows)**

  * OpenSSH is not installed. Install it manually (see :ref:`openssh_powershell`),  
    or use a third-party SSH client (see :ref:`login_windows`).

* **Permission denied (publickey,password)**

  * Make sure you are using the correct username and password configured in Raspberry Pi Imager.

* **Connection refused**

  * Wait 1–2 minutes after powering on.
  * Confirm that SSH is enabled in Raspberry Pi Imager.
