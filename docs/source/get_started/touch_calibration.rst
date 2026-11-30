.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _touch_calibration:

Touch-Kalibrierung
===============================================

Der Bildschirm verwendet ein resistives Touchpanel, daher ist beim ersten Einsatz eine einmalige Kalibrierung nötig. Nach der Treiberinstallation öffnet sich das Kalibrierfenster automatisch, sobald Sie das erste Mal den Desktop betreten. Sie können es jederzeit auch selbst aufrufen:

.. code-block:: bash

   sudo sf-tft calibrate

Touch kalibrieren
-----------------

#. Auf dem Bildschirm erscheinen vier Kreuze. Tippen Sie auf das **gelbe** Kreuz – das hervorgehobene – und zwar zuerst oben links, dann oben rechts, unten links und unten rechts. Jeden Punkt genau einmal antippen.

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

#. Jede Berührung färbt das Kreuz grün und schickt einen Ring nach außen; der Fortschrittsbalken oben rückt um einen Schritt weiter.

#. Nach dem vierten Punkt erscheint ``SAVING...``. War das Speichern erfolgreich, öffnet sich automatisch der Touch-Test.

#. Wischen Sie mit dem Finger über die Testfläche: Ein regenbogenfarbener Strich folgt dem Finger und verschwindet nach einigen Sekunden Punkt für Punkt – so sehen Sie, wie genau der Touch folgt. Unten befinden sich die Schaltflächen **Recalibrate** und **Done**.

   .. image:: img/tft_calibration_test.png
      :width: 70%
      :align: center

#. Tippen Sie auf **Done**, um das Fenster zu schließen. Der Touch ist einsatzbereit.

Touch testen, ohne neu zu kalibrieren
-------------------------------------

Wenn Sie nur prüfen möchten, ob der Touch Ihrem Finger folgt, führen Sie aus:

.. code-block:: bash

   sudo sf-tft cali-test

Der Testbildschirm öffnet sich direkt; tippen Sie dort auf **Recalibrate**, wenn Sie doch neu kalibrieren möchten.

.. note::

   * Kalibrieren Sie in der Ausrichtung, in der Sie den Bildschirm verwenden. Wenn Sie den Bildschirm später drehen (siehe :ref:`screen_rotation`), werden die Touch-Koordinaten mitgedreht; kalibrieren Sie einmal neu, falls der Zeiger vom Finger abweicht.
   * Die Kalibrierwerte speichert der Treiber, sie überstehen also einen Neustart. Beim ``sudo sf-tft uninstall`` werden sie entfernt.
