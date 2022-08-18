# ACL

This file contains information about DLC definition.

```text
File Header
    0x00h 4     ID "ACL" (0x004C4341)
    0x04h 4     DLC Count
    0x08h 4     DLC List Offset (Offset from ACL+0)
    0x0Ch 4*N   DLC Info

DLC Info
    0x00h 2     DLC Index
    0x02h 2     DLC ID
```