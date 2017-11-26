# Steps to add a new company layer

1. Create a new directory: https://github.com/difitec/cupid/tree/master/meta-boot2qt/meta-kruess
1. Add the new layer to Yocto BSP: https://github.com/difitec/cupid/commit/f0c832e60c91d7a4c4dff1cf0a9b95afbe3eca56#diff-8c60d810e20b53a06bc190cd86eaa3ea
1. Add a layer configuration with the *highest* priority (21). This gives out recepies priority over the same recipes in other layers and we can overwrite them locally: https://github.com/difitec/cupid/commit/f0c832e60c91d7a4c4dff1cf0a9b95afbe3eca56#diff-550cdf75a07951b499417c38ef54f2b4

# Links

Complete Issue: https://github.com/difitec/cupid/issues/2 