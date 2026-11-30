.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _screen_rotation:

Bildschirmrotation
===============================================

Der Bildschirm verlässt das Werk in der Ausrichtung **180°**, also im Querformat 480×320 wie auf den Abbildungen.

Drehen Sie den Bildschirm nach Möglichkeit im System: Das erfordert weder eine Konfigurationsdatei noch einen Neustart. Nur beim Lite-Image (ohne Desktop) oder wenn der Bildschirm schon beim Start hochkant stehen soll, wird der Treiber-Parameter verwendet.

Im Desktop drehen (empfohlen)
-----------------------------

**Wayland** (Standard-Desktop von Raspberry Pi OS):

* Öffnen Sie **Screen Configuration** in den Desktop-Einstellungen und ändern Sie dort die Ausrichtung des Touchscreen-Ausgangs, oder führen Sie aus:

  .. code-block:: bash

     wlr-randr --output SPI-1 --transform 90

  Ersetzen Sie ``90`` durch ``0``, ``180`` oder ``270`` für die gewünschte Richtung. Der Ausgangsname ``SPI-1`` kann der Ausgabe von ``wlr-randr`` entnommen werden, falls Ihr System ihn anders benennt.

* Damit die Ausrichtung jeden Start übersteht, ergänzen Sie den Befehl in der Autostart-Datei des Desktops:

  .. code-block:: bash

     echo "wlr-randr --output SPI-1 --transform 90" >> ~/.config/labwc/autostart

**X11** (z. B. Kali):

.. code-block:: bash

   xrandr --output <Ausgangsname> --rotate left

Ohne Argumente listet ``xrandr`` die Ausgangsnamen auf; anstelle von ``left`` können Sie auch ``normal``, ``right`` oder ``inverted`` verwenden.

Im Treiber drehen (Lite-Image oder hochkant ab Start)
-----------------------------------------------------

#. Öffnen Sie ``/boot/firmware/config.txt`` in einem Editor:

   .. code-block:: bash

      sudo nano /boot/firmware/config.txt

#. Suchen Sie die Overlay-Zeile des Bildschirms und ändern Sie den Wert von ``rotate``:

   .. code-block:: text

      dtoverlay=sunfounder-tft35ips,rotate=90

#. Speichern Sie die Datei und starten Sie neu, damit die Änderung wirkt.

Mögliche Werte:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Wert
     - Ausrichtung
   * - 0
     - Gleiche Richtung wie die Stiftleiste (normale Ausrichtung)
   * - 90
     - 90° im Uhrzeigersinn
   * - 180
     - Standardwert, Werkseinstellung dieses Bildschirms
   * - 270
     - 270° im Uhrzeigersinn

.. note::

   * Der Overlay-Wert legt die Ausrichtung beim Start fest. Eine später im Desktop vorgenommene Drehung überschreibt ihn bis zum nächsten Neustart.
   * Kalibrieren Sie den Touch nach dem Drehen einmal neu, falls der Zeiger Ihrem Finger nicht folgt – siehe :ref:`touch_calibration`.
