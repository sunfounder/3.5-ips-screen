.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver_kali:

Installation des 3,5'' IPS-Displaytreibers unter Kali
===============================================================

In diesem Abschnitt wird erläutert, wie Sie den Treiber für das 3,5''-IPS-Display unter **Kali Linux** installieren.  
Kali Linux 2026.3 for Raspberry Pi (X11-Desktop, Kernel 6.12.34) wurde mit diesem Treiber geprüft.

.. note::

   Kali läuft auf X11; dort nutzt der Treiber den **fbdev-Einzelbildschirmmodus**: Der 3,5''-Bildschirm und ein HDMI-Monitor können nicht gleichzeitig verwendet werden. Trennen Sie den HDMI-Monitor nach der Installation.

Installation des Treibers (Wichtig)
------------------------------------------------------------------

#. Schließen Sie Ihren Raspberry Pi an einen Monitor an und schalten Sie ihn ein. Stellen Sie sicher, dass ein Ethernet-Kabel für den Netzwerkzugang angeschlossen ist.

   .. image:: img/connect_all_kali.jpg
      :width: 90%

#. Melden Sie sich mit den Standard-Zugangsdaten von Kali an:

   * Benutzername: ``kali``
   * Passwort: ``kali``

   Öffnen Sie nach der Anmeldung das **Terminal**.

#. Stellen Sie sicher, dass ``curl`` vorhanden ist; fehlt der Befehl, installieren Sie ihn zuerst:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Führen Sie den Installationsbefehl aus:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. Das Skript erkennt System und Kernel, lädt den passenden Treiber herunter und schreibt die Konfiguration. Am Ende fragt es, ob neu gestartet werden soll – geben Sie ``y`` ein und drücken Sie die Eingabetaste.

#. Nach dem Neustart erscheint der Kali-Desktop auf dem 3,5''-IPS-Display. Beim ersten Aufruf des Desktops öffnet sich die Touch-Kalibrierung; folgen Sie :ref:`touch_calibration`.

Bildschirm drehen
-----------------

Unter X11 wird die Rotation mit ``xrandr`` eingestellt. In :ref:`screen_rotation` finden Sie den Befehl sowie den Treiber-Parameter, wenn der Bildschirm bereits beim Start gedreht sein soll.

Wie es weitergeht
-----------------

* Touch neu kalibrieren: :ref:`touch_calibration`.
* Alles auf einmal prüfen: ``sudo sf-tft doctor``.
