# Needed Ubuntu-16.10 packages for boot2qt compilation 
<pre>
sudo apt-get install gawk curl git-core diffstat unzip p7zip-full texinfo \
gcc-multilib build-essential chrpath libsdl1.2-dev xterm gperf bison \
g++-multilib
</pre>

# Prepare the build

<pre>
mkdir -p ~/yocto_schulung/build
cd ~/yocto_schulung
git clone https://github.com/bkana/Anboard.git
cd ~/yocto_schulung/build
../build/meta-boot2qt/b2qt-init-build-env list-devices # show possible platform
../build/meta-boot2qt/b2qt-init-build-env init --device anboard
export MACHINE=anboard   # set the machine
source ./setup-environment.sh # shell environment set up for builds.
</pre>

# Check available OS image types

<pre>
bitbake-layers show-recipes "*-image-*"
</pre>

*NOTE:* This does not list the standard boot2qt images, since they do not match the *-image-* pattern.

# Get a package list of an OS image (e.g. core-image-minimal)

<pre>
bitbake-layers show-recipes "*-image-*" # Show possible images to bake. Without "*-images-*", it shows ALL recipes
bitbake -g core-image-minimal && cat recipe-depends.dot | grep -v -e '-native' | grep -v digraph | grep -v -e '-image' | awk '{print $1}' | sort | uniq
</pre>

# Just patch the kernel

<pre>
bitbake virtual/kernel -c patch
</pre>

# Clean the kernel

<pre>
bitbake virtual/kernel -c clean
</pre>

# Call menuconfig

<pre>
bitbake virtual/kernel -c devshell
</pre>

A new window appears

<pre>
make menuconfig # we are in a Yocto devshell ARCH, CROSS_COMPILE are already set by setup-environment
... (proceed as usual)
</pre>

# Build kernel, DTB, modules

<pre>
bitbake virtual/kernel
</pre>

# Check available linux build steps

<pre>
bitbake virtual/kernel -c list-tasks
</pre>

# Build core-image-minimal

<pre>
bitbake core-image-minimal # OS image
bitbake core-image-base -c populate_sdk # toolchain matching core-image-minimal
</pre>

*Note:* You can also create a common toolchain with:

<pre>
bitbake meta-toolchain
</pre>

# Build Boot2Qt image

<pre>
bitbake b2qt-embedded-qt5-image
</pre>

# Build the and install  the SDK on Ubuntu-16.10 development host

<pre>
bitbake meta-toolchain-b2qt-embedded-qt5-sdk # build toolchain installer script
./tmp/deploy/sdk/b2qt-x86_64-meta-toolchain-b2qt-embedded-qt5-sdk-cupid.sh # install toolchain
(accept default settings)
</pre>


# Links
* Boot2Qt compilation: http://doc.qt.io/QtForDeviceCreation/qtee-custom-embedded-linux-image.html
* Useful bitbake commands: https://community.nxp.com/docs/DOC-94953
* About Yocto images: https://community.nxp.com/docs/DOC-95421