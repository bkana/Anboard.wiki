# Add a copy of boot2qt Pyro to our BSP

<pre>
git clone http://code.qt.io/cgit/yocto/meta-boot2qt.git/ # clone meta-boot2qt packages
git clone https://github.com/bkana/Anboard.git # clone bkana packages
</pre>

# Setup git Username and E-mail

Before we commit anything to the new BSP git project we have to setup git with our personal developer settings:

<pre>
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
</pre>

See: https://git-scm.com/book/be/v2/%D0%9F%D0%B5%D1%80%D1%88%D1%8B%D1%8F-%D0%BA%D1%80%D0%BE%D0%BA%D1%96-First-Time-Git-Setup

# Some notes about Boot2Qt

* Boot2Qt is NOT a standard Yocto source tree itself. It rather creates a Yocto source tree customized to your target machine with a shellscript: https://github.com/bkana/Anboard/blob/master/meta-boot2qt/b2qt-init-build-env
* It takes the device as parameter.
* It fetches a bunch of Yocto layers with the *repo* tool configured by a manifest.xml: https://github.com/bkana/Anboard/blob/master/meta-boot2qt/scripts/manifest.xml
* Repo is the standard tool to create a BSP source tree out of different git repositories. It is also used by Android builds.

# Links
* Boot2Qt compilation: http://doc.qt.io/QtForDeviceCreation/qtee-custom-embedded-linux-image.html
* How Repo works: https://harrow.io/blog/using-repo-to-manage-complex-software-projects/
