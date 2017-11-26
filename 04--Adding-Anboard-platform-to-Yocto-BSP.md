The following steps were necessary to add the new Anboard platfrom to our BSP:

1. Add the 'anboard' platform to the Boot2Qt init script: https://github.com/bkana/Anboard/commit/9a43fc45d0a37329ccc12e5700531fd16efda874#diff-075aa82e87d29308d1bb0eb8211332e2
1. Add a Anboard distro configuration: https://github.com/bkana/Anboard/commit/9a43fc45d0a37329ccc12e5700531fd16efda874#diff-e4f0d12be6fedf0ec48d22ea89a000d9
1. Add a new machine configuration for Anboard: https://github.com/bkana/Anboard/commit/9a43fc45d0a37329ccc12e5700531fd16efda874#diff-a311e791d374e50a7b914e21b91db13f
    1. The compiler tune flags must be setup for 'arm1136jf-s' since the i.MX6 is using this ARM core.
    1. We use the existing 'linux-fslc' kernel recipes from 'meta-freescale'.
    1. We tell the kernel build our device tree blob name.
    1. We tell the kernel that we want a zImage to be build, since, RedBoot cannot handle uImages.
1. Since we created new machine overrides in the conf file 'mx3:mx35', various recipes have to match the compatibility (kernel, u-boot, ...).

# FIXME:
1. Can Yocto kernel build append the device tree blob to the kernel, or do we need to append it in deploy?

Links:
* Complete Issue:  https://github.com/bkana/Anboard/issues/1


  
