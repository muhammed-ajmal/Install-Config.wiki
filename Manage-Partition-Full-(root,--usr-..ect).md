> Warning!!!!!!!!!! This method may not work properly for all directory's 
>, In this case, we are just moving user-installed application system files

`df -h`

out 

```
Filesystem      Size  Used Avail Use% Mounted on
udev            3.8G     0  3.8G   0% /dev
tmpfs           764M   12M  752M   2% /run
/dev/sda1        23G   23G     0 100% /
tmpfs           3.8G  189M  3.6G   5% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           3.8G     0  3.8G   0% /sys/fs/cgroup
/dev/sda10      9.2G  878M  7.8G  10% /var
/dev/sda11      1.9G  5.8M  1.7G   1% /tmp
/dev/sda12      305G  145G  145G  50% /home
tmpfs           764M   36K  764M   1% /run/user/1000


```

find the folders or dirc which are full

sudo du -d 1 -h <directory> | sort -rh | head -n 40

 eg:-

`sudo du -d 1 -h /usr/lib/ | sort -rh | head -n 40`

out: -

```
14G	/usr/lib/
8.2G	/usr/lib/Android
2.0G	/usr/lib/flutter
1.5G	/usr/lib/x86_64-linux-gnu
520M	/usr/lib/modules
394M	/usr/lib/jvm
284M	/usr/lib/libreoffice
184M	/usr/lib/mono
173M	/usr/lib/firefox-esr
166M	/usr/lib/chromium
94M	/usr/lib/gcc
57M	/usr/lib/firmware
47M	/usr/lib/python2.7
44M	/usr/lib/postgresql
42M	/usr/lib/python3
26M	/usr/lib/kde4
23M	/usr/lib/python3.7
23M	/usr/lib/git-core
21M	/usr/lib/monodoc
18M	/usr/lib/udev
11M	/usr/lib/systemd
11M	/usr/lib/games
11M	/usr/lib/evolution
8.4M	/usr/lib/ruby
6.7M	/usr/lib/xorg
6.0M	/usr/lib/gimp
5.3M	/usr/lib/p7zip
5.2M	/usr/lib/file
4.6M	/usr/lib/locale
4.2M	/usr/lib/discover
4.0M	/usr/lib/apache2
3.6M	/usr/lib/cups
3.3M	/usr/lib/grub
3.1M	/usr/lib/gnome-shell
3.0M	/usr/lib/pulse-12.2
2.3M	/usr/lib/gvfs
2.1M	/usr/lib/turboprint
1.9M	/usr/lib/evolution-data-server
1.9M	/usr/lib/aspell
1.7M	/usr/lib/bluetooth

```
in my case /home have much space 
so I'm moving some of the above files to there and link to home

`mkdir -p /home/lib/Android`

`sudo mv /usr/lib/Android/* /home/lib/Android`

`sudo ln -s /home/lib/Android /usr/lib/Android`


