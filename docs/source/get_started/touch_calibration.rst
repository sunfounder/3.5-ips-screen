.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _touch_calibration:

4. Touch Calibration
===============================================

The touch panel is **resistive**, so it first has to learn where your taps land. This calibration is done once, right after the driver is installed, and the result is kept for the following boots.

The calibration window opens automatically the first time you enter the desktop after installing the driver. You can also open it at any time:

.. code-block:: bash

   sudo sf-tft calibrate

Calibrate the Touch
-------------------

#. Four crosses appear on the screen. Tap the **yellow** cross — the highlighted one — starting at the top-left, then top-right, bottom-left, and bottom-right. Tap each point once.

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

#. Every tap turns that cross green and sends out a ring, and the progress bar at the top moves one step forward.

#. After the fourth point ``SAVING...`` is shown. When saving succeeds, the touch test screen opens automatically.

#. Draw anything on the test screen with the included touch pen (your fingertip works too). A rainbow-coloured trail follows the pen tip and fades away after a few seconds, so you can see how closely the touch follows your pen. The buttons at the bottom are **Recalibrate** and **Done**.

   .. image:: img/tft_calibration_test.png
      :width: 70%
      :align: center

#. Tap **Done** to close the window. The touch is ready to use.

.. tip::

   If the calibration window does not open after the reboot, run ``sudo sf-tft calibrate`` in a terminal.

Test the Touch Without Recalibrating
------------------------------------

If you only want to check whether the touch follows your pen, run:

.. code-block:: bash

   sudo sf-tft cali-test

The test screen opens directly. Tap **Recalibrate** there if you decide to calibrate again.

.. note::

   * Calibrate in the orientation you are going to use. If you rotate the screen later (see :ref:`screen_rotation`), the touch coordinates rotate with it; calibrate once more if the pointer drifts away from your pen.
   * The calibration values are stored by the driver, so they survive a reboot. They are removed when you run ``sudo sf-tft uninstall``.
