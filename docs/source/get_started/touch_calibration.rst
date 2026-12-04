.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _touch_calibration:

4. Touch kalibrieren
===============================================

Das Touchpanel ist **resistiv** und muss deshalb zuerst lernen, wo Ihre Berührungen ankommen. Diese Kalibrierung machen Sie einmal, direkt nach der Treiberinstallation; das Ergebnis bleibt für die folgenden Starts erhalten.

Das Kalibrierfenster öffnet sich automatisch, sobald Sie nach der Installation das erste Mal den Desktop betreten. Sie können es jederzeit auch selbst aufrufen:

.. code-block:: bash

   sudo sf-tft calibrate

Touch kalibrieren
-----------------

#. Auf dem Bildschirm erscheinen vier Kreuze. Tippen Sie auf das **gelbe** Kreuz – das hervorgehobene – und zwar zuerst oben links, dann oben rechts, unten links und unten rechts. Jeden Punkt genau einmal antippen.

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

#. Jede Berührung färbt das Kreuz grün und schickt einen Ring nach außen; der Fortschrittsbalken oben rückt einen Schritt weiter.

#. Nach dem vierten Punkt erscheint ``SAVING...``. War das Speichern erfolgreich, öffnet sich automatisch der Touch-Test.

#. Zeichnen Sie mit dem beiliegenden Touch-Stift (der Finger geht auch) irgendetwas auf die Testfläche. Ein regenbogenfarbener Strich folgt der Stiftspitze und verschwindet nach einigen Sekunden wieder – so sehen Sie, wie genau der Touch folgt. Unten befinden sich die Schaltflächen **Recalibrate** und **Done**.

   .. image:: img/tft_calibration_test.png
      :width: 70%
      :align: center

#. Tippen Sie auf **Done**, um das Fenster zu schließen. Der Touch ist einsatzbereit.

.. tip::

   Öffnet sich das Kalibrierfenster nach dem Neustart nicht, führen Sie im Terminal ``sudo sf-tft calibrate`` aus.

Touch testen, ohne neu zu kalibrieren
-------------------------------------

Wenn Sie nur prüfen möchten, ob der Touch Ihrem Stift folgt:

.. code-block:: bash

   sudo sf-tft cali-test

Der Testbildschirm öffnet sich direkt. Tippen Sie dort auf **Recalibrate**, wenn Sie doch neu kalibrieren möchten.

.. note::

   * Kalibrieren Sie in der Ausrichtung, in der Sie den Bildschirm verwenden. Drehen Sie ihn später (siehe :ref:`screen_rotation`), werden die Touch-Koordinaten mitgedreht; kalibrieren Sie einmal neu, falls der Zeiger vom Stift abweicht.
   * Die Kalibrierwerte speichert der Treiber, sie überstehen also einen Neustart. Beim ``sudo sf-tft uninstall`` werden sie entfernt.
