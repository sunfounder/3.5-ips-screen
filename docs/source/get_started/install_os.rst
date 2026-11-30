.. include:: /index.rst
   :start-after: start_hello_message
   :end-before: end_hello_message

.. _install_os:

2. Install the Operating System
===========================================

This section guides you through installing a compatible operating system on your Raspberry Pi.  
Different systems are supported depending on your Raspberry Pi model and use case.

.. note::

    The unified driver (v1.0.10) supports Raspberry Pi 5, 4B, 3B / 3B+, and Zero 2 W. The supported and verified systems are:

    * For **Raspberry Pi OS**:

      - Trixie Desktop (64-bit), kernel 6.18.50
      - Trixie Lite (64-bit, no desktop), kernel 6.18.50
      - Bookworm Desktop (64-bit), kernel 6.12.109

    * For **Ubuntu**:

      - Ubuntu 26.10 for Raspberry Pi, kernel 7.3.0-1003-raspi (supported since driver v1.0.8)

    * For **Kali Linux**:

      - Kali Linux 2026.3 (X11 desktop), kernel 6.12.34

    RetroPie is not a supported target of the current driver. For a full compatibility matrix, see :doc:`/compatible_os`.

.. toctree::
    :maxdepth: 1

    install_rpi_os
    install_other_os
