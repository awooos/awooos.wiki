# Brainstorming

General architecture:

* Kernel
  * Bootstrap: get you from the bootloader to starting the kernel.
    * On x86-32, this is consists of nothing but the multiboot header and calling the kernel initialization function.
  * Modules: having kernel modules allows for implementing e.g. UART support through the entire boot process, and the Service Manager. For simplicity purposes, these would not be distinct processes.
* Services
  * Controlled by the Service Manager kernel module.
  * Are distinct processes.
  * Should there be different permissions levels? I'm leaning towards yes. Maybe no at first, and add them later.
    * E.g., kernel services, driver services, user services, etc.