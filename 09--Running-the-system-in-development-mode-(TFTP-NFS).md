# TFTP server setup

Nedded Ubuntu-16.10 packages:

<pre>
sudo apt-get install xinetd tftpd
</pre>

*/etc/xinetd.d/tftpd:*

<pre>
service tftp
{
    protocol        = udp
    port            = 69
    socket_type     = dgram
    wait            = yes
    user            = nobody
    server          = /usr/sbin/in.tftpd
    server_args     = /srv/tftp
    disable         = no
}
</pre>

Create TFTP download directory as specified above:

<pre>
sudo mkdir /srv/tftp
sudo chmod -R 777 /srv/tftp
sudo chown -R nobody /srv/tftp
</pre>

Restart TFTP service:

<pre>
sudo service xinetd restart
</pre>

# NFS server setup

Needed Ubuntu-16.10 packages:

<pre>
sudo apt-get install nfs-kernel-server
</pre>

Create a NFS rootfs to be mounted from CUPID:
<pre>
sudo mkdir /rootfs
</pre>

Add the following entry to */etc/exports*:
<pre>
/rootfs 192.168.1.1(rw, no_subtree_check, no_root_squash)
</pre>

Restart the NFS service:

<pre>
service nfs-server restart
</pre>
# Redboot configuration

<pre>
RedBoot> fconfig
Run script at boot: true
Boot script:
.. fis load kernel
.. exec -c "console=ttymxc0 ubi.mtd=rootfs root=ubi0:root rootfstype=ubifs"
Enter script, terminate with empty line
>> net
>> load -r -v -b 0x80100000 -h 192.168.1.100 linuximage
>> exec -c "console=ttymxc0 root=/dev/nfs rw nfsroot=192.168.1.100:/rootfs"
>> [ENTER]
[...]
Update RedBoot non-volatile configuration - continue (y/n) y
</pre>