.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message
   
.. _install_os:

2. Betriebssystem installieren
===================================

Der Raspberry Pi hat keinen internen Speicher: Er startet von einer **MicroSD-Karte**. Der erste Schritt ist also, ein Betriebssystem auf diese Karte zu schreiben.

Das erledigen Sie mit dem **Raspberry Pi Imager**, einem kostenlosen Tool für Windows, macOS und Linux. Es lädt das System herunter, schreibt es auf die Karte und richtet Dinge wie WLAN und den Login für Sie ein.

.. note::

   Beim Schreiben wird **alles auf der MicroSD-Karte gelöscht**. Sichern Sie vorher alle Dateien, die Sie noch brauchen.

Unterstützte Modelle und OS-Versionen
-------------------------------------

.. warning::

   * Diese Anleitung gilt nur für die unten aufgeführten Modelle und OS-Versionen.
   * Bei anderen Versionen funktioniert der 3,5''-Bildschirm nach der Treiberinstallation möglicherweise nicht korrekt.

* **Unterstützte Modelle**: Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+, Raspberry Pi Zero 2 W

* **Unterstützte OS-Versionen** (alle 64 Bit):

  - **Trixie Desktop**
  - **Trixie Lite** (ohne Desktop)
  - **Bookworm Desktop** (|link_bookwarm_250513|)
  - **Kali Linux**
  - **Ubuntu Desktop 26.10**

    Raspberry Pi OS läuft auf jeder unterstützten Platine. Ubuntu Desktop 26.10 und Kali gibt es nicht für den Zero 2 W, und Ubuntu Desktop wird nur für Raspberry Pi 5 und 4B veröffentlicht – die genaue Übersicht steht in :doc:`/compatible_os`.

Benötigte Komponenten
------------------------------

* Ein Computer (Windows, macOS oder Linux) mit SD-Kartenleser
* Eine MicroSD-Karte (16 GB oder größer; empfohlen: SanDisk, Samsung)

-------------------

1. Raspberry Pi Imager installieren
-------------------------------------------

#. Öffnen Sie die offizielle Download-Seite des Raspberry Pi Imager: |link_rpi_imager| und laden Sie die Version für Ihren Computer herunter.

   .. image:: img/imager_download.png
      :width: 70%

#. Installieren Sie ihn nach den Anweisungen auf dem Bildschirm (Sprache, Installationsort, Bestätigung) und starten Sie **Raspberry Pi Imager**.

   .. image:: img/imager_install.png
      :width: 90%

--------------------------------------

2. Betriebssystem auf die MicroSD-Karte schreiben
-------------------------------------------------

#. Stecken Sie die MicroSD-Karte mit einem Kartenleser in Ihren Computer. Sichern Sie vorher Ihre Daten – die Karte wird gelöscht.

   .. image:: img/insert_sd.png
      :width: 90%

#. Öffnen Sie Raspberry Pi Imager und klicken Sie auf **Choose Device**. Wählen Sie Ihre Platine, zum Beispiel **Raspberry Pi 5** oder **Raspberry Pi 4**.

   .. image:: img/imager_device.png
      :width: 90%

#. Klicken Sie auf **Choose OS** und wählen Sie das System:

   * **Trixie** (empfohlen): Wählen Sie **Raspberry Pi OS (64-bit)**.
   * **Bookworm**: Wählen Sie **Raspberry Pi OS (Other) → Raspberry Pi OS (Legacy, 64-bit)**.
   * **Kali**: Wählen Sie **Other specific-purpose OS → Kali Linux** und dann das Image für Ihr Raspberry-Pi-Modell.
   * **Ubuntu**: Wählen Sie **Other general-purpose OS → Ubuntu** und dann das Image für Ihr Raspberry-Pi-Modell.

   .. image:: img/imager_os.png
      :width: 90%

   .. tip::

      Nicht jedes System ist für jede Platine verfügbar. Fehlt Ihre Version, prüfen Sie die getesteten Kombinationen in :doc:`/compatible_os`. Im Zweifel nehmen Sie Raspberry Pi OS – das läuft auf allen unterstützten Modellen.

#. Wählen Sie unter **Choose Storage** Ihre MicroSD-Karte.

   .. image:: img/imager_storage.png
      :width: 90%

#. Klicken Sie auf **Next**. Jetzt können Sie das System anpassen (nächster Abschnitt) oder diesen Schritt überspringen.

   .. note::

      * Wenn Sie Monitor, Tastatur und Maus direkt am Raspberry Pi anschließen, können Sie **SKIP CUSTOMISATION** wählen.
      * Für den *headless*-Betrieb (Fernzugriff über WLAN) müssen Sie die Anpassungen ausfüllen – sonst können Sie sich später nicht remote anmelden.

   .. image:: img/imager_custom_skip.png
      :width: 90%

