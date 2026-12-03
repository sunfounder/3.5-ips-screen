.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message
   
.. _install_os:

2. Install the Operating System
===================================

A Raspberry Pi has no built-in storage: it starts from a **microSD card**. So the first step is to write an operating system (OS) onto that card.

You will do it with **Raspberry Pi Imager**, a free tool for Windows, macOS, and Linux. It downloads the system, writes it to the card, and sets up things like Wi-Fi and the login for you.

.. note::

   Writing the image **erases everything** on the microSD card. Back up any files you still need before you start.

Supported Models and OS Versions
-------------------------------------

.. warning::

   * This guide applies only to the models and OS versions listed below.
   * Using other versions may cause the 3.5'' IPS screen to not work properly after driver installation.

* **Supported models**: Raspberry Pi 5, Raspberry Pi 4 Model B, Raspberry Pi 3B / 3B+, Raspberry Pi Zero 2 W

* **Verified OS versions**:

  - **Trixie Desktop (64-bit)** — kernel 6.18.50
  - **Trixie Lite (64-bit, no desktop)** — kernel 6.18.50
  - **Bookworm Desktop (64-bit)** — kernel 6.12.109, |link_bookwarm_250513|

    Not sure which one to choose? Pick **Trixie Desktop**. It includes the graphical desktop, which makes the next steps much easier. Choose **Lite** only if you do not need a desktop at all.

Required Components
------------------------------

* A computer (Windows, macOS, or Linux) with an SD card reader
* A microSD card (16GB or larger; recommended: SanDisk, Samsung)

-------------------

1. Install Raspberry Pi Imager
-------------------------------------------

#. Visit the official Raspberry Pi Imager download page: |link_rpi_imager| and download the version for your computer.

   .. image:: img/imager_download.png
      :width: 70%

#. Install it by following the on-screen instructions (language, install location, confirmation), then start **Raspberry Pi Imager**.

   .. image:: img/imager_install.png
      :width: 90%

--------------------------------------

2. Flash the OS to the microSD Card
------------------------------------------------

#. Insert the microSD card into your computer with a card reader. Back up any important data first — the card will be erased.

   .. image:: img/insert_sd.png
      :width: 90%

#. Open Raspberry Pi Imager and click **Choose Device**. Select your board, for example **Raspberry Pi 5** or **Raspberry Pi 4**.

   .. image:: img/imager_device.png
      :width: 90%

#. Click **Choose OS** and pick the system:

   * **Trixie** (recommended): choose **Raspberry Pi OS (64-bit)**.
   * **Bookworm**: choose **Raspberry Pi OS (Other) → Raspberry Pi OS (Legacy, 64-bit)**.
   * **Ubuntu**: choose **Other general-purpose OS → Ubuntu**, then pick the image that matches your Raspberry Pi model.
   * **Kali**: choose **Other specific-purpose OS → Kali Linux**, then pick the image that matches your Raspberry Pi model.

   .. image:: img/imager_os.png
      :width: 90%

   .. tip::

      Not every system is available for every board. If your version is missing, check the tested versions in :doc:`/compatible_os`. When in doubt, use Raspberry Pi OS — it works on all supported models.

#. Under **Choose Storage**, select your microSD card.

   .. image:: img/imager_storage.png
      :width: 90%

#. Click **Next**. You can now customise the system (next section) or skip it.

   .. note::

      * If you will connect a monitor, keyboard, and mouse directly to your Raspberry Pi, you may click **SKIP CUSTOMISATION**.
      * If you plan to use the Raspberry Pi *headless* (remote access over Wi-Fi), complete the customisation settings — otherwise you will not be able to log in remotely.

   .. image:: img/imager_custom_skip.png
      :width: 90%

-------------------

.. _imager_custom:

3. OS Customisation Settings
------------------------------------------

.. tip::

   Fill in a hostname, a username, and a password, and write them down. You will need them to log in on the Raspberry Pi later. If you skip this step, Raspberry Pi OS will ask you to create a user on the first boot.

#. **Set Hostname**

   * Give your Raspberry Pi a unique name, for example ``my-pi``.
   * You can later reach it as ``hostname.local``, for example ``my-pi.local``.

   .. image:: img/imager_custom_hostname.png
      :width: 90%

#. **Set Localisation**

   * Choose your country, and the time zone and keyboard layout will follow.
   * Adjust them if needed, then click **Next**.

   .. image:: img/imager_custom_local.png
      :width: 90%

#. **Set Username & Password**

   Create the account you will use to log in to the Raspberry Pi.

   .. image:: img/imager_custom_user.png
      :width: 90%

#. **Configure Wi-Fi**

   * Enter your Wi-Fi **SSID** (network name) and **password**.
   * The Raspberry Pi connects to this network automatically on first boot.

   .. image:: img/imager_custom_wifi.png
      :width: 90%

#. **Enable SSH (Optional but Recommended)**

   * SSH lets you log in from your computer without a monitor.
   * You can log in with your username and password, or with SSH keys.

   .. image:: img/imager_custom_ssh.png
      :width: 90%

#. **Enable Raspberry Pi Connect (Optional)**

   Raspberry Pi Connect lets you open the Raspberry Pi desktop in a web browser.

   * Turn on **Raspberry Pi Connect**, then click **OPEN RASPBERRY PI CONNECT**.

     .. image:: img/imager_custom_connect.png
        :width: 90%

   * The Raspberry Pi Connect website opens in your browser. Log in with your Raspberry Pi ID account, or sign up if you do not have one yet.

     .. image:: img/imager_custom_open.png
        :width: 90%

   * On the **New auth key** page, create a one-time auth key.

     * If your Raspberry Pi ID account is not part of an organisation, select **Create auth key and launch Raspberry Pi Imager**.
     * If you belong to one or more organisations, choose one first, then create the key.
     * Make sure the Raspberry Pi is powered on and connected to the internet before the key expires.

     .. image:: img/imager_custom_authkey.png
        :width: 90%

   * Your browser may ask whether to open Raspberry Pi Imager — allow it.

     * Imager opens on the Raspberry Pi Connect tab and shows the authentication token.
     * If the token is not filled in automatically, open the **Having trouble?** section on the Raspberry Pi Connect page, copy the token, and paste it into Imager.

     .. image:: img/imager_custom_connect_token.png
        :width: 90%

-------------------

4. Write the OS Image
-----------------------------

#. Review your settings and click **WRITE**.

   .. image:: img/imager_writing.png
      :width: 90%

#. If the card already contains data, Imager warns that everything on it will be erased. Check that you selected the correct drive, then click **I UNDERSTAND, ERASE AND WRITE**.

   .. image:: img/imager_erase.png
      :width: 90%

#. Wait for writing and verification to finish. Imager shows **Write complete!**, and the card is ejected automatically so you can remove it safely.

   .. image:: img/imager_finish.png
      :width: 90%

#. Remove the microSD card and insert it into the slot on the underside of the Raspberry Pi, then connect the power supply.

   .. image:: img/os_sd_to_pi.jpg
      :width: 70%

   .. tip::

      The first boot takes a few minutes, and the Raspberry Pi may restart once or twice by itself. This is normal — do not unplug it.
