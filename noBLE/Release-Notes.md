# Version 26.12.16

<br>

## New Features

### Zwift Proto Service Emulation

When noBLE is paired with an FTMS-compatible indoor trainer that does not have native support for the Zwift Proto Service, noBLE can add a mock Zwift Proto Service using the FTMS as the back-end.  

The emulation of the Zwift Proto Service is good enough to spoof both the Zwift and RealVelo apps into believing they are connected to a "Zwift Ready" indoor trainer, enabling the virtual gear shifting feature on those apps.

### FTMS Emulation Using Tacx FE-C Service

When noBLE is paired with an old indoor trainer that does not support the Fitness Machine Service (FTMS), but sopports the Tacx FE-C Service, noBLE can add a mock FTMS using FE-C as the back end.  

This feature allows old trainers to work with virtual cycling apps, such as MyWhoosh, which require FTMS.

### Enhanced Virtual Shifting

noBLE's implementation of virtual gear shifting has been improved to provide a better "ride feel" while riding downhill.

Added new config setting to prevent noBLE from pairing with a gear shift controller device, when the virtual cycling app (RealVelo, Zwift) is in charge of issuing the gear shifts.

<br>

## Issues Fixed

* Increased the Supervisor Timeout of the outbound BLE connections, to reduce the chance of connection drops when the BLE sensor has a low battery level and is dual-paired over BLE and ANT+.

* When noBLE is bridging a crank cadence sensor, replace the cadence value sent by the indoor trainer in the Indoor Bike Data notifications, with he cadence value computed from the Crank Revolution Data sent by the cadence sensor in its CSCM notifications.

* To reduce the latency of a DIRCON transaction that causes the app configuration to be saved in NVRAM, write the data to NVRAM after noBLE sends out the DIRCON response message.

* The SHIMANO_2X12_46_30_11_36 gravel drivetrain was incorrectly defined as a 1x12, preventing the user from switching chainrings.



