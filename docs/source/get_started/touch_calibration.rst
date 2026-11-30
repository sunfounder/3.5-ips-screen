.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _touch_calibration:

Touch Calibration
===============================================

The screen uses a resistive touch panel, so the first use needs a one-time calibration. The calibration window opens by itself the first time you enter the desktop after installing the driver. You can also open it at any time:

.. code-block:: bash

   sudo sf-tft calibrate

Calibrate the Touch
-------------------

#. Four crosses appear on the screen. Tap the **yellow** cross — the highlighted one — starting at the top-left, then top-right, bottom-left, and bottom-right. Tap each point once.

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

#. Every tap turns that cross green and sends out a ring, and the progress bar at the top advances by one step.

#. After the fourth point ``SAVING...`` is shown. When saving succeeds, the touch test screen opens automatically.

#. Drag your finger across the test screen: a rainbow trail follows the pointer and fades away point by point after a few seconds, which shows how closely the touch tracks your finger. The buttons at the bottom are **Recalibrate** and **Done**.

   .. image:: img/tft_calibration_test.png
      :width: 70%
      :align: center

#. Tap **Done** to close the window. Touch is ready to use.

Test the Touch Without Recalibrating
------------------------------------

If you only want to check whether the touch is following your finger, run:

.. code-block:: bash

   sudo sf-tft cali-test

The test screen opens directly; tap **Recalibrate** there if you decide to calibrate again.

.. note::

   * Calibrate in the orientation you are going to use. If you later rotate the screen (see :ref:`screen_rotation`), the touch coordinates are rotated with it; recalibrate once if the pointer drifts away from your finger.
   * The calibration values are stored by the driver, so they survive a reboot. They are removed when you run ``sudo sf-tft uninstall``.
