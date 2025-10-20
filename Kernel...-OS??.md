# Understanding Kernels and Operating Systems

Welcome to the UESI Wiki. This page provides a foundational explanation of what a kernel is and what an 
operating system (OS) does.

----------------------------------------------------------------
# The Kernel

The kernel is the core component of any operating system. It acts as an intermediary between your computer’s hardware such as the CPU, GPU, and RAM and the software applications you use, like web browsers, media players, or messaging apps.

In UESI, as in many modern systems, the kernel is monolithic. A monolithic kernel integrates all essential OS services such as process management, memory management, device drivers, and system calls into a single executable running in privileged mode. This architecture contrasts with microkernels, where most services run in user space.

Kernels are typically implemented in low-level programming languages to squeeze out performance and gain direct hardware control. The most common languages are:

----------------------------------------------------------------
| C    UESI, Linux, Windows, BSD, Minix, Apple’s XNU kernel    |
| C++  Rarely written and ships in, Haiku, BeOS, Serenity OS   |
| ASM  UNIX, other ASM kernel's                                |
---------------------------------------------------------------- 
# The Operating System (OS)

An operating system is the software layer that enables a computer to function. It provides essential services, including managing hardware resources, executing applications, and facilitating communication between software and hardware. Mostly layered between the user space and kernel space.

Without an OS, a computer cannot operate effectively programs cannot run, devices cannot be controlled, and basic functionality like networking or file management would be unavailable. The OS essentially allows the machine to "operate" as the name intends of an OS, in a coordinated, reliable way.

In short, the kernel is the heart of the OS, and the OS is the framework that provides both users and applications to interact with the hardware safely and efficiently, if the code is memory safe at least, which barely happens.

## You CANNOT write memory safe C