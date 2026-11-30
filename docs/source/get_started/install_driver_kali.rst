.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver_kali:

Install the Driver on Kali Linux
===============================================

This section guides you through installing the 3.5'' IPS screen driver on **Kali Linux**.  
Kali Linux 2026.3 for Raspberry Pi (X11 desktop, kernel 6.12.34) has been verified with this driver.

.. note::

   Kali runs on X11, where the driver uses the **fbdev single-screen** mode: the 3.5'' screen and an HDMI monitor cannot be used at the same time. Disconnect the HDMI monitor after the installation.

Install the Driver (Important)
--------------------------------------------------

#. Connect your Raspberry Pi to a monitor and power it on. Make sure an Ethernet cable is connected for network access.

   .. image:: img/connect_all_kali.jpg
      :width: 90%

#. Log in using the default Kali credentials:

   * Username: ``kali``
   * Password: ``kali``

   After logging in, open the **Terminal**.

#. Make sure ``curl`` is available; if the command is missing, install it first:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Run the install command:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. The script identifies the system and kernel, downloads the matching driver, and writes the configuration. At the end it asks whether to reboot — type ``y`` and press Enter.

#. After the reboot the Kali desktop is shown on the 3.5'' IPS screen. The first time you enter the desktop the touch calibration window opens; follow :ref:`touch_calibration`.

Rotate the Screen
-----------------

On X11 the rotation is done with ``xrandr``. See :ref:`screen_rotation` for the command and for the driver-side parameter you can use when the screen should already be rotated at boot.

What to Do Next
---------------

* Recalibrate the touch: :ref:`touch_calibration`.
* Check everything at once: ``sudo sf-tft doctor``.
