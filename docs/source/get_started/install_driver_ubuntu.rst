.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_driver_ubuntu:

Installation des 3,5'' IPS-Displaytreibers unter Ubuntu
===============================================================

In diesem Abschnitt wird erläutert, wie Sie den Treiber für das 3,5''-IPS-Display unter **Ubuntu for Raspberry Pi** installieren.  
Der Treiber unterstützt Ubuntu 26.10 for Raspberry Pi (Kernel 7.3.0-1003-raspi); verwendet wird dasselbe Skript wie unter Raspberry Pi OS.

Installation des Treibers (Wichtig)
------------------------------------------------------------------

#. Schließen Sie Ihren Raspberry Pi an einen Monitor an und schalten Sie ihn ein. Stellen Sie sicher, dass ein Ethernet-Kabel für den Netzwerkzugang angeschlossen ist.

   .. image:: img/connect_all_ubuntu.jpg
      :width: 90%

#. Folgen Sie den Anweisungen auf dem Bildschirm, um die Ersteinrichtung abzuschließen, einschließlich Sprache, Tastaturlayout, Region, Benutzername und Passwort.

#. Nach Abschluss der Einrichtung melden Sie sich mit Ihrem Benutzernamen und Passwort an und öffnen das **Terminal**.

#. Installieren Sie ``curl``, das bei Ubuntu-Images normalerweise nicht enthalten ist:

   .. code-block:: bash

      sudo apt update && sudo apt install -y curl

#. Führen Sie den Installationsbefehl aus:

   .. code-block:: bash

      curl -sSL https://raw.githubusercontent.com/sunfounder/sunfounder-tft35ips/main/install.sh | sudo bash

#. Das Skript erkennt System und Kernel, lädt den passenden Treiber, installiert ``git`` und die Hilfswerkzeuge und schreibt die Konfiguration. Während des Laufs ist keine Eingabe nötig.

#. Am Ende fragt es, ob neu gestartet werden soll – geben Sie ``y`` ein und drücken Sie die Eingabetaste. Der Raspberry Pi startet automatisch neu.

#. Nach dem Neustart erscheint der Ubuntu-Desktop auf dem 3,5''-IPS-Display; beim ersten Aufruf des Desktops öffnet sich die Touch-Kalibrierung. Folgen Sie :ref:`touch_calibration`.

Touch landet auf dem falschen Bildschirm
-----------------------------------------

GNOME unter Ubuntu kann Touch-Ereignisse an ein anderes Display weitergeben als das berührte. Binden Sie das Touch-Gerät ausdrücklich an den 3,5''-Bildschirm:

.. code-block:: bash

   sudo sf-tft touch-map

Einmal ausführen genügt; die Zuordnung bleibt auch nach einem Neustart erhalten.

Wie es weitergeht
-----------------

* Touch neu kalibrieren: :ref:`touch_calibration`.
* Bildschirm drehen: :ref:`screen_rotation`.
* Alles auf einmal prüfen: ``sudo sf-tft doctor``.