-------------------

.. _imager_custom:

3. Betriebssystem anpassen
------------------------------------------

.. tip::

   Tragen Sie Hostname, Benutzername und Passwort ein und notieren Sie sie. Sie brauchen sie später für die Anmeldung am Raspberry Pi. Wenn Sie diesen Schritt überspringen, fragt Raspberry Pi OS beim ersten Start nach Benutzer und Passwort.

#. **Hostname festlegen**

   * Geben Sie Ihrem Raspberry Pi einen eindeutigen Namen, zum Beispiel ``my-pi``.
   * Erreichbar ist er später als ``hostname.local``, zum Beispiel ``my-pi.local``.

   .. image:: img/imager_custom_hostname.png
      :width: 90%

#. **Regionale Einstellungen**

   * Wählen Sie Ihr Land; Zeitzone und Tastaturlayout werden passend gesetzt.
   * Passen Sie sie bei Bedarf an und klicken Sie auf **Next**.

   .. image:: img/imager_custom_local.png
      :width: 90%

#. **Benutzername und Passwort setzen**

   Legen Sie das Konto an, mit dem Sie sich am Raspberry Pi anmelden.

   .. image:: img/imager_custom_user.png
      :width: 90%

#. **WLAN konfigurieren**

   * Tragen Sie Ihre WLAN-**SSID** (Netzwerkname) und das **Passwort** ein.
   * Der Raspberry Pi verbindet sich beim ersten Start automatisch mit diesem Netzwerk.

   .. image:: img/imager_custom_wifi.png
      :width: 90%

#. **SSH aktivieren (optional, empfohlen)**

   * Mit SSH melden Sie sich vom Computer aus an, ohne Monitor.
   * Die Anmeldung erfolgt mit Benutzername und Passwort oder mit SSH-Schlüsseln.

   .. image:: img/imager_custom_ssh.png
      :width: 90%

#. **Raspberry Pi Connect aktivieren (optional)**

   Mit Raspberry Pi Connect öffnen Sie den Desktop des Raspberry Pi in einem Webbrowser.

   * Aktivieren Sie **Raspberry Pi Connect** und klicken Sie auf **OPEN RASPBERRY PI CONNECT**.

     .. image:: img/imager_custom_connect.png
        :width: 90%

   * Die Website öffnet sich im Browser. Melden Sie sich mit Ihrem Raspberry-Pi-ID-Konto an oder registrieren Sie sich.

     .. image:: img/imager_custom_open.png
        :width: 90%

   * Erstellen Sie auf der Seite **New auth key** einen einmaligen Schlüssel.

     * Gehört Ihr Konto keiner Organisation an, wählen Sie **Create auth key and launch Raspberry Pi Imager**.
     * Gehören Sie zu Organisationen, wählen Sie zuerst eine aus.
     * Der Raspberry Pi muss eingeschaltet und mit dem Internet verbunden sein, bevor der Schlüssel abläuft.

     .. image:: img/imager_custom_authkey.png
        :width: 90%

   * Ihr Browser fragt möglicherweise, ob der Imager geöffnet werden darf – erlauben Sie es.

     * Der Imager öffnet sich im Tab Raspberry Pi Connect und zeigt das Token.
     * Wird das Token nicht automatisch übernommen, öffnen Sie auf der Connect-Seite den Abschnitt **Having trouble?**, kopieren Sie das Token und fügen Sie es im Imager ein.

     .. image:: img/imager_custom_connect_token.png
        :width: 90%

-------------------

4. OS-Image schreiben
-----------------------------

#. Prüfen Sie die Einstellungen und klicken Sie auf **WRITE**.

   .. image:: img/imager_writing.png
      :width: 90%

#. Enthält die Karte bereits Daten, warnt der Imager, dass alles gelöscht wird. Prüfen Sie das Laufwerk und klicken Sie auf **I UNDERSTAND, ERASE AND WRITE**.

   .. image:: img/imager_erase.png
      :width: 90%

#. Warten Sie, bis Schreiben und Prüfen abgeschlossen sind. Der Imager zeigt **Write complete!**, die Karte wird automatisch ausgeworfen.

   .. image:: img/imager_finish.png
      :width: 90%

#. Nehmen Sie die Karte heraus, stecken Sie sie in den Steckplatz auf der Unterseite des Raspberry Pi und schließen Sie das Netzteil an.

   .. image:: img/os_sd_to_pi.jpg
      :width: 70%

   .. tip::

      Der erste Start dauert einige Minuten, und der Raspberry Pi startet dabei ein- oder zweimal selbst neu. Das ist normal – ziehen Sie den Stecker nicht.
