.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver:

3. Install the Driver
=============================================

The 3.5'' IPS screen is driven by SunFounder's unified driver. A single install script detects your operating system and kernel, downloads the matching driver, installs the helper tools, and writes the configuration for you. The driver also ships the ``sf-tft`` command, which handles touch calibration, screen rotation, self-check, and uninstall.

The same command is used on **Raspberry Pi OS**, **Ubuntu**, and **Kali Linux**. Pick the page that matches the system running on your Raspberry Pi:

* :ref:`install_driver_rpios` — Raspberry Pi OS (desktop or Lite)
* :ref:`install_driver_ubuntu` — Ubuntu for Raspberry Pi
* :ref:`install_driver_kali` — Kali Linux

.. note::

   * The Raspberry Pi needs network access during installation.
   * ``curl`` must be available. Raspberry Pi OS includes it; on Ubuntu and Kali minimal images install it first (see the steps below).
   * Supported models and verified systems are listed in :doc:`/compatible_os`.

Before You Start
----------------

#. Power off the Raspberry Pi.
#. Plug the screen onto the 40-pin GPIO header and press it down until it is fully seated.
#. Power the Raspberry Pi back on and boot into the system.

Install with One Command
------------------------

#. Open a terminal on the Raspberry Pi (or connect over SSH).

#. Make sure ``curl`` is installed:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Run the install command:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. The script identifies the system and kernel, downloads the matching driver, installs ``git`` and the helper tools, and writes the configuration. No input is needed while it runs.

#. At the end the script asks whether to reboot. Type ``y`` and press Enter; the Raspberry Pi restarts automatically.

#. After the reboot the screen lights up. The first time you enter the desktop, the touch calibration window opens automatically — see :ref:`touch_calibration`.

What the Script Changes
-----------------------

* Installs the display kernel driver and the device tree overlay (``dtoverlay=sunfounder-tft35ips``).
* Writes the display and touch settings into ``/boot/firmware/config.txt``.
* Installs the ``sf-tft`` command, which provides ``calibrate``, ``cali-test``, ``doctor``, ``touch-map``, and ``uninstall``.

Self-Check
----------

If the screen stays dark, shows an odd image, or touch does not work, run the self-check first:

.. code-block:: bash

   sudo sf-tft doctor

It walks through the configuration file, the driver module, the display output, the resolution, the touch device, the calibration state, and the system log. Every item that passes is marked ``[ OK ]``; when an item reports ``[WARN]`` or ``[FAIL]``, follow the hint printed right after it.

Uninstall
---------

To remove the driver and return the system to its previous state:

.. code-block:: bash

   sudo sf-tft uninstall

Then reboot. The driver, the overlay, the tools, and the configuration entries are removed, and the system boots on HDMI again.

.. toctree::
    :maxdepth: 1

    install_driver_rpios
    install_driver_ubuntu
    install_driver_kali
    touch_calibration
    screen_rotation
