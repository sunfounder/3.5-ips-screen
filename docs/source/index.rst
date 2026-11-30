.. start_hello_message

.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive offers on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. end_hello_message

3.5-inch 480x 320 IPS Touch Screen
==============================================


.. image:: img/3.5_ips_screen.jpg
    :width: 500


The 3.5-inch 480×320 IPS Touch Screen delivers wide viewing angles, rich 65K colors, and responsive touch control. It plugs directly into the Raspberry Pi 40-pin GPIO header—no extra cables required—and runs on Raspberry Pi OS, Ubuntu, and Kali Linux with SunFounder's unified driver: one install command, automatic touch calibration, screen rotation, a built-in self-check, and a clean uninstall. It works with Raspberry Pi 5, 4B, 3B, 3B+, and Zero 2W, and fits perfectly as a desktop secondary screen, a portable terminal, or the display of your DIY projects.

**Features**

* 320×480 Resolution – Clear and detailed display for compact projects (used as 480×320 in landscape).
* IPS Technology – Wide viewing angles with vibrant, accurate colors.
* High-Speed SPI (up to 125 MHz) – Smooth and responsive display performance.
* Resistive Touch Control – Single-point touch, reliable and precise.
* 40-Pin GPIO Interface – Direct plug-in, no wiring and no extra cables.
* Broad Compatibility – Works with Raspberry Pi 5, 4B, 3B, 3B+, and Zero 2W.
* Multiple OS Support – Raspberry Pi OS (Bookworm / Trixie), Ubuntu, and Kali Linux.
* One-Command Driver – The install script detects your system and kernel, installs the matching driver, and adds the ``sf-tft`` tools for touch calibration, rotation, self-check, and uninstall.
* Built-in EDID – The screen reports itself to the system as SFN / MHS35-IPS with a 480×320@30 mode, so it is detected like a normal display.

.. note::

   On **Wayland** (the default Raspberry Pi OS desktop) the 3.5'' screen works as a second display output, so you can keep your HDMI monitor connected at the same time.

   On pure **X11** systems (such as Kali) the driver uses the fbdev single-screen mode, and only one display can be used at a time.

.. toctree::
    :maxdepth: 2
    
    About this Kit <self>
    get_started/get_started
    compatible_os
    hardware_introduction
    appendix/appendix
    faq


Copyright Notice
--------------------------

All contents including but not limited to texts, images, and code in this manual are owned by the SunFounder Company. You should only use it for personal study,investigation, enjoyment, or other non-commercial or nonprofit purposes, under therelated regulations and copyrights laws, without infringing the legal rights of the author and relevant right holders. For any individual or organization that uses these for commercial profit without permission, the Company reserves the right to take legal action.
