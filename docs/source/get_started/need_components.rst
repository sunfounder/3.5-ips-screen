.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

1. Was wird noch benötigt?
===============================

Bevor wir den Bildschirm verwenden, bereiten wir die grundlegende Hardware vor.

Der Bildschirm selbst wird direkt auf die 40-polige GPIO-Leiste gesteckt – dafür sind keine Kabel und kein Löten nötig. Ein **Touch-Stift** liegt dem Paket bei.

Benötigte Komponenten
------------------------------

* **Raspberry Pi**

  * **Kompatible Modelle**: Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+ und Raspberry Pi Zero 2 W
  * Andere Modelle (z. B. Raspberry Pi Zero, Pi 1 und Pi 2) werden nicht offiziell unterstützt. Siehe :doc:`/compatible_os`.

  .. image:: img/need_pi.jpg

* **Netzteil**

  Verschiedene Raspberry-Pi-Modelle benötigen unterschiedliche Netzteile.  
  Für maximale Stabilität wird ein offizielles Netzteil empfohlen:

  * **Raspberry Pi 5**: **5V 5A USB-C-Netzteil** (offizielles 27W-Netzteil). Ein USB-C-Power-Delivery-(PD)-Ladegerät funktioniert ebenfalls, sofern es genügend Strom liefert.

  * **Raspberry Pi 4 Model B**: **5V 3A USB-C-Netzteil** (offizielles 15W-Netzteil). Ein USB-C-PD- oder QC-2.0-Schnellladegerät funktioniert ebenfalls.

  * **Raspberry Pi 3B / 3B+**: **5V 2,5A Micro-USB-Netzteil** (offizielles 12,5W-Netzteil).

  * **Raspberry Pi Zero 2 W**: **5V 2A Micro-USB-Netzteil**.

  .. image:: img/need_power.png
    :width: 400

* **MicroSD-Karte**

  Der Raspberry Pi hat keinen internen Speicher. Er startet und speichert alle Daten auf einer **MicroSD-Karte**.

  .. image:: img/need_sd.jpg
    :width: 200

  * Minimum: **16 GB**
  * Empfohlen: **32 GB** oder mehr für bessere Leistung und Stabilität
  * Empfohlene Marken: **SanDisk**, **Samsung**

  .. note::

     Die Treiberinstallation verändert die Boot-Konfiguration (``/boot/firmware/config.txt``), das Device-Tree-Overlay und lädt ein Kernelmodul. Am besten starten Sie mit einer frisch beschriebenen Karte. Falls etwas schiefgeht, können Sie mit ``sudo sf-tft uninstall`` und einem Neustart jederzeit zurück.

Optionale Komponenten
------------------------

Diese Komponenten sind nicht zwingend erforderlich, erleichtern aber Einrichtung und Fehlersuche:

* **Monitor (HDMI oder Fernseher)**

  Für Einsteiger wird ein Display mit HDMI-Eingang dringend empfohlen. Damit lassen sich System und grafische Programme deutlich einfacher einrichten.

  .. image:: img/need_screen.png
    :width: 400

* **HDMI-Kabel**

  * Raspberry Pi 4B, Raspberry Pi 5 und Zero 2 W benötigen ein **Micro-HDMI-Kabel**; der Raspberry Pi 3B / 3B+ verwendet ein **normales HDMI-Kabel**.
  * Am Raspberry Pi 4B / 5 wird der **HDMI0-Anschluss** empfohlen (der dem USB-C-Stromanschluss am nächsten liegt).

  .. image:: img/need_hdmi.png
    :width: 400

* **Tastatur und Maus**

  * Beides ist bei der ersten Einrichtung des Betriebssystems sehr hilfreich.
  * Später können Sie auf Fernzugriff (SSH/VNC) umsteigen, für Einsteiger ist eine einfache USB- oder kabellose Tastatur mit Maus aber dringend empfohlen.

  .. image:: img/need_keyboard_mouse.png
    :width: 500
