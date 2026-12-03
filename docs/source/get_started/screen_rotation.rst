.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _screen_rotation:

5. Screen Rotation
===============================================

The screen leaves the factory in the **180°** orientation — the landscape 480×320 you see in the pictures.

There are two ways to rotate it:

* **In the desktop** (recommended): no configuration file and no reboot.
* **In the driver**: only for the Lite image (no desktop), or when the screen has to be in portrait already at boot.

Rotate in the Desktop (Recommended)
-----------------------------------

**Raspberry Pi OS (Wayland)**

#. Open the Raspberry Pi menu and choose **Preferences → Screen Configuration**, then set the orientation of the touchscreen output.

#. Or run this command in a terminal:

   .. code-block:: bash

      wlr-randr --output SPI-1 --transform 90

   Replace ``90`` with ``normal`` (no rotation), ``180``, or ``270``. Use
   ``normal`` for the upright landscape orientation: the tool does not accept
   ``0`` and answers ``invalid transform: 0``.

   .. note::

      ``SPI-1`` is the output name on a standard setup. If the command complains about an unknown output, run ``wlr-randr`` on its own, look for the name that starts with ``SPI``, and use that name instead.

#. To keep the orientation after every boot, add the command to the desktop autostart file:

   .. code-block:: bash

      echo "wlr-randr --output SPI-1 --transform 90" >> ~/.config/labwc/autostart

**Ubuntu**

Open **Settings → Displays → Orientation** and choose the direction you want.

.. warning::

   The 3.5-inch screen is small. After you rotate it, the Settings window may be larger than the screen, so you cannot reach the **Apply** button — and then you cannot rotate it back from the desktop either.

   If that happens, set the orientation in the driver instead (see the next section) and reboot.

**Kali (X11)**

On Kali the screen is driven by the ``fbdev`` driver, and that output has no
rotation support: ``xrandr --rotate`` answers ``output default cannot use
rotation``. Rotate it in the driver instead (see the next section).

For reference, on an X11 desktop that drives the screen through the
modesetting driver, the command is:

.. code-block:: bash

   xrandr                                  # list the output names
   xrandr --output HDMI-1 --rotate left    # HDMI-1 is an example name

The rotation can be ``normal``, ``left``, ``right``, or ``inverted``.

Rotate in the Driver (Lite Image or Portrait at Boot)
-----------------------------------------------------

#. Open ``/boot/firmware/config.txt`` in an editor:

   .. code-block:: bash

      sudo nano /boot/firmware/config.txt

#. Find the overlay line of the screen and change its ``rotate`` value:

   .. code-block:: text

      dtoverlay=sunfounder-tft35ips,rotate=90

#. Save the file (``Ctrl + O``, then ``Enter``) and exit the editor (``Ctrl + X``), then reboot.

Available values:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Value
     - Orientation
   * - 0
     - Same direction as the pin header (no rotation)
   * - 90
     - 90° clockwise
   * - 180
     - Default value, the factory orientation of this screen
   * - 270
     - 270° clockwise

.. note::

   * The overlay value sets the orientation at boot. A rotation done later in the desktop overrides it until the next reboot.
   * After rotating the screen, calibrate the touch once more if the pointer does not follow your pen — see :ref:`touch_calibration`.
