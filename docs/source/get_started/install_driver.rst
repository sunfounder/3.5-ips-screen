.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver:

3. Installation des Treibers
=============================================

Der 3,5''-Bildschirm wird vom einheitlichen SunFounder-Treiber angesprochen. Ein einziges Installationsskript erkennt Betriebssystem und Kernel, lädt den passenden Treiber herunter, installiert die Hilfswerkzeuge und schreibt die Konfiguration. Zum Treiber gehört außerdem der Befehl ``sf-tft``, der Touch-Kalibrierung, Bildschirmrotation, Selbsttest und Deinstallation übernimmt.

Derselbe Befehl wird unter **Raspberry Pi OS**, **Ubuntu** und **Kali Linux** verwendet. Wählen Sie die Seite, die zu Ihrem System passt:

* :ref:`install_driver_rpios` — Raspberry Pi OS (Desktop oder Lite)
* :ref:`install_driver_ubuntu` — Ubuntu for Raspberry Pi
* :ref:`install_driver_kali` — Kali Linux

.. note::

   * Der Raspberry Pi benötigt während der Installation eine Netzwerkverbindung.
   * ``curl`` muss vorhanden sein. Raspberry Pi OS bringt es mit; bei Ubuntu- und Kali-Minimalimages installieren Sie es zuerst (siehe Schritte unten).
   * Unterstützte Modelle und geprüfte Systeme finden Sie unter :doc:`/compatible_os`.

Vorbereitung
------------

#. Schalten Sie den Raspberry Pi aus.
#. Stecken Sie den Bildschirm auf die 40-polige GPIO-Leiste und drücken Sie ihn vollständig fest.
#. Schalten Sie den Raspberry Pi wieder ein und starten Sie das System.

Installation mit einem Befehl
-----------------------------

#. Öffnen Sie ein Terminal am Raspberry Pi (oder verbinden Sie sich per SSH).

#. Stellen Sie sicher, dass ``curl`` installiert ist:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Führen Sie den Installationsbefehl aus:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. Das Skript erkennt System und Kernel, lädt den passenden Treiber, installiert ``git`` und die Hilfswerkzeuge und schreibt die Konfiguration. Während des Laufs ist keine Eingabe nötig.

#. Am Ende fragt das Skript, ob neu gestartet werden soll. Geben Sie ``y`` ein und drücken Sie die Eingabetaste; der Raspberry Pi startet automatisch neu.

#. Nach dem Neustart leuchtet der Bildschirm. Beim ersten Aufruf des Desktops öffnet sich die Touch-Kalibrierung automatisch – siehe :ref:`touch_calibration`.

Was das Skript verändert
------------------------

* Es installiert den Display-Kernel-Treiber und das Device-Tree-Overlay (``dtoverlay=sunfounder-tft35ips``).
* Es schreibt die Anzeige- und Touch-Einstellungen in ``/boot/firmware/config.txt``.
* Es installiert den Befehl ``sf-tft`` mit ``calibrate``, ``cali-test``, ``doctor``, ``touch-map`` und ``uninstall``.

Selbsttest
----------

Wenn der Bildschirm dunkel bleibt, ein seltsames Bild zeigt oder der Touch nicht funktioniert, starten Sie zuerst den Selbsttest:

.. code-block:: bash

   sudo sf-tft doctor

Er prüft nacheinander Konfigurationsdatei, Treibermodul, Display-Ausgang, Auflösung, Touch-Gerät, Kalibrierstatus und Systemprotokoll. Jeder bestandene Punkt wird mit ``[ OK ]`` markiert; meldet ein Punkt ``[WARN]`` oder ``[FAIL]``, folgen Sie dem direkt dahinter ausgegebenen Hinweis.

Deinstallation
--------------

So entfernen Sie den Treiber wieder und stellen den vorherigen Zustand her:

.. code-block:: bash

   sudo sf-tft uninstall

Starten Sie danach neu. Treiber, Overlay, Werkzeuge und Konfigurationseinträge werden entfernt, und das System startet wieder auf dem HDMI-Ausgang.

.. toctree::
    :maxdepth: 1

    install_driver_rpios
    install_driver_ubuntu
    install_driver_kali
    touch_calibration
    screen_rotation
