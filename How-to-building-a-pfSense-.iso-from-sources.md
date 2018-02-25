My preliminary steps for building a pfSense 2.4.3dev / FreeBSD 11.1 .iso file.
Stuff might be missing, and stuff will change over time, and might not be updated.

Hope this helps you get started at least part of the way.
It is still a work in progress, and as you can see ive used MyFirewall as the productname for now..

# Forking repositories. Fork and change the following.
(==Repository : old-branche > new-branche==)
### == pfSense : master > MyFirewall_2_4 ==
Create file: /build.conf using build.conf.sample as a example.
Make sure to set the following options adapted for your domain and git-repositories:

	 export PRODUCT_NAME="MyFirewall"
	 export FREEBSD_REPO_BASE=https://github.com/PiBa-NL/FreeBSD-src.git
	 export FREEBSD_BRANCH=MyFirewall_2_4
	 export PKG_REPO_SERVER_STAGING="pkg+http://release-staging.piba-nl.nl/ce/packages"
	 export PKG_REPO_SIGNING_COMMAND="/root/sign.sh ${PKG_REPO_SIGN_KEY}"

### == FreeBSD-src : RELENG_2_4 > MyFirewall_2_4 ==
Create files from their original counterparts:
* /release/conf/MyFirewall*.conf 3x conf
* /sys/amd64/conf/MyFirewall

### == FreeBSD-ports : devel > devel ==
* /sysutils/pfSense-upgrade/files/MyFirewall-upgrade
* /sysutils/pfSense-upgrade/files/MyFirewall-upgrade.wrapper


## Installing packages on the the build machine and building the sources..
	echo ## Installing required packages
	pkg install -y pkg
	pkg install -y git
	pkg install -y poudriere-devel
	pkg install -y mkfile
	pkg install -y rsync
	pkg install -y nginx
	
## Configure Nginx add to /usr/local/etc/nginx/nginx.conf:
        location /ce/packages/MyFirewall_MyFirewall_2_4_amd64-MyFirewall_devel {
			alias /usr/local/poudriere/data/packages/MyFirewall_MyFirewall_2_4_amd64-MyFirewall_devel;
			autoindex on;
        }

## DNS
Make sure the dns record release-staging.piba-nl.nl A record points back to the nginx pkg webserver machine.. (can use a upstream dnsresolver hostoverride for that)
	
## Install and build
	echo ## Installing optional packages
	echo # Allow closing ssh session without stoping the running build commands..
	pkg install -y screen
	echo # Fast code/script searcher, if you want to find where a variable is used/defined.
	pkg install -y the_silver_searcher
	echo # Nice 'graphical' top
	pkg install -y htop
	rehash
	screen

	echo ## Installing official ports tree as some files are read from /etc/ports/..
	echo ## (todo find out what exactly.., should it perhaps just be a copy of the FreeBSD-Ports forked repository?)
	portsnap fetch extract

	echo ## Generate repository signing key
	echo ## This should be hosted on some secure private signing server
	cd /root/
	openssl genrsa -out repo.key 2048
	chmod 0400 repo.key
	openssl rsa -in repo.key -out repo.pub -pubout
	sh -c '( echo "function: sha256"; echo "fingerprint: $(sha256 -q repo.pub)"; ) > fingerprint'

	echo # then it would call the below script from pkg over a ssh connection, for now make it available locally..
	cd /root
	echo "#\!/bin/sh" > sign.sh
	echo "read -t 2 sum" >> sign.sh
	echo "[ -z "\"\$sum\"" ] && exit 1" >> sign.sh
	echo "echo SIGNATURE" >> sign.sh
	echo "echo -n "\$sum" | openssl dgst -sign /root/repo.key -sha256 -binary" >> sign.sh
	echo "echo" >> sign.sh
	echo "echo CERT" >> sign.sh
	echo "cat repo.pub" >> sign.sh
	echo "echo END" >> sign.sh

	echo # 'zroot' zfs volume is required for poudriere (not needed if base FreeBSD system is also installed with ZFS)
	cd /usr/MyFirewall/ && mkfile 4G file1
	zpool create zroot /usr/MyFirewall/file1
	zpool list

	cd /usr && git clone -b MyFirewall_2_4 https://github.com/PiBa-NL/pfsense.git MyFirewall

	echo ## Now the heavy work starts, several of below steps with 'time' command can take multiple hours to complete

	echo ## This will create the JAIL where the actual compilation of sources will happen in. 
	echo ## If ran a second time the old jail is deleted. (If it appears to do nothing press 'y' and 'enter'..)
	echo ## 32 minutes on a 8core+8hyperthreads machine..
	cd /usr/MyFirewall/ && time ./build.sh --setup-poudriere

	echo ## This will checkout git ports and rename them from pfSense-pkg-packagename to MyFirewall-pkg-packagename
	cd /usr/MyFirewall/ && ./build.sh --update-poudriere-ports

	echo ## This will compile all +-500 'ports'..
	echo ## After this step the files from /usr/local/poudriere/data/packages/MyFirewall_MyFirewall_2_4_amd64-MyFirewall_devel/ can be used to create the package repository make sure it is accessible and matching the servername/url configured in the build.conf.
	echo ## http://release-staging.piba-nl.nl/ce/packages/MyFirewall_MyFirewall_2_4_amd64-MyFirewall_devel/All/
	cd /usr/MyFirewall/ && time ./build.sh --update-pkg-repo

	echo ## This will checkout the FreeBSD-src git sources and compile the kernel..
	cd /usr/MyFirewall/ && time ./build.sh --build-kernels

	echo ## This pulls packages from the earlier created repositories and should if all go's well create the MyFirewall.iso file..
	cd /usr/MyFirewall/ && time ./build.sh -i iso

# Troubleshooting..
## Check the logs.
If errors are reported during: **./build.sh --update-pkg-repo** check the logfiles that are stored in:
`/usr/local/poudriere/data/logs/bulk/MyFirewall_MyFirewall_2_4_amd64-MyFirewall_devel`

During `build.sh iso` the log is set to:
`LOGFILE set to /usr/MyFirewall/logs/buildworld.amd64`

## Start over from nothing..
Even though it will take several hours again.. sometimes its best to just start fresh again..
DELETE OLD FILES :

	cd /usr/MyFirewall
	# Resets jail file permissions that otherwise might prevent deletion..
	chflags -R noschg *
	cd ..
	# Delete 'everything' .?
	rm -r MyFirewall
	After this the poudriere ports still exist.. Delete those as well.? Or they wont harm the new build.?...