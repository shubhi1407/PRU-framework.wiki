### **Continued from previous post**

This project built on top of the existing pruss_remoteproc driver, extending it further. The remoteproc framework by linux provides a general implementation for primarily these 4 components:

1. Power up remoteprocessor
2. Boot processor with firmware image (only elf format is supported as of now)
3. Handle all resources provided in resource table ( with help of user provided functions where platform
specific implementations are required. Ex interrupt controllers, power management register configs etc )
4. Shutdown remoteprocessor.

We will not delve into the workings of remoteproc. It is well explained in [this](https://www.kernel.org/doc/Documentation/remoteproc.txt) kernel doc and platform specific implementations can be found [here](https://github.com/beagleboard/linux/tree/3.14/drivers/remoteproc)

To move further, a brief explanation of resource table is in line.
Simply put, resource table is structure published in the remote processor's firmware (specifically ".resource_table" ELF section ) to tell it about the resources available to it along with some configuration data for each resource (since we are not having complex auto-discovery mechanisms here). Now the question arises, What are resources ? Resource can range from memory carveouts dedicated for this processor,allocated vrings to custom resource such as interrupt controllers. All this explained in detail in this excellent [file](https://git.ti.com/pru-software-support-package/pru-software-support-package/blobs/master/include/rsc_types.h)