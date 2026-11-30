.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver_rpios:

Installation des 3,5'' IPS-Displaytreibers unter Raspberry Pi OS
==============================================================================

In diesem Abschnitt wird erläutert, wie Sie den Treiber für das 3,5''-IPS-Display unter **Raspberry Pi OS** installieren.  
Sie können Ihren Raspberry Pi entweder mit Monitor oder per SSH (headless) verwenden und anschließend den Installationsbefehl ausführen, um das Display zu aktivieren.

Wenn ein Bildschirm vorhanden ist
---------------------------------

**Benötigte Komponenten**

* Raspberry Pi
* Offizielles Netzteil
* MicroSD-Karte
* HDMI-Kabel  
  (Bei Raspberry Pi 4/5 verwenden Sie **HDMI0**, den Anschluss nahe der Stromversorgung.)
* Monitor
* Tastatur und Maus

**Schritte**

#. Stecken Sie die MicroSD-Karte in Ihren Raspberry Pi.
#. Schließen Sie Tastatur, Maus und Monitor an.
#. Schalten Sie den Raspberry Pi ein.
#. Nach dem Start erscheint die Desktop-Oberfläche von Raspberry Pi OS. 

   .. image:: img/connect_all_rpios.jpg
      :width: 90%

#. Öffnen Sie ein **Terminal**, um Befehle einzugeben.

   .. image:: img/open_terminal.png
      :width: 80%
      :align: center


Wenn kein Bildschirm vorhanden ist (Headless)
----------------------------------------------

Ohne Monitor können Sie Ihren Raspberry Pi remote konfigurieren und sich anmelden.  
Dies ist für die meisten Benutzer die bequemste Methode.

**Benötigte Komponenten**

* Raspberry Pi
* Offizielles Netzteil
* MicroSD-Karte
* Ein Computer im selben Netzwerk

**Hinweise**

* Stellen Sie sicher, dass Sie alle Einstellungen gemäß :ref:`imager_custom` beim Installieren des Systems mit Raspberry Pi Imager vorgenommen haben.
* Achten Sie darauf, dass sich Ihr Raspberry Pi und Ihr Computer im selben lokalen Netzwerk befinden.
* Für eine stabile Verbindung wird, wenn möglich, Ethernet empfohlen.


**Verbindung per SSH**

#. Öffnen Sie ein Terminal auf Ihrem Computer (Windows: **PowerShell**; macOS/Linux: **Terminal**) und verbinden Sie sich mit Ihrem Raspberry Pi:

   .. code-block:: bash

      ssh <Benutzername>@<Hostname>.local
      # Beispiel:
      ssh daisy@pi.local

#. Alternativ können Sie die IP-Adresse Ihres Raspberry Pi in der DHCP-Liste Ihres Routers ermitteln und sich wie folgt verbinden:

   .. code-block:: bash

      ssh <Benutzername>@<IP-Adresse>
      # Beispiel:
      ssh daisy@192.168.1.42

#. Beim ersten Login geben Sie ``yes`` ein, um das SSH-Zertifikat zu bestätigen.

#. Geben Sie das Passwort ein, das Sie im Raspberry Pi Imager festgelegt haben.  
   (Während der Eingabe wird nichts angezeigt – das ist normal.)

#. Nach der Anmeldung haben Sie vollständigen Zugriff auf die Kommandozeile.

   .. image:: img/ssh_login.png
      :align: center


--------------------------------------

Grafischer Fernzugriff (Optional)
----------------------------------------

Wenn Sie eine grafische Oberfläche bevorzugen:

.. image:: img/desktop_trixie.png
   :align: center

* :ref:`remote_desktop` — Verwenden Sie **VNC** für den vollständigen Desktopzugriff
* |link_rpi_connect| — Verwenden Sie **Raspberry Pi Connect** über den Browser

--------------------------------------

Installation des Treibers (Wichtig)
--------------------------------------------------

Dies ist der entscheidende Schritt, um das 3,5''-IPS-Display zu aktivieren. Derselbe Befehl funktioniert sowohl auf dem Desktop- als auch auf dem Lite-Image.

#. Öffnen Sie ein Terminal (oder die SSH-Sitzung) auf dem Raspberry Pi.

#. Stellen Sie sicher, dass ``curl`` vorhanden ist. Raspberry Pi OS bringt es normalerweise mit; im Zweifel führen Sie aus:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Führen Sie den Installationsbefehl aus:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. Das Skript erkennt System und Kernel, lädt den passenden Treiber herunter und schreibt die Konfiguration. Am Ende fragt es, ob neu gestartet werden soll – geben Sie ``y`` ein und drücken Sie die Eingabetaste.

#. Nach dem Neustart erscheint der Desktop auf dem 3,5''-IPS-Display:

   .. image:: img/tft_desktop_480x320.png
      :width: 70%
      :align: center

#. Beim ersten Aufruf des Desktops öffnet sich die Touch-Kalibrierung automatisch. Folgen Sie :ref:`touch_calibration`; danach ist der Bildschirm einsatzbereit.

.. note::

   * Unter Raspberry Pi OS läuft der Desktop auf Wayland, der 3,5''-Bildschirm ist also ein zweiter Ausgang und der HDMI-Monitor kann angeschlossen bleiben.
   * Beim **Trixie Lite**-Image gibt es keinen Desktop: Die Konsole wird auf dem Bildschirm angezeigt, und die Ausrichtung wird über den Overlay-Parameter gesetzt, der unter :ref:`screen_rotation` beschrieben ist.

Wie es weitergeht
-----------------

* Der Touch reagiert nicht genau? Neu kalibrieren: :ref:`touch_calibration`.
* Bildschirm hochkant oder gedreht? Siehe :ref:`screen_rotation`.
* Irgendetwas stimmt nicht? Führen Sie ``sudo sf-tft doctor`` aus und folgen Sie den Hinweisen, oder sehen Sie in die :doc:`/faq`.
