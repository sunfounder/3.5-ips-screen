.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

FAQ
===========================

Welche Raspberry-Pi-Modelle werden unterstützt?
-----------------------------------------------

Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+ und Raspberry Pi Zero 2 W.  
Die getesteten Kombinationen aus System und Platine stehen in :doc:`/compatible_os`.

Wie öffne ich ein Terminal auf dem Raspberry Pi?
------------------------------------------------

* **Auf dem Desktop**: Klicken Sie auf das Terminal-Symbol in der Taskleiste oder drücken Sie **Ctrl + Alt + T**.
* **Ohne Monitor**: Verbinden Sie sich per SSH (siehe Anhang) und führen Sie die Befehle dort aus.

Alle Befehle dieser Anleitung werden in dieses Terminalfenster eingegeben: kopieren, einfügen, **Enter** drücken.

Funktioniert dieser Bildschirm mit Ubuntu und Kali Linux?
---------------------------------------------------------

Der einheitliche Treiber unterstützt **Raspberry Pi OS**, **Ubuntu for Raspberry Pi** und **Kali Linux**.

Alle getesteten Systeme sind 64 Bit. Raspberry Pi OS (Trixie Desktop / Lite, Bookworm Desktop) läuft auf jeder unterstützten Platine. Ubuntu Desktop 26.10 gibt es nur für Raspberry Pi 5 und 4B, und weder Ubuntu noch Kali sind für den Zero 2 W verfügbar. Die vollständige Übersicht steht in :doc:`/compatible_os`.

Ich nutze ein System, das nicht in der Liste steht. Funktioniert der Bildschirm?
--------------------------------------------------------------------------------

Wir haben nur die 64-Bit-Images getestet, die in :doc:`/compatible_os` aufgeführt sind. Andere Systeme oder Versionen können ebenfalls funktionieren, versprechen können wir es aber nicht.

Wenn der Bildschirm bei Ihnen nicht funktioniert, senden Sie uns bitte System- und Kernelversion. Führen Sie dazu im Terminal aus:

.. code-block:: bash

   cat /etc/os-release
   uname -r

und schicken Sie uns die Ausgabe:

* ``cat /etc/os-release`` zeigt Name und Version des Betriebssystems.
* ``uname -r`` zeigt die Kernelversion.

Mit diesen zwei Zeilen können wir prüfen, ob Ihr System unterstützt wird, und es andernfalls anpassen.

Warum bleibt der Bildschirm nach dem Einschalten schwarz oder weiß?
--------------------------------------------------------------------

* Stellen Sie sicher, dass der Bildschirm vollständig auf der 40-poligen GPIO-Leiste sitzt.
* Stellen Sie sicher, dass das Installationsskript ausgeführt und der Raspberry Pi danach neu gestartet wurde.
* Führen Sie den Selbsttest aus und folgen Sie den Hinweisen:

  .. code-block:: bash

     sudo sf-tft doctor

Wie gehe ich bei Problemen bei Installation oder Betrieb vor?
-------------------------------------------------------------

Beginnen Sie immer mit dem Selbsttest:

.. code-block:: bash

   sudo sf-tft doctor

Er prüft nacheinander Konfigurationsdatei, Treibermodul, Display-Ausgang, Auflösung, Touch-Gerät, Kalibrierstatus und Systemprotokoll und gibt zu jedem Punkt, der ``[WARN]`` oder ``[FAIL]`` meldet, einen Hinweis aus.

Kann ich den 3,5''-Bildschirm gleichzeitig mit einem HDMI-Monitor verwenden?
----------------------------------------------------------------------------

Ja, unter **Wayland** (Standard-Desktop von Raspberry Pi OS und Ubuntu): Der 3,5''-Bildschirm dient als zweiter Ausgang, beide Bildschirme können gleichzeitig aktiv sein.

Unter **Kali** nutzt der Treiber den fbdev-Einzelbildschirmmodus, es kann also immer nur eine Anzeige verwendet werden – trennen Sie den HDMI-Monitor.

Warum ist die Ausrichtung des Bildschirms falsch?
-------------------------------------------------

Der Bildschirm verlässt das Werk in der 180°-Ausrichtung (Querformat). Drehen Sie ihn in den Desktop-Einstellungen, mit ``wlr-randr`` oder über den Overlay-Parameter in ``config.txt``. Befehle und Werte stehen unter :ref:`screen_rotation`.

Die Touch-Position stimmt nicht genau. Was kann ich tun?
--------------------------------------------------------

Kalibrieren Sie das Touchpanel:

.. code-block:: bash

   sudo sf-tft calibrate

Tippen Sie die vier gelben Kreuze nacheinander an (oben links, oben rechts, unten links, unten rechts) und anschließend im Testbildschirm auf **Done**. Siehe :ref:`touch_calibration`.

Das Kalibrierfenster ist nicht erschienen. Was nun?
---------------------------------------------------

Öffnen Sie es selbst im Terminal:

.. code-block:: bash

   sudo sf-tft calibrate

Das Fenster öffnet sich nur beim ersten Betreten des Desktops nach der Installation automatisch. Haben Sie es geschlossen, oder haben Sie den Treiber zuerst auf einem Lite-Image installiert und den Desktop später ergänzt, führen Sie den Befehl oben einmal aus.

Im Ubuntu-Desktop landet der Touch auf einem anderen Bildschirm. Was kann ich tun?
----------------------------------------------------------------------------------

GNOME kann Touch-Ereignisse an ein anderes Display weitergeben. Binden Sie das Touch-Gerät einmal an den 3,5''-Bildschirm:

.. code-block:: bash

   sudo sf-tft touch-map

Die Zuordnung bleibt nach einem Neustart erhalten, der Schritt ist also nur einmal nötig.

Was tun bei ``git not found`` oder Netzwerkfehlern während der Installation?
----------------------------------------------------------------------------

* Stellen Sie sicher, dass der Raspberry Pi mit dem Internet verbunden ist.
* Das Installationsskript installiert ``git`` automatisch, ``curl`` muss aber vorher vorhanden sein (siehe :ref:`install_driver`).
* Ist das Netzwerk eingeschränkt, führen Sie zuerst ``sudo apt update`` aus und versuchen Sie es dann erneut.

Wie deinstalliere ich den Treiber?
----------------------------------

.. code-block:: bash

   sudo sf-tft uninstall

Starten Sie danach neu. Treiber, Device-Tree-Overlay, die ``sf-tft``-Werkzeuge und die vom Installationsskript hinzugefügten Konfigurationseinträge werden entfernt, und das System startet wieder auf HDMI.

Warum läuft der Lüfter ständig? Kann er per Software gesteuert werden?
-----------------------------------------------------------------------

Der Lüfteranschluss liefert dauerhaft 5 V und unterstützt keine Softwaresteuerung.  
Der Lüfter läuft daher immer, sobald er angeschlossen ist.

Wie hoch ist der Betriebstemperaturbereich?
-------------------------------------------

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
