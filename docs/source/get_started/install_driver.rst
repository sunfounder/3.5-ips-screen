.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver:

3. Install the Driver
=============================================

The screen needs a driver before it can show anything. SunFounder provides one installer that works on **Raspberry Pi OS**, **Ubuntu**, and **Kali Linux**: it detects your system and kernel, downloads the matching driver, installs it, and writes the configuration. It also adds a small tool called ``sf-tft``, which you can use later for touch calibration, rotation, self-check, and uninstall.

Before You Start
----------------

#. Power off the Raspberry Pi.
#. Plug the screen onto the 40-pin GPIO header and press it down until it is fully seated.
#. Power the Raspberry Pi back on and boot into **Raspberry Pi OS**, **Ubuntu**, or **Kali Linux**.

The Raspberry Pi must be connected to the internet while you install, because the installer downloads the driver.

Install the Driver
------------------

#. Open a **terminal** on the Raspberry Pi (or connect to it over SSH).

   .. tip::

      On the Raspberry Pi OS desktop, click the terminal icon in the taskbar, or press **Ctrl + Alt + T**.

#. Check that ``curl`` is available. Raspberry Pi OS includes it; on Ubuntu and Kali you may have to install it first:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Run the install command. Copy the whole line, paste it into the terminal, and press **Enter**:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. Wait until the script finishes. It detects your system and kernel, downloads the matching driver, and writes the configuration. You do not need to type anything while it runs.

#. At the end the script asks whether to reboot. Type ``y`` and press **Enter**; the Raspberry Pi restarts by itself.

#. After the reboot the desktop appears on the 3.5'' screen, and the touch calibration window opens automatically:

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

   Follow :ref:`touch_calibration` to complete it — then the screen is ready to use.

.. note::

   * On Raspberry Pi OS the desktop runs on Wayland, so the 3.5'' screen works as a second display output and the HDMI monitor can stay connected.
   * On the **Trixie Lite** image there is no desktop: the console is shown on the screen, and the orientation is set with the overlay parameter described in :ref:`screen_rotation`.

What the Installer Changes
--------------------------

For reference, the installer:

* installs the display driver and the device tree overlay (``dtoverlay=sunfounder-tft35ips``);
* writes the display and touch settings into ``/boot/firmware/config.txt``;
* installs the ``sf-tft`` command, which provides ``calibrate``, ``cali-test``, ``doctor``, ``touch-map``, and ``uninstall``.

Self-Check
----------

If the screen stays dark, shows an odd image, or the touch does not work, run the self-check first:

.. code-block:: bash

   sudo sf-tft doctor

It checks the configuration file, the driver module, the display output, the resolution, the touch device, the calibration state, and the system log, one item at a time. Every item that passes is marked ``[ OK ]``. When an item reports ``[WARN]`` or ``[FAIL]``, follow the hint printed right after it.

Uninstall
---------

To remove the driver and return the system to its previous state:

.. code-block:: bash

   sudo sf-tft uninstall

Then reboot. The driver, the overlay, the tools, and the configuration entries are removed, and the system boots on HDMI again.
