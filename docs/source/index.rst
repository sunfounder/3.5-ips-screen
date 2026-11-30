.. start_hello_message

.. note::

    Hallo und herzlich willkommen in der SunFounder Raspberry Pi-, Arduino- und ESP32-Enthusiasten-Community auf Facebook! Tauschen Sie sich mit Gleichgesinnten aus und vertiefen Sie Ihr Wissen rund um Raspberry Pi, Arduino und ESP32.

    **Warum beitreten?**

    - **Experten-Support**: Lösen Sie technische Fragen und Probleme mit Unterstützung unserer Community und unseres Teams.
    - **Lernen & Teilen**: Tauschen Sie Tipps und Tutorials aus und erweitern Sie Ihre Fähigkeiten.
    - **Exklusive Einblicke**: Erhalten Sie frühzeitigen Zugang zu neuen Produkten und Vorschauen.
    - **Sonderrabatte**: Profitieren Sie von exklusiven Angeboten auf unsere neuesten Produkte.
    - **Aktionen & Gewinnspiele**: Nehmen Sie an saisonalen Aktionen und Verlosungen teil.

    👉 Bereit, mit uns zu entdecken und zu entwickeln? Klicken Sie auf [|link_sf_facebook|] und treten Sie noch heute bei!

.. end_hello_message

3,5-Zoll 480×320 IPS Touchscreen
==============================================


.. image:: img/3.5_ips_screen.jpg
    :width: 500


Der 3,5-Zoll 480×320 IPS-Touchscreen bietet große Betrachtungswinkel, satte 65K Farben und eine reaktionsschnelle Touchsteuerung. Er wird direkt auf die 40-polige GPIO-Leiste des Raspberry Pi gesteckt – ohne zusätzliche Kabel – und läuft unter Raspberry Pi OS, Ubuntu und Kali Linux mit dem einheitlichen SunFounder-Treiber: ein Installationsbefehl, automatische Touch-Kalibrierung, Bildschirmrotation, integrierter Selbsttest und saubere Deinstallation. Er passt auf Raspberry Pi 5, 4B, 3B, 3B+ und Zero 2W und eignet sich als Zweitbildschirm am Desktop, als tragbares Terminal oder als Anzeige für DIY-Projekte.

**Eigenschaften**

* 320×480 Auflösung – Klare und detailreiche Darstellung für kompakte Projekte (im Querformat 480×320).
* IPS-Technologie – Große Betrachtungswinkel mit lebendigen und präzisen Farben.
* Hochgeschwindigkeits-SPI (bis zu 125 MHz) – Flüssige und reaktionsschnelle Anzeige.
* Resistiver Touch – Einzelpunkt-Touch, zuverlässig und präzise.
* 40-polige GPIO-Schnittstelle – Direkt aufgesteckt, ohne Verkabelung und ohne Zusatzkabel.
* Breite Kompatibilität – Läuft mit Raspberry Pi 5, 4B, 3B, 3B+ und Zero 2W.
* Mehrere Betriebssysteme – Raspberry Pi OS (Bookworm / Trixie), Ubuntu und Kali Linux.
* Ein einziges Installationsskript – Es erkennt System und Kernel, installiert den passenden Treiber und die ``sf-tft``-Werkzeuge für Kalibrierung, Rotation, Selbsttest und Deinstallation.
* Integrierte EDID – Der Bildschirm meldet sich beim System als SFN / MHS35-IPS mit einem 480×320@30-Modus und wird dadurch wie ein normaler Bildschirm erkannt.

.. note::

   Unter **Wayland** (Standard-Desktop von Raspberry Pi OS) arbeitet der 3,5''-Bildschirm als zweiter Ausgang – der HDMI-Monitor kann angeschlossen bleiben.

   Auf reinen **X11**-Systemen (z. B. Kali) nutzt der Treiber den fbdev-Einzelbildschirmmodus; es kann immer nur eine Anzeige verwendet werden.

.. toctree::
    :maxdepth: 2
    
    About this Kit <self>
    get_started/get_started
    compatible_os
    hardware_introduction
    appendix/appendix
    faq


Urheberrechtshinweis
--------------------------

Alle Inhalte dieses Handbuchs, einschließlich, aber nicht beschränkt auf Texte, Bilder und Code, sind Eigentum der Firma SunFounder. Die Nutzung ist ausschließlich für persönliches Lernen, Forschung, Unterhaltung oder andere nicht-kommerzielle bzw. gemeinnützige Zwecke im Rahmen der geltenden Gesetze und Urheberrechtsbestimmungen gestattet, ohne die Rechte des Autors oder anderer Rechteinhaber zu verletzen. Für jede kommerzielle Nutzung ohne Genehmigung behält sich das Unternehmen rechtliche Schritte vor.
