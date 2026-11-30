.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _screen_rotation:

Screen Rotation
===============================================

The screen leaves the factory in the **180°** orientation, which is the landscape 480×320 you see in the pictures. 

Whenever possible, rotate the screen inside the system: no configuration file and no reboot are needed. Only on the Lite image (no desktop), or when the screen has to be in portrait already at boot, is the driver-side parameter used.

Rotate in the Desktop (Recommended)
-----------------------------------

**Wayland** (the default Raspberry Pi OS desktop):

* Open **Screen Configuration** in the desktop settings and change the orientation of the touchscreen output, or run:

  .. code-block:: bash

     wlr-randr --output SPI-1 --transform 90

  Replace ``90`` with ``0``, ``180``, or ``270`` to get the direction you want. The output name ``SPI-1`` can be read from the ``wlr-randr`` output if your system names it differently.

* To keep the orientation after every boot, add the command to the desktop autostart file:

  .. code-block:: bash

     echo "wlr-randr --output SPI-1 --transform 90" >> ~/.config/labwc/autostart

**X11** (such as Kali):

.. code-block:: bash

   xrandr --output <output name> --rotate left

Use ``xrandr`` without arguments to list the output names, and replace ``left`` with ``normal``, ``right``, or ``inverted``.

Rotate in the Driver (Lite Image or Portrait at Boot)
-----------------------------------------------------

#. Open ``/boot/firmware/config.txt`` with an editor:

   .. code-block:: bash

      sudo nano /boot/firmware/config.txt

#. Find the overlay line of the screen and change its ``rotate`` value:

   .. code-block:: text

      dtoverlay=sunfounder-tft35ips,rotate=90

#. Save the file and reboot for the change to take effect.

Available values:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Value
     - Orientation
   * - 0
     - Same direction as the pin header (normal orientation)
   * - 90
     - 90° clockwise
   * - 180
     - Default value, the factory orientation of this screen
   * - 270
     - 270° clockwise

.. note::

   * The overlay value defines the orientation at boot. A rotation done later in the desktop overrides it until the next reboot.
   * After rotating the screen, recalibrate the touch once if the pointer does not follow your finger — see :ref:`touch_calibration`.
