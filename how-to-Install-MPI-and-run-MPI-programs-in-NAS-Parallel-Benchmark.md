# How to install MPI and run MPI programs in NAS Parallel Benchmark? 

Suppose we have a Virtual Cluster (VC) composed of four Virtual Machines (VMs), 
namely vm1, vm2, vm3, and vm4.
I will make vm1 the head node of the VC and the NFS server.  

<pre>
mpiu0@vm1:~$ ssh-keygen 
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/mpiu0/.ssh/id_ed25519): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/mpiu0/.ssh/id_ed25519
Your public key has been saved in /home/mpiu0/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:83mZq+Qj3MXOzlNThxJ8t6wMEVJPFiYGM6jQk70SWqw mpiu0@vm1
The key's randomart image is:
+--[ED25519 256]--+
|    o o .=o*.=.  |
|   . B o  =.O . .|
|    = + .   .+.o.|
|   E o .   .. .oo|
|      . S  .o....|
|         o .o=o  |
|       . .+++. . |
|        oooo+.   |
|         .o++.   |
+----[SHA256]-----+
mpiu0@vm1:~$ 
mpiu0@vm1:~$
</pre>

<pre>
mpiu0@vm1:~$ ssh-copy-id 192.168.200.12
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/mpiu0/.ssh/id_ed25519.pub"
The authenticity of host '192.168.200.12 (192.168.200.12)' can't be established.
ED25519 key fingerprint is SHA256:c8CdPn6HChO3tYNGRkwNCG5qWVrPHM+uaJNXbj21hLY.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
mpiu0@192.168.200.12's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh '192.168.200.12'"
and check to make sure that only the key(s) you wanted were added.

mpiu0@vm1:~$ ssh-copy-id 192.168.200.13
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/mpiu0/.ssh/id_ed25519.pub"
The authenticity of host '192.168.200.13 (192.168.200.13)' can't be established.
ED25519 key fingerprint is SHA256:jjU1RJEZgKDPQpmapqvidaUxwkvlY24+m03jbq6v/E4.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
mpiu0@192.168.200.13's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh '192.168.200.13'"
and check to make sure that only the key(s) you wanted were added.

mpiu0@vm1:~$ ssh-copy-id 192.168.200.14
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/mpiu0/.ssh/id_ed25519.pub"
The authenticity of host '192.168.200.14 (192.168.200.14)' can't be established.
ED25519 key fingerprint is SHA256:3rb/6UdvZ8+pB6kwjqiMLcltQ7171ZzYQtXcVRMrnS4.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
mpiu0@192.168.200.14's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh '192.168.200.14'"
and check to make sure that only the key(s) you wanted were added.

mpiu0@vm1:~$ 
</pre>

<pre>
mpiu0@vm1:~$ sudo vi /etc/hosts
mpiu0@vm1:~$ cat /etc/hosts
127.0.0.1 localhost
192.168.200.11 vm1
192.168.200.12 vm2
192.168.200.13 vm3
192.168.200.14 vm4

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
mpiu0@vm1:~$
</pre>

<pre>
mpiu0@vm1:~$ scp /etc/hosts vm2:/home/mpiu0/hosts
The authenticity of host 'vm2 (192.168.200.12)' can't be established.
ED25519 key fingerprint is SHA256:c8CdPn6HChO3tYNGRkwNCG5qWVrPHM+uaJNXbj21hLY.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:1: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'vm2' (ED25519) to the list of known hosts.
hosts                                                                                      100%  297     1.0MB/s   00:00    
mpiu0@vm1:~$ scp /etc/hosts vm3:/home/mpiu0/hosts
The authenticity of host 'vm3 (192.168.200.13)' can't be established.
ED25519 key fingerprint is SHA256:jjU1RJEZgKDPQpmapqvidaUxwkvlY24+m03jbq6v/E4.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:4: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'vm3' (ED25519) to the list of known hosts.
hosts                                                                                      100%  297   562.3KB/s   00:00    
mpiu0@vm1:~$ scp /etc/hosts vm4:/home/mpiu0/hosts
The authenticity of host 'vm4 (192.168.200.14)' can't be established.
ED25519 key fingerprint is SHA256:3rb/6UdvZ8+pB6kwjqiMLcltQ7171ZzYQtXcVRMrnS4.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:7: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'vm4' (ED25519) to the list of known hosts.
hosts                                                                                      100%  297   707.3KB/s   00:00    
mpiu0@vm1:~$
</pre>

<pre>
mpiu0@vm1:~$ ssh vm2 sudo cp /home/mpiu0/hosts /etc/hosts
mpiu0@vm1:~$ ssh vm3 sudo cp /home/mpiu0/hosts /etc/hosts
mpiu0@vm1:~$ ssh vm4 sudo cp /home/mpiu0/hosts /etc/hosts
mpiu0@vm1:~$
</pre>

