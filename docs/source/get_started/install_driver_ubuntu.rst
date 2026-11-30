.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver_ubuntu:

Install the Driver on Ubuntu
===============================================

This section guides you through installing the 3.5'' IPS screen driver on **Ubuntu for Raspberry Pi**.  
The driver supports Ubuntu 26.10 for Raspberry Pi (kernel 7.3.0-1003-raspi); the same script that is used on Raspberry Pi OS is used here as well.

Install the Driver (Important)
--------------------------------------------------

#. Connect your Raspberry Pi to a monitor and power it on. Make sure an Ethernet cable is connected for network access.

   .. image:: img/connect_all_ubuntu.jpg
      :width: 90%

#. Follow the on-screen instructions to complete the initial setup, including language, keyboard layout, region, username, and password.

#. After setup is complete, log in using your username and password, then open the **Terminal**.

#. Install ``curl``, which Ubuntu images usually do not include:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Run the install command:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. The script identifies the system and kernel, downloads the matching driver, installs ``git`` and the helper tools, and writes the configuration. No input is needed while it runs.

#. At the end it asks whether to reboot — type ``y`` and press Enter. The Raspberry Pi restarts automatically.

#. After the reboot the Ubuntu desktop is shown on the 3.5'' IPS screen, and the touch calibration window opens the first time you enter the desktop. Follow :ref:`touch_calibration`.

Touch Input on the Wrong Screen
-------------------------------

GNOME on Ubuntu can deliver touch events to a different display than the one you are touching. Bind the touch device to the 3.5'' screen explicitly:

.. code-block:: bash

   sudo sf-tft touch-map

Run it once; the mapping is kept across reboots.

What to Do Next
---------------

* Recalibrate the touch: :ref:`touch_calibration`.
* Rotate the screen: :ref:`screen_rotation`.
* Check everything at once: ``sudo sf-tft doctor``.
