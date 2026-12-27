# Libvirt XML & CPU Pinning Reference

## CPU Terms

- **Physical core:** An execution unit with its own private L1 and L2 caches.
- **Hardware thread (SMT / Hyper-Threading):** Lets one physical core expose 2 concurrent execution streams sharing its L1/L2 cache.
- **Logical CPU:** The OS's name for each enabled hardware thread (`cpuset` indices in libvirt). On a 16-core/32-thread Ryzen 9 7950X, logical CPUs `0–15` are the first thread of each core and `16–31` are their SMT siblings (e.g., core `8` = `[8, 24]`).
- **CCD (Core Complex Die):** A physical chiplet on multi-chiplet CPUs, each with its own shared L3 cache. On a 7950X:
  - **CCD0:** cores `0–7` (logical CPUs `0–7, 16–23`), L3 cache `#0`.
  - **CCD1:** cores `8–15` (logical CPUs `8–15, 24–31`), L3 cache `#1`.
  - Keeping all VM vCPUs on one CCD avoids cross-chiplet (Infinity Fabric) cache latency and isolates host workloads on the other CCD.
- **vCPU:** A virtual CPU exposed to the guest OS, backed by a host Linux thread in `qemu-system-x86_64`.

## `<cputune>` Pinning

Pinning restricts which host logical CPUs QEMU threads may run on; it does **not** lock the host OS out of those CPUs.

- **`<vcpupin vcpu="N" cpuset="..."/>`**: Pins guest vCPU `N` to host logical CPU(s). Pin 1:1 on dedicated logical CPUs paired by SMT siblings (`<topology cores='8' threads='2'/>`).
- **`<emulatorpin cpuset="..."/>`**: Pins QEMU's main helper threads (virtual devices, timers, interrupts, SPICE input). Place on host cores separate from vCPUs so guest load cannot starve QEMU.
- **`<iothreadpin iothread="1" cpuset="..."/>`**: Pins QEMU's virtual disk I/O thread (`virtio-scsi`). Place on host cores separate from vCPUs.
- **Fallback rule:** When `<emulatorpin>` is set, any vCPU without its own `<vcpupin>` inherits `<emulatorpin>`'s `cpuset`. Always provide a `<vcpupin>` for every vCPU `0..N-1`.

## Key XML Gotchas

- **`<feature policy='disable' name='svm'/>`** (AMD; `vmx` on Intel): Disables nested virtualization in the guest. Prevents Windows 11 from booting its own nested Hyper-V/VBS hypervisor inside KVM (which causes severe VM-exit/TLB-flush overhead). Trade-off: disables WSL 2 and Windows Hyper-V; WSL 1 still works.
- **`<feature policy='disable' name='hypervisor'/>`**: Hides the CPUID hypervisor bit, which causes Windows to ignore all `<hyperv>` (`hv-*`) enlightenments. Omit unless an app specifically checks that bit (NVIDIA passthrough only needs `<vendor_id>` + `<kvm><hidden state='on'/></kvm>`).
- **`<backingStore/>` on qcow2 overlays:** An empty `<backingStore/>` explicitly terminates the backing chain (`backing: null` in QEMU). Omit `<backingStore/>` so libvirt probes the qcow2 metadata and attaches the backing image automatically.
- **`<input type='keyboard' bus='usb'/>`**: Required for key repeat over SPICE/Looking Glass (QEMU's PS/2 keyboard does not generate hardware typematic repeat, whereas Windows handles repeat in software for USB HID keyboards).
