# Config

- GRegisterCount:       general register count
- GRegisterSize:        general register size (in bytes)
- RoRegisterCount:      read-only register count
- RoRegisterSize:       read-only register size (in bytes)
- WoRegisterCount:      write-only register count
- WoRegisterSize:       write-only register size (in bytes)

- PeripheralRamSize:    size of peripheral RAM

# Registers

- r0/zero:                  [GRegisterSize] byte wide general purpose register always tied to zero
- r1-r[GRegisterCount-1]:   [GRegisterSize] byte wide general purpose registers
- a0-a[RoRegisterCount-1]:  [RoRegisterSize] byte wide read-only registers
- x0-x[WoRegisterCount-1]:  [WoRegisterSize] byte wide write-only registers
- ip:                       

# Memory

- 0x0000-0x3ffd:                        program code segment
- 0x3ffe-0x3fff:                        interrupt handler address
- 0x4000-0x7fff:                        general purpose RAM
- 0x8000-[0x8000+PeripheralRamSize]:    peripheral RAM

# Interrupt

