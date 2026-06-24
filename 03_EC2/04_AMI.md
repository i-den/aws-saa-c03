# Amazon Machine Images (AMI)

## General

Specific to:

- Region
- Operating System
- Processor architecture
- Root volume type
  - Amazon EBS-backed AMI
  - Amazon S3-backed AMI
- Virtualization type

### Difference between Amazon EBS-backed AMI and Amazon S3-backed AMI

| Characteristic | Amazon EBS-backed AMI | Amazon S3-backed AMI |
|---|---|---|
| Root volume | EBS volume | S3 stored template |
| Boot time | Usually < 1 minute | Usually < 5 minutes |
| Data persistence  | By default, the root volume is deleted when the instance terminates.* Data on any other EBS volumes persists after instance termination by default. | Data on any instance store volumes persists only during the life of the instance. |
| Stopped state | Can be in a stopped state. Even when the instance is stopped and not running, the root volume is persisted in Amazon EBS. | Cannot be in a stopped state; instances are running or terminated. |
| Modifications | The instance type, kernel, RAM disk, and user data can be changed while the instance is stopped. | Instance attributes are fixed for the life of an instance. |
| Charges | You're charged for instance usage, EBS volume usage, and storing your AMI as an EBS snapshot. | You're charged for instance usage and storing your AMI in Amazon S3. |
| AMI creation/bundling | Uses a single command/call | Requires installation and use of AMI tools |

### Virtualization types

Paravirtual (PV)

- PV AMIs boot with a special boot loader called PV-GRUB, which starts the boot cycle and then chain loads the kernel specified in the menu.lst file on your image. Paravirtual guests can run on host hardware that does not have explicit support for virtualization
- can't take advantage of special hardware extensions such as enhanced networking or GPU processing

Hardware Virtual Machine (HVM)

- presented with a fully virtualized set of hardware and boot by executing the master boot record of the root block device of your image.
- This virtualization type provides the ability to run an operating system directly on top of a virtual machine without any modification, as if it were run on the bare-metal hardware
- The Amazon EC2 host system emulates some or all of the underlying hardware that is presented to the guest.
- All current generation instance types support HVM AMIs
- HVM guests can take advantage of hardware extensions that provide fast access to the underlying hardware on the host system. They are required to use enhanced networking and GPU processing. To pass through instructions to specialized network and GPU devices, the OS must have access to the native hardware platform, and HVM virtualization provides this access
