### **Continued from previous post**

This project built on top of the existing pruss_remoteproc driver, extending it further. The remoteproc framework by linux provides a general implementation for primarily these 4 components:

1. Power up remoteprocessor
2. Boot processor with firmware image (only elf format is supported as of now)
3. Handle all resources provided in resource table ( with help of user provided functions where platform
specific implementations are required. Ex interrupt controllers, power management register configs etc )
4. Shutdown remoteprocessor. 