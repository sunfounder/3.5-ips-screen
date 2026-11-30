.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

1. Was wird noch benötigt?
===============================

Bevor wir dieses Display verwenden, bereiten wir zunächst die grundlegende Hardware vor.

Benötigte Komponenten
------------------------------

* **Raspberry Pi**

  * **Kompatible Modelle**: Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+ und Raspberry Pi Zero 2 W
  * Eine 40-polige GPIO-Stiftleiste ist erforderlich. Der Zero 2 W wird meist ohne Stiftleiste ausgeliefert, sie muss also zuerst aufgelötet werden.
  * Andere Modelle (z. B. Raspberry Pi Zero, Pi 1 und Pi 2) werden nicht offiziell unterstützt. Siehe :doc:`/compatible_os`.

  .. image:: img/need_pi.jpg

* **Netzteil**

  Verschiedene Raspberry-Pi-Modelle benötigen unterschiedliche Netzteile.  
  Für maximale Stabilität wird empfohlen, ein offizielles Netzteil zu verwenden:

  * **Raspberry Pi 5**: **5V 5A USB-C-Netzteil** (offizielles 27W-Netzteil). Ein USB-C-Power-Delivery-(PD)-Ladegerät funktioniert ebenfalls, sofern es ausreichend Strom liefert.

  * **Raspberry Pi 4 Model B**: **5V 3A USB-C-Netzteil** (offizielles 15W-Netzteil). Ein USB-C-PD- oder QC-2.0-Schnellladegerät funktioniert ebenfalls.

  * **Raspberry Pi 3B / 3B+**: **5V 2,5A Micro-USB-Netzteil** (offizielles 12,5W-Netzteil).

  * **Raspberry Pi Zero 2 W**: **5V 2A Micro-USB-Netzteil**.

  .. image:: img/need_power.png
    :width: 400

* **MicroSD-Karte**

  Der Raspberry Pi verfügt über keinen internen Speicher. Er startet und speichert alle Daten auf einer **MicroSD-Karte**.

  .. image:: img/need_sd.jpg
    :width: 200

  * Minimum: **16 GB**
  * Empfohlen: **32 GB** oder mehr für bessere Leistung und Stabilität
  * Empfohlene Marken: **SanDisk**, **Samsung**

  .. note::

     Die Treiberinstallation verändert die Boot-Konfiguration (``/boot/firmware/config.txt``), das Device-Tree-Overlay und lädt ein Kernelmodul. Am besten starten Sie mit einer frisch beschriebenen Karte. Falls etwas schiefgeht, können Sie mit ``sudo sf-tft uninstall`` und einem Neustart jederzeit zurück.

Optionale Komponenten
------------------------

Diese Komponenten sind nicht zwingend erforderlich, verbessern jedoch Einrichtung und Fehlersuche erheblich:

* **Monitor (HDMI oder Fernseher)**

  Für Einsteiger wird ein Display mit HDMI-Eingang dringend empfohlen. Dadurch wird die Einrichtung des Systems und die Nutzung grafischer Programme deutlich erleichtert.

  .. image:: img/need_screen.png
    :width: 400

* **HDMI-Kabel**

  * Raspberry Pi 4B, Raspberry Pi 5 und Zero 2 W benötigen ein **Micro-HDMI-Kabel**; der Raspberry Pi 3B / 3B+ verwendet ein **normales HDMI-Kabel**.
  * Am Raspberry Pi 4B / 5 wird der **HDMI0-Anschluss** (der dem USB-C-Stromanschluss am nächsten liegt) empfohlen.

  .. image:: img/need_hdmi.png
    :width: 400

* **Tastatur und Maus**

  * Diese sind besonders bei der ersten Einrichtung des Betriebssystems sehr hilfreich.  
  * Später können Sie auf Fernzugriff (SSH/VNC) umsteigen, aber für Einsteiger wird eine einfache USB- oder kabellose Tastatur und Maus dringend empfohlen.

  .. image:: img/need_keyboard_mouse.png
    :width: 500