<pre>
mpiu0@vm1:~$ sudo apt install nfs-kernel-server
...
mpiu0@vm1:~$ mkdir /home/mpiu0/mpidev
mpiu0@vm1:~$ sudo vi /etc/exports
mpiu0@vm1:~$ cat /etc/exports
# /etc/exports: the access control list for filesystems which may be exported
#		to NFS clients.  See exports(5).
#
# Example for NFSv2 and NFSv3:
# /srv/homes       hostname1(rw,sync,no_subtree_check) hostname2(ro,sync,no_subtree_check)
#
# Example for NFSv4:
# /srv/nfs4        gss/krb5i(rw,sync,fsid=0,crossmnt,no_subtree_check)
# /srv/nfs4/homes  gss/krb5i(rw,sync,no_subtree_check)
#
/home/mpiu0/mpidev *(rw,sync,no_root_squash,no_subtree_check)
mpiu0@vm1:~$
mpiu0@vm1:~$ sudo systemctl restart nfs-kernel-server
mpiu0@vm1:~$ sudo systemctl enable nfs-kernel-server
Synchronizing state of nfs-kernel-server.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable nfs-kernel-server
mpiu0@vm1:~$ 
mpiu0@vm1:~$ sudo systemctl status nfs-kernel-server
● nfs-server.service - NFS server and services
     Loaded: loaded (/usr/lib/systemd/system/nfs-server.service; enabled; preset: enabled)
    Drop-In: /run/systemd/generator/nfs-server.service.d
             └─order-with-mounts.conf
     Active: active (exited) since Sun 2025-08-24 16:52:05 UTC; 52s ago
   Main PID: 3349 (code=exited, status=0/SUCCESS)
        CPU: 8ms

Aug 24 16:52:05 vm1 systemd[1]: Starting nfs-server.service - NFS server and services...
Aug 24 16:52:05 vm1 systemd[1]: Finished nfs-server.service - NFS server and services.
mpiu0@vm1:~$
</pre>

<pre>
mpiu0@vm1:~$ ssh vm2 
...
mpiu0@vm2:~$ 
mpiu0@vm2:~$ sudo apt update
mpiu0@vm2:~$ sudo apt install nfs-common
...
mpiu0@vm2:~$ 
</pre>

<pre>
mpiu0@vm2:~$ mkdir /home/mpiu0/mpidev
mpiu0@vm2:~$ sudo vi /etc/fstab
mpiu0@vm2:~$ cat /etc/fstab
LABEL=cloudimg-rootfs	/	 ext4	discard,commit=30,errors=remount-ro	0 1
LABEL=BOOT	/boot	ext4	defaults	0 2
LABEL=UEFI	/boot/efi	vfat	umask=0077	0 1
192.168.200.11:/home/mpiu0/mpidev       /home/mpiu0/mpidev      nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0
mpiu0@vm2:~$ 
mpiu0@vm2:~$ sudo reboot
</pre>

<pre>
.. repeat for vm3 vm4
</pre>

<pre>
mpiu0@vm1:~$ cd mpidev
mpiu0@vm1:~/mpidev$ wget https://www.mpich.org/static/downloads/4.3.1/mpich-4.3.1.tar.gz
tar xvf mpich-4.3.1.tar.gz
mpiu0@vm1:~/mpidev/trial2$ cd mpich-4.3.1/
mpiu0@vm1:~/mpidev/trial2/mpich-4.3.1$ ./configure --prefix=/home/mpiu0/mpidev/trial2/mpich-install 2>&1 | tee c.txt
make 2>&1 | tee m.txt
make install 2>&1 | tee mi.txt
</pre>

<pre>
PATH=/home/<USERNAME>/mpich-install/bin:$PATH ; export PATH
which mpicc
which mpiexec
</pre>

<pre>
cat machinefile2
vm1:4
vm2:4
vm3:4
vm4:4
mpiu0@vm1:~/mpidev/mpich-4.3.1$ mpiexec -f machinefile2 -n 16 ./examples/cpi
Process 0 of 16 is on vm1
Process 1 of 16 is on vm1
Process 2 of 16 is on vm1
Process 3 of 16 is on vm1
Process 8 of 16 is on vm3
Process 4 of 16 is on vm2
Process 9 of 16 is on vm3
Process 5 of 16 is on vm2
Process 12 of 16 is on vm4
Process 10 of 16 is on vm3
Process 6 of 16 is on vm2
Process 11 of 16 is on vm3
Process 7 of 16 is on vm2
Process 13 of 16 is on vm4
Process 14 of 16 is on vm4
Process 15 of 16 is on vm4
pi is approximately 3.1415926544231270, Error is 0.0000000008333338
wall clock time = 0.012944
</pre>

<pre>
sudo vi /etc/hosts
mpiu0@vm1:~/mpidev/mpich-4.3.1$ cat  /etc/hosts
127.0.0.1 localhost
192.168.200.11 vm1
192.168.200.12 vm2
192.168.200.13 vm3
192.168.200.14 vm4
10.1.2.11 mpivm1
10.1.2.12 mpivm2
10.1.2.13 mpivm3
10.1.2.14 mpivm4

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
$ ssh mpivm1
$ ssh mpivm2
ssh mpivm3
ssh mpivm4
$
</pre>

<pre>
mpiu0@vm1:~/mpidev/mpich-4.3.1$ mpiexec -f machinefile -n 16 ./examples/cpi
Process 8 of 16 is on vm3
Process 0 of 16 is on vm1
Process 4 of 16 is on vm2
Process 9 of 16 is on vm3
Process 12 of 16 is on vm4
Process 2 of 16 is on vm1
Process 5 of 16 is on vm2
Process 10 of 16 is on vm3
Process 13 of 16 is on vm4
Process 1 of 16 is on vm1
Process 6 of 16 is on vm2
Process 11 of 16 is on vm3
Process 14 of 16 is on vm4
Process 7 of 16 is on vm2
Process 15 of 16 is on vm4
Process 3 of 16 is on vm1
pi is approximately 3.1415926544231270, Error is 0.0000000008333338
wall clock time = 0.003236
mpiu0@vm1:~/mpidev/mpich-4.3.1$
</pre>


