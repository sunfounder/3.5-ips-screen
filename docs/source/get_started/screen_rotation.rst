.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _screen_rotation:

5. Bildschirm drehen
===============================================

Der Bildschirm verlässt das Werk in der Ausrichtung **180°** – also im Querformat 480×320 wie auf den Abbildungen.

Es gibt zwei Wege:

* **Im Desktop** (empfohlen): keine Konfigurationsdatei, kein Neustart.
* **Im Treiber**: nur beim Lite-Image (ohne Desktop) oder wenn der Bildschirm schon beim Start hochkant stehen soll.

Im Desktop drehen (empfohlen)
-----------------------------

**Raspberry Pi OS (Wayland)**

#. Öffnen Sie das Raspberry-Pi-Menü und wählen Sie **Preferences → Screen Configuration**; stellen Sie dort die Ausrichtung des Touchscreen-Ausgangs ein.

#. Oder führen Sie im Terminal aus:

   .. code-block:: bash

      wlr-randr --output SPI-1 --transform 90

   Ersetzen Sie ``90`` durch ``0``, ``180`` oder ``270``. ``0`` bedeutet „keine Drehung“.

   .. note::

      ``SPI-1`` ist der Ausgangsname in einer Standardkonfiguration. Meldet der Befehl einen unbekannten Ausgang, führen Sie ``wlr-randr`` allein aus, suchen Sie den Namen, der mit ``SPI`` beginnt, und verwenden Sie diesen.

#. Damit die Ausrichtung jeden Start übersteht, ergänzen Sie den Befehl in der Autostart-Datei des Desktops:

   .. code-block:: bash

      echo "wlr-randr --output SPI-1 --transform 90" >> `/.config/labwc/autostart

**Ubuntu**

Öffnen Sie **Settings → Displays → Orientation** und wählen Sie die gewünschte Richtung.

.. warning::

   Der 3,5-Zoll-Bildschirm ist klein. Nach dem Drehen kann das Einstellungsfenster größer als der Bildschirm sein, sodass Sie die Schaltfläche **Apply** nicht mehr erreichen – und dann auch nicht mehr zurückdrehen können.

   Stellen Sie die Ausrichtung in diesem Fall im Treiber ein (nächster Abschnitt) und starten Sie neu.

**Kali Linux**

Unter Kali funktionieren die Drehwerkzeuge des Desktops mit diesem Treiber nicht. Verwenden Sie deshalb die Treiber-Methode im nächsten Abschnitt.

Im Treiber drehen (Lite-Image, Kali oder hochkant ab Start)
-----------------------------------------------------------

#. Öffnen Sie ``/boot/firmware/config.txt`` in einem Editor:

   .. code-block:: bash

      sudo nano /boot/firmware/config.txt

#. Suchen Sie die Overlay-Zeile des Bildschirms und ändern Sie den Wert von ``rotate``:

   .. code-block:: text

      dtoverlay=sunfounder-tft35ips,rotate=90

#. Speichern Sie (``Ctrl + O``, dann ``Enter``), verlassen Sie den Editor (``Ctrl + X``) und starten Sie neu.

Mögliche Werte:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Wert
     - Ausrichtung
   * - 0
     - Gleiche Richtung wie die Stiftleiste (keine Drehung)
   * - 90
     - 90° im Uhrzeigersinn
   * - 180
     - Standardwert, Werkseinstellung dieses Bildschirms
   * - 270
     - 270° im Uhrzeigersinn

.. note::

   * Der Overlay-Wert legt die Ausrichtung beim Start fest. Eine später im Desktop vorgenommene Drehung überschreibt ihn bis zum nächsten Neustart.
   * Kalibrieren Sie den Touch nach dem Drehen einmal neu, falls der Zeiger Ihrem Stift nicht folgt – siehe :ref:`touch_calibration`.
