.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver:

3. Treiber installieren
=============================================

Der Bildschirm braucht einen Treiber, bevor er etwas anzeigen kann. SunFounder stellt ein Installationsskript bereit, das unter **Raspberry Pi OS**, **Ubuntu** und **Kali Linux** funktioniert: Es erkennt System und Kernel, lädt den passenden Treiber, installiert ihn und schreibt die Konfiguration. Zusätzlich wird das Werkzeug ``sf-tft`` installiert, mit dem Sie später den Touch kalibrieren, den Bildschirm drehen, einen Selbsttest ausführen oder alles deinstallieren können.

Vorbereitung
------------

#. Schalten Sie den Raspberry Pi aus.
#. Stecken Sie den Bildschirm auf die 40-polige GPIO-Leiste und drücken Sie ihn vollständig fest.
#. Schalten Sie den Raspberry Pi wieder ein und starten Sie **Raspberry Pi OS**, **Ubuntu** oder **Kali Linux**.

Während der Installation muss der Raspberry Pi mit dem Internet verbunden sein, denn das Skript lädt den Treiber herunter.

Treiber installieren
--------------------

#. Öffnen Sie ein **Terminal** auf dem Raspberry Pi (oder verbinden Sie sich per SSH).

#. Prüfen Sie, ob ``curl`` vorhanden ist. Raspberry Pi OS bringt es mit; unter Ubuntu und Kali müssen Sie es eventuell zuerst installieren:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Führen Sie den Installationsbefehl aus. Kopieren Sie die ganze Zeile, fügen Sie sie im Terminal ein und drücken Sie **Enter**:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. Warten Sie, bis das Skript fertig ist. Es erkennt System und Kernel, lädt den passenden Treiber und schreibt die Konfiguration. Während des Laufs müssen Sie nichts eingeben.

#. Am Ende fragt das Skript, ob neu gestartet werden soll. Geben Sie ``y`` ein und drücken Sie **Enter**; der Raspberry Pi startet selbst neu.

#. Nach dem Neustart erscheint der Desktop auf dem 3,5''-Bildschirm, und die Touch-Kalibrierung öffnet sich automatisch:

   .. image:: img/tft_calibration.png
      :width: 70%
      :align: center

   Folgen Sie :ref:`touch_calibration`, danach ist der Bildschirm einsatzbereit.

.. note::

   * Unter Raspberry Pi OS läuft der Desktop auf Wayland, der 3,5''-Bildschirm ist also ein zweiter Ausgang und der HDMI-Monitor kann angeschlossen bleiben.
   * Beim **Trixie Lite**-Image gibt es keinen Desktop: Die Konsole erscheint auf dem Bildschirm, und die Ausrichtung wird über den Overlay-Parameter gesetzt, der unter :ref:`screen_rotation` beschrieben ist.

Was das Skript verändert
------------------------

Zur Information: Das Skript

* installiert den Display-Treiber und das Device-Tree-Overlay (``dtoverlay=sunfounder-tft35ips``);
* schreibt die Anzeige- und Touch-Einstellungen in ``/boot/firmware/config.txt``;
* installiert den Befehl ``sf-tft`` mit ``calibrate``, ``cali-test``, ``doctor``, ``touch-map`` und ``uninstall``.

Selbsttest
----------

Bleibt der Bildschirm dunkel, zeigt er ein seltsames Bild oder funktioniert der Touch nicht, führen Sie zuerst den Selbsttest aus:

.. code-block:: bash

   sudo sf-tft doctor

Er prüft nacheinander Konfigurationsdatei, Treibermodul, Display-Ausgang, Auflösung, Touch-Gerät, Kalibrierstatus und Systemprotokoll. Jeder bestandene Punkt wird mit ``[ OK ]`` markiert. Meldet ein Punkt ``[WARN]`` oder ``[FAIL]``, folgen Sie dem direkt dahinter ausgegebenen Hinweis.

Deinstallation
--------------

So entfernen Sie den Treiber und stellen den vorherigen Zustand her:

.. code-block:: bash

   sudo sf-tft uninstall

Starten Sie danach neu. Treiber, Overlay, Werkzeuge und Konfigurationseinträge werden entfernt, und das System startet wieder auf HDMI.
