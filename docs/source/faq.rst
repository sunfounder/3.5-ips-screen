.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

FAQ
===========================

Welche Raspberry-Pi-Modelle werden unterstützt?
------------------------------------------------

Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+ und Raspberry Pi Zero 2 W.  
Die vollständige Liste inklusive der geprüften Systeme und Kernel steht unter :doc:`/compatible_os`.

Funktioniert dieses Display mit Ubuntu, Kali Linux oder RetroPie?
-----------------------------------------------------------------

Der einheitliche Treiber unterstützt **Raspberry Pi OS**, **Ubuntu for Raspberry Pi** und **Kali Linux**. RetroPie gehört nicht zu den unterstützten Zielsystemen des aktuellen Treibers (v1.0.10); verwenden Sie bitte eines der drei genannten Systeme.

Geprüft sind folgende Versionen:

* **Raspberry Pi OS**

  - Trixie Desktop / Lite (64-bit), Kernel 6.18.50
  - Bookworm Desktop (64-bit), Kernel 6.12.109

* **Ubuntu**

  - Ubuntu 26.10 for Raspberry Pi, Kernel 7.3.0-1003-raspi (unterstützt seit Treiber v1.0.8)

* **Kali Linux**

  - Kali Linux 2026.3 (X11-Desktop), Kernel 6.12.34

Warum bleibt der Bildschirm nach dem Einschalten schwarz oder weiß?
--------------------------------------------------------------------

* Stellen Sie sicher, dass der Bildschirm vollständig auf der 40-poligen GPIO-Leiste sitzt.
* Stellen Sie sicher, dass das Installationsskript ausgeführt und der Raspberry Pi danach neu gestartet wurde.
* Führen Sie den Selbsttest aus und folgen Sie den Hinweisen:

  .. code-block:: bash

     sudo sf-tft doctor

Wie gehe ich bei Installations- oder Laufzeitproblemen vor?
------------------------------------------------------------

Beginnen Sie immer mit dem Selbsttest:

.. code-block:: bash

   sudo sf-tft doctor

Er prüft nacheinander Konfigurationsdatei, Treibermodul, Display-Ausgang, Auflösung, Touch-Gerät, Kalibrierstatus und Systemprotokoll und gibt zu jedem Punkt, der ``[WARN]`` oder ``[FAIL]`` meldet, einen Hinweis aus.

Kann ich das 3,5'' IPS-Display zusammen mit einem HDMI-Monitor verwenden?
--------------------------------------------------------------------------------

Ja, unter **Wayland** (Standard-Desktop von Raspberry Pi OS und Ubuntu): Der 3,5''-Bildschirm dient als zweiter Ausgang, beide Bildschirme können gleichzeitig aktiv sein.

Auf reinen **X11**-Systemen (z. B. Kali) nutzt der Treiber den fbdev-Einzelbildschirmmodus, es kann also immer nur eine Anzeige verwendet werden – trennen Sie den HDMI-Monitor.

Warum ist die Bildschirmausrichtung falsch?
--------------------------------------------------------

Der Bildschirm verlässt das Werk in der 180°-Ausrichtung (Querformat). Drehen Sie ihn in den Desktop-Einstellungen, mit ``wlr-randr`` bzw. ``xrandr`` oder über den Overlay-Parameter in ``config.txt``. Die genauen Befehle und Werte stehen unter :ref:`screen_rotation`.

Die Touch-Position stimmt nicht genau. Was kann ich tun?
--------------------------------------------------------

Kalibrieren Sie das Touchpanel:

.. code-block:: bash

   sudo sf-tft calibrate

Tippen Sie die vier gelben Kreuze nacheinander an (oben links, oben rechts, unten links, unten rechts) und tippen Sie anschließend im Testbildschirm auf **Done**. Siehe :ref:`touch_calibration`.

Im Ubuntu-Desktop landet der Touch auf einem anderen Bildschirm
----------------------------------------------------------------

GNOME kann Touch-Ereignisse an ein anderes Display weitergeben. Binden Sie das Touch-Gerät einmal an den 3,5''-Bildschirm:

.. code-block:: bash

   sudo sf-tft touch-map

Die Zuordnung bleibt nach einem Neustart erhalten, dieser Schritt ist also nur einmal nötig.

Was tun bei ``git not found`` oder Netzwerkfehlern während der Installation?
--------------------------------------------------------------------------------------

* Stellen Sie sicher, dass Ihr Raspberry Pi mit dem Internet verbunden ist.
* Das Installationsskript installiert ``git`` automatisch, ``curl`` muss jedoch vorher vorhanden sein (siehe :ref:`install_driver`).
* Ist das Netzwerk eingeschränkt, führen Sie zuerst ``sudo apt update`` aus und versuchen Sie es dann erneut.

Wie deinstalliere ich den Treiber?
----------------------------------

.. code-block:: bash

   sudo sf-tft uninstall

Starten Sie danach neu. Treiber, Device-Tree-Overlay, die ``sf-tft``-Werkzeuge und die vom Installationsskript hinzugefügten Konfigurationseinträge werden entfernt, und das System startet wieder auf HDMI.

Warum läuft der Lüfter ständig? Kann er per Software gesteuert werden?
------------------------------------------------------------------------------------------

Der Lüfteranschluss liefert dauerhaft 5 V und unterstützt keine Softwaresteuerung.  
Der Lüfter läuft daher immer, sobald er angeschlossen ist.

Wie hoch ist der Betriebstemperaturbereich?
--------------------------------------------------------

Der unterstützte Betriebstemperaturbereich liegt bei **-20 °C bis 60 °C**.  
Vermeiden Sie Temperaturen außerhalb dieses Bereichs, um Schäden oder eine verkürzte Lebensdauer zu verhindern.

Probleme beim Fernzugriff
-------------------------

* **ssh: Could not resolve hostname ...**

  * Prüfen Sie, ob der Hostname korrekt ist.
  * Falls es weiterhin nicht funktioniert, verwenden Sie statt ``<hostname>.local`` die IP-Adresse Ihres Raspberry Pi.

* **The term 'ssh' is not recognized... (Windows)**

  * OpenSSH ist nicht installiert. Installieren Sie es manuell (siehe :ref:`openssh_powershell`),  
    oder verwenden Sie einen SSH-Client eines Drittanbieters (siehe :ref:`login_windows`).

* **Permission denied (publickey,password)**

  * Stellen Sie sicher, dass Sie den richtigen Benutzernamen und das richtige Passwort verwenden, die Sie im Raspberry Pi Imager festgelegt haben.

* **Connection refused**

  * Warten Sie nach dem Einschalten 1–2 Minuten.
  * Stellen Sie sicher, dass SSH im Raspberry Pi Imager aktiviert wurde.
